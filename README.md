"""
Minecraft Java Edition Launcher (Python) - Microsoft/Offline accounts + Mod loaders
-----------------------------------------------------------------------------------
Requires:  pip install -U "minecraft-launcher-lib>=8.0"
Run:       python mc_launcher.py

Mod loaders: the list is read from minecraft-launcher-lib itself (list_mod_loader()),
so you get whatever the library supports (Fabric, Quilt, Forge, NeoForge, ...).
Rift is NOT available: the project is discontinued and the library has no installer for it.

Two modes (choose in the UI):
  * Offline   - just a player name, no account needed. Works for singleplayer,
                LAN and servers running in offline mode (NOT official servers).
  * Microsoft - real account. Needs an Azure "Client ID" approved by Mojang
                (https://aka.ms/mce-reviewappid). Steps are at the bottom of this file.
"""

import hashlib
import json
import os
import subprocess
import sys
import threading
import time
import tkinter as tk
import uuid
import urllib.error
import urllib.parse
import urllib.request
import webbrowser
from tkinter import filedialog, messagebox, ttk

import minecraft_launcher_lib as mll
try:
    import minecraft_launcher_lib.mod_loader  # noqa: F401  (added in version 8.0)
    HAS_MOD_LOADER = True
except ImportError:
    HAS_MOD_LOADER = False

APP_NAME = "knlauncher"
CONFIG_DIR = os.path.join(os.environ.get("APPDATA", os.path.expanduser("~")), ".mc_py_launcher")
CONFIG_FILE = os.path.join(CONFIG_DIR, "config.json")

DEFAULTS = {
    "mode": "offline",
    "offline_name": "Player",
    "client_id": "",
    "refresh_token": "",
    "username": "",
    "version": "",
    "show_snapshots": False,
    "loader": "vanilla",
    "loader_version": "",
    "min_ram": 1,
    "max_ram": 4,
    "java_path": "",
    "jvm_args": "",
    "game_dir": mll.utils.get_minecraft_directory(),
    "fullscreen": False,
    "width": 854,
    "height": 480,
}


def load_config():
    cfg = dict(DEFAULTS)
    try:
        with open(CONFIG_FILE, "r", encoding="utf-8") as f:
            cfg.update(json.load(f))
    except (OSError, ValueError):
        pass
    return cfg


def save_config(cfg):
    try:
        os.makedirs(CONFIG_DIR, exist_ok=True)
        with open(CONFIG_FILE, "w", encoding="utf-8") as f:
            json.dump(cfg, f, indent=2)
    except OSError:
        pass


def offline_uuid(name):
    """Standard offline-mode UUID used by Minecraft servers."""
    digest = hashlib.md5(("OfflinePlayer:" + name).encode("utf-8")).digest()
    return uuid.UUID(bytes=digest, version=3).hex


def valid_name(name):
    return 3 <= len(name) <= 16 and all(c.isascii() and (c.isalnum() or c == "_") for c in name)


# =====================================================================
#  Microsoft -> Xbox Live -> XSTS -> Minecraft authentication
# =====================================================================
MS_URL = "https://login.microsoftonline.com/consumers/oauth2/v2.0/"
SCOPE = "XboxLive.signin offline_access"


class AuthError(Exception):
    pass


def http(url, data=None, json_body=None, headers=None):
    """Returns (status_code, parsed_json_dict)."""
    hdrs = {"User-Agent": "PyMCLauncher/1.0"}
    hdrs.update(headers or {})
    body = None
    if json_body is not None:
        body = json.dumps(json_body).encode()
        hdrs["Content-Type"] = "application/json"
        hdrs["Accept"] = "application/json"
    elif data is not None:
        body = urllib.parse.urlencode(data).encode()
        hdrs["Content-Type"] = "application/x-www-form-urlencoded"
    req = urllib.request.Request(url, body, hdrs)
    try:
        with urllib.request.urlopen(req, timeout=30) as r:
            raw = r.read().decode("utf-8", "replace")
            return r.status, (json.loads(raw) if raw.strip() else {})
    except urllib.error.HTTPError as e:
        raw = e.read().decode("utf-8", "replace")
        try:
            return e.code, json.loads(raw)
        except ValueError:
            return e.code, {"raw": raw}
    except urllib.error.URLError as e:
        raise AuthError(f"تعذّر الاتصال بالإنترنت: {e.reason}")


def ms_error(d):
    desc = str(d.get("error_description", ""))
    msg = f"خطأ Microsoft: {d.get('error')} - {desc}"
    if "AADSTS70002" in desc or "AADSTS7000218" in desc:
        msg += "\nفعّل خيار Allow public client flows في تطبيق Azure."
    elif "AADSTS700016" in desc:
        msg += "\nالـ Client ID غير صحيح."
    return msg


def xsts_error(code):
    return {
        2148916233: "هذا الحساب لا يملك حساب Xbox. أنشئ واحدًا من xbox.com ثم حاول مجددًا.",
        2148916235: "Xbox Live غير متاح في بلدك.",
        2148916238: "حساب طفل: يجب إضافته إلى عائلة Microsoft أولًا.",
    }.get(code, f"فشل XSTS (رمز {code}).")


def finish_login(ms_access, ms_refresh):
    # 1) Xbox Live
    st, xbl = http("https://user.auth.xboxlive.com/user/authenticate", json_body={
        "Properties": {"AuthMethod": "RPS", "SiteName": "user.auth.xboxlive.com",
                       "RpsTicket": "d=" + ms_access},
        "RelyingParty": "http://auth.xboxlive.com", "TokenType": "JWT"})
    if st != 200:
        raise AuthError(f"فشل تسجيل الدخول إلى Xbox Live (HTTP {st}).")
    uhs = xbl["DisplayClaims"]["xui"][0]["uhs"]

    # 2) XSTS
    st, xsts = http("https://xsts.auth.xboxlive.com/xsts/authorize", json_body={
        "Properties": {"SandboxId": "RETAIL", "UserTokens": [xbl["Token"]]},
        "RelyingParty": "rp://api.minecraftservices.com/", "TokenType": "JWT"})
    if st != 200:
        raise AuthError(xsts_error(xsts.get("XErr", 0)))

    # 3) Minecraft services
    st, mc = http("https://api.minecraftservices.com/authentication/login_with_xbox", json_body={
        "identityToken": f"XBL3.0 x={uhs};{xsts['Token']}"})
    if st == 403:
        raise AuthError("رفضت Mojang الـ Client ID (Invalid app registration).\n"
                        "يجب الحصول على موافقة Mojang على تطبيقك: https://aka.ms/mce-reviewappid")
    if st != 200:
        raise AuthError(f"فشل تسجيل الدخول إلى Minecraft Services (HTTP {st}).")
    mc_token = mc["access_token"]

    # 4) Profile (404 = the account does not own Java Edition)
    st, prof = http("https://api.minecraftservices.com/minecraft/profile",
                    headers={"Authorization": "Bearer " + mc_token})
    if st == 404:
        raise AuthError("هذا الحساب لا يملك Minecraft Java Edition.")
    if st != 200:
        raise AuthError(f"تعذّر جلب ملف اللاعب (HTTP {st}).")
    return {"name": prof["name"], "uuid": prof["id"], "mc_token": mc_token, "refresh_token": ms_refresh}


def device_code_login(client_id, show_code, cancelled):
    st, d = http(MS_URL + "devicecode", data={"client_id": client_id, "scope": SCOPE})
    if st != 200:
        raise AuthError(ms_error(d))
    show_code(d["user_code"], d["verification_uri"])
    interval = max(int(d.get("interval", 5)), 1)
    deadline = time.time() + int(d.get("expires_in", 900))
    while time.time() < deadline:
        if cancelled():
            raise AuthError("تم إلغاء تسجيل الدخول.")
        time.sleep(interval)
        st, t = http(MS_URL + "token", data={
            "grant_type": "urn:ietf:params:oauth:grant-type:device_code",
            "client_id": client_id, "device_code": d["device_code"]})
        if st == 200:
            return finish_login(t["access_token"], t["refresh_token"])
        err = t.get("error")
        if err == "authorization_pending":
            continue
        if err == "slow_down":
            interval += 5
            continue
        raise AuthError(ms_error(t))
    raise AuthError("انتهت صلاحية رمز تسجيل الدخول. حاول مرة أخرى.")


def refresh_login(client_id, refresh_token):
    st, t = http(MS_URL + "token", data={
        "grant_type": "refresh_token", "client_id": client_id,
        "refresh_token": refresh_token, "scope": SCOPE})
    if st != 200:
        raise AuthError(ms_error(t) + "\nسجّل الدخول من جديد.")
    return finish_login(t["access_token"], t.get("refresh_token") or refresh_token)


# =====================================================================
#  UI
# =====================================================================
# =====================================================================
#  Mod loaders (Fabric / Quilt / Forge / NeoForge / ... via minecraft-launcher-lib 8+)
# =====================================================================
LATEST = "الأحدث"


def loader_choices():
    """[(id, display name)] - 'vanilla' first, then everything list_mod_loader() reports."""
    out = [("vanilla", "Vanilla (بدون مودات)")]
    if HAS_MOD_LOADER:
        try:
            for lid in mll.mod_loader.list_mod_loader():
                try:
                    out.append((lid, mll.mod_loader.get_mod_loader(lid).get_name()))
                except Exception:
                    out.append((lid, lid))
        except Exception:
            pass
    return out


def version_installed(game_dir, vid):
    return os.path.isfile(os.path.join(game_dir, "versions", vid, vid + ".json"))


def runtime_java(game_dir, mc):
    """Java that Mojang's runtime provides for this version (used by the Forge/NeoForge installers)."""
    try:
        with open(os.path.join(game_dir, "versions", mc, mc + ".json"), "r", encoding="utf-8") as f:
            comp = (json.load(f).get("javaVersion") or {}).get("component")
        if comp:
            path = mll.runtime.get_executable_path(comp, game_dir)
            return str(path) if path else None
    except Exception:
        pass
    return None


def ensure_installed(cfg, callback, log):
    """Installs vanilla and, if chosen, the mod loader. Returns the version id to launch."""
    game_dir, mc, loader = cfg["game_dir"], cfg["version"], cfg.get("loader") or "vanilla"
    os.makedirs(game_dir, exist_ok=True)
    profiles = os.path.join(game_dir, "launcher_profiles.json")   # Forge/NeoForge installers expect it
    if not os.path.isfile(profiles):
        with open(profiles, "w", encoding="utf-8") as f:
            json.dump({"profiles": {}, "version": 3}, f)

    if not version_installed(game_dir, mc):
        log(f"تثبيت Minecraft {mc} ...")
        mll.install.install_minecraft_version(mc, game_dir, callback=callback)
        log("اكتمل تثبيت اللعبة.")
    if loader == "vanilla":
        return mc

    ml = mll.mod_loader.get_mod_loader(loader)
    lv = cfg.get("loader_version") or ml.get_latest_loader_version(mc)
    vid = ml.get_installed_version(mc, lv)
    if not version_installed(game_dir, vid):
        log(f"تثبيت {ml.get_name()} {lv} (قد يستغرق دقائق) ...")
        ml.install(mc, game_dir, loader_version=lv, callback=callback,
                   java=cfg.get("java_path") or runtime_java(game_dir, mc))
        log("اكتمل تثبيت المحمّل.")
    return vid


class Launcher(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title(APP_NAME)
        self.geometry("700x900")
        self.minsize(640, 820)
        self.cfg = load_config()
        self.busy = False
        self.cancel_login = threading.Event()
        self.code_dialog = None
        self.loaders = loader_choices()
        self.loader_ok, self._lreq = True, 0
        self._build_ui()
        self.refresh_account()
        self.protocol("WM_DELETE_WINDOW", self._on_close)
        self.refresh_versions()

    # ---------------------------------------------------------------- UI
    def _build_ui(self):
        pad = {"padx": 10, "pady": 4}
        root = ttk.Frame(self, padding=10)
        root.pack(fill="both", expand=True)
        root.columnconfigure(1, weight=1)

        # Mode
        ttk.Label(root, text="وضع الدخول").grid(row=0, column=0, sticky="w", **pad)
        modes = ttk.Frame(root)
        modes.grid(row=0, column=1, columnspan=2, sticky="w", **pad)
        self.var_mode = tk.StringVar(value=self.cfg["mode"])
        ttk.Radiobutton(modes, text="Offline (اسم لاعب فقط)", value="offline",
                        variable=self.var_mode, command=self.update_mode).pack(side="left", padx=(0, 14))
        ttk.Radiobutton(modes, text="حساب Microsoft", value="microsoft",
                        variable=self.var_mode, command=self.update_mode).pack(side="left")

        ttk.Label(root, text="اسم اللاعب (Offline)").grid(row=1, column=0, sticky="w", **pad)
        self.var_name = tk.StringVar(value=self.cfg["offline_name"])
        self.ent_name = ttk.Entry(root, textvariable=self.var_name)
        self.ent_name.grid(row=1, column=1, columnspan=2, sticky="ew", **pad)

        # Account
        ttk.Label(root, text="الحساب").grid(row=2, column=0, sticky="w", **pad)
        acc = ttk.Frame(root)
        acc.grid(row=2, column=1, columnspan=2, sticky="w", **pad)
        self.lbl_account = ttk.Label(acc, text="")
        self.lbl_account.pack(side="left", padx=(0, 8))
        self.btn_login = ttk.Button(acc, text="تسجيل الدخول بحساب Microsoft", command=self.on_login)
        self.btn_login.pack(side="left")
        self.btn_logout = ttk.Button(acc, text="خروج", width=6, command=self.on_logout)
        self.btn_logout.pack(side="left", padx=6)

        ttk.Label(root, text="Azure Client ID").grid(row=3, column=0, sticky="w", **pad)
        self.var_cid = tk.StringVar(value=self.cfg["client_id"])
        self.ent_cid = ttk.Entry(root, textvariable=self.var_cid)
        self.ent_cid.grid(row=3, column=1, columnspan=2, sticky="ew", **pad)

        # Version
        ttk.Label(root, text="الإصدار").grid(row=4, column=0, sticky="w", **pad)
        self.var_version = tk.StringVar(value=self.cfg["version"])
        self.cmb_version = ttk.Combobox(root, textvariable=self.var_version, state="readonly")
        self.cmb_version.grid(row=4, column=1, sticky="ew", **pad)
        ttk.Button(root, text="تحديث", width=8, command=self.refresh_versions).grid(row=4, column=2, **pad)
        self.var_snap = tk.BooleanVar(value=self.cfg["show_snapshots"])
        ttk.Checkbutton(root, text="إظهار الـ Snapshots", variable=self.var_snap,
                        command=self.refresh_versions).grid(row=5, column=1, sticky="w", **pad)

        # Mod loader
        ttk.Label(root, text="المحمّل (Mod Loader)").grid(row=6, column=0, sticky="w", **pad)
        ld = ttk.Frame(root)
        ld.grid(row=6, column=1, columnspan=2, sticky="w", **pad)
        cur = next((n for i, n in self.loaders if i == self.cfg.get("loader")), self.loaders[0][1])
        self.var_loader = tk.StringVar(value=cur)
        self.cmb_loader = ttk.Combobox(ld, textvariable=self.var_loader, values=[n for _, n in self.loaders],
                                       state="readonly", width=22)
        self.cmb_loader.pack(side="left")
        self.cmb_loader.bind("<<ComboboxSelected>>", lambda e: self.reload_loader(True))
        self.var_lv = tk.StringVar(value=self.cfg.get("loader_version") or LATEST)
        self.cmb_lv = ttk.Combobox(ld, textvariable=self.var_lv, values=[LATEST], state="readonly", width=20)
        self.cmb_lv.pack(side="left", padx=8)
        self.lbl_loader = ttk.Label(ld, text="")
        self.lbl_loader.pack(side="left")
        self.cmb_version.bind("<<ComboboxSelected>>", lambda e: self.reload_loader(True))

        ttk.Label(root, text="المودات").grid(row=7, column=0, sticky="w", **pad)
        md = ttk.Frame(root)
        md.grid(row=7, column=1, columnspan=2, sticky="w", **pad)
        ttk.Button(md, text="📂 مجلد المودات", command=self.open_mods).pack(side="left")
        ttk.Button(md, text="➕ إضافة ملفات مودات", command=self.add_mods).pack(side="left", padx=8)
        if not HAS_MOD_LOADER:
            ttk.Label(md, text="⚠ حدّث المكتبة: pip install -U minecraft-launcher-lib").pack(side="left")

        # RAM
        ttk.Label(root, text="الذاكرة GB (أدنى / أقصى)").grid(row=8, column=0, sticky="w", **pad)
        ram = ttk.Frame(root)
        ram.grid(row=8, column=1, sticky="w", **pad)
        self.var_min = tk.IntVar(value=self.cfg["min_ram"])
        self.var_max = tk.IntVar(value=self.cfg["max_ram"])
        ttk.Spinbox(ram, from_=1, to=64, width=5, textvariable=self.var_min).pack(side="left")
        ttk.Label(ram, text="  /  ").pack(side="left")
        ttk.Spinbox(ram, from_=1, to=64, width=5, textvariable=self.var_max).pack(side="left")

        # Resolution
        ttk.Label(root, text="الدقة").grid(row=9, column=0, sticky="w", **pad)
        res = ttk.Frame(root)
        res.grid(row=9, column=1, sticky="w", **pad)
        self.var_w = tk.IntVar(value=self.cfg["width"])
        self.var_h = tk.IntVar(value=self.cfg["height"])
        ttk.Spinbox(res, from_=320, to=7680, width=6, textvariable=self.var_w).pack(side="left")
        ttk.Label(res, text="  x  ").pack(side="left")
        ttk.Spinbox(res, from_=240, to=4320, width=6, textvariable=self.var_h).pack(side="left")
        self.var_full = tk.BooleanVar(value=self.cfg["fullscreen"])
        ttk.Checkbutton(res, text="  ملء الشاشة", variable=self.var_full).pack(side="left", padx=12)

        # Java / JVM / dir
        ttk.Label(root, text="مسار Java (اختياري)").grid(row=10, column=0, sticky="w", **pad)
        self.var_java = tk.StringVar(value=self.cfg["java_path"])
        ttk.Entry(root, textvariable=self.var_java).grid(row=10, column=1, sticky="ew", **pad)
        ttk.Button(root, text="استعراض", width=8,
                   command=lambda: self._browse(self.var_java, False)).grid(row=10, column=2, **pad)

        ttk.Label(root, text="JVM Arguments").grid(row=11, column=0, sticky="w", **pad)
        self.var_jvm = tk.StringVar(value=self.cfg["jvm_args"])
        ttk.Entry(root, textvariable=self.var_jvm).grid(row=11, column=1, columnspan=2, sticky="ew", **pad)

        ttk.Label(root, text="مجلد اللعبة").grid(row=12, column=0, sticky="w", **pad)
        self.var_dir = tk.StringVar(value=self.cfg["game_dir"])
        ttk.Entry(root, textvariable=self.var_dir).grid(row=12, column=1, sticky="ew", **pad)
        ttk.Button(root, text="استعراض", width=8,
                   command=lambda: self._browse(self.var_dir, True)).grid(row=12, column=2, **pad)

        # Play + progress + log
        self.btn_play = ttk.Button(root, text="▶  تثبيت وتشغيل / Play", command=self.on_play)
        self.btn_play.grid(row=13, column=0, columnspan=3, sticky="ew", padx=10, pady=(14, 6), ipady=8)
        self.var_status = tk.StringVar(value="جاهز")
        ttk.Label(root, textvariable=self.var_status).grid(row=14, column=0, columnspan=3, sticky="w", **pad)
        self.progress = ttk.Progressbar(root, mode="determinate")
        self.progress.grid(row=15, column=0, columnspan=3, sticky="ew", **pad)

        root.rowconfigure(16, weight=1)
        frame = ttk.Frame(root)
        frame.grid(row=16, column=0, columnspan=3, sticky="nsew", **pad)
        self.log = tk.Text(frame, height=10, wrap="word", state="disabled")
        sb = ttk.Scrollbar(frame, command=self.log.yview)
        self.log.configure(yscrollcommand=sb.set)
        self.log.pack(side="left", fill="both", expand=True)
        sb.pack(side="right", fill="y")

    # ----------------------------------------------------------- helpers
    def _browse(self, var, directory):
        path = filedialog.askdirectory() if directory else filedialog.askopenfilename(title="اختر java.exe / javaw.exe")
        if path:
            var.set(path)

    def ui(self, fn, *args):
        self.after(0, lambda: fn(*args))

    def set_status(self, text):
        self.ui(self.var_status.set, text)

    def set_progress(self, value):
        self.ui(lambda: self.progress.configure(value=value))

    def set_max(self, value):
        self.ui(lambda: self.progress.configure(maximum=max(int(value), 1)))

    def write_log(self, text):
        def _w():
            self.log.configure(state="normal")
            self.log.insert("end", text if text.endswith("\n") else text + "\n")
            self.log.see("end")
            self.log.configure(state="disabled")
        self.ui(_w)

    def show_error(self, msg):
        self.write_log("خطأ: " + msg)
        self.ui(lambda: messagebox.showerror(APP_NAME, msg))

    def set_busy(self, busy):
        self.busy = busy
        self.ui(lambda: self.btn_play.configure(state="disabled" if busy else "normal"))

    def update_mode(self):
        ms = self.var_mode.get() == "microsoft"
        self.ent_name.state(["disabled" if ms else "!disabled"])
        self.ent_cid.state(["!disabled" if ms else "disabled"])
        self.btn_login.state(["!disabled" if ms else "disabled"])
        self.btn_logout.state(["disabled"] if (not ms or not self.cfg.get("refresh_token")) else ["!disabled"])

    def refresh_account(self):
        if self.cfg.get("refresh_token"):
            self.lbl_account.configure(text="✔ " + self.cfg.get("username", ""))
        else:
            self.lbl_account.configure(text="غير مسجّل")
        self.update_mode()

    # ------------------------------------------------------ mod loaders
    def loader_id(self):
        name = self.var_loader.get()
        return next((i for i, n in self.loaders if n == name), "vanilla")

    def loader_version(self):
        v = self.var_lv.get()
        return "" if v in ("", LATEST) else v

    def reload_loader(self, reset=False):
        lid, mc = self.loader_id(), self.var_version.get().strip()
        if reset:
            self.var_lv.set(LATEST)
        self.cmb_lv["values"] = [LATEST]
        self.loader_ok = True
        self._lreq += 1
        req = self._lreq
        if lid == "vanilla" or not mc:
            self.lbl_loader.configure(text="")
            return
        self.lbl_loader.configure(text="جاري التحقق ...")

        def work():
            try:
                ml = mll.mod_loader.get_mod_loader(lid)
                if not ml.is_minecraft_version_supported(mc):
                    res = (False, f"❌ لا يدعم {mc}", [])
                else:
                    vs = list(ml.get_loader_versions(mc, True))
                    res = (True, f"✔ {len(vs)} إصدار", vs)
            except Exception as e:
                res = (True, f"تعذّر التحقق: {e}", [])

            def apply():
                if req != self._lreq:
                    return
                self.loader_ok = res[0]
                self.lbl_loader.configure(text=res[1])
                self.cmb_lv["values"] = [LATEST] + res[2]
            self.ui(apply)
        threading.Thread(target=work, daemon=True).start()

    def mods_dir(self):
        d = os.path.join(self.var_dir.get().strip() or self.cfg["game_dir"], "mods")
        os.makedirs(d, exist_ok=True)
        return d

    def open_mods(self):
        d = self.mods_dir()
        if sys.platform == "win32":
            os.startfile(d)  # noqa: S606
        elif sys.platform == "darwin":
            subprocess.Popen(["open", d])
        else:
            subprocess.Popen(["xdg-open", d])

    def add_mods(self):
        import shutil
        files = filedialog.askopenfilenames(title="اختر ملفات المودات (.jar)", filetypes=[("Mods", "*.jar"), ("All", "*.*")])
        if files:
            d = self.mods_dir()
            for f in files:
                shutil.copy2(f, d)
            self.write_log(f"تمت إضافة {len(files)} ملف إلى {d}")

    def collect_config(self):
        cfg = dict(self.cfg)
        cfg.update({
            "mode": self.var_mode.get(),
            "offline_name": self.var_name.get().strip(),
            "client_id": self.var_cid.get().strip(),
            "version": self.var_version.get().strip(),
            "show_snapshots": self.var_snap.get(),
            "loader": self.loader_id(),
            "loader_version": self.loader_version(),
            "min_ram": int(self.var_min.get()),
            "max_ram": int(self.var_max.get()),
            "java_path": self.var_java.get().strip(),
            "jvm_args": self.var_jvm.get().strip(),
            "game_dir": self.var_dir.get().strip(),
            "fullscreen": self.var_full.get(),
            "width": int(self.var_w.get()),
            "height": int(self.var_h.get()),
        })
        return cfg

    # ---------------------------------------------------------- versions
    def refresh_versions(self):
        game_dir = self.var_dir.get().strip() or self.cfg["game_dir"]
        show_snap = self.var_snap.get()

        def worker():
            try:
                installed = [v["id"] for v in mll.utils.get_installed_versions(game_dir)]
            except Exception:
                installed = []
            available = []
            try:
                for v in mll.utils.get_version_list():
                    if v["type"] == "release" or (show_snap and v["type"] == "snapshot"):
                        available.append(v["id"])
            except Exception as e:
                self.write_log(f"تعذّر جلب قائمة الإصدارات (تحقق من الإنترنت): {e}")
            items, seen = [], set()
            for vid in installed + available:
                if vid not in seen:
                    seen.add(vid)
                    items.append(vid)

            def apply():
                self.cmb_version["values"] = items
                if self.var_version.get() not in items and items:
                    self.var_version.set(items[0])
                self.reload_loader()
            self.ui(apply)

        threading.Thread(target=worker, daemon=True).start()

    # ------------------------------------------------------------- login
    def on_login(self):
        cid = self.var_cid.get().strip()
        if not cid:
            messagebox.showerror(APP_NAME, "أدخل Azure Client ID أولًا (راجع الشرح في آخر الملف).")
            return
        self.cfg = self.collect_config()
        save_config(self.cfg)
        self.cancel_login.clear()
        self.btn_login.state(["disabled"])

        def show_code(code, url):
            self.ui(self.open_code_dialog, code, url)

        def worker():
            try:
                res = device_code_login(cid, show_code, self.cancel_login.is_set)
                self.cfg["refresh_token"] = res["refresh_token"]
                self.cfg["username"] = res["name"]
                save_config(self.cfg)
                self.write_log("تم تسجيل الدخول: " + res["name"])
                self.ui(self.refresh_account)
            except AuthError as e:
                if not self.cancel_login.is_set():
                    self.show_error(str(e))
            except Exception as e:
                self.show_error(f"خطأ غير متوقع: {e}")
            finally:
                self.ui(self.close_code_dialog)
                self.ui(lambda: self.btn_login.state(["!disabled"]))

        threading.Thread(target=worker, daemon=True).start()

    def open_code_dialog(self, code, url):
        d = tk.Toplevel(self)
        d.title("تسجيل الدخول بحساب Microsoft")
        d.transient(self)
        d.geometry("440x230")
        ttk.Label(d, text="افتح الصفحة التالية وأدخل هذا الرمز:", anchor="center").pack(pady=(16, 2))
        ttk.Label(d, text=url, anchor="center").pack()
        ttk.Label(d, text=code, font=("Consolas", 28, "bold"), anchor="center").pack(pady=12)
        row = ttk.Frame(d)
        row.pack()

        def copy():
            self.clipboard_clear()
            self.clipboard_append(code)

        def cancel():
            self.cancel_login.set()
            d.destroy()

        ttk.Button(row, text="فتح الصفحة", command=lambda: webbrowser.open(url)).pack(side="left", padx=4)
        ttk.Button(row, text="نسخ الرمز", command=copy).pack(side="left", padx=4)
        ttk.Button(row, text="إلغاء", command=cancel).pack(side="left", padx=4)
        d.protocol("WM_DELETE_WINDOW", cancel)
        self.code_dialog = d
        webbrowser.open(url)

    def close_code_dialog(self):
        if self.code_dialog is not None:
            try:
                self.code_dialog.destroy()
            except tk.TclError:
                pass
            self.code_dialog = None

    def on_logout(self):
        self.cfg["refresh_token"] = ""
        self.cfg["username"] = ""
        save_config(self.cfg)
        self.refresh_account()

    # -------------------------------------------------------------- play
    def on_play(self):
        if self.busy:
            return
        try:
            cfg = self.collect_config()
        except (ValueError, tk.TclError):
            messagebox.showerror(APP_NAME, "تحقق من قيم الذاكرة والدقة.")
            return
        if not cfg["version"]:
            messagebox.showerror(APP_NAME, "اختر إصدارًا أولًا.")
            return
        if cfg["mode"] == "offline":
            if not valid_name(cfg["offline_name"]):
                messagebox.showerror(APP_NAME, "اسم اللاعب يجب أن يكون 3-16 حرفًا (إنجليزي/أرقام/_).")
                return
        elif not cfg["client_id"] or not cfg.get("refresh_token"):
            messagebox.showerror(APP_NAME, "سجّل الدخول بحساب Microsoft أولًا، أو بدّل إلى وضع Offline.")
            return
        if cfg["loader"] != "vanilla" and not self.loader_ok:
            messagebox.showerror(APP_NAME, "هذا المحمّل لا يدعم الإصدار المختار. اختر إصدارًا آخر أو محمّلًا آخر.")
            return
        if cfg["min_ram"] > cfg["max_ram"]:
            messagebox.showerror(APP_NAME, "الحد الأدنى للذاكرة أكبر من الأقصى.")
            return
        if not cfg["game_dir"]:
            messagebox.showerror(APP_NAME, "حدّد مجلد اللعبة.")
            return
        self.cfg = cfg
        save_config(cfg)
        self.set_busy(True)
        threading.Thread(target=self.play_worker, args=(cfg,), daemon=True).start()

    def play_worker(self, cfg):
        game_dir, version = cfg["game_dir"], cfg["version"]
        try:
            os.makedirs(game_dir, exist_ok=True)

            if cfg["mode"] == "offline":
                name = cfg["offline_name"]
                prof = {"name": name, "uuid": offline_uuid(name), "mc_token": ""}
                self.write_log(f"وضع Offline باسم {name} (لا يدخل السيرفرات الرسمية).")
            else:
                self.set_status("تجديد تسجيل الدخول ...")
                self.write_log("تجديد تسجيل الدخول ...")
                prof = refresh_login(cfg["client_id"], cfg["refresh_token"])
                self.cfg["refresh_token"] = prof["refresh_token"]
                self.cfg["username"] = prof["name"]
                save_config(self.cfg)
                self.ui(self.refresh_account)

            callback = {
                "setStatus": lambda t: self.set_status(t),
                "setProgress": lambda v: self.set_progress(v),
                "setMax": lambda v: self.set_max(v),
            }
            launch_id = ensure_installed(cfg, callback, self.write_log)

            self.set_status("تجهيز أمر التشغيل ...")
            self.set_progress(0)
            jvm = [f"-Xms{cfg['min_ram']}G", f"-Xmx{cfg['max_ram']}G"]
            if cfg["jvm_args"]:
                jvm += cfg["jvm_args"].split()

            options = {
                "username": prof["name"],
                "uuid": prof["uuid"],
                "token": prof["mc_token"],
                "jvmArguments": jvm,
                "launcherName": APP_NAME,
                "launcherVersion": "1.0",
                "gameDirectory": game_dir,
            }
            if cfg["java_path"]:
                options["executablePath"] = cfg["java_path"]
            if cfg["fullscreen"]:
                options["customResolution"] = False
                options["extraArguments"] = ["--fullscreen"]
            else:
                options["customResolution"] = True
                options["resolutionWidth"] = str(cfg["width"])
                options["resolutionHeight"] = str(cfg["height"])

            cmd = mll.command.get_minecraft_command(launch_id, game_dir, options)
            self.write_log(f"تشغيل {launch_id} ...")  # the command is not logged: it contains your access token
            flags = subprocess.CREATE_NO_WINDOW if sys.platform == "win32" else 0
            proc = subprocess.Popen(
                cmd, cwd=game_dir, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                text=True, encoding="utf-8", errors="replace", creationflags=flags)
            self.set_status("اللعبة تعمل ...")
            for line in proc.stdout:
                self.write_log(line.rstrip())
            code = proc.wait()
            self.set_status(f"أُغلقت اللعبة (رمز الخروج {code})")
        except AuthError as e:
            self.show_error(str(e))
            self.set_status("فشل تسجيل الدخول")
        except Exception as e:
            self.show_error(str(e))
            self.set_status("حدث خطأ")
        finally:
            self.set_busy(False)
            self.set_progress(0)
            self.ui(self.refresh_versions)

    def _on_close(self):
        try:
            save_config(self.collect_config())
        except Exception:
            pass
        self.destroy()


if __name__ == "__main__":
    Launcher().mainloop()


# =====================================================================
#  How to get an Azure Client ID (needed for Microsoft login)
# =====================================================================
# (Only needed for Microsoft mode - Offline mode needs none of this.)
# 1. https://portal.azure.com -> App registrations -> New registration.
# 2. Supported account types: "Personal Microsoft accounts only".
# 3. Authentication -> Add a platform -> "Mobile and desktop applications",
#    and set "Allow public client flows" = Yes.
# 4. Copy the "Application (client) ID" and paste it in the launcher.
# 5. Ask Mojang to approve it: https://aka.ms/mce-reviewappid
#    Until approved you get "Invalid app registration" on the last login step.
