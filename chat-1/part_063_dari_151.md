<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 63 dari 151
FILE-INI          : part_063_dari_151.md
KATA-GLOBAL       : #249,501 s.d. #253,662 dari 650,101 kata (4,162 kata)
SHA256-ISI        : f2efd4cbfd72
ID-MASUK          : [BATAS-062]  <-- cocokkan dengan ID-KELUAR di akhir part_062_dari_151.md
TERSAMBUNG-DARI   : part_062_dari_151.md (berakhir di kata global #249,500)
AKHIR-BAGIAN-LALU : "... loader), "changelog": changelog_txt[:1500], "breaking": bool(BREAKING_PATTERN.search(changelog_txt)), "conflict": None, "is_dependency": False, "stored_fallback_path": None, }) return results EOF"
AWAL-BAGIAN-INI   : "cat << 'EOF' > /opt/mc-pack-updater/backend/app/main.py import os import re import uuid from contextlib import asynccontextmanager ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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
    fetch_platform_versions,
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


@app.get("/api/platform-versions")
async def get_platform_versions(platform: str = Query(...)):
    versions = await fetch_platform_versions(platform)
    return {"platform": platform, "versions": versions}


@app.post("/api/scan/upload")
async def scan_upload(
    file: UploadFile = File(...),
    target_mc_version: str = Form("auto"),
    target_platform: str = Form("auto"),
    loader_version: str = Form("auto"),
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
        "loader_version": loader_version,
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
Verifikasi: Berkas providers.py dan main.py tersimpan tanpa pesan error di terminal.

2. Perbarui Frontend ke Tema Cuties Pink & White + Form Bertingkat & Animasi Loading
Jalankan perintah berikut untuk memperbarui gaya global (globals.css), halaman snapshot (pack/[slug]/page.tsx), serta komponen utama PackWorkspace.tsx dengan urutan input baru (Kotak Upload Besar → Target Platform → Versi Loader/Server → Versi Minecraft terkunci & terfilter), animasi pemindaian bertahap, serta palet warna sakura/strawberry-milk putih aesthetic:

Bash
cat << 'EOF' > /opt/mc-pack-updater/frontend/src/app/globals.css
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  background: linear-gradient(135deg, #fff0f6 0%, #fff7fa 45%, #ffffff 100%);
  color: #5b2142;
}

@keyframes floatSlow {
  0%, 100% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-8px) rotate(3deg); }
}

@keyframes shimmerSlide {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.animate-float-cute {
  animation: floatSlow 2.4s ease-in-out infinite;
}

.animate-pink-shimmer {
  background: linear-gradient(90deg, #f472b6 0%, #fb7185 35%, #fbcfe8 50%, #f472b6 65%, #fb7185 100%);
  background-size: 200% 100%;
  animation: shimmerSlide 2s linear infinite;
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/src/app/pack/[slug]/page.tsx
import PackWorkspace from "@/components/PackWorkspace";

export default async function SnapshotPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const internalApi = process.env.INTERNAL_API_URL || "http://backend:8000";
  const res = await fetch(`${internalApi}/api/snapshots/${slug}`, { cache: "no-store" });

  if (!res.ok) {
    return (
      <div className="max-w-xl mx-auto py-20 text-center">
        <div className="bg-white/90 border border-pink-200 rounded-3xl p-8 shadow-lg shadow-pink-100/70">
          <div className="text-3xl mb-2">🌸</div>
          <p className="text-[#7d4b65]">
            Snapshot <span className="text-pink-600 font-mono font-semibold">{slug}</span> tidak ditemukan.
          </p>
        </div>
      </div>
    );
  }

  const snapshot = await res.json();
  return <PackWorkspace initialSnapshot={snapshot} />;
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

const SCAN_STEPS = [
  { icon: "📦", title: "Membuka arsip & membaca metadata .jar", desc: "Memeriksa fabric.mod.json, plugin.yml, dan velocity-plugin.json..." },
  { icon: "🔍", title: "Menghitung fingerprint SHA-1 & Murmur2", desc: "Membuat sidik jari unik setiap file agar tidak tertukar versi..." },
  { icon: "🌸", title: "Mencari rilis terbaru di Modrinth & Hangar", desc: "Mencocokkan versi kompatibel secara paralel..." },
  { icon: "✨", title: "Memeriksa dependensi wajib & konflik", desc: "Menyusun daftar unduhan satuan dan paket 1-Click..." },
];

export default function PackWorkspace({ initialSnapshot }: Props) {
  const [mode, setMode] = useState<"upload" | "search">("upload");
  const [mcVersions, setMcVersions] = useState<string[]>(["26.4", "26.2", "1.21.4", "1.21.1", "1.20.4", "1.20.1"]);
  const [modLoaders, setModLoaders] = useState<string[]>(["fabric", "neoforge", "forge", "quilt"]);
  const [serverPlatforms, setServerPlatforms] = useState<string[]>(["paper", "purpur", "velocity", "bungeecord"]);

  // Cascading Upload State:
  // 1. File -> 2. Target Platform -> 3. Versi Loader/Server -> 4. Versi Minecraft (terkunci sampai step 3 dipilih)
  const fileInputRef = useRef<HTMLInputElement | null>(null);
  const [dragActive, setDragActive] = useState<boolean>(false);
  const [file, setFile] = useState<File | null>(null);

  const [uploadPlatform, setUploadPlatform] = useState<string>(initialSnapshot?.target_platform || "auto");
  const [loaderOptions, setLoaderOptions] = useState<LoaderOption[]>([]);
  const [loadingLoaderOpts, setLoadingLoaderOpts] = useState<boolean>(false);
  const [selectedLoaderVer, setSelectedLoaderVer] = useState<string>("auto");
  const [uploadMc, setUploadMc] = useState<string>(initialSnapshot?.target_mc_version || "auto");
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

  // Interactive Loading state
  const [loading, setLoading] = useState<boolean>(false);
  const [scanStepIdx, setScanStepIdx] = useState<number>(0);
  const [elapsedSec, setElapsedSec] = useState<number>(0);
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

  // Timer & stage animation during active loading
  useEffect(() => {
    if (!loading) {
      setScanStepIdx(0);
      setElapsedSec(0);
      return;
    }
    const stepTimer = setInterval(() => {
      setScanStepIdx((prev) => (prev < SCAN_STEPS.length - 1 ? prev + 1 : prev));
    }, 1100);
    const clockTimer = setInterval(() => {
      setElapsedSec((prev) => +(prev + 0.1).toFixed(1));
    }, 100);
    return () => {
      clearInterval(stepTimer);
      clearInterval(clockTimer);
    };
  }, [loading]);

  // Fetch loader/server versions whenever Target Platform changes
  const handlePlatformChange = async (newPlatform: string) => {
    setUploadPlatform(newPlatform);
    setLoaderOptions([]);
    if (newPlatform === "auto") {
      setSelectedLoaderVer("auto");
      setUploadMc("auto");
      return;
    }

    // Lock Minecraft version until user selects a loader/server version
    setSelectedLoaderVer("");
    setUploadMc("");
    setLoadingLoaderOpts(true);
    try {
      const res = await fetch(`/api/platform-versions?platform=${encodeURIComponent(newPlatform)}`);
      const text = await res.text();
      const data = JSON.parse(text);
      setLoaderOptions(data.versions || []);
    } catch {
      setLoaderOptions([
        {
          id: `${newPlatform}-latest`,
          label: `${newPlatform.toUpperCase()} Latest Release`,
          supported_mc_versions: mcVersions,
        },
      ]);
    } finally {
      setLoadingLoaderOpts(false);
    }
  };

  // Unlock & filter Minecraft versions when Loader/Server version is selected
  const handleLoaderVersionChange = (verId: string) => {
    setSelectedLoaderVer(verId);
    if (!verId) {
      setUploadMc("");
      return;
    }
    const chosen = loaderOptions.find((o) => o.id === verId);
    const supported = chosen?.supported_mc_versions || [];
    if (supported.length > 0) {
      setUploadMc(supported[0]);
    } else {
      setUploadMc(mcVersions[0] || "1.21.4");
    }
  };

  const isMcLocked = uploadPlatform !== "auto" && !selectedLoaderVer;

  const availableMcOptions = useMemo(() => {
    if (uploadPlatform === "auto") return mcVersions;
    if (!selectedLoaderVer) return [];
    const chosen = loaderOptions.find((o) => o.id === selectedLoaderVer);
    return chosen?.supported_mc_versions?.length ? chosen.supported_mc_versions : mcVersions;
  }, [uploadPlatform, selectedLoaderVer, loaderOptions, mcVersions]);

  const handleDropFile = (e: React.DragEvent<HTMLDivElement>) => {
    e.preventDefault();
    setDragActive(false);
    const dropped = e.dataTransfer.files?.[0];
    if (dropped) setFile(dropped);
  };

  const handleUploadScan = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!file) return;
    if (isMcLocked) {
      setErrorMsg("Pilih versi mod loader / server terlebih dahulu untuk membuka pilihan versi Minecraft.");
      return;
    }
    setLoading(true);
    setErrorMsg("");
    try {
      const form = new FormData();
      form.append("file", file);
      form.append("target_mc_version", uploadMc || "auto");
      form.append("target_platform", uploadPlatform);
      form.append("loader_version", selectedLoaderVer || "auto");
      form.append("stable_only", String(stableOnly));

      const res = await fetch("/api/scan/upload", { method: "POST", body: form });
      const rawText = await res.text();
      let data: any;
      try {
        data = JSON.parse(rawText);
      } catch {
        throw new Error(
          `Server mengembalikan respons non-JSON (HTTP ${res.status}). Pastikan rute api/* di Cloudflare Tunnel mengarah ke port 8096.`
        );
      }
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
      const rawText = await res.text();
      const data = JSON.parse(rawText);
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

  const handleSaveSnapshot = async () => {
    if (!items.length) return;
    setLoading(true);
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
      setLoading(false);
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
          <span className="px-3 py-1 text-xs font-semibold rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200">
            ✨ Tersedia Update
          </span>
        );
      case "up_to_date":
        return (
          <span className="px-3 py-1 text-xs font-semibold rounded-full bg-sky-50 text-sky-700 border border-sky-200">
            🌷 Sudah Terbaru
          </span>
        );
      case "unsupported_target":
        return (
          <span className="px-3 py-1 text-xs font-semibold rounded-full bg-amber-50 text-amber-700 border border-amber-200">
            🍑 Belum Mendukung Target
          </span>
        );
      default:
        return (
          <span className="px-3 py-1 text-xs font-semibold rounded-full bg-pink-50 text-pink-700 border border-pink-200">
            🎀 Tidak Dikenal
          </span>
        );
    }
  };

  return (
    <div className="relative min-h-screen overflow-hidden">
      {/* Decorative soft sakura blobs */}
      <div className="pointer-events-none fixed -top-24 -left-24 w-96 h-96 rounded-full bg-pink-200/40 blur-3xl" />
      <div className="pointer-events-none fixed top-1/3 -right-24 w-96 h-96 rounded-full bg-rose-200/30 blur-3xl" />

      <div className="relative max-w-6xl mx-auto px-4 py-8 space-y-6">
        {/* Header */}
        <header className="bg-white/85 backdrop-blur-md border border-pink-200/80 rounded-3xl p-6 shadow-lg shadow-pink-100/60 flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div className="space-y-1">
            <div className="inline-flex items-center gap-1.5 px-3 py-0.5 rounded-full bg-pink-100/80 text-pink-600 text-xs font-semibold">
              <span>🌸</span>
              <span>Sakura Edition • Auto-Updater</span>
            </div>
            <h1 className="text-2xl md:text-3xl font-extrabold text-[#5b2142] tracking-tight">
              {initialSnapshot ? `Snapshot: ${initialSnapshot.title}` : "MC Mod & Plugin Auto-Updater"}
            </h1>
            <p className="text-sm text-[#7d4b65]">
              Pindai arsip <span className="font-mono text-pink-600">.zip/.rar</span> atau cari katalog langsung, cek versi kompatibel, dan unduh satuan maupun 1-Click Bundle.
            </p>
          </div>

          {!initialSnapshot && (
            <div className="inline-flex rounded-2xl bg-pink-50 p-1.5 border border-pink-200 shrink-0">
              <button
                type="button"
                onClick={() => setMode("upload")}
                className={`px-4 py-2 text-sm font-semibold rounded-xl transition ${
                  mode === "upload"
                    ? "bg-gradient-to-r from-pink-400 to-rose-400 text-white shadow-sm shadow-pink-200"
                    : "text-[#7d4b65] hover:text-pink-600"
                }`}
              >
                📦 Upload Arsip
              </button>
              <button
                type="button"
                onClick={() => setMode("search")}
                className={`px-4 py-2 text-sm font-semibold rounded-xl transition ${
                  mode === "search"
                    ? "bg-gradient-to-r from-pink-400 to-rose-400 text-white shadow-sm shadow-pink-200"
                    : "text-[#7d4b65] hover:text-pink-600"
                }`}
              >
                🔎 Search Katalog
              </button>
            </div>
          )}
        </header>

        {errorMsg && (
          <div className="p-4 rounded-2xl bg-rose-50 border border-rose-300 text-rose-700 text-sm flex items-start gap-2.5 shadow-sm">
            <span className="text-base">⚠️</span>
            <span>{errorMsg}</span>
          </div>
        )}

        {/* Mode Upload dengan urutan: 1. Kotak Upload Besar -> 2. Target Platform -> 3. Versi Loader/Server -> 4. Versi Minecraft (Terkunci) */}
        {!initialSnapshot && mode === "upload" && (
          <form
            onSubmit={handleUploadScan}
            className="bg-white/90 backdrop-blur-md border border-pink-200 rounded-3xl p-6 shadow-lg shadow-pink-100/60 space-y-5"
          >
            {/* STEP 1: 1 Kotak Persegi Panjang Besar untuk Upload File */}
            <div>
              <label className="block text-xs font-bold uppercase tracking-wider text-pink-500 mb-2">
                1. Unggah File Arsip Mod / Plugin (.ZIP, .RAR, atau .JAR)
              </label>
              <div
                onClick={() => fileInputRef.current?.click()}
                onDragOver={(e) => {
                  e.preventDefault();
                  setDragActive(true);
                }}
                onDragLeave={() => setDragActive(false)}
                onDrop={handleDropFile}
                className={`w-full min-h-[155px] rounded-2xl border-2 border-dashed transition-all cursor-pointer flex flex-col items-center justify-center p-6 text-center ${
                  dragActive
                    ? "border-pink-500 bg-pink-100/70 scale-[1.01]"
                    : file
                    ? "border-pink-400 bg-gradient-to-br from-pink-50/90 to-rose-50/60"
                    : "border-pink-300 bg-pink-50/40 hover:bg-pink-50/80 hover:border-pink-400"
                }`}
              >
                <input
                  ref={fileInputRef}
                  type="file"
                  accept=".zip,.rar,.jar"
                  onChange={(e) => setFile(e.target.files?.[0] || null)}
                  className="hidden"
                />
                {file ? (
                  <div className="space-y-1.5">
                    <div className="w-12 h-12 mx-auto rounded-2xl bg-white border border-pink-200 shadow-sm flex items-center justify-center text-2xl">
                      🎀
                    </div>
                    <div className="text-base font-bold text-[#5b2142]">{file.name}</div>
                    <div className="inline-flex items-center gap-2 text-xs text-pink-600 bg-white px-3 py-1 rounded-full border border-pink-200">
                      <span>{(file.size / (1024 * 1024)).toFixed(2)} MB</span>
                      <span>•</span>
                      <span className="underline font-semibold">Klik untuk ganti file</span>
                    </div>
                  </div>
                ) : (
                  <div className="space-y-2">
                    <div className="w-12 h-12 mx-auto rounded-2xl bg-white border border-pink-200 shadow-sm flex items-center justify-center text-2xl">
                      ☁️
                    </div>
                    <div className="text-sm md:text-base font-bold text-[#5b2142]">
                      Klik atau seret & lepas file <span className="text-pink-500">.zip / .rar</span> ke kotak ini
                    </div>
                    <p className="text-xs text-[#7d4b65]">
                      Mendukung folder <span className="font-mono">mods/</span> client maupun folder <span className="font-mono">plugins/</span> server (Paper, Velocity, Fabric, NeoForge, dll.)
                    </p>
                  </div>
                )}
              </div>
            </div>

            {/* STEP 2, 3, 4: Target Platform -> Versi Loader/Server -> Versi Minecraft (Terkunci) */}
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
              {/* STEP 2: Target Platform / File Server */}
              <div>
                <label className="block text-xs font-bold text-[#5b2142] mb-1.5">
                  2. Target Platform / File Server
                </label>
                <select
                  value={uploadPlatform}
                  onChange={(e) => handlePlatformChange(e.target.value)}
                  className="w-full px-3.5 py-2.5 text-sm bg-white border border-pink-300 focus:border-pink-500 focus:outline-none rounded-xl text-[#5b2142] font-medium shadow-sm"
                >
                  <option value="auto">✨ Otomatis (Deteksi Metadata .jar)</option>
                  <optgroup label="Server Plugins & Proxy">
                    {serverPlatforms.map((p) => (
                      <option key={p} value={p}>{p.toUpperCase()}</option>
                    ))}
                  </optgroup>
                  <optgroup label="Mod Loader (Client / Server)">
                    {modLoaders.map((l) => (
                      <option key={l} value={l}>{l.toUpperCase()}</option>
                    ))}
                  </optgroup>
                </select>
              </div>

              {/* STEP 3: Versi Mod Loader / Server */}
              <div>
                <label className="block text-xs font-bold text-[#5b2142] mb-1.5">
                  3. Versi Mod Loader / Server
                </label>
                {uploadPlatform === "auto" ? (
                  <select
                    value="auto"
                    disabled
                    className="w-full px-3.5 py-2.5 text-sm bg-pink-50/70 border border-pink-200 rounded-xl text-[#7d4b65]"
                  >
                    <option value="auto">Otomatis (Ikuti Platform Arsip)</option>
                  </select>
                ) : (
                  <select
                    value={selectedLoaderVer}
                    onChange={(e) => handleLoaderVersionChange(e.target.value)}
                    disabled={loadingLoaderOpts}
                    className="w-full px-3.5 py-2.5 text-sm bg-white border border-pink-300 focus:border-pink-500 focus:outline-none rounded-xl text-[#5b2142] font-medium shadow-sm"
                  >
                    <option value="">
                      {loadingLoaderOpts
                        ? "Memuat daftar versi..."
                        : `-- Pilih Versi / Build ${uploadPlatform.toUpperCase()} --`}
                    </option>
                    {loaderOptions.map((opt) => (
                      <option key={opt.id} value={opt.id}>
                        {opt.label}
                      </option>
                    ))}
                  </select>
                )}
              </div>

              {/* STEP 4: Versi Minecraft (Terkunci & terbuka saat Versi Loader/Server sudah dipilih) */}
              <div>
                <label className="flex items-center justify-between text-xs font-bold text-[#5b2142] mb-1.5">
                  <span>4. Versi Minecraft</span>
                  {isMcLocked ? (
                    <span className="text-[11px] font-semibold text-pink-500">🔒 Terkunci</span>
                  ) : (
                    <span className="text-[11px] font-semibold text-emerald-600">🔓 Terbuka</span>
                  )}
                </label>
                <select
                  value={uploadMc}
                  onChange={(e) => setUploadMc(e.target.value)}
                  disabled={isMcLocked}
                  className={`w-full px-3.5 py-2.5 text-sm rounded-xl font-medium transition ${
                    isMcLocked
                      ? "bg-pink-50/80 border border-pink-200 text-pink-400 cursor-not-allowed"
                      : "bg-white border border-pink-300 focus:border-pink-500 focus:outline-none text-[#5b2142] shadow-sm"
                  }`}
                >
                  {isMcLocked ? (
                    <option value="">🔒 Pilih versi loader/server dulu</option>
                  ) : uploadPlatform === "auto" ? (
                    <>
                      <option value="auto">Otomatis (Deteksi Mayoritas Arsip)</option>
                      {mcVersions.map((v) => (
                        <option key={v} value={v}>{v}</option>
                      ))}
                    </>
                  ) : (
                    availableMcOptions.map((v) => (
                      <option key={v} value={v}>
                        Minecraft {v}
                      </option>
                    ))
                  )}
                </select>
              </div>
            </div>

            <div className="flex flex-wrap items-center justify-between gap-3 pt-2 border-t border-pink-100">
              <label className="inline-flex items-center gap-2 text-sm text-[#7d4b65] cursor-pointer">
                <input
                  type="checkbox"
                  checked={stableOnly}
                  onChange={(e) => setStableOnly(e.target.checked)}
                  className="rounded border-pink-300 text-pink-500 focus:ring-pink-400"
                />
                Hanya Rilis Stabil (Saring versi Alpha/Beta)
              </label>

              <button
                type="submit"
                disabled={loading || !file || isMcLocked}
                className="px-6 py-2.5 rounded-2xl bg-gradient-to-r from-pink-400 via-rose-400 to-pink-500 hover:from-pink-500 hover:to-rose-500 disabled:opacity-45 text-white text-sm font-bold shadow-md shadow-pink-200 transition transform active:scale-95"
              >
                {loading ? "Sedang Memindai..." : "🌸 Scan & Cek Pembaruan"}
              </button>
            </div>
          </form>
        )}

        {/* Mode Search Mandiri */}
        {!initialSnapshot && mode === "search" && (
          <div className="bg-white/90 backdrop-blur-md border border-pink-200 rounded-3xl p-6 shadow-lg shadow-pink-100/60 space-y-4">
            <form onSubmit={handleCatalogSearch} className="grid grid-cols-1 md:grid-cols-5 gap-3">
              <div>
                <label className="block text-xs font-bold text-[#5b2142] mb-1">Tipe Konten</label>
                <select
                  value={searchType}
                  onChange={(e) => {
                    const t = e.target.value;
                    setSearchType(t);
                    if (t === "plugin") setSearchLoader("paper");
                    if (t === "mod") setSearchLoader("fabric");
                  }}
                  className="w-full px-3 py-2.5 text-sm bg-white border border-pink-300 rounded-xl text-[#5b2142]"
                >
                  <option value="mod">Mod</option>
                  <option value="plugin">Plugin Server</option>
                  <option value="shader">Shader</option>
                  <option value="resourcepack">Resource Pack</option>
                </select>
              </div>
              <div>
                <label className="block text-xs font-bold text-[#5b2142] mb-1">Versi Minecraft</label>
                <select
                  value={searchMc}
                  onChange={(e) => setSearchMc(e.target.value)}
                  className="w-full px-3 py-2.5 text-sm bg-white border border-pink-300 rounded-xl text-[#5b2142]"
                >
                  {mcVersions.map((v) => (
                    <option key={v} value={v}>{v}</option>
                  ))}
                </select>
              </div>
              <div>
                <label className="block text-xs font-bold text-[#5b2142] mb-1">Loader / Platform</label>
                <select
                  value={searchLoader}
                  onChange={(e) => setSearchLoader(e.target.value)}
                  disabled={searchType === "shader" || searchType === "resourcepack"}
                  className="w-full px-3 py-2.5 text-sm bg-white border border-pink-300 rounded-xl text-[#5b2142] disabled:bg-pink-50"
                >
                  {(searchType === "plugin" ? serverPlatforms : modLoaders).map((l) => (
                    <option key={l} value={l}>{l.toUpperCase()}</option>
                  ))}
                </select>
              </div>
              <div className="md:col-span-2">
                <label className="block text-xs font-bold text-[#5b2142] mb-1">Kata Kunci Nama Mod / Plugin</label>
                <div className="flex gap-2">
                  <input
                    type="text"
                    value={searchQuery}
                    onChange={(e) => setSearchQuery(e.target.value)}
                    placeholder="Contoh: Sodium, EssentialsX, Iris..."
                    className="w-full px-3.5 py-2.5 text-sm bg-white border border-pink-300 rounded-xl text-[#5b2142]"
                  />
                  <button
                    type="submit"
                    disabled={loading}
                    className="px-5 py-2.5 rounded-xl bg-gradient-to-r from-pink-400 to-rose-400 hover:from-pink-500 hover:to-rose-500 text-white text-sm font-bold shadow-sm shadow-pink-200"
                  >
                    {loading ? "..." : "Search"}
                  </button>
                </div>
              </div>
            </form>

            {searchResults.length > 0 && !loading && (
              <div className="border-t border-pink-100 pt-4 space-y-2.5 max-h-80 overflow-y-auto">
                <p className="text-xs font-semibold text-pink-600">
                  Hasil kompatibel ({searchMc} • {searchLoader.toUpperCase()}):
                </p>
                {searchResults.map((sr) => (
                  <div
                    key={sr.project_id}
                    className="flex items-center justify-between gap-3 p-3 rounded-2xl bg-pink-50/40 border border-pink-200/80 hover:bg-pink-50 transition"
                  >
                    <div className="flex items-center gap-3 min-w-0">
                      {sr.icon_url && <img src={sr.icon_url} alt="" className="w-9 h-9 rounded-xl border border-pink-100" />}
                      <div className="truncate">
                        <div className="text-sm font-bold text-[#5b2142] truncate">{sr.project_name}</div>
                        <div className="text-xs text-[#7d4b65]">Versi {sr.latest_version} • {sr.environment}</div>
                      </div>
                    </div>
                    <div className="flex items-center gap-2 shrink-0">
                      {sr.download_url && (
                        <a
                          href={sr.download_url}
                          target="_blank"
                          rel="noreferrer"
                          className="px-3.5 py-1.5 text-xs font-semibold rounded-xl bg-white border border-pink-300 hover:bg-pink-50 text-pink-600"
                        >
                          Download
                        </a>
                      )}
                      <button
                        type="button"
                        onClick={() => addSearchItemToPack(sr)}
                        className="px-3.5 py-1.5 text-xs font-bold rounded-xl bg-gradient-to-r from-pink-400 to-rose-400 hover:from-pink-500 hover:to-rose-500 text-white shadow-sm"
                      >
                        + Tambah ke Paket
                      </button>
                    </div>
                  </div>
                ))}
              </div>
            )}
          </div>
        )}

        {/* Animasi Loading Interaktif */}
        {loading && (
          <div className="bg-white/95 backdrop-blur-md border-2 border-pink-200 rounded-3xl p-8 shadow-xl shadow-pink-100/80 text-center space-y-5">
            <div className="flex items-center justify-center gap-3">
              <span className="text-3xl animate-bounce" style={{ animationDelay: "0ms" }}>🌸</span>
              <span className="text-4xl animate-float-cute">🧁</span>
              <span className="text-3xl animate-bounce" style={{ animationDelay: "200ms" }}>✨</span>
            </div>

            <div className="space-y-1">
              <h3 className="text-lg font-extrabold text-[#5b2142]">
                {SCAN_STEPS[scanStepIdx].title}
              </h3>
              <p className="text-xs md:text-sm text-[#7d4b65]">
                {SCAN_STEPS[scanStepIdx].desc}
              </p>
            </div>

            {/* Animated Progress Bar */}
            <div className="max-w-md mx-auto space-y-1.5">
              <div className="w-full h-3 rounded-full bg-pink-100 overflow-hidden p-0.5 border border-pink-200">
                <div
                  className="h-full rounded-full animate-pink-shimmer transition-all duration-500"
                  style={{ width: `${Math.min(95, (scanStepIdx + 1) * 23)}%` }}
                />
              </div>
              <div className="flex justify-between text-[11px] font-semibold text-pink-500">
                <span>Tahap {scanStepIdx + 1} dari {SCAN_STEPS.length}</span>
                <span>{elapsedSec.toFixed(1)} detik</span>
              </div>
            </div>

            {/* Interactive Step Pills */}
            <div className="grid grid-cols-2 md:grid-cols-4 gap-2 max-w-2xl mx-auto pt-1">
              {SCAN_STEPS.map((st, idx) => {
                const active = idx === scanStepIdx;
                const done = idx < scanStepIdx;
                return (
                  <div
                    key={st.title}
                    className={`px-3 py-2 rounded-2xl text-xs font-semibold border transition-all ${
                      active
                        ? "bg-pink-100/90 border-pink-400 text-pink-700 scale-105 shadow-sm"
                        : done
                        ? "bg-emerald-50 border-emerald-200 text-emerald-700"
                        : "bg-pink-50/40 border-pink-100 text-pink-300"
                    }`}
                  >
                    <div>{done ? "✅" : st.icon}</div>
                    <div className="truncate mt-0.5">{st.title.split(" ")[0]} {st.title.split(" ")[1]}</div>
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {/* Hasil Scan & Tombol 1-Click Download */}
        {items.length > 0 && !loading && (
          <section className="space-y-4">
            <div className="bg-white/95 border border-pink-200 rounded-3xl p-5 shadow-lg shadow-pink-100/60 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
              <div className="space-y-2">
                <div className="flex flex-wrap items-center gap-2">
                  <span className="text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full bg-pink-100 text-pink-700 border border-pink-200">
                    🎯 Target: MC {activeMc} • {activePlatform.toUpperCase()}
                  </span>
                  <span className="text-xs font-semibold text-[#7d4b65]">{items.length} file terdeteksi</span>
                </div>
                <div className="flex flex-wrap gap-4 text-xs text-[#7d4b65] pt-1">
                  <label className="inline-flex items-center gap-1.5 cursor-pointer">
                    <input
                      type="checkbox"
                      checked={excludeServerOnly}
                      onChange={(e) => setExcludeServerOnly(e.target.checked)}
                      className="rounded border-pink-300 text-pink-500"
                    />
                    Kecualikan file Server-Only (Untuk Client)
                  </label>
                  <label className="inline-flex items-center gap-1.5 cursor-pointer">
                    <input
                      type="checkbox"
                      checked={includeUnsupported}
                      onChange={(e) => setIncludeUnsupported(e.target.checked)}
                      className="rounded border-pink-300 text-pink-500"
                    />
                    Sertakan mod yang belum mendukung target
                  </label>
                </div>
              </div>

              <div className="flex flex-wrap items-center gap-2">
                <button
                  onClick={() => handleBundleDownload("full_zip")}
                  disabled={downloading}
                  className="px-5 py-2.5 rounded-2xl bg-gradient-to-r from-pink-500 to-rose-500 hover:from-pink-600 hover:to-rose-600 text-white text-sm font-bold shadow-md shadow-pink-200 transition"
                >
                  {downloading ? "Membungkus..." : "🎀 1-Click Full .ZIP"}
                </button>
                <button
                  onClick={() => handleBundleDownload("delta_zip")}
                  disabled={downloading || counts.update_available === 0}
                  className="px-4 py-2.5 rounded-2xl bg-pink-50 hover:bg-pink-100 border border-pink-300 disabled:opacity-40 text-pink-700 text-sm font-semibold transition"
                >
                  Delta Update .ZIP ({counts.update_available})
                </button>
                <button
                  onClick={() => handleBundleDownload("mrpack")}
                  disabled={downloading}
                  className="px-4 py-2.5 rounded-2xl bg-white hover:bg-pink-50 border border-pink-300 text-[#5b2142] text-sm font-semibold transition"
                >
                  Ekspor .MRPACK
                </button>
              </div>
            </div>

            {/* Filter Tabs & Search */}
            <div className="flex flex-col md:flex-row md:items-center justify-between gap-3">
              <div className="flex flex-wrap gap-1.5">
                {[
                  { key: "all", label: `Semua (${counts.all})` },
                  { key: "update_available", label: `Ada Update (${counts.update_available})` },
                  { key: "up_to_date", label: `Sudah Terbaru (${counts.up_to_date})` },
                  { key: "unsupported_target", label: `Belum Mendukung (${counts.unsupported_target})` },
                  { key: "unknown", label: `Tidak Dikenal (${counts.unknown})` },
                ].map((t) => (
                  <button
                    key={t.key}
                    onClick={() => setStatusFilter(t.key)}
                    className={`px-3.5 py-1.5 text-xs font-semibold rounded-full border transition ${
                      statusFilter === t.key
                        ? "bg-pink-500 border-pink-500 text-white shadow-sm shadow-pink-200"
                        : "bg-white border-pink-200 text-[#7d4b65] hover:border-pink-400"
                    }`}
                  >
                    {t.label}
                  </button>
                ))}
              </div>
              <input
                type="text"
                value={keywordFilter}
                onChange={(e) => setKeywordFilter(e.target.value)}
                placeholder="Cari nama file atau proyek..."
                className="px-3.5 py-2 text-sm bg-white border border-pink-200 focus:border-pink-400 focus:outline-none rounded-2xl text-[#5b2142] md:w-64"
              />
            </div>

            {/* Tabel Hasil */}
            <div className="overflow-x-auto rounded-3xl border border-pink-200 bg-white/95 shadow-lg shadow-pink-100/60">
              <table className="w-full text-left border-collapse">
                <thead>
                  <tr className="border-b border-pink-100 text-xs uppercase text-pink-600 bg-pink-50/70">
                    <th className="py-3.5 px-5">Mod / Plugin & Nama File</th>
                    <th className="py-3.5 px-4">Versi</th>
                    <th className="py-3.5 px-4">Status</th>
                    <th className="py-3.5 px-5 text-right">Aksi Satuan</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-pink-100 text-sm">
                  {filteredItems.map((it, idx) => (
                    <tr key={`${it.original_filename}-${idx}`} className="hover:bg-pink-50/40 transition">
                      <td className="py-3.5 px-5">
                        <div className="flex items-start gap-3">
                          {it.icon_url ? (
                            <img src={it.icon_url} alt="" className="w-10 h-10 rounded-2xl border border-pink-100 shrink-0 mt-0.5" />
                          ) : (
                            <div className="w-10 h-10 rounded-2xl bg-pink-100/80 border border-pink-200 flex items-center justify-center text-xs font-bold text-pink-600 shrink-0 mt-0.5">
                              JAR
                            </div>
                          )}
                          <div className="space-y-1">
                            <div className="font-bold text-[#5b2142] flex flex-wrap items-center gap-2">
                              <span>{it.project_name}</span>
                              {it.is_dependency && (
                                <span className="px-2.5 py-0.5 text-[11px] font-semibold rounded-full bg-purple-50 text-purple-700 border border-purple-200">
                                  Dependensi Wajib
                                </span>
                              )}
                              <span className="px-2.5 py-0.5 text-[11px] font-medium rounded-full bg-pink-50 text-pink-600 border border-pink-200">
                                {it.environment}
                              </span>
                              {it.breaking && (
                                <span className="px-2.5 py-0.5 text-[11px] font-semibold rounded-full bg-rose-100 text-rose-700 border border-rose-300">
                                  Breaking Change
                                </span>
                              )}
                            </div>
                            <div className="text-xs text-[#7d4b65] font-mono">{it.original_filename}</div>
                            {it.conflict && (
                              <div className="text-xs text-rose-600 font-medium">⚠️ {it.conflict}</div>
                            )}
                          </div>
                        </div>
                      </td>
                      <td className="py-3.5 px-4 font-mono text-xs text-[#7d4b65]">
                        {it.current_version && <div>Lama: {it.current_version}</div>}
                        {it.latest_version && (
                          <div className="text-emerald-600 font-bold">Baru: {it.latest_version}</div>
                        )}
                      </td>
                      <td className="py-3.5 px-4">{statusBadge(it.status)}</td>
                      <td className="py-3.5 px-5 text-right space-x-2 whitespace-nowrap">
                        {it.changelog && (
                          <button
                            type="button"
                            onClick={() => setChangelogModal(it)}
                            className="px-3 py-1.5 text-xs font-semibold rounded-xl bg-pink-50 hover:bg-pink-100 text-pink-600 border border-pink-200"
                          >
                            Changelog
                          </button>
                        )}
                        {it.status === "update_available" && it.download_url ? (
                          <a
                            href={it.download_url}
                            target="_blank"
                            rel="noreferrer"
                            className="inline-block px-4 py-1.5 text-xs font-bold rounded-xl bg-gradient-to-r from-pink-400 to-rose-400 hover:from-pink-500 hover:to-rose-500 text-white shadow-sm shadow-pink-200"
                          >
                            Download
                          </a>
                        ) : (
                          <span className="text-xs text-pink-300">—</span>
                        )}
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 63 dari 151
FILE-INI          : part_063_dari_151.md
KATA-GLOBAL       : #249,501 s.d. #253,662 dari 650,101 kata
SHA256-ISI        : f2efd4cbfd72
ID-KELUAR         : [BATAS-063]  --> cocokkan dengan ID-MASUK di awal part_064_dari_151.md
BERLANJUT-KE      : part_064_dari_151.md (dimulai di kata global #253,663)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... Download </a> ) : ( <span className="text-xs text-pink-300">—</span> )} </td> </tr> ))} </tbody> </table> </div>"
AWAL-BAGIAN-BARU  : "{/* Simpan Snapshot Publik */} {!initialSnapshot && ( <div className="bg-white/90 border border-pink-200 rounded-3xl p-5 shadow-md ..."
=============================================================== -->
