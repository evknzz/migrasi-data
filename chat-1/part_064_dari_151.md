<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 64 dari 151
FILE-INI          : part_064_dari_151.md
KATA-GLOBAL       : #253,663 s.d. #257,665 dari 650,101 kata (4,003 kata)
SHA256-ISI        : 89a2d54f04e4
ID-MASUK          : [BATAS-063]  <-- cocokkan dengan ID-KELUAR di akhir part_063_dari_151.md
TERSAMBUNG-DARI   : part_063_dari_151.md (berakhir di kata global #253,662)
AKHIR-BAGIAN-LALU : "... Download </a> ) : ( <span className="text-xs text-pink-300">—</span> )} </td> </tr> ))} </tbody> </table> </div>"
AWAL-BAGIAN-INI   : "{/* Simpan Snapshot Publik */} {!initialSnapshot && ( <div className="bg-white/90 border border-pink-200 rounded-3xl p-5 shadow-md ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
            {/* Simpan Snapshot Publik */}
            {!initialSnapshot && (
              <div className="bg-white/90 border border-pink-200 rounded-3xl p-5 shadow-md shadow-pink-100/50 flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3">
                <div className="flex flex-col md:flex-row gap-2.5 flex-1">
                  <input
                    type="text"
                    value={packTitle}
                    onChange={(e) => setPackTitle(e.target.value)}
                    placeholder="Nama Paket (misal: TRPL Survival Plugins)"
                    className="px-3.5 py-2 text-sm bg-white border border-pink-200 rounded-xl text-[#5b2142]"
                  />
                  <input
                    type="url"
                    value={webhookUrl}
                    onChange={(e) => setWebhookUrl(e.target.value)}
                    placeholder="Opsional: Discord Webhook URL untuk notif update"
                    className="px-3.5 py-2 text-sm bg-white border border-pink-200 rounded-xl text-[#5b2142] flex-1"
                  />
                </div>
                <button
                  type="button"
                  onClick={handleSaveSnapshot}
                  className="px-5 py-2.5 rounded-xl bg-gradient-to-r from-pink-400 to-rose-400 hover:from-pink-500 hover:to-rose-500 text-white text-sm font-bold shadow-sm shadow-pink-200"
                >
                  🔗 Buat Link Snapshot Publik
                </button>
              </div>
            )}

            {sharedUrl && (
              <div className="p-4 rounded-2xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm flex items-center justify-between">
                <span>
                  🌸 Tautan publik siap dibagikan ke pemain:{" "}
                  <a href={sharedUrl} className="underline font-bold text-pink-600">
                    {typeof window !== "undefined" ? `${window.location.origin}${sharedUrl}` : sharedUrl}
                  </a>
                </span>
              </div>
            )}
          </section>
        )}

        {/* Modal Changelog */}
        {changelogModal && (
          <div className="fixed inset-0 bg-pink-950/30 backdrop-blur-sm flex items-center justify-center p-4 z-50">
            <div className="bg-white border border-pink-200 rounded-3xl max-w-lg w-full p-6 space-y-4 shadow-2xl">
              <div className="flex items-center justify-between">
                <h3 className="font-extrabold text-[#5b2142]">
                  🌸 Release Notes: {changelogModal.project_name} ({changelogModal.latest_version})
                </h3>
                <button
                  onClick={() => setChangelogModal(null)}
                  className="w-8 h-8 rounded-full bg-pink-50 text-pink-600 hover:bg-pink-100 font-bold"
                >
                  ✕
                </button>
              </div>
              <pre className="text-xs text-[#5b2142] whitespace-pre-wrap bg-pink-50/60 border border-pink-100 p-4 rounded-2xl max-h-72 overflow-y-auto">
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
Verifikasi: Seluruh berkas frontend (globals.css, page.tsx, dan PackWorkspace.tsx) berhasil ditulis ke /opt/mc-pack-updater/frontend/.

3. Rebuild Container & Pastikan Rute api/* di Cloudflare Tunnel
Bangun Ulang & Jalankan Container Docker

Bash
cd /opt/mc-pack-updater && docker compose up -d --build
Verifikasi: Jalankan curl -s "[http://127.0.0.1:8096/api/platform-versions?platform=paper](http://127.0.0.1:8096/api/platform-versions?platform=paper)" | head -c 160 && echo "" dan pastikan keluar JSON berisi daftar build Paper terbaru.

Pastikan Rute api/* pada mcupdater.evdev.my.id di Cloudflare Tunnel

Buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → tab Routes, lalu pastikan subdomain mcupdater.evdev.my.id memiliki rute khusus Path: api/* menuju HTTP 127.0.0.1:8096 berada di atas rute utama mcupdater.evdev.my.id (HTTP 127.0.0.1:8095) agar unggahan .zip/.rar berukuran besar langsung diterima FastAPI tanpa batas proxy Next.js.

Muat ulang [https://mcupdater.evdev.my.id](https://mcupdater.evdev.my.id) dengan Ctrl+F5.

Verifikasi: Halaman tampil dengan tema Cuties Pink & White, dropdown Versi Minecraft terkunci hingga Versi Mod Loader / Server dipilih, dan pemindaian plugins.zip menampilkan animasi loading interaktif hingga daftar plugin muncul tanpa galat JSON.

ada bug dibagian paper, versinya tidak yang terbaru. tolong juga tampilkan seluruh versi (dengan batasan 100 versi terbaru), lalu aku ingin agar pilihan versi minecraft juga dapat mendeteksi loader yang kompatibel. jadi saat memilih versi loader, maka akan muncul versi minecraft yang di support pada pilihan versi minecraft. begitu juga sebaliknya, saat hanya memilih versi minecraft, maka akan muncul versi loader yang mengsupport versi minecraft tersebut. lalu aku ingin pemain dapat memilih tema sendiri, 4 tema cuties feminim, 4 tema simple, 4 tema dingin, 2 tema spesial natal. pada tema spesial natal, tolong tata UI supaya ramai ornamen natalnya, dan juga kasih efek hujan salju saat memilih tema tersebut (Dapat dimatikan).

Bug urutan versi pada Paper terjadi karena endpoint fill.papermc.io/v3/projects/paper sudah mengelompokkan versi terbaru di bagian paling atas respons JSON, sehingga fungsi reversed() membalik urutannya dan menempatkan Paper 1.7.10 di baris pertama.

Berikut pembaruan backend dan frontend untuk memperbaiki urutan versi Paper/Velocity (diurutkan berdasarkan versi semantik terbaru hingga 100 versi), menambahkan filter kompatibilitas dua arah antara Versi Mod Loader/Server dan Versi Minecraft, serta menghadirkan 14 tema tampilan (4 Cuties Feminim, 4 Simple, 4 Dingin, dan 2 Spesial Natal dengan ornamen meriah serta efek hujan salju yang dapat dimatikan).

1. Perbarui Backend (providers.py dan main.py)
Jalankan perintah berikut di terminal server Ubuntu untuk memperbarui mesin pengambil versi loader/server (hingga 100 versi terbaru) dan mendukung filter kompatibilitas dua arah:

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
HEADERS = {"User-Agent": "evdev-mc-pack-updater/1.2 (https://mcupdater.evdev.my.id)"}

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
        top_100 = versions[:100]
        meta_cache["mc_versions"] = top_100
        return top_100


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
    """Mengambil hingga 100 versi terbaru loader/server beserta daftar versi Minecraft yang didukung."""
    plat = platform.lower().strip()
    mc_filter = (mc_version or "").strip()
    cache_key = f"plat_vers_{plat}_{mc_filter}"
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

                    # Urutkan semantik dari versi terbaru, batasi 100 versi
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
                                    return ver, bid
                                br_all = await client.get(
                                    f"{PAPER_FILL_BASE}/projects/{plat}/versions/{ver}/builds",
                                    timeout=8.0,
                                )
                                if br_all.status_code == 200 and isinstance(br_all.json(), list) and br_all.json():
                                    bid = br_all.json()[0].get("id")
                                    return ver, bid
                            except Exception:
                                pass
                            return ver, None

                    builds = await asyncio.gather(*[_get_latest_build(v) for v in unique_sorted])
                    all_mc = await fetch_minecraft_versions()
                    for idx, (ver, bid) in enumerate(builds):
                        tag = " • Terbaru" if idx == 0 else ""
                        build_txt = f"Build #{bid}" if bid else "Latest Build"
                        label = f"{plat.capitalize()} {ver} ({build_txt}{tag})"
                        supported = all_mc if plat == "velocity" else [ver]
                        results.append({
                            "id": f"{plat}-{ver}-{bid or 'latest'}",
                            "label": label,
                            "supported_mc_versions": supported,
                        })

            elif plat == "purpur":
                r = await client.get("https://api.purpurmc.org/v2/purpur")
                if r.status_code == 200:
                    raw_purpur = r.json().get("versions") or []
                    vers = sorted(set(str(v) for v in raw_purpur), key=_mc_version_sort_key, reverse=True)[:100]
                    for idx, ver in enumerate(vers):
                        tag = " • Terbaru" if idx == 0 else ""
                        results.append({
                            "id": f"purpur-{ver}",
                            "label": f"Purpur {ver} (Latest Release{tag})",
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
                    "label": f"BungeeCord {build_num} (Latest Build • Terbaru)",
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
                    badge = " (Recommended • Terbaru)" if idx == 0 and is_stable else (" (Beta)" if not is_stable else "")
                    # Filter kompatibilitas versi MC berdasarkan seri Fabric Loader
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
                        "supported_mc_versions": supported,
                    })

            elif plat == "neoforge":
                r = await client.get("https://maven.neoforged.net/api/maven/versions/releases/net/neoforged/neoforge")
                if r.status_code == 200:
                    vers = list(reversed(r.json().get("versions") or []))
                    for v in vers:
                        if "alpha" in v or "craftmine" in v:
                            continue
                        mc_list = _map_neoforge_to_mc(v)
                        if not mc_list:
                            continue
                        mc_key = mc_list[0]
                        tag = " • Terbaru" if len(results) == 0 else ""
                        results.append({
                            "id": v,
                            "label": f"NeoForge {v} (MC {mc_key}{tag})",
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
                        chosen = info.get("recommended") or info.get("latest")
                        tag = "Recommended" if "recommended" in info else "Latest"
                        newest_tag = " • Terbaru" if idx == 0 else ""
                        if chosen:
                            results.append({
                                "id": f"{mc_v}-{chosen}",
                                "label": f"Forge {chosen} (MC {mc_v} • {tag}{newest_tag})",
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
                    badge = " (Latest • Terbaru)" if idx == 0 else ""
                    results.append({
                        "id": v,
                        "label": f"Quilt Loader {v}{badge}",
                        "supported_mc_versions": [mc_filter] if mc_filter else game_vers,
                    })
        except Exception:
            pass

    if not results:
        fallback_mc = await fetch_minecraft_versions()
        results.append({
            "id": f"{plat}-latest",
            "label": f"{plat.capitalize()} Latest Release",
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

sudo python3 - <<'PY'
from pathlib import Path
p = Path("/opt/mc-pack-updater/backend/app/main.py")
txt = p.read_text()
old = '''@app.get("/api/platform-versions")
async def get_platform_versions(platform: str = Query(...)):
    versions = await fetch_platform_versions(platform)
    return {"platform": platform, "versions": versions}'''
new = '''@app.get("/api/platform-versions")
async def get_platform_versions(platform: str = Query(...), mc_version: str | None = Query(None)):
    versions = await fetch_platform_versions(platform, mc_version)
    return {"platform": platform, "versions": versions}'''
assert old in txt, "Target endpoint tidak ditemukan"
p.write_text(txt.replace(old, new, 1))
print("main.py berhasil diperbarui")
PY
Verifikasi: Terminal mencetak main.py berhasil diperbarui tanpa error.

2. Perbarui Frontend (Filter Kompatibilitas Dua Arah + 14 Tema + Ornamen Natal & Hujan Salju)
Jalankan perintah berikut di terminal server Ubuntu untuk memperbarui animasi global (globals.css) serta komponen utama PackWorkspace.tsx yang menyediakan 14 tema (4 Cuties Feminim, 4 Simple, 4 Dingin, 2 Spesial Natal dengan ornamen lengkap dan sakelar hujan salju) serta deteksi kompatibilitas dua arah antara versi loader dan versi Minecraft:

Bash
cat << 'EOF' > /opt/mc-pack-updater/frontend/src/app/globals.css
@tailwind base;
@tailwind components;
@tailwind utilities;

@keyframes floatSlow {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-8px) rotate(3deg); }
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
      "--bg-card": "rgba(255, 255, 255, 0.92)",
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
      "--bg-card": "rgba(255, 255, 255, 0.93)",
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
      "--bg-card": "rgba(255, 255, 255, 0.93)",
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
      "--bg-card": "rgba(255, 255, 255, 0.93)",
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

  // 4 Tema Simple
  {
    id: "simple-light",
    category: "simple",
    name: "Clean Daylight",
    emoji: "☀️",
    isDark: false,
    vars: {
      "--bg-page": "#f8fafc",
      "--bg-card": "#ffffff",
      "--bg-subtle": "#f1f5f9",
      "--bg-input": "#ffffff",
      "--border-main": "#e2e8f0",
      "--text-main": "#0f172a",
      "--text-muted": "#475569",
      "--accent-from": "#3b82f6",
      "--accent-to": "#2563eb",
      "--accent-soft": "#eff6ff",
      "--accent-text": "#2563eb",
    },
  },
  {
    id: "simple-dark",
    category: "simple",
    name: "Midnight Slate",
    emoji: "🌙",
    isDark: true,
    vars: {
      "--bg-page": "#0b1120",
      "--bg-card": "#111827",
      "--bg-subtle": "#1e293b",
      "--bg-input": "#0f172a",
      "--border-main": "#334155",
      "--text-main": "#f8fafc",
      "--text-muted": "#94a3b8",
      "--accent-from": "#6366f1",
      "--accent-to": "#4f46e5",
      "--accent-soft": "#1e1b4b",
      "--accent-text": "#818cf8",
    },
  },
  {
    id: "simple-ivory",
    category: "simple",
    name: "Warm Paper",
    emoji: "📜",
    isDark: false,
    vars: {
      "--bg-page": "#faf8f5",
      "--bg-card": "#ffffff",
      "--bg-subtle": "#f5f0e6",
      "--bg-input": "#fdfbf7",
      "--border-main": "#e6dfd3",
      "--text-main": "#292524",
      "--text-muted": "#57534e",
      "--accent-from": "#57534e",
      "--accent-to": "#292524",
      "--accent-soft": "#f5f5f4",
      "--accent-text": "#44403c",
    },
  },
  {
    id: "simple-mono",
    category: "simple",
    name: "Pure Mono",
    emoji: "⚪",
    isDark: false,
    vars: {
      "--bg-page": "#ffffff",
      "--bg-card": "#ffffff",
      "--bg-subtle": "#f4f4f5",
      "--bg-input": "#ffffff",
      "--border-main": "#d4d4d8",
      "--text-main": "#18181b",
      "--text-muted": "#52525b",
      "--accent-from": "#27272a",
      "--accent-to": "#09090b",
      "--accent-soft": "#f4f4f5",
      "--accent-text": "#18181b",
    },
  },

  // 4 Tema Dingin
  {
    id: "cool-glacier",
    category: "dingin",
    name: "Arctic Glacier",
    emoji: "🧊",
    isDark: false,
    vars: {
      "--bg-page": "linear-gradient(135deg, #ecfeff 0%, #f0f9ff 55%, #ffffff 100%)",
      "--bg-card": "rgba(255, 255, 255, 0.92)",
      "--bg-subtle": "#ecfeff",
      "--bg-input": "#ffffff",
      "--border-main": "#a5f3fc",
      "--text-main": "#164e63",
      "--text-muted": "#0e7490",
      "--accent-from": "#06b6d4",
      "--accent-to": "#0284c7",
      "--accent-soft": "#cffafe",
      "--accent-text": "#0891b2",
    },
  },
  {
    id: "cool-ocean",
    category: "dingin",
    name: "Deep Abyss",
    emoji: "🌊",
    isDark: true,
    vars: {
      "--bg-page": "linear-gradient(135deg, #041527 0%, #07223b 100%)",
      "--bg-card": "#0a2a47",
      "--bg-subtle": "#0f375c",
      "--bg-input": "#061d33",
      "--border-main": "#1e4e79",
      "--text-main": "#e0f2fe",
      "--text-muted": "#7dd3fc",
      "--accent-from": "#0ea5e9",
      "--accent-to": "#14b8a6",
      "--accent-soft": "#0c4a6e",
      "--accent-text": "#38bdf8",
    },
  },
  {
    id: "cool-nordic",
    category: "dingin",
    name: "Nordic Frost",
    emoji: "🏔️",
    isDark: false,
    vars: {
      "--bg-page": "linear-gradient(135deg, #f1f5f9 0%, #e0f2fe 100%)",
      "--bg-card": "rgba(255, 255, 255, 0.94)",
      "--bg-subtle": "#e2e8f0",
      "--bg-input": "#ffffff",
      "--border-main": "#cbd5e1",
      "--text-main": "#1e293b",
      "--text-muted": "#475569",
      "--accent-from": "#475569",
      "--accent-to": "#0284c7",
      "--accent-soft": "#e0f2fe",
      "--accent-text": "#0369a1",
    },
  },
  {
    id: "cool-aurora",
    category: "dingin",
    name: "Polar Aurora",
    emoji: "🌌",
    isDark: true,
    vars: {
      "--bg-page": "linear-gradient(135deg, #071921 0%, #0d2836 50%, #091e2c 100%)",
      "--bg-card": "#0e2938",
      "--bg-subtle": "#14384c",
      "--bg-input": "#081c26",
      "--border-main": "#1d4e68",
      "--text-main": "#ecfdf5",
      "--text-muted": "#6ee7b7",
      "--accent-from": "#10b981",
      "--accent-to": "#06b6d4",
      "--accent-soft": "#064e3b",
      "--accent-text": "#34d399",
    },
  },

  // 2 Tema Spesial Natal
  {
    id: "xmas-santa",
    category: "natal",
    name: "Santa Crimson & Pine",
    emoji: "🎅",
    isDark: false,
    isChristmas: true,
    vars: {
      "--bg-page": "linear-gradient(135deg, #fef2f2 0%, #fffbeb 50%, #f0fdf4 100%)",
      "--bg-card": "rgba(255, 255, 255, 0.95)",
      "--bg-subtle": "#fef2f2",
      "--bg-input": "#ffffff",
      "--border-main": "#fca5a5",
      "--text-main": "#7f1d1d",
      "--text-muted": "#166534",
      "--accent-from": "#dc2626",
      "--accent-to": "#15803d",
      "--accent-soft": "#fee2e2",
      "--accent-text": "#b91c1c",
    },
  },
  {
    id: "xmas-wonderland",
    category: "natal",
    name: "Winter Wonderland Gold",
    emoji: "🎄",
    isDark: true,
    isChristmas: true,
    vars: {
      "--bg-page": "linear-gradient(135deg, #0b1f3a 0%, #16324f 50%, #1d3557 100%)",
      "--bg-card": "rgba(18, 41, 70, 0.94)",
      "--bg-subtle": "#1b3b64",
      "--bg-input": "#0d233f",
      "--border-main": "#facc15",
      "--text-main": "#fffbeb",
      "--text-muted": "#fde68a",
      "--accent-from": "#ef4444",
      "--accent-to": "#eab308",
      "--accent-soft": "#3b2f1e",
      "--accent-text": "#facc15",
    },
  },
];

const SCAN_STEPS = [
  { icon: "📦", title: "Membuka arsip & membaca metadata .jar", desc: "Memeriksa fabric.mod.json, plugin.yml, dan velocity-plugin.json..." },
  { icon: "🔍", title: "Menghitung fingerprint SHA-1 & Murmur2", desc: "Membuat sidik jari unik setiap file agar tidak tertukar versi..." },
  { icon: "✨", title: "Mencari rilis terbaru di Modrinth & Hangar", desc: "Mencocokkan versi kompatibel secara paralel..." },
  { icon: "🎁", title: "Memeriksa dependensi wajib & konflik", desc: "Menyusun daftar unduhan satuan dan paket 1-Click..." },
];

const SNOWFLAKES = Array.from({ length: 42 }, (_, idx) => ({
  id: idx,
  left: `${(idx * 2.4) % 100}%`,
  delay: `${(idx * 0.37) % 7}s`,
  duration: `${6 + (idx % 6)}s`,
  size: `${11 + (idx % 12)}px`,
  glyph: ["❄", "❅", "❆", "•"][idx % 4],
}));

export default function PackWorkspace({ initialSnapshot }: Props) {
  // Theme & Snowfall state
  const [themeId, setThemeId] = useState<string>("cutie-sakura");
  const [themeCat, setThemeCat] = useState<ThemeCategory>("cuties");
  const [snowEnabled, setSnowEnabled] = useState<boolean>(true);

  useEffect(() => {
    const savedTheme = localStorage.getItem("mcupdater_theme");
    if (savedTheme) {
      const found = THEMES.find((t) => t.id === savedTheme);
      if (found) {
        setThemeId(found.id);
        setThemeCat(found.category);
      }
    }
    const savedSnow = localStorage.getItem("mcupdater_snow");
    if (savedSnow !== null) {
      setSnowEnabled(savedSnow === "true");
    }
  }, []);

  const currentTheme = useMemo(
    () => THEMES.find((t) => t.id === themeId) || THEMES[0],
    [themeId]
  );

  const selectTheme = (t: ThemeConfig) => {
    setThemeId(t.id);
    setThemeCat(t.category);
    localStorage.setItem("mcupdater_theme", t.id);
  };

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 64 dari 151
FILE-INI          : part_064_dari_151.md
KATA-GLOBAL       : #253,663 s.d. #257,665 dari 650,101 kata
SHA256-ISI        : 89a2d54f04e4
ID-KELUAR         : [BATAS-064]  --> cocokkan dengan ID-MASUK di awal part_065_dari_151.md
BERLANJUT-KE      : part_065_dari_151.md (dimulai di kata global #257,666)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... THEMES[0], [themeId] ); const selectTheme = (t: ThemeConfig) => { setThemeId(t.id); setThemeCat(t.category); localStorage.setItem("mcupdater_theme", t.id); };"
AWAL-BAGIAN-BARU  : "const toggleSnow = () => { setSnowEnabled((prev) => { const next = !prev; localStorage.setItem("mcupdater_snow", String(next)); ..."
=============================================================== -->
