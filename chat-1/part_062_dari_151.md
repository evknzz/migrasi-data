<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 62 dari 151
FILE-INI          : part_062_dari_151.md
KATA-GLOBAL       : #245,441 s.d. #249,500 dari 650,101 kata (4,060 kata)
SHA256-ISI        : 82af4a132d65
ID-MASUK          : [BATAS-061]  <-- cocokkan dengan ID-KELUAR di akhir part_061_dari_151.md
TERSAMBUNG-DARI   : part_061_dari_151.md (berakhir di kata global #245,440)
AKHIR-BAGIAN-LALU : "... a.click(); a.remove(); window.URL.revokeObjectURL(url); } catch (err: any) { setErrorMsg(err.message); } finally { setDownloading(false); } };"
AWAL-BAGIAN-INI   : "const handleSaveSnapshot = async () => { if (!items.length) return; setLoading(true); try { const res ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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
        return <span className="px-2.5 py-0.5 text-xs font-semibold rounded-full bg-emerald-500/20 text-emerald-300 border border-emerald-500/40">Tersedia Update</span>;
      case "up_to_date":
        return <span className="px-2.5 py-0.5 text-xs font-semibold rounded-full bg-sky-500/20 text-sky-300 border border-sky-500/40">Sudah Terbaru</span>;
      case "unsupported_target":
        return <span className="px-2.5 py-0.5 text-xs font-semibold rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/40">Belum Mendukung Target</span>;
      default:
        return <span className="px-2.5 py-0.5 text-xs font-semibold rounded-full bg-rose-500/20 text-rose-300 border border-rose-500/40">Tidak Dikenal</span>;
    }
  };

  return (
    <div className="max-w-6xl mx-auto px-4 py-8 space-y-6">
      <header className="flex flex-col md:flex-row md:items-center md:justify-between gap-4 border-b border-slate-800 pb-5">
        <div>
          <h1 className="text-2xl font-bold text-white tracking-tight">
            {initialSnapshot ? `Snapshot: ${initialSnapshot.title}` : "MC Mod & Plugin Auto-Updater"}
          </h1>
          <p className="text-sm text-slate-400 mt-1">
            Pindai arsip .zip/.rar atau cari katalog langsung, cek rilis terbaru sesuai versi Minecraft, dan unduh satuan maupun 1-Click Bundle.
          </p>
        </div>
        {!initialSnapshot && (
          <div className="inline-flex rounded-lg bg-slate-900 p-1 border border-slate-800">
            <button
              onClick={() => setMode("upload")}
              className={`px-4 py-2 text-sm font-medium rounded-md transition ${
                mode === "upload" ? "bg-indigo-600 text-white" : "text-slate-400 hover:text-white"
              }`}
            >
              Upload Arsip (.zip / .rar)
            </button>
            <button
              onClick={() => setMode("search")}
              className={`px-4 py-2 text-sm font-medium rounded-md transition ${
                mode === "search" ? "bg-indigo-600 text-white" : "text-slate-400 hover:text-white"
              }`}
            >
              Search Katalog Mandiri
            </button>
          </div>
        )}
      </header>

      {errorMsg && (
        <div className="p-3 rounded-lg bg-rose-950/70 border border-rose-700 text-rose-200 text-sm">
          {errorMsg}
        </div>
      )}

      {!initialSnapshot && mode === "upload" && (
        <form onSubmit={handleUploadScan} className="bg-slate-900/70 border border-slate-800 rounded-xl p-5 space-y-4">
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div>
              <label className="block text-xs font-medium text-slate-400 mb-1">File Arsip (.zip / .rar / .jar)</label>
              <input
                type="file"
                accept=".zip,.rar,.jar"
                onChange={(e) => setFile(e.target.files?.[0] || null)}
                className="w-full text-sm text-slate-300 file:mr-3 file:py-2 file:px-3 file:rounded-lg file:border-0 file:bg-indigo-600 file:text-white hover:file:bg-indigo-500 bg-slate-950 border border-slate-800 rounded-lg"
                required
              />
            </div>
            <div>
              <label className="block text-xs font-medium text-slate-400 mb-1">Target Versi Minecraft</label>
              <select
                value={uploadMc}
                onChange={(e) => setUploadMc(e.target.value)}
                className="w-full px-3 py-2 text-sm bg-slate-950 border border-slate-800 rounded-lg text-slate-200"
              >
                <option value="auto">Otomatis (Deteksi Mayoritas Arsip)</option>
                {mcVersions.map((v) => (
                  <option key={v} value={v}>{v}</option>
                ))}
              </select>
            </div>
            <div>
              <label className="block text-xs font-medium text-slate-400 mb-1">Target Platform / File Server</label>
              <select
                value={uploadPlatform}
                onChange={(e) => setUploadPlatform(e.target.value)}
                className="w-full px-3 py-2 text-sm bg-slate-950 border border-slate-800 rounded-lg text-slate-200"
              >
                <option value="auto">Otomatis (Deteksi Metadata .jar)</option>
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
          </div>

          <div className="flex flex-wrap items-center justify-between gap-3 pt-1">
            <label className="inline-flex items-center gap-2 text-sm text-slate-300 cursor-pointer">
              <input
                type="checkbox"
                checked={stableOnly}
                onChange={(e) => setStableOnly(e.target.checked)}
                className="rounded border-slate-700 bg-slate-950 text-indigo-600"
              />
              Hanya Rilis Stabil (Saring versi Alpha/Beta)
            </label>
            <button
              type="submit"
              disabled={loading || !file}
              className="px-5 py-2.5 bg-indigo-600 hover:bg-indigo-500 disabled:opacity-50 text-white text-sm font-semibold rounded-lg transition"
            >
              {loading ? "Memindai Arsip..." : "Scan & Cek Pembaruan"}
            </button>
          </div>
        </form>
      )}

      {!initialSnapshot && mode === "search" && (
        <div className="bg-slate-900/70 border border-slate-800 rounded-xl p-5 space-y-4">
          <form onSubmit={handleCatalogSearch} className="grid grid-cols-1 md:grid-cols-5 gap-3">
            <div>
              <label className="block text-xs font-medium text-slate-400 mb-1">Tipe Konten</label>
              <select
                value={searchType}
                onChange={(e) => {
                  const t = e.target.value;
                  setSearchType(t);
                  if (t === "plugin") setSearchLoader("paper");
                  if (t === "mod") setSearchLoader("fabric");
                }}
                className="w-full px-3 py-2 text-sm bg-slate-950 border border-slate-800 rounded-lg text-slate-200"
              >
                <option value="mod">Mod</option>
                <option value="plugin">Plugin Server</option>
                <option value="shader">Shader</option>
                <option value="resourcepack">Resource Pack</option>
              </select>
            </div>
            <div>
              <label className="block text-xs font-medium text-slate-400 mb-1">Versi Minecraft</label>
              <select
                value={searchMc}
                onChange={(e) => setSearchMc(e.target.value)}
                className="w-full px-3 py-2 text-sm bg-slate-950 border border-slate-800 rounded-lg text-slate-200"
              >
                {mcVersions.map((v) => (
                  <option key={v} value={v}>{v}</option>
                ))}
              </select>
            </div>
            <div>
              <label className="block text-xs font-medium text-slate-400 mb-1">Loader / Platform</label>
              <select
                value={searchLoader}
                onChange={(e) => setSearchLoader(e.target.value)}
                disabled={searchType === "shader" || searchType === "resourcepack"}
                className="w-full px-3 py-2 text-sm bg-slate-950 border border-slate-800 rounded-lg text-slate-200 disabled:opacity-50"
              >
                {(searchType === "plugin" ? serverPlatforms : modLoaders).map((l) => (
                  <option key={l} value={l}>{l.toUpperCase()}</option>
                ))}
              </select>
            </div>
            <div className="md:col-span-2">
              <label className="block text-xs font-medium text-slate-400 mb-1">Kata Kunci Nama Mod / Plugin</label>
              <div className="flex gap-2">
                <input
                  type="text"
                  value={searchQuery}
                  onChange={(e) => setSearchQuery(e.target.value)}
                  placeholder="Contoh: Sodium, EssentialsX, Iris..."
                  className="w-full px-3 py-2 text-sm bg-slate-950 border border-slate-800 rounded-lg text-slate-200"
                />
                <button
                  type="submit"
                  disabled={loading}
                  className="px-4 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold rounded-lg"
                >
                  {loading ? "..." : "Search"}
                </button>
              </div>
            </div>
          </form>

          {searchResults.length > 0 && (
            <div className="border-t border-slate-800 pt-4 space-y-2 max-h-80 overflow-y-auto">
              <p className="text-xs text-slate-400">Hasil kompatibel ({searchMc} • {searchLoader.toUpperCase()}):</p>
              {searchResults.map((sr) => (
                <div key={sr.project_id} className="flex items-center justify-between gap-3 p-3 rounded-lg bg-slate-950 border border-slate-800">
                  <div className="flex items-center gap-3 min-w-0">
                    {sr.icon_url && <img src={sr.icon_url} alt="" className="w-8 h-8 rounded" />}
                    <div className="truncate">
                      <div className="text-sm font-semibold text-white truncate">{sr.project_name}</div>
                      <div className="text-xs text-slate-400">Versi {sr.latest_version} • {sr.environment}</div>
                    </div>
                  </div>
                  <div className="flex items-center gap-2 shrink-0">
                    {sr.download_url && (
                      <a
                        href={sr.download_url}
                        target="_blank"
                        rel="noreferrer"
                        className="px-3 py-1.5 text-xs font-medium rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200"
                      >
                        Download
                      </a>
                    )}
                    <button
                      type="button"
                      onClick={() => addSearchItemToPack(sr)}
                      className="px-3 py-1.5 text-xs font-semibold rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white"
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

      {items.length > 0 && (
        <section className="space-y-4">
          {/* Action Bar 1-Click Download */}
          <div className="bg-slate-900 border border-indigo-500/30 rounded-xl p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <div className="space-y-2">
              <div className="flex items-center gap-2">
                <span className="text-xs font-semibold uppercase tracking-wider px-2.5 py-1 rounded bg-indigo-500/20 text-indigo-300">
                  Target: MC {activeMc} • {activePlatform.toUpperCase()}
                </span>
                <span className="text-xs text-slate-400">{items.length} file terdeteksi</span>
              </div>
              <div className="flex flex-wrap gap-4 text-xs text-slate-300 pt-1">
                <label className="inline-flex items-center gap-1.5 cursor-pointer">
                  <input
                    type="checkbox"
                    checked={excludeServerOnly}
                    onChange={(e) => setExcludeServerOnly(e.target.checked)}
                    className="rounded bg-slate-950 border-slate-700"
                  />
                  Kecualikan file Server-Only (Untuk Client)
                </label>
                <label className="inline-flex items-center gap-1.5 cursor-pointer">
                  <input
                    type="checkbox"
                    checked={includeUnsupported}
                    onChange={(e) => setIncludeUnsupported(e.target.checked)}
                    className="rounded bg-slate-950 border-slate-700"
                  />
                  Sertakan mod yang belum mendukung target
                </label>
              </div>
            </div>

            <div className="flex flex-wrap items-center gap-2">
              <button
                onClick={() => handleBundleDownload("full_zip")}
                disabled={downloading}
                className="px-4 py-2.5 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-semibold transition"
              >
                {downloading ? "Membungkus..." : "1-Click Full .ZIP"}
              </button>
              <button
                onClick={() => handleBundleDownload("delta_zip")}
                disabled={downloading || counts.update_available === 0}
                className="px-4 py-2.5 rounded-lg bg-slate-800 hover:bg-slate-700 disabled:opacity-40 text-slate-100 text-sm font-medium transition"
              >
                Delta Update .ZIP ({counts.update_available})
              </button>
              <button
                onClick={() => handleBundleDownload("mrpack")}
                disabled={downloading}
                className="px-4 py-2.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-100 text-sm font-medium transition"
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
                  className={`px-3 py-1.5 text-xs font-medium rounded-lg border transition ${
                    statusFilter === t.key
                      ? "bg-indigo-600 border-indigo-500 text-white"
                      : "bg-slate-900 border-slate-800 text-slate-400 hover:text-white"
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
              placeholder="Filter nama file atau proyek..."
              className="px-3 py-1.5 text-sm bg-slate-900 border border-slate-800 rounded-lg text-slate-200 md:w-64"
            />
          </div>

          {/* Tabel Daftar Mod / Plugin */}
          <div className="overflow-x-auto rounded-xl border border-slate-800 bg-slate-900/50">
            <table className="w-full text-left border-collapse">
              <thead>
                <tr className="border-b border-slate-800 text-xs uppercase text-slate-400 bg-slate-950/60">
                  <th className="py-3 px-4">Mod / Plugin & Nama File</th>
                  <th className="py-3 px-4">Versi</th>
                  <th className="py-3 px-4">Status</th>
                  <th className="py-3 px-4 text-right">Aksi Satuan</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-800/80 text-sm">
                {filteredItems.map((it, idx) => (
                  <tr key={`${it.original_filename}-${idx}`} className="hover:bg-slate-800/30">
                    <td className="py-3 px-4">
                      <div className="flex items-start gap-3">
                        {it.icon_url ? (
                          <img src={it.icon_url} alt="" className="w-9 h-9 rounded-lg shrink-0 mt-0.5" />
                        ) : (
                          <div className="w-9 h-9 rounded-lg bg-slate-800 flex items-center justify-center text-xs text-slate-400 shrink-0 mt-0.5">
                            JAR
                          </div>
                        )}
                        <div className="space-y-1">
                          <div className="font-semibold text-white flex flex-wrap items-center gap-2">
                            <span>{it.project_name}</span>
                            {it.is_dependency && (
                              <span className="px-2 py-0.5 text-[11px] rounded bg-purple-500/20 text-purple-300 border border-purple-500/40">
                                Dependensi Wajib
                              </span>
                            )}
                            <span className="px-2 py-0.5 text-[11px] rounded bg-slate-800 text-slate-300">
                              {it.environment}
                            </span>
                            {it.breaking && (
                              <span className="px-2 py-0.5 text-[11px] rounded bg-rose-500/20 text-rose-300 border border-rose-500/40">
                                Breaking Change
                              </span>
                            )}
                          </div>
                          <div className="text-xs text-slate-400 font-mono">{it.original_filename}</div>
                          {it.conflict && (
                            <div className="text-xs text-rose-400">Peringatan: {it.conflict}</div>
                          )}
                        </div>
                      </div>
                    </td>
                    <td className="py-3 px-4 font-mono text-xs text-slate-300">
                      {it.current_version && <div>Lama: {it.current_version}</div>}
                      {it.latest_version && (
                        <div className="text-emerald-400 font-semibold">Baru: {it.latest_version}</div>
                      )}
                    </td>
                    <td className="py-3 px-4">{statusBadge(it.status)}</td>
                    <td className="py-3 px-4 text-right space-x-2 whitespace-nowrap">
                      {it.changelog && (
                        <button
                          type="button"
                          onClick={() => setChangelogModal(it)}
                          className="px-2.5 py-1.5 text-xs rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-300"
                        >
                          Changelog
                        </button>
                      )}
                      {it.status === "update_available" && it.download_url ? (
                        <a
                          href={it.download_url}
                          target="_blank"
                          rel="noreferrer"
                          className="inline-block px-3.5 py-1.5 text-xs font-semibold rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white"
                        >
                          Download
                        </a>
                      ) : (
                        <span className="text-xs text-slate-500">—</span>
                      )}
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>

          {/* Simpan Snapshot Publik & Discord Webhook */}
          {!initialSnapshot && (
            <div className="bg-slate-900/70 border border-slate-800 rounded-xl p-4 flex flex-col md:flex-row items-stretch md:items-center justify-between gap-3">
              <div className="flex flex-col md:flex-row gap-2 flex-1">
                <input
                  type="text"
                  value={packTitle}
                  onChange={(e) => setPackTitle(e.target.value)}
                  placeholder="Nama Paket (misal: TRPL Survival Mods)"
                  className="px-3 py-2 text-sm bg-slate-950 border border-slate-800 rounded-lg text-slate-200"
                />
                <input
                  type="url"
                  value={webhookUrl}
                  onChange={(e) => setWebhookUrl(e.target.value)}
                  placeholder="Opsional: Discord Webhook URL untuk notif update"
                  className="px-3 py-2 text-sm bg-slate-950 border border-slate-800 rounded-lg text-slate-200 flex-1"
                />
              </div>
              <button
                type="button"
                onClick={handleSaveSnapshot}
                className="px-4 py-2 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold"
              >
                Buat Link Snapshot Publik
              </button>
            </div>
          )}

          {sharedUrl && (
            <div className="p-3 rounded-lg bg-emerald-950/60 border border-emerald-700 text-emerald-200 text-sm flex items-center justify-between">
              <span>
                Tautan publik siap dibagikan ke pemain:{" "}
                <a href={sharedUrl} className="underline font-semibold">
                  {typeof window !== "undefined" ? `${window.location.origin}${sharedUrl}` : sharedUrl}
                </a>
              </span>
            </div>
          )}
        </section>
      )}

      {/* Modal Changelog */}
      {changelogModal && (
        <div className="fixed inset-0 bg-black/70 flex items-center justify-center p-4 z-50">
          <div className="bg-slate-900 border border-slate-700 rounded-xl max-w-lg w-full p-5 space-y-3">
            <div className="flex items-center justify-between">
              <h3 className="font-bold text-white">
                Release Notes: {changelogModal.project_name} ({changelogModal.latest_version})
              </h3>
              <button onClick={() => setChangelogModal(null)} className="text-slate-400 hover:text-white">✕</button>
            </div>
            <pre className="text-xs text-slate-300 whitespace-pre-wrap bg-slate-950 p-3 rounded-lg max-h-72 overflow-y-auto">
              {changelogModal.changelog}
            </pre>
          </div>
        </div>
      )}
    </div>
  );
}
EOF

cat << 'EOF' > /opt/mc-pack-updater/frontend/src/app/page.tsx
import PackWorkspace from "@/components/PackWorkspace";

export default function HomePage() {
  return <PackWorkspace />;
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
      <div className="max-w-xl mx-auto py-20 text-center text-slate-400">
        Snapshot <span className="text-white font-mono">{slug}</span> tidak ditemukan.
      </div>
    );
  }

  const snapshot = await res.json();
  return <PackWorkspace initialSnapshot={snapshot} />;
}
EOF
4. Jalankan Container di Ubuntu Homelab & Hubungkan ke Cloudflare Tunnel
Build dan Jalankan Docker Compose
Jalankan perintah berikut di /opt/mc-pack-updater untuk membangun image backend (p7zip-full + FastAPI) dan frontend (Next.js):

Bash
cd /opt/mc-pack-updater && docker compose up -d --build
Verifikasi: Jalankan docker ps --filter "name=mc-updater" dan pastikan kedua container (mc-updater-backend dan mc-updater-frontend) berstatus Up, serta curl -s [http://127.0.0.1:8096/api/meta](http://127.0.0.1:8096/api/meta) | head -c 120 mengembalikan JSON daftar versi Minecraft.

Tambahkan Subdomain updater.evdev.my.id di Cloudflare Tunnel (web node trpl)

Buka Cloudflare Zero Trust Dashboard → Networks → Tunnels → web node trpl → tab Routes → Add a route → Published application.

Buat 2 rute pada subdomain yang sama agar unggahan file .zip/.rar berukuran besar langsung masuk ke FastAPI tanpa batas ukuran proxy:

Rute API (Urutan Atas): Subdomain: updater, Domain: evdev.my.id, Path: api/*, Service Type: HTTP, URL: 127.0.0.1:8096

Rute Utama (Web): Subdomain: updater, Domain: evdev.my.id, Path: (kosongkan), Service Type: HTTP, URL: 127.0.0.1:8095

Klik Save pada masing-masing rute.

Verifikasi: Buka [https://updater.evdev.my.id](https://updater.evdev.my.id) di browser dan uji unggah file .zip/.rar modpack atau plugin server Anda maupun pencarian katalog mandiri.

terdapat eror seperti itu, padahal buat mods websitenya berjalan. lalu aku ingin ditambahkan pilihan lain. urutannya yaitu tempat upload file (1 kotak persegi panjang besar) -> Target Platform / File Server -> versi mod loader/server -> versi minecraft (fitur ini terkunci dan dapat dibuka ketika sudah memilih mod loader/server)





Untuk versi mod & versi minecraft akan menyesuaikan target platformnya. jadi ketika memilih paper, akan muncul versi build/release terbarunya. jika memilih mods fabric, akan muncul versi loader dan versi minecraftnya. sesuaikan juga versi minecraftnya sesuai dengan yang di support oleh loader. kalau loader tersebut hanya support versi 26.4, maka yang muncul di pilihan hanya versi itu saja. tolong berikan animasi loading yang interaktif saat loading mencari update pluginnya. lalu bisakah kamu mengubah tema menjadi seperti cuties pink putih aesthetic gitu?

Galat Unexpected token '<', "<html> <h"... is not valid JSON saat memindai plugins.zip terjadi karena pencarian fallback plugin ke API Hangar sebelumnya berjalan satu per satu secara berurutan (sequential). Saat isi plugins.zip berjumlah puluhan plugin, total waktu tunggu melebihi batas timeout proxy Next.js (~30 detik) sehingga server mengembalikan halaman HTML galat 502/504 Gateway Timeout alih-alih JSON.

Berikut pembaruan lengkap untuk memperbaiki timeout pemindaian plugin, menyusun ulang alur form bertingkat (Upload Box Besar → Target Platform → Versi Loader/Server → Versi Minecraft terkunci & terfilter otomatis), menambahkan animasi loading interaktif, serta mengubah tampilan menjadi tema Cuties Pink & White Aesthetic.

1. Perbarui Konfigurasi .env & Backend (providers.py dan main.py)
Jalankan perintah berikut di terminal server Ubuntu Anda untuk menyelaraskan domain mcupdater.evdev.my.id, mempercepat pemindaian plugin secara paralel (asyncio.gather), dan menambahkan endpoint /api/platform-versions yang menarik data asli dari API PaperMC Fill v3, Purpur, Fabric Meta, NeoForge Maven, Forge Promotions, dan Quilt Meta:

Bash
cat << 'EOF' > /opt/mc-pack-updater/.env
CURSEFORGE_API_KEY=
PUBLIC_BASE_URL=https://mcupdater.evdev.my.id
EOF

cat << 'EOF' > /opt/mc-pack-updater/backend/app/services/providers.py
import asyncio
import json
import re
from cachetools import TTLCache
import httpx

MODRINTH_BASE = "https://api.modrinth.com/v2"
HANGAR_BASE = "https://hangar.papermc.io/api/v1"
PAPER_FILL_BASE = "https://fill.papermc.io/v3"
HEADERS = {"User-Agent": "evdev-mc-pack-updater/1.1 (https://mcupdater.evdev.my.id)"}

meta_cache = TTLCache(maxsize=32, ttl=1800)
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
        versions = [v["version"] for v in resp.json() if v.get("version_type") == "release"][:60]
        meta_cache["mc_versions"] = versions
        return versions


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


async def fetch_platform_versions(platform: str) -> list[dict]:
    """Mengambil daftar versi loader/server beserta versi Minecraft yang didukungnya."""
    plat = platform.lower().strip()
    cache_key = f"plat_vers_{plat}"
    if cache_key in meta_cache:
        return meta_cache[cache_key]

    results: list[dict] = []
    async with httpx.AsyncClient(headers=HEADERS, timeout=15.0) as client:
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

                    recent_vers = list(reversed(flat_vers))[:18]

                    async def _get_latest_build(ver: str):
                        try:
                            br = await client.get(f"{PAPER_FILL_BASE}/projects/{plat}/versions/{ver}/builds/latest")
                            if br.status_code == 200:
                                bdata = br.json()
                                bid = bdata.get("id") or bdata.get("build")
                                ch = bdata.get("channel", "STABLE")
                                return ver, bid, ch
                        except Exception:
                            pass
                        return ver, None, "STABLE"

                    builds = await asyncio.gather(*[_get_latest_build(v) for v in recent_vers])
                    all_mc = await fetch_minecraft_versions()
                    for idx, (ver, bid, ch) in enumerate(builds):
                        tag = " • Terbaru" if idx == 0 else ""
                        build_txt = f"Build #{bid}" if bid else "Latest Build"
                        label = f"{plat.capitalize()} {ver} ({build_txt}{tag})"
                        supported = all_mc[:25] if plat == "velocity" else [ver]
                        results.append({
                            "id": f"{plat}-{ver}-{bid or 'latest'}",
                            "label": label,
                            "supported_mc_versions": supported,
                        })

            elif plat == "purpur":
                r = await client.get("https://api.purpurmc.org/v2/purpur")
                if r.status_code == 200:
                    vers = list(reversed(r.json().get("versions") or []))[:18]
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
                    br = await client.get("https://ci.md-5.net/job/BungeeCord/lastSuccessfulBuild/api/json")
                    if br.status_code == 200:
                        build_num = f"#{br.json().get('number', 'Latest')}"
                except Exception:
                    pass
                results.append({
                    "id": f"bungeecord-{build_num}",
                    "label": f"BungeeCord {build_num} (Latest Build)",
                    "supported_mc_versions": all_mc[:25],
                })

            elif plat == "fabric":
                lr, gr = await asyncio.gather(
                    client.get("https://meta.fabricmc.net/v2/versions/loader"),
                    client.get("https://meta.fabricmc.net/v2/versions/game"),
                )
                game_vers = [g["version"] for g in (gr.json() if gr.status_code == 200 else []) if g.get("stable")][:40]
                loaders = (lr.json() if lr.status_code == 200 else [])[:20]
                for idx, ld in enumerate(loaders):
                    v = ld.get("version")
                    if not v:
                        continue
                    badge = " (Recommended)" if idx == 0 and ld.get("stable") else (" (Beta)" if not ld.get("stable") else "")
                    results.append({
                        "id": v,
                        "label": f"Fabric Loader {v}{badge}",
                        "supported_mc_versions": game_vers,
                    })

            elif plat == "neoforge":
                r = await client.get("https://maven.neoforged.net/api/maven/versions/releases/net/neoforged/neoforge")
                if r.status_code == 200:
                    vers = list(reversed(r.json().get("versions") or []))
                    seen_mc: dict[str, int] = {}
                    for v in vers:
                        if "alpha" in v or "craftmine" in v:
                            continue
                        mc_list = _map_neoforge_to_mc(v)
                        if not mc_list:
                            continue
                        mc_key = mc_list[0]
                        if seen_mc.get(mc_key, 0) >= 2:
                            continue
                        seen_mc[mc_key] = seen_mc.get(mc_key, 0) + 1
                        results.append({
                            "id": v,
                            "label": f"NeoForge {v} (MC {mc_key})",
                            "supported_mc_versions": mc_list,
                        })
                        if len(results) >= 24:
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
                    for mc_v in list(reversed(list(grouped.keys())))[:20]:
                        info = grouped[mc_v]
                        chosen = info.get("recommended") or info.get("latest")
                        tag = "Recommended" if "recommended" in info else "Latest"
                        if chosen:
                            results.append({
                                "id": f"{mc_v}-{chosen}",
                                "label": f"Forge {chosen} (MC {mc_v} • {tag})",
                                "supported_mc_versions": [mc_v],
                            })

            elif plat == "quilt":
                lr, gr = await asyncio.gather(
                    client.get("https://meta.quiltmc.org/v3/versions/loader"),
                    client.get("https://meta.quiltmc.org/v3/versions/game"),
                )
                game_vers = [g["version"] for g in (gr.json() if gr.status_code == 200 else []) if g.get("stable")][:35]
                loaders = (lr.json() if lr.status_code == 200 else [])[:15]
                for idx, ld in enumerate(loaders):
                    v = ld.get("version")
                    if not v:
                        continue
                    badge = " (Latest)" if idx == 0 else ""
                    results.append({
                        "id": v,
                        "label": f"Quilt Loader {v}{badge}",
                        "supported_mc_versions": game_vers,
                    })
        except Exception:
            pass

    if not results:
        fallback_mc = await fetch_minecraft_versions()
        results.append({
            "id": f"{plat}-latest",
            "label": f"{plat.capitalize()} Latest Release",
            "supported_mc_versions": fallback_mc[:30],
        })

    meta_cache[cache_key] = results
    return results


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
        # 1. Batch lookup SHA-1 ke Modrinth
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

        # 2. Batch detail proyek Modrinth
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

        # 3. Ambil rilis kompatibel target secara paralel
        target_tasks = {
            pid: asyncio.create_task(
                get_compatible_version(client, pid, target_mc, target_loader, stable_only)
            )
            for pid in project_ids
        }
        target_versions = {pid: await task for pid, task in target_tasks.items()}

        # 4. Pencarian paralel Hangar untuk file yang tidak cocok di Modrinth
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

        # 5. Auto-resolve dependensi wajib yang belum ada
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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 62 dari 151
FILE-INI          : part_062_dari_151.md
KATA-GLOBAL       : #245,441 s.d. #249,500 dari 650,101 kata
SHA256-ISI        : 82af4a132d65
ID-KELUAR         : [BATAS-062]  --> cocokkan dengan ID-MASUK di awal part_063_dari_151.md
BERLANJUT-KE      : part_063_dari_151.md (dimulai di kata global #249,501)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... loader), "changelog": changelog_txt[:1500], "breaking": bool(BREAKING_PATTERN.search(changelog_txt)), "conflict": None, "is_dependency": False, "stored_fallback_path": None, }) return results EOF"
AWAL-BAGIAN-BARU  : "cat << 'EOF' > /opt/mc-pack-updater/backend/app/main.py import os import re import uuid from contextlib import asynccontextmanager ..."
=============================================================== -->
