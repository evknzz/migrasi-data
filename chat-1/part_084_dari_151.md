<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 84 dari 151
FILE-INI          : part_084_dari_151.md
KATA-GLOBAL       : #340,355 s.d. #344,911 dari 650,101 kata (4,557 kata)
SHA256-ISI        : 271de5b8075d
ID-MASUK          : [BATAS-083]  <-- cocokkan dengan ID-KELUAR di akhir part_083_dari_151.md
TERSAMBUNG-DARI   : part_083_dari_151.md (berakhir di kata global #340,354)
AKHIR-BAGIAN-LALU : "... yang mungkin timbul akibat kelalaian tersebut. Kembali ke awal dokumenPemutakhiran terakhir: 4 November 2026 Footer"
AWAL-BAGIAN-INI   : "HyperCloudHost adalah provider terpercaya dalam menyediakan layanan hosting Cloud, domain, dan VPS yang cepat, aman, ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
HyperCloudHost adalah provider terpercaya dalam menyediakan layanan hosting Cloud, domain, dan VPS yang cepat, aman, dan andal. Kami berkomitmen untuk mendukung setiap langkah digital Anda dengan performa tinggi, uptime terjamin, dan dukungan teknis profesional. Solusi kami dirancang khusus untuk memenuhi kebutuhan bisnis, personal, hingga e-commerce. Dengan fitur pengelolaan yang mudah, lengkap, dan harga yang bersahabat. Bergabunglah dengan kami dan rasakan pengalaman online yang lebih baik!



Lihat status layanan



  



Hosting



Hosting Cloud



Hosting NVMe



Hosting Bisnis



Hosting Murah



WordPress Hosting



Reseller Hosting



Hosting Tahunan



Domain & Server



Beli Domain



Transfer Domain



SSL Certificates



VPS Indonesia



VPS NAT



VPS RDP



VPS Singapore



Dedicated Server



Hosting Framework



Hosting HTML



Hosting PHP Native



Hosting CodeIgniter



Hosting Laravel



Hosting Node.js



Hosting Next.js



Hosting NestJS



Hosting Vue.js



Hosting Django



Hosting FastAPI



Perusahaan



Tentang Kami



Blog



Kontak



Afiliasi



Lapor



© 2026 HyperCloudHost. Seluruh hak cipta dilindungi.



Syarat & KetentuanKebijakan Privasi



R*** R***memesan



Hosting Murah - Cheap BasicDiverifikasi oleh HyperCloudHost17 Des 2026QRIS

Dari teks ToS yang kamu kirim (pemutakhiran 4 November 2026), tidak ada satu pun pasal yang secara tegas mengizinkan VPS dipakai sebagai relay Minecraft, frp, atau proxy. Sebaliknya, dokumen ini berisi beberapa klausul ketat—campuran aturan web hosting dan ketentuan umum—yang memberi ruang bagi HyperCloudHost untuk melakukan suspend tanpa pengembalian dana jika penggunaanmu dianggap bermasalah.

Klausul Kritis untuk Rencana Relay play.evdev.my.id
Bagian ToS	Isi Klausul Penting	Dampak ke Relay Minecraft (frp / WireGuard)
Hosting → Penggunaan Sumber Daya	Melarang "Menjalankan server game seperti Counter Strike, Half-life, Battlefield, Minecraft, dan lain sebagainya."	Poin di sekitarnya jelas ditulis untuk shared/web hosting (PHP, CGI, cron < 6 menit, batas 100 email/jam, bahkan menyarankan VPS untuk request tinggi). Namun, teks ini tetap bisa memicu salah paham saat ditinjau.
Penangguhan dan Pemberhentian	Melarang menjalankan "server game ... selain yang secara eksplisit diizinkan dalam layanan terkait".	Klausul ini bersifat umum (bukan cuma Hosting). Artinya, tanpa izin tertulis untuk layanan VPS, status game server maupun trafik terkait masih berada di area abu-abu.
Penangguhan dan Pemberhentian	Melarang menyamarkan identitas/lokasi pengirim ("Ini termasuk aplikasi hosting server proxy") dan melarang "relay tidak resmi melalui sistem pihak ketiga".	Secara teknis, reverse tunnel (frp/WireGuard) meneruskan trafik lewat IP VPS sehingga menyamarkan IP server rumah. Ini pasal paling berisiko jika ditafsirkan secara kaku oleh tim abuse mereka.
Penangguhan dan Pemberhentian	Melarang "Menggunakan layanan secara berlebihan sehingga membatasi bandwidth yang tersedia untuk pengguna lain."	Tidak ada angka kuota/FUP bulanan tertulis di ToS. Karena jaringan paket Hyper 1c1g bersifat shared, lonjakan trafik pemain yang konstan bisa langsung dibatasi atas penilaian subjektif penyedia.
Pengembalian Dana (Refund)	Refund 30 hari secara tegas tidak berlaku untuk "Layanan VPS." dan pelanggaran ToS.	Jika VPS dibayar lalu tiba-tiba di-suspend karena dianggap melanggar aturan proxy/relay/Minecraft, uang tidak kembali.
SLA VPS	Jaminan uptime 99,9% hanya tertulis berlaku untuk layanan "VPS Indonesia Lite."	Paket Hyper 1c1g (Reguler) tidak disebutkan masuk dalam jaminan kompensasi SLA di dokumen ini. Selain itu, gangguan akibat DDoS juga dikecualikan dari klaim SLA.
Tanggung Jawab & Penangguhan	Berhak melakukan pembatasan IP, mitigasi DDoS, suspend sementara, hingga terminate "dengan atau tanpa pemberitahuan, setelah pelanggaran pertama".	Ada ketidakkonsistenan kecil di ToS: bagian pembuka menyebut perbaikan 7 hari setelah pemberitahuan tertulis, tetapi bagian Penangguhan membolehkan terminate langsung. Jika terjadi serangan DDoS ke server publikmu, VPS bisa langsung dihentikan tanpa peringatan.
Tanggung Jawab (Ganti Rugi)	Pelanggan bertanggung jawab atas kerugian seperti "serangan balasan, pembanjiran data, hilangnya peering jaringan, biaya investigasi, biaya pemulihan".	Risiko klausul cukup berat jika server game publikmu kebetulan menjadi target DDoS besar dan merugikan jaringan penyedia.
Poin Administratif Lain yang Perlu Dicatat
Perubahan harga & ToS: HyperCloudHost berhak mengubah harga untuk siklus perpanjangan berikutnya dan mengubah isi ToS sewaktu-waktu tanpa pemberitahuan tertulis.

Backup & dukungan teknis: VPS tegas dinyatakan bukan layanan backup (aman untuk kasusmu karena semua data world dan server tetap ada di rumah), dan support tidak membantu konfigurasi pihak ketiga seperti frp, WireGuard, atau Velocity.

Batas tanggung jawab & data: Klaim kerugian maksimal dibatasi sebesar 1 bulan biaya layanan yang dibayarkan. Pendaftaran akun wajib memakai data sesuai KTP (1 email untuk 1 akun), dan jika suatu saat ingin berhenti, pembatalan wajib diajukan lewat tombol Request Cancellation sebelum Proforma Invoice jatuh tempo agar tidak terus tertagih.

Sengketa & pembayaran: Batas waktu bayar invoice 7 hari (pembatalan otomatis untuk registrasi baru setelah 14 hari), dan sengketa hukum diselesaikan melalui Pengadilan Negeri Sukabumi.

Langkah Aman Sebelum Bayar
Karena ToS-nya terlalu ketat di atas kertas untuk proxy dan relay—meski kemungkinan ditulis untuk mencegah open proxy berbahaya dan mail relay spam—jangan bayar hanya berdasarkan asumsi. Kirimkan tiket atau email ke support@hypercloudhost.com supaya kamu punya konfirmasi tertulis yang merujuk langsung ke pasal ToS mereka:

Plaintext
Halo tim HyperCloudHost,

Saya berencana memesan VPS Indonesia paket Hyper 1c1g (Jakarta Cyber, Ubuntu 24.04 LTS, Rp27.000/bulan) hanya untuk reverse tunnel / port forwarding (WireGuard atau frp) trafik game Minecraft Java (TCP 25565) dan Bedrock (UDP 19132) menuju server pribadi di rumah. Jadi tidak ada server game maupun open proxy publik yang di-host di VPS tersebut.

Setelah membaca ToS (pemutakhiran 4 November 2026), saya melihat adanya klausul larangan "server game", "aplikasi hosting server proxy", dan "relay tidak resmi" di bagian Penangguhan dan Pemberhentian. Mohon konfirmasi tertulis sebelum saya melakukan pembayaran:
1. Apakah penggunaan private reverse tunnel (frp/WireGuard) untuk meneruskan trafik Minecraft ke server rumah diizinkan pada paket Hyper 1c1g?
2. Berapa batas wajar penggunaan bandwidth bulanan (FUP) pada jaringan shared 1 Gbps tersebut, dan bagaimana tindakan pihak HyperCloudHost apabila IP VPS menerima serangan DDoS?
3. Apakah harga Rp27.000/bulan berlaku tetap saat perpanjangan atau kembali ke harga normal Rp30.000?

Terima kasih.
Jika mereka membalas mengizinkan secara jelas, risiko finansialnya terukur (Rp 27.000/bulan dan tidak ada data penting di VPS tersebut). Sebaliknya, jika jawabannya melarang atau mengambang, lebih aman lewati HyperCloudHost dan pilih penyedia VPS Indonesia/Singapura lain yang memang terang-terangan mengizinkan VPN/tunneling atau game server.

Kalau sudah dapat balasan dari CS mereka (atau kalau kamu mau saya bantu bandingkan alternatif VPS Indonesia/Singapura yang ramah tunnel di kisaran harga serupa), kirim saja ke sini.

kalau begitu saya ingin memakai azure for student saja

Pilihan yang pas untuk menggantikan playit.gg tanpa kartu kredit dan tanpa biaya bulanan di awal, selama nanti batas kredit dan pemakaian egress-nya tetap dipantau. Dengan VM kecil di Azure, play.evdev.my.id bisa mengarah langsung ke IPv4 statis tanpa :port dan tanpa filter handshake hostname.

Berikut urutan langkah dari pendaftaran hingga VM siap dipasangi relay untuk Velocity (25565/TCP) dan Geyser (19132/UDP):

1. Daftar & Verifikasi Azure for Students
Buka halaman pendaftaran resmi Azure for Students dan masuk menggunakan akun Microsoft kamu.

Pada tahap verifikasi akademik, masukkan email kampus Politeknik Negeri Madiun yang aktif. Tidak perlu memasukkan kartu kredit maupun debit.

Jika email kampus tidak langsung dikenali oleh sistem verifikasi otomatis Azure, daftar terlebih dahulu ke GitHub Student Developer Pack menggunakan dokumen bukti status mahasiswa (seperti KTM atau surat keterangan aktif kuliah), lalu klaim benefit Azure for Students dari sana.

Setelah verifikasi berhasil, pastikan di Azure Portal → Subscriptions muncul langganan bernama Azure for Students dengan kredit awal $100.

2. Buat VM Relay di Azure Portal
Buka menu Virtual machines → Create → Azure virtual machine, lalu sesuaikan pengaturan berikut:

Subscription: Azure for Students

Region: Prioritaskan Indonesia Central (Jakarta) atau Southeast Asia (Singapura). (Sebagian akun Azure for Students membatasi daftar region lewat kebijakan langganan; jika keduanya tidak muncul atau ditolak saat deploy, pilih region Asia terdekat yang diizinkan akunmu.)

Image: Ubuntu Server 24.04 LTS (sesuaikan arsitektur x64 untuk B2ats v2 atau Arm64 untuk B2pts v2)

Size: Standard_B2ats_v2 (AMD x64, 2 vCPU, 1 GiB RAM) atau Standard_B2pts_v2 (Arm64, 2 vCPU, 1 GiB RAM) — keduanya masuk kuota gratis 750 jam/bulan selama 12 bulan pertama. Cek pastikan ukuran tersebut tersedia dan masuk alokasi gratis di tab Size sebelum lanjut. (Sebagai cadangan, B1s juga termasuk kuota 750 jam/bulan.)

Authentication type: SSH public key (jauh lebih aman dibanding login password untuk VPS publik). Simpan file .pem yang diunduh dengan aman.

OS disk (tab Disks): Pilih Standard HDD atau Standard SSD dengan kapasitas minimum yang ditawarkan image (hindari Premium SSD jika ingin kredit $100 lebih awet).

Public IP (tab Networking): Buat IPv4 publik baru (SKU Standard, assignment Static). Jika muncul opsi Routing preference, pilih Internet (bukan Microsoft network) agar tarif kelebihan trafik di atas 100 GB/bulan sedikit lebih hemat ($0.11/GB dibanding $0.12/GB di region Asia).

Auto-shutdown (tab Management): Pastikan dimatikan agar VM tidak ikut mati otomatis setiap malam.

(Buat satu VM dan satu IP publik saja supaya tidak terkena tagihan IP ganda.)

3. Buka Port Firewall (Network Security Group)
Setelah VM selesai dibuat (deployment succeeded), buka halaman VM → Networking → Network settings, lalu tambahkan aturan Inbound port rules berikut (biarkan rule SSH port 22 tetap ada):

Port Tujuan	Protokol	Fungsi	Catatan Keamanan
25565	TCP	Minecraft Java (Velocity)	Source: Any
19132	UDP	Minecraft Bedrock (Geyser)	Source: Any
7000	TCP	Kanal kontrol frp (jika pakai frp)	Pakai token kuat; idealnya batasi Source ke IP publik server rumah jika statis
51820	UDP	Tunnel WireGuard (hanya jika memilih WireGuard)	Pilih salah satu saja (7000/TCP atau 51820/UDP)
4. Pasang Pengingat Kredit $100/Tahun
Karena IPv4 publik statis dikenai tarif sekitar $0.005/jam (≈ $3.65/bulan atau ~$44/tahun), sisa kredit untuk disk dan kelebihan egress di atas 100 GB/bulan adalah sekitar $56/tahun. Supaya tidak kecolongan kalau ada lonjakan trafik pemain atau serangan flood:

Buka Cost Management + Billing → Budgets di Azure Portal.

Buat budget tahunan dengan batas $100 dan aktifkan notifikasi email di ambang 50% ($50), 80% ($80), dan 90% ($90).

Jika suatu saat kredit habis, layanan Azure for Students akan berhenti sementara alih-alih menagih kartu.

5. Rencana Koneksi ke Server evknz & Cloudflare
Untuk menghubungkan VM Azure ini ke server Ubuntu evknz yang sudah menjalankan Docker (Pterodactyl), cloudflared, dan Tailscale, frp adalah pilihan paling aman dan minim risiko bentrok routing dibanding WireGuard:

Server evknz cukup membuka satu koneksi keluar ke port 7000/TCP Azure tanpa mengubah tabel routing sistem maupun mengganggu kontainer Docker dan akses Tailscale (100.77.122.17).

Di sisi DNS Cloudflare (evdev.my.id), nanti cukup ganti record CNAME play menjadi record A (DNS only / awan abu-abu) mengarah ke IPv4 statis Azure, lalu hapus record SRV _minecraft._tcp.play.evdev.my.id lama setelah tunnel aktif. Satu domain play.evdev.my.id sekaligus bisa menangani Java (25565/TCP) dan Bedrock (19132/UDP), sehingga kedua tunnel playit.gg bisa dilepas.

(Catatan kecil soal IP asli pemain: frp mendukung PROXY protocol v2 untuk Velocity, tetapi kalau haproxy-protocol = true diaktifkan di velocity.toml, koneksi ping/join langsung via Tailscale 100.77.122.17:25565 tanpa header PROXY akan ikut ditolak. Sebaiknya kita pastikan tunnel dasar jalan mulus dulu sebelum memutuskan fitur tersebut.)

Kalau akun Azure for Students dan VM-nya nanti sudah aktif, kabari arsitektur VM yang kamu pilih (x64 B2ats v2 atau Arm64 B2pts v2) beserta pilihan tunnel-nya (frp atau WireGuard) agar saya langsung siapkan skrip pemasangan dan konfigurasinya untuk VPS Azure serta server evknz.

Akun Azure for Students kamu sudah aktif sepenuhnya di halaman Education | Overview: kredit tersedia $100 out of $100, masa berlaku 365 hari hingga 18/12/2027, dan biaya Desember masih $0.00.   
image_ed7c3d.png

Jangan klik kartu Azure Virtual Machines – Windows di bagian Free Services, karena untuk relay frp kita membutuhkan Ubuntu Linux agar ringan dan mudah dikonfigurasi. Lanjutkan pembuatan VM dan firewall dengan langkah berikut:   
image_ed7c3d.png

1
Buka halaman pembuatan Virtual Machine
1 menit
Klik kolom pencarian atas bertuliskan Search resources, services, and docs (G+/), ketik Virtual machines, lalu buka hasil Virtual machines. Setelah itu klik Create → Azure virtual machine.

Verifikasi: Formulir Create a virtual machine terbuka pada tab Basics.

2
Isi tab Basics sesuai spesifikasi relay
3 menit
Atur parameter berikut secara berurutan:

Subscription: Azure for Students

Resource group: klik Create new lalu beri nama (misalnya rg-mc-relay)

Virtual machine name: misalnya vm-mc-relay

Region: prioritaskan (Asia Pacific) Indonesia Central atau (Asia Pacific) Southeast Asia (jika keduanya dibatasi kebijakan akun atau kapasitas penuh, pilih region Asia terdekat yang tersedia)

Availability options: No infrastructure redundancy required

Image: Ubuntu Server 24.04 LTS - x64 Gen2 (atau pilih Arm64 jika nanti memakai ukuran B2pts v2)

Size: pilih Standard_B2ats_v2 (x64, 2 vCPU, 1 GiB RAM) atau Standard_B1s (x64), atau Standard_B2pts_v2 jika memakai image Arm64 — pastikan VM architecture cocok dengan ukuran tersebut dan tidak menampilkan biaya per bulan yang tidak wajar

Authentication type: SSH public key, Username: azureuser (atau nama lain yang kamu ingat), SSH public key source: Generate new key pair, lalu catat nama key pair-nya

Verifikasi: Tidak ada pesan peringatan merah (policy/quota/not available) di bagian Region maupun Size pada tab Basics.

3
Atur Disks, Networking, dan matikan Auto-shutdown
2 menit
Klik Next : Disks lalu sesuaikan tiga tab berikut:

Disks → OS disk type: pilih Standard HDD atau Standard SSD dengan ukuran minimum bawaan image (hindari Premium SSD agar kredit $100 lebih awet).

Networking: pastikan Public IP membuat IPv4 baru (pastikan hanya ada satu IP publik), biarkan Public inbound ports mengizinkan SSH (22). Jika pada opsi Create public IP muncul pengaturan Routing preference, pilih Internet agar tarif kelebihan trafik keluar sedikit lebih hemat.

Management: pastikan Enable auto-shutdown dalam kondisi unchecked / mati supaya VM tidak mati sendiri setiap malam.

Lanjutkan ke Review + create → pastikan muncul tulisan Validation passed, lalu klik Create. Saat muncul jendela Generate new key pair, klik Download private key and create resource dan simpan file .pem tersebut di folder aman di laptopmu.

Verifikasi: File .pem berhasil terunduh, dan halaman status menampilkan Your deployment is complete setelah 1–3 menit.

4
Buka port relay di Network Security Group (NSG)
2 menit
Klik Go to resource untuk membuka halaman VM baru, catat Public IP address VM tersebut, lalu masuk ke Networking → Network settings → Create port rule → Inbound port rule. Tambahkan tiga aturan baru berikut (biarkan aturan SSH 22 tetap ada):

Minecraft Java (Velocity): Destination port 25565, Protocol TCP, Action Allow, Name Allow-MC-Java

Minecraft Bedrock (Geyser): Destination port 19132, Protocol UDP, Action Allow, Name Allow-MC-Bedrock

Kanal kontrol frp: Destination port 7000, Protocol TCP, Action Allow, Name Allow-FRP

Verifikasi: Ketiga aturan baru (25565/TCP, 19132/UDP, dan 7000/TCP) tampil di daftar Inbound port rules dengan ikon centang hijau (Allow).

5
Pasang peringatan Budget $100
2 menit
Kembali ke kolom pencarian atas, buka Cost Management + Billing → Budgets → Add. Isi jumlah budget 100 (siklus tahunan), lalu buat tiga kondisi notifikasi email (Forecasted atau Actual) di ambang 50% ($50), 80% ($80), dan 90% ($90).

Verifikasi: Budget baru berstatus aktif di daftar Budgets dengan alamat email notifikasi milikmu.

Catatan saat mencoba deploy: akun Azure for Students terkadang membatasi daftar region yang diizinkan pada subscription (Indonesia Central atau Southeast Asia bisa saja terkunci untuk sementara di sebagian akun baru). Jika muncul pesan error validasi policy, disallowed region, atau size not available pada tab Basics maupun Review + create, kirimkan screenshot pesannya agar langsung kita pilih region dan ukuran pengganti terbaik.

Setelah VM selesai dibuat, kirimkan region + ukuran (x64 atau Arm64) dan Public IP address VM-nya (atau cukup bilang sudah selesai jika tidak ingin menempelkan IP publik) supaya saya langsung buatkan perintah siap salin untuk memasang frp, menyambungkan server Ubuntu evknz, dan memindahkan DNS play.evdev.my.id di Cloudflare.

Di menu dropdown + Create tersebut, kotak yang sedang tersorot adalah Virtual machine scale set (VMSS)—opsi itu ditujukan untuk mengelola skala 1 hingga 1.000 VM dengan load balancing, bukan untuk satu VPS relay tunggal. Filter langganan kamu juga sudah mengarah ke Azure for Students, jadi kamu bisa langsung memilih opsi yang tepat:   
image_ed7f82.png

Klik opsi paling atas: Virtual machine.
Verifikasi: Halaman berpindah ke formulir Create a virtual machine pada tab Basics (jangan memilih Virtual machine scale set (VMSS)).

Di tab Basics, pastikan kolom utamanya terisi seperti ini sebelum menekan Next : Disks:

Subscription: Azure for Students

Resource group & Virtual machine name: buat baru (misalnya rg-mc-relay dan vm-mc-relay)

Region: prioritaskan (Asia Pacific) Indonesia Central atau (Asia Pacific) Southeast Asia

Image: Ubuntu Server 24.04 LTS - x64 Gen2 (atau versi Arm64 bila memilih ukuran Arm)

Size: Standard_B2ats_v2 / Standard_B1s (x64) atau Standard_B2pts_v2 (Arm64)

Authentication type: SSH public key (simpan file .pem saat pembuatan VM nanti)

Verifikasi: Tidak muncul peringatan merah terkait kebijakan (policy), kuota, atau ketersediaan ukuran pada kolom Region dan Size.

Kalau nanti di tab Basics muncul pesan error di Region atau pilihan Size-nya tidak tersedia/abu-abu, kirimkan saja tangkapan layarnya agar langsung kita pilih kombinasi yang didukung akunmu.

Dua hal di tab Basics saat ini perlu diubah sebelum lanjut: Availability zone masih terkunci di Zone 1 (sehingga muncul error This size is not available in zone 1. Zones '2' are supported.), dan kolom Size sedang terpilih Standard_D2s_v5 ($78.84/month) yang tidak termasuk kuota gratis serta akan menghabiskan kredit $100 dalam waktu singkat.   
image_ed8385.png
+ 1

Pengaturan lainnya yang sudah kamu isi—Resource group (New) vm-mcrelay, nama network-relay, Region (Asia Pacific) Indonesia Central, Image Ubuntu Server 24.04 LTS - x64 Gen2, Authentication type SSH public key, dan Username azureuser—sudah sesuai. Perbaiki kedua bagian tadi dengan urutan berikut:   
image_ed8385.png
+ 1

1
Ubah Availability options agar tidak terikat ke Zone 1
1 menit
Pada bagian Instance details, klik dropdown Availability options lalu ubah dari Availability zone menjadi No infrastructure redundancy required (jika kamu tetap ingin memakai availability zone, ubah Availability zone menjadi Zone 2).

Verifikasi: Error merah terkait zone 1 menghilang dari bawah kolom Size (atau daftar ukuran menjadi terbuka tanpa pesan konflik zona).

2
Ganti Size dari Standard_D2s_v5 ke seri B (free tier)
2 menit
Jangan menekan Review + create selama Size masih Standard_D2s_v5 ($78.84/month). Klik tautan biru See all sizes tepat di bawah dropdown Size, lalu lakukan salah satu pilihan ini:

Cari Standard_B2ats_v2 (2 vCPU, 1 GiB RAM, arsitektur x64), pilih barisnya, lalu klik Select.

Jika Standard_B2ats_v2 tidak muncul atau abu-abu, cari Standard_B1s (jika tidak terlihat juga, ubah dulu Security type dari Trusted launch virtual machines menjadi Standard karena beberapa region tidak mengizinkan Trusted Launch pada B1s).

Jika keduanya tidak tersedia di (Asia Pacific) Indonesia Central, ubah Region ke (Asia Pacific) Southeast Asia, lalu ulangi pencarian B2ats_v2 (atau ubah Image dan VM architecture ke Arm64 untuk memilih Standard_B2pts_v2).

Verifikasi: Kolom Size kini menampilkan Standard_B2ats_v2, Standard_B1s, atau Standard_B2pts_v2, dan harga estimasinya bukan $78.84/month lagi.

3
Selesaikan tab Disks, Networking, dan Management
2 menit
Biarkan SSH public key dan azureuser tetap seperti sekarang, gulir sedikit ke bawah lalu pastikan opsi Public inbound ports mengizinkan SSH (22) dan Key pair name sudah terisi. Klik Next untuk lanjut memeriksa tiga tab berikut:

Disks: ubah OS disk type ke Standard HDD atau Standard SSD (hindari Premium SSD).

Networking: pastikan hanya ada 1 Public IPv4 baru (jika ada opsi Routing preference, pilih Internet).

Management: pastikan Enable auto-shutdown dalam kondisi tidak dicentang / mati.

Verifikasi: Ikon silang merah pada tab Basics hilang, dan saat masuk ke tab Review + create muncul pesan hijau Validation passed.

Kalau saat membuka See all sizes tidak ada satu pun seri B (B2ats_v2, B1s, maupun B2pts_v2) yang tersedia di Indonesia Central maupun Southeast Asia (atau muncul pesan merah lain), kirimkan tangkapan layar daftar See all sizes tersebut agar langsung kita pilih ukuran paling hemat yang diizinkan oleh akunmu.

Perubahan Availability options menjadi No infrastructure redundancy required sudah tepat, dan tanda silang merah pada tab Basics sekarang sudah hilang. Untuk menu dropdown Security type yang sedang terbuka, pilihan terbaiknya bergantung pada ukuran VM seri B yang tersedia di (Asia Pacific) Indonesia Central:   
image_ed86ea.png

Pilih Standard jika kamu ingin memastikan ukuran Standard_B1s muncul atau apabila ukuran seri B tidak tampil saat menggunakan mode keamanan lain (paling minim hambatan kompatibilitas untuk VM relay).

Biarkan di Trusted launch virtual machines jika kamu ingin langsung mencoba Standard_B2ats_v2 (x64) atau Standard_B2pts_v2 (Arm64), karena keduanya umumnya sudah mendukung fitur keamanan Gen 2 tersebut.

Jangan pilih Confidential virtual machines karena opsi itu ditujukan untuk beban kerja terenkripsi khusus dengan pilihan ukuran yang lebih mahal dan tidak termasuk alokasi gratis.   
image_ed86ea.png

Lanjutkan pengaturan di tab Basics dengan urutan berikut:

1
Tutup pilihan Security type
10 detik
Klik Trusted launch virtual machines terlebih dahulu (atau langsung pilih Standard jika memang berniat mencari Standard_B1s) agar dropdown tertutup dan kolom di bawahnya kembali terlihat.

Verifikasi: Dropdown tertutup dan kolom Image, VM architecture, serta Size terlihat kembali dengan normal.

2
Buka See all sizes dan pilih ukuran VM free tier
1–2 menit
Pastikan Image tetap Ubuntu Server 24.04 LTS dan VM architecture sesuai (x64 untuk B2ats_v2/B1s, atau Arm64 untuk B2pts_v2), lalu klik tautan biru See all sizes di bawah kolom Size. Cari Standard_B2ats_v2 atau Standard_B1s (jika tidak ketemu atau abu-abu saat masih memakai Trusted launch virtual machines, tutup jendela tersebut dan ganti Security type ke Standard, lalu buka See all sizes lagi). Klik baris ukurannya lalu tekan Select.

Verifikasi: Kolom Size berubah menampilkan salah satu seri B (Standard_B2ats_v2, Standard_B1s, atau Standard_B2pts_v2) tanpa pesan error merah di bawahnya.

3
Lanjutkan ke tab Disks, Networking, dan Management
2 menit
Klik Next untuk memastikan tiga setelan inti sebelum menekan Review + create: pada Disks pilih Standard HDD atau Standard SSD, pada Networking pastikan hanya membuat 1 Public IPv4 (dengan SSH (22) diizinkan dan Routing preference Internet jika tersedia), dan pada Management pastikan Enable auto-shutdown tidak dicentang.

Verifikasi: Halaman Review + create menampilkan status hijau Validation passed sebelum kamu menekan Create.

Kalau setelah membuka See all sizes pilihan B2ats_v2, B1s, maupun B2pts_v2 ternyata tidak ada atau tidak bisa diklik di region Indonesia Central, kirimkan tangkapan layar daftar See all sizes tersebut agar langsung kita pilihkan kombinasi region atau ukuran paling hemat yang tersedia di akunmu.   
image_ed86ea.png

pilihkan size terbaik untukku

Pilih Standard_B2ats_v2 (seri Basv2, AMD x64, 2 vCPU, 1 GiB RAM).

Dari ketiga ukuran VM yang termasuk kuota gratis 750 jam/bulan pada Azure for Students, Standard_B2ats_v2 adalah pilihan paling pas untuk form kamu sekarang (Region: Indonesia Central, Image: Ubuntu Server 24.04 LTS - x64 Gen2, VM architecture: x64) dan beban relay play.evdev.my.id (frp atau WireGuard untuk 25565/TCP + 19132/UDP):

Ukuran VM	Spesifikasi	Arsitektur	Kuota Gratis & Harga Reguler (Indonesia Central)	Catatan untuk Relay Kamu
Standard_B2ats_v2 (Terbaik)	2 vCPU, 1 GiB RAM, base CPU 20%, max bandwidth 6.250 Mbps	AMD (x64)	750 jam/bulan (~$0,0107/jam jika ditagih)	Langsung cocok dengan image x64 kamu sekarang, punya 2 vCPU untuk trafik relay bersamaan, dan tercatat tersedia di indonesiacentral
Standard_B2pts_v2 (Cadangan 2)	2 vCPU, 1 GiB RAM, base CPU 20%, max bandwidth 6.250 Mbps	Ampere Altra (Arm64)	750 jam/bulan	Wajib ganti Image dan VM architecture ke Arm64; kuota student untuk seri Bpsv2 sering dibatasi di region tertentu
Standard_B1s (Cadangan 1)	1 vCPU, 1 GiB RAM	Intel (x64)	750 jam/bulan (~$0,012/jam jika ditagih)	Tetap cukup untuk relay ringan, tapi hanya 1 vCPU dan lebih tua dibanding B2ats_v2
Kenapa Langsung Standard_B2ats_v2?
Tidak perlu ubah settingan yang sudah benar: Kamu tidak perlu mengganti Image ke Arm64 dan semua biner frp / tool Linux x64 langsung jalan tanpa penyesuaian arsitektur.

Satu VM 24/7 masih masuk kuota gratis: Sebulan penuh 31 hari berjumlah 744 jam, sehingga menjalankan satu Standard_B2ats_v2 non-stop masih masuk batas 750 jam/bulan (asal jangan membuat dua VM dengan ukuran yang sama bersamaan).

Hindari Standard_D2s_v5 ($78.84/month): Ukuran itu di luar kuota gratis dan akan cepat menghabiskan kredit $100 kamu.

Langkah Langsung di Layar Sekarang
Tutup dropdown Security type dengan tetap memilih Trusted launch virtual machines.

Klik See all sizes, ketik B2ats_v2, pilih baris Standard_B2ats_v2, lalu klik Select.

Jika Standard_B2ats_v2 ternyata terkunci kuota/tidak muncul di akunmu:

Coba Standard_B1s (kalau tidak kelihatan juga saat mode Trusted launch, ganti Security type ke Standard, lalu buka See all sizes lagi).

Kalau keduanya tetap tidak tersedia di Indonesia Central, baru pertimbangkan Standard_B2pts_v2 (ganti Image dan VM architecture ke Arm64, dan jika perlu ubah Region ke Southeast Asia atau region Asia terdekat yang mengizinkan kuota Bpsv2/Basv2).

Setelah memilih size, pastikan saja di tab Disks memakai Standard HDD atau Standard SSD (bukan Premium SSD), di Networking hanya ada 1 Public IPv4, dan Enable auto-shutdown di Management mati. Kalau Standard_B2ats_v2 muncul atau justru keluar error kuota saat dipilih, kabari saja atau kirim tangkapan layarnya.

Pilihan B2ats_v2 (2 vCPU, 1 GiB RAM, Ubuntu Server 24.04 LTS) di region Indonesia Central sudah muncul tanpa error kuota atau zona, dan barisnya sudah tersorot (Current size: Standard_B2ats_v2).   
image_edd9ff.png

Angka $7.81 pada kolom Cost per month adalah estimasi harga reguler sebelum potongan kuota gratis Azure for Students (750 jam/bulan selama 12 bulan pertama). Selama kamu hanya menyalakan satu VM B2ats_v2 (sebulan 31 hari berjumlah 744 jam), biaya compute-nya tetap $0—yang nantinya mengurangi kredit $100 adalah Public IPv4 statis, OS disk, dan trafik egress di atas 100 GB/bulan. Tidak perlu mengklik tautan (Customize) di kolom vCPU, dan abaikan label Premium disk: Supported karena kita tetap akan memilih disk standar di langkah berikutnya agar kredit lebih awet.   
image_edd9ff.png

1
Konfirmasi pilihan B2ats_v2
10 detik
Langsung klik tombol biru Select di pojok kiri bawah untuk menyimpan pilihan Standard_B2ats_v2.

Verifikasi: Layar kembali ke tab Basics dan kolom Size sudah menampilkan Standard_B2ats_v2 tanpa peringatan merah di bawahnya.

2
Periksa bagian bawah tab Basics
30 detik
Gulir ke bagian bawah tab Basics dan pastikan tiga setelan berikut sudah benar sebelum menekan Next:

Authentication type: SSH public key dengan Username azureuser dan Key pair name sudah terisi.

Public inbound ports: pilih Allow selected ports, lalu centang SSH (22).

Verifikasi: Tidak ada ikon silang merah pada judul tab Basics, dan halaman berpindah ke tab Disks.

3
Atur Disks, Networking, dan Management agar hemat kredit
2 menit
Periksa tiga tab berikut secara berurutan:

Disks → OS disk type: ubah dari Premium SSD (jika terpilih) menjadi Standard HDD atau Standard SSD dengan ukuran minimum bawaan image.

Networking: pastikan hanya membuat 1 Public IPv4 baru (jika pada pengaturan IP muncul opsi Routing preference, pilih Internet). Biarkan rule SSH (22) tetap aktif.

Management: pastikan opsi Enable auto-shutdown tidak dicentang / mati supaya VM tidak mati otomatis setiap malam.

Verifikasi: Ketiga tab tersimpan tanpa pesan error validasi, lalu tombol Review + create bisa ditekan.

4
Validasi, buat VM, dan simpan file kunci SSH
2–3 menit
Klik Review + create. Setelah muncul status hijau Validation passed, klik Create. Saat jendela Generate new key pair muncul, klik Download private key and create resource dan simpan file .pem tersebut di folder aman di laptopmu.

Verifikasi: File .pem berhasil terunduh, dan dalam 1–3 menit halaman status menampilkan Your deployment is complete.

Setelah deployment selesai, klik Go to resource untuk mencatat Public IP address VM-nya, lalu buka Networking → Network settings untuk membuka port 25565/TCP, 19132/UDP, dan 7000/TCP. Jika di tab Disks, Networking, atau Review + create muncul pesan error atau pilihan yang membingungkan, kirimkan tangkapan layarnya—atau langsung kabari kalau VM sudah aktif agar saya buatkan perintah pemasangan frp untuk Azure dan server evknz.

ini gimana

Biarkan kotak Run with Azure Spot discount tidak dicentang. Kotak penjelasan yang sedang terbuka hanya muncul karena kursor mengarah ke ikon (i) di sebelahnya.   
image_eddd5c.png

Alasan tidak perlu mengaktifkannya untuk relay Minecraft:

Risiko mati mendadak: Sesuai keterangan di layar, Azure Spot memakai kapasitas cadangan dan sewaktu-waktu bisa ditarik kembali oleh Azure untuk beban kerja reguler (pay-as-you-go)—kalau diaktifkan, relay play.evdev.my.id bisa tiba-tiba mati dan memutus pemain yang sedang bermain.

Tidak menambah penghematan: Ukuran Standard_B2ats_v2 yang baru kamu pilih sudah masuk kuota gratis 750 jam/bulan di Azure for Students (sebulan 31 hari berjumlah 744 jam), sehingga biaya komputasinya sudah $0 tanpa diskon Spot.   
image_edd9ff.png
+ 1

Langkah berikutnya di layar ini:

Geser kursor keluar dari ikon (i) agar kotak keterangan menutup, lalu pastikan kolom Size tetap menampilkan Standard_B2ats_v2 dan kotak Run with Azure Spot discount tetap kosong. Verifikasi: Kotak di samping Run with Azure Spot discount tidak bertanda centang dan tidak ada peringatan merah di bawah kolom Size.

Biarkan Authentication type tetap SSH public key dan Username tetap azureuser, lalu gulir sedikit ke bawah untuk memastikan Key pair name sudah terisi serta Public inbound ports mengizinkan SSH (22), kemudian klik tombol Next untuk membuka tab Disks. Verifikasi: Layar berpindah ke tab Disks tanpa tanda silang merah pada judul tab Basics.   
image_edd9ff.png
+ 1

Kalau nanti sudah di tab Disks atau Networking dan ada pilihan yang ingin dipastikan sebelum menekan Review + create, kirim saja tangkapan layarnya.

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 84 dari 151
FILE-INI          : part_084_dari_151.md
KATA-GLOBAL       : #340,355 s.d. #344,911 dari 650,101 kata
SHA256-ISI        : 271de5b8075d
ID-KELUAR         : [BATAS-084]  --> cocokkan dengan ID-MASUK di awal part_085_dari_151.md
BERLANJUT-KE      : part_085_dari_151.md (dimulai di kata global #344,912)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... dan ada pilihan yang ingin dipastikan sebelum menekan Review + create, kirim saja tangkapan layarnya."
AWAL-BAGIAN-BARU  : "Semua pengaturan yang terlihat di bagian Administrator account saat ini sudah tepat dan tidak ada ..."
=============================================================== -->
