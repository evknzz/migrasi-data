<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 61 dari 151
FILE-INI          : part_061_dari_151.md
KATA-GLOBAL       : #241,418 s.d. #245,440 dari 650,101 kata (4,023 kata)
SHA256-ISI        : 32dc9239b6b9
ID-MASUK          : [BATAS-060]  <-- cocokkan dengan ID-KELUAR di akhir part_060_dari_151.md
TERSAMBUNG-DARI   : part_060_dari_151.md (berakhir di kata global #241,417)
AKHIR-BAGIAN-LALU : "... default="release") discord_webhook = Column(Text, nullable=True) created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc)) last_checked_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))"
AWAL-BAGIAN-INI   : "items = relationship("SnapshotItem", back_populates="snapshot", cascade="all, delete-orphan") class SnapshotItem(Base): __tablename__ = "snapshot_items" id = Column(Integer, primary_key=True, ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
    items = relationship("SnapshotItem", back_populates="snapshot", cascade="all, delete-orphan")


class SnapshotItem(Base):
    __tablename__ = "snapshot_items"

    id = Column(Integer, primary_key=True, autoincrement=True)
    snapshot_id = Column(String, ForeignKey("snapshots.id", ondelete="CASCADE"), nullable=False)
    original_filename = Column(String, nullable=False)
    stored_fallback_path = Column(String, nullable=True)
    provider = Column(String, nullable=True)
    project_id = Column(String, nullable=True)
    project_name = Column(String, nullable=False)
    icon_url = Column(String, nullable=True)
    current_version = Column(String, nullable=True)
    environment = Column(String, default="universal")
    is_dependency = Column(Boolean, default=False)
    status = Column(String, nullable=False)

    snapshot = relationship("Snapshot", back_populates="items")


async def init_db():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
EOF

cat << 'EOF' > /opt/mc-pack-updater/backend/app/services/hasher.py
import hashlib


def compute_sha1(data: bytes) -> str:
    return hashlib.sha1(data).hexdigest()


def compute_sha512(data: bytes) -> str:
    return hashlib.sha512(data).hexdigest()


def compute_curseforge_murmur2(data: bytes) -> int:
    """Menghitung Murmur2 (seed=1) sesuai spesifikasi fingerprint CurseForge."""
    filtered = bytes(b for b in data if b not in (9, 10, 13, 32))
    length = len(filtered)
    seed = 1
    m = 0x5BD1E995
    r = 24
    h = (seed ^ length) & 0xFFFFFFFF

    idx = 0
    while length >= 4:
        k = (
            filtered[idx]
            | (filtered[idx + 1] << 8)
            | (filtered[idx + 2] << 16)
            | (filtered[idx + 3] << 24)
        ) & 0xFFFFFFFF
        k = (k * m) & 0xFFFFFFFF
        k ^= k >> r
        k = (k * m) & 0xFFFFFFFF

        h = (h * m) & 0xFFFFFFFF
        h ^= k
        idx += 4
        length -= 4

    if length == 3:
        h ^= filtered[idx + 2] << 16
    if length >= 2:
        h ^= filtered[idx + 1] << 8
    if length >= 1:
        h ^= filtered[idx]
        h = (h * m) & 0xFFFFFFFF

    h ^= h >> 13
    h = (h * m) & 0xFFFFFFFF
    h ^= h >> 15
    return h & 0xFFFFFFFF
EOF
Buat pembaca arsip .zip/.rar dan inspeksi metadata .jar (services/archive_reader.py):

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/app/services/archive_reader.py
import io
import json
import os
import re
import shutil
import subprocess
import tempfile
import tomllib
import zipfile
from collections import Counter
from pathlib import Path
import yaml

from .hasher import compute_curseforge_murmur2, compute_sha1, compute_sha512


def _clean_mc_version(raw: str | None) -> str | None:
    if not raw:
        return None
    m = re.search(r"1\.\d+(?:\.\d+)?", str(raw))
    return m.group(0) if m else None


def inspect_jar_metadata(jar_bytes: bytes, fallback_filename: str) -> dict:
    meta = {
        "internal_id": None,
        "name": Path(fallback_filename).stem,
        "version": None,
        "loader": None,
        "mc_version": None,
        "environment": "universal",
    }
    try:
        with zipfile.ZipFile(io.BytesIO(jar_bytes), "r") as zf:
            names = set(zf.namelist())

            if "fabric.mod.json" in names:
                data = json.loads(zf.read("fabric.mod.json").decode("utf-8", errors="ignore"))
                meta["internal_id"] = data.get("id")
                meta["name"] = data.get("name") or meta["internal_id"] or meta["name"]
                meta["version"] = data.get("version")
                meta["loader"] = "fabric"
                env = data.get("environment", "*")
                if env == "client":
                    meta["environment"] = "client-only"
                elif env == "server":
                    meta["environment"] = "server-only"
                depends = data.get("depends") or {}
                mc_dep = depends.get("minecraft")
                if isinstance(mc_dep, list) and mc_dep:
                    mc_dep = mc_dep[0]
                meta["mc_version"] = _clean_mc_version(mc_dep)

            elif "META-INF/neoforge.mods.toml" in names or "META-INF/mods.toml" in names:
                toml_path = "META-INF/neoforge.mods.toml" if "META-INF/neoforge.mods.toml" in names else "META-INF/mods.toml"
                data = tomllib.loads(zf.read(toml_path).decode("utf-8", errors="ignore"))
                mods = data.get("mods") or []
                if mods:
                    meta["internal_id"] = mods[0].get("modId")
                    meta["name"] = mods[0].get("displayName") or meta["internal_id"] or meta["name"]
                    meta["version"] = mods[0].get("version")
                meta["loader"] = "neoforge" if "neoforge" in toml_path else "forge"
                deps = (data.get("dependencies") or {}).get(meta["internal_id"] or "", [])
                for d in deps:
                    if d.get("modId") == "minecraft":
                        meta["mc_version"] = _clean_mc_version(d.get("versionRange"))

            elif "velocity-plugin.json" in names:
                data = json.loads(zf.read("velocity-plugin.json").decode("utf-8", errors="ignore"))
                meta["internal_id"] = data.get("id")
                meta["name"] = data.get("name") or meta["internal_id"] or meta["name"]
                meta["version"] = data.get("version")
                meta["loader"] = "velocity"
                meta["environment"] = "server-only"

            elif "paper-plugin.yml" in names or "plugin.yml" in names:
                yml_path = "paper-plugin.yml" if "paper-plugin.yml" in names else "plugin.yml"
                data = yaml.safe_load(zf.read(yml_path).decode("utf-8", errors="ignore")) or {}
                meta["internal_id"] = str(data.get("name") or "").lower() or None
                meta["name"] = data.get("name") or meta["name"]
                meta["version"] = str(data.get("version") or "") or None
                meta["loader"] = "paper"
                meta["environment"] = "server-only"
                meta["mc_version"] = _clean_mc_version(data.get("api-version"))
    except Exception:
        pass
    return meta


def extract_jars_from_archive(archive_bytes: bytes, filename: str) -> tuple[list[dict], str, str]:
    tmp_dir = tempfile.mkdtemp(prefix="mc_scan_")
    jars = []
    detected_mc = Counter()
    detected_loader = Counter()

    try:
        lower = filename.lower()
        if lower.endswith(".jar"):
            raw_files = [(os.path.basename(filename), archive_bytes)]
        elif lower.endswith(".zip"):
            raw_files = []
            with zipfile.ZipFile(io.BytesIO(archive_bytes), "r") as zf:
                for info in zf.infolist():
                    if info.is_dir():
                        continue
                    base = os.path.basename(info.filename)
                    if base.lower().endswith(".jar") and not base.startswith("."):
                        raw_files.append((base, zf.read(info.filename)))
        elif lower.endswith(".rar"):
            rar_path = os.path.join(tmp_dir, "upload.rar")
            out_dir = os.path.join(tmp_dir, "extracted")
            os.makedirs(out_dir, exist_ok=True)
            with open(rar_path, "wb") as f:
                f.write(archive_bytes)
            subprocess.run(["7z", "x", "-y", f"-o{out_dir}", rar_path], capture_output=True, check=False)
            raw_files = []
            for root, _, files in os.walk(out_dir):
                for fname in files:
                    if fname.lower().endswith(".jar") and not fname.startswith("."):
                        full_p = os.path.join(root, fname)
                        with open(full_p, "rb") as jf:
                            raw_files.append((fname, jf.read()))
        else:
            raise ValueError("Format file tidak didukung. Unggah arsip .zip, .rar, atau .jar.")

        for base_name, jbytes in raw_files:
            meta = inspect_jar_metadata(jbytes, base_name)
            if meta["mc_version"]:
                detected_mc[meta["mc_version"]] += 1
            if meta["loader"]:
                detected_loader[meta["loader"]] += 1
            jars.append({
                "filename": base_name,
                "bytes": jbytes,
                "sha1": compute_sha1(jbytes),
                "sha512": compute_sha512(jbytes),
                "murmur2": compute_curseforge_murmur2(jbytes),
                "meta": meta,
            })

        majority_mc = detected_mc.most_common(1)[0][0] if detected_mc else "1.21.4"
        majority_loader = detected_loader.most_common(1)[0][0] if detected_loader else "fabric"
        return jars, majority_mc, majority_loader
    finally:
        shutil.rmtree(tmp_dir, ignore_errors=True)
EOF
Buat layanan agregator API penyedia (services/providers.py) untuk Modrinth, Hangar, deteksi dependensi wajib, konflik, changelog, dan pencarian mandiri:

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/app/services/providers.py
import asyncio
import json
import os
import re
from cachetools import TTLCache
import httpx

MODRINTH_BASE = "https://api.modrinth.com/v2"
HANGAR_BASE = "https://hangar.papermc.io/api/v1"
HEADERS = {"User-Agent": "evdev-mc-pack-updater/1.0 (https://updater.evdev.my.id)"}

meta_cache = TTLCache(maxsize=16, ttl=1800)
BREAKING_PATTERN = re.compile(r"(breaking|config\s*reset|migration|incompatible|wipe)", re.IGNORECASE)


def _classify_env(client_side: str | None, server_side: str | None, loader: str) -> str:
    if loader in ("paper", "purpur", "folia", "spigot", "velocity", "bungeecord"):
        return "server-only"
    c = (client_side or "optional").lower()
    s = (server_side or "optional").lower()
    if c in ("required", "optional") and s == "unsupported":
        return "client-only"
    if s in ("required", "optional") and c == "unsupported":
        return "server-only"
    return "universal"


def _pick_primary_file(files: list[dict]) -> dict | None:
    if not files:
        return None
    for f in files:
        if f.get("primary"):
            return f
    return files[0]


async def fetch_minecraft_versions() -> list[str]:
    if "mc_versions" in meta_cache:
        return meta_cache["mc_versions"]
    async with httpx.AsyncClient(headers=HEADERS, timeout=15.0) as client:
        resp = await client.get(f"{MODRINTH_BASE}/tag/game_version")
        resp.raise_for_status()
        versions = [v["version"] for v in resp.json() if v.get("version_type") == "release"][:45]
        meta_cache["mc_versions"] = versions
        return versions


async def get_compatible_version(
    client: httpx.AsyncClient,
    project_id: str,
    target_mc: str,
    target_loader: str,
    stable_only: bool,
) -> dict | None:
    params = {
        "game_versions": json.dumps([target_mc]),
        "loaders": json.dumps([target_loader]),
    }
    resp = await client.get(f"{MODRINTH_BASE}/project/{project_id}/version", params=params)
    if resp.status_code != 200:
        return None
    versions = resp.json()
    if stable_only:
        stable = [v for v in versions if v.get("version_type") == "release"]
        if stable:
            versions = stable
    return versions[0] if versions else None


async def search_hangar_fallback(
    client: httpx.AsyncClient,
    query_name: str,
    target_mc: str,
    target_loader: str,
) -> dict | None:
    platform_map = {"paper": "PAPER", "purpur": "PAPER", "folia": "PAPER", "velocity": "VELOCITY"}
    hangar_platform = platform_map.get(target_loader.lower())
    if not hangar_platform or not query_name:
        return None
    try:
        r = await client.get(f"{HANGAR_BASE}/projects", params={"q": query_name, "limit": 3})
        if r.status_code != 200:
            return None
        results = r.json().get("result") or []
        for proj in results:
            slug = proj.get("namespace", {}).get("slug")
            owner = proj.get("namespace", {}).get("owner")
            if not slug or not owner:
                continue
            if slug.lower() != query_name.lower() and proj.get("name", "").lower() != query_name.lower():
                continue
            vr = await client.get(
                f"{HANGAR_BASE}/projects/{owner}/{slug}/versions",
                params={"platform": hangar_platform, "limit": 10},
            )
            if vr.status_code != 200:
                continue
            for ver in vr.json().get("result") or []:
                dl = (ver.get("downloads") or {}).get(hangar_platform) or {}
                dl_url = dl.get("downloadUrl") or dl.get("externalUrl")
                if dl_url:
                    return {
                        "provider": "hangar",
                        "project_id": f"{owner}/{slug}",
                        "project_name": proj.get("name") or slug,
                        "icon_url": proj.get("avatarUrl"),
                        "latest_version": ver.get("name"),
                        "download_url": dl_url,
                        "download_filename": (dl.get("fileInfo") or {}).get("name") or f"{slug}-{ver.get('name')}.jar",
                        "changelog": ver.get("description") or "",
                        "breaking": bool(BREAKING_PATTERN.search(ver.get("description") or "")),
                        "dependencies": [],
                    }
    except Exception:
        return None
    return None


async def resolve_uploaded_jars(
    jars: list[dict],
    target_mc: str,
    target_loader: str,
    stable_only: bool,
    unknown_storage_dir: str,
) -> list[dict]:
    if not jars:
        return []

    sha1_list = [j["sha1"] for j in jars]
    seen_internal_ids: dict[str, str] = {}
    items_out: list[dict] = []
    present_project_ids: set[str] = set()
    pending_required_deps: dict[str, str] = {}

    async with httpx.AsyncClient(headers=HEADERS, timeout=25.0) as client:
        # 1. Batch lookup seluruh SHA-1 ke Modrinth
        hash_resp = await client.post(
            f"{MODRINTH_BASE}/version_files",
            json={"hashes": sha1_list, "algorithm": "sha1"},
        )
        hash_map = hash_resp.json() if hash_resp.status_code == 200 else {}

        # 2. Batch ambil detail proyek (ikon, nama, client/server side)
        project_ids = list({v["project_id"] for v in hash_map.values() if v.get("project_id")})
        projects_map: dict[str, dict] = {}
        if project_ids:
            proj_resp = await client.get(
                f"{MODRINTH_BASE}/projects",
                params={"ids": json.dumps(project_ids)},
            )
            if proj_resp.status_code == 200:
                for p in proj_resp.json():
                    projects_map[p["id"]] = p

        # 3. Ambil rilis kompatibel target secara paralel
        target_tasks = {
            pid: asyncio.create_task(
                get_compatible_version(client, pid, target_mc, target_loader, stable_only)
            )
            for pid in project_ids
        }
        target_versions = {pid: await task for pid, task in target_tasks.items()}

        for j in jars:
            meta = j["meta"]
            internal_id = meta.get("internal_id")
            conflict_reason = None
            if internal_id:
                if internal_id in seen_internal_ids:
                    conflict_reason = f"Duplikat internal ID '{internal_id}' dengan {seen_internal_ids[internal_id]}"
                else:
                    seen_internal_ids[internal_id] = j["filename"]

            matched_ver = hash_map.get(j["sha1"])
            if matched_ver:
                pid = matched_ver["project_id"]
                present_project_ids.add(pid)
                proj = projects_map.get(pid, {})
                proj_name = proj.get("title") or meta["name"]
                icon_url = proj.get("icon_url")
                env = _classify_env(proj.get("client_side"), proj.get("server_side"), target_loader)
                cur_ver = matched_ver.get("version_number") or meta.get("version") or "unknown"
                target_ver_obj = target_versions.get(pid)

                if not target_ver_obj:
                    items_out.append({
                        "original_filename": j["filename"],
                        "provider": "modrinth",
                        "project_id": pid,
                        "project_name": proj_name,
                        "icon_url": icon_url,
                        "current_version": cur_ver,
                        "latest_version": None,
                        "status": "unsupported_target",
                        "download_url": None,
                        "download_filename": j["filename"],
                        "sha1": j["sha1"],
                        "sha512": j["sha512"],
                        "file_size": len(j["bytes"]),
                        "environment": env,
                        "changelog": f"Belum ada rilis untuk Minecraft {target_mc} ({target_loader}).",
                        "breaking": False,
                        "conflict": conflict_reason,
                        "is_dependency": False,
                        "stored_fallback_path": None,
                    })
                    continue

                pfile = _pick_primary_file(target_ver_obj.get("files") or [])
                latest_ver = target_ver_obj.get("version_number")
                is_same = (pfile and (pfile.get("hashes") or {}).get("sha1") == j["sha1"]) or (latest_ver == cur_ver)
                changelog_txt = target_ver_obj.get("changelog") or ""

                for dep in target_ver_obj.get("dependencies") or []:
                    if dep.get("dependency_type") == "required" and dep.get("project_id"):
                        pending_required_deps[dep["project_id"]] = proj_name

                items_out.append({
                    "original_filename": j["filename"],
                    "provider": "modrinth",
                    "project_id": pid,
                    "project_name": proj_name,
                    "icon_url": icon_url,
                    "current_version": cur_ver,
                    "latest_version": latest_ver,
                    "status": "up_to_date" if is_same else "update_available",
                    "download_url": pfile.get("url") if pfile else None,
                    "download_filename": pfile.get("filename") if pfile else j["filename"],
                    "sha1": (pfile.get("hashes") or {}).get("sha1") if pfile else j["sha1"],
                    "sha512": (pfile.get("hashes") or {}).get("sha512") if pfile else j["sha512"],
                    "file_size": pfile.get("size") if pfile else len(j["bytes"]),
                    "environment": env,
                    "changelog": changelog_txt[:1500],
                    "breaking": bool(BREAKING_PATTERN.search(changelog_txt)),
                    "conflict": conflict_reason,
                    "is_dependency": False,
                    "stored_fallback_path": None,
                })
                continue

            # Fallback Hangar untuk plugin server (Paper / Velocity)
            hangar_hit = await search_hangar_fallback(client, meta["name"], target_mc, target_loader)
            if hangar_hit:
                cur_ver = meta.get("version") or "unknown"
                is_same = str(hangar_hit["latest_version"]).strip() == str(cur_ver).strip()
                items_out.append({
                    "original_filename": j["filename"],
                    "provider": "hangar",
                    "project_id": hangar_hit["project_id"],
                    "project_name": hangar_hit["project_name"],
                    "icon_url": hangar_hit["icon_url"],
                    "current_version": cur_ver,
                    "latest_version": hangar_hit["latest_version"],
                    "status": "up_to_date" if is_same else "update_available",
                    "download_url": hangar_hit["download_url"],
                    "download_filename": hangar_hit["download_filename"],
                    "sha1": j["sha1"],
                    "sha512": j["sha512"],
                    "file_size": len(j["bytes"]),
                    "environment": "server-only",
                    "changelog": hangar_hit["changelog"][:1500],
                    "breaking": hangar_hit["breaking"],
                    "conflict": conflict_reason,
                    "is_dependency": False,
                    "stored_fallback_path": None,
                })
                continue

            # Tidak dikenal: simpan file asli agar tetap ikut di 1-Click Full Zip
            stored_name = f"{j['sha1'][:12]}_{j['filename']}"
            stored_path = os.path.join(unknown_storage_dir, stored_name)
            with open(stored_path, "wb") as uf:
                uf.write(j["bytes"])

            items_out.append({
                "original_filename": j["filename"],
                "provider": None,
                "project_id": None,
                "project_name": meta["name"] if meta["name"] != j["filename"] else j["filename"],
                "icon_url": None,
                "current_version": meta.get("version"),
                "latest_version": None,
                "status": "unknown",
                "download_url": None,
                "download_filename": j["filename"],
                "sha1": j["sha1"],
                "sha512": j["sha512"],
                "file_size": len(j["bytes"]),
                "environment": meta.get("environment", "universal"),
                "changelog": "",
                "breaking": False,
                "conflict": conflict_reason,
                "is_dependency": False,
                "stored_fallback_path": stored_path,
            })

        # 4. Auto-resolve dependensi wajib yang belum ada di arsip
        missing_dep_ids = [pid for pid in pending_required_deps if pid not in present_project_ids]
        if missing_dep_ids:
            dep_proj_resp = await client.get(
                f"{MODRINTH_BASE}/projects",
                params={"ids": json.dumps(missing_dep_ids)},
            )
            dep_projs = {p["id"]: p for p in (dep_proj_resp.json() if dep_proj_resp.status_code == 200 else [])}
            for dep_id in missing_dep_ids:
                dep_ver = await get_compatible_version(client, dep_id, target_mc, target_loader, stable_only)
                if not dep_ver:
                    continue
                pfile = _pick_primary_file(dep_ver.get("files") or [])
                if not pfile:
                    continue
                dproj = dep_projs.get(dep_id, {})
                items_out.insert(0, {
                    "original_filename": f"[Dependensi] {pfile['filename']}",
                    "provider": "modrinth",
                    "project_id": dep_id,
                    "project_name": dproj.get("title") or dep_id,
                    "icon_url": dproj.get("icon_url"),
                    "current_version": None,
                    "latest_version": dep_ver.get("version_number"),
                    "status": "update_available",
                    "download_url": pfile.get("url"),
                    "download_filename": pfile.get("filename"),
                    "sha1": (pfile.get("hashes") or {}).get("sha1"),
                    "sha512": (pfile.get("hashes") or {}).get("sha512"),
                    "file_size": pfile.get("size") or 0,
                    "environment": _classify_env(dproj.get("client_side"), dproj.get("server_side"), target_loader),
                    "changelog": f"Dependensi wajib untuk {pending_required_deps[dep_id]}.",
                    "breaking": False,
                    "conflict": None,
                    "is_dependency": True,
                    "stored_fallback_path": None,
                })

    return items_out


async def search_catalog(
    query: str,
    project_type: str,
    mc_version: str,
    loader: str,
    stable_only: bool,
) -> list[dict]:
    facets = [[f"project_type:{project_type}"], [f"versions:{mc_version}"]]
    if loader and loader != "all":
        facets.append([f"categories:{loader}"])

    async with httpx.AsyncClient(headers=HEADERS, timeout=20.0) as client:
        resp = await client.get(
            f"{MODRINTH_BASE}/search",
            params={
                "query": query,
                "facets": json.dumps(facets),
                "limit": 24,
            },
        )
        if resp.status_code != 200:
            return []
        hits = resp.json().get("hits") or []

        ver_tasks = {
            h["project_id"]: asyncio.create_task(
                get_compatible_version(client, h["project_id"], mc_version, loader, stable_only)
            )
            for h in hits
        }
        ver_map = {pid: await task for pid, task in ver_tasks.items()}

        results = []
        for h in hits:
            pid = h["project_id"]
            ver_obj = ver_map.get(pid)
            if not ver_obj:
                continue
            pfile = _pick_primary_file(ver_obj.get("files") or [])
            if not pfile:
                continue
            changelog_txt = ver_obj.get("changelog") or ""
            results.append({
                "original_filename": pfile["filename"],
                "provider": "modrinth",
                "project_id": pid,
                "project_name": h.get("title") or pid,
                "icon_url": h.get("icon_url"),
                "current_version": None,
                "latest_version": ver_obj.get("version_number"),
                "status": "update_available",
                "download_url": pfile.get("url"),
                "download_filename": pfile.get("filename"),
                "sha1": (pfile.get("hashes") or {}).get("sha1"),
                "sha512": (pfile.get("hashes") or {}).get("sha512"),
                "file_size": pfile.get("size") or 0,
                "environment": _classify_env(h.get("client_side"), h.get("server_side"), loader),
                "changelog": changelog_txt[:1500],
                "breaking": bool(BREAKING_PATTERN.search(changelog_txt)),
                "conflict": None,
                "is_dependency": False,
                "stored_fallback_path": None,
            })
        return results
EOF
Buat layanan streaming bundel unduhan (services/bundler.py) untuk Full .zip, Delta .zip, dan .mrpack:

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/app/services/bundler.py
import json
import os
import httpx
import zipstream


def _stream_remote_url(url: str):
    with httpx.Client(follow_redirects=True, timeout=60.0) as client:
        with client.stream("GET", url) as resp:
            resp.raise_for_status()
            for chunk in resp.iter_bytes(chunk_size=65536):
                if chunk:
                    yield chunk


def _stream_local_file(path: str):
    with open(path, "rb") as f:
        while True:
            chunk = f.read(65536)
            if not chunk:
                break
            yield chunk


def build_bundle_stream(
    bundle_type: str,
    pack_title: str,
    mc_version: str,
    loader: str,
    items: list[dict],
    include_unsupported: bool = False,
    exclude_server_only: bool = False,
):
    zs = zipstream.ZipStream(compress_type=zipstream.ZIP_DEFLATED)
    folder_prefix = "plugins" if loader in ("paper", "purpur", "folia", "spigot", "velocity", "bungeecord") else "mods"
    used_names: set[str] = set()

    def unique_arcname(base: str) -> str:
        candidate = f"{folder_prefix}/{base}"
        idx = 1
        while candidate in used_names:
            stem, ext = os.path.splitext(base)
            candidate = f"{folder_prefix}/{stem}_{idx}{ext}"
            idx += 1
        used_names.add(candidate)
        return candidate

    if bundle_type == "mrpack":
        mr_files = []
        for it in items:
            if exclude_server_only and it.get("environment") == "server-only":
                continue
            if it.get("status") == "unsupported_target" and not include_unsupported:
                continue
            if it.get("download_url") and it.get("sha1") and it.get("sha512"):
                mr_files.append({
                    "path": f"{folder_prefix}/{it['download_filename']}",
                    "hashes": {"sha1": it["sha1"], "sha512": it["sha512"]},
                    "env": {
                        "client": "unsupported" if it.get("environment") == "server-only" else "required",
                        "server": "unsupported" if it.get("environment") == "client-only" else "required",
                    },
                    "downloads": [it["download_url"]],
                    "fileSize": int(it.get("file_size") or 0),
                })
            elif it.get("stored_fallback_path") and os.path.exists(it["stored_fallback_path"]):
                zs.add(_stream_local_file(it["stored_fallback_path"]), f"overrides/{folder_prefix}/{it['original_filename']}")

        loader_key = {
            "fabric": "fabric-loader",
            "neoforge": "neoforge",
            "forge": "forge",
            "quilt": "quilt-loader",
        }.get(loader)
        deps = {"minecraft": mc_version}
        if loader_key:
            deps[loader_key] = "*"

        index_json = json.dumps({
            "formatVersion": 1,
            "game": "minecraft",
            "versionId": "1.0.0",
            "name": pack_title or "Custom Modpack",
            "files": mr_files,
            "dependencies": deps,
        }, indent=2).encode("utf-8")
        zs.add(index_json, "modrinth.index.json")
        return zs

    deleted_old_files = []
    for it in items:
        status = it.get("status")
        if exclude_server_only and it.get("environment") == "server-only":
            continue
        if status == "unsupported_target" and not include_unsupported:
            continue

        if bundle_type == "delta_zip":
            if status != "update_available":
                continue
            if it.get("original_filename") and not it.get("is_dependency"):
                deleted_old_files.append(it["original_filename"])

        if it.get("download_url"):
            arcname = unique_arcname(it["download_filename"])
            zs.add(_stream_remote_url(it["download_url"]), arcname)
        elif it.get("stored_fallback_path") and os.path.exists(it["stored_fallback_path"]):
            arcname = unique_arcname(it["original_filename"])
            zs.add(_stream_local_file(it["stored_fallback_path"]), arcname)

    if bundle_type == "delta_zip":
        readme = (
            "DAFTAR FILE LAMA YANG PERLU DIHAPUS SEBELUM MENYALIN ISI FOLDER INI:\n"
            + ("\n".join(f"- {name}" for name in deleted_old_files) if deleted_old_files else "- (Tidak ada file lama yang perlu dihapus)")
            + "\n"
        ).encode("utf-8")
        zs.add(readme, "DAFTAR-HAPUS.txt")

    return zs
EOF
Buat router utama backend/app/main.py:

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/app/main.py
import os
import re
import uuid
from contextlib import asynccontextmanager
from datetime import datetime, timezone
import httpx
from fastapi import Depends, FastAPI, File, Form, HTTPException, Query, UploadFile
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import selectinload

from .database import DATA_DIR, SessionLocal, Snapshot, SnapshotItem, init_db
from .services.archive_reader import extract_jars_from_archive
from .services.bundler import build_bundle_stream
from .services.providers import (
    fetch_minecraft_versions,
    get_compatible_version,
    resolve_uploaded_jars,
    search_catalog,
    _pick_primary_file,
)


@asynccontextmanager
async def lifespan(app: FastAPI):
    await init_db()
    yield


app = FastAPI(title="MC Pack Auto-Updater API", lifespan=lifespan)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)


async def get_db():
    async with SessionLocal() as session:
        yield session


class SaveSnapshotRequest(BaseModel):
    title: str
    slug: str | None = None
    target_mc_version: str
    target_platform: str
    release_channel: str = "release"
    discord_webhook: str | None = None
    items: list[dict]


class BundleDownloadRequest(BaseModel):
    bundle_type: str = "full_zip"
    pack_title: str = "mc-pack"
    target_mc_version: str = "1.21.4"
    target_platform: str = "fabric"
    include_unsupported: bool = False
    exclude_server_only: bool = False
    items: list[dict]


@app.get("/api/meta")
async def get_meta():
    versions = await fetch_minecraft_versions()
    return {
        "mc_versions": versions,
        "mod_loaders": ["fabric", "neoforge", "forge", "quilt"],
        "server_platforms": ["paper", "purpur", "velocity", "bungeecord"],
    }


@app.post("/api/scan/upload")
async def scan_upload(
    file: UploadFile = File(...),
    target_mc_version: str = Form("auto"),
    target_platform: str = Form("auto"),
    stable_only: bool = Form(True),
):
    raw = await file.read()
    try:
        jars, majority_mc, majority_loader = extract_jars_from_archive(raw, file.filename or "upload.zip")
    except ValueError as exc:
        raise HTTPException(status_code=400, detail=str(exc))

    resolved_mc = majority_mc if target_mc_version == "auto" else target_mc_version
    resolved_platform = majority_loader if target_platform == "auto" else target_platform
    unknown_dir = os.path.join(DATA_DIR, "unknown_files")

    items = await resolve_uploaded_jars(jars, resolved_mc, resolved_platform, stable_only, unknown_dir)
    return {
        "detected_mc_version": majority_mc,
        "detected_platform": majority_loader,
        "target_mc_version": resolved_mc,
        "target_platform": resolved_platform,
        "items": items,
    }


@app.get("/api/search")
async def search_endpoint(
    q: str = Query(""),
    project_type: str = Query("mod"),
    mc_version: str = Query("1.21.4"),
    loader: str = Query("fabric"),
    stable_only: bool = Query(True),
):
    items = await search_catalog(q, project_type, mc_version, loader, stable_only)
    return {"items": items}


@app.post("/api/snapshots")
async def create_snapshot(payload: SaveSnapshotRequest, db: AsyncSession = Depends(get_db)):
    clean_slug = re.sub(r"[^a-z0-9-]+", "-", (payload.slug or payload.title).lower()).strip("-")
    if not clean_slug:
        clean_slug = uuid.uuid4().hex[:8]

    existing = await db.execute(select(Snapshot).where(Snapshot.slug == clean_slug))
    if existing.scalar_one_or_none():
        clean_slug = f"{clean_slug}-{uuid.uuid4().hex[:4]}"

    snap = Snapshot(
        id=str(uuid.uuid4()),
        slug=clean_slug,
        title=payload.title or "Paket Minecraft",
        target_mc_version=payload.target_mc_version,
        target_platform=payload.target_platform,
        release_channel=payload.release_channel,
        discord_webhook=payload.discord_webhook,
    )
    for it in payload.items:
        snap.items.append(
            SnapshotItem(
                original_filename=it.get("original_filename") or it.get("download_filename") or "unknown.jar",
                stored_fallback_path=it.get("stored_fallback_path"),
                provider=it.get("provider"),
                project_id=it.get("project_id"),
                project_name=it.get("project_name") or "Unknown",
                icon_url=it.get("icon_url"),
                current_version=it.get("latest_version") or it.get("current_version"),
                environment=it.get("environment") or "universal",
                is_dependency=bool(it.get("is_dependency", False)),
                status=it.get("status") or "unknown",
            )
        )
    db.add(snap)
    await db.commit()
    return {"slug": clean_slug, "url": f"/pack/{clean_slug}"}


@app.get("/api/snapshots/{slug}")
async def get_snapshot(slug: str, db: AsyncSession = Depends(get_db)):
    res = await db.execute(
        select(Snapshot).options(selectinload(Snapshot.items)).where(Snapshot.slug == slug)
    )
    snap = res.scalar_one_or_none()
    if not snap:
        raise HTTPException(status_code=404, detail="Snapshot tidak ditemukan.")

    stable_only = snap.release_channel == "release"
    live_items = []
    updated_names = []

    async with httpx.AsyncClient(timeout=20.0) as client:
        for it in snap.items:
            if it.provider == "modrinth" and it.project_id:
                ver_obj = await get_compatible_version(
                    client, it.project_id, snap.target_mc_version, snap.target_platform, stable_only
                )
                if ver_obj:
                    pfile = _pick_primary_file(ver_obj.get("files") or [])
                    latest_ver = ver_obj.get("version_number")
                    is_same = str(latest_ver) == str(it.current_version)
                    if not is_same:
                        updated_names.append(f"• **{it.project_name}**: `{it.current_version}` → `{latest_ver}`")
                    live_items.append({
                        "original_filename": it.original_filename,
                        "provider": "modrinth",
                        "project_id": it.project_id,
                        "project_name": it.project_name,
                        "icon_url": it.icon_url,
                        "current_version": it.current_version,
                        "latest_version": latest_ver,
                        "status": "up_to_date" if is_same else "update_available",
                        "download_url": pfile.get("url") if pfile else None,
                        "download_filename": pfile.get("filename") if pfile else it.original_filename,
                        "sha1": (pfile.get("hashes") or {}).get("sha1") if pfile else None,
                        "sha512": (pfile.get("hashes") or {}).get("sha512") if pfile else None,
                        "file_size": pfile.get("size") if pfile else 0,
                        "environment": it.environment,
                        "changelog": (ver_obj.get("changelog") or "")[:1500],
                        "breaking": False,
                        "conflict": None,
                        "is_dependency": it.is_dependency,
                        "stored_fallback_path": it.stored_fallback_path,
                    })
                    continue

            live_items.append({
                "original_filename": it.original_filename,
                "provider": it.provider,
                "project_id": it.project_id,
                "project_name": it.project_name,
                "icon_url": it.icon_url,
                "current_version": it.current_version,
                "latest_version": None,
                "status": "unknown" if not it.provider else "unsupported_target",
                "download_url": None,
                "download_filename": it.original_filename,
                "environment": it.environment,
                "changelog": "",
                "breaking": False,
                "conflict": None,
                "is_dependency": it.is_dependency,
                "stored_fallback_path": it.stored_fallback_path,
            })

    snap.last_checked_at = datetime.now(timezone.utc)
    await db.commit()

    if snap.discord_webhook and updated_names:
        base_url = os.getenv("PUBLIC_BASE_URL", "https://updater.evdev.my.id")
        try:
            async with httpx.AsyncClient(timeout=10.0) as wh_client:
                await wh_client.post(
                    snap.discord_webhook,
                    json={
                        "embeds": [{
                            "title": f"Update Tersedia: {snap.title} ({snap.target_mc_version})",
                            "description": "\n".join(updated_names[:15]) + f"\n\n[Buka & Unduh Paket]({base_url}/pack/{snap.slug})",
                            "color": 3066993,
                        }]
                    },
                )
        except Exception:
            pass

    return {
        "slug": snap.slug,
        "title": snap.title,
        "target_mc_version": snap.target_mc_version,
        "target_platform": snap.target_platform,
        "items": live_items,
    }


@app.post("/api/bundle/download")
def download_bundle(payload: BundleDownloadRequest):
    stream = build_bundle_stream(
        bundle_type=payload.bundle_type,
        pack_title=payload.pack_title,
        mc_version=payload.target_mc_version,
        loader=payload.target_platform,
        items=payload.items,
        include_unsupported=payload.include_unsupported,
        exclude_server_only=payload.exclude_server_only,
    )
    ext = "mrpack" if payload.bundle_type == "mrpack" else "zip"
    safe_name = re.sub(r"[^a-zA-Z0-9_-]+", "_", payload.pack_title).strip("_") or "mc-pack"
    filename = f"{safe_name}-{payload.target_mc_version}.{ext}"
    return StreamingResponse(
        stream,
        media_type="application/zip",
        headers={"Content-Disposition": f'attachment; filename="{filename}"'},
    )
EOF
3. Kode Frontend (Next.js App Router + TypeScript + Tailwind CSS)
Buat konfigurasi Next.js di /opt/mc-pack-updater/frontend dengan rewrite internal agar berjalan mulus lewat jaringan Docker maupun Cloudflare Tunnel:

Bash
cat << 'EOF' > /opt/mc-pack-updater/frontend/Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app ./
EXPOSE 3000
CMD ["npm", "start"]
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/package.json
{
  "name": "mc-pack-updater-frontend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "15.1.3",
    "react": "19.0.0",
    "react-dom": "19.0.0"
  },
  "devDependencies": {
    "@types/node": "22.10.2",
    "@types/react": "19.0.2",
    "autoprefixer": "10.4.20",
    "postcss": "8.4.49",
    "tailwindcss": "3.4.17",
    "typescript": "5.7.2"
  }
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  async rewrites() {
    const target = process.env.INTERNAL_API_URL || "http://backend:8000";
    return [
      {
        source: "/api/:path*",
        destination: `${target}/api/:path*`,
      },
    ];
  },
};
export default nextConfig;
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/tsconfig.json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": false,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/tailwind.config.ts
import type { Config } from "tailwindcss";
const config: Config = {
  content: ["./src/**/*.{js,ts,jsx,tsx,mdx}"],
  theme: { extend: {} },
  plugins: [],
};
export default config;
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/postcss.config.mjs
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
EOF
Buat tipe data, layout utama, komponen interaktif PackWorkspace.tsx, serta halaman / dan /pack/[slug]:

Bash
cat << 'EOF' > /opt/mc-pack-updater/frontend/src/types/scanner.ts
export type ItemStatus = "update_available" | "up_to_date" | "unsupported_target" | "unknown";

export interface PackItem {
  original_filename: string;
  provider: string | null;
  project_id: string | null;
  project_name: string;
  icon_url: string | null;
  current_version: string | null;
  latest_version: string | null;
  status: ItemStatus;
  download_url: string | null;
  download_filename: string;
  sha1?: string | null;
  sha512?: string | null;
  file_size?: number;
  environment: "client-only" | "server-only" | "universal";
  changelog?: string;
  breaking?: boolean;
  conflict?: string | null;
  is_dependency?: boolean;
  stored_fallback_path?: string | null;
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/src/app/globals.css
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  background-color: #090d16;
  color: #e2e8f0;
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/src/app/layout.tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "MC Pack & Plugin Auto-Updater",
  description: "Pindai arsip modpack/plugin Minecraft, cek pembaruan otomatis, dan unduh instan.",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="id">
      <body className="min-h-screen antialiased">{children}</body>
    </html>
  );
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/src/components/PackWorkspace.tsx
"use client";

import React, { useEffect, useMemo, useState } from "react";
import { ItemStatus, PackItem } from "@/types/scanner";

interface Props {
  initialSnapshot?: {
    slug: string;
    title: string;
    target_mc_version: string;
    target_platform: string;
    items: PackItem[];
  };
}

export default function PackWorkspace({ initialSnapshot }: Props) {
  const [mode, setMode] = useState<"upload" | "search">("upload");
  const [mcVersions, setMcVersions] = useState<string[]>(["1.21.4", "1.21.1", "1.20.4", "1.20.1"]);
  const [modLoaders, setModLoaders] = useState<string[]>(["fabric", "neoforge", "forge", "quilt"]);
  const [serverPlatforms, setServerPlatforms] = useState<string[]>(["paper", "purpur", "velocity", "bungeecord"]);

  // Upload state
  const [file, setFile] = useState<File | null>(null);
  const [uploadMc, setUploadMc] = useState<string>(initialSnapshot?.target_mc_version || "auto");
  const [uploadPlatform, setUploadPlatform] = useState<string>(initialSnapshot?.target_platform || "auto");
  const [stableOnly, setStableOnly] = useState<boolean>(true);

  // Search state
  const [searchQuery, setSearchQuery] = useState<string>("");
  const [searchType, setSearchType] = useState<string>("mod");
  const [searchMc, setSearchMc] = useState<string>("1.21.4");
  const [searchLoader, setSearchLoader] = useState<string>("fabric");
  const [searchResults, setSearchResults] = useState<PackItem[]>([]);

  // Active pack state
  const [items, setItems] = useState<PackItem[]>(initialSnapshot?.items || []);
  const [packTitle, setPackTitle] = useState<string>(initialSnapshot?.title || "Modpack / Plugin Server");
  const [activeMc, setActiveMc] = useState<string>(initialSnapshot?.target_mc_version || "1.21.4");
  const [activePlatform, setActivePlatform] = useState<string>(initialSnapshot?.target_platform || "fabric");
  const [statusFilter, setStatusFilter] = useState<string>("all");
  const [keywordFilter, setKeywordFilter] = useState<string>("");

  // Bundle & Share options
  const [includeUnsupported, setIncludeUnsupported] = useState<boolean>(false);
  const [excludeServerOnly, setExcludeServerOnly] = useState<boolean>(false);
  const [webhookUrl, setWebhookUrl] = useState<string>("");
  const [sharedUrl, setSharedUrl] = useState<string>(initialSnapshot ? `/pack/${initialSnapshot.slug}` : "");
  const [changelogModal, setChangelogModal] = useState<PackItem | null>(null);
  const [loading, setLoading] = useState<boolean>(false);
  const [downloading, setDownloading] = useState<boolean>(false);
  const [errorMsg, setErrorMsg] = useState<string>("");

  useEffect(() => {
    fetch("/api/meta")
      .then((r) => r.json())
      .then((d) => {
        if (d.mc_versions?.length) {
          setMcVersions(d.mc_versions);
          if (!initialSnapshot) setSearchMc(d.mc_versions[0]);
        }
        if (d.mod_loaders) setModLoaders(d.mod_loaders);
        if (d.server_platforms) setServerPlatforms(d.server_platforms);
      })
      .catch(() => {});
  }, [initialSnapshot]);

  const handleUploadScan = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!file) return;
    setLoading(true);
    setErrorMsg("");
    try {
      const form = new FormData();
      form.append("file", file);
      form.append("target_mc_version", uploadMc);
      form.append("target_platform", uploadPlatform);
      form.append("stable_only", String(stableOnly));

      const res = await fetch("/api/scan/upload", { method: "POST", body: form });
      const data = await res.json();
      if (!res.ok) throw new Error(data.detail || "Gagal memindai arsip.");

      setItems(data.items || []);
      setActiveMc(data.target_mc_version);
      setActivePlatform(data.target_platform);
      setPackTitle(file.name.replace(/\.(zip|rar|jar)$/i, ""));
      setSharedUrl("");
    } catch (err: any) {
      setErrorMsg(err.message || "Terjadi kesalahan saat memindai file.");
    } finally {
      setLoading(false);
    }
  };

  const handleCatalogSearch = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setErrorMsg("");
    try {
      const params = new URLSearchParams({
        q: searchQuery,
        project_type: searchType,
        mc_version: searchMc,
        loader: searchType === "shader" || searchType === "resourcepack" ? "all" : searchLoader,
        stable_only: String(stableOnly),
      });
      const res = await fetch(`/api/search?${params.toString()}`);
      const data = await res.json();
      setSearchResults(data.items || []);
    } catch {
      setErrorMsg("Gagal mencari katalog dari penyedia.");
    } finally {
      setLoading(false);
    }
  };

  const addSearchItemToPack = (item: PackItem) => {
    setActiveMc(searchMc);
    setActivePlatform(searchLoader);
    setItems((prev) => {
      if (prev.some((p) => p.project_id && p.project_id === item.project_id)) return prev;
      return [...prev, item];
    });
  };

  const handleBundleDownload = async (bundleType: "full_zip" | "delta_zip" | "mrpack") => {
    if (!items.length) return;
    setDownloading(true);
    try {
      const res = await fetch("/api/bundle/download", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          bundle_type: bundleType,
          pack_title: packTitle,
          target_mc_version: activeMc,
          target_platform: activePlatform,
          include_unsupported: includeUnsupported,
          exclude_server_only: excludeServerOnly,
          items,
        }),
      });
      if (!res.ok) throw new Error("Gagal membuat paket unduhan.");
      const blob = await res.blob();
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      const ext = bundleType === "mrpack" ? "mrpack" : "zip";
      a.download = `${packTitle.replace(/[^a-zA-Z0-9_-]+/g, "_")}-${activeMc}.${ext}`;
      document.body.appendChild(a);
      a.click();
      a.remove();
      window.URL.revokeObjectURL(url);
    } catch (err: any) {
      setErrorMsg(err.message);
    } finally {
      setDownloading(false);
    }
  };

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 61 dari 151
FILE-INI          : part_061_dari_151.md
KATA-GLOBAL       : #241,418 s.d. #245,440 dari 650,101 kata
SHA256-ISI        : 32dc9239b6b9
ID-KELUAR         : [BATAS-061]  --> cocokkan dengan ID-MASUK di awal part_062_dari_151.md
BERLANJUT-KE      : part_062_dari_151.md (dimulai di kata global #245,441)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... a.click(); a.remove(); window.URL.revokeObjectURL(url); } catch (err: any) { setErrorMsg(err.message); } finally { setDownloading(false); } };"
AWAL-BAGIAN-BARU  : "const handleSaveSnapshot = async () => { if (!items.length) return; setLoading(true); try { const res ..."
=============================================================== -->
