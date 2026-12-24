<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 69 dari 151
FILE-INI          : part_069_dari_151.md
KATA-GLOBAL       : #274,215 s.d. #278,249 dari 650,101 kata (4,035 kata)
SHA256-ISI        : a976cf301fcf
ID-MASUK          : [BATAS-068]  <-- cocokkan dengan ID-KELUAR di akhir part_068_dari_151.md
TERSAMBUNG-DARI   : part_068_dari_151.md (berakhir di kata global #274,214)
AKHIR-BAGIAN-LALU : "... }); const data = await res.json(); if (data.url) setSharedUrl(data.url); } finally { setLoadingPhase("idle"); } };"
AWAL-BAGIAN-INI   : "const counts = useMemo(() => { return { all: items.length, update_available: items.filter((i) => i.status === ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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
              <span>• Auto-Updater</span>
            </div>
            <h1 className="text-2xl md:text-3xl font-extrabold tracking-tight">
              {initialSnapshot ? `Snapshot: ${initialSnapshot.title}` : "MC Mod & Plugin Auto-Updater"}
            </h1>
            <p style={{ color: "var(--text-muted)" }} className="text-sm">
              Pindai arsip <span className="font-mono font-semibold">.zip/.rar</span> atau cari katalog langsung, cek rilis kompatibel, dan unduh instan.
            </p>
          </div>

          {/* Pojok Kanan: Tombol Titik Tiga (⋮) Menu & Pengaturan */}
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
                className="absolute right-0 mt-2.5 w-80 md:w-96 rounded-3xl border-2 shadow-2xl p-4 space-y-4 z-50"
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
            {currentTheme.isChristmas && (
              <div className="flex items-center justify-between text-xs font-bold px-3.5 py-2 rounded-xl bg-red-600/10 border border-red-500/30">
                <span>🎄 Holiday Workshop • Siapkan Modpack & Plugin Liburanmu!</span>
                <span>🎁✨🔔</span>
              </div>
            )}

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
                    Pengaturan filter rilis & tema tersedia di menu <strong>⋮</strong> pojok kanan atas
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

        {/* Mode Search Mandiri (Mod, Plugin, Shader, Resource Pack) */}
        {!initialSnapshot && mode === "search" && (
          <div
            style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
            className="relative z-10 border rounded-3xl p-6 shadow-lg space-y-4"
          >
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
              <div style={{ borderColor: "var(--border-main)" }} className="border-t pt-4 space-y-2.5 max-h-96 overflow-y-auto">
                <p style={{ color: "var(--accent-text)" }} className="text-xs font-bold">
                  Hasil {searchType} kompatibel ({searchMc}):
                </p>
                {searchResults.map((sr) => (
                  <div
                    key={sr.project_id}
                    style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)" }}
                    className="flex items-center justify-between gap-3 p-3 rounded-2xl border"
                  >
                    <div className="flex items-center gap-3 min-w-0">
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
                    </div>
                  </div>
                ))}
              </div>
            )}

            {hasSearched && searchResults.length === 0 && !isBusy && (
              <div style={{ color: "var(--text-muted)" }} className="text-xs text-center py-4">
                Tidak ditemukan {searchType} yang cocok untuk Minecraft {searchMc}. Coba kata kunci lain atau pilih versi Minecraft populer seperti 1.21.4.
              </div>
            )}
          </div>
        )}

        {/* Loading Simpel (Upload Progress & Spinner Ringkas) */}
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

        {/* Hasil Scan & Tombol 1-Click Download */}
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
                              FILE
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
Verifikasi: Berkas PackWorkspace.tsx tersimpan tanpa pesan error.

3. Rebuild Container & Verifikasi
Jalankan perintah build ulang container Docker:

Bash
cd /opt/mc-pack-updater && docker compose up -d --build
Verifikasi: Setelah selesai (Started), buka [https://mcupdater.evdev.my.id](https://mcupdater.evdev.my.id) lalu tekan Ctrl+F5:

Klik ikon titik tiga (⋮) di pojok kanan atas: menu dropdown tampil utuh di atas kartu pencarian tanpa terpotong.

Pilih Search Katalog → Tipe Konten: Shader atau Resource Pack (misal pada versi 1.21.4) → klik Search: indikator loading simpel muncul dan daftar shader/resource pack tampil lengkap dengan tombol Download dan + Tambah ke Paket.

bisakah kamu menambahkan provider lagi?

https://modrinth.com/
https://www.curseforge.com/
https://www.spigotmc.org/
https://dev.bukkit.org/
https://hangar.papermc.io/
https://www.planetminecraft.com/
https://github.com/

Ketujuh provider (Modrinth, CurseForge, SpigotMC, BukkitDev, Hangar, PlanetMinecraft, dan GitHub) kini terintegrasi ke mesin pemindai arsip .jar maupun fitur Search Katalog.

Setiap provider bekerja dengan mekanisme berikut:

Modrinth (modrinth): Pencocokan hash SHA-1, resolusi dependensi wajib, pencarian katalog mod/plugin/shader/resource pack, dan unduhan langsung CDN.

CurseForge (curseforge) & BukkitDev (bukkitdev): Pencocokan fingerprint Murmur2 (jika CURSEFORGE_API_KEY diisi) serta pencarian publik katalog Mod, Bukkit Plugin (dev.bukkit.org), Shader, dan Resource Pack tanpa wajib API key.

SpigotMC (spigotmc): Pencarian resource dan pengecekan versi terbaru melalui Spiget API (api.spiget.org/v2) beserta tautan unduhan langsung maupun halaman resource.

Hangar (hangar): Pencarian katalog dan resolusi versi rilis resmi PaperMC untuk Paper, Purpur, Folia, dan Velocity.

GitHub (github): Ekstraksi otomatis tautan repositori [github.com/owner/repo](https://github.com/owner/repo) dari metadata .jar (fabric.mod.json, plugin.yml, mods.toml, pom.xml) untuk mengecek rilis .jar terbaru di GitHub Releases, sekaligus pencarian repositori di katalog.

PlanetMinecraft (planetminecraft): Pencarian katalog Mod, Resource Pack, Data Pack, dan Shader dari umpan publik PlanetMinecraft disertai tautan langsung ke halaman proyek.

1. Perbarui Pembaca Metadata Arsip (archive_reader.py)
Jalankan perintah berikut di terminal server Ubuntu untuk mengekstrak URL repositori GitHub secara otomatis dari setiap file .jar yang diunggah:

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/app/services/archive_reader.py
import hashlib
import io
import json
import os
import re
import shutil
import subprocess
import tempfile
import zipfile
from collections import Counter

try:
    import tomllib
except ImportError:
    import tomli as tomllib  # type: ignore

GITHUB_REPO_RE = re.compile(r"https?://(?:www\.)?github\.com/([A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+)", re.IGNORECASE)


def _extract_github_repo(text: str | None) -> str | None:
    if not text:
        return None
    m = GITHUB_REPO_RE.search(str(text))
    if not m:
        return None
    repo = m.group(1).rstrip("/")
    if repo.endswith(".git"):
        repo = repo[:-4]
    parts = repo.split("/")
    if len(parts) >= 2:
        return f"{parts[0]}/{parts[1]}"
    return None


def compute_curseforge_murmur2(data: bytes) -> int:
    """Menghitung fingerprint MurmurHash2 (seed=1, whitespace dihapus) standar CurseForge."""
    filtered = bytes(b for b in data if b not in (9, 10, 13, 32))
    length = len(filtered)
    seed = 1
    m = 0x5BD1E995
    r = 24
    h = (seed ^ length) & 0xFFFFFFFF

    idx = 0
    while length >= 4:
        k = (
            filtered[idx]
            | (filtered[idx + 1] << 8)
            | (filtered[idx + 2] << 16)
            | (filtered[idx + 3] << 24)
        ) & 0xFFFFFFFF
        k = (k * m) & 0xFFFFFFFF
        k ^= (k >> r) & 0xFFFFFFFF
        k = (k * m) & 0xFFFFFFFF

        h = (h * m) & 0xFFFFFFFF
        h ^= k

        idx += 4
        length -= 4

    if length == 3:
        h ^= (filtered[idx + 2] << 16) & 0xFFFFFFFF
    if length >= 2:
        h ^= (filtered[idx + 1] << 8) & 0xFFFFFFFF
    if length >= 1:
        h ^= filtered[idx] & 0xFFFFFFFF
        h = (h * m) & 0xFFFFFFFF

    h ^= (h >> 13) & 0xFFFFFFFF
    h = (h * m) & 0xFFFFFFFF
    h ^= (h >> 15) & 0xFFFFFFFF
    return h


def _parse_jar_metadata(jar_bytes: bytes, filename: str) -> dict:
    meta = {
        "name": re.sub(r"[-_]\d+.*$", "", os.path.splitext(filename)[0]).strip() or filename,
        "internal_id": None,
        "version": None,
        "loader": None,
        "mc_version": None,
        "environment": "universal",
        "github_repo": None,
    }
    try:
        with zipfile.ZipFile(io.BytesIO(jar_bytes)) as zf:
            names = set(zf.namelist())

            if "fabric.mod.json" in names:
                data = json.loads(zf.read("fabric.mod.json").decode("utf-8", errors="ignore"))
                meta["loader"] = "fabric"
                meta["internal_id"] = data.get("id")
                meta["name"] = data.get("name") or meta["internal_id"] or meta["name"]
                meta["version"] = data.get("version")
                env = str(data.get("environment", "*")).lower()
                if env == "client":
                    meta["environment"] = "client-only"
                elif env == "server":
                    meta["environment"] = "server-only"
                depends = data.get("depends") or {}
                mc_dep = depends.get("minecraft")
                if isinstance(mc_dep, list) and mc_dep:
                    mc_dep = mc_dep[0]
                if isinstance(mc_dep, str):
                    m = re.search(r"(\d+\.\d+(?:\.\d+)?)", mc_dep)
                    if m:
                        meta["mc_version"] = m.group(1)
                contact = data.get("contact") or {}
                meta["github_repo"] = (
                    _extract_github_repo(contact.get("sources"))
                    or _extract_github_repo(contact.get("homepage"))
                    or _extract_github_repo(contact.get("issues"))
                )

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 69 dari 151
FILE-INI          : part_069_dari_151.md
KATA-GLOBAL       : #274,215 s.d. #278,249 dari 650,101 kata
SHA256-ISI        : a976cf301fcf
ID-KELUAR         : [BATAS-069]  --> cocokkan dengan ID-MASUK di awal part_070_dari_151.md
BERLANJUT-KE      : part_070_dari_151.md (dimulai di kata global #278,250)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... m.group(1) contact = data.get("contact") or {} meta["github_repo"] = ( _extract_github_repo(contact.get("sources")) or _extract_github_repo(contact.get("homepage")) or _extract_github_repo(contact.get("issues")) )"
AWAL-BAGIAN-BARU  : "elif "quilt.mod.json" in names: data = json.loads(zf.read("quilt.mod.json").decode("utf-8", errors="ignore")) ql = data.get("quilt_loader") or {} md = ..."
=============================================================== -->
