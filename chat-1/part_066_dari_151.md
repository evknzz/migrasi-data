<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 66 dari 151
FILE-INI          : part_066_dari_151.md
KATA-GLOBAL       : #261,772 s.d. #265,959 dari 650,101 kata (4,188 kata)
SHA256-ISI        : 824468d21586
ID-MASUK          : [BATAS-065]  <-- cocokkan dengan ID-KELUAR di akhir part_065_dari_151.md
TERSAMBUNG-DARI   : part_065_dari_151.md (berakhir di kata global #261,771)
AKHIR-BAGIAN-LALU : "... py-2.5 rounded-xl text-white text-sm font-bold shadow-xs" > 🔗 Buat Link Snapshot Publik </button> </div> )}"
AWAL-BAGIAN-INI   : "{sharedUrl && ( <div className="p-4 rounded-2xl bg-emerald-500/15 border border-emerald-500/40 text-sm flex items-center justify-between"> <span> 🌸 ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
            {sharedUrl && (
              <div className="p-4 rounded-2xl bg-emerald-500/15 border border-emerald-500/40 text-sm flex items-center justify-between">
                <span>
                  🌸 Tautan publik siap dibagikan ke pemain:{" "}
                  <a href={sharedUrl} style={{ color: "var(--accent-text)" }} className="underline font-bold">
                    {typeof window !== "undefined" ? `${window.location.origin}${sharedUrl}` : sharedUrl}
                  </a>
                </span>
              </div>
            )}
          </section>
        )}

        {/* Modal Changelog */}
        {changelogModal && (
          <div className="fixed inset-0 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4 z-50">
            <div
              style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
              className="border rounded-3xl max-w-lg w-full p-6 space-y-4 shadow-2xl"
            >
              <div className="flex items-center justify-between">
                <h3 className="font-extrabold">
                  Release Notes: {changelogModal.project_name} ({changelogModal.latest_version})
                </h3>
                <button
                  onClick={() => setChangelogModal(null)}
                  style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)" }}
                  className="w-8 h-8 rounded-full font-bold"
                >
                  ✕
                </button>
              </div>
              <pre
                style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)" }}
                className="text-xs whitespace-pre-wrap border p-4 rounded-2xl max-h-72 overflow-y-auto"
              >
                {changelogModal.changelog}
              </pre>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
EOF
Verifikasi: Berkas globals.css dan PackWorkspace.tsx berhasil diperbarui tanpa galat penulisan file.

3. Rebuild Container & Verifikasi Urutan Versi Paper
Jalankan pembangunan ulang container dan uji endpoint /api/platform-versions?platform=paper untuk memastikan versi Paper terbaru muncul di baris teratas:

Bash
cd /opt/mc-pack-updater && docker compose up -d --build && sleep 3
curl -s "http://127.0.0.1:8096/api/platform-versions?platform=paper" | python3 -m json.tool | head -n 22
Verifikasi: Output JSON menampilkan versi Paper terbaru (seperti 26.x atau 1.21.x) dengan label • Terbaru di urutan paling atas hingga total 100 versi; muat ulang [https://mcupdater.evdev.my.id](https://mcupdater.evdev.my.id) dengan Ctrl+F5 untuk mencoba filter kompatibilitas dua arah, pemilih 14 tema, serta sakelar Salju: ON/OFF pada tema Spesial Natal.

masih terdapat eror, tapi sistem ini sudah bagus. tapi aku ingin ada yang ditambah, saat upload file ke website, ada animasi uploadnya saat laptop mengunggah folder ke website. lalu aku ingin agar UI nya lebih smooth saat memilih target platform. soalnya kayak geser gitu UI nya pas ganti ganti target platform. lalu untuk memuat versi, buat kata-kata simpel aja. jangan disebutkan 100 versi terbaru, cukup tambahkan animasi loading. lalu untuk pilihan tema diatas, tolong pindahkan. aku ingin ada titik tiga di pojok kanan yang berisi menu-menu tombol dan pengaturan. lalu untuk pemilihan versi mod loader, tolong buatkan filter untuk release, beta, alpha

Galat HTTP 413 pada unggahan plugins.zip (158.60 MB) muncul karena batas ukuran satu permintaan HTTP pada proxy gratis Cloudflare adalah 100 MB. Untuk mengatasinya, sistem unggahan kini dipecah otomatis menjadi potongan 15 MB per chunk sehingga file ratusan megabyte tetap lolos melewati Cloudflare Tunnel sekaligus menampilkan animasi progres unggah (upload) secara real-time sebelum masuk ke tahap pemindaian.

Selain perbaikan tersebut, pembaruan berikut juga menambahkan:

Menu Titik Tiga (⋮) di Pojok Kanan Atas: Menyimpan tombol navigasi mode, pengaturan filter rilis, sakelar efek salju Natal, serta pemilih 14 tema agar area header bersih.

Transisi UI Stabil (Zero Layout Shift): Tinggi elemen dan kolom grid dikunci dengan transisi halus sehingga tampilan tidak bergeser saat mengganti Target Platform.

Filter Channel Versi Loader (Semua, Release, Beta, Alpha): Terpasang langsung pada pemilihan versi Mod Loader / Server, disertai teks pemuatan singkat dan ikon spinner.

1. Perbarui Backend (Chunked Upload + Tag Channel Release / Beta / Alpha)
Jalankan perintah berikut di terminal server Ubuntu Anda untuk memperbarui providers.py dan main.py pada /opt/mc-pack-updater:

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/app/services/providers.py
import asyncio
import json
import re
from cachetools import TTLCache
import httpx

MODRINTH_BASE = "https://api.modrinth.com/v2"
HANGAR_BASE = "https://hangar.papermc.io/api/v1"
PAPER_FILL_BASE = "https://fill.papermc.io/v3"
HEADERS = {"User-Agent": "evdev-mc-pack-updater/1.3 (https://mcupdater.evdev.my.id)"}

meta_cache = TTLCache(maxsize=64, ttl=1800)
BREAKING_PATTERN = re.compile(r"(breaking|config\s*reset|migration|incompatible|wipe)", re.IGNORECASE)


def _mc_version_sort_key(v: str):
    """Mengurutkan versi Minecraft secara semantik dari yang paling baru."""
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
    """Mengambil daftar versi loader/server dengan klasifikasi channel release, beta, dan alpha."""
    plat = platform.lower().strip()
    mc_filter = (mc_version or "").strip()
    cache_key = f"plat_vers_v2_{plat}_{mc_filter}"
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

    async with httpx.AsyncClient(headers=HEADERS, timeout=20.0) as client:
        hash_map = {}
        try:
            hash_resp = await client.post(
                f"{MODRINTH_BASE}/version_files",
                json={"hashes": sha1_list, "algorithm": "sha1"},
            )
            if hash_resp.status_code == 200:
                hash_map = hash_resp.json()
        except Exception:
            hash_map = {}

        project_ids = list({v["project_id"] for v in hash_map.values() if v.get("project_id")})
        projects_map: dict[str, dict] = {}
        if project_ids:
            try:
                proj_resp = await client.get(
                    f"{MODRINTH_BASE}/projects",
                    params={"ids": json.dumps(project_ids)},
                )
                if proj_resp.status_code == 200:
                    for p in proj_resp.json():
                        projects_map[p["id"]] = p
            except Exception:
                pass

        target_tasks = {
            pid: asyncio.create_task(
                get_compatible_version(client, pid, target_mc, target_loader, stable_only)
            )
            for pid in project_ids
        }
        target_versions = {pid: await task for pid, task in target_tasks.items()}

        hangar_sem = asyncio.Semaphore(8)
        unmatched_indices = [idx for idx, j in enumerate(jars) if j["sha1"] not in hash_map]
        hangar_tasks = {
            idx: asyncio.create_task(
                search_hangar_fallback(client, hangar_sem, jars[idx]["meta"]["name"], target_loader)
            )
            for idx in unmatched_indices
        }
        hangar_results = {idx: await task for idx, task in hangar_tasks.items()}

        for idx, j in enumerate(jars):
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

            hangar_hit = hangar_results.get(idx)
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

            stored_name = f"{j['sha1'][:12]}_{j['filename']}"
            stored_path = f"{unknown_storage_dir}/{stored_name}"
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

        missing_dep_ids = [pid for pid in pending_required_deps if pid not in present_project_ids]
        if missing_dep_ids:
            try:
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
            except Exception:
                pass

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

cat << 'EOF' > /opt/mc-pack-updater/backend/app/main.py
import os
import re
import shutil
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
    fetch_platform_versions,
    get_compatible_version,
    resolve_uploaded_jars,
    search_catalog,
    _pick_primary_file,
)


@asynccontextmanager
async def lifespan(app: FastAPI):
    await init_db()
    os.makedirs(os.path.join(DATA_DIR, "temp_chunks"), exist_ok=True)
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


@app.get("/api/platform-versions")
async def get_platform_versions(platform: str = Query(...), mc_version: str | None = Query(None)):
    versions = await fetch_platform_versions(platform, mc_version)
    return {"platform": platform, "versions": versions}


async def _process_archive_bytes(
    raw: bytes,
    filename: str,
    target_mc_version: str,
    target_platform: str,
    loader_version: str,
    stable_only: bool,
):
    try:
        jars, majority_mc, majority_loader = extract_jars_from_archive(raw, filename)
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
        "loader_version": loader_version,
        "items": items,
    }


@app.post("/api/scan/upload")
async def scan_upload(
    file: UploadFile = File(...),
    target_mc_version: str = Form("auto"),
    target_platform: str = Form("auto"),
    loader_version: str = Form("auto"),
    stable_only: bool = Form(True),
):
    raw = await file.read()
    return await _process_archive_bytes(
        raw, file.filename or "upload.zip", target_mc_version, target_platform, loader_version, stable_only
    )


@app.post("/api/scan/chunk")
async def upload_chunk(
    upload_id: str = Form(...),
    chunk_index: int = Form(...),
    total_chunks: int = Form(...),
    chunk: UploadFile = File(...),
):
    safe_id = re.sub(r"[^a-zA-Z0-9_-]", "", upload_id)
    if not safe_id:
        raise HTTPException(status_code=400, detail="Invalid upload_id")
    chunk_dir = os.path.join(DATA_DIR, "temp_chunks", safe_id)
    os.makedirs(chunk_dir, exist_ok=True)
    part_path = os.path.join(chunk_dir, f"part_{chunk_index:05d}")
    with open(part_path, "wb") as f:
        f.write(await chunk.read())
    return {"ok": True, "chunk_index": chunk_index, "total_chunks": total_chunks}


@app.post("/api/scan/complete")
async def complete_chunked_scan(
    upload_id: str = Form(...),
    filename: str = Form(...),
    total_chunks: int = Form(...),
    target_mc_version: str = Form("auto"),
    target_platform: str = Form("auto"),
    loader_version: str = Form("auto"),
    stable_only: bool = Form(True),
):
    safe_id = re.sub(r"[^a-zA-Z0-9_-]", "", upload_id)
    chunk_dir = os.path.join(DATA_DIR, "temp_chunks", safe_id)
    if not os.path.isdir(chunk_dir):
        raise HTTPException(status_code=404, detail="Sesi unggahan tidak ditemukan.")

    try:
        buf = bytearray()
        for idx in range(total_chunks):
            part_path = os.path.join(chunk_dir, f"part_{idx:05d}")
            if not os.path.exists(part_path):
                raise HTTPException(status_code=400, detail=f"Potongan file #{idx + 1} belum lengkap.")
            with open(part_path, "rb") as pf:
                buf.extend(pf.read())
        return await _process_archive_bytes(
            bytes(buf), filename, target_mc_version, target_platform, loader_version, stable_only
        )
    finally:
        shutil.rmtree(chunk_dir, ignore_errors=True)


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
        base_url = os.getenv("PUBLIC_BASE_URL", "https://mcupdater.evdev.my.id")
        try:
            async with httpx.AsyncClient(timeout=10.0) as wh_client:
                await wh_client.post(
                    snap.discord_webhook,
                    json={
                        "embeds": [{
                            "title": f"Update Tersedia: {snap.title} ({snap.target_mc_version})",
                            "description": "\n".join(updated_names[:15]) + f"\n\n[Buka & Unduh Paket]({base_url}/pack/{snap.slug})",
                            "color": 16738740,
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
Verifikasi: Berkas providers.py dan main.py tersimpan tanpa pesan error.

2. Perbarui Frontend (Animasi Upload Real-Time, Menu Titik Tiga ⋮, Filter Channel Loader, & UI Anti-Geser)
Jalankan perintah berikut di terminal server Ubuntu untuk memperbarui globals.css dan PackWorkspace.tsx:

Bash
cat << 'EOF' > /opt/mc-pack-updater/frontend/src/app/globals.css
@tailwind base;
@tailwind components;
@tailwind utilities;

html {
  scrollbar-gutter: stable;
}

@keyframes floatSlow {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-8px) rotate(3deg); }
}

@keyframes uploadRocket {
  0%, 100% { transform: translateY(0px) scale(1); }
  50% { transform: translateY(-10px) scale(1.06); }
}

@keyframes shimmerSlide {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

@keyframes snowFall {
  0% {
    transform: translate3d(0, -10vh, 0) rotate(0deg);
    opacity: 0;
  }
  10% {
    opacity: 0.95;
  }
  50% {
    transform: translate3d(24px, 50vh, 0) rotate(180deg);
  }
  90% {
    opacity: 0.9;
  }
  100% {
    transform: translate3d(-18px, 108vh, 0) rotate(360deg);
    opacity: 0;
  }
}

@keyframes fairyTwinkle {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.45; transform: scale(0.85); }
}

.animate-float-cute {
  animation: floatSlow 2.4s ease-in-out infinite;
}

.animate-upload-pulse {
  animation: uploadRocket 1.2s ease-in-out infinite;
}

.animate-accent-shimmer {
  background: linear-gradient(90deg, var(--accent-from) 0%, var(--accent-to) 45%, #ffffff88 50%, var(--accent-from) 60%, var(--accent-to) 100%);
  background-size: 200% 100%;
  animation: shimmerSlide 2s linear infinite;
}

.animate-snow {
  animation-name: snowFall;
  animation-timing-function: linear;
  animation-iteration-count: infinite;
}

.animate-twinkle {
  animation: fairyTwinkle 1.6s ease-in-out infinite;
}

.candy-cane-bar {
  background: repeating-linear-gradient(
    45deg,
    #dc2626,
    #dc2626 12px,
    #ffffff 12px,
    #ffffff 24px,
    #15803d 24px,
    #15803d 36px,
    #ffffff 36px,
    #ffffff 48px
  );
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/src/components/PackWorkspace.tsx
"use client";

import React, { useEffect, useMemo, useRef, useState } from "react";
import { ItemStatus, PackItem } from "@/types/scanner";

interface LoaderOption {
  id: string;
  label: string;
  channel: "release" | "beta" | "alpha";
  supported_mc_versions: string[];
}

interface Props {
  initialSnapshot?: {
    slug: string;
    title: string;
    target_mc_version: string;
    target_platform: string;
    items: PackItem[];
  };
}

type ThemeCategory = "cuties" | "simple" | "dingin" | "natal";
type LoaderChannelFilter = "all" | "release" | "beta" | "alpha";

interface ThemeConfig {
  id: string;
  category: ThemeCategory;
  name: string;
  emoji: string;
  isDark: boolean;
  isChristmas?: boolean;
  vars: Record<string, string>;
}

const THEMES: ThemeConfig[] = [
  // 4 Tema Cuties Feminim
  {
    id: "cutie-sakura",
    category: "cuties",
    name: "Sakura Milk",
    emoji: "🌸",
    isDark: false,
    vars: {
      "--bg-page": "linear-gradient(135deg, #fff0f6 0%, #fff7fa 50%, #ffffff 100%)",
      "--bg-card": "rgba(255, 255, 255, 0.94)",
      "--bg-subtle": "#fff5f9",
      "--bg-input": "#ffffff",
      "--border-main": "#fbcfe8",
      "--text-main": "#5b2142",
      "--text-muted": "#864d6d",
      "--accent-from": "#f472b6",
      "--accent-to": "#fb7185",
      "--accent-soft": "#fce7f3",
      "--accent-text": "#db2777",
    },
  },
  {
    id: "cutie-strawberry",
    category: "cuties",
    name: "Strawberry Cream",
    emoji: "🍓",
    isDark: false,
    vars: {
      "--bg-page": "linear-gradient(135deg, #ffe4e6 0%, #fff1f2 50%, #ffffff 100%)",
      "--bg-card": "rgba(255, 255, 255, 0.94)",
      "--bg-subtle": "#fff1f2",
      "--bg-input": "#ffffff",
      "--border-main": "#fecdd3",
      "--text-main": "#6b1d2f",
      "--text-muted": "#9f4a5c",
      "--accent-from": "#fb7185",
      "--accent-to": "#f43f5e",
      "--accent-soft": "#ffe4e6",
      "--accent-text": "#e11d48",
    },
  },
  {
    id: "cutie-peach",
    category: "cuties",
    name: "Peach Blossom",
    emoji: "🍑",
    isDark: false,
    vars: {
      "--bg-page": "linear-gradient(135deg, #fff1eb 0%, #fff7ed 50%, #ffffff 100%)",
      "--bg-card": "rgba(255, 255, 255, 0.94)",
      "--bg-subtle": "#fff7ed",
      "--bg-input": "#ffffff",
      "--border-main": "#fed7aa",
      "--text-main": "#6c2e16",
      "--text-muted": "#9a563c",
      "--accent-from": "#fb923c",
      "--accent-to": "#f472b6",
      "--accent-soft": "#ffedd5",
      "--accent-text": "#ea580c",
    },
  },
  {
    id: "cutie-lavender",
    category: "cuties",
    name: "Lavender Bunny",
    emoji: "🐰",
    isDark: false,
    vars: {
      "--bg-page": "linear-gradient(135deg, #f5f3ff 0%, #fdf4ff 50%, #ffffff 100%)",
      "--bg-card": "rgba(255, 255, 255, 0.94)",
      "--bg-subtle": "#faf5ff",
      "--bg-input": "#ffffff",
      "--border-main": "#e9d5ff",
      "--text-main": "#4c1d6b",
      "--text-muted": "#7e4ea0",
      "--accent-from": "#c084fc",
      "--accent-to": "#f472b6",
      "--accent-soft": "#f3e8ff",
      "--accent-text": "#9333ea",
    },
  },

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 66 dari 151
FILE-INI          : part_066_dari_151.md
KATA-GLOBAL       : #261,772 s.d. #265,959 dari 650,101 kata
SHA256-ISI        : 824468d21586
ID-KELUAR         : [BATAS-066]  --> cocokkan dengan ID-MASUK di awal part_067_dari_151.md
BERLANJUT-KE      : part_067_dari_151.md (dimulai di kata global #265,960)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... "#e9d5ff", "--text-main": "#4c1d6b", "--text-muted": "#7e4ea0", "--accent-from": "#c084fc", "--accent-to": "#f472b6", "--accent-soft": "#f3e8ff", "--accent-text": "#9333ea", }, },"
AWAL-BAGIAN-BARU  : "// 4 Tema Simple { id: "simple-light", category: "simple", name: "Clean Daylight", emoji: "☀️", isDark: ..."
=============================================================== -->
