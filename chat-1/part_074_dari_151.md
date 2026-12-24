<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 74 dari 151
FILE-INI          : part_074_dari_151.md
KATA-GLOBAL       : #294,430 s.d. #299,029 dari 650,101 kata (4,600 kata)
SHA256-ISI        : 938dcb92cf9d
ID-MASUK          : [BATAS-073]  <-- cocokkan dengan ID-KELUAR di akhir part_073_dari_151.md
TERSAMBUNG-DARI   : part_073_dari_151.md (berakhir di kata global #294,429)
AKHIR-BAGIAN-LALU : "... → ")} {orderedActiveProviders.length > 4 ? ` (+${orderedActiveProviders.length - 4})` : ""} </span> </p> </div>"
AWAL-BAGIAN-INI   : "{/* Pojok Kanan: Tombol Titik Tiga (⋮) Menu, Prioritas Provider & Tema */} <div ref={menuRef} ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
          {/* Pojok Kanan: Tombol Titik Tiga (⋮) Menu, Prioritas Provider & Tema */}
          <div ref={menuRef} className="relative shrink-0 z-50">
            <button
              type="button"
              onClick={() => setMenuOpen((prev) => !prev)}
              aria-label="Menu & Pengaturan"
              style={{
                backgroundColor: menuOpen ? "var(--accent-soft)" : "var(--bg-subtle)",
                borderColor: menuOpen ? "var(--accent-from)" : "var(--border-main)",
                color: "var(--text-main)",
              }}
              className="w-11 h-11 rounded-2xl border flex items-center justify-center shadow-xs hover:opacity-90 transition"
            >
              <svg className="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                <path d="M10 6a1.75 1.75 0 110-3.5 1.75 1.75 0 010 3.5zm0 5.75a1.75 1.75 0 110-3.5 1.75 1.75 0 010 3.5zm0 5.75a1.75 1.75 0 110-3.5 1.75 1.75 0 010 3.5z" />
              </svg>
            </button>

            {menuOpen && (
              <div
                style={{
                  backgroundColor: "var(--bg-card)",
                  borderColor: "var(--border-main)",
                  color: "var(--text-main)",
                }}
                className="absolute right-0 mt-2.5 w-80 md:w-[410px] max-h-[82vh] overflow-y-auto rounded-3xl border-2 shadow-2xl p-4 space-y-4 z-50"
              >
                {/* Menu Navigasi Mode */}
                {!initialSnapshot && (
                  <div className="space-y-1.5">
                    <div style={{ color: "var(--text-muted)" }} className="text-[11px] font-bold uppercase tracking-wider">
                      Menu Mode Alat
                    </div>
                    <div className="grid grid-cols-2 gap-2">
                      <button
                        type="button"
                        onClick={() => {
                          setMode("upload");
                          setMenuOpen(false);
                        }}
                        style={
                          mode === "upload"
                            ? { background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))", color: "#ffffff" }
                            : { backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-main)" }
                        }
                        className="px-3 py-2 text-xs font-bold rounded-xl border text-center transition"
                      >
                        📦 Upload Arsip
                      </button>
                      <button
                        type="button"
                        onClick={() => {
                          setMode("search");
                          setMenuOpen(false);
                        }}
                        style={
                          mode === "search"
                            ? { background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))", color: "#ffffff" }
                            : { backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-main)" }
                        }
                        className="px-3 py-2 text-xs font-bold rounded-xl border text-center transition"
                      >
                        🔎 Search Katalog
                      </button>
                    </div>
                  </div>
                )}

                {/* Sumber & Prioritas Provider (Multi-pilih + Urutan dari Atas ke Bawah) */}
                <div style={{ borderColor: "var(--border-main)" }} className="border-t pt-3 space-y-2">
                  <div className="flex items-center justify-between gap-2">
                    <div style={{ color: "var(--text-muted)" }} className="text-[11px] font-bold uppercase tracking-wider">
                      🌐 Sumber & Prioritas Provider ({orderedActiveProviders.length}/7)
                    </div>
                    <div className="flex items-center gap-1.5">
                      <button
                        type="button"
                        onClick={selectAllProviders}
                        style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)", borderColor: "var(--border-main)" }}
                        className="px-2 py-0.5 text-[10px] font-bold rounded-lg border"
                      >
                        Pilih Semua
                      </button>
                      <button
                        type="button"
                        onClick={resetProviderPriority}
                        style={{ backgroundColor: "var(--bg-subtle)", color: "var(--text-muted)", borderColor: "var(--border-main)" }}
                        className="px-2 py-0.5 text-[10px] font-semibold rounded-lg border"
                      >
                        Reset
                      </button>
                    </div>
                  </div>
                  <p style={{ color: "var(--text-muted)" }} className="text-[11px] leading-snug">
                    Unduhan otomatis memilih 1 file dari prioritas teratas yang tersedia.
                  </p>

                  <div className="space-y-1.5">
                    {providerOrder.map((pid, idx) => {
                      const meta = PROVIDER_META[pid];
                      const checked = enabledProviders.includes(pid);
                      return (
                        <div
                          key={pid}
                          style={{
                            backgroundColor: checked ? "var(--bg-subtle)" : "var(--bg-input)",
                            borderColor: checked ? "var(--border-main)" : "var(--border-main)",
                            opacity: checked ? 1 : 0.65,
                          }}
                          className="flex items-center justify-between gap-2 px-2.5 py-1.5 rounded-xl border text-xs"
                        >
                          <label className="flex items-center gap-2 cursor-pointer min-w-0 flex-1">
                            <input
                              type="checkbox"
                              checked={checked}
                              onChange={() => toggleProviderEnabled(pid)}
                              className="rounded w-3.5 h-3.5 shrink-0"
                            />
                            <span
                              style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)" }}
                              className="px-1.5 py-0.5 rounded-md text-[10px] font-extrabold shrink-0"
                            >
                              #{idx + 1}
                            </span>
                            <div className="truncate">
                              <span className="font-bold">{meta?.label || pid}</span>
                              <span style={{ color: "var(--text-muted)" }} className="text-[10px] ml-1.5">
                                ({meta?.domain})
                              </span>
                            </div>
                          </label>
                          <div className="flex items-center gap-1 shrink-0">
                            <button
                              type="button"
                              onClick={() => moveProviderPriority(idx, -1)}
                              disabled={idx === 0}
                              title="Naikkan Prioritas"
                              style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
                              className="w-6 h-6 rounded-lg border text-[11px] font-bold disabled:opacity-30"
                            >
                              ↑
                            </button>
                            <button
                              type="button"
                              onClick={() => moveProviderPriority(idx, 1)}
                              disabled={idx === providerOrder.length - 1}
                              title="Turunkan Prioritas"
                              style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
                              className="w-6 h-6 rounded-lg border text-[11px] font-bold disabled:opacity-30"
                            >
                              ↓
                            </button>
                          </div>
                        </div>
                      );
                    })}
                  </div>
                </div>

                {/* Pengaturan Pemindaian & Salju */}
                <div style={{ borderColor: "var(--border-main)" }} className="border-t pt-3 space-y-2.5">
                  <div style={{ color: "var(--text-muted)" }} className="text-[11px] font-bold uppercase tracking-wider">
                    Pengaturan
                  </div>

                  <label className="flex items-center justify-between text-xs font-semibold cursor-pointer">
                    <span>Hanya Rilis Stabil (Saring Alpha/Beta)</span>
                    <input
                      type="checkbox"
                      checked={stableOnly}
                      onChange={(e) => setStableOnly(e.target.checked)}
                      className="rounded w-4 h-4"
                    />
                  </label>

                  {currentTheme.isChristmas && (
                    <div className="flex items-center justify-between text-xs font-semibold">
                      <span>❄️ Efek Hujan Salju Natal</span>
                      <button
                        type="button"
                        onClick={toggleSnow}
                        style={{
                          backgroundColor: snowEnabled ? "#0284c7" : "var(--bg-subtle)",
                          color: snowEnabled ? "#ffffff" : "var(--text-main)",
                          borderColor: "var(--border-main)",
                        }}
                        className="px-3 py-1 rounded-lg border font-bold text-[11px]"
                      >
                        {snowEnabled ? "Aktif (ON)" : "Mati (OFF)"}
                      </button>
                    </div>
                  )}
                </div>

                {/* Pilihan 14 Tema UI */}
                <div style={{ borderColor: "var(--border-main)" }} className="border-t pt-3 space-y-2.5">
                  <div style={{ color: "var(--text-muted)" }} className="text-[11px] font-bold uppercase tracking-wider">
                    🎨 Pilih Tema Tampilan
                  </div>

                  <div className="grid grid-cols-2 gap-1.5">
                    {[
                      { key: "cuties", label: "🌸 Cuties (4)" },
                      { key: "simple", label: "✨ Simple (4)" },
                      { key: "dingin", label: "❄️ Dingin (4)" },
                      { key: "natal", label: "🎄 Natal (2)" },
                    ].map((cat) => (
                      <button
                        key={cat.key}
                        type="button"
                        onClick={() => setThemeCat(cat.key as ThemeCategory)}
                        style={
                          themeCat === cat.key
                            ? { background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))", color: "#ffffff" }
                            : { backgroundColor: "var(--bg-subtle)", color: "var(--text-main)", borderColor: "var(--border-main)" }
                        }
                        className="px-2.5 py-1.5 text-xs font-semibold rounded-xl border transition"
                      >
                        {cat.label}
                      </button>
                    ))}
                  </div>

                  <div className="grid grid-cols-2 gap-1.5 pt-1">
                    {categoryThemes.map((t) => {
                      const active = t.id === themeId;
                      return (
                        <button
                          key={t.id}
                          type="button"
                          onClick={() => selectTheme(t)}
                          style={
                            active
                              ? {
                                  backgroundColor: "var(--accent-soft)",
                                  color: "var(--accent-text)",
                                  borderColor: "var(--accent-from)",
                                }
                              : {
                                  backgroundColor: "var(--bg-input)",
                                  color: "var(--text-muted)",
                                  borderColor: "var(--border-main)",
                                }
                          }
                          className="px-2.5 py-2 text-xs font-semibold rounded-xl border transition flex items-center gap-1.5 text-left"
                        >
                          <span>{t.emoji}</span>
                          <span className="truncate">{t.name}</span>
                        </button>
                      );
                    })}
                  </div>
                </div>
              </div>
            )}
          </div>
        </header>

        {errorMsg && (
          <div className="relative z-10 p-4 rounded-2xl bg-rose-500/15 border border-rose-500/40 text-rose-500 text-sm flex items-start gap-2.5">
            <span className="text-base">⚠️</span>
            <span>{errorMsg}</span>
          </div>
        )}

        {/* Mode Upload */}
        {!initialSnapshot && mode === "upload" && (
          <form
            onSubmit={handleUploadScan}
            style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
            className="relative z-10 border rounded-3xl p-6 shadow-lg space-y-5"
          >
            {/* 1. Kotak Persegi Panjang Besar Upload File */}
            <div>
              <label style={{ color: "var(--accent-text)" }} className="block text-xs font-bold uppercase tracking-wider mb-2">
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
                style={{
                  backgroundColor: dragActive ? "var(--accent-soft)" : "var(--bg-subtle)",
                  borderColor: file || dragActive ? "var(--accent-from)" : "var(--border-main)",
                }}
                className="w-full h-[160px] rounded-2xl border-2 border-dashed transition-colors duration-200 cursor-pointer flex flex-col items-center justify-center p-6 text-center"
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
                    <div
                      style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
                      className="w-12 h-12 mx-auto rounded-2xl border shadow-xs flex items-center justify-center text-2xl"
                    >
                      {currentTheme.isChristmas ? "🎁" : "🎀"}
                    </div>
                    <div className="text-base font-bold truncate max-w-md">{file.name}</div>
                    <div
                      style={{ backgroundColor: "var(--bg-card)", color: "var(--accent-text)", borderColor: "var(--border-main)" }}
                      className="inline-flex items-center gap-2 text-xs px-3 py-1 rounded-full border"
                    >
                      <span>{(file.size / (1024 * 1024)).toFixed(2)} MB</span>
                      <span>•</span>
                      <span className="underline font-semibold">Klik untuk ganti file</span>
                    </div>
                  </div>
                ) : (
                  <div className="space-y-2">
                    <div
                      style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
                      className="w-12 h-12 mx-auto rounded-2xl border shadow-xs flex items-center justify-center text-2xl"
                    >
                      {currentTheme.isChristmas ? "🎄" : "☁️"}
                    </div>
                    <div className="text-sm md:text-base font-bold">
                      Klik atau seret & lepas file <span style={{ color: "var(--accent-text)" }}>.zip / .rar</span> ke kotak ini
                    </div>
                    <p style={{ color: "var(--text-muted)" }} className="text-xs">
                      Mendukung folder <span className="font-mono">mods/</span> client maupun folder <span className="font-mono">plugins/</span> server
                    </p>
                  </div>
                )}
              </div>
            </div>

            {/* 2. Target Platform -> 3. Versi Loader/Server <-> 4. Versi Minecraft */}
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4 items-start">
              <div>
                <div className="h-6 flex items-center justify-between mb-1.5">
                  <label className="text-xs font-bold">2. Target Platform / File Server</label>
                </div>
                <select
                  value={uploadPlatform}
                  onChange={(e) => handlePlatformChange(e.target.value)}
                  style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                  className="w-full h-11 px-3.5 text-sm border rounded-xl font-medium focus:outline-none transition-colors duration-200"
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

              <div>
                <div className="h-6 flex items-center justify-between mb-1.5">
                  <label className="text-xs font-bold">3. Versi Mod Loader / Server</label>
                  <span style={{ color: "var(--accent-text)" }} className="text-[11px] font-semibold flex items-center gap-1">
                    {loadingLoaderOpts ? (
                      <>
                        <span className="inline-block w-3 h-3 border-2 border-current border-t-transparent rounded-full animate-spin" />
                        <span>Memuat...</span>
                      </>
                    ) : uploadPlatform !== "auto" ? (
                      `${filteredLoaderOptions.length} versi`
                    ) : (
                      ""
                    )}
                  </span>
                </div>

                {uploadPlatform === "auto" ? (
                  <select
                    value="auto"
                    disabled
                    style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-muted)" }}
                    className="w-full h-11 px-3.5 text-sm border rounded-xl transition-colors duration-200"
                  >
                    <option value="auto">Otomatis (Ikuti Platform Arsip)</option>
                  </select>
                ) : (
                  <select
                    value={selectedLoaderVer}
                    onChange={(e) => handleLoaderVersionChange(e.target.value)}
                    disabled={loadingLoaderOpts}
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full h-11 px-3.5 text-sm border rounded-xl font-medium focus:outline-none transition-colors duration-200"
                  >
                    <option value="">
                      {loadingLoaderOpts
                        ? "Memuat versi..."
                        : `-- Pilih Versi ${uploadPlatform.toUpperCase()} --`}
                    </option>
                    {filteredLoaderOptions.map((opt) => (
                      <option key={opt.id} value={opt.id}>
                        {opt.label}
                      </option>
                    ))}
                  </select>
                )}

                <div
                  className={`overflow-hidden transition-all duration-200 ${
                    uploadPlatform !== "auto" ? "max-h-10 opacity-100 mt-2" : "max-h-0 opacity-0 mt-0"
                  }`}
                >
                  <div className="flex items-center gap-1">
                    {(
                      [
                        { key: "all", label: "Semua" },
                        { key: "release", label: "Release" },
                        { key: "beta", label: "Beta" },
                        { key: "alpha", label: "Alpha" },
                      ] as { key: LoaderChannelFilter; label: string }[]
                    ).map((ch) => {
                      const active = loaderChannel === ch.key;
                      return (
                        <button
                          key={ch.key}
                          type="button"
                          onClick={() => handleLoaderChannelChange(ch.key)}
                          style={
                            active
                              ? { background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))", color: "#ffffff" }
                              : { backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-muted)" }
                          }
                          className="flex-1 py-1 text-[11px] font-bold rounded-lg border transition-colors"
                        >
                          {ch.label}
                        </button>
                      );
                    })}
                  </div>
                </div>
              </div>

              <div>
                <div className="h-6 flex items-center justify-between mb-1.5">
                  <label className="text-xs font-bold">4. Versi Minecraft</label>
                  <span style={{ color: "var(--accent-text)" }} className="text-[11px] font-semibold">
                    {uploadPlatform !== "auto" && !loadingLoaderOpts ? `${filteredMcOptions.length} kompatibel` : ""}
                  </span>
                </div>
                {uploadPlatform === "auto" ? (
                  <select
                    value={uploadMc}
                    onChange={(e) => setUploadMc(e.target.value)}
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full h-11 px-3.5 text-sm border rounded-xl font-medium focus:outline-none transition-colors duration-200"
                  >
                    <option value="auto">Otomatis (Deteksi Mayoritas Arsip)</option>
                    {mcVersions.map((v) => (
                      <option key={v} value={v}>Minecraft {v}</option>
                    ))}
                  </select>
                ) : (
                  <select
                    value={uploadMc}
                    onChange={(e) => handleMinecraftVersionChange(e.target.value)}
                    disabled={loadingLoaderOpts}
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full h-11 px-3.5 text-sm border rounded-xl font-medium focus:outline-none transition-colors duration-200"
                  >
                    <option value="">
                      {loadingLoaderOpts ? "Memuat versi..." : "-- Pilih Versi Minecraft --"}
                    </option>
                    {filteredMcOptions.map((v) => (
                      <option key={v} value={v}>
                        Minecraft {v}
                      </option>
                    ))}
                  </select>
                )}
              </div>
            </div>

            <div style={{ borderColor: "var(--border-main)" }} className="flex flex-wrap items-center justify-between gap-3 pt-3 border-t">
              <div className="flex items-center gap-3 text-xs">
                {uploadPlatform !== "auto" && (selectedLoaderVer || uploadMc || loaderChannel !== "all") ? (
                  <button
                    type="button"
                    onClick={resetPlatformVersionFilters}
                    style={{ color: "var(--accent-text)" }}
                    className="font-bold underline"
                  >
                    🔄 Reset Filter Versi
                  </button>
                ) : (
                  <span style={{ color: "var(--text-muted)" }}>
                    Pilih provider & urutan prioritas melalui menu <strong>⋮</strong> di pojok kanan atas
                  </span>
                )}
              </div>

              <button
                type="submit"
                disabled={isBusy || !file}
                style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                className="px-6 py-2.5 rounded-2xl hover:opacity-95 disabled:opacity-45 text-white text-sm font-bold shadow-md transition-opacity"
              >
                {loadingPhase === "uploading"
                  ? `Mengunggah (${uploadPercent}%)...`
                  : loadingPhase === "scanning"
                  ? "Memindai..."
                  : `${currentTheme.isChristmas ? "🎄" : "🌸"} Scan & Cek Pembaruan`}
              </button>
            </div>
          </form>
        )}

        {/* Mode Search Mandiri (Mengikuti Pilihan & Prioritas Provider di Menu ⋮) */}
        {!initialSnapshot && mode === "search" && (
          <div
            style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
            className="relative z-10 border rounded-3xl p-6 shadow-lg space-y-4"
          >
            <div className="flex flex-wrap items-center justify-between gap-2 text-xs">
              <span style={{ color: "var(--text-muted)" }}>
                Mencari pada <strong>{orderedActiveProviders.length} provider aktif</strong> sesuai prioritas (atur di menu <strong>⋮</strong>)
              </span>
              <button
                type="button"
                onClick={() => setMenuOpen(true)}
                style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)", borderColor: "var(--border-main)" }}
                className="px-3 py-1 rounded-xl border font-bold"
              >
                ⚙️ Atur Sumber Provider
              </button>
            </div>

            <form onSubmit={handleCatalogSearch} className="grid grid-cols-1 md:grid-cols-5 gap-3">
              <div>
                <label className="block text-xs font-bold mb-1">Tipe Konten</label>
                <select
                  value={searchType}
                  onChange={(e) => {
                    const t = e.target.value;
                    setSearchType(t);
                    setSearchResults([]);
                    setHasSearched(false);
                    if (t === "plugin") setSearchLoader("paper");
                    else if (t === "mod") setSearchLoader("fabric");
                    else setSearchLoader("all");
                  }}
                  style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                  className="w-full h-11 px-3 text-sm border rounded-xl"
                >
                  <option value="mod">Mod</option>
                  <option value="plugin">Plugin Server</option>
                  <option value="shader">Shader</option>
                  <option value="resourcepack">Resource Pack</option>
                </select>
              </div>
              <div>
                <label className="block text-xs font-bold mb-1">Versi Minecraft</label>
                <select
                  value={searchMc}
                  onChange={(e) => setSearchMc(e.target.value)}
                  style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                  className="w-full h-11 px-3 text-sm border rounded-xl"
                >
                  {mcVersions.map((v) => (
                    <option key={v} value={v}>{v}</option>
                  ))}
                </select>
              </div>
              <div>
                <label className="block text-xs font-bold mb-1">
                  {searchType === "shader" ? "Shader Loader" : searchType === "resourcepack" ? "Kompatibilitas" : "Loader / Platform"}
                </label>
                {searchType === "shader" ? (
                  <select
                    value={searchLoader}
                    onChange={(e) => setSearchLoader(e.target.value)}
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

        {/* Loading Simpel */}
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

        {/* Hasil Scan & Tombol 1-Click Download (1 File per Mod dari 1 Sumber Prioritas) */}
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

            {/* Tabel Hasil dengan Pilihan Sumber per Mod/Plugin */}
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

                              {/* Lencana Interaktif Semua Provider yang Menyediakan Mod/Plugin Ini */}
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
Verifikasi: Kedua berkas (scanner.ts dan PackWorkspace.tsx) tersimpan tanpa error.

4. Rebuild Container Docker & Verifikasi
Jalankan perintah berikut untuk membangun ulang container Docker dan memastikan layanan aktif:

Bash
cd /opt/mc-pack-updater && docker compose up -d --build && docker compose ps
Verifikasi: Kedua container (backend dan frontend) berstatus Up. Muat ulang [https://mcupdater.evdev.my.id](https://mcupdater.evdev.my.id) dengan Ctrl+F5:

Klik menu ⋮ di pojok kanan atas untuk mencentang sumber provider (Modrinth #1 hingga GitHub #7), memakai tombol Pilih Semua, atau menggeser urutan prioritas ↑ / ↓.

Pada hasil Upload Arsip maupun Search Katalog, setiap mod/plugin menampilkan lencana Diambil dari / Sumber tersedia yang dapat diklik untuk memilih dari provider mana file tunggal akan diunduh ke dalam paket .zip.

File "<stdin>", line 78, in <module>

AssertionError: Blok /api/search tidak ditemukan di main.py

Error in sys.excepthook:

Traceback (most recent call last):

File "/usr/lib/python3/dist-packages/apport_python_hook.py", line 238, in partial_apport_excepthook

return apport_excepthook(binary, exc_type, exc_obj, exc_tb)

File "/usr/lib/python3/dist-packages/apport_python_hook.py", line 122, in apport_excepthook

report["ExecutableTimestamp"] = str(int(os.stat(binary).st_mtime))

~~~~~~~^^^^^^^^

FileNotFoundError: [Errno 2] No such file or directory: '/opt/mc-pack-updater/-'



Original exception was:

Traceback (most recent call last):

File "<stdin>", line 78, in <module>

AssertionError: Blok /api/search tidak ditemukan di main.py

evankece325@evknz:/opt/mc-pack-updater$

Error AssertionError: Blok /api/search tidak ditemukan di main.py terjadi karena format penulisan fungsi route @app.get("/api/search") di dalam main.py sedikit berbeda dari pencocokan string persis pada skrip sebelumnya (sementara providers.py pada langkah sebelumnya sudah berhasil tersimpan).

Jalankan langkah berikut untuk memperbarui main.py menggunakan pencocokan pola fleksibel, diikuti pembaruan frontend dan build ulang Docker:

1. Perbarui main.py dengan Pencocokan Fleksibel
Jalankan perintah berikut di terminal server Ubuntu untuk memperbarui /opt/mc-pack-updater/backend/app/main.py:

Bash
sudo python3 - <<'PY'
from pathlib import Path
import re

p = Path("/opt/mc-pack-updater/backend/app/main.py")
txt = p.read_text()

# 1. Pastikan ALL_PROVIDERS & DEFAULT_PROVIDER_PRIORITY di-import
if "DEFAULT_PROVIDER_PRIORITY" not in txt:
    txt = re.sub(
        r"(from \.services\.providers import (?:\([\s\S]*?\)|[^\n]+))",
        r"\1\nfrom .services.providers import ALL_PROVIDERS, DEFAULT_PROVIDER_PRIORITY",
        txt,
        count=1,
    )

# 2. Tambahkan field sources pada PackItem jika ada di main.py / schemas.py / models.py
for cand in [
    p,
    Path("/opt/mc-pack-updater/backend/app/schemas.py"),
    Path("/opt/mc-pack-updater/backend/app/models.py"),
]:
    if cand.exists():
        stxt = cand.read_text()
        if "class PackItem" in stxt and "sources:" not in stxt:
            stxt = re.sub(
                r"(stored_fallback_path\s*:\s*[^\n]+)",
                r"\1\n    sources: list[dict] = []",
                stxt,
                count=1,
            )
            cand.write_text(stxt)

# 3. Perbarui /api/meta agar menyertakan providers & default_priority
if '"default_priority"' not in txt:
    if '"providers": ALL_PROVIDERS,' in txt:
        txt = txt.replace(
            '"providers": ALL_PROVIDERS,',
            '"providers": ALL_PROVIDERS,\n        "default_priority": DEFAULT_PROVIDER_PRIORITY,',
            1,
        )
    else:
        txt = re.sub(
            r'("server_platforms"\s*:\s*\[[^\]]+\],?)',
            r'\1\n        "providers": ALL_PROVIDERS,\n        "default_priority": DEFAULT_PROVIDER_PRIORITY,',
            txt,
            count=1,
        )

# 4. Tambahkan parameter enabled_providers pada endpoint upload & complete
if "enabled_providers" not in txt:
    txt = re.sub(
        r"(stable_only\s*:\s*bool\s*=\s*Form\(True\)\s*,?)",
        r'stable_only: bool = Form(True),\n    enabled_providers: str = Form(""),',
        txt,
    )
    txt = re.sub(
        r"resolve_uploaded_jars\(([\s\S]*?)\)",
        lambda m: (
            "resolve_uploaded_jars("
            + m.group(1).rstrip().rstrip(",")
            + ', enabled_providers=[x.strip() for x in enabled_providers.split(",") if x.strip()] if enabled_providers else None)'
        ),
        txt,
    )

# 5. Ganti blok @app.get("/api/search") secara utuh
new_search_block = '''@app.get("/api/search")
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
    items = await search_catalog(
        q, project_type, mc_version, loader, stable_only, provider, enabled_providers=prov_list
    )
    return {"items": items}
'''

txt, n_replaced = re.subn(
    r'@app\.get\(["\']/api/search["\']\)[\s\S]*?(?=\n@app\.|\nif __name__|\Z)',
    new_search_block,
    txt,
    count=1,
)
assert n_replaced == 1, "Route @app.get('/api/search') tidak ditemukan di main.py"

p.write_text(txt)
print("main.py berhasil diperbarui!")
PY
Verifikasi: Terminal menampilkan main.py berhasil diperbarui! tanpa error.

2. Perbarui Frontend (scanner.ts & PackWorkspace.tsx)
Jalankan perintah berikut untuk memperbarui antarmuka menu titik tiga (⋮) dengan pemilihan multi-provider, urutan prioritas #1–#7, serta pemilih sumber per mod/plugin:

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
  {
    id: "cutie-sakura",
    category: "cuties",
    name: "Sakura Milk",
    emoji: "🌸",
    isDark: false,
    vars: {
      "--bg-page": "linear-gradient(135deg, #fff0f6 0%, #fff7fa 50%, #ffffff 100%)",
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 74 dari 151
FILE-INI          : part_074_dari_151.md
KATA-GLOBAL       : #294,430 s.d. #299,029 dari 650,101 kata
SHA256-ISI        : 938dcb92cf9d
ID-KELUAR         : [BATAS-074]  --> cocokkan dengan ID-MASUK di awal part_075_dari_151.md
BERLANJUT-KE      : part_075_dari_151.md (dimulai di kata global #299,030)
ALASAN-POTONG     : batas maksimal (di dalam blok kode yang masih terbuka)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... Milk", emoji: "🌸", isDark: false, vars: { "--bg-page": "linear-gradient(135deg, #fff0f6 0%, #fff7fa 50%, #ffffff 100%)","
AWAL-BAGIAN-BARU  : ""--bg-card": "rgba(255, 255, 255, 0.96)", "--bg-subtle": "#fff5f9", "--bg-input": "#ffffff", "--border-main": "#fbcfe8", "--text-main": "#5b2142", "--text-muted": "#864d6d", ..."
=============================================================== -->
