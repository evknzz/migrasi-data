<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 60 dari 151
FILE-INI          : part_060_dari_151.md
KATA-GLOBAL       : #237,408 s.d. #241,417 dari 650,101 kata (4,010 kata)
SHA256-ISI        : 99d5d51d5077
ID-MASUK          : [BATAS-059]  <-- cocokkan dengan ID-KELUAR di akhir part_059_dari_151.md
TERSAMBUNG-DARI   : part_059_dari_151.md (berakhir di kata global #237,407)
AKHIR-BAGIAN-LALU : "... diberikan pilihan, ingin mendownload dalam 1 kali click atau mendownload satu-satu langsung pada tombol downloadnya"
AWAL-BAGIAN-INI   : "Alur ini membuat pengalaman pengguna jauh lebih transparan dan hemat kuota, karena pemain yang hanya ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Alur ini membuat pengalaman pengguna jauh lebih transparan dan hemat kuota, karena pemain yang hanya membutuhkan satu atau dua pembaruan tidak perlu mengunduh ulang seluruh paket modpack dari awal. Selain itu, menampilkan seluruh isi arsip menghilangkan kebingungan pemain atau admin saat memeriksa apakah ada file yang tertinggal atau gagal terdeteksi.

Secara desain sistem dan antarmuka, alur tersebut dapat dipetakan ke dalam tiga komponen utama:

1. Tiga Status Pemindaian pada Daftar Web
Setelah backend mengekstrak arsip .zip atau .rar dan mencocokkan hash setiap file .jar ke API penyedia (Modrinth, CurseForge, Hangar, atau GitHub), seluruh daftar langsung ditampilkan di layar dengan tiga status berbeda:

Status Deteksi	Informasi yang Ditampilkan	Aksi pada Baris Item
Tersedia Update	Ikon proyek, nama resmi, versi lama → versi baru, serta badge penyedia (misalnya Modrinth/CurseForge).	Tombol Download aktif untuk mengunduh versi terbarunya secara satuan.
Sudah Terbaru	Ikon proyek, nama resmi, dan nomor versi saat ini yang sudah cocok dengan rilis terakhir.	Ditampilkan sebagai informasi (badge hijau Up to Date), tanpa tombol update.
Tidak Dikenal	Badge peringatan Tidak Dikenal, nama file asli persis (misalnya NamaPluginAsli-1.2.jar), serta nama/versi internal jika terbaca dari plugin.yml atau fabric.mod.json.	Tetap dipertahankan apa adanya untuk menjaga keutuhan paket.
2. Mekanisme Unduhan Satuan vs. 1-Click Download
Memisahkan dua metode unduhan ini memberi keuntungan besar dari sisi kecepatan dan efisiensi beban server:

Unduh Satuan (Direct CDN): Tombol Download pada tiap item yang memiliki pembaruan dapat langsung diarahkan ke tautan CDN resmi penyedia (seperti cdn.modrinth.com atau GitHub Releases). Dengan cara ini, pemain mendapatkan kecepatan unduh maksimal tanpa membebani bandwidth server Anda untuk unduhan file satuan.

Unduh 1-Click (Full .zip Bundle): Saat pengguna menekan tombol Download Semua (1-Click), sistem membungkus tiga kelompok file sekaligus ke dalam satu file .zip siap pakai:

File .jar versi terbaru yang baru saja ditarik dari penyedia.

File .jar berstatus Sudah Terbaru dari arsip awal.

File .jar berstatus Tidak Dikenal (versi asli bawaan arsip) agar tidak ada plugin kustom atau mod privat yang hilang dan memicu crash.

3. Optimasi Pemindaian & Navigasi Antarmuka
Batch Hash Lookup (1–2 Detik): Daripada mengecek file .jar satu per satu ke API, backend cukup mengumpulkan seluruh nilai hash (SHA-1 dan Murmur2) dari isi arsip lalu mengirimkannya dalam satu kali permintaan massal (batch POST request) ke API Modrinth dan CurseForge. Memindai 100 mod/plugin sekaligus hanya memakan waktu sekitar satu hingga dua detik.

Tab Filter & Pencarian Cepat: Jika arsip berisi puluhan hingga ratusan mod, sediakan tombol filter cepat di atas tabel (Semua, Ada Update, Sudah Terbaru, Tidak Dikenal) agar pemain bisa langsung menyaring daftar mod yang berubah tanpa harus menggulir panjang.

Dukungan Ekstraksi .rar dan .zip: Di sisi backend Linux, arsip .zip dapat dibaca langsung secara native dari memori, sedangkan arsip .rar ditangani menggunakan utilitas unrar atau 7z pada direktori sementara (temp folder) yang otomatis dibersihkan setelah proses selesai.

Untuk penyimpanan hasil pemindaiannya nanti, apakah daftar mod/plugin ini ingin disimpan secara persisten di halaman publik (sehingga pemain tinggal membuka URL website kapan saja untuk mengecek dan mengunduh update terbaru tanpa perlu upload ulang), atau bersifat sementara per sesi unggahan?

Optimasi Pemindaian & Navigasi Antarmuka cukup menarik. aku butuh saran-saran seperti itu lainnya. berikan 5 saran fitur yang harus ditambahkan kedalam websiteku itu

Deteksi Otomatis Dependensi yang Hilang (Missing Dependency Resolver)
Pembaruan satu mod atau plugin sering kali menuntut library tambahan baru (seperti Fabric API, Architectury, atau PacketEvents) yang belum ada di dalam arsip lama.

Mekanisme: Saat backend menarik metadata versi terbaru dari API Modrinth atau CurseForge, sistem memeriksa daftar dependencies bertipe required lalu mencocokkannya dengan seluruh ID proyek yang sudah terdeteksi di arsip unggahan.

Tampilan di UI: Jika ditemukan dependensi yang belum ada, sistem menampilkan baris peringatan khusus (Dependensi Diperlukan) lengkap dengan tombol unduh satuan serta otomatis menyertakannya saat pengguna memilih 1-Click Download.

Pengunci Target Versi & Filter Kanal Rilis (Version Lock & Release Channel)
Mengambil versi paling baru secara membabi buta berisiko mencampur mod untuk versi Minecraft yang berbeda atau menarik build alpha yang belum stabil.

Mekanisme: Backend mendeteksi versi Minecraft dan loader (Fabric, NeoForge, Paper, atau Velocity) mayoritas dari isi arsip, lalu menyediakan dropdown pengunci versi di bagian atas halaman beserta sakelar Hanya Rilis Stabil (release) untuk menyaring build beta/alpha.

Tampilan di UI: Seluruh pencarian pembaruan dikunci pada satu matriks versi dan loader yang seragam, sementara mod yang belum mendukung versi target ditandai jelas agar tidak memicu crash saat dijalankan bersamaan.

Pratinjau Changelog & Peringatan Breaking Changes
Admin maupun pemain sering ragu memperbarui plugin jika tidak mengetahui apakah rilis terbaru merombak format konfigurasi atau menghapus fitur tertentu.

Mekanisme: Bersamaan dengan batch lookup, backend mengambil ringkasan catatan rilis (changelog) dari versi terbaru dan memindai kata kunci krusial seperti breaking, config reset, atau database migration.

Tampilan di UI: Setiap baris item yang memiliki pembaruan dilengkapi tombol ikon Release Notes (accordion atau modal) sehingga pengguna dapat membaca detail perubahan sebelum menekan tombol Download.

Opsi Unduhan Delta Update (.zip) & Ekspor Manifest Launcher (.mrpack)
Mengunduh ulang arsip penuh berukuran ratusan megabyte hanya karena dua mod mendapat pembaruan sangat memboroskan bandwidth server maupun kuota pemain.

Mekanisme: Di samping tombol Download Semua (Full .zip), sediakan dua opsi paket ringan:

Delta Pack (.zip): Hanya membungkus file .jar yang mengalami kenaikan versi ditambah satu berkas DAFTAR-HAPUS.txt berisi nama file .jar versi lama yang perlu dihapus dari folder.

Ekspor .mrpack (Format Modrinth): Menghasilkan berkas manifest JSON ringan (<50 KB) berisi tautan CDN resmi dan hash SHA-1/SHA-512; saat pemain menyeret file ini ke Prism Launcher atau Modrinth App, launcher otomatis mengunduh seluruh mod langsung dari CDN penyedia tanpa membebani bandwidth server Anda.

Tautan Snapshot Berbagi & Pemindaian Ulang Tanpa Upload Ulang
Agar para pemain dapat mengecek pembaruan kapan saja tanpa harus meminta arsip .zip mentah dari Anda, hasil pemindaian awal sebaiknya disimpan sebagai halaman publik yang persisten.

Mekanisme: Setelah Anda mengunggah arsip satu kali, backend menyimpan daftar ID proyek, arsip file tak dikenal, dan penguncian versi ke database ringan dengan tautan unik (misalnya /pack/survival). Sistem cukup menjalankan pengecekan ulang ke API penyedia berdasarkan daftar ID tersimpan tersebut.

Tampilan di UI: Pemain tinggal membuka satu tautan yang sama kapan saja untuk melihat mod mana saja yang baru mendapatkan pembaruan hari itu dan langsung mengunduhnya secara satuan maupun bundel.

Untuk mulai merancang struktur proyeknya nanti, stack bahasa atau framework apa yang paling ingin kamu gunakan untuk backend dan frontend website ini (misalnya Node.js/Next.js, Python FastAPI, atau PHP Laravel)?

1-5 saya setujui semua, apakah ada yang lain? 5 lagi

Deteksi Konflik & Duplikat Internal (Conflict & Duplicate Detector)
Menggabungkan dua mod yang saling bertentangan (seperti Sodium dengan OptiFine) atau menyisipkan dua versi mod yang sama di dalam satu arsip akan langsung memicu crash saat game dijalankan.

Mekanisme: Backend memeriksa daftar dependensi bertipe incompatible dari respons API Modrinth/CurseForge sekaligus mencocokkan ID internal (fabric.mod.json, plugin.yml, neoforge.mods.toml) antar-file di dalam arsip unggahan untuk mendeteksi duplikat.

Tampilan di UI: Sistem menandai pasangan file yang berkonflik dengan badge peringatan merah beserta keterangan file lawannya sebelum pengguna mengunduh bundel .zip.

Klasifikasi Sisi Client vs. Server (Environment Tagging & Smart Filter)
Pemain sering kali kebingungan saat memisahkan mana mod yang wajib dipasang di client (seperti Iris Shaders atau MiniHUD) dan mana plugin/mod yang khusus berjalan di sisi server.

Mekanisme: Sistem membaca atribut environment di dalam metadata .jar serta properti client_side dan server_side (required, optional, unsupported) dari API penyedia.

Tampilan di UI: Setiap baris mendapat label Client-Only, Server-Only, atau Universal, disertai opsi filter saat menekan 1-Click Download agar pemain bisa mengecualikan file Server-Only secara otomatis.

Penautan Manual untuk File "Tidak Dikenal" (Manual Repo Linking)
Plugin kustom, hasil fork, atau mod yang hanya dirilis di GitHub Releases sering kali gagal dikenali lewat hash sehingga terus terjebak pada status Tidak Dikenal.

Mekanisme: Pemilik snapshot dapat menempelkan tautan repositori eksternal (URL Modrinth, CurseForge, Hangar, atau GitHub Releases) langsung pada baris item tak dikenal, lalu backend menyimpan pemetaan ID internal tersebut ke database.

Tampilan di UI: Pada pemindaian berikutnya, item yang sebelumnya berstatus Tidak Dikenal otomatis berubah menjadi terlacak dan mendapatkan tombol pembaruan seperti mod resmi lainnya.

Notifikasi Pembaruan Otomatis ke Discord (Discord Webhook Alerts)
Pemain tidak akan membuka website setiap hari hanya untuk mengecek apakah ada mod baru yang rilis.

Mekanisme: Tugas terjadwal (background scheduler) di backend memeriksa ulang daftar proyek pada snapshot tersimpan secara berkala dan mengirimkan ringkasan perubahan ke URL Webhook Discord begitu terdeteksi kenaikan versi.

Tampilan di UI: Tersedia kolom pengaturan Discord Webhook pada halaman snapshot yang otomatis mengirim pesan daftar mod terbaru beserta tautan unduh langsung ke saluran Discord server Anda.

Verifikasi Integritas Hash & Pemindai Keamanan Bytecode (Trust & Malware Check)
Maraknya insiden penyisipan malware pada file .jar membuat pemain berhati-hati saat mengunduh arsip bundel dari website pihak ketiga.

Mekanisme: Backend mencocokkan checksum SHA-256 setiap file dengan hash resmi dari CDN penyedia sekaligus memindai pola bytecode berbahaya pada file tak dikenal selama proses ekstraksi berlangsung.

Tampilan di UI: Setiap file yang lolos pemeriksaan menampilkan ikon perisai Verified Hash sehingga pemain yakin seluruh isi paket .zip aman dari sisipan kode berbahaya.

Dengan 10 fitur inti yang sudah terkumpul ini, apakah kamu ingin kita lanjutkan ke perancangan arsitektur teknis serta pemilihan tech stack (misalnya Python FastAPI atau Node.js/Next.js) untuk mulai menyusun kerangka kodenya?

1-5 saya setujui semua. dan satu fitur lagi, aku ingin pemain dapat memilih versi minecraft, mod, atau apapun itu. lalu click search dan akan muncul mekanisme seperti tadi

Menambahkan mode pencarian mandiri mengubah website dari sekadar alat pembaru arsip menjadi katalog sekaligus modpack/plugin builder instan yang tetap berfungsi penuh meskipun pemain tidak memiliki file .zip atau .rar awal.

1. Bilah Filter & Pencarian Multi-Tipe (Search & Filter Bar)
Di halaman utama (berdampingan atau sebagai tab di sebelah tombol Upload Arsip), pemain cukup memilih parameter berikut sebelum menekan tombol Search:

Tipe Konten (Project Type): Dropdown untuk memilih Mod, Plugin Server, Shader, Resource Pack, atau Data Pack.

Versi Minecraft: Daftar versi game yang ditarik dinamis dari metadata API Modrinth/CurseForge (misalnya 1.21.4, 1.20.1, hingga versi lama) lengkap dengan opsi filter rilis stabil.

Loader / Platform: Otomatis menyesuaikan pilihan Tipe Konten—menampilkan Fabric, NeoForge, Forge, Quilt saat memilih Mod, atau Paper, Purpur, Velocity, BungeeCord saat memilih Plugin.

Kata Kunci & Pengurutan: Kolom input nama mod/plugin (misalnya "Sodium", "EssentialsX", atau "Simple Voice Chat") yang dapat dibiarkan kosong untuk melihat daftar terpopuler berdasarkan filter versi tersebut.

2. Mekanisme Hasil Pencarian & Keranjang Paket (Selection Queue)
Begitu tombol Search ditekan, backend meneruskan parameter filter ke API agregator (Modrinth, CurseForge, dan Hangar) lalu merender daftar hasil menggunakan mesin tampilan yang sama dengan pemindai arsip:

Kartu / Baris Hasil Kompatibel: Menampilkan ikon proyek, nama resmi, nomor versi terbaru yang sudah terkunci cocok dengan versi Minecraft dan loader pilihan pemain, badge Client-Only / Server-Only, serta tombol pratinjau changelog.

Unduh Satuan Instan: Setiap item memiliki tombol Download langsung ke tautan CDN resmi untuk pemain yang hanya butuh satu file.

Fitur "+ Tambah ke Paket" (Bundle Queue): Agar fitur 1-Click Download tetap berjalan pada mode pencarian, setiap baris dilengkapi tombol + Tambah. Pemain bisa melakukan pencarian berkali-kali (misalnya mencari Sodium, lalu mencari Iris, lalu Mod Menu), melihat seluruh item terkumpul di panel keranjang samping, dan sistem otomatis menyisipkan dependensi wajib yang kurang (seperti Fabric API) sebelum membungkus semuanya menjadi satu file .zip atau .mrpack.

3. Sinergi Dua Mode dalam Satu Mesin Backend
Kedua alur—baik lewat unggahan arsip maupun pencarian manual—menggunakan satu pipeline yang sama di sisi server:

Alur Masuk	Sumber Daftar Item	Fitur yang Berjalan Otomatis	Hasil Akhir
Mode Upload (.zip/.rar)	Ekstraksi .jar + batch hash lookup	Deteksi versi lama → baru, file tak dikenal, pengunci versi, cek dependensi	Download satuan CDN atau 1-Click Full / Delta .zip
Mode Search Mandiri	Query filter versi + loader + kata kunci	Penyaringan versi presisi, resolusi dependensi wajib, keranjang multi-pilih	Download satuan CDN atau 1-Click Custom Bundle .zip
Mode Gabungan (Hybrid)	Upload arsip lama lalu tambah item lewat Search	Menambah mod/plugin baru ke dalam paket lama sebelum diunduh ulang	Satu arsip .zip lengkap yang sudah diperbarui sekaligus ditambah item baru
Untuk mulai menyusun kerangka kodenya, tech stack mana yang ingin kamu pakai untuk proyek ini—misalnya Node.js (Next.js / Express) atau Python (FastAPI)?

saya ingin mode upload juga dapat memilih versi minecraft atau file servernya

Menambahkan pilihan Target Versi Minecraft dan Jenis Server/Loader langsung pada Mode Upload mengubah fitur ini dari sekadar pembaru rutin menjadi mesin migrasi lintas-versi dan lintas-platform—sehingga Anda bisa mengunggah arsip modpack atau plugin 1.20.1 dan langsung mengonversinya menjadi paket siap pakai untuk 1.21.4 dalam sekali proses.

1. Kontrol Target pada Antarmuka Upload
Pada panel unggah file .zip atau .rar, pengguna diberikan dua kontrol dropdown sebelum atau sesudah memilih arsip:

Target Versi Minecraft: Memiliki opsi bawaan Otomatis (Ikuti Versi Mayoritas Arsip) serta daftar versi spesifik (1.21.4, 1.21.1, 1.20.1, dst.) apabila pengguna ingin melakukan upgrade atau downgrade versi game secara massal.

Target Platform / File Server: Memiliki opsi bawaan Otomatis (Deteksi dari Metadata .jar) serta pilihan eksplisit yang dikelompokkan menjadi dua kategori:

Server Plugins / Proxy: Paper, Purpur, Folia, Spigot, Velocity, BungeeCord.

Mod Loader (Client / Server): Fabric, NeoForge, Forge, Quilt.

2. Mekanisme Pemindaian Lintas-Versi (Hash-to-Target Mapping)
Di sisi backend, pemilihan target ini memisahkan antara tahap identifikasi proyek dan tahap pencarian rilis:

Identifikasi Proyek Asal: Backend tetap membaca nilai hash (SHA-1/Murmur2) dari file .jar versi lama di dalam arsip untuk menemukan Project ID aslinya di Modrinth, CurseForge, atau Hangar.

Pencarian Rilis Berdasarkan Target Pilihan: Alih-alih mencari versi terbaru yang sama dengan versi lama di arsip, backend menanyakan ke API penyedia: "Ambilkan rilis stabil terbaru untuk Project ID ini yang mendukung [Target Versi Minecraft] dan [Target Platform/Loader]".

Penyesuaian Dependensi Otomatis: Missing Dependency Resolver juga ikut mengunci matriks target yang baru—misalnya ketika meng-upgrade arsip 1.20.1 ke 1.21.4, sistem otomatis menarik Fabric API atau PacketEvents versi 1.21.4.

3. Status Tambahan Khusus Migrasi: "Belum Tersedia di Versi Target"
Ketika pengguna mengunggah arsip versi lama lalu memilih versi Minecraft yang jauh lebih baru, sangat wajar jika beberapa mod atau plugin belum merilis pembaruan untuk versi tersebut. Untuk mencegah hasil bundel .zip menyebabkan crash saat dijalankan, daftar hasil pemindaian menambahkan satu status khusus di luar tiga status sebelumnya:

Status Hasil Scan	Kondisi Terjadi	Perilaku pada Tombol & 1-Click Download
Tersedia Update	Proyek ditemukan dan rilis untuk versi Minecraft + server target tersedia.	Tombol Download satuan aktif; otomatis masuk ke bundel .zip.
Sudah Terbaru	File di dalam arsip sudah cocok dengan versi dan platform target.	Ditampilkan dengan badge hijau Up to Date; masuk ke bundel .zip.
Belum Mendukung Target	Proyek dikenali di API, tetapi belum memiliki rilis untuk versi Minecraft atau loader yang dipilih pengguna.	Ditampilkan dengan badge peringatan oranye (misalnya "Hanya tersedia hingga 1.20.4") dan secara default dikecualikan dari 1-Click .zip agar tidak membuat game crash (dengan kotak centang jika pengguna tetap ingin menyertakannya).
Tidak Dikenal	File tidak terdaftar di API publik (plugin kustom/privat).	Tetap tampil dengan nama file aslinya dan dipertahankan dalam paket.
Dengan seluruh spesifikasi fitur untuk Mode Upload, Mode Search, dan sistem pemindaiannya yang sudah lengkap ini, apakah kita sudah siap masuk ke tahap perancangan struktur teknis—dan jika ya, tech stack mana yang ingin kamu gunakan (misalnya Next.js / Node.js atau Python FastAPI + React/HTML)?

mari kita lanjut ke tahap rancangan. saran tech stack apa yang terbaik untuk website ini?

Untuk memenuhi kebutuhan pemrosesan arsip .zip/.rar, pembacaan metadata internal .jar, pemindaian massal berbasis hash ke API eksternal, hingga streaming paket unduhan tanpa membebani RAM server, arsitektur terbaik adalah memisahkan antarmuka reaktif dengan mesin pemroses asinkron.

1. Rekomendasi Utama: Arsitektur Hybrid (FastAPI + Next.js)
Kombinasi Python (FastAPI) di sisi backend dan Next.js (TypeScript) di sisi frontend adalah pilihan paling ideal karena masing-masing bekerja di kekuatan utamanya:

Backend — Python 3.11+ dengan FastAPI:

Pemrosesan .jar & Arsip Super Ringan: Modul bawaan zipfile memungkinkan backend mengintip isi file .jar (fabric.mod.json, plugin.yml, velocity-plugin.json, dan neoforge.mods.toml lewat modul bawaan tomllib) langsung dari memori tanpa harus mengekstrak seluruh file ke hardisk. Untuk arsip .rar, cukup memanggil utilitas sistem 7z (p7zip-full) di direktori sementara yang otomatis dihapus setelah selesai.

Batch API & Asinkron Penuh: Dengan httpx dan asyncio.gather, backend bisa menembak API Modrinth, CurseForge, Hangar, dan GitHub Releases secara paralel dalam hitungan 1–2 detik.

Streaming .zip Tanpa Penumpukan Disk: Menggunakan library zipstream-ng, saat pengguna menekan tombol 1-Click Download, server langsung menarik file .jar terbaru dari CDN penyedia dan mengalirkannya (stream) sebagai satu file .zip ke browser pengguna secara real-time—sehingga server tidak perlu menyimpan ratusan MB arsip hasil jadi.

Frontend — Next.js (App Router + TypeScript) + Tailwind CSS:

Antarmuka Cepat & Reaktif: Sangat nyaman untuk menangani filter tab status (Ada Update, Sudah Terbaru, Belum Mendukung Target, Tidak Dikenal), laci keranjang Bundle Queue pada Mode Search, dan modal pratinjau Changelog.

Halaman Snapshot Publik (/pack/[slug]): Fitur Server-Side Rendering (SSR) membuat tautan snapshot yang dibagikan ke Discord langsung menampilkan judul dan pratinjau modpack dengan rapi.

2. Opsi Alternatif: Unified Full-Stack TypeScript (Next.js / Hono)
Jika kamu lebih memilih mengelola satu bahasa pemrograman saja dari awal hingga akhir agar struktur tipe data (interface hasil scan) bisa langsung dipakai ulang antara frontend dan backend:

Stack: Next.js (Full-Stack) atau Hono (Backend) + React Vite (Frontend) dengan runtime Node.js atau Bun.

Library Pendukung: yauzl / jszip (inspeksi .jar), smol-toml & js-yaml (baca metadata), archiver (streaming .zip ke HTTP response), dan node-7z (ekstraksi .rar).

3. Komponen Pendukung Krusial di Balik Layar
Komponen	Pilihan Teknologi	Fungsi Spesifik di Proyek Ini
Database Utama	SQLite (via SQLAlchemy atau Drizzle ORM)	Menyimpan manifest Snapshot (/pack/slug), pemetaan URL manual untuk file Tidak Dikenal, dan penguncian versi. Berbentuk satu file .db ringan tanpa perlu menjalankan container database terpisah.
Cache API & Versi	In-Memory TTL Cache (cachetools / node-cache)	Menyimpan daftar versi Minecraft dan hasil pencarian Mode Search selama 15–30 menit agar aplikasi tetap responsif dan terhindar dari rate limit API Modrinth/CurseForge.
Algoritma Hash	SHA-1 + Murmur2 (Seed 1)	Modrinth memakai SHA-1 standar, sedangkan API Fingerprint CurseForge mewajibkan Murmur2 dengan pengabaian karakter whitespace (0x09, 0x0a, 0x0d, 0x20) pada byte file .jar.
Deployment	Docker Compose	Membungkus aplikasi beserta dependensi sistem (p7zip-full) dalam satu kontainer terisolasi agar mudah dijalankan di server Linux dan dipublikasikan lewat Cloudflare Tunnel.
Langkah Perancangan Berikutnya
Antara Opsi Utama (Backend Python FastAPI + Frontend Next.js) dan Opsi Alternatif (Full-Stack TypeScript Next.js), mana yang paling sesuai dengan preferensimu? Setelah kamu pilih, kita bisa langsung menyusun struktur folder proyek, skema database, dan kontrak endpoint API-nya.

kita pakai rekomendasi utama

Arsitektur proyek Minecraft Mod & Plugin Auto-Updater disusun dalam pola monorepo yang memisahkan mesin pemroses arsip berbasis Python FastAPI di sisi backend dan antarmuka reaktif Next.js (TypeScript) di sisi frontend, lengkap dengan database SQLite untuk penyimpanan tautan snapshot persisten.

1. Struktur Direktori Proyek
Directory tree
2. Skema Database SQLite
Database hanya membutuhkan dua tabel inti untuk mendukung fitur tautan snapshot berbagi, pemindaian ulang tanpa unggah ulang, dan penyimpanan referensi file tak dikenal:

SQL
CREATE TABLE snapshots (
    id TEXT PRIMARY KEY,                     -- UUID internal
    slug TEXT UNIQUE NOT NULL,               -- Tautan pendek publik, misal: 'survival-s2'
    title TEXT NOT NULL,                     -- Nama paket modpack/plugin
    target_mc_version TEXT NOT NULL,         -- Contoh: '1.21.4'
    target_platform TEXT NOT NULL,           -- Contoh: 'fabric', 'paper', 'velocity'
    release_channel TEXT DEFAULT 'release',  -- 'release' (stabil saja) atau 'all'
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    last_checked_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE snapshot_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    snapshot_id TEXT NOT NULL REFERENCES snapshots(id) ON DELETE CASCADE,
    original_filename TEXT NOT NULL,         -- Nama file asli dalam arsip awal
    stored_fallback_path TEXT,               -- Path lokal jika file 'unknown' perlu dibundel ulang
    provider TEXT,                           -- 'modrinth', 'curseforge', 'hangar', atau NULL
    project_id TEXT,                         -- ID proyek resmi di penyedia
    project_name TEXT NOT NULL,              -- Nama resmi atau nama dari metadata .jar
    icon_url TEXT,
    current_version TEXT,                    -- Versi yang terdeteksi saat upload
    is_dependency BOOLEAN DEFAULT 0,         -- Penanda hasil auto-resolve dependensi wajib
    status TEXT NOT NULL                     -- 'update_available' | 'up_to_date' | 'unsupported_target' | 'unknown'
);
3. Kontrak Endpoint API
Method & Endpoint	Fungsi Utama	Payload / Parameter Kunci	Respons Utama
GET /api/meta	Memuat daftar versi Minecraft & loader aktif untuk dropdown UI	Query opsional ?provider=modrinth	Daftar mc_versions[], mod_loaders[], dan server_platforms[]
POST /api/scan/upload	Menerima file .zip/.rar, membaca .jar, & menjalankan batch lookup	multipart/form-data: file, target_mc_version (auto / versi), target_platform (auto / loader), stable_only (bool)	Ringkasan versi terdeteksi + array items[] lengkap dengan status, tautan CDN satuan, changelog, & dependensi wajib
GET /api/search	Pencarian mandiri katalog mod, plugin, shader, & resource pack	Query: q, type (mod/plugin/shader), mc_version, loader, stable_only	Daftar item terfilter yang langsung kompatibel dengan opsi Download Satuan atau + Tambah ke Paket
POST /api/snapshots	Menyimpan hasil pemindaian atau keranjang pencarian menjadi URL publik	JSON: title, slug, target_mc_version, target_platform, items[]	URL publik /pack/{slug} dan token edit pemilik
GET /api/snapshots/{slug}	Membuka halaman snapshot dan mengecek ulang rilis terbaru ke API penyedia	Path: slug, Query opsional ?refresh=true	Status terbaru seluruh item tanpa perlu mengunggah ulang arsip
POST /api/bundle/download	Mengalirkan bundel unduhan secara real-time (zipstream-ng)	JSON: bundle_type (full_zip / delta_zip / mrpack), include_unsupported (bool), items[]	Binary stream .zip (berisi file terbaru + DAFTAR-HAPUS.txt untuk mode delta) atau file .mrpack
4. Alur Pemrosesan Inti di Backend
Ekstraksi & Pembacaan Metadata .jar:
Saat arsip diunggah ke /api/scan/upload, backend memvalidasi jalur ekstraksi untuk mencegah celah Zip Slip. Arsip .rar diekstrak ke subfolder sementara berbatas waktu menggunakan 7z x -y, lalu setiap file .jar dibaca header-nya (fabric.mod.json, neoforge.mods.toml, plugin.yml, paper-plugin.yml, atau velocity-plugin.json) menggunakan modul zipfile langsung di memori untuk menentukan versi dan loader mayoritas apabila pengguna memilih mode Otomatis.

Identifikasi Paralel (Batch Lookup):
Backend menghitung hash SHA-1 dan Murmur2 seluruh .jar sekaligus, lalu mengirimkan dua permintaan massal secara paralel lewat asyncio.gather ke POST /v2/version_files (Modrinth) dan POST /v1/fingerprints (CurseForge). File yang tidak memiliki kecocokan hash akan dicari berdasarkan id/name metadata internal ke Hangar API sebelum ditetapkan berstatus unknown.

Resolusi Versi Target & Dependensi Wajib:
Seluruh project_id yang ditemukan dicocokkan terhadap target_mc_version dan target_platform pilihan pengguna. Jika API mengembalikan daftar dependencies bertipe required yang belum ada di dalam daftar item pengguna, layanan resolver.py otomatis menarik versi kompatibelnya dan menyisipkannya ke dalam daftar dengan penanda is_dependency: true.

Streaming Bundel Tanpa Penumpukan Disk:
Pada endpoint /api/bundle/download, server membuka koneksi HTTP asinkron ke CDN resmi masing-masing penyedia dan mengalirkan chunk byte langsung ke dalam objek zipstream-ng. Pemain langsung menerima dialog unduhan di browser dalam hitungan milidetik tanpa server harus mengunduh dan menyimpan file .zip raksasa terlebih dahulu.

Apakah rancangan struktur folder, skema database, dan kontrak API ini sudah sesuai dengan gambaranmu untuk mulai kita susun implementasi kodenya secara bertahap (dimulai dari kerangka backend FastAPI atau frontend Next.js terlebih dahulu)?

oke, mari kita buat websitenya. ohh iya, nanti tolong pakai server homelab ubuntuku ini sebagai hostingnya yaaa

Aplikasi MC Pack Updater akan dijalankan di server homelab Ubuntu Anda menggunakan Docker Compose pada direktori /opt/mc-pack-updater, dengan pembatasan memori ringan agar tidak mengganggu container Velocity dan PaperMC yang sudah aktif.

1. Buat Struktur Direktori & Konfigurasi Docker Compose
Jalankan perintah berikut di terminal server Ubuntu Anda untuk menyiapkan folder proyek, volume data persisten SQLite, serta konfigurasi container:

Bash
sudo mkdir -p /opt/mc-pack-updater/{backend/app/services,frontend/src/app/pack/[slug],frontend/src/components,frontend/src/types,data/unknown_files}
sudo chown -R $USER:$USER /opt/mc-pack-updater
cd /opt/mc-pack-updater
Buat berkas .env dan docker-compose.yml:

Bash
cat << 'EOF' > /opt/mc-pack-updater/.env
# Opsional: isi API key CurseForge jika ingin mendukung lookup CurseForge di luar Modrinth & Hangar
CURSEFORGE_API_KEY=
PUBLIC_BASE_URL=https://updater.evdev.my.id
EOF

cat << 'EOF' > /opt/mc-pack-updater/docker-compose.yml
services:
  backend:
    build: ./backend
    container_name: mc-updater-backend
    restart: unless-stopped
    env_file: .env
    environment:
      - DATA_DIR=/data
    volumes:
      - ./data:/data
    ports:
      - "127.0.0.1:8096:8000"
    mem_limit: 512m

  frontend:
    build: ./frontend
    container_name: mc-updater-frontend
    restart: unless-stopped
    environment:
      - INTERNAL_API_URL=http://backend:8000
    ports:
      - "127.0.0.1:8095:3000"
    depends_on:
      - backend
    mem_limit: 512m
EOF
2. Kode Backend (Python FastAPI + SQLite + Streaming Bundler)
Buat Dockerfile, requirements.txt, dan seluruh modul inti di dalam /opt/mc-pack-updater/backend:

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/Dockerfile
FROM python:3.12-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    p7zip-full unrar-free && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
EOF

cat << 'EOF' > /opt/mc-pack-updater/backend/requirements.txt
fastapi==0.115.6
uvicorn[standard]==0.34.0
python-multipart==0.0.20
httpx==0.28.1
sqlalchemy==2.0.36
aiosqlite==0.20.0
zipstream-ng==1.8.0
pyyaml==6.0.2
cachetools==5.5.0
EOF
Buat modul database (database.py) dan algoritma hashing SHA-1 + CurseForge Murmur2 (services/hasher.py):

Bash
cat << 'EOF' > /opt/mc-pack-updater/backend/app/database.py
import os
from datetime import datetime, timezone
from sqlalchemy import Boolean, Column, DateTime, ForeignKey, Integer, String, Text
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase, relationship

DATA_DIR = os.getenv("DATA_DIR", "/data")
os.makedirs(os.path.join(DATA_DIR, "unknown_files"), exist_ok=True)
DB_URL = f"sqlite+aiosqlite:///{os.path.join(DATA_DIR, 'app.db')}"

engine = create_async_engine(DB_URL, future=True)
SessionLocal = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)


class Base(DeclarativeBase):
    pass


class Snapshot(Base):
    __tablename__ = "snapshots"

    id = Column(String, primary_key=True)
    slug = Column(String, unique=True, index=True, nullable=False)
    title = Column(String, nullable=False)
    target_mc_version = Column(String, nullable=False)
    target_platform = Column(String, nullable=False)
    release_channel = Column(String, default="release")
    discord_webhook = Column(Text, nullable=True)
    created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))
    last_checked_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 60 dari 151
FILE-INI          : part_060_dari_151.md
KATA-GLOBAL       : #237,408 s.d. #241,417 dari 650,101 kata
SHA256-ISI        : 99d5d51d5077
ID-KELUAR         : [BATAS-060]  --> cocokkan dengan ID-MASUK di awal part_061_dari_151.md
BERLANJUT-KE      : part_061_dari_151.md (dimulai di kata global #241,418)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... default="release") discord_webhook = Column(Text, nullable=True) created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc)) last_checked_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))"
AWAL-BAGIAN-BARU  : "items = relationship("SnapshotItem", back_populates="snapshot", cascade="all, delete-orphan") class SnapshotItem(Base): __tablename__ = "snapshot_items" id = Column(Integer, primary_key=True, ..."
=============================================================== -->
