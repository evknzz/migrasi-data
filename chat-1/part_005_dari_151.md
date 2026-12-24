<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 5 dari 151
FILE-INI          : part_005_dari_151.md
KATA-GLOBAL       : #16,027 s.d. #20,033 dari 650,101 kata (4,007 kata)
SHA256-ISI        : 426f5af05b16
ID-MASUK          : [BATAS-004]  <-- cocokkan dengan ID-KELUAR di akhir part_004_dari_151.md
TERSAMBUNG-DARI   : part_004_dari_151.md (berakhir di kata global #16,026)
AKHIR-BAGIAN-LALU : "... tertangkap di sekitar laptop, sedangkan systemctl status menunjukkan apakah autentikasi ke SSID berhasil atau ditolak."
AWAL-BAGIAN-INI   : "Tambahkan Profil Wi-Fi Kos Sekaligus (Opsional Sebelum Pulang ke Kos) Buka kembali sudo nano /etc/netplan/99-wifi.yaml ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Tambahkan Profil Wi-Fi Kos Sekaligus (Opsional Sebelum Pulang ke Kos)
Buka kembali sudo nano /etc/netplan/99-wifi.yaml dan tambahkan nama serta sandi Wi-Fi kos tepat di bawah blok "MHS_PNM": dengan spasi menjorok yang sejajar (8 spasi untuk nama Wi-Fi, 10 spasi untuk password:) agar laptop langsung terhubung otomatis saat dinyalakan di kos nanti.
Verifikasi: Jalankan sudo netplan try atau sudo netplan apply dan pastikan tidak muncul pesan Invalid YAML.

Pastikan Docker dan Docker Compose Siap untuk Fase 2
Cek versi Docker yang sudah terpasang di sistemmu:

Bash
docker --version && docker compose version
Verifikasi: Terminal menampilkan nomor versi Docker version 2x.x.x dan Docker Compose version v2.x.x tanpa galat izin akses.

Ini kan saya setup di kampus, jika saya pindah ke kos nanti apakah wifinya harus diubah setingannya?

Ya, pengaturan di /etc/netplan/99-wifi.yaml harus ditambahkan atau diganti dengan nama (SSID) dan kata sandi Wi-Fi kos, karena berkas tersebut saat ini baru menyimpan profil Wi-Fi kampus (MHS_PNM).

Netplan mendukung penyimpanan lebih dari satu profil Wi-Fi sekaligus. Jika kamu mendaftarkan Wi-Fi kos sekarang sebelum laptop dimatikan di kampus, server akan otomatis terhubung ke internet begitu dinyalakan di kos tanpa perlu menancapkan monitor atau keyboard lagi.

Cara Menambahkan Wi-Fi Kos Sekarang Lewat nano
Buka berkas konfigurasi Wi-Fi:

Bash
sudo nano /etc/netplan/99-wifi.yaml
Tambahkan blok Wi-Fi kos tepat di bawah profil kampus:
Gunakan tombol Spasi (jangan Tab) dan pastikan posisi menjoroknya sejajar dengan "MHS_PNM": (8 spasi untuk nama Wi-Fi, 10 spasi untuk password:). Ganti NAMA_WIFI_KOS dan PASSWORD_WIFI_KOS sesuai data Wi-Fi kosmu:

YAML

Tree

Kode

network
:

Copy path
version
:
2

Copy path
renderer
:
networkd

Copy path

wifis
:

Copy path

wlp3s0
:
3 keys

Copy path
(Jika server tidak akan dibawa ke kampus lagi, kamu cukup mengganti "MHS_PNM" dan "sustainability" langsung dengan data Wi-Fi kos).

Simpan dan uji validitas sintaks YAML:
Tekan Ctrl + O, Enter, lalu Ctrl + X untuk keluar dari nano. Setelah itu jalankan perintah berikut untuk memastikan tidak ada kesalahan spasi tanpa memutus koneksi kampus:

Bash
sudo netplan generate
Jika perintah selesai tanpa pesan error, susunan YAML sudah valid.

3 Hal Penting Saat Pindah ke Jaringan Kos
Alamat IP Lokal Akan Berubah: Di kampus server mendapat IP 10.253.0.120, sedangkan di kos IP-nya akan mengikuti router kos (biasanya 192.168.1.x atau 192.168.0.x). Saat pertama kali menyalakan laptop di kos, cek IP barunya lewat layar server (ip -br a) atau lihat daftar Connected Devices di halaman admin router kos agar kamu bisa melakukan SSH dari laptop utama.

Pastikan optional: true Ada di Konfigurasi LAN: Jangan hapus berkas /etc/netplan/90-lan.yaml yang memiliki baris optional: true, karena pengaturan tersebut mencegah Ubuntu menunggu 2 menit saat booting tanpa kabel LAN.

Lanjutkan Instalasi Layanan di Kos: Sebaiknya jalankan instalasi Nginx Proxy Manager, Pterodactyl, dan Nextcloud setelah laptop berada di jaringan Wi-Fi kos agar konfigurasi IP lokal dan tunnel akses publik (Playit.gg / Cloudflare) langsung mengarah ke jaringan permanennya.

Apakah kamu sudah mengetahui nama dan kata sandi Wi-Fi kos untuk dimasukkan sekarang, atau ingin memastikan paket wpasupplicant dan Docker sudah terpasang sempurna sebelum pulang dari kampus?

Oke mari kita lanjutkan ke fase 2

Pada Fase 2, ketiga layanan utama (Nginx Proxy Manager, Pterodactyl Panel, dan Nextcloud) akan dijalankan di dalam Docker dalam satu jaringan internal (proxy_net) agar saling terhubung tanpa bentrok port.

(Tips: Agar tidak perlu mengetik panjang di layar server, buka terminal/PowerShell di laptop utamamu dan masuk lewat ssh evankece325@<IP-SERVER>, lalu salin-tempel perintah di bawah ini).

1. Siapkan Folder Kerja, Jaringan Docker, dan Port UFW
Buat struktur folder terpisah di direktori ~/homelab, buat jaringan internal Docker proxy_net, dan buka port akses sementara (8080 untuk Pterodactyl Panel serta 8081 untuk Nextcloud) di firewall UFW:

Bash
mkdir -p ~/homelab/{npm,pterodactyl,nextcloud}
docker network create proxy_net
sudo ufw allow 8080/tcp
sudo ufw allow 8081/tcp
Verifikasi: Jalankan docker network ls dan pastikan nama proxy_net muncul di dalam daftar jaringan Docker.

2. Jalankan Nginx Proxy Manager (Reverse Proxy)
Buat berkas konfigurasi menggunakan nano:

Bash
nano ~/homelab/npm/docker-compose.yml
Masukkan konfigurasi berikut (gunakan 2 spasi per tingkat, jangan gunakan Tab), lalu simpan dengan Ctrl + O, Enter, dan keluar dengan Ctrl + X:

YAML
Jalankan container Nginx Proxy Manager:

Bash
cd ~/homelab/npm && docker compose up -d
Verifikasi: Jalankan docker ps dan pastikan container npm berstatus Up. Buka http://<IP-SERVER>:81 di browser laptop utama dan buat akun administrator pertamamu.

3. Jalankan Pterodactyl Panel (Dashboard Server Game)
Buat berkas konfigurasi menggunakan nano:

Bash
nano ~/homelab/pterodactyl/docker-compose.yml
Ganti <IP-SERVER>, <SANDI_DB_PTERO>, dan <SANDI_ROOT_PTERO> sesuai keinginanmu, lalu simpan (Ctrl + O, Enter, Ctrl + X):

YAML
Jalankan container dan buat akun Admin Pterodactyl:
Tunggu sekitar 25 detik setelah docker compose up -d agar migrasi database selesai, lalu jalankan perintah pembuatan akun admin:

Bash
cd ~/homelab/pterodactyl && docker compose up -d
sleep 25
docker compose exec panel php artisan p:user:make
Ikuti pertanyaan yang muncul di terminal:

Is this user an administrator? Ketik yes

Email Address: masukkan email (misal admin@evknz.local)

Username: ketik evankece325

First Name & Last Name: isi namamu

Password: masukkan kata sandi login panel (minimal 8 karakter)

Verifikasi: Buka http://<IP-SERVER>:8080 di browser laptop utama dan login menggunakan akun yang baru dibuat.

4. Jalankan Nextcloud (Cloud Storage Pribadi)
Buat berkas konfigurasi menggunakan nano:

Bash
nano ~/homelab/nextcloud/docker-compose.yml
Ganti <IP-SERVER>, <SANDI_DB_NC>, dan <SANDI_ROOT_NC>, lalu simpan (Ctrl + O, Enter, Ctrl + X):

YAML
Jalankan container Nextcloud:

Bash
cd ~/homelab/nextcloud && docker compose up -d
Verifikasi: Buka http://<IP-SERVER>:8081 di browser laptop utama, buat akun administrator Nextcloud (kolom database sudah terisi otomatis sehingga tidak perlu diubah), dan tunggu hingga halaman utama penyimpanan cloud terbuka.

5. Periksa Seluruh Container yang Berjalan
Jalankan perintah berikut untuk memastikan ketujuh container dari ketiga layanan aktif bersamaan:

Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Terminal menampilkan npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis seluruhnya berstatus Up.

Persiapan awal Fase 2 sudah berhasil: folder ~/homelab/{npm,pterodactyl,nextcloud} telah terbuat, jaringan internal Docker proxy_net aktif, port 8080 dan 8081 terbuka di UFW, serta paket wpasupplicant dan iw dipastikan sudah terpasang. Status wlp3s0 yang masih DOWN wajar karena jaringan MHS_PNM memakai autentikasi kampus atau tombol radio Wi-Fi laptop (Fn + F3) belum aktif, sehingga kita bisa langsung mengunduh dan menjalankan seluruh container sekarang lewat kabel LAN enp2s0 (10.253.0.120).   
5d8fb472-9cd3-48cf-8c31-d517dc5bb128

(Tips: Jika laptop utamamu terhubung ke jaringan lab yang sama, kamu bisa masuk lewat ssh evankece325@10.253.0.120 agar bisa menyalin-tempel konfigurasi di bawah tanpa mengetik manual).

1. Jalankan Nginx Proxy Manager (Reverse Proxy)
Buat berkas konfigurasi menggunakan nano:

Bash
nano ~/homelab/npm/docker-compose.yml
Ketik susunan berikut menggunakan 2 spasi per tingkat (jangan gunakan tombol Tab):

YAML
Simpan dengan menekan Ctrl + O, Enter, lalu keluar dengan Ctrl + X.

Unduh image dan jalankan container NPM:

Bash
cd ~/homelab/npm && docker compose up -d
Verifikasi: Jalankan docker ps dan pastikan container npm berstatus Up. Coba buka [http://10.253.0.120:81](http://10.253.0.120:81) di browser untuk membuat akun admin awal NPM.

2. Jalankan Pterodactyl Panel (Dashboard Server Game)
Buat berkas konfigurasi menggunakan nano:

Bash
nano ~/homelab/pterodactyl/docker-compose.yml
Ganti <SANDI_DB_PTERO> dan <SANDI_ROOT_PTERO> dengan kata sandi kombinasi huruf dan angka (hindari simbol : atau # di dalam YAML):

YAML
Simpan dengan menekan Ctrl + O, Enter, lalu keluar dengan Ctrl + X.

Jalankan container dan buat akun Administrator Panel:
Tunggu sekitar 25 detik agar inisialisasi tabel database selesai sebelum membuat akun admin:

Bash
cd ~/homelab/pterodactyl && docker compose up -d
sleep 25
docker compose exec panel php artisan p:user:make
Isi pertanyaan interaktif yang muncul:

Is this user an administrator? Ketik yes

Email Address: ketik admin@evknz.local

Username: ketik evankece325

First Name & Last Name: ketik namamu

Password: buat kata sandi login dashboard (minimal 8 karakter)

Verifikasi: Buka [http://10.253.0.120:8080](http://10.253.0.120:8080) di browser dan pastikan kamu bisa login ke dashboard Pterodactyl Panel.

3. Jalankan Nextcloud (Cloud Storage Pribadi)
Buat berkas konfigurasi menggunakan nano:

Bash
nano ~/homelab/nextcloud/docker-compose.yml
Ganti <SANDI_DB_NC> dan <SANDI_ROOT_NC> dengan kata sandi kombinasi huruf dan angka (aturan NEXTCLOUD_TRUSTED_DOMAINS sudah menyertakan 192.168.*.* agar tetap bisa diakses langsung saat pindah ke Wi-Fi kos nanti):

YAML
Simpan dengan menekan Ctrl + O, Enter, lalu keluar dengan Ctrl + X.

Jalankan container Nextcloud:

Bash
cd ~/homelab/nextcloud && docker compose up -d
Verifikasi: Buka [http://10.253.0.120:8081](http://10.253.0.120:8081) di browser, buat akun admin Nextcloud pertama kali (bagian database sudah otomatis terkonfigurasi), dan pastikan halaman utama penyimpanan file terbuka.

4. Verifikasi Seluruh Layanan Berjalan Bersamaan
Jalankan perintah berikut untuk mengecek status ketujuh container sekaligus:

Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis) seluruhnya tampil dengan status Up.

Galat services.npm.networks.proxy_net additional properties 'external' not allowed muncul karena blok networks: di bagian bawah berkas menjorok ke dalam blok npm: (di bawah services:), sehingga Docker menganggap external: true ditulis di dalam pengaturan service npm. Kata kunci networks: beserta external: true harus berada di tingkat paling luar (mentok kiri 0 spasi, sejajar dengan services:).   
2f43efe9-6785-480a-b52b-92abc3211ab0

Ikuti tiga langkah berikut untuk memperbaiki susunan berkas tersebut dan menjalankan Nginx Proxy Manager:

Buka kembali berkas konfigurasi NPM di nano:

Bash
nano ~/homelab/npm/docker-compose.yml
Verifikasi: Layar editor nano terbuka dan menampilkan isi /home/evankece325/homelab/npm/docker-compose.yml.

Sejajarkan kata networks: bagian bawah dengan services: (0 spasi):
Periksa jumlah spasi di setiap baris (gunakan tombol Spasi, jangan tombol Tab) agar susunannya persis seperti berikut:

YAML
0 spasi (mentok kiri): services: dan networks: (bagian paling bawah).

2 spasi: npm: (di atas) dan proxy_net: (di bawah).

4 spasi: image:, container_name:, restart:, ports:, volumes:, networks: (milik npm), serta external: true (di bawah).

6 spasi: - "80:80", - "81:81", - "443:443", - ./data:/data, - ./letsencrypt:/etc/letsencrypt, dan - proxy_net.

Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah evankece325@evknz:~/homelab/npm$ tanpa peringatan berkas belum tersimpan.

Uji validasi YAML dan jalankan container NPM:
Gunakan docker compose config -q untuk memastikan struktur YAML bebas galat sebelum langsung menjalankan container:

Bash
docker compose config -q && docker compose up -d
Verifikasi: Perintah berjalan tanpa pesan galat merah, dan perintah docker ps menampilkan container npm dengan status Up.

(Catatan untuk langkah Pterodactyl dan Nextcloud berikutnya: terapkan aturan yang sama—pastikan blok networks: yang berada di paling bawah selalu mentok kiri 0 spasi sejajar dengan services:).

Galat services.networks.proxy_net false schema muncul karena kata kunci networks: di bagian bawah masih menjorok 2 spasi ke dalam blok services: (sejajar dengan npm:), sehingga Docker mengira networks adalah nama container baru.   
11ddd6bf-feb1-4e69-9b8f-378afe22d1c5.jpg

Ikuti langkah-langkah berikut untuk memindahkan blok networks: ke tepi paling kiri layar dan menjalankan Nginx Proxy Manager:

Buka kembali berkas docker-compose.yml di nano:

Bash
nano ~/homelab/npm/docker-compose.yml
Verifikasi: Editor nano terbuka dan menampilkan isi berkas /home/evankece325/homelab/npm/docker-compose.yml.

Geser baris networks: di bagian bawah hingga menempel di tepi paling kiri (0 spasi):
Arahkan kursor ke baris networks: yang berada tepat di atas proxy_net:, tekan Backspace sebanyak 2 kali hingga huruf n menempel di tepi paling kiri layar (tepat di bawah huruf s pada services: di baris pertama), lalu sesuaikan dua baris di bawahnya:

YAML
networks: (paling bawah) — menempel tepi kiri (0 spasi, sejajar vertikal dengan services:).

proxy_net: — menjorok 2 spasi (sejajar vertikal dengan npm:).

external: true — menjorok 4 spasi (sejajar vertikal dengan image: dan networks: milik npm).

Verifikasi: Huruf n pada networks: paling bawah berada tepat di kolom pertama (tepi paling kiri layar nano).

Simpan perubahan dan keluar dari nano:
Tekan Ctrl + O, tekan Enter, lalu tekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah evankece325@evknz:~/homelab/npm$ tanpa peringatan berkas belum tersimpan.

Jalankan container Nginx Proxy Manager:

Bash
docker compose up -d
Verifikasi: Docker mulai mengunduh (Pulling) image dan menampilkan status Container npm Started. Setelah selesai, jalankan docker ps untuk memastikan npm berstatus Up.

Susunan berkas YAML sudah valid, tetapi Docker gagal mengunduh image karena terdapat salah ketik pada baris image: yaitu lastest (kelebihan huruf s), yang seharusnya ditulis latest.   
b14c3733-636c-4f1f-bb4c-4117e7526e0c.jpg

Ikuti tiga langkah berikut untuk memperbaiki penulisan tag tersebut dan menjalankan Nginx Proxy Manager:

Buka kembali berkas docker-compose.yml di nano:

Bash
nano ~/homelab/npm/docker-compose.yml
Verifikasi: Editor nano terbuka dan menampilkan isi berkas /home/evankece325/homelab/npm/docker-compose.yml.

Ubah tulisan lastest menjadi latest dan simpan berkas:
Arahkan kursor ke baris ke-3 (image: jc21/nginx-proxy-manager:lastest), lalu hapus huruf s pertama pada kata lastest sehingga baris tersebut menjadi:

YAML
image: jc21/nginx-proxy-manager:latest
Simpan perubahan dengan menekan Ctrl + O, tekan Enter, lalu keluar dari nano dengan menekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah evankece325@evknz:~/homelab/npm$ tanpa ada pesan peringatan berkas belum tersimpan.

Jalankan ulang container Nginx Proxy Manager:

Bash
docker compose up -d && docker ps
Verifikasi: Proses pengunduhan (Pulling) selesai tanpa galat not found, muncul keterangan Container npm Started, dan daftar docker ps menampilkan container npm berstatus Up.

Container NPM sudah Up. Lanjut ke pemasangan Pterodactyl Panel dan pembuatan akun admin.

Pemasangan Pterodactyl Panel menjalankan tiga container sekaligus (MariaDB untuk database, Redis untuk cache, dan Panel untuk antarmuka web) yang terhubung ke jaringan proxy_net.

Ikuti lima langkah berikut di terminal Ubuntu Server:

Buka berkas konfigurasi baru menggunakan nano:

Bash
nano ~/homelab/pterodactyl/docker-compose.yml
Verifikasi: Layar editor nano terbuka menampilkan lembar kosong /home/evankece325/homelab/pterodactyl/docker-compose.yml.

Tulis konfigurasi Docker Compose Pterodactyl Panel:
Ganti <SANDI_DB_PTERO> dan <SANDI_ROOT_PTERO> dengan kata sandi kombinasi huruf dan angka (hindari simbol : atau #). Gunakan 2 spasi per tingkat (jangan tombol Tab) dan pastikan kata networks: di baris paling bawah menempel di tepi kiri (0 spasi, sejajar dengan services:):

YAML
Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dari nano dengan menekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah terminal tanpa pesan peringatan berkas belum tersimpan.

Periksa validitas YAML dan jalankan container Pterodactyl:
Perintah docker compose config -q memeriksa struktur spasi sebelum mengunduh image dan menyalakan ketiga container:

Bash
cd ~/homelab/pterodactyl
docker compose config -q && docker compose up -d
Verifikasi: Proses pengunduhan selesai tanpa galat merah dan perintah docker ps menampilkan ptero-db, ptero-redis, serta ptero-panel seluruhnya berstatus Up.

Tunggu inisialisasi database selesai, lalu buat akun Administrator:
Beri jeda sekitar 25 detik agar container ptero-panel selesai membuat tabel database otomatis, lalu jalankan perintah pembuatan akun admin:

Bash
sleep 25
docker compose exec panel php artisan p:user:make
Isi lima pertanyaan interaktif yang muncul di terminal secara berurutan:

Is this user an administrator? Ketik yes lalu tekan Enter.

Email Address: Ketik admin@evknz.local (atau emailmu) lalu tekan Enter.

Username: Ketik evankece325 lalu tekan Enter.

First Name & Last Name: Ketik nama depan dan nama belakangmu.

Password: Ketik kata sandi login dashboard (minimal 8 karakter; karakter tidak akan muncul di layar saat diketik).
Verifikasi: Terminal menampilkan tabel berisi ID, email, dan username akun admin baru tanpa pesan galat koneksi database.

Uji akses dashboard Pterodactyl Panel melalui browser:
Buka alamat [http://10.253.0.120:8080](http://10.253.0.120:8080) di browser perangkat yang terhubung ke jaringan yang sama, lalu masuk menggunakan email/username dan kata sandi dari Langkah 4.
Verifikasi: Halaman utama Pterodactyl Panel terbuka dan menampilkan ikon roda gigi (Admin) di pojok kanan atas bilah navigasi.

Untuk environment disitu disebutkab app_url, itu bagaimana

APP_URL adalah alamat web utama yang digunakan Pterodactyl Panel untuk memuat aset tampilan (CSS/JS), memvalidasi sesi login, dan menjadi alamat tujuan koneksi bagi Wings (mesin server game).

Ada dua aturan utama saat mengisi bagian tersebut di docker-compose.yml:

Isi sesuai alamat IP aktif sekarang: Selama masih menjalankan pengujian di jaringan lab, isi persis dengan "[http://10.253.0.120:8080](http://10.253.0.120:8080)".

Wajib diawali http:// dan tanpa garis miring (/) di akhir: Penulisan seperti "10.253.0.120:8080" (tanpa http://) atau "[http://10.253.0.120:8080/](http://10.253.0.120:8080/)" (ada / di ujung) akan membuat tautan internal panel gagal dimuat.

Cara Mengubah APP_URL Nanti Saat Pindah ke Kos
Karena alamat IP lokal akan berubah saat laptop tersambung ke Wi-Fi kos (atau saat nanti menggunakan domain publik pada Fase 3), kamu cukup memperbarui nilai APP_URL dengan dua langkah berikut:

Ubah alamat di berkas konfigurasi:
Cek alamat IP baru di kos menggunakan ip -br a (misalnya 192.168.1.50), buka nano ~/homelab/pterodactyl/docker-compose.yml, lalu ganti baris APP_URL menjadi "[http://192.168.1.50:8080](http://192.168.1.50:8080)" (atau "[https://panel.domainmu.com](https://panel.domainmu.com)" jika sudah memakai domain dan SSL). Simpan dengan Ctrl + O, Enter, lalu Ctrl + X.

Muat ulang container dan hapus cache konfigurasi:

Bash
cd ~/homelab/pterodactyl && docker compose up -d && docker compose exec panel php artisan config:clear
Verifikasi: Buka alamat APP_URL yang baru di browser dan pastikan halaman login Pterodactyl tampil utuh lengkap dengan warna tema dan ikonnya.

Galat services.cache.container_name false schema muncul karena terdapat karakter tidak terlihat (hidden character) atau kesalahan karakter pada baris container_name: ptero-redis di dalam blok cache:, sehingga Docker Compose tidak mengenalinya sebagai properti yang sah. Selain itu, pada perintah terakhir tertulis docker up -d yang kurang kata compose (seharusnya docker compose up -d).   
89d2079a-7132-4eee-bdd7-3c6aab40d659.jpg

Ikuti langkah-langkah berikut untuk menghapus karakter tersembunyi tersebut dan menjalankan Pterodactyl Panel:

Buka kembali berkas docker-compose.yml di nano:

Bash
nano ~/homelab/pterodactyl/docker-compose.yml
Verifikasi: Layar editor nano terbuka dan menampilkan isi konfigurasi Pterodactyl.

Hapus dan ketik ulang baris container_name pada blok cache::

Arahkan kursor ke baris container_name: ptero-redis di bawah cache:.

Tekan Ctrl + K satu kali untuk memotong (cut) dan menghapus seluruh baris tersebut beserta karakter tersembunyi di dalamnya.

Tekan Enter untuk membuat baris baru, lalu ketik ulang secara manual menggunakan 4 spasi biasa (jangan tombol Tab):

YAML
(Opsional agar terhubung ke Nginx Proxy Manager nanti): Tepat di bawah baris REDIS_HOST: cache pada blok panel:, tambahkan 3 baris berikut menggunakan 4 spasi untuk networks: dan 6 spasi untuk daftarnya:

YAML
Verifikasi: Susunan spasi dan warna teks pada container_name: ptero-redis terlihat rapi dan sejajar dengan image: serta restart:.

Simpan perubahan dan keluar dari nano:
Tekan Ctrl + O, tekan Enter, lalu tekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah evankece325@evknz:~/homelab/pterodactyl$ tanpa pesan peringatan.

Validasi konfigurasi dan jalankan container Pterodactyl:
Pastikan menyertakan kata compose sebelum up -d:

Bash
docker compose config -q && docker compose up -d
Verifikasi: Perintah validasi selesai tanpa pesan galat merah, dan Docker mulai mengunduh (Pulling) serta menyalakan ptero-db, ptero-redis, dan ptero-panel.

Tunggu inisialisasi database selesai dan buat akun Administrator:

Bash
sleep 25
docker compose exec panel php artisan p:user:make
Isi pertanyaan yang muncul (yes untuk administrator, email, username, nama, dan password minimal 8 karakter), lalu buka [http://10.253.0.120:8080](http://10.253.0.120:8080) di browser.
Verifikasi: Halaman login Pterodactyl Panel terbuka di browser dan kamu berhasil masuk menggunakan akun admin yang baru dibuat.

Galat SQLSTATE[42S02]: Base table or view not found: 1146 Table 'panel.users' doesn't exist terjadi karena database MariaDB (ptero-db) membutuhkan waktu lebih dari 25 detik saat inisialisasi awal pertama kali, sehingga proses pembuatan tabel otomatis terlewat ketika container ptero-panel mulai menyala. Koneksi ke database panel sendiri sudah berhasil tersambung dan terautentikasi.   
9003f5a2-293d-4119-bdf8-49f42ce0b733

Ikuti tiga langkah berikut untuk membuat tabel database secara manual dan menyelesaikan pembuatan akun administrator:

Jalankan migrasi dan pengisian data awal (seeding) database Pterodactyl:
Karena ptero-db kini sudah siap sepenuhnya, jalankan perintah migrasi di dalam folder ~/homelab/pterodactyl:

Bash
cd ~/homelab/pterodactyl
docker compose exec panel php artisan migrate --seed --force
Verifikasi: Terminal menampilkan daftar pembuatan tabel berstatus DONE (termasuk tabel users) serta proses seeding bawaan hingga kembali ke baris perintah evankece325@evknz:~/homelab/pterodactyl$ tanpa pesan galat merah.

Ulangi perintah pembuatan akun Administrator:
Setelah tabel users terbentuk, jalankan kembali pembuatan akun admin:

Bash
docker compose exec panel php artisan p:user:make
Masukkan kembali jawaban seperti percobaan sebelumnya (yes untuk administrator, email, username evankece325, nama depan/belakang, serta kata sandi minimal 8 karakter yang memuat huruf kapital dan angka).
Verifikasi: Terminal menampilkan ringkasan informasi akun baru (User ID: 1, Email, Username) tanpa galat SQLSTATE[42S02].   
9003f5a2-293d-4119-bdf8-49f42ce0b733

Uji akses login Pterodactyl Panel melalui browser:
Buka [http://10.253.0.120:8080](http://10.253.0.120:8080) di browser perangkat yang terhubung ke jaringan yang sama dan masuk menggunakan akun baru tersebut. (Catatan: Jika browser menampilkan pesan No application encryption key has been specified, jalankan docker compose restart panel di terminal lalu muat ulang halaman browser).
Verifikasi: Dashboard utama Pterodactyl Panel terbuka normal dan menampilkan ikon roda gigi (Admin) di bagian kanan atas.

Galat ERROR 2026 (HY000): TLS/SSL error: SSL is required, but the server does not support it terjadi karena klien database di dalam container ptero-panel mewajibkan koneksi terenkripsi SSL secara bawaan, sedangkan container database ptero-db (mariadb:10.11) berjalan di jaringan lokal Docker tanpa sertifikat SSL.   
1009633a-ff98-402f-8476-c5eaca47e095.jpg

Ikuti empat langkah berikut untuk menonaktifkan syarat SSL pada klien database di dalam container panel dan menyelesaikan pembuatan akun admin:

Buat berkas konfigurasi klien database (my.cnf):
Masuk ke folder Pterodactyl dan buat berkas my.cnf menggunakan nano:

Bash
cd ~/homelab/pterodactyl
nano my.cnf
Ketik dua baris berikut di dalam nano, lalu simpan dengan Ctrl + O, Enter, dan keluar dengan Ctrl + X:

Ini, TOML
[client]
skip-ssl
Verifikasi: Jalankan cat ~/homelab/pterodactyl/my.cnf dan pastikan kedua baris tersebut tampil persis seperti di atas.

Pasang berkas my.cnf ke dalam container ptero-panel:
Buka kembali docker-compose.yml untuk menautkan konfigurasi baru tersebut agar tetap berlaku meskipun container dimulai ulang:

Bash
nano ~/homelab/pterodactyl/docker-compose.yml
Arahkan kursor ke bagian volumes: di bawah blok panel:, lalu tambahkan satu baris - ./my.cnf:/etc/my.cnf.d/disable-ssl.cnf dengan 6 spasi di depan (sejajar dengan baris volume di atasnya):

YAML
Simpan dengan Ctrl + O, Enter, Ctrl + X, lalu muat ulang container:

Bash
docker compose up -d
Verifikasi: Terminal menampilkan status Container ptero-panel Started tanpa pesan galat YAML.

Jalankan ulang migrasi dan pengisian data awal database:

Bash
docker compose exec panel php artisan migrate --seed --force
Verifikasi: Proses database/schema/mysql-schema.sql dan seluruh tabel migrasi selesai dengan status hijau DONE tanpa galat ERROR 2026.

Buat akun Administrator dan uji akses di browser:

Bash
docker compose exec panel php artisan p:user:make
Masukkan kembali jawaban interaktif (yes untuk administrator, email, username evankece325, nama depan/belakang, dan kata sandi minimal 8 karakter dengan huruf kapital serta angka), lalu buka [http://10.253.0.120:8080](http://10.253.0.120:8080) di browser.
Verifikasi: Akun admin berhasil tersimpan di terminal dan dashboard Pterodactyl Panel terbuka normal saat kamu masuk melalui browser.

Galat Found option without preceding group in config file: /etc/my.cnf.d/disable-ssl.cnf at line: 1 terjadi karena baris pertama berkas my.cnf langsung berisi opsi tanpa diawali judul grup [client], sehingga MariaDB mengabaikan aturan skip-ssl dan tetap menolak koneksi tanpa SSL.   
2da2a4bd-9182-4cd7-98ff-22f6530af05b.jpg

Ikuti langkah-langkah berikut untuk memperbaiki struktur berkas my.cnf dan menyelesaikan pembuatan akun admin Pterodactyl:

Tulis ulang berkas my.cnf dengan judul grup [client] di baris pertama:
Jalankan perintah berikut di terminal (pastikan berada di dalam folder ~/homelab/pterodactyl):

Bash
cd ~/homelab/pterodactyl
printf '[client]\nskip-ssl\n' > my.cnf
Verifikasi: Periksa langsung isi berkas di dalam container dengan perintah docker compose exec panel cat /etc/my.cnf.d/disable-ssl.cnf dan pastikan tampil persis dua baris ([client] di baris ke-1 dan skip-ssl di baris ke-2).

Jalankan ulang migrasi dan pengisian data awal database:

Bash
docker compose exec panel php artisan migrate --seed --force
Verifikasi: Proses database/schema/mysql-schema.sql dan seluruh tabel berikutnya selesai dengan status hijau DONE tanpa pesan ERROR 2026.

Buat akun Administrator Pterodactyl Panel:

Bash
docker compose exec panel php artisan p:user:make
Isi pertanyaan interaktif yang muncul:

Is this user an administrator? Ketik yes

Email Address: ketik evkunzhelp@gmail.com

Username: ketik evankece325

First Name & Last Name: isi nama depan dan belakangmu

Password: masukkan kata sandi minimal 8 karakter dengan kombinasi huruf kapital dan angka

Verifikasi: Terminal menampilkan tabel berisi ID, email, dan username akun baru tanpa galat database.

Uji akses login Pterodactyl Panel di browser:
Buka [http://10.253.0.120:8080](http://10.253.0.120:8080) di browser perangkat yang terhubung ke jaringan lab yang sama dan masuk menggunakan akun baru tersebut. (Jika halaman menampilkan pesan encryption key belum diatur, jalankan docker compose restart panel lalu muat ulang browser).
Verifikasi: Halaman utama Pterodactyl Panel terbuka dan menampilkan ikon roda gigi (Admin) di pojok kanan atas.

Pterodactyl Panel sudah jalan dan akun admin berhasil login. Lanjut ke pemasangan Nextcloud.

Pemasangan Nextcloud menjalankan tiga container (MariaDB, Redis, dan Nextcloud) pada port 8081 dan langsung terhubung ke jaringan proxy_net agar siap ditautkan ke Nginx Proxy Manager.

Buka berkas konfigurasi Nextcloud menggunakan nano:

Bash
nano ~/homelab/nextcloud/docker-compose.yml
Verifikasi: Editor nano terbuka menampilkan lembar kosong /home/evankece325/homelab/nextcloud/docker-compose.yml.

Tulis konfigurasi Docker Compose Nextcloud:
Ganti <SANDI_DB_NC> dan <SANDI_ROOT_NC> dengan kata sandi kombinasi huruf dan angka (hindari simbol : atau #). Gunakan 2 spasi per tingkat (jangan tombol Tab) dan pastikan kata networks: di baris paling bawah menempel di tepi kiri (0 spasi, sejajar dengan services:):

YAML
Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dari nano dengan menekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah terminal tanpa pesan peringatan berkas belum tersimpan.

Validasi susunan YAML dan jalankan container Nextcloud:

Bash
cd ~/homelab/nextcloud
docker compose config -q && docker compose up -d
Verifikasi: Perintah validasi selesai tanpa pesan galat merah, dan Docker mengunduh image serta menyalakan nc-db, nc-redis, dan nc-app.

Buat akun Administrator Nextcloud melalui browser:
Buka [http://10.253.0.120:8081](http://10.253.0.120:8081) di browser perangkat yang terhubung ke jaringan yang sama. Masukkan Username dan Password admin baru yang diinginkan (kolom konfigurasi database sudah terisi otomatis oleh environment variable), lalu klik Install dan tunggu sekitar 30 detik hingga pemasangan aplikasi bawaan selesai.
Verifikasi: Halaman utama Nextcloud Files terbuka menampilkan folder dan berkas contoh bawaan.

Pastikan seluruh layanan Fase 2 berjalan bersamaan:
Jalankan perintah berikut di terminal untuk memeriksa status ketujuh container dari NPM, Pterodactyl Panel, dan Nextcloud:

Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis) seluruhnya tampil dengan status Up.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 5 dari 151
FILE-INI          : part_005_dari_151.md
KATA-GLOBAL       : #16,027 s.d. #20,033 dari 650,101 kata
SHA256-ISI        : 426f5af05b16
ID-KELUAR         : [BATAS-005]  --> cocokkan dengan ID-MASUK di awal part_006_dari_151.md
BERLANJUT-KE      : part_006_dari_151.md (dimulai di kata global #20,034)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... Ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis) seluruhnya tampil dengan status Up."
AWAL-BAGIAN-BARU  : "Galat invalid containerPort: 80" muncul karena ada tanda kutip ganda yang tidak berpasangan pada baris ..."
=============================================================== -->
