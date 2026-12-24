<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 70 dari 151
FILE-INI          : part_070_dari_151.md
KATA-GLOBAL       : #278,250 s.d. #282,256 dari 650,101 kata (4,007 kata)
SHA256-ISI        : 482bbf60231d
ID-MASUK          : [BATAS-069]  <-- cocokkan dengan ID-KELUAR di akhir part_069_dari_151.md
TERSAMBUNG-DARI   : part_069_dari_151.md (berakhir di kata global #278,249)
AKHIR-BAGIAN-LALU : "... m.group(1) contact = data.get("contact") or {} meta["github_repo"] = ( _extract_github_repo(contact.get("sources")) or _extract_github_repo(contact.get("homepage")) or _extract_github_repo(contact.get("issues")) )"
AWAL-BAGIAN-INI   : "elif "quilt.mod.json" in names: data = json.loads(zf.read("quilt.mod.json").decode("utf-8", errors="ignore")) ql = data.get("quilt_loader") or {} md = ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
            elif "quilt.mod.json" in names:
                data = json.loads(zf.read("quilt.mod.json").decode("utf-8", errors="ignore"))
                ql = data.get("quilt_loader") or {}
                md = ql.get("metadata") or {}
                meta["loader"] = "quilt"
                meta["internal_id"] = ql.get("id")
                meta["name"] = md.get("name") or meta["internal_id"] or meta["name"]
                meta["version"] = ql.get("version")
                contact = md.get("contact") or {}
                meta["github_repo"] = _extract_github_repo(contact.get("sources")) or _extract_github_repo(contact.get("homepage"))

            elif "META-INF/neoforge.mods.toml" in names or "META-INF/mods.toml" in names:
                toml_path = "META-INF/neoforge.mods.toml" if "META-INF/neoforge.mods.toml" in names else "META-INF/mods.toml"
                raw_toml = zf.read(toml_path).decode("utf-8", errors="ignore")
                data = tomllib.loads(raw_toml)
                meta["loader"] = "neoforge" if "neoforge" in toml_path else "forge"
                mods_list = data.get("mods") or []
                if mods_list and isinstance(mods_list[0], dict):
                    first = mods_list[0]
                    meta["internal_id"] = first.get("modId")
                    meta["name"] = first.get("displayName") or meta["internal_id"] or meta["name"]
                    meta["version"] = first.get("version")
                    meta["github_repo"] = _extract_github_repo(first.get("displayURL")) or _extract_github_repo(data.get("issueTrackerURL"))

            elif "velocity-plugin.json" in names:
                data = json.loads(zf.read("velocity-plugin.json").decode("utf-8", errors="ignore"))
                meta["loader"] = "velocity"
                meta["environment"] = "server-only"
                meta["internal_id"] = data.get("id")
                meta["name"] = data.get("name") or meta["internal_id"] or meta["name"]
                meta["version"] = data.get("version")
                meta["github_repo"] = _extract_github_repo(data.get("url"))

            elif "paper-plugin.yml" in names or "plugin.yml" in names:
                yml_path = "paper-plugin.yml" if "paper-plugin.yml" in names else "plugin.yml"
                raw_yml = zf.read(yml_path).decode("utf-8", errors="ignore")
                meta["loader"] = "paper"
                meta["environment"] = "server-only"
                for line in raw_yml.splitlines():
                    if line.startswith("name:"):
                        val = line.split(":", 1)[1].strip().strip("'\"")
                        if val:
                            meta["name"] = val
                            meta["internal_id"] = val.lower()
                    elif line.startswith("version:"):
                        val = line.split(":", 1)[1].strip().strip("'\"")
                        if val:
                            meta["version"] = val
                    elif line.startswith("api-version:"):
                        val = line.split(":", 1)[1].strip().strip("'\"")
                        if val:
                            meta["mc_version"] = val
                    elif line.startswith("website:") and not meta["github_repo"]:
                        meta["github_repo"] = _extract_github_repo(line.split(":", 1)[1])

            elif "bungee.yml" in names:
                raw_yml = zf.read("bungee.yml").decode("utf-8", errors="ignore")
                meta["loader"] = "bungeecord"
                meta["environment"] = "server-only"
                for line in raw_yml.splitlines():
                    if line.startswith("name:"):
                        meta["name"] = line.split(":", 1)[1].strip().strip("'\"") or meta["name"]
                    elif line.startswith("version:"):
                        meta["version"] = line.split(":", 1)[1].strip().strip("'\"")

            # Fallback pencarian URL GitHub di MANIFEST.MF atau pom.xml
            if not meta["github_repo"]:
                for extra in ("META-INF/MANIFEST.MF",):
                    if extra in names:
                        meta["github_repo"] = _extract_github_repo(zf.read(extra).decode("utf-8", errors="ignore"))
                if not meta["github_repo"]:
                    pom_files = [n for n in names if n.startswith("META-INF/maven/") and n.endswith("pom.xml")]
                    if pom_files:
                        meta["github_repo"] = _extract_github_repo(zf.read(pom_files[0]).decode("utf-8", errors="ignore"))
    except Exception:
        pass

    return meta


def extract_jars_from_archive(raw_bytes: bytes, filename: str) -> tuple[list[dict], str, str]:
    lower = filename.lower()
    jars: list[dict] = []

    def _add_jar(jname: str, jbytes: bytes):
        base = os.path.basename(jname)
        if not base.lower().endswith(".jar") or base.startswith("."):
            return
        jars.append({
            "filename": base,
            "bytes": jbytes,
            "sha1": hashlib.sha1(jbytes).hexdigest(),
            "sha512": hashlib.sha512(jbytes).hexdigest(),
            "murmur2": compute_curseforge_murmur2(jbytes),
            "meta": _parse_jar_metadata(jbytes, base),
        })

    if lower.endswith(".jar"):
        _add_jar(filename, raw_bytes)
    elif lower.endswith(".zip"):
        try:
            with zipfile.ZipFile(io.BytesIO(raw_bytes)) as zf:
                for entry in zf.infolist():
                    if not entry.is_dir() and entry.filename.lower().endswith(".jar"):
                        _add_jar(entry.filename, zf.read(entry.filename))
        except zipfile.BadZipFile:
            raise ValueError("File .zip rusak atau tidak valid.")
    elif lower.endswith(".rar"):
        tmp_dir = tempfile.mkdtemp(prefix="mc_rar_")
        try:
            rar_path = os.path.join(tmp_dir, "upload.rar")
            with open(rar_path, "wb") as f:
                f.write(raw_bytes)
            extract_dir = os.path.join(tmp_dir, "out")
            os.makedirs(extract_dir, exist_ok=True)
            res = subprocess.run(
                ["unrar", "x", "-o+", "-idq", rar_path, extract_dir],
                capture_output=True,
                text=True,
                timeout=30,
            )
            if res.returncode != 0:
                res2 = subprocess.run(
                    ["bsdtar", "-xf", rar_path, "-C", extract_dir],
                    capture_output=True,
                    text=True,
                    timeout=30,
                )
                if res2.returncode != 0:
                    raise ValueError("Gagal mengekstrak arsip .rar.")
            for root, _, files in os.walk(extract_dir):
                for fn in files:
                    if fn.lower().endswith(".jar"):
                        fp = os.path.join(root, fn)
                        with open(fp, "rb") as jf:
                            _add_jar(fn, jf.read())
        finally:
            shutil.rmtree(tmp_dir, ignore_errors=True)
    else:
        raise ValueError("Format arsip harus .zip, .rar, atau .jar.")

    if not jars:
        raise ValueError("Tidak ditemukan file .jar di dalam arsip yang diunggah.")

    mc_counter = Counter(j["meta"]["mc_version"] for j in jars if j["meta"].get("mc_version"))
    loader_counter = Counter(j["meta"]["loader"] for j in jars if j["meta"].get("loader"))

    majority_mc = mc_counter.most_common(1)[0][0] if mc_counter else "1.21.4"
    majority_loader = loader_counter.most_common(1)[0][0] if loader_counter else "fabric"
    return jars, majority_mc, majority_loader
EOF
Verifikasi: File archive_reader.py tersimpan tanpa error.

2. Perbarui Layanan Provider (providers.py dan main.py) untuk Ketujuh Provider
Jalankan perintah berikut di terminal server Ubuntu untuk menghubungkan Modrinth, CurseForge, SpigotMC, BukkitDev, Hangar, PlanetMinecraft, dan GitHub:

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/app/services/providers.py
import asyncio
import json
import os
import re
import urllib.parse
import xml.etree.ElementTree as ET
from cachetools import TTLCache
import httpx

MODRINTH_BASE = "https://api.modrinth.com/v2"
HANGAR_BASE = "https://hangar.papermc.io/api/v1"
SPIGET_BASE = "https://api.spiget.org/v2"
CURSEFORGE_API_BASE = "https://api.curseforge.com/v1"
CURSEFORGE_WEB_SEARCH = "https://www.curseforge.com/api/v1/mods/search"
GITHUB_API_BASE = "https://api.github.com"
PAPER_FILL_BASE = "https://fill.papermc.io/v3"

HEADERS = {"User-Agent": "evdev-mc-pack-updater/2.0 (https://mcupdater.evdev.my.id)"}

meta_cache = TTLCache(maxsize=128, ttl=1800)
BREAKING_PATTERN = re.compile(r"(breaking|config\s*reset|migration|incompatible|wipe)", re.IGNORECASE)

ALL_PROVIDERS = [
    "all",
    "modrinth",
    "curseforge",
    "spigotmc",
    "bukkitdev",
    "hangar",
    "planetminecraft",
    "github",
]


def _github_headers() -> dict[str, str]:
    h = {
        "User-Agent": HEADERS["User-Agent"],
        "Accept": "application/vnd.github+json",
    }
    token = os.getenv("GITHUB_TOKEN", "").strip()
    if token:
        h["Authorization"] = f"Bearer {token}"
    return h


def _curseforge_headers() -> dict[str, str]:
    h = {
        "User-Agent": HEADERS["User-Agent"],
        "Accept": "application/json",
    }
    api_key = os.getenv("CURSEFORGE_API_KEY", "").strip()
    if api_key:
        h["x-api-key"] = api_key
    return h


def _mc_version_sort_key(v: str):
    m = re.match(r"^(\d+(?:\.\d+)*)(?:-(.+))?$", str(v).strip())
    if not m:
        return ((0, 0, 0, 0), 0, str(v))
    nums = tuple(int(x) for x in m.group(1).split("."))
    padded = nums + (0,) * max(0, 4 - len(nums))
    suffix = (m.group(2) or "").lower()
    if not suffix:
        stage = 3
    elif suffix.startswith("rc"):
        stage = 2
    elif suffix.startswith("pre"):
        stage = 1
    else:
        stage = 0
    return (padded, stage, suffix)


def _detect_channel_from_str(ver_str: str) -> str:
    low = ver_str.lower()
    if "alpha" in low or "snapshot" in low or re.search(r"\d{2}w\d{2}[a-z]", low):
        return "alpha"
    if "beta" in low or "-pre" in low or "-rc" in low or "experimental" in low:
        return "beta"
    return "release"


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
        versions = [v["version"] for v in resp.json() if v.get("version_type") == "release"]
        versions.sort(key=_mc_version_sort_key, reverse=True)
        top_list = versions[:100]
        meta_cache["mc_versions"] = top_list
        return top_list


def _map_neoforge_to_mc(nf_ver: str) -> list[str]:
    parts = nf_ver.split("-")[0].split(".")
    if len(parts) < 2:
        return []
    major, minor = parts[0], parts[1]
    if major.isdigit() and int(major) >= 26:
        return [f"{major}.{minor}"]
    if major.isdigit() and int(major) in (20, 21):
        if minor == "0":
            return [f"1.{major}"]
        return [f"1.{major}.{minor}"]
    return []


async def fetch_platform_versions(platform: str, mc_version: str | None = None) -> list[dict]:
    plat = platform.lower().strip()
    mc_filter = (mc_version or "").strip()
    cache_key = f"plat_vers_v3_{plat}_{mc_filter}"
    if cache_key in meta_cache:
        return meta_cache[cache_key]

    results: list[dict] = []
    async with httpx.AsyncClient(headers=HEADERS, timeout=20.0) as client:
        try:
            if plat in ("paper", "velocity"):
                r = await client.get(f"{PAPER_FILL_BASE}/projects/{plat}")
                if r.status_code == 200:
                    data = r.json()
                    raw_vers = data.get("versions", [])
                    flat_vers: list[str] = []
                    if isinstance(raw_vers, dict):
                        for grp in raw_vers.values():
                            if isinstance(grp, list):
                                flat_vers.extend(str(v) for v in grp)
                    elif isinstance(raw_vers, list):
                        flat_vers = [str(v) for v in raw_vers]

                    unique_sorted = sorted(set(flat_vers), key=_mc_version_sort_key, reverse=True)[:100]
                    sem = asyncio.Semaphore(25)

                    async def _get_latest_build(ver: str):
                        async with sem:
                            try:
                                br = await client.get(
                                    f"{PAPER_FILL_BASE}/projects/{plat}/versions/{ver}/builds/latest",
                                    timeout=8.0,
                                )
                                if br.status_code == 200:
                                    bdata = br.json()
                                    bid = bdata.get("id") or bdata.get("build")
                                    bch = str(bdata.get("channel") or "STABLE").upper()
                                    return ver, bid, bch
                                br_all = await client.get(
                                    f"{PAPER_FILL_BASE}/projects/{plat}/versions/{ver}/builds",
                                    timeout=8.0,
                                )
                                if br_all.status_code == 200 and isinstance(br_all.json(), list) and br_all.json():
                                    first = br_all.json()[0]
                                    return ver, first.get("id"), str(first.get("channel") or "STABLE").upper()
                            except Exception:
                                pass
                            return ver, None, "STABLE"

                    builds = await asyncio.gather(*[_get_latest_build(v) for v in unique_sorted])
                    all_mc = await fetch_minecraft_versions()
                    for idx, (ver, bid, bch) in enumerate(builds):
                        ch = _detect_channel_from_str(ver)
                        if bch == "EXPERIMENTAL" and ch == "release":
                            ch = "beta"
                        tag = " • Terbaru" if idx == 0 else ""
                        build_txt = f"Build #{bid}" if bid else "Latest Build"
                        label = f"{plat.capitalize()} {ver} ({build_txt}{tag})"
                        supported = all_mc if plat == "velocity" else [ver]
                        results.append({
                            "id": f"{plat}-{ver}-{bid or 'latest'}",
                            "label": label,
                            "channel": ch,
                            "supported_mc_versions": supported,
                        })

            elif plat == "purpur":
                r = await client.get("https://api.purpurmc.org/v2/purpur")
                if r.status_code == 200:
                    raw_purpur = r.json().get("versions") or []
                    vers = sorted(set(str(v) for v in raw_purpur), key=_mc_version_sort_key, reverse=True)[:100]
                    for idx, ver in enumerate(vers):
                        ch = _detect_channel_from_str(ver)
                        tag = " • Terbaru" if idx == 0 else ""
                        results.append({
                            "id": f"purpur-{ver}",
                            "label": f"Purpur {ver} ({ch.capitalize()}{tag})",
                            "channel": ch,
                            "supported_mc_versions": [ver],
                        })

            elif plat == "bungeecord":
                all_mc = await fetch_minecraft_versions()
                build_num = "Latest"
                try:
                    br = await client.get("https://ci.md-5.net/job/BungeeCord/lastSuccessfulBuild/api/json", timeout=8.0)
                    if br.status_code == 200:
                        build_num = f"#{br.json().get('number', 'Latest')}"
                except Exception:
                    pass
                results.append({
                    "id": f"bungeecord-{build_num}",
                    "label": f"BungeeCord {build_num} (Release • Terbaru)",
                    "channel": "release",
                    "supported_mc_versions": all_mc,
                })

            elif plat == "fabric":
                game_task = client.get("https://meta.fabricmc.net/v2/versions/game")
                loader_url = (
                    f"https://meta.fabricmc.net/v2/versions/loader/{mc_filter}"
                    if mc_filter
                    else "https://meta.fabricmc.net/v2/versions/loader"
                )
                loader_task = client.get(loader_url)
                lr, gr = await asyncio.gather(loader_task, game_task)

                game_vers = sorted(
                    [g["version"] for g in (gr.json() if gr.status_code == 200 else []) if g.get("stable")],
                    key=_mc_version_sort_key,
                    reverse=True,
                )[:100]
                raw_loaders = (lr.json() if lr.status_code == 200 else [])[:100]

                for idx, entry in enumerate(raw_loaders):
                    ld = entry.get("loader") if isinstance(entry, dict) and "loader" in entry else entry
                    v = ld.get("version") if isinstance(ld, dict) else None
                    if not v:
                        continue
                    is_stable = ld.get("stable", True)
                    if not is_stable:
                        ch = "alpha" if "alpha" in v.lower() else "beta"
                    else:
                        ch = _detect_channel_from_str(v)
                    badge = " (Release • Terbaru)" if idx == 0 and ch == "release" else f" ({ch.capitalize()})"
                    parts = v.split(".")
                    minor_num = int(parts[1]) if len(parts) > 1 and parts[1].isdigit() else 16
                    if mc_filter:
                        supported = [mc_filter]
                    elif minor_num >= 16:
                        supported = game_vers
                    elif minor_num == 15:
                        supported = [gv for gv in game_vers if _mc_version_sort_key(gv)[0] <= (1, 21, 99, 0)]
                    else:
                        supported = [gv for gv in game_vers if _mc_version_sort_key(gv)[0] <= (1, 20, 4, 0)]

                    results.append({
                        "id": v,
                        "label": f"Fabric Loader {v}{badge}",
                        "channel": ch,
                        "supported_mc_versions": supported,
                    })

            elif plat == "neoforge":
                r = await client.get("https://maven.neoforged.net/api/maven/versions/releases/net/neoforged/neoforge")
                if r.status_code == 200:
                    vers = list(reversed(r.json().get("versions") or []))
                    for v in vers:
                        if "craftmine" in v.lower():
                            continue
                        mc_list = _map_neoforge_to_mc(v)
                        if not mc_list:
                            continue
                        mc_key = mc_list[0]
                        ch = _detect_channel_from_str(v)
                        tag = " • Terbaru" if len(results) == 0 else ""
                        results.append({
                            "id": v,
                            "label": f"NeoForge {v} (MC {mc_key} • {ch.capitalize()}{tag})",
                            "channel": ch,
                            "supported_mc_versions": mc_list,
                        })
                        if len(results) >= 100:
                            break

            elif plat == "forge":
                r = await client.get("https://files.minecraftforge.net/net/minecraftforge/forge/promotions_slim.json")
                if r.status_code == 200:
                    promos = r.json().get("promos") or {}
                    grouped: dict[str, dict[str, str]] = {}
                    for k, fver in promos.items():
                        if "-" not in k:
                            continue
                        mc_v, kind = k.rsplit("-", 1)
                        grouped.setdefault(mc_v, {})[kind] = fver
                    sorted_mc = sorted(grouped.keys(), key=_mc_version_sort_key, reverse=True)[:100]
                    for idx, mc_v in enumerate(sorted_mc):
                        info = grouped[mc_v]
                        if "recommended" in info:
                            rec_v = info["recommended"]
                            results.append({
                                "id": f"{mc_v}-{rec_v}",
                                "label": f"Forge {rec_v} (MC {mc_v} • Release{' • Terbaru' if idx == 0 else ''})",
                                "channel": "release",
                                "supported_mc_versions": [mc_v],
                            })
                        if "latest" in info and info["latest"] != info.get("recommended"):
                            lat_v = info["latest"]
                            results.append({
                                "id": f"{mc_v}-{lat_v}-beta",
                                "label": f"Forge {lat_v} (MC {mc_v} • Beta)",
                                "channel": "beta",
                                "supported_mc_versions": [mc_v],
                            })

            elif plat == "quilt":
                game_task = client.get("https://meta.quiltmc.org/v3/versions/game")
                loader_url = (
                    f"https://meta.quiltmc.org/v3/versions/loader/{mc_filter}"
                    if mc_filter
                    else "https://meta.quiltmc.org/v3/versions/loader"
                )
                loader_task = client.get(loader_url)
                lr, gr = await asyncio.gather(loader_task, game_task)

                game_vers = sorted(
                    [g["version"] for g in (gr.json() if gr.status_code == 200 else []) if g.get("stable")],
                    key=_mc_version_sort_key,
                    reverse=True,
                )[:100]
                raw_loaders = (lr.json() if lr.status_code == 200 else [])[:100]
                for idx, entry in enumerate(raw_loaders):
                    ld = entry.get("loader") if isinstance(entry, dict) and "loader" in entry else entry
                    v = ld.get("version") if isinstance(ld, dict) else None
                    if not v:
                        continue
                    ch = _detect_channel_from_str(v)
                    badge = f" ({ch.capitalize()}{' • Terbaru' if idx == 0 else ''})"
                    results.append({
                        "id": v,
                        "label": f"Quilt Loader {v}{badge}",
                        "channel": ch,
                        "supported_mc_versions": [mc_filter] if mc_filter else game_vers,
                    })
        except Exception:
            pass

    if not results:
        fallback_mc = await fetch_minecraft_versions()
        results.append({
            "id": f"{plat}-latest",
            "label": f"{plat.capitalize()} Latest Release",
            "channel": "release",
            "supported_mc_versions": fallback_mc,
        })

    meta_cache[cache_key] = results[:100]
    return meta_cache[cache_key]


# ==============================================================================
# 1. MODRINTH CONNECTOR
# ==============================================================================
async def get_compatible_version(
    client: httpx.AsyncClient,
    project_id: str,
    target_mc: str,
    target_loader: str,
    stable_only: bool,
) -> dict | None:
    params = {"game_versions": json.dumps([target_mc])}
    if target_loader and target_loader.lower() not in ("all", "none", "auto"):
        params["loaders"] = json.dumps([target_loader])
    resp = await client.get(f"{MODRINTH_BASE}/project/{project_id}/version", params=params)
    if resp.status_code != 200:
        return None
    versions = resp.json()
    if stable_only:
        stable = [v for v in versions if v.get("version_type") == "release"]
        if stable:
            versions = stable
    return versions[0] if versions else None


async def search_modrinth_catalog(
    client: httpx.AsyncClient,
    query: str,
    project_type: str,
    mc_version: str,
    loader: str,
    stable_only: bool,
) -> list[dict]:
    facets = [[f"project_type:{project_type}"], [f"versions:{mc_version}"]]
    if loader and loader != "all":
        facets.append([f"categories:{loader}"])

    resp = await client.get(
        f"{MODRINTH_BASE}/search",
        params={"query": query, "facets": json.dumps(facets), "limit": 15},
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

    out = []
    for h in hits:
        pid = h["project_id"]
        slug = h.get("slug") or pid
        ver_obj = ver_map.get(pid)
        if not ver_obj:
            continue
        pfile = _pick_primary_file(ver_obj.get("files") or [])
        if not pfile:
            continue
        changelog_txt = ver_obj.get("changelog") or ""
        out.append({
            "original_filename": pfile["filename"],
            "provider": "modrinth",
            "project_id": pid,
            "project_name": h.get("title") or pid,
            "project_url": f"https://modrinth.com/{project_type}/{slug}",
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
    return out


# ==============================================================================
# 2. HANGAR (PAPERMC) CONNECTOR
# ==============================================================================
async def search_hangar_fallback(
    client: httpx.AsyncClient,
    sem: asyncio.Semaphore,
    query_name: str,
    target_loader: str,
) -> dict | None:
    platform_map = {"paper": "PAPER", "purpur": "PAPER", "folia": "PAPER", "velocity": "VELOCITY"}
    hangar_platform = platform_map.get(target_loader.lower())
    if not hangar_platform or not query_name:
        return None
    async with sem:
        try:
            r = await client.get(f"{HANGAR_BASE}/projects", params={"q": query_name, "limit": 3}, timeout=8.0)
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
                    params={"platform": hangar_platform, "limit": 5},
                    timeout=8.0,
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
                            "project_url": f"https://hangar.papermc.io/{owner}/{slug}",
                            "icon_url": proj.get("avatarUrl"),
                            "latest_version": ver.get("name"),
                            "download_url": dl_url,
                            "download_filename": (dl.get("fileInfo") or {}).get("name") or f"{slug}-{ver.get('name')}.jar",
                            "changelog": ver.get("description") or "",
                            "breaking": bool(BREAKING_PATTERN.search(ver.get("description") or "")),
                        }
        except Exception:
            return None
    return None


async def search_hangar_catalog(
    client: httpx.AsyncClient,
    query: str,
    mc_version: str,
    loader: str,
) -> list[dict]:
    platform_map = {"paper": "PAPER", "purpur": "PAPER", "folia": "PAPER", "velocity": "VELOCITY", "all": "PAPER"}
    hangar_platform = platform_map.get(loader.lower(), "PAPER")
    try:
        r = await client.get(
            f"{HANGAR_BASE}/projects",
            params={"q": query, "platform": hangar_platform, "limit": 12},
            timeout=10.0,
        )
        if r.status_code != 200:
            return []
        projects = r.json().get("result") or []
        sem = asyncio.Semaphore(6)

        async def _fetch_ver(proj: dict):
            async with sem:
                ns = proj.get("namespace") or {}
                owner, slug = ns.get("owner"), ns.get("slug")
                if not owner or not slug:
                    return None
                vr = await client.get(
                    f"{HANGAR_BASE}/projects/{owner}/{slug}/versions",
                    params={"platform": hangar_platform, "limit": 5},
                    timeout=8.0,
                )
                if vr.status_code != 200:
                    return None
                for ver in vr.json().get("result") or []:
                    plat_deps = (ver.get("platformDependencies") or {}).get(hangar_platform) or []
                    if mc_version and plat_deps and mc_version not in plat_deps:
                        continue
                    dl = (ver.get("downloads") or {}).get(hangar_platform) or {}
                    dl_url = dl.get("downloadUrl") or dl.get("externalUrl")
                    fname = (dl.get("fileInfo") or {}).get("name") or f"{slug}-{ver.get('name')}.jar"
                    return {
                        "original_filename": fname,
                        "provider": "hangar",
                        "project_id": f"{owner}/{slug}",
                        "project_name": proj.get("name") or slug,
                        "project_url": f"https://hangar.papermc.io/{owner}/{slug}",
                        "icon_url": proj.get("avatarUrl"),
                        "current_version": None,
                        "latest_version": ver.get("name"),
                        "status": "update_available" if dl_url else "unsupported_target",
                        "download_url": dl_url,
                        "download_filename": fname,
                        "sha1": None,
                        "sha512": None,
                        "file_size": (dl.get("fileInfo") or {}).get("sizeBytes") or 0,
                        "environment": "server-only",
                        "changelog": (ver.get("description") or "")[:1500],
                        "breaking": False,
                        "conflict": None,
                        "is_dependency": False,
                        "stored_fallback_path": None,
                    }
                return None

        items = await asyncio.gather(*[_fetch_ver(p) for p in projects])
        return [x for x in items if x]
    except Exception:
        return []


# ==============================================================================
# 3. SPIGOTMC (SPIGET API) CONNECTOR
# ==============================================================================
async def search_spigot_fallback(
    client: httpx.AsyncClient,
    sem: asyncio.Semaphore,
    query_name: str,
) -> dict | None:
    if not query_name or len(query_name) < 2:
        return None
    async with sem:
        try:
            q_enc = urllib.parse.quote(query_name)
            r = await client.get(
                f"{SPIGET_BASE}/search/resources/{q_enc}",
                params={"size": 5, "sort": "-downloads"},
                timeout=8.0,
            )
            if r.status_code != 200:
                return None
            for res in r.json() or []:
                rname = str(res.get("name") or "")
                if rname.lower() != query_name.lower() and not rname.lower().startswith(query_name.lower()):
                    continue
                rid = res.get("id")
                if not rid:
                    continue
                vr = await client.get(f"{SPIGET_BASE}/resources/{rid}/versions/latest", timeout=6.0)
                ver_name = vr.json().get("name") if vr.status_code == 200 else "Latest"
                is_external = bool(res.get("external")) or bool(res.get("premium"))
                dl_url = None if is_external else f"{SPIGET_BASE}/resources/{rid}/download"
                icon_path = (res.get("icon") or {}).get("url")
                icon_url = f"https://www.spigotmc.org/{icon_path}" if icon_path else None
                safe_slug = re.sub(r"[^a-zA-Z0-9_-]+", "-", rname).strip("-") or str(rid)
                return {
                    "provider": "spigotmc",
                    "project_id": str(rid),
                    "project_name": rname,
                    "project_url": f"https://www.spigotmc.org/resources/{rid}/",
                    "icon_url": icon_url,
                    "latest_version": ver_name,
                    "download_url": dl_url,
                    "download_filename": f"{safe_slug}-{ver_name}.jar",
                    "changelog": res.get("tag") or "",
                    "breaking": False,
                }
        except Exception:
            return None
    return None


async def search_spigot_catalog(
    client: httpx.AsyncClient,
    query: str,
    mc_version: str,
) -> list[dict]:
    term = query.strip() or "essentials"
    try:
        q_enc = urllib.parse.quote(term)
        r = await client.get(
            f"{SPIGET_BASE}/search/resources/{q_enc}",
            params={"size": 12, "sort": "-downloads"},
            timeout=10.0,
        )
        if r.status_code != 200:
            return []
        resources = r.json() or []
        sem = asyncio.Semaphore(6)

        async def _build_item(res: dict):
            async with sem:
                rid = res.get("id")
                if not rid:
                    return None
                tested = [str(v) for v in (res.get("testedVersions") or [])]
                if mc_version and tested:
                    major_minor = ".".join(mc_version.split(".")[:2])
                    if mc_version not in tested and major_minor not in tested:
                        return None
                vr = await client.get(f"{SPIGET_BASE}/resources/{rid}/versions/latest", timeout=6.0)
                ver_name = vr.json().get("name") if vr.status_code == 200 else "Latest"
                is_external = bool(res.get("external")) or bool(res.get("premium"))
                dl_url = None if is_external else f"{SPIGET_BASE}/resources/{rid}/download"
                icon_path = (res.get("icon") or {}).get("url")
                icon_url = f"https://www.spigotmc.org/{icon_path}" if icon_path else None
                rname = str(res.get("name") or f"Spigot-{rid}")
                safe_slug = re.sub(r"[^a-zA-Z0-9_-]+", "-", rname).strip("-") or str(rid)
                return {
                    "original_filename": f"{safe_slug}-{ver_name}.jar",
                    "provider": "spigotmc",
                    "project_id": str(rid),
                    "project_name": rname,
                    "project_url": f"https://www.spigotmc.org/resources/{rid}/",
                    "icon_url": icon_url,
                    "current_version": None,
                    "latest_version": ver_name,
                    "status": "update_available" if dl_url else "unsupported_target",
                    "download_url": dl_url,
                    "download_filename": f"{safe_slug}-{ver_name}.jar",
                    "sha1": None,
                    "sha512": None,
                    "file_size": 0,
                    "environment": "server-only",
                    "changelog": str(res.get("tag") or ""),
                    "breaking": False,
                    "conflict": None,
                    "is_dependency": False,
                    "stored_fallback_path": None,
                }

        items = await asyncio.gather(*[_build_item(r) for r in resources])
        return [x for x in items if x]
    except Exception:
        return []


# ==============================================================================
# 4 & 5. CURSEFORGE & BUKKITDEV CONNECTOR
# ==============================================================================
def _cf_class_id(project_type: str, force_bukkit: bool = False) -> int:
    if force_bukkit or project_type == "plugin":
        return 5      # Bukkit Plugins (CurseForge + dev.bukkit.org)
    if project_type == "shader":
        return 6552   # Shaders
    if project_type == "resourcepack":
        return 12     # Resource Packs
    return 6          # Mods


def _cf_loader_id(loader: str) -> int | None:
    mapping = {"forge": 1, "fabric": 4, "quilt": 5, "neoforge": 6}
    return mapping.get(loader.lower())


async def match_curseforge_fingerprints(
    client: httpx.AsyncClient,
    jars: list[dict],
    target_mc: str,
    target_loader: str,
) -> dict[int, dict]:
    api_key = os.getenv("CURSEFORGE_API_KEY", "").strip()
    if not api_key or not jars:
        return {}
    fps = [j["murmur2"] for j in jars if j.get("murmur2")]
    if not fps:
        return {}
    try:
        r = await client.post(
            f"{CURSEFORGE_API_BASE}/fingerprints/432",
            headers=_curseforge_headers(),
            json={"fingerprints": fps},
            timeout=12.0,
        )
        if r.status_code != 200:
            return {}
        exact = ((r.json().get("data") or {}).get("exactMatches")) or []
        out: dict[int, dict] = {}
        loader_type = _cf_loader_id(target_loader)
        for match in exact:
            mod_id = match.get("id")
            matched_file = match.get("file") or {}
            fp = matched_file.get("fileFingerprint")
            if not mod_id or not fp:
                continue
            mod_res = await client.get(f"{CURSEFORGE_API_BASE}/mods/{mod_id}", headers=_curseforge_headers(), timeout=8.0)
            mod_data = (mod_res.json().get("data") or {}) if mod_res.status_code == 200 else {}
            files_params: dict = {"gameVersion": target_mc, "pageSize": 5}
            if loader_type:
                files_params["modLoaderType"] = loader_type
            f_res = await client.get(
                f"{CURSEFORGE_API_BASE}/mods/{mod_id}/files",
                headers=_curseforge_headers(),
                params=files_params,
                timeout=8.0,
            )
            latest_files = ((f_res.json().get("data")) or []) if f_res.status_code == 200 else []
            best_file = latest_files[0] if latest_files else None
            slug = mod_data.get("slug") or str(mod_id)
            is_bukkit = mod_data.get("classId") == 5
            out[int(fp)] = {
                "provider": "bukkitdev" if is_bukkit else "curseforge",
                "project_id": str(mod_id),
                "project_name": mod_data.get("name") or slug,
                "project_url": f"https://dev.bukkit.org/projects/{slug}" if is_bukkit else f"https://www.curseforge.com/minecraft/mc-mods/{slug}",
                "icon_url": (mod_data.get("logo") or {}).get("thumbnailUrl"),
                "current_version": matched_file.get("displayName"),
                "latest_version": best_file.get("displayName") if best_file else None,
                "download_url": best_file.get("downloadUrl") if best_file else None,
                "download_filename": best_file.get("fileName") if best_file else matched_file.get("fileName"),
                "file_size": best_file.get("fileLength") if best_file else 0,
            }
        return out
    except Exception:
        return {}


async def search_curseforge_or_bukkit_catalog(
    client: httpx.AsyncClient,
    query: str,
    project_type: str,
    mc_version: str,
    loader: str,
    force_bukkit: bool = False,
) -> list[dict]:
    class_id = _cf_class_id(project_type, force_bukkit=force_bukkit)
    provider_tag = "bukkitdev" if (force_bukkit or class_id == 5) else "curseforge"
    api_key = os.getenv("CURSEFORGE_API_KEY", "").strip()

    params: dict = {
        "gameId": 432,
        "classId": class_id,
        "searchFilter": query,
        "pageSize": 15,
        "sortField": 2,  # Popularity
        "sortOrder": "desc",
    }
    if mc_version:
        params["gameVersion"] = mc_version
    lid = _cf_loader_id(loader)
    if lid and class_id == 6:
        params["modLoaderType"] = lid

    endpoint = f"{CURSEFORGE_API_BASE}/mods/search" if api_key else CURSEFORGE_WEB_SEARCH
    headers = _curseforge_headers() if api_key else HEADERS

    try:
        r = await client.get(endpoint, params=params, headers=headers, timeout=12.0)
        if r.status_code != 200:
            return []
        mods = (r.json().get("data")) or []
        out = []
        for m in mods:
            mid = m.get("id")
            slug = m.get("slug") or str(mid)
            name = m.get("name") or slug
            logo = (m.get("logo") or {}).get("thumbnailUrl")
            latest_files = m.get("latestFiles") or []
            chosen_file = None
            for lf in latest_files:
                gvers = [str(x) for x in (lf.get("gameVersions") or [])]
                if not mc_version or mc_version in gvers:
                    chosen_file = lf
                    break
            if not chosen_file and latest_files:
                chosen_file = latest_files[0]

            dl_url = chosen_file.get("downloadUrl") if chosen_file else None
            fname = chosen_file.get("fileName") if chosen_file else f"{slug}.jar"
            ver_name = chosen_file.get("displayName") if chosen_file else "Latest"

            if provider_tag == "bukkitdev":
                proj_url = f"https://dev.bukkit.org/projects/{slug}"
                env = "server-only"
            else:
                section = "shaders" if class_id == 6552 else ("texture-packs" if class_id == 12 else "mc-mods")
                proj_url = f"https://www.curseforge.com/minecraft/{section}/{slug}"
                env = "client-only" if class_id in (6552, 12) else "universal"

            out.append({
                "original_filename": fname,
                "provider": provider_tag,
                "project_id": str(mid),
                "project_name": name,
                "project_url": proj_url,
                "icon_url": logo,
                "current_version": None,
                "latest_version": ver_name,
                "status": "update_available" if dl_url else "unsupported_target",
                "download_url": dl_url,
                "download_filename": fname,
                "sha1": None,
                "sha512": None,
                "file_size": (chosen_file or {}).get("fileLength") or 0,
                "environment": env,
                "changelog": str(m.get("summary") or "")[:1000],
                "breaking": False,
                "conflict": None,
                "is_dependency": False,
                "stored_fallback_path": None,
            })
        return out
    except Exception:
        return []


# ==============================================================================
# 6. GITHUB RELEASES CONNECTOR
# ==============================================================================
async def search_github_repo_release(
    client: httpx.AsyncClient,
    sem: asyncio.Semaphore,
    repo: str,
    target_mc: str,
    target_loader: str,
) -> dict | None:
    if not repo or "/" not in repo:
        return None
    async with sem:
        try:
            r = await client.get(
                f"{GITHUB_API_BASE}/repos/{repo}/releases",
                headers=_github_headers(),
                params={"per_page": 8},
                timeout=8.0,
            )
            if r.status_code != 200:
                return None
            releases = r.json() or []
            for rel in releases:
                if rel.get("draft"):
                    continue
                tag_name = str(rel.get("tag_name") or rel.get("name") or "")
                assets = rel.get("assets") or []
                jar_assets = [
                    a for a in assets
                    if str(a.get("name", "")).lower().endswith(".jar")
                    and not any(x in str(a.get("name", "")).lower() for x in ("-sources", "-dev", "-javadoc", "-api"))
                ]
                if not jar_assets:
                    continue
                # Prioritaskan asset yang cocok dengan loader / versi MC
                best_asset = None
                for a in jar_assets:
                    aname = a["name"].lower()
                    if target_loader in aname and target_mc in aname:
                        best_asset = a
                        break
                if not best_asset:
                    for a in jar_assets:
                        aname = a["name"].lower()
                        if target_mc in aname or target_mc in tag_name.lower():
                            best_asset = a
                            break
                if not best_asset:
                    best_asset = jar_assets[0]

                return {
                    "provider": "github",
                    "project_id": repo,
                    "project_name": repo.split("/")[-1],
                    "project_url": f"https://github.com/{repo}/releases",
                    "icon_url": f"https://github.com/{repo.split('/')[0]}.png?size=64",
                    "latest_version": tag_name or best_asset["name"],
                    "download_url": best_asset.get("browser_download_url"),
                    "download_filename": best_asset.get("name"),
                    "file_size": best_asset.get("size") or 0,
                    "changelog": str(rel.get("body") or "")[:1500],
                    "breaking": bool(BREAKING_PATTERN.search(str(rel.get("body") or ""))),
                }
        except Exception:
            return None
    return None


async def search_github_catalog(
    client: httpx.AsyncClient,
    query: str,
    project_type: str,
    mc_version: str,
    loader: str,
) -> list[dict]:
    q_parts = [query.strip() or "minecraft", "minecraft"]
    if project_type == "plugin":
        q_parts.append("plugin")
    elif project_type == "shader":
        q_parts.append("shader")
    elif project_type == "resourcepack":
        q_parts.append("resourcepack")
    elif loader and loader != "all":
        q_parts.append(loader)

    try:
        r = await client.get(
            f"{GITHUB_API_BASE}/search/repositories",
            headers=_github_headers(),
            params={"q": " ".join(q_parts), "sort": "stars", "order": "desc", "per_page": 10},
            timeout=10.0,
        )
        if r.status_code != 200:
            return []
        repos = (r.json().get("items")) or []
        sem = asyncio.Semaphore(5)

        async def _check_repo(rp: dict):
            full_name = rp.get("full_name")
            if not full_name:
                return None
            rel_hit = await search_github_repo_release(client, sem, full_name, mc_version, loader)
            if rel_hit:
                return {
                    "original_filename": rel_hit["download_filename"],
                    "provider": "github",
                    "project_id": full_name,
                    "project_name": rp.get("name") or full_name,
                    "project_url": rp.get("html_url") or f"https://github.com/{full_name}",
                    "icon_url": (rp.get("owner") or {}).get("avatar_url"),
                    "current_version": None,
                    "latest_version": rel_hit["latest_version"],
                    "status": "update_available",
                    "download_url": rel_hit["download_url"],
                    "download_filename": rel_hit["download_filename"],
                    "sha1": None,
                    "sha512": None,
                    "file_size": rel_hit["file_size"],
                    "environment": "server-only" if project_type == "plugin" else "universal",
                    "changelog": str(rp.get("description") or rel_hit["changelog"])[:1000],
                    "breaking": False,
                    "conflict": None,
                    "is_dependency": False,
                    "stored_fallback_path": None,
                }
            return {
                "original_filename": f"{rp.get('name', 'repo')}.jar",
                "provider": "github",
                "project_id": full_name,
                "project_name": rp.get("name") or full_name,
                "project_url": rp.get("html_url") or f"https://github.com/{full_name}",
                "icon_url": (rp.get("owner") or {}).get("avatar_url"),
                "current_version": None,
                "latest_version": "Source / Repo",
                "status": "unsupported_target",
                "download_url": None,
                "download_filename": f"{rp.get('name', 'repo')}.jar",
                "sha1": None,
                "sha512": None,
                "file_size": 0,
                "environment": "universal",
                "changelog": str(rp.get("description") or "Buka repositori GitHub untuk melihat rilis.")[:1000],
                "breaking": False,
                "conflict": None,
                "is_dependency": False,
                "stored_fallback_path": None,
            }

        items = await asyncio.gather(*[_check_repo(rp) for rp in repos])
        return [x for x in items if x]
    except Exception:
        return []


# ==============================================================================
# 7. PLANETMINECRAFT CONNECTOR
# ==============================================================================
async def search_planetminecraft_catalog(
    client: httpx.AsyncClient,
    query: str,
    project_type: str,
    mc_version: str,
) -> list[dict]:
    rss_map = {
        "mod": "https://www.planetminecraft.com/rss/mods/",
        "resourcepack": "https://www.planetminecraft.com/rss/texture-packs/",
        "shader": "https://www.planetminecraft.com/rss/mods/",
        "plugin": "https://www.planetminecraft.com/rss/data-packs/",
    }
    web_section = {
        "mod": "mods",
        "resourcepack": "texture-packs",
        "shader": "shaders",
        "plugin": "data-packs",
    }.get(project_type, "mods")

    q_clean = query.strip()
    search_url = f"https://www.planetminecraft.com/{web_section}/?keywords={urllib.parse.quote(q_clean)}"
    results: list[dict] = []

    try:
        r = await client.get(rss_map.get(project_type, "https://www.planetminecraft.com/rss/mods/"), timeout=8.0)
        if r.status_code == 200 and "<item>" in r.text:
            root = ET.fromstring(r.text)
            for item in root.findall(".//item"):
                title = (item.findtext("title") or "").strip()
                link = (item.findtext("link") or "").strip()
                desc = re.sub(r"<[^>]+>", "", item.findtext("description") or "").strip()
                if q_clean and q_clean.lower() not in title.lower() and q_clean.lower() not in desc.lower():
                    continue
                if title and link:
                    results.append({
                        "original_filename": f"{re.sub(r'[^a-zA-Z0-9_-]+', '_', title)}.zip",
                        "provider": "planetminecraft",
                        "project_id": link,
                        "project_name": title,
                        "project_url": link,
                        "icon_url": None,
                        "current_version": None,
                        "latest_version": mc_version or "PMC",
                        "status": "unsupported_target",
                        "download_url": None,
                        "download_filename": f"{title}.zip",
                        "sha1": None,
                        "sha512": None,
                        "file_size": 0,
                        "environment": "client-only" if project_type in ("resourcepack", "shader") else "universal",
                        "changelog": desc[:600],
                        "breaking": False,
                        "conflict": None,
                        "is_dependency": False,
                        "stored_fallback_path": None,
                    })
                if len(results) >= 8:
                    break
    except Exception:
        pass

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 70 dari 151
FILE-INI          : part_070_dari_151.md
KATA-GLOBAL       : #278,250 s.d. #282,256 dari 650,101 kata
SHA256-ISI        : 482bbf60231d
ID-KELUAR         : [BATAS-070]  --> cocokkan dengan ID-MASUK di awal part_071_dari_151.md
BERLANJUT-KE      : part_071_dari_151.md (dimulai di kata global #282,257)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... "conflict": None, "is_dependency": False, "stored_fallback_path": None, }) if len(results) >= 8: break except Exception: pass"
AWAL-BAGIAN-BARU  : "# Selalu sertakan tautan pencarian langsung ke katalog PlanetMinecraft results.insert(0, { "original_filename": f"planetminecraft_{web_section}.html", "provider": "planetminecraft", ..."
=============================================================== -->
