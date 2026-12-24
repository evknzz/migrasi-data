<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 15 dari 151
FILE-INI          : part_015_dari_151.md
KATA-GLOBAL       : #56,212 s.d. #60,253 dari 650,101 kata (4,042 kata)
SHA256-ISI        : 9bc1417e3b55
ID-MASUK          : [BATAS-014]  <-- cocokkan dengan ID-KELUAR di akhir part_014_dari_151.md
TERSAMBUNG-DARI   : part_014_dari_151.md (berakhir di kata global #56,211)
AKHIR-BAGIAN-LALU : "... text-slate-500">Tidak ada container terdeteksi.</p>'; } catch (err) { document.getElementById("last-updated").textContent = "Koneksi API terputus"; } }"
AWAL-BAGIAN-INI   : "refreshStatus(); setInterval(refreshStatus, 5000); </script> </body> </html> Simpan berkas (Ctrl + O, Enter, Ctrl + X) ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
    refreshStatus();
    setInterval(refreshStatus, 5000);
  </script>
</body>
</html>
Simpan berkas (Ctrl + O, Enter, Ctrl + X) dan bangun ulang container:

Bash
docker compose up -d --build
Verifikasi: Buka [http://10.80.0.75:8090](http://10.80.0.75:8090), pastikan kartu Proxy TRPL dan TRPL Survival tampil berdampingan lengkap dengan TPS, CPU, RAM, dan Network, serta kotak Live Console Logs sudah hilang.

Bagian 3: Perbarui Kode HTML Homelab Gateway di Nginx Proxy Manager
Buka [http://10.80.0.75:81/settings](http://10.80.0.75:81/settings), pilih Default Site → Custom HTML, ganti isinya dengan kode HTML berikut yang menampilkan Proxy TRPL dan TRPL Survival berdampingan secara realtime, lalu klik Save:

HTML
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TRPL Homelab — Control Portal</title>
  <style>
    :root {
      --bg-base: #070b14;
      --bg-card: rgba(15, 23, 42, 0.72);
      --bg-card-hover: rgba(30, 41, 59, 0.85);
      --bg-sub: rgba(7, 11, 20, 0.65);
      --border-glass: rgba(148, 163, 184, 0.16);
      --border-glow: rgba(56, 189, 248, 0.45);
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --accent-blue: #38bdf8;
      --accent-emerald: #34d399;
      --accent-amber: #fbbf24;
      --accent-rose: #fb7185;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background-color: var(--bg-base);
      background-image:
        radial-gradient(circle at 15% 15%, rgba(56, 189, 248, 0.14), transparent 38%),
        radial-gradient(circle at 85% 20%, rgba(129, 140, 248, 0.14), transparent 40%),
        radial-gradient(circle at 50% 90%, rgba(52, 211, 153, 0.08), transparent 45%);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 2rem 1.25rem;
      line-height: 1.5;
    }

    .container { width: 100%; max-width: 1060px; }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      padding-bottom: 1.4rem;
      border-bottom: 1px solid var(--border-glass);
      margin-bottom: 1.5rem;
    }

    .brand h1 {
      font-size: 1.65rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      background: linear-gradient(135deg, #ffffff 30%, #94a3b8 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .brand p { font-size: 0.875rem; color: var(--text-muted); margin-top: 0.2rem; }

    .header-controls { display: flex; flex-wrap: wrap; align-items: center; gap: 0.65rem; }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: var(--bg-card);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border-glass);
      padding: 0.45rem 0.85rem;
      border-radius: 999px;
      font-size: 0.8rem;
    }

    .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-emerald);
      box-shadow: 0 0 10px var(--accent-emerald);
      animation: pulse 2s infinite;
    }

    .dot.offline { background: var(--accent-rose); box-shadow: none; animation: none; }

    @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.4; } }

    .mode-btn {
      cursor: pointer;
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.35);
      color: var(--accent-blue);
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
    }

    /* Host Telemetry Strip */
    .telemetry-bar {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 0.85rem;
      margin-bottom: 1.5rem;
    }

    .stat-box {
      background: var(--bg-card);
      backdrop-filter: blur(14px);
      border: 1px solid var(--border-glass);
      border-radius: 14px;
      padding: 0.9rem 1.1rem;
    }

    .stat-label { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--text-muted); }
    .stat-value { font-size: 1.2rem; font-weight: 700; margin-top: 0.2rem; }
    .stat-sub { font-size: 0.75rem; color: var(--text-muted); margin-top: 0.12rem; }

    .section-title {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      margin-bottom: 0.8rem;
      font-weight: 600;
    }

    /* Side-by-Side Proxy & Survival Grid */
    .mc-servers-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 1rem;
      margin-bottom: 1.75rem;
    }

    .mc-server-card {
      background: var(--bg-card);
      backdrop-filter: blur(16px);
      border: 1px solid var(--border-glass);
      border-radius: 16px;
      padding: 1.2rem;
    }

    .mc-server-card.proxy { border-color: rgba(56, 189, 248, 0.3); }
    .mc-server-card.survival { border-color: rgba(52, 211, 153, 0.3); }

    .mc-card-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 0.9rem;
    }

    .role-tag { font-size: 0.68rem; text-transform: uppercase; letter-spacing: 0.07em; font-weight: 700; }
    .role-tag.proxy { color: var(--accent-blue); }
    .role-tag.survival { color: var(--accent-emerald); }

    .mc-card-head h3 { font-size: 1.08rem; font-weight: 700; margin-top: 0.15rem; }
    .mc-card-head small { font-size: 0.75rem; color: var(--text-muted); }

    .state-badge {
      font-size: 0.7rem;
      font-weight: 700;
      text-transform: uppercase;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      background: rgba(251, 113, 133, 0.15);
      color: var(--accent-rose);
      border: 1px solid rgba(251, 113, 133, 0.3);
    }

    .state-badge.running {
      background: rgba(52, 211, 153, 0.15);
      color: var(--accent-emerald);
      border-color: rgba(52, 211, 153, 0.3);
    }

    .metrics-2x2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 0.6rem;
    }

    .metric-cell {
      background: var(--bg-sub);
      border: 1px solid rgba(148, 163, 184, 0.12);
      border-radius: 10px;
      padding: 0.65rem 0.8rem;
    }

    .metric-cell span { display: block; font-size: 0.7rem; color: var(--text-muted); }
    .metric-cell strong { display: block; font-size: 0.92rem; margin-top: 0.15rem; }
    .metric-cell em { display: block; font-style: normal; font-size: 0.68rem; color: var(--text-muted); margin-top: 0.1rem; }

    /* Services Grid */
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 1rem;
      margin-bottom: 1.6rem;
    }

    .service-card {
      text-decoration: none;
      color: inherit;
      background: var(--bg-card);
      backdrop-filter: blur(16px);
      border: 1px solid var(--border-glass);
      border-radius: 16px;
      padding: 1.25rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .service-card:hover { transform: translateY(-3px); border-color: var(--border-glow); background: var(--bg-card-hover); }

    .card-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.85rem; }
    .icon-wrap {
      width: 40px; height: 40px; border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.25rem; background: rgba(255,255,255,0.05); border: 1px solid var(--border-glass);
    }
    .shortcut-badge {
      font-size: 0.68rem; font-family: monospace; color: var(--text-muted);
      background: rgba(15,23,42,0.85); border: 1px solid var(--border-glass); padding: 0.15rem 0.45rem; border-radius: 6px;
    }
    .service-card h2 { font-size: 1.05rem; font-weight: 700; margin-bottom: 0.25rem; }
    .service-card p { font-size: 0.8rem; color: var(--text-muted); margin-bottom: 0.9rem; }
    .card-url {
      font-size: 0.76rem; font-family: monospace; color: var(--accent-blue);
      display: flex; justify-content: space-between; padding-top: 0.65rem; border-top: 1px solid rgba(148,163,184,0.1);
    }

    /* Quick Connect Footer Box */
    .mc-panel {
      background: var(--bg-card);
      border: 1px solid var(--border-glass);
      border-radius: 16px;
      padding: 1.15rem 1.35rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
    }

    .mc-info h3 { font-size: 1rem; font-weight: 700; }
    .mc-info p { font-size: 0.8rem; color: var(--text-muted); margin-top: 0.15rem; }
    .mc-actions { display: flex; flex-wrap: wrap; gap: 0.6rem; }

    .copy-btn {
      cursor: pointer;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid var(--border-glass);
      color: var(--text-main);
      padding: 0.55rem 0.9rem;
      border-radius: 10px;
      font-size: 0.8rem;
      font-family: monospace;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
    }

    .copy-btn:hover { border-color: var(--accent-emerald); color: var(--accent-emerald); }

    footer { margin-top: 1.75rem; text-align: center; font-size: 0.75rem; color: var(--text-muted); }

    .toast {
      position: fixed; bottom: 1.5rem; right: 1.5rem;
      background: #0f172a; border: 1px solid var(--accent-emerald); color: var(--accent-emerald);
      padding: 0.65rem 1rem; border-radius: 10px; font-size: 0.82rem; font-weight: 600;
      opacity: 0; transform: translateY(10px); pointer-events: none; transition: all 0.25s ease;
    }
    .toast.show { opacity: 1; transform: translateY(0); }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <h1>TRPL Homelab Gateway</h1>
        <p>Pusat navigasi infrastruktur, jaringan Proxy Velocity, dan Survival Server</p>
      </div>
      <div class="header-controls">
        <div class="pill">
          <span id="live-dot" class="dot"></span>
          <span id="host-ip-label">Host: --</span>
        </div>
        <div class="pill" id="clock-pill">--:--:--</div>
        <button class="mode-btn" id="mode-toggle" onclick="toggleRouteMode()">Mode: IP & Port</button>
      </div>
    </header>

    <!-- Host Telemetry Strip -->
    <section class="telemetry-bar">
      <div class="stat-box">
        <div class="stat-label">Node & Wings</div>
        <div class="stat-value" id="stat-node">Memeriksa...</div>
        <div class="stat-sub" id="stat-node-sub">Pterodactyl Daemon</div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Beban Host Laptop</div>
        <div class="stat-value" id="stat-cpu">--% CPU</div>
        <div class="stat-sub" id="stat-ram">RAM: -- / -- GB</div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Daya & Suhu</div>
        <div class="stat-value" id="stat-bat">--%</div>
        <div class="stat-sub" id="stat-temp">Suhu CPU: -- °C</div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Pemain Online</div>
        <div class="stat-value" id="stat-mc">--</div>
        <div class="stat-sub" id="stat-mc-sub">Ping: -- ms</div>
      </div>
    </section>

    <!-- Proxy TRPL Bersandingan dengan TRPL Survival -->
    <div class="section-title">Telemetri Live Minecraft (Proxy & Backend Survival)</div>
    <section class="mc-servers-grid" id="gateway-mc-grid">
      <div class="mc-server-card">
        <p style="font-size:0.85rem;color:var(--text-muted)">Memuat telemetri Proxy & Survival...</p>
      </div>
    </section>

    <!-- Kartu Layanan Utama -->
    <div class="section-title">Layanan Homelab Terintegrasi (Tekan Tombol 1–4)</div>
    <section class="services-grid">
      <a id="link-panel" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">🎮</div>
            <span class="shortcut-badge">KEY [1]</span>
          </div>
          <h2>Pterodactyl Panel</h2>
          <p>Kelola Proxy TRPL, TRPL Survival, alokasi port, dan pengaturan server.</p>
        </div>
        <div class="card-url"><span id="url-panel-text">--</span><span>↗</span></div>
      </a>

      <a id="link-cloud" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">☁️</div>
            <span class="shortcut-badge">KEY [2]</span>
          </div>
          <h2>Nextcloud Storage</h2>
          <p>Penyimpanan file pribadi, sinkronisasi perangkat, dan dokumen kuliah.</p>
        </div>
        <div class="card-url"><span id="url-cloud-text">--</span><span>↗</span></div>
      </a>

      <a id="link-status" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">📊</div>
            <span class="shortcut-badge">KEY [3]</span>
          </div>
          <h2>Realtime Status Monitor</h2>
          <p>Grafik CPU/RAM 5 menit, baterai laptop, serta status container Docker.</p>
        </div>
        <div class="card-url"><span id="url-status-text">--</span><span>↗</span></div>
      </a>

      <a id="link-npm" href="#" class="service-card">
        <div>
          <div class="card-top">
            <div class="icon-wrap">🛡️</div>
            <span class="shortcut-badge">KEY [4]</span>
          </div>
          <h2>Nginx Proxy Manager</h2>
          <p>Pengaturan reverse proxy domain lokal dan perutean layanan web.</p>
        </div>
        <div class="card-url"><span id="url-npm-text">--</span><span>↗</span></div>
      </a>
    </section>

    <!-- Panel Koneksi Cepat Minecraft -->
    <section class="mc-panel">
      <div class="mc-info">
        <h3>⛏️ Koneksi Cepat Server Minecraft TRPL</h3>
        <p>Salin alamat server otomatis sesuai jaringan Wi-Fi aktif (Kost / Kampus).</p>
      </div>
      <div class="mc-actions">
        <button class="copy-btn" onclick="copyAddress('java')">
          <span>☕ Java:</span>
          <strong id="mc-java-addr">--:25565</strong>
        </button>
        <button class="copy-btn" onclick="copyAddress('bedrock')">
          <span>📱 Bedrock:</span>
          <strong id="mc-bedrock-addr">--:19132</strong>
        </button>
      </div>
    </section>

    <footer>TRPL Homelab Infrastructure • Ubuntu Server & Docker Stack</footer>
  </div>

  <div id="toast" class="toast">Alamat tersalin ke clipboard!</div>

  <script>
    const currentHost = window.location.hostname || "10.80.0.75";
    let useLocalDomain = false;

    function getUrls() {
      if (useLocalDomain) {
        return {
          panel: "http://panel.homelab.local",
          cloud: "http://cloud.homelab.local",
          status: "http://status.homelab.local",
          npm: `http://${currentHost}:81`
        };
      }
      return {
        panel: `http://${currentHost}:8080`,
        cloud: `http://${currentHost}:8081`,
        status: `http://${currentHost}:8090`,
        npm: `http://${currentHost}:81`
      };
    }

    function renderLinks() {
      const urls = getUrls();
      document.getElementById("host-ip-label").textContent = `Host: ${currentHost}`;
      document.getElementById("link-panel").href = urls.panel;
      document.getElementById("url-panel-text").textContent = urls.panel.replace("http://", "");
      document.getElementById("link-cloud").href = urls.cloud;
      document.getElementById("url-cloud-text").textContent = urls.cloud.replace("http://", "");
      document.getElementById("link-status").href = urls.status;
      document.getElementById("url-status-text").textContent = urls.status.replace("http://", "");
      document.getElementById("link-npm").href = urls.npm;
      document.getElementById("url-npm-text").textContent = urls.npm.replace("http://", "");
      document.getElementById("mc-java-addr").textContent = `${currentHost}:25565`;
      document.getElementById("mc-bedrock-addr").textContent = `${currentHost}:19132`;
    }

    function toggleRouteMode() {
      useLocalDomain = !useLocalDomain;
      document.getElementById("mode-toggle").textContent = useLocalDomain ? "Mode: Domain .local" : "Mode: IP & Port";
      renderLinks();
    }

    function showToast(msg) {
      const toast = document.getElementById("toast");
      toast.textContent = msg;
      toast.classList.add("show");
      setTimeout(() => toast.classList.remove("show"), 2000);
    }

    function copyAddress(type) {
      const text = type === "java" ? `${currentHost}:25565` : `${currentHost}:19132`;
      if (navigator.clipboard && window.isSecureContext) {
        navigator.clipboard.writeText(text).then(() => showToast(`Tersalin: ${text}`));
      } else {
        const temp = document.createElement("textarea");
        temp.value = text;
        document.body.appendChild(temp);
        temp.select();
        document.execCommand("copy");
        document.body.removeChild(temp);
        showToast(`Tersalin: ${text}`);
      }
    }

    function formatUptime(sec) {
      if (!sec) return "0m";
      const h = Math.floor(sec / 3600);
      const m = Math.floor((sec % 3600) / 60);
      return h > 0 ? `${h}j ${m}m` : `${m}m`;
    }

    function updateClock() {
      document.getElementById("clock-pill").textContent = new Date().toLocaleTimeString("id-ID");
    }

    async function fetchTelemetry() {
      try {
        const res = await fetch(`http://${currentHost}:8090/api/status`);
        if (!res.ok) throw new Error("HTTP error");
        const data = await res.json();

        document.getElementById("live-dot").classList.remove("offline");

        const nodes = data.nodes || [];
        const onlineNodes = nodes.filter(n => n.online).length;
        const nodeEl = document.getElementById("stat-node");
        nodeEl.textContent = nodes.length ? `${onlineNodes}/${nodes.length} Online` : "0 Node";
        nodeEl.style.color = onlineNodes > 0 ? "#34d399" : "#fb7185";
        document.getElementById("stat-node-sub").textContent = nodes[0] ? nodes[0].name : "Pterodactyl Wings";

        const h = data.host;
        document.getElementById("stat-cpu").textContent = `${h.cpu_percent}% CPU`;
        document.getElementById("stat-ram").textContent = `RAM: ${h.ram_used_gb} / ${h.ram_total_gb} GB`;

        const batEl = document.getElementById("stat-bat");
        batEl.textContent = `${h.battery.percent}% (${h.battery.plugged ? "AC" : "Bat"})`;
        batEl.style.color = h.battery.plugged ? "#34d399" : (h.battery.percent <= 20 ? "#fb7185" : "#fbbf24");
        document.getElementById("stat-temp").textContent = h.cpu_temp !== null ? `Suhu CPU: ${h.cpu_temp} °C` : "Suhu CPU: N/A";

        const mc = data.minecraft;
        const mcEl = document.getElementById("stat-mc");
        if (mc.online) {
          mcEl.textContent = `${mc.players_online}/${mc.players_max} Pemain`;
          mcEl.style.color = "#34d399";
          document.getElementById("stat-mc-sub").textContent = `Ping: ${mc.latency_ms} ms • ${mc.version}`;
        } else {
          mcEl.textContent = "Offline";
          mcEl.style.color = "#fb7185";
          document.getElementById("stat-mc-sub").textContent = "Gateway tidak aktif";
        }

        // Render Proxy TRPL & TRPL Survival side-by-side
        const servers = data.servers || [];
        if (servers.length > 0) {
          document.getElementById("gateway-mc-grid").innerHTML = servers.map(s => {
            const isRun = s.state === "running";
            const isProxy = s.role === "proxy";
            const ramPct = s.memory_limit_mb > 0 ? Math.min(100, (s.memory_mb / s.memory_limit_mb) * 100).toFixed(0) : 0;

            let tpsColor = "#94a3b8";
            let tpsLabel = "N/A";
            if (s.tps !== null && s.tps !== undefined) {
              tpsLabel = `${s.tps.toFixed(2)} TPS`;
              tpsColor = s.tps >= 19.5 ? "#34d399" : (s.tps >= 17.5 ? "#fbbf24" : "#fb7185");
            }

            const firstCell = isProxy
              ? `<div class="metric-cell">
                   <span>Peran & Ping</span>
                   <strong style="color:#38bdf8">Velocity Proxy</strong>
                   <em>${mc.online ? 'Latency: ' + mc.latency_ms + ' ms' : 'Port 25565 / 19132'}</em>
                 </div>`
              : `<div class="metric-cell">
                   <span>Performa TPS</span>
                   <strong style="color:${tpsColor}">${tpsLabel}</strong>
                   <em>${s.mspt !== null ? s.mspt + ' mspt' : 'Backend PaperMC'}</em>
                 </div>`;

            return `
              <div class="mc-server-card ${isProxy ? 'proxy' : 'survival'}">
                <div class="mc-card-head">
                  <div>
                    <div class="role-tag ${isProxy ? 'proxy' : 'survival'}">
                      ${isProxy ? 'Proxy Gateway' : 'Survival World'}
                    </div>
                    <h3>${s.name}</h3>
                    <small>Uptime: ${formatUptime(s.uptime_sec)}</small>
                  </div>
                  <span class="state-badge ${isRun ? 'running' : ''}">${s.state}</span>
                </div>
                <div class="metrics-2x2">
                  ${firstCell}
                  <div class="metric-cell">
                    <span>Penggunaan CPU</span>
                    <strong>${s.cpu_percent}%</strong>
                    <em>Beban prosesor</em>
                  </div>
                  <div class="metric-cell">
                    <span>Memori RAM (${ramPct}%)</span>
                    <strong>${(s.memory_mb/1024).toFixed(2)} / ${(s.memory_limit_mb/1024).toFixed(1)} GB</strong>
                    <em>${s.memory_mb.toFixed(0)} MiB aktif</em>
                  </div>
                  <div class="metric-cell">
                    <span>Trafik Network</span>
                    <strong>↓${s.net_rx_mb} / ↑${s.net_tx_mb} MB</strong>
                    <em>↓${s.net_rx_kbps} / ↑${s.net_tx_kbps} KB/s</em>
                  </div>
                </div>
              </div>
            `;
          }).join("");
        }
      } catch (e) {
        document.getElementById("live-dot").classList.add("offline");
      }
    }

    document.addEventListener("keydown", (e) => {
      if (["INPUT", "TEXTAREA"].includes(document.activeElement.tagName)) return;
      const urls = getUrls();
      if (e.key === "1") window.location.href = urls.panel;
      if (e.key === "2") window.location.href = urls.cloud;
      if (e.key === "3") window.location.href = urls.status;
      if (e.key === "4") window.location.href = urls.npm;
    });

    renderLinks();
    updateClock();
    fetchTelemetry();
    setInterval(updateClock, 1000);
    setInterval(fetchTelemetry, 5000);
  </script>
</body>
</html>
Verifikasi: Buka [http://10.80.0.75](http://10.80.0.75) di browser—kotak Proxy TRPL dan TRPL Survival langsung tampil berdampingan dengan data TPS, CPU, RAM, dan Network yang diperbarui otomatis setiap 5 detik.

ini bagaimana

Galat mkdir: Permission denied muncul karena image ghcr.io/pterodactyl/yolks:java_25 secara bawaan berjalan sebagai user container (bukan root), sehingga tidak memiliki izin menulis ke folder /tmp/tps-build yang dibuat oleh akun evankece325.   
image_1c615c.png

Tambahkan flag --user root pada perintah docker run agar proses kompilasi berjalan penuh dan menghasilkan TpsExporter.jar di direktori TRPL Survival (/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9):   
image_1c615c.png

Jalankan ulang proses build dengan --user root:

Bash
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

rm -rf /tmp/tps-build
mkdir -p /tmp/tps-build/id/trpl/tpsexporter

cat <<'EOF' > /tmp/tps-build/id/trpl/tpsexporter/TpsExporter.java
package id.trpl.tpsexporter;

import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;
import java.io.File;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.Locale;

public class TpsExporter extends JavaPlugin {
    @Override
    public void onEnable() {
        getDataFolder().mkdirs();
        File out = new File(getDataFolder(), "tps.json");
        Bukkit.getScheduler().runTaskTimer(this, () -> {
            try {
                double[] tps = Bukkit.getServer().getTPS();
                double mspt = Bukkit.getServer().getAverageTickTime();
                double tps1m = Math.min(20.0, Math.round(tps[0] * 100.0) / 100.0);
                double tps5m = Math.min(20.0, Math.round(tps[1] * 100.0) / 100.0);
                double msptRound = Math.round(mspt * 100.0) / 100.0;
                String json = String.format(
                    Locale.US,
                    "{\"tps\": %.2f, \"tps_5m\": %.2f, \"mspt\": %.2f, \"updated_at\": %d}",
                    tps1m, tps5m, msptRound, System.currentTimeMillis() / 1000L
                );
                Files.write(out.toPath(), json.getBytes(StandardCharsets.UTF_8));
            } catch (Exception ignored) {}
        }, 40L, 40L);
    }
}
EOF

cat <<'EOF' > /tmp/tps-build/plugin.yml
name: TpsExporter
version: 1.0.0
main: id.trpl.tpsexporter.TpsExporter
api-version: '1.20'
EOF

sudo docker run --rm --user root \
  -v /tmp/tps-build:/src \
  -v "$PAPER_VOL":/srv:ro \
  --entrypoint bash \
  ghcr.io/pterodactyl/yolks:java_25 \
  -c 'CP=$(find /srv -maxdepth 4 -name "*.jar" 2>/dev/null | tr "\n" ":") && mkdir -p /src/out && javac -cp "$CP" -d /src/out /src/id/trpl/tpsexporter/TpsExporter.java && cp /src/plugin.yml /src/out/ && jar cf /src/TpsExporter.jar -C /src/out .'

sudo mkdir -p "$PAPER_VOL/plugins"
sudo cp /tmp/tps-build/TpsExporter.jar "$PAPER_VOL/plugins/TpsExporter.jar"
sudo chown -R pterodactyl:pterodactyl "$PAPER_VOL/plugins"
rm -rf /tmp/tps-build
ls -lh "$PAPER_VOL/plugins/TpsExporter.jar"
Verifikasi: Terminal mencetak rincian berkas TpsExporter.jar (sekitar 2–3 KB) milik pterodactyl:pterodactyl tanpa pesan galat.

Restart TRPL Survival dan cek hasil tps.json:
Buka halaman server TRPL Survival di Pterodactyl Panel lalu tekan Restart (atau ketik !power restart di Discord), kemudian jalankan:

Bash
sudo cat /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/TpsExporter/tps.json
Verifikasi: Terminal menampilkan baris JSON seperti {"tps": 20.00, "tps_5m": 20.00, "mspt": 4.20, ...} dan angka TPS langsung terbaca di dashboard maupun Homelab Gateway.

Galat cannot find symbol: class JavaPlugin muncul karena berkas server.jar milik PaperMC merupakan bundel Paperclip yang menyimpan pustaka inti Bukkit/Paper di dalam arsip internal META-INF/versions/ sehingga belum terbaca oleh javac. Selain itu, pemeriksaan berkas di /var/lib/pterodactyl/volumes memerlukan awalan sudo karena folder tersebut hanya dapat diakses oleh user pterodactyl.   
image_1c67e3.png

Ekstrak Pustaka Paper dari server.jar dan Kompilasi TpsExporter.jar
Jalankan seluruh blok perintah berikut di terminal server Ubuntu untuk mengekstrak pustaka Paper secara otomatis, mengompilasi plugin, dan memasangnya ke folder plugins milik TRPL Survival:

Bash
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

rm -rf /tmp/tps-build
mkdir -p /tmp/tps-build/id/trpl/tpsexporter /tmp/tps-build/libs

cat <<'EOF' > /tmp/tps-build/id/trpl/tpsexporter/TpsExporter.java
package id.trpl.tpsexporter;

import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;
import java.io.File;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.Locale;

public class TpsExporter extends JavaPlugin {
    @Override
    public void onEnable() {
        getDataFolder().mkdirs();
        File out = new File(getDataFolder(), "tps.json");
        Bukkit.getScheduler().runTaskTimer(this, () -> {
            try {
                double[] tps = Bukkit.getServer().getTPS();
                double mspt = Bukkit.getServer().getAverageTickTime();
                double tps1m = Math.min(20.0, Math.round(tps[0] * 100.0) / 100.0);
                double tps5m = Math.min(20.0, Math.round(tps[1] * 100.0) / 100.0);
                double msptRound = Math.round(mspt * 100.0) / 100.0;
                String json = String.format(
                    Locale.US,
                    "{\"tps\": %.2f, \"tps_5m\": %.2f, \"mspt\": %.2f, \"updated_at\": %d}",
                    tps1m, tps5m, msptRound, System.currentTimeMillis() / 1000L
                );
                Files.write(out.toPath(), json.getBytes(StandardCharsets.UTF_8));
            } catch (Exception ignored) {}
        }, 40L, 40L);
    }
}
EOF

cat <<'EOF' > /tmp/tps-build/plugin.yml
name: TpsExporter
version: 1.0.0
main: id.trpl.tpsexporter.TpsExporter
api-version: '1.20'
EOF

sudo docker run --rm --user root \
  -v /tmp/tps-build:/src \
  -v "$PAPER_VOL":/srv:ro \
  --entrypoint bash \
  ghcr.io/pterodactyl/yolks:java_25 \
  -c 'cd /src/libs && for j in /srv/*.jar; do [ -f "$j" ] && jar xf "$j" META-INF/versions 2>/dev/null || true; done && CP=$(find /src/libs /srv/versions /srv/cache -name "*.jar" 2>/dev/null | tr "\n" ":") && mkdir -p /src/out && javac -cp "$CP" -d /src/out /src/id/trpl/tpsexporter/TpsExporter.java && cp /src/plugin.yml /src/out/ && jar cf /src/TpsExporter.jar -C /src/out .'

sudo mkdir -p "$PAPER_VOL/plugins"
sudo cp /tmp/tps-build/TpsExporter.jar "$PAPER_VOL/plugins/TpsExporter.jar"
sudo chown -R pterodactyl:pterodactyl "$PAPER_VOL/plugins"
rm -rf /tmp/tps-build
sudo ls -lh "$PAPER_VOL/plugins/TpsExporter.jar"
Verifikasi: Terminal menampilkan informasi ukuran berkas TpsExporter.jar sekitar 2–3 KB dengan kepemilikan pterodactyl:pterodactyl tanpa pesan galat kompilasi.

Restart Server TRPL Survival di Pterodactyl Panel
Buka [http://10.80.0.75:8080](http://10.80.0.75:8080) → pilih TRPL Survival → klik Restart (atau kirim !power restart lewat Discord) agar plugin TpsExporter dimuat oleh server.
Verifikasi: Tab Console pada TRPL Survival menampilkan pesan [TpsExporter] Enabling TpsExporter v1.0.0.

Pastikan Berkas tps.json Terisi dan Muncul di Dashboard
Jalankan perintah berikut di terminal setelah server selesai menyala:

Bash
sudo cat /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/TpsExporter/tps.json
Verifikasi: Output terminal menampilkan data JSON seperti {"tps": 20.00, "tps_5m": 20.00, "mspt": 4.20, ...} dan kartu TRPL Survival di [http://10.80.0.75](http://10.80.0.75) serta [http://10.80.0.75:8090](http://10.80.0.75:8090) langsung menampilkan angka 20.00 TPS.

INI BAGAIMANAAA

Galat tersebut terjadi karena PaperMC versi 26.3 menyimpan berkas diff biner (server-26.3.jar.patch) alih-alih berkas kelas Java utuh di dalam arsip awalnya, serta folder sementara /tmp/tps-build sebelumnya berisi berkas milik root sehingga memerlukan sudo saat dihapus.   
image_1c689e.png

Gunakan skrip berikut yang mengompilasi TpsExporter.jar memakai stub antarmuka Bukkit mandiri tanpa bergantung pada ekstraksi server.jar:

Bersihkan Folder Lama dan Kompilasi TpsExporter.jar:
Salin dan jalankan seluruh blok perintah berikut di terminal server Ubuntu:

Bash
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

sudo rm -rf /tmp/tps-build
mkdir -p /tmp/tps-build/src/id/trpl/tpsexporter
mkdir -p /tmp/tps-build/stubs/org/bukkit/plugin/java
mkdir -p /tmp/tps-build/stubs/org/bukkit/scheduler

cat <<'EOF' > /tmp/tps-build/stubs/org/bukkit/plugin/Plugin.java
package org.bukkit.plugin;
public interface Plugin {}
EOF

cat <<'EOF' > /tmp/tps-build/stubs/org/bukkit/plugin/java/JavaPlugin.java
package org.bukkit.plugin.java;
import java.io.File;
import org.bukkit.plugin.Plugin;
public class JavaPlugin implements Plugin {
    public void onEnable() {}
    public File getDataFolder() { return null; }
}
EOF

cat <<'EOF' > /tmp/tps-build/stubs/org/bukkit/scheduler/BukkitTask.java
package org.bukkit.scheduler;
public interface BukkitTask {}
EOF

cat <<'EOF' > /tmp/tps-build/stubs/org/bukkit/scheduler/BukkitScheduler.java
package org.bukkit.scheduler;
import org.bukkit.plugin.Plugin;
public interface BukkitScheduler {
    BukkitTask runTaskTimer(Plugin plugin, Runnable task, long delay, long period);
}
EOF

cat <<'EOF' > /tmp/tps-build/stubs/org/bukkit/Server.java
package org.bukkit;
public interface Server {
    double[] getTPS();
    double getAverageTickTime();
}
EOF

cat <<'EOF' > /tmp/tps-build/stubs/org/bukkit/Bukkit.java
package org.bukkit;
import org.bukkit.scheduler.BukkitScheduler;
public final class Bukkit {
    public static Server getServer() { return null; }
    public static BukkitScheduler getScheduler() { return null; }
}
EOF

cat <<'EOF' > /tmp/tps-build/src/id/trpl/tpsexporter/TpsExporter.java
package id.trpl.tpsexporter;

import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;
import java.io.File;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.util.Locale;

public class TpsExporter extends JavaPlugin {
    @Override
    public void onEnable() {
        getDataFolder().mkdirs();
        File out = new File(getDataFolder(), "tps.json");
        Bukkit.getScheduler().runTaskTimer(this, () -> {
            try {
                double[] tps = Bukkit.getServer().getTPS();
                double mspt = Bukkit.getServer().getAverageTickTime();
                double tps1m = Math.min(20.0, Math.round(tps[0] * 100.0) / 100.0);
                double tps5m = Math.min(20.0, Math.round(tps[1] * 100.0) / 100.0);
                double msptRound = Math.round(mspt * 100.0) / 100.0;
                String json = String.format(
                    Locale.US,
                    "{\"tps\": %.2f, \"tps_5m\": %.2f, \"mspt\": %.2f, \"updated_at\": %d}",
                    tps1m, tps5m, msptRound, System.currentTimeMillis() / 1000L
                );
                Files.write(out.toPath(), json.getBytes(StandardCharsets.UTF_8));
            } catch (Exception ignored) {}
        }, 40L, 40L);
    }
}
EOF

cat <<'EOF' > /tmp/tps-build/plugin.yml
name: TpsExporter
version: 1.0.0
main: id.trpl.tpsexporter.TpsExporter
api-version: '1.20'
EOF

sudo docker run --rm --user root \
  -v /tmp/tps-build:/work \
  --entrypoint bash \
  ghcr.io/pterodactyl/yolks:java_25 \
  -c 'mkdir -p /work/stub-classes /work/out && javac -d /work/stub-classes $(find /work/stubs -name "*.java") && javac -cp /work/stub-classes -d /work/out /work/src/id/trpl/tpsexporter/TpsExporter.java && cp /work/plugin.yml /work/out/ && jar cf /work/TpsExporter.jar -C /work/out .'

sudo mkdir -p "$PAPER_VOL/plugins"
sudo cp /tmp/tps-build/TpsExporter.jar "$PAPER_VOL/plugins/TpsExporter.jar"
sudo chown -R pterodactyl:pterodactyl "$PAPER_VOL/plugins"
sudo rm -rf /tmp/tps-build
sudo ls -lh "$PAPER_VOL/plugins/TpsExporter.jar"
Verifikasi: Terminal mencetak rincian berkas TpsExporter.jar sekitar 2 KB milik pterodactyl:pterodactyl tanpa pesan galat.

Restart Server TRPL Survival di Pterodactyl Panel:
Buka [http://10.80.0.75:8080](http://10.80.0.75:8080) → pilih TRPL Survival → klik Restart (atau kirim perintah !power restart di Discord) agar plugin dimuat oleh server.
Verifikasi: Tab Console pada TRPL Survival menampilkan [TpsExporter] Enabling TpsExporter v1.0.0.

Periksa Hasil tps.json dan Tampilan Web:
Setelah server selesai menyala, jalankan perintah berikut di terminal:

Bash
sudo cat /var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9/plugins/TpsExporter/tps.json
Verifikasi: Terminal menampilkan baris JSON seperti {"tps": 20.00, "tps_5m": 20.00, "mspt": 4.20, ...} dan kartu TRPL Survival pada [http://10.80.0.75](http://10.80.0.75) maupun [http://10.80.0.75:8090](http://10.80.0.75:8090) langsung menampilkan angka 20.00 TPS.

tolong gunakan cara berbeda dari ini, apakah bisa?

Bisa. Sebagai pengganti kompilasi plugin Java, gunakan fitur RCON bawaan PaperMC (enable-rcon=true) agar status-monitor menanyakan perintah /tps dan /mspt langsung ke server Minecraft lewat koneksi TCP internal tanpa perlu membuat atau memasang file .jar apa pun.

Bersihkan Sisa Build Sementara & Aktifkan RCON di TRPL Survival
Jalankan perintah berikut di terminal server Ubuntu untuk menghapus folder sementara /tmp/tps-build serta mengaktifkan RCON pada berkas server.properties milik TRPL Survival:

Bash
sudo rm -rf /tmp/tps-build
PAPER_VOL="/var/lib/pterodactyl/volumes/9c4f24b6-2000-4ed1-82e4-d9a93460e8b9"

sudo sed -i 's/^enable-rcon=.*/enable-rcon=true/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^rcon.port=.*/rcon.port=25575/' "$PAPER_VOL/server.properties"
sudo sed -i 's/^rcon.password=.*/rcon.password=trplhomelab2026/' "$PAPER_VOL/server.properties"
grep -q '^broadcast-rcon-to-ops=' "$PAPER_VOL/server.properties" \
  && sudo sed -i 's/^broadcast-rcon-to-ops=.*/broadcast-rcon-to-ops=false/' "$PAPER_VOL/server.properties" \
  || echo 'broadcast-rcon-to-ops=false' | sudo tee -a "$PAPER_VOL/server.properties" >/dev/null
(Pengaturan broadcast-rcon-to-ops=false mencegah pesan RCON muncul di obrolan admin saat bermain).
Verifikasi: Jalankan sudo grep -E 'enable-rcon|rcon\.port|rcon\.password' "$PAPER_VOL/server.properties" dan pastikan enable-rcon=true serta rcon.port=25575 tampil di terminal.

Daftarkan Port RCON 25575 ke TRPL Survival di Pterodactyl Panel
Agar container status-monitor bisa menghubungi RCON dari jaringan internal Docker (tanpa perlu membuka port 25575 di UFW agar tetap tertutup dari luar):

Buka [http://10.80.0.75:8080/admin/nodes](http://10.80.0.75:8080/admin/nodes) → pilih Main Node → tab Allocation → tambahkan IP Address 0.0.0.0 dan Ports 25575, lalu klik Submit.

Buka menu Servers → klik TRPL Survival → tab Network → klik Assign Allocation dan pilih 0.0.0.0:25575 sebagai alokasi tambahan (biarkan 0.0.0.0:25555 tetap sebagai Primary).

Klik Restart pada server TRPL Survival.
Verifikasi: Tab Console pada TRPL Survival menampilkan pesan RCON running on 0.0.0.0:25575.

Tambahkan Kredensial RCON ke .env dan Perbarui main.py
Tambahkan konfigurasi RCON ke berkas .env milik status-monitor:

Bash
cat <<'EOF' >> ~/homelab/status-page/.env
RCON_HOST=host.docker.internal
RCON_PORT=25575
RCON_PASSWORD=trplhomelab2026
EOF
Buka ~/homelab/status-page/main.py dengan nano main.py, lalu ganti isi berkas dengan kode berikut yang membaca TPS dan MSPT langsung melalui RCON:

Python
import os
import re
import glob
import time
import struct
import asyncio
from collections import deque
from contextlib import asynccontextmanager

import httpx
import psutil
import discord
from discord.ext import commands
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
from dotenv import load_dotenv
from mcstatus import JavaServer

load_dotenv()

PANEL_URL = os.getenv("PANEL_URL", "http://host.docker.internal:8080").rstrip("/")
APP_KEY = os.getenv("APP_API_KEY", "")
CLIENT_KEY = os.getenv("CLIENT_API_KEY", "")
MC_HOST = os.getenv("MC_HOST", "host.docker.internal")
MC_PORT = int(os.getenv("MC_PORT", "25565"))

RCON_HOST = os.getenv("RCON_HOST", "host.docker.internal")
RCON_PORT = int(os.getenv("RCON_PORT", "25575"))
RCON_PASSWORD = os.getenv("RCON_PASSWORD", "").strip()

DISCORD_WEBHOOK_URL = os.getenv("DISCORD_WEBHOOK_URL", "").strip()
DISCORD_BOT_TOKEN = os.getenv("DISCORD_BOT_TOKEN", "").strip()
DISCORD_OWNER_ID = os.getenv("DISCORD_OWNER_ID", "").strip()

CORE_KEYWORDS = ("pterodactyl", "nextcloud", "nginx", "npm", "mariadb", "mysql", "redis")

cache_data = {"timestamp": 0, "payload": {}}
history_buffer = deque(maxlen=60)
last_history_ts = 0.0
prev_net_stats: dict[str, tuple[float, int, int]] = {}
tps_cache = {"timestamp": 0.0, "data": {"tps": None, "tps_5m": None, "mspt": None}}

alert_state = {
    "initialized": False,
    "ac_plugged": None,
    "low_battery_sent": False,
    "high_temp_sent": False,
    "nodes": {},
    "mc_online": None,
    "containers": {},
}

heal_cooldowns: dict[str, float] = {}
manually_stopped: set[str] = set()


def pick_target_server(servers: list, target: str = "survival") -> dict | None:
    if not servers:
        return None
    want_proxy = target.lower().strip() in ("proxy", "velocity", "bungee")
    for s in servers:
        is_proxy = s.get("role") == "proxy"
        if want_proxy and is_proxy:
            return s
        if not want_proxy and not is_proxy:
            return s
    return servers[0]


async def send_rcon_command(host: str, port: int, password: str, command: str) -> str:
    reader, writer = await asyncio.wait_for(asyncio.open_connection(host, port), timeout=2.0)
    try:
        async def write_pkt(req_id: int, pkt_type: int, text: str):
            data = text.encode("utf-8") + b"\x00\x00"
            header = struct.pack("<iii", 4 + 4 + len(data), req_id, pkt_type)
            writer.write(header + data)
            await writer.drain()

        async def read_pkt():
            raw_len = await asyncio.wait_for(reader.readexactly(4), timeout=2.0)
            (pkt_len,) = struct.unpack("<i", raw_len)
            body = await asyncio.wait_for(reader.readexactly(pkt_len), timeout=2.0)
            req_id, pkt_type = struct.unpack("<ii", body[:8])
            payload = body[8:-2].decode("utf-8", errors="replace")
            return req_id, pkt_type, payload

        await write_pkt(1, 3, password)
        r_id, r_type, _ = await read_pkt()
        if r_type != 2:
            r_id, r_type, _ = await read_pkt()
        if r_id == -1:
            return ""

        await write_pkt(2, 2, command)
        _, _, output = await read_pkt()
        return re.sub(r"§[0-9a-fk-or]", "", output)
    finally:
        writer.close()
        try:
            await writer.wait_closed()
        except Exception:
            pass


async def fetch_server_tps_rcon(is_running: bool) -> dict:
    if not is_running or not RCON_PASSWORD:
        return {"tps": None, "tps_5m": None, "mspt": None}
    now = time.time()
    if now - tps_cache["timestamp"] < 10.0 and tps_cache["data"]["tps"] is not None:
        return tps_cache["data"]

    result = {"tps": None, "tps_5m": None, "mspt": None}
    try:
        tps_out = await send_rcon_command(RCON_HOST, RCON_PORT, RCON_PASSWORD, "tps")
        m_tps = re.search(r"TPS from last 1m, 5m, 15m:\s*\*?([0-9.]+),\s*\*?([0-9.]+)", tps_out)
        if m_tps:
            result["tps"] = min(20.0, round(float(m_tps.group(1)), 2))
            result["tps_5m"] = min(20.0, round(float(m_tps.group(2)), 2))

        mspt_out = await send_rcon_command(RCON_HOST, RCON_PORT, RCON_PASSWORD, "mspt")
        m_mspt = re.findall(r"([0-9.]+)/[0-9.]+/[0-9.]+", mspt_out)
        if m_mspt:
            result["mspt"] = round(float(m_mspt[0]), 2)
    except Exception:
        pass

    tps_cache["timestamp"] = now
    tps_cache["data"] = result
    return result


def get_host_wifi_ip() -> str:
    fib_path = "/host/proc/net/fib_trie"
    if os.path.exists(fib_path):
        try:
            with open(fib_path, "r", encoding="utf-8") as f:
                lines = f.readlines()
            prev_ip = None
            candidates = []
            for line in lines:
                stripped = line.strip()
                if stripped.startswith("|-- "):
                    prev_ip = stripped.replace("|-- ", "").strip()
                elif "/32 host LOCAL" in stripped and prev_ip:
                    if not prev_ip.startswith("127.") and not prev_ip.startswith("172."):
                        candidates.append(prev_ip)
            if candidates:
                return candidates[0]
        except Exception:
            pass
    return "127.0.0.1"


def get_battery_info() -> dict:
    bat_dirs = sorted(glob.glob("/host/sys/class/power_supply/BAT*"))
    if bat_dirs:
        bdir = bat_dirs[0]
        try:
            with open(os.path.join(bdir, "capacity"), "r") as f:
                percent = int(f.read().strip())
            with open(os.path.join(bdir, "status"), "r") as f:
                status = f.read().strip()
            plugged = status.lower() in ("charging", "full", "not charging")
            return {"available": True, "percent": percent, "status": status, "plugged": plugged}
        except Exception:
            pass

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 15 dari 151
FILE-INI          : part_015_dari_151.md
KATA-GLOBAL       : #56,212 s.d. #60,253 dari 650,101 kata
SHA256-ISI        : 9bc1417e3b55
ID-KELUAR         : [BATAS-015]  --> cocokkan dengan ID-MASUK di awal part_016_dari_151.md
BERLANJUT-KE      : part_016_dari_151.md (dimulai di kata global #60,254)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... "full", "not charging") return {"available": True, "percent": percent, "status": status, "plugged": plugged} except Exception: pass"
AWAL-BAGIAN-BARU  : "bat = psutil.sensors_battery() if bat: status = "Charging" if bat.power_plugged else "Discharging" return { "available": ..."
=============================================================== -->
