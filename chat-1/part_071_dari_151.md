<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 71 dari 151
FILE-INI          : part_071_dari_151.md
KATA-GLOBAL       : #282,257 s.d. #286,366 dari 650,101 kata (4,110 kata)
SHA256-ISI        : 0dea5de5639c
ID-MASUK          : [BATAS-070]  <-- cocokkan dengan ID-KELUAR di akhir part_070_dari_151.md
TERSAMBUNG-DARI   : part_070_dari_151.md (berakhir di kata global #282,256)
AKHIR-BAGIAN-LALU : "... "conflict": None, "is_dependency": False, "stored_fallback_path": None, }) if len(results) >= 8: break except Exception: pass"
AWAL-BAGIAN-INI   : "# Selalu sertakan tautan pencarian langsung ke katalog PlanetMinecraft results.insert(0, { "original_filename": f"planetminecraft_{web_section}.html", "provider": "planetminecraft", ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
    # Selalu sertakan tautan pencarian langsung ke katalog PlanetMinecraft
    results.insert(0, {
        "original_filename": f"planetminecraft_{web_section}.html",
        "provider": "planetminecraft",
        "project_id": search_url,
        "project_name": f"Cari '{q_clean or project_type}' di PlanetMinecraft ({mc_version})",
        "project_url": search_url,
        "icon_url": None,
        "current_version": None,
        "latest_version": f"MC {mc_version}",
        "status": "unsupported_target",
        "download_url": None,
        "download_filename": f"pmc-{web_section}.zip",
        "sha1": None,
        "sha512": None,
        "file_size": 0,
        "environment": "client-only" if project_type in ("resourcepack", "shader") else "universal",
        "changelog": f"Buka halaman katalog PlanetMinecraft untuk mengunduh {project_type} langsung dari situs resminya.",
        "breaking": False,
        "conflict": None,
        "is_dependency": False,
        "stored_fallback_path": None,
    })
    return results


# ==============================================================================
# MULTI-PROVIDER UPLOADED JAR RESOLVER
# ==============================================================================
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
        # 1. Modrinth SHA-1 Batch Lookup + CurseForge Murmur2 Fingerprint Lookup secara paralel
        hash_task = client.post(
            f"{MODRINTH_BASE}/version_files",
            json={"hashes": sha1_list, "algorithm": "sha1"},
        )
        cf_fp_task = match_curseforge_fingerprints(client, jars, target_mc, target_loader)
        hash_resp, cf_fp_map = await asyncio.gather(hash_task, cf_fp_task, return_exceptions=True)

        hash_map = hash_resp.json() if (not isinstance(hash_resp, Exception) and hash_resp.status_code == 200) else {}
        if isinstance(cf_fp_map, Exception):
            cf_fp_map = {}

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

        # Fallback paralel untuk JAR yang tidak ditemukan di Modrinth maupun CurseForge Fingerprint
        unmatched_indices = [
            idx for idx, j in enumerate(jars)
            if j["sha1"] not in hash_map and j.get("murmur2") not in cf_fp_map
        ]
        hangar_sem = asyncio.Semaphore(6)
        spigot_sem = asyncio.Semaphore(6)
        github_sem = asyncio.Semaphore(6)

        hangar_tasks = {
            idx: asyncio.create_task(
                search_hangar_fallback(client, hangar_sem, jars[idx]["meta"]["name"], target_loader)
            )
            for idx in unmatched_indices
        }
        spigot_tasks = {
            idx: asyncio.create_task(
                search_spigot_fallback(client, spigot_sem, jars[idx]["meta"]["name"])
            )
            for idx in unmatched_indices
            if target_loader in ("paper", "purpur", "folia", "spigot", "velocity", "bungeecord")
        }
        github_tasks = {
            idx: asyncio.create_task(
                search_github_repo_release(client, github_sem, jars[idx]["meta"].get("github_repo"), target_mc, target_loader)
            )
            for idx in unmatched_indices
            if jars[idx]["meta"].get("github_repo")
        }

        hangar_results = {idx: await t for idx, t in hangar_tasks.items()}
        spigot_results = {idx: await t for idx, t in spigot_tasks.items()}
        github_results = {idx: await t for idx, t in github_tasks.items()}

        for idx, j in enumerate(jars):
            meta = j["meta"]
            internal_id = meta.get("internal_id")
            conflict_reason = None
            if internal_id:
                if internal_id in seen_internal_ids:
                    conflict_reason = f"Duplikat internal ID '{internal_id}' dengan {seen_internal_ids[internal_id]}"
                else:
                    seen_internal_ids[internal_id] = j["filename"]

            # A. Modrinth Match
            matched_ver = hash_map.get(j["sha1"])
            if matched_ver:
                pid = matched_ver["project_id"]
                present_project_ids.add(pid)
                proj = projects_map.get(pid, {})
                proj_name = proj.get("title") or meta["name"]
                slug = proj.get("slug") or pid
                ptype = proj.get("project_type") or ("plugin" if target_loader in ("paper", "purpur", "velocity", "bungeecord") else "mod")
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
                        "project_url": f"https://modrinth.com/{ptype}/{slug}",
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
                    "project_url": f"https://modrinth.com/{ptype}/{slug}",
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

            # B. CurseForge / BukkitDev Murmur2 Match
            cf_hit = cf_fp_map.get(j.get("murmur2"))
            if cf_hit:
                cur_ver = cf_hit.get("current_version") or meta.get("version") or "unknown"
                lat_ver = cf_hit.get("latest_version")
                is_same = bool(lat_ver and str(lat_ver).strip() == str(cur_ver).strip())
                items_out.append({
                    "original_filename": j["filename"],
                    "provider": cf_hit["provider"],
                    "project_id": cf_hit["project_id"],
                    "project_name": cf_hit["project_name"],
                    "project_url": cf_hit["project_url"],
                    "icon_url": cf_hit["icon_url"],
                    "current_version": cur_ver,
                    "latest_version": lat_ver,
                    "status": "unsupported_target" if not lat_ver else ("up_to_date" if is_same else "update_available"),
                    "download_url": cf_hit["download_url"],
                    "download_filename": cf_hit["download_filename"],
                    "sha1": j["sha1"],
                    "sha512": j["sha512"],
                    "file_size": cf_hit["file_size"] or len(j["bytes"]),
                    "environment": meta.get("environment", "universal"),
                    "changelog": "",
                    "breaking": False,
                    "conflict": conflict_reason,
                    "is_dependency": False,
                    "stored_fallback_path": None,
                })
                continue

            # C. Hangar (PaperMC) Match
            hangar_hit = hangar_results.get(idx)
            if hangar_hit:
                cur_ver = meta.get("version") or "unknown"
                is_same = str(hangar_hit["latest_version"]).strip() == str(cur_ver).strip()
                items_out.append({
                    "original_filename": j["filename"],
                    "provider": "hangar",
                    "project_id": hangar_hit["project_id"],
                    "project_name": hangar_hit["project_name"],
                    "project_url": hangar_hit["project_url"],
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

            # D. SpigotMC (Spiget) Match
            spigot_hit = spigot_results.get(idx)
            if spigot_hit:
                cur_ver = meta.get("version") or "unknown"
                is_same = str(spigot_hit["latest_version"]).strip() == str(cur_ver).strip()
                items_out.append({
                    "original_filename": j["filename"],
                    "provider": "spigotmc",
                    "project_id": spigot_hit["project_id"],
                    "project_name": spigot_hit["project_name"],
                    "project_url": spigot_hit["project_url"],
                    "icon_url": spigot_hit["icon_url"],
                    "current_version": cur_ver,
                    "latest_version": spigot_hit["latest_version"],
                    "status": "up_to_date" if is_same else ("update_available" if spigot_hit["download_url"] else "unsupported_target"),
                    "download_url": spigot_hit["download_url"],
                    "download_filename": spigot_hit["download_filename"],
                    "sha1": j["sha1"],
                    "sha512": j["sha512"],
                    "file_size": len(j["bytes"]),
                    "environment": "server-only",
                    "changelog": spigot_hit["changelog"][:1500],
                    "breaking": False,
                    "conflict": conflict_reason,
                    "is_dependency": False,
                    "stored_fallback_path": None,
                })
                continue

            # E. GitHub Releases Match (via URL GitHub di metadata .jar)
            gh_hit = github_results.get(idx)
            if gh_hit:
                cur_ver = meta.get("version") or "unknown"
                is_same = str(gh_hit["latest_version"]).lstrip("v") == str(cur_ver).lstrip("v")
                items_out.append({
                    "original_filename": j["filename"],
                    "provider": "github",
                    "project_id": gh_hit["project_id"],
                    "project_name": gh_hit["project_name"],
                    "project_url": gh_hit["project_url"],
                    "icon_url": gh_hit["icon_url"],
                    "current_version": cur_ver,
                    "latest_version": gh_hit["latest_version"],
                    "status": "up_to_date" if is_same else "update_available",
                    "download_url": gh_hit["download_url"],
                    "download_filename": gh_hit["download_filename"],
                    "sha1": j["sha1"],
                    "sha512": j["sha512"],
                    "file_size": gh_hit["file_size"] or len(j["bytes"]),
                    "environment": meta.get("environment", "universal"),
                    "changelog": gh_hit["changelog"][:1500],
                    "breaking": gh_hit["breaking"],
                    "conflict": conflict_reason,
                    "is_dependency": False,
                    "stored_fallback_path": None,
                })
                continue

            # F. Unknown / Custom JAR fallback
            stored_name = f"{j['sha1'][:12]}_{j['filename']}"
            stored_path = f"{unknown_storage_dir}/{stored_name}"
            with open(stored_path, "wb") as uf:
                uf.write(j["bytes"])

            items_out.append({
                "original_filename": j["filename"],
                "provider": None,
                "project_id": None,
                "project_name": meta["name"] if meta["name"] != j["filename"] else j["filename"],
                "project_url": f"https://github.com/{meta['github_repo']}" if meta.get("github_repo") else None,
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

        # Resolusi Dependensi Wajib (Modrinth)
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
                    slug = dproj.get("slug") or dep_id
                    items_out.insert(0, {
                        "original_filename": f"[Dependensi] {pfile['filename']}",
                        "provider": "modrinth",
                        "project_id": dep_id,
                        "project_name": dproj.get("title") or dep_id,
                        "project_url": f"https://modrinth.com/mod/{slug}",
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


# ==============================================================================
# MULTI-PROVIDER UNIFIED CATALOG SEARCH
# ==============================================================================
async def search_catalog(
    query: str,
    project_type: str,
    mc_version: str,
    loader: str,
    stable_only: bool,
    provider: str = "all",
) -> list[dict]:
    prov = (provider or "all").lower().strip()
    tasks = []

    async with httpx.AsyncClient(headers=HEADERS, timeout=20.0) as client:
        if prov in ("all", "modrinth"):
            tasks.append(search_modrinth_catalog(client, query, project_type, mc_version, loader, stable_only))

        if prov in ("all", "curseforge"):
            tasks.append(search_curseforge_or_bukkit_catalog(client, query, project_type, mc_version, loader, force_bukkit=False))

        if prov in ("all", "bukkitdev") and (prov == "bukkitdev" or project_type == "plugin"):
            tasks.append(search_curseforge_or_bukkit_catalog(client, query, "plugin", mc_version, loader, force_bukkit=True))

        if prov in ("all", "hangar") and (prov == "hangar" or project_type == "plugin"):
            tasks.append(search_hangar_catalog(client, query, mc_version, loader))

        if prov in ("all", "spigotmc") and (prov == "spigotmc" or project_type == "plugin"):
            tasks.append(search_spigot_catalog(client, query, mc_version))

        if prov in ("all", "github"):
            tasks.append(search_github_catalog(client, query, project_type, mc_version, loader))

        if prov in ("all", "planetminecraft") and (prov == "planetminecraft" or project_type in ("mod", "resourcepack", "shader")):
            tasks.append(search_planetminecraft_catalog(client, query, project_type, mc_version))

        batches = await asyncio.gather(*tasks, return_exceptions=True)

    merged: list[dict] = []
    seen_keys: set[str] = set()
    for batch in batches:
        if isinstance(batch, Exception) or not isinstance(batch, list):
            continue
        for item in batch:
            dedup_key = f"{item.get('provider')}:{item.get('project_id')}"
            if dedup_key in seen_keys:
                continue
            seen_keys.add(dedup_key)
            merged.append(item)

    return merged
EOF

sudo python3 - <<'PY'
from pathlib import Path

p = Path("/opt/mc-pack-updater/backend/app/main.py")
txt = p.read_text()

txt = txt.replace(
    "from .services.providers import (\n    fetch_minecraft_versions,",
    "from .services.providers import (\n    ALL_PROVIDERS,\n    fetch_minecraft_versions,",
)

old_meta = '''@app.get("/api/meta")
async def get_meta():
    versions = await fetch_minecraft_versions()
    return {
        "mc_versions": versions,
        "mod_loaders": ["fabric", "neoforge", "forge", "quilt"],
        "server_platforms": ["paper", "purpur", "velocity", "bungeecord"],
    }'''

new_meta = '''@app.get("/api/meta")
async def get_meta():
    versions = await fetch_minecraft_versions()
    return {
        "mc_versions": versions,
        "mod_loaders": ["fabric", "neoforge", "forge", "quilt"],
        "server_platforms": ["paper", "purpur", "velocity", "bungeecord"],
        "providers": ALL_PROVIDERS,
    }'''

old_search = '''@app.get("/api/search")
async def search_endpoint(
    q: str = Query(""),
    project_type: str = Query("mod"),
    mc_version: str = Query("1.21.4"),
    loader: str = Query("fabric"),
    stable_only: bool = Query(True),
):
    items = await search_catalog(q, project_type, mc_version, loader, stable_only)
    return {"items": items}'''

new_search = '''@app.get("/api/search")
async def search_endpoint(
    q: str = Query(""),
    project_type: str = Query("mod"),
    mc_version: str = Query("1.21.4"),
    loader: str = Query("fabric"),
    stable_only: bool = Query(True),
    provider: str = Query("all"),
):
    items = await search_catalog(q, project_type, mc_version, loader, stable_only, provider)
    return {"items": items}'''

assert old_meta in txt and old_search in txt, "Target blok di main.py tidak ditemukan"
txt = txt.replace(old_meta, new_meta, 1).replace(old_search, new_search, 1)
p.write_text(txt)
print("main.py berhasil diperbarui dengan 7 provider")
PY
Verifikasi: Terminal mencetak main.py berhasil diperbarui dengan 7 provider tanpa error.

3. Perbarui Frontend (scanner.ts dan PackWorkspace.tsx) untuk Pemilih 7 Provider & Lencana Sumber
Jalankan perintah berikut di terminal server Ubuntu untuk memperbarui tipe data TypeScript dan antarmuka pencarian serta hasil pemindaian:

Bash
cat << 'EOF' > /opt/mc-pack-updater/frontend/src/types/scanner.ts
export type ItemStatus =
  | "update_available"
  | "up_to_date"
  | "unsupported_target"
  | "unknown";

export interface PackItem {
  original_filename: string;
  provider?: string | null;
  project_id?: string | null;
  project_name: string;
  project_url?: string | null;
  icon_url?: string | null;
  current_version?: string | null;
  latest_version?: string | null;
  status: ItemStatus;
  download_url?: string | null;
  download_filename: string;
  sha1?: string | null;
  sha512?: string | null;
  file_size: number;
  environment: string;
  changelog: string;
  breaking: boolean;
  conflict?: string | null;
  is_dependency: boolean;
  stored_fallback_path?: string | null;
}
EOF

sudo python3 - <<'PY'
from pathlib import Path

p = Path("/opt/mc-pack-updater/frontend/src/components/PackWorkspace.tsx")
txt = p.read_text()

# 1. Tambahkan konstanta PROVIDER_META
provider_helper = '''const CHUNK_SIZE = 15 * 1024 * 1024; // 15 MB per chunk

const PROVIDER_META: Record<string, { label: string; color: string }> = {
  modrinth: { label: "Modrinth", color: "bg-emerald-500/15 text-emerald-500 border-emerald-500/30" },
  curseforge: { label: "CurseForge", color: "bg-orange-500/15 text-orange-500 border-orange-500/30" },
  spigotmc: { label: "SpigotMC", color: "bg-amber-500/15 text-amber-500 border-amber-500/30" },
  bukkitdev: { label: "BukkitDev", color: "bg-yellow-500/15 text-yellow-500 border-yellow-500/30" },
  hangar: { label: "Hangar", color: "bg-sky-500/15 text-sky-500 border-sky-500/30" },
  planetminecraft: { label: "PlanetMC", color: "bg-lime-500/15 text-lime-500 border-lime-500/30" },
  github: { label: "GitHub", color: "bg-slate-500/15 text-slate-400 border-slate-500/30" },
};

function renderProviderBadge(provider?: string | null) {
  if (!provider) return null;
  const meta = PROVIDER_META[provider.toLowerCase()] || {
    label: provider,
    color: "bg-indigo-500/15 text-indigo-400 border-indigo-500/30",
  };
  return (
    <span className={`px-2 py-0.5 text-[11px] font-bold rounded-full border ${meta.color}`}>
      {meta.label}
    </span>
  );
}'''

assert "const CHUNK_SIZE = 15 * 1024 * 1024; // 15 MB per chunk" in txt
txt = txt.replace("const CHUNK_SIZE = 15 * 1024 * 1024; // 15 MB per chunk", provider_helper, 1)

# 2. Tambahkan state searchProvider
old_search_state = '''  // Search state
  const [searchQuery, setSearchQuery] = useState<string>("");'''
new_search_state = '''  // Search state
  const [searchProvider, setSearchProvider] = useState<string>("all");
  const [searchQuery, setSearchQuery] = useState<string>("");'''
assert old_search_state in txt
txt = txt.replace(old_search_state, new_search_state, 1)

# 3. Kirim parameter provider di handleCatalogSearch
old_params = '''      const params = new URLSearchParams({
        q: searchQuery,
        project_type: searchType,
        mc_version: searchMc,
        loader: effectiveLoader,
        stable_only: String(stableOnly),
      });'''
new_params = '''      const params = new URLSearchParams({
        q: searchQuery,
        project_type: searchType,
        mc_version: searchMc,
        loader: effectiveLoader,
        stable_only: String(stableOnly),
        provider: searchProvider,
      });'''
assert old_params in txt
txt = txt.replace(old_params, new_params, 1)

# 4. Perbarui form grid Search Katalog untuk menyertakan dropdown Provider (7 Provider)
old_form_start = '''            <form onSubmit={handleCatalogSearch} className="grid grid-cols-1 md:grid-cols-5 gap-3">
              <div>
                <label className="block text-xs font-bold mb-1">Tipe Konten</label>'''
new_form_start = '''            <form onSubmit={handleCatalogSearch} className="grid grid-cols-1 md:grid-cols-6 gap-3">
              <div>
                <label className="block text-xs font-bold mb-1">Provider Sumber</label>
                <select
                  value={searchProvider}
                  onChange={(e) => {
                    setSearchProvider(e.target.value);
                    setSearchResults([]);
                    setHasSearched(false);
                  }}
                  style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                  className="w-full h-11 px-3 text-sm border rounded-xl font-medium"
                >
                  <option value="all">🌐 Semua Provider (7)</option>
                  <option value="modrinth">Modrinth</option>
                  <option value="curseforge">CurseForge</option>
                  <option value="spigotmc">SpigotMC</option>
                  <option value="bukkitdev">BukkitDev</option>
                  <option value="hangar">Hangar (PaperMC)</option>
                  <option value="planetminecraft">PlanetMinecraft</option>
                  <option value="github">GitHub Releases</option>
                </select>
              </div>
              <div>
                <label className="block text-xs font-bold mb-1">Tipe Konten</label>'''
assert old_form_start in txt
txt = txt.replace(old_form_start, new_form_start, 1)

# 5. Perbarui kartu hasil Search Katalog agar menampilkan lencana provider & tombol Buka Halaman
old_sr_card = '''                    <div className="flex items-center gap-3 min-w-0">
                      {sr.icon_url && <img src={sr.icon_url} alt="" className="w-9 h-9 rounded-xl shrink-0" />}
                      <div className="truncate">
                        <div className="text-sm font-bold truncate">{sr.project_name}</div>
                        <div style={{ color: "var(--text-muted)" }} className="text-xs">
                          Versi {sr.latest_version} • {sr.download_filename}
                        </div>
                      </div>
                    </div>
                    <div className="flex items-center gap-2 shrink-0">
                      {sr.download_url && (
                        <a
                          href={sr.download_url}
                          target="_blank"
                          rel="noreferrer"
                          style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)", color: "var(--accent-text)" }}
                          className="px-3.5 py-1.5 text-xs font-semibold rounded-xl border"
                        >
                          Download
                        </a>
                      )}
                      <button
                        type="button"
                        onClick={() => addSearchItemToPack(sr)}
                        style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                        className="px-3.5 py-1.5 text-xs font-bold rounded-xl text-white"
                      >
                        + Tambah ke Paket
                      </button>
                    </div>'''

new_sr_card = '''                    <div className="flex items-center gap-3 min-w-0">
                      {sr.icon_url ? (
                        <img src={sr.icon_url} alt="" className="w-9 h-9 rounded-xl shrink-0" />
                      ) : (
                        <div
                          style={{ backgroundColor: "var(--accent-soft)", borderColor: "var(--border-main)", color: "var(--accent-text)" }}
                          className="w-9 h-9 rounded-xl border flex items-center justify-center text-[10px] font-extrabold shrink-0"
                        >
                          MC
                        </div>
                      )}
                      <div className="min-w-0">
                        <div className="text-sm font-bold flex items-center gap-2">
                          <span className="truncate">{sr.project_name}</span>
                          {renderProviderBadge(sr.provider)}
                        </div>
                        <div style={{ color: "var(--text-muted)" }} className="text-xs truncate">
                          Versi {sr.latest_version} • {sr.download_filename}
                        </div>
                      </div>
                    </div>
                    <div className="flex items-center gap-2 shrink-0">
                      {sr.project_url && (
                        <a
                          href={sr.project_url}
                          target="_blank"
                          rel="noreferrer"
                          style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                          className="px-3 py-1.5 text-xs font-semibold rounded-xl border"
                        >
                          Web
                        </a>
                      )}
                      {sr.download_url && (
                        <a
                          href={sr.download_url}
                          target="_blank"
                          rel="noreferrer"
                          style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)", color: "var(--accent-text)" }}
                          className="px-3.5 py-1.5 text-xs font-semibold rounded-xl border"
                        >
                          Download
                        </a>
                      )}
                      <button
                        type="button"
                        onClick={() => addSearchItemToPack(sr)}
                        style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                        className="px-3.5 py-1.5 text-xs font-bold rounded-xl text-white"
                      >
                        + Tambah ke Paket
                      </button>
                    </div>'''
assert old_sr_card in txt
txt = txt.replace(old_sr_card, new_sr_card, 1)

# 6. Tampilkan lencana provider dan tautan sumber pada tabel hasil scan
old_table_title = '''                            <div className="font-bold flex flex-wrap items-center gap-2">
                              <span>{it.project_name}</span>
                              {it.is_dependency && ('''
new_table_title = '''                            <div className="font-bold flex flex-wrap items-center gap-2">
                              <span>{it.project_name}</span>
                              {renderProviderBadge(it.provider)}
                              {it.is_dependency && ('''
assert old_table_title in txt
txt = txt.replace(old_table_title, new_table_title, 1)

old_table_action = '''                        {it.status === "update_available" && it.download_url ? (
                          <a
                            href={it.download_url}
                            target="_blank"
                            rel="noreferrer"
                            style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                            className="inline-block px-4 py-1.5 text-xs font-bold rounded-xl text-white shadow-xs"
                          >
                            Download
                          </a>
                        ) : (
                          <span style={{ color: "var(--text-muted)" }} className="text-xs">—</span>
                        )}'''
new_table_action = '''                        {it.status === "update_available" && it.download_url ? (
                          <a
                            href={it.download_url}
                            target="_blank"
                            rel="noreferrer"
                            style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                            className="inline-block px-4 py-1.5 text-xs font-bold rounded-xl text-white shadow-xs"
                          >
                            Download
                          </a>
                        ) : it.project_url ? (
                          <a
                            href={it.project_url}
                            target="_blank"
                            rel="noreferrer"
                            style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                            className="inline-block px-3.5 py-1.5 text-xs font-semibold rounded-xl border"
                          >
                            Buka Web
                          </a>
                        ) : (
                          <span style={{ color: "var(--text-muted)" }} className="text-xs">—</span>
                        )}'''
assert old_table_action in txt
txt = txt.replace(old_table_action, new_table_action, 1)

p.write_text(txt)
print("PackWorkspace.tsx berhasil diperbarui dengan 7 provider")
PY
Verifikasi: Terminal mencetak PackWorkspace.tsx berhasil diperbarui dengan 7 provider tanpa error.

4. Rebuild Container Docker & Uji Pencarian Lintas Provider
Jalankan perintah berikut untuk membangun ulang container dan memverifikasi endpoint /api/meta serta /api/search:

Bash
cd /opt/mc-pack-updater && docker compose up -d --build && sleep 3
curl -s "http://127.0.0.1:8096/api/meta" | python3 -m json.tool | grep -A 10 '"providers"'
Verifikasi: Output JSON menampilkan daftar kedelapan pilihan ("all", "modrinth", "curseforge", "spigotmc", "bukkitdev", "hangar", "planetminecraft", "github"). Muat ulang [https://mcupdater.evdev.my.id](https://mcupdater.evdev.my.id) dengan Ctrl+F5 untuk mencoba pencarian pada masing-masing provider maupun mode Semua Provider (7).

(Catatan Opsional: Apabila ingin mengaktifkan pencocokan fingerprint hash biner CurseForge atau menaikkan rate-limit GitHub API dari 60 menjadi 5.000 permintaan/jam, tambahkan CURSEFORGE_API_KEY=... dan GITHUB_TOKEN=... pada bagian environment: layanan backend di /opt/mc-pack-updater/docker-compose.yml lalu jalankan docker compose up -d.)

begini, jadi pada menut titik tiga bisa dipilih mau ambil sumber dari provider mana saja (bisa pilih semua juga). lalu prioritas utama dari atas:

https://modrinth.com/
https://www.curseforge.com/
https://www.spigotmc.org/
https://dev.bukkit.org/
https://hangar.papermc.io/
https://www.planetminecraft.com/
https://github.com/


nantinya hasil pencarian atau saat upload gitu, dan plugin/mod nya muncul, pilihan mod/plugin itu bisa di cek diambil dari sumber mana saja dan bisa memilih mau download lewat sumber mana. untuk sistem download otomatis kita, nanti sumber filenya dipilih dari prioritas paling atas. kalau prioritas pertama tidak ada, lanjut ke prioritas kedua. saya perjelas dulu, download jadi satu file .zip/.rar bukan berarti mendownload dari semua sumber, tapi dari 1 sumber prioritas saja

Sistem pemilihan sumber multi-provider dengan urutan prioritas bertingkat kini diterapkan pada backend dan antarmuka:

Menu Titik Tiga (⋮) Multi-Pilih & Prioritas: Anda dapat mencentang provider mana saja yang aktif (atau klik Pilih Semua) serta melihat/mengatur urutan prioritas dari atas ke bawah:

Modrinth (modrinth.com)

CurseForge (curseforge.com)

SpigotMC (spigotmc.org)

BukkitDev (dev.bukkit.org)

Hangar (hangar.papermc.io)

PlanetMinecraft (planetminecraft.com)

GitHub (github.com)

Agregasi Sumber per Mod/Plugin: Baik saat Upload Arsip maupun Search Katalog, setiap mod/plugin digabung menjadi satu baris dengan daftar semua provider tempat file tersebut ditemukan (sources).

Fallback Prioritas Otomatis & Pilihan Manual: Sistem otomatis memilih file unduhan dari provider prioritas tertinggi yang tersedia (jika #1 Modrinth tidak ada, otomatis lanjut ke #2 CurseForge, dst.). Anda juga dapat mengklik lencana provider pada tiap mod/plugin untuk mengganti sumber unduhan secara manual. Saat mengunduh 1-Click Full .ZIP / Delta .ZIP / .MRPACK, hanya 1 file dari 1 sumber terpilih yang diunduh untuk setiap mod/plugin.

1. Perbarui Mesin Resolusi Multi-Sumber & Prioritas (providers.py)
Jalankan perintah berikut di terminal server Ubuntu untuk memperbarui /opt/mc-pack-updater/backend/app/services/providers.py:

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

HEADERS = {"User-Agent": "evdev-mc-pack-updater/2.1 (https://mcupdater.evdev.my.id)"}

meta_cache = TTLCache(maxsize=128, ttl=1800)
BREAKING_PATTERN = re.compile(r"(breaking|config\s*reset|migration|incompatible|wipe)", re.IGNORECASE)

DEFAULT_PROVIDER_PRIORITY = [
    "modrinth",
    "curseforge",
    "spigotmc",
    "bukkitdev",
    "hangar",
    "planetminecraft",
    "github",
]

ALL_PROVIDERS = ["all"] + DEFAULT_PROVIDER_PRIORITY


def normalize_provider_order(enabled_providers: list[str] | None) -> list[str]:
    if not enabled_providers:
        return list(DEFAULT_PROVIDER_PRIORITY)
    cleaned: list[str] = []
    for p in enabled_providers:
        pid = p.strip().lower()
        if pid == "all":
            return list(DEFAULT_PROVIDER_PRIORITY)
        if pid in DEFAULT_PROVIDER_PRIORITY and pid not in cleaned:
            cleaned.append(pid)
    return cleaned if cleaned else list(DEFAULT_PROVIDER_PRIORITY)


def _normalize_project_key(name: str) -> str:
    s = name.lower().strip()
    s = re.sub(r"\[[^\]]*\]|\([^)]*\)", "", s)
    s = re.sub(r"\b(for\s+minecraft|minecraft|mc|mod|plugin|spigot|paper|bukkit|fabric|forge|neoforge|quilt|shader|shaders|resource\s*pack)\b", "", s)
    s = re.sub(r"[^a-z0-9]+", "", s)
    return s or re.sub(r"[^a-z0-9]+", "", name.lower()) or name.lower()


def _pick_best_source(sources: list[dict], priority_order: list[str]) -> dict:
    order_map = {pid: idx for idx, pid in enumerate(priority_order)}
    sorted_sources = sorted(sources, key=lambda s: order_map.get(s.get("provider", ""), 999))

    for s in sorted_sources:
        if s.get("status") in ("update_available", "up_to_date") and s.get("download_url"):
            return s
    for s in sorted_sources:
        if s.get("status") in ("update_available", "up_to_date"):
            return s
    return sorted_sources[0]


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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 71 dari 151
FILE-INI          : part_071_dari_151.md
KATA-GLOBAL       : #282,257 s.d. #286,366 dari 650,101 kata
SHA256-ISI        : 0dea5de5639c
ID-KELUAR         : [BATAS-071]  --> cocokkan dengan ID-MASUK di awal part_072_dari_151.md
BERLANJUT-KE      : part_072_dari_151.md (dimulai di kata global #286,367)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... results.append({ "id": f"{mc_v}-{lat_v}-beta", "label": f"Forge {lat_v} (MC {mc_v} • Beta)", "channel": "beta", "supported_mc_versions": [mc_v], })"
AWAL-BAGIAN-BARU  : "elif plat == "quilt": game_task = client.get("https://meta.quiltmc.org/v3/versions/game") loader_url = ( f"https://meta.quiltmc.org/v3/versions/loader/{mc_filter}" if mc_filter else "https://meta.quiltmc.org/v3/versions/loader" ..."
=============================================================== -->
