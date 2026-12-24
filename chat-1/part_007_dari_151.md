<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 7 dari 151
FILE-INI          : part_007_dari_151.md
KATA-GLOBAL       : #24,071 s.d. #28,089 dari 650,101 kata (4,019 kata)
SHA256-ISI        : c353c849e9c7
ID-MASUK          : [BATAS-006]  <-- cocokkan dengan ID-KELUAR di akhir part_006_dari_151.md
TERSAMBUNG-DARI   : part_006_dari_151.md (berakhir di kata global #24,070)
AKHIR-BAGIAN-LALU : "... Code (misalnya madiun-kost) dan Description, lalu klik Create. Verifikasi: Location madiun-kost muncul di daftar Locations."
AWAL-BAGIAN-INI   : "Buat Node baru (pastikan Daemon Port memakai 8443): Pilih menu Nodes di bilah kiri, klik ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Buat Node baru (pastikan Daemon Port memakai 8443):
Pilih menu Nodes di bilah kiri, klik Create New, lalu isi kolom berikut:

Name: Node-Utama

Location: pilih madiun-kost

FQDN: ketik 192.168.1.105

Communicate Over SSL: pilih Use HTTP Connection (wajib HTTP selama memakai IP lokal tanpa sertifikat SSL)

Behind Proxy: pilih Not Behind Proxy

Total Memory & Disk Space: sesuaikan alokasi kapasitas server (misalnya 16384 MiB untuk RAM dan 102400 MiB untuk Disk)

Daemon Port: ubah dari 8080 menjadi 8443 (wajib diganti agar tidak bentrok dengan port Panel)

SFTP Port: biarkan 2022

Klik Create Node.
Verifikasi: Node tersimpan dan halaman otomatis berpindah ke tab Settings milik Node-Utama.

Tambahkan Alokasi Port Game (Allocations):
Buka tab Allocation di bagian atas halaman Node-Utama, lalu isi formulir di sisi kanan:

IP Address: ketik 0.0.0.0

Ports: ketik 25565 (untuk Minecraft Java), lalu tambahkan juga 19132 (untuk Minecraft Bedrock/Geyser) jika diperlukan

Klik Submit.
Verifikasi: Port 25565 (dan 19132) tampil di tabel Existing Allocations di sebelah kiri.

3. Hubungkan Wings ke Panel dengan Auto-Deploy Token
Salin perintah Auto-Deploy Token dari Panel:
Masih di halaman Node-Utama, buka tab Configuration, lalu klik tombol Generate Token di sebelah kanan. Salin seluruh perintah cd /etc/pterodactyl && sudo wings configure ... yang muncul.
Verifikasi: Perintah konfigurasi lengkap dengan token sudah tersalin ke clipboard.

Tempel perintah token dan uji koneksi Wings secara langsung:
Tempel perintah token tersebut ke terminal server, lalu jalankan mode debug untuk memastikan komunikasi Panel–Wings berjalan lancar:

Bash
sudo wings --debug
Tunggu beberapa detik hingga log menampilkan bahwa Wings berhasil terhubung dan menyinkronkan konfigurasi, lalu tekan Ctrl + C untuk menghentikan mode debug.
Verifikasi: Tidak ada pesan galat connection refused atau certificate pada tampilan log.

Aktifkan layanan Wings secara permanen:

Bash
sudo systemctl enable --now wings
sudo systemctl status wings --no-pager
Kembali ke browser dan segarkan halaman Nodes di dashboard Admin Pterodactyl Panel.
Verifikasi: Status wings di terminal bertuliskan active (running), dan ikon hati di samping Node-Utama pada browser berubah menjadi hijau.

Berkas binary Pterodactyl Wings (26,99 MB) sudah berhasil terunduh dengan utuh dan berfungsi normal. Dua pesan yang muncul di layar terjadi karena:

Permission denied: Perintah chmod u+x hanya memberi izin eksekusi kepada pemilik berkas (root), sehingga saat dijalankan tanpa sudo oleh akun evankece325 aksesnya ditolak.

unknown flag: --version: Wings memakai sub-perintah version tanpa tanda hubung (sudo wings version), bukan --version.


8e0ed1f2-c4c6-4372-afc6-250a5ee90b86.jpg
Lanjutkan langkah berikut untuk mendaftarkan layanan sistem Wings dan menghubungkannya ke Pterodactyl Panel:

Beri Izin Eksekusi Global dan Buat Layanan wings.service
Jalankan perintah berikut di terminal untuk mengecek versi Wings sekaligus membuat layanan systemd agar Wings berjalan otomatis di latar belakang:

Bash
sudo chmod +x /usr/local/bin/wings
sudo wings version
Setelah nomor versi Wings tampil, buat berkas layanannya:

Bash
sudo tee /etc/systemd/system/wings.service > /dev/null << 'EOF'
[Unit]
Description=Pterodactyl Wings Daemon
After=docker.service
Requires=docker.service
PartOf=docker.service

[Service]
User=root
WorkingDirectory=/etc/pterodactyl
LimitNOFILE=4096
PIDFile=/var/run/wings/daemon.pid
ExecStart=/usr/local/bin/wings
Restart=on-failure
StartLimitInterval=180
StartLimitBurst=30
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
Verifikasi: Perintah sudo wings version menampilkan nomor versi Wings (misalnya v1.11.x), dan cat /etc/systemd/system/wings.service menampilkan seluruh isi konfigurasi layanan dengan lengkap.

Buat Location, Node (Node-Utama), dan Allocation di Panel
Buka [http://192.168.1.105:8080/admin](http://192.168.1.105:8080/admin) di browser laptop utamamu:

Locations: Klik Locations -> Create New, isi Short Code dengan madiun-kost dan Description dengan Server Kost, lalu klik Create.

Nodes: Klik Nodes -> Create New, lalu isi pengaturan berikut:

Name: Node-Utama

Location: madiun-kost

FQDN: 192.168.1.105

Communicate Over SSL: pilih Use HTTP Connection (wajib HTTP karena memakai IP lokal tanpa sertifikat SSL)

Behind Proxy: pilih Not Behind Proxy

Total Memory & Disk Space: sesuaikan kapasitas RAM dan penyimpanan laptop server (misalnya 16384 MiB untuk RAM dan 102400 MiB untuk Disk)

Daemon Port: ubah dari 8080 menjadi 8443 (wajib diganti karena port 8080 sudah digunakan oleh container Panel)

SFTP Port: biarkan 2022

Klik Create Node.

Allocation: Buka tab Allocation di bagian atas halaman Node-Utama, isi IP Address dengan 0.0.0.0 dan Ports dengan 25565 (serta 19132 jika berencana menjalankan Bedrock/Geyser), lalu klik Submit.

Verifikasi: Port 25565 (dan 19132) muncul di tabel Existing Allocations di sisi kiri halaman Node-Utama.

Hubungkan Wings dengan Auto-Deploy Token dan Aktifkan Layanan

Masih di halaman Node-Utama, buka tab Configuration, lalu klik Generate Token di sebelah kanan.

Salin seluruh perintah cd /etc/pterodactyl && sudo wings configure ... yang muncul, lalu tempelkan ke terminal server.

Nyalakan layanan Wings secara permanen:

Bash
sudo systemctl enable --now wings
sudo systemctl status wings --no-pager
Verifikasi: Status di terminal menampilkan active (running), dan saat halaman Nodes di browser disegarkan, ikon hati di samping Node-Utama berubah menjadi hijau.

Untuk berkas layanannya, aku ingin memakai nano

Gunakan nano dengan hak akses sudo untuk membuat berkas layanan wings.service secara langsung:

Beri Izin Eksekusi Global dan Pastikan Versi Wings Terbaca
Jalankan perintah berikut agar perintah wings bisa dieksekusi penuh oleh sistem:

Bash
sudo chmod +x /usr/local/bin/wings
sudo wings version
Verifikasi: Terminal menampilkan nomor versi Wings (misalnya v1.11.x) tanpa pesan Permission denied.

Buka Berkas Layanan Baru di nano

Bash
sudo nano /etc/systemd/system/wings.service
Verifikasi: Layar editor nano terbuka dengan judul /etc/systemd/system/wings.service di bagian atas.

Tulis Konfigurasi Layanan Wings ke Dalam nano
Ketik atau tempelkan seluruh baris berikut (pastikan baris [Unit] berada paling atas dan tidak terpotong):

Ini, TOML
[Unit]
Description=Pterodactyl Wings Daemon
After=docker.service
Requires=docker.service
PartOf=docker.service

[Service]
User=root
WorkingDirectory=/etc/pterodactyl
LimitNOFILE=4096
PIDFile=/var/run/wings/daemon.pid
ExecStart=/usr/local/bin/wings
Restart=on-failure
StartLimitInterval=180
StartLimitBurst=30
RestartSec=5s

[Install]
WantedBy=multi-user.target
Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dari nano dengan menekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah terminal tanpa peringatan berkas belum tersimpan.

Muat Ulang systemd dan Periksa Ulang Isi Berkas

Bash
sudo systemctl daemon-reload
cat /etc/systemd/system/wings.service
Verifikasi: Seluruh blok [Unit], [Service], dan [Install] tampil lengkap di terminal tanpa salah ketik.

Daftarkan Node di Panel dan Jalankan Wings

Buka [http://192.168.1.105:8080/admin](http://192.168.1.105:8080/admin) di browser, buat Location (madiun-kost), lalu buat Node (Node-Utama) dengan pengaturan: FQDN 192.168.1.105, Use HTTP Connection, Not Behind Proxy, Daemon Port 8443, dan SFTP Port 2022.

Buka tab Allocation pada Node-Utama dan tambahkan IP 0.0.0.0 dengan port 25565 (serta 19132 jika memakai Bedrock/Geyser).

Buka tab Configuration, klik Generate Token, tempel perintah cd /etc/pterodactyl && sudo wings configure ... ke terminal, lalu aktifkan layanan Wings:

Bash
sudo systemctl enable --now wings
sudo systemctl status wings --no-pager
Verifikasi: Status di terminal menampilkan active (running) dan ikon hati di samping Node-Utama pada halaman Nodes di browser berubah menjadi hijau.

Pada bagian Configuration pembuatan Node tersebut, isikan kapasitas alokasi untuk server game dengan tetap menyisakan ruang bagi sistem Ubuntu, Nextcloud, dan Nginx Proxy Manager:   
Screenshot_2026-12-07-21-40-45-713_com.android.chrome.jpg

1. Isi Kolom Konfigurasi Node
Daemon Server File Directory: Biarkan bawaan /var/lib/pterodactyl/volumes (lokasi penyimpanan seluruh berkas world dan plugin server game).   
Screenshot_2026-12-07-21-40-45-713_com.android.chrome.jpg

Total Memory: Isi 16384 (setara 16 GB dalam satuan MiB—menyisakan sekitar 3–4 GB dari total 20 GB RAM laptop server untuk sistem Ubuntu, Docker, dan database Nextcloud agar tidak kehabisan memori).   
Screenshot_2026-12-07-21-40-45-713_com.android.chrome.jpg

Memory Over-Allocation: Isi 0 (mencegah pembuatan server baru jika total RAM melebihi batas aman 16 GB; isi -1 jika ingin menonaktifkan pengecekan batas RAM).   
Screenshot_2026-12-07-21-40-45-713_com.android.chrome.jpg

Total Disk Space: Isi 307200 (setara 300 GB dalam MiB—menyisakan ruang aman di penyimpanan 500 GB untuk sistem operasi dan file cloud Nextcloud; jika partisi root / lebih kecil, sesuaikan dengan sisa ruang dari perintah df -h / di terminal).   
Screenshot_2026-12-07-21-40-45-713_com.android.chrome.jpg

Disk Over-Allocation: Isi 0 (mencegah alokasi penyimpanan melebihi batas yang ditentukan, atau isi -1 untuk menonaktifkan batas disk).   
Screenshot_2026-12-07-21-40-45-713_com.android.chrome.jpg

Daemon Port: Pastikan tetap 8443 seperti yang sudah terisi di bagian bawah layar (agar tidak bentrok dengan port 8080 milik Pterodactyl Panel).   
Screenshot_2026-12-07-21-40-45-713_com.android.chrome.jpg

SFTP Port (tepat di bawah Daemon Port): Biarkan bawaan 2022.

Verifikasi: Seluruh kolom terisi angka tanpa satuan huruf (hanya angka) dan tidak ada kolom yang kosong sebelum menekan tombol Create Node.

2. Simpan Node & Lanjutkan ke Allocation serta Token
Simpan konfigurasi Node:
Gulir ke bagian paling bawah halaman dan ketuk Create Node.
Verifikasi: Halaman otomatis berpindah ke tampilan pengelolaan Node-Utama dengan tab Settings, Configuration, dan Allocation di bagian atas.

Tambahkan Alokasi Port Game (Allocation):
Ketuk tab Allocation, isi IP Address dengan 0.0.0.0 dan Ports dengan 25565 (serta 19132 jika akan menjalankan Minecraft Bedrock/Geyser), lalu ketuk Submit.
Verifikasi: Port 25565 (dan 19132) muncul di daftar Existing Allocations.

Tautkan Wings di Terminal Server (Configuration):
Ketuk tab Configuration, ketuk Generate Token, salin seluruh perintah cd /etc/pterodactyl && sudo wings configure ... yang muncul, lalu jalankan di terminal laptop server diikuti:

Bash
sudo systemctl enable --now wings
sudo systemctl status wings --no-pager
Verifikasi: Terminal menampilkan status active (running) dan ikon hati di samping Node-Utama pada menu Nodes berubah menjadi hijau.

Aku ingin total memory ram ku isi 15gb

Karena Pterodactyl memakai satuan MiB (1 GB = 1024 MiB), isi kolom Total Memory dengan 15360. Alokasi 15 GB ini sangat aman karena menyisakan sekitar 5 GB RAM untuk sistem Ubuntu, Docker, Nextcloud, dan Nginx Proxy Manager agar tidak mengalami kehabisan memori.

Lanjutkan langkah berikut untuk menyelesaikan pembuatan Node dan menyalakan Pterodactyl Wings:

Lengkapi sisa kolom pada halaman pembuatan Node:

Total Memory: 15360 (tulis angkanya saja tanpa satuan)

Memory Over-Allocation: 0

Total Disk Space: 307200 (setara 300 GB, atau sesuaikan dengan kapasitas penyimpanan yang ingin dialokasikan)

Disk Over-Allocation: 0

Daemon Port & SFTP Port: pastikan tetap 8443 dan 2022, lalu gulir ke bawah dan ketuk Create Node.

Verifikasi: Halaman otomatis berpindah ke menu pengelolaan Node-Utama dengan tab Settings, Configuration, dan Allocation di bagian atas.

Tambahkan alokasi port server game di tab Allocation:

Ketuk tab Allocation, isi IP Address dengan 0.0.0.0 dan Ports dengan 25565 (tambahkan juga 19132 jika berencana menjalankan Minecraft Bedrock/Geyser), lalu ketuk Submit.

Verifikasi: Port 25565 (dan 19132) muncul di daftar Existing Allocations.

Tautkan Wings di terminal server lewat tab Configuration:

Ketuk tab Configuration, ketuk Generate Token, salin seluruh perintah cd /etc/pterodactyl && sudo wings configure ... yang muncul, lalu tempel dan jalankan di terminal laptop server diikuti perintah berikut:

Bash
sudo systemctl enable --now wings
sudo systemctl status wings --no-pager
Verifikasi: Terminal menampilkan status active (running), dan saat kembali ke menu Nodes di browser, ikon hati di samping Node-Utama berubah menjadi hijau.

Aku ingin 150gb

Untuk alokasi penyimpanan 150 GB, isi kolom Total Disk Space dengan 153600 (hasil konversi 
150
×
1024
 MiB
150×1024 MiB).

Lanjutkan langkah berikut untuk menyelesaikan pembuatan Node-Utama dan menautkan Pterodactyl Wings:

Lengkapi Seluruh Kolom Konfigurasi Node di Browser
Pastikan seluruh kolom pada halaman pembuatan Node terisi angka tanpa satuan huruf:

Daemon Server File Directory: /var/lib/pterodactyl/volumes

Total Memory: 15360 (15 GB)

Memory Over-Allocation: 0

Total Disk Space: 153600 (150 GB)

Disk Over-Allocation: 0

Daemon Port: 8443

SFTP Port: 2022

Gulir ke bagian bawah halaman lalu ketuk Create Node.
Verifikasi: Halaman otomatis berpindah ke tampilan pengelolaan Node-Utama dengan tab Settings, Configuration, dan Allocation di bagian atas.

Tambahkan Alokasi Port Server Game (Allocation)
Ketuk tab Allocation, isi IP Address dengan 0.0.0.0 dan Ports dengan 25565 (tambahkan juga 19132 jika akan menjalankan Minecraft Bedrock/Geyser), lalu ketuk Submit.
Verifikasi: Port 25565 (dan 19132) tampil di tabel Existing Allocations di sisi kiri.

Tautkan Wings di Terminal Server (Configuration)
Ketuk tab Configuration, ketuk Generate Token, salin seluruh perintah cd /etc/pterodactyl && sudo wings configure ... yang muncul, lalu tempel dan jalankan di terminal laptop server diikuti perintah berikut:

Bash
sudo systemctl enable --now wings
sudo systemctl status wings --no-pager
Verifikasi: Terminal menampilkan status active (running), dan saat kembali ke menu Nodes di browser, ikon hati di samping Node-Utama berubah menjadi hijau.

Layanan wings.service gagal berjalan dengan pesan Error: Configuration File Not Found karena perintah wings configure sebelumnya gagal mengunduh konfigurasi akibat memakai awalan https:// pada alamat lokal yang hanya berjalan di protokol HTTP (http: server gave HTTP response to HTTPS client).   
b53bb8da-bbb7-4b77-9f3e-267749cf157b

Jalankan Ulang wings configure Menggunakan Awalan http://
Jalankan perintah berikut di terminal server dengan mengubah https:// menjadi http://:

Bash
cd /etc/pterodactyl && sudo wings configure --panel-url http://192.168.1.105:8080 --token ptla_860mrFAFCp15KAI6QZimVEVMrtqHY8SytBa15t5HLNQ --node 1
(Catatan: Jika muncul pesan 401 Unauthorized atau 403 Forbidden karena token sudah kedaluwarsa, buka kembali tab Configuration pada Node-Utama di browser, klik Generate Token, tempel perintah barunya ke terminal, lalu ubah https:// menjadi http:// sebelum menekan Enter).
Verifikasi: Terminal menampilkan pesan Successfully configured wings dan berkas /etc/pterodactyl/config.yml berhasil dibuat.

Mulai Ulang Layanan wings dan Periksa Statusnya

Bash
sudo systemctl restart wings
sudo systemctl status wings --no-pager
Verifikasi: Status di terminal berubah dari activating (auto-restart) menjadi active (running) berwarna hijau tanpa pesan galat Configuration File Not Found.

Pastikan Ikon Hati Node-Utama di Panel Berubah Hijau
Buka [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) di browser perangkat yang terhubung ke Wi-Fi kost, lalu segarkan halaman.
Verifikasi: Ikon hati di sebelah kiri Node-Utama menyala hijau.

Ptla_86OmrFAFCpI5KA1GQZimYEcV4rtqWY8SyfBat5fHLNO

Galat The authentication credentials provided were not valid. muncul karena beberapa karakter token pada perintah sebelumnya keliru terbaca (0/O, 1/I, 6/G, V/Y, H/W), dan token API Pterodactyl wajib diawali huruf kecil ptla_ (bukan Ptla_).   
bc2bdef1-98b4-46ba-8377-8c642ecf32d7

Jalankan Ulang wings configure dengan Token yang Sudah Dikoreksi
Pastikan terminal berada di /etc/pterodactyl dan jalankan perintah berikut (perhatikan huruf kecil ptla_ di awal token):

Bash
cd /etc/pterodactyl && sudo wings configure --panel-url http://192.168.1.105:8080 --token ptla_86OmrFAFCpI5KA1GQZimYEcV4rtqWY8SyfBat5fHLNO --node 1
Verifikasi: Terminal menampilkan pesan Successfully configured wings dan berkas /etc/pterodactyl/config.yml tersimpan tanpa peringatan kredensial tidak valid.

Alternatif Tanpa Token Jika Masih Muncul Pesan Kredensial Tidak Valid
Jika masih ada satu karakter yang berbeda (misalnya huruf O besar vs angka 0), lewati perintah token dan isi konfigurasinya langsung melalui nano:

Buka tab Configuration pada Node-Utama di browser, lalu salin seluruh blok teks YAML di kolom sebelah kiri (Configuration File).

Masuk lewat SSH dari perangkat yang membuka browser (ssh evankece325@192.168.1.105), buka sudo nano /etc/pterodactyl/config.yml, tempel seluruh isinya, lalu simpan (Ctrl + O, Enter, Ctrl + X).

Verifikasi: Jalankan sudo head -n 5 /etc/pterodactyl/config.yml dan pastikan baris awal konfigurasi debug: false serta uuid: tampil lengkap.

Mulai Ulang Layanan wings dan Cek Status di Terminal

Bash
sudo systemctl restart wings
sudo systemctl status wings --no-pager
Verifikasi: Baris Active: di terminal berubah menjadi active (running) berwarna hijau tanpa pesan galat.

Pastikan Ikon Hati Node-Utama di Panel Menyala Hijau
Buka [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) di browser lalu segarkan halaman.
Verifikasi: Ikon hati di sebelah kiri Node-Utama berubah menjadi hijau.

Mana yang keliru?

Format perintahmu sudah benar ([http://192.168.1.105:8080](http://192.168.1.105:8080) dan --node 1 sudah berhasil menghubungi Panel). Bagian yang keliru hanya pada kode --token ptla_....   
87264c27-41c9-4da8-9e64-caac540c60fd

Pada tampilan browser HP, font sans-serif membuat beberapa karakter acak terlihat identik saat dibaca manual—terutama huruf I besar dan l kecil (misalnya pada bagian pI5 vs pl5 atau HLNO vs HlNO), serta angka 0 dan huruf O besar. Jika satu karakter saja tertukar, Panel langsung menolak token dengan pesan The authentication credentials provided were not valid.   
87264c27-41c9-4da8-9e64-caac540c60fd

Gunakan salah satu dari dua cara berikut agar tidak perlu menebak karakter token secara manual:

Cara 1: Salin-Tempel Langsung Lewat SSH (Paling Cepat)
Jika kamu membuka Panel dari HP Android atau laptop utama, hubungkan perangkat tersebut ke server lewat SSH agar perintah token bisa disalin-tempel utuh tanpa salah ketik:

Masuk ke server lewat aplikasi SSH (misalnya Termius di Android atau Terminal/PowerShell di laptop utama):

Bash
ssh evankece325@192.168.1.105
Salin perintah baru dari browser:
Buka tab Configuration pada Node-Utama ([http://192.168.1.105:8080/admin/nodes/1/configuration](http://192.168.1.105:8080/admin/nodes/1/configuration)), ketuk Generate Token, lalu salin seluruh perintah yang muncul.

Tempel ke SSH dan ubah https:// menjadi http://:
Tempel perintah tersebut di terminal SSH, ganti [https://192.168.1.105:8080](https://192.168.1.105:8080) menjadi [http://192.168.1.105:8080](http://192.168.1.105:8080), lalu tekan Enter.
Verifikasi: Terminal menampilkan pesan Successfully configured wings tanpa galat kredensial.

Cara 2: Salin Teks Token di HP Tanpa SSH
Jika kamu tetap ingin mengetik langsung di keyboard laptop server:

Buat token baru di browser HP:
Buka tab Configuration pada Node-Utama, ketuk Generate Token, lalu ketuk ikon Copy atau blok dan salin teks token ptla_... tersebut.

Tempel teks token ke kolom chat ini (atau kirim tangkapan layar popup tokennya) agar karakter I besar, l kecil, 0, dan O bisa dipisahkan dengan jelas sebelum diketik di keyboard server.
Verifikasi: Setelah perintah wings configure dijalankan dengan token yang tepat, terminal menampilkan Successfully configured wings.

Langkah Terakhir Setelah Token Berhasil Diterima
Begitu muncul pesan Successfully configured wings, nyalakan ulang layanan Wings dan periksa statusnya:

Bash
sudo systemctl restart wings
sudo systemctl status wings --no-pager
Verifikasi: Baris Active: di terminal berubah menjadi active (running) berwarna hijau, dan ikon hati di samping Node-Utama pada menu Nodes di browser menyala hijau.

Perintah wings configure melalui sesi SSH sudah berhasil mengunduh konfigurasi dari Panel (Successfully configured wings.). Status activating (auto-restart) dengan status=1/FAILURE pada layar server muncul karena layanan wings sempat dinyalakan sebelum berkas config.yml tersebut selesai dibuat.   
f837ab62-d976-4c0e-ac76-ed9d0329ebae
+ 1

Mulai ulang layanan wings agar membaca config.yml yang baru:
Jalankan perintah berikut di terminal server (atau lewat tab SSH) untuk memuat ulang layanan dan memeriksa status terbarunya:

Bash
sudo systemctl restart wings
sleep 3
sudo systemctl status wings --no-pager
Verifikasi: Baris Active: berubah dari activating (auto-restart) menjadi active (running) berwarna hijau tanpa kode keluar status=1/FAILURE.

Jalankan mode debug jika status masih auto-restart atau failed:
Apabila setelah langkah pertama statusnya belum berubah menjadi active (running), tampilkan log proses jalannya Wings secara langsung untuk melihat penyebab galat berikutnya:

Bash
sudo wings --debug
(Tekan Ctrl + C untuk keluar setelah baris pesan galat atau log koneksi muncul di layar).
Verifikasi: Terminal menampilkan log inisialisasi Wings secara rinci tanpa pesan Error: Configuration File Not Found.

Periksa indikator status Node-Utama di Pterodactyl Panel:
Buka kembali halaman [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) di browser laptop utamamu lalu segarkan halaman.
Verifikasi: Ikon hati di sebelah kiri Node-Utama berubah menjadi hijau, yang menandakan komunikasi antara Panel dan Wings sudah aktif sepenuhnya.

Layanan wings.service langsung berhenti dalam 51 milidetik (code=exited, status=1/FAILURE) dan tertahan batas restart terlalu cepat (Start request repeated too quickly) karena proses boot Wings mengalami galat internal saat inisialisasi Docker. Penyebab paling umum pada server yang sudah menjalankan Docker Compose (NPM, Pterodactyl Panel, dan Nextcloud) sebelum Wings adalah bentrok subnet jaringan bridge bawaan Wings (172.18.0.0/16) dengan salah satu jaringan container yang sudah lebih dulu aktif.   
2492a68d-7d0f-4ed5-8972-1ba0c9e91dbb.jpg
+ 1

Ikuti empat langkah berikut untuk memastikan pesan galatnya, mengganti subnet Docker Wings, dan menyalakan ulang layanannya:

Periksa Pesan Galat Asli Wings dari journalctl
Karena systemctl status hanya menampilkan ringkasan akhir dari systemd, tampilkan log asli milik Wings dengan perintah berikut:

Bash
sudo journalctl -u wings -n 25 --no-pager
Verifikasi: Terminal menampilkan penyebab spesifik Wings berhenti (umumnya tertulis Pool overlaps with other one on this address space akibat bentrok subnet 172.18.0.0/16).

Ubah Subnet Jaringan Docker Wings ke 172.25.0.0/16
Jika log menampilkan galat pool overlaps, pindahkan konfigurasi jaringan pterodactyl_nw di /etc/pterodactyl/config.yml ke rentang subnet kosong 172.25.0.0/16:

Bash
sudo sed -i 's/172\.18\.0\./172.25.0./g' /etc/pterodactyl/config.yml
grep -A 14 "network:" /etc/pterodactyl/config.yml
(Jika ingin mengedit manual dengan nano, buka sudo nano /etc/pterodactyl/config.yml, ubah 172.18.0.1 dan 172.18.0.0/16 menjadi 172.25.0.1 dan 172.25.0.0/16, lalu simpan dengan Ctrl + O, Enter, Ctrl + X).
Verifikasi: Output grep menampilkan interface: 172.25.0.1, subnet: 172.25.0.0/16, dan gateway: 172.25.0.1.

Reset Penghitung Gagal systemd dan Jalankan Ulang wings
Hapus status kunci restart terlalu cepat pada systemd sebelum menyalakan kembali layanan Wings:

Bash
sudo systemctl reset-failed wings
sudo systemctl restart wings
sleep 3
sudo systemctl status wings --no-pager
Verifikasi: Baris Active: berubah menjadi active (running) berwarna hijau tanpa pesan status=1/FAILURE.

Pastikan Ikon Hati Node-Utama di Panel Menyala Hijau
Buka [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) di browser perangkat yang terhubung ke Wi-Fi kost lalu segarkan halaman.
Verifikasi: Ikon hati di sebelah kiri Node-Utama berubah menjadi hijau.

Log journalctl mengonfirmasi bahwa Wings sudah berhasil terhubung ke API Panel, tetapi gagal saat membuat antarmuka jaringan pterodactyl0 karena alamat bawaan 172.18.0.0/16 bentrok dengan salah satu jaringan bridge Docker Compose yang sudah aktif (Pool overlaps with other one on this address space).   
4a5ca7cf-7073-475e-9121-9eeca642eedb.jpg

Pindahkan subnet jaringan Wings ke rentang kosong 172.25.0.0/16 melalui langkah berikut:

Ubah Alamat Subnet 172.18.0.x Menjadi 172.25.0.x di /etc/pterodactyl/config.yml
Buka berkas konfigurasi Wings menggunakan nano:

Bash
sudo nano /etc/pterodactyl/config.yml
Gulir ke bagian docker: -> network:, lalu ubah tiga baris yang memakai 172.18.0. menjadi 172.25.0. seperti berikut:

YAML
Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X (atau jalankan sudo sed -i 's/172\.18\.0\./172.25.0./g' /etc/pterodactyl/config.yml jika ingin mengganti ketiganya otomatis).
Verifikasi: Jalankan grep -A 15 "network:" /etc/pterodactyl/config.yml dan pastikan interface, subnet, serta gateway sudah tertulis 172.25.0.1 dan 172.25.0.0/16.

Reset Penghitung Gagal systemd dan Jalankan Ulang Layanan wings
Hapus status kunci restart terlalu cepat pada systemd lalu nyalakan kembali Wings:

Bash
sudo systemctl reset-failed wings
sudo systemctl restart wings
sleep 3
sudo systemctl status wings --no-pager
Verifikasi: Baris Active: berubah menjadi active (running) berwarna hijau tanpa pesan code=exited, status=1/FAILURE.

Periksa Status Node-Utama di Browser
Buka [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) pada perangkat yang terhubung ke Wi-Fi kost lalu segarkan halaman.
Verifikasi: Ikon hati di sebelah kiri Node-Utama menyala hijau, menandakan node siap dipakai untuk membuat server game.

Layanan wings.service masih gagal menyala (status=1/FAILURE) setelah pengeditan manual di nano karena kemungkinan masih ada baris subnet 172.18.0.0/16 atau gateway: 172.18.0.1 di bagian bawah blok network: yang belum terganti, atau terdapat galat baru pada log terbaru.   
1689036b-acfc-49b2-af1a-ed3837058e74.jpg

Ikuti empat langkah berikut (disarankan menempelkan perintah melalui tab SSH di laptop utama agar tidak ada salah ketik):

Periksa Log Terbaru dan Sisa Baris 172.18. di Konfigurasi Wings
Jalankan perintah berikut untuk melihat pesan galat terakhir setelah proses restart dan memastikan apakah masih ada alamat 172.18. yang tertinggal di /etc/pterodactyl/config.yml:

Bash
sudo journalctl -u wings -n 15 --no-pager
sudo grep -n "172\." /etc/pterodactyl/config.yml
Verifikasi: Terminal menampilkan baris pesan galat terbaru dan daftar baris IP 172.x.x.x di dalam config.yml.

Ganti Seluruh Subnet 172.18.0. ke 172.25.0. Secara Otomatis
Jalankan perintah berikut untuk memastikan ketiga baris (interface, subnet, dan gateway) seluruhnya berubah menjadi 172.25.0.x serta menghapus sisa jaringan bridge lama jika sempat terbentuk:

Bash
sudo sed -i 's/172\.18\.0\./172.25.0./g' /etc/pterodactyl/config.yml
sudo docker network rm pterodactyl_nw 2>/dev/null || true
sudo grep -n "172\." /etc/pterodactyl/config.yml
Verifikasi: Ketiga baris hasil grep seluruhnya menampilkan 172.25.0.1 dan 172.25.0.0/16 tanpa ada lagi angka 172.18.

Reset Penghitung Gagal dan Jalankan Ulang Layanan wings

Bash
sudo systemctl reset-failed wings
sudo systemctl restart wings
sleep 3
sudo systemctl status wings --no-pager
Verifikasi: Baris Active: berubah menjadi active (running) berwarna hijau tanpa kode keluar status=1/FAILURE.

Pastikan Ikon Hati Node-Utama di Panel Berubah Hijau
Buka [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) di browser laptop utamamu lalu segarkan halaman.
Verifikasi: Ikon hati di sebelah kiri Node-Utama menyala hijau, menandakan Wings siap dipakai membuat server game.

Hasil grep memastikan penyebabnya: baris 64 sudah berubah menjadi 172.25.0.1, tetapi baris 77 (subnet: 172.18.0.0/16) dan baris 78 (gateway: 172.18.0.1) masih memakai subnet lama yang bentrok dengan jaringan Docker aktif.   
0a6e9d96-cc5c-4c5d-a902-b99660646ad4

Ubah sisa baris 172.18.0. di baris 77 dan 78 menjadi 172.25.0.:
Jalankan perintah berikut di sesi SSH untuk mengganti kedua baris tersisa sekaligus memeriksa hasilnya:

Bash
sudo sed -i 's/172\.18\.0\./172.25.0./g' /etc/pterodactyl/config.yml
sudo grep -n "172\." /etc/pterodactyl/config.yml
Verifikasi: Ketiga baris hasil grep (baris 64, 77, dan 78) seluruhnya menampilkan 172.25.0.1, 172.25.0.0/16, dan 172.25.0.1.

Bersihkan sisa jaringan lama dan nyalakan ulang layanan wings:

Bash
sudo docker network rm pterodactyl_nw 2>/dev/null || true
sudo systemctl reset-failed wings
sudo systemctl restart wings
sleep 3
sudo systemctl status wings --no-pager
Verifikasi: Baris Active: di terminal berubah menjadi active (running) berwarna hijau tanpa kode keluar status=1/FAILURE.

Periksa status Node-Utama di Pterodactyl Panel:
Buka [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) di browser laptop utamamu lalu segarkan halaman.
Verifikasi: Ikon hati di sebelah kiri Node-Utama menyala hijau, menandakan Wings siap dipakai membuat server game.

Layanan wings.service kini sudah berstatus active (running), antarmuka jaringan pterodactyl0 berhasil dibuat pada subnet 172.25.0.0/16, serta layanan daemon (8443) dan SFTP (2022) berjalan normal tanpa galat.   
b70015b0-825a-45ae-b773-c1f228f7abb6.jpg

Lanjutkan tiga langkah berikut untuk memastikan status Node di browser dan membuat server Minecraft pertamamu:

Pastikan Ikon Hati Node-Utama Menyala Hijau di Panel
Buka [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) di browser laptop utamamu lalu segarkan halaman.
Verifikasi: Ikon hati di sebelah kiri Node-Utama menyala hijau, yang menandakan komunikasi Panel dengan daemon Wings sudah terhubung penuh.

Buat Server Minecraft Pertama di Pterodactyl Panel
Masih di halaman Admin ([http://192.168.1.105:8080/admin](http://192.168.1.105:8080/admin)), pilih menu Servers di bilah kiri, klik Create New, lalu isi pengaturan berikut:

Server Name: isi nama server yang diinginkan (misalnya Survival-Server)

Server Owner: ketik dan pilih akun administratormu

Node & Default Allocation: pilih Node-Utama dan alamat 0.0.0.0:25565

CPU Limit: isi 0 (tanpa batasan thread, atau isi 200 untuk batas maksimal 2 thread)

Memory: isi 4096 (4 GB RAM, atau 6144 untuk 6 GB dari total 15 GB pada Node)

Swap & Disk Space: isi Swap 0 dan Disk Space 20480 (20 GB dalam MiB)

Nest & Egg: pilih Nest Minecraft dan Egg Paper (ringan serta mendukung plugin)

Docker Image: pilih Java 21 (untuk Minecraft 1.20.5 ke atas; pilih Java 17 jika memakai versi 1.18–1.20.4)

Minecraft Version: biarkan latest (atau ketik versi spesifik seperti 1.21.4)

Klik Create Server di pojok kanan bawah.
Verifikasi: Halaman berpindah ke daftar server dan Wings mulai mengunduh image Docker Java serta berkas PaperMC secara otomatis (tunggu hingga status Installing selesai).

Nyalakan Server, Setujui EULA, dan Uji Koneksi
Buka halaman pengelolaan server yang baru dibuat, klik tombol Start di tab Console, lalu klik I Accept ketika muncul jendela persetujuan Minecraft EULA.
Verifikasi: Log konsol menampilkan Done (...s)! For help, type "help", dan server dapat dimasuki melalui menu Multiplayer Minecraft dengan alamat 192.168.1.105:25565.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 7 dari 151
FILE-INI          : part_007_dari_151.md
KATA-GLOBAL       : #24,071 s.d. #28,089 dari 650,101 kata
SHA256-ISI        : c353c849e9c7
ID-KELUAR         : [BATAS-007]  --> cocokkan dengan ID-MASUK di awal part_008_dari_151.md
BERLANJUT-KE      : part_008_dari_151.md (dimulai di kata global #28,090)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... For help, type "help", dan server dapat dimasuki melalui menu Multiplayer Minecraft dengan alamat 192.168.1.105:25565."
AWAL-BAGIAN-BARU  : "Galat GET [http://192.168.1.105:8443/api/system](http://192.168.1.105:8443/api/system) net::ERR_CONNECTION_TIMED_OUT pada konsol browser terjadi karena firewall UFW di laptop server belum ..."
=============================================================== -->
