<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 2 dari 151
FILE-INI          : part_002_dari_151.md
KATA-GLOBAL       : #4,019 s.d. #8,023 dari 650,101 kata (4,005 kata)
SHA256-ISI        : e308d06a4c5e
ID-MASUK          : [BATAS-001]  <-- cocokkan dengan ID-KELUAR di akhir part_001_dari_151.md
TERSAMBUNG-DARI   : part_001_dari_151.md (berakhir di kata global #4,018)
AKHIR-BAGIAN-LALU : "... (Intel Core i3-1115G4 2-Core dan HDD 500 GB) tidak berubah sehingga aturan berikut tetap krusial:"
AWAL-BAGIAN-INI   : "Manajemen Daya & Fisik Laptop: Tetap batasi pengisian baterai di angka 60%–80% sebagai UPS alami ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Manajemen Daya & Fisik Laptop: Tetap batasi pengisian baterai di angka 60%–80% sebagai UPS alami saat listrik padam, ganjal bagian belakang laptop 2–3 cm agar sirkulasi udara lancar, dan aktifkan pengabaian tutup layar (ignore lid switch).

Koneksi Kabel Ethernet (LAN): Wajib menghubungkan laptop ke port LAN router agar latensi game tetap stabil (low jitter) meskipun Nextcloud sedang melakukan sinkronisasi file di latar belakang.

Konfigurasi server.properties di Pterodactyl: Setelah membuat server PaperMC/Purpur di Pterodactyl, buka tab Files dan pastikan nilai berikut tetap diterapkan untuk meringankan beban CPU 2-core dan HDD 500 GB:

Properties
view-distance=8
simulation-distance=5
sync-chunk-writes=false
(Opsi sync-chunk-writes=false tetap wajib karena penyimpanan masih menggunakan HDD mekanik).

Plugin Wajib & Keamanan: Tetap pasang plugin Chunky (untuk pre-generate peta saat server kosong) dan Spark (memantau TPS), serta aktifkan white-list=true sebelum menautkan port alokasi Pterodactyl ke Playit.gg.


Panduan Lengkap Home Server Minecraft.md
3. Cara Menggabungkan Agen Playit.gg dengan Pterodactyl
Karena pada arsitektur baru Pterodactyl Wings berjalan menggunakan jaringan Docker (wings0), instalasi Playit.gg dari panduan lama tetap bisa digunakan dengan dua cara:

Instalasi Langsung di Host Ubuntu (Paling Praktis): Jalankan perintah instalasi Playit.gg dari panduan lama (curl -fsSL [https://packages.playit.gg/install.sh](https://packages.playit.gg/install.sh) | bash dan sudo systemctl enable --now playit). Karena Pterodactyl Wings memetakan port alokasi server game (misalnya 127.0.0.1:25565 atau 0.0.0.0:25565) langsung ke antarmuka jaringan host Ubuntu, agen Playit.gg akan langsung mendeteksi server game di dalam container Pterodactyl tanpa konfigurasi tambahan.

Menambah Tunnel untuk Multi-Server: Jika suatu saat kamu membuat server kedua di Pterodactyl (misalnya pada port alokasi 25566), kamu cukup menambahkan tunnel baru di dashboard web Playit.gg yang mengarah ke port lokal 25566 tanpa perlu menginstal ulang agennya.


Panduan Lengkap Home Server Minecraft.md
Apakah kamu ingin lanjut menyusun urutan langkah instalasi dari awal (mulai dari instalasi Ubuntu Server, Docker, Pterodactyl Wings, hingga integrasinya dengan Nextcloud dan Playit.gg)?

Sebenarnya saya berniat memakai wifi dari kost saya, apakah akan memengaruhi?

Bisa digunakan, tetapi akan sangat memengaruhi stabilitas dan kecepatan server, terutama pada permainan real-time seperti Minecraft dan kecepatan unggah file ke Nextcloud. Server tetap dapat diakses dari internet menggunakan Playit.gg dan Cloudflare Tunnel karena kedua layanan tersebut menembus jaringan tanpa perlu akses pengaturan router atau port forwarding.

Namun, menggunakan Wi-Fi bersama di lingkungan kost menimbulkan empat kendala teknis yang perlu kamu antisipasi:

1. Dampak Penggunaan Wi-Fi Kost pada Server
Lonjakan Jitter dan Packet Loss (Penyebab Rubberbanding): Berbeda dengan kabel LAN yang bersifat full-duplex (bisa mengirim dan menerima data bersamaan), sinyal Wi-Fi bersifat half-duplex dan berbagi frekuensi udara dengan penghuni kost lain. Pada jam sibuk (malam hari), trafik padat memicu jitter (variasi waktu kirim paket) dan packet loss yang membuat pemain di Minecraft mengalami rubberbanding (karakter mental mundur) meskipun ping rata-rata terlihat rendah.

Kapasitas Upload Terbatas dan Bufferbloat: Paket internet kost umumnya memiliki kecepatan upload jauh lebih kecil dibandingkan download. Server game dan Nextcloud sangat bergantung pada jalur upload (mengirim data map ke pemain dan mengirim file ke ponselmu). Jika penghuni lain melakukan video call atau mengunggah file besar, antrean paket data menumpuk (bufferbloat) dan langsung menaikkan latensi game.

Pemblokiran Antarperangkat (Client Isolation): Banyak router kost mengaktifkan fitur AP/Client Isolation demi keamanan sehingga perangkat yang terhubung ke Wi-Fi yang sama tidak bisa saling berkomunikasi. Akibatnya, kamu mungkin tidak bisa membuka SSH atau dasbor admin Nginx Proxy Manager (http://IP-Lokal:81) dari laptop utamamu meskipun berada di satu kamar.

Wi-Fi Terputus Otomatis di Linux: Sistem operasi Ubuntu Server secara bawaan mengaktifkan fitur hemat daya (power saving) pada kartu jaringan Wi-Fi, yang sering membuat koneksi server tiba-tiba terputus saat tidak ada aktivitas lalu lintas data.

2. Langkah Mitigasi Jika Tetap Menggunakan Wi-Fi Kost
Jika menarik kabel LAN dari router kost ke kamarmu tidak memungkinkan, terapkan empat langkah konfigurasi berikut pada laptop server:

Uji Kestabilan Jaringan pada Jam Sibuk (19.00 – 22.00 WIB)
Lakukan pengujian ping berkelanjutan dari terminal Ubuntu untuk mengukur tingkat kehilangan paket dan variasi latensi sebelum server diisi pemain:

Bash
ping -c 100 1.1.1.1
Verifikasi: Pastikan angka 0% packet loss dan nilai mdev (jitter) di baris paling bawah berada di bawah 15 ms. Jika packet loss di atas 1% secara konsisten, server masih aman untuk Nextcloud, tetapi akan terasa patah-patah untuk server game.

Matikan Fitur Hemat Daya Wi-Fi di Ubuntu Server
Nonaktifkan manajemen daya otomatis pada kartu Wi-Fi agar koneksi ke router kost tidak pernah terputus secara sepihak:

Bash
sudo sed -i 's/wifi.powersave = 3/wifi.powersave = 2/' /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf
sudo systemctl restart NetworkManager
Verifikasi: Cek nama antarmuka Wi-Fi dengan perintah ip a (misalnya wlp2s0), lalu jalankan iw dev wlp2s0 get power_save. Pastikan hasilnya menampilkan Power save: off.

Gunakan Tailscale untuk Menembus Client Isolation
Pasang Tailscale di Ubuntu Server dan di laptop/ponsel utamamu agar kamu memiliki jalur jaringan pribadi terenkripsi untuk administrasi server (SSH, port 81 NPM, dan SFTP port 2022) tanpa bergantung pada jaringan lokal kost:

Bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
Verifikasi: Buka tautan autentikasi yang muncul di terminal, lalu coba akses http://<IP-Tailscale-Server>:81 dari browser laptop utamamu; halaman login Nginx Proxy Manager harus terbuka.

Batasi Kecepatan Unggah pada Klien Nextcloud
Atur batas maksimal kecepatan unggah/unduh di pengaturan aplikasi Nextcloud ponsel atau laptopmu (maksimal 40%–50% dari kecepatan upload Wi-Fi kost) agar proses pencadangan foto tidak menyedot seluruh jalur upload yang dibutuhkan Minecraft.
Verifikasi: Coba unggah file berukuran 500 MB ke Nextcloud sambil memantau ping 1.1.1.1 di terminal server; waktu respons ping harus tetap stabil tanpa lonjakan di atas 100 ms.

Jika saya ubah, laptop memakai wifi dari rumah saya sendiri + tersedia kabel lan

Menggunakan jaringan rumah sendiri dengan koneksi kabel LAN (Ethernet) adalah skenario paling ideal untuk home server—dan pastikan kamu hanya menggunakan kabel LAN saja dengan mematikan Wi-Fi di laptop server agar tidak terjadi konflik rute jaringan.

Berpindah dari Wi-Fi kost ke kabel LAN rumah memberikan empat peningkatan signifikan pada kinerja server gabunganmu:

Koneksi Full-Duplex Tanpa Jitter: Kabel LAN Gigabit (1000 Mbps) mampu mengirim dan menerima data secara bersamaan dengan ping lokal di bawah 1 ms. Aktivitas streaming atau unduhan anggota keluarga lain di rumah tidak akan memicu packet loss maupun rubberbanding di dalam server Minecraft.

Transfer File Nextcloud Berkecepatan Penuh: Saat perangkatmu terhubung ke Wi-Fi rumah yang sama, unggah dan unduh file ke Nextcloud berjalan lewat jalur lokal (LAN). Kecepatannya tidak lagi dibatasi oleh paket kecepatan internet ISP, melainkan hanya dibatasi oleh kecepatan baca/tulis HDD 500 GB milikmu (sekitar 100–120 MB/detik).

Kontrol Penuh atas Router: Kamu bebas masuk ke halaman admin router rumah untuk mengunci alamat IP lokal laptop server dan mengatur prioritas trafik (QoS) jika suatu saat jalur internet rumah sedang padat.

Akses Administrasi Lokal Tanpa Hambatan: Tidak ada fitur Client Isolation yang memblokir koneksi antarperangkat, sehingga SSH, dasbor Nginx Proxy Manager (:81), dan SFTP Pterodactyl (:2022) langsung bisa dibuka dari komputer atau ponselmu di rumah.

Empat Langkah Pengaturan Jaringan Rumah
Matikan Modul Wi-Fi di Ubuntu Server: Setelah kabel LAN terpasang, nonaktifkan radio Wi-Fi melalui terminal dengan perintah nmcli radio wifi off agar sistem hanya menggunakan antarmuka kabel (enp... atau eth0) dan tidak memiliki dua IP lokal berbeda.

Kunci IP Lokal via DHCP Reservation: Masuk ke menu LAN / DHCP pada halaman admin router rumah, cari MAC Address port LAN laptop server, lalu tetapkan ke satu alamat IP lokal statis (misalnya 192.168.1.100) agar rute SFTP dan proxy tidak berubah setelah router menyala ulang.

Periksa Status IP Publik vs. CGNAT: Cek bagian WAN Status di halaman admin router; jika alamat WAN IP tidak berawalan 10.x.x.x atau 100.64.x.x, artinya internet rumahmu sudah memiliki IP Publik dan kamu bisa langsung membuka port 80, 443, serta 25565 di menu NAT / Port Forwarding untuk mendapatkan latensi paling rendah.

Gunakan Tunnel Hanya Jika Terkena CGNAT: Jika WAN IP router ternyata berada di balik CGNAT (umum pada paket internet rumahan standar), kamu tetap tidak perlu menyewa IP Publik tambahan—cukup jalankan Playit.gg untuk server game serta Cloudflare Tunnel untuk Nextcloud dan Pterodactyl Panel.   
Panduan Lengkap Home Server Minecraft.md

Apakah kamu sudah siap lanjut ke panduan urutan instalasi dari awal (mulai dari instalasi Ubuntu Server, Docker Compose untuk NPM + Nextcloud + Pterodactyl Panel, hingga pemasangan Wings dan Playit.gg)?

Untuk sekarang tolong berikan tahap awal terhadap laptop saya. laptop masih menggunakan windows sebagai operating sistem bawaan. saran saya harus berpindah ke os apa?

Sistem operasi terbaik untuk menggantikan Windows pada laptop tersebut adalah Ubuntu Server 24.04 LTS (versi tanpa tampilan desktop/GUI).

Mengapa Memilih Ubuntu Server 24.04 LTS?
Dukungan Resmi Utama Pterodactyl: Ubuntu 24.04 LTS merupakan sistem operasi yang paling direkomendasikan oleh dokumentasi resmi Pterodactyl untuk menjalankan Panel maupun Wings, dengan dukungan pembaruan keamanan jangka panjang hingga tahun 2029.

Sangat Ringan (Headless): Karena beroperasi murni berbasis teks tanpa antarmuka grafis, sistem ini hanya memakan sekitar 350–450 MB RAM dan nyaris 0% CPU saat idle, sehingga kapasitas prosesor i3-1115G4 (2-Core) serta RAM 20 GB nantinya dapat difokuskan sepenuhnya untuk game server dan Nextcloud.

Kompatibilitas Perangkat Keras Laptop: Kernel Linux pada Ubuntu secara otomatis mengenali chipset Intel generasi ke-11 dan kartu jaringan Gigabit Ethernet bawaan laptop tanpa perlu mencari driver tambahan.

Lebih Efisien Dibanding Proxmox VE: Dengan prosesor 2-Core dan penyimpanan HDD 500 GB, menjalankan banyak Virtual Machine (VM) di atas Proxmox akan membebani kecepatan baca/tulis hard disk. Menjalankan Docker langsung di atas Ubuntu Server jauh lebih ringan dan responsif.

Tahap 1: Persiapan Awal Saat Masih di Windows
Sebelum menghapus Windows, lakukan tiga langkah persiapan berikut dari laptop tersebut:

Cadangkan Data Pribadi:
Pindahkan seluruh file penting dari partisi C: maupun D: ke flashdisk, hard disk eksternal, atau cloud, karena proses instalasi server akan menghapus seluruh isi HDD 500 GB. (Catatan: Lisensi Windows bawaan laptop sudah tertanam secara digital di motherboard, sehingga akan otomatis aktif kembali jika suatu saat kamu menginstal ulang Windows).

Buat Media Instalasi (Bootable USB):

Unduh file ISO Ubuntu Server 24.04 LTS (pilih varian 64-bit PC / AMD64 server install image) dari situs resmi [ubuntu.com/download/server](https://ubuntu.com/download/server).

Siapkan flashdisk kosong (minimal 4 GB) dan buka aplikasi Rufus di Windows.

Pilih flashdisk tujuan, masukkan file ISO Ubuntu Server yang baru diunduh, biarkan pengaturan partisi standar (GPT / UEFI), lalu klik Start hingga selesai.

Konfigurasi BIOS/UEFI Laptop:

Hubungkan kabel LAN dari router rumah ke laptop, colokkan flashdisk installer, lalu restart laptop dan masuk ke menu BIOS/UEFI (umumnya menekan tombol F2, F12, Del, atau Fn + F2 saat logo merek laptop muncul).

Atur opsi berikut sebelum keluar dari BIOS:

Battery Charge Limit / Conservation Mode: Aktifkan pembatasan pengisian baterai maksimal 60%–80% (jika tersedia) agar baterai awet saat laptop terhubung ke listrik 24/7.

Boot Mode & Priority: Pastikan mode berada di UEFI dan naikkan posisi USB Flashdisk ke urutan teratas agar laptop melakukan booting ke installer Ubuntu.

Tahap 2: Aturan Penting Selama Proses Instalasi Ubuntu
Saat layar instalasi Ubuntu Server berjalan (menggunakan tombol panah, Space untuk mencentang, dan Enter untuk lanjut), perhatikan empat pengaturan krusial berikut:

Koneksi Jaringan (Network Connections): Pastikan antarmuka kabel Ethernet (enp... atau eth0) sudah terdeteksi dan mendapatkan alamat IP otomatis dari router rumah.

Partisi Penyimpanan (Storage Configuration): Pilih Use an entire disk untuk memakai penuh kapasitas HDD 500 GB dan pastikan opsi Set up this disk as an LVM group tetap tercentang agar pengelolaan partisi di masa depan lebih fleksibel.

Wajib Aktifkan SSH (SSH Setup): Tekan Space untuk mencentang Install OpenSSH server. Fitur ini memungkinkan kamu mengelola server dari jarak jauh lewat terminal laptop utamamu tanpa harus melihat layar laptop server lagi.

Lewati Menu Snaps (Featured Server Snaps): Jangan mencentang Docker pada layar ini (biarkan kosong dan langsung pilih Done). Docker versi Snap sering menimbulkan konflik izin direktori dengan Pterodactyl Wings dan Nextcloud; kita akan memasang Docker Engine resmi secara terpisah setelah masuk ke sistem.

Tahap 3: Verifikasi Awal Setelah Instalasi Selesai
Setelah proses instalasi selesai, cabut flashdisk dan tekan Enter untuk reboot. Setelah muncul tampilan login teks, masuk menggunakan username dan password yang baru kamu buat, lalu jalankan dua pengujian berikut:

Perbarui Sistem & Cek IP Lokal:

Bash
sudo apt update && sudo apt upgrade -y
ip a
Catat alamat IPv4 lokal pada antarmuka kabel LAN (contoh: 192.168.1.100).

Uji Akses Jarak Jauh (SSH) dari Laptop Utama:
Buka terminal atau PowerShell di laptop utamamu yang terhubung ke Wi-Fi rumah, lalu ketik:

Bash
ssh username@192.168.1.100
(Ganti username dan IP sesuai milikmu). Jika berhasil masuk dan muncul baris perintah Ubuntu server di laptop utamamu, tahap awal sudah selesai dan laptop siap dikonfigurasi untuk berjalan 24/7.

Oke saya sudah mendownload ubuntu 26.04.1 server amd64.iso lalu seting rufusnya bagaimana

Untuk laptop dengan prosesor Intel Core i3-1115G4 (arsitektur UEFI modern), Rufus harus diatur menggunakan skema partisi GPT dan target sistem UEFI (non CSM) agar flashdisk terbaca oleh BIOS saat booting.

Berikut ringkasan pengaturan yang harus diterapkan pada antarmuka Rufus:

Kolom Pengaturan di Rufus	Nilai yang Dipilih	Keterangan
Device	Flashdisk tujuan (min. 4 GB)	Pastikan tidak salah memilih drive eksternal lain.
Boot selection	ubuntu-26.04.1-live-server-amd64.iso	Dipilih melalui tombol SELECT.
Partition scheme	GPT	Wajib untuk laptop modern berbasis UEFI.
Target system	UEFI (non CSM)	Otomatis terpilih setelah memilih GPT.
Volume label	Biarkan bawaan ISO	Terisi otomatis oleh Rufus.
File system	FAT32 (Default) / Large FAT32	Gunakan nilai bawaan yang disarankan Rufus.
Cluster size	Default	Gunakan ukuran blok bawaan.
⚠️ WARNING: Penghapusan Data Flashdisk
Proses pembuatan bootable USB akan memformat dan menghapus seluruh isi flashdisk secara permanen. Pastikan nama perangkat pada kolom Device sudah benar dan tidak ada data penting di dalamnya.

1
Pilih Flashdisk dan File ISO Ubuntu
Persiapan
Colokkan flashdisk ke port USB laptop, lalu buka aplikasi Rufus. Pastikan kolom Device menampilkan flashdisk tujuan, kemudian klik tombol SELECT di sebelah kanan Boot selection dan pilih file ubuntu-26.04.1-live-server-amd64.iso.
Verification: Nama file ISO Ubuntu 26.04.1 muncul di kolom Boot selection dan ukuran flashdisk sesuai di kolom Device.

2
Atur Skema Partisi ke GPT dan UEFI
Konfigurasi Utama
Ubah opsi Partition scheme menjadi GPT sehingga kolom Target system otomatis berubah menjadi UEFI (non CSM). Biarkan pengaturan File system serta Cluster size tetap pada nilai bawaannya.
Verification: Kolom Partition scheme menunjukkan GPT dan Target system menunjukkan UEFI (non CSM).

3
Mulai Proses Penulisan dan Pilih Mode ISO
Eksekusi
Klik tombol START di bagian bawah. Jika muncul jendela ISOHybrid image detected, pilih Write in ISO Image mode (Recommended) lalu klik OK; jika Rufus meminta mengunduh file GRUB atau Syslinux tambahan agar cocok dengan versi ISO baru, klik Yes, lalu klik OK pada peringatan penghapusan data.
Verification: Bar progres berwarna hijau mulai berjalan dan menampilkan status penyalinan file ISO ke flashdisk.

4
Tunggu Hingga READY dan Eject Flashdisk
5–10 menit
Tunggu hingga proses penulisan selesai sepenuhnya tanpa mencabut flashdisk, lalu klik CLOSE dan gunakan fitur Safely Remove Hardware di Windows sebelum mencabut flashdisk.
Verification: Bar status berwarna hijau penuh bertuliskan READY dan di dalam flashdisk terlihat folder boot, casper, serta EFI saat dibuka lewat File Explorer.

Saya ingin ada windows yang tetap berjalan di ssd saya, bagaimana cara saya menerapkan dual boot dengan os yang akan saya pasang ini?

Berbeda dengan Ubuntu Desktop yang menyediakan tombol otomatis "Install alongside Windows", Ubuntu Server menggunakan installer berbasis teks (Subiquity) yang hanya memiliki opsi Custom storage layout untuk skenario dual boot. Memilih opsi bawaan (Use an entire disk) akan menghapus seluruh isi SSD beserta Windows di dalamnya.

Untuk menjaga Windows tetap utuh di SSD dan menyandingkannya dengan Ubuntu Server 26.04.1, ikuti tahapan berikut.

Tahap 1: Persiapan Wajib di Windows (Sebelum Booting USB)
Lakukan pengaturan berikut di dalam Windows agar partisi sistem tidak terkunci saat proses instalasi Ubuntu:

Matikan Fitur Fast Startup Windows:

Buka Control Panel 
→
→ Hardware and Sound 
→
→ Power Options 
→
→ klik Choose what the power buttons do.

Klik Change settings that are currently unavailable, hilangkan centang pada Turn on fast startup, lalu klik Save changes. Fitur ini wajib dimatikan karena Fast Startup meninggalkan status hibernasi pada partisi Windows sehingga bootloader Ubuntu (GRUB) tidak dapat mendeteksinya.

Nonaktifkan Sementara BitLocker / Device Encryption:

Buka Settings 
→
→ Privacy & security 
→
→ Device encryption (atau ketik Manage BitLocker di Start Menu). Jika aktif, matikan sementara atau pastikan kamu sudah menyimpan BitLocker Recovery Key, karena proses pengubahan partisi dapat memicu layar pemulihan BitLocker saat Windows dibuka kembali.

Siapkan Ruang Kosong (Unallocated Space):

Tekan Win + X lalu buka Disk Management.

Jika Windows dan Ubuntu berbagi 1 SSD yang sama: Klik kanan partisi utama Windows (C: atau D:) 
→
→ pilih Shrink Volume 
→
→ masukkan ukuran minimal 80000 hingga 120000 MB (80–120 GB) agar lega menampung image Docker, Pterodactyl, dan Nextcloud 
→
→ klik Shrink. Biarkan ruang baru tersebut berstatus Unallocated (jangan dibuat volume baru atau diformat NTFS).

Jika laptop memiliki SSD (Windows) + HDD 500 GB terpisah: Kamu bisa menyisihkan sedikit ruang Unallocated di SSD (sekitar 40 GB) untuk sistem Ubuntu agar berjalan cepat, lalu menggunakan HDD 500 GB sebagai partisi data /srv (tempat penyimpanan file Nextcloud dan server game), atau memasang seluruh Ubuntu Server langsung di HDD 500 GB jika tidak ingin menyentuh partisi SSD sama sekali.

Tahap 2: Pengaturan Partisi di Installer Ubuntu 26.04.1 Server
Colokkan flashdisk Rufus, restart laptop, masuk ke Boot Menu BIOS, dan pilih flashdisk dengan awalan UEFI. Ikuti pengaturan bahasa, keyboard, dan jaringan kabel LAN hingga tiba di layar Guided storage configuration:

Pilih Mode Manual:

Pindahkan kursor ke Custom storage layout menggunakan tombol panah, tekan Space untuk memilih, lalu pilih Done.

Hubungkan Partisi EFI Windows (Jangan Diformat):

Pada daftar perangkat penyimpanan, cari partisi kecil berformat FAT32 berukuran sekitar 100 MB – 500 MB di dalam SSD Windows (biasanya bernama EFI System Partition pada /dev/nvme0n1p1 atau /dev/sda1).

Pilih partisi tersebut 
→
→ tekan Enter 
→
→ pilih Edit.

Ubah Mount point menjadi /boot/efi, pastikan kotak Format tidak tercentang, lalu pilih Save. (Memformat partisi ini akan menghapus file boot Windows).

Buat Partisi Sistem Ubuntu (/):

Pilih baris free space (Unallocated Space) yang sudah disiapkan di Tahap 1 
→
→ tekan Enter 
→
→ pilih Add GPT Partition.

Biarkan kolom Size kosong jika ingin memakai seluruh sisa ruang tersebut, pilih Format sebagai ext4, atur Mount point ke /, lalu pilih Create.

(Opsional untuk pemilik SSD + HDD 500 GB: Jika tadi hanya mengambil 40 GB di SSD untuk /, pilih ruang kosong di HDD 500 GB, buat partisi ext4, dan atur Mount point ke /srv agar seluruh data Nextcloud dan Pterodactyl otomatis tersimpan di HDD).

Konfirmasi Penyimpanan:

Pastikan SSD (tempat /boot/efi berada) sudah ditandai sebagai perangkat boot di bagian bawah layar, pilih Done, lalu pilih Continue saat muncul jendela konfirmasi penulisan partisi.

Tahap 3: Penyelesaian Instalasi & Verifikasi Menu Dual Boot (GRUB)
Lanjutkan pengisian profil (Your name, server name, username, dan password).

Pada layar SSH Setup, centang Install OpenSSH server, lalu lewati menu Featured Server Snaps (biarkan kosong dan pilih Done).

Tunggu proses instalasi selesai, cabut flashdisk saat diminta, lalu tekan Enter untuk reboot.

Saat laptop menyala kembali, layar akan menampilkan menu GRUB berisi pilihan Ubuntu dan Windows Boot Manager.

Jika setelah reboot laptop langsung masuk ke Ubuntu tanpa menampilkan pilihan Windows di layar GRUB, masuk ke Ubuntu dan jalankan perintah berikut untuk mengaktifkan deteksi OS lain secara otomatis:

Bash
sudo sed -i 's/#GRUB_DISABLE_OS_PROBER=false/GRUB_DISABLE_OS_PROBER=false/' /etc/default/grub
sudo update-grub
Setelah dijalankan, reboot kembali laptop untuk memastikan kedua sistem operasi sudah muncul dan dapat dibuka bergantian. Sebagai catatan operasional, dalam konfigurasi dual boot, seluruh layanan server (Pterodactyl, Nextcloud, dan Playit.gg) hanya akan aktif selama laptop sedang booting ke Ubuntu Server dan otomatis berhenti saat kamu beralih menggunakan Windows.

saya ingin mengatur penyimpanan untuk windows di 150gb dan sisanya untuk server ubuntu pribadiku

Untuk menyisakan kapasitas Windows tepat di angka 150 GB (
150
×
1024
=
153.600
 MB
150×1024=153.600 MB), kamu harus menghitung selisih ruang yang akan dipotong di Disk Management Windows terlebih dahulu sebelum masuk ke installer Ubuntu.

1. Memotong Partisi Windows Menjadi 150 GB
Windows Disk Management tidak menanyakan ukuran akhir partisi C:, melainkan menanyakan berapa MB ruang yang ingin dipotong (amount of space to shrink).

Tekan Win + X lalu pilih Disk Management.

Klik kanan partisi utama Windows (C:) lalu pilih Shrink Volume.

Catat angka pada baris Total size before shrink in MB, lalu kurangi dengan 153600 untuk mendapatkan angka yang harus diketik pada kolom Enter the amount of space to shrink in MB:

Angka Shrink (MB)
=
Total size before shrink in MB
−
153600
Angka Shrink (MB)=Total size before shrink in MB−153600
Klik Shrink dan pastikan muncul blok hitam bertuliskan Unallocated di sebelah kanan partisi C:.

Sebagai acuan cepat, berikut perkiraan angka pemotongan berdasarkan kapasitas umum SSD:

Kapasitas Total SSD	Perkiraan Total size di C:	Angka yang Diketik di Kolom Shrink	Hasil Akhir Windows (C:)	Sisa Unallocated untuk Ubuntu
256 GB	~243.000 MB	89400	~150 GB	~87 GB
512 GB	~487.000 MB	333400	~150 GB	~325 GB
1 TB	~975.000 MB	821400	~150 GB	~802 GB
Solusi Jika Angka Maksimal Shrink Tertahan (Unmovable Files):
Jika kolom Size of available shrink space in MB lebih kecil dari angka target di atas, artinya terdapat file sistem Windows (hiberfil.sys, pagefile.sys, atau System Restore) yang terkunci di bagian ujung SSD. Lakukan langkah berikut lalu ulangi proses Shrink Volume:

Buka Command Prompt (Run as Administrator) dan jalankan powercfg -h off untuk menghapus file hibernasi sekaligus mematikan Fast Startup.

Tekan Win + R, ketik sysdm.cpl, buka tab System Protection 
→
→ pilih C: 
→
→ Configure 
→
→ pilih Disable system protection.

Di jendela yang sama, buka tab Advanced 
→
→ Settings (Performance) 
→
→ tab Advanced 
→
→ Change (Virtual Memory) 
→
→ hilangkan centang otomatis, pilih No paging file pada C:, klik Set, lalu restart laptop.

Setelah partisi C: berhasil dipotong menjadi 150 GB, aktifkan kembali Automatically manage paging file size di menu Virtual Memory agar sistem Windows kembali berjalan normal.

2. Mengalokasikan Sisa Ruang di Installer Ubuntu 26.04.1 Server
Setelah ruang Unallocated terbentuk, booting ke flashdisk Ubuntu 26.04.1 Server hingga tiba di layar Guided storage configuration, lalu terapkan susunan berikut:

Pilih Custom storage layout menggunakan tombol panah dan Space, lalu pilih Done.

Pada daftar partisi SSD, pilih partisi kecil berformat FAT32 (EFI System Partition, sekitar 100–500 MB) 
→
→ pilih Edit 
→
→ ubah Mount point menjadi /boot/efi, pastikan kotak Format tidak tercentang, lalu pilih Save.

Pilih blok free space (seluruh sisa kapasitas SSD di luar 150 GB Windows) 
→
→ pilih Add GPT Partition 
→
→ biarkan kolom Size kosong agar memakai seluruh sisa ruang tersebut, pilih format ext4, atur Mount point ke /, lalu pilih Create.

(Opsional jika HDD 500 GB masih terpasang di laptop): Jika kamu ingin memisahkan penyimpanan file Nextcloud dan server game Pterodactyl ke HDD 500 GB agar sisa ruang SSD murni dipakai sistem Ubuntu dan image Docker, pilih free space pada HDD 500 GB, buat partisi ext4, dan atur Mount point ke /srv.

Pastikan SSD terpilih sebagai perangkat boot di bagian bawah layar, pilih Done, lalu pilih Continue untuk memulai instalasi.

Cara keluar dari instalasi ubuntu bagaimana

Untuk keluar dari layar instalasi Ubuntu Server (Subiquity) dengan aman, kamu bisa menggunakan menu bawaan installer atau pintasan terminal untuk me-restart laptop kembali ke Windows.

⚠️ WARNING: Periksa Tahap Instalasi Terlebih Dahulu

Belum melewati layar konfirmasi partisi (Confirm destructive action): Keluar kapan saja 100% aman. Windows dan SSD kamu belum tersentuh sama sekali.

Sedang dalam proses Installing system: Jangan memaksa mematikan laptop (menahan tombol power), karena memutus proses penulisan partisi atau bootloader di tengah jalan dapat membuat Windows gagal booting. Tunggu hingga proses selesai atau muncul pesan error sebelum me-restart.

Cara 1: Melalui Menu Bantuan Installer (Paling Disarankan)
Tekan tombol Tab (atau Shift + Tab) berulang kali hingga sorotan kursor berpindah ke tombol [ Help ] di sudut kanan atas layar instalasi, lalu tekan Enter.

Verifikasi: Muncul jendela menu kecil berisi opsi bantuan dan shell.

Pilih opsi Enter shell menggunakan tombol panah, lalu tekan Enter.

Verifikasi: Layar berganti menjadi tampilan baris perintah terminal (root@ubuntu-server:/#).

Ketik perintah berikut lalu tekan Enter untuk me-restart laptop secara bersih:

Bash
reboot
Verifikasi: Layar akan mulai menutup layanan instalasi dan meredup untuk memulai ulang sistem.

Segera cabut flashdisk Ubuntu begitu layar laptop mati/hitam sebelum logo merek laptop muncul kembali.

Verifikasi: Laptop langsung masuk kembali ke sistem operasi Windows tanpa memuat ulang installer Ubuntu.

Cara 2: Menggunakan Konsol Cadangan (Jika Layar Installer Macet)
Jika tombol navigasi di layar utama installer tidak merespons:

Tekan kombinasi Ctrl + Alt + F2 (pada beberapa laptop perlu menekan Ctrl + Alt + Fn + F2) untuk berpindah ke layar terminal cadangan (tty2).

Verifikasi: Layar hitam berbasis teks muncul dengan tulisan Ubuntu ... tty2 atau instruksi menekan Enter.

Tekan Enter satu kali untuk mengaktifkan prompt perintah, lalu ketik reboot dan tekan Enter.

Verifikasi: Laptop melakukan restart otomatis; segera cabut flashdisk saat layar mati agar laptop kembali masuk ke Windows.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 2 dari 151
FILE-INI          : part_002_dari_151.md
KATA-GLOBAL       : #4,019 s.d. #8,023 dari 650,101 kata
SHA256-ISI        : e308d06a4c5e
ID-KELUAR         : [BATAS-002]  --> cocokkan dengan ID-MASUK di awal part_003_dari_151.md
BERLANJUT-KE      : part_003_dari_151.md (dimulai di kata global #8,024)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... melakukan restart otomatis; segera cabut flashdisk saat layar mati agar laptop kembali masuk ke Windows."
AWAL-BAGIAN-BARU  : "Saya ingin menggunakan penyimpanan itu, bagaimana caranya Partisi yang sedang kamu sorot pada layar tersebut ..."
=============================================================== -->
