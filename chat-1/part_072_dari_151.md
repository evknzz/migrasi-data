<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 72 dari 151
FILE-INI          : part_072_dari_151.md
KATA-GLOBAL       : #286,367 s.d. #290,414 dari 650,101 kata (4,048 kata)
SHA256-ISI        : 6128c0e3ca16
ID-MASUK          : [BATAS-071]  <-- cocokkan dengan ID-KELUAR di akhir part_071_dari_151.md
TERSAMBUNG-DARI   : part_071_dari_151.md (berakhir di kata global #286,366)
AKHIR-BAGIAN-LALU : "... results.append({ "id": f"{mc_v}-{lat_v}-beta", "label": f"Forge {lat_v} (MC {mc_v} • Beta)", "channel": "beta", "supported_mc_versions": [mc_v], })"
AWAL-BAGIAN-INI   : "elif plat == "quilt": game_task = client.get("https://meta.quiltmc.org/v3/versions/game") loader_url = ( f"https://meta.quiltmc.org/v3/versions/loader/{mc_filter}" if mc_filter else "https://meta.quiltmc.org/v3/versions/loader" ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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


async def search_modrinth_by_name(
    client: httpx.AsyncClient,
    sem: asyncio.Semaphore,
    query_name: str,
    target_mc: str,
    target_loader: str,
    stable_only: bool,
) -> dict | None:
    if not query_name or len(query_name) < 2:
        return None
    async with sem:
        try:
            facets = [[f"versions:{target_mc}"]]
            if target_loader and target_loader.lower() not in ("all", "auto", "none"):
                facets.append([f"categories:{target_loader}"])
            r = await client.get(
                f"{MODRINTH_BASE}/search",
                params={"query": query_name, "facets": json.dumps(facets), "limit": 3},
                timeout=8.0,
            )
            if r.status_code != 200:
                return None
            for h in r.json().get("hits") or []:
                title = str(h.get("title") or "")
                slug = str(h.get("slug") or "")
                if _normalize_project_key(title) != _normalize_project_key(query_name) and _normalize_project_key(slug) != _normalize_project_key(query_name):
                    continue
                pid = h["project_id"]
                ptype = h.get("project_type") or "mod"
                ver_obj = await get_compatible_version(client, pid, target_mc, target_loader, stable_only)
                if not ver_obj:
                    return {
                        "provider": "modrinth",
                        "project_id": pid,
                        "project_name": title or slug,
                        "project_url": f"https://modrinth.com/{ptype}/{slug or pid}",
                        "icon_url": h.get("icon_url"),
                        "latest_version": None,
                        "status": "unsupported_target",
                        "download_url": None,
                        "download_filename": f"{slug or pid}.jar",
                        "sha1": None,
                        "sha512": None,
                        "file_size": 0,
                        "changelog": f"Belum ada rilis di Modrinth untuk MC {target_mc}.",
                        "breaking": False,
                    }
                pfile = _pick_primary_file(ver_obj.get("files") or [])
                if not pfile:
                    continue
                changelog_txt = ver_obj.get("changelog") or ""
                return {
                    "provider": "modrinth",
                    "project_id": pid,
                    "project_name": title or slug,
                    "project_url": f"https://modrinth.com/{ptype}/{slug or pid}",
                    "icon_url": h.get("icon_url"),
                    "latest_version": ver_obj.get("version_number"),
                    "status": "update_available",
                    "download_url": pfile.get("url"),
                    "download_filename": pfile.get("filename"),
                    "sha1": (pfile.get("hashes") or {}).get("sha1"),
                    "sha512": (pfile.get("hashes") or {}).get("sha512"),
                    "file_size": pfile.get("size") or 0,
                    "changelog": changelog_txt[:1500],
                    "breaking": bool(BREAKING_PATTERN.search(changelog_txt)),
                }
        except Exception:
            return None
    return None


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
    target_mc: str = "",
) -> dict | None:
    platform_map = {"paper": "PAPER", "purpur": "PAPER", "folia": "PAPER", "velocity": "VELOCITY", "bungeecord": "WATERFALL"}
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
                if _normalize_project_key(slug) != _normalize_project_key(query_name) and _normalize_project_key(proj.get("name", "")) != _normalize_project_key(query_name):
                    continue
                vr = await client.get(
                    f"{HANGAR_BASE}/projects/{owner}/{slug}/versions",
                    params={"platform": hangar_platform, "limit": 8},
                    timeout=8.0,
                )
                if vr.status_code != 200:
                    continue
                versions = vr.json().get("result") or []
                chosen_ver = None
                for ver in versions:
                    plat_deps = (ver.get("platformDependencies") or {}).get(hangar_platform) or []
                    if not target_mc or not plat_deps or target_mc in plat_deps:
                        chosen_ver = ver
                        break
                if not chosen_ver and versions:
                    chosen_ver = versions[0]
                if chosen_ver:
                    dl = (chosen_ver.get("downloads") or {}).get(hangar_platform) or {}
                    dl_url = dl.get("downloadUrl") or dl.get("externalUrl")
                    if dl_url:
                        return {
                            "provider": "hangar",
                            "project_id": f"{owner}/{slug}",
                            "project_name": proj.get("name") or slug,
                            "project_url": f"https://hangar.papermc.io/{owner}/{slug}",
                            "icon_url": proj.get("avatarUrl"),
                            "latest_version": chosen_ver.get("name"),
                            "status": "update_available",
                            "download_url": dl_url,
                            "download_filename": (dl.get("fileInfo") or {}).get("name") or f"{slug}-{chosen_ver.get('name')}.jar",
                            "sha1": None,
                            "sha512": None,
                            "file_size": (dl.get("fileInfo") or {}).get("sizeBytes") or 0,
                            "changelog": chosen_ver.get("description") or "",
                            "breaking": bool(BREAKING_PATTERN.search(chosen_ver.get("description") or "")),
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
                if _normalize_project_key(rname) != _normalize_project_key(query_name) and not rname.lower().startswith(query_name.lower()):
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
                    "status": "update_available" if dl_url else "unsupported_target",
                    "download_url": dl_url,
                    "download_filename": f"{safe_slug}-{ver_name}.jar",
                    "sha1": None,
                    "sha512": None,
                    "file_size": 0,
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
            dl_url = best_file.get("downloadUrl") if best_file else None
            out[int(fp)] = {
                "provider": "bukkitdev" if is_bukkit else "curseforge",
                "project_id": str(mod_id),
                "project_name": mod_data.get("name") or slug,
                "project_url": f"https://dev.bukkit.org/projects/{slug}" if is_bukkit else f"https://www.curseforge.com/minecraft/mc-mods/{slug}",
                "icon_url": (mod_data.get("logo") or {}).get("thumbnailUrl"),
                "current_version": matched_file.get("displayName"),
                "latest_version": best_file.get("displayName") if best_file else None,
                "status": "update_available" if dl_url else "unsupported_target",
                "download_url": dl_url,
                "download_filename": best_file.get("fileName") if best_file else matched_file.get("fileName"),
                "sha1": None,
                "sha512": None,
                "file_size": best_file.get("fileLength") if best_file else 0,
                "changelog": "",
                "breaking": False,
            }
        return out
    except Exception:
        return {}


async def search_curseforge_name_fallback(
    client: httpx.AsyncClient,
    sem: asyncio.Semaphore,
    query_name: str,
    project_type: str,
    mc_version: str,
    loader: str,
    force_bukkit: bool = False,
) -> dict | None:
    if not query_name or len(query_name) < 2:
        return None
    async with sem:
        hits = await search_curseforge_or_bukkit_catalog(
            client, query_name, project_type, mc_version, loader, force_bukkit=force_bukkit
        )
        for h in hits:
            if _normalize_project_key(h.get("project_name", "")) == _normalize_project_key(query_name):
                return {
                    "provider": h["provider"],
                    "project_id": h["project_id"],
                    "project_name": h["project_name"],
                    "project_url": h["project_url"],
                    "icon_url": h["icon_url"],
                    "latest_version": h["latest_version"],
                    "status": h["status"],
                    "download_url": h["download_url"],
                    "download_filename": h["download_filename"],
                    "sha1": None,
                    "sha512": None,
                    "file_size": h["file_size"],
                    "changelog": h["changelog"],
                    "breaking": False,
                }
    return None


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
        "sortField": 2,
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
                    "status": "update_available",
                    "download_url": best_asset.get("browser_download_url"),
                    "download_filename": best_asset.get("name"),
                    "sha1": None,
                    "sha512": None,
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
            return None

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
                if len(results) >= 6:
                    break
    except Exception:
        pass

    if q_clean:
        results.append({
            "original_filename": f"planetminecraft_{web_section}.html",
            "provider": "planetminecraft",
            "project_id": search_url,
            "project_name": f"PlanetMinecraft: {q_clean}",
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
            "changelog": f"Buka halaman katalog PlanetMinecraft untuk mengunduh {project_type}.",
            "breaking": False,
            "conflict": None,
            "is_dependency": False,
            "stored_fallback_path": None,
        })
    return results


# ==============================================================================
# MULTI-PROVIDER UPLOADED JAR RESOLVER (WITH PRIORITY & ALL-SOURCE AGGREGATION)
# ==============================================================================
async def resolve_uploaded_jars(
    jars: list[dict],
    target_mc: str,
    target_loader: str,
    stable_only: bool,
    unknown_storage_dir: str,
    enabled_providers: list[str] | None = None,
) -> list[dict]:
    if not jars:
        return []

    priority_order = normalize_provider_order(enabled_providers)
    enabled_set = set(priority_order)
    is_server_platform = target_loader.lower() in ("paper", "purpur", "folia", "spigot", "velocity", "bungeecord")
    ptype_guess = "plugin" if is_server_platform else "mod"

    sha1_list = [j["sha1"] for j in jars]
    seen_internal_ids: dict[str, str] = {}
    items_out: list[dict] = []
    present_project_ids: set[str] = set()
    pending_required_deps: dict[str, str] = {}

    async with httpx.AsyncClient(headers=HEADERS, timeout=22.0) as client:
        # 1. Batch Hash Lookup (Modrinth & CurseForge)
        hash_map: dict[str, dict] = {}
        projects_map: dict[str, dict] = {}
        target_versions: dict[str, dict | None] = {}

        if "modrinth" in enabled_set:
            try:
                hash_resp = await client.post(
                    f"{MODRINTH_BASE}/version_files",
                    json={"hashes": sha1_list, "algorithm": "sha1"},
                )
                if hash_resp.status_code == 200:
                    hash_map = hash_resp.json()
                project_ids = list({v["project_id"] for v in hash_map.values() if v.get("project_id")})
                if project_ids:
                    proj_resp = await client.get(
                        f"{MODRINTH_BASE}/projects",
                        params={"ids": json.dumps(project_ids)},
                    )
                    if proj_resp.status_code == 200:
                        for p in proj_resp.json():
                            projects_map[p["id"]] = p
                    target_tasks = {
                        pid: asyncio.create_task(
                            get_compatible_version(client, pid, target_mc, target_loader, stable_only)
                        )
                        for pid in project_ids
                    }
                    target_versions = {pid: await task for pid, task in target_tasks.items()}
            except Exception:
                pass

        cf_fp_map: dict[int, dict] = {}
        if "curseforge" in enabled_set or "bukkitdev" in enabled_set:
            cf_fp_map = await match_curseforge_fingerprints(client, jars, target_mc, target_loader)

        # 2. Query semua provider aktif secara paralel agar setiap .jar mengumpulkan semua sumber yang tersedia
        modrinth_sem = asyncio.Semaphore(6)
        cf_sem = asyncio.Semaphore(6)
        bukkit_sem = asyncio.Semaphore(6)
        hangar_sem = asyncio.Semaphore(6)
        spigot_sem = asyncio.Semaphore(6)
        github_sem = asyncio.Semaphore(6)

        mr_name_tasks = {}
        cf_name_tasks = {}
        bukkit_name_tasks = {}
        hangar_tasks = {}
        spigot_tasks = {}
        github_tasks = {}

        for idx, j in enumerate(jars):
            qname = j["meta"]["name"]
            if "modrinth" in enabled_set and j["sha1"] not in hash_map:
                mr_name_tasks[idx] = asyncio.create_task(
                    search_modrinth_by_name(client, modrinth_sem, qname, target_mc, target_loader, stable_only)
                )
            if "curseforge" in enabled_set and j.get("murmur2") not in cf_fp_map:
                cf_name_tasks[idx] = asyncio.create_task(
                    search_curseforge_name_fallback(client, cf_sem, qname, ptype_guess, target_mc, target_loader, force_bukkit=False)
                )
            if "bukkitdev" in enabled_set and is_server_platform and j.get("murmur2") not in cf_fp_map:
                bukkit_name_tasks[idx] = asyncio.create_task(
                    search_curseforge_name_fallback(client, bukkit_sem, qname, "plugin", target_mc, target_loader, force_bukkit=True)
                )
            if "hangar" in enabled_set and is_server_platform:
                hangar_tasks[idx] = asyncio.create_task(
                    search_hangar_fallback(client, hangar_sem, qname, target_loader, target_mc)
                )
            if "spigotmc" in enabled_set and is_server_platform:
                spigot_tasks[idx] = asyncio.create_task(
                    search_spigot_fallback(client, spigot_sem, qname)
                )
            if "github" in enabled_set and j["meta"].get("github_repo"):
                github_tasks[idx] = asyncio.create_task(
                    search_github_repo_release(client, github_sem, j["meta"].get("github_repo"), target_mc, target_loader)
                )

        mr_name_res = {i: await t for i, t in mr_name_tasks.items()}
        cf_name_res = {i: await t for i, t in cf_name_tasks.items()}
        bukkit_name_res = {i: await t for i, t in bukkit_name_tasks.items()}
        hangar_res = {i: await t for i, t in hangar_tasks.items()}
        spigot_res = {i: await t for i, t in spigot_tasks.items()}
        github_res = {i: await t for i, t in github_tasks.items()}

        for idx, j in enumerate(jars):
            meta = j["meta"]
            internal_id = meta.get("internal_id")
            conflict_reason = None
            if internal_id:
                if internal_id in seen_internal_ids:
                    conflict_reason = f"Duplikat internal ID '{internal_id}' dengan {seen_internal_ids[internal_id]}"
                else:
                    seen_internal_ids[internal_id] = j["filename"]

            cur_ver = meta.get("version") or "unknown"
            sources_by_prov: dict[str, dict] = {}
            detected_env = meta.get("environment", "universal")

            # A. Modrinth (Hash atau Name Match)
            if "modrinth" in enabled_set:
                matched_ver = hash_map.get(j["sha1"])
                if matched_ver:
                    pid = matched_ver["project_id"]
                    present_project_ids.add(pid)
                    proj = projects_map.get(pid, {})
                    proj_name = proj.get("title") or meta["name"]
                    slug = proj.get("slug") or pid
                    ptype = proj.get("project_type") or ptype_guess
                    detected_env = _classify_env(proj.get("client_side"), proj.get("server_side"), target_loader)
                    cur_ver = matched_ver.get("version_number") or cur_ver
                    target_ver_obj = target_versions.get(pid)

                    if not target_ver_obj:
                        sources_by_prov["modrinth"] = {
                            "provider": "modrinth",
                            "project_id": pid,
                            "project_name": proj_name,
                            "project_url": f"https://modrinth.com/{ptype}/{slug}",
                            "icon_url": proj.get("icon_url"),
                            "latest_version": None,
                            "status": "unsupported_target",
                            "download_url": None,
                            "download_filename": j["filename"],
                            "sha1": j["sha1"],
                            "sha512": j["sha512"],
                            "file_size": len(j["bytes"]),
                            "changelog": f"Belum ada rilis untuk Minecraft {target_mc} ({target_loader}).",
                            "breaking": False,
                        }
                    else:
                        pfile = _pick_primary_file(target_ver_obj.get("files") or [])
                        latest_ver = target_ver_obj.get("version_number")
                        is_same = (pfile and (pfile.get("hashes") or {}).get("sha1") == j["sha1"]) or (latest_ver == cur_ver)
                        changelog_txt = target_ver_obj.get("changelog") or ""
                        for dep in target_ver_obj.get("dependencies") or []:
                            if dep.get("dependency_type") == "required" and dep.get("project_id"):
                                pending_required_deps[dep["project_id"]] = proj_name
                        sources_by_prov["modrinth"] = {
                            "provider": "modrinth",
                            "project_id": pid,
                            "project_name": proj_name,
                            "project_url": f"https://modrinth.com/{ptype}/{slug}",
                            "icon_url": proj.get("icon_url"),
                            "latest_version": latest_ver,
                            "status": "up_to_date" if is_same else "update_available",
                            "download_url": pfile.get("url") if pfile else None,
                            "download_filename": pfile.get("filename") if pfile else j["filename"],
                            "sha1": (pfile.get("hashes") or {}).get("sha1") if pfile else j["sha1"],
                            "sha512": (pfile.get("hashes") or {}).get("sha512") if pfile else j["sha512"],
                            "file_size": pfile.get("size") if pfile else len(j["bytes"]),
                            "changelog": changelog_txt[:1500],
                            "breaking": bool(BREAKING_PATTERN.search(changelog_txt)),
                        }
                elif mr_name_res.get(idx):
                    mhit = mr_name_res[idx]
                    is_same = bool(mhit.get("latest_version") and str(mhit["latest_version"]).strip() == str(cur_ver).strip())
                    if mhit.get("status") == "update_available" and is_same:
                        mhit = {**mhit, "status": "up_to_date"}
                    sources_by_prov["modrinth"] = mhit

            # B. CurseForge & BukkitDev
            cf_hit = cf_fp_map.get(j.get("murmur2"))
            if cf_hit:
                p_tag = cf_hit["provider"]
                if p_tag in enabled_set:
                    cur_ver = cf_hit.get("current_version") or cur_ver
                    lat_ver = cf_hit.get("latest_version")
                    is_same = bool(lat_ver and str(lat_ver).strip() == str(cur_ver).strip())
                    sources_by_prov[p_tag] = {
                        **cf_hit,
                        "status": "unsupported_target" if not lat_ver else ("up_to_date" if is_same else "update_available"),
                    }
            if "curseforge" in enabled_set and "curseforge" not in sources_by_prov and cf_name_res.get(idx):
                chit = cf_name_res[idx]
                is_same = bool(chit.get("latest_version") and str(chit["latest_version"]).strip() == str(cur_ver).strip())
                if chit.get("status") == "update_available" and is_same:
                    chit = {**chit, "status": "up_to_date"}
                sources_by_prov["curseforge"] = chit
            if "bukkitdev" in enabled_set and "bukkitdev" not in sources_by_prov and bukkit_name_res.get(idx):
                bhit = bukkit_name_res[idx]
                is_same = bool(bhit.get("latest_version") and str(bhit["latest_version"]).strip() == str(cur_ver).strip())
                if bhit.get("status") == "update_available" and is_same:
                    bhit = {**bhit, "status": "up_to_date"}
                sources_by_prov["bukkitdev"] = bhit

            # C. SpigotMC
            if "spigotmc" in enabled_set and spigot_res.get(idx):
                shit = spigot_res[idx]
                is_same = bool(shit.get("latest_version") and str(shit["latest_version"]).strip() == str(cur_ver).strip())
                if shit.get("status") == "update_available" and is_same:
                    shit = {**shit, "status": "up_to_date"}
                sources_by_prov["spigotmc"] = shit

            # D. Hangar
            if "hangar" in enabled_set and hangar_res.get(idx):
                hhit = hangar_res[idx]
                is_same = bool(hhit.get("latest_version") and str(hhit["latest_version"]).strip() == str(cur_ver).strip())
                if hhit.get("status") == "update_available" and is_same:
                    hhit = {**hhit, "status": "up_to_date"}
                sources_by_prov["hangar"] = hhit

            # E. GitHub
            if "github" in enabled_set and github_res.get(idx):
                ghit = github_res[idx]
                is_same = bool(ghit.get("latest_version") and str(ghit["latest_version"]).lstrip("v") == str(cur_ver).lstrip("v"))
                if ghit.get("status") == "update_available" and is_same:
                    ghit = {**ghit, "status": "up_to_date"}
                sources_by_prov["github"] = ghit

            if sources_by_prov:
                ordered_sources = [sources_by_prov[p] for p in priority_order if p in sources_by_prov]
                chosen = _pick_best_source(ordered_sources, priority_order)
                items_out.append({
                    "original_filename": j["filename"],
                    "provider": chosen["provider"],
                    "project_id": chosen["project_id"],
                    "project_name": chosen["project_name"],
                    "project_url": chosen.get("project_url"),
                    "icon_url": chosen.get("icon_url"),
                    "current_version": cur_ver,
                    "latest_version": chosen.get("latest_version"),
                    "status": chosen["status"],
                    "download_url": chosen.get("download_url"),
                    "download_filename": chosen.get("download_filename") or j["filename"],
                    "sha1": chosen.get("sha1") or j["sha1"],
                    "sha512": chosen.get("sha512") or j["sha512"],
                    "file_size": chosen.get("file_size") or len(j["bytes"]),
                    "environment": detected_env,
                    "changelog": chosen.get("changelog") or "",
                    "breaking": bool(chosen.get("breaking")),
                    "conflict": conflict_reason,
                    "is_dependency": False,
                    "stored_fallback_path": None,
                    "sources": ordered_sources,
                })
            else:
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
                    "environment": detected_env,
                    "changelog": "",
                    "breaking": False,
                    "conflict": conflict_reason,
                    "is_dependency": False,
                    "stored_fallback_path": stored_path,
                    "sources": [],
                })

        # Resolusi Dependensi Wajib (Modrinth)
        missing_dep_ids = [pid for pid in pending_required_deps if pid not in present_project_ids]
        if missing_dep_ids and "modrinth" in enabled_set:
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
                    dep_source = {
                        "provider": "modrinth",
                        "project_id": dep_id,
                        "project_name": dproj.get("title") or dep_id,
                        "project_url": f"https://modrinth.com/mod/{slug}",
                        "icon_url": dproj.get("icon_url"),
                        "latest_version": dep_ver.get("version_number"),
                        "status": "update_available",
                        "download_url": pfile.get("url"),
                        "download_filename": pfile.get("filename"),
                        "sha1": (pfile.get("hashes") or {}).get("sha1"),
                        "sha512": (pfile.get("hashes") or {}).get("sha512"),
                        "file_size": pfile.get("size") or 0,
                        "changelog": f"Dependensi wajib untuk {pending_required_deps[dep_id]}.",
                        "breaking": False,
                    }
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
                        "sources": [dep_source],
                    })
            except Exception:
                pass

    return items_out


# ==============================================================================
# MULTI-PROVIDER UNIFIED CATALOG SEARCH (GROUPED BY PROJECT + PRIORITY FALLBACK)
# ==============================================================================
async def search_catalog(
    query: str,
    project_type: str,
    mc_version: str,
    loader: str,
    stable_only: bool,
    provider: str = "all",
    enabled_providers: list[str] | None = None,
) -> list[dict]:
    if enabled_providers:
        priority_order = normalize_provider_order(enabled_providers)
    elif provider and provider.lower() != "all":
        priority_order = normalize_provider_order([provider])
    else:
        priority_order = list(DEFAULT_PROVIDER_PRIORITY)

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 72 dari 151
FILE-INI          : part_072_dari_151.md
KATA-GLOBAL       : #286,367 s.d. #290,414 dari 650,101 kata
SHA256-ISI        : 6128c0e3ca16
ID-KELUAR         : [BATAS-072]  --> cocokkan dengan ID-MASUK di awal part_073_dari_151.md
BERLANJUT-KE      : part_073_dari_151.md (dimulai di kata global #290,415)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... = normalize_provider_order(enabled_providers) elif provider and provider.lower() != "all": priority_order = normalize_provider_order([provider]) else: priority_order = list(DEFAULT_PROVIDER_PRIORITY)"
AWAL-BAGIAN-BARU  : "enabled_set = set(priority_order) tasks = [] async with httpx.AsyncClient(headers=HEADERS, timeout=20.0) as client: if "modrinth" in ..."
=============================================================== -->
