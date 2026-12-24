<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 110 dari 151
FILE-INI          : part_110_dari_151.md
KATA-GLOBAL       : #459,651 s.d. #464,244 dari 650,101 kata (4,594 kata)
SHA256-ISI        : 0ae8f3c47893
ID-MASUK          : [BATAS-109]  <-- cocokkan dengan ID-KELUAR di akhir part_109_dari_151.md
TERSAMBUNG-DARI   : part_109_dari_151.md (berakhir di kata global #459,650)
AKHIR-BAGIAN-LALU : "... fitur lengkap layaknya AI chatbot modern. 1. Arah Desain: Gaya Claude + Improvisasi Identitas Sendiri"
AWAL-BAGIAN-INI   : "Agar tetap terasa nyaman dan tenang seperti Claude namun jelas berbeda secara visual, pondasinya mengambil ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Agar tetap terasa nyaman dan tenang seperti Claude namun jelas berbeda secara visual, pondasinya mengambil kenyamanan tata letak (area baca lapang, sidebar kiri tipis yang bisa dilipat, serta kotak input melayang), lalu diubah pada empat titik utama:

Material & palet warna: Alih-alih tampilan datar krem polos ala Claude, gunakan estetika Liquid Glass dengan 3 tema yang konsisten dengan evdev.my.id (Gelap, Biru Muda, dan Natal) menggunakan efek frosted blur halus, garis tepi tipis bercahaya lembut, dan tipografi modern yang bersih.   
gemini-code-1797690966329.md

Komposer input terintegrasi: Di dalam kotak input bagian bawah disematkan tombol toggle berbentuk pill untuk berpindah instan antara Chat Cepat (9Router) dan Agent Mode (Hermes), lengkap dengan dropdown model aktif serta indikator kapasitas token—jadi terasa lebih seperti command bar daripada kotak teks polos.

Workbench Drawer di sisi kanan: Bukan popup Artifacts melayang ala Claude, melainkan laci geser ramping dengan tab Memori Hermes, Preview Kode/HTML, dan Status/Skill agar semua konteks kerja berada di satu layar.

Header minimalis ber-status langsung: Menampilkan judul obrolan di tengah dan indikator titik status ringan (9Router / Hermes online) di pojok kanan tanpa membuat layar terasa ramai.

2. Rancangan Jembatan Akses ai.evdev.my.id
Alur yang paling aman dan rapi untuk menjadikan ai.evdev.my.id sebagai pintu masuk tunggal ke Custom Web Chat:

Browser → Cloudflare Tunnel (ai.evdev.my.id) → Cloudflare Access (email allowlist/OTP) → custom-chat (127.0.0.1:3000 di ai_nw) → FastAPI BFF → 9Router (:20128) & Hermes (:8642)

Lapisan keamanan ganda: Cloudflare Access menjaga pintu depan domain, sementara backend FastAPI tetap memakai autentikasi sesi cookie HttpOnly; SameSite=Strict (tidak menyimpan password/API key di localStorage maupun JavaScript).

Anti-buffer untuk streaming: FastAPI mengirim header X-Accel-Buffering: no agar jawaban streaming SSE tidak tertahan di Cloudflare maupun Nginx Proxy Manager.

Posisi Dashboard 9Router & endpoint /v1/*: Supaya ai.evdev.my.id tidak ikut membuka panel admin 9Router ke publik, jalur paling aman adalah tetap mengakses dashboard 9Router dan /v1/* lewat tailscale serve atau SSH port forwarding. Jika nanti tetap ingin membuka API untuk coding tools dari luar Tailscale, siapkan aturan bypass khusus yang dijaga Service Token, REQUIRE_API_KEY, dan password baru (bukan 123456).

Prasyarat teknis: Di evknz nanti perlu dipastikan Cloudflare Tunnel sudah berbentuk named tunnel permanen (bukan quick-tunnel) supaya ai.evdev.my.id tidak berubah setiap server restart.


gemini-code-1797690966329.md
3. 14 Saran Fitur AI Chatbot (Disesuaikan dengan evknz)
Semua saran di bawah dikelompokkan agar mudah kamu pilih berdasarkan nomor, lengkap dengan estimasi beban untuk spesifikasi i3-1115G4 dan HDD 500GB:

A. Pengalaman Chat & Multimodal

Streaming SSE + Stop/Batal & Regenerate jawaban (Ringan) — bisa menghentikan output AI di tengah jalan (AbortController) dan mengulang jawaban dengan model atau mode lain tanpa mengetik ulang prompt.

Markdown lengkap + Highlight kode + Copy + Live Preview HTML/SVG (Ringan) — setiap blok kode memiliki label bahasa dan tombol salin; jika AI menghasilkan HTML/CSS/SVG, pratinjaunya langsung tampil di iframe terisolasi pada panel kanan.

Upload & tempel (Ctrl+V) gambar, kode, dan dokumen teks (Sedang) — praktis untuk menempel screenshot error atau melampirkan file .py, .sql, .log, dan .md, dengan batas ukuran (mis. maks. 2–5 MB) agar tidak membebani penyimpanan dan RAM.

Edit pesan terkirim & Branching percakapan (Ringan) — mengubah prompt sebelumnya untuk mencoba arah diskusi baru sambil tetap menyimpan jalur jawaban lamanya.

Preset Persona / System Prompt per obrolan (Ringan) — pilihan cepat gaya respons seperti Singkat/Padat, Tutor Koding, Debug Linux/Docker, atau Rapikan Laporan, ditambah opsi instruksi kustom per chat.

B. Manajemen Riwayat & Produktivitas
6. Folder/Tag, Pin, Rename, & Pencarian cepat (Ctrl+K) (Ringan) — menjaga riwayat SQLite WAL tetap rapi (bisa dipisah antara tugas kuliah, urusan server Minecraft, dan eksperimen AI) dengan pencarian isi pesan berbasis SQLite FTS5.
7. Export percakapan ke .md atau .json (Ringan) — satu klik untuk mengunduh seluruh isi obrolan menjadi catatan Markdown bersih (siap dipakai untuk laporan praktikum atau dokumentasi proyek).
8. Pintasan Slash Commands (/) (Ringan) — mengetik / di kotak input membuka pustaka prompt buatan sendiri (mis. /review-sql, /explain-log, /ringkas, /docker).
9. Indikator panjang konteks & kompresi riwayat otomatis (Ringan) — memberi peringatan saat obrolan sudah terlalu panjang dan menawarkan tombol "Ringkas & Lanjutkan" agar kuota token tetap irit.   
gemini-code-1797690966329.md

C. Integrasi Khusus 9Router & Hermes Agent
10. Panel Memori & Skill Hermes lengkap (Ringan) — menampilkan MEMORY.md (batas 2.200 karakter), USER.md (batas 1.375 karakter), serta daftar SKILL.md secara read-only lengkap dengan pencarian dan indikator pemakaian kapasitas.
11. Mode Bandingkan 2 Model (Side-by-Side) (Sedang) — mengirim satu prompt ke dua model 9Router sekaligus untuk membandingkan akurasi, gaya, atau kecepatan jawabannya secara berdampingan (dibatasi maksimal 2 paralel agar CPU tidak penuh).
12. Lencana Transparansi Fallback & Routing 9Router (Sedang) — menampilkan model aktual yang menjawab di bawah setiap pesan (sangat berguna ketika combo auto-fallback berpindah dari langganan ke model murah/gratis), ditambah widget sisa kuota bila route API internal 9Router sudah terverifikasi di repo hasil clone.
13. Blok Collapsible Langkah Agen (Mode Hermes) (Sedang) — saat Hermes mengeksekusi perintah, mencari memori, atau memproses tugas multi-langkah, tampilkan status progresnya dalam blok lipat agar kamu tidak menatap indikator loading kosong (menyesuaikan format stream endpoint :8642 hasil clone).
14. Tab Mini Cron & Status Container AI (Sedang) — menampilkan jadwal cron Hermes (bila route internalnya tersedia setelah clone) serta indikator hidup/mati ringan 9router, hermes-agent, dan custom-chat—atau tautan langsung ke status-monitor (:8090) tanpa harus masuk SSH.   
gemini-code-1797690966329.md

(Catatan praktis: semua fitur di atas bisa dibagi jadi MVP yang langsung jalan cepat dulu, baru fitur v2 menyusul agar tidak rawan bug saat integrasi awal.)

Pertanyaan Lanjutan untuk Mengunci Spesifikasi
Biar saya bisa langsung merancang struktur custom-chat dan UI yang pas persis dengan keinginanmu, tolong jawab lima poin ini:

Prioritas fitur (nomor 1–14): Nomor mana saja yang wajib ada di versi pertama (MVP), mana yang ditunda ke v2, dan ada fitur khusus lain di luar daftar yang kamu inginkan (mis. voice input, text-to-speech, drag-and-drop kartu, atau lainnya)?

Pengguna ai.evdev.my.id: Web chat ini murni untuk kamu sendiri (single-user) atau nanti berencana memberi akses ke teman (butuh sistem akun multi-user dan riwayat terpisah)?

Akses coding tools (/v1) & admin 9Router: Cukup tetap privat di tailscale serve/SSH (sementara ai.evdev.my.id khusus Web Chat), atau kamu juga butuh endpoint API /v1 bisa ditembak dari perangkat luar tanpa Tailscale?

Tema default & nuansa visual ala Claude: Dari 3 tema (Gelap, Biru Muda, Natal), mana yang dijadikan default saat pertama kali membuka ai.evdev.my.id—dan apakah kamu lebih suka tipografi serif elegan (khas nuansa editorial Claude) atau sans-serif bersih modern, serta seberapa kuat efek kaca (blur) yang diinginkan?   
gemini-code-1797690966329.md

Pengelolaan memori Hermes di Web Chat: Cukup lihat saja (read-only) sesuai draf awal, atau nanti juga ingin ada tombol edit langsung MEMORY.md/USER.md dari panel samping?   
gemini-code-1797690966329.md

(Kalau sekalian sudah siap mulai ke tahap konfigurasi server, boleh lampirkan hasil cek free -h, docker ps --format "table {{.Names}}\t{{.Ports}}", status Cloudflare Tunnel, dan hasil ls -la setelah clone 9router & hermes-agent.)   
gemini-code-1797690966329.md

Material & palet warna: tambahkan juga variatif tema lainnya dan juga tema yang mirip seperti gemini, chatgpt, atau claude





saran fitur yang saya terima: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14.

dengan catatan:

3. ubah batas ukuran menjadi tak terhingga

7. berikan pilihan ingin ekspor dengan gaya seperti apa (contoh untuk dikirimkan ke ai lain atau hanya untuk dipahami)

8. pintasan dapat memanggil skill yang di upload, mirip seperti sistem di claude.

11. berikan pengaturan untuk menyalakan fitur ini (default mati)





Pertanyaan lanjutan

tolong atur saja mana yang menjadi prioritas, tapi aku ingin seluruh fitur dapat diimplementasikan segera. untuk fitur diluar daftar, kita bahas nanti
rencana saya ingin pakai sendiri, tapi tidak menutup kemungkinan saya akan mengajak temanku. jadi aku rencananya ingin sistem akun multi user dengan riwayat terpisah. pakai sistem register dan login yang support login menggunakan google
saya juga butuh endpoint api yang bisa diakses diluar perantara tailscale. kamu jelaskan mekaniksme api nya dan lain-lainnya nanti
aku ingin gaya natal. tapi jika saya memilih claude, sesi selanjutnya akan tetap tersimpan. jadi bukan terreset tiap refresh halaman atau logout
boleh ditambahkan tombol edit
Semua kebutuhanmu sudah terkunci dan seluruh 14 fitur akan langsung kita masukkan ke dalam rancangan eksekusi secara berurutan tanpa memotong fitur apa pun. Sebelum mulai menulis kode, ada tiga penyesuaian arsitektur penting akibat perubahan dari single-user menjadi multi-user + upload tanpa batas artificial + edit memori Hermes agar evknz tetap aman dan tidak crash.

1. Koleksi Tema & Persistensi Lintas Sesi
Kita pisahkan tema menjadi file CSS variabel terstruktur (tanpa build React/Node) agar ringan dan mudah ditambah kapan saja.

Tema bawaan evdev.my.id:

Natal (default untuk pengunjung & akun baru) — nuansa merah-krem hangat dengan efek salju halus.

Gelap (Obsidian Glass) — gelap pekat dengan frosted blur elegan.

Biru Muda (Sky Glass) — cerah bersih bernuansa kaca biru lembut.

Tema gaya AI populer:

Claude — permukaan krem hangat, aksen terakota lembut, opsi tipografi serif editorial yang tenang.

ChatGPT — netral monokrom (varian terang & gelap) dengan kontras tegas dan tampilan minimalis.

Gemini — abu-biru bersih dengan aksen gradasi biru–ungu yang lembut.

Tema variatif tambahan:

Midnight Cyan — biru malam pekat dengan garis tepi neon cyan tipis.

Matcha Sage — hijau hangat lembut yang nyaman untuk pemakaian lama.

Developer Dark (Mocha) — palet ungu-gelap hangat ala editor kode modern.

Sepia Paper — kontras hangat bernuansa kertas untuk membaca dokumentasi panjang.

Mekanisme persistensi 2 lapis (anti-reset): Setiap kali kamu memilih tema (atau mengubah pengaturan seperti mode Side-by-Side):

Tersimpan di tabel user_preferences pada SQLite server — mengikuti akunmu di perangkat mana pun.

Dicerminkan ke localStorage browser — tetap bertahan meski halaman di-refresh, sesi logout, maupun sebelum login ulang di perangkat yang sama. (Tema Natal hanya menjadi nilai awal saat user belum pernah memilih tema sama sekali.)

2. Penyesuaian Khusus untuk Fitur #3, #7, #8, #11, dan Edit Memori
#3 Upload "Tak Terhingga" — Solusi Teknis & Realitas Server:
Secara kode aplikasi, kita bisa menghapus batas artifisial 2–5 MB dengan memakai Chunked Streaming Upload (browser memecah file besar menjadi potongan kecil beberapa MB, lalu FastAPI langsung mengalirkannya ke HDD tanpa menahannya di RAM). Namun ada tiga batas nyata yang tetap perlu kamu ketahui agar evknz aman:

Proxy Cloudflare: Setiap request HTTP tunggal melewati batas ukuran tubuh (request body limit, bila terlampaui muncul HTTP 413). Pemecahan chunk otomatis menembus batas per-request tersebut.

Penyimpanan HDD 500GB & status-monitor: Disk homelab ini berbagi ruang dengan PaperMC, Nextcloud, dan container Docker lain. Tanpa pengaman, satu unggahan raksasa bisa memenuhi partisi / dan menjatuhkan Minecraft. Solusinya: tanpa batas ukuran per file di kode, tetapi pasang alarm sisa disk (mis. tolak upload baru jika ruang kosong / di bawah 10 GB) dan kuota disk opsional per akun teman yang bisa diatur dari panel admin.   
gemini-code-1797690966329.md

Batas Konteks LLM: File sangat besar tetap tidak bisa dikirim mentah sekaligus ke 9Router/model AI. Sistem akan mengekstrak teks/potongan (chunking/ringkasan) dan mengirim gambar/kode sesuai dukungan model.

#7 Pilihan Gaya Ekspor:
Saat klik Export, akan muncul modal 3 opsi format:

Untuk Dibaca / Dokumentasi (.md & Print-Ready HTML/PDF): Rapi, berisi judul, tanggal, blok kode bersih, tanpa noise metadata teknis.

Untuk Dikirim ke AI Lain (AI Handoff / Context Pack): Format Markdown ringkas atau tag XML terstruktur (<context>, <turn role="user">, <turn role="assistant">) yang hemat token dan langsung siap ditempel ke sesi/model baru.

Backup Penuh (.json): Menyimpan pohon percabangan (branching), model aktual yang menjawab, referensi lampiran, dan metadata agar suatu saat bisa di-import kembali.

#8 Slash Commands (/) + Upload Skill ala Claude:
Mengetik / di komposer menampilkan autocomplete yang memanggil file skill .md berstandar agentskills.io (YAML frontmatter: name, description, triggers) yang kamu upload atau buat sendiri dari UI. Skill terbagi menjadi Skill Pribadi (per user) dan Skill Global (khusus admin). Saat dipilih, instruksi skill otomatis disuntikkan ke konteks pesan/system prompt—dan untuk akun admin, bisa disinkronkan agar juga dikenali di direktori skill Hermes.   
gemini-code-1797690966329.md

#11 Mode Bandingkan 2 Model (Side-by-Side):
Disediakan toggle Aktifkan Mode Bandingkan 2 Model di menu Pengaturan dengan nilai awal MATI (false) dan tersimpan persisten per akun. Saat mati, antarmuka bersih tanpa tombol ganda; saat nyala, muncul opsi model kedua di komposer (dibatasi maksimal 2 stream paralel agar CPU i3-1115G4 tidak keteteran).   
gemini-code-1797690966329.md

#5 / #10 Tombol Edit MEMORY.md & USER.md:
Diberikan tombol Edit di panel samping lengkap dengan penghitung karakter real-time sesuai batas resmi Hermes (MEMORY.md: 2.200 karakter, USER.md: 1.375 karakter). Volume ./data/hermes di docker-compose.yml disesuaikan dari :ro menjadi :rw khusus agar endpoint admin bisa menyimpan perubahan secara aman:   
gemini-code-1797690966329.md

Allowlist ketat hanya dua file tersebut (anti path traversal).

Backup otomatis (.bak) sebelum menimpa + atomic write (tulis ke file sementara lalu os.replace) untuk mencegah file korup jika Hermes kebetulan sedang membaca/menulis bersamaan.

Khusus role admin (akun teman tidak bisa melihat maupun mengedit memori Hermes).

3. Multi-User, Google OAuth, & Penyesuaian Keamanan ai.evdev.my.id
Alur Autentikasi (Lokal + Google OAuth 2.0):
Mendukung Register & Login username/email + password (hash Argon2/bcrypt) serta tombol Login dengan Google (OAuth 2.0). Redirect URI diarahkan ke [https://ai.evdev.my.id/auth/google/callback](https://ai.evdev.my.id/auth/google/callback) (tidak butuh port forwarding tambahan). Cookie sesi diset HttpOnly; Secure; SameSite=Lax (catatan teknis: SameSite=Lax dipakai alih-alih Strict agar redirect balik dari Google membawa cookie state CSRF dengan lancar; semua aksi POST/PUT/DELETE tetap dijaga validasi CSRF token).

Isolasi Role (admin vs user) & Proteksi Kuota:

Role admin (Evan): Akses penuh ke Chat Cepat (9Router), Agent Mode (Hermes), lihat/edit MEMORY.md & USER.md, tab Cron & Status, Skill Global, kelola akun/kuota user, serta invite code.

Role user (Teman): Hanya mengakses Chat Cepat (9Router) dengan riwayat, folder, branching, upload file, tema, dan skill pribadi yang terisolasi penuh per akun. Tidak boleh menyentuh Hermes Agent (karena Hermes memiliki akses terminal/Python dan memori evknz).   
gemini-code-1797690966329.md

Gerbang Registrasi: Disarankan mode Invite-Only / Persetujuan Admin (default pendaftaran baru berstatus pending atau memakai kode undangan sekali pakai) supaya orang luar yang menemukan ai.evdev.my.id tidak langsung membakar kuota API 9Router kamu.

Konflik Cloudflare Access vs Multi-User Teman:
Pada draf awal, ai.evdev.my.id dirancang memakai Cloudflare Access (OTP email allowlist). Jika teman-temanmu akan register dan login Google langsung, Cloudflare Access tidak perlu dipasang di halaman utama Web Chat—cukup andalkan autentikasi FastAPI + Invite/Approval + aturan rate limiting di Cloudflare WAF. Sebaliknya, dashboard admin 9Router tetap dikunci privat via tailscale serve/SSH (tidak dibuka lewat ai.evdev.my.id).   
gemini-code-1797690966329.md

Gambaran Singkat API Eksternal (/v1/* tanpa Tailscale):
Sesuai permintaanmu, detail mekanismenya akan kita bahas tuntas setelah Web Chat berjalan. Secara garis besar, jalur web (/api/*, cookie) akan dipisahkan dari jalur API eksternal (/v1/*, berbasis API Key terkelola + rate limit + HTTPS Cloudflare) sehingga aplikasi coding tools bisa menembak endpoint tanpa Tailscale sambil tetap mengunci dashboard admin 9Router.

4. Struktur Proyek Modular & Urutan Implementasi
Untuk menampung 14 fitur + multi-user tanpa membuat satu file index.html membengkak sulit dirawat (sekaligus tetap tanpa build Node/React dan hemat RAM ~256–384 MB):

Directory tree
Urutan Pengerjaan (Semua 14 Fitur Dieksekusi Berurutan)
Gelombang	Cakupan Fitur	Alasan Urutan
Gelombang 1 — Pondasi & Core Chat	Skema SQLite WAL + FTS5 final (sudah siap untuk semua fitur), Register/Login + Google OAuth (admin/user, Invite Code), 10 Tema + Persistensi 2 lapis, #1 SSE/Stop/Regen, #2 Markdown/Highlight/Preview HTML-SVG, #5 Preset Persona, #6 Folder/Pin/Rename/Search Ctrl+K, #11 Toggle Side-by-Side (default mati), #12 Lencana model aktual routing 9Router.	Mengunci struktur database, auth, dan UI utama sejak awal agar tidak perlu rewrite di tengah jalan.
Gelombang 2 — Produktivitas, Upload, & Skill	#3 Chunked Upload (tanpa cap artificial + guard disk), #4 Edit pesan & Branching, #7 Export multi-gaya (Human / AI Handoff / JSON), #8 Slash Commands / & Upload SKILL.md, #9 Indikator konteks & "Ringkas & Lanjutkan".	Berdiri rapi di atas tabel messages, attachments, dan skills dari Gelombang 1.
Gelombang 3 — Integrasi Dalam Hermes & Ops	#10 Panel Memori & Skill Hermes + Tombol Edit (atomic + .bak, khusus admin), #12 Widget kuota 9Router (sesuai route internal repo), #13 Blok collapsible langkah agen Hermes, #14 Tab mini Cron & status container AI.	
Menyesuaikan persis format response/endpoint internal hasil clone 9router & hermes-agent. 
gemini-code-1797690966329.md

Data Live dari evknz untuk Mulai Coding Gelombang 1
Kirimkan hasil perintah ini dari terminal evknz supaya docker-compose.yml, batas resource, dan konfigurasi ai.evdev.my.id langsung pas dengan kondisi servermu sekarang:

Bash
free -h
df -h /
docker ps --format "table {{.Names}}\t{{.Ports}}"
ps aux | grep '[c]loudflared'
mkdir -p /home/evankece325/homelab/ai-stack
cd /home/evankece325/homelab/ai-stack
git clone https://github.com/decolua/9router.git 9router
git clone https://github.com/NousResearch/hermes-agent.git hermes-agent
ls -la 9router hermes-agent
Sekalian kabari apakah kamu sudah menyiapkan Google Cloud OAuth Client ID (untuk login Google di ai.evdev.my.id) atau mau sekalian dipandu membuatnya saat proses deploy nanti. Begitu output di atas masuk, kita langsung mulai membangun docker-compose final + Gelombang 1.

tunggu sebentar, apakah vm azure punyaku ini tidak dibutuhkan agar dapat menyempurnakan projek ini? karena internet rumahku tidak bisa di port forwarding

Tidak dibutuhkan. Untuk proyek Custom Web Chat (ai.evdev.my.id) maupun endpoint API /v1/*, Cloudflare Tunnel sudah menyelesaikan masalah internet rumah/kost yang kena CGNAT dan tidak bisa port forwarding. Memasukkan trafik proyek AI ke VM Azure network-relay (85.211.177.143) justru lebih merepotkan dan berisiko mengganggu ping server Minecraft kamu.

Kenapa Minecraft Wajib Pakai Azure, tapi Web AI Tidak?
Minecraft (25565/tcp, 19132/udp, & 19132/tcp): Trafik game memakai protokol mentah di luar HTTP biasa, sehingga tidak bisa langsung lewat Cloudflare Tunnel gratis tanpa aplikasi cloudflared terpasang di sisi setiap pemain. Karena itu frp + VM Azure tetap wajib untuk Minecraft.

Custom Web Chat & API AI (ai.evdev.my.id): Seluruh lalu lintasnya adalah HTTP/HTTPS standar. cloudflared di evknz membuka koneksi keluar (outbound) ke jaringan Cloudflare, jadi meskipun router rumah/kost kamu tidak punya IP publik dan tidak bisa port forwarding, ai.evdev.my.id tetap bisa diakses dari mana saja lewat HTTPS resmi Cloudflare.

Perbandingan untuk AI Stack (evknz)
Aspek	Cloudflare Tunnel (Direkomendasikan)	VM Azure network-relay (85.211.177.143)
Tembus CGNAT / tanpa port forwarding	Ya, langsung outbound dari evknz	Ya, lewat frp / WireGuard
HTTPS/SSL & Proteksi Serangan	Otomatis + WAF & rate-limiting gratis dari Cloudflare	Harus kelola sertifikat SSL (Caddy/Nginx), firewall, dan rawan scan IP langsung
Bandwidth & Risiko Kuota	Gratis untuk trafik web biasa (tidak ada tagihan kuota GB bulanan)	Berisiko menghabiskan kredit $100 Azure for Students (kuota gratis outbound pada paket Student tercatat 15 GB/bln di dokumentasi/forum Q&A, dibanding 100 GB/bln pada layanan bandwidth umum Azure; selebihnya tarif egress Zone 2 Asia Pacific berkisar ~$0,12/GB)
Upload File Besar ("Tak Terhingga")	Batas 100 MB per request HTTP (HTTP 413) + Proxy Write Timeout 30 detik — mudah ditembus dengan chunked upload (5–10 MB per potongan)	Tidak ada batas 100 MB Cloudflare, tetapi setiap MB upload/download melewati Azure dua kali (hairpin) dan menyedot kuota bandwidth
Streaming SSE Lama (AI thinking / Hermes)	Proxy Read Timeout 125 detik (Error 524) bila koneksi diam — mudah dijaga tetap hidup dengan heartbeat SSE dari FastAPI (mis. kirim komentar : ping tiap 15–20 detik)	Bebas batas 125 detik Cloudflare
Latensi & Efek ke Minecraft	Langsung lewat edge Cloudflare terdekat; 0% beban ke server game	Trafik memutar ke Kuala Lumpur (~32 ms+ satu arah) dan berbagi jalur/CPU/RAM dengan frps — upload file besar bisa membuat ping pemain Minecraft melonjak
Kapan VM Azure Baru Berguna sebagai Pelengkap (Opsional)?
VM Azure tetap tidak diperlukan di jalur utama Web Chat, namun ada tiga peran sampingan yang memang cocok di sana kalau nanti ingin menyempurnakan ekosistem homelabmu:

Pemantau uptime dari luar (external watchdog): Saat evknz atau internet kost mati total, status-monitor di :8090 ikut mati sehingga tidak bisa melapor. Skrip ringan di Azure bisa mengecek [https://ai.evdev.my.id/health](https://ai.evdev.my.id/health) (dan port Minecraft) lalu mengirim notifikasi ke Discord begitu evknz down.

Jalur cadangan khusus file tunggal >100 MB tanpa chunking: Hanya relevan jika suatu saat ada aplikasi eksternal (di luar Web Chat buatanmu) yang wajib mengunggah satu file raksasa dalam satu request HTTP mentah atau tidak tahan aturan timeout Cloudflare—meski untuk kasus ini biasanya Tailscale masih lebih hemat daripada menguras kuota Azure.

Menjaga layanan tetap bisa dipisah: Mengingat kamu sudah mengatur tuning BBR dan tcpMux = false di network-relay khusus demi kestabilan ping pemain Minecraft, memisahkan AI stack ke Cloudflare Tunnel membuat keduanya tidak saling mengganggu.

Jadi keputusan arsitektur paling bersih saat ini adalah biarkan VM Azure fokus 100% sebagai relay Minecraft, lalu arahkan ai.evdev.my.id (termasuk API /v1/* eksternal nanti) murni lewat Cloudflare Tunnel yang sudah terpasang di evknz untuk evdev.my.id.

Untuk memastikan named tunnel Cloudflare-nya siap dipakai menambah ingress ai.evdev.my.id tanpa bentrok (sekaligus lanjut ke Gelombang 1), silakan jalankan perintah pengecekan yang sebelumnya diminta di evknz:

Bash
free -h
df -h /
docker ps --format "table {{.Names}}\t{{.Ports}}"
ps aux | grep '[c]loudflared'
(Kalau sudah sempat git clone 9router dan hermes-agent, tempelkan sekalian hasil ls -la foldernya.)

yasudah lupakan ideku barusan, mari kita masuk ke tahap pembuatan

Siap, kita biarkan VM Azure fokus 100% sebagai relay Minecraft dan langsung masuk ke tahap pembuatan Custom Web Chat (ai.evdev.my.id) berbasis Cloudflare Tunnel.

Agar kode yang kamu pasang bersih, utuh tanpa terpotong, dan langsung bisa diuji di evknz, Gelombang 1 saya bagi dua:

Pesan ini (Bagian A): Persiapan folder, docker-compose.yml, Dockerfile, .env.example, dan backend FastAPI lengkap (SQLite WAL + FTS5 untuk seluruh 14 fitur, Register/Login Argon2id + Invite Code + Google OAuth 2.0, cookie HttpOnly; SameSite=Lax + CSRF, RBAC admin/user, serta SSE streaming ber-heartbeat 15 detik anti-timeout Cloudflare).

Pesan berikutnya (Bagian B): Frontend lengkap bergaya Claude + Liquid Glass (11 tema dengan persistensi 2 lapis, sidebar folder/pin/rename/search Ctrl+K, Markdown + DOMPurify + highlight.js + Live Preview HTML/SVG, persona, toggle Side-by-Side default mati, serta panel admin/user).

1. Siapkan Folder, Cek Kondisi evknz, & Clone Repo
Jalankan di terminal evknz (evankece325@evknz:~$):

Bash
free -h
df -h /
docker ps --format "table {{.Names}}\t{{.Ports}}"
ps aux | grep '[c]loudflared'

mkdir -p /home/evankece325/homelab/ai-stack/custom-chat/app
mkdir -p /home/evankece325/homelab/ai-stack/custom-chat/static/css
mkdir -p /home/evankece325/homelab/ai-stack/custom-chat/static/js
mkdir -p /home/evankece325/homelab/ai-stack/data/custom-chat/uploads
mkdir -p /home/evankece325/homelab/ai-stack/data/hermes
mkdir -p /home/evankece325/homelab/ai-stack/data/9router

cd /home/evankece325/homelab/ai-stack
git clone https://github.com/decolua/9router.git 9router
git clone https://github.com/NousResearch/hermes-agent.git hermes-agent
ls -la 9router hermes-agent
(Nanti tempelkan output free -h, df -h /, docker ps, cloudflared, dan ls -la supaya blok 9router dan hermes pada docker-compose.yml langsung disesuaikan dengan file asli hasil clone.)

2. File Infra: docker-compose.yml, Dockerfile, requirements.txt, & .env.example
Buat file /home/evankece325/homelab/ai-stack/docker-compose.yml (untuk sementara hanya mengaktifkan custom-chat dulu agar langsung bisa dites hidup; blok 9router dan hermes sengaja dikomentari sampai isi repo hasil clone diperiksa):   
gemini-code-1797690966329.md

Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/docker-compose.yml
networks:
  ai_nw:
    name: ai_nw
    driver: bridge

services:
  custom-chat:
    build: ./custom-chat
    container_name: custom-chat
    restart: unless-stopped
    networks:
      - ai_nw
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - ./custom-chat/.env
    volumes:
      - ./data/custom-chat:/app/data
      - ./data/hermes:/hermes-data:rw
    mem_limit: 384m
    cpus: "0.5"
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  # Diaktifkan setelah mencocokkan Dockerfile/env/volume asli hasil clone:
  # 9router: ... (port host 127.0.0.1:20128:20128, network ai_nw)
  # hermes:  ... (tanpa port publik, API internal :8642 di ai_nw, volume ./data/hermes)
EOF
Buat requirements.txt, Dockerfile, dan .env.example di custom-chat/:

Bash
cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/requirements.txt
fastapi>=0.115,<1.0
uvicorn[standard]>=0.30,<1.0
httpx>=0.27,<1.0
aiosqlite>=0.20,<1.0
argon2-cffi>=23.1,<26.0
python-dotenv>=1.0,<2.0
pydantic>=2.7,<3.0
EOF

cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/Dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY main.py .
COPY app ./app
COPY static ./static

RUN mkdir -p /app/data/uploads

EXPOSE 3000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "3000", "--proxy-headers", "--forwarded-allow-ips=127.0.0.1,172.16.0.0/12,192.168.0.0/16"]
EOF

cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/.env.example
# URL & Domain
PUBLIC_BASE_URL=https://ai.evdev.my.id
COOKIE_SECURE=true
TRUST_CF_HEADERS=true

# Database & Penyimpanan
DB_PATH=/app/data/chat.db
UPLOAD_DIR=/app/data/uploads
HERMES_DATA_DIR=/hermes-data
MIN_FREE_DISK_GB=10

# Upstream AI di dalam network ai_nw
ROUTER_URL=http://9router:20128/v1
ROUTER_KEY=isi_api_key_9router_nanti
HERMES_URL=http://hermes:8642/v1
HERMES_KEY=isi_api_server_key_hermes_nanti

# Registrasi Multi-User (user pertama yang daftar otomatis menjadi admin)
INVITE_ONLY=true
ALLOW_PENDING_REGISTRATION=true

# Google OAuth 2.0 (isi setelah membuat OAuth Client di Google Cloud Console)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
EOF

cp /home/evankece325/homelab/ai-stack/custom-chat/.env.example /home/evankece325/homelab/ai-stack/custom-chat/.env
chmod 600 /home/evankece325/homelab/ai-stack/custom-chat/.env
(Catatan: untuk tes sementara lewat [http://127.0.0.1:3000](http://127.0.0.1:3000) sebelum Cloudflare Tunnel aktif, kamu boleh ubah COOKIE_SECURE=false sementara—lalu wajib kembalikan ke true saat sudah lewat [https://ai.evdev.my.id](https://ai.evdev.my.id).)

3. Backend FastAPI Lengkap (app/ & main.py)
app/__init__.py & app/db.py (Skema SQLite WAL + FTS5 Lengkap untuk Semua 14 Fitur)
Bash
touch /home/evankece325/homelab/ai-stack/custom-chat/app/__init__.py

cat <<'EOF' > /home/evankece325/homelab/ai-stack/custom-chat/app/db.py
from contextlib import asynccontextmanager
from datetime import datetime, timezone
import os
from pathlib import Path
import aiosqlite

DB_PATH = Path(os.getenv("DB_PATH", "/app/data/chat.db"))

ALLOWED_THEMES = (
    "natal",
    "gelap",
    "biru-muda",
    "claude",
    "chatgpt-light",
    "chatgpt-dark",
    "gemini",
    "midnight-cyan",
    "matcha-sage",
    "mocha-dark",
    "sepia-paper",
)

DEFAULT_PERSONAS = (
    (
        "preset-concise",
        "Singkat & Padat",
        "Jawab langsung ke inti secara ringkas, jelas, dan tanpa basa-basi. Gunakan poin seperlunya.",
    ),
    (
        "preset-coder",
        "Tutor Koding",
        "Bantu menulis dan menjelaskan kode secara bertahap dengan praktik terbaik, soroti potensi bug, dan sertakan contoh yang langsung bisa dijalankan.",
    ),
    (
        "preset-linux",
        "Debug Linux & Docker",
        "Fokus mendiagnosis masalah Ubuntu Server, systemd, Docker, dan jaringan. Utamakan perintah pengecekan yang aman sebelum langkah perubahan.",
    ),
    (
        "preset-report",
        "Rapikan Laporan",
        "Perbaiki ejaan, tata bahasa, dan alur penjelasan agar rapi, akademik, dan mudah dipahami tanpa mengubah makna asli.",
    ),
)


def utc_now() -> str:
    return datetime.now(timezone.utc).isoformat()


@asynccontextmanager
async def get_db(manual_tx: bool = False):
    conn = await aiosqlite.connect(
        DB_PATH,
        isolation_level=None if manual_tx else "",
    )
    conn.row_factory = aiosqlite.Row
    try:
        await conn.execute("PRAGMA synchronous=NORMAL;")
        await conn.execute("PRAGMA foreign_keys=ON;")
        await conn.execute("PRAGMA busy_timeout=5000;")
        yield conn
    finally:
        await conn.close()


async def init_db() -> None:
    DB_PATH.parent.mkdir(parents=True, exist_ok=True)
    async with aiosqlite.connect(DB_PATH) as conn:
        await conn.execute("PRAGMA journal_mode=WAL;")
        await conn.execute("PRAGMA synchronous=NORMAL;")
        await conn.execute("PRAGMA foreign_keys=ON;")
        await conn.execute("PRAGMA busy_timeout=5000;")

        await conn.executescript(
            """
            CREATE TABLE IF NOT EXISTS users (
                id TEXT PRIMARY KEY,
                username TEXT UNIQUE NOT NULL,
                email TEXT UNIQUE NOT NULL COLLATE NOCASE,
                password_hash TEXT,
                google_sub TEXT UNIQUE,
                display_name TEXT NOT NULL DEFAULT '',
                role TEXT NOT NULL DEFAULT 'user' CHECK (role IN ('admin', 'user')),
                is_active INTEGER NOT NULL DEFAULT 1,
                storage_quota_mb INTEGER,
                created_at TEXT NOT NULL
            );

            CREATE TABLE IF NOT EXISTS sessions (
                token_hash TEXT PRIMARY KEY,
                user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
                csrf_token TEXT NOT NULL,
                expires_at TEXT NOT NULL,
                created_at TEXT NOT NULL
            );
            CREATE INDEX IF NOT EXISTS idx_sessions_user ON sessions(user_id);

            CREATE TABLE IF NOT EXISTS oauth_states (
                state TEXT PRIMARY KEY,
                verifier TEXT NOT NULL,
                invite_code TEXT,
                created_at TEXT NOT NULL
            );

            CREATE TABLE IF NOT EXISTS invite_codes (
                code TEXT PRIMARY KEY,
                created_by TEXT REFERENCES users(id) ON DELETE SET NULL,
                max_uses INTEGER NOT NULL DEFAULT 1,
                used_count INTEGER NOT NULL DEFAULT 0,
                expires_at TEXT,
                is_active INTEGER NOT NULL DEFAULT 1,
                created_at TEXT NOT NULL
            );

            CREATE TABLE IF NOT EXISTS user_preferences (
                user_id TEXT PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
                theme TEXT NOT NULL DEFAULT 'natal',
                font_style TEXT NOT NULL DEFAULT 'sans',
                glass_intensity TEXT NOT NULL DEFAULT 'medium',
                compare_enabled INTEGER NOT NULL DEFAULT 0,
                default_model TEXT NOT NULL DEFAULT '',
                updated_at TEXT NOT NULL
            );

            CREATE TABLE IF NOT EXISTS folders (
                id TEXT PRIMARY KEY,
                user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
                name TEXT NOT NULL,
                sort_order INTEGER NOT NULL DEFAULT 0,
                created_at TEXT NOT NULL
            );
            CREATE INDEX IF NOT EXISTS idx_folders_user ON folders(user_id);

            CREATE TABLE IF NOT EXISTS personas (
                id TEXT PRIMARY KEY,
                user_id TEXT REFERENCES users(id) ON DELETE CASCADE,
                name TEXT NOT NULL,
                system_prompt TEXT NOT NULL,
                is_global INTEGER NOT NULL DEFAULT 0,
                created_at TEXT NOT NULL
            );

            CREATE TABLE IF NOT EXISTS conversations (
                id TEXT PRIMARY KEY,
                user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
                folder_id TEXT REFERENCES folders(id) ON DELETE SET NULL,
                persona_id TEXT REFERENCES personas(id) ON DELETE SET NULL,
                title TEXT NOT NULL,
                mode TEXT NOT NULL DEFAULT 'router' CHECK (mode IN ('router', 'hermes')),
                model TEXT NOT NULL DEFAULT '',
                is_pinned INTEGER NOT NULL DEFAULT 0,
                active_leaf_id TEXT,
                summary_context TEXT NOT NULL DEFAULT '',
                created_at TEXT NOT NULL,
                updated_at TEXT NOT NULL
            );
            CREATE INDEX IF NOT EXISTS idx_conversations_user_updated
                ON conversations(user_id, is_pinned DESC, updated_at DESC);

            CREATE TABLE IF NOT EXISTS messages (
                id TEXT PRIMARY KEY,
                conversation_id TEXT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
                parent_id TEXT REFERENCES messages(id) ON DELETE SET NULL,
                role TEXT NOT NULL CHECK (role IN ('user', 'assistant', 'system')),
                content TEXT NOT NULL,
                thinking_steps TEXT NOT NULL DEFAULT '',
                requested_model TEXT NOT NULL DEFAULT '',
                actual_model TEXT NOT NULL DEFAULT '',
                compare_group TEXT,
                tokens_est INTEGER NOT NULL DEFAULT 0,
                created_at TEXT NOT NULL
            );
            CREATE INDEX IF NOT EXISTS idx_messages_conv_created
                ON messages(conversation_id, created_at ASC);

            CREATE VIRTUAL TABLE IF NOT EXISTS messages_fts USING fts5(
                message_id UNINDEXED,
                conversation_id UNINDEXED,
                user_id UNINDEXED,
                content,
                tokenize='unicode61'
            );

            CREATE TABLE IF NOT EXISTS attachments (
                id TEXT PRIMARY KEY,
                user_id TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
                conversation_id TEXT REFERENCES conversations(id) ON DELETE SET NULL,
                message_id TEXT REFERENCES messages(id) ON DELETE SET NULL,
                original_name TEXT NOT NULL,
                stored_path TEXT NOT NULL,
                mime_type TEXT NOT NULL,
                size_bytes INTEGER NOT NULL DEFAULT 0,
                extracted_text TEXT NOT NULL DEFAULT '',
                upload_status TEXT NOT NULL DEFAULT 'complete',
                created_at TEXT NOT NULL
            );

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 110 dari 151
FILE-INI          : part_110_dari_151.md
KATA-GLOBAL       : #459,651 s.d. #464,244 dari 650,101 kata
SHA256-ISI        : 0ae8f3c47893
ID-KELUAR         : [BATAS-110]  --> cocokkan dengan ID-MASUK di awal part_111_dari_151.md
BERLANJUT-KE      : part_111_dari_151.md (dimulai di kata global #464,245)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... NOT NULL DEFAULT '', upload_status TEXT NOT NULL DEFAULT 'complete', created_at TEXT NOT NULL );"
AWAL-BAGIAN-BARU  : "CREATE TABLE IF NOT EXISTS skills ( id TEXT PRIMARY KEY, user_id TEXT REFERENCES users(id) ..."
=============================================================== -->
