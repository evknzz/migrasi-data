<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 86 dari 151
FILE-INI          : part_086_dari_151.md
KATA-GLOBAL       : #349,505 s.d. #354,044 dari 650,101 kata (4,540 kata)
SHA256-ISI        : 28da0e6b7266
ID-MASUK          : [BATAS-085]  <-- cocokkan dengan ID-KELUAR di akhir part_085_dari_151.md
TERSAMBUNG-DARI   : part_085_dari_151.md (berakhir di kata global #349,504)
AKHIR-BAGIAN-LALU : "... disk tetap tipe standar. 4 Validasi ulang, buat VM, dan unduh kunci SSH 2–3 menit"
AWAL-BAGIAN-INI   : "Buka tab Review + create, isi kolom Preferred phone number (format +628... tanpa spasi) jika ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Buka tab Review + create, isi kolom Preferred phone number (format +628... tanpa spasi) jika masih kosong, lalu tunggu proses validasi selesai. Setelah lolos, klik Create, lalu klik Download private key and create resource untuk menyimpan network-relay_key.pem di folder aman.

Verifikasi: Banner berubah menjadi hijau (Validation passed), tombol Create dapat diklik, dan file .pem berhasil terunduh saat deployment dimulai.

Kalau saat mencoba Malaysia West ternyata Standard_B2ats_v2 tidak tersedia (SkuNotAvailable / QuotaExceeded) atau isi lengkap daftar listOfAllowedLocations yang disalin berbeda, tempelkan hasil salinan lengkapnya (atau tangkapan layar error barunya) ke sini agar kita pilihkan kombinasi region dan ukuran seri B yang langsung lolos.

["indiasouthcentral","japaneast","malaysiawest","eastasia","koreacentral"]

Tidak ada southeastasia (Singapura) maupun indonesiacentral dalam daftar ["indiasouthcentral","japaneast","malaysiawest","eastasia","koreacentral"], sehingga malaysiawest ((Asia Pacific) Malaysia West) adalah pilihan terbaik untuk relay Minecraft play.evdev.my.id. Datacenter ini berlokasi di Kuala Lumpur dengan latensi median sekitar 21 ms ke region Indonesia Central, serta mendukung ukuran Standard_B2ats_v2 dan Standard_B1s.

Perbandingan 5 Region yang Diizinkan
Prioritas	Kode di Kebijakan	Lokasi & Catatan Latensi	Ketersediaan & Harga Dasar Standard_B2ats_v2 (sebelum kuota 750 jam/bln)
1 (Pilih ini)	malaysiawest	Kuala Lumpur, Malaysia — median 21 ms ke Indonesia Central (3 availability zone)	Tersedia, $0.0107/jam (sama seperti indonesiacentral); cadangan Standard_B1s juga tersedia di $0.0119/jam
2 (Cadangan)	eastasia	Hong Kong — median 47 ms ke Indonesia Central	Tersedia, $0.0131/jam
3	indiasouthcentral	Hyderabad, India (3 availability zone) — lebih jauh dari Malaysia untuk trafik Jawa	Tidak tercatat pada daftar harga B2ats_v2 yang diperiksa; cek ketersediaannya hanya jika dua region di atas gagal
4	koreacentral	Korea — jauh ke utara (39 ms dari East Asia)	Tersedia, $0.0117/jam
5	japaneast	Jepang — jauh ke timur laut (49 ms dari East Asia)	Tersedia, $0.0123/jam
(Kuota 750 jam/bulan pada Azure for Students mencakup masing-masing B2ats_v2, B2pts_v2, dan B1s; tetap utamakan Standard_B2ats_v2 dibanding Standard_B1s karena punya 2 vCPU dan Standard_B1s sudah dijadwalkan pensiun pada 15 November 2028. Kuota trafik keluar internet gratis tetap 100 GB/bulan di semua region Asia tersebut.)

1
Ganti Region ke Malaysia West di tab Basics
20 detik
Kembali ke tab browser Errors - Microsoft Azure, tutup panel detail error, lalu klik tab Basics. Ubah dropdown Region dari (Asia Pacific) Indonesia Central menjadi (Asia Pacific) Malaysia West, dan pastikan Availability options tetap No infrastructure redundancy required (agar tidak terkena batasan zona di antara 3 zona malaysiawest).

Verifikasi: Kolom Region menampilkan (Asia Pacific) Malaysia West tanpa ikon silang merah di judul tab Basics.

2
Periksa ulang kolom yang ter-reset setelah ganti Region
1 menit
Perpindahan region biasanya mengembalikan sebagian opsi ke nilai bawaan. Cek cepat empat bagian ini secara berurutan:

Basics: pastikan Image tetap Ubuntu Server 24.04 LTS - x64 Gen2, Size tetap Standard_B2ats_v2, Authentication type tetap SSH public key (azureuser / network-relay_key), dan Select inbound ports hanya mencentang SSH (22). Jika Standard_B2ats_v2 ternyata tidak tersedia atau terkena error kuota di Malaysia West, pilih Standard_B1s (ubah Security type ke Standard dulu bila tidak muncul), atau pindah Region ke (Asia Pacific) East Asia.

Disks: pastikan OS disk type kembali ke Standard HDD atau Standard SSD (bukan Premium SSD) dan Delete with VM tercentang.

Networking: pastikan Virtual network sudah tidak lagi memakai nama vnet-indonesiacentral-1, Select inbound ports hanya SSH (22), Delete public IP and NIC when VM is deleted dicentang, dan Load balancing options tetap None.

Management: pastikan Enable auto-shutdown tidak dicentang.

Verifikasi: Tidak ada lagi teks indonesiacentral di tab Networking, ukuran VM tetap Standard_B2ats_v2 (atau Standard_B1s bila terpaksa), dan disk tetap tipe standar.

3
Validasi ulang di Review + create dan buat VM
2–3 menit
Buka tab Review + create, isi Preferred phone number dengan nomor aktif (format +628... tanpa spasi) jika masih kosong, lalu tunggu validasi selesai. Setelah lolos, klik Create, lalu klik Download private key and create resource untuk menyimpan network-relay_key.pem di folder aman.

Verifikasi: Banner merah Validation failed berganti menjadi hijau (Validation passed), tombol Create berubah biru aktif, dan file network-relay_key.pem berhasil terunduh saat deployment dimulai.

4
Buka port relay setelah deployment selesai
2 menit
Klik Go to resource, catat Public IP address VM barumu, lalu buka Networking → Network settings dan tambahkan tiga Inbound port rule: 25565/TCP (Minecraft Java), 19132/UDP (Minecraft Bedrock/Geyser), dan 7000/TCP (frp), sambil tetap membiarkan SSH (22) aktif.

Verifikasi: Keempat aturan (22/TCP, 25565/TCP, 19132/UDP, dan 7000/TCP) tampil dengan status Allow pada daftar aturan masuk VM.

Kalau saat validasi di Malaysia West muncul error baru (misalnya SkuNotAvailable, QuotaExceeded, atau keluhan pada kolom TERMS), kirimkan tangkapan layar atau teks errornya ke sini. Sebaliknya, jika deployment sudah selesai, beri tahu Public IP address VM (atau cukup konfirmasi sudah aktif) supaya kita langsung lanjut memasang frp di Azure dan server evknz lalu mengarahkan play.evdev.my.id di Cloudflare.

Seluruh pengaturan di tab Basics saat ini sudah tepat dan bebas dari tanda error merah. Kombinasi Subscription Azure for Students, Resource group (New) vm-mcrelay, Virtual machine name network-relay, Region (Asia Pacific) Malaysia West, Availability options No infrastructure redundancy required, dan Security type Standard sudah aman untuk menghindari konflik zona maupun kebijakan region. Image Ubuntu Server 24.04 LTS - x64 Gen2 (x64), Size Standard_B2ats_v2 (tarif $7.81/month adalah estimasi reguler sebelum kuota gratis 750 jam/bulan Azure for Students), kotak Run with Azure Spot discount yang kosong, bagian Administrator account (SSH public key, azureuser, Generate new key pair, RSA SSH Format, network-relay_key), serta Select inbound ports yang hanya menyisakan SSH (22) juga sudah sesuai—kotak peringatan kuning mengenai akses SSH terbuka ke semua IP bersifat wajar selama autentikasi tetap memakai kunci SSH.   
image_ee51a1.png
+ 4

Lanjutkan ke tab berikutnya untuk memastikan tidak ada opsi yang kembali ke nilai bawaan setelah penggantian region:

1
Periksa tab Disks
30 detik
Klik tombol Next di pojok kiri bawah untuk membuka tab Disks. Pastikan OS disk type diatur ke Standard HDD atau Standard SSD (bukan Premium SSD), OS disk size tetap di bawaan 30 GiB, dan kotak Delete with VM tetap tercentang.

Verifikasi: Judul tab Disks tidak menampilkan tanda error, dan kolom OS disk type sudah memakai disk standar.

2
Periksa tab Networking
1 menit
Klik Next ke tab Networking, lalu pastikan nama Virtual network sudah mengikuti region Malaysia West (tidak lagi memuat teks indonesiacentral). Pastikan pula Select inbound ports tetap SSH (22) saja, kotak Delete public IP and NIC when VM is deleted tercentang, dan Load balancing options tetap None.

Verifikasi: Tidak ada lagi teks indonesiacentral pada jaringan virtual, hanya satu IPv4 publik baru yang dibuat, dan opsi penghapusan otomatis sudah tercentang.

3
Periksa tab Management lalu buka Review + create
30 detik
Klik Next ke tab Management dan pastikan Enable auto-shutdown tidak dicentang agar VM tetap online 24/7. Biarkan tab Monitoring, Advanced, dan Tags tetap bawaan, lalu klik Review + create. Jika kolom Preferred phone number di bagian TERMS masih kosong, isi dengan nomor aktif (format +628... tanpa spasi).

Verifikasi: Muncul banner hijau Validation passed di bagian atas halaman dan tombol Create berubah biru aktif.

4
Buat VM dan unduh kunci SSH
2–3 menit
Klik Create, lalu ketika jendela Generate new key pair muncul, tekan Download private key and create resource untuk menyimpan file network-relay_key.pem di folder aman.

Verifikasi: File network-relay_key.pem berhasil terunduh ke laptop, dan setelah 1–3 menit halaman status menampilkan Your deployment is complete.

Jika saat validasi di Review + create masih muncul pesan error (misalnya SkuNotAvailable, QuotaExceeded, atau error baru lainnya), kirimkan teks atau tangkapan layar error tersebut ke sini agar bisa langsung kita tangani. Jika deployment berhasil, kabari saja (sebutkan jika ingin lanjut membuka port 25565/TCP, 19132/UDP, dan 7000/TCP serta memasang frp untuk menyambungkan evknz ke play.evdev.my.id).

Validasi sudah lolos — banner merah Validation failed telah hilang dan tombol biru Create di kiri bawah kini sudah aktif. Peringatan kuning mengenai port SSH yang terbuka ke internet tetap normal dan aman diabaikan karena kamu memakai autentikasi kunci SSH, sedangkan tarif 0.0107 USD/hr dengan keterangan Subscription credits apply merupakan tarif dasar Standard_B2ats_v2 sebelum potongan kuota gratis 750 jam/bulan Azure for Students.   
image_ee559b.png

Bagian Basics yang terlihat (Azure for Students, resource group vm-mcrelay, dan nama VM network-relay) sudah benar. Selesaikan pembuatan VM dan pembukaan port dengan langkah berikut:   
image_ee559b.png

1
Cek cepat ringkasan sebelum menekan Create
30 detik
Gulir sedikit ke bawah di tab Review + create untuk memastikan pengaturan berikut tidak kembali ke bawaan:

Region: Malaysia West

OS disk type: Standard HDD atau Standard SSD (bukan Premium SSD)

Networking: hanya satu IPv4 publik baru dan opsi Delete public IP and NIC when VM is deleted aktif

Management: Enable auto-shutdown nonaktif

Kolom Preferred phone number yang kosong tidak menghalangi tombol Create saat ini, tetapi jika nanti diminta atau ingin diisi, cukup masukkan nomor aktif berformat +628... tanpa spasi.

Verifikasi: Seluruh ringkasan di bawah sesuai dan tombol biru Create tetap aktif.

2
Buat VM dan unduh kunci SSH
2–3 menit
Klik tombol biru Create di pojok kiri bawah. Saat jendela Generate new key pair muncul, klik Download private key and create resource dan simpan file network-relay_key.pem di folder yang aman di laptopmu (file ini tidak dapat diunduh ulang jika hilang).

Verifikasi: File .pem berhasil tersimpan di komputer, dan dalam 1–3 menit halaman status menampilkan Your deployment is complete.

3
Catat Public IP dan buka port relay di NSG
2 menit
Setelah selesai, klik Go to resource, catat Public IP address VM tersebut, lalu buka menu Networking → Network settings → Create port rule → Inbound port rule. Tambahkan tiga aturan masuk baru berikut (biarkan aturan SSH 22 tetap ada):

Minecraft Java (Velocity): Destination port 25565, Protocol TCP, Action Allow, Name Allow-MC-Java

Minecraft Bedrock (Geyser): Destination port 19132, Protocol UDP, Action Allow, Name Allow-MC-Bedrock

Kanal kontrol frp: Destination port 7000, Protocol TCP, Action Allow, Name Allow-FRP

Verifikasi: Keempat aturan (22/TCP, 25565/TCP, 19132/UDP, dan 7000/TCP) tampil dengan status Allow di daftar Inbound port rules.

Kalau saat menekan Create masih muncul error baru atau jendela berbeda, kirimkan tangkapan layarnya ke sini. Begitu status VM sudah berjalan dan ketiga port tadi terbuka, kabari Public IP address VM-nya (atau cukup konfirmasi sudah aktif) supaya kita langsung lanjut memasang frp di Azure dan server evknz, lalu mengarahkan play.evdev.my.id di Cloudflare.

Semua pengaturan di ketiga tangkapan layar Review + create sudah sesuai dan aman—kamu bisa langsung menekan tombol biru Create tanpa perlu mengubah apa pun lagi.   
image_ee55fd.png
+ 2

Ringkasan hal penting yang sudah terkonfirmasi di layar:

Basics & Compute: Langganan Azure for Students, resource group vm-mcrelay, nama VM network-relay, region Malaysia West, No infrastructure redundancy required, Security type: Standard, Ubuntu Server 24.04 LTS (x64), ukuran Standard B2ats_v2 (masuk kuota 750 jam/bulan), Priority: On-demand, autentikasi SSH public key (RSA, username azureuser, key pair network-relay_key), dan port masuk awal SSH (22)

Disks: OS disk type: Standard_LRS (Standard HDD, paling hemat kredit), ukuran Image default, managed disks Yes, dan Delete OS disk with VM: Yes

Networking: Jaringan baru vnet-malaysiawest-1 dan snet-malaysiawest-1, satu IPv4 publik baru network-relay-ip, Accelerated networking: Off, tanpa load balancer, dan Delete public IP and NIC when VM is deleted: Enabled (tanda - pada baris NIC Network security group normal di tampilan ringkasan ini karena Azure membuatkan NSG otomatis untuk SSH (22))

Management, Monitoring & Advanced: Auto-shutdown: Off, Backup / Site Recovery / Alerts / Enable hotpatch / Enable hibernation semuanya Off, serta Extensions dan VM applications bernilai None; Boot diagnostics: On tidak masalah dibiarkan aktif karena berguna untuk memeriksa log jika suatu saat koneksi SSH bermasalah   
image_ee55fd.png
+ 2

1
Klik Create dan simpan file kunci SSH
30 detik
Klik tombol biru Create di pojok kiri bawah. Saat jendela konfirmasi Generate new key pair muncul, klik Download private key and create resource dan simpan file network-relay_key.pem di folder aman di laptopmu—file ini hanya tersedia satu kali saat pembuatan VM.

Verifikasi: File network-relay_key.pem berhasil terunduh di komputer dan layar berpindah ke halaman progres deployment.

2
Tunggu proses deployment selesai dan catat Public IP
1–3 menit
Tunggu hingga Azure selesai menyiapkan semua komponen (network-relay, disk, VNet, NSG, dan IP publik), lalu klik Go to resource. Catat Public IP address VM tersebut (IP ini yang nantinya dipakai untuk record A domain play.evdev.my.id).

Verifikasi: Halaman status menampilkan Your deployment is complete, dan di halaman Overview VM terlihat status Running beserta satu alamat IPv4 publik.

3
Pastikan NSG terpasang dan buka tiga port relay
2 menit
Di menu kiri halaman VM, buka Networking → Network settings. Pastikan aturan SSH (22) sudah tercantum (menandakan NSG network-relay-nsg aktif terpasang), lalu klik Create port rule → Inbound port rule untuk menambahkan tiga aturan berikut:

Minecraft Java (Velocity): Destination port 25565, Protocol TCP, Action Allow, Name Allow-MC-Java

Minecraft Bedrock (Geyser): Destination port 19132, Protocol UDP, Action Allow, Name Allow-MC-Bedrock

Kanal kontrol frp: Destination port 7000, Protocol TCP, Action Allow, Name Allow-FRP

Verifikasi: Keempat aturan (22/TCP, 25565/TCP, 19132/UDP, dan 7000/TCP) tampil dengan status Allow di daftar Inbound port rules.

4
Pasang peringatan Budget $100
1 menit
Setelah VM aktif, buka kolom pencarian atas Azure Portal → Cost Management + Billing → Budgets → Add, lalu pasang budget tahunan 100 dengan peringatan email di ambang 50%, 80%, dan 90% agar sisa kredit (yang terpakai oleh IP publik statis dan potensi kelebihan trafik egress di atas 100 GB/bulan) tetap terpantau.

Verifikasi: Budget baru berstatus aktif dengan alamat email notifikasi milikmu.

Kalau saat menekan Create muncul error baru, kirimkan tangkapan layar atau teks errornya ke sini. Kalau deployment sudah selesai dan port-portnya terbuka, cukup konfirmasi sudah aktif (sebutkan Public IP address VM bila ingin langsung saya masukkan ke file konfigurasinya, atau cukup bilang siap tanpa menempel IP) agar kita lanjut memasang frp di Azure VM serta server evknz lalu memindahkan play.evdev.my.id di Cloudflare.

Deployment CreateVirtualMachine-network-relay ke resource group vm-mcrelay pada langganan Azure for Students sudah selesai sepenuhnya (Your deployment is complete, mulai 12/18/2026, 2:19:16 PM). Abaikan tautan Set up auto-shutdown, tombol Create another VM, dan Scale out your VM agar VM relay tetap menyala 24/7 dan tidak menambah pemakaian kredit.   
image_ee5c6b.png

1
Buka halaman VM dan catat Public IP
30 detik
Klik tombol biru Go to resource (baik di bawah Next steps maupun di notifikasi Deployment succeeded kanan atas). Pada halaman Overview, catat Public IP address VM tersebut, lalu klik tautan alamat IP-nya sebentar untuk memastikan Assignment bernilai Static agar IP play.evdev.my.id tidak berubah saat VM restart.

Verifikasi: Halaman Overview menampilkan status Running dan satu alamat IPv4 publik berstatus Static.

2
Buka tiga port relay di Network Security Group
2 menit
Kembali ke halaman VM, lalu buka menu kiri Networking → Network settings → Create port rule → Inbound port rule. Tambahkan tiga aturan masuk berikut (biarkan aturan SSH 22 tetap ada dan set Source ke Any):

Allow-MC-Java: Destination port ranges 25565, Protocol TCP, Action Allow (Velocity / Minecraft Java)

Allow-MC-Bedrock: Destination port ranges 19132, Protocol UDP, Action Allow (Geyser / Minecraft Bedrock)

Allow-FRP: Destination port ranges 7000, Protocol TCP, Action Allow (kanal kontrol frp)

Verifikasi: Keempat aturan (22/TCP, 25565/TCP, 19132/UDP, dan 7000/TCP) tampil di daftar Inbound port rules dengan status Allow.

3
Pasang pengingat biaya di Cost management
1 menit
Sebelum menutup tab deployment (atau lewat pencarian atas Cost Management + Billing → Budgets), klik tautan Set up cost alerts pada panel kanan Cost management. Buat budget tahunan 100 dengan peringatan email di ambang 50%, 80%, dan 90% untuk memantau pemakaian IP publik dan potensi kelebihan egress di atas 100 GB/bulan.

Verifikasi: Alert budget tahunan $100 aktif dan mengarah ke email milikmu.

Pastikan juga file kunci network-relay_key.pem tadi tersimpan di tempat yang mudah ditemukan untuk login SSH. Setelah ketiga port di atas terbuka, kirimkan Public IP address VM-nya (atau bilang saja sudah siap jika ingin memakai placeholder) beserta pilihan terminal SSH yang akan kamu pakai (Windows PowerShell atau Linux), nanti saya langsung buatkan perintah siap salin untuk memasang frps di Azure, frpc di server evknz, dan langkah pindah record A play.evdev.my.id di Cloudflare.

VM network-relay sudah aktif (Running) di Malaysia West dengan Standard B2ats v2 (2 vcpus, 1 GiB memory, Linux (ubuntu 24.04), x64), Agent status: Ready, dan Public IPv4 85.211.177.143 (Private IP: 172.16.0.4). Peringatan biru di bagian atas mengenai penghentian Standard HDD OS disk pada 8 September 2028 aman diabaikan karena masih jauh untuk masa pakai setahun ini.   
image_ee5d1f.png

Sekarang lanjut ke pemasangan frp untuk menyambungkan play.evdev.my.id ke server rumah evknz.

1. Cek Cepat di Azure Portal (sebelum SSH)
Klik 85.211.177.143 di halaman Overview, lalu pastikan Assignment bernilai Static (default untuk SKU Standard agar IP tidak berubah saat restart).
Verifikasi: Tertulis Static pada halaman properti IP publik.

Di menu kiri VM, buka Networking dan pastikan ketiga port relay berikut sudah berstatus Allow selain SSH (22): 25565/TCP, 19132/UDP, dan 7000/TCP.
Verifikasi: Keempat aturan (22/TCP, 25565/TCP, 19132/UDP, 7000/TCP) terlihat di daftar Inbound port rules.


image_ee5d1f.png
2. Masuk SSH & Pasang frps di VM Azure (85.211.177.143)
Hubungkan SSH dari laptop (sesuaikan lokasi file network-relay_key.pem jika tidak berada di folder Downloads):

Windows PowerShell:

PowerShell
ssh -i "$env:USERPROFILE\Downloads\network-relay_key.pem" azureuser@85.211.177.143
(Jika muncul error UNPROTECTED PRIVATE KEY FILE, jalankan dua perintah ini lalu ulangi ssh:)

PowerShell
icacls "$env:USERPROFILE\Downloads\network-relay_key.pem" /inheritance:r
icacls "$env:USERPROFILE\Downloads\network-relay_key.pem" /grant:r "$($env:USERNAME):(R)"
Linux / WSL:

Bash
chmod 400 ~/Downloads/network-relay_key.pem
ssh -i ~/Downloads/network-relay_key.pem azureuser@85.211.177.143
Verifikasi: Prompt terminal berubah menjadi azureuser@network-relay:~$.

Unduh & ekstrak rilis frp terbaru untuk arsitektur x64 (linux_amd64):

Bash
sudo apt update && sudo apt install -y curl tar
FRP_URL=$(curl -fsSL https://api.github.com/repos/fatedier/frp/releases/latest | grep -oE 'https://[^"]+linux_amd64\.tar\.gz' | head -n1)
echo "Download URL: $FRP_URL"
curl -fL "$FRP_URL" -o /tmp/frp.tar.gz
sudo mkdir -p /opt/frp
sudo tar -xzf /tmp/frp.tar.gz --strip-components=1 -C /opt/frp
rm /tmp/frp.tar.gz
ls -l /opt/frp/frps /opt/frp/frpc
Verifikasi: Baris Download URL: menampilkan tautan GitHub .tar.gz dan perintah ls menampilkan dua file biner /opt/frp/frps serta /opt/frp/frpc.

Buat token acak untuk autentikasi tunnel dan simpan hasilnya (dipakai di Azure dan di evknz):

Bash
openssl rand -hex 24
Verifikasi: Muncul 48 karakter acak heksadesimal; salin ke catatan sementara.

Buat konfigurasi /etc/frp/frps.toml (ganti GANTI_DENGAN_TOKEN_TADI dengan token hasil langkah 3; allowPorts membatasi agar hanya port Minecraft yang boleh dibuka lewat tunnel):

Bash
sudo mkdir -p /etc/frp
sudo tee /etc/frp/frps.toml > /dev/null <<'EOF'
bindPort = 7000
auth.method = "token"
auth.token = "GANTI_DENGAN_TOKEN_TADI"
allowPorts = [
  { single = 25565 },
  { single = 19132 }
]
EOF
sudo chmod 600 /etc/frp/frps.toml
Verifikasi: Pastikan isi file sudah benar dengan sudo cat /etc/frp/frps.toml dan token tidak menyisakan spasi berlebih.

Jalankan frps otomatis via systemd:

Bash
sudo tee /etc/systemd/system/frps.service > /dev/null <<'EOF'
[Unit]
Description=frp server (Minecraft relay)
After=network.target

[Service]
Type=simple
ExecStart=/opt/frp/frps -c /etc/frp/frps.toml
Restart=on-failure
RestartSec=5
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now frps
sudo systemctl status frps --no-pager
sudo ss -tulpn | grep -E '7000|frps'
Verifikasi: Status frps bertuliskan active (running) dan ss menampilkan frps mendengar di port 7000.

Periksa firewall internal Ubuntu (ufw):

Bash
sudo ufw status
Jika tampil Status: inactive, biarkan saja karena penyaringan port sudah diatur oleh NSG Azure. Jika ternyata active, jalankan sudo ufw allow 22/tcp 7000/tcp 25565/tcp && sudo ufw allow 19132/udp.
Verifikasi: Tidak ada blokir lokal ufw pada port 22, 7000, 25565, dan 19132.

3. Pasang frpc di Server Rumah evknz
Masuk ke terminal server Ubuntu evknz dan cek IP lokal Velocity + Geyser:

Bash
ss -tulpn | grep -E '25565|19132'
Catat alamat di kolom Local Address: jika tertulis 0.0.0.0, *, atau 127.0.0.1, gunakan 127.0.0.1 pada localIP di bawah. Jika alokasi Pterodactyl/Docker mengikat ke IP spesifik (misalnya IP LAN 192.168.x.x), ganti localIP sesuai IP tersebut.
Verifikasi: Port 25565 (TCP) dan 19132 (UDP) terlihat sedang digunakan oleh server/kontainer Minecraft.

Pasang biner frp di evknz (jalankan perintah yang sama persis dengan Langkah 2 nomor 2 di atas, lalu lanjut ke file konfigurasi).
Verifikasi: /opt/frp/frpc tersedia.

Buat konfigurasi /etc/frp/frpc.toml (gunakan token yang sama persis dengan di VM Azure):

Bash
sudo mkdir -p /etc/frp
sudo tee /etc/frp/frpc.toml > /dev/null <<'EOF'
serverAddr = "85.211.177.143"
serverPort = 7000
auth.method = "token"
auth.token = "GANTI_DENGAN_TOKEN_YANG_SAMA"

[[proxies]]
name = "mc-java"
type = "tcp"
localIP = "127.0.0.1"
localPort = 25565
remotePort = 25565

[[proxies]]
name = "mc-bedrock"
type = "udp"
localIP = "127.0.0.1"
localPort = 19132
remotePort = 19132
EOF
sudo chmod 600 /etc/frp/frpc.toml
Verifikasi: Pastikan serverAddr, auth.token, dan localIP sesuai kondisi di evknz.

Jalankan frpc otomatis via systemd:

Bash
sudo tee /etc/systemd/system/frpc.service > /dev/null <<'EOF'
[Unit]
Description=frp client (Minecraft relay to Azure)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/opt/frp/frpc -c /etc/frp/frpc.toml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now frpc
sudo journalctl -u frpc -n 20 --no-pager
Verifikasi: Log menampilkan login to server success, [mc-java] start proxy success, dan [mc-bedrock] start proxy success.

Cek kembali di VM Azure bahwa port relay sudah terbuka dan terhubung:

Bash
sudo ss -tulpn | grep -E '25565|19132'
Verifikasi: frps kini aktif mendengar di TCP 25565 dan UDP 19132.

4. Arahkan play.evdev.my.id di Cloudflare
Buka dashboard Cloudflare untuk domain evdev.my.id → DNS → Records.

Ubah atau buat record berikut (hapus record CNAME play lama jika masih ada):

Type: A

Name: play

IPv4 address: 85.211.177.143

Proxy status: DNS only (ikon awan abu-abu — wajib dimatikan karena proxy oranye Cloudflare tidak meneruskan trafik Minecraft TCP/UDP)
Verifikasi: Record A play tersimpan dengan status DNS only mengarah ke 85.211.177.143.

Uji masuk dari klien Minecraft Java ke play.evdev.my.id (tanpa :port) dan dari Minecraft Bedrock ke play.evdev.my.id port 19132.
Verifikasi: MOTD server muncul dan pemain bisa masuk normal di kedua edisi.

Setelah keduanya lolos uji, hapus record SRV _minecraft._tcp.play yang lama di Cloudflare lalu matikan tunnel playit.gg. (Biarkan PROXY protocol nonaktif dulu supaya koneksi langsung lewat Tailscale 100.77.122.17:25565 tetap bisa dipakai.)

Jika saat menjalankan frpc muncul pesan error di journalctl atau pemain belum bisa tersambung lewat play.evdev.my.id, tempelkan baris log errornya (atau tangkapan layar status frpc dan Inbound port rules Azure) ke sini agar bisa langsung kita telusuri.

Konfigurasi network-relay-ip sudah benar dan tidak ada yang perlu diubah—kolom Assignment sudah Static dengan Public IP address 85.211.177.143, sehingga alamat IP tidak akan berubah saat VM di-restart.   
image_ee60c5.png

Pengaturan lainnya di halaman ini juga aman dibiarkan apa adanya:

Idle timeout (minutes): biarkan di 4, karena trafik frp dan Minecraft rutin mengirim paket keep-alive secara berkala sehingga koneksi tidak dianggap idle.

DNS name label (optional): biarkan kosong, karena play.evdev.my.id akan langsung diarahkan lewat record A di Cloudflare ke 85.211.177.143 tanpa perlu alamat tambahan .malaysiawest.cloudapp.azure.com.

DNS alias records: biarkan kosong (No items found), sebab DNS evdev.my.id dikelola di Cloudflare, bukan di Azure DNS.   
image_ee60c5.png

1
Kembali ke halaman VM network-relay
10 detik
Jangan menekan tombol Apply atau mengubah apa pun di halaman ini. Klik network-relay pada jalur navigasi di bagian atas (Home → CreateVirtualMachine-network-relay | Overview → network-relay → network-relay-ip).

Verifikasi: Layar kembali ke halaman Overview VM network-relay dengan status Running.

2
Tambahkan tiga port relay di firewall Azure (NSG)
2 menit
Di menu kiri VM, buka Networking → Network settings → Create port rule → Inbound port rule. Biarkan aturan SSH (22) tetap ada, lalu tambahkan tiga aturan baru berikut (set Source ke Any):

Allow-MC-Java: Destination port ranges 25565, Protocol TCP, Action Allow

Allow-MC-Bedrock: Destination port ranges 19132, Protocol UDP, Action Allow

Allow-FRP: Destination port ranges 7000, Protocol TCP, Action Allow

Verifikasi: Keempat aturan masuk (22/TCP, 25565/TCP, 19132/UDP, dan 7000/TCP) muncul di daftar Inbound port rules dengan status Allow.

3
Lanjutkan instalasi frp dan pengalihan DNS Cloudflare
5–10 menit
Setelah keempat port tersebut terbuka, hubungkan SSH ke azureuser@85.211.177.143 memakai file network-relay_key.pem, lalu jalankan langkah pemasangan frps di Azure VM, frpc di server rumah evknz, dan pembaruan record A play.evdev.my.id (DNS only) di Cloudflare seperti pada panduan sebelumnya.

Verifikasi: Log frpc di evknz menampilkan login to server success beserta start proxy success untuk mc-java dan mc-bedrock.

Kalau kamu ingin memastikan susunan aturan di halaman Inbound port rules sebelum mulai SSH—atau menemukan kendala saat instalasi frp—kirim saja tangkapan layar atau pesan errornya ke sini.

Kamu sudah kembali di halaman Overview VM network-relay (status Running, IP publik 85.211.177.143). Karena menu Networking di panel kiri masih tertutup (tepat di bawah Connect dan di atas Settings), langkah berikutnya adalah membukanya untuk mengaktifkan tiga port relay Minecraft.   
image_ee6429.png

1
Buka menu Networking lalu Network settings
15 detik
Di panel navigasi sebelah kiri, klik baris Networking (tepat di antara Connect dan Settings) untuk membuka submenunya, lalu klik Network settings.

Verifikasi: Halaman berpindah menampilkan daftar Inbound port rules dengan aturan SSH (22) sudah berstatus Allow.

2
Tambahkan tiga Inbound port rule
2 menit
Klik tombol Create port rule → Inbound port rule, lalu tambahkan tiga aturan secara berurutan sesuai tabel di bawah (biarkan Source di Any serta Source port ranges, Destination, dan Priority memakai nilai bawaan). Simpan setiap aturan sebelum membuat aturan berikutnya.

Verifikasi: Ketiga aturan baru muncul sejajar dengan aturan SSH (22) pada daftar Inbound port rules dengan ikon centang hijau (Allow).

3
Siap masuk ke tahap SSH dan instalasi frp
1 menit
Setelah semua aturan tersimpan, buka terminal di laptop (PowerShell atau Linux) dan lanjutkan perintah login SSH serta pemasangan frps di Azure dan frpc di server evknz yang sudah dibahas sebelumnya (jika ingin melihat contoh perintah koneksi bawaan Azure, buka menu Connect tepat di atas Networking di panel kiri).

Verifikasi: Terminal berhasil terhubung ke VM dan prompt berganti menampilkan nama host network-relay.

Isian Tiga Aturan Port Relay
Name	Destination port ranges	Protocol	Action	Fungsi
Allow-MC-Java	25565	TCP	Allow	Minecraft Java (Velocity)
Allow-MC-Bedrock	19132	UDP	Allow	Minecraft Bedrock (Geyser)
Allow-FRP	7000	TCP	Allow	Kanal kontrol frp
Pastikan protokol 19132 disetel ke UDP (bukan TCP), sedangkan 25565 dan 7000 memakai TCP. Kalau sudah selesai menambahkan ketiganya, kirimkan tangkapan layar halaman Network settings supaya kita pastikan susunannya tepat sebelum mulai memasang frp—atau langsung beri tahu jika ada error saat mencoba login SSH.

Kamu sudah berada di halaman yang tepat—network-relay | Network settings menampilkan NSG network-relay-nsg yang sudah terpasang ke antarmuka network-relay842, dengan SSH (22/TCP, prioritas 300) aktif dan Inbound port rules (4) di daftar aturan masuk. Biarkan aturan SSH beserta ketiga aturan bawaan yang berwarna abu-abu (65000, 65001, dan 65500) apa adanya. Ikon segitiga kuning di sebelah SSH hanya pengingat standar bahwa port 22 terbuka ke semua IP, aman diabaikan karena VM memakai kunci SSH.   
image_ee64dd.png

Tambahkan ketiga port relay berikut melalui tombol biru + Create port rule di kanan atas panel NSG:   
image_ee64dd.png

1
Tambahkan aturan Minecraft Java (25565/TCP)
1 menit
Klik + Create port rule → Inbound port rule, lalu isi kolom pada panel samping yang muncul:

Source: Any

Source port ranges: *

Destination: Any

Service: Custom

Destination port ranges: 25565

Protocol: TCP

Action: Allow

Priority: biarkan angka otomatis (biasanya 310)

Name: Allow-MC-Java

Klik tombol Add di bagian bawah panel.

Verifikasi: Notifikasi pembuatan aturan berhasil muncul, lalu baris Allow-MC-Java (25565, TCP, Allow) masuk ke daftar aturan.

2
Tambahkan aturan Bedrock (19132/UDP) dan frp (7000/TCP)
1–2 menit
Ulangi klik + Create port rule → Inbound port rule dua kali lagi dengan Source, Source port ranges (*), Destination, Service (Custom), dan Action (Allow) yang sama:

Aturan Bedrock: Destination port ranges 19132, Protocol UDP (pastikan bukan TCP), Priority otomatis (biasanya 320), Name Allow-MC-Bedrock.

Aturan frp: Destination port ranges 7000, Protocol TCP, Priority otomatis (biasanya 330), Name Allow-FRP.

Klik Add setelah mengisi masing-masing aturan.

Verifikasi: Kedua baris baru (Allow-MC-Bedrock dengan protokol UDP dan Allow-FRP dengan protokol TCP) muncul tanpa pesan error.

3
Pastikan ketujuh aturan sudah tersimpan lalu lanjut SSH
30 detik
Periksa kembali bagian Inbound port rules (tekan tombol muat ulang/refresh browser jika daftar belum langsung berubah). Pastikan keempat aturan kustom (SSH 22/TCP, Allow-MC-Java 25565/TCP, Allow-MC-Bedrock 19132/UDP, dan Allow-FRP 7000/TCP) semuanya berstatus ikon hijau Allow. Setelah itu, lanjutkan login SSH ke azureuser@85.211.177.143 menggunakan file network-relay_key.pem untuk memasang frps di Azure dan frpc di server rumah evknz.

Verifikasi: Judul daftar berubah dari Inbound port rules (4) menjadi Inbound port rules (7), dan protokol 19132 tertulis UDP.

Ringkasan Cepat Tiga Aturan Baru
Name	Destination port ranges	Protocol	Priority (otomatis)	Action
Allow-MC-Java	25565	TCP	310	Allow
Allow-MC-Bedrock	19132	UDP	320	Allow
Allow-FRP	7000	TCP	330	Allow
Kalau ketiga aturan sudah masuk tetapi kamu ingin memastikan tangkapan layarnya terlebih dahulu—atau muncul error saat mulai login SSH maupun menjalankan frps/frpc—kirim saja screenshot atau teks errornya ke sini.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 86 dari 151
FILE-INI          : part_086_dari_151.md
KATA-GLOBAL       : #349,505 s.d. #354,044 dari 650,101 kata
SHA256-ISI        : 28da0e6b7266
ID-KELUAR         : [BATAS-086]  --> cocokkan dengan ID-MASUK di awal part_087_dari_151.md
BERLANJUT-KE      : part_087_dari_151.md (dimulai di kata global #354,045)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... error saat mulai login SSH maupun menjalankan frps/frpc—kirim saja screenshot atau teks errornya ke sini."
AWAL-BAGIAN-BARU  : "Konfigurasi Inbound port rules (7) di network-relay-nsg (terpasang ke network-relay842) sudah tepat seluruhnya: SSH (22/TCP, ..."
=============================================================== -->
