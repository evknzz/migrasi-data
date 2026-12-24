<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 114 dari 151
FILE-INI          : part_114_dari_151.md
KATA-GLOBAL       : #478,035 s.d. #482,631 dari 650,101 kata (4,597 kata)
SHA256-ISI        : 6dddb44bbcdb
ID-MASUK          : [BATAS-113]  <-- cocokkan dengan ID-KELUAR di akhir part_113_dari_151.md
TERSAMBUNG-DARI   : part_113_dari_151.md (berakhir di kata global #478,034)
AKHIR-BAGIAN-LALU : "... · Pengguna &amp; Invite Code</h3><button class="icon-btn" data-close-modal="modal-admin" type="button">✕</button></div> <div class="modal-body"> <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px"> <strong style="font-size:0.86rem">Kode Undangan</strong>"
AWAL-BAGIAN-INI   : "<button id="btn-create-invite" class="btn btn-primary btn-sm" type="button">+ Buat Kode</button> </div> <table class="data-table" style="margin-bottom:18px"> <thead><tr><th>Kode</th><th>Terpakai</th><th>Status</th><th>Aksi</th></tr></thead> <tbody id="admin-invites-body"></tbody> ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
          <button id="btn-create-invite" class="btn btn-primary btn-sm" type="button">+ Buat Kode</button>
        </div>
        <table class="data-table" style="margin-bottom:18px">
          <thead><tr><th>Kode</th><th>Terpakai</th><th>Status</th><th>Aksi</th></tr></thead>
          <tbody id="admin-invites-body"></tbody>
        </table>
        <strong style="font-size:0.86rem;display:block;margin-bottom:8px">Daftar Pengguna</strong>
        <table class="data-table">
          <thead><tr><th>User</th><th>Role</th><th>Status</th><th>Aksi</th></tr></thead>
          <tbody id="admin-users-body"></tbody>
        </table>
      </div>
    </div>
  </div>

  <div id="toast-container" class="toast-wrap"></div>
</body>
</html>
EOF
3. Rebuild & Verifikasi Lengkap
Sebelum membuka UI lewat [http://127.0.0.1:3000](http://127.0.0.1:3000) (sebelum HTTPS Cloudflare Tunnel terpasang), set sementara COOKIE_SECURE=false supaya browser tidak menahan cookie sesi HTTP lokal—nanti wajib dikembalikan ke true begitu [https://ai.evdev.my.id](https://ai.evdev.my.id) aktif. (Catatan kecil: karena perintah dijalankan sebagai root, folder yang dibuat nanti ikut dimiliki root; tidak masalah untuk Docker.)

Bash
cd /home/evankece325/homelab/ai-stack
sed -i 's/^COOKIE_SECURE=true/COOKIE_SECURE=false/' custom-chat/.env
docker compose up -d --build custom-chat
sleep 5
docker logs custom-chat --tail 20
curl -s http://127.0.0.1:3000/health; echo
curl -s http://127.0.0.1:3000/api/auth/config; echo
curl -s -o /dev/null -w "UI HTTP: %{http_code}\n" http://127.0.0.1:3000/
Verifikasi: /health mengembalikan {"status":"ok"}, /api/auth/config menampilkan "needs_bootstrap":true, dan UI HTTP: 200. Untuk membuka tampilannya dari laptop Windows/Linux Mint via SSH tunnel:

PowerShell
ssh -L 3000:127.0.0.1:3000 evankece325@100.77.122.17
Lalu buka [http://127.0.0.1:3000](http://127.0.0.1:3000), buat akun pertama (otomatis admin), dan uji ganti tema (Natal → Claude → Refresh halaman → Logout → tetap Claude).

4. Kirim Data Ini untuk Pasang 9router + hermes-agent + ai.evdev.my.id
Sekalian tempelkan output perintah ini supaya saya langsung menyusun blok 9router & hermes pada docker-compose.yml, konfigurasi Cloudflare Tunnel ai.evdev.my.id, dan lanjut ke Gelombang 2 (Chunked Upload, Branching & Edit Pesan, Export Multi-Gaya, Upload SKILL.md + /, & Ringkas Konteks):

Bash
free -h
df -h /
docker ps --format "table {{.Names}}\t{{.Ports}}"
ps aux | grep '[c]loudflared'
ls -la /home/evankece325/homelab/ai-stack/9router /home/evankece325/homelab/ai-stack/hermes-agent
root@evknz:/home/evankece325/homelab/ai-stack# docker logs custom-chat --tail 40

curl -s http://127.0.0.1:3000/health; echo

curl -s http://127.0.0.1:3000/api/auth/config; echo

INFO: Started server process [1]

INFO: Waiting for application startup.

INFO: Application startup complete.

INFO: Uvicorn running on http://0.0.0.0:3000 (Press CTRL+C to quit)

{"status":"ok"}

{"needs_bootstrap":true,"google_enabled":false,"invite_only":true,"allow_pending":true}

root@evknz:/home/evankece325/homelab/ai-stack#

Backend custom-chat sudah berjalan sehat tanpa error—curl sebelumnya kosong murni karena jeda sleep 2 kurang lama untuk proses startup Uvicorn di HDD. Output JSON barusan memastikan:

{"status":"ok"} → Koneksi FastAPI dan SQLite WAL berjalan normal.

"needs_bootstrap":true → Database masih kosong; akun pertama yang mendaftar otomatis mendapat role admin.

"google_enabled":false → Tombol Google Login nonaktif sementara sampai GOOGLE_CLIENT_ID dan GOOGLE_CLIENT_SECRET diisi di .env.

"invite_only":true,"allow_pending":true → Pendaftar baru butuh kode undangan atau menunggu persetujuan admin.

(Catatan kecil: karena kamu sedang di prompt root@evknz, container tetap berjalan normal; kalau nanti ingin mengedit file tanpa sudo dari user evankece325, tinggal sesuaikan kepemilikan folder setelah selesai setup.)

Langkah Lanjut Sekarang (Tutup Gelombang 1)
Pasang file frontend lalu rebuild custom-chat
Jika file pada Bagian 2 pesan sebelumnya (themes.css, base.css, chat.js, app.js, dan index.html) belum dibuat, jalankan seluruh blok cat <<'EOF' tersebut terlebih dahulu. Setelah semua file terpasang, jalankan rebuild dan cek HTTP:

Bash
cd /home/evankece325/homelab/ai-stack
sed -i 's/^COOKIE_SECURE=true/COOKIE_SECURE=false/' custom-chat/.env
docker compose up -d --build custom-chat
sleep 5
curl -s -o /dev/null -w "UI HTTP: %{http_code}\n" http://127.0.0.1:3000/
(Setelan COOKIE_SECURE=false hanya sementara untuk akses HTTP lokal; wajib kita kembalikan ke true saat [https://ai.evdev.my.id](https://ai.evdev.my.id) sudah terpasang di Cloudflare Tunnel.)
Verifikasi: Terminal mencetak UI HTTP: 200 (bukan JSON backend_ready lagi).

Uji UI, buat akun admin, dan tes persistensi tema
Dari laptop Windows/Linux Mint, buka tunnel sementara lewat terminal:

Bash
ssh -L 3000:127.0.0.1:3000 evankece325@100.77.122.17
Buka [http://127.0.0.1:3000](http://127.0.0.1:3000) di browser, daftar akun pertama (otomatis admin), lalu uji pindah tema (Natal → Claude → refresh → logout → pastikan tetap Claude).
Verifikasi: Dashboard chat tampil utuh, role di pojok kiri bawah tertulis ADMIN, dan tema Claude tidak reset setelah refresh maupun logout.

Kirim kondisi live server & isi repo hasil clone
Jalankan blok ini di evknz dan tempelkan outputnya ke balasan berikutnya (kalau 9router / hermes-agent belum di-clone, jalankan git clone dari langkah awal dulu):

Bash
free -h
df -h /
docker ps --format "table {{.Names}}\t{{.Ports}}"
ps aux | grep '[c]loudflared'
ls -la /home/evankece325/homelab/ai-stack/9router /home/evankece325/homelab/ai-stack/hermes-agent 2>&1
Verifikasi: Seluruh ukuran RAM/disk, daftar port container aktif, command cloudflared, dan struktur folder kedua repo terlihat jelas.

Begitu hasil langkah 3 masuk, kita langsung lanjut sekaligus ke: integrasi 9router & hermes-agent di docker-compose.yml, pemasangan ingress ai.evdev.my.id di Cloudflare Tunnel (mengikuti setup evdev.my.id yang sudah jalan tanpa menimpa aturan lama), serta kode Gelombang 2 (Chunked Upload, Edit/Branching, Export Multi-Gaya, Upload SKILL.md + /, dan Ringkas Konteks).

evankece325@evknz:~$ free -h

df -h /

docker ps --format "table {{.Names}}\t{{.Ports}}"

ps aux | grep '[c]loudflared'

ls -la /home/evankece325/homelab/ai-stack/9router /home/evankece325/homelab/ai-stack/hermes-agent

total used free shared buff/cache available

Mem: 18Gi 7,0Gi 779Mi 127Mi 11Gi 11Gi

Swap: 10Gi 19Mi 10Gi

Filesystem Size Used Avail Use% Mounted on

/dev/sda4 312G 38G 258G 13% /

NAMES PORTS

custom-chat 127.0.0.1:3000->3000/tcp

f32b74ed-cbe2-49fc-8e19-d5f192bb846e 0.0.0.0:19132->19132/tcp, 0.0.0.0:19132->19132/udp, 0.0.0.0:25565->25565/tcp, 0.0.0.0:25565->25565/udp

9c4f24b6-2000-4ed1-82e4-d9a93460e8b9 0.0.0.0:25555->25555/tcp, 0.0.0.0:25555->25555/udp

mc-updater-frontend 127.0.0.1:8095->3000/tcp

mc-updater-backend 127.0.0.1:8096->8000/tcp

ptero-panel 443/tcp, 9000/tcp, 0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

status-monitor 100.77.122.17:8090->8000/tcp, 127.0.0.1:8090->8000/tcp

nc-app 100.77.122.17:8081->80/tcp, 127.0.0.1:8081->80/tcp

npm 0.0.0.0:80->80/tcp, [::]:80->80/tcp, 0.0.0.0:443->443/tcp, [::]:443->443/tcp, 100.77.122.17:81->81/tcp, 127.0.0.1:81->81/tcp

quick-tunnel

nc-db 3306/tcp

nc-redis 6379/tcp

ptero-redis 6379/tcp

ptero-db 3306/tcp

root 1471 0.2 0.2 1361576 44236 ? Ssl Des13 27:39 /usr/bin/cloudflared --no-autoupdate tunnel run --token-file /etc/cloudflared/token

65532 4036968 0.0 0.1 1295388 39336 ? Ssl Des17 2:38 cloudflared tunnel --no-autoupdate --url http://172.17.0.1:8090

/home/evankece325/homelab/ai-stack/9router:

total 312

drwxr-xr-x 16 root root 4096 Dec 19 22:08 .

drwxr-xr-x 6 root root 4096 Dec 19 22:14 ..

-rw-r--r-- 1 root root 374 Dec 19 22:08 .dockerignore

-rw-r--r-- 1 root root 1657 Dec 19 22:08 .env.example

drwxr-xr-x 7 root root 4096 Dec 19 22:08 .git

drwxr-xr-x 4 root root 4096 Dec 19 22:08 .github

-rw-r--r-- 1 root root 1348 Dec 19 22:08 .gitignore

-rw-r--r-- 1 root root 368 Dec 19 22:08 .npmignore

-rw-r--r-- 1 root root 8 Dec 19 22:08 .nvmrc

drwxr-xr-x 2 root root 4096 Dec 19 22:08 .vscode

-rw-r--r-- 1 root root 53092 Dec 19 22:08 CHANGELOG.md

-rw-r--r-- 1 root root 8186 Dec 19 22:08 CLAUDE.md

-rw-r--r-- 1 root root 6265 Dec 19 22:08 DOCKER.md

-rw-r--r-- 1 root root 4116 Dec 19 22:08 Dockerfile

-rw-r--r-- 1 root root 1086 Dec 19 22:08 LICENSE

-rw-r--r-- 1 root root 59264 Dec 19 22:08 README.md

-rw-r--r-- 1 root root 44249 Dec 19 22:08 README.zh-CN.md

-rw-r--r-- 1 root root 61 Dec 19 22:08 captain-definition

drwxr-xr-x 5 root root 4096 Dec 19 22:08 cli

-rw-r--r-- 1 root root 5702 Dec 19 22:08 custom-server.js

-rw-r--r-- 1 root root 596 Dec 19 22:08 docker-compose.yml

drwxr-xr-x 5 root root 4096 Dec 19 22:08 docs

-rw-r--r-- 1 root root 400 Dec 19 22:08 eslint.config.mjs

drwxr-xr-x 8 root root 4096 Dec 19 22:08 gitbook

drwxr-xr-x 2 root root 4096 Dec 19 22:08 i18n

drwxr-xr-x 2 root root 4096 Dec 19 22:08 images

-rw-r--r-- 1 root root 228 Dec 19 22:08 jsconfig.json

-rw-r--r-- 1 root root 4298 Dec 19 22:08 next.config.mjs

drwxr-xr-x 13 root root 4096 Dec 19 22:08 open-sse

-rw-r--r-- 1 root root 3082 Dec 19 22:08 package.json

-rw-r--r-- 1 root root 240 Dec 19 22:08 postcss.config.mjs

drwxr-xr-x 6 root root 4096 Dec 19 22:08 public

drwxr-xr-x 2 root root 4096 Dec 19 22:08 scripts

drwxr-xr-x 11 root root 4096 Dec 19 22:08 skills

drwxr-xr-x 10 root root 4096 Dec 19 22:08 src

-rwxr-xr-x 1 root root 157 Dec 19 22:08 start.sh

drwxr-xr-x 6 root root 4096 Dec 19 22:08 tests



/home/evankece325/homelab/ai-stack/hermes-agent:

total 3548

drwxr-xr-x 41 root root 4096 Dec 19 22:12 .

drwxr-xr-x 6 root root 4096 Dec 19 22:14 ..

-rw-r--r-- 1 root root 788 Dec 19 22:12 .coderabbit.yaml

-rw-r--r-- 1 root root 3370 Dec 19 22:12 .dockerignore

-rw-r--r-- 1 root root 27432 Dec 19 22:12 .env.example

-rw-r--r-- 1 root root 303 Dec 19 22:12 .envrc

drwxr-xr-x 7 root root 4096 Dec 19 22:12 .git

-rw-r--r-- 1 root root 5440 Dec 19 22:12 .gitattributes

drwxr-xr-x 7 root root 4096 Dec 19 22:12 .github

-rw-r--r-- 1 root root 11914 Dec 19 22:12 .gitignore

-rw-r--r-- 1 root root 1683 Dec 19 22:12 .hadolint.yaml

-rw-r--r-- 1 root root 5833 Dec 19 22:12 .mailmap

-rw-r--r-- 1 root root 737 Dec 19 22:12 .npmrc

-rw-r--r-- 1 root root 3 Dec 19 22:12 .nvmrc

-rw-r--r-- 1 root root 325 Dec 19 22:12 .oxfmtrc.json

-rw-r--r-- 1 root root 5 Dec 19 22:12 .python-version

-rw-r--r-- 1 root root 12062 Dec 19 22:12 AGENTS.md

-rw-r--r-- 1 root root 29399 Dec 19 22:12 CONTRIBUTING.es.md

-rw-r--r-- 1 root root 62759 Dec 19 22:12 CONTRIBUTING.md

-rw-r--r-- 1 root root 35346 Dec 19 22:12 Dockerfile

-rw-r--r-- 1 root root 1540 Dec 19 22:12 LICENSE

-rw-r--r-- 1 root root 16208 Dec 19 22:12 README.es.md

-rw-r--r-- 1 root root 17770 Dec 19 22:12 README.md

-rw-r--r-- 1 root root 22640 Dec 19 22:12 README.ur-pk.md

-rw-r--r-- 1 root root 11571 Dec 19 22:12 README.zh-CN.md

-rw-r--r-- 1 root root 18626 Dec 19 22:12 SECURITY.es.md

-rw-r--r-- 1 root root 16612 Dec 19 22:12 SECURITY.md

-rw-r--r-- 1 root root 667 Dec 19 22:12 SOUL.md

drwxr-xr-x 2 root root 4096 Dec 19 22:12 acp_adapter

-rwxr-xr-x 1 root root 7225 Dec 19 22:12 activate

-rwxr-xr-x 1 root root 3793 Dec 19 22:12 activate.fish

-rwxr-xr-x 1 root root 6874 Dec 19 22:12 activate.ps1

drwxr-xr-x 20 root root 20480 Dec 19 22:12 agent

drwxr-xr-x 3 root root 4096 Dec 19 22:12 approval

drwxr-xr-x 6 root root 4096 Dec 19 22:12 apps

drwxr-xr-x 3 root root 4096 Dec 19 22:12 assets

-rw-r--r-- 1 root root 49975 Dec 19 22:12 batch_runner.py

drwxr-xr-x 3 root root 4096 Dec 19 22:12 bots

drwxr-xr-x 2 root root 4096 Dec 19 22:12 browser

-rw-r--r-- 1 root root 137682 Dec 19 22:12 cli-config.yaml.example

-rw-r--r-- 1 root root 86064 Dec 19 22:12 cli.py

drwxr-xr-x 3 root root 4096 Dec 19 22:12 contributors

drwxr-xr-x 3 root root 4096 Dec 19 22:12 cron

drwxr-xr-x 4 root root 4096 Dec 19 22:12 docker

-rw-r--r-- 1 root root 1073 Dec 19 22:12 docker-compose.windows.yml

-rw-r--r-- 1 root root 3462 Dec 19 22:12 docker-compose.yml

drwxr-xr-x 50 root root 4096 Dec 19 22:12 evals

-rw-r--r-- 1 root root 3523 Dec 19 22:12 flake.lock

-rw-r--r-- 1 root root 1584 Dec 19 22:12 flake.nix

drwxr-xr-x 9 root root 20480 Dec 19 22:12 gateway

-rwxr-xr-x 1 root root 262 Dec 19 22:12 hermes

drwxr-xr-x 3 root root 4096 Dec 19 22:12 hermes_agent

-rw-r--r-- 1 root root 35792 Dec 19 22:12 hermes_bootstrap.py

drwxr-xr-x 17 root root 36864 Dec 19 22:12 hermes_cli

-rw-r--r-- 1 root root 88814 Dec 19 22:12 hermes_constants.py

-rw-r--r-- 1 root root 26755 Dec 19 22:12 hermes_constants_scratch.py

-rw-r--r-- 1 root root 5962 Dec 19 22:12 hermes_constants_scratch_detach.py

-rw-r--r-- 1 root root 8077 Dec 19 22:12 hermes_constants_scratch_stuck.py

-rw-r--r-- 1 root root 39170 Dec 19 22:12 hermes_dir_acl.py

-rw-r--r-- 1 root root 52544 Dec 19 22:12 hermes_logging.py

drwxr-xr-x 4 root root 4096 Dec 19 22:12 hermes_platform

-rw-r--r-- 1 root root 14461 Dec 19 22:12 hermes_scope.py

drwxr-xr-x 2 root root 4096 Dec 19 22:12 hermes_secret_port

-rw-r--r-- 1 root root 21216 Dec 19 22:12 hermes_startup_watchdog.py

-rw-r--r-- 1 root root 33131 Dec 19 22:12 hermes_state.py

-rw-r--r-- 1 root root 927 Dec 19 22:12 hermes_state_common.py

-rw-r--r-- 1 root root 5534 Dec 19 22:12 hermes_state_loop_guard.py

-rw-r--r-- 1 root root 1582 Dec 19 22:12 hermes_state_registry.py

-rw-r--r-- 1 root root 7433 Dec 19 22:12 hermes_time.py

-rw-r--r-- 1 root root 9222 Dec 19 22:12 hermes_yaml.py

-rw-r--r-- 1 root root 9357 Dec 19 22:12 justfile

-rw-r--r-- 1 root root 2035 Dec 19 22:12 lefthook.yml

-rw-r--r-- 1 root root 5547 Dec 19 22:12 lineage_adoption.py

drwxr-xr-x 2 root root 4096 Dec 19 22:12 locales

-rw-r--r-- 1 root root 1266 Dec 19 22:12 model_tools.py

drwxr-xr-x 3 root root 4096 Dec 19 22:12 nix

drwxr-xr-x 24 root root 4096 Dec 19 22:12 optional-skills

-rw-r--r-- 1 root root 4769 Dec 19 22:12 oxlint.config.shared.mts

-rw-r--r-- 1 root root 2526 Dec 19 22:12 package.json

drwxr-xr-x 9 root root 4096 Dec 19 22:12 persistence

-rw-r--r-- 1 root root 20267 Dec 19 22:12 persistence_assembly.py

drwxr-xr-x 2 root root 131072 Dec 19 22:12 plugin-catalog

drwxr-xr-x 20 root root 4096 Dec 19 22:12 plugins

drwxr-xr-x 2 root root 4096 Dec 19 22:12 pm

-rw-r--r-- 1 root root 493374 Dec 19 22:12 pnpm-lock.yaml

-rw-r--r-- 1 root root 3590 Dec 19 22:12 pnpm-workspace.yaml

-rw-r--r-- 1 root root 7156 Dec 19 22:12 process_identity.py

drwxr-xr-x 2 root root 4096 Dec 19 22:12 providers

-rw-r--r-- 1 root root 46540 Dec 19 22:12 pyproject.toml

-rw-r--r-- 1 root root 3929 Dec 19 22:12 registration_lifecycle.py

-rw-r--r-- 1 root root 7836 Dec 19 22:12 ruff.toml

-rw-r--r-- 1 root root 94190 Dec 19 22:12 run_agent.py

drwxr-xr-x 17 root root 4096 Dec 19 22:12 scripts

-rw-r--r-- 1 root root 597 Dec 19 22:12 session_keys.py

-rw-r--r-- 1 root root 985 Dec 19 22:12 session_rescue.py

-rw-r--r-- 1 root root 19440 Dec 19 22:12 session_retention.py

drwxr-xr-x 2 root root 4096 Dec 19 22:12 session_rules

-rw-r--r-- 1 root root 7980 Dec 19 22:12 setup-hermes.ps1

-rwxr-xr-x 1 root root 12646 Dec 19 22:12 setup-hermes.sh

-rw-r--r-- 1 root root 4078 Dec 19 22:12 setup.py

drwxr-xr-x 15 root root 4096 Dec 19 22:12 skills

drwxr-xr-x 6 root root 4096 Dec 19 22:12 speech

-rw-r--r-- 1 root root 60288 Dec 19 22:12 sqlite_support.py

-rw-r--r-- 1 root root 8813 Dec 19 22:12 storage_errors.py

-rw-r--r-- 1 root root 939 Dec 19 22:12 storage_limits.py

-rw-r--r-- 1 root root 3266 Dec 19 22:12 storage_space.py

-rw-r--r-- 1 root root 12239 Dec 19 22:12 storage_user_copy.py

drwxr-xr-x 2 root root 4096 Dec 19 22:12 terminal_backends

drwxr-xr-x 49 root root 12288 Dec 19 22:12 tests

drwxr-xr-x 4 root root 4096 Dec 19 22:12 tests-js

drwxr-xr-x 9 root root 12288 Dec 19 22:12 tools

-rw-r--r-- 1 root root 5755 Dec 19 22:12 toolset_distributions.py

-rw-r--r-- 1 root root 1622 Dec 19 22:12 toolsets.py

-rw-r--r-- 1 root root 46548 Dec 19 22:12 trajectory_compressor.py

drwxr-xr-x 3 root root 4096 Dec 19 22:12 tui_gateway

drwxr-xr-x 5 root root 4096 Dec 19 22:12 ui-tui

drwxr-xr-x 2 root root 4096 Dec 19 22:12 utils

-rw-r--r-- 1 root root 1247093 Dec 19 22:12 uv.lock

drwxr-xr-x 4 root root 4096 Dec 19 22:12 web

drwxr-xr-x 3 root root 4096 Dec 19 22:12 website

evankece325@evknz:~$

Hasil cek evknz sangat melegakan: resource perangkat lebih dari cukup untuk seluruh AI stack, tidak ada bentrok port, dan evdev.my.id sudah berjalan di named tunnel Cloudflare permanen.

1. Hasil Audit Live evknz
Aspek	Hasil Aktual	Dampak ke AI Stack
RAM & Swap	18 Gi total (11 Gi available), Swap 10 Gi (19 Mi terpakai)	Kapasitas 20 GB terkonfirmasi — plafon 512m (9router) + 1536m (hermes) + 384m (custom-chat) sangat aman tanpa mengganggu PaperMC
Storage /	312G total, 258G kosong (13% terpakai)	Lega untuk image Docker dan fitur chunked upload; penjaga sisa disk MIN_FREE_DISK_GB=10 tetap dipasang sebagai pengaman
Port Host	3000 (custom-chat), 8095/8096 (mc-updater), 8090 (status-monitor), 8081 (nc-app), 8080 (ptero-panel), 80/443/81 (npm), 25565/19132/25555 (MC)	Port 20128 (9router) dan 8642 (hermes internal) bebas konflik
Cloudflare Tunnel	Ada 2 proses: PID 1471 (tunnel run --token-file /etc/cloudflared/token) di host + container quick-tunnel (khusus :8090)	Kabar bagus: evdev.my.id sudah memakai named tunnel yang dikelola dari dashboard Cloudflare (tidak perlu membuat tunnel baru atau menyentuh quick-tunnel)
Repo Hasil Clone	9router/ dan hermes-agent/ sudah ada (root:root), masing-masing punya docker-compose.yml, Dockerfile, .env.example	Perlu dicek isinya sekali sebelum blok 9router & hermes dikunci ke docker-compose.yml
(Catatan kecil: karena CPU i3-1115G4 tetap 2 core / 4 thread dan berbagi beban dengan PaperMC + mc-updater, batas cpus pada 9router dan hermes tetap kita jaga ketat saat ditulis nanti.)

2. Hubungkan ai.evdev.my.id ke custom-chat
Karena cloudflared permanen (PID 1471) berjalan langsung di host (bukan di dalam jaringan Docker ai_nw), arahkan public hostname ke 127.0.0.1:3000 (bukan custom-chat:3000):

Tambahkan rute di Cloudflare Zero Trust Dashboard
Buka Cloudflare Zero Trust → Networks → Tunnels → pilih tunnel aktif yang melayani evdev.my.id → tab Public Hostname (atau Published application routes) → Add a public hostname:

Subdomain: ai · Domain: evdev.my.id (tanpa Path)

Service Type: HTTP · URL: 127.0.0.1:3000

(Jangan ubah aturan evdev.my.id / www.evdev.my.id yang sudah ada, dan tidak perlu memasang Cloudflare Access di halaman utama Web Chat karena temanmu nanti login lewat akun + Invite Code / Google OAuth.)

Verifikasi: Jalankan curl -s [https://ai.evdev.my.id/health](https://ai.evdev.my.id/health); echo — harus langsung membalas {"status":"ok"}.

Aktifkan kembali COOKIE_SECURE=true setelah HTTPS jalan
Begitu [https://ai.evdev.my.id/health](https://ai.evdev.my.id/health) mengembalikan ok, ubah kembali di custom-chat/.env:

Bash
sudo sed -i 's/^COOKIE_SECURE=false/COOKIE_SECURE=true/' /home/evankece325/homelab/ai-stack/custom-chat/.env
(Nanti otomatis ikut terbaca saat rebuild Gelombang 2 di bawah.)

Catatan Google OAuth (opsional diisi sekarang atau nanti)
Di Google Cloud Console → APIs & Services → Credentials → OAuth client ID (Web application), masukkan:

Authorized JavaScript origins: [https://ai.evdev.my.id](https://ai.evdev.my.id)

Authorized redirect URIs: [https://ai.evdev.my.id/auth/google/callback](https://ai.evdev.my.id/auth/google/callback)
Lalu salin GOOGLE_CLIENT_ID dan GOOGLE_CLIENT_SECRET ke custom-chat/.env.

3. Perintah Inspeksi 9router & hermes-agent
Jalankan blok ini (tanpa mengubah file apa pun) lalu tempelkan outputnya supaya konfigurasi Docker, path volume, dan route API internal (widget kuota/cron) untuk 9router dan hermes 100% sesuai dengan repo versi yang kamu clone:

Bash
cd /home/evankece325/homelab/ai-stack
echo "=== 9ROUTER COMPOSE ==="; cat 9router/docker-compose.yml
echo "=== 9ROUTER ENV ==="; cat 9router/.env.example
echo "=== 9ROUTER API ROUTES ==="; find 9router/src/app/api -maxdepth 3 -type f 2>/dev/null | sort | head -n 60
echo "=== HERMES COMPOSE ==="; cat hermes-agent/docker-compose.yml
echo "=== HERMES ENV KEYS ==="; grep -nE '^(# *)?(API_SERVER|OPENAI|HERMES_HOME|WEBAPP|DASHBOARD|CRON|GATEWAY|AUTH|TELEGRAM|DISCORD)' hermes-agent/.env.example | head -n 60
echo "=== HERMES DOCKERFILE TAIL ==="; tail -n 55 hermes-agent/Dockerfile
echo "=== HERMES GATEWAY FILES ==="; find hermes-agent/gateway -maxdepth 2 -name '*.py' 2>/dev/null | sort | head -n 40
4. Gelombang 2 — Backend Modular (#3 Upload, #4 Branching/Edit, #7 Export, #8 Skills /, #9 Ringkas Konteks)
Database SQLite WAL dari Gelombang 1 sudah punya seluruh tabelnya (attachments, skills, summary_context, active_leaf_id), jadi tidak perlu migrasi database maupun instalasi paket pip baru.

(Jika kamu sedang di prompt evankece325@evknz, samakan kepemilikan folder custom-chat dan data/custom-chat sekali supaya tidak kena Permission denied, atau jalankan perintah di bawah sebagai root:)

Bash
sudo chown -R evankece325:evankece325 /home/evankece325/homelab/ai-stack/custom-chat /home/evankece325/homelab/ai-stack/data/custom-chat
A. app/uploads.py (#3 Chunked Streaming Upload Tanpa Batas Artifisial + Guard Disk)
Memecah file menjadi potongan kecil (frontend nanti mengirim 5 MB/chunk agar lolos batas HTTP 100 MB Cloudflare), langsung ditulis bertahap ke HDD tanpa menahan file di RAM, memblokir upload baru jika ruang kosong / kurang dari MIN_FREE_DISK_GB (10 GB), dan mengekstrak pratinjau teks hingga 64 KB untuk konteks AI.

Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/uploads.py
import asyncio
import mimetypes
import os
from pathlib import Path
import re
import shutil
import uuid

from fastapi import APIRouter, Depends, HTTPException, Query, Request
from fastapi.responses import FileResponse
from pydantic import BaseModel, Field

from app.auth import require_user, require_user_csrf
from app.db import get_db, utc_now

router = APIRouter()

UPLOAD_DIR = Path(os.getenv("UPLOAD_DIR", "/app/data/uploads"))
MIN_FREE_DISK_GB = float(os.getenv("MIN_FREE_DISK_GB", "10"))
MAX_CHUNK_BYTES = 16 * 1024 * 1024  # 16 MB per HTTP chunk (aman di bawah limit 100 MB Cloudflare)
MAX_TEXT_EXTRACT_BYTES = 65536      # 64 KB pratinjau teks untuk konteks LLM

SAFE_EXT_RE = re.compile(r"^\.[a-zA-Z0-9]{1,12}$")
INLINE_IMAGE_MIMES = {"image/png", "image/jpeg", "image/webp", "image/gif"}
TEXT_EXTS = {
    ".txt", ".md", ".markdown", ".py", ".js", ".mjs", ".ts", ".tsx", ".jsx",
    ".css", ".html", ".htm", ".svg", ".json", ".jsonl", ".yaml", ".yml",
    ".toml", ".ini", ".cfg", ".conf", ".env", ".sql", ".csv", ".tsv", ".xml",
    ".sh", ".bash", ".zsh", ".ps1", ".log", ".c", ".cpp", ".h", ".java",
    ".go", ".rs", ".php", ".rb", ".lua", ".properties", ".gitignore", ".dockerfile",
}


def _sanitize_filename(raw: str) -> str:
    name = Path(raw.replace("\\", "/")).name
    name = re.sub(r"[\x00-\x1f\x7f]+", "", name).strip()
    return (name[:180] or "file")


def _safe_path(rel_name: str) -> Path:
    base = UPLOAD_DIR.resolve()
    target = (base / rel_name).resolve()
    if not target.is_relative_to(base):
        raise HTTPException(status_code=400, detail="Path lampiran tidak valid")
    return target


def _check_disk_guard(additional_bytes: int = 0) -> int:
    UPLOAD_DIR.mkdir(parents=True, exist_ok=True)
    free_bytes = shutil.disk_usage(UPLOAD_DIR).free
    min_free = int(MIN_FREE_DISK_GB * (1024 ** 3))
    if free_bytes < min_free or (free_bytes - additional_bytes) < min_free:
        free_gb = free_bytes / (1024 ** 3)
        raise HTTPException(
            status_code=507,
            detail=f"Sisa ruang disk server tidak cukup ({free_gb:.1f} GB tersisa, batas aman {MIN_FREE_DISK_GB:g} GB).",
        )
    return free_bytes


def _extract_text_sync(path: Path, mime_type: str, original_name: str) -> str:
    ext = Path(original_name).suffix.lower()
    is_text = (
        ext in TEXT_EXTS
        or mime_type.startswith("text/")
        or mime_type in ("application/json", "application/xml", "application/javascript")
    )
    if not is_text:
        return ""
    total = path.stat().st_size
    with path.open("rb") as f:
        sample = f.read(MAX_TEXT_EXTRACT_BYTES)
    if b"\x00" in sample[:1024]:
        return ""
    text = sample.decode("utf-8", errors="replace")
    if total > MAX_TEXT_EXTRACT_BYTES:
        text += f"\n\n[... dipotong pada {MAX_TEXT_EXTRACT_BYTES // 1024} KB pertama dari total {total} byte ...]"
    return text


class UploadInitRequest(BaseModel):
    filename: str = Field(min_length=1, max_length=255)
    mime_type: str = Field(default="", max_length=120)
    total_size: int = Field(ge=0)
    conversation_id: str | None = None


@router.get("/api/uploads")
async def list_uploads(
    conversation_id: str | None = None,
    user: dict = Depends(require_user),
):
    async with get_db() as conn:
        if conversation_id:
            cur = await conn.execute(
                """
                SELECT id, conversation_id, message_id, original_name, mime_type, size_bytes, upload_status, created_at
                FROM attachments
                WHERE user_id = ? AND conversation_id = ? AND upload_status = 'complete'
                ORDER BY created_at DESC
                """,
                (user["id"], conversation_id),
            )
        else:
            cur = await conn.execute(
                """
                SELECT id, conversation_id, message_id, original_name, mime_type, size_bytes, upload_status, created_at
                FROM attachments
                WHERE user_id = ? AND upload_status = 'complete'
                ORDER BY created_at DESC LIMIT 200
                """,
                (user["id"],),
            )
        rows = [dict(r) for r in await cur.fetchall()]
    return {"attachments": rows}


@router.post("/api/uploads/init")
async def init_upload(req: UploadInitRequest, user: dict = Depends(require_user_csrf)):
    _check_disk_guard(req.total_size)

    async with get_db() as conn:
        if req.conversation_id:
            chk = await conn.execute(
                "SELECT id FROM conversations WHERE id = ? AND user_id = ?",
                (req.conversation_id, user["id"]),
            )
            if not await chk.fetchone():
                raise HTTPException(status_code=404, detail="Percakapan tidak ditemukan")

        u_cur = await conn.execute("SELECT storage_quota_mb FROM users WHERE id = ?", (user["id"],))
        u_row = await u_cur.fetchone()
        if u_row and u_row["storage_quota_mb"] is not None:
            used_cur = await conn.execute(
                "SELECT COALESCE(SUM(size_bytes), 0) AS used FROM attachments WHERE user_id = ?",
                (user["id"],),
            )
            used_bytes = (await used_cur.fetchone())["used"]
            limit_bytes = int(u_row["storage_quota_mb"]) * 1024 * 1024
            if used_bytes + req.total_size > limit_bytes:
                raise HTTPException(
                    status_code=413,
                    detail=f"Kuota penyimpanan akun penuh ({u_row['storage_quota_mb']} MB).",
                )

        original_name = _sanitize_filename(req.filename)
        guessed_mime = mimetypes.guess_type(original_name)[0] or "application/octet-stream"
        mime_type = (req.mime_type.strip() or guessed_mime)[:120]

        upload_id = uuid.uuid4().hex
        part_name = f"{upload_id}.part"
        part_path = _safe_path(part_name)
        await asyncio.to_thread(part_path.touch)

        await conn.execute(
            """
            INSERT INTO attachments (id, user_id, conversation_id, message_id, original_name, stored_path, mime_type, size_bytes, extracted_text, upload_status, created_at)
            VALUES (?, ?, ?, NULL, ?, ?, ?, ?, '', 'uploading', ?)
            """,
            (upload_id, user["id"], req.conversation_id, original_name, part_name, mime_type, req.total_size, utc_now()),
        )
        await conn.commit()

    return {
        "upload_id": upload_id,
        "original_name": original_name,
        "mime_type": mime_type,
        "total_size": req.total_size,
        "recommended_chunk_bytes": 5 * 1024 * 1024,
    }


@router.post("/api/uploads/{upload_id}/chunk")
async def upload_chunk(
    upload_id: str,
    request: Request,
    offset: int = Query(default=0, ge=0),
    user: dict = Depends(require_user_csrf),
):
    async with get_db() as conn:
        cur = await conn.execute(
            "SELECT id, stored_path, size_bytes, upload_status FROM attachments WHERE id = ? AND user_id = ?",
            (upload_id, user["id"]),
        )
        row = await cur.fetchone()
    if not row:
        raise HTTPException(status_code=404, detail="Sesi upload tidak ditemukan")
    if row["upload_status"] != "uploading":
        raise HTTPException(status_code=409, detail="Upload sudah selesai")

    part_path = _safe_path(row["stored_path"])
    current_size = part_path.stat().st_size if part_path.exists() else 0
    if current_size != offset:
        raise HTTPException(
            status_code=409,
            detail=f"Offset tidak cocok (server={current_size}, dikirim={offset})",
        )

    _check_disk_guard(0)
    written = 0
    with part_path.open("ab") as f:
        async for piece in request.stream():
            if not piece:
                continue
            written += len(piece)
            if written > MAX_CHUNK_BYTES:
                raise HTTPException(status_code=413, detail="Ukuran chunk melebihi batas 16 MB per request")
            if current_size + written > row["size_bytes"]:
                raise HTTPException(status_code=400, detail="Data yang dikirim melebihi ukuran file awal")
            await asyncio.to_thread(f.write, piece)

    return {"upload_id": upload_id, "received_bytes": current_size + written, "chunk_bytes": written}


@router.post("/api/uploads/{upload_id}/complete")
async def complete_upload(upload_id: str, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        cur = await conn.execute(
            "SELECT * FROM attachments WHERE id = ? AND user_id = ?",
            (upload_id, user["id"]),
        )
        row = await cur.fetchone()
        if not row:
            raise HTTPException(status_code=404, detail="Sesi upload tidak ditemukan")
        if row["upload_status"] == "complete":
            return {"id": row["id"], "original_name": row["original_name"], "size_bytes": row["size_bytes"], "mime_type": row["mime_type"], "has_text": bool(row["extracted_text"])}

        part_path = _safe_path(row["stored_path"])
        actual_size = part_path.stat().st_size if part_path.exists() else 0
        if actual_size != row["size_bytes"]:
            raise HTTPException(
                status_code=400,
                detail=f"Ukuran file belum lengkap ({actual_size}/{row['size_bytes']} byte)",
            )

        raw_ext = Path(row["original_name"]).suffix.lower()
        safe_ext = raw_ext if SAFE_EXT_RE.match(raw_ext) else ""
        final_name = f"{upload_id}{safe_ext}"
        final_path = _safe_path(final_name)
        await asyncio.to_thread(os.replace, part_path, final_path)
        extracted = await asyncio.to_thread(_extract_text_sync, final_path, row["mime_type"], row["original_name"])

        await conn.execute(
            """
            UPDATE attachments
            SET stored_path = ?, extracted_text = ?, upload_status = 'complete'
            WHERE id = ? AND user_id = ?
            """,
            (final_name, extracted, upload_id, user["id"]),
        )
        await conn.commit()

    return {
        "id": upload_id,
        "original_name": row["original_name"],
        "mime_type": row["mime_type"],
        "size_bytes": actual_size,
        "has_text": bool(extracted),
    }


@router.get("/api/uploads/{upload_id}/download")
async def download_upload(
    upload_id: str,
    inline: int = Query(default=0),
    user: dict = Depends(require_user),
):
    async with get_db() as conn:
        cur = await conn.execute(
            "SELECT * FROM attachments WHERE id = ? AND user_id = ? AND upload_status = 'complete'",
            (upload_id, user["id"]),
        )
        row = await cur.fetchone()
    if not row:
        raise HTTPException(status_code=404, detail="File tidak ditemukan")

    file_path = _safe_path(row["stored_path"])
    if not file_path.is_file():
        raise HTTPException(status_code=404, detail="File fisik tidak ada di disk")

    is_inline = bool(inline) and row["mime_type"] in INLINE_IMAGE_MIMES
    headers = {"X-Content-Type-Options": "nosniff"}
    if is_inline:
        headers["Content-Disposition"] = f'inline; filename="{row["original_name"]}"'
        return FileResponse(str(file_path), media_type=row["mime_type"], headers=headers)
    return FileResponse(str(file_path), media_type="application/octet-stream", filename=row["original_name"], headers=headers)


@router.delete("/api/uploads/{upload_id}")
async def delete_upload(upload_id: str, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        cur = await conn.execute(
            "SELECT stored_path FROM attachments WHERE id = ? AND user_id = ?",
            (upload_id, user["id"]),
        )
        row = await cur.fetchone()
        if not row:
            raise HTTPException(status_code=404, detail="File tidak ditemukan")
        await conn.execute("DELETE FROM attachments WHERE id = ? AND user_id = ?", (upload_id, user["id"]))
        await conn.commit()

    file_path = _safe_path(row["stored_path"])
    if file_path.is_file():
        await asyncio.to_thread(file_path.unlink, missing_ok=True)
    return {"ok": True}
EOF
B. app/skills.py (#8 Slash Commands / & Upload SKILL.md ala Claude)
Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/skills.py
import re
import uuid

import aiosqlite
from fastapi import APIRouter, Depends, HTTPException
from fastapi.responses import PlainTextResponse
from pydantic import BaseModel, Field

from app.auth import require_user, require_user_csrf
from app.db import get_db, utc_now

router = APIRouter()

FRONTMATTER_RE = re.compile(r"^---\r?\n(.*?)\r?\n---\r?\n?", re.DOTALL)


def _slugify(raw: str) -> str:
    s = re.sub(r"[^a-zA-Z0-9]+", "-", raw.lower()).strip("-")
    return (s[:40] or "skill")


def parse_skill_md(raw: str) -> dict:
    meta: dict[str, str] = {}
    body = raw
    m = FRONTMATTER_RE.match(raw)
    if m:
        block = m.group(1)
        body = raw[m.end():].strip()
        for line in block.splitlines():
            if ":" not in line:
                continue
            k, v = line.split(":", 1)
            key = k.strip().lower()
            val = v.strip().strip('"').strip("'")
            if val.startswith("[") and val.endswith("]"):
                val = ", ".join(p.strip().strip('"').strip("'") for p in val[1:-1].split(",") if p.strip())
            meta[key] = val
    return {"meta": meta, "body": body}


def _build_full_md(name: str, description: str, triggers: str, content_md: str) -> str:
    if FRONTMATTER_RE.match(content_md.strip()):
        return content_md.strip() + "\n"
    return (
        f"---\n"
        f"name: {name}\n"
        f"description: {description}\n"
        f"triggers: {triggers}\n"
        f"---\n\n"
        f"{content_md.strip()}\n"
    )


class SkillSaveRequest(BaseModel):
    name: str = Field(default="", max_length=64)
    slug: str = Field(default="", max_length=48)
    description: str = Field(default="", max_length=240)
    triggers: str = Field(default="", max_length=160)
    content_md: str = Field(min_length=1, max_length=32000)
    is_global: bool = False


@router.get("/api/skills")
async def list_skills(user: dict = Depends(require_user)):
    async with get_db() as conn:
        cur = await conn.execute(
            """
            SELECT id, user_id, slug, name, description, triggers, content_md, is_global, created_at, updated_at
            FROM skills
            WHERE is_global = 1 OR user_id = ?
            ORDER BY is_global DESC, name ASC
            """,
            (user["id"],),
        )
        rows = [dict(r) for r in await cur.fetchall()]
    return {"skills": rows}


@router.post("/api/skills")
async def create_skill(req: SkillSaveRequest, user: dict = Depends(require_user_csrf)):
    if req.is_global and user["role"] != "admin":
        raise HTTPException(status_code=403, detail="Hanya admin yang bisa membuat Skill Global")

    parsed = parse_skill_md(req.content_md)
    meta = parsed["meta"]
    name = (req.name.strip() or meta.get("name", "")).strip()
    if not name:
        raise HTTPException(status_code=400, detail="Nama skill wajib diisi (atau tulis 'name:' di frontmatter)")

    slug = _slugify(req.slug.strip() or meta.get("slug", "") or name)
    description = (req.description.strip() or meta.get("description", "")).strip()[:240]
    triggers = (req.triggers.strip() or meta.get("triggers", "") or f"/{slug}").strip()[:160]
    full_md = _build_full_md(name, description, triggers, req.content_md)

    sid = uuid.uuid4().hex
    now = utc_now()
    owner_id = None if req.is_global else user["id"]

    async with get_db() as conn:
        try:
            await conn.execute(
                """
                INSERT INTO skills (id, user_id, slug, name, description, triggers, content_md, is_global, created_at, updated_at)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
                """,
                (sid, owner_id, slug, name, description, triggers, full_md, 1 if req.is_global else 0, now, now),
            )
            await conn.commit()
        except aiosqlite.IntegrityError:
            raise HTTPException(status_code=409, detail=f"Skill dengan slug '/{slug}' sudah ada.")

    return {
        "id": sid,
        "slug": slug,
        "name": name,
        "description": description,
        "triggers": triggers,
        "content_md": full_md,
        "is_global": 1 if req.is_global else 0,
    }


@router.put("/api/skills/{skill_id}")
async def update_skill(skill_id: str, req: SkillSaveRequest, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT * FROM skills WHERE id = ?", (skill_id,))
        row = await cur.fetchone()
        if not row:
            raise HTTPException(status_code=404, detail="Skill tidak ditemukan")
        if row["is_global"] and user["role"] != "admin":
            raise HTTPException(status_code=403, detail="Skill Global hanya bisa diubah admin")
        if not row["is_global"] and row["user_id"] != user["id"]:
            raise HTTPException(status_code=403, detail="Bukan pemilik skill ini")

        parsed = parse_skill_md(req.content_md)
        meta = parsed["meta"]
        name = (req.name.strip() or meta.get("name", "") or row["name"]).strip()
        slug = _slugify(req.slug.strip() or meta.get("slug", "") or row["slug"])
        description = (req.description.strip() or meta.get("description", "")).strip()[:240]
        triggers = (req.triggers.strip() or meta.get("triggers", "") or f"/{slug}").strip()[:160]
        full_md = _build_full_md(name, description, triggers, req.content_md)

        try:
            await conn.execute(
                """
                UPDATE skills
                SET slug = ?, name = ?, description = ?, triggers = ?, content_md = ?, updated_at = ?
                WHERE id = ?
                """,
                (slug, name, description, triggers, full_md, utc_now(), skill_id),
            )
            await conn.commit()
        except aiosqlite.IntegrityError:
            raise HTTPException(status_code=409, detail=f"Slug '/{slug}' sudah dipakai skill lain.")

    return {"ok": True, "id": skill_id, "slug": slug, "name": name}


@router.delete("/api/skills/{skill_id}")
async def delete_skill(skill_id: str, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 114 dari 151
FILE-INI          : part_114_dari_151.md
KATA-GLOBAL       : #478,035 s.d. #482,631 dari 650,101 kata
SHA256-ISI        : 6dddb44bbcdb
ID-KELUAR         : [BATAS-114]  --> cocokkan dengan ID-MASUK di awal part_115_dari_151.md
BERLANJUT-KE      : part_115_dari_151.md (dimulai di kata global #482,632)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... name} @router.delete("/api/skills/{skill_id}") async def delete_skill(skill_id: str, user: dict = Depends(require_user_csrf)): async with get_db() as conn:"
AWAL-BAGIAN-BARU  : "cur = await conn.execute("SELECT user_id, is_global FROM skills WHERE id = ?", (skill_id,)) row = ..."
=============================================================== -->
