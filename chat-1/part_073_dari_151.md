<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 73 dari 151
FILE-INI          : part_073_dari_151.md
KATA-GLOBAL       : #290,415 s.d. #294,429 dari 650,101 kata (4,015 kata)
SHA256-ISI        : cab859891e22
ID-MASUK          : [BATAS-072]  <-- cocokkan dengan ID-KELUAR di akhir part_072_dari_151.md
TERSAMBUNG-DARI   : part_072_dari_151.md (berakhir di kata global #290,414)
AKHIR-BAGIAN-LALU : "... = normalize_provider_order(enabled_providers) elif provider and provider.lower() != "all": priority_order = normalize_provider_order([provider]) else: priority_order = list(DEFAULT_PROVIDER_PRIORITY)"
AWAL-BAGIAN-INI   : "enabled_set = set(priority_order) tasks = [] async with httpx.AsyncClient(headers=HEADERS, timeout=20.0) as client: if "modrinth" in ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
    enabled_set = set(priority_order)
    tasks = []

    async with httpx.AsyncClient(headers=HEADERS, timeout=20.0) as client:
        if "modrinth" in enabled_set:
            tasks.append(search_modrinth_catalog(client, query, project_type, mc_version, loader, stable_only))

        if "curseforge" in enabled_set:
            tasks.append(search_curseforge_or_bukkit_catalog(client, query, project_type, mc_version, loader, force_bukkit=False))

        if "bukkitdev" in enabled_set and (len(enabled_set) == 1 or project_type == "plugin"):
            tasks.append(search_curseforge_or_bukkit_catalog(client, query, "plugin", mc_version, loader, force_bukkit=True))

        if "spigotmc" in enabled_set and (len(enabled_set) == 1 or project_type == "plugin"):
            tasks.append(search_spigot_catalog(client, query, mc_version))

        if "hangar" in enabled_set and (len(enabled_set) == 1 or project_type == "plugin"):
            tasks.append(search_hangar_catalog(client, query, mc_version, loader))

        if "planetminecraft" in enabled_set and (len(enabled_set) == 1 or project_type in ("mod", "resourcepack", "shader")):
            tasks.append(search_planetminecraft_catalog(client, query, project_type, mc_version))

        if "github" in enabled_set:
            tasks.append(search_github_catalog(client, query, project_type, mc_version, loader))

        batches = await asyncio.gather(*tasks, return_exceptions=True)

    # Gabungkan item dengan proyek yang sama lintas provider sehingga tampil 1 entri dengan semua sumbernya
    grouped: dict[str, dict] = {}
    group_order: list[str] = []

    for batch in batches:
        if isinstance(batch, Exception) or not isinstance(batch, list):
            continue
        for item in batch:
            prov = item.get("provider") or "modrinth"
            norm_key = _normalize_project_key(item.get("project_name") or item.get("project_id") or "")
            src_entry = {
                "provider": prov,
                "project_id": item.get("project_id"),
                "project_name": item.get("project_name"),
                "project_url": item.get("project_url"),
                "icon_url": item.get("icon_url"),
                "latest_version": item.get("latest_version"),
                "status": item.get("status"),
                "download_url": item.get("download_url"),
                "download_filename": item.get("download_filename"),
                "sha1": item.get("sha1"),
                "sha512": item.get("sha512"),
                "file_size": item.get("file_size") or 0,
                "changelog": item.get("changelog") or "",
                "breaking": bool(item.get("breaking")),
            }

            if norm_key not in grouped:
                grouped[norm_key] = {
                    "base": item,
                    "sources_by_prov": {prov: src_entry},
                }
                group_order.append(norm_key)
            else:
                if prov not in grouped[norm_key]["sources_by_prov"]:
                    grouped[norm_key]["sources_by_prov"][prov] = src_entry

    merged: list[dict] = []
    for gk in group_order:
        entry = grouped[gk]
        smap = entry["sources_by_prov"]
        ordered_sources = [smap[p] for p in priority_order if p in smap]
        if not ordered_sources:
            ordered_sources = list(smap.values())
        chosen = _pick_best_source(ordered_sources, priority_order)
        base = dict(entry["base"])
        base.update({
            "original_filename": chosen.get("download_filename") or base.get("original_filename"),
            "provider": chosen["provider"],
            "project_id": chosen["project_id"],
            "project_name": chosen["project_name"],
            "project_url": chosen.get("project_url"),
            "icon_url": chosen.get("icon_url") or base.get("icon_url"),
            "latest_version": chosen.get("latest_version"),
            "status": chosen["status"],
            "download_url": chosen.get("download_url"),
            "download_filename": chosen.get("download_filename"),
            "sha1": chosen.get("sha1"),
            "sha512": chosen.get("sha512"),
            "file_size": chosen.get("file_size") or 0,
            "changelog": chosen.get("changelog") or "",
            "breaking": bool(chosen.get("breaking")),
            "sources": ordered_sources,
        })
        merged.append(base)

    return merged
EOF
Verifikasi: Berkas providers.py tersimpan tanpa pesan error.

2. Perbarui Endpoint Backend (main.py) untuk Menerima Daftar Provider & Urutan Prioritas
Jalankan perintah berikut di terminal server Ubuntu agar endpoint /api/scan/upload, /api/scan/complete, dan /api/search meneruskan pilihan provider beserta urutan prioritasnya:

Bash
sudo python3 - <<'PY'
from pathlib import Path
import re

p = Path("/opt/mc-pack-updater/backend/app/main.py")
txt = p.read_text()

# 1. Pastikan DEFAULT_PROVIDER_PRIORITY di-import
if "DEFAULT_PROVIDER_PRIORITY" not in txt:
    txt = txt.replace(
        "ALL_PROVIDERS,",
        "ALL_PROVIDERS,\n    DEFAULT_PROVIDER_PRIORITY,",
        1,
    )

# 2. Tambahkan field sources pada Pydantic PackItem jika ada di main.py atau schemas.py
for schema_candidate in [p, Path("/opt/mc-pack-updater/backend/app/schemas.py"), Path("/opt/mc-pack-updater/backend/app/models.py")]:
    if schema_candidate.exists():
        stxt = schema_candidate.read_text()
        if "class PackItem(" in stxt and "sources:" not in stxt:
            stxt = stxt.replace(
                "stored_fallback_path: str | None = None",
                "stored_fallback_path: str | None = None\n    sources: list[dict] = []",
                1,
            )
            schema_candidate.write_text(stxt)

# 3. Perbarui /api/meta untuk menyertakan default_priority
txt = txt.replace(
    '"providers": ALL_PROVIDERS,',
    '"providers": ALL_PROVIDERS,\n        "default_priority": DEFAULT_PROVIDER_PRIORITY,',
    1,
)

# 4. Perbarui /api/scan/upload agar menerima enabled_providers
old_upload_sig = '''    stable_only: bool = Form(True),
):'''
new_upload_sig = '''    stable_only: bool = Form(True),
    enabled_providers: str = Form(""),
):'''
txt = txt.replace(old_upload_sig, new_upload_sig)

old_resolve_call = '''    items = await resolve_uploaded_jars(
        jars, effective_mc, effective_loader, stable_only, UNKNOWN_DIR
    )'''
new_resolve_call = '''    prov_list = [x.strip() for x in enabled_providers.split(",") if x.strip()] if enabled_providers else None
    items = await resolve_uploaded_jars(
        jars, effective_mc, effective_loader, stable_only, UNKNOWN_DIR, enabled_providers=prov_list
    )'''
txt = txt.replace(old_resolve_call, new_resolve_call)

# 5. Perbarui /api/search agar menerima providers (urutan prioritas)
old_search_ep = '''@app.get("/api/search")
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

new_search_ep = '''@app.get("/api/search")
async def search_endpoint(
    q: str = Query(""),
    project_type: str = Query("mod"),
    mc_version: str = Query("1.21.4"),
    loader: str = Query("fabric"),
    stable_only: bool = Query(True),
    provider: str = Query("all"),
    providers: str = Query(""),
):
    prov_list = [x.strip() for x in providers.split(",") if x.strip()] if providers else None
    items = await search_catalog(q, project_type, mc_version, loader, stable_only, provider, enabled_providers=prov_list)
    return {"items": items}'''

assert old_search_ep in txt, "Blok /api/search tidak ditemukan di main.py"
txt = txt.replace(old_search_ep, new_search_ep, 1)

p.write_text(txt)
print("main.py berhasil diperbarui")
PY
Verifikasi: Terminal menampilkan main.py berhasil diperbarui tanpa error.

3. Perbarui Frontend (scanner.ts dan PackWorkspace.tsx)
Jalankan perintah berikut di terminal server Ubuntu untuk memperbarui menu titik tiga (⋮) dengan checklist multi-provider + urutan prioritas #1–#7 serta pemilih sumber unduhan per mod/plugin:

Bash
cat << 'EOF' > /opt/mc-pack-updater/frontend/src/types/scanner.ts
export type ItemStatus =
  | "update_available"
  | "up_to_date"
  | "unsupported_target"
  | "unknown";

export interface ProviderSource {
  provider: string;
  project_id?: string | null;
  project_name: string;
  project_url?: string | null;
  icon_url?: string | null;
  latest_version?: string | null;
  status: ItemStatus;
  download_url?: string | null;
  download_filename: string;
  sha1?: string | null;
  sha512?: string | null;
  file_size: number;
  changelog: string;
  breaking: boolean;
}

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
  sources?: ProviderSource[];
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/src/components/PackWorkspace.tsx
"use client";

import React, { useEffect, useMemo, useRef, useState } from "react";
import { ItemStatus, PackItem, ProviderSource } from "@/types/scanner";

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

const DEFAULT_PROVIDER_PRIORITY = [
  "modrinth",
  "curseforge",
  "spigotmc",
  "bukkitdev",
  "hangar",
  "planetminecraft",
  "github",
];

const PROVIDER_META: Record<string, { label: string; domain: string; color: string }> = {
  modrinth: {
    label: "Modrinth",
    domain: "modrinth.com",
    color: "bg-emerald-500/15 text-emerald-500 border-emerald-500/35",
  },
  curseforge: {
    label: "CurseForge",
    domain: "curseforge.com",
    color: "bg-orange-500/15 text-orange-500 border-orange-500/35",
  },
  spigotmc: {
    label: "SpigotMC",
    domain: "spigotmc.org",
    color: "bg-amber-500/15 text-amber-500 border-amber-500/35",
  },
  bukkitdev: {
    label: "BukkitDev",
    domain: "dev.bukkit.org",
    color: "bg-yellow-500/15 text-yellow-500 border-yellow-500/35",
  },
  hangar: {
    label: "Hangar",
    domain: "hangar.papermc.io",
    color: "bg-sky-500/15 text-sky-500 border-sky-500/35",
  },
  planetminecraft: {
    label: "PlanetMinecraft",
    domain: "planetminecraft.com",
    color: "bg-lime-500/15 text-lime-500 border-lime-500/35",
  },
  github: {
    label: "GitHub",
    domain: "github.com",
    color: "bg-slate-500/15 text-slate-400 border-slate-500/35",
  },
};

function renderProviderBadge(provider?: string | null) {
  if (!provider) return null;
  const meta = PROVIDER_META[provider.toLowerCase()] || {
    label: provider,
    domain: "",
    color: "bg-indigo-500/15 text-indigo-400 border-indigo-500/35",
  };
  return (
    <span className={`px-2.5 py-0.5 text-[11px] font-bold rounded-full border ${meta.color}`}>
      {meta.label}
    </span>
  );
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
      "--bg-card": "rgba(255, 255, 255, 0.96)",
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
      "--bg-card": "rgba(255, 255, 255, 0.96)",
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
      "--bg-card": "rgba(255, 255, 255, 0.96)",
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
      "--bg-card": "rgba(255, 255, 255, 0.96)",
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
      "--bg-card": "rgba(255, 255, 255, 0.96)",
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
      "--bg-card": "rgba(255, 255, 255, 0.96)",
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
      "--bg-card": "#ffffff",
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
      "--bg-card": "#122946",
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

const SNOWFLAKES = Array.from({ length: 42 }, (_, idx) => ({
  id: idx,
  left: `${(idx * 2.4) % 100}%`,
  delay: `${(idx * 0.37) % 7}s`,
  duration: `${6 + (idx % 6)}s`,
  size: `${11 + (idx % 12)}px`,
  glyph: ["❄", "❅", "❆", "•"][idx % 4],
}));

const CHUNK_SIZE = 15 * 1024 * 1024; // 15 MB per chunk

export default function PackWorkspace({ initialSnapshot }: Props) {
  // Theme, Snowfall & Three-dots Menu State
  const [themeId, setThemeId] = useState<string>("cutie-sakura");
  const [themeCat, setThemeCat] = useState<ThemeCategory>("cuties");
  const [snowEnabled, setSnowEnabled] = useState<boolean>(true);
  const [menuOpen, setMenuOpen] = useState<boolean>(false);
  const menuRef = useRef<HTMLDivElement | null>(null);

  // Provider Multi-Select & Priority Order State (#1 Modrinth -> #7 GitHub)
  const [providerOrder, setProviderOrder] = useState<string[]>(DEFAULT_PROVIDER_PRIORITY);
  const [enabledProviders, setEnabledProviders] = useState<string[]>(DEFAULT_PROVIDER_PRIORITY);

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
    try {
      const savedOrder = JSON.parse(localStorage.getItem("mcupdater_provider_order") || "null");
      if (Array.isArray(savedOrder) && savedOrder.length === DEFAULT_PROVIDER_PRIORITY.length) {
        setProviderOrder(savedOrder);
      }
      const savedEnabled = JSON.parse(localStorage.getItem("mcupdater_enabled_providers") || "null");
      if (Array.isArray(savedEnabled) && savedEnabled.length > 0) {
        setEnabledProviders(savedEnabled);
      }
    } catch {}
  }, []);

  const orderedActiveProviders = useMemo(
    () => providerOrder.filter((p) => enabledProviders.includes(p)),
    [providerOrder, enabledProviders]
  );

  const toggleProviderEnabled = (pid: string) => {
    setEnabledProviders((prev) => {
      let next: string[];
      if (prev.includes(pid)) {
        if (prev.length <= 1) return prev; // Minimal 1 provider harus aktif
        next = prev.filter((x) => x !== pid);
      } else {
        next = [...prev, pid];
      }
      localStorage.setItem("mcupdater_enabled_providers", JSON.stringify(next));
      return next;
    });
  };

  const selectAllProviders = () => {
    setEnabledProviders([...providerOrder]);
    localStorage.setItem("mcupdater_enabled_providers", JSON.stringify(providerOrder));
  };

  const moveProviderPriority = (idx: number, direction: -1 | 1) => {
    const targetIdx = idx + direction;
    if (targetIdx < 0 || targetIdx >= providerOrder.length) return;
    setProviderOrder((prev) => {
      const copy = [...prev];
      const [moved] = copy.splice(idx, 1);
      copy.splice(targetIdx, 0, moved);
      localStorage.setItem("mcupdater_provider_order", JSON.stringify(copy));
      return copy;
    });
  };

  const resetProviderPriority = () => {
    setProviderOrder([...DEFAULT_PROVIDER_PRIORITY]);
    setEnabledProviders([...DEFAULT_PROVIDER_PRIORITY]);
    localStorage.setItem("mcupdater_provider_order", JSON.stringify(DEFAULT_PROVIDER_PRIORITY));
    localStorage.setItem("mcupdater_enabled_providers", JSON.stringify(DEFAULT_PROVIDER_PRIORITY));
  };

  useEffect(() => {
    const handleClickOutside = (e: MouseEvent) => {
      if (menuRef.current && !menuRef.current.contains(e.target as Node)) {
        setMenuOpen(false);
      }
    };
    document.addEventListener("mousedown", handleClickOutside);
    return () => document.removeEventListener("mousedown", handleClickOutside);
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

  const toggleSnow = () => {
    setSnowEnabled((prev) => {
      const next = !prev;
      localStorage.setItem("mcupdater_snow", String(next));
      return next;
    });
  };

  const [mode, setMode] = useState<"upload" | "search">("upload");
  const [mcVersions, setMcVersions] = useState<string[]>(["26.4", "26.3", "26.2", "26.1", "1.21.4", "1.21.1", "1.20.4", "1.20.1"]);
  const [modLoaders, setModLoaders] = useState<string[]>(["fabric", "neoforge", "forge", "quilt"]);
  const [serverPlatforms, setServerPlatforms] = useState<string[]>(["paper", "purpur", "velocity", "bungeecord"]);

  // Upload & Bidirectional Compatibility State
  const fileInputRef = useRef<HTMLInputElement | null>(null);
  const [dragActive, setDragActive] = useState<boolean>(false);
  const [file, setFile] = useState<File | null>(null);

  const [uploadPlatform, setUploadPlatform] = useState<string>(initialSnapshot?.target_platform || "auto");
  const [loaderOptions, setLoaderOptions] = useState<LoaderOption[]>([]);
  const [loaderChannel, setLoaderChannel] = useState<LoaderChannelFilter>("all");
  const [loadingLoaderOpts, setLoadingLoaderOpts] = useState<boolean>(false);
  const [selectedLoaderVer, setSelectedLoaderVer] = useState<string>("");
  const [uploadMc, setUploadMc] = useState<string>(initialSnapshot?.target_mc_version || "auto");
  const [stableOnly, setStableOnly] = useState<boolean>(true);

  // Search state
  const [searchQuery, setSearchQuery] = useState<string>("");
  const [searchType, setSearchType] = useState<string>("mod");
  const [searchMc, setSearchMc] = useState<string>("1.21.4");
  const [searchLoader, setSearchLoader] = useState<string>("fabric");
  const [searchResults, setSearchResults] = useState<PackItem[]>([]);
  const [hasSearched, setHasSearched] = useState<boolean>(false);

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

  // Simple Loading States
  const [loadingPhase, setLoadingPhase] = useState<"idle" | "uploading" | "scanning">("idle");
  const [loadingLabel, setLoadingLabel] = useState<string>("Memproses...");
  const [uploadPercent, setUploadPercent] = useState<number>(0);
  const [uploadedMB, setUploadedMB] = useState<number>(0);
  const [totalMB, setTotalMB] = useState<number>(0);
  const [downloading, setDownloading] = useState<boolean>(false);
  const [errorMsg, setErrorMsg] = useState<string>("");

  const isBusy = loadingPhase !== "idle";

  const applySelectedSource = (item: PackItem, targetProvider: string): PackItem => {
    const found = item.sources?.find((s) => s.provider === targetProvider);
    if (!found) return item;
    return {
      ...item,
      provider: found.provider,
      project_id: found.project_id ?? item.project_id,
      project_name: found.project_name || item.project_name,
      project_url: found.project_url ?? item.project_url,
      icon_url: found.icon_url || item.icon_url,
      latest_version: found.latest_version ?? null,
      status: found.status,
      download_url: found.download_url ?? null,
      download_filename: found.download_filename || item.download_filename,
      sha1: found.sha1 ?? item.sha1,
      sha512: found.sha512 ?? item.sha512,
      file_size: found.file_size || item.file_size,
      changelog: found.changelog || item.changelog,
      breaking: found.breaking,
    };
  };

  const handleSelectSearchResultSource = (projectKey: string, targetProvider: string) => {
    setSearchResults((prev) =>
      prev.map((it) => {
        const key = `${it.project_name}-${it.original_filename}`;
        return key === projectKey ? applySelectedSource(it, targetProvider) : it;
      })
    );
  };

  const handleSelectPackItemSource = (originalFilename: string, targetProvider: string) => {
    setItems((prev) =>
      prev.map((it) =>
        it.original_filename === originalFilename ? applySelectedSource(it, targetProvider) : it
      )
    );
  };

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

  const loadPlatformVersions = async (platform: string, mcFilter?: string) => {
    setLoadingLoaderOpts(true);
    try {
      const params = new URLSearchParams({ platform });
      if (mcFilter) params.set("mc_version", mcFilter);
      const res = await fetch(`/api/platform-versions?${params.toString()}`);
      const text = await res.text();
      const data = JSON.parse(text);
      setLoaderOptions(data.versions || []);
    } catch {
      setLoaderOptions([
        {
          id: `${platform}-latest`,
          label: `${platform.toUpperCase()} Latest Release`,
          channel: "release",
          supported_mc_versions: mcVersions,
        },
      ]);
    } finally {
      setLoadingLoaderOpts(false);
    }
  };

  const handlePlatformChange = async (newPlatform: string) => {
    setUploadPlatform(newPlatform);
    setSelectedLoaderVer("");
    setLoaderChannel("all");
    setLoaderOptions([]);
    if (newPlatform === "auto") {
      setUploadMc("auto");
      return;
    }
    setUploadMc("");
    await loadPlatformVersions(newPlatform);
  };

  const handleLoaderChannelChange = (ch: LoaderChannelFilter) => {
    setLoaderChannel(ch);
    if (selectedLoaderVer) {
      const chosen = loaderOptions.find((o) => o.id === selectedLoaderVer);
      if (chosen && ch !== "all" && chosen.channel !== ch) {
        setSelectedLoaderVer("");
      }
    }
  };

  const handleLoaderVersionChange = (verId: string) => {
    setSelectedLoaderVer(verId);
    if (!verId) return;
    const chosen = loaderOptions.find((o) => o.id === verId);
    const supported = chosen?.supported_mc_versions || [];
    if (supported.length > 0 && (!uploadMc || !supported.includes(uploadMc))) {
      setUploadMc(supported[0]);
    }
  };

  const handleMinecraftVersionChange = async (newMc: string) => {
    setUploadMc(newMc);
    if (uploadPlatform === "auto") return;

    if (!newMc) {
      await loadPlatformVersions(uploadPlatform);
      return;
    }

    if (uploadPlatform === "fabric" || uploadPlatform === "quilt") {
      await loadPlatformVersions(uploadPlatform, newMc);
    }

    if (selectedLoaderVer) {
      const chosen = loaderOptions.find((o) => o.id === selectedLoaderVer);
      if (chosen && chosen.supported_mc_versions.length > 0 && !chosen.supported_mc_versions.includes(newMc)) {
        setSelectedLoaderVer("");
      }
    }
  };

  const resetPlatformVersionFilters = async () => {
    setSelectedLoaderVer("");
    setLoaderChannel("all");
    if (uploadPlatform === "auto") {
      setUploadMc("auto");
    } else {
      setUploadMc("");
      await loadPlatformVersions(uploadPlatform);
    }
  };

  const filteredLoaderOptions = useMemo(() => {
    if (uploadPlatform === "auto") return [];
    return loaderOptions.filter((opt) => {
      if (loaderChannel !== "all" && opt.channel !== loaderChannel) return false;
      if (uploadMc && opt.supported_mc_versions.length > 0 && !opt.supported_mc_versions.includes(uploadMc)) {
        return false;
      }
      return true;
    });
  }, [uploadPlatform, uploadMc, loaderOptions, loaderChannel]);

  const filteredMcOptions = useMemo(() => {
    if (uploadPlatform === "auto") return mcVersions;
    if (!selectedLoaderVer) {
      const union = new Set<string>();
      filteredLoaderOptions.forEach((o) => o.supported_mc_versions.forEach((v) => union.add(v)));
      if (union.size > 0) {
        return mcVersions.filter((v) => union.has(v));
      }
      return mcVersions;
    }
    const chosen = loaderOptions.find((o) => o.id === selectedLoaderVer);
    return chosen?.supported_mc_versions?.length ? chosen.supported_mc_versions : mcVersions;
  }, [uploadPlatform, selectedLoaderVer, loaderOptions, filteredLoaderOptions, mcVersions]);

  const handleDropFile = (e: React.DragEvent<HTMLDivElement>) => {
    e.preventDefault();
    setDragActive(false);
    const dropped = e.dataTransfer.files?.[0];
    if (dropped) setFile(dropped);
  };

  const sendFormWithProgress = (
    url: string,
    form: FormData,
    baseBytes: number,
    totalBytes: number
  ): Promise<string> => {
    return new Promise((resolve, reject) => {
      const xhr = new XMLHttpRequest();
      xhr.open("POST", url);
      xhr.upload.onprogress = (ev) => {
        if (ev.lengthComputable) {
          const currentUploaded = Math.min(totalBytes, baseBytes + ev.loaded);
          const pct = Math.min(100, Math.round((currentUploaded / totalBytes) * 100));
          setUploadPercent(pct);
          setUploadedMB(+(currentUploaded / (1024 * 1024)).toFixed(1));
        }
      };
      xhr.onload = () => {
        if (xhr.status >= 200 && xhr.status < 300) {
          resolve(xhr.responseText);
        } else {
          let msg = `Gagal memproses unggahan (HTTP ${xhr.status}).`;
          try {
            const parsed = JSON.parse(xhr.responseText);
            if (parsed.detail) msg = parsed.detail;
          } catch {}
          reject(new Error(msg));
        }
      };
      xhr.onerror = () => reject(new Error("Koneksi terputus saat mengunggah file."));
      xhr.send(form);
    });
  };

  const handleUploadScan = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!file) return;

    setLoadingPhase("uploading");
    setLoadingLabel("Mengunggah arsip ke server...");
    setUploadPercent(0);
    setUploadedMB(0);
    setTotalMB(+(file.size / (1024 * 1024)).toFixed(1));
    setErrorMsg("");

    try {
      let effectiveMc = uploadMc || "auto";
      if (uploadPlatform !== "auto" && !uploadMc && selectedLoaderVer) {
        const chosen = loaderOptions.find((o) => o.id === selectedLoaderVer);
        if (chosen?.supported_mc_versions?.length) {
          effectiveMc = chosen.supported_mc_versions[0];
        }
      }

      const providersCsv = orderedActiveProviders.join(",");
      let rawResponseText = "";

      if (file.size <= CHUNK_SIZE) {
        const form = new FormData();
        form.append("file", file);
        form.append("target_mc_version", effectiveMc);
        form.append("target_platform", uploadPlatform);
        form.append("loader_version", selectedLoaderVer || "auto");
        form.append("stable_only", String(stableOnly));
        form.append("enabled_providers", providersCsv);

        rawResponseText = await sendFormWithProgress("/api/scan/upload", form, 0, file.size);
        setUploadPercent(100);
        setLoadingPhase("scanning");
        setLoadingLabel(`Memindai ${orderedActiveProviders.length} provider sesuai prioritas...`);
      } else {
        const uploadId = `${Date.now()}_${Math.random().toString(36).slice(2, 10)}`;
        const totalChunks = Math.ceil(file.size / CHUNK_SIZE);

        for (let idx = 0; idx < totalChunks; idx++) {
          const start = idx * CHUNK_SIZE;
          const end = Math.min(file.size, start + CHUNK_SIZE);
          const slice = file.slice(start, end);

          const chunkForm = new FormData();
          chunkForm.append("upload_id", uploadId);
          chunkForm.append("chunk_index", String(idx));
          chunkForm.append("total_chunks", String(totalChunks));
          chunkForm.append("chunk", slice, `${file.name}.part${idx}`);

          await sendFormWithProgress("/api/scan/chunk", chunkForm, start, file.size);
        }

        setUploadPercent(100);
        setLoadingPhase("scanning");
        setLoadingLabel(`Memindai ${orderedActiveProviders.length} provider sesuai prioritas...`);

        const completeForm = new FormData();
        completeForm.append("upload_id", uploadId);
        completeForm.append("filename", file.name);
        completeForm.append("total_chunks", String(totalChunks));
        completeForm.append("target_mc_version", effectiveMc);
        completeForm.append("target_platform", uploadPlatform);
        completeForm.append("loader_version", selectedLoaderVer || "auto");
        completeForm.append("stable_only", String(stableOnly));
        completeForm.append("enabled_providers", providersCsv);

        const compRes = await fetch("/api/scan/complete", { method: "POST", body: completeForm });
        rawResponseText = await compRes.text();
        if (!compRes.ok) {
          let msg = `Gagal menggabungkan arsip (HTTP ${compRes.status}).`;
          try {
            const parsed = JSON.parse(rawResponseText);
            if (parsed.detail) msg = parsed.detail;
          } catch {}
          throw new Error(msg);
        }
      }

      const data = JSON.parse(rawResponseText);
      setItems(data.items || []);
      setActiveMc(data.target_mc_version);
      setActivePlatform(data.target_platform);
      setPackTitle(file.name.replace(/\.(zip|rar|jar)$/i, ""));
      setSharedUrl("");
    } catch (err: any) {
      setErrorMsg(err.message || "Terjadi kesalahan saat memindai file.");
    } finally {
      setLoadingPhase("idle");
    }
  };

  const handleCatalogSearch = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoadingPhase("scanning");
    setLoadingLabel(`Mencari ${searchType} dari ${orderedActiveProviders.length} provider...`);
    setErrorMsg("");
    setHasSearched(true);
    try {
      const effectiveLoader =
        searchType === "resourcepack" ? "all" : searchLoader || "all";
      const params = new URLSearchParams({
        q: searchQuery,
        project_type: searchType,
        mc_version: searchMc,
        loader: effectiveLoader,
        stable_only: String(stableOnly),
        providers: orderedActiveProviders.join(","),
      });
      const res = await fetch(`/api/search?${params.toString()}`);
      const rawText = await res.text();
      const data = JSON.parse(rawText);
      setSearchResults(data.items || []);
    } catch {
      setErrorMsg("Gagal mencari katalog dari penyedia.");
    } finally {
      setLoadingPhase("idle");
    }
  };

  const addSearchItemToPack = (item: PackItem) => {
    setActiveMc(searchMc);
    if (searchType === "mod" || searchType === "plugin") {
      setActivePlatform(searchLoader);
    }
    setItems((prev) => {
      if (prev.some((p) => p.project_name.toLowerCase() === item.project_name.toLowerCase())) return prev;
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

  const handleSaveSnapshot = async () => {
    if (!items.length) return;
    setLoadingPhase("scanning");
    setLoadingLabel("Menyimpan snapshot...");
    try {
      const res = await fetch("/api/snapshots", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          title: packTitle,
          target_mc_version: activeMc,
          target_platform: activePlatform,
          release_channel: stableOnly ? "release" : "all",
          discord_webhook: webhookUrl || null,
          items,
        }),
      });
      const data = await res.json();
      if (data.url) setSharedUrl(data.url);
    } finally {
      setLoadingPhase("idle");
    }
  };

  const counts = useMemo(() => {
    return {
      all: items.length,
      update_available: items.filter((i) => i.status === "update_available").length,
      up_to_date: items.filter((i) => i.status === "up_to_date").length,
      unsupported_target: items.filter((i) => i.status === "unsupported_target").length,
      unknown: items.filter((i) => i.status === "unknown").length,
    };
  }, [items]);

  const filteredItems = useMemo(() => {
    return items.filter((it) => {
      if (statusFilter !== "all" && it.status !== statusFilter) return false;
      if (keywordFilter.trim()) {
        const q = keywordFilter.toLowerCase();
        return (
          it.project_name.toLowerCase().includes(q) ||
          it.original_filename.toLowerCase().includes(q)
        );
      }
      return true;
    });
  }, [items, statusFilter, keywordFilter]);

  const statusBadge = (status: ItemStatus) => {
    switch (status) {
      case "update_available":
        return (
          <span className="px-3 py-1 text-xs font-semibold rounded-full bg-emerald-500/15 text-emerald-500 border border-emerald-500/30">
            ✨ Tersedia Update
          </span>
        );
      case "up_to_date":
        return (
          <span className="px-3 py-1 text-xs font-semibold rounded-full bg-sky-500/15 text-sky-500 border border-sky-500/30">
            🌷 Sudah Terbaru
          </span>
        );
      case "unsupported_target":
        return (
          <span className="px-3 py-1 text-xs font-semibold rounded-full bg-amber-500/15 text-amber-500 border border-amber-500/30">
            🍑 Belum Mendukung Target
          </span>
        );
      default:
        return (
          <span
            style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)", borderColor: "var(--border-main)" }}
            className="px-3 py-1 text-xs font-semibold rounded-full border"
          >
            🎀 Tidak Dikenal
          </span>
        );
    }
  };

  const categoryThemes = THEMES.filter((t) => t.category === themeCat);

  return (
    <div
      style={{
        ...(currentTheme.vars as React.CSSProperties),
        background: "var(--bg-page)",
        color: "var(--text-main)",
      }}
      className="relative min-h-screen overflow-x-hidden transition-colors duration-300"
    >
      {/* Efek Hujan Salju pada Tema Natal */}
      {currentTheme.isChristmas && snowEnabled && (
        <div className="pointer-events-none fixed inset-0 z-20 overflow-hidden" aria-hidden="true">
          {SNOWFLAKES.map((sf) => (
            <span
              key={sf.id}
              style={{
                left: sf.left,
                animationDelay: sf.delay,
                animationDuration: sf.duration,
                fontSize: sf.size,
              }}
              className="absolute -top-8 text-white drop-shadow-[0_0_6px_rgba(255,255,255,0.9)] animate-snow select-none"
            >
              {sf.glyph}
            </span>
          ))}
        </div>
      )}

      {/* Ornamen Natal di Bagian Atas */}
      {currentTheme.isChristmas && (
        <div className="relative z-30">
          <div className="h-2.5 w-full candy-cane-bar shadow-xs" />
          <div className="flex items-center justify-around py-1.5 px-2 bg-black/15 backdrop-blur-xs text-sm md:text-base select-none overflow-hidden">
            {Array.from({ length: 18 }).map((_, i) => (
              <span
                key={i}
                style={{ animationDelay: `${(i % 5) * 0.3}s` }}
                className="animate-twinkle"
              >
                {["🔴", "🟡", "🟢", "🔵", "⭐"][i % 5]}
              </span>
            ))}
          </div>
        </div>
      )}

      <div className="relative max-w-6xl mx-auto px-4 py-7 space-y-5">
        {/* Header Utama dengan z-40 agar Menu Dropdown (⋮) Selalu di Lapisan Paling Atas */}
        <header
          style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
          className="relative z-40 border rounded-3xl p-6 shadow-lg flex items-center justify-between gap-4"
        >
          {currentTheme.isChristmas && (
            <div className="pointer-events-none absolute bottom-1.5 left-6 text-xs opacity-75 select-none">
              🎄🎁🔔❄️🦌⛄✨
            </div>
          )}

          <div className="space-y-1 pr-2">
            <div
              style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)" }}
              className="inline-flex items-center gap-1.5 px-3 py-0.5 rounded-full text-xs font-bold"
            >
              <span>{currentTheme.isChristmas ? "🎅 Merry Christmas" : `${currentTheme.emoji} ${currentTheme.name}`}</span>
              <span>• {orderedActiveProviders.length}/7 Provider Aktif</span>
            </div>
            <h1 className="text-2xl md:text-3xl font-extrabold tracking-tight">
              {initialSnapshot ? `Snapshot: ${initialSnapshot.title}` : "MC Mod & Plugin Auto-Updater"}
            </h1>
            <p style={{ color: "var(--text-muted)" }} className="text-sm">
              Prioritas utama:{" "}
              <span className="font-semibold">
                {orderedActiveProviders
                  .slice(0, 4)
                  .map((p) => PROVIDER_META[p]?.label || p)
                  .join(" → ")}
                {orderedActiveProviders.length > 4 ? ` (+${orderedActiveProviders.length - 4})` : ""}
              </span>
            </p>
          </div>

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 73 dari 151
FILE-INI          : part_073_dari_151.md
KATA-GLOBAL       : #290,415 s.d. #294,429 dari 650,101 kata
SHA256-ISI        : cab859891e22
ID-KELUAR         : [BATAS-073]  --> cocokkan dengan ID-MASUK di awal part_074_dari_151.md
BERLANJUT-KE      : part_074_dari_151.md (dimulai di kata global #294,430)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... → ")} {orderedActiveProviders.length > 4 ? ` (+${orderedActiveProviders.length - 4})` : ""} </span> </p> </div>"
AWAL-BAGIAN-BARU  : "{/* Pojok Kanan: Tombol Titik Tiga (⋮) Menu, Prioritas Provider & Tema */} <div ref={menuRef} ..."
=============================================================== -->
