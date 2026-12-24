<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 65 dari 151
FILE-INI          : part_065_dari_151.md
KATA-GLOBAL       : #257,666 s.d. #261,771 dari 650,101 kata (4,106 kata)
SHA256-ISI        : 9e9c118a0010
ID-MASUK          : [BATAS-064]  <-- cocokkan dengan ID-KELUAR di akhir part_064_dari_151.md
TERSAMBUNG-DARI   : part_064_dari_151.md (berakhir di kata global #257,665)
AKHIR-BAGIAN-LALU : "... THEMES[0], [themeId] ); const selectTheme = (t: ThemeConfig) => { setThemeId(t.id); setThemeCat(t.category); localStorage.setItem("mcupdater_theme", t.id); };"
AWAL-BAGIAN-INI   : "const toggleSnow = () => { setSnowEnabled((prev) => { const next = !prev; localStorage.setItem("mcupdater_snow", String(next)); ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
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
          supported_mc_versions: mcVersions,
        },
      ]);
    } finally {
      setLoadingLoaderOpts(false);
    }
  };

  // Step 2: Platform dipilih -> muat daftar versi loader/server (maks 100 versi)
  const handlePlatformChange = async (newPlatform: string) => {
    setUploadPlatform(newPlatform);
    setSelectedLoaderVer("");
    setLoaderOptions([]);
    if (newPlatform === "auto") {
      setUploadMc("auto");
      return;
    }
    setUploadMc("");
    await loadPlatformVersions(newPlatform);
  };

  // Step 3 (Arah 1): Memilih Versi Loader/Server -> filter Versi Minecraft yang didukung
  const handleLoaderVersionChange = (verId: string) => {
    setSelectedLoaderVer(verId);
    if (!verId) return;
    const chosen = loaderOptions.find((o) => o.id === verId);
    const supported = chosen?.supported_mc_versions || [];
    if (supported.length > 0 && (!uploadMc || !supported.includes(uploadMc))) {
      setUploadMc(supported[0]);
    }
  };

  // Step 4 (Arah 2): Memilih Versi Minecraft terlebih dahulu -> filter Versi Loader yang mendukung MC tersebut
  const handleMinecraftVersionChange = async (newMc: string) => {
    setUploadMc(newMc);
    if (uploadPlatform === "auto") return;

    if (!newMc) {
      await loadPlatformVersions(uploadPlatform);
      return;
    }

    // Untuk Fabric & Quilt, ambil daftar loader resmi yang kompatibel dari Meta API
    if (uploadPlatform === "fabric" || uploadPlatform === "quilt") {
      await loadPlatformVersions(uploadPlatform, newMc);
    }

    // Jika versi loader yang sudah dipilih tidak mendukung MC baru, reset pilihan loader
    if (selectedLoaderVer) {
      const chosen = loaderOptions.find((o) => o.id === selectedLoaderVer);
      if (chosen && chosen.supported_mc_versions.length > 0 && !chosen.supported_mc_versions.includes(newMc)) {
        setSelectedLoaderVer("");
      }
    }
  };

  const resetPlatformVersionFilters = async () => {
    setSelectedLoaderVer("");
    if (uploadPlatform === "auto") {
      setUploadMc("auto");
    } else {
      setUploadMc("");
      await loadPlatformVersions(uploadPlatform);
    }
  };

  // Daftar opsi Loader yang terfilter apabila Versi Minecraft sudah dipilih
  const filteredLoaderOptions = useMemo(() => {
    if (uploadPlatform === "auto") return [];
    if (!uploadMc) return loaderOptions;
    return loaderOptions.filter(
      (opt) => opt.supported_mc_versions.length === 0 || opt.supported_mc_versions.includes(uploadMc)
    );
  }, [uploadPlatform, uploadMc, loaderOptions]);

  // Daftar opsi Minecraft yang terfilter apabila Versi Loader sudah dipilih
  const filteredMcOptions = useMemo(() => {
    if (uploadPlatform === "auto") return mcVersions;
    if (!selectedLoaderVer) {
      // Kumpulkan seluruh MC versions yang didukung oleh loaderOptions platform ini
      const union = new Set<string>();
      loaderOptions.forEach((o) => o.supported_mc_versions.forEach((v) => union.add(v)));
      if (union.size > 0) {
        return mcVersions.filter((v) => union.has(v));
      }
      return mcVersions;
    }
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
    setLoading(true);
    setErrorMsg("");
    try {
      let effectiveMc = uploadMc || "auto";
      if (uploadPlatform !== "auto" && !uploadMc && selectedLoaderVer) {
        const chosen = loaderOptions.find((o) => o.id === selectedLoaderVer);
        if (chosen?.supported_mc_versions?.length) {
          effectiveMc = chosen.supported_mc_versions[0];
        }
      }

      const form = new FormData();
      form.append("file", file);
      form.append("target_mc_version", effectiveMc);
      form.append("target_platform", uploadPlatform);
      form.append("loader_version", selectedLoaderVer || "auto");
      form.append("stable_only", String(stableOnly));

      const res = await fetch("/api/scan/upload", { method: "POST", body: form });
      const rawText = await res.text();
      let data: any;
      try {
        data = JSON.parse(rawText);
      } catch {
        throw new Error(`Server mengembalikan respons non-JSON (HTTP ${res.status}).`);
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
      {/* Efek Hujan Salju (Aktif pada Tema Spesial Natal & Dapat Dimatikan) */}
      {currentTheme.isChristmas && snowEnabled && (
        <div className="pointer-events-none fixed inset-0 z-40 overflow-hidden" aria-hidden="true">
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

      {/* Ornamen Lampu Natal & Candy-Cane Bar saat Tema Spesial Natal Dipilih */}
      {currentTheme.isChristmas && (
        <div className="relative z-30">
          <div className="h-2.5 w-full candy-cane-bar shadow-sm" />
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

      <div className="relative z-10 max-w-6xl mx-auto px-4 py-6 space-y-5">
        {/* Theme Picker Bar (4 Cuties Feminim, 4 Simple, 4 Dingin, 2 Spesial Natal) */}
        <div
          style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
          className="backdrop-blur-md border rounded-2xl p-3.5 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-3"
        >
          <div className="flex flex-wrap items-center gap-1.5">
            <span style={{ color: "var(--text-muted)" }} className="text-xs font-bold mr-1">
              🎨 Tema UI:
            </span>
            {[
              { key: "cuties", label: "🌸 Cuties (4)" },
              { key: "simple", label: "✨ Simple (4)" },
              { key: "dingin", label: "❄️ Dingin (4)" },
              { key: "natal", label: "🎄 Spesial Natal (2)" },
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
                className="px-3 py-1 text-xs font-semibold rounded-full border border-transparent transition"
              >
                {cat.label}
              </button>
            ))}
          </div>

          <div className="flex flex-wrap items-center gap-1.5">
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
                  className={`px-3 py-1 text-xs font-semibold rounded-xl border transition flex items-center gap-1.5 ${
                    active ? "ring-2 ring-offset-1 ring-pink-300/60" : ""
                  }`}
                >
                  <span>{t.emoji}</span>
                  <span>{t.name}</span>
                </button>
              );
            })}

            {/* Tombol Matikan/Nyalakan Efek Salju khusus Tema Natal */}
            {currentTheme.isChristmas && (
              <button
                type="button"
                onClick={toggleSnow}
                style={{
                  backgroundColor: snowEnabled ? "#0284c7" : "var(--bg-subtle)",
                  color: snowEnabled ? "#ffffff" : "var(--text-main)",
                  borderColor: "var(--border-main)",
                }}
                className="ml-1 px-3 py-1 text-xs font-bold rounded-xl border shadow-xs transition flex items-center gap-1"
              >
                <span>❄️</span>
                <span>Salju: {snowEnabled ? "ON" : "OFF"}</span>
              </button>
            )}
          </div>
        </div>

        {/* Header Utama */}
        <header
          style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
          className="relative backdrop-blur-md border rounded-3xl p-6 shadow-lg flex flex-col md:flex-row md:items-center md:justify-between gap-4 overflow-hidden"
        >
          {currentTheme.isChristmas && (
            <>
              <div className="pointer-events-none absolute top-2 right-3 text-xl opacity-80 select-none">
                🎄🎁🔔
              </div>
              <div className="pointer-events-none absolute bottom-1.5 left-4 text-sm opacity-75 select-none">
                ❄️🦌⛄✨🕯️
              </div>
            </>
          )}

          <div className="space-y-1">
            <div
              style={{ backgroundColor: "var(--accent-soft)", color: "var(--accent-text)" }}
              className="inline-flex items-center gap-1.5 px-3 py-0.5 rounded-full text-xs font-bold"
            >
              <span>{currentTheme.isChristmas ? "🎅 Merry Christmas Edition" : `${currentTheme.emoji} ${currentTheme.name}`}</span>
              <span>• Auto-Updater</span>
            </div>
            <h1 className="text-2xl md:text-3xl font-extrabold tracking-tight">
              {initialSnapshot ? `Snapshot: ${initialSnapshot.title}` : "MC Mod & Plugin Auto-Updater"}
            </h1>
            <p style={{ color: "var(--text-muted)" }} className="text-sm">
              Pindai arsip <span className="font-mono font-semibold">.zip/.rar</span> atau cari katalog langsung, cek rilis kompatibel, dan unduh satuan maupun 1-Click Bundle.
            </p>
          </div>

          {!initialSnapshot && (
            <div
              style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)" }}
              className="inline-flex rounded-2xl p-1.5 border shrink-0"
            >
              <button
                type="button"
                onClick={() => setMode("upload")}
                style={
                  mode === "upload"
                    ? { background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))", color: "#ffffff" }
                    : { color: "var(--text-muted)" }
                }
                className="px-4 py-2 text-sm font-semibold rounded-xl transition"
              >
                📦 Upload Arsip
              </button>
              <button
                type="button"
                onClick={() => setMode("search")}
                style={
                  mode === "search"
                    ? { background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))", color: "#ffffff" }
                    : { color: "var(--text-muted)" }
                }
                className="px-4 py-2 text-sm font-semibold rounded-xl transition"
              >
                🔎 Search Katalog
              </button>
            </div>
          )}
        </header>

        {errorMsg && (
          <div className="p-4 rounded-2xl bg-rose-500/15 border border-rose-500/40 text-rose-500 text-sm flex items-start gap-2.5">
            <span className="text-base">⚠️</span>
            <span>{errorMsg}</span>
          </div>
        )}

        {/* Mode Upload dengan Kompatibilitas Dua Arah */}
        {!initialSnapshot && mode === "upload" && (
          <form
            onSubmit={handleUploadScan}
            style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
            className="relative backdrop-blur-md border rounded-3xl p-6 shadow-lg space-y-5"
          >
            {currentTheme.isChristmas && (
              <div className="flex items-center justify-between text-xs font-bold px-3 py-1.5 rounded-xl bg-red-600/10 border border-red-500/30">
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
                className="w-full min-h-[155px] rounded-2xl border-2 border-dashed transition-all cursor-pointer flex flex-col items-center justify-center p-6 text-center hover:opacity-95"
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
                    <div className="text-base font-bold">{file.name}</div>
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
                      Mendukung folder <span className="font-mono">mods/</span> client maupun folder <span className="font-mono">plugins/</span> server (Paper, Velocity, Fabric, NeoForge, dll.)
                    </p>
                  </div>
                )}
              </div>
            </div>

            {/* 2. Target Platform -> 3. Versi Loader/Server <-> 4. Versi Minecraft (Kompatibilitas Dua Arah) */}
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
              {/* STEP 2 */}
              <div>
                <label className="block text-xs font-bold mb-1.5">
                  2. Target Platform / File Server
                </label>
                <select
                  value={uploadPlatform}
                  onChange={(e) => handlePlatformChange(e.target.value)}
                  style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                  className="w-full px-3.5 py-2.5 text-sm border rounded-xl font-medium focus:outline-none"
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

              {/* STEP 3 */}
              <div>
                <label className="flex items-center justify-between text-xs font-bold mb-1.5">
                  <span>3. Versi Mod Loader / Server</span>
                  {uploadPlatform !== "auto" && (
                    <span style={{ color: "var(--accent-text)" }} className="text-[11px]">
                      {filteredLoaderOptions.length} versi
                    </span>
                  )}
                </label>
                {uploadPlatform === "auto" ? (
                  <select
                    value="auto"
                    disabled
                    style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-muted)" }}
                    className="w-full px-3.5 py-2.5 text-sm border rounded-xl"
                  >
                    <option value="auto">Otomatis (Ikuti Platform Arsip)</option>
                  </select>
                ) : (
                  <select
                    value={selectedLoaderVer}
                    onChange={(e) => handleLoaderVersionChange(e.target.value)}
                    disabled={loadingLoaderOpts}
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full px-3.5 py-2.5 text-sm border rounded-xl font-medium focus:outline-none"
                  >
                    <option value="">
                      {loadingLoaderOpts
                        ? "Memuat 100 versi terbaru..."
                        : `-- Pilih Versi ${uploadPlatform.toUpperCase()} (Opsional) --`}
                    </option>
                    {filteredLoaderOptions.map((opt) => (
                      <option key={opt.id} value={opt.id}>
                        {opt.label}
                      </option>
                    ))}
                  </select>
                )}
              </div>

              {/* STEP 4 */}
              <div>
                <label className="flex items-center justify-between text-xs font-bold mb-1.5">
                  <span>4. Versi Minecraft</span>
                  {uploadPlatform !== "auto" && (
                    <span style={{ color: "var(--accent-text)" }} className="text-[11px]">
                      {filteredMcOptions.length} kompatibel
                    </span>
                  )}
                </label>
                {uploadPlatform === "auto" ? (
                  <select
                    value={uploadMc}
                    onChange={(e) => setUploadMc(e.target.value)}
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full px-3.5 py-2.5 text-sm border rounded-xl font-medium focus:outline-none"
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
                    className="w-full px-3.5 py-2.5 text-sm border rounded-xl font-medium focus:outline-none"
                  >
                    <option value="">-- Pilih Versi Minecraft (atau Otomatis) --</option>
                    {filteredMcOptions.map((v) => (
                      <option key={v} value={v}>
                        Minecraft {v}
                      </option>
                    ))}
                  </select>
                )}
              </div>
            </div>

            {/* Info Filter Dua Arah & Tombol Reset */}
            {uploadPlatform !== "auto" && (selectedLoaderVer || uploadMc) && (
              <div
                style={{ backgroundColor: "var(--bg-subtle)", borderColor: "var(--border-main)", color: "var(--text-muted)" }}
                className="px-3.5 py-2 rounded-xl border text-xs flex flex-wrap items-center justify-between gap-2"
              >
                <span>
                  🔄 Filter aktif:{" "}
                  {selectedLoaderVer && (
                    <strong style={{ color: "var(--text-main)" }}>Loader {selectedLoaderVer}</strong>
                  )}
                  {selectedLoaderVer && uploadMc && " ↔ "}
                  {uploadMc && (
                    <strong style={{ color: "var(--text-main)" }}>Minecraft {uploadMc}</strong>
                  )}
                </span>
                <button
                  type="button"
                  onClick={resetPlatformVersionFilters}
                  style={{ color: "var(--accent-text)" }}
                  className="font-bold underline"
                >
                  Reset Filter Versi
                </button>
              </div>
            )}

            <div style={{ borderColor: "var(--border-main)" }} className="flex flex-wrap items-center justify-between gap-3 pt-3 border-t">
              <label style={{ color: "var(--text-muted)" }} className="inline-flex items-center gap-2 text-sm cursor-pointer">
                <input
                  type="checkbox"
                  checked={stableOnly}
                  onChange={(e) => setStableOnly(e.target.checked)}
                  className="rounded"
                />
                Hanya Rilis Stabil (Saring versi Alpha/Beta)
              </label>

              <button
                type="submit"
                disabled={loading || !file}
                style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                className="px-6 py-2.5 rounded-2xl hover:opacity-95 disabled:opacity-45 text-white text-sm font-bold shadow-md transition transform active:scale-95"
              >
                {loading ? "Sedang Memindai..." : `${currentTheme.isChristmas ? "🎄" : "🌸"} Scan & Cek Pembaruan`}
              </button>
            </div>
          </form>
        )}

        {/* Mode Search Mandiri */}
        {!initialSnapshot && mode === "search" && (
          <div
            style={{ backgroundColor: "var(--bg-card)", borderColor: "var(--border-main)" }}
            className="backdrop-blur-md border rounded-3xl p-6 shadow-lg space-y-4"
          >
            <form onSubmit={handleCatalogSearch} className="grid grid-cols-1 md:grid-cols-5 gap-3">
              <div>
                <label className="block text-xs font-bold mb-1">Tipe Konten</label>
                <select
                  value={searchType}
                  onChange={(e) => {
                    const t = e.target.value;
                    setSearchType(t);
                    if (t === "plugin") setSearchLoader("paper");
                    if (t === "mod") setSearchLoader("fabric");
                  }}
                  style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                  className="w-full px-3 py-2.5 text-sm border rounded-xl"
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
                  className="w-full px-3 py-2.5 text-sm border rounded-xl"
                >
                  {mcVersions.map((v) => (
                    <option key={v} value={v}>{v}</option>
                  ))}
                </select>
              </div>
              <div>
                <label className="block text-xs font-bold mb-1">Loader / Platform</label>
                <select
                  value={searchLoader}
                  onChange={(e) => setSearchLoader(e.target.value)}
                  disabled={searchType === "shader" || searchType === "resourcepack"}
                  style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                  className="w-full px-3 py-2.5 text-sm border rounded-xl disabled:opacity-50"
                >
                  {(searchType === "plugin" ? serverPlatforms : modLoaders).map((l) => (
                    <option key={l} value={l}>{l.toUpperCase()}</option>
                  ))}
                </select>
              </div>
              <div className="md:col-span-2">
                <label className="block text-xs font-bold mb-1">Kata Kunci Nama Mod / Plugin</label>
                <div className="flex gap-2">
                  <input
                    type="text"
                    value={searchQuery}
                    onChange={(e) => setSearchQuery(e.target.value)}
                    placeholder="Contoh: Sodium, EssentialsX, Iris..."
                    style={{ backgroundColor: "var(--bg-input)", borderColor: "var(--border-main)", color: "var(--text-main)" }}
                    className="w-full px-3.5 py-2.5 text-sm border rounded-xl"
                  />
                  <button
                    type="submit"
                    disabled={loading}
                    style={{ background: "linear-gradient(90deg, var(--accent-from), var(--accent-to))" }}
                    className="px-5 py-2.5 rounded-xl text-white text-sm font-bold shadow-xs"
                  >
                    {loading ? "..." : "Search"}
                  </button>
                </div>
              </div>
            </form>

            {searchResults.length > 0 && !loading && (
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

        {/* Animasi Loading Interaktif */}
        {loading && (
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
        {items.length > 0 && !loading && (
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

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 65 dari 151
FILE-INI          : part_065_dari_151.md
KATA-GLOBAL       : #257,666 s.d. #261,771 dari 650,101 kata
SHA256-ISI        : 9e9c118a0010
ID-KELUAR         : [BATAS-065]  --> cocokkan dengan ID-MASUK di awal part_066_dari_151.md
BERLANJUT-KE      : part_066_dari_151.md (dimulai di kata global #261,772)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... py-2.5 rounded-xl text-white text-sm font-bold shadow-xs" > 🔗 Buat Link Snapshot Publik </button> </div> )}"
AWAL-BAGIAN-BARU  : "{sharedUrl && ( <div className="p-4 rounded-2xl bg-emerald-500/15 border border-emerald-500/40 text-sm flex items-center justify-between"> <span> 🌸 ..."
=============================================================== -->
