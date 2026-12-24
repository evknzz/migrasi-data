<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 8 dari 151
FILE-INI          : part_008_dari_151.md
KATA-GLOBAL       : #28,090 s.d. #32,097 dari 650,101 kata (4,008 kata)
SHA256-ISI        : bf0a8ee18832
ID-MASUK          : [BATAS-007]  <-- cocokkan dengan ID-KELUAR di akhir part_007_dari_151.md
TERSAMBUNG-DARI   : part_007_dari_151.md (berakhir di kata global #28,089)
AKHIR-BAGIAN-LALU : "... For help, type "help", dan server dapat dimasuki melalui menu Multiplayer Minecraft dengan alamat 192.168.1.105:25565."
AWAL-BAGIAN-INI   : "Galat GET [http://192.168.1.105:8443/api/system](http://192.168.1.105:8443/api/system) net::ERR_CONNECTION_TIMED_OUT pada konsol browser terjadi karena firewall UFW di laptop server belum ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Galat GET [http://192.168.1.105:8443/api/system](http://192.168.1.105:8443/api/system) net::ERR_CONNECTION_TIMED_OUT pada konsol browser terjadi karena firewall UFW di laptop server belum membuka port 8443/tcp milik Pterodactyl Wings (daftar aturan UFW sebelumnya baru mengizinkan port 80, 443, 81, 2022, 8080, 8081, 19132, dan 25565). Akibatnya, browser dapat membuka Panel (8080), tetapi permintaan koneksi langsung ke Wings (8443) diblokir oleh firewall hingga timeout.   
eaf0c9d2-a4d8-44d7-b6cf-fa3ceabd700d.jpg
+ 4

Ikuti tiga langkah berikut untuk membuka port 8443 dan memulihkan status koneksi Node:

Buka Port 8443/tcp di Firewall UFW Server
Jalankan perintah berikut melalui terminal server atau sesi SSH:

Bash
sudo ufw allow 8443/tcp
sudo ufw status | grep 8443
Verifikasi: Terminal menampilkan baris 8443/tcp                   ALLOW       Anywhere.

Uji Koneksi ke API Wings pada Port 8443
Pastikan daemon Wings merespons permintaan HTTP secara lokal:

Bash
curl -I http://192.168.1.105:8443/api/system
Verifikasi: Terminal menampilkan respons HTTP/1.1 401 Unauthorized atau 403 Forbidden (bukan Connection refused atau timed out), yang menandakan jalur port 8443 sudah terbuka dan dijawab oleh Wings.

Segarkan Halaman Nodes di Browser
Tutup panel DevTools (F12), kembali ke tab [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes), lalu muat ulang halaman (F5).
Verifikasi: Ikon hati di sebelah kiri Main Node menyala hijau, menandakan Node siap dipakai untuk membuat server Minecraft.

Port 8443/tcp sudah terbuka pada firewall UFW dan daemon Wings merespons permintaan HTTP (HTTP/1.1 401 Unauthorized dengan header CORS untuk [http://192.168.1.105:8080](http://192.168.1.105:8080)), yang menandakan jalur komunikasi antara browser, Panel, dan Wings sudah aktif sepenuhnya.   
50d14cc8-067e-485f-9878-863e3b21db21.jpg

Lanjutkan tiga langkah berikut untuk memastikan ikon Node menyala hijau dan membuat server Minecraft pertamamu:

Segarkan Halaman Nodes di Browser
Buka kembali tab browser [http://192.168.1.105:8080/admin/nodes](http://192.168.1.105:8080/admin/nodes) lalu muat ulang halaman (F5).
Verifikasi: Ikon hati di sebelah kiri Main Node menyala hijau.

Buat Server Minecraft Pertama di Pterodactyl Panel
Di menu Admin ([http://192.168.1.105:8080/admin](http://192.168.1.105:8080/admin)), pilih Servers di bilah kiri, klik Create New, lalu isi pengaturan berikut:

Server Name: isi nama server yang diinginkan (misalnya Survival-Server)

Server Owner: ketik dan pilih akun administratormu

Node & Default Allocation: pilih Main Node dan alamat 0.0.0.0:25565

CPU Limit: isi 0 (tanpa batasan thread, atau 200 untuk batas maksimal 2 thread)

Memory: isi 4096 (4 GB RAM, atau 6144 untuk 6 GB dari total 15 GB pada Node)

Swap & Disk Space: isi Swap 0 dan Disk Space 20480 (20 GB dalam MiB)

Nest & Egg: pilih Nest Minecraft dan Egg Paper (ringan serta mendukung plugin)

Docker Image: pilih Java 21 (untuk Minecraft 1.20.5 ke atas; pilih Java 17 jika memakai versi 1.18–1.20.4)

Minecraft Version: biarkan latest (atau ketik versi spesifik seperti 1.21.4)

Klik Create Server di pojok kanan bawah.
Verifikasi: Halaman berpindah ke daftar server dan Wings mulai mengunduh image Docker Java serta berkas PaperMC secara otomatis hingga status Installing selesai.

Nyalakan Server, Setujui EULA, dan Uji Koneksi
Buka halaman pengelolaan server yang baru dibuat, klik tombol Start di tab Console, lalu klik I Accept ketika muncul jendela persetujuan Minecraft EULA.
Verifikasi: Log konsol menampilkan Done (...s)! For help, type "help", dan server dapat dimasuki melalui menu Multiplayer Minecraft dengan alamat 192.168.1.105:25565.

Saya ingin memakai 13gb memory

Untuk mengalokasikan 13 GB RAM pada server Minecraft di Pterodactyl Panel, masukkan angka 13312 (hasil konversi 
13
×
1024
 MiB
13×1024 MiB) ke kolom Memory saat membuat server. Nilai ini aman digunakan karena masih berada di bawah batas total Main Node sebesar 15360 MiB (15 GB).

(Catatan: Jika yang kamu maksud adalah mengubah batas maksimal RAM pada Main Node menjadi 13 GB, buka Admin -> Nodes -> Main Node -> Settings, ubah kolom Total Memory menjadi 13312, lalu klik Save Changes).

Ikuti tiga langkah berikut untuk membuat dan menjalankan server Minecraft berkapasitas 13 GB RAM:

Isi Formulir Pembuatan Server Baru (Servers -> Create New)
Buka [http://192.168.1.105:8080/admin/servers/new](http://192.168.1.105:8080/admin/servers/new) di browser, lalu lengkapi bagian pengaturan berikut:

Server Name & Owner: Isi nama server (misalnya Survival-Server) dan pilih akun administratormu.

Node & Default Allocation: Pilih Main Node dan alamat 0.0.0.0:25565.

CPU Limit: Isi 0 (agar server leluasa memakai seluruh thread prosesor saat memuat chunk).

Memory: Isi 13312 (setara 13 GB RAM dalam satuan MiB).

Swap & Disk Space: Isi Swap 0 dan Disk Space 20480 (20 GB dari total 150 GB pada Node).

Nest & Egg: Pilih Nest Minecraft dan Egg Paper.

Docker Image & Minecraft Version: Pilih Java 21 dan biarkan versi latest (atau ketik versi spesifik seperti 1.21.4).

Klik Create Server di pojok kanan bawah.
Verifikasi: Halaman berpindah ke daftar server dengan status Installing sementara Wings mengunduh image Java 21 dan berkas PaperMC.

Nyalakan Server dan Setujui Minecraft EULA
Setelah status Installing selesai, klik nama servermu untuk membuka halaman konsol, tekan tombol Start, lalu klik I Accept saat muncul jendela konfirmasi Minecraft EULA.
Verifikasi: Log konsol menampilkan pesan Done (...s)! For help, type "help" dan indikator status di atas konsol berubah menjadi Running (hijau).

Uji Koneksi Masuk dari Client Minecraft
Buka game Minecraft Java di laptop utamamu (yang terhubung ke Wi-Fi kost), pilih Multiplayer -> Direct Connection, lalu masukkan alamat 192.168.1.105:25565.
Verifikasi: Karaktermu berhasil masuk ke dalam dunia server dan penggunaan RAM di panel konsol terpantau stabil tanpa peringatan kehabisan memori.

Aku ingin disk space 120gb

Untuk mengalokasikan kapasitas penyimpanan 120 GB pada server Minecraft di Pterodactyl Panel, masukkan angka 122880 (hasil konversi 
120
×
1024
 MiB
120×1024 MiB) pada kolom Disk Space. Nilai ini aman karena masih berada di bawah batas total penyimpanan Main Node sebesar 153600 MiB (150 GB).

(Catatan: Jika server sudah terlanjur dibuat sebelumnya, buka Admin -> Servers -> pilih servermu -> tab Build Configuration, ubah kolom Disk Space menjadi 122880, lalu klik Update Build Configuration).

Ikuti tiga langkah berikut untuk menyelesaikan pembuatan dan menjalankan server Minecraft dengan spesifikasi 13 GB RAM dan 120 GB Disk:

Lengkapi Formulir Pembuatan Server Baru (Servers -> Create New)
Pastikan seluruh kolom pada halaman [http://192.168.1.105:8080/admin/servers/new](http://192.168.1.105:8080/admin/servers/new) terisi dengan angka tanpa satuan huruf:

Server Name & Owner: Isi nama server (misalnya Survival-Server) dan pilih akun administratormu.

Node & Default Allocation: Pilih Main Node dan alamat 0.0.0.0:25565.

CPU Limit: Isi 0 (tanpa pembatasan thread prosesor).

Memory: Isi 13312 (setara 13 GB RAM).

Swap: Isi 0.

Disk Space: Isi 122880 (setara 120 GB penyimpanan).

Nest & Egg: Pilih Nest Minecraft dan Egg Paper.

Docker Image & Minecraft Version: Pilih Java 21 dan biarkan versi latest (atau isi versi spesifik seperti 1.21.4).

Klik Create Server di pojok kanan bawah.
Verifikasi: Halaman berpindah ke daftar server dengan status Installing sementara Wings mengunduh image Java 21 dan berkas PaperMC hingga selesai.

Nyalakan Server dan Setujui Minecraft EULA
Setelah status Installing hilang, klik nama servermu untuk membuka halaman konsol, tekan tombol Start, lalu klik I Accept ketika muncul jendela persetujuan Minecraft EULA.
Verifikasi: Log konsol menampilkan Done (...s)! For help, type "help" dan indikator status di atas layar berubah menjadi Running (hijau).

Uji Koneksi Masuk dari Client Minecraft
Buka game Minecraft Java di laptop utamamu yang terhubung ke Wi-Fi kost, pilih Multiplayer -> Direct Connection, lalu masukkan alamat 192.168.1.105:25565.
Verifikasi: Karaktermu berhasil masuk ke dalam dunia server dan penggunaan memori serta penyimpanan di panel konsol terbaca sesuai alokasi (13 GB dan 120 GB).

Server Minecraft sudah berjalan lokal. Bagaimana cara agar teman bisa bergabung dari internet tanpa akses router kost?

Untuk membuka akses server Minecraft ke internet tanpa menyentuh pengaturan router kost, gunakan Playit.gg. Layanan ini membuat jalur terowongan (tunnel) keluar terenkripsi dari server Ubuntu ke jaringan relay Playit, mendukung protokol TCP (Minecraft Java) maupun UDP (Bedrock), dan temanmu bisa langsung masuk memakai alamat publik *.joinmc.link tanpa perlu memasang aplikasi VPN tambahan.

Ikuti empat langkah berikut untuk memasang dan menjalankan Playit.gg di server Ubuntu:

Pasang Agen Playit.gg Melalui Repositori Resmi
Masuk ke terminal server atau sesi SSH (ssh evankece325@192.168.1.105), lalu jalankan skrip instalasi resmi berikut:

Bash
curl -fsSL https://packages.playit.gg/install.sh | sudo bash
Perintah ini otomatis menambahkan repositori packages.playit.gg, memasang paket playit, dan mendaftarkan layanan latar belakang playit.service.
Verifikasi: Terminal menampilkan proses instalasi apt selesai tanpa pesan galat dan perintah which playit menampilkan /usr/bin/playit atau /opt/playit/playit.

Nyalakan Layanan Latar Belakang dan Tautkan Agen ke Akun Playit.gg
Aktifkan layanan playit agar berjalan otomatis 24/7, lalu jalankan perintah pengaturan untuk menautkan server ke akun Playit.gg:

Bash
sudo systemctl enable --now playit
playit setup
Salin tautan klaim [https://playit.gg/claim/](https://playit.gg/claim/)... yang muncul di layar terminal (jika tidak tampil, cek dengan sudo journalctl -u playit -n 20 --no-pager), buka tautan tersebut di browser, lalu masuk dan klik Approve / Add Agent.
Verifikasi: Halaman web Playit.gg menampilkan status agen Connected dan terminal menyelesaikan proses setup.

Buat Tunnel untuk Server Minecraft Java (25565)
Di dashboard web Playit.gg, buka menu Tunnels -> Add Tunnel, lalu pilih pengaturan berikut:

Tunnel Type: pilih Minecraft Java (otomatis memakai protokol TCP)

Local IP Address: biarkan 127.0.0.1

Local Port: pastikan terisi 25565 (sesuai port alokasi server Minecraft di Pterodactyl)

Klik Add Tunnel untuk membuat alamat publik.
Verifikasi: Di bagian atas halaman detail tunnel muncul alamat publik gratis dengan format seperti nama-acak.gl.joinmc.link berstatus aktif.

Bagikan Alamat Publik ke Teman dan Uji Koneksi
Salin alamat nama-acak.gl.joinmc.link tersebut dan kirimkan ke temanmu untuk dimasukkan ke menu Multiplayer -> Direct Connection atau Add Server di Minecraft Java (tidak perlu menambahkan :25565 di belakang alamat domain tersebut karena otomatis diarahkan oleh Playit.gg).
Verifikasi: Status server tampil daring (online) dengan ikon sinyal hijau di daftar Multiplayer Minecraft, dan pemain dari jaringan internet luar (paket data seluler atau Wi-Fi lain) berhasil masuk ke dunia server.

Sebagai alternatif jika server ini hanya dimainkan bersama lingkup teman dekat yang tetap dan kalian mengutamakan latensi paling rendah tanpa melewati server relay, kamu juga bisa memakai Tailscale—namun setiap teman wajib memasang aplikasi Tailscale di perangkat masing-masing dan menerima undangan node bersama terlebih dahulu.

Selain menggunakan playit.gg, bagaimana

Selain Playit.gg, ada empat metode lain yang bisa digunakan untuk membuka akses server Minecraft dari balik jaringan Wi-Fi kost tanpa akses pengaturan router:

Alternatif	Biaya	Teman Perlu Instal App?	Kestabilan Alamat & Kuota	Cocok Untuk
Tailscale / ZeroTier (Mesh VPN)	Gratis	Ya (instal & terima undangan)	Alamat IP virtual permanen (100.x.x.x), kuota tanpa batas, latensi paling rendah	Mabar rutin bersama lingkaran teman dekat
Ngrok (TCP Tunnel)	Gratis / Berbayar	Tidak (langsung masuk via Multiplayer)	Alamat & port berubah tiap restart (paket gratis dibatasi 1 GB/bulan)	Bermain sementara tanpa repot instalasi di sisi teman
Pinggy (SSH Tunnel)	Gratis / Berbayar	Tidak (tanpa instalasi di server maupun klien)	Sesi gratis terputus otomatis setiap 60 menit dan alamat berganti	Uji coba cepat berdurasi kurang dari 1 jam
VPS Murah + FRP / Rathole	Sewa VPS bulanan	Tidak (pakai domain/IP publik VPS)	Permanen 24/7, mendukung domain sendiri tanpa nomor port tambahan	Server komunitas publik jangka panjang
(Catatan: Cloudflare Tunnel tidak dimasukkan ke tabel karena layanan gratisnya hanya mendukung trafik web HTTP/HTTPS—seperti Nextcloud dan Pterodactyl Panel—sehingga tidak bisa meneruskan trafik TCP game Minecraft Java kecuali setiap pemain juga memasang aplikasi cloudflared di komputernya).

Pilihan 1: Tailscale (Paling Stabil & Tanpa Batas Kuota untuk Teman Dekat)
Metode ini membentuk jaringan LAN virtual terenkripsi antara laptop server di kost dengan perangkat temanmu.

Pasang Tailscale di Server Ubuntu
Masuk ke terminal server atau sesi SSH (ssh evankece325@192.168.1.105), lalu jalankan:

Bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
Buka tautan autentikasi yang muncul di terminal lewat browser dan masuk menggunakan akun Google atau GitHub.
Verifikasi: Jalankan tailscale ip -4 di terminal server dan pastikan muncul alamat IP privat Tailscale dengan format 100.x.y.z.

Bagikan Akses Mesin Server ke Akun Teman
Buka dashboard [https://login.tailscale.com/admin/machines](https://login.tailscale.com/admin/machines) di browser, klik ikon titik tiga di sebelah kanan nama mesin server (evknz), pilih Share..., lalu klik Copy invite link dan kirimkan ke temanmu.
Verifikasi: Temanmu memasang aplikasi Tailscale di PC/laptopnya, login dengan akun pribadi, dan menerima tautan undangan hingga server evknz muncul di daftar perangkat mereka.

Hubungkan dari Menu Multiplayer Minecraft
Pastikan sakelar Tailscale di perangkat teman dalam keadaan aktif, lalu masukkan alamat 100.x.y.z:25565 (ganti dengan IP Tailscale servermu) di menu Multiplayer -> Direct Connection.
Verifikasi: Server muncul daring (online) dengan ikon sinyal hijau dan temanmu bisa bergabung tanpa batas kuota bandwidth.

Pilihan 2: Ngrok (Teman Langsung Masuk Tanpa Instal Aplikasi)
Gunakan metode ini jika temanmu tidak ingin memasang aplikasi tambahan dan sesi bermain tidak menghabiskan kuota besar.

Siapkan Akun dan Salin Authtoken Ngrok
Buat akun gratis di [https://dashboard.ngrok.com](https://dashboard.ngrok.com), lalu buka menu Your Authtoken di bilah kiri dan salin token milikmu.
Verifikasi: String token acak tersalin ke clipboard.

Pasang dan Jalankan Ngrok di Server Ubuntu
Jalankan perintah berikut di terminal server (tempel token milikmu pada baris add-authtoken):

Bash
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list
sudo apt update && sudo apt install ngrok -y
ngrok config add-authtoken TEMPEL_TOKEN_KAMU_DI_SINI
ngrok tcp 25565
(Tips: Jalankan ngrok tcp 25565 di dalam sesi tmux atau screen agar tunnel tetap berjalan saat jendela SSH ditutup).
Verifikasi: Layar terminal Ngrok menampilkan status Session Status: online beserta alamat publik pada baris Forwarding dengan format seperti 0.tcp.ap.ngrok.io:14321.

Kirim Alamat Forwarding ke Teman
Kirimkan alamat lengkap beserta nomor port acaknya (misalnya 0.tcp.ap.ngrok.io:14321) ke temanmu untuk dimasukkan ke menu Multiplayer Minecraft.
Verifikasi: Temanmu terhubung ke server tanpa perlu menginstal perangkat lunak tambahan.

Saya berganti koneksi ke wifi kampus, tolong bantu editkan

Berpindah dari Wi-Fi kost ke Wi-Fi kampus mengubah subnet dan alamat IP lokal server dari 192.168.1.105 menjadi IP dinamis (DHCP) baru, sehingga pengaturan jaringan Netplan, Pterodactyl Panel, Wings, dan Nextcloud perlu disesuaikan agar seluruh layanan kembali sinkron.

1. Sesuaikan Netplan Wi-Fi Kampus & Ambil Alamat IP Baru
Jaringan kampus umumnya memakai pembagian IP otomatis (DHCP) dan melarang pengaturan IP statis lama (192.168.1.105).

Periksa status antarmuka Wi-Fi dan konfigurasi Netplan saat ini:

Bash
ip -br a | grep wlp3s0
ls /etc/netplan/
Jika wlp3s0 sudah terhubung (misalnya lewat desktop GUI Ubuntu) dan memiliki IP baru, catat alamat IP tersebut sebagai <IP-KAMPUS> lalu langsung lompat ke Langkah 2.

Jika belum tersambung atau masih terkunci di IP statis lama, edit berkas Netplan dengan nano:

Bash
sudo nano /etc/netplan/00-installer-config.yaml
(Sesuaikan nama berkas .yaml jika berbeda dengan hasil ls /etc/netplan/). Ubah isinya agar menggunakan dhcp4: true:

YAML
(Catatan: Jika Wi-Fi kampus terbuka tanpa kata sandi / memakai halaman login browser, hapus baris password: dan tulis "NAMA_WIFI_KAMPUS": {}).
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu terapkan dan cek IP barunya:

Bash
sudo netplan apply
sleep 5
ip -br a | grep wlp3s0
Verifikasi: Antarmuka wlp3s0 berstatus UP dan menampilkan alamat IP baru dari jaringan kampus (misalnya 10.x.x.x atau 172.x.x.x). Catat alamat ini sebagai <IP-KAMPUS>.

2. Perbarui Alamat IP di Pterodactyl Panel (APP_URL & Node FQDN)
Cari dan perbarui IP lama di konfigurasi Docker Compose ~/homelab:
Jalankan perintah berikut untuk melihat berkas mana saja yang masih menyimpan 192.168.1.105:

Bash
grep -rn "192.168.1.105" ~/homelab/
Ganti seluruh kemunculan IP lama dengan <IP-KAMPUS> (ganti teks IP_KAMPUS_BARU pada perintah di bawah sesuai IP hasil Langkah 1):

Bash
grep -rl "192.168.1.105" ~/homelab/ | xargs sed -i 's/192\.168\.1\.105/IP_KAMPUS_BARU/g'
Muat ulang container Pterodactyl Panel agar variabel APP_URL dan header CORS diperbarui (masuk ke direktori compose Pterodactyl milikmu, misalnya ~/homelab/pterodactyl):

Bash
cd ~/homelab/pterodactyl && docker compose up -d
Verifikasi: Halaman http://<IP-KAMPUS>:8080 dapat dibuka di browser.

Ubah FQDN Main Node di dashboard Admin Panel:
Buka http://<IP-KAMPUS>:8080/admin/nodes, klik Main Node, buka tab Settings, ubah kolom FQDN dari 192.168.1.105 menjadi <IP-KAMPUS>, lalu klik Save Changes.
Verifikasi: Kolom FQDN pada Main Node tersimpan dengan alamat <IP-KAMPUS>.

3. Perbarui Konfigurasi Pterodactyl Wings
Ganti alamat IP lama di /etc/pterodactyl/config.yml dan muat ulang Wings:

Bash
sudo sed -i 's/192\.168\.1\.105/IP_KAMPUS_BARU/g' /etc/pterodactyl/config.yml
sudo systemctl restart wings
sudo systemctl status wings --no-pager
Verifikasi: Layanan wings berstatus active (running), dan saat halaman http://<IP-KAMPUS>:8080/admin/nodes disegarkan, ikon hati di samping Main Node menyala hijau.

4. Daftarkan IP Kampus ke trusted_domains Nextcloud
Nextcloud memblokir akses dari IP baru sebelum didaftarkan ke daftar domain tepercaya.

Cek nama container aplikasi Nextcloud dan tambahkan IP baru:

Bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
Jalankan perintah occ menggunakan nama container utama Nextcloud (yang berjalan di port 8081->80):

Bash
docker exec -u www-data NAMA_CONTAINER_NEXTCLOUD php occ config:system:set trusted_domains 2 --value="IP_KAMPUS_BARU"
Verifikasi: Halaman http://<IP-KAMPUS>:8081 terbuka normal tanpa peringatan "Access through untrusted domain".

Antisipasi Pembatasan Wi-Fi Kampus
Jaringan Wi-Fi kampus hampir selalu mengaktifkan Client/AP Isolation (memblokir koneksi antar-perangkat mahasiswa) serta mengganti IP DHCP setiap kali laptop terhubung ulang. Jika alamat http://<IP-KAMPUS>:8080 atau server Minecraft tidak bisa diakses dari perangkat lain di Wi-Fi kampus, pasang Tailscale di server Ubuntu (curl -fsSL [https://tailscale.com/install.sh](https://tailscale.com/install.sh) | sh && sudo tailscale up) dan gunakan alamat IP permanen Tailscale (100.x.y.z) sebagai FQDN Node serta APP_URL—dengan begitu kamu tidak perlu mengedit ulang konfigurasi setiap kali berpindah antara Wi-Fi kost dan Wi-Fi kampus.

Hasil grep menunjukkan bahwa alamat IP lama 192.168.1.105 hanya perlu diubah pada dua berkas konfigurasi teks (pterodactyl/docker-compose.yml dan nextcloud/html/config/config.php) serta berkas Wings /etc/pterodactyl/config.yml.   
0aafa4a2-bd96-40fb-aa2b-9ec8e2c0849b

⚠️ WARNING: Jangan Jalankan sed Massal ke Folder ~/homelab/
Folder ~/homelab/pterodactyl/data/database/ berisi berkas biner MariaDB (nodes.ibd, ibdata1). Mengubahnya secara massal memakai sed akan merusak database panel—perubahan FQDN Node wajib dilakukan lewat menu Admin Panel.   
0aafa4a2-bd96-40fb-aa2b-9ec8e2c0849b

Ikuti empat langkah berikut menggunakan nano:

Cek dan Catat Alamat IP Wi-Fi Kampus Saat Ini
Jalankan perintah berikut di terminal untuk melihat alamat IP baru yang diberikan router Wi-Fi kampus pada antarmuka wlp3s0:

Bash
ip -br a | grep wlp3s0
Catat alamat IP yang muncul (misalnya 10.x.x.x atau 172.x.x.x) untuk menggantikan teks IP_KAMPUS_BARU pada langkah-langkah di bawah. (Jika wlp3s0 belum mendapat IP, sambungkan dulu ke Wi-Fi kampus melalui ikon jaringan di pojok kanan atas desktop Ubuntu).
Verifikasi: Antarmuka wlp3s0 berstatus UP dan menampilkan alamat IP aktif jaringan kampus.

Perbarui APP_URL di docker-compose.yml Pterodactyl
Buka berkas compose Pterodactyl menggunakan nano:

Bash
nano ~/homelab/pterodactyl/docker-compose.yml
Arahkan kursor ke baris 36 dan ubah APP_URL menjadi IP kampus yang baru:   
0aafa4a2-bd96-40fb-aa2b-9ec8e2c0849b

YAML
      APP_URL: "http://IP_KAMPUS_BARU:8080"
Simpan berkas (Ctrl + O, Enter, Ctrl + X), lalu terapkan perubahan container:

Bash
cd ~/homelab/pterodactyl && docker compose up -d
Verifikasi: Halaman http://IP_KAMPUS_BARU:8080 dapat dibuka di browser.

Perbarui config.php Nextcloud dengan sudo nano
Karena berkas config.php dimiliki oleh www-data, buka menggunakan sudo nano:

Bash
sudo nano ~/homelab/nextcloud/html/config/config.php
Ubah baris 50 (trusted_domains) dan baris 55 (overwrite.cli.url) seperti berikut (kamu juga bisa menaruh IP kampus di indeks 1 => agar IP kost 0 => tetap tersimpan):   
0aafa4a2-bd96-40fb-aa2b-9ec8e2c0849b

PHP
  'trusted_domains' => 
  array (
    0 => '192.168.1.105:8081',
    1 => 'IP_KAMPUS_BARU:8081',
  ),
...
  'overwrite.cli.url' => 'http://IP_KAMPUS_BARU:8081',
Simpan berkas (Ctrl + O, Enter, Ctrl + X).
Verifikasi: Halaman http://IP_KAMPUS_BARU:8081 terbuka normal tanpa peringatan "Access through untrusted domain".

Perbarui FQDN Main Node di Panel & Konfigurasi Wings

Buka http://IP_KAMPUS_BARU:8080/admin/nodes di browser, klik Main Node -> tab Settings, ubah kolom FQDN dari 192.168.1.105 menjadi IP_KAMPUS_BARU, lalu klik Save Changes.   
0aafa4a2-bd96-40fb-aa2b-9ec8e2c0849b

Buka konfigurasi Wings dengan nano:

Bash
sudo nano /etc/pterodactyl/config.yml
Cari baris remote: (di bagian paling bawah berkas), ubah menjadi remote: 'http://IP_KAMPUS_BARU:8080', simpan (Ctrl + O, Enter, Ctrl + X), lalu mulai ulang layanan Wings:

Bash
sudo systemctl restart wings
sudo systemctl status wings --no-pager
Verifikasi: Terminal menampilkan status active (running), dan saat halaman http://IP_KAMPUS_BARU:8080/admin/nodes disegarkan, ikon hati di samping Main Node menyala hijau.

Browser sudah berhasil mengakses Pterodactyl Panel di 10.80.0.75:8080, tetapi koneksi langsung dari browser ke daemon Wings (8443) masih gagal karena salah satu dari tiga pengaturan berikut masih menyimpan IP lama (192.168.1.105): FQDN Node di Panel, izin CORS allowed_origins di konfigurasi Wings, atau alamat remote Wings.   
Screenshot_2026-12-08-09-31-41-250_com.android.chrome.jpg

Ikuti empat langkah berikut untuk menyinkronkan seluruhnya ke IP kampus 10.80.0.75:

Pastikan FQDN Main Node di Panel Sudah 10.80.0.75
Pada halaman Nodes ([http://10.80.0.75:8080/admin/nodes](http://10.80.0.75:8080/admin/nodes)), ketuk Main Node lalu buka tab Settings. Pastikan kolom FQDN sudah diubah dari 192.168.1.105 menjadi 10.80.0.75, lalu ketuk Save Changes.
Verifikasi: Kolom FQDN pada Main Node tersimpan sebagai 10.80.0.75.   
Screenshot_2026-12-08-09-31-41-250_com.android.chrome.jpg

Perbarui allowed_origins dan remote di Konfigurasi Wings Memakai nano
Selain baris remote di bagian bawah, Wings juga memblokir permintaan browser dari IP baru jika baris allowed_origins di bagian atas masih memakai IP lama. Buka berkas konfigurasi Wings:

Bash
sudo nano /etc/pterodactyl/config.yml
Periksa dan ubah kedua bagian berikut agar memakai 10.80.0.75:8080:

Di bagian atas berkas:

YAML
allowed_origins:
- http://10.80.0.75:8080
Di bagian paling bawah berkas:

YAML
remote: 'http://10.80.0.75:8080'
Simpan berkas dengan menekan Ctrl + O, Enter, lalu keluar dengan Ctrl + X.
Verifikasi: Jalankan sudo grep "192.168.1.105" /etc/pterodactyl/config.yml dan pastikan tidak ada lagi output IP lama yang muncul.

Pastikan APP_URL Panel Sudah 10.80.0.75:8080 dan Muat Ulang Wings
Jalankan perintah berikut di terminal untuk memastikan variabel APP_URL sudah berubah sekaligus me-restart layanan Wings:

Bash
grep "APP_URL" ~/homelab/pterodactyl/docker-compose.yml
sudo systemctl restart wings
sudo systemctl status wings --no-pager
(Jika APP_URL masih menampilkan 192.168.1.105, ubah dengan nano ~/homelab/pterodactyl/docker-compose.yml menjadi "[http://10.80.0.75:8080](http://10.80.0.75:8080)" lalu jalankan cd ~/homelab/pterodactyl && docker compose up -d).
Verifikasi: Status wings.service tampil active (running) berwarna hijau.

Segarkan Halaman Nodes di Browser HP
Kembali ke tab [http://10.80.0.75:8080/admin/nodes](http://10.80.0.75:8080/admin/nodes) di Chrome HP dan muat ulang halaman.
Verifikasi: Ikon hati di sebelah kiri Main Node berubah dari merah menjadi hijau.   
Screenshot_2026-12-08-09-31-41-250_com.android.chrome.jpg

Jika setelah langkah di atas ikon hati masih berwarna merah, boleh kirimkan tangkapan layar isi bagian atas /etc/pterodactyl/config.yml agar bisa langsung dicek baris mana yang masih tertahan?

Aku ingin halaman sendiri untuk memantau node yang online serta data data server lengkap secara realtime dan dapat diakses secara publik. bagaimana langkah-langkahnya

Untuk memantau status Node dan metrik server secara realtime di halaman publik tanpa membocorkan kredensial admin, bangun layanan Backend Collector & Proxy ringan di laptop server (Python FastAPI + Docker) yang mengambil data dari API Pterodactyl serta metrik perangkat keras, lalu publikasikan antarmuka webnya menggunakan Cloudflare Tunnel agar tetap bisa diakses meskipun server berpindah antara Wi-Fi kost dan Wi-Fi kampus.

Jangan memanggil API Pterodactyl langsung dari kode HTML/JavaScript publik karena kunci API (ptla_ atau ptlc_) memiliki hak akses kendali server yang bisa disalahgunakan jika dibaca lewat Inspect Element.

Arsitektur Sistem Monitoring
Komponen	Lokasi & Port	Fungsi Utama
Pterodactyl API	Lokal (8080)	Menyediakan status Node (Application API) dan telemetri CPU/RAM/Disk/Uptime server (Client API).
Backend Collector (FastAPI)	Docker (8090)	Mengambil data dari Pterodactyl, psutil (suhu & beban host), dan mcstatus (pemain Minecraft), lalu menyimpannya di cache tiap 5 detik.
Frontend Realtime (index.html)	Disajikan FastAPI	Halaman dashboard publik yang memperbarui grafik dan kartu status otomatis setiap 5 detik dari endpoint /api/status.
Cloudflare Tunnel (cloudflared)	Docker (Outbound)	Membuka akses HTTPS publik tanpa port-forwarding router dan kebal terhadap perubahan IP Wi-Fi kampus/kost.
1. Buat Dua API Key di Pterodactyl Panel
Siapkan dua kunci API dari halaman panel ([http://10.80.0.75:8080](http://10.80.0.75:8080)) dan simpan sementara di catatan:

Application API Key (ptla_...) untuk Data Node:

Buka menu Admin (ikon roda gigi) -> Application API (/admin/api) -> klik Create New.

Isi deskripsi (misalnya Public-Status-Nodes), atur izin Read khusus pada bagian Nodes dan Servers (biarkan yang lain None), lalu klik Create dan salin kuncinya.

Client API Key (ptlc_...) untuk Telemetri Realtime Server:

Klik ikon profil akunmu di pojok kanan atas -> Account Settings -> tab API Credentials (/account/api).

Isi deskripsi (misalnya Public-Status-Resources), biarkan Allowed IPs kosong, klik Create, dan salin kuncinya.

2. Bangun Aplikasi Backend & Dashboard Realtime dengan nano
Buat direktori proyek di dalam ~/homelab:

Bash
mkdir -p ~/homelab/status-page/static
cd ~/homelab/status-page
Buat berkas konfigurasi rahasia .env:

Bash
nano .env
Tempel baris berikut (ganti nilai kunci API sesuai hasil Langkah 1; alamat host.docker.internal:8080 dipakai agar koneksi tetap terhubung meski IP Wi-Fi berubah):

Cuplikan kode
PANEL_URL=http://host.docker.internal:8080
APP_API_KEY=ptla_ISI_KUNCI_APPLICATION_API_DISINI
CLIENT_API_KEY=ptlc_ISI_KUNCI_CLIENT_API_DISINI
MC_HOST=host.docker.internal
MC_PORT=25565
Simpan (Ctrl + O, Enter, Ctrl + X) dan amankan izin berkasnya dengan chmod 600 .env.

Buat daftar pustaka Python requirements.txt:

Bash
nano requirements.txt
Isi dengan:

Plaintext
fastapi==0.115.6
uvicorn==0.34.0
httpx==0.28.1
psutil==6.1.1
mcstatus==11.1.1
python-dotenv==1.0.1
Simpan dan keluar (Ctrl + O, Enter, Ctrl + X).

Buat skrip pengumpul data main.py:

Bash
nano main.py
Tempel kode berikut (menggunakan mekanisme cache 5 detik agar pengunjung publik tidak membebani API Pterodactyl):

Python
import os
import time
import asyncio
import httpx
import psutil
from fastapi import FastAPI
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

app = FastAPI(title="Homelab Realtime Status")
app.mount("/static", StaticFiles(directory="static"), name="static")

cache_data = {"timestamp": 0, "payload": {}}
CACHE_TTL = 5  # detik

async def fetch_ptero_data():
    app_headers = {"Authorization": f"Bearer {APP_KEY}", "Accept": "application/json"}
    client_headers = {"Authorization": f"Bearer {CLIENT_KEY}", "Accept": "application/json"}
    nodes_list = []
    servers_list = []

    async with httpx.AsyncClient(timeout=5.0) as client:
        # 1. Ambil daftar Node & cek kesehatan daemon Wings
        try:
            res_nodes = await client.get(f"{PANEL_URL}/api/application/nodes", headers=app_headers)
            if res_nodes.status_code == 200:
                for item in res_nodes.json().get("data", []):
                    attr = item["attributes"]
                    fqdn = attr["fqdn"]
                    scheme = attr["scheme"]
                    port = attr["daemon_listen"]
                    # Cek apakah port Wings merespons
                    is_online = False
                    try:
                        ping_node = await client.get(f"{scheme}://{fqdn}:{port}/api/system", timeout=2.0)
                        is_online = ping_node.status_code in (200, 401, 403)
                    except Exception:
                        # Fallback cek lewat host.docker.internal jika FQDN IP lokal berubah
                        try:
                            ping_local = await client.get(f"http://host.docker.internal:{port}/api/system", timeout=2.0)
                            is_online = ping_local.status_code in (200, 401, 403)
                        except Exception:
                            is_online = False

                    nodes_list.append({
                        "id": attr["id"],
                        "name": attr["name"],
                        "online": is_online,
                        "memory_total_mb": attr["memory"],
                        "disk_total_mb": attr["disk"],
                    })
        except Exception as e:
            nodes_list.append({"name": "Panel Unreachable", "online": False, "error": str(e)})

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 8 dari 151
FILE-INI          : part_008_dari_151.md
KATA-GLOBAL       : #28,090 s.d. #32,097 dari 650,101 kata
SHA256-ISI        : bf0a8ee18832
ID-KELUAR         : [BATAS-008]  --> cocokkan dengan ID-MASUK di awal part_009_dari_151.md
BERLANJUT-KE      : part_009_dari_151.md (dimulai di kata global #32,098)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... attr["memory"], "disk_total_mb": attr["disk"], }) except Exception as e: nodes_list.append({"name": "Panel Unreachable", "online": False, "error": str(e)})"
AWAL-BAGIAN-BARU  : "# 2. Ambil daftar Server & telemetri resource realtime try: res_servers = await client.get(f"{PANEL_URL}/api/client", headers=client_headers) ..."
=============================================================== -->
