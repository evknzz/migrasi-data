<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 85 dari 151
FILE-INI          : part_085_dari_151.md
KATA-GLOBAL       : #344,912 s.d. #349,504 dari 650,101 kata (4,593 kata)
SHA256-ISI        : d430d6fe4f2e
ID-MASUK          : [BATAS-084]  <-- cocokkan dengan ID-KELUAR di akhir part_084_dari_151.md
TERSAMBUNG-DARI   : part_084_dari_151.md (berakhir di kata global #344,911)
AKHIR-BAGIAN-LALU : "... dan ada pilihan yang ingin dipastikan sebelum menekan Review + create, kirim saja tangkapan layarnya."
AWAL-BAGIAN-INI   : "Semua pengaturan yang terlihat di bagian Administrator account saat ini sudah tepat dan tidak ada ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Semua pengaturan yang terlihat di bagian Administrator account saat ini sudah tepat dan tidak ada yang perlu diubah lagi. Kotak Run with Azure Spot discount sudah tidak dicentang, Authentication type memakai SSH public key dengan username azureuser, SSH public key source memilih Generate new key pair, dan nama kuncinya network-relay_key sudah rapi. Untuk SSH Key Type, pilihan RSA SSH Format yang aktif sudah aman dan kompatibel di Windows maupun Linux—opsi Ed25519 SSH Format juga boleh dipakai jika ingin kunci yang lebih pendek, tetapi tidak wajib diganti.   
image_edddde.png

Bagian Inbound port rules di bawah masih terpotong, jadi ikuti langkah berikut untuk melanjutkan:   
image_edddde.png

1
Periksa bagian Inbound port rules di bawah Key pair name
15 detik
Gulir layar sedikit ke bawah tepat di bawah kolom Key pair name, lalu pastikan Public inbound ports memilih Allow selected ports dan SSH (22) sudah tercentang.

Verifikasi: Opsi SSH (22) tampil terpilih di bagian Select inbound ports tanpa pesan peringatan merah.

2
Masuk ke tab Disks dan pilih disk standar
30 detik
Klik tombol Next di pojok kiri bawah untuk membuka tab Disks. Pada OS disk type, ganti dari Premium SSD (jika itu pilihan bawaannya) menjadi Standard HDD atau Standard SSD supaya pemakaian kredit $100 lebih hemat.

Verifikasi: Judul tab Basics tidak memiliki ikon silang merah dan kolom OS disk type sudah menampilkan Standard HDD atau Standard SSD.

3
Cek tab Networking dan Management sebelum Create
1 menit
Klik Next ke Networking dan pastikan hanya ada 1 Public IPv4 baru (pilih Routing preference: Internet jika tersedia). Lanjut ke Management dan pastikan Enable auto-shutdown tidak dicentang. Saat nanti menekan Review + create → Create, unduh dan simpan file network-relay_key.pem di folder aman karena kunci tersebut akan dipakai untuk akses SSH ke VM.

Verifikasi: Halaman Review + create menampilkan status hijau Validation passed, dan file network-relay_key.pem berhasil terunduh ketika proses pembuatan VM dimulai.

Kalau ada pengaturan di tab Disks, Networking, atau Review + create yang ingin dipastikan sebelum menekan Create, kirim saja tangkapan layarnya.

Pada bagian Select inbound ports saat ini, HTTP (80) dan HTTPS (443) ikut terpilih bersama SSH (22). Karena VM ini hanya berfungsi sebagai relay Minecraft (frp), kedua port web tersebut tidak diperlukan dan sebaiknya dimatikan agar permukaan serangan lebih kecil. Untuk kotak peringatan kuning mengenai "This will allow all IP addresses...", hal itu wajar dan aman diabaikan selama kamu memakai autentikasi SSH public key (bukan password).   
image_ede15d.png

Bagian SSH Key Type (RSA SSH Format) dan Key pair name (network-relay_key) sudah benar dan tidak perlu diubah.   
image_ede15d.png

1
Sisakan SSH (22) saja pada Select inbound ports
15 detik
Klik dropdown Select inbound ports yang menampilkan HTTP (80), HTTPS (443), SSH (22), lalu hilangkan centang pada HTTP (80) dan HTTPS (443) sehingga hanya SSH (22) yang tetap aktif. Port relay Minecraft (25565/TCP, 19132/UDP) dan frp (7000/TCP) memang tidak ada di dropdown ini dan akan kita buka setelah VM selesai dibuat.

Verifikasi: Kolom Select inbound ports hanya menampilkan SSH (22) (kotak peringatan kuning tetap muncul dan itu normal).

2
Pindah ke tab Disks dan pilih disk standar
30 detik
Klik tombol Next di pojok kiri bawah untuk berpindah ke tab Disks. Pada OS disk type, ganti dari Premium SSD (jika menjadi pilihan bawaan) menjadi Standard HDD atau Standard SSD dengan kapasitas minimum agar kredit $100 lebih awet.

Verifikasi: Tidak ada ikon silang merah pada judul tab Basics, dan pada tab Disks pilihan OS disk type sudah menunjukkan Standard HDD atau Standard SSD.

3
Cek cepat tab Networking dan Management
1 menit
Klik Next ke tab Networking dan pastikan hanya membuat 1 Public IPv4 baru (jika ada pilihan Routing preference, pilih Internet). Lalu buka tab Management dan pastikan Enable auto-shutdown tidak dicentang sebelum lanjut ke Review + create.

Verifikasi: Tab Review + create menampilkan status hijau Validation passed.

Kalau ada opsi di tab Disks atau Networking yang ingin kamu pastikan dulu sebelum menekan Review + create → Create, kirimkan saja tangkapan layarnya.

jadi begini saja?

Ya, bagian Basics sudah pas: SSH (22) aktif sendiri sementara HTTP (80) dan HTTPS (443) sudah kosong, Key pair name terisi network-relay_key dengan format RSA SSH Format, dan tidak ada ikon error merah pada tab Basics.   
image_ede445.png

Lanjutkan ke pembuatan VM dengan tiga langkah berikut:

1
Tutup dropdown lalu atur tab Disks
30 detik
Klik area kosong atau tombol Next di pojok kiri bawah untuk menutup daftar port dan masuk ke tab Disks. Pada OS disk type, pilih Standard HDD atau Standard SSD (hindari Premium SSD agar kredit $100 lebih awet).

Verifikasi: Tab aktif berpindah ke Disks dan kolom OS disk type sudah menampilkan Standard HDD atau Standard SSD.

2
Cek tab Networking dan Management
1 menit
Klik Next ke tab Networking, lalu pastikan hanya ada 1 Public IPv4 baru (jika ada pilihan Routing preference, pilih Internet). Lanjut ke tab Management, pastikan Enable auto-shutdown tidak dicentang agar VM tidak mati sendiri setiap malam.

Verifikasi: Hanya terdapat satu IPv4 publik baru di Networking dan kotak Enable auto-shutdown kosong di Management.

3
Jalankan Review + create dan simpan file kunci SSH
2–3 menit
Klik Review + create (tab Monitoring, Advanced, dan Tags boleh dibiarkan bawaan). Setelah validasi lolos, klik Create, lalu tekan Download private key and create resource untuk mengunduh file network-relay_key.pem dan simpan di folder aman.

Verifikasi: Muncul pesan hijau Validation passed, file network-relay_key.pem terunduh, dan dalam 1–3 menit halaman status menampilkan Your deployment is complete.

Kalau di tab Disks atau Networking ada pilihan yang ingin kamu pastikan dulu sebelum menekan Create, kirim saja tangkapan layarnya—atau langsung kabari kalau deployment sudah selesai agar kita buka port 25565/TCP, 19132/UDP, dan 7000/TCP lalu pasang frp.

Pada tab Disks ini, satu-satunya pengaturan yang perlu diubah adalah OS disk type yang saat ini masih terpilih Premium SSD, sementara Standard_B2ats_v2 sudah tersimpan dengan benar (terlihat dari keterangan Ultra disk) dan tab Basics tidak memiliki tanda error.   
image_ede4e0.png

1
Ganti OS disk type ke disk standar
15 detik
Klik dropdown OS disk type yang menampilkan Premium SSD, lalu ubah menjadi Standard HDD (paling hemat untuk kredit $100) atau Standard SSD (tetap lebih hemat daripada Premium SSD, dengan respons apt update dan reboot yang lebih cepat). Untuk fungsi relay ringan seperti frp yang hampir tidak membaca/menulis file ke disk, keduanya sudah sangat cukup.

Verifikasi: Kolom OS disk type menampilkan Standard HDD atau Standard SSD (bukan Premium SSD).

2
Biarkan pengaturan OS disk dan Data disks lainnya tetap bawaan
10 detik
Pastikan bagian lain di tab ini tidak diubah:

Encryption at host: biarkan tidak dicentang (memang belum terdaftar di subscription ini).

OS disk size: biarkan Image default (30 GiB), sudah lebih dari cukup untuk Ubuntu Server dan frp.

Delete with VM: pastikan tetap dicentang agar disk otomatis ikut terhapus jika suatu saat VM dihapus sehingga tidak menyedot kredit secara diam-diam.

Enable Ultra Disk compatibility: biarkan tidak dicentang.

Key management: biarkan Platform-managed key.

Data disks: tidak perlu menambah disk tambahan.

Verifikasi: Hanya Delete with VM yang bertanda centang dan tidak ada disk tambahan di bawah Data disks.

3
Lanjut ke tab Networking
30 detik
Klik tombol Next di pojok kiri bawah untuk membuka tab Networking. Di sana nanti cukup pastikan hanya membuat 1 Public IPv4 baru (jika muncul opsi Routing preference, pilih Internet) dan rule SSH (22) tetap aktif.

Verifikasi: Tab aktif berpindah ke Networking tanpa ikon silang merah pada tab Disks.

Kalau sudah masuk ke tab Networking dan ada opsi yang ingin dipastikan sebelum lanjut ke Management dan Review + create, kirimkan saja tangkapan layarnya.

Pengaturan Virtual network ((new) vnet-indonesiacentral-1 (vm-mcrelay)) dan Subnet ((new) snet-indonesiacentral-1 - 172.16.0.0/24) yang terlihat pada tab Networking sudah sesuai dan bisa dibiarkan bawaan, tanpa ikon error di tab Basics maupun Disks. Bagian Network interface di bawahnya masih terpotong, sementara banner biru di atas menunjukkan kamu sedang memakai tampilan pratinjau (Create-VM preview) yang beberapa fiturnya dibatasi.   
image_ede8bd.png

1
Gulir ke bawah dan periksa bagian Network interface
1 menit
Gulir layar ke bawah pada bagian Network interface lalu periksa opsi berikut (jika opsi Routing preference tidak muncul di mode pratinjau ini, biarkan bawaan saja—atau klik Click here to access the previous experience. di banner biru atas hanya jika ingin membuka pengaturan penuh):

Public IP: pastikan membuat 1 IPv4 publik baru (IP inilah yang nanti dipakai untuk play.evdev.my.id). Jika opsi Routing preference muncul di pengaturan IP, pilih Internet.

NIC network security group: biarkan Basic.

Public inbound ports: pastikan memilih Allow selected ports dan hanya SSH (22) yang dicentang.

Delete public IP and NIC when VM is deleted: centang opsi ini (jika tampil) agar IP publik tidak tertinggal dan terus memotong kredit $100 seandainya VM nanti dihapus.

Load balancing: biarkan None agar tidak terkena biaya layanan tambahan.

Verifikasi: Hanya ada satu IPv4 publik baru yang akan dibuat, port masuk hanya SSH (22), dan opsi load balancing dalam keadaan mati.

2
Matikan Auto-shutdown di tab Management
30 detik
Klik tombol Next di pojok kiri bawah untuk masuk ke tab Management. Pastikan opsi Enable auto-shutdown tidak dicentang agar VM relay tidak mati otomatis setiap malam. Tab Monitoring, Advanced, dan Tags boleh dibiarkan bawaan.

Verifikasi: Kotak Enable auto-shutdown dalam kondisi kosong dan tidak ada tanda silang merah pada judul tab yang sudah dilewati.

3
Validasi dan buat VM
2–3 menit
Klik Review + create. Pastikan ringkasan menampilkan ukuran Standard_B2ats_v2, region Indonesia Central, dan OS disk standar (Standard HDD atau Standard SSD). Setelah muncul pesan hijau Validation passed, klik Create, lalu klik Download private key and create resource dan simpan file network-relay_key.pem di folder aman.

Verifikasi: File network-relay_key.pem berhasil terunduh, dan dalam 1–3 menit halaman status menampilkan Your deployment is complete.

Kalau kamu ingin memastikan isi bagian bawah tab Networking setelah digulir ke bawah sebelum lanjut—atau ada peringatan yang muncul di Review + create—kirimkan saja tangkapan layarnya.

Semua pengaturan yang terlihat pada bagian Network interface sudah benar: Public IP membuat satu IPv4 baru ((new) network-relay-ip), NIC network security group di Basic, Public inbound ports di Allow selected ports, dan Select inbound ports hanya SSH (22). Notifikasi "Public IP addresses have a nominal charge." memang normal karena IPv4 publik dikenai biaya per jam.   
image_edebcc.png

Kamu tidak wajib mengklik Create new di bawah Public IP untuk mengubah Routing preference—untuk relay Minecraft, membiarkannya di bawaan (Microsoft Global Network) justru lebih stabil untuk ping karena di wilayah Asia selisih tarif di atas kuota gratis 100 GB/bulan hanya $0.01/GB ($0.12/GB lewat jaringan Microsoft vs $0.11/GB lewat Internet / transit ISP), sementara jaringan ISP transit berisiko membuat latensi kurang konsisten. Jika kamu tetap ingin memaksa memakai rute Internet, pengaturannya harus diubah lewat Create new sekarang karena routing preference tidak bisa diganti setelah IP publik dibuat.

Lanjutkan sisa pengaturan yang belum terlihat di bawah layar dengan urutan ini:

1
Gulir ke bagian bawah tab Networking
30 detik
Gulir layar melewati kotak peringatan kuning di bawah Select inbound ports, lalu cek dua opsi terakhir:

Delete public IP and NIC when VM is deleted: centang opsi ini (jika tampil di tampilan pratinjau) agar IP publik tidak tertinggal dan tetap memotong kredit $100 seandainya VM nanti dihapus.

Load balancing: pastikan tidak dicentang / tetap None.

Verifikasi: Opsi penghapusan otomatis sudah tercentang (bila tersedia) dan tidak ada load balancer yang dipilih.

2
Matikan Auto-shutdown di tab Management
30 detik
Klik Next di pojok kiri bawah untuk membuka tab Management, lalu pastikan Enable auto-shutdown dalam kondisi tidak dicentang agar VM tetap online 24/7. Tab Monitoring, Advanced, dan Tags boleh dilewati dengan pengaturan bawaan.

Verifikasi: Kotak Enable auto-shutdown kosong dan tidak ada ikon silang merah pada judul tab sebelumnya.

3
Jalankan Review + create dan simpan kunci SSH
2–3 menit
Klik Review + create, pastikan ringkasan sesuai (Standard_B2ats_v2, Indonesia Central, OS disk standar), lalu tunggu muncul status hijau Validation passed. Klik Create, kemudian klik Download private key and create resource untuk menyimpan file network-relay_key.pem di folder aman.

Verifikasi: File network-relay_key.pem terunduh dan dalam 1–3 menit halaman status menampilkan Your deployment is complete.

4
Buka port relay setelah VM aktif
2 menit
Klik Go to resource, catat Public IP address VM, lalu buka Networking → Network settings dan tambahkan aturan masuk (Inbound port rule) untuk 25565/TCP (Java), 19132/UDP (Bedrock/Geyser), dan 7000/TCP (frp) sambil tetap membiarkan SSH (22) aktif.

Verifikasi: Ketiga aturan baru tampil dengan status Allow di daftar aturan masuk.

Jika saat menekan Review + create muncul pesan error validasi atau halaman berbeda dari dugaan, kirimkan tangkapan layarnya—atau langsung kabari kalau deployment sudah selesai agar kita lanjut memasang frp dan mengarahkan play.evdev.my.id di Cloudflare.

Pengaturan di bagian bawah tab Networking ini hampir semuanya sudah tepat—Public inbound ports berada di Allow selected ports dengan SSH (22), dan Load balancing options sudah di None. Satu-satunya yang perlu kamu ubah adalah kotak Delete public IP and NIC when VM is deleted yang saat ini masih belum dicentang.   
image_edece3.png

1
Centang penghapusan otomatis IP publik dan NIC
10 detik
Beri tanda centang pada Delete public IP and NIC when VM is deleted agar apabila suatu saat VM dihapus, IPv4 publiknya ikut terhapus dan tidak terus memotong kredit $100. Biarkan Enable accelerated networking tetap kosong (tidak diperlukan untuk relay ringan) dan Load balancing options tetap None.

Verifikasi: Kotak Delete public IP and NIC when VM is deleted tercentang, Enable accelerated networking kosong, dan Load balancing options tetap di None.

2
Pindah ke tab Management dan pastikan Auto-shutdown mati
20 detik
Klik tombol Next di pojok kiri bawah untuk masuk ke tab Management. Pastikan Enable auto-shutdown dalam kondisi tidak dicentang supaya VM tetap menyala 24/7. Tab Monitoring, Advanced, dan Tags cukup dibiarkan bawaan.

Verifikasi: Tidak ada ikon silang merah pada tab Networking, dan kotak Enable auto-shutdown di tab Management kosong.

3
Validasi di Review + create dan unduh kunci SSH
2–3 menit
Klik Review + create, pastikan tidak ada layanan tambahan di luar VM Standard_B2ats_v2, disk standar, dan satu IP publik, lalu klik Create setelah status Validation passed muncul. Saat diminta, klik Download private key and create resource untuk menyimpan file network-relay_key.pem di folder aman.

Verifikasi: File network-relay_key.pem terunduh dan dalam 1–3 menit halaman status menampilkan Your deployment is complete.

Kalau ada opsi di tab Management atau ringkasan Review + create yang ingin dipastikan sebelum menekan Create, kirimkan saja tangkapan layarnya—atau langsung kabari begitu VM aktif agar kita lanjut membuka port relay dan memasang frp.

Di tab Review + create, pembuatan VM tertahan oleh banner merah Validation failed. View error details → sehingga tombol Create masih nonaktif. Peringatan kuning tentang port SSH yang terbuka ke internet bukan penyebab kegagalan ini—itu hanya pengingat keamanan standar.   
image_edf787.png

Dari layar tersebut, satu-satunya kolom yang terlihat kosong adalah Preferred phone number di bagian TERMS, namun pada akun Azure for Students, penyebab yang lebih sering terjadi adalah pembatasan region atau kuota yang baru terlihat setelah detail error dibuka. (Keterangan harga 0.0107 USD/hr dengan Subscription credits apply adalah tarif dasar Standard_B2ats_v2 sebelum potongan kuota 750 jam/bulan, jadi bagian itu normal selama hanya ada satu VM aktif.)   
image_edf787.png

1
Buka detail pesan error
10 detik
Klik tautan merah Validation failed. View error details → di bagian atas halaman. Jangan menebak perubahan sebelum membaca kode error yang muncul di dalamnya.

Verifikasi: Panel samping atau jendela baru terbuka dan menampilkan pesan error spesifik (teks ringkasan atau detail JSON merah).

2
Isi kolom Preferred phone number
15 detik
Tutup panel error sejenak, lalu isi kolom Preferred phone number pada bagian TERMS dengan nomor telepon aktif (misalnya 08xxxxxxxxxx atau +628xxxxxxxxxx) karena kolom tersebut masih kosong. Jika validasi tidak berjalan ulang otomatis, klik Previous lalu klik Review + create kembali.

Verifikasi: Kolom Preferred phone number sudah terisi dan tunggu beberapa detik untuk melihat apakah banner merah hilang.

3
Sesuaikan pengaturan berdasarkan kode error
1–2 menit
Jika banner merah masih muncul setelah nomor telepon diisi, cocokkan kode error dari panel View error details dengan tabel di bawah ini, lalu ubah pengaturan yang diminta melalui tab Basics. Setelah selesai, kembali ke tab Review + create untuk memicu validasi ulang.

Verifikasi: Banner berubah menjadi hijau (Validation passed) dan tombol Create berubah biru serta dapat diklik.

Panduan Cepat Kode Error di View error details
Kode / Pesan Error	Penyebab Umum	Solusi Cepat
RequestDisallowedByAzure / policy	Kebijakan Azure for Students membatasi region yang boleh dipakai (sebagian akun baru belum diizinkan di Indonesia Central).	Lihat daftar region yang diizinkan di teks error tersebut, lalu ganti Region di tab Basics (biasanya ke (Asia Pacific) Southeast Asia atau region Asia terdekat yang ada di daftar).
SkuNotAvailable / AllocationFailed	Kapasitas Standard_B2ats_v2 sedang penuh di region tersebut.	Pindah Region ke (Asia Pacific) Southeast Asia, atau coba ukuran Standard_B1s (jika tidak muncul, ubah Security type menjadi Standard dulu).
QuotaExceeded / OperationNotAllowed	Kuota vCPU seri B untuk region pilihan sedang terkunci atau nol.	Pindah ke Southeast Asia, atau ganti ke seri B gratis lain (Standard_B1s untuk x64, atau Standard_B2pts_v2 dengan image Arm64).
Error terkait contact / phone / TERMS	Informasi kontak pada bagian TERMS belum valid.	Isi Preferred phone number memakai angka saja dengan kode negara +62 tanpa spasi, lalu buka ulang Review + create.
(Catatan: jika ternyata harus mengganti Region ke Southeast Asia, pastikan kamu memilih ulang Size ke Standard_B2ats_v2 / Standard_B1s dan mengecek ulang OS disk type di tab Disks agar tidak kembali ke Premium SSD.)

Jika isi View error details menampilkan pesan yang berbeda dari tabel di atas, kirimkan tangkapan layar (atau tempel teks errornya) ke sini agar langkah perbaikannya bisa langsung diarahkan dengan tepat.

{

"error": {

"code": "InvalidTemplateDeployment",

"details": [

{

"code": "RequestDisallowedByAzure",

"target": "network-relay564",

"message": "Resource 'network-relay564' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

},

{

"code": "RequestDisallowedByAzure",

"target": "network-relay-nsg",

"message": "Resource 'network-relay-nsg' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

},

{

"code": "RequestDisallowedByAzure",

"target": "network-relay-ip",

"message": "Resource 'network-relay-ip' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

},

{

"code": "RequestDisallowedByAzure",

"target": "network-relay",

"message": "Resource 'network-relay' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

},

{

"code": "RequestDisallowedByAzure",

"target": "vnet-indonesiacentral-1",

"message": "Resource 'vnet-indonesiacentral-1' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

}

],

"message": "The template deployment failed with multiple errors. Please see details for more information."

},

"details": {

"code": "InvalidTemplateDeployment",

"message": "The template deployment failed with multiple errors. Please see details for more information.",

"details": [

{

"code": "RequestDisallowedByAzure",

"target": "network-relay564",

"message": "Resource 'network-relay564' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

},

{

"code": "RequestDisallowedByAzure",

"target": "network-relay-nsg",

"message": "Resource 'network-relay-nsg' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

},

{

"code": "RequestDisallowedByAzure",

"target": "network-relay-ip",

"message": "Resource 'network-relay-ip' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

},

{

"code": "RequestDisallowedByAzure",

"target": "network-relay",

"message": "Resource 'network-relay' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

},

{

"code": "RequestDisallowedByAzure",

"target": "vnet-indonesiacentral-1",

"message": "Resource 'vnet-indonesiacentral-1' was disallowed by Azure: This policy maintains a set of best available regions where your subscription can deploy resources. The objective of this policy is to ensure that your subscription has full access to Azure services with optimal performance. Should you need additional or different regions, contact support.."

}

]

}

}

Error RequestDisallowedByAzure pada kelima resource sekaligus (network-relay, network-relay564, network-relay-ip, network-relay-nsg, dan vnet-indonesiacentral-1) berarti kebijakan langganan (Azure Policy) di akun Azure for Students kamu memblokir region Indonesia Central. Ini murni pembatasan daftar region oleh Azure—bukan kesalahan pada spesifikasi Standard_B2ats_v2, konfigurasi disk, maupun kunci SSH.

Kamu tidak perlu mengulang dari nol dan tidak perlu menghubungi support dulu; cukup cek daftar region yang diizinkan akunmu, lalu pindahkan region VM ke salah satu region terdekat dari daftar tersebut:

1
Cek daftar region yang diizinkan di Azure Policy
1 menit
Buka Azure Portal di tab browser baru (agar form Create a virtual machine yang sudah kamu isi tidak hilang). Di kolom pencarian atas, ketik Policy, buka layanan Policy, lalu masuk ke menu kiri Authoring → Assignments. Cari assignment yang membatasi lokasi deployment (biasanya bernama Allowed resource deployment regions atau Allowed locations pada Scope Azure for Students), klik namanya, lalu periksa bagian atau tab Parameters untuk melihat daftar kode region yang diizinkan (misalnya pada parameter listOfAllowedLocations).

Verifikasi: Kamu melihat daftar pasti region mana saja yang diizinkan oleh langganan Azure for Students milikmu.

2
Ganti Region di tab Basics
30 detik
Kembali ke tab Create a virtual machine → buka tab Basics, lalu ubah Region dari (Asia Pacific) Indonesia Central ke region Asia-Pasifik terdekat yang muncul di daftar kebijakan tadi (lihat tabel prioritas di bawah). Pastikan Availability options tetap No infrastructure redundancy required.

Verifikasi: Kolom Region sudah menampilkan region baru yang tercantum pada daftar Allowed resource deployment regions.

3
Periksa ulang Size, Disks, dan Networking yang ter-reset
1–2 menit
Mengganti region di Azure Portal sering mengembalikan sebagian opsi ke nilai bawaan, jadi cek kembali empat titik ini:

Basics → Size: pastikan Standard_B2ats_v2 masih terpilih (jika kosong atau tidak tersedia di region baru, pilih Standard_B1s—ubah Security type ke Standard dulu bila tidak muncul—atau ganti Image + VM architecture ke Arm64 lalu pilih Standard_B2pts_v2). Pastikan Select inbound ports tetap SSH (22) saja.

Disks → OS disk type: pastikan kembali ke Standard HDD atau Standard SSD (bukan Premium SSD), dan Delete with VM tetap tercentang.

Networking: pastikan Virtual network sudah ikut berubah mengikuti region baru (tidak lagi vnet-indonesiacentral-1), Delete public IP and NIC when VM is deleted tetap tercentang, Load balancing options tetap None, dan Select inbound ports tetap SSH (22).

Management: pastikan Enable auto-shutdown tetap tidak dicentang.

Verifikasi: Tidak ada lagi teks indonesiacentral pada tab Networking, kolom Size tetap seri B gratis, dan OS disk type tetap disk standar.

4
Jalankan validasi ulang dan buat VM
2–3 menit
Masuk kembali ke tab Review + create. Isi kolom Preferred phone number jika masih kosong (pakai nomor aktif dengan format +628... tanpa spasi), lalu tunggu validasi berjalan otomatis. Setelah lolos, klik Create dan simpan file kunci network-relay_key.pem saat jendela unduhan muncul.

Verifikasi: Banner merah berubah menjadi hijau (Validation passed), tombol Create berubah biru dan dapat diklik, lalu file .pem berhasil terunduh ketika proses deployment dimulai.

Prioritas Region untuk Relay Minecraft Indonesia
Pilih region paling atas yang benar-benar ada di daftar Allowed resource deployment regions akunmu:

Prioritas	Kode di Azure Policy	Nama di Dropdown Region	Kecocokan untuk play.evdev.my.id
1 (Utama)	southeastasia	(Asia Pacific) Southeast Asia (Singapura)	Paling dekat dengan Indonesia, ping paling rendah dan stabil untuk Java & Bedrock.
2	malaysiawest	(Asia Pacific) Malaysia West (Kuala Lumpur)	Sangat dekat dengan Indonesia, layak dipakai jika Singapura tidak ada di daftar.
3	eastasia	(Asia Pacific) East Asia (Hong Kong)	Alternatif kuat untuk trafik dari Indonesia jika kedua region di atas dibatasi.
4 (Cadangan)	japaneast, japanwest, koreacentral, centralindia, australiaeast	Region Asia-Pasifik lainnya	Tetap bisa dipakai untuk relay, meski ping pemain Indonesia akan lebih tinggi dibanding tiga pilihan di atas.
(Catatan: hindari memilih region di Amerika atau Eropa kecuali memang tidak ada satu pun region Asia-Pasifik yang diizinkan di kebijakan akunmu.)

Kalau daftar di Allowed resource deployment regions sudah kamu temukan tapi tidak ada region Asia Tenggara—atau setelah ganti region muncul error baru seperti SkuNotAvailable maupun QuotaExceeded—kirimkan isi daftar region tersebut atau screenshot error barunya ke sini supaya kita tentukan kombinasi paling pas.

Dari daftar listOfAllowedLocations pada kebijakan Allowed resource deployment regions milik langganan Azure for Students, terlihat nilai yang diizinkan dimulai dari ["indiasouthcentral","japaneast","malaysiawest","eastasia","kore... dan bagian akhirnya terpotong. Artinya, pilihan malaysiawest ((Asia Pacific) Malaysia West) langsung menjadi kandidat terbaik untuk relay Minecraft ke Indonesia—kecuali ternyata southeastasia (Singapura) ikut tercantum setelah bagian "kore..." yang terpotong. (Abaikan tombol Edit assignment dan Delete assignment di bagian atas karena kebijakan langganan bawaan seperti ini tidak bisa diubah dari akun mahasiswa.)   
image_edfbc3.png

Prioritas	Nilai di Kebijakan	Nama di Dropdown Region	Catatan untuk Relay Minecraft Indonesia
1 (Cek dulu)	southeastasia (jika muncul setelah disalin)	(Asia Pacific) Southeast Asia	Ping paling stabil dari Indonesia jika ternyata ada di sisa teks yang terpotong
2 (Terbaik terlihat)	malaysiawest	(Asia Pacific) Malaysia West	Paling dekat secara geografis di antara daftar yang tampak, cocok untuk relay 25565/TCP dan 19132/UDP
3 (Cadangan 1)	eastasia	(Asia Pacific) East Asia	Alternatif jika Standard_B2ats_v2 tidak tersedia di Malaysia West
4 (Cadangan lain)	indiasouthcentral, japaneast, kore...	Region Asia-Pasifik lainnya	
Tetap bisa dipakai untuk relay, namun ping pemain Indonesia cenderung lebih tinggi dibanding Malaysia West / East Asia 
image_edfbc3.png

1
Salin seluruh isi daftar region
15 detik
Klik ikon salin (kertas bertumpuk) tepat di sebelah kanan teks ["indiasouthcentral","japaneast","malaysiawest","eastasia","kore... pada baris listOfAllowedLocations, lalu tempel (paste) di Notepad atau bilah alamat browser baru untuk membaca daftar lengkapnya sampai tanda kurung siku tutup ].

Verifikasi: Seluruh kode region terlihat utuh sehingga kamu bisa memastikan apakah southeastasia tercantum atau memang hanya ada lima region (malaysiawest menjadi pilihan paling dekat).

2
Kembali ke form VM dan ganti Region
30 detik
Pindah ke tab browser sebelah kiri bertuliskan Errors - Microsoft Azure, tutup panel error detail, lalu buka tab Basics. Ubah Region dari (Asia Pacific) Indonesia Central ke (Asia Pacific) Southeast Asia (jika ada di daftar salinan) atau (Asia Pacific) Malaysia West. Pastikan Availability options tetap No infrastructure redundancy required.

Verifikasi: Kolom Region sudah menampilkan region yang ada di dalam daftar hasil salinan.

3
Cek ulang pengaturan yang ter-reset setelah ganti Region
1–2 menit
Mengubah region di Azure Portal biasanya mengembalikan beberapa pilihan ke nilai bawaan, jadi pastikan empat tab ini tetap sesuai:

Basics: Size tetap Standard_B2ats_v2 (jika kosong atau terkunci kuota di Malaysia West, ganti ke Standard_B1s—ubah Security type ke Standard dulu bila tidak muncul—atau ubah Image + VM architecture ke Arm64 untuk memilih Standard_B2pts_v2). Pastikan Select inbound ports tetap SSH (22) saja.

Disks: OS disk type tetap Standard HDD atau Standard SSD (bukan Premium SSD), dan Delete with VM tetap dicentang.

Networking: pastikan Virtual network sudah berganti mengikuti region baru (tidak lagi vnet-indonesiacentral-1), Delete public IP and NIC when VM is deleted dicentang, Load balancing options tetap None, dan Select inbound ports tetap SSH (22).

Management: pastikan Enable auto-shutdown tidak dicentang.

Verifikasi: Tidak ada lagi teks indonesiacentral pada nama jaringan di Networking, ukuran VM tetap seri B gratis, dan disk tetap tipe standar.

4
Validasi ulang, buat VM, dan unduh kunci SSH
2–3 menit
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 85 dari 151
FILE-INI          : part_085_dari_151.md
KATA-GLOBAL       : #344,912 s.d. #349,504 dari 650,101 kata
SHA256-ISI        : d430d6fe4f2e
ID-KELUAR         : [BATAS-085]  --> cocokkan dengan ID-MASUK di awal part_086_dari_151.md
BERLANJUT-KE      : part_086_dari_151.md (dimulai di kata global #349,505)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... disk tetap tipe standar. 4 Validasi ulang, buat VM, dan unduh kunci SSH 2–3 menit"
AWAL-BAGIAN-BARU  : "Buka tab Review + create, isi kolom Preferred phone number (format +628... tanpa spasi) jika ..."
=============================================================== -->
