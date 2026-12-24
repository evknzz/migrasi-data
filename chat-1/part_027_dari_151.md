<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 27 dari 151
FILE-INI          : part_027_dari_151.md
KATA-GLOBAL       : #104,500 s.d. #108,538 dari 650,101 kata (4,039 kata)
SHA256-ISI        : 198711a70f1e
ID-MASUK          : [BATAS-026]  <-- cocokkan dengan ID-KELUAR di akhir part_026_dari_151.md
TERSAMBUNG-DARI   : part_026_dari_151.md (berakhir di kata global #104,499)
AKHIR-BAGIAN-LALU : "... & chat) 5 menit sebelumnya, menjalankan save-all, lalu memulai ulang PaperMC dan Proxy secara berurutan."
AWAL-BAGIAN-INI   : "Upgrade Bot Discord ke Slash Commands (/) & Tombol Interaktif Meningkatkan bot discord.py di status-monitor ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Upgrade Bot Discord ke Slash Commands (/) & Tombol Interaktif
Meningkatkan bot discord.py di status-monitor agar mendukung Slash Commands (/status, /mc, /power, /rollback) lengkap dengan menu autocomplete nama server/container serta tombol klik langsung (Start, Restart, Stop) di dalam pesan embed—jauh lebih cepat dan bebas salah ketik saat diakses lewat HP.

Browser-Based Web Terminal (ttyd) via Tailscale
Menjalankan container ringan ttyd (~15 MB RAM) yang hanya diikat ke IP Tailscale (100.77.122.17:7681) dengan proteksi kata sandi. Fitur ini memungkinkan Anda membuka terminal SSH server langsung dari browser saat memakai komputer lab kampus atau perangkat pinjaman tanpa perlu menginstal aplikasi klien SSH.

Nextcloud Background Cron & Pre-Generate Thumbnail Otomatis
Mengganti pemicu bawaan Nextcloud menjadi systemd timer yang mengeksekusi cron.php setiap 5 menit serta menjalankan preview:pre-generate di latar belakang. Hasilnya, pembukaan galeri foto, dokumen PDF, dan sinkronisasi file dari HP terasa jauh lebih responsif tanpa membebani CPU saat Anda sedang membuka halaman webnya.

Monitor Kualitas Sinyal Wi-Fi (wlp3s0) & Jitter Jaringan
Karena server terhubung melalui Wi-Fi (wlp3s0), lonjakan ping di Minecraft sering kali berasal dari penurunan kekuatan sinyal router (dBm / link quality) rather than beban prosesor. Menambahkan pembacaan kualitas sinyal Wi-Fi, bitrate koneksi, dan uji ping jitter ke dashboard status-monitor membantu membedakan sumber lag secara instan.

Monitor Status Layanan Eksternal & Waktu Respons di Gateway Portal
Menambahkan pengecekan berkala terhadap layanan eksternal yang memengaruhi server lintas platform—seperti Mojang Session Server, GeyserMC / Xbox Live Auth, dan Discord API—beserta waktu respons (ms) masing-masing layanan lokal, lalu menampilkannya sebagai indikator status ringkas pada halaman utama Gateway Portal (:80).

1, sangat boleh di implementasikan karena demi stabilitasi server homelab kedepannya
2, sangat boleh
3, boleh dengan durasi diblokir sementara yaitu 10 menit
6, sangat boleh sekali
7, boleh dilakukan
8, boleh banget
9, boleh banget kamu menambahkan ini, jadi saya bisa memantau seluruh sistem jaringan lengkap
10, boleh sekali


semua fitur yang kamu berikan sangat berguna bagiku, aku ingin kamu memberikan 10 saran lainnya kepadaku. saran yang saya terima kali ini juga kamu tampung dulu hingga saya memberikan perintah lebih lanjut atau kabar terbaru dari saya

Delapan fitur pilihan Anda dari daftar sebelumnya telah dicatat dan ditampung bersama 7 fitur awal (total 15 fitur dalam antrean, belum dieksekusi sampai ada perintah lebih lanjut dari Anda):

#1 ZRAM & OOM Priority Guard: Kompresi memori di RAM serta perlindungan proses krusial (sshd, tailscaled, wings) dari OOM killer.

#2 SMART HDD Health Monitor: Pemantauan kesehatan fisik HDD 500 GB dan pembersihan cache Docker otomatis.

#3 Fail2Ban Intrusion Guard: Pemblokiran otomatis IP penyerang selama 10 menit disertai laporan ke Discord.

#6 Discord Slash Commands (/) & Tombol: Upgrade bot Discord dengan menu autocomplete dan tombol kontrol langsung.

#7 Web Terminal (ttyd) via Tailscale: Akses terminal berbasis browser khusus melalui IP Tailscale.

#8 Nextcloud Background Cron & Thumbnail Pre-Gen: Penjadwalan latar belakang agar galeri dan sinkronisasi Nextcloud lebih responsif.

#9 Monitor Sinyal Wi-Fi (wlp3s0) & Jitter: Pelacakan kekuatan sinyal router (dBm) dan kestabilan ping jaringan.

#10 Monitor Layanan Eksternal di Gateway Portal: Pengecekan status Mojang, Xbox Live/Geyser, dan Discord API pada halaman utama :80.

Berikut 10 saran fitur baru (di luar 20 saran sebelumnya) yang dirancang khusus untuk spesifikasi dan pola penggunaan laptop server Anda:

Unattended Security Upgrades dengan Pengaman Reboot (unattended-upgrades)
Mengonfigurasi pembaruan keamanan otomatis khusus paket sistem inti Ubuntu (OpenSSL, kernel, curl, systemd) tanpa menyentuh paket Docker atau Java, serta menonaktifkan auto-reboot paksa agar server tidak mati mendadak saat sedang dipakai. Sistem mengirimkan ringkasan paket yang ditambal ke Discord dan memberi tahu hanya jika reboot manual diperlukan.

NTP Clock Sync Cepat Pasca-Pindah Wi-Fi (chrony)
Koneksi Tailscale WireGuard, autentikasi Bedrock/Xbox Live (Floodgate), dan validasi sertifikat TLS sangat sensitif terhadap selisih waktu sistem beberapa detik saja. Mengganti sinkronisasi waktu bawaan dengan chrony memastikan jam server langsung tersinkronisasi dalam hitungan milidetik setiap kali laptop berpindah jaringan Wi-Fi atau bangun dari sleep.

Laptop Lid-Close & Display Power-Off Hardening (logind.conf + DPMS)
Mengunci konfigurasi HandleLidSwitch=ignore dan HandleLidSwitchExternalPower=ignore agar menutup layar laptop saat dibawa atau diletakkan di meja tidak pernah membuat server masuk mode suspend, sekaligus mematikan lampu latar layar (backlight) otomatis setelah 30 detik (consoleblank=30) untuk menghemat daya dan menjaga suhu bodi laptop tetap rendah.

Thermal & CPU Frequency Governor Dinamis (thermald)
Laptop yang menyala 24/7 di dalam ruangan rentan mengalami penurunan performa akibat panas (thermal throttling). Memasang thermald bersama pengaturan CPU scaling governor otomatis (powersave saat server kosong, beralih ke schedutil/performance saat ada pemain masuk atau beban tinggi) menjaga kipas tetap senyap dan suhu i3-1115G4 stabil.

Audit Login Pemain & Whitelist Instan via Discord
Mencatat setiap riwayat pemain yang masuk atau ditolak pada TRPL Survival (nama akun, edisi Java/Bedrock, UUID/XUID, IP, dan durasi bermain) ke dalam log terstruktur. Jika ada akun asing yang mencoba masuk, bot mengirimkan notifikasi ke Discord beserta tombol cepat untuk menambahkan pemain ke whitelist atau memblokirnya tanpa perlu membuka konsol Pterodactyl.

Monitor Kuota Bandwidth Harian & Bulanan (vnStat)
Menjalankan daemon ringan vnStat (~5 MB RAM) untuk merekam total unggah/unduh harian dan bulanan pada antarmuka Wi-Fi (wlp3s0) maupun VPN (tailscale0), lengkap dengan rincian pemakaian tiap container. Fitur ini membantu memantau konsumsi kuota saat server terhubung ke jaringan dengan batas FUP atau tethering darurat.

Optimasi Otomatis Database MariaDB (mysqlcheck & InnoDB Tuning)
Kedua database utama homelab (ptero-db dan nc-db) tersimpan di atas HDD mekanis 500 GB. Penjadwal bulanan pada jam sepi akan menjalankan mysqlcheck --optimize dan menyesuaikan alokasi innodb_buffer_pool_size agar indeks tabel tetap rapi serta mengurangi pencarian acak (random seek) pada piringan HDD.

Pemindai Pembaruan Image Docker & Celah Keamanan (Diun / Digest Check)
Melengkapi pelacak plugin Minecraft, layanan ini memeriksa apakah image container infrastruktur (nginx-proxy-manager, nextcloud, mariadb, redis) memiliki rilis keamanan terbaru di Docker Hub tanpa langsung menimpanya secara otomatis, lalu mengirimkan catatan pembaruan ke Discord agar Anda bisa memutuskan kapan waktu yang aman untuk update.

Daily Morning Digest (Laporan Kesehatan Harian Pukul 07.00 WIB)
Mengirimkan satu pesan rangkuman terpadu ke Discord setiap pagi berisi uptime semalam, suhu dan beban puncak CPU/RAM, total waktu main serta jumlah pemain unik Minecraft kemarin, sisa kapasitas HDD 500 GB, dan daftar pembaruan yang tertunda—sehingga seluruh kondisi server terpantau dalam sekali baca.

USB Auto-Mount & Instant Cold-Backup Trigger (udev Rule)
Membuat aturan udev khusus sehingga setiap kali Anda mencolokkan flashdisk atau harddisk eksternal ke port USB laptop server, sistem otomatis mem-mount perangkat tersebut, menyalin arsip terkompresi konfigurasi homelab, database, dan world Minecraft terbaru ke dalamnya, mengirim notifikasi selesai ke Discord, lalu melakukan unmount otomatis agar perangkat aman langsung dicabut.

1, bolehh
2, bolehh juga
4, boleh sekali
5, sangat boleh sekali
7, bolehh
8, sangat boleh sekali
9, boleh kamu implementasikan


semua fitur yang kamu berikan sangat berguna bagiku, aku ingin kamu memberikan 10 saran lainnya kepadaku. saran yang saya terima kali ini juga kamu tampung dulu hingga saya memberikan perintah lebih lanjut atau kabar terbaru dari saya

Ketujuh fitur pilihan Anda dari daftar sebelumnya telah dicatat dan ditampung bersama 15 fitur awal (total 22 fitur dalam antrean, belum dieksekusi sampai ada perintah lebih lanjut dari Anda):

#1 Unattended Security Upgrades: Pembaruan keamanan otomatis paket inti Ubuntu tanpa auto-reboot paksa.

#2 NTP Clock Sync (chrony): Sinkronisasi waktu sistem instan dalam milidetik setelah berpindah jaringan Wi-Fi.

#4 Thermal & CPU Governor (thermald): Pengaturan frekuensi prosesor dan suhu dinamis saat server kosong maupun ramai.

#5 Audit Login Pemain & Whitelist Discord: Pencatatan riwayat masuk pemain beserta tombol whitelist/blokir cepat di Discord.

#7 Optimasi Database MariaDB: Penjadwalan mysqlcheck --optimize dan penyetelan buffer pool InnoDB untuk mengurangi beban baca HDD.

#8 Pemindai Update Image Docker: Pengecekan rilis keamanan terbaru untuk image container infrastruktur dengan laporan ke Discord.

#9 Daily Morning Digest (07.00 WIB): Laporan kesehatan dan ringkasan aktivitas harian server setiap pagi di Discord.

Berikut 10 saran fitur baru (di luar 30 saran sebelumnya) yang dirancang khusus untuk spesifikasi dan arsitektur homelab Anda:

Cgroups v2 I/O & CPU Priority Isolation (systemd Slices)
Mengatur bobot prioritas disk (IOWeight) dan prosesor (CPUWeight) berbasis cgroups v2 agar container Proxy TRPL dan TRPL Survival selalu mendapat akses baca/tulis HDD 500 GB lebih tinggi dibandingkan proses latar belakang seperti sinkronisasi file Nextcloud atau kompresi cadangan, sehingga TPS Minecraft tidak turun saat terjadi transfer file besar.

Local HTTPS & Internal Root CA (mkcert + Nginx Proxy Manager)
Menerbitkan sertifikat TLS lokal untuk alamat evknz.local dan 100.77.122.17 sehingga seluruh layanan web (:8080, :8081, :8090) berjalan di atas HTTPS tanpa peringatan Not Secure di browser, sekaligus menghilangkan prompt konfirmasi keamanan HTTP signaling saat klien Minecraft Bedrock masuk lewat Geyser.

Auto-Profiler spark Saat TPS Turun (Deteksi Lag Otomatis)
Memanfaatkan plugin spark yang sudah terpasang di TRPL Survival: apabila status-monitor mendeteksi TPS server turun di bawah 17.5 selama lebih dari 30 detik, sistem otomatis mengirimkan perintah /spark profiler start --timeout 30 via RCON dan mengirimkan tautan laporan profilnya ke Discord agar sumber lag (entity, redstone, atau chunk) langsung teridentifikasi.

Peta Dunia Interaktif Ringan (Squaremap)
Menambahkan plugin Squaremap pada PaperMC yang jauh lebih hemat RAM dan I/O HDD dibandingkan Dynmap/BlueMap, lalu menampilkannya melalui subdomain/port di Nginx Proxy Manager agar pemain dapat melihat peta bioma yang sudah dijelajahi serta posisi pemain secara langsung melalui browser.

Tailscale Exit Node (VPN Pribadi Aman di Wi-Fi Publik)
Mengaktifkan fitur --advertise-exit-node pada daemon Tailscale di laptop server sehingga saat Anda menggunakan Wi-Fi kampus, kafe, atau jaringan publik dari laptop utama maupun HP, seluruh lalu lintas internet perangkat Anda dapat diarahkan melalui terowongan terenkripsi milik homelab sendiri.

Notifikasi Login SSH Real-Time (pam_exec Hook)
Menambahkan skrip pemicu pada modul autentikasi Linux PAM (/etc/pam.d/sshd) yang langsung mengirimkan peringatan ke Discord setiap kali sesi SSH dibuka atau ditutup—lengkap dengan informasi username, alamat IP asal (lokal maupun Tailscale), dan waktu koneksi.

Pembatas Ukuran Log systemd-journald & Arsip Log Game
Mengonfigurasi batas maksimal penyimpanan jurnal sistem (SystemMaxUse=200M pada /etc/systemd/journald.conf) disertai pembersihan berkala file .log.gz lama di direktori Pterodactyl agar ribuan file log kecil tidak membebani sistem file HDD 500 GB.

Multi-Channel Discord Routing & Mode Maintenance (!mute)
Memisahkan pengiriman notifikasi Discord berdasarkan tingkat urgensi (peringatan kritis seperti baterai rendah/layanan mati ke channel utama, sedangkan log rutin seperti perpindahan IP Wi-Fi atau pemain masuk ke thread/channel terpisah) serta menambahkan perintah !mute <menit> saat Anda sedang melakukan perawatan manual.

DDNS Auto-Updater & Detektor Status CGNAT
Menambahkan modul pengecekan IP publik pada skrip sinkronisasi jaringan yang otomatis mendeteksi apakah router Wi-Fi saat ini mendapatkan IP publik langsung atau berada di balik CGNAT, lalu memperbarui catatan Dynamic DNS (No-IP/Cloudflare) secara otomatis bila jalur publik tersedia.

Web File & Config Quick-Editor (FileBrowser) Khusus Tailscale
Menjalankan container ringan FileBrowser (~15 MB RAM) yang hanya diikat ke IP Tailscale (100.77.122.17:8085) dan diarahkan ke folder /home/evankece325/homelab, sehingga Anda dapat meninjau atau menyunting berkas docker-compose.yml, velocity.toml, maupun server.properties langsung dari browser HP dengan antarmuka kode tanpa harus mengetik perintah editor terminal.

3, sangat setuju, lalu sistem sekalian menganalisis apa yang membuat server menjadi turun tpsnya. saranku deteksi saat tps turun dibawah 14.5
6, boleh kamu implementasikan, namun dengan channel berbeda.
8, boleh sekali, aku sebenernya ingin memerintahkan kamu untuk mengelompokkan notifikasi dan perintah di tiap channel agar lebih tersusun rapi
9, boleh dilakukan
10, boleh sekali dilakukan

semua fitur yang kamu berikan sangat berguna bagiku, aku ingin kamu memberikan 10 saran lainnya kepadaku. saran yang saya terima kali ini juga kamu tampung dulu hingga saya memberikan perintah lebih lanjut atau kabar terbaru dari saya

Kelima fitur pilihan Anda dari daftar sebelumnya telah dicatat dan digabungkan ke dalam antrean rancangan (total 27 fitur tersimpan dan belum dieksekusi sampai Anda memberikan perintah lebih lanjut):

#3 Auto-Profiler spark & Analisis Penyebab Lag: Dipicu otomatis saat TPS turun di bawah 14.5, sekaligus menganalisis sumber beban (entity, redstone, atau chunk) dan melaporkannya ke Discord.

#6 Notifikasi Login SSH Real-Time (pam_exec): Dikirim langsung ke channel Discord terpisah setiap kali sesi SSH dibuka atau ditutup.

#8 Multi-Channel Discord Routing & Mode Maintenance: Pemisahan channel Discord untuk tiap kategori notifikasi dan perintah agar tersusun rapi, dilengkapi perintah !mute.

#9 DDNS Auto-Updater & Detektor CGNAT: Pengecekan otomatis status IP publik/CGNAT serta pembaruan Dynamic DNS saat jalur publik tersedia.

#10 Web File & Config Quick-Editor (FileBrowser): Berjalan khusus pada IP Tailscale (100.77.122.17:8085) untuk menyunting berkas konfigurasi langsung dari browser.

Berikut 10 saran fitur baru (di luar 40 saran sebelumnya) yang dirancang khusus untuk stabilitas perangkat keras, efisiensi jaringan Wi-Fi, dan kemudahan pengelolaan homelab Anda:

Wi-Fi Anti-Sleep & Smart Auto-Reconnect (wifi.powersave = 2)
Secara bawaan Ubuntu sering mengaktifkan power saving pada kartu Wi-Fi (wlp3s0) yang memicu lonjakan ping (lag spike) di Minecraft atau memutus sesi SSH secara acak. Menonaktifkan penghemat daya Wi-Fi di NetworkManager, mengatur prioritas profil SSID (Kost vs Kampus), serta menambahkan pemicu reset otomatis interface Wi-Fi bila gateway router gagal di-ping 3 kali berturut-turut akan menjaga koneksi tetap responsif.

Container Memory & CPU Guardrails (mem_limit & cpus Caps)
Menetapkan batas atas penggunaan RAM dan jatah core CPU pada setiap layanan non-game (nc-app, nc-db, ptero-panel, ptero-db, npm, status-monitor) di docker-compose.yml. Pembatasan ini mencegah lonjakan memori PHP Nextcloud atau kueri database menyita jatah RAM 8 GB milik server Minecraft (TRPL Survival) dan Proxy TRPL.

Tuning Entity Activation & Chunk Save HDD (spigot.yml & paper-world-defaults.yml)
Melengkapi profiler spark, konfigurasi ini menyetel jarak aktivasi entity (entity-activation-range), penggabungan item jatuh (merge-radius), serta membatasi penulisan chunk per tick (max-auto-save-chunks-per-tick: 6) agar piringan HDD mekanis 500 GB tidak mengalami antrean I/O saat beberapa pemain menjelajah atau membuat peternakan otomatis.

Integrasi Folder Backup ke Nextcloud (files_external Read-Only)
Menautkan direktori /var/backups/homelab-configs secara read-only ke dalam akun Nextcloud Anda menggunakan fitur penyimpanan eksternal lokal. Hasilnya, seluruh salinan konfigurasi dan arsip ekspor server dapat ditinjau atau diunduh langsung lewat aplikasi Nextcloud di HP maupun laptop melalui Tailscale tanpa perlu membuka klien SFTP.

Wake-on-LAN (WoL) & RTC Scheduled Wake-Up (rtcwake)
Mengaktifkan fitur Wake-on-LAN pada kartu jaringan (ethtool) dan dukungan bangun terjadwal via RTC BIOS (rtcwake). Apabila laptop server mati otomatis karena baterai darurat 15% saat listrik padam, server dapat dibangunkan kembali dari jarak jauh melalui perangkat lain di jaringan lokal atau menyala otomatis pada jam yang dijadwalkan begitu listrik kembali normal.

Audit Keamanan & Perubahan Konfigurasi Mingguan
Skrip audit mingguan yang memeriksa izin akses berkas sensitif (.env, /etc/pterodactyl/config.yml), memastikan login SSH menggunakan password ditolak pada antarmuka publik, mengecek aturan port UFW yang terbuka, serta mendeteksi perubahan tidak sah pada container Docker lalu mengirim skor keamanannya ke channel keamanan Discord.

Akses SFTP Sementara Sekali Pakai via Bot Discord (/temp-sftp)
Menambahkan perintah di channel admin Discord untuk membuat kredensial akun SFTP sementara (berlaku 30–60 menit dan otomatis terhapus setelah waktu habis) yang diarahkan khusus ke folder plugin/konfigurasi Minecraft. Fitur ini memudahkan kolaborasi pengaturan server dengan teman tanpa perlu membagikan kata sandi utama Pterodactyl.

Tampilan HUD Live TPS, Ping, & Lencana Platform di Tab List Minecraft
Memasang plugin TAB + PlaceholderAPI pada PaperMC untuk menampilkan informasi kesehatan server secara langsung di layar pemain saat menekan tombol Tab—mulai dari nilai TPS, MSPT, beban CPU/RAM server, hingga label [Java] atau [Bedrock] di samping nama tiap pemain.

Docker Healthcheck Injection & Pembersih Image/Volume Menggantung
Menyuntikkan instruksi healthcheck ke container infrastruktur (ptero-panel, nc-app, npm, status-monitor) agar Docker dapat mendeteksi proses yang hang meskipun container berstatus Up, disertai pembersihan mingguan untuk image lama (dangling images) dan build cache agar ruang HDD 500 GB tetap lega.

Runbook Troubleshooting Interaktif di Halaman Gateway Portal (:80)
Menambahkan panel panduan pemulihan cepat (interactive runbook) pada halaman utama Nginx Proxy Manager (:80) berisi daftar perintah darurat siap salin (seperti membuka maintenance mode Nextcloud, menyegarkan token Wings, atau memperbaiki ketidakcocokan versi Geyser Bedrock) yang tetap dapat diakses secara lokal saat koneksi internet terputus.

1, sangat berguna sekali
2, boleh dilakukan
3, boleh kita jalankan
4, boleh sekali, buat dengan sistem rotasi
5, sangat berguna sekali, tolong terapkan ini
6, boleh dilakukan
9, sangat boleh dilakukan
10, boleh


semua fitur yang kamu berikan sangat berguna bagiku, aku ingin kamu memberikan 10 saran lainnya kepadaku. saran yang saya terima kali ini juga kamu tampung dulu hingga saya memberikan perintah lebih lanjut atau kabar terbaru dari saya.



untuk bagian "Wake-on-LAN (WoL) & RTC Scheduled Wake-Up (rtcwake)", intinya jika baterai kurang dari 15% maka laptop akan otomatis tershutdown dan akan nyala kembali jika dinyalakan dari 1 lan koneksi atau pada waktu yang telah ditentukan? lalu apakah bisa dinyalakan lewat tailscale?

Kedelapan fitur pilihan Anda dari daftar sebelumnya telah dicatat dan ditampung bersama 27 fitur sebelumnya (total 35 fitur dalam antrean, belum dieksekusi sampai ada perintah lebih lanjut dari Anda):

#1 Wi-Fi Anti-Sleep & Smart Auto-Reconnect (wifi.powersave = 2): Mencegah lag spike dan putus koneksi Wi-Fi secara acak.

#2 Container Memory & CPU Guardrails: Pembatasan jatah RAM dan CPU pada layanan non-game agar tidak menyita memori Minecraft.

#3 Tuning Entity Activation & Chunk Save HDD: Penyetelan spigot.yml dan paper-world-defaults.yml untuk meringankan beban baca/tulis HDD 500 GB.

#4 Integrasi Folder Backup ke Nextcloud (dengan Rotasi): Akses salinan cadangan secara read-only melalui Nextcloud disertai rotasi otomatis.

#5 Wake-on-LAN (WoL) & RTC Scheduled Wake-Up (rtcwake): Pemulihan daya otomatis setelah shutdown baterai darurat 15%.

#6 Audit Keamanan & Perubahan Konfigurasi Mingguan: Pemeriksaan izin berkas sensitif, aturan port, dan laporan skor keamanan ke Discord.

#9 Docker Healthcheck Injection & Pembersih Image Menggantung: Deteksi proses container hang serta pembersihan cache lama secara mingguan.

#10 Runbook Troubleshooting Interaktif di Gateway Portal (:80): Panduan perintah pemulihan darurat siap salin di halaman utama.

Penjelasan Cara Kerja Wake-on-LAN (WoL), rtcwake, & Tailscale
Alur Mati (< 15%) dan Nyala Kembali: Pemahaman Anda sudah tepat. Saat listrik padam dan baterai turun hingga ≤ 15%, skrip darurat menghentikan container database dan Minecraft lalu melakukan shutdown penuh. Setelah mati, laptop bisa menyala kembali melalui dua cara (selama baterai/charger memiliki daya dan opsi BIOS diaktifkan):

Jadwal Otomatis (rtcwake): Sebelum mati, sistem menanamkan alarm bangun pada chip jam motherboard (RTC BIOS)—misalnya menyala otomatis pada pukul 06.00 pagi atau beberapa jam kemudian—sehingga laptop hidup sendiri tanpa perlu ditekan tombol power.

Panggilan dari 1 Jaringan LAN (Wake-on-LAN): Mengirimkan Magic Packet (UDP port 9) yang ditujukan ke MAC Address kartu jaringan laptop dari perangkat lain di jaringan lokal yang sama. (Catatan perangkat keras: pada sebagian besar laptop termasuk seri Acer Aspire 5, fitur WoL umumnya hanya aktif pada port kabel Ethernet/RJ45 dan tidak bekerja lewat Wi-Fi saat laptop dalam kondisi mati total/S5).

Apakah Bisa Dinyalakan Langsung Lewat Tailscale dari Kampus?

Tidak bisa secara langsung ke laptop yang sedang mati. Ketika laptop shutdown, sistem operasi Ubuntu dan daemon tailscaled ikut berhenti sehingga IP Tailscale (100.77.122.17) sedang offline dan tidak bisa menerima paket dari luar.

Cara menyiasatinya dari kampus: Diperlukan 1 perangkat perantara (relay) di jaringan LAN yang sama yang tetap menyala (misalnya router OpenWrt, STB Linux, atau HP Android cadangan di kos yang terhubung ke Tailscale). Dari kampus, Anda mengakses perangkat perantara tersebut via Tailscale, lalu perangkat perantara itulah yang menembakkan sinyal Magic Packet WoL di jaringan lokal menuju laptop server.

10 Saran Fitur Baru untuk Homelab Anda
DNS-over-HTTPS (DoH) Encrypted Upstream Resolver (cloudflared / stubby)
Wi-Fi kampus maupun ISP sering memblokir atau memanipulasi kueri DNS standar (port 53 UDP), yang dapat mengganggu autentikasi Xbox Live/Floodgate (Bedrock), API Modrinth, dan Discord. Mengarahkan resolusi DNS laptop server melalui jalur DNS-over-HTTPS (DoH) terenkripsi menjaga akses layanan eksternal tetap stabil di jaringan mana pun.

Detektor Perangkat Asing & Pemindai Keamanan LAN (arp-scan Watch)
Saat laptop server terhubung ke jaringan bersama seperti Wi-Fi kost atau kampus, skrip pemantau ARP dapat mendeteksi perangkat baru yang bergabung ke subnet lokal, memantau aktivitas pemindaian port (port scan) yang mengarah ke server, serta mengirimkan notifikasi kehadiran perangkat terdaftar (seperti HP atau laptop utama Anda) ke Discord.

Auto-Host Minecraft Resource Pack & Sinkronisasi Hash SHA-1
Menyajikan berkas custom resource pack server (misalnya ikon platform Java/Bedrock atau optimasi tekstur ringan) langsung melalui Nginx Proxy Manager, disertai skrip otomatis yang menghitung ulang nilai SHA-1 dan memperbarui baris resource-pack-sha1 di server.properties setiap kali berkas .zip diperbarui.

Pemangkas Chunk Tak Terpakai Otomatis (MCA Selector / Regionerator)
Karena penyimpanan server menggunakan HDD mekanis 500 GB, folder world Minecraft akan terus membesar akibat pemain yang sekadar lewat menjelajah beberapa detik. Penjadwal pemangkasan berkala pada jam sepi menghapus wilayah chunk yang hanya dikunjungi kurang dari 1–2 menit tanpa menyentuh area bangunan pemain, sehingga ukuran peta tetap ramping dan waktu backup jauh lebih cepat.

Pembersih Otomatis Trashbin & Riwayat Versi File Nextcloud
Secara bawaan Nextcloud menyimpan file yang dihapus di Trashbin serta tumpukan versi revisi lama hingga memakan kapasitas disk. Mengatur kebijakan retensi otomatis (trashbin_retention_obligation dan versions_retention_obligation maksimal 7–14 hari) disertai eksekusi pembersihan terjadwal mencegah ruang HDD 500 GB diam-diam habis oleh file sampah.

Docker Compose Drift Detector & Penyaring Secret Otomatis
Skrip penjaga integritas yang membandingkan konfigurasi container aktif (docker inspect) dengan definisi di docker-compose.yml untuk mendeteksi perubahan manual yang belum terdokumentasi, sekaligus menyensor token bot Discord, kunci SSH, dan kata sandi database secara otomatis sebelum berkas konfigurasi dicadangkan atau diekspor.

Makro Profil Performa Sekali Klik di Bot Discord (/macro)
Menambahkan perintah profil cepat di Discord untuk mengubah perilaku seluruh homelab dalam satu perintah—misalnya /macro hemat (menurunkan view-distance, menjeda layanan latar belakang, dan mengaktifkan mode hemat CPU saat baterai menipis) atau /macro mabar (menaikkan jarak pandang, menyegarkan proxy, dan mengumumkan server siap digunakan).

Benchmark Kecepatan Internet & Bufferbloat Terjadwal (speedtest-cli)
Menjalankan uji kecepatan unduh, unggah, dan latensi beban (bufferbloat) secara otomatis hanya saat server Minecraft dalam keadaan kosong (0 pemain), lalu mencatat perbandingannya ke database status-monitor agar Anda dapat melihat pola kepadatan jaringan Wi-Fi kost maupun kampus sepanjang hari.

Systemd Service Restart Backoff & Kernel Stability Hardening
Mengonfigurasi kebijakan Restart=always dengan jeda bertingkat (exponential backoff) dan batas percobaan pada seluruh unit layanan inti (wings, tailscaled, docker, avahi-daemon). Pengaturan ini mencegah layanan terjebak di status failed permanen akibat gangguan jaringan sesaat sekaligus mencegah lonjakan CPU akibat restart loop terlalu cepat.

Self-Hosted Encrypted Paste & Log Snippet Bin (PrivateBin / MicroBin)
Menjalankan layanan penyimpanan potongan teks/kode super ringan (~10 MB RAM) di jaringan lokal dan Tailscale untuk memindahkan potongan log error, catatan perintah, atau kode tugas kuliah antar HP dan laptop dengan fitur otomatis terhapus setelah dibaca (burn after reading).

3, sangat bermanfaat
4, boleh dicoba
8, boleh kita coba
9. boleh, tolong lakukan pada saat jam sepi saja


semua fitur yang kamu berikan sangat berguna bagiku, aku ingin kamu memberikan 10 saran lainnya kepadaku. saran yang saya terima kali ini juga kamu tampung dulu hingga saya memberikan perintah lebih lanjut atau kabar terbaru dari saya.

Keempat fitur pilihan Anda dari daftar sebelumnya telah dicatat dan digabungkan ke dalam antrean rancangan (total 39 fitur tersimpan dan belum dieksekusi sampai ada perintah lebih lanjut dari Anda):

#3 Auto-Host Minecraft Resource Pack & Sinkronisasi Hash SHA-1: Penyajian resource pack lokal dengan pembaruan hash SHA-1 otomatis di server.properties.

#4 Pemangkas Chunk Tak Terpakai Otomatis: Pembersihan berkala wilayah peta yang hanya dilewati sesaat agar ukuran folder world di HDD tetap ramping.

#8 Benchmark Kecepatan Internet & Bufferbloat Terjadwal: Pengukuran kecepatan unduh/unggah dan kestabilan jaringan otomatis saat server kosong.

#9 Systemd Service Restart Backoff & Kernel Stability Hardening: Pengaturan restart backoff bertingkat untuk seluruh layanan inti yang dijadwalkan penerapannya pada jam sepi.

Berikut 10 saran fitur baru (di luar 60 saran sebelumnya) yang dirancang khusus untuk memaksimalkan seluruh komponen perangkat keras laptop Anda (termasuk GPU NVIDIA MX350) serta kenyamanan alur kerja harian:

Aktivasi GPU NVIDIA GeForce MX350 untuk Hardware Transcoding (NVENC)
Saat ini chip grafis NVIDIA GeForce MX350 di laptop server Anda belum terpakai dalam mode headless. Memasang nvidia-container-toolkit memungkinkan GPU tersebut mengambil alih tugas berat seperti pembuatan thumbnail video Nextcloud atau konversi rekaman layar secara mandiri, sehingga CPU dual-core i3-1115G4 tetap sepenuhnya fokus melayani Minecraft tanpa penurunan TPS.

RAMDisk tmpfs untuk Cache Berkecepatan Tinggi & Pengurang I/O HDD
Berbeda dari ZRAM (yang mengompresi memori swap), pemasangan partisi tmpfs berkapasitas terbatas (misalnya 256–512 MB) untuk direktori /tmp, sesi PHP Nextcloud, dan cache sementara mencegah ribuan operasi tulis file kecil menghantam piringan HDD mekanis 500 GB.

Power-Flicker Debouncer & Kalkulator Estimasi Sisa Menit Baterai
Melengkapi fitur batas pengisian 80–90% dan shutdown darurat 15%, modul debouncer mencegah banjir notifikasi Discord saat listrik kost berkedip sesaat (charger terputus lalu tersambung lagi dalam 1–3 detik), sekaligus menghitung sisa waktu hidup laptop dalam satuan menit berdasarkan daya watt aktual yang sedang ditarik.

Generator Buku Panduan Pemulihan Darurat Otomatis (RECOVERY-MANUAL.md)
Setiap kali konfigurasi jaringan, port, atau container berubah, skrip otomatis menyusun satu dokumen Markdown mandiri berisi daftar UUID server Pterodactyl, peta volume, aturan firewall, dan urutan perintah pemulihan dari nol yang langsung disinkronkan ke Nextcloud dan Google Drive—sangat berguna jika suatu saat HDD perlu diganti total.

Optimasi Cache Skin & Geometri Lintas Platform (GeyserSkinManager)
Pada jaringan Wi-Fi kost atau kampus yang latensinya berfluktuasi, pengambilan tekstur skin antara server Mojang dan Xbox Live sering memperlambat proses login pemain Bedrock atau memunculkan tampilan karakter bawaan (Steve/Alex). Menambahkan penyimpanan cache skin lokal mempercepat waktu masuk pemain lintas platform secara signifikan.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 27 dari 151
FILE-INI          : part_027_dari_151.md
KATA-GLOBAL       : #104,500 s.d. #108,538 dari 650,101 kata
SHA256-ISI        : 198711a70f1e
ID-KELUAR         : [BATAS-027]  --> cocokkan dengan ID-MASUK di awal part_028_dari_151.md
BERLANJUT-KE      : part_028_dari_151.md (dimulai di kata global #108,539)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... bawaan (Steve/Alex). Menambahkan penyimpanan cache skin lokal mempercepat waktu masuk pemain lintas platform secara signifikan."
AWAL-BAGIAN-BARU  : "Sandbox Hosting Node.js & Python di Pterodactyl Panel Memanfaatkan panel Pterodactyl (:8080) yang sudah berjalan ..."
=============================================================== -->
