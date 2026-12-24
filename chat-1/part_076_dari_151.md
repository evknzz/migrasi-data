<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 76 dari 151
FILE-INI          : part_076_dari_151.md
KATA-GLOBAL       : #303,625 s.d. #308,222 dari 650,101 kata (4,598 kata)
SHA256-ISI        : fe782172bef7
ID-MASUK          : [BATAS-075]  <-- cocokkan dengan ID-KELUAR di akhir part_075_dari_151.md
TERSAMBUNG-DARI   : part_075_dari_151.md (berakhir di kata global #303,624)
AKHIR-BAGIAN-LALU : "... : "Loader / Platform"} </label> {searchType === "shader" ? ( <select value={searchLoader} onChange={(e) => setSearchLoader(e.target.value)}"
AWAL-BAGIAN-INI   : "style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }} className="w-full h-11 px-3 text-sm border rounded-xl" > ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full h-11 px-3 text-sm border rounded-xl"
                  >
                    <option value="all">Semua (Iris / OptiFine)</option>
                    <option value="iris">IRIS</option>
                    <option value="optifine">OPTIFINE</option>
                  </select>
                ) : searchType === "resourcepack" ? (
                  <select
                    value="all"
                    disabled
                    style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-muted)" }}
                    className="w-full h-11 px-3 text-sm border rounded-xl"
                  >
                    <option value="all">Vanilla / Semua Loader</option>
                  </select>
                ) : (
                  <select
                    value={searchLoader}
                    onChange={(e) => setSearchLoader(e.target.value)}
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full h-11 px-3 text-sm border rounded-xl"
                  >
                    {(searchType === "plugin" ? serverPlatforms : modLoaders).map((l) => (
                      <option key={l} value={l}>{l.toUpperCase()}</option>
                    ))}
                  </select>
                )}
              </div>
              <div className="md:col-span-2">
                <label className="block text-xs font-bold mb-1">Kata Kunci Pencarian</label>
                <div className="flex gap-2">
                  <input
                    type="text"
                    value={searchQuery}
                    onChange={(e) => setSearchQuery(e.target.value)}
                    placeholder={
                      searchType === "shader"
                        ? "Contoh: BSL, Complementary, Sildur..."
                        : searchType === "resourcepack"
                        ? "Contoh: Faithful, Fresh Animations..."
                        : "Contoh: Sodium, EssentialsX, WorldEdit..."
                    }
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full h-11 px-3.5 text-sm border rounded-xl"
                  />
                  <button
                    type="submit"
                    disabled={isBusy}
                    style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                    className="h-11 px-5 rounded-xl text-white text-sm font-bold shadow-xs shrink-0"
                  >
                    Search
                  </button>
                </div>
              </div>
            </form>

            {searchResults.length > 0 && !isBusy && (
              <div style={{ borderColor: "var(--border-main)" }} className="border-t pt-4 space-y-2.5 max-h-[28rem] overflow-y-auto">
                <p style={{ color: "var(--accent-text)" }} className="text-xs font-bold">
                  Hasil {searchType} kompatibel ({searchMc}) — klik lencana sumber untuk memilih provider unduhan:
                </p>
                {searchResults.map((sr) => {
                  const itemKey = `${sr.project_name}-${sr.original_filename}`;
                  const availableSources = sr.sources || [];
                  return (
                    <div
                      key={itemKey}
                      style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)" }}
                      className="flex flex-col md:flex-row md:items-center justify-between gap-3 p-3.5 rounded-2xl border"
                    >
                      <div className="flex items-start gap-3 min-w-0">
                        {sr.icon_url ? (
                          <img src={sr.icon_url} alt="" className="w-10 h-10 rounded-xl shrink-0 mt-0.5" />
                        ) : (
                          <div
                            style={{ backgroundColor: "var(--accent-soft)", borderColor: "var(--border-main)", color: "var(--accent-text)" }}
                            className="w-10 h-10 rounded-xl border flex items-center justify-center text-[10px] font-extrabold shrink-0 mt-0.5"
                          >
                            MC
                          </div>
                        )}
                        <div className="min-w-0 space-y-1">
                          <div className="text-sm font-bold flex flex-wrap items-center gap-2">
                            <span className="truncate">{sr.project_name}</span>
                            {renderProviderBadge(sr.provider)}
                          </div>
                          <div style={{ color: "var(--text-muted)" }} className="text-xs truncate">
                            Versi {sr.latest_version} • {sr.download_filename}
                          </div>
                          {availableSources.length > 0 && (
                            <div className="flex flex-wrap items-center gap-1.5 pt-0.5">
                              <span style={{ color: "var(--text-muted)" }} className="text-[11px] font-semibold">
                                Sumber tersedia ({availableSources.length}):
                              </span>
                              {availableSources.map((src) => {
                                const isChosen = src.provider === sr.provider;
                                const pMeta = PROVIDER_META[src.provider];
                                return (
                                  <button
                                    key={src.provider}
                                    type="button"
                                    onClick={() => handleSelectSearchResultSource(itemKey, src.provider)}
                                    style={
                                      isChosen
                                        ? {
                                            background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))",
                                            color: "#ffffff",
                                            borderColor: "transparent",
                                          }
                                        : {
                                            backgroundColor: "var(--bg-card)",
                                            color: "var(--text-main)",
                                            borderColor: "var(--border-main)",
                                          }
                                    }
                                    className="px-2 py-0.5 text-[11px] font-bold rounded-lg border transition"
                                  >
                                    {isChosen ? "✓ " : ""}
                                    {pMeta?.label || src.provider}
                                  </button>
                                );
                              })}
                            </div>
                          )}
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
                      </div>
                    </div>
                  );
                })}
              </div>
            )}

            {hasSearched && searchResults.length === 0 && !isBusy && (
              <div style={{ color: "var(--text-muted)" }} className="text-xs text-center py-4">
                Tidak ditemukan {searchType} yang cocok untuk Minecraft {searchMc} pada provider aktif.
              </div>
            )}
          </div>
        )}

        {isBusy && (
          <div
            style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
            className="relative z-10 border rounded-3xl p-6 shadow-md flex flex-col items-center justify-center gap-3 text-center"
          >
            <div className="flex items-center gap-3">
              <span
                style={{ borderColor: "var(--accent-from)", borderTopColor: "transparent" }}
                className="w-6 h-6 border-[3px] rounded-full animate-spin inline-block"
              />
              <span className="text-sm md:text-base font-bold">{loadingLabel}</span>
            </div>

            {loadingPhase === "uploading" && (
              <div className="w-full max-w-sm space-y-1.5">
                <div
                  style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)" }}
                  className="w-full h-2.5 rounded-full overflow-hidden border"
                >
                  <div
                    style={{
                      width: `${Math.max(4, uploadPercent)}%`,
                      background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))",
                    }}
                    className="h-full rounded-full transition-all duration-150"
                  />
                </div>
                <div style={{ color: "var(--text-muted)" }} className="flex justify-between text-xs font-semibold">
                  <span>{uploadedMB} / {totalMB} MB</span>
                  <span>{uploadPercent}%</span>
                </div>
              </div>
            )}
          </div>
        )}

        {items.length > 0 && !isBusy && (
          <section className="relative z-10 space-y-4">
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
                    {items.length} file (1 sumber prioritas per item)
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
                    <th className="py-3.5 px-5">Mod / Plugin & Sumber Tersedia</th>
                    <th className="py-3.5 px-4">Versi</th>
                    <th className="py-3.5 px-4">Status</th>
                    <th className="py-3.5 px-5 text-right">Sumber & Aksi</th>
                  </tr>
                </thead>
                <tbody style={{ borderColor: "var(--border-main)" }} className="divide-y text-sm">
                  {filteredItems.map((it, idx) => {
                    const availableSources: ProviderSource[] = it.sources || [];
                    return (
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
                                FILE
                              </div>
                            )}
                            <div className="space-y-1.5">
                              <div className="font-bold flex flex-wrap items-center gap-2">
                                <span>{it.project_name}</span>
                                {renderProviderBadge(it.provider)}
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

                              {availableSources.length > 0 && (
                                <div className="flex flex-wrap items-center gap-1.5 pt-0.5">
                                  <span style={{ color: "var(--text-muted)" }} className="text-[11px] font-semibold">
                                    Diambil dari:
                                  </span>
                                  {availableSources.map((src) => {
                                    const isChosen = src.provider === it.provider;
                                    const pMeta = PROVIDER_META[src.provider];
                                    return (
                                      <button
                                        key={src.provider}
                                        type="button"
                                        onClick={() => handleSelectPackItemSource(it.original_filename, src.provider)}
                                        title={`Pilih ${pMeta?.label || src.provider} (${src.latest_version || "Tersedia"})`}
                                        style={
                                          isChosen
                                            ? {
                                                background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))",
                                                color: "#ffffff",
                                                borderColor: "transparent",
                                              }
                                            : {
                                                backgroundColor: "var(--bg-subtle)",
                                                color: "var(--text-main)",
                                                borderColor: "var(--border-main)",
                                              }
                                        }
                                        className="px-2 py-0.5 text-[11px] font-bold rounded-lg border transition"
                                      >
                                        {isChosen ? "✓ " : ""}
                                        {pMeta?.label || src.provider}
                                        {src.latest_version ? ` (${src.latest_version})` : ""}
                                      </button>
                                    );
                                  })}
                                </div>
                              )}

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
                        <td className="py-3.5 px-5 text-right whitespace-nowrap">
                          <div className="inline-flex flex-wrap items-center justify-end gap-2">
                            {availableSources.length > 1 && (
                              <select
                                value={it.provider || ""}
                                onChange={(e) => handleSelectPackItemSource(it.original_filename, e.target.value)}
                                aria-label="Pilih sumber provider"
                                style={{
                                  backgroundColor: "var(--bg-input)",
                                  borderColor: "var(--border-main)",
                                  color: "var(--text-main)",
                                }}
                                className="px-2.5 py-1.5 text-xs font-semibold rounded-xl border"
                              >
                                {availableSources.map((src) => (
                                  <option key={src.provider} value={src.provider}>
                                    Sumber: {PROVIDER_META[src.provider]?.label || src.provider}
                                  </option>
                                ))}
                              </select>
                            )}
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
                            )}
                          </div>
                        </td>
                      </tr>
                    );
                  })}
                </tbody>
              </table>
            </div>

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
Verifikasi: Kedua berkas (scanner.ts dan PackWorkspace.tsx) tersimpan tanpa pesan error.

3. Rebuild Container Docker & Verifikasi
Jalankan perintah berikut untuk membangun ulang container dan memastikan backend serta frontend berjalan normal:

Bash
cd /opt/mc-pack-updater && docker compose up -d --build && docker compose ps
Verifikasi: Kedua container (backend dan frontend) berstatus Up. Muat ulang [https://mcupdater.evdev.my.id](https://mcupdater.evdev.my.id) dengan Ctrl+F5, buka menu ⋮ di pojok kanan atas untuk mengatur centang dan urutan prioritas provider, lalu coba unggah arsip atau cari mod/plugin.

kita ganti ke topik utama kita, ini kenapa selalu eror ketika saya ingin upload file besar

Pesan ERROR Network Error saat mengunggah file berukuran besar di File Manager Pterodactyl (panel.evdev.my.id) terjadi karena batas ukuran unggahan HTTP (100 MB) terlampaui.   
Screenshot 2026-12-16 162814.png

Ketika browser mengirim file lewat tombol Upload di web panel, unggahan dikirim langsung ke daemon Wings melewati lapisan proxy/tunnel. Jika ukuran file melewati batas salah satu lapisan tersebut, koneksi diputus di tengah jalan dan Pterodactyl menampilkannya sebagai Network Error:

Batas 100 MB Cloudflare Tunnel / Proxy (Penyebab Utama): Karena domain *.evdev.my.id dirutekan melalui Cloudflare Tunnel, Cloudflare paket Free membatasi ukuran request HTTP maksimal 100 MB per file (413 Request Entity Too Large).   
Screenshot 2026-12-16 162814.png

Konfigurasi upload_limit di Wings: Secara bawaan, /etc/pterodactyl/config.yml membatasi unggahan web maksimal 100 MB.

Konfigurasi client_max_body_size di Nginx (jika memakai reverse proxy): Bawaan Nginx juga membatasi ukuran body unggahan di angka 1m hingga 100m.

Solusi 1: Gunakan SFTP untuk File Besar (Paling Disarankan)
Unggahan melalui SFTP tidak melewati batasan HTTP 100 MB milik Cloudflare maupun browser, sehingga aman untuk file ratusan MB hingga puluhan GB.

Buka tab Settings di panel server TRPL Minecraft, lalu salin informasi pada kotak SFTP Details (alamat server, port 2022, dan username).   
Screenshot 2026-12-16 162814.png

Penting terkait Cloudflare: Jika alamat SFTP mengarah ke domain yang memakai proxy Cloudflare (awan oranye / Cloudflare Tunnel), koneksi SFTP standar akan gagal. Ganti bagian Host di aplikasi SFTP (WinSCP atau FileZilla) menggunakan IP lokal LAN atau IP Tailscale server Ubuntu kamu, dengan port 2022.

Masukkan password akun Pterodactyl Panel kamu, lalu unggah file langsung ke folder /plugins.   
Screenshot 2026-12-16 162814.png

Verifikasi: File berukuran di atas 100 MB terunggah hingga 100% di WinSCP/FileZilla dan langsung muncul saat halaman Files di panel di-refresh.

Solusi 2: Naikkan Limit Upload di Wings & Nginx (Untuk Akses Lokal / Non-Cloudflare)
Jika suatu saat kamu mengakses node Wings secara langsung tanpa melewati batas 100 MB Cloudflare Tunnel, naikkan batas unggahan di sisi server Ubuntu:

Buka file konfigurasi Wings di terminal server Ubuntu:

Bash
sudo nano /etc/pterodactyl/config.yml
Cari bagian api: dan ubah nilai upload_limit (dalam satuan MB, misalnya 1024 untuk 1 GB):

YAML
api:
  host: 0.0.0.0
  port: 8080
  upload_limit: 1024
Simpan file (Ctrl+O, Enter, Ctrl+X), lalu restart service Wings:

Bash
sudo systemctl restart wings
Jika kamu juga memakai Nginx di depan Panel/Wings, tambahkan client_max_body_size 1024M; di dalam blok server { ... } konfigurasi Nginx, lalu muat ulang dengan sudo nginx -t && sudo systemctl reload nginx.

Verifikasi: Jalankan sudo systemctl status wings dan pastikan statusnya active (running) tanpa error sintaks YAML. (Catatan: Selama domain masih melewati Cloudflare Tunnel gratis, unggahan lewat web browser tetap akan mentok di 100 MB).

Solusi 3: Salin Langsung ke Folder Volume di Server Ubuntu
Jika file sudah berada di dalam server Ubuntu kamu (misalnya hasil generate dari mc-pack-updater), kamu bisa langsung menyalinnya tanpa lewat panel web:

Cari folder volume server berdasarkan awalan ID server pada URL (9c4f24b6):   
Screenshot 2026-12-16 162814.png

Bash
ls -d /var/lib/pterodactyl/volumes/9c4f24b6*
Salin file .jar atau .zip ke sub-folder plugins/ di dalam direktori tersebut, lalu perbaiki hak akses kepemilikannya agar terbaca oleh server Minecraft:

Bash
sudo cp /lokasi/file/kamu.jar /var/lib/pterodactyl/volumes/9c4f24b6-xxxx-xxxx-xxxx-xxxxxxxxxxxx/plugins/
sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/9c4f24b6-xxxx-xxxx-xxxx-xxxxxxxxxxxx/plugins/
Verifikasi: Refresh tab Files -> plugins di Pterodactyl Panel dan pastikan file baru sudah muncul dengan izin akses normal.   
Screenshot 2026-12-16 162814.png

masih saja network eror

Pesan Network Error masih muncul karena salah satu dari dua penyebab berikut:

Ukuran file di atas 100 MB (Blokir Cloudflare Tunnel): Mengubah upload_limit di Wings tidak berpengaruh selama unggahan dilakukan lewat web browser (panel.evdev.my.id), karena server Cloudflare memutus koneksi secara paksa tepat saat unggahan menyentuh 100 MB sebelum data masuk ke server Ubuntu.

Ukuran file di bawah 100 MB (Blokir Browser / CORS / SSL): Browser memblokir unggahan dari domain Panel (HTTPS) ke daemon Wings jika pengaturan allowed_origins atau SSL di konfigurasi Wings tidak cocok.

Solusi 1: Kirim File Besar Lewat Jalur Tailscale (Melewati Batas 100 MB Cloudflare)
Karena Tailscale sudah aktif, kirim file langsung ke IP Tailscale server Ubuntu kamu agar jalur unggahan tidak melewati Cloudflare Tunnel sama sekali:

Ambil IP Tailscale server Ubuntu: Buka tab Tailscale di browser kamu (atau jalankan tailscale ip -4 di terminal Ubuntu) lalu salin alamat IPv4 Tailscale server (format 100.x.x.x).

Unggah lewat WinSCP / FileZilla (Port 2022):

Protocol: SFTP

Host name: masukkan IP Tailscale (100.x.x.x) — jangan masukkan domain panel.evdev.my.id

Port: 2022

Username: salin dari menu Settings -> SFTP Details di panel Pterodactyl

Password: password login Pterodactyl Panel kamu

Alternatif tanpa aplikasi tambahan (langsung dari PowerShell / Terminal Windows): Jalankan perintah berikut di Windows untuk mengirim file ke folder /tmp server Ubuntu, lalu pindahkan ke folder plugins server:

PowerShell
scp "C:\lokasi\file-besar.jar" evankece325@100.x.x.x:/tmp/
Setelah selesai, jalankan di terminal server Ubuntu:

Bash
sudo mv /tmp/file-besar.jar /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
Verifikasi: File terunggah penuh tanpa terputus di 100 MB, dan langsung terlihat setelah kamu me-refresh halaman Files -> plugins di Pterodactyl Panel.

Solusi 2: Perbaiki Konfigurasi Wings (Jika File Di Bawah 100 MB Tetap Network Error)
Jika file yang kamu unggah sebenarnya kecil (di bawah 100 MB) tetapi tetap memunculkan Network Error:

Tekan F12 di Google Chrome, buka tab Network, lalu coba unggah ulang file tersebut. Perhatikan baris permintaan (upload/file) yang berwarna merah untuk melihat keterangan error-nya (misalnya CORS error atau Blocked:mixed-content).

Periksa pengaturan allowed_origins di konfigurasi Wings pada server Ubuntu:

Bash
sudo nano /etc/pterodactyl/config.yml
Pastikan bagian allowed_origins (biasanya di bagian paling bawah file) mengizinkan domain panel kamu:

YAML
allowed_origins:
  - https://panel.evdev.my.id
Simpan file (Ctrl+O, Enter, Ctrl+X), lalu restart Wings:

Bash
sudo systemctl restart wings
Verifikasi: Jalankan sudo systemctl status wings hingga berstatus active (running), lalu coba unggah file kecil (sekitar 1–5 MB) di panel untuk memastikan unggahan web berjalan normal.

Berapa ukuran file yang sedang kamu unggah, dan apa keterangan status berwarna merah yang muncul di tab Network (F12) Chrome saat error terjadi?

Pesan Authentication failed pada WinSCP saat memakai username evknzz.9c4f24b6 terjadi karena sesi SFTP ditolak oleh server saat memvalidasi akun tersebut. Ada tiga penyebab paling umum pada Pterodactyl Wings:   
image_e2c087.png

1. Port WinSCP Masih di 22 (Bukan 2022)
Secara bawaan, WinSCP memakai port 22 (SSH sistem Ubuntu), sedangkan SFTP Pterodactyl berjalan di port 2022. Jika port masih 22, Ubuntu menolak login karena evknzz.9c4f24b6 adalah akun virtual Pterodactyl, bukan user Linux.   
image_e2c087.png

Di jendela login WinSCP (klik New Session atau Edit), pastikan File protocol adalah SFTP.

Isi Host name dengan IP Tailscale server Ubuntu (100.x.x.x) dan ubah Port number menjadi 2022.

Isi User name dengan evknzz.9c4f24b6 dan Password menggunakan password login akun web Pterodactyl Panel kamu (ketik manual agar tidak ada spasi ikut tersalin).   
image_e2c087.png

Klik Login.

Verifikasi: WinSCP terbuka dan menampilkan isi direktori root server Minecraft (plugins, world, server.properties) tanpa pop-up error.

2. Wings Gagal Menghubungi Panel untuk Verifikasi Password
Saat kamu login SFTP ke port 2022, daemon Wings di server Ubuntu memeriksa password kamu ke alamat Panel ([https://panel.evdev.my.id](https://panel.evdev.my.id)). Jika server Ubuntu gagal terhubung ke domain tersebut (misalnya akibat DNS lokal, Hairpin NAT, atau tantangan keamanan Cloudflare), Wings langsung menolak login sebagai Authentication failed.   
image_e2c087.png

Periksa penyebab penolakan secara langsung di log Wings pada terminal server Ubuntu:

Bash
sudo tail -n 30 /var/log/pterodactyl/wings.log
Uji koneksi dari server Ubuntu ke endpoint autentikasi SFTP Panel:

Bash
curl -I https://panel.evdev.my.id/api/remote/sftp/auth
Jika muncul error koneksi/DNS/Cloudflare (selain kode HTTP 405 atau 422), arahkan domain panel langsung ke localhost pada server Ubuntu agar komunikasi internal Wings tidak memutar keluar lewat internet:

Bash
echo "127.0.0.1 panel.evdev.my.id" | sudo tee -a /etc/hosts
sudo systemctl restart wings
Verifikasi: Jalankan sudo systemctl status wings hingga berstatus active (running), lalu klik Reconnect di WinSCP dan masukkan password panel kamu.

3. Alternatif Cepat: Unggah via Akun Linux Ubuntu (Port 22)
Jika kamu ingin langsung memindahkan file besar sekarang tanpa lewat SFTP Pterodactyl:

Buka sesi baru di WinSCP dengan Host name IP Tailscale (100.x.x.x), Port number 22, User name evankece325, dan password login Ubuntu kamu.

Seret file besar kamu ke direktori /tmp di jendela kanan WinSCP.

Pindahkan file dari /tmp ke folder plugins server melalui terminal Ubuntu:

Bash
sudo mv /tmp/nama-file-kamu.jar /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
Verifikasi: Muat ulang halaman Files -> plugins di Pterodactyl Panel dan pastikan file sudah muncul dengan ukuran lengkap.

apakah kita tidak bisa menggunakan nextcloud lalu dipindah ke file server?

Bisa, dan cara ini sangat efektif. Nextcloud menggunakan sistem chunked upload (memecah file besar menjadi potongan-potongan kecil sekitar 10 MB per bagian), sehingga unggahan melewati batas 100 MB Cloudflare Tunnel tanpa terputus. Karena Nextcloud dan Pterodactyl berada di server Ubuntu yang sama, proses pemindahannya berjalan instan secara lokal.

Ikuti langkah berikut untuk mengunggah lewat Nextcloud lalu memasukkannya ke server Minecraft (9c4f24b6):

1. Unggah File ke Web Nextcloud
Buka antarmuka web Nextcloud kamu di browser.

Unggah file besar tersebut ke folder utama (atau buat folder khusus bernama mc-transfer agar mudah dicari).
Verifikasi: Indikator unggahan Nextcloud mencapai 100% dan file tampil di daftar berkas.

2. Cari Jalur Fisik File di Server Ubuntu
Masuk ke terminal SSH server Ubuntu kamu, lalu cari lokasi penyimpanan fisik file yang baru diunggah (berlaku baik untuk Nextcloud berbasis Docker maupun instalasi langsung):

Bash
sudo find / -name "nama-file-kamu*" 2>/dev/null
(Catatan: Jika memakai Docker, jalur umumnya mengarah ke /var/lib/docker/volumes/.../_data/USERNAME_NEXTCLOUD/files/... atau direktori bind-mount data Nextcloud).
Verifikasi: Terminal menampilkan baris alamat lengkap menuju file tersebut.

3. Salin ke Volume Pterodactyl & Perbaiki Hak Akses
Gunakan perintah cp (salin) daripada mv (pindah) agar database indeks file internal Nextcloud tetap sinkron dan tidak memunculkan error file hilang.

Salin file ke folder plugins (atau mods / root server) pada volume Pterodactyl, lalu ubah kepemilikannya ke user pterodactyl:

Bash
sudo cp "/jalur/lengkap/hasil/find/nama-file-kamu.jar" /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
Jika file di Nextcloud sudah tidak dibutuhkan lagi, hapus langsung dari tampilan web Nextcloud (termasuk dari menu Deleted files di pojok kiri bawah Nextcloud) agar kapasitas penyimpanan tidak dobel.
Verifikasi: Buka tab Files -> plugins di panel.evdev.my.id, muat ulang halaman (F5), dan pastikan file sudah terdaftar dengan ukuran lengkap.

Tips agar Lebih Cepat untuk Pemakaian Rutin
Jika kamu akan sering memakai jalur Nextcloud ini, buat satu folder khusus di Nextcloud (misalnya mc-transfer). Setelah tahu jalur lengkap folder mc-transfer dari perintah find di atas, kamu cukup menyalin seluruh isinya kapan saja dengan satu perintah:

Bash
sudo cp -r "/jalur/ke/files/mc-transfer/." /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/ && sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
mengapa uploadnya jelek, padahal koneksiku bagus

Kecepatan unggah ke Nextcloud di alamat 100.77.122.17:8081 tertahan di 325 KB/s (~2,6 Mbps) meskipun koneksi internet utama kamu cepat. Ada tiga penyebab utama yang membuat transfer data menjadi pelan pada jalur tersebut:   
image_e31a62.png

Tailscale Masuk Mode Relay (DERP): Alamat 100.77.122.17 adalah IP jaringan Tailscale. Jika firewall/NAT router (seperti Wi-Fi kos, tethering HP, atau CGNAT ISP) memblokir koneksi langsung (peer-to-peer), Tailscale membelokkan seluruh trafik lewat server DERP relay publik yang kecepatannya dibatasi (throttled) di kisaran 250–400 KB/s.

Koneksi Wi-Fi & Bottleneck Jaringan Server: Kecepatan transfer mengikuti titik paling lambat antara upload laptop kamu dan download server Ubuntu. Jika server Ubuntu terhubung menggunakan Wi-Fi (bukan kabel LAN) atau sinyal kurang stabil, kecepatan akan turun drastis.

Beban Tulis Disk (HDD) & Chunking Nextcloud: Nextcloud memecah file besar menjadi potongan-potongan (chunks) dan menggabungkannya kembali lewat PHP-FPM. Jika penyimpanan server menggunakan HDD mekanik—terutama saat server Minecraft juga sedang aktif—antrean baca/tulis disk (I/O wait) akan menahan kecepatan unggah.

Solusi 1: Gunakan IP Lokal LAN Jika Satu Jaringan (Tercepat)
Jika laptop dan server Ubuntu terhubung ke router/Wi-Fi yang sama, jangan gunakan IP Tailscale (100.77.122.17) karena trafik bisa memutar keluar ke internet.

Cek IP lokal server Ubuntu di terminal server:

Bash
hostname -I
Salin IP lokal yang berawalan 192.168.x.x (atau 10.x.x.x), lalu buka Nextcloud di browser menggunakan alamat lokal tersebut, misalnya:

Plaintext
http://192.168.1.10:8081
Batalkan unggahan lama yang masih berjalan (ikon lingkaran silang di sebelah bar progres), lalu unggah ulang file dari tab baru tersebut.

Verifikasi: Kecepatan unggah pada indikator Nextcloud langsung melonjak dari ratusan KB/s menjadi beberapa MB/s hingga puluhan MB/s.

Solusi 2: Cek Status Direct vs Relay Tailscale (Jika Beda Jaringan)
Jika kamu mengakses server dari luar jaringan lokal (jarak jauh), pastikan koneksi Tailscale tidak terjebak di server relay.

Buka Command Prompt (CMD) atau PowerShell di Windows, lalu jalankan:

PowerShell
tailscale status
Lihat baris milik server Ubuntu (100.77.122.17):

Jika tertulis direct <IP>:<port>, jalur jaringan sudah optimal dan bottleneck berasal dari kecepatan upload ISP/Wi-Fi server.

Jika tertulis relay "sin" (atau kode kota lain), trafik sedang dibatasi oleh server relay Tailscale.

Untuk membantu Tailscale menembus NAT agar berubah menjadi direct, aktifkan fitur UPnP / NAT-PMP di pengaturan router yang dipakai server Ubuntu, atau hubungkan salah satu perangkat ke jaringan/hotspot dengan tipe NAT yang lebih terbuka.

Verifikasi: Jalankan kembali tailscale status hingga status berubah dari relay menjadi direct.

Solusi 3: Kirim Langsung via scp (Tanpa Overhead Nextcloud)
Jika kamu hanya ingin memindahkan file besar ke server Minecraft dan kecepatan di browser tetap pelan, kirim langsung lewat protokol SSH/SCP agar tidak terbebani proses pemecahan chunk Nextcloud:

Buka PowerShell di Windows dan jalankan perintah berikut (ganti jalur file sesuai lokasi file di laptopmu):

PowerShell
scp "C:\Users\NamaUser\Downloads\nama-file.zip" evankece325@100.77.122.17:/tmp/
Setelah pengiriman mencapai 100%, pindahkan file dari /tmp ke folder plugins server Minecraft melalui terminal Ubuntu:

Bash
sudo mv /tmp/nama-file.zip /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
sudo chown -R pterodactyl:pterodactyl /var/lib/pterodactyl/volumes/9c4f24b6*/plugins/
Verifikasi: Progres transfer di PowerShell selesai hingga 100% dan file langsung muncul saat halaman Files -> plugins di panel Pterodactyl di-refresh.

tolong ini kenapa tidak muncul motdnya? posisi saya dapat join ke servernya

Pesan Can't connect to server tanpa MOTD dan ikon server—padahal kamu tetap bisa masuk (join) ke dalamnya—terjadi karena Minecraft memisahkan proses Status Ping (meminta MOTD, jumlah pemain, dan ikon) dari proses Login (masuk ke dunia server). Karena entri Hypixel Network [1.8/26.4] di bawahnya tampil normal lengkap dengan MOTD dan jumlah pemain, koneksi internet dan tampilan client kamu baik-baik saja. Artinya, masalah ada di sisi server trplmc atau jalur proxy/tunnel yang gagal, menolak, atau melempar error saat menjawab paket Server List Ping.   
image_454e63.png

Lakukan pengecekan berurutan berikut dari penyebab yang paling sering terjadi:

1. Cek Pengaturan enable-status di server.properties
Buka tab Files di panel server kamu, lalu edit file server.properties.

Cari baris enable-status dan pastikan nilainya true:

Properties
enable-status=true
(Jika bernilai false, server sengaja mengabaikan permintaan MOTD tetapi tetap mengizinkan pemain masuk saat tombol Join diklik).

Simpan perubahan, lalu restart server.
Verifikasi: Setelah status server kembali menyala, klik tombol Refresh di menu Multiplayer Minecraft dan pastikan teks Can't connect to server berubah menjadi MOTD server.   
image_454e63.png

2. Periksa connection-throttle dan Ping Ganda
Pada layar Multiplayer terlihat ada tiga entri yang sama-sama menampilkan Can't connect to server (trplmc, trpl mc, dan wizzy anjay). Jika lebih dari satu entri mengarah ke IP/domain server yang sama, client akan mengirim beberapa permintaan ping beruntun sehingga mudah terblokir oleh fitur pembatas koneksi (rate-limit).   
image_454e63.png

Buka file bukkit.yml di folder utama server (atau velocity.toml jika memakai proxy Velocity).

Jika di bukkit.yml, periksa nilai connection-throttle (bawaan biasanya 4000 ms atau 4 detik). Coba ubah sementara ke 0 atau -1 untuk mengetes apakah ping ditolak karena throttle.

Jika memakai Velocity, cek bagian login-ratelimit di velocity.toml dan pastikan nilainya tidak terlalu ketat untuk koneksi ping beruntun.

Simpan lalu restart server, atau tes sementara dengan hanya menyisakan satu entri server saja di daftar Multiplayer.
Verifikasi: Tunggu 5 detik, lalu klik Refresh satu kali dan lihat apakah sinyal bar hijau serta MOTD muncul.

3. Pantau Console Saat Klik Refresh (Error MOTD / Plugin / Ikon)
Ini cara tercepat untuk menangkap penyebab tersembunyi di sisi server:

Buka tab Console di panel server dan biarkan terbuka di layar lain atau jendela terpisah.

Klik tombol Refresh di menu Multiplayer Minecraft beberapa kali, lalu perhatikan apakah muncul baris error (Exception / teks merah) saat itu juga.   
image_454e63.png

Cocokkan dengan tiga penyebab teknis berikut jika error muncul atau respons ping rusak:

Kesalahan format MOTD: Jika kamu memakai format warna hex/gradient (seperti tag MiniMessage di plugin MOTD) atau menaruhnya langsung di server.properties / velocity.toml, paket JSON status bisa gagal dibaca client. Uji dengan mengganti MOTD sementara menjadi teks polos: motd=Test Server TRPL.

Plugin pengatur ping/protokol error: Error yang menyebut ServerListPingEvent, ProxyPingEvent, atau StatusOutServerInfo menandakan bentrok atau bug di plugin MOTD (mis. MiniMOTD, ServerListPlus), ProtocolLib, atau ViaVersion yang tidak cocok dengan versi server. Nonaktifkan sementara plugin MOTD atau perbarui plugin tersebut.

File server-icon.png tidak valid: Pastikan ikon di folder utama server berukuran tepat 64×64 piksel dan benar-benar format PNG (bukan JPG/WEBP yang diganti ekstensi). Untuk uji cepat, ganti nama file menjadi server-icon.png.bak lalu restart server.
Verifikasi: Saat tombol Refresh ditekan, tidak ada error baru di Console dan MOTD teks polos tampil normal di daftar server.

4. Uji Jalur Jaringan, Domain/SRV Record, dan Proxy/Tunnel
Jika memakai domain khusus, SRV record (_minecraft._tcp), Cloudflare, playit.gg, atau proxy Velocity, paket Status Ping kadang terputus/timeout atau tertahan filter bot sebelum sampai ke server sementara koneksi Login tetap lolos.

Klik tombol Add Server dan buat satu entri uji sementara memakai IP:Port langsung (bukan domain), misalnya IP publik/lokal/Tailscale server ditambah :25565.   
image_454e63.png

Jika memakai Velocity, cek juga pengaturan ping-passthrough di velocity.toml (misal "DISABLED", "DESCRIPTION", atau "ALL"). Jika server backend tidak merespons atau salah arah saat mode "ALL"/"DESCRIPTION", ping ke proxy akan gagal tampil.

Pastikan firewall/tunnel tidak memblokir koneksi ping singkat atau memicu timeout terlalu cepat.
Verifikasi: Jika entri dengan IP:Port langsung berhasil memunculkan MOTD sedangkan entri domain tetap Can't connect to server, berarti masalah berada pada konfigurasi DNS/SRV record atau layanan tunnel yang digunakan.   
image_454e63.png

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 76 dari 151
FILE-INI          : part_076_dari_151.md
KATA-GLOBAL       : #303,625 s.d. #308,222 dari 650,101 kata
SHA256-ISI        : fe782172bef7
ID-KELUAR         : [BATAS-076]  --> cocokkan dengan ID-MASUK di awal part_077_dari_151.md
BERLANJUT-KE      : part_077_dari_151.md (dimulai di kata global #308,223)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... to server, berarti masalah berada pada konfigurasi DNS/SRV record atau layanan tunnel yang digunakan. image_454e63.png"
AWAL-BAGIAN-BARU  : "5. Pastikan Sumber Masalah (Server vs Client) Buka situs pengecek status server Minecraft (misalnya mcsrvstat.us ..."
=============================================================== -->
