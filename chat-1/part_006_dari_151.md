<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 6 dari 151
FILE-INI          : part_006_dari_151.md
KATA-GLOBAL       : #20,034 s.d. #24,070 dari 650,101 kata (4,037 kata)
SHA256-ISI        : 0b8923cd9a26
ID-MASUK          : [BATAS-005]  <-- cocokkan dengan ID-KELUAR di akhir part_005_dari_151.md
TERSAMBUNG-DARI   : part_005_dari_151.md (berakhir di kata global #20,033)
AKHIR-BAGIAN-LALU : "... Ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis) seluruhnya tampil dengan status Up."
AWAL-BAGIAN-INI   : "Galat invalid containerPort: 80" muncul karena ada tanda kutip ganda yang tidak berpasangan pada baris ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Galat invalid containerPort: 80" muncul karena ada tanda kutip ganda yang tidak berpasangan pada baris ports:, dan terlihat juga dua kesalahan salin-tempel lain pada berkas /home/evankece325/homelab/nextcloud/docker-compose.yml:

Baris ports: pada nextcloud: tertulis - :8081:80" (seharusnya - "8081:80").

Baris container_name: pada nextcloud-redis: tertulis nc-app (seharusnya nc-redis, agar tidak bentrok dengan nama container nextcloud).

Baris image: pada nextcloud: tertulis redis:7-alpine (seharusnya nextcloud:stable).   
b0c89604-0348-48c7-aa87-1e151dc31d0c.jpg

Ikuti empat langkah berikut untuk memperbaiki ketiga baris tersebut sekaligus dan menjalankan Nextcloud:

Buka kembali berkas docker-compose.yml di nano:

Bash
nano ~/homelab/nextcloud/docker-compose.yml
Verifikasi: Editor nano terbuka dan menampilkan isi /home/evankece325/homelab/nextcloud/docker-compose.yml.

Perbaiki bagian nextcloud-redis: dan nextcloud::
Biarkan blok nextcloud-db: di bagian atas tetap seperti semula, lalu perbaiki tiga baris pada blok nextcloud-redis: dan nextcloud: agar persis seperti berikut:

YAML
Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah evankece325@evknz:~/homelab/nextcloud$ tanpa pesan peringatan berkas belum tersimpan.

Validasi susunan YAML dan jalankan container Nextcloud:

Bash
docker compose config -q && docker compose up -d
Verifikasi: Perintah validasi selesai tanpa pesan galat merah, dan Docker mulai mengunduh image nextcloud:stable serta menyalakan nc-db, nc-redis, dan nc-app.

Buat akun Admin Nextcloud dan cek ketujuh container Fase 2:
Buka [http://10.253.0.120:8081](http://10.253.0.120:8081) di browser perangkat yang terhubung ke jaringan lab yang sama untuk membuat akun admin Nextcloud, lalu jalankan perintah pengecekan seluruh layanan di terminal:

Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Halaman utama Nextcloud Files terbuka di browser dan ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis) seluruhnya berstatus Up.

Baris ports: - "8081:80" sudah benar, tetapi galat services.nextcloud-redis: container name "nc-app" is already in use muncul karena dua layanan memakai nama container yang sama (nc-app), dan baris image: di bawah blok nextcloud: juga masih tertulis redis:7-alpine.   
7aee4269-a196-4b2d-bd03-6f2950bfbb74.jpg

Ikuti empat langkah berikut untuk memperbaiki kedua baris tersebut dan menjalankan Nextcloud:

Buka kembali berkas docker-compose.yml di nano:

Bash
nano ~/homelab/nextcloud/docker-compose.yml
Verifikasi: Layar editor nano terbuka dan menampilkan isi /home/evankece325/homelab/nextcloud/docker-compose.yml.

Ubah nama container Redis dan image Nextcloud:

Pada blok nextcloud-redis:, ubah container_name: nc-app menjadi container_name: nc-redis.

Pada blok nextcloud: tepat di bawahnya, ubah image: redis:7-alpine menjadi image: nextcloud:stable.


7aee4269-a196-4b2d-bd03-6f2950bfbb74.jpg
Pastikan susunan kedua blok tersebut di layar menjadi seperti ini (biarkan blok nextcloud-db: di atas dan networks: di bawah tetap seperti semula):

YAML
Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X.
Verifikasi: Kedua baris sudah berubah sesuai contoh di atas dan layar kembali ke baris perintah evankece325@evknz:~/homelab/nextcloud$.

Validasi konfigurasi YAML dan jalankan container Nextcloud:

Bash
docker compose config -q && docker compose up -d
Verifikasi: Perintah validasi selesai tanpa pesan galat merah, dan Docker mulai mengunduh image nextcloud:stable serta menyalakan nc-db, nc-redis, dan nc-app.

Buat akun Administrator Nextcloud di browser dan periksa ketujuh container:
Buka [http://10.253.0.120:8081](http://10.253.0.120:8081) di browser perangkat yang terhubung ke jaringan yang sama untuk membuat akun admin Nextcloud, lalu jalankan pengecekan seluruh layanan di terminal:

Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Halaman utama Nextcloud Files terbuka di browser dan ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis) seluruhnya berstatus Up.

Galat invalid restart policy: unknown policy 'unless_stopped' muncul karena baris restart: pada blok nextcloud-redis: memakai garis bawah (_) alih-alih tanda hubung (-), padahal Docker mewajibkan penulisan unless-stopped. Selain itu, baris image: pada blok nextcloud: di bawahnya juga masih tertulis redis:7-alpine sehingga harus diubah menjadi nextcloud:stable agar aplikasi Nextcloud dapat berjalan.   
e726f4e3-564f-4bbe-902e-aefce6ef6aab.jpg

Buka kembali berkas docker-compose.yml di nano:

Bash
nano ~/homelab/nextcloud/docker-compose.yml
Verifikasi: Layar editor nano terbuka dan menampilkan isi berkas /home/evankece325/homelab/nextcloud/docker-compose.yml.

Perbaiki tanda hubung pada restart: dan nama image pada nextcloud::

Pada blok nextcloud-redis:, ubah restart: unless_stopped menjadi restart: unless-stopped (ganti _ dengan -).

Pada blok nextcloud: tepat di bawahnya, ubah image: redis:7-alpine menjadi image: nextcloud:stable.


e726f4e3-564f-4bbe-902e-aefce6ef6aab.jpg
Pastikan susunan kedua blok tersebut menjadi seperti berikut (biarkan blok nextcloud-db: di atas dan networks: di bawah tetap seperti semula):

YAML
Simpan perubahan dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X.
Verifikasi: Kedua baris sudah sesuai contoh di atas dan layar kembali ke baris perintah evankece325@evknz:~/homelab/nextcloud$.

Jalankan ulang container Nextcloud:

Bash
docker compose up -d
Verifikasi: Docker mengunduh image nextcloud:stable dan menampilkan status Container nc-db Started, Container nc-redis Started, serta Container nc-app Started tanpa galat merah.

Buat akun Administrator Nextcloud di browser dan cek seluruh container:
Buka [http://10.253.0.120:8081](http://10.253.0.120:8081) di browser perangkat yang terhubung ke jaringan lab yang sama untuk membuat akun admin Nextcloud, lalu periksa status ketujuh container di terminal:

Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Halaman utama Nextcloud Files terbuka di browser dan ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis) seluruhnya berstatus Up.

Saya sekarang sedang memakai wifi kost, tolong bantu setingkan agar dapat terkoneksi dengan wifi, lalu kita lanjutkan langkah ini

Hubungkan server ke Wi-Fi kost terlebih dahulu agar laptop mendapat alamat IP lokal baru dan akses internet untuk menyelesaikan pemasangan Nextcloud yang tertunda.

1. Cek Nama Wi-Fi Kost yang Tertangkap Server
Jalankan perintah berikut di terminal laptop server untuk memastikan radio Wi-Fi tidak terkunci dan memindai jaringan di sekitar kost:

Bash
sudo rfkill unblock wifi
sudo ip link set wlp3s0 up
sudo iw dev wlp3s0 scan | grep "SSID:"
Verifikasi: Terminal menampilkan daftar nama Wi-Fi (SSID: ...) yang terdeteksi di sekitar kamar kost. Catat persis huruf besar/kecil dan spasi nama Wi-Fi kostmu.

2. Daftarkan Nama & Kata Sandi Wi-Fi Kost ke Netplan
Buka berkas konfigurasi Wi-Fi dengan nano:

Bash
sudo nano /etc/netplan/99-wifi.yaml
Ganti profil Wi-Fi kampus dengan Wi-Fi kost:
Ubah "MHS_PNM" dan "sustainability" menjadi nama serta kata sandi Wi-Fi kostmu. Gunakan tombol Spasi (2 spasi per tingkat, jangan tombol Tab):

YAML
Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X.

Terapkan konfigurasi dan catat alamat IP baru:

Bash
sudo netplan apply
sleep 5
ip -br a
ping -c 3 1.1.1.1
Verifikasi: Baris wlp3s0 berstatus UP dengan alamat IP baru (biasanya 192.168.1.x atau 192.168.0.x), dan ping 1.1.1.1 membalas dengan 0% packet loss.

(Tips: Begitu wlp3s0 mendapat IP baru, kamu bisa langsung masuk lewat ssh evankece325@<IP-KOST> dari terminal laptop utamamu agar langkah berikutnya cukup disalin-tempel tanpa mengetik manual di keyboard server).

3. Lanjutkan Pemasangan Nextcloud & Perbarui IP Pterodactyl
Setelah internet Wi-Fi kost aktif, selesaikan bagian akhir Fase 2:

Selesaikan container Nextcloud yang terakhir kali tertunda:
Buka nano ~/homelab/nextcloud/docker-compose.yml dan pastikan dua baris yang sempat salah ketik sudah diperbaiki (restart: unless-stopped memakai tanda hubung - pada blok nextcloud-redis, dan image: nextcloud:stable pada blok nextcloud), lalu jalankan:

Bash
cd ~/homelab/nextcloud && docker compose up -d
Verifikasi: Docker selesai mengunduh image nextcloud:stable dan menyalakan nc-db, nc-redis, serta nc-app. Buka http://<IP-KOST>:8081 di browser untuk membuat akun admin Nextcloud.

Sesuaikan APP_URL Pterodactyl Panel ke IP Wi-Fi kost:
Buka nano ~/homelab/pterodactyl/docker-compose.yml, ubah baris APP_URL dari 10.253.0.120 menjadi "http://<IP-KOST>:8080", simpan, lalu muat ulang:

Bash
cd ~/homelab/pterodactyl && docker compose up -d && docker compose exec panel php artisan config:clear
Verifikasi: Jalankan docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" dan pastikan ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, nc-redis) seluruhnya berstatus Up.

Berapa alamat IP lokal baru yang didapat wlp3s0 setelah tersambung ke Wi-Fi kost, atau apakah ada kendala saat menyambungkannya?

Koneksi Wi-Fi kost sudah berhasil tersambung dan mendapat alamat IP lokal 192.168.1.105 (wlp3s0 berstatus UP dan akses internet aktif), tetapi container Nextcloud gagal menyala karena berkas ~/homelab/nextcloud/docker-compose.yml masih menyimpan kesalahan ketik unless_stopped (memakai garis bawah _) dan image: redis:7-alpine pada blok nextcloud:.   
6c16fa44-0962-4ab9-bcba-3e00ac2bea76

(Tips: Kamu sekarang bisa masuk lewat ssh evankece325@192.168.1.105 dari terminal laptop utamamu agar bisa menyalin-tempel perintah di bawah ini tanpa mengetik manual di keyboard server).

Perbaiki Dua Kesalahan Baris di Konfigurasi Nextcloud Secara Otomatis
Jalankan perintah berikut untuk mengganti unless_stopped menjadi unless-stopped serta mengubah image nextcloud: menjadi nextcloud:stable, lalu periksa hasilnya:

Bash
sed -i 's/unless_stopped/unless-stopped/g' ~/homelab/nextcloud/docker-compose.yml
sed -i '/^  nextcloud:/,/container_name: nc-app/ s|redis:7-alpine|nextcloud:stable|' ~/homelab/nextcloud/docker-compose.yml
grep -E "image:|restart:" ~/homelab/nextcloud/docker-compose.yml
Verifikasi: Terminal menampilkan tiga pasangan baris yang rapi: mariadb:10.11, redis:7-alpine, dan nextcloud:stable, dengan ketiga baris restart: tertulis unless-stopped.

Jalankan Container Nextcloud

Bash
cd ~/homelab/nextcloud && docker compose up -d
Verifikasi: Docker selesai mengunduh image nextcloud:stable dan menampilkan status Container nc-db Started, Container nc-redis Started, serta Container nc-app Started tanpa galat merah.

Buat Akun Administrator Nextcloud di Browser
Buka [http://192.168.1.105:8081](http://192.168.1.105:8081) di browser laptop utamamu, isi Username dan Password admin Nextcloud yang diinginkan (kolom database tidak perlu diubah), lalu klik Install dan tunggu sekitar 30 detik.
Verifikasi: Halaman utama Nextcloud Files terbuka normal di browser.

Perbarui Alamat IP Pterodactyl Panel ke IP Wi-Fi Kost (192.168.1.105)
Sesuaikan APP_URL Pterodactyl dari IP kampus lama ke IP Wi-Fi kost baru dan bersihkan cache konfigurasinya:

Bash
sed -i 's/10.253.0.120/192.168.1.105/g' ~/homelab/pterodactyl/docker-compose.yml
cd ~/homelab/pterodactyl && docker compose up -d && docker compose exec panel php artisan config:clear
Verifikasi: Buka [http://192.168.1.105:8080](http://192.168.1.105:8080) di browser dan pastikan halaman login Pterodactyl Panel tampil lengkap.

Pastikan Ketujuh Container Fase 2 Berjalan Bersamaan

Bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Ketujuh container (npm, ptero-panel, ptero-db, ptero-redis, nc-app, nc-db, dan nc-redis) seluruhnya tampil berstatus Up.

Enam container (ptero-panel, ptero-db, ptero-redis, nc-app, nc-redis, dan npm) sudah berstatus Up dan APP_URL Pterodactyl telah berhasil diperbarui ke 192.168.1.105, tetapi container database Nextcloud (nc-db) mengalami crash loop dengan status Restarting (1).   
f49377d2-7b11-42fd-aa9a-3b54ecb36a3b

Status Restarting (1) pada mariadb:10.11 biasanya dipicu oleh dua hal: berkas inisialisasi database di folder ./db yang terpotong saat perintah docker compose up sempat gagal sebelumnya, atau adanya salah ketik pada baris command: / environment: di ~/homelab/nextcloud/docker-compose.yml.

Periksa log galat nc-db untuk memastikan penyebab pastinya:
Jalankan perintah berikut di terminal untuk melihat pesan galat terakhir dari MariaDB:

Bash
docker logs nc-db --tail 30
Verifikasi: Terminal menampilkan baris [ERROR] dari MariaDB (misalnya unknown variable akibat salah ketik opsi command: atau InnoDB: Database creation was aborted akibat inisialisasi folder ./db yang rusak).

Pastikan tidak ada salah ketik pada blok nextcloud-db:
Tampilkan 16 baris pertama konfigurasi Nextcloud untuk mengecek penulisan command: dan variabel environment:

Bash
head -n 16 ~/homelab/nextcloud/docker-compose.yml
Pastikan baris-barisnya persis seperti susunan berikut (jika ada yang keliru, perbaiki dengan nano ~/homelab/nextcloud/docker-compose.yml):

YAML
Verifikasi: Semua tanda hubung ganda (--) pada command: serta keempat variabel MYSQL_* sudah sesuai tanpa salah ketik.

Reset folder database yang belum terpakai dan mulai ulang Nextcloud:
Karena akun admin Nextcloud belum sempat dibuat, hapus sisa folder inisialisasi awal agar MariaDB membuat database bersih dari awal:

Bash
cd ~/homelab/nextcloud
docker compose down
sudo rm -rf ./db ./html ./data
docker compose up -d
Verifikasi: Tunggu 15 detik lalu jalankan docker ps --format "table {{.Names}}\t{{.Status}}"; pastikan nc-db, nc-redis, dan nc-app seluruhnya tampil dengan status Up (bukan Restarting).

Selesaikan pembuatan akun Administrator Nextcloud di browser:
Buka [http://192.168.1.105:8081](http://192.168.1.105:8081) di browser perangkat yang terhubung ke Wi-Fi kost, isi Username dan Password admin Nextcloud yang diinginkan, lalu klik Install.
Verifikasi: Halaman utama Nextcloud Files terbuka normal tanpa pesan galat koneksi database.

Galat Error while setting value 'READ=COMMITTED' to 'transaction-isolation' pada log nc-db terjadi karena baris command: di berkas konfigurasi Nextcloud tertulis READ=COMMITTED (memakai tanda sama dengan =), padahal MariaDB mewajibkan tanda hubung (READ-COMMITTED).   
74bcf71f-1114-4c80-98c5-02789b8f489c

Perbaiki Penulisan READ=COMMITTED Menjadi READ-COMMITTED
Jalankan perintah berikut untuk mengubah penulisan pada ~/homelab/nextcloud/docker-compose.yml dan memeriksa barisnya:

Bash
sed -i 's/READ=COMMITTED/READ-COMMITTED/g' ~/homelab/nextcloud/docker-compose.yml
grep "command:" ~/homelab/nextcloud/docker-compose.yml
Verifikasi: Terminal menampilkan baris command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW tanpa tanda = di tengah kata READ-COMMITTED.

Muat Ulang Container Nextcloud dan Periksa Ketujuh Layanan
Terapkan perubahan tersebut agar Docker membuat ulang nc-db, lalu tunggu 10 detik sebelum memeriksa status seluruh container:

Bash
cd ~/homelab/nextcloud && docker compose up -d
sleep 10
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Ketujuh container (nc-db, nc-redis, nc-app, ptero-panel, ptero-db, ptero-redis, dan npm) tampil dengan status Up dan tidak ada lagi yang berstatus Restarting.

Buat Akun Administrator Nextcloud di Browser
Buka [http://192.168.1.105:8081](http://192.168.1.105:8081) di browser perangkat yang terhubung ke Wi-Fi kost, isi Username dan Password admin Nextcloud yang diinginkan (kolom database tidak perlu diubah), lalu klik Install dan tunggu sekitar 30 detik.
Verifikasi: Halaman utama Nextcloud Files terbuka normal menampilkan daftar berkas bawaan tanpa galat koneksi database.

Perintah sebelumnya belum mengubah isi berkas konfigurasi karena ada tiga salah ketik pada baris perintah: nama berkas tertulis docker-compass.yml, kata READ=COMMITTED kurang satu huruf T (READ=COMMITED) sehingga tidak cocok dengan isi berkas, dan jalur folder pada grep tertulis ~/home/nextcloud alih-alih ~/homelab/nextcloud.   
bec1a561-e8d2-44a8-9839-5a24f3a8afb7

Ubah READ=COMMITTED Menjadi READ-COMMITTED di Dalam Folder Aktif
Karena posisi terminalmu saat ini sudah berada di ~/homelab/nextcloud, jalankan perintah singkat berikut tanpa mengetik ulang jalur folder panjang:

Bash
sed -i 's/READ=COMMITTED/READ-COMMITTED/g' docker-compose.yml
grep "command:" docker-compose.yml
Verifikasi: Terminal menampilkan baris command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW menggunakan tanda hubung (-).

Muat Ulang Container Nextcloud dan Periksa Ketujuh Layanan
Jalankan ulang Docker Compose agar nc-db dibuat ulang dengan konfigurasi baru, lalu tunggu 10 detik sebelum memeriksa status seluruh container:

Bash
docker compose up -d
sleep 10
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
Verifikasi: Ketujuh container (nc-db, nc-redis, nc-app, ptero-panel, ptero-db, ptero-redis, dan npm) seluruhnya berstatus Up dan tidak ada lagi status Restarting.

Buat Akun Administrator Nextcloud di Browser
Buka [http://192.168.1.105:8081](http://192.168.1.105:8081) di browser perangkat yang terhubung ke Wi-Fi kost, isi Username dan Password admin Nextcloud yang diinginkan (kolom database tidak perlu diubah), lalu klik Install dan tunggu sekitar 30 detik.
Verifikasi: Halaman utama Nextcloud Files terbuka normal menampilkan daftar berkas bawaan tanpa galat koneksi database.

Ketujuh container inti pada Fase 2 (nc-db, nc-app, nc-redis, ptero-panel, ptero-db, ptero-redis, dan npm) kini seluruhnya berstatus Up dan stabil di jaringan Wi-Fi kos (192.168.1.105).   
b7d16e19-c45b-471c-a88b-a98cb901203d.jpg

Sebelum memasang mesin server game (Pterodactyl Wings) di Fase 3, selesaikan aktivasi antarmuka web Fase 2 dan siapkan port khusus Wings agar tidak bentrok dengan port Panel (8080):

Selesaikan Pembuatan Akun Admin Nextcloud (Jika Belum)
Buka [http://192.168.1.105:8081](http://192.168.1.105:8081) di browser perangkat yang terhubung ke Wi-Fi kos, masukkan Username dan Password admin yang diinginkan (biarkan bagian database terisi otomatis), lalu klik Install.
Verifikasi: Halaman utama Nextcloud Files terbuka normal menampilkan folder bawaan tanpa peringatan galat database.

Aktifkan Dashboard Nginx Proxy Manager (NPM)
Buka [http://192.168.1.105:81](http://192.168.1.105:81) di browser, lalu masuk menggunakan kredensial bawaan NPM (admin@example.com dengan kata sandi changeme). Segera ubah nama, email, dan kata sandi administrator saat diminta oleh sistem.
Verifikasi: Halaman utama Nginx Proxy Manager tampil normal dengan akun administrator barumu.

Siapkan Port & Direktori Pterodactyl Wings (Persiapan Fase 3)
Karena port 8080 di laptop server sudah digunakan oleh container ptero-panel, daemon Wings harus memakai port 8443 (komunikasi Panel–Wings) dan 2022 (SFTP file server game) agar tidak bentrok. Jalankan perintah berikut di terminal server:   
b7d16e19-c45b-471c-a88b-a98cb901203d.jpg

Bash
sudo ufw allow 8443/tcp
sudo ufw allow 2022/tcp
sudo mkdir -p /etc/pterodactyl
sudo ufw status
Verifikasi: Output sudo ufw status menampilkan port 8443/tcp dan 2022/tcp berstatus ALLOW, serta folder /etc/pterodactyl berhasil dibuat tanpa pesan galat.

Saya tidak dapat mengakses alamat ip tersebut

Kegagalan mengakses [http://192.168.1.105](http://192.168.1.105) dari perangkat lain di jaringan kost umumnya disebabkan oleh fitur AP/Client Isolation pada router Wi-Fi kost yang memblokir komunikasi antar-perangkat, koneksi Wi-Fi server yang terputus/berubah IP, atau browser yang memaksa memakai https://.

Lakukan empat langkah pengecekan berikut secara berurutan untuk menemukan penyebab dan solusinya:

Pastikan IP 192.168.1.105 Masih Aktif dan Layanan Merespons di Server
Jalankan perintah berikut langsung di terminal laptop server untuk memastikan Wi-Fi tidak terputus dan port layanan terbuka:

Bash
ip -br a | grep wlp3s0
curl -I http://192.168.1.105:8081
sudo ufw status
Verifikasi: Baris wlp3s0 berstatus UP dengan IP 192.168.1.105, perintah curl menampilkan HTTP/1.1 200 OK atau 302 Found, serta port 81, 8080, dan 8081 berstatus ALLOW.

Uji Koneksi Antar-Perangkat dari Laptop/HP Klien
Di perangkat yang kamu gunakan untuk membuka browser (pastikan terhubung ke nama Wi-Fi kost yang sama), buka Command Prompt atau Terminal lalu jalankan:

Bash
ping -n 4 192.168.1.105
(Gunakan ping -c 4 192.168.1.105 jika memakai macOS atau Linux).
Verifikasi: Jika muncul Reply from 192.168.1.105, jalur jaringan lokal lancar; jika muncul Request timed out atau Destination host unreachable, artinya router Wi-Fi kost mengaktifkan AP Isolation atau perangkatmu tersambung ke repeater/band Wi-Fi yang berbeda subnet.

Periksa Penulisan URL dan Port di Browser
Ketik alamat secara lengkap menggunakan awalan http:// (bukan https://) beserta nomor port masing-masing layanan:

Nextcloud: [http://192.168.1.105:8081](http://192.168.1.105:8081)

Pterodactyl Panel: [http://192.168.1.105:8080](http://192.168.1.105:8080)

Nginx Proxy Manager: [http://192.168.1.105:81](http://192.168.1.105:81)

Verifikasi: Browser langsung menampilkan halaman login layanan tanpa pesan galat SSL (ERR_SSL_PROTOCOL_ERROR).

Gunakan Tailscale Jika Wi-Fi Kost Memblokir Akses IP Lokal (AP Isolation)
Jika hasil ping pada Langkah 2 selalu timeout karena pembatasan router kost yang tidak bisa kamu ubah, pasang Tailscale di server Ubuntu dan di laptop/HP klien agar keduanya terhubung langsung lewat jaringan privat terenkripsi:

Bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
Buka tautan autentikasi yang muncul di layar terminal untuk login, lalu lihat alamat IP Tailscale server dengan perintah tailscale ip -4.
Verifikasi: Setelah aplikasi Tailscale aktif di laptop/HP klien, alamat http://<IP-TAILSCALE>:8081 dapat dibuka di browser meskipun Wi-Fi kost memblokir IP lokal 192.168.1.105.

Hasil tangkapan layar tersebut memastikan bahwa server Ubuntu berjalan normal: perintah curl ke [http://192.168.1.105:8081](http://192.168.1.105:8081) sudah mengembalikan respons HTTP lengkap dari Apache/PHP Nextcloud, dan firewall UFW telah membuka seluruh port layanan (81, 8080, 8081, 2022, 25565) dari mana saja. Kegagalan akses dari perangkat lain disebabkan oleh fitur AP/Client Isolation pada router Wi-Fi kost (yang memblokir komunikasi langsung antar-perangkat dalam satu Wi-Fi) atau pengaturan jaringan di sisi browser klien.   
eaf0c9d2-a4d8-44d7-b6cf-fa3ceabd700d.jpg

Ikuti empat langkah berikut untuk memastikan pengaturan klien dan menembus pembatasan jaringan Wi-Fi kost menggunakan Tailscale:

Periksa Pengaturan Jaringan dan Browser di Perangkat Klien (Laptop/HP)
Pastikan perangkat yang kamu pakai terhubung ke nama Wi-Fi kost yang sama (bukan paket data seluler atau repeater lain), matikan sementara aplikasi VPN/WARP atau fitur Secure DNS di browser, lalu ketik alamat lengkap dengan awalan http:// (bukan https://): [http://192.168.1.105:8081](http://192.168.1.105:8081).
Verifikasi: Jika halaman login Nextcloud terbuka, kendala berasal dari VPN/DNS klien; jika browser tetap berputar lama lalu timeout, berarti router Wi-Fi kost mengaktifkan AP Isolation dan kamu perlu melanjutkan ke Langkah 2.

Pasang Tailscale di Server Ubuntu untuk Jalur Akses Privat
Karena router kost umumnya tidak bisa diubah pengaturannya, pasang Tailscale agar server memiliki alamat IP privat terenkripsi yang bisa diakses dari mana saja tanpa perlu pengaturan router:

Bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
Salin tautan [https://login.tailscale.com/](https://login.tailscale.com/)... yang muncul di layar terminal, buka tautan tersebut di browser HP atau laptop utamamu, lalu masuk menggunakan akun Google atau GitHub.
Verifikasi: Terminal menampilkan pesan Success. setelah proses login di browser selesai.

Ambil IP Tailscale Server dan Hubungkan Perangkat Klien
Jalankan perintah berikut di terminal server untuk menampilkan alamat IP Tailscale permanen servermu:

Bash
tailscale ip -4
Selanjutnya, pasang aplikasi Tailscale di laptop utama (Windows/Linux/macOS) atau HP (Android/iOS), masuk menggunakan akun yang sama, lalu aktifkan sakelar koneksinya.
Verifikasi: Perangkat evknz tampil berstatus Connected di aplikasi Tailscale klien, dan alamat http://<IP-TAILSCALE>:8081 (Nextcloud), http://<IP-TAILSCALE>:8080 (Pterodactyl), serta http://<IP-TAILSCALE>:81 (NPM) terbuka di browser.

Selesaikan Pembuatan Akun Admin Nextcloud dan NPM
Buka http://<IP-TAILSCALE>:8081 untuk membuat akun administrator Nextcloud (biarkan pengaturan database seperti bawaan lalu klik Install), kemudian buka http://<IP-TAILSCALE>:81 untuk login NPM (admin@example.com dengan kata sandi changeme) dan segera perbarui kredensial adminnya.
Verifikasi: Halaman utama Nextcloud Files dan dashboard Nginx Proxy Manager tampil normal di browser tanpa galat koneksi.

Sekarang baru bisa, tadi pakai internet data bukan wifi

Bagus—berarti jaringan Wi-Fi kost tidak memblokir komunikasi antar-perangkat dan jalur lokal ke 192.168.1.105 sudah aman tanpa perlu memasang Tailscale untuk akses lokal.

Pastikan akun admin Nextcloud ([http://192.168.1.105:8081](http://192.168.1.105:8081)) dan Nginx Proxy Manager ([http://192.168.1.105:81](http://192.168.1.105:81), login bawaan admin@example.com / changeme) sudah dibuat, lalu langsung masuk ke Fase 3 untuk memasang Pterodactyl Wings (mesin eksekutor server game) dan menautkannya ke Panel.

1. Unduh Binary Pterodactyl Wings & Buat Layanan Systemd
(Tips: Kamu bisa masuk lewat ssh evankece325@192.168.1.105 dari terminal laptop utamamu agar seluruh perintah di bawah cukup disalin-tempel).

Unduh berkas program Wings dan beri izin eksekusi:

Bash
sudo mkdir -p /etc/pterodactyl
sudo curl -L -o /usr/local/bin/wings "https://github.com/pterodactyl/wings/releases/latest/download/wings_linux_$([[ "$(uname -m)" == "x86_64" ]] && echo "amd64" || echo "arm64")"
sudo chmod u+x /usr/local/bin/wings
Verifikasi: Jalankan wings --version dan pastikan nomor versi Wings tampil tanpa pesan Permission denied atau not found.

Buat berkas layanan wings.service agar berjalan otomatis di latar belakang:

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
Verifikasi: Jalankan cat /etc/systemd/system/wings.service dan pastikan seluruh blok [Unit], [Service], dan [Install] tersimpan utuh.

2. Daftarkan Location & Node di Pterodactyl Panel
Buat Location:
Buka [http://192.168.1.105:8080/admin](http://192.168.1.105:8080/admin) di browser, pilih menu Locations di bilah kiri, klik Create New, isi Short Code (misalnya madiun-kost) dan Description, lalu klik Create.

Buat Node Baru (Perhatikan Port Daemon 8443):
Pilih menu Nodes di bilah kiri lalu klik Create New, dan isi kolom berikut:

Name: Node-Utama

Location: pilih madiun-kost

FQDN: ketik 192.168.1.105 (nanti bisa diganti nama domain saat mengatur akses publik)

Communicate Over SSL: pilih Use HTTP Connection (wajib HTTP selama memakai IP lokal tanpa sertifikat SSL)

Behind Proxy: pilih Not Behind Proxy

Total Memory & Disk Space: sesuaikan kapasitas RAM dan penyimpanan laptop servermu (misalnya 16384 MiB untuk RAM dan 102400 MiB untuk Disk)

Daemon Port: ubah dari 8080 menjadi 8443 (wajib diganti karena port 8080 sudah dipakai oleh container Panel)

SFTP Port: biarkan 2022

Klik Create Node.
Verifikasi: Node tersimpan dan halaman otomatis berpindah ke tab Settings milik Node-Utama.

Tambahkan Alokasi IP & Port Game (Allocations):
Buka tab Allocation di bagian atas halaman Node-Utama, lalu isi formulir di sisi kanan:

IP Address: ketik 0.0.0.0 (agar menerima koneksi dari IP lokal maupun tunnel publik nanti)

Ports: ketik 25565 (untuk Minecraft Java), lalu tambahkan juga 19132 (untuk Minecraft Bedrock/Geyser) jika diperlukan

Klik Submit.
Verifikasi: Daftar port 25565 (dan 19132) muncul di tabel Existing Allocations di sebelah kiri.

3. Hubungkan Wings ke Panel dengan Auto-Deploy Token
Salin Token Konfigurasi dari Panel:
Masih di halaman Node-Utama, buka tab Configuration, lalu klik tombol Generate Token di sebelah kanan. Salin seluruh perintah cd /etc/pterodactyl && sudo wings configure ... yang muncul.

Jalankan Perintah Konfigurasi & Uji Koneksi di Terminal Server:
Tempel perintah token tersebut ke terminal server, lalu jalankan mode uji coba pertama kali:

Bash
sudo wings --debug
Tunggu beberapa detik hingga muncul log bahwa Wings berhasil terhubung ke panel dan menyinkronkan konfigurasi, lalu tekan Ctrl + C untuk menghentikan mode debug.
Verifikasi: Tidak ada pesan galat connection refused atau certificate pada log debug.

Aktifkan Layanan Wings Secara Permanen:

Bash
sudo systemctl enable --now wings
sudo systemctl status wings --no-pager
Kembali ke browser dan buka menu Nodes di dashboard Admin Pterodactyl Panel.
Verifikasi: Status wings di terminal bertuliskan active (running), dan ikon hati di samping nama Node-Utama pada halaman Nodes di browser berubah menjadi hijau.

Saya tidak sengaja typo saat memasukkan administration account name, bagaimana cara mengeditnya

Cara mengubah nama akun administrator bergantung pada layanan yang baru saja kamu konfigurasi (Nextcloud, Nginx Proxy Manager, atau Pterodactyl Panel):

1. Nextcloud ([http://192.168.1.105:8081](http://192.168.1.105:8081))
Mengubah Nama Tampilan (Full Name):
Klik ikon profil di pojok kanan atas, pilih Personal settings -> Personal info, lalu ketik ulang nama pada kolom Full name (perubahan otomatis tersimpan).

Mengubah Username Login:
Nextcloud tidak menyediakan fitur ganti username secara langsung, sehingga cara tercepat adalah membuat akun admin pengganti:

Klik ikon profil di pojok kanan atas, lalu pilih Users.

Klik New user di panel kiri, isi Username baru yang benar dan kata sandinya, pilih admin pada kolom Groups, lalu klik Add user.

Keluar (Log out) dari akun lama, masuk kembali memakai akun admin yang baru, lalu buka menu Users dan hapus akun lama yang typo melalui ikon titik tiga -> Delete user.

2. Nginx Proxy Manager ([http://192.168.1.105:81](http://192.168.1.105:81))
Klik nama profilmu di pojok kanan atas, lalu pilih Edit Details.

Perbaiki kolom Full Name, Nickname, atau Email, lalu klik Save.

3. Pterodactyl Panel ([http://192.168.1.105:8080](http://192.168.1.105:8080))
Klik ikon roda gigi (Admin) di pojok kanan atas, lalu buka menu Users di bilah navigasi kiri.

Klik akun administratormu, ubah kolom Username, First Name, atau Last Name, lalu klik Update User di pojok kanan bawah.

Setelah nama akun diperbaiki, apakah kamu siap melanjutkan pemasangan Pterodactyl Wings untuk Fase 3?

Oke mari kita kembali ke tahap sebelumnya itu

Mari lanjutkan pemasangan Pterodactyl Wings dan menghubungkannya ke Panel (192.168.1.105:8080). Kamu bisa masuk melalui ssh evankece325@192.168.1.105 dari terminal laptop utamamu agar seluruh perintah di bawah cukup disalin-tempel.

1. Unduh Binary Pterodactyl Wings & Buat Layanan Systemd
Unduh berkas program Wings dan beri izin eksekusi:

Bash
sudo mkdir -p /etc/pterodactyl
sudo curl -L -o /usr/local/bin/wings "https://github.com/pterodactyl/wings/releases/latest/download/wings_linux_$([[ "$(uname -m)" == "x86_64" ]] && echo "amd64" || echo "arm64")"
sudo chmod u+x /usr/local/bin/wings
Verifikasi: Jalankan wings --version dan pastikan nomor versi Wings tampil di layar tanpa pesan Permission denied atau not found.

Buat berkas layanan wings.service agar berjalan otomatis di latar belakang:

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
Verifikasi: Jalankan cat /etc/systemd/system/wings.service dan pastikan seluruh blok [Unit], [Service], dan [Install] tersimpan utuh.

2. Daftarkan Location, Node, & Allocation di Pterodactyl Panel
Buat Location baru:
Buka [http://192.168.1.105:8080/admin](http://192.168.1.105:8080/admin) di browser, pilih menu Locations di bilah kiri, klik Create New, isi Short Code (misalnya madiun-kost) dan Description, lalu klik Create.
Verifikasi: Location madiun-kost muncul di daftar Locations.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 6 dari 151
FILE-INI          : part_006_dari_151.md
KATA-GLOBAL       : #20,034 s.d. #24,070 dari 650,101 kata
SHA256-ISI        : 0b8923cd9a26
ID-KELUAR         : [BATAS-006]  --> cocokkan dengan ID-MASUK di awal part_007_dari_151.md
BERLANJUT-KE      : part_007_dari_151.md (dimulai di kata global #24,071)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... Code (misalnya madiun-kost) dan Description, lalu klik Create. Verifikasi: Location madiun-kost muncul di daftar Locations."
AWAL-BAGIAN-BARU  : "Buat Node baru (pastikan Daemon Port memakai 8443): Pilih menu Nodes di bilah kiri, klik ..."
=============================================================== -->
