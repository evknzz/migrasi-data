<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 3 dari 151
FILE-INI          : part_003_dari_151.md
KATA-GLOBAL       : #8,024 s.d. #12,024 dari 650,101 kata (4,001 kata)
SHA256-ISI        : e0cbf73fb865
ID-MASUK          : [BATAS-002]  <-- cocokkan dengan ID-KELUAR di akhir part_002_dari_151.md
TERSAMBUNG-DARI   : part_002_dari_151.md (berakhir di kata global #8,023)
AKHIR-BAGIAN-LALU : "... melakukan restart otomatis; segera cabut flashdisk saat layar mati agar laptop kembali masuk ke Windows."
AWAL-BAGIAN-INI   : "Saya ingin menggunakan penyimpanan itu, bagaimana caranya Partisi yang sedang kamu sorot pada layar tersebut ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Saya ingin menggunakan penyimpanan itu, bagaimana caranya

Partisi yang sedang kamu sorot pada layar tersebut (partition 4 berukuran 317.381G) sudah tepat untuk dijadikan sistem Ubuntu Server, sedangkan partition 3 (147.363G) adalah partisi Windows ~150 GB milikmu. Karena partition 4 saat ini masih berstatus formatted as BitLocker, not mounted, kamu harus memformatnya menjadi ext4 dengan mount point /, sekaligus menautkan partition 1 (200.000M) sebagai /boot/efi agar Windows tetap bisa berjalan (dual boot).

⚠️ WARNING: Jangan Salah Memilih atau Memformat Partisi Windows

Biarkan utuh: Jangan sentuh partition 2 (16.000M), partition 3 (147.363G — Windows), dan partition 5 (822.000M — Windows Recovery).

Jangan format partition 1 (200.000M): Partisi ini menyimpan file boot Windows. Ubah bagian Mount saja ke /boot/efi dan biarkan formatnya tetap vfat.

Siapkan BitLocker Recovery Key: Karena partition 3 (Windows) terenkripsi BitLocker, perubahan bootloader ke Ubuntu (GRUB) dapat membuat Windows meminta kode pemulihan BitLocker saat pertama kali dibuka kembali. Pastikan kodenya tersimpan di akun Microsoft milikmu (aka.ms/myrecoverykey).

1
Format dan Mount partition 4 ke /
Mengubah partition 4 (317.381G) menjadi sistem Ubuntu
Pastikan sorotan putih masih berada di baris partition 4 (317.381G), lalu tekan Enter dan pilih Edit. Pada menu pengaturan partisi, ubah kolom Format dari Leave formatted as BitLocker menjadi ext4, ubah kolom Mount menjadi /, lalu arahkan kursor ke Save dan tekan Enter.
Verification: Di bagian atas layar di bawah FILE SYSTEM SUMMARY, muncul baris baru yang menampilkan / berukuran 317.381G dengan format ext4.

2
Mount partition 1 (200.000M) ke /boot/efi
Menghubungkan bootloader tanpa menghapus boot Windows
Gunakan tombol panah atas untuk memindahkan sorotan ke baris partition 1 (200.000M, existing, unused ESP, already formatted as vfat), tekan Enter, lalu pilih Edit. Pastikan kolom Format tetap pada Leave formatted as vfat (jangan dicentang/diubah), ubah kolom Mount menjadi /boot/efi, lalu pilih Save.
Verification: Bagian FILE SYSTEM SUMMARY kini menampilkan dua entri (/ dan /boot/efi), dan peringatan Mount a filesystem at / serta Select a boot disk di kiri atas layar menghilang.

3
Pilih Done dan Konfirmasi Perubahan
Konfirmasi penulisan partisi
Tekan tombol panah bawah berulang kali hingga sorotan berpindah ke tombol [ Done ] di bagian bawah layar (sekarang sudah aktif/berwarna putih), lalu tekan Enter. Saat jendela peringatan Confirm destructive action muncul, pilih Continue dan tekan Enter.
Verification: Layar berpindah ke halaman pengisian profil pengguna (Profile setup untuk mengisi nama, nama server, username, dan password).

Saya tidak ingin menggunakan bitlocker, bagaimana caranya?

Fitur BitLocker (atau Device Encryption pada Windows Home) aktif secara bawaan saat laptop masuk menggunakan akun Microsoft, sehingga partisi Windows (partition 3) maupun ruang kosong hasil pemotongan (partition 4) masih membawa label BitLocker. Untuk menghilangkannya secara permanen, matikan enkripsi tersebut dari dalam sistem operasi Windows. Khusus untuk partition 4 (317.381G), status BitLocker akan otomatis terhapus saat kamu memformatnya menjadi ext4 di installer Ubuntu nanti.

⚠️ WARNING: Waktu Tunggu Dekripsi pada HDD

Jika kamu masih berada di layar instalasi Ubuntu (belum menekan Done dan Continue), keluarlah terlebih dahulu ([ Help ] 
→
→ Enter shell 
→
→ ketik reboot, lalu cabut flashdisk) agar kamu bisa mematikan BitLocker di Windows tanpa perlu mencari kode pemulihan (Recovery Key).

Proses dekripsi partisi Windows (147.363G) pada penyimpanan HDD membutuhkan waktu sekitar 15–45 menit. Jangan memulai ulang laptop ke installer Ubuntu sebelum status dekripsi selesai 100%, karena memutus proses dekripsi di tengah jalan dapat merusak sistem Windows.

1
Matikan Device Encryption melalui Pengaturan Windows
Windows 10 / 11 Home & Pro
Masuk ke Windows, buka menu Settings (tekan tombol Windows + I), pilih Privacy & security (atau Update & Security pada Windows 10), lalu klik Device encryption. Geser tombol Device encryption ke posisi Off dan klik Turn off pada jendela konfirmasi.
Verification: Muncul indikator atau status bahwa proses dekripsi drive sedang berjalan (Decrypting in progress).

2
Matikan Melalui Control Panel BitLocker
Alternatif jika menu di atas tidak muncul
Jika opsi Device encryption tidak tersedia di Settings, buka Start Menu, ketik Manage BitLocker, lalu buka BitLocker Drive Encryption. Pada bagian drive C:, klik Turn off BitLocker lalu konfirmasi Turn off BitLocker sekali lagi.
Verification: Status pada drive C: berubah menjadi BitLocker is decrypting dan ikon gembok pada drive C di File Explorer mulai menghilang atau menampilkan panah proses.

3
Tunggu Hingga Proses Dekripsi Selesai 100%
15–45 menit pada HDD
Biarkan laptop tetap menyala dengan pengisi daya terpasang hingga proses pembukaan enkripsi selesai sepenuhnya dan tidak ada lagi notifikasi dekripsi di bilah tugas (system tray).
Verification: Pada halaman Device encryption tombol sudah berada di posisi Off tanpa keterangan proses berjalan, atau pada Manage BitLocker status drive C: bertuliskan BitLocker off.

Jika kamu ingin memastikan lewat Command Prompt (Run as Administrator) sebelum masuk kembali ke instalasi Ubuntu, jalankan perintah berikut:

DOS
manage-bde -status C:
Pastikan baris Conversion Status menampilkan Fully Decrypted dan Percentage Encrypted bernilai 0.0%. Setelah status tersebut tercapai, colokkan kembali flashdisk Ubuntu Server 26.04.1, lakukan booting ke installer, lalu format partition 4 (317.381G) ke ext4 (/) dan kaitkan partition 1 (200.000M) ke /boot/efi tanpa perlu khawatir akan terkunci BitLocker.

Saya sudah mematikan bitlocker, saya akan lanjut ke tahap selanjutnya yaitu format partisi seperti yang kamu sarankan

Dengan status BitLocker yang sudah dimatikan, kamu bisa langsung menyelesaikan pengaturan partisi pada layar installer Ubuntu 26.04.1 Server dan melanjutkan proses instalasi hingga selesai.

⚠️ WARNING: Pastikan Ketepatan Pemilihan Partisi

Hanya format partition 4 (317.381G) menjadi ext4.

Jangan format partition 1 (200.000M): Cukup atur titik kait (Mount) ke /boot/efi dan biarkan formatnya tetap vfat agar file boot Windows tetap utuh.

Biarkan partition 3 (147.363G) tidak tersentuh karena partisi tersebut berisi sistem Windows milikmu.

1
Format Partisi Ubuntu dan Kaitkan Bootloader
Layar Storage Configuration
Pada daftar partisi hard disk, sorot partition 4 (317.381G), tekan Enter, lalu pilih Edit. Ubah Format menjadi ext4, ubah Mount menjadi /, lalu pilih Save. Selanjutnya, sorot partition 1 (200.000M, vfat), tekan Enter, pilih Edit, biarkan Format pada Leave formatted as vfat, ubah Mount menjadi /boot/efi, lalu pilih Save. Setelah kedua partisi muncul di bagian atas layar, pilih [ Done ] di bagian bawah dan pilih Continue pada jendela konfirmasi.
Verification: Bagian FILE SYSTEM SUMMARY menampilkan / (317.381G, ext4) dan /boot/efi (200.000M, vfat), lalu layar berganti ke halaman Profile setup.

2
Isi Nama Server dan Akun Administrator
Layar Profile Setup
Isi kolom Your name (nama bebas), Your server's name (nama perangkat tanpa spasi, misalnya homeserver), Pick a username (nama login huruf kecil tanpa spasi), serta Choose a password dan konfirmasinya. Gunakan kata sandi yang kuat dan mudah diingat, lalu pilih [ Done ].
Verification: Layar berpindah ke opsi Upgrade to Ubuntu Pro atau langsung menuju SSH Setup.

3
Aktifkan OpenSSH Server dan Lewati Menu Snaps
Layar SSH Setup & Featured Snaps
Jika muncul layar Ubuntu Pro, biarkan pilihan pada Skip for now lalu pilih [ Continue ]. Pada layar SSH Setup, tekan tombol Space untuk mencentang Install OpenSSH server, biarkan opsi impor identitas SSH pada posisi No, lalu pilih [ Done ]. Pada layar Featured Server Snaps, jangan mencentang apa pun (biarkan Docker tidak tercentang agar kita bisa memasang Docker Engine resmi tanpa konflik izin Snap), lalu langsung pilih [ Done ].
Verification: Proses penyalinan dan pemasangan paket sistem berjalan di layar dengan log instalasi hingga muncul tombol [ Reboot Now ] di bagian bawah.

4
Restart Laptop dan Cabut Flashdisk
Penyelesaian & Verifikasi GRUB
Arahkan sorotan ke [ Reboot Now ] dan tekan Enter. Begitu layar meredup atau muncul instruksi mencabut media instalasi, segera cabut flashdisk Ubuntu dari port USB laptop, lalu tekan Enter jika diminta.
Verification: Laptop menyala ulang dan menampilkan layar menu GRUB berisi pilihan Ubuntu serta Windows Boot Manager di bawahnya.

Saya tidak menemukan partition 1 disini, bagaimana

partition 1 sudah berhasil dikonfigurasi dan otomatis berpindah ke bagian bawah layar di bawah judul USED DEVICES. Pada installer Ubuntu Server, setiap partisi yang sudah diberi titik kait (mount point) akan langsung dikeluarkan dari daftar AVAILABLE DEVICES agar tidak diubah dua kali.   
3d43c170-27ec-4ce2-983b-0bcfded64e65

Seluruh susunan partisi pada layar tersebut sudah tepat dan siap dilanjutkan:

FILE SYSTEM SUMMARY sudah menampilkan / (317.381G, new ext4) dan /boot/efi (200.000M, existing vfat).

USED DEVICES sudah mencatat partition 1 (200.000M, terpasang di /boot/efi) dan partition 4 (317.381G, diformat ke ext4 di /).

Partisi Windows (partition 3, 147.363G) di bagian AVAILABLE DEVICES tetap utuh dan sudah terbaca bersih sebagai ntfs tanpa BitLocker.   
3d43c170-27ec-4ce2-983b-0bcfded64e65

Kamu tidak perlu mengubah pengaturan partisi apa pun lagi; ikuti dua langkah berikut untuk melanjutkan instalasi:

Tekan tombol panah bawah berulang kali hingga sorotan berpindah ke tombol [ Done ] di bagian bawah layar, lalu tekan Enter.   
3d43c170-27ec-4ce2-983b-0bcfded64e65

Verifikasi: Muncul jendela peringatan Confirm destructive action di tengah layar.

Pindahkan sorotan ke Continue pada jendela peringatan tersebut, lalu tekan Enter.

Verifikasi: Layar berpindah ke halaman Profile setup untuk mengisi nama, nama server, username, dan password.

Tolong ingat di tiap sesi jika saya tanyakan. passwordnya yaitu "evankece123"

Saya mencatat detail akun server tersebut (username: evankece325, server name: evknz, dan password: evankece123) agar dapat langsung dipakai selama sesi percakapan ini berlangsung. Namun, demi keamanan, kata sandi tidak disimpan secara permanen lintas sesi obrolan baru—pastikan kamu juga mencatatnya di pengelola kata sandi (password manager) atau catatan pribadi di perangkat utamamu.   
9b12fccd-8838-4c8f-8a6f-4973904c049d

Pada layar Profile configuration di foto, seluruh kolom sudah terisi dengan tepat dan jumlah karakter pada kedua baris kata sandi (11 karakter) sudah cocok, sehingga kamu bisa langsung menyelesaikan proses instalasi:   
9b12fccd-8838-4c8f-8a6f-4973904c049d

1
Simpan Konfigurasi Profil
Layar Profile configuration
Tekan tombol Tab atau panah bawah hingga sorotan berpindah ke tombol [ Done ] di bagian bawah layar, lalu tekan Enter.
Verification: Layar berpindah ke halaman Upgrade to Ubuntu Pro atau langsung menuju SSH Setup.

2
Aktifkan OpenSSH Server dan Lewati Snaps
Layar SSH Setup & Featured Snaps
Jika muncul pilihan Ubuntu Pro, biarkan pada Skip for now lalu pilih [ Continue ]. Pada layar SSH Setup, tekan Space untuk mencentang Install OpenSSH server, biarkan opsi impor kunci SSH pada No, lalu pilih [ Done ]. Pada layar Featured Server Snaps, jangan mencentang apa pun (biarkan Docker kosong) dan langsung pilih [ Done ].
Verification: Proses penyalinan dan pemasangan paket sistem mulai berjalan hingga muncul tombol [ Reboot Now ] di bagian bawah layar.

3
Restart Laptop dan Cabut Flashdisk
Penyelesaian Instalasi
Arahkan sorotan ke [ Reboot Now ] lalu tekan Enter. Begitu layar meredup atau muncul pesan melepas media instalasi, segera cabut flashdisk dari port USB laptop, lalu tekan Enter jika diminta.
Verification: Laptop menyala ulang dan menampilkan menu GRUB berisi pilihan Ubuntu serta Windows Boot Manager, lalu masuk ke tampilan login terminal (homeserver login: atau evknz login:).

Saya sudah masuk ke Ubuntu Server, tetapi pilihan Windows tidak muncul di menu GRUB.

Pada Ubuntu Server, pemindai sistem operasi lain (os-prober) belum terpasang dan dinonaktifkan secara bawaan, sehingga GRUB melewati partisi Windows Boot Manager saat menyusun daftar boot.

Jalankan empat langkah berikut di terminal Ubuntu Server (masukkan kata sandi evankece123 saat diminta oleh perintah sudo):

Pasang paket os-prober:
Perbarui daftar repositori dan instal utilitas pendeteksi sistem operasi:

Bash
sudo apt update && sudo apt install -y os-prober
Verifikasi: Terminal menyelesaikan proses instalasi tanpa pesan error dan menampilkan keterangan bahwa os-prober sudah terpasang.

Aktifkan deteksi OS dan pastikan menu GRUB tampil:
Tambahkan pengaturan GRUB_DISABLE_OS_PROBER=false serta atur menu GRUB agar tampil selama 5 detik sebelum masuk ke Ubuntu secara otomatis:

Bash
sudo sed -i '/GRUB_DISABLE_OS_PROBER/d' /etc/default/grub
echo 'GRUB_DISABLE_OS_PROBER=false' | sudo tee -a /etc/default/grub
sudo sed -i 's/^GRUB_TIMEOUT_STYLE=.*/GRUB_TIMEOUT_STYLE=menu/' /etc/default/grub
sudo sed -i 's/^GRUB_TIMEOUT=.*/GRUB_TIMEOUT=5/' /etc/default/grub
Verifikasi: Jalankan grep -E "OS_PROBER|TIMEOUT" /etc/default/grub dan pastikan muncul baris GRUB_DISABLE_OS_PROBER=false, GRUB_TIMEOUT_STYLE=menu, serta GRUB_TIMEOUT=5.

Perbarui konfigurasi GRUB:
Pindai ulang seluruh partisi penyimpanan dan tulis ulang menu boot:

Bash
sudo update-grub
Verifikasi: Di dalam daftar output terminal muncul baris Found Windows Boot Manager on /dev/sda1@/EFI/Microsoft/Boot/bootmgfw.efi sebelum baris done.

Mulai ulang (reboot) laptop:

Bash
sudo reboot
Verifikasi: Saat laptop menyala kembali, layar menu GRUB menampilkan pilihan Ubuntu di baris atas dan Windows Boot Manager di bagian bawah.

Saya sudah menjalankan update-grub, tetapi Windows Boot Manager tetap tidak terdeteksi. Bagaimana solusinya?

Pada instalasi Ubuntu Server yang bersifat minimal, os-prober sering kali gagal mendeteksi Windows karena paket pembaca partisi NTFS (ntfs-3g) belum terpasang atau jalur partisi EFI dilewati saat pemindaian.

Ikuti langkah-langkah berikut di terminal Ubuntu Server untuk memastikan file boot Windows masih utuh dan mendaftarkannya secara permanen ke menu GRUB:

Periksa Keberadaan File Boot Windows dan Output os-prober:
Jalankan perintah berikut untuk memastikan file bootloader Windows (bootmgfw.efi) ada di dalam partisi EFI dan lihat apakah os-prober mengeluarkan pesan tertentu:

Bash
ls -la /boot/efi/EFI/Microsoft/Boot/bootmgfw.efi
sudo os-prober
Verifikasi: Terminal menampilkan detail file /boot/efi/EFI/Microsoft/Boot/bootmgfw.efi beserta ukurannya (sekitar 1,5–2,5 MB), menandakan file boot Windows aman dan tidak terhapus.

Pasang Paket ntfs-3g dan efibootmgr:
Instal pustaka pendukung sistem berkas Windows dan utilitas pembaca NVRAM UEFI, lalu periksa daftar boot bawaan motherboard:

Bash
sudo apt install -y ntfs-3g efibootmgr
sudo efibootmgr
Verifikasi: Output efibootmgr menampilkan entri Windows Boot Manager di daftar BootOrder. Coba jalankan sudo update-grub sekali lagi; jika baris Found Windows Boot Manager langsung muncul, kamu bisa langsung sudo reboot tanpa perlu menjalankan langkah 3.

Tambahkan Entri Windows Secara Manual ke GRUB (Jika os-prober Masih Kosong):
Jika os-prober tetap tidak menampilkan apa pun setelah langkah 2, tambahkan entri chainload langsung ke /etc/grub.d/40_custom menggunakan UUID partisi /boot/efi milikmu:

Bash
EFI_UUID=$(findmnt -no UUID /boot/efi)
cat << EOF | sudo tee -a /etc/grub.d/40_custom

menuentry "Windows Boot Manager" --class windows --class os {
    insmod part_gpt
    insmod fat
    search --no-floppy --fs-uuid --set=root $EFI_UUID
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}
EOF
Verifikasi: Jalankan tail -n 8 /etc/grub.d/40_custom dan pastikan baris search --no-floppy --fs-uuid --set=root sudah terisi kode UUID 8 karakter (contoh: 1A2B-3C4D) dan tidak kosong.

Terapkan Konfigurasi GRUB dan Uji Masuk ke Windows:
Perbarui daftar menu GRUB dan mulai ulang laptop untuk menguji hasilnya:

Bash
sudo update-grub
sudo reboot
Verifikasi: Saat laptop menyala kembali, layar menu GRUB menampilkan pilihan Windows Boot Manager di bagian bawah dan dapat membuka Windows dengan normal. (Sebagai jalur cadangan pada laptop Acer, kamu juga bisa menekan tombol F12 berulang kali saat logo Acer muncul untuk memilih antara Ubuntu dan Windows lewat UEFI Boot Menu).

Berdasarkan tampilan terminal pada foto tersebut, Windows Boot Manager sudah berhasil terdeteksi dan ditambahkan secara otomatis ke menu GRUB melalui baris Found Windows Boot Manager on /dev/sda1@/EFI/Microsoft/Boot/bootmgfw.efi yang diakhiri status done. Kamu tidak perlu menjalankan langkah penambahan entri manual (40_custom) agar menu boot tidak menampilkan dua pilihan Windows yang ganda.   
8eabc96d-6073-4ba4-85cc-00285e540ab8

Jalankan langkah pengujian berikut untuk memastikan menu dual boot tampil saat laptop menyala:

Mulai ulang (reboot) laptop dari terminal:

Bash
sudo reboot
Verifikasi: Setelah logo Acer menghilang, layar menu GRUB tampil dan menampilkan pilihan Ubuntu di bagian atas serta Windows Boot Manager di bagian bawah.

Uji masuk ke Windows dan kembali ke Ubuntu:
Pilih Windows Boot Manager menggunakan tombol panah lalu tekan Enter untuk memastikan Windows terbuka normal tanpa meminta kunci BitLocker. Setelah selesai, lakukan restart dari Windows untuk kembali masuk ke Ubuntu.
Verifikasi: Kedua sistem operasi dapat dibuka bergantian tanpa pesan error pada bootloader. (Catatan: Jika layar GRUB terlewati terlalu cepat setelah logo Acer, tekan dan tahan tombol Shift atau ketuk Esc beberapa kali saat booting untuk memunculkan daftar menu).

Dual boot sudah terpasang. mari kita jalankan proses pertama! apa yang harus saya lakukan untuk menerapkan server game dan server cloud atau penyimpanan pribadi yang sudah kita bahas

Pembangunan server gabungan (Nginx Proxy Manager + Pterodactyl + Nextcloud) dibagi menjadi tiga fase berurutan agar tidak terjadi konflik port maupun izin direktori:

Fase 1 (Sekarang): Menyiapkan fondasi Ubuntu Server 24/7, koneksi kabel LAN, akses SSH dari laptop utama, firewall dasar, dan Docker Engine resmi.

Fase 2: Menjalankan Nginx Proxy Manager, Pterodactyl Panel, dan Nextcloud menggunakan Docker Compose.

Fase 3: Memasang Pterodactyl Wings (mesin server game) serta menghubungkan akses publik menggunakan Playit.gg dan Cloudflare Tunnel (atau Port Forwarding).

Fase 1: Fondasi Sistem 24/7 & Instalasi Docker Engine
Jalankan seluruh perintah berikut di terminal Ubuntu Server (masukkan kata sandi evankece123 saat diminta oleh sudo):

Perbarui Paket Sistem & Matikan Mode Sleep Saat Layar Ditutup
Buat konfigurasi drop-in systemd-logind dan kunci target sleep/hibernate agar server tetap menyala penuh 24/7 meskipun layar laptop ditutup rapat:

Bash
sudo apt update && sudo apt upgrade -y
sudo mkdir -p /etc/systemd/logind.conf.d
cat << 'EOF' | sudo tee /etc/systemd/logind.conf.d/99-server-lid.conf
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
EOF
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
Verifikasi: Jalankan systemctl status sleep.target dan pastikan muncul keterangan Loaded: masked.

Matikan Radio Wi-Fi & Cek Alamat IP Kabel LAN
Pastikan kabel LAN sudah terpasang ke router rumah, lalu matikan modul Wi-Fi agar sistem hanya memakai jalur Ethernet dan periksa IP lokal server:

Bash
sudo rfkill block wifi
ip -br a
Verifikasi: Output ip -br a menampilkan antarmuka kabel (berawalan enp atau eth) dengan status UP beserta alamat IP lokal (contoh: 192.168.1.100). Mulai titik ini, kamu bisa membuka PowerShell/Terminal di laptop utama dan masuk lewat ssh evankece325@<IP-Lokal> agar lebih mudah menyalin perintah.

Aktifkan Firewall Dasar (UFW)
Buka port khusus untuk SSH (22), web/reverse proxy (80, 443, 81), SFTP Pterodactyl (2022), serta port dasar game Minecraft (25565):

Bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 81/tcp
sudo ufw allow 2022/tcp
sudo ufw allow 25565/tcp
sudo ufw allow 25565/udp
sudo ufw --force enable
Verifikasi: Jalankan sudo ufw status dan pastikan status menampilkan Status: active dengan daftar seluruh port di atas berstatus ALLOW.

Instal Docker Engine & Docker Compose Resmi
Pasang repositori resmi Docker agar manajemen container Pterodactyl Wings dan Nextcloud berjalan stabil tanpa kendala izin paket Snap:

Bash
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker evankece325
Verifikasi: Jalankan sudo systemctl is-active docker serta docker compose version; terminal harus menampilkan active dan nomor versi Docker Compose version v2.x.x.

Restart Server untuk Menerapkan Pengaturan Tutup Layar & Grup Docker

Bash
sudo reboot
Verifikasi: Setelah menyala kembali dan masuk ke Ubuntu, tutup layar laptop server dan coba masuk lewat SSH dari laptop utamamu—koneksi SSH harus tetap aktif dan layar laptop tidak masuk mode sleep.

Pesan kesalahan curl: (6) Could not resolve host: download.docker.com pada layar terminal terjadi karena sistem gagal menerjemahkan nama domain (DNS) atau koneksi kabel LAN belum mendapatkan alamat IP dari router setelah modul Wi-Fi dimatikan (rfkill block wifi). Sementara itu, konfigurasi firewall UFW dan pembukaan port (termasuk port Bedrock 19132) di bagian atas layar sudah aktif dan tepat.   
1b70f188-0abc-4846-af1d-ed7b4df216bb

Ikuti langkah-langkah berikut untuk memulihkan DNS/jaringan dan melanjutkan instalasi Docker:

Periksa Status Kabel LAN dan Jalur Internet Dasar
Cek apakah port Ethernet sudah mendapat alamat IP lokal (192.168.x.x) dan uji koneksi langsung ke alamat IP publik tanpa DNS:

Bash
ip -br a
ping -c 3 1.1.1.1
Verifikasi: Perhatikan dua kemungkinan hasil berikut:

Jika antarmuka kabel (enp... atau eth0) berstatus DOWN atau belum memiliki IP: Pastikan kabel LAN terpasang kencang di port laptop serta port LAN router (lampu indikator port menyala), lalu jalankan sudo dhclient -v untuk meminta IP otomatis. (Jika kabel LAN belum tersedia dan ingin memakai Wi-Fi sementara, jalankan sudo rfkill unblock wifi lalu hubungkan ke jaringan melalui sudo nmtui).

Jika ping 1.1.1.1 berhasil (0% packet loss), tetapi curl tadi gagal: Koneksi internet sudah tersambung dan masalahnya murni pada server DNS yang kosong.

Tetapkan Server DNS Publik Secara Permanen
Tambahkan server DNS Cloudflare (1.1.1.1) dan Google (8.8.8.8) ke layanan systemd-resolved agar Ubuntu selalu dapat menerjemahkan domain internet:

Bash
sudo mkdir -p /etc/systemd/resolved.conf.d
cat << 'EOF' | sudo tee /etc/systemd/resolved.conf.d/dns.conf
[Resolve]
DNS=1.1.1.1 8.8.8.8
FallbackDNS=9.9.9.9
EOF
sudo systemctl restart systemd-resolved
Verifikasi: Jalankan ping -c 3 download.docker.com dan pastikan muncul balasan paket (64 bytes from ...) tanpa pesan gagal resolusi nama.

Lanjutkan Instalasi Docker Engine dan Docker Compose
Setelah domain download.docker.com dapat diakses, jalankan kembali proses pemasangan Docker resmi:

Bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker evankece325
Verifikasi: Jalankan sudo systemctl is-active docker dan docker compose version; terminal harus menampilkan active serta versi Docker Compose version v2.x.x.

Mulai Ulang (Reboot) untuk Mengunci Konfigurasi Fase 1

Bash
sudo reboot
Verifikasi: Setelah laptop menyala kembali dan kamu masuk ke Ubuntu (atau terhubung lewat SSH dari laptop utama), jalankan docker ps tanpa sudo—perintah harus berjalan tanpa error izin (permission denied).

Saya ingin memakai wifi saja

Untuk menghubungkan Ubuntu Server 26.04.1 ke Wi-Fi tanpa kabel LAN dan tanpa perlu mengunduh paket tambahan terlebih dahulu, gunakan konfigurasi bawaan Netplan (systemd-networkd).

Ikuti langkah-langkah berikut langsung di terminal laptop server:

Buka Blokir Wi-Fi dan Cek Nama Antarmuka Jaringan
Aktifkan kembali modul Wi-Fi yang sempat diblokir dan lihat nama antarmuka kabel (enp...) serta Wi-Fi (wlp... atau wlan0):

Bash
sudo rfkill unblock wifi
ip -br link
Verifikasi: Catat nama antarmuka berawalan wl (misalnya wlp2s0) dan nama antarmuka berawalan en (misalnya enp1s0).

Buat Konfigurasi Wi-Fi di Netplan
Buat berkas /etc/netplan/99-wifi.yaml. Ganti wlp2s0, enp1s0, NAMA_WIFI_KAMU, dan PASSWORD_WIFI_KAMU sesuai hasil langkah 1 serta data Wi-Fi rumahmu (perhatikan spasi indentasi YAML harus persis seperti di bawah, jangan gunakan tombol Tab):

Bash
cat << 'EOF' | sudo tee /etc/netplan/99-wifi.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp1s0:
      optional: true
  wifis:
    wlp2s0:
      dhcp4: true
      access-points:
        "NAMA_WIFI_KAMU":
          password: "PASSWORD_WIFI_KAMU"
EOF
sudo chmod 600 /etc/netplan/99-wifi.yaml
(Catatan: Baris optional: true pada antarmuka LAN mencegah proses booting tertahan 2 menit saat tidak ada kabel LAN yang terpasang).

Terapkan Konfigurasi dan Uji Koneksi Internet
Jalankan Netplan untuk menyambungkan laptop ke router Wi-Fi dan periksa alamat IP yang didapat:

Bash
sudo netplan apply
sleep 5
ip -br a
ping -c 3 download.docker.com
Verifikasi: Antarmuka wlp2s0 berstatus UP dengan alamat IP lokal (contoh: 192.168.1.x), dan perintah ping mendapatkan balasan (0% packet loss).

Matikan Fitur Hemat Daya Wi-Fi Secara Permanen
Agar koneksi Wi-Fi tidak terputus otomatis saat server idle 24/7, tambahkan aturan udev untuk menonaktifkan power saving setiap kali kartu Wi-Fi aktif:

Bash
echo 'ACTION=="add", SUBSYSTEM=="net", KERNEL=="wl*", RUN+="/usr/sbin/iw dev %k set power_save off"' | sudo tee /etc/udev/rules.d/70-wifi-powersave.rules
sudo iw dev wlp2s0 set power_save off
(Ganti wlp2s0 sesuai nama antarmuka Wi-Fi milikmu).
Verifikasi: Jalankan iw dev wlp2s0 get power_save dan pastikan hasilnya menampilkan Power save: off.

Lanjutkan Instalasi Docker Engine & Reboot
Setelah ping download.docker.com berhasil, jalankan kembali pemasangan Docker resmi yang sempat terhenti:

Bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker evankece325
sudo reboot
Verifikasi: Setelah menyala kembali dan masuk lewat SSH menggunakan IP Wi-Fi baru (ssh evankece325@192.168.1.x), jalankan docker compose version dan pastikan nomor versi Docker Compose tampil tanpa error.

Tidak berhasil

Kegagalan koneksi Wi-Fi pada Ubuntu Server umumnya disebabkan oleh dua hal: paket wpasupplicant belum terpasang (Ubuntu Server tidak memasangnya secara bawaan jika saat instalasi awal tidak memakai Wi-Fi) atau nama antarmuka Wi-Fi / format baris YAML di Netplan tidak sesuai.

Ikuti langkah-langkah berikut di terminal Ubuntu Server untuk mengecek penyebab pastinya dan langsung memperbaikinya:

Periksa Nama Antarmuka Wi-Fi, Status Paket, dan Error Netplan
Jalankan keempat perintah berikut untuk melihat nama kartu Wi-Fi, status blokir perangkat keras, keberadaan wpasupplicant, serta pesan error dari konfigurasi Netplan sebelumnya:

Bash
rfkill list
ip -br link
dpkg -l wpasupplicant
sudo netplan apply
Verifikasi: Catat nama antarmuka berawalan wl (contoh: wlp2s0 atau wlan0) dari hasil ip -br link, pastikan Soft blocked: no, dan perhatikan apakah muncul pesan error YAML atau keterangan no packages found matching wpasupplicant.

Tulis Ulang File Netplan Menggunakan Nama Antarmuka yang Tepat
Hapus file 99-wifi.yaml lama yang bermasalah dan buat ulang hanya dengan antarmuka Wi-Fi milikmu. Ganti NAMA_INTERFACE_WIFI (misalnya wlp2s0), NAMA_WIFI_KAMU, dan PASSWORD_WIFI_KAMU sesuai hasil Langkah 1:

Bash
sudo rm -f /etc/netplan/99-wifi.yaml
cat << 'EOF' | sudo tee /etc/netplan/99-wifi.yaml
network:
  version: 2
  renderer: networkd
  wifis:
    NAMA_INTERFACE_WIFI:
      dhcp4: true
      optional: true
      access-points:
        "NAMA_WIFI_KAMU":
          password: "PASSWORD_WIFI_KAMU"
EOF
sudo chmod 600 /etc/netplan/99-wifi.yaml
sudo netplan apply
Verifikasi: Perintah sudo netplan apply selesai tanpa pesan error berwarna merah, dan perintah ip -br a menampilkan status UP beserta alamat IP 192.168.x.x pada antarmuka Wi-Fi.

Pasang wpasupplicant Jika Wi-Fi Tetap Tidak Mau Tersambung
Jika Langkah 2 tidak memunculkan error tetapi Wi-Fi tetap berstatus DOWN atau tidak mendapat IP (terutama jika dpkg -l wpasupplicant pada Langkah 1 menunjukkan paket belum terpasang), laptop membutuhkan akses internet sementara selama 30 detik untuk mengunduhnya:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 3 dari 151
FILE-INI          : part_003_dari_151.md
KATA-GLOBAL       : #8,024 s.d. #12,024 dari 650,101 kata
SHA256-ISI        : e0cbf73fb865
ID-KELUAR         : [BATAS-003]  --> cocokkan dengan ID-MASUK di awal part_004_dari_151.md
BERLANJUT-KE      : part_004_dari_151.md (dimulai di kata global #12,025)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... 1 menunjukkan paket belum terpasang), laptop membutuhkan akses internet sementara selama 30 detik untuk mengunduhnya:"
AWAL-BAGIAN-BARU  : "Hubungkan ponsel Android/iPhone ke laptop memakai kabel USB dan aktifkan USB Tethering (atau colokkan kabel ..."
=============================================================== -->
