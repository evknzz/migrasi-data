<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 4 dari 151
FILE-INI          : part_004_dari_151.md
KATA-GLOBAL       : #12,025 s.d. #16,026 dari 650,101 kata (4,002 kata)
SHA256-ISI        : b47b36d5a40e
ID-MASUK          : [BATAS-003]  <-- cocokkan dengan ID-KELUAR di akhir part_003_dari_151.md
TERSAMBUNG-DARI   : part_003_dari_151.md (berakhir di kata global #12,024)
AKHIR-BAGIAN-LALU : "... 1 menunjukkan paket belum terpasang), laptop membutuhkan akses internet sementara selama 30 detik untuk mengunduhnya:"
AWAL-BAGIAN-INI   : "Hubungkan ponsel Android/iPhone ke laptop memakai kabel USB dan aktifkan USB Tethering (atau colokkan kabel ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Hubungkan ponsel Android/iPhone ke laptop memakai kabel USB dan aktifkan USB Tethering (atau colokkan kabel LAN dari router sementara).

Jalankan perintah berikut untuk meminta IP sementara dan menginstal wpasupplicant:

Bash
sudo dhclient -v
sudo apt update && sudo apt install -y wpasupplicant
Cabut kabel USB Tethering/LAN, lalu terapkan ulang konfigurasi Wi-Fi:

Bash
sudo netplan apply
sleep 5
ip -br a
ping -c 3 download.docker.com
Verifikasi: Antarmuka Wi-Fi (wl...) langsung berstatus UP dengan alamat IP lokal dan perintah ping membalas dengan 0% packet loss.

Jika masih muncul pesan error di layar terminal, silakan kirimkan foto tampilan error tersebut agar bisa langsung disesuaikan.

Tolong buatkan solusi masalah internet pada sistemku ini dari awal. saya di kos dan tidak bisa memakai kabel lan, harus memakai wifi. tolong berikan langkah apa yang harus saya lakukan

Pada Ubuntu Server, paket penghubung Wi-Fi (wpasupplicant) tidak terpasang secara bawaan jika saat instalasi awal kamu tidak menyambungkan Wi-Fi. Akibatnya, konfigurasi Netplan tidak bisa terhubung ke router Wi-Fi kos dan sistem membutuhkan koneksi internet sementara selama satu menit untuk mengunduh paket tersebut.

Tahap 1: Bersihkan Pengaturan Lama & Buka Blokir Wi-Fi
Jalankan perintah berikut di terminal Ubuntu Server (masukkan kata sandi evankece123 jika diminta):

Aktifkan kembali modul Wi-Fi dan hapus konfigurasi Netplan sebelumnya:

Bash
sudo rfkill unblock wifi
sudo rm -f /etc/netplan/99-wifi.yaml
Verifikasi: Jalankan rfkill list dan pastikan bagian Wireless LAN menampilkan Soft blocked: no serta Hard blocked: no.

Catat nama antarmuka (interface) Wi-Fi laptopmu:

Bash
ip -br link
Verifikasi: Lihat nama perangkat yang berawalan wl (umumnya wlp2s0 atau wlan0) dan catat nama persisnya untuk dipakai pada Tahap 3.

Tahap 2: Beri Internet Sementara via USB Tethering HP
Karena kabel LAN tidak tersedia di kos, gunakan kabel charger HP untuk membagikan internet sementara agar Ubuntu bisa mengunduh wpasupplicant:

Hubungkan HP ke laptop server menggunakan kabel data USB:
Aktifkan fitur USB Tethering (Penambatan USB) di pengaturan HP Android atau Personal Hotspot (via USB) di iPhone.
Verifikasi: Jalankan ip -br link di terminal Ubuntu; akan muncul satu antarmuka jaringan baru berawalan enx... atau usb0.

Minta alamat IP otomatis dari HP dan instal wpasupplicant:

Bash
sudo dhclient -v
sudo apt update && sudo apt install -y wpasupplicant wireless-tools
Verifikasi: Proses instalasi berjalan hingga selesai tanpa pesan error, lalu cabut kabel USB dari HP setelah selesai.

Tahap 3: Hubungkan Ubuntu Server ke Wi-Fi Kos Secara Permanen
Buat konfigurasi Wi-Fi di Netplan:
Ganti wlp2s0 dengan nama antarmuka Wi-Fi dari Tahap 1, lalu ganti NAMA_WIFI_KOS dan PASSWORD_WIFI_KOS sesuai Wi-Fi kosmu (perhatikan spasi indentasi harus persis seperti contoh):

Bash
cat << 'EOF' | sudo tee /etc/netplan/99-wifi.yaml
network:
  version: 2
  renderer: networkd
  wifis:
    wlp2s0:
      dhcp4: true
      optional: true
      access-points:
        "NAMA_WIFI_KOS":
          password: "PASSWORD_WIFI_KOS"
EOF
sudo chmod 600 /etc/netplan/99-wifi.yaml
Verifikasi: Jalankan cat /etc/netplan/99-wifi.yaml untuk memastikan nama SSID, kata sandi, dan nama antarmuka Wi-Fi sudah tertulis dengan benar tanpa salah ketik.

Terapkan konfigurasi dan uji koneksi internet:

Bash
sudo netplan apply
sleep 5
ip -br a
ping -c 4 1.1.1.1
Verifikasi: Antarmuka Wi-Fi (wlp2s0) menampilkan status UP beserta alamat IP lokal (contoh: 192.168.1.x), dan perintah ping membalas dengan 0% packet loss.

Pastikan resolusi domain (DNS) berfungsi normal:

Bash
ping -c 3 download.docker.com
Verifikasi: Terminal menampilkan balasan paket dari server Docker (64 bytes from ...) tanpa pesan Could not resolve host.

Tahap 4: Kunci Koneksi Wi-Fi Agar Stabil 24/7 di Kos
Agar koneksi Wi-Fi tidak terputus otomatis saat laptop idle atau layar ditutup, terapkan dua pengaturan permanen berikut:

Matikan fitur hemat daya (power saving) kartu Wi-Fi:
Ganti wlp2s0 sesuai nama antarmuka Wi-Fi milikmu:

Bash
echo 'ACTION=="add", SUBSYSTEM=="net", KERNEL=="wl*", RUN+="/usr/sbin/iw dev %k set power_save off"' | sudo tee /etc/udev/rules.d/70-wifi-powersave.rules
sudo iw dev wlp2s0 set power_save off
Verifikasi: Jalankan iw dev wlp2s0 get power_save dan pastikan hasilnya menampilkan Power save: off.

Mulai ulang (reboot) laptop untuk menguji koneksi otomatis saat booting:

Bash
sudo reboot
Verifikasi: Setelah menyala kembali dan login sebagai evankece325, jalankan ip -br a—Wi-Fi harus otomatis tersambung dan mendapatkan alamat IP tanpa perlu perintah manual lagi.

Perintah rfkill gagal karena paket tersebut memang tidak terpasang secara bawaan di Ubuntu 26.04 Server, dan instalasinya gagal (Temporary failure resolving 'archive.ubuntu.com') karena laptop belum tersambung ke internet sementara dari HP. Karena rfkill tidak terpasang, modul Wi-Fi tidak terblokir oleh sistem sehingga kamu tidak perlu menginstal rfkill.   
33282581-abd3-4d03-b6ac-8dc0e23f1379.jpg

Ikuti lima langkah berikut untuk menarik internet sementara dari HP menggunakan layanan bawaan Ubuntu, memasang penghubung Wi-Fi (wpasupplicant), lalu menyambungkannya ke Wi-Fi kos:

Aktifkan USB Tethering dari HP dan Cek Nama Antarmuka
Hubungkan HP ke laptop server menggunakan kabel data USB, aktifkan USB Tethering (Penambatan USB) di pengaturan HP, lalu jalankan perintah berikut di terminal (masukkan sandi evankece123 jika diminta):

Bash
ip -br link
Verifikasi: Pastikan muncul antarmuka baru dari HP (berawalan enx atau usb0) dan catat nama antarmuka Wi-Fi laptop yang berawalan wl (misalnya wlp2s0). (Jika antarmuka wl tidak muncul sama sekali, tekan tombol Fn + F3 pada keyboard laptop Acer untuk menyalakan radio Wi-Fi).   
33282581-abd3-4d03-b6ac-8dc0e23f1379.jpg

Tarik Koneksi Internet Sementara dari HP
Gunakan layanan jaringan bawaan (netplan) agar Ubuntu langsung meminta alamat IP dari HP tanpa perlu aplikasi tambahan:

Bash
cat << 'EOF' | sudo tee /etc/netplan/98-usb.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    usb-hp1:
      match:
        name: "enx*"
      dhcp4: true
      optional: true
    usb-hp2:
      match:
        name: "usb*"
      dhcp4: true
      optional: true
EOF
sudo chmod 600 /etc/netplan/98-usb.yaml
sudo netplan apply
sleep 4
ping -c 3 1.1.1.1
Verifikasi: Perintah ping menampilkan balasan paket (64 bytes from 1.1.1.1) dengan 0% packet loss, menandakan internet dari HP sudah masuk ke server.

Pasang Paket Penghubung Wi-Fi (wpasupplicant)
Unduh paket autentikasi Wi-Fi agar Ubuntu dapat terhubung ke router Wi-Fi kos:

Bash
sudo apt update && sudo apt install -y wpasupplicant wireless-tools
Verifikasi: Proses instalasi berjalan hingga selesai dan kembali ke baris perintah evankece325@evknz:~$ tanpa pesan error Temporary failure resolving.   
33282581-abd3-4d03-b6ac-8dc0e23f1379.jpg

Hubungkan ke Wi-Fi Kos dan Cabut Kabel HP
Hapus konfigurasi USB sementara dan buat file konfigurasi Wi-Fi permanen. Ganti wlp2s0, NAMA_WIFI_KOS, dan PASSWORD_WIFI_KOS sesuai antarmuka Langkah 1 serta data Wi-Fi kosmu:

Bash
sudo rm -f /etc/netplan/98-usb.yaml /etc/netplan/99-wifi.yaml
cat << 'EOF' | sudo tee /etc/netplan/99-wifi.yaml
network:
  version: 2
  renderer: networkd
  wifis:
    wlp2s0:
      dhcp4: true
      optional: true
      access-points:
        "NAMA_WIFI_KOS":
          password: "PASSWORD_WIFI_KOS"
EOF
sudo chmod 600 /etc/netplan/99-wifi.yaml
Setelah file tersimpan, cabut kabel USB HP dari laptop, lalu terapkan konfigurasi Wi-Fi:

Bash
sudo netplan apply
sleep 5
ip -br a
ping -c 3 download.docker.com
Verifikasi: Antarmuka Wi-Fi (wlp2s0) menampilkan status UP beserta alamat IP lokal (192.168.x.x), dan perintah ping download.docker.com berhasil dengan 0% packet loss.

Matikan Fitur Hemat Daya Wi-Fi
Nonaktifkan mode hemat daya kartu Wi-Fi agar koneksi ke router kos tidak terputus saat laptop idle 24/7 (ganti wlp2s0 sesuai nama antarmuka Wi-Fi milikmu):

Bash
echo 'ACTION=="add", SUBSYSTEM=="net", KERNEL=="wl*", RUN+="/usr/sbin/iw dev %k set power_save off"' | sudo tee /etc/udev/rules.d/70-wifi-powersave.rules
sudo iw dev wlp2s0 set power_save off
iw dev wlp2s0 get power_save
Verifikasi: Output baris terakhir menampilkan Power save: off.

Disini saya sedang berada di lab komputer yang ada kabel lan nya. tapi sepertinya internet eror

Dari tampilan ip -br link di layar, kabel LAN pada port enp2s0 sudah terdeteksi terhubung secara fisik (UP dan LOWER_UP), tetapi Ubuntu belum meminta alamat IP otomatis (DHCP) dari jaringan lab karena konfigurasi Netplan untuk port LAN belum aktif. Sementara itu, kartu Wi-Fi laptopmu terdeteksi dengan nama wlp3s0.   
e51343da-0531-4c8c-a6d3-531304d07a0a

Ikuti empat langkah berikut untuk mengaktifkan internet lewat kabel LAN lab sekarang, sekaligus memasang paket Wi-Fi agar nanti saat pulang ke kos bisa langsung terhubung tanpa perlu tethering HP:

Aktifkan DHCP pada Port LAN (enp2s0) dan Uji Koneksi Dasar
Buat konfigurasi Netplan untuk enp2s0, terapkan pengaturannya, lalu periksa alamat IP yang didapat dari router lab (masukkan kata sandi evankece123 jika diminta):

Bash
cat << 'EOF' | sudo tee /etc/netplan/90-lan.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      dhcp4: true
      optional: true
EOF
sudo chmod 600 /etc/netplan/90-lan.yaml
sudo netplan apply
sleep 4
ip -br a
ping -c 3 1.1.1.1
Verifikasi: Baris enp2s0 pada output ip -br a menampilkan alamat IP lokal (contoh: 192.168.x.x atau 10.x.x.x), dan ping 1.1.1.1 membalas dengan 0% packet loss.

Perbaiki DNS Jika ping 1.1.1.1 Berhasil Tetapi Domain Masih Gagal
Jika ping 1.1.1.1 berhasil namun apt update masih menampilkan Temporary failure resolving, artinya jaringan lab tidak memberikan server DNS otomatis. Tetapkan DNS publik secara manual:

Bash
sudo mkdir -p /etc/systemd/resolved.conf.d
cat << 'EOF' | sudo tee /etc/systemd/resolved.conf.d/dns.conf
[Resolve]
DNS=1.1.1.1 8.8.8.8
FallbackDNS=9.9.9.9
EOF
sudo systemctl restart systemd-resolved
ping -c 3 archive.ubuntu.com
Verifikasi: Perintah ping archive.ubuntu.com menerima balasan paket (64 bytes from ...) tanpa pesan gagal resolusi nama.

Gunakan IP Statis Jika Jaringan Lab Mematikan DHCP
Jika pada Langkah 1 kolom IP di samping enp2s0 tetap kosong setelah sudo netplan apply, berarti komputer di lab menggunakan IP statis. Cek pengaturan jaringan salah satu PC Windows di lab (buka CMD lalu ketik ipconfig /all), catat Subnet/Prefix, Default Gateway, dan DNS Servers, lalu masukkan ke konfigurasi berikut dengan mengganti angka terakhir IPv4 agar tidak bentrok dengan PC lain:

Bash
cat << 'EOF' | sudo tee /etc/netplan/90-lan.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      optional: true
      addresses:
        - 192.168.1.245/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
EOF
sudo netplan apply
ping -c 3 archive.ubuntu.com
(Sesuaikan 192.168.1.245/24 dan 192.168.1.1 dengan segmen IP dan Gateway jaringan lab).
Verifikasi: ping archive.ubuntu.com berhasil mendapatkan balasan paket dengan 0% packet loss.

Pasang Paket Penghubung Wi-Fi (wpasupplicant) Selama Masih di Lab
Begitu internet kabel LAN di lab berjalan normal, langsung unduh paket Wi-Fi agar kartu wlp3s0 siap digunakan saat kamu kembali ke kos nanti:

Bash
sudo apt update && sudo apt install -y wpasupplicant wireless-tools
Verifikasi: Proses instalasi selesai tanpa pesan error dan kembali ke baris perintah evankece325@evknz:~$.

Bisakah kita menggunakan hal lain selain cat? aku ingin file editor berbasis gui

Karena Ubuntu Server tidak memasang antarmuka desktop grafis (desktop environment) agar seluruh kapasitas RAM tetap lega untuk server game dan Nextcloud, editor jendela seperti Notepad atau Gedit memang tidak tersedia di layar server.

Sebagai pengganti perintah cat, kamu bisa menggunakan dua solusi yang jauh lebih praktis dan visual:

Langsung di layar laptop server sekarang (tanpa perlu internet): nano
nano adalah editor teks interaktif bawaan Ubuntu yang cara kerjanya mirip Notepad—kamu bisa menggerakkan kursor memakai tombol panah, mengetik atau menghapus teks secara langsung, serta melihat daftar tombol pintas di bagian bawah layar.

Dari laptop utamamu setelah internet menyala (GUI penuh): VS Code (Remote - SSH) atau WinSCP
Begitu server mendapatkan alamat IP dari jaringan lab atau Wi-Fi kos, kamu tidak perlu mengetik langsung di laptop server lagi. Kamu bisa membuka seluruh folder dan file konfigurasi Ubuntu Server dari laptop utamamu menggunakan tampilan GUI penuh (mendukung mouse, drag-and-drop, serta copy-paste).

Cara 1: Mengatur Koneksi LAN Lab Menggunakan nano (Sekarang)
Ikuti langkah berikut di terminal Ubuntu Server (masukkan kata sandi evankece123 jika diminta):

Buka file konfigurasi jaringan baru dengan nano:

Bash
sudo nano /etc/netplan/90-lan.yaml
Verifikasi: Layar terminal berubah menjadi lembar kerja kosong nano dengan nama file /etc/netplan/90-lan.yaml di baris paling atas dan daftar tombol pintas (^O Write Out, ^X Exit) di bagian bawah.

Ketik konfigurasi DHCP berikut di dalam lembar nano:
(Penting: Gunakan tombol Spasi sebanyak 2 spasi untuk setiap tingkatan menjorok ke dalam, jangan gunakan tombol Tab karena format YAML akan menolak karakter Tab).

YAML
Verifikasi: Pastikan penulisan dan jumlah spasi di setiap baris sudah persis sama seperti contoh di atas.

Simpan file dan keluar dari nano:

Tekan Ctrl + O (huruf O) untuk menyimpan (Write Out).

Tekan Enter untuk mengonfirmasi nama file /etc/netplan/90-lan.yaml.

Tekan Ctrl + X untuk keluar kembali ke terminal.

Verifikasi: Kamu kembali ke baris perintah evankece325@evknz:~$ tanpa ada pesan peringatan file belum tersimpan.

Kunci izin file, terapkan pengaturan, dan cek internet:

Bash
sudo chmod 600 /etc/netplan/90-lan.yaml
sudo netplan apply
sleep 4
ip -br a
ping -c 3 1.1.1.1
Verifikasi: Baris enp2s0 menampilkan alamat IP lokal (contoh: 192.168.x.x atau 10.x.x.x) dan perintah ping membalas dengan 0% packet loss.

Cara 2: Mengedit File Server dengan GUI Penuh Setelah Internet Menyala
Setelah langkah di atas berhasil dan server mendapatkan alamat IP lokal (misalnya 192.168.1.50), kamu bisa mengedit file server dengan tampilan GUI penuh dari laptop utamamu (Windows atau Linux Mint):

Menggunakan Visual Studio Code (Paling Direkomendasikan):

Buka VS Code di laptop utamamu dan pasang ekstensi resmi Remote - SSH (oleh Microsoft).

Klik ikon hijau/biru di pojok kiri bawah VS Code 
→
→ pilih Connect to Host... 
→
→ ketik evankece325@<IP-Server> 
→
→ masukkan sandi evankece123.

Klik menu Open Folder, buka /etc/netplan atau direktori proyek Docker nanti, dan kamu bisa mengedit file layaknya mengedit kode lokal di Windows.

Menggunakan WinSCP (Khusus Windows, mirip Windows Explorer):

Buka aplikasi WinSCP, masukkan Host name (<IP-Server>), User name (evankece325), dan Password (evankece123), lalu klik Login.

Klik dua kali file mana pun di panel kanan (server) untuk membukanya langsung di Notepad atau VS Code Windows.

Cara rename file gimana?

Untuk mengganti nama (rename) file di terminal Ubuntu Server, gunakan perintah mv (move).

1. Lewat Terminal Ubuntu (Perintah mv)
Format dasarnya adalah mv nama_file_lama nama_file_baru. Tambahkan sudo di depannya jika file berada di dalam folder sistem seperti /etc/netplan/.

Jika berada di dalam folder yang sama:

Bash
sudo mv file_lama.yaml file_baru.yaml
Langsung menyertakan alamat folder lengkap (dari mana saja):

Bash
sudo mv /etc/netplan/file_lama.yaml /etc/netplan/file_baru.yaml
Verifikasi: Jalankan ls -la /etc/netplan/ (atau ls di folder saat ini) dan pastikan nama file lama sudah berganti menjadi nama file baru.

2. Saat Sedang Mengedit di nano (Save As)
Jika file sedang terbuka di dalam editor nano dan kamu ingin menyimpannya dengan nama baru:

Tekan Ctrl + O untuk membuka baris penyimpanan nama file di bagian bawah layar.

Hapus nama file lama menggunakan tombol Backspace, lalu ketik nama file baru.

Tekan Enter (dan tekan Y jika muncul konfirmasi Save file under DIFFERENT NAME?).

Verifikasi: Baris paling atas nano berubah menampilkan nama file yang baru. (Catatan: Cara ini membuat salinan baru sehingga file lama tetap ada; hapus file lama dengan perintah sudo rm nama_file_lama jika tidak terpakai).

3. Lewat Tampilan GUI (VS Code / WinSCP)
Jika kamu sudah terhubung dari laptop utama menggunakan VS Code (Remote - SSH) atau WinSCP, cukup klik kanan pada file di panel daftar file di sebelah kiri/kanan, pilih Rename (atau tekan tombol F2), ketik nama baru, lalu tekan Enter.

Pesan kesalahan Invalid YAML: inconsistent indentation pada baris ke-4 (ethernets:) terjadi karena jumlah spasi di dalam file /etc/netplan/90-lan.yaml tidak sejajar atau tercampur karakter Tab, sementara sisa file 99-wifi.yaml dari percobaan sebelumnya juga masih tersimpan di folder tersebut.   
ba89fc24-b349-4f63-8de1-b8c80cd07bea.jpg

Ikuti langkah-langkah berikut untuk membersihkan file sisa tersebut dan merapikan susunan spasi konfigurasi LAN:

Hapus file 99-wifi.yaml sementara agar tidak memicu konflik:

Bash
sudo rm -f /etc/netplan/99-wifi.yaml
Verifikasi: Jalankan ls /etc/netplan/ dan pastikan hanya tersisa 00-installer-config.yaml dan 90-lan.yaml.

Perbaiki susunan spasi di /etc/netplan/90-lan.yaml menggunakan nano:
Buka kembali file tersebut:

Bash
sudo nano /etc/netplan/90-lan.yaml
Hapus seluruh isi lama di dalam layar nano, lalu ketik ulang persis seperti format berikut menggunakan tombol Spasi (jangan menekan tombol Tab dan pastikan tidak ada spasi tambahan di ujung kanan baris):

YAML
Baris 1 (network:): 0 spasi di depan.

Baris 2–4 (version:, renderer:, ethernets:): tepat 2 spasi di depan.

Baris 5 (enp2s0:): tepat 4 spasi di depan.

Baris 6–7 (dhcp4:, optional:): tepat 6 spasi di depan.

Simpan file dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah terminal tanpa peringatan file belum tersimpan.

Terapkan konfigurasi Netplan dan uji koneksi internet LAN:

Bash
sudo netplan apply
sleep 4
ip -br a
ping -c 3 1.1.1.1
Verifikasi: Perintah sudo netplan apply selesai tanpa pesan Invalid YAML, baris enp2s0 menampilkan alamat IP lokal (contoh: 192.168.x.x atau 10.x.x.x), dan ping 1.1.1.1 membalas dengan 0% packet loss.

Pasang paket penghubung Wi-Fi (wpasupplicant) selagi internet LAN aktif:

Bash
sudo apt update && sudo apt install -y wpasupplicant wireless-tools
Verifikasi: Proses pemasangan selesai hingga kembali ke prompt terminal tanpa pesan Temporary failure resolving.

Koneksi internet kabel LAN lab sudah berjalan normal (terlihat dari apt update yang berhasil mengunduh daftar paket), tetapi instalasi gagal karena paket lama wireless-tools sudah dihapus pada Ubuntu 26.04 (resolute) dan digantikan oleh paket iw. Akibatnya, apt membatalkan proses sebelum sempat memasang wpasupplicant.   
8ba62547-4595-4c2d-b4eb-5d347c319569.jpg

Mumpung laptop masih terhubung dengan internet LAN lab yang stabil, selesaikan pemasangan paket Wi-Fi, Docker Engine, serta pengaturan server 24/7 sekaligus agar kamu tidak perlu mengunduh file besar lagi saat kembali ke kos:

Pasang Paket Penghubung Wi-Fi (wpasupplicant dan iw)
Jalankan perintah berikut tanpa menyertakan wireless-tools (masukkan kata sandi evankece123 jika diminta):

Bash
sudo apt install -y wpasupplicant iw
Verifikasi: Proses instalasi berjalan hingga selesai dan kembali ke baris perintah evankece325@evknz:~$ tanpa pesan error berwarna merah.

Pasang Docker Engine dan Docker Compose Resmi
Tambahkan kunci keamanan serta repositori resmi Docker untuk Ubuntu 26.04 (resolute), lalu instal Docker beserta plugin Compose:

Bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu resolute stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update && sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker evankece325
Verifikasi: Jalankan sudo systemctl is-active docker dan docker compose version; terminal menampilkan active serta nomor versi Docker Compose version v2.x.x.

Matikan Mode Sleep Saat Layar Ditutup & Hemat Daya Wi-Fi
Buat aturan agar laptop tetap menyala 24/7 meskipun layar ditutup, serta matikan fitur hemat daya pada kartu Wi-Fi (wlp3s0):

Bash
sudo mkdir -p /etc/systemd/logind.conf.d
sudo nano /etc/systemd/logind.conf.d/99-server-lid.conf
Ketik 4 baris berikut di dalam nano, lalu tekan Ctrl + O, Enter, dan Ctrl + X:

Ini, TOML
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
Kemudian kunci target sleep dan tambahkan aturan nonaktif power saving Wi-Fi:

Bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
echo 'ACTION=="add", SUBSYSTEM=="net", KERNEL=="wl*", RUN+="/usr/sbin/iw dev %k set power_save off"' | sudo tee /etc/udev/rules.d/70-wifi-powersave.rules
Verifikasi: Jalankan systemctl status sleep.target dan pastikan muncul keterangan Loaded: masked.

Siapkan Konfigurasi Wi-Fi Kos untuk Kartu wlp3s0
Buat file konfigurasi Wi-Fi menggunakan nano agar laptop otomatis terhubung begitu dinyalakan di kos nanti:

Bash
sudo nano /etc/netplan/99-wifi.yaml
Ketik susunan berikut menggunakan tombol Spasi (2 spasi per tingkat, jangan gunakan tombol Tab), ganti NAMA_WIFI_KOS dan PASSWORD_WIFI_KOS sesuai Wi-Fi kosmu, lalu simpan dengan Ctrl + O, Enter, dan Ctrl + X:

YAML
Kunci izin akses file tersebut:

Bash
sudo chmod 600 /etc/netplan/99-wifi.yaml
Verifikasi: Saat kamu tiba di kos dan menyalakan laptop (atau menjalankan sudo netplan apply), jalankan ip -br a dan pastikan wlp3s0 berstatus UP dengan alamat IP lokal 192.168.x.x.

Mengapa muncul seperti itu

Tanda > di bagian bawah layar muncul karena tanda petik tunggal penutup (') terlewat saat mengetik tepat setelah tulisan off" dan sebelum tanda pipa (|). Karena tanda petik pembuka ('ACTION==...) belum ditutup, terminal menganggap perintahmu masih berlanjut ke baris berikutnya dan menunggu ketikan lanjutan.   
d2426237-9724-46f1-96f3-8a1b7470cbdb

(Sebagai catatan, baris perintah sudo systemctl mask ... di atasnya yang tidak memunculkan pesan apa pun adalah normal karena mode sleep sudah terkunci sejak perintah sebelumnya).

Agar tidak rawan salah ketik tanda petik di baris perintah panjang, batalkan perintah yang menggantung tersebut dan tulis isinya lewat editor nano:

Batalkan perintah yang sedang menunggu (>):
Tekan tombol Ctrl + C pada keyboard satu kali.
Verifikasi: Tanda > menghilang dan layar kembali menampilkan baris perintah normal evankece325@evknz:~$.

Buka file aturan Wi-Fi menggunakan nano:

Bash
sudo nano /etc/udev/rules.d/70-wifi-powersave.rules
Verifikasi: Layar berganti menjadi lembar kosong editor nano dengan judul /etc/udev/rules.d/70-wifi-powersave.rules di bagian paling atas.

Ketik aturan nonaktif power saving dan simpan:
Ketik satu baris berikut di dalam layar nano (tidak perlu memakai tanda petik tunggal di awal dan akhir):

Ini, TOML
ACTION=="add", SUBSYSTEM=="net", KERNEL=="wl*", RUN+="/usr/sbin/iw dev %k set power_save off"
Simpan file dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X.
Verifikasi: Kamu kembali ke baris perintah evankece325@evknz:~$ tanpa ada peringatan file belum tersimpan.

Periksa hasil tulisan di dalam file:

Bash
cat /etc/udev/rules.d/70-wifi-powersave.rules
Verifikasi: Terminal menampilkan persis satu baris lengkap ACTION=="add", SUBSYSTEM=="net", KERNEL=="wl*", RUN+="/usr/sbin/iw dev %k set power_save off" tanpa ada huruf yang terpotong.

Terdapat dua kesalahan penulisan pada baris ke-4 berkas /etc/netplan/99-wifi.yaml yang memicu galat Invalid YAML: inconsistent indentation:

Kurang huruf s: Baris tersebut ditulis wifi:, padahal Netplan mewajibkan kata kunci wifis:.

Spasi tidak sejajar: Baris wifi: menjorok sejauh 6 spasi sehingga tidak sejajar dengan version: dan renderer: di atasnya yang menggunakan 2 spasi.


c4b941b4-81e4-4927-a7e1-50b37cc87ffb
Ikuti langkah berikut untuk memperbaiki susunan berkas tersebut dan mengaktifkan koneksi Wi-Fi:

Buka kembali berkas konfigurasi Wi-Fi dengan nano:

Bash
sudo nano /etc/netplan/99-wifi.yaml
Verifikasi: Layar editor nano terbuka dan menampilkan isi konfigurasi /etc/netplan/99-wifi.yaml.

Hapus seluruh isi lama dan tulis ulang dengan susunan spasi yang tepat:
Pastikan menggunakan tombol Spasi (bukan tombol Tab) dan hilangkan spasi sebelum tanda titik dua pada "MHS_PNM"::

YAML
0 spasi: network:

2 spasi: version: 2, renderer: networkd, dan wifis:

4 spasi: wlp3s0:

6 spasi: dhcp4: true, optional: true, dan access-points:

8 spasi: "MHS_PNM":

10 spasi: password: "sustainability"

Simpan berkas dengan menekan Ctrl + O, tekan Enter, lalu keluar dengan menekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah evankece325@evknz:~$ tanpa pesan peringatan.

Terapkan konfigurasi Netplan dan uji koneksi jaringan:

Bash
sudo netplan apply
sleep 5
ip -br a
ping -c 3 1.1.1.1
Verifikasi: Perintah sudo netplan apply selesai tanpa pesan galat, baris wlp3s0 menampilkan status UP beserta alamat IP lokal, dan ping 1.1.1.1 membalas dengan 0% packet loss.

Galat /etc/netplan/99-wifi.yaml:4:8: Invalid YAML: inconsistent indentation: wifis: muncul karena baris wifis: menjorok sejauh 7 spasi (kolom ke-8, sejajar dengan tanda : pada network:), padahal seharusnya sejajar dengan version: dan renderer: menggunakan 2 spasi. Selain itu, baris "MHS_PNM": di bagian bawah juga masih sejajar dengan access-points: dan harus digeser 2 spasi lebih menjorok ke dalam.   
3ff9bbfd-c32f-4953-b7af-fbba43809fa0
+ 2

Ikuti langkah-langkah berikut untuk merapikan susunan baris tersebut di nano dan menyambungkan Wi-Fi:

Buka kembali berkas konfigurasi Wi-Fi di nano:

Bash
sudo nano /etc/netplan/99-wifi.yaml
Verifikasi: Editor nano terbuka dan menampilkan isi berkas /etc/netplan/99-wifi.yaml.

Rapikan posisi setiap baris menggunakan tombol Spasi:
Pastikan tidak ada karakter Tab (hapus spasi di depan baris bermasalah lalu tekan tombol Spasi ulang). Gunakan patokan huruf di atasnya agar posisi menjoroknya akurat:

YAML
network: — mentok kiri (0 spasi).

version: 2, renderer: networkd, dan wifis: — huruf depan (v, r, w) tepat di bawah huruf t pada network: (2 spasi).

wlp3s0: — huruf w tepat di bawah huruf f pada wifis: (4 spasi).

dhcp4: true, optional: true, dan access-points: — huruf depan (d, o, a) tepat di bawah huruf p pada wlp3s0: (6 spasi).

"MHS_PNM": — tanda kutip " tepat di bawah huruf c kedua pada access-points: (8 spasi).

password: "sustainability" — huruf p tepat di bawah huruf H pada "MHS_PNM": (10 spasi).

Verifikasi: Huruf awal pada version:, renderer:, dan wifis: membentuk satu garis lurus vertikal, dan "MHS_PNM": berada lebih masuk ke kanan dibanding access-points:.

Simpan perubahan dan keluar dari nano:
Tekan Ctrl + O, tekan Enter untuk mengonfirmasi nama berkas, lalu tekan Ctrl + X.
Verifikasi: Layar kembali ke baris perintah evankece325@evknz:~$ tanpa pesan peringatan.

Terapkan konfigurasi Netplan dan uji koneksi Wi-Fi:

Bash
sudo netplan apply
sleep 5
ip -br a
ping -c 3 1.1.1.1
Verifikasi: Perintah sudo netplan apply selesai tanpa pesan galat merah, baris wlp3s0 berstatus UP dengan alamat IP lokal, dan ping 1.1.1.1 membalas dengan 0% packet loss.

Konfigurasi YAML di /etc/netplan/99-wifi.yaml sudah benar (sudo netplan apply berjalan tanpa pesan galat) dan Docker sudah terpasang (terlihat dari antarmuka docker0 dengan IP 172.17.0.1/16), namun antarmuka Wi-Fi wlp3s0 masih berstatus DOWN sementara kabel LAN lab (enp2s0) masih aktif dengan IP 10.253.0.120/23.   
7279de19-0cae-4fd8-9fb2-54891a6dbb10.jpg

Status wlp3s0 yang tetap DOWN terjadi karena paket wpasupplicant belum sempat terinstal (proses apt sebelumnya batal akibat paket wireless-tools yang tidak tersedia), antarmuka Wi-Fi belum dibangunkan secara manual, atau jaringan MHS_PNM tidak tertangkap/memakai metode login kampus.

Ikuti langkah-langkah berikut di terminal Ubuntu Server selagi kabel LAN enp2s0 masih terhubung ke internet:

Pastikan Paket wpasupplicant dan iw Terpasang
Instal kedua paket penghubung Wi-Fi tersebut tanpa menyertakan wireless-tools:

Bash
sudo apt update && sudo apt install -y wpasupplicant iw
Verifikasi: Proses pemasangan selesai tanpa pesan galat merah (atau menampilkan keterangan is already the newest version).

Bangunkan Antarmuka wlp3s0 dan Muat Ulang Layanan Jaringan
Aktifkan kartu Wi-Fi secara manual lalu terapkan ulang Netplan serta layanan jaringan:

Bash
sudo ip link set wlp3s0 up
sudo netplan apply
sudo systemctl restart systemd-networkd
sleep 5
ip -br a
Verifikasi: Baris wlp3s0 berubah status dari DOWN menjadi UP dan menampilkan alamat IP lokal.

Periksa Sinyal dan Log Autentikasi Jika wlp3s0 Masih DOWN
Jika wlp3s0 belum berubah menjadi UP, pindai Wi-Fi di sekitar laptop dan periksa status layanan WPA Netplan:

Bash
sudo iw dev wlp3s0 scan | grep -E "SSID:|RSN:"
systemctl status netplan-wpa-wlp3s0.service --no-pager
Verifikasi: Perintah scan menampilkan daftar nama Wi-Fi yang tertangkap di sekitar laptop, sedangkan systemctl status menunjukkan apakah autentikasi ke SSID berhasil atau ditolak.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 4 dari 151
FILE-INI          : part_004_dari_151.md
KATA-GLOBAL       : #12,025 s.d. #16,026 dari 650,101 kata
SHA256-ISI        : b47b36d5a40e
ID-KELUAR         : [BATAS-004]  --> cocokkan dengan ID-MASUK di awal part_005_dari_151.md
BERLANJUT-KE      : part_005_dari_151.md (dimulai di kata global #16,027)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... tertangkap di sekitar laptop, sedangkan systemctl status menunjukkan apakah autentikasi ke SSID berhasil atau ditolak."
AWAL-BAGIAN-BARU  : "Tambahkan Profil Wi-Fi Kos Sekaligus (Opsional Sebelum Pulang ke Kos) Buka kembali sudo nano /etc/netplan/99-wifi.yaml ..."
=============================================================== -->
