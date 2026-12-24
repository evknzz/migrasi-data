<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 68 dari 151
FILE-INI          : part_068_dari_151.md
KATA-GLOBAL       : #270,183 s.d. #274,214 dari 650,101 kata (4,032 kata)
SHA256-ISI        : b54762d75231
ID-MASUK          : [BATAS-067]  <-- cocokkan dengan ID-KELUAR di akhir part_067_dari_151.md
TERSAMBUNG-DARI   : part_067_dari_151.md (berakhir di kata global #270,182)
AKHIR-BAGIAN-LALU : "... rounded-xl text-white text-sm font-bold shadow-xs" > {isBusy ? "..." : "Search"} </button> </div> </div> </form>"
AWAL-BAGIAN-INI   : "{searchResults.length > 0 && !isBusy && ( <div style={{ borderColor: "var(--border-main)" }} className="border-t pt-4 space-y-2.5 ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
            {searchResults.length > 0 && !isBusy && (
              <div style={{ borderColor: "var(--border-main)" }} className="border-t pt-4 space-y-2.5 max-h-80 overflow-y-auto">
                <p style={{ color: "var(--accent-text)" }} className="text-xs font-bold">
                  Hasil kompatibel ({searchMc} • {searchLoader.toUpperCase()}):
                </p>
                {searchResults.map((sr) => (
                  <div
                    key={sr.project_id}
                    style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)" }}
                    className="flex items-center justify-between gap-3 p-3 rounded-2xl border"
                  >
                    <div className="flex items-center gap-3 min-w-0">
                      {sr.icon_url && <img src={sr.icon_url} alt="" className="w-9 h-9 rounded-xl" />}
                      <div className="truncate">
                        <div className="text-sm font-bold truncate">{sr.project_name}</div>
                        <div style={{ color: "var(--text-muted)" }} className="text-xs">
                          Versi {sr.latest_version} • {sr.environment}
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
                    </div>
                  </div>
                ))}
              </div>
            )}
          </div>
        )}

        {/* Animasi Tahap 1: Mengunggah File dari Laptop ke Server (Real-Time Progress) */}
        {loadingPhase === "uploading" && (
          <div
            style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--accent-from)" }}
            className="backdrop-blur-md border-2 rounded-3xl p-8 shadow-xl text-center space-y-5"
          >
            <div className="flex items-center justify-center gap-4">
              <span className="text-3xl">💻</span>
              <span className="text-4xl animate-upload-pulse">🚀</span>
              <span className="text-3xl">☁️</span>
            </div>

            <div className="space-y-1">
              <h3 className="text-lg font-extrabold">Mengunggah Arsip ke Server Homelab...</h3>
              <p style={{ color: "var(--text-muted)" }} className="text-xs md:text-sm font-mono">
                {file?.name}
              </p>
            </div>

            <div className="max-w-md mx-auto space-y-2">
              <div
                style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)" }}
                className="w-full h-4 rounded-full overflow-hidden p-0.5 border"
              >
                <div
                  className="h-full rounded-full animate-accent-shimmer transition-all duration-150"
                  style={{ width: `${Math.max(4, uploadPercent)}%` }}
                />
              </div>
              <div style={{ color: "var(--accent-text)" }} className="flex justify-between text-xs font-bold">
                <span>{uploadedMB} MB / {totalMB} MB</span>
                <span>{uploadPercent}% ({uploadSpeedMBps} MB/s)</span>
              </div>
            </div>
          </div>
        )}

        {/* Animasi Tahap 2: Memindai Isi Mod / Plugin */}
        {loadingPhase === "scanning" && (
          <div
            style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--accent-from)" }}
            className="backdrop-blur-md border-2 rounded-3xl p-8 shadow-xl text-center space-y-5"
          >
            <div className="flex items-center justify-center gap-3">
              <span className="text-3xl animate-bounce" style={{ animationDelay: "0ms" }}>
                {currentTheme.isChristmas ? "🎄" : currentTheme.emoji}
              </span>
              <span className="text-4xl animate-float-cute">
                {currentTheme.isChristmas ? "🎅" : "🧁"}
              </span>
              <span className="text-3xl animate-bounce" style={{ animationDelay: "200ms" }}>
                {currentTheme.isChristmas ? "🎁" : "✨"}
              </span>
            </div>

            <div className="space-y-1">
              <h3 className="text-lg font-extrabold">{SCAN_STEPS[scanStepIdx].title}</h3>
              <p style={{ color: "var(--text-muted)" }} className="text-xs md:text-sm">
                {SCAN_STEPS[scanStepIdx].desc}
              </p>
            </div>

            <div className="max-w-md mx-auto space-y-1.5">
              <div
                style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)" }}
                className="w-full h-3 rounded-full overflow-hidden p-0.5 border"
              >
                <div
                  className="h-full rounded-full animate-accent-shimmer transition-all duration-500"
                  style={{ width: `${Math.min(95, (scanStepIdx + 1) * 23)}%` }}
                />
              </div>
              <div style={{ color: "var(--accent-text)" }} className="flex justify-between text-[11px] font-bold">
                <span>Tahap {scanStepIdx + 1} dari {SCAN_STEPS.length}</span>
                <span>{elapsedSec.toFixed(1)} detik</span>
              </div>
            </div>

            <div className="grid grid-cols-2 md:grid-cols-4 gap-2 max-w-2xl mx-auto pt-1">
              {SCAN_STEPS.map((st, idx) => {
                const active = idx === scanStepIdx;
                const done = idx < scanStepIdx;
                return (
                  <div
                    key={st.title}
                    style={
                      active
                        ? { backgroundColor: "var(--accent-soft)", borderColor: "var(--accent-from)", color: "var(--accent-text)" }
                        : { backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-muted)" }
                    }
                    className={`px-3 py-2 rounded-2xl text-xs font-semibold border transition-all ${
                      active ? "scale-105 shadow-xs" : done ? "opacity-90" : "opacity-55"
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
        {items.length > 0 && !isBusy && (
          <section className="space-y-4">
            <div
              style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
              className="border rounded-3xl p-5 shadow-lg flex flex-col lg:flex-row lg:items-center justify-between gap-4"
            >
              <div className="space-y-2">
                <div className="flex flex-wrap items-center gap-2">
                  <span
                    style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)", borderColor: "var(--border-main)" }}
                    className="text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full border"
                  >
                    🎯 Target: MC {activeMc} • {activePlatform.toUpperCase()}
                  </span>
                  <span style={{ color: "var(--text-muted)" }} className="text-xs font-semibold">
                    {items.length} file terdeteksi
                  </span>
                </div>
                <div style={{ color: "var(--text-muted)" }} className="flex flex-wrap gap-4 text-xs pt-1">
                  <label className="inline-flex items-center gap-1.5 cursor-pointer">
                    <input
                      type="checkbox"
                      checked={excludeServerOnly}
                      onChange={(e) => setExcludeServerOnly(e.target.checked)}
                      className="rounded"
                    />
                    Kecualikan file Server-Only (Untuk Client)
                  </label>
                  <label className="inline-flex items-center gap-1.5 cursor-pointer">
                    <input
                      type="checkbox"
                      checked={includeUnsupported}
                      onChange={(e) => setIncludeUnsupported(e.target.checked)}
                      className="rounded"
                    />
                    Sertakan mod yang belum mendukung target
                  </label>
                </div>
              </div>

              <div className="flex flex-wrap items-center gap-2">
                <button
                  onClick={() => handleBundleDownload("full_zip")}
                  disabled={downloading}
                  style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                  className="px-5 py-2.5 rounded-2xl hover:opacity-95 text-white text-sm font-bold shadow-md transition"
                >
                  {downloading ? "Membungkus..." : `${currentTheme.isChristmas ? "🎁" : "🎀"} 1-Click Full .ZIP`}
                </button>
                <button
                  onClick={() => handleBundleDownload("delta_zip")}
                  disabled={downloading || counts.update_available === 0}
                  style={{ backgroundColor: "var(--accent-soft)", borderColor: "var(--border-main)", color: "var(--accent-text)" }}
                  className="px-4 py-2.5 rounded-2xl border disabled:opacity-40 text-sm font-semibold transition"
                >
                  Delta Update .ZIP ({counts.update_available})
                </button>
                <button
                  onClick={() => handleBundleDownload("mrpack")}
                  disabled={downloading}
                  style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                  className="px-4 py-2.5 rounded-2xl border text-sm font-semibold transition"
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
                    style={
                      statusFilter === t.key
                        ? { background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))", color: "#ffffff" }
                        : { backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)", color: "var(--text-muted)" }
                    }
                    className="px-3.5 py-1.5 text-xs font-semibold rounded-full border transition"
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
                style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                className="px-3.5 py-2 text-sm border rounded-2xl focus:outline-none md:w-64"
              />
            </div>

            {/* Tabel Hasil */}
            <div
              style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
              className="overflow-x-auto rounded-3xl border shadow-lg"
            >
              <table className="w-full text-left border-collapse">
                <thead>
                  <tr
                    style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--accent-text)" }}
                    className="border-b text-xs uppercase"
                  >
                    <th className="py-3.5 px-5">Mod / Plugin & Nama File</th>
                    <th className="py-3.5 px-4">Versi</th>
                    <th className="py-3.5 px-4">Status</th>
                    <th className="py-3.5 px-5 text-right">Aksi Satuan</th>
                  </tr>
                </thead>
                <tbody style={{ borderColor: "var(--border-main)" }} className="divide-y text-sm">
                  {filteredItems.map((it, idx) => (
                    <tr key={`${it.original_filename}-${idx}`} className="hover:opacity-95 transition">
                      <td className="py-3.5 px-5">
                        <div className="flex items-start gap-3">
                          {it.icon_url ? (
                            <img src={it.icon_url} alt="" className="w-10 h-10 rounded-2xl shrink-0 mt-0.5" />
                          ) : (
                            <div
                              style={{ backgroundColor: "var(--accent-soft)", borderColor: "var(--border-main)", color: "var(--accent-text)" }}
                              className="w-10 h-10 rounded-2xl border flex items-center justify-center text-xs font-bold shrink-0 mt-0.5"
                            >
                              JAR
                            </div>
                          )}
                          <div className="space-y-1">
                            <div className="font-bold flex flex-wrap items-center gap-2">
                              <span>{it.project_name}</span>
                              {it.is_dependency && (
                                <span className="px-2.5 py-0.5 text-[11px] font-semibold rounded-full bg-purple-500/15 text-purple-500 border border-purple-500/30">
                                  Dependensi Wajib
                                </span>
                              )}
                              <span
                                style={{ backgroundColor: "var(--bg-subtle)", color: "var(--text-muted)", borderColor: "var(--border-main)" }}
                                className="px-2.5 py-0.5 text-[11px] font-medium rounded-full border"
                              >
                                {it.environment}
                              </span>
                              {it.breaking && (
                                <span className="px-2.5 py-0.5 text-[11px] font-semibold rounded-full bg-rose-500/20 text-rose-500 border border-rose-500/40">
                                  Breaking Change
                                </span>
                              )}
                            </div>
                            <div style={{ color: "var(--text-muted)" }} className="text-xs font-mono">
                              {it.original_filename}
                            </div>
                            {it.conflict && (
                              <div className="text-xs text-rose-500 font-medium">⚠️ {it.conflict}</div>
                            )}
                          </div>
                        </div>
                      </td>
                      <td style={{ color: "var(--text-muted)" }} className="py-3.5 px-4 font-mono text-xs">
                        {it.current_version && <div>Lama: {it.current_version}</div>}
                        {it.latest_version && (
                          <div className="text-emerald-500 font-bold">Baru: {it.latest_version}</div>
                        )}
                      </td>
                      <td className="py-3.5 px-4">{statusBadge(it.status)}</td>
                      <td className="py-3.5 px-5 text-right space-x-2 whitespace-nowrap">
                        {it.changelog && (
                          <button
                            type="button"
                            onClick={() => setChangelogModal(it)}
                            style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)", borderColor: "var(--border-main)" }}
                            className="px-3 py-1.5 text-xs font-semibold rounded-xl border"
                          >
                            Changelog
                          </button>
                        )}
                        {it.status === "update_available" && it.download_url ? (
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
                        )}
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>

            {/* Simpan Snapshot Publik */}
            {!initialSnapshot && (
              <div
                style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
                className="border rounded-3xl p-5 shadow-md flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3"
              >
                <div className="flex flex-col md:flex-row gap-2.5 flex-1">
                  <input
                    type="text"
                    value={packTitle}
                    onChange={(e) => setPackTitle(e.target.value)}
                    placeholder="Nama Paket (misal: TRPL Survival Plugins)"
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="px-3.5 py-2 text-sm border rounded-xl"
                  />
                  <input
                    type="url"
                    value={webhookUrl}
                    onChange={(e) => setWebhookUrl(e.target.value)}
                    placeholder="Opsional: Discord Webhook URL untuk notif update"
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="px-3.5 py-2 text-sm border rounded-xl flex-1"
                  />
                </div>
                <button
                  type="button"
                  onClick={handleSaveSnapshot}
                  style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                  className="px-5 py-2.5 rounded-xl text-white text-sm font-bold shadow-xs"
                >
                  🔗 Buat Link Snapshot Publik
                </button>
              </div>
            )}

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
Verifikasi: Berkas globals.css dan PackWorkspace.tsx berhasil diperbarui tanpa error.

3. Rebuild Container Docker & Uji Unggah File Besar (158.6 MB)
Jalankan pembangunan ulang container di /opt/mc-pack-updater:

Bash
cd /opt/mc-pack-updater && docker compose up -d --build
Verifikasi: Jalankan docker ps --filter "name=mc-updater" dan pastikan kedua container berstatus Up, lalu muat ulang [https://mcupdater.evdev.my.id](https://mcupdater.evdev.my.id) dengan Ctrl+F5:

Ikon titik tiga (⋮) muncul di pojok kanan atas untuk mengakses menu mode, pengaturan rilis stabil, dan pemilih 14 tema.

Pemilihan Versi Mod Loader / Server dilengkapi tombol filter Semua, Release, Beta, Alpha serta transisi anti-geser saat berpindah platform.

Mengunggah plugins.zip (158.60 MB) menampilkan animasi progres unggah (0% → 100% beserta kecepatan MB/s) tanpa galat HTTP 413, lalu otomatis berlanjut ke animasi pemindaian hingga daftar plugin tampil.

aku ingin ini diganti aja sistem loadingnya, menjadi loading simpel. lalut terdapat bug pada menu ini. dan yang terakhir "Tipe Konten" shader dan resource pack tidak berjalan

Ketiga masalah tersebut berasal dari tiga penyebab berikut:

Menu Titik Tiga (⋮) Terpotong: Elemen <header> memakai backdrop-blur-md tanpa z-index yang lebih tinggi dari kartu pencarian di bawahnya, sehingga stacking context kartu di bawah menimpa bagian tengah menu dropdown.

Shader & Resource Pack Tidak Muncul: Saat mencari shader atau resourcepack, frontend mengirim loader="all", lalu backend meneruskannya ke API Modrinth sebagai loaders=["all"]. Karena Modrinth tidak memiliki loader bernama "all", hasil pencarian selalu kosong.

Animasi Loading: Kartu 4 tahap yang terlalu besar diganti menjadi indikator loading ringkas dan simpel.

1. Perbarui Backend (providers.py) untuk Pencarian Shader & Resource Pack
Jalankan perintah berikut di terminal server Ubuntu agar get_compatible_version tidak mengirim filter loaders=["all"] ke Modrinth:

Bash
sudo python3 - <<'PY'
from pathlib import Path

p = Path("/opt/mc-pack-updater/backend/app/services/providers.py")
txt = p.read_text()

old_block = '''async def get_compatible_version(
    client: httpx.AsyncClient,
    project_id: str,
    target_mc: str,
    target_loader: str,
    stable_only: bool,
) -> dict | None:
    params = {
        "game_versions": json.dumps([target_mc]),
        "loaders": json.dumps([target_loader]),
    }'''

new_block = '''async def get_compatible_version(
    client: httpx.AsyncClient,
    project_id: str,
    target_mc: str,
    target_loader: str,
    stable_only: bool,
) -> dict | None:
    params = {
        "game_versions": json.dumps([target_mc]),
    }
    if target_loader and target_loader.lower() not in ("all", "none", "auto"):
        params["loaders"] = json.dumps([target_loader])'''

assert old_block in txt, "Blok get_compatible_version tidak ditemukan"
p.write_text(txt.replace(old_block, new_block, 1))
print("providers.py berhasil diperbarui")
PY
Verifikasi: Terminal menampilkan pesan providers.py berhasil diperbarui tanpa error.

2. Perbarui Frontend (PackWorkspace.tsx) untuk Loading Simpel, Perbaikan Z-Index Menu ⋮, & Filter Shader/Resource Pack
Jalankan perintah berikut di terminal server Ubuntu untuk memperbarui PackWorkspace.tsx:

Bash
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

      let rawResponseText = "";

      if (file.size <= CHUNK_SIZE) {
        const form = new FormData();
        form.append("file", file);
        form.append("target_mc_version", effectiveMc);
        form.append("target_platform", uploadPlatform);
        form.append("loader_version", selectedLoaderVer || "auto");
        form.append("stable_only", String(stableOnly));

        rawResponseText = await sendFormWithProgress("/api/scan/upload", form, 0, file.size);
        setUploadPercent(100);
        setLoadingPhase("scanning");
        setLoadingLabel("Memindai & mengecek pembaruan...");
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
        setLoadingLabel("Memindai & mengecek pembaruan...");

        const completeForm = new FormData();
        completeForm.append("upload_id", uploadId);
        completeForm.append("filename", file.name);
        completeForm.append("total_chunks", String(totalChunks));
        completeForm.append("target_mc_version", effectiveMc);
        completeForm.append("target_platform", uploadPlatform);
        completeForm.append("loader_version", selectedLoaderVer || "auto");
        completeForm.append("stable_only", String(stableOnly));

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
    setLoadingLabel(`Mencari ${searchType} untuk Minecraft ${searchMc}...`);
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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 68 dari 151
FILE-INI          : part_068_dari_151.md
KATA-GLOBAL       : #270,183 s.d. #274,214 dari 650,101 kata
SHA256-ISI        : b54762d75231
ID-KELUAR         : [BATAS-068]  --> cocokkan dengan ID-MASUK di awal part_069_dari_151.md
BERLANJUT-KE      : part_069_dari_151.md (dimulai di kata global #274,215)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... }); const data = await res.json(); if (data.url) setSharedUrl(data.url); } finally { setLoadingPhase("idle"); } };"
AWAL-BAGIAN-BARU  : "const counts = useMemo(() => { return { all: items.length, update_available: items.filter((i) => i.status === ..."
=============================================================== -->
