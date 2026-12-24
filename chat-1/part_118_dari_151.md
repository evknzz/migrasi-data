<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 118 dari 151
FILE-INI          : part_118_dari_151.md
KATA-GLOBAL       : #496,410 s.d. #501,007 dari 650,101 kata (4,598 kata)
SHA256-ISI        : fb5d414ce76b
ID-MASUK          : [BATAS-117]  <-- cocokkan dengan ID-KELUAR di akhir part_117_dari_151.md
TERSAMBUNG-DARI   : part_117_dari_151.md (berakhir di kata global #496,409)
AKHIR-BAGIAN-LALU : "... <div class="modal-head"><h3>Ringkas &amp; Lanjutkan</h3><button class="icon-btn" data-close-modal="modal-summary" type="button">✕</button></div> <div class="modal-body"> <div id="summary-meta" class="info-card" style="margin-bottom:10px"></div> <div class="form-group">"
AWAL-BAGIAN-INI   : "<label>Ringkasan Konteks Aktif (otomatis disisipkan saat kirim pesan)</label> <textarea id="summary-textarea" class="field" rows="8" placeholder="Belum ada ringkasan..."></textarea> ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
          <label>Ringkasan Konteks Aktif (otomatis disisipkan saat kirim pesan)</label>
          <textarea id="summary-textarea" class="field" rows="8" placeholder="Belum ada ringkasan..."></textarea>
        </div>
        <div style="display:flex;gap:8px;flex-wrap:wrap;justify-content:space-between">
          <button id="btn-summary-run" class="btn btn-primary" type="button">✨ Buat Ringkasan AI</button>
          <div style="display:flex;gap:6px">
            <button id="btn-summary-clear" class="btn btn-danger btn-sm" type="button">Hapus</button>
            <button id="btn-summary-save" class="btn btn-sm" type="button">Simpan Manual</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: ADMIN -->
  <div id="modal-admin" class="modal-backdrop hidden">
    <div class="modal-card">
      <div class="modal-head"><h3>Panel Admin · Pengguna &amp; Invite Code</h3><button class="icon-btn" data-close-modal="modal-admin" type="button">✕</button></div>
      <div class="modal-body">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
          <strong style="font-size:0.86rem">Kode Undangan</strong>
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
3. Rebuild & Cek Fitur Gelombang 2
Biarkan COOKIE_SECURE=false dulu selama masih mengetes lewat SSH tunnel [http://127.0.0.1:3000](http://127.0.0.1:3000).

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
sleep 5
docker logs custom-chat --tail 20
curl -s http://127.0.0.1:3000/health; echo
curl -s -o /dev/null -w "UI: %{http_code}\n" http://127.0.0.1:3000/
curl -s -o /dev/null -w "W2CSS: %{http_code}\n" http://127.0.0.1:3000/static/css/wave2.css
curl -s -o /dev/null -w "W2JS: %{http_code}\n" http://127.0.0.1:3000/static/js/features.js
Verifikasi cepat setelah F5 di browser:

Ketik / di kolom pesan → popup autocomplete muncul (/kelola-skill, /ringkas). Buka Kelola & Upload SKILL.md, buat 1 skill tes (mis. /tes).

Klik ikon 📎, drag-and-drop file teks/gambar, atau Ctrl+V screenshot → chip progress tampil hingga selesai. (Catatan: jawaban AI & tombol "✨ Buat Ringkasan AI" baru aktif begitu 9router dijalankan di langkah berikutnya.)

4. Kirim Ini untuk Pasang 9router + hermes-agent + ai.evdev.my.id
Balas dengan dua hal berikut:

Output inspeksi repo 9router & hermes-agent:

Bash
cd /home/evankece325/homelab/ai-stack
echo "=== 9ROUTER COMPOSE ==="; cat 9router/docker-compose.yml
echo "=== 9ROUTER ENV ==="; cat 9router/.env.example
echo "=== 9ROUTER API ROUTES ==="; find 9router/src/app/api -maxdepth 3 -type f 2>/dev/null | sort | head -n 60
echo "=== HERMES COMPOSE ==="; cat hermes-agent/docker-compose.yml
echo "=== HERMES ENV KEYS ==="; grep -nE '^(# *)?(API_SERVER|OPENAI|HERMES_HOME|WEBAPP|DASHBOARD|CRON|GATEWAY|AUTH|TELEGRAM|DISCORD)' hermes-agent/.env.example | head -n 60
echo "=== HERMES DOCKERFILE TAIL ==="; tail -n 55 hermes-agent/Dockerfile
echo "=== HERMES GATEWAY FILES ==="; find hermes-agent/gateway -maxdepth 2 -name '*.py' 2>/dev/null | sort | head -n 40
Status domain ai.evdev.my.id: apakah Public Hostname ai.evdev.my.id → HTTP 127.0.0.1:3000 sudah ditambahkan di Cloudflare Zero Trust (dan tempelkan hasil curl -s [https://ai.evdev.my.id/health](https://ai.evdev.my.id/health); echo)? Begitu HTTPS jalan, kita langsung kembalikan COOKIE_SECURE=true.

ada bug, sekarang chat ai tidak muncul padahal sudah kirim pesan, dan histori chatku sebelumnya, ai nya tidak muncul

Ada 3 penyebab yang saling bertumpuk dan cocok langsung dengan tangkapan layar kamu:

9Router dan Hermes memang belum jalan — di pojok kanan atas terlihat ● 9Router dan ● Hermes sama-sama merah (dan dropdown model hanya menampilkan auto (9Router)). Selama kedua container ini belum hidup di jaringan ai_nw, tidak ada balasan AI yang bisa dihasilkan, jadi riwayat "halo, tolong jelaskan kamu berja..." memang hanya berisi pesanmu di database.

Race condition & penghapusan pesan error di app/chat.py — di kode Gelombang 2, backend menghapus baris pesan asisten jika upstream error tanpa teks (had_error and not content), sekaligus menjadwalkan _finalize_message() di background sesudah mengirim done. Akibatnya, saat app.js langsung memanggil syncCurrentConversation(false) begitu stream selesai, tampilan #messages-inner langsung tertimpa data SQLite yang kosong/belum sempat ter-commit — bahkan pesan peringatan error koneksi pun ikut hilang.

Cache JS browser (chat.js versi Gelombang 1 masih terpakai) — index.html belum memakai cache-busting (?v=...) dan main.py belum mengirim Cache-Control: no-cache. Kalau app.js baru bertemu chat.js lama, saat kamu mengirim pesan, handleSend() menghapus layar selamat datang lalu gagal di window.ChatUI.renderAttachmentsBar(...) — layar jadi kosong melompong dan header tetap di Obrolan Baru.

Langkah Perbaikan
Cek isi database & log custom-chat dulu
Jalankan di terminal evknz untuk memastikan apakah pesan sebelumnya tersimpan tanpa baris asisten atau sempat memunculkan error:

Bash
docker logs custom-chat --tail 30
docker exec custom-chat python -c "import glob, sqlite3; p=glob.glob('/app/data/*.db'); print('DB:', p); c=sqlite3.connect(p[0]); print('Convs:', c.execute('SELECT id,title,active_leaf_id FROM conversations').fetchall()); print('Msgs:', c.execute('SELECT conversation_id,role,actual_model,substr(content,1,40) FROM messages').fetchall())"
Verifikasi: Kamu melihat daftar baris di Convs dan Msgs (kemungkinan besar hanya ada role='user' tanpa baris role='assistant'), sekaligus melihat apakah ada error HTTP 500 atau ConnectError di log.

Terapkan patch perbaikan race condition, simpan pesan error, & cache-busting
Jalankan perintah berikut di evknz (akan berhenti dengan pesan jelas kalau ada file yang isinya tidak cocok):

Bash
python3 - <<'PYEOF'
from pathlib import Path

BASE = Path("/home/evankece325/homelab/ai-stack/custom-chat")

# 1. main.py: wajibkan browser validasi ulang file statis & index
main_p = BASE / "main.py"
main_src = main_p.read_text()
m_old = '    resp.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"\n    return resp'
m_new = (
    '    resp.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"\n'
    '    if request.url.path == "/" or request.url.path.startswith("/static/"):\n'
    '        resp.headers["Cache-Control"] = "no-cache, must-revalidate"\n'
    '    return resp'
)
if 'Cache-Control' not in main_src:
    assert m_old in main_src, "Baris target di main.py tidak ditemukan"
    main_p.write_text(main_src.replace(m_old, m_new, 1))

# 2. app/chat.py: commit sebelum 'done', simpan error koneksi sebagai catatan 'error', dan lewati catatan error saat kirim konteks ke LLM
chat_p = BASE / "app/chat.py"
chat_src = chat_p.read_text()

replacements = [
    (
        '    cur = await conn.execute(\n        "SELECT id, parent_id, role, content FROM messages WHERE conversation_id = ?",\n        (conv_id,),\n    )',
        '    cur = await conn.execute(\n        "SELECT id, parent_id, role, content, actual_model FROM messages WHERE conversation_id = ?",\n        (conv_id,),\n    )',
    ),
    (
        '    while curr and curr in by_id and curr not in visited:\n        visited.add(curr)\n        node = by_id[curr]\n        content = node["content"]',
        '    while curr and curr in by_id and curr not in visited:\n        visited.add(curr)\n        node = by_id[curr]\n        if node.get("actual_model") == "error":\n            curr = node["parent_id"]\n            continue\n        content = node["content"]',
    ),
    (
        'state = {"content": "", "thinking": "", "actual_model": "", "error": False}',
        'state = {"content": "", "thinking": "", "actual_model": "", "error": False, "error_msg": ""}',
    ),
    (
        '                            state["error"] = True\n                            await queue.put(_sse_event("error", {"message": f"Upstream {resp.status_code}: {raw_err}"}))',
        '                            msg_e = f"Upstream {resp.status_code}: {raw_err}"\n                            state["error"] = True\n                            state["error_msg"] = msg_e\n                            await queue.put(_sse_event("error", {"message": msg_e}))',
    ),
    (
        '                state["error"] = True\n                target = "Hermes Agent" if mode == "hermes" else "9Router"\n                await queue.put(_sse_event("error", {"message": f"Tidak bisa terhubung ke {target} ({url})"}))',
        '                target = "Hermes Agent" if mode == "hermes" else "9Router"\n                msg_e = f"Tidak bisa terhubung ke {target} ({url})"\n                state["error"] = True\n                state["error_msg"] = msg_e\n                await queue.put(_sse_event("error", {"message": msg_e}))',
    ),
    (
        '                state["error"] = True\n                await queue.put(_sse_event("error", {"message": f"Stream terputus: {str(exc)[:200]}"}))',
        '                msg_e = f"Stream terputus: {str(exc)[:200]}"\n                state["error"] = True\n                state["error_msg"] = msg_e\n                await queue.put(_sse_event("error", {"message": msg_e}))',
    ),
    (
        '        try:\n'
        '            while True:\n'
        '                try:\n'
        '                    item = await asyncio.wait_for(queue.get(), timeout=15.0)\n'
        '                except asyncio.TimeoutError:\n'
        '                    yield ": ping\\n\\n"\n'
        '                    continue\n'
        '                if item is None:\n'
        '                    break\n'
        '                yield item\n'
        '            if not state["error"]:\n'
        '                yield _sse_event(\n'
        '                    "done",\n'
        '                    {\n'
        '                        "assistant_message_id": assistant_msg_id,\n'
        '                        "actual_model": state["actual_model"] or requested_model,\n'
        '                        "tokens_est": _estimate_tokens(state["content"]),\n'
        '                    },\n'
        '                )\n'
        '        finally:\n'
        '            if not producer.done():\n'
        '                producer.cancel()\n'
        '            task = asyncio.create_task(\n'
        '                _finalize_message(\n'
        '                    assistant_msg_id,\n'
        '                    conv_id,\n'
        '                    user["id"],\n'
        '                    state["content"],\n'
        '                    state["thinking"],\n'
        '                    state["actual_model"] or requested_model,\n'
        '                    update_leaf=not req.skip_user_save,\n'
        '                    had_error=state["error"],\n'
        '                )\n'
        '            )\n'
        '            _bg_tasks.add(task)\n'
        '            task.add_done_callback(_bg_tasks.discard)',
        '        finalized = False\n'
        '        try:\n'
        '            while True:\n'
        '                try:\n'
        '                    item = await asyncio.wait_for(queue.get(), timeout=15.0)\n'
        '                except asyncio.TimeoutError:\n'
        '                    yield ": ping\\n\\n"\n'
        '                    continue\n'
        '                if item is None:\n'
        '                    break\n'
        '                yield item\n'
        '            final_text = state["content"]\n'
        '            actual_m = state["actual_model"] or requested_model\n'
        '            if state["error"] and not final_text and state["error_msg"]:\n'
        '                final_text = f"> ⚠ {state[\'error_msg\']}"\n'
        '                actual_m = "error"\n'
        '            await _finalize_message(\n'
        '                assistant_msg_id,\n'
        '                conv_id,\n'
        '                user["id"],\n'
        '                final_text,\n'
        '                state["thinking"],\n'
        '                actual_m,\n'
        '                update_leaf=not req.skip_user_save,\n'
        '                had_error=state["error"] and not final_text,\n'
        '            )\n'
        '            finalized = True\n'
        '            if not state["error"]:\n'
        '                yield _sse_event(\n'
        '                    "done",\n'
        '                    {\n'
        '                        "assistant_message_id": assistant_msg_id,\n'
        '                        "actual_model": actual_m,\n'
        '                        "tokens_est": _estimate_tokens(final_text),\n'
        '                    },\n'
        '                )\n'
        '        finally:\n'
        '            if not producer.done():\n'
        '                producer.cancel()\n'
        '            if not finalized:\n'
        '                final_text = state["content"]\n'
        '                actual_m = state["actual_model"] or requested_model\n'
        '                if state["error"] and not final_text and state["error_msg"]:\n'
        '                    final_text = f"> ⚠ {state[\'error_msg\']}"\n'
        '                    actual_m = "error"\n'
        '                task = asyncio.create_task(\n'
        '                    _finalize_message(\n'
        '                        assistant_msg_id,\n'
        '                        conv_id,\n'
        '                        user["id"],\n'
        '                        final_text,\n'
        '                        state["thinking"],\n'
        '                        actual_m,\n'
        '                        update_leaf=not req.skip_user_save,\n'
        '                        had_error=state["error"] and not final_text,\n'
        '                    )\n'
        '                )\n'
        '                _bg_tasks.add(task)\n'
        '                task.add_done_callback(_bg_tasks.discard)',
    ),
]
if '"error_msg"' not in chat_src:
    for old, new in replacements:
        assert old in chat_src, f"Target tidak ditemukan di app/chat.py: {old[:60]!r}"
        chat_src = chat_src.replace(old, new, 1)
    chat_p.write_text(chat_src)

# 3. static/js/app.js: cegah crash jika renderAttachmentsBar belum termuat
app_p = BASE / "static/js/app.js"
app_src = app_p.read_text()
a_old = "const attBar = window.ChatUI.renderAttachmentsBar(extras.attachments);"
a_new = 'const attBar = typeof window.ChatUI.renderAttachmentsBar === "function" ? window.ChatUI.renderAttachmentsBar(extras.attachments) : null;'
if a_old in app_src:
    app_p.write_text(app_src.replace(a_old, a_new, 1))

# 4. static/index.html: cache-busting CSS & JS lokal
idx_p = BASE / "static/index.html"
idx_src = idx_p.read_text()
for path in [
    "/static/css/themes.css",
    "/static/css/base.css",
    "/static/css/wave2.css",
    "/static/js/chat.js",
    "/static/js/features.js",
    "/static/js/app.js",
]:
    idx_src = idx_src.replace(f'"{path}"', f'"{path}?v=2.1"')
idx_p.write_text(idx_src)

print("PATCH OK")
PYEOF
(Kalau muncul PermissionError, jalankan dengan sudo python3 - <<'PYEOF'.)
Verifikasi: Baris terakhir mencetak PATCH OK tanpa error AssertionError.

Rebuild custom-chat dan cek header anti-cache

Bash
cd /home/evankece325/homelab/ai-stack
docker compose up -d --build custom-chat
sleep 5
curl -sI http://127.0.0.1:3000/static/js/chat.js | grep -iE 'http/|cache-control'
curl -s http://127.0.0.1:3000/health; echo
Verifikasi: Respons menampilkan HTTP/1.1 200 OK, header cache-control: no-cache, must-revalidate, dan {"status":"ok"}.

Hard refresh browser & tes ulang pengiriman
Di tab [http://127.0.0.1:3000](http://127.0.0.1:3000), tekan Ctrl + Shift + R (hard refresh) supaya Chrome membuang cache chat.js versi lama, lalu buka DevTools (F12) → tab Console dan coba kirim satu pesan tes.
Verifikasi: Layar tidak lagi kosong melompong — pesanmu langsung muncul di kanan, dan selama 9Router masih merah, muncul kartu balasan berisi ⚠ Tidak bisa terhubung ke 9Router ([http://9](http://9)router:20128/v1/chat/completions) dengan badge error yang tetap bertahan setelah kamu refresh halaman (F5).

Biar 9Router & Hermes Segera Hijau (Balasan AI Benar-Benar Jalan)
Kalau setelah langkah 4 masih ada teks merah di tab Console (F12), tempelkan error-nya (atau kirim screenshot-nya) bersama hasil cek langkah 1. Sekalian tempelkan output inspeksi kedua repo ini supaya saya langsung susunkan docker-compose.yml lengkap untuk menyalakan 9router dan hermes-agent:

Bash
cd /home/evankece325/homelab/ai-stack
echo "=== 9ROUTER COMPOSE ==="; cat 9router/docker-compose.yml
echo "=== 9ROUTER ENV ==="; cat 9router/.env.example
echo "=== 9ROUTER API ROUTES ==="; find 9router/src/app/api -maxdepth 3 -type f 2>/dev/null | sort | head -n 60
echo "=== HERMES COMPOSE ==="; cat hermes-agent/docker-compose.yml
echo "=== HERMES ENV KEYS ==="; grep -nE '^(# *)?(API_SERVER|OPENAI|HERMES_HOME|WEBAPP|DASHBOARD|CRON|GATEWAY|AUTH|TELEGRAM|DISCORD)' hermes-agent/.env.example | head -n 60
echo "=== HERMES DOCKERFILE TAIL ==="; tail -n 55 hermes-agent/Dockerfile
echo "=== HERMES GATEWAY FILES ==="; find hermes-agent/gateway -maxdepth 2 -name '*.py' 2>/dev/null | sort | head -n 40
root@evknz:/home/evankece325/homelab/ai-stack# docker logs custom-chat --tail 30

docker exec custom-chat python -c "import glob, sqlite3; p=glob.glob('/app/data/*.db'); print('DB:', p); c=sqlite3.connect(p[0]); print('Convs:', c.execute('SELECT id,title,active_leaf_id FROM conversations').fetchall()); print('Msgs:', c.execute('SELECT conversation_id,role,actual_model,substr(content,1,40) FROM messages').fetchall())"

INFO: 172.24.0.1:37794 - "GET /static/js/chat.js HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:37810 - "GET /static/js/features.js HTTP/1.1" 200 OK

INFO: 172.24.0.1:37786 - "GET /static/js/app.js HTTP/1.1" 200 OK

INFO: 172.24.0.1:37786 - "GET /api/auth/config HTTP/1.1" 200 OK

INFO: 172.24.0.1:37786 - "GET /api/auth/me HTTP/1.1" 200 OK

INFO: 172.24.0.1:37786 - "GET /api/preferences HTTP/1.1" 200 OK

INFO: 172.24.0.1:37794 - "GET /api/skills HTTP/1.1" 404 Not Found

INFO: 172.24.0.1:37810 - "GET /api/folders HTTP/1.1" 200 OK

INFO: 172.24.0.1:37826 - "GET /api/conversations HTTP/1.1" 200 OK

INFO: 172.24.0.1:37822 - "GET /api/personas HTTP/1.1" 200 OK

INFO: 172.24.0.1:37786 - "GET /api/models HTTP/1.1" 200 OK

INFO: 172.24.0.1:37832 - "GET /api/status HTTP/1.1" 200 OK

INFO: 172.24.0.1:43746 - "GET /api/conversations/4b65386e02f34aa6b918985eb6265347 HTTP/1.1" 200 OK

INFO: 172.24.0.1:43746 - "GET /api/conversations HTTP/1.1" 200 OK

INFO: 172.24.0.1:49416 - "GET / HTTP/1.1" 200 OK

INFO: 172.24.0.1:49416 - "GET /static/css/wave2.css HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:49428 - "GET /static/js/features.js HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:49444 - "GET /static/js/app.js HTTP/1.1" 304 Not Modified

INFO: 172.24.0.1:49444 - "GET /api/auth/config HTTP/1.1" 200 OK

INFO: 172.24.0.1:49444 - "GET /api/auth/me HTTP/1.1" 200 OK

INFO: 172.24.0.1:49444 - "GET /api/preferences HTTP/1.1" 200 OK

INFO: 172.24.0.1:49416 - "GET /api/personas HTTP/1.1" 200 OK

INFO: 172.24.0.1:49470 - "GET /api/skills HTTP/1.1" 404 Not Found

INFO: 172.24.0.1:49428 - "GET /api/folders HTTP/1.1" 200 OK

INFO: 172.24.0.1:49450 - "GET /api/conversations HTTP/1.1" 200 OK

INFO: 172.24.0.1:49444 - "GET /api/models HTTP/1.1" 200 OK

INFO: 172.24.0.1:49456 - "GET /api/status HTTP/1.1" 200 OK

INFO: 172.24.0.1:49456 - "GET /api/conversations/4b65386e02f34aa6b918985eb6265347 HTTP/1.1" 200 OK

INFO: 172.24.0.1:49456 - "GET /api/conversations HTTP/1.1" 200 OK

INFO: 172.24.0.1:49456 - "GET /api/conversations HTTP/1.1" 200 OK

DB: ['/app/data/chat.db']

Convs: [('4b65386e02f34aa6b918985eb6265347', 'halo, tolong jelaskan kamu berjalan menggunakan apa?', None)]

Msgs: [('4b65386e02f34aa6b918985eb6265347', 'user', '', 'halo, tolong jelaskan kamu berjalan meng')]

root@evknz:/home/evankece325/homelab/ai-stack#

Log dan isi database kamu menunjukkan tiga penyebab pasti (jangan jalankan skrip patch python3 dari pesan sebelumnya, karena skrip itu ditulis untuk file backend Gelombang 2 yang ternyata belum terpasang):

Backend Gelombang 2 belum masuk ke container — terlihat dari GET /api/skills HTTP/1.1 404 Not Found. File uploads.py, skills.py, exports.py, chat.py, dan main.py versi baru belum terpasang/ter-build.

Browser masih memakai chat.js versi Gelombang 1 — terlihat dari GET /static/js/chat.js HTTP/1.1 304 Not Modified sementara features.js dan app.js sudah versi baru (200 OK). Saat kamu menekan Kirim, app.js mengosongkan kartu sambutan lalu berhenti di window.ChatUI.renderAttachmentsBar(...) (tidak ada di chat.js lama), sehingga layar jadi kosong, judul tetap Obrolan Baru, dan POST /api/chat tidak pernah terkirim.

Riwayat lama memang tidak punya baris balasan AI — di /app/data/chat.db, percakapan 4b65386e02f34aa6b918985eb6265347 hanya menyimpan 1 baris role='user' (active_leaf_id=None) karena 9Router dan Hermes belum dijalankan (indikator merah) dan app/chat.py lama menghapus baris asisten jika koneksi upstream gagal.

Ikuti 4 langkah ini secara berurutan di terminal root@evknz:/home/evankece325/homelab/ai-stack#:

Pasang seluruh Backend Gelombang 2 yang sudah dipatch
Blok ini langsung menulis uploads.py, skills.py, exports.py, chat.py (sudah menyimpan error koneksi sebagai kartu error dan commit ke SQLite sebelum event done), serta main.py (dengan header anti-cache Cache-Control: no-cache, must-revalidate).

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
MAX_CHUNK_BYTES = 16 * 1024 * 1024
MAX_TEXT_EXTRACT_BYTES = 65536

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
async def list_uploads(conversation_id: str | None = None, user: dict = Depends(require_user)):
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
                raise HTTPException(status_code=413, detail=f"Kuota penyimpanan akun penuh ({u_row['storage_quota_mb']} MB).")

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
        raise HTTPException(status_code=409, detail=f"Offset tidak cocok (server={current_size}, dikirim={offset})")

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
        cur = await conn.execute("SELECT * FROM attachments WHERE id = ? AND user_id = ?", (upload_id, user["id"]))
        row = await cur.fetchone()
        if not row:
            raise HTTPException(status_code=404, detail="Sesi upload tidak ditemukan")
        if row["upload_status"] == "complete":
            return {"id": row["id"], "original_name": row["original_name"], "size_bytes": row["size_bytes"], "mime_type": row["mime_type"], "has_text": bool(row["extracted_text"])}

        part_path = _safe_path(row["stored_path"])
        actual_size = part_path.stat().st_size if part_path.exists() else 0
        if actual_size != row["size_bytes"]:
            raise HTTPException(status_code=400, detail=f"Ukuran file belum lengkap ({actual_size}/{row['size_bytes']} byte)")

        raw_ext = Path(row["original_name"]).suffix.lower()
        safe_ext = raw_ext if SAFE_EXT_RE.match(raw_ext) else ""
        final_name = f"{upload_id}{safe_ext}"
        final_path = _safe_path(final_name)
        await asyncio.to_thread(os.replace, part_path, final_path)
        extracted = await asyncio.to_thread(_extract_text_sync, final_path, row["mime_type"], row["original_name"])

        await conn.execute(
            "UPDATE attachments SET stored_path = ?, extracted_text = ?, upload_status = 'complete' WHERE id = ? AND user_id = ?",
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
async def download_upload(upload_id: str, inline: int = Query(default=0), user: dict = Depends(require_user)):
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
        cur = await conn.execute("SELECT stored_path FROM attachments WHERE id = ? AND user_id = ?", (upload_id, user["id"]))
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
    return f"---\nname: {name}\ndescription: {description}\ntriggers: {triggers}\n---\n\n{content_md.strip()}\n"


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

    return {"id": sid, "slug": slug, "name": name, "description": description, "triggers": triggers, "content_md": full_md, "is_global": 1 if req.is_global else 0}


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
                "UPDATE skills SET slug = ?, name = ?, description = ?, triggers = ?, content_md = ?, updated_at = ? WHERE id = ?",
                (slug, name, description, triggers, full_md, utc_now(), skill_id),
            )
            await conn.commit()
        except aiosqlite.IntegrityError:
            raise HTTPException(status_code=409, detail=f"Slug '/{slug}' sudah dipakai skill lain.")

    return {"ok": True, "id": skill_id, "slug": slug, "name": name}


@router.delete("/api/skills/{skill_id}")
async def delete_skill(skill_id: str, user: dict = Depends(require_user_csrf)):
    async with get_db() as conn:
        cur = await conn.execute("SELECT user_id, is_global FROM skills WHERE id = ?", (skill_id,))
        row = await cur.fetchone()
        if not row:
            raise HTTPException(status_code=404, detail="Skill tidak ditemukan")
        if row["is_global"] and user["role"] != "admin":
            raise HTTPException(status_code=403, detail="Skill Global hanya bisa dihapus admin")
        if not row["is_global"] and row["user_id"] != user["id"]:
            raise HTTPException(status_code=403, detail="Bukan pemilik skill ini")
        await conn.execute("DELETE FROM skills WHERE id = ?", (skill_id,))
        await conn.commit()
    return {"ok": True}


@router.get("/api/skills/{skill_id}/download")
async def download_skill(skill_id: str, user: dict = Depends(require_user)):
    async with get_db() as conn:
        cur = await conn.execute(
            "SELECT slug, content_md FROM skills WHERE id = ? AND (is_global = 1 OR user_id = ?)",
            (skill_id, user["id"]),
        )
        row = await cur.fetchone()
    if not row:
        raise HTTPException(status_code=404, detail="Skill tidak ditemukan")
    return PlainTextResponse(
        row["content_md"],
        media_type="text/markdown; charset=utf-8",
        headers={"Content-Disposition": f'attachment; filename="{row["slug"]}.md"'},
    )
EOF

cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/exports.py
import html
import json
import re

from fastapi import APIRouter, Depends, HTTPException, Query
from fastapi.responses import HTMLResponse, PlainTextResponse

from app.auth import require_user
from app.db import get_db

router = APIRouter()


def _safe_slug(title: str) -> str:
    s = re.sub(r"[^a-zA-Z0-9_-]+", "-", title.lower()).strip("-")
    return (s[:48] or "obrolan")


async def _get_conv_and_messages(conn, conv_id: str, user_id: str, branch: str):
    cur = await conn.execute("SELECT * FROM conversations WHERE id = ? AND user_id = ?", (conv_id, user_id))
    conv = await cur.fetchone()
    if not conv:
        raise HTTPException(status_code=404, detail="Percakapan tidak ditemukan")
    conv = dict(conv)

    cur_m = await conn.execute("SELECT * FROM messages WHERE conversation_id = ? ORDER BY created_at ASC", (conv_id,))
    all_msgs = [dict(r) for r in await cur_m.fetchall()]

    if branch == "all" or not conv.get("active_leaf_id"):
        return conv, all_msgs

    by_id = {m["id"]: m for m in all_msgs}
    chain = []
    visited = set()
    curr = conv["active_leaf_id"]
    while curr and curr in by_id and curr not in visited:
        visited.add(curr)
        chain.append(by_id[curr])
        curr = by_id[curr].get("parent_id")
    chain.reverse()
    return conv, chain


@router.get("/api/conversations/{conv_id}/export")
async def export_conversation(
    conv_id: str,
    style: str = Query(default="human", pattern="^(human|ai|html|json)$"),
    branch: str = Query(default="active", pattern="^(active|all)$"),
    download: int = Query(default=1),
    user: dict = Depends(require_user),
):
    async with get_db() as conn:
        conv, msgs = await _get_conv_and_messages(conn, conv_id, user["id"], branch)
        cur_a = await conn.execute(
            "SELECT id, message_id, original_name, mime_type, size_bytes FROM attachments WHERE conversation_id = ? AND user_id = ? AND upload_status = 'complete'",
            (conv_id, user["id"]),
        )
        attachments = [dict(r) for r in await cur_a.fetchall()]

    slug = _safe_slug(conv["title"])
    atts_by_msg: dict[str, list[dict]] = {}
    for a in attachments:
        if a.get("message_id"):
            atts_by_msg.setdefault(a["message_id"], []).append(a)

    if style == "json":
        payload = json.dumps(
            {"format": "evknz-ai-export-v1", "conversation": conv, "branch": branch, "messages": msgs, "attachments": attachments},
            ensure_ascii=False,
            indent=2,
        )
        headers = {"Content-Disposition": f'attachment; filename="{slug}.json"'} if download else {}
        return PlainTextResponse(payload, media_type="application/json; charset=utf-8", headers=headers)

    if style == "ai":
        lines = [
            "Lanjutkan percakapan berikut secara alami tanpa mengatakan 'berdasarkan handoff'.",
            "",
            f'<conversation_handoff title="{html.escape(conv["title"], quote=True)}" mode="{conv["mode"]}">',
        ]
        if conv.get("summary_context"):
            lines += ["<summary>", conv["summary_context"].strip(), "</summary>"]
        for m in msgs:
            model_attr = f' model="{html.escape(m.get("actual_model") or m.get("requested_model") or "", quote=True)}"' if m["role"] == "assistant" else ""
            lines.append(f'<turn role="{m["role"]}"{model_attr}>')
            for a in atts_by_msg.get(m["id"], []):
                lines.append(f'[Lampiran: {a["original_name"]} ({a["size_bytes"]} byte)]')
            lines.append(m["content"].strip())
            lines.append("</turn>")
        lines.append("</conversation_handoff>")
        headers = {"Content-Disposition": f'attachment; filename="{slug}-ai-handoff.md"'} if download else {}
        return PlainTextResponse("\n".join(lines) + "\n", media_type="text/markdown; charset=utf-8", headers=headers)

    if style == "html":
        blocks = []
        if conv.get("summary_context"):
            blocks.append(f'<section class="summary"><strong>Ringkasan Konteks</strong><p>{html.escape(conv["summary_context"])}</p></section>')
        for m in msgs:
            role_label = "Kamu" if m["role"] == "user" else f"AI ({m.get('actual_model') or m.get('requested_model') or 'model'})"
            cls = "user" if m["role"] == "user" else "ai"
            att_html = "".join(f'<div class="att">📎 {html.escape(a["original_name"])} ({a["size_bytes"]} byte)</div>' for a in atts_by_msg.get(m["id"], []))
            blocks.append(f'<article class="msg {cls}"><div class="role">{html.escape(role_label)}</div>{att_html}<div class="body">{html.escape(m["content"])}</div></article>')
        doc = f"""<!doctype html>
<html lang="id"><head><meta charset="utf-8"><title>{html.escape(conv["title"])}</title>
<style>
  body {{ font-family: system-ui, -apple-system, sans-serif; max-width: 820px; margin: 32px auto; padding: 0 20px; color: #1f2937; line-height: 1.6; }}
  h1 {{ margin-bottom: 4px; font-size: 1.5rem; }} .meta {{ color: #6b7280; font-size: 0.85rem; margin-bottom: 24px; }}
  .summary {{ background: #f3f4f6; padding: 12px 16px; border-radius: 10px; margin-bottom: 18px; white-space: pre-wrap; }}
  .msg {{ padding: 14px 16px; border-radius: 12px; margin-bottom: 14px; border: 1px solid #e5e7eb; }}
  .msg.user {{ background: #eff6ff; border-color: #bfdbfe; }}
  .role {{ font-size: 0.78rem; font-weight: 700; text-transform: uppercase; color: #4b5563; margin-bottom: 6px; }}
  .att {{ font-size: 0.8rem; color: #374151; margin-bottom: 6px; }}
  .body {{ white-space: pre-wrap; word-wrap: break-word; font-size: 0.94rem; }}
  @media print {{ body {{ margin: 0; }} .msg {{ break-inside: avoid; }} }}
</style></head><body>
<h1>{html.escape(conv["title"])}</h1>
<div class="meta">Diekspor dari evknz AI · Diperbarui: {html.escape(conv["updated_at"])}</div>
{"".join(blocks)}
</body></html>"""
        headers = {"Content-Disposition": f'attachment; filename="{slug}.html"'} if download else {}
        return HTMLResponse(doc, headers=headers)

    lines = [f"# {conv['title']}", "", f"- **Diperbarui:** {conv['updated_at']}", f"- **Mode:** {conv['mode']}", ""]
    if conv.get("summary_context"):
        lines += ["## Ringkasan Konteks", "", conv["summary_context"].strip(), ""]
    for m in msgs:
        heading = "### Kamu" if m["role"] == "user" else f"### AI · `{m.get('actual_model') or m.get('requested_model') or 'model'}`"
        lines += [heading, ""]
        for a in atts_by_msg.get(m["id"], []):
            lines.append(f"> 📎 Lampiran: `{a['original_name']}` ({a['size_bytes']} byte)")
        if atts_by_msg.get(m["id"]):
            lines.append("")
        lines += [m["content"].strip(), ""]
    headers = {"Content-Disposition": f'attachment; filename="{slug}.md"'} if download else {}
    return PlainTextResponse("\n".join(lines), media_type="text/markdown; charset=utf-8", headers=headers)
EOF

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 118 dari 151
FILE-INI          : part_118_dari_151.md
KATA-GLOBAL       : #496,410 s.d. #501,007 dari 650,101 kata
SHA256-ISI        : fb5d414ce76b
ID-KELUAR         : [BATAS-118]  --> cocokkan dengan ID-MASUK di awal part_119_dari_151.md
BERLANJUT-KE      : part_119_dari_151.md (dimulai di kata global #501,008)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... headers = {"Content-Disposition": f'attachment; filename="{slug}.md"'} if download else {} return PlainTextResponse("\n".join(lines), media_type="text/markdown; charset=utf-8", headers=headers) EOF"
AWAL-BAGIAN-BARU  : "cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/chat.py import asyncio import base64 import json import os import uuid from ..."
=============================================================== -->
