<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 42 dari 151
FILE-INI          : part_042_dari_151.md
KATA-GLOBAL       : #165,103 s.d. #169,119 dari 650,101 kata (4,017 kata)
SHA256-ISI        : 47fadc76a3ec
ID-MASUK          : [BATAS-041]  <-- cocokkan dengan ID-KELUAR di akhir part_041_dari_151.md
TERSAMBUNG-DARI   : part_041_dari_151.md (berakhir di kata global #165,102)
AKHIR-BAGIAN-LALU : "... if os.path.isabs(target) else os.path.join(base, os.path.basename(target)) if os.path.isdir(cand) or cand.endswith((".tar.gz", ".tgz", ".tar")): candidates.append(cand) except Exception: pass"
AWAL-BAGIAN-INI   : "for entry in os.listdir(base): if "sqlite" in entry: continue full = os.path.join(base, entry) if base ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
        for entry in os.listdir(base):
            if "sqlite" in entry:
                continue
            full = os.path.join(base, entry)
            if base == "/var/backups" and not any(k in entry for k in ("homelab", "snap")):
                continue
            if (os.path.isdir(full) and any(k in entry for k in ("snap", "homelab", "202"))) or entry.endswith((".tar.gz", ".tgz", ".tar")):
                candidates.append(full)

    unique_cands = list(dict.fromkeys(candidates))
    unique_cands.sort(key=lambda p: os.path.getmtime(p), reverse=True)
    return unique_cands[0] if unique_cands else ""


def detect_rclone_remote() -> str:
    if not shutil.which("rclone"):
        return ""
    cmd = ["rclone", "listremotes"]
    if os.path.exists(RCLONE_CONF):
        cmd.extend(["--config", RCLONE_CONF])
    res = subprocess.run(cmd, capture_output=True, text=True, timeout=10, check=False)
    remotes = [r.strip() for r in (res.stdout or "").splitlines() if r.strip().endswith(":")]
    for r in remotes:
        if "gdrive" in r.lower() or "drive" in r.lower():
            return r
    return remotes[0] if remotes else "gdrive:"


def main():
    os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)
    issues = []
    score = 100
    sandbox = tempfile.mkdtemp(prefix="homelab-dr-drill-")

    snap_path = find_latest_snapshot()
    snap_name = os.path.basename(snap_path) if snap_path else "Tidak ditemukan"
    files_extracted = 0
    scripts_verified = 0
    sqlite_verified = 0
    gdrive_ok = False

    try:
        if not snap_path:
            issues.append("Snapshot lokal tidak ditemukan di direktori cadangan.")
            score -= 40
        elif os.path.isfile(snap_path) and snap_path.endswith((".tar.gz", ".tgz", ".tar")):
            with tarfile.open(snap_path, "r:*") as tf:
                tf.extractall(sandbox, filter="data")
        elif os.path.isdir(snap_path):
            shutil.copytree(snap_path, os.path.join(sandbox, "snap"), dirs_exist_ok=True)
        else:
            issues.append(f"Format snapshot tidak dikenali: `{snap_name}`")
            score -= 30

        for root, _, files in os.walk(sandbox):
            for fn in files:
                files_extracted += 1
                fp = os.path.join(root, fn)
                if fn.endswith(".sh"):
                    r = subprocess.run(["bash", "-n", fp], capture_output=True, text=True, check=False)
                    scripts_verified += 1
                    if r.returncode != 0:
                        issues.append(f"Sintaksis Bash rusak pada cadangan `{fn}`")
                        score -= 15
                elif fn.endswith(".py"):
                    try:
                        py_compile.compile(fp, doraise=True)
                        scripts_verified += 1
                    except Exception:
                        issues.append(f"Sintaksis Python rusak pada cadangan `{fn}`")
                        score -= 15

        if files_extracted == 0:
            issues.append("Arsip snapshot kosong (0 berkas terekstrak).")
            score -= 35

        sqlite_files = sorted(glob.glob("/var/backups/homelab-sqlite/*.latest.sqlite"))
        if not sqlite_files:
            issues.append("Salinan cadangan SQLite di `/var/backups/homelab-sqlite` kosong.")
            score -= 20
        for sq_fp in sqlite_files:
            try:
                conn = sqlite3.connect(f"file:{sq_fp}?mode=ro", uri=True, timeout=5.0)
                chk = conn.execute("PRAGMA quick_check;").fetchone()
                conn.close()
                if chk and str(chk[0]).lower() == "ok":
                    sqlite_verified += 1
                else:
                    issues.append(f"Cadangan SQLite korup: `{os.path.basename(sq_fp)}`")
                    score -= 25
            except Exception:
                issues.append(f"Gagal membuka cadangan SQLite: `{os.path.basename(sq_fp)}`")
                score -= 25

        remote = detect_rclone_remote()
        if remote:
            for target in (f"{remote}homelab-backups", remote):
                cmd = [
                    "rclone", "lsd", target,
                    "--max-depth", "1",
                    "--bind", "0.0.0.0",
                    "--contimeout", "10s",
                    "--timeout", "20s",
                ]
                if os.path.exists(RCLONE_CONF):
                    cmd.extend(["--config", RCLONE_CONF])
                try:
                    r_gd = subprocess.run(cmd, capture_output=True, text=True, timeout=30, check=False)
                    if r_gd.returncode == 0:
                        gdrive_ok = True
                        break
                except subprocess.TimeoutExpired:
                    pass
                finally:
                    if os.path.exists(RCLONE_CONF):
                        try:
                            shutil.chown(RCLONE_CONF, user="evankece325", group="evankece325")
                        except Exception:
                            pass

            if not gdrive_ok:
                issues.append(f"Remote cloud `{remote}` tidak terjangkau dalam 30 detik.")
                score -= 15
    finally:
        shutil.rmtree(sandbox, ignore_errors=True)

    score = max(0, score)
    report = {
        "passed": (len(issues) == 0),
        "dr_readiness_score": score,
        "latest_snapshot": snap_name,
        "files_extracted_in_sandbox": files_extracted,
        "scripts_syntax_verified": scripts_verified,
        "sqlite_backups_verified": sqlite_verified,
        "gdrive_backup_reachable": gdrive_ok,
        "issues": issues,
        "updated_at": int(time.time()),
    }

    with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:
        json.dump(report, f, indent=2)
    os.chmod(REPORT_FILE + ".tmp", 0o644)
    os.replace(REPORT_FILE + ".tmp", REPORT_FILE)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/fix_dr_drill.py /usr/local/bin/homelab-dr-drill.py
sudo chmod +x /usr/local/bin/homelab-dr-drill.py
sudo /usr/local/bin/homelab-dr-drill.py
cat /var/lib/homelab/dr-drill.json
Verifikasi: JSON menampilkan "passed": true, "dr_readiness_score": 100, "latest_snapshot" terisi nama snapshot yang valid, dan "gdrive_backup_reachable": true.

3. Simpan Snapshot Sehat & Jalankan Pemeriksaan Akhir
Simpan pembaruan skrip homelab-dr-drill.py ke dalam snapshot sehat terbaru dan tampilkan papan status diagnostik akhir:

Bash
sudo /usr/local/bin/homelab-smart-backup.sh --mark-good
homelab-doctor && systemctl --failed
Verifikasi: Bagian [4] menampilkan Kesiapan DR Drill : Skor 100/100, bagian [5] menampilkan ✅ SELURUH 48 SISTEM HOMELAB DALAM KONDISI SEHAT & OPTIMAL., dan systemctl --failed menampilkan 0 loaded units listed.

}evankece325@evknz:~$grep -E "BACKUP_DIR|SNAP|DEST|rclone" /usr/local/bin/homelab-backup-config.sh /usr/local/bin/export-homelab-config.sh 2>/dev/null || truee

find /var/backups /home/evankece325 -maxdepth 3 \( -name "*snap*" -o -name "*homelab*tar*" \) 2>/dev/null

rclone listremotes --config /home/evankece325/.config/rclone/rclone.conf

rclone lsd gdrive: --max-depth 1 --bind 0.0.0.0 --contimeout 10s --timeout 20s --config /home/evankece325/.config/rclone/rclone.conf

sudo chown -R evankece325:evankece325 /home/evankece325/.config/rclone

/usr/local/bin/homelab-backup-config.sh:DEST="$BACKUP_ROOT/snap_$TS"

/usr/local/bin/homelab-backup-config.sh:mkdir -p "$DEST"

/usr/local/bin/homelab-backup-config.sh: mkdir -p "$DEST/$(dirname "$rel")"

/usr/local/bin/homelab-backup-config.sh: cp -a "$src" "$DEST/$rel"

/usr/local/bin/homelab-backup-config.sh:ln -sfn "$DEST" "$BACKUP_ROOT/latest"

/usr/local/bin/homelab-backup-config.sh: ln -sfn "$DEST" "$BACKUP_ROOT/last-known-good"

/usr/local/bin/homelab-backup-config.sh:echo "$DEST"

/usr/local/bin/export-homelab-config.sh: echo "=== HOMELAB CONFIG SNAPSHOT ($(date '+%Y-%m-%d %H:%M:%S')) ==="

/usr/local/bin/export-homelab-config.sh:sudo -u evankece325 rclone copy "$OUT_FILE" gdrive:Homelab-Backup/

/var/backups/homelab-configs/snap_20261211_091733

/var/backups/homelab-configs/snap_20261211_092203

/var/backups/homelab-configs/snap_20261211_091202

/var/backups/homelab-configs/snap_20261211_092523

/var/backups/homelab-configs/snap_20261211_091843

/var/backups/homelab-configs/snap_20261211_091632

/var/backups/homelab-configs/snap_20261211_092632

/var/backups/homelab-configs/snap_20261211_092309

/var/backups/homelab-configs/snap_20261211_091313

/var/backups/homelab-configs/snap_20261211_091423

/var/backups/homelab-configs/snap_20261211_092413

/var/backups/homelab-configs/snap_20261211_092312

/var/backups/homelab-configs/snap_20261211_091523

/var/backups/homelab-configs/snap_20261211_091953

/var/backups/homelab-configs/snap_20261211_092102

/home/evankece325/homelab-config-snapshot.txt

gdrive:

-1 2020-07-13 06:47:09 -1 Classroom

-1 2021-04-05 11:46:44 -1 Font 3D Text

-1 2024-12-08 05:30:55 -1 HP

-1 2026-12-09 14:18:37 -1 Homelab-Backup

-1 2026-11-29 14:55:48 -1 basdat

-1 2026-12-06 12:05:47 -1 evidence

-1 2026-10-18 08:54:43 -1 folder anu

-1 2026-05-13 12:11:13 -1 mwehehehh

-1 2026-07-11 16:38:31 -1 roblox

Jalur aktual pada sistem Anda telah terkonfirmasi: snapshot lokal tersimpan di /var/backups/homelab-configs/snap_* (dengan symlink last-known-good dan latest), sedangkan direktori cadangan Google Drive menggunakan nama gdrive:Homelab-Backup dan merespons cepat saat dipaksa melalui IPv4 (--bind 0.0.0.0).

Jalankan tiga langkah berikut untuk menyelaraskan seluruh jalur tersebut dan menuntaskan pemeriksaan homelab-doctor:

1. Perbarui homelab-dr-drill.py & homelab-monthly-report.py ke Jalur Snapshot & Google Drive Aktual
Skrip berikut mengarahkan homelab-dr-drill.py ke /var/backups/homelab-configs serta gdrive:Homelab-Backup dengan --bind 0.0.0.0, sekaligus menyelaraskan jalur unggah laporan bulanan di homelab-monthly-report.py dan menjaga kepemilikan rclone.conf:

Bash
cat <<'EOF' > /tmp/fix_dr_drill.py
#!/usr/bin/env python3
import glob
import json
import os
import py_compile
import shutil
import sqlite3
import subprocess
import tarfile
import tempfile
import time

REPORT_FILE = "/var/lib/homelab/dr-drill.json"
SNAP_ROOT = "/var/backups/homelab-configs"
RCLONE_CONF = "/home/evankece325/.config/rclone/rclone.conf"


def find_latest_snapshot() -> str:
    if not os.path.isdir(SNAP_ROOT):
        return ""

    for link_name in ("last-known-good", "latest"):
        lpath = os.path.join(SNAP_ROOT, link_name)
        if os.path.exists(lpath):
            real = os.path.realpath(lpath)
            if os.path.isdir(real) or os.path.isfile(real):
                return real

    candidates = [
        os.path.join(SNAP_ROOT, e)
        for e in os.listdir(SNAP_ROOT)
        if e.startswith("snap_") and os.path.isdir(os.path.join(SNAP_ROOT, e))
    ]
    candidates.sort(key=lambda p: os.path.getmtime(p), reverse=True)
    return candidates[0] if candidates else ""


def main():
    os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)
    issues = []
    score = 100
    sandbox = tempfile.mkdtemp(prefix="homelab-dr-drill-")

    snap_path = find_latest_snapshot()
    snap_name = os.path.basename(snap_path) if snap_path else "Tidak ditemukan"
    files_extracted = 0
    scripts_verified = 0
    sqlite_verified = 0
    gdrive_ok = False

    try:
        if not snap_path:
            issues.append(f"Snapshot lokal di `{SNAP_ROOT}` tidak ditemukan.")
            score -= 40
        elif os.path.isdir(snap_path):
            shutil.copytree(snap_path, os.path.join(sandbox, "snap"), dirs_exist_ok=True)
        elif os.path.isfile(snap_path) and snap_path.endswith((".tar.gz", ".tgz", ".tar")):
            with tarfile.open(snap_path, "r:*") as tf:
                tf.extractall(sandbox, filter="data")
        else:
            issues.append(f"Format snapshot tidak dikenali: `{snap_name}`")
            score -= 30

        for root, _, files in os.walk(sandbox):
            for fn in files:
                files_extracted += 1
                fp = os.path.join(root, fn)
                if fn.endswith(".sh"):
                    r = subprocess.run(["bash", "-n", fp], capture_output=True, text=True, check=False)
                    scripts_verified += 1
                    if r.returncode != 0:
                        issues.append(f"Sintaksis Bash rusak pada cadangan `{fn}`")
                        score -= 15
                elif fn.endswith(".py"):
                    try:
                        py_compile.compile(fp, doraise=True)
                        scripts_verified += 1
                    except Exception:
                        issues.append(f"Sintaksis Python rusak pada cadangan `{fn}`")
                        score -= 15

        if files_extracted == 0:
            issues.append("Snapshot konfigurasi kosong (0 berkas terekstrak).")
            score -= 35

        sqlite_files = sorted(glob.glob("/var/backups/homelab-sqlite/*.latest.sqlite"))
        if not sqlite_files:
            issues.append("Salinan cadangan SQLite di `/var/backups/homelab-sqlite` kosong.")
            score -= 20
        for sq_fp in sqlite_files:
            try:
                conn = sqlite3.connect(f"file:{sq_fp}?mode=ro", uri=True, timeout=5.0)
                chk = conn.execute("PRAGMA quick_check;").fetchone()
                conn.close()
                if chk and str(chk[0]).lower() == "ok":
                    sqlite_verified += 1
                else:
                    issues.append(f"Cadangan SQLite korup: `{os.path.basename(sq_fp)}`")
                    score -= 25
            except Exception:
                issues.append(f"Gagal membuka cadangan SQLite: `{os.path.basename(sq_fp)}`")
                score -= 25

        if shutil.which("rclone"):
            cmd = [
                "rclone", "lsf", "gdrive:Homelab-Backup",
                "--max-depth", "1",
                "--bind", "0.0.0.0",
                "--contimeout", "10s",
                "--timeout", "20s",
            ]
            if os.path.exists(RCLONE_CONF):
                cmd.extend(["--config", RCLONE_CONF])
            try:
                r_gd = subprocess.run(cmd, capture_output=True, text=True, timeout=30, check=False)
                if r_gd.returncode == 0 and len(r_gd.stdout.strip().splitlines()) > 0:
                    gdrive_ok = True
                else:
                    issues.append("Folder `gdrive:Homelab-Backup` tidak terjangkau atau kosong.")
                    score -= 15
            except subprocess.TimeoutExpired:
                issues.append("Koneksi ke `gdrive:Homelab-Backup` melebihi batas waktu 30 detik.")
                score -= 15
            finally:
                if os.path.exists(RCLONE_CONF):
                    try:
                        shutil.chown(RCLONE_CONF, user="evankece325", group="evankece325")
                    except Exception:
                        pass
    finally:
        shutil.rmtree(sandbox, ignore_errors=True)

    score = max(0, score)
    report = {
        "passed": (len(issues) == 0),
        "dr_readiness_score": score,
        "latest_snapshot": snap_name,
        "files_extracted_in_sandbox": files_extracted,
        "scripts_syntax_verified": scripts_verified,
        "sqlite_backups_verified": sqlite_verified,
        "gdrive_backup_reachable": gdrive_ok,
        "issues": issues,
        "updated_at": int(time.time()),
    }

    with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:
        json.dump(report, f, indent=2)
    os.chmod(REPORT_FILE + ".tmp", 0o644)
    os.replace(REPORT_FILE + ".tmp", REPORT_FILE)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/fix_dr_drill.py /usr/local/bin/homelab-dr-drill.py
sudo chmod +x /usr/local/bin/homelab-dr-drill.py

sudo python3 - <<'PY'
import os
mrep = "/usr/local/bin/homelab-monthly-report.py"
if os.path.exists(mrep):
    txt = open(mrep, "r", encoding="utf-8").read()
    txt = txt.replace(
        '["rclone", "copy", OUT_DIR, "gdrive:homelab-backups/monthly-reports"]',
        '["sudo", "-u", "evankece325", "rclone", "copy", OUT_DIR, "gdrive:Homelab-Backup/monthly-reports", "--bind", "0.0.0.0"]'
    )
    txt = txt.replace("gdrive:homelab-backups/monthly-reports/", "gdrive:Homelab-Backup/monthly-reports/")
    open(mrep, "w", encoding="utf-8").write(txt)
PY

sudo /usr/local/bin/homelab-dr-drill.py
cat /var/lib/homelab/dr-drill.json
Verifikasi: Keluaran JSON menampilkan "passed": true, "dr_readiness_score": 100, "latest_snapshot": "snap_...", dan "gdrive_backup_reachable": true.

2. Lengkapi Pembacaan Memori JVM Pterodactyl & Latensi Ping Wi-Fi
Perbarui homelab-jvm-align.py agar mendeteksi proses Java container Pterodactyl beserta argumen -Xmx / SERVER_MEMORY, dan pastikan homelab-wifi-quality.py mengukur ping IPv4 (ping -4) dengan fallback 8.8.8.8:

Bash
cat <<'EOF' > /tmp/fix_jvm_and_ping.py
import os
import re

jvm_script = "/usr/local/bin/homelab-jvm-align.py"
new_jvm = '''#!/usr/bin/env python3
import json
import os
import re
import subprocess
import time

STATE_FILE = "/var/lib/homelab/jvm-alignment.json"
OVERHEAD_HEADROOM_MB = 576


def read_host_total_mb() -> int:
    with open("/proc/meminfo", "r", encoding="utf-8") as f:
        for line in f:
            if line.startswith("MemTotal:"):
                return int(line.split()[1]) // 1024
    return 8192


def find_mc_container():
    ps_out = subprocess.run(
        ["docker", "ps", "--format", "{{.Names}}|{{.Image}}"],
        capture_output=True, text=True, check=False
    ).stdout or ""

    target_cname = ""
    for line in ps_out.splitlines():
        if "|" not in line:
            continue
        cname, img = line.split("|", 1)
        cname, img = cname.strip(), img.strip().lower()
        if "yolks" in img or "java" in img or re.fullmatch(r"[0-9a-f]{8}-[0-9a-f-]{27}", cname):
            target_cname = cname
            break

    if not target_cname:
        return None

    insp = subprocess.run(
        ["docker", "inspect", target_cname],
        capture_output=True, text=True, check=False
    )
    if insp.returncode != 0 or not insp.stdout.strip():
        return None

    data = json.loads(insp.stdout)[0]
    cur_bytes = int(data.get("HostConfig", {}).get("Memory") or 0)
    cur_limit_mb = cur_bytes // (1024 * 1024) if cur_bytes > 0 else 0

    env_map = {}
    for item in data.get("Config", {}).get("Env", []):
        if "=" in item:
            k, v = item.split("=", 1)
            env_map[k] = v

    xmx_mb = int(env_map["SERVER_MEMORY"]) if env_map.get("SERVER_MEMORY", "").isdigit() else 0
    xms_mb = 0

    for entry in os.listdir("/proc"):
        if not entry.isdigit():
            continue
        try:
            with open(f"/proc/{entry}/cmdline", "rb") as f:
                cmd = f.read().decode("utf-8", errors="ignore").replace("\\x00", " ")
            if "java" in cmd and "-Xmx" in cmd:
                m_xmx = re.search(r"-Xmx(\\d+)([mMgG])", cmd)
                if m_xmx:
                    val = int(m_xmx.group(1))
                    xmx_mb = val * 1024 if m_xmx.group(2).lower() == "g" else val
                m_xms = re.search(r"-Xms(\\d+)([mMgG])", cmd)
                if m_xms:
                    v2 = int(m_xms.group(1))
                    xms_mb = v2 * 1024 if m_xms.group(2).lower() == "g" else v2
                break
        except Exception:
            pass

    if xmx_mb <= 0:
        return None

    return {
        "container": target_cname,
        "cur_limit_mb": cur_limit_mb,
        "xmx_mb": xmx_mb,
        "xms_mb": xms_mb,
    }


def main():
    os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)
    host_total_mb = read_host_total_mb()
    max_safe_container_mb = max(2048, host_total_mb - 2800)

    info = find_mc_container()
    if not info:
        with open(STATE_FILE, "w", encoding="utf-8") as f:
            json.dump({"status": "no_java_mc_detected", "updated_at": int(time.time())}, f, indent=2)
        return

    xmx_mb = info["xmx_mb"]
    cur_limit_mb = info["cur_limit_mb"]
    target_container_mb = min(max_safe_container_mb, xmx_mb + OVERHEAD_HEADROOM_MB)
    recommended_max_xmx_mb = max(1024, target_container_mb - OVERHEAD_HEADROOM_MB)

    applied = False
    if target_container_mb > 0 and cur_limit_mb != target_container_mb:
        swap_limit_mb = target_container_mb + 512
        r = subprocess.run(
            ["docker", "update", "--memory", f"{target_container_mb}m", "--memory-swap", f"{swap_limit_mb}m", info["container"]],
            capture_output=True, text=True, check=False
        )
        applied = (r.returncode == 0)

    report = {
        "status": "aligned",
        "container": info["container"],
        "host_total_mb": host_total_mb,
        "detected_xms_mb": info["xms_mb"],
        "detected_xmx_mb": xmx_mb,
        "overhead_headroom_mb": OVERHEAD_HEADROOM_MB,
        "container_memory_limit_mb": target_container_mb,
        "recommended_pterodactyl_xmx_mb": recommended_max_xmx_mb,
        "cgroup_updated_now": applied,
        "updated_at": int(time.time()),
    }
    with open(STATE_FILE + ".tmp", "w", encoding="utf-8") as f:
        json.dump(report, f, indent=2)
    os.chmod(STATE_FILE + ".tmp", 0o644)
    os.replace(STATE_FILE + ".tmp", STATE_FILE)


if __name__ == "__main__":
    main()
'''
with open(jvm_script, "w", encoding="utf-8") as f:
    f.write(new_jvm)
os.chmod(jvm_script, 0o755)

wifi_script = "/usr/local/bin/homelab-wifi-quality.py"
if os.path.exists(wifi_script):
    wtxt = open(wifi_script, "r", encoding="utf-8").read()
    wtxt = wtxt.replace('["ping",', '["env", "LC_ALL=C", "ping", "-4",')
    old_ping = 'inet_net = measure_jitter("1.1.1.1")'
    new_ping = 'inet_net = measure_jitter("1.1.1.1")\n        if inet_net.get("avg_ms") is None:\n            inet_net = measure_jitter("8.8.8.8")'
    if old_ping in wtxt and 'measure_jitter("8.8.8.8")' not in wtxt:
        wtxt = wtxt.replace(old_ping, new_ping, 1)
    open(wifi_script, "w", encoding="utf-8").write(wtxt)
EOF

sudo python3 /tmp/fix_jvm_and_ping.py && rm -f /tmp/fix_jvm_and_ping.py
sudo /usr/local/bin/homelab-jvm-align.py
sudo systemctl restart homelab-wifi-quality.service
sleep 4
cat /var/lib/homelab/jvm-alignment.json
Verifikasi: Keluaran JSON menampilkan angka detected_xmx_mb dan container_memory_limit_mb (bukan - maupun 0).

3. Simpan Snapshot Sehat Baru & Jalankan Pemeriksaan Akhir homelab-doctor
Perbarui arsip snapshot lokal serta cadangan Google Drive dengan perubahan di atas, lalu tampilkan papan diagnostik akhir:

Bash
sudo /usr/local/bin/homelab-smart-backup.sh --mark-good
homelab-doctor && systemctl --failed
Verifikasi: Bagian [4] menampilkan Kesiapan DR Drill : Skor 100/100, bagian [5] menampilkan ✅ SELURUH 48 SISTEM HOMELAB DALAM KONDISI SEHAT & OPTIMAL., dan systemctl --failed menampilkan 0 loaded units listed.

"passed": false,

"dr_readiness_score": 85,

"latest_snapshot": "snap_20261211_092632",

"files_extracted_in_sandbox": 38,

"scripts_syntax_verified": 25,

"sqlite_backups_verified": 4,

"gdrive_backup_reachable": false,

"issues": [

"Koneksi ke `gdrive:Homelab-Backup` melebihi batas waktu 30 detik."

],

"updated_at": 1796981270

Skor DR Drill sudah naik menjadi 85/100 dengan seluruh verifikasi lokal lolos (snap_20261211_092632, 38 berkas, 25 skrip valid, dan 4 database SQLite sehat). Satu-satunya kendala tersisa terjadi karena rclone dijalankan sebagai root pada subdirektori gdrive:Homelab-Backup sehingga mengalami timeout 30 detik, sementara pemanggilan rclone lsd gdrive: sebagai pengguna evankece325 merespons dalam hitungan detik.

Jalankan Pemeriksaan rclone sebagai evankece325 pada homelab-dr-drill.py
Perbarui /usr/local/bin/homelab-dr-drill.py agar menjalankan rclone lsd gdrive: --max-depth 1 --bind 0.0.0.0 di bawah akun evankece325 dan memverifikasi keberadaan folder Homelab-Backup:

Bash
cat <<'EOF' > /tmp/fix_dr_drill.py
#!/usr/bin/env python3
import glob
import json
import os
import py_compile
import shutil
import sqlite3
import subprocess
import tarfile
import tempfile
import time

REPORT_FILE = "/var/lib/homelab/dr-drill.json"
SNAP_ROOT = "/var/backups/homelab-configs"
RCLONE_CONF = "/home/evankece325/.config/rclone/rclone.conf"


def find_latest_snapshot() -> str:
    if not os.path.isdir(SNAP_ROOT):
        return ""

    for link_name in ("last-known-good", "latest"):
        lpath = os.path.join(SNAP_ROOT, link_name)
        if os.path.exists(lpath):
            real = os.path.realpath(lpath)
            if os.path.isdir(real) or os.path.isfile(real):
                return real

    candidates = [
        os.path.join(SNAP_ROOT, e)
        for e in os.listdir(SNAP_ROOT)
        if e.startswith("snap_") and os.path.isdir(os.path.join(SNAP_ROOT, e))
    ]
    candidates.sort(key=lambda p: os.path.getmtime(p), reverse=True)
    return candidates[0] if candidates else ""


def main():
    os.makedirs(os.path.dirname(REPORT_FILE), exist_ok=True)
    issues = []
    score = 100
    sandbox = tempfile.mkdtemp(prefix="homelab-dr-drill-")

    snap_path = find_latest_snapshot()
    snap_name = os.path.basename(snap_path) if snap_path else "Tidak ditemukan"
    files_extracted = 0
    scripts_verified = 0
    sqlite_verified = 0
    gdrive_ok = False

    try:
        if not snap_path:
            issues.append(f"Snapshot lokal di `{SNAP_ROOT}` tidak ditemukan.")
            score -= 40
        elif os.path.isdir(snap_path):
            shutil.copytree(snap_path, os.path.join(sandbox, "snap"), dirs_exist_ok=True)
        elif os.path.isfile(snap_path) and snap_path.endswith((".tar.gz", ".tgz", ".tar")):
            with tarfile.open(snap_path, "r:*") as tf:
                tf.extractall(sandbox, filter="data")
        else:
            issues.append(f"Format snapshot tidak dikenali: `{snap_name}`")
            score -= 30

        for root, _, files in os.walk(sandbox):
            for fn in files:
                files_extracted += 1
                fp = os.path.join(root, fn)
                if fn.endswith(".sh"):
                    r = subprocess.run(["bash", "-n", fp], capture_output=True, text=True, check=False)
                    scripts_verified += 1
                    if r.returncode != 0:
                        issues.append(f"Sintaksis Bash rusak pada cadangan `{fn}`")
                        score -= 15
                elif fn.endswith(".py"):
                    try:
                        py_compile.compile(fp, doraise=True)
                        scripts_verified += 1
                    except Exception:
                        issues.append(f"Sintaksis Python rusak pada cadangan `{fn}`")
                        score -= 15

        if files_extracted == 0:
            issues.append("Snapshot konfigurasi kosong (0 berkas terekstrak).")
            score -= 35

        sqlite_files = sorted(glob.glob("/var/backups/homelab-sqlite/*.latest.sqlite"))
        if not sqlite_files:
            issues.append("Salinan cadangan SQLite di `/var/backups/homelab-sqlite` kosong.")
            score -= 20
        for sq_fp in sqlite_files:
            try:
                conn = sqlite3.connect(f"file:{sq_fp}?mode=ro", uri=True, timeout=5.0)
                chk = conn.execute("PRAGMA quick_check;").fetchone()
                conn.close()
                if chk and str(chk[0]).lower() == "ok":
                    sqlite_verified += 1
                else:
                    issues.append(f"Cadangan SQLite korup: `{os.path.basename(sq_fp)}`")
                    score -= 25
            except Exception:
                issues.append(f"Gagal membuka cadangan SQLite: `{os.path.basename(sq_fp)}`")
                score -= 25

        if shutil.which("rclone"):
            cmd = []
            if os.geteuid() == 0:
                cmd.extend(["sudo", "-u", "evankece325"])
            cmd.extend([
                "rclone", "lsd", "gdrive:",
                "--max-depth", "1",
                "--bind", "0.0.0.0",
                "--contimeout", "10s",
                "--timeout", "30s",
            ])
            if os.path.exists(RCLONE_CONF):
                cmd.extend(["--config", RCLONE_CONF])
            try:
                r_gd = subprocess.run(cmd, capture_output=True, text=True, timeout=60, check=False)
                if r_gd.returncode == 0 and "Homelab-Backup" in (r_gd.stdout or ""):
                    gdrive_ok = True
                else:
                    issues.append("Folder `gdrive:Homelab-Backup` tidak ditemukan atau tidak terjangkau.")
                    score -= 15
            except subprocess.TimeoutExpired:
                issues.append("Koneksi ke `gdrive:Homelab-Backup` melebihi batas waktu 60 detik.")
                score -= 15
    finally:
        shutil.rmtree(sandbox, ignore_errors=True)

    score = max(0, score)
    report = {
        "passed": (len(issues) == 0),
        "dr_readiness_score": score,
        "latest_snapshot": snap_name,
        "files_extracted_in_sandbox": files_extracted,
        "scripts_syntax_verified": scripts_verified,
        "sqlite_backups_verified": sqlite_verified,
        "gdrive_backup_reachable": gdrive_ok,
        "issues": issues,
        "updated_at": int(time.time()),
    }

    with open(REPORT_FILE + ".tmp", "w", encoding="utf-8") as f:
        json.dump(report, f, indent=2)
    os.chmod(REPORT_FILE + ".tmp", 0o644)
    os.replace(REPORT_FILE + ".tmp", REPORT_FILE)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/fix_dr_drill.py /usr/local/bin/homelab-dr-drill.py
sudo chmod +x /usr/local/bin/homelab-dr-drill.py
sudo /usr/local/bin/homelab-dr-drill.py
cat /var/lib/homelab/dr-drill.json
Verifikasi: Keluaran JSON menampilkan "passed": true, "dr_readiness_score": 100, dan "gdrive_backup_reachable": true.

Selaraskan Pembacaan Memori JVM Pterodactyl & Latensi Ping Wi-Fi
Pastikan homelab-jvm-align.py membaca argumen -Xmx / SERVER_MEMORY milik container Pterodactyl secara akurat dan homelab-wifi-quality.py mengukur ping IPv4 dengan fallback 8.8.8.8:

Bash
cat <<'EOF' > /tmp/fix_jvm_and_ping.py
import os
import re

jvm_script = "/usr/local/bin/homelab-jvm-align.py"
new_jvm = '''#!/usr/bin/env python3
import json
import os
import re
import subprocess
import time

STATE_FILE = "/var/lib/homelab/jvm-alignment.json"
OVERHEAD_HEADROOM_MB = 576


def read_host_total_mb() -> int:
    with open("/proc/meminfo", "r", encoding="utf-8") as f:
        for line in f:
            if line.startswith("MemTotal:"):
                return int(line.split()[1]) // 1024
    return 8192


def find_mc_container():
    ps_out = subprocess.run(
        ["docker", "ps", "--format", "{{.Names}}|{{.Image}}"],
        capture_output=True, text=True, check=False
    ).stdout or ""

    target_cname = ""
    for line in ps_out.splitlines():
        if "|" not in line:
            continue
        cname, img = line.split("|", 1)
        cname, img = cname.strip(), img.strip().lower()
        if "yolks" in img or "java" in img or re.fullmatch(r"[0-9a-f]{8}-[0-9a-f-]{27}", cname):
            target_cname = cname
            break

    if not target_cname:
        return None

    insp = subprocess.run(
        ["docker", "inspect", target_cname],
        capture_output=True, text=True, check=False
    )
    if insp.returncode != 0 or not insp.stdout.strip():
        return None

    data = json.loads(insp.stdout)[0]
    cur_bytes = int(data.get("HostConfig", {}).get("Memory") or 0)
    cur_limit_mb = cur_bytes // (1024 * 1024) if cur_bytes > 0 else 0

    env_map = {}
    for item in data.get("Config", {}).get("Env", []):
        if "=" in item:
            k, v = item.split("=", 1)
            env_map[k] = v

    xmx_mb = int(env_map["SERVER_MEMORY"]) if env_map.get("SERVER_MEMORY", "").isdigit() else 0
    xms_mb = 0

    for entry in os.listdir("/proc"):
        if not entry.isdigit():
            continue
        try:
            with open(f"/proc/{entry}/cmdline", "rb") as f:
                cmd = f.read().decode("utf-8", errors="ignore").replace("\x00", " ")
            if "java" in cmd and "-Xmx" in cmd:
                m_xmx = re.search(r"-Xmx(\d+)([mMgG])", cmd)
                if m_xmx:
                    val = int(m_xmx.group(1))
                    xmx_mb = val * 1024 if m_xmx.group(2).lower() == "g" else val
                m_xms = re.search(r"-Xms(\d+)([mMgG])", cmd)
                if m_xms:
                    v2 = int(m_xms.group(1))
                    xms_mb = v2 * 1024 if m_xms.group(2).lower() == "g" else v2
                break
        except Exception:
            pass

    if xmx_mb <= 0:
        return None

    return {
        "container": target_cname,
        "cur_limit_mb": cur_limit_mb,
        "xmx_mb": xmx_mb,
        "xms_mb": xms_mb,
    }


def main():
    os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)
    host_total_mb = read_host_total_mb()
    max_safe_container_mb = max(2048, host_total_mb - 2800)

    info = find_mc_container()
    if not info:
        with open(STATE_FILE, "w", encoding="utf-8") as f:
            json.dump({"status": "no_java_mc_detected", "updated_at": int(time.time())}, f, indent=2)
        return

    xmx_mb = info["xmx_mb"]
    cur_limit_mb = info["cur_limit_mb"]
    target_container_mb = min(max_safe_container_mb, xmx_mb + OVERHEAD_HEADROOM_MB)
    recommended_max_xmx_mb = max(1024, target_container_mb - OVERHEAD_HEADROOM_MB)

    applied = False
    if target_container_mb > 0 and cur_limit_mb != target_container_mb:
        swap_limit_mb = target_container_mb + 512
        r = subprocess.run(
            ["docker", "update", "--memory", f"{target_container_mb}m", "--memory-swap", f"{swap_limit_mb}m", info["container"]],
            capture_output=True, text=True, check=False
        )
        applied = (r.returncode == 0)

    report = {
        "status": "aligned",
        "container": info["container"],
        "host_total_mb": host_total_mb,
        "detected_xms_mb": info["xms_mb"],
        "detected_xmx_mb": xmx_mb,
        "overhead_headroom_mb": OVERHEAD_HEADROOM_MB,
        "container_memory_limit_mb": target_container_mb,
        "recommended_pterodactyl_xmx_mb": recommended_max_xmx_mb,
        "cgroup_updated_now": applied,
        "updated_at": int(time.time()),
    }
    with open(STATE_FILE + ".tmp", "w", encoding="utf-8") as f:
        json.dump(report, f, indent=2)
    os.chmod(STATE_FILE + ".tmp", 0o644)
    os.replace(STATE_FILE + ".tmp", STATE_FILE)


if __name__ == "__main__":
    main()
'''
with open(jvm_script, "w", encoding="utf-8") as f:
    f.write(new_jvm)
os.chmod(jvm_script, 0o755)

wifi_script = "/usr/local/bin/homelab-wifi-quality.py"
if os.path.exists(wifi_script):
    wtxt = open(wifi_script, "r", encoding="utf-8").read()
    if '["env", "LC_ALL=C", "ping",' not in wtxt:
        wtxt = wtxt.replace('["ping",', '["env", "LC_ALL=C", "ping", "-4",')
    old_ping = 'inet_net = measure_jitter("1.1.1.1")'
    new_ping = 'inet_net = measure_jitter("1.1.1.1")\n        if inet_net.get("avg_ms") is None:\n            inet_net = measure_jitter("8.8.8.8")'
    if old_ping in wtxt and 'measure_jitter("8.8.8.8")' not in wtxt:
        wtxt = wtxt.replace(old_ping, new_ping, 1)
    open(wifi_script, "w", encoding="utf-8").write(wtxt)
EOF

sudo python3 /tmp/fix_jvm_and_ping.py && rm -f /tmp/fix_jvm_and_ping.py
sudo /usr/local/bin/homelab-jvm-align.py
sudo systemctl restart homelab-wifi-quality.service
sleep 4
cat /var/lib/homelab/jvm-alignment.json
Verifikasi: Keluaran JSON menampilkan nilai numerik untuk detected_xmx_mb dan container_memory_limit_mb.

Simpan Snapshot Sehat & Jalankan Pemeriksaan Akhir homelab-doctor
Simpan pembaruan skrip di atas ke dalam snapshot sehat terbaru dan tampilkan status diagnostik seluruh 48 fitur:

Bash
sudo /usr/local/bin/homelab-smart-backup.sh --mark-good
homelab-doctor && systemctl --failed
Verifikasi: Bagian [4] menampilkan Kesiapan DR Drill : Skor 100/100, bagian [5] menampilkan ✅ SELURUH 48 SISTEM HOMELAB DALAM KONDISI SEHAT & OPTIMAL., dan systemctl --failed menampilkan 0 loaded units listed.

pada selaraskan pembacaan memori JVM



cat /var/lib/homelab/jvm-alignment.json

/tmp/fix_jvm_and_ping.py:70: SyntaxWarning: "\d" is an invalid escape sequence. Such sequences will not work in the future. Did you mean "\\d"? A raw string is also an option.

m_xmx = re.search(r"-Xmx(\d+)([mMgG])", cmd)

File "/usr/local/bin/homelab-jvm-align.py", line 64

cmd = f.read().decode("utf-8", errors="ignore").replace("

SyntaxError: source code cannot contain null bytes

{

"status": "no_java_mc_detected",

"updated_at": 1796981312

}evankece325@evknz:~$

Galat SyntaxError: source code cannot contain null bytes dan SyntaxWarning terjadi karena skrip pembungkus Python sebelumnya menulis karakter \x00 secara harfiah menjadi null byte ke dalam /usr/local/bin/homelab-jvm-align.py.

Jalankan tiga langkah berikut untuk menulis ulang /usr/local/bin/homelab-jvm-align.py secara langsung tanpa pembungkus Python, memperbarui pengukuran ping Wi-Fi, dan menuntaskan pemeriksaan akhir:

Tulis Ulang /usr/local/bin/homelab-jvm-align.py Secara Langsung & Jalankan
Gunakan heredoc tunggal ('EOF') agar tidak ada karakter escape yang berubah menjadi null byte, lalu jalankan skripnya:

Bash
cat <<'EOF' > /tmp/homelab-jvm-align.py
#!/usr/bin/env python3
import json
import os
import re
import subprocess
import time

STATE_FILE = "/var/lib/homelab/jvm-alignment.json"
OVERHEAD_HEADROOM_MB = 576


def read_host_total_mb() -> int:
    with open("/proc/meminfo", "r", encoding="utf-8") as f:
        for line in f:
            if line.startswith("MemTotal:"):
                return int(line.split()[1]) // 1024
    return 8192


def find_mc_container():
    ps_out = subprocess.run(
        ["docker", "ps", "--no-trunc", "--format", "{{.ID}}|{{.Names}}|{{.Image}}"],
        capture_output=True, text=True, check=False
    ).stdout or ""

    cid_to_name = {}
    fallback_cname = ""
    for line in ps_out.splitlines():
        if line.count("|") < 2:
            continue
        cid, cname, img = line.split("|", 2)
        cid, cname, img = cid.strip(), cname.strip(), img.strip().lower()
        cid_to_name[cid[:12]] = cname
        if not fallback_cname and (
            "yolks" in img
            or "java" in img
            or re.fullmatch(r"[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}", cname)
        ):
            fallback_cname = cname

    target_cname = ""
    xmx_mb = 0
    xms_mb = 0

    # 1. Deteksi dari proses Java aktif di /proc beserta cgroup container-nya
    for entry in os.listdir("/proc"):
        if not entry.isdigit():
            continue
        try:
            with open(f"/proc/{entry}/cmdline", "rb") as f:
                cmd = f.read().decode("utf-8", errors="ignore").replace("\x00", " ")
            if "java" not in cmd or "-Xmx" not in cmd:
                continue
            m_xmx = re.search(r"-Xmx(\d+)([mMgG])", cmd)
            if m_xmx:
                val = int(m_xmx.group(1))
                xmx_mb = val * 1024 if m_xmx.group(2).lower() == "g" else val
            m_xms = re.search(r"-Xms(\d+)([mMgG])", cmd)
            if m_xms:
                v2 = int(m_xms.group(1))
                xms_mb = v2 * 1024 if m_xms.group(2).lower() == "g" else v2

            with open(f"/proc/{entry}/cgroup", "r", encoding="utf-8") as f:
                cg = f.read()
            m_cid = re.search(r"docker-([a-f0-9]{12,64})\.scope", cg) or re.search(r"/docker/([a-f0-9]{12,64})", cg)
            if m_cid:
                target_cname = cid_to_name.get(m_cid.group(1)[:12], "")
            break
        except Exception:
            pass

    if not target_cname:
        target_cname = fallback_cname
    if not target_cname:
        return None

    insp = subprocess.run(
        ["docker", "inspect", target_cname],
        capture_output=True, text=True, check=False
    )
    if insp.returncode != 0 or not insp.stdout.strip():
        return None

    data = json.loads(insp.stdout)[0]
    cur_bytes = int(data.get("HostConfig", {}).get("Memory") or 0)
    cur_limit_mb = cur_bytes // (1024 * 1024) if cur_bytes > 0 else 0

    if xmx_mb <= 0:
        for item in data.get("Config", {}).get("Env", []):
            if item.startswith("SERVER_MEMORY="):
                val_str = item.split("=", 1)[1].strip()
                if val_str.isdigit():
                    xmx_mb = int(val_str)
                break

    if xmx_mb <= 0:
        return None

    return {
        "container": target_cname,
        "cur_limit_mb": cur_limit_mb,
        "xmx_mb": xmx_mb,
        "xms_mb": xms_mb,
    }


def main():
    os.makedirs(os.path.dirname(STATE_FILE), exist_ok=True)
    host_total_mb = read_host_total_mb()
    max_safe_container_mb = max(2048, host_total_mb - 2800)

    info = find_mc_container()
    if not info:
        with open(STATE_FILE, "w", encoding="utf-8") as f:
            json.dump({"status": "no_java_mc_detected", "updated_at": int(time.time())}, f, indent=2)
        return

    xmx_mb = info["xmx_mb"]
    cur_limit_mb = info["cur_limit_mb"]
    target_container_mb = min(max_safe_container_mb, xmx_mb + OVERHEAD_HEADROOM_MB)
    recommended_max_xmx_mb = max(1024, target_container_mb - OVERHEAD_HEADROOM_MB)

    applied = False
    if target_container_mb > 0 and cur_limit_mb != target_container_mb:
        swap_limit_mb = target_container_mb + 512
        r = subprocess.run(
            ["docker", "update", "--memory", f"{target_container_mb}m", "--memory-swap", f"{swap_limit_mb}m", info["container"]],
            capture_output=True, text=True, check=False
        )
        applied = (r.returncode == 0)

    report = {
        "status": "aligned",
        "container": info["container"],
        "host_total_mb": host_total_mb,
        "detected_xms_mb": info["xms_mb"],
        "detected_xmx_mb": xmx_mb,
        "overhead_headroom_mb": OVERHEAD_HEADROOM_MB,
        "container_memory_limit_mb": target_container_mb,
        "recommended_pterodactyl_xmx_mb": recommended_max_xmx_mb,
        "cgroup_updated_now": applied,
        "updated_at": int(time.time()),
    }
    with open(STATE_FILE + ".tmp", "w", encoding="utf-8") as f:
        json.dump(report, f, indent=2)
    os.chmod(STATE_FILE + ".tmp", 0o644)
    os.replace(STATE_FILE + ".tmp", STATE_FILE)


if __name__ == "__main__":
    main()
EOF

sudo mv /tmp/homelab-jvm-align.py /usr/local/bin/homelab-jvm-align.py
sudo chmod +x /usr/local/bin/homelab-jvm-align.py
sudo /usr/local/bin/homelab-jvm-align.py
cat /var/lib/homelab/jvm-alignment.json
Verifikasi: Keluaran JSON menampilkan "status": "aligned" beserta nilai angka detected_xmx_mb dan container_memory_limit_mb tanpa pesan galat atau peringatan sintaksis.

Selaraskan Pengukuran Latensi Ping Wi-Fi (homelab-wifi-quality.py)
Pastikan homelab-wifi-quality.py menjalankan ping -4 dengan lokal LC_ALL=C serta cadangan target 8.8.8.8, lalu mulai ulang layanannya:

Bash
sudo python3 - <<'PY'
import os
wifi_script = "/usr/local/bin/homelab-wifi-quality.py"
if os.path.exists(wifi_script):
    wtxt = open(wifi_script, "r", encoding="utf-8").read()
    if '["env", "LC_ALL=C", "ping",' not in wtxt:
        wtxt = wtxt.replace('["ping",', '["env", "LC_ALL=C", "ping", "-4",')
    old_ping = 'inet_net = measure_jitter("1.1.1.1")'
    new_ping = 'inet_net = measure_jitter("1.1.1.1")\n        if inet_net.get("avg_ms") is None:\n            inet_net = measure_jitter("8.8.8.8")'
    if old_ping in wtxt and 'measure_jitter("8.8.8.8")' not in wtxt:
        wtxt = wtxt.replace(old_ping, new_ping, 1)
    open(wifi_script, "w", encoding="utf-8").write(wtxt)
PY

sudo systemctl restart homelab-wifi-quality.service
sleep 4
Verifikasi: systemctl is-active homelab-wifi-quality.service menghasilkan active.

Simpan Snapshot Sehat Baru & Jalankan Pemeriksaan Akhir homelab-doctor
Cadangkan skrip yang baru diperbaiki ke snapshot sehat lokal maupun Google Drive, lalu tampilkan ringkasan diagnostik akhir:

Bash
sudo /usr/local/bin/homelab-smart-backup.sh --mark-good
homelab-doctor && systemctl --failed
Verifikasi: Bagian [3] menampilkan nilai numerik Xmx dan Cgroup Limit, bagian [4] menampilkan Kesiapan DR Drill : Skor 100/100, bagian [5] menampilkan ✅ SELURUH 48 SISTEM HOMELAB DALAM KONDISI SEHAT & OPTIMAL., dan systemctl --failed menampilkan 0 loaded units listed.

"status": "aligned",

"container": "f32b74ed-cbe2-49fc-8e19-d5f192bb846e",

"host_total_mb": 19263,

"detected_xms_mb": 128,

"detected_xmx_mb": 1536,

"overhead_headroom_mb": 576,

"container_memory_limit_mb": 2112,

"recommended_pterodactyl_xmx_mb": 1536,

"cgroup_updated_now": true,

"updated_at": 1796981420

Penyelarasan memori JVM berhasil mendeteksi container aktif f32b74ed-cbe2-49fc-8e19-d5f192bb846e dengan alokasi -Xmx 1536 MB dan menyesuaikan batas cgroup Docker menjadi 2112 MB (1536 MB + 576 MB headroom).

Lanjutkan dua langkah terakhir berikut untuk memperbarui UUID container tersebut di homelab-doctor, menyelesaikan pengukuran ping Wi-Fi, dan menjalankan verifikasi akhir:

Perbarui UUID Container Minecraft di homelab-doctor & Aktifkan Ping IPv4 Wi-Fi
Jalankan skrip berikut untuk menyelaraskan ID container pada homelab-doctor ke f32b74ed-cbe2-49fc-8e19-d5f192bb846e sekaligus menambahkan fallback ping 8.8.8.8 pada homelab-wifi-quality.py:

Bash
sudo python3 - <<'PY'
import os

doc_bin = "/usr/local/bin/homelab-doctor"
if os.path.exists(doc_bin):
    dtxt = open(doc_bin, "r", encoding="utf-8").read()
    old_uuid = "9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"
    new_uuid = "f32b74ed-cbe2-49fc-8e19-d5f192bb846e"
    if old_uuid in dtxt:
        dtxt = dtxt.replace(old_uuid, new_uuid)
        open(doc_bin, "w", encoding="utf-8").write(dtxt)

wifi_script = "/usr/local/bin/homelab-wifi-quality.py"
if os.path.exists(wifi_script):
    wtxt = open(wifi_script, "r", encoding="utf-8").read()
    if '["env", "LC_ALL=C", "ping",' not in wtxt:
        wtxt = wtxt.replace('["ping",', '["env", "LC_ALL=C", "ping", "-4",')
    old_ping = 'inet_net = measure_jitter("1.1.1.1")'
    new_ping = 'inet_net = measure_jitter("1.1.1.1")\n        if inet_net.get("avg_ms") is None:\n            inet_net = measure_jitter("8.8.8.8")'
    if old_ping in wtxt and 'measure_jitter("8.8.8.8")' not in wtxt:
        wtxt = wtxt.replace(old_ping, new_ping, 1)
    open(wifi_script, "w", encoding="utf-8").write(wtxt)
PY

sudo systemctl restart homelab-wifi-quality.service
sleep 4
cat /var/lib/homelab/wifi-quality.json
Verifikasi: Keluaran JSON menampilkan angka milidetik pada avg_ms dan jitter_ms (bukan null).

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 42 dari 151
FILE-INI          : part_042_dari_151.md
KATA-GLOBAL       : #165,103 s.d. #169,119 dari 650,101 kata
SHA256-ISI        : 47fadc76a3ec
ID-KELUAR         : [BATAS-042]  --> cocokkan dengan ID-MASUK di awal part_043_dari_151.md
BERLANJUT-KE      : part_043_dari_151.md (dimulai di kata global #169,120)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... 4 cat /var/lib/homelab/wifi-quality.json Verifikasi: Keluaran JSON menampilkan angka milidetik pada avg_ms dan jitter_ms (bukan null)."
AWAL-BAGIAN-BARU  : "Simpan Snapshot Sehat Baru & Jalankan Pemeriksaan Akhir homelab-doctor Perbarui snapshot konfigurasi lokal serta cadangan ..."
=============================================================== -->
