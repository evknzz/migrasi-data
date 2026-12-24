<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 82 dari 151
FILE-INI          : part_082_dari_151.md
KATA-GLOBAL       : #331,176 s.d. #335,757 dari 650,101 kata (4,582 kata)
SHA256-ISI        : b1610235bb07
ID-MASUK          : [BATAS-081]  <-- cocokkan dengan ID-KELUAR di akhir part_081_dari_151.md
TERSAMBUNG-DARI   : part_081_dari_151.md (berakhir di kata global #331,175)
AKHIR-BAGIAN-LALU : "... (ping tinggi), ada biaya IPv4 publik bulanan, dan kuota egress gratis Premium Tier-nya sangat ketat."
AWAL-BAGIAN-INI   : "Jika kamu berencana mendaftar Azure for Students atau Oracle Cloud, cukup kejar 1–2 vCPU, 1 ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Jika kamu berencana mendaftar Azure for Students atau Oracle Cloud, cukup kejar 1–2 vCPU, 1 GB RAM, 1 IPv4 statis, region Jakarta/Singapura, lalu begitu VM aktif saya bisa langsung buatkan konfigurasi frp + PROXY protocol atau WireGuard yang otomatis menyambungkan play.evdev.my.id (25565 TCP + 19132 UDP) ke Velocity di rumah.

Secara spesifikasi dan harga, paket Hyper 1c1g (Reguler) di HyperCloudHost ini sudah sangat cocok untuk kebutuhan relay TCP/UDP play.evdev.my.id ke server Velocity/Geyser di rumah—namun jangan langsung bayar sebelum konfirmasi satu hal penting di ToS mereka: larangan server game/Minecraft dan tunneling.

Evaluasi Paket untuk Kebutuhan Relay
Pilihan di tangkapan layarmu (Jakarta Cyber, Ubuntu 24.04 LTS, siklus Bulanan, paket Hyper 1c1g seharga Rp 27.000/bulan setelah diskon 10% dari Rp 30.000) sudah memenuhi seluruh syarat teknis relay:

CPU, RAM, dan Storage: 1 vCPU, 1 GB RAM, dan 15 GB SSD NVMe sudah lega untuk menjalankan frp, rathole, atau WireGuard (meski kalau nanti berniat memindahkan Velocity + Geyser langsung ke VPS ini, 1 GB RAM akan terlalu sempit).

IP Publik (IP Dedicated): Kamu mendapat IPv4 publik sendiri tanpa pemetaan port NAT bersama, sehingga port 25565/TCP (Java) dan 19132/UDP (Bedrock/Geyser) bisa dibuka bebas dan diarahkan langsung lewat record A Cloudflare tanpa :port.

Lokasi & OS: Jakarta Cyber ideal untuk menjaga ping pemain Indonesia tetap rendah, dan Ubuntu 24.04 LTS kompatibel penuh dengan alat reverse tunnel maupun WireGuard.

Reguler vs Turbo: Tetap pilih Reguler (jaringan shared 1.000 Mbps) dan tidak perlu naik ke Turbo (Rp 33.170/bulan, shared 10.000 Mbps), karena trafik Minecraft per pemain jauh di bawah kapasitas tersebut—perlu diingat saja kapasitas shared bukan jaminan kecepatan dedicated penuh.

Peringatan Wajib Dicek Sebelum Checkout
Aturan ToS soal Minecraft, Proxy, dan Tunneling: Pada halaman Terms of Service HyperCloudHost (diperbarui 4 November 2026), bagian Penggunaan Sumber Daya melarang menjalankan server game termasuk Minecraft, Counter Strike, dan sejenisnya (meski beberapa poin di paragraf tersebut tampak ditulis untuk konteks web hosting). Selain itu, halaman Dedicated Server Indonesia mereka juga melarang penggunaan untuk Game Server, VPN, Proxy, dan Tunneling. Di sisi lain, halaman VPS Indonesia tidak mencantumkan larangan VPN/tunnel tersebut secara eksplisit, dan artikel blog VPS MikroTik CHR mereka (Desember 2026) justru membahas penggunaan WireGuard dan OpenVPN. Karena penerapannya bisa berbeda per jenis produk, pastikan izin tertulis dari tim support dulu supaya VPS tidak tiba-tiba di-suspend.

Kebijakan Refund & Risiko Suspend: Daftar layanan yang mendapat garansi refund di ToS hanya menyebut pembelian baru Web Hosting, Hosting WordPress, dan Hosting Cloud—VPS tidak tercantum. Selain itu, HyperCloudHost berhak membatasi, mengisolasi, melakukan suspend, atau terminate layanan tanpa pemberitahuan terlebih dahulu jika pemakaian dianggap mengganggu stabilitas server, keamanan, atau reputasi IP.

Proteksi DDoS & SLA: Paket VPS Indonesia menyertakan "DDoS standar", sementara jaminan SLA VPS 99,9% di ToS ditulis khusus untuk layanan "VPS Indonesia Lite". Untuk server Minecraft publik, pastikan juga apakah IP akan terkena blokir/nullroute bila ada lonjakan trafik serangan.

Harga Perpanjangan & Opsi Mingguan: Harga promo Rp 27.000/bulan (diskon 10% dari Rp 30.000) tertera di ringkasan pesanan saat ini. Opsi siklus Mingguan tercantum Rp 21.000/minggu—selisihnya hanya Rp 6.000 dibanding bulanan, jadi siklus bulanan jauh lebih hemat. Cek kembali di halaman pembayaran akhir apakah ada biaya tambahan/PPN serta apakah diskon 10% berlaku saat perpanjangan.

Langkah Aman Sebelum Membeli
Sebelum menekan bayar, hubungi CS HyperCloudHost (ikon headset/support di bilah atas atau tiket/WhatsApp) dan kirim pesan singkat berikut:

Plaintext
Halo min, saya mau pesan VPS Indonesia paket Hyper 1c1g (Jakarta Cyber, Ubuntu 24.04 LTS) seharga Rp27.000/bulan. Mau tanya dulu sebelum checkout:
1. Apakah boleh dipakai untuk reverse proxy / tunneling (frp atau WireGuard) trafik Minecraft Java (TCP 25565) dan Bedrock (UDP 19132) ke server lokal di rumah (bukan host game server-nya langsung di VPS)?
2. Apakah jaringan shared 1 Gbps-nya ada batas kuota trafik bulanan (FUP), dan bagaimana penanganan jika terkena DDoS?
3. Apakah harga Rp27.000/bulan berlaku tetap untuk perpanjangan bulan berikutnya atau kembali ke Rp30.000, dan apakah sudah termasuk pajak?
Terima kasih!
Kalau jawaban CS membolehkan, paket Hyper 1c1g (Jakarta Cyber, Ubuntu 24.04 LTS) ini langsung layak dipakai. Begitu VPS sudah aktif dan mendapat IP publik, kirimkan info IP VPS (atau screenshot panelnya) agar bisa langsung saya siapkan konfigurasi frp + PROXY protocol atau WireGuard beserta setelan DNS Cloudflare untuk play.evdev.my.id.

Lewati ke konten



 



KETENTUAN LAYANAN



Syarat & Ketentuan Layanan



Terms of Service and Acceptable Use Policies



Pemutakhiran terakhir: 4 November 2026PT Hyper Cloud Host



Daftar isi



Terms of Service and Acceptable Use Policies (Syarat dan Ketentuan) ini adalah komponen krusial dalam hubungan Anda sebagai Pelanggan dengan HyperCloudHost (PT Hyper Cloud Host) sebagai penyedia layanan. Dengan mendaftar akun HyperCloudHost, Anda menyatakan bahwa Anda telah membaca, memahami, dan menyetujui semua Terms of Service and Acceptable Use Policies (Syarat dan Ketentuan) yang tercantum dalam dokumen ini.



Pengguna layanan HyperCloudHost wajib menyetujui Terms of Service and Acceptable Use Policies (Syarat dan Ketentuan) yang ditetapkan di bawah ini:



Kami tidak menjamin bahwa nama domain yang ingin Anda daftarkan dapat didaftarkan oleh Anda, untuk Anda, atau atas nama Anda. Anda tidak boleh menganggap bahwa nama domain yang Anda ajukan telah terdaftar hingga Anda menerima pemberitahuan bahwa domain tersebut berhasil didaftarkan.



Pendaftaran dan penggunaan nama domain Anda akan mengikuti Terms of Service and Acceptable Use Policies (Syarat dan Kebijakan Penggunaan) yang ditetapkan oleh otoritas penamaan yang relevan, seperti ICANN untuk .COM, .NET, .ORG. Anda tidak dapat mengajukan klaim kepada kami jika pendaftaran nama domain Anda ditolak. Biaya administrasi yang telah Anda bayar untuk pendaftaran nama domain tidak akan dikembalikan jika penolakan dilakukan oleh otoritas penamaan.



Kami tidak bertanggung jawab atas bagaimana Anda menggunakan nama domain tersebut. Jika terjadi sengketa antara Anda dan pihak lain terkait penggunaan nama domain, sengketa tersebut harus diselesaikan oleh pihak-pihak yang terlibat. Dalam situasi tersebut, kami memiliki hak untuk menahan, menangguhkan, atau membatalkan nama domain tanpa kewajiban untuk memberikan alasan. Kami juga dapat memberikan pernyataan kepada otoritas penamaan yang berwenang, namun tidak wajib untuk ikut serta dalam penyelesaian sengketa tersebut.



Nama domain Anda tidak akan dipindahkan ke penyedia lain kecuali semua pembayaran terkait nama domain tersebut telah kami terima. Biaya layanan harus sesuai dengan skala biaya dan harga yang dipublikasikan dari waktu ke waktu di situs kami, dan akan jatuh tempo serta dibayar di muka sebelum layanan kami diberikan.



Tanpa mengesampingkan hak-hak kami yang lain, apabila sejumlah tagihan (invoice) tidak dibayar penuh pada atau sebelum jatuh tempo, kami berhak untuk segera menangguhkan layanan Anda dengan atau tanpa pemberitahuan.



Anda akan menjamin dan melindungi kami dari segala pelanggaran yang Anda lakukan terhadap syarat dan kebijakan ini, serta dari klaim apa pun yang diajukan oleh pihak ketiga akibat penyediaan layanan kami kepada Anda dan penggunaan layanan oleh Anda.



Jika Anda melanggar suatu Terms of Service and Acceptable Use Policies (Syarat dan Kebijakan), dan Anda tidak memperbaikinya dalam waktu 7 hari setelah pemberitahuan tertulis dari kami yang menetapkan pelanggaran tersebut, kami berhak menghentikan akun HyperCloudHost Anda dan menangguhkan layanan Anda dengan atau tanpa pemberitahuan.



Jika Anda adalah sebuah perusahaan yang masuk dalam kondisi likuidasi akibat kebangkrutan, atau ditunjuknya seorang administrator atau penerima administratif, atau memasuki kondisi rencana sukarela dengan para kreditur Anda, kami berhak untuk menghentikan akun HyperCloudHost Anda dan menangguhkan layanan Anda dengan atau tanpa pemberitahuan.



Pada saat penghentian akun HyperCloudHost atau penangguhan layanan, kami berhak untuk segera memblokir situs web Anda dan menghapus semua data di dalamnya. Kami berhak untuk menghapus seluruh data, namun dapat, atas kebijakan kami, menyimpan data tersebut untuk jangka waktu tertentu yang kami tentukan, sehingga Anda memiliki kesempatan untuk mengambil kembali data tersebut dengan biaya Anda sendiri, tergantung pada pembayaran penuh jumlah yang dapat dibayarkan kepada kami.



Persyaratan Umum dan Kebijakan



Layanan ini disediakan untuk individu, organisasi, atau perusahaan (dalam dokumen ini disebut sebagai “Pelanggan” atau “Anda”). Setiap penggunaan layanan harus sesuai dengan semua batasan yang tercantum di bawah ini. Dengan menggunakan layanan HyperCloudHost, Anda menyetujui untuk mematuhi semua Ketentuan Layanan dan Kebijakan Penggunaan. Jika Anda tidak setuju untuk mematuhi Ketentuan Layanan dan Kebijakan Penggunaan, Anda harus segera membatalkan akun HyperCloudHost Anda dan tidak diperbolehkan melanjutkan atau mencoba menggunakan layanan ini.



Lingkup Layanan



Jika Anda adalah Pelanggan individu, Ketentuan Layanan dan Kebijakan Penggunaan ini mengikat setiap orang yang mendapatkan akses melalui akun HyperCloudHost Anda. Jika Anda adalah Pelanggan organisasi atau perusahaan, Ketentuan Layanan dan Kebijakan Penggunaan ini berlaku untuk seluruh karyawan, agen, dan/atau pihak yang mendapatkan akses melalui akun HyperCloudHost Anda. Pelanggaran terhadap Ketentuan Layanan dan Kebijakan Penggunaan oleh seseorang yang menggunakan akun Anda akan dianggap sebagai pelanggaran oleh Anda.



Harga dan Biaya



HyperCloudHost menyediakan penggunaan cPanel untuk hosting dan panel kontrol domain untuk Anda secara gratis, namun jika terjadi kesalahan penggunaan atau penyalahgunaan oleh Anda yang mengakibatkan biaya tambahan pada pihak kami, kami berhak untuk menagih biaya tersebut kepada Anda.



HyperCloudHost berhak mengubah harga layanan, biaya tambahan, maupun struktur penagihan sewaktu-waktu. Perubahan harga akan berlaku pada siklus pembelian berikutnya atau siklus perpanjangan berikutnya, kecuali ditentukan lain oleh HyperCloudHost.



Jangka Waktu



Layanan ini tersedia untuk Anda selama Anda ingin menggunakannya, namun kami berhak untuk menghentikan layanan jika Anda menggunakannya dengan cara yang melanggar persyaratan penggunaan.



Akun HyperCloudHost



Setiap Pelanggan yang akan atau sedang menggunakan layanan HyperCloudHost harus mendaftar akun HyperCloudHost. Akun ini mencakup informasi seperti nama lengkap, nomor telepon, email, dan informasi lain yang harus benar, akurat, mutakhir, dan dapat diverifikasi.



Perubahan data akun Pelanggan HyperCloudHost.



Pelanggan berhak melakukan pembaruan profil data pada akun HyperCloudHost. Beberapa kolom identitas akun HyperCloudHost mungkin memerlukan perubahan yang dilakukan oleh pihak HyperCloudHost.



Perubahan tersebut harus diajukan melalui tiket bantuan, disertai dengan identitas yang sesuai dengan pemilik akun, dan surat pernyataan bermaterai jika diperlukan.



Identitas yang dapat digunakan sebagai bukti kepemilikan akun antara lain KTP, Kartu Pelajar, SIM, dan Paspor.



HyperCloudHost menjamin keamanan dan kerahasiaan data identitas yang dimiliki oleh Pelanggan sesuai kebijakan internal dan ketentuan hukum yang berlaku.



Verifikasi perubahan data akun Pelanggan HyperCloudHost.



HyperCloudHost berhak melakukan verifikasi atas pengajuan perubahan data akun Pelanggan.



Verifikasi tersebut meliputi:



Validasi data identitas dengan detail akun Pelanggan HyperCloudHost.



Menghubungi Pelanggan HyperCloudHost melalui email atau telepon.



Tanggung Jawab



Anda memahami dan menerima bahwa penggunaan layanan ini sepenuhnya menjadi tanggung jawab Anda. Selain informasi, produk, atau layanan yang secara langsung disediakan oleh HyperCloudHost, kami maupun afiliasi kami tidak memiliki kendali atas, tidak menyediakan, tidak mengelola, dan tidak bertanggung jawab atas semua informasi, produk, atau layanan yang dapat diakses melalui layanan ini. HyperCloudHost tidak mendukung atau menjamin keakuratan konten dari pihak ketiga, dan Anda menyetujui bahwa HyperCloudHost tidak bertanggung jawab atas kerugian atau kerusakan yang timbul dari penggunaan Anda atas konten tersebut. Anda mengakui dan menyetujui bahwa Anda bertanggung jawab penuh untuk memposting informasi atau konten yang Anda unggah ke situs web atau forum di internet, termasuk namun tidak terbatas pada postingan ke situs web yang terletak di server HyperCloudHost atau di luarnya, posting ke forum diskusi, serta partisipasi dalam sesi obrolan daring apa pun. Anda setuju untuk membebaskan HyperCloudHost, staf, pelanggan, serta pengguna lainnya dari klaim, kerugian, biaya, kewajiban, kerusakan, atau biaya yang timbul dari posting Anda.



HyperCloudHost akan segera mengambil tindakan untuk menghapus atau memblokir akses ke konten yang diduga melanggar setelah diterima pemberitahuan tertulis mengenai hal ini. Kami juga akan memberikan pemberitahuan kepada pihak yang mengunggah konten tersebut. Jika pihak tersebut memberikan tanggapan yang menunjukkan bahwa tuntutan pelanggaran terjadi karena kekeliruan atau kesalahan identifikasi, maka HyperCloudHost dapat mengirimkan salinannya kepada Anda. Kecuali Anda memberikan pemberitahuan kepada HyperCloudHost mengenai tindakan hukum yang sesuai atas dugaan pelanggaran tersebut, konten dapat dikembalikan atau diizinkan untuk diakses kembali sesuai kebijaksanaan kami.



Anda setuju untuk bertanggung jawab atas segala kerusakan atau hilangnya layanan yang merugikan HyperCloudHost sebagai akibat dari tindakan seperti spamming atau pelanggaran lainnya. Kerugian ini termasuk, namun tidak terbatas pada, penutupan sistem, serangan balasan, pembanjiran data, hilangnya peering jaringan, biaya investigasi, biaya pemulihan, serta biaya penanganan pihak ketiga. Anda setuju bahwa HyperCloudHost dapat mengajukan tuntutan hukum terhadap Anda di pengadilan.



Dalam pengelolaan hosting, Anda bertanggung jawab atas segala aktivitas pengelolaan situs secara mandiri. Aktivitas ini meliputi:



Memindahkan data situs (file, database, email) dari satu hosting atau nama domain ke hosting atau nama domain lainnya.



Memperbaiki skrip situs yang mengalami kendala (error) akibat perubahan yang dilakukan oleh pengguna hosting atau pihak ketiga yang ditunjuk oleh pengguna hosting (developer).



Menjaga situs agar selalu diperbarui (up to date) dan membersihkan file situs dari malware atau virus secara mandiri jika terjadi serangan malware yang disebabkan oleh tidak diperbaruinya situs tersebut.



Anda memberikan izin kepada HyperCloudHost untuk mengambil tindakan yang diperlukan terhadap setiap layanan yang Anda miliki jika layanan tersebut menyebabkan gangguan pada operasional HyperCloudHost. Tindakan ini termasuk, namun tidak terbatas pada, pembatasan akses IP dan/atau domain, penerapan perlindungan jaringan terhadap serangan DDoS, pembatasan penggunaan sumber daya, suspend sementara, terminate layanan, dan tindakan teknis lainnya.



Dukungan teknis HyperCloudHost terbatas pada permasalahan yang berkaitan dengan infrastruktur server, jaringan, panel layanan, dan layanan hosting yang kami sediakan. Dukungan teknis tidak mencakup pengembangan website, debugging script, optimasi aplikasi, penulisan kode, pembersihan malware secara manual, konfigurasi pihak ketiga, maupun pemulihan data akibat kelalaian Pelanggan, kecuali apabila secara tegas dinyatakan sebagai bagian dari layanan tertentu.



Jaminan



Layanan dan software yang disediakan oleh HyperCloudHost untuk Anda diberikan berdasarkan prinsip ketersediaan (as is dan as available). HyperCloudHost tidak memberikan jaminan bahwa:



Layanan dan software tersebut bebas dari error, gangguan, celah keamanan, kehilangan data, atau gangguan lain yang tidak disebabkan langsung oleh HyperCloudHost, termasuk faktor tidak terduga lainnya, serta tidak ada jaminan bahwa kerusakan tersebut akan diperbaiki oleh HyperCloudHost.



HyperCloudHost tidak menjamin hal-hal yang menjadi tanggung jawab Anda sendiri, seperti keamanan, kompatibilitas, konfigurasi aplikasi, pembaruan aplikasi, maupun backup dari data yang mungkin Anda simpan di dalam layanan ini.



Layanan akan selalu tersedia tanpa gangguan, bebas dari gangguan pihak ketiga, atau selalu memenuhi kebutuhan bisnis, kebutuhan komersial, atau kebutuhan operasional khusus Anda.



Konten



Anda memahami dan setuju bahwa informasi dan akses yang tersedia melalui layanan dapat memuat konten kontroversial, muatan seksual eksplisit, atau konten lain yang mungkin bersifat ofensif bagi Anda atau pengguna yang menjadi tanggung jawab Anda. HyperCloudHost tidak bertanggung jawab atas pengaturan konten-konten tersebut, dan Anda harus bertanggung jawab untuk penggunaan software penyaring (screening software) yang tersedia atau metode lain untuk membatasi akses, khususnya akses anak di bawah umur, terhadap konten yang mungkin tidak Anda setujui.



Kerahasiaan



HyperCloudHost tidak akan memberikan nama, alamat, nomor telepon, alamat email, atau informasi pribadi lain dari Pelanggan ke pihak ketiga mana pun tanpa izin terlebih dahulu dari Pelanggan yang bersangkutan, kecuali sebagaimana diwajibkan oleh perintah pengadilan yang sah, instruksi administratif yang berwenang, penyelidikan resmi oleh aparat penegak hukum, panggilan sidang resmi, atau sebagaimana diperlukan untuk penyediaan layanan sesuai hukum yang berlaku.



Domain



Pendaftaran Domain



Pendaftaran nama domain dilakukan berdasarkan asas "Siapa Cepat, Dia Dapat". HyperCloudHost tidak dapat disalahkan jika nama domain yang ingin Anda daftarkan sudah diambil oleh pihak lain.



Penerbitan tagihan (invoice) tidak menjamin kepemilikan nama domain tersebut. Terdapat kemungkinan bahwa pendaftaran nama domain premium bisa gagal meskipun pembayaran sudah dilakukan.



Pendaftaran nama domain dianggap sukses setelah Anda menyelesaikan pembayaran sesuai jumlah yang tertera pada tagihan (invoice) dan status tagihan berubah menjadi lunas (paid). Selain itu, jika nama domain memerlukan dokumen khusus, dokumen tersebut harus sudah lengkap, dan nama domain sudah terdaftar atas nama Anda yang bisa diperiksa melalui database WHOIS.



Pendaftaran nama domain dinyatakan berhasil setelah pembayaran sesuai tagihan (invoice) selesai, statusnya menjadi lunas (paid), serta domain benar-benar terdaftar pada registrar/registry terkait.



Anda bisa memilih masa pendaftaran nama domain mulai dari 1 tahun hingga 10 tahun.



HyperCloudHost berhak untuk menangguhkan nama domain yang melanggar hak cipta atau terkait dengan aktivitas pornografi, phishing, spam, scam, dan kegiatan ilegal lainnya.



Nama domain yang sudah dibeli dan dibayarkan tidak dapat diganti dengan nama domain lain. Jika Anda ingin mengganti nama domain, Anda harus membeli nama domain yang baru.



Kami tidak bertanggung jawab jika Anda terlambat membayar tagihan (invoice) untuk pendaftaran nama domain sehingga nama domain tersebut diambil oleh orang lain.



Pelanggan harus mematuhi aturan yang ditetapkan oleh Registrar Domain terkait penggunaan nama domain, informasi WHOIS, dan hal-hal lainnya.



Dilarang menyalahgunakan Contact Domain (Owner atau Registrant, Administrative, Billing) dengan menggunakan nama dan identitas orang lain tanpa izin dari pihak terkait.



Jika nama domain yang ingin Anda daftarkan adalah nama domain premium, HyperCloudHost berhak membatalkan pemesanan dan menginformasikan harga sebenarnya dari nama domain tersebut kepada Anda.



HyperCloudHost tidak bertanggung jawab atas nama domain yang terdaftar dan termasuk dalam daftar TrustPositif Kominfo.



Pendaftaran Domain Indonesia



Dengan mendaftarkan Domain Indonesia, pendaftar dianggap telah memahami dan menyetujui Kebijakan Nama Domain Indonesia yang dapat diakses melalui tautan ini.



Setelah memahami Kebijakan Nama Domain Indonesia, pendaftar siap menerima segala konsekuensi, termasuk konsekuensi hukum dan finansial, yang mungkin timbul akibat pendaftaran nama domain yang tidak sesuai dengan kebijakan tersebut.



Pendaftar membebaskan Penyedia, Registrar, dan PANDI dari segala tanggung jawab atas konsekuensi yang harus ditanggung akibat pendaftaran dan penggunaan Nama Domain, termasuk ketidaksesuaian dengan Kebijakan Nama Domain Indonesia.



Pendaftar memberikan pengakuan dan hak-hak berikut:



Pendaftar mengakui dan menyetujui bahwa PANDI dan Registrar dapat menggunakan Data Pribadi untuk tujuan pemrosesan, penyebaran, publikasi, modifikasi, dan penyediaan data tersebut melalui layanan WHOIS, serta memberikan wewenang kepada pihak ketiga untuk melakukan hal yang sama sesuai dengan perlindungan data dan peraturan hukum yang berlaku.



Mematuhi mekanisme perlindungan hak, serta prosedur dan proses yang telah ditetapkan dalam Kebijakan Nama Domain.



Mengikuti prosedur penyelesaian sengketa sesuai dengan ketentuan yang ditetapkan oleh Uniform Domain Name Dispute Resolution Policy (UDRP) atau lembaga peradilan lain yang terkait dengan PANDI, Registrar, atau Penyedia.



Memperbarui informasi Nama Domain setiap kali terdapat perubahan informasi yang sah.



Registrar dan PANDI berhak menjalankan proses dan prosedur untuk menghindari pelanggaran hak atas kekayaan intelektual dalam Second-Level Domain (SLD) yang dimiliki oleh pendaftar.



Registrar berhak untuk mengubah dan/atau menyesuaikan Kebijakan Nama Domain dan proses yang diperlukan sebelum dan selama pelaksanaan mekanisme perlindungan hak yang ditetapkan oleh PANDI.



Pendaftar menjamin bahwa Penyedia, Registrar, dan PANDI tidak bertanggung jawab atas segala kerugian yang timbul dari pencabutan atau penundaan pengaktifan Nama Domain atau tindakan lainnya yang diambil berdasarkan putusan pengadilan, arbitrase, atau lembaga lain yang memiliki otoritas hukum.



Data yang diisikan oleh Pendaftar pada formulir pendaftaran dan/atau pengelolaan kontak Nama Domain adalah data yang benar, dapat dibuktikan secara hukum, dan berhubungan dengan kepemilikan dan penamaan Nama Domain tersebut.



Pendaftar menjamin bahwa dokumen yang diunggah sebagai syarat pendaftaran Nama Domain adalah dokumen yang sah dan dapat dibuktikan keabsahannya.



Pendaftar memahami bahwa disetujuinya pendaftaran sebuah Nama Domain tidak memberikan kekuatan hukum dan tetap harus mematuhi Kebijakan Nama Domain serta hukum dan peraturan yang berlaku.



Fitur Aktivasi Otomatis (Auto Activation)



HyperCloudHost menerapkan fitur aktivasi otomatis (auto activation), yaitu aktivasi otomatis sementara untuk registrasi domain yang membutuhkan dokumen persyaratan, seperti domain Indonesia: .co.id, .or.id, .ac.id, .sch.id, .ponpes.id, dan .web.id.



Domain yang membutuhkan dokumen persyaratan akan otomatis diaktifkan sementara setelah Pelanggan melunasi tagihan dan domain tidak didaftarkan lebih dahulu oleh orang lain.



Alur fitur aktivasi otomatis (auto activation):



Hari ke-1 domain aktif sementara dan Pelanggan mendapat email untuk permintaan mengunggah dokumen persyaratan.



Hari ke-1 s.d. hari ke-3 Pelanggan dapat mengunggah dokumen persyaratan.



Hari ke-4 apabila Pelanggan belum mengunggah dokumen persyaratan atau dokumen persyaratan yang diunggah ditolak, Pelanggan mendapat email untuk permintaan mengunggah dokumen persyaratan dan peringatan domain ditangguhkan (suspended).



Hari ke-5 domain milik Pelanggan ditangguhkan (suspended).



Hari ke-14 dan hari ke-21 Pelanggan kembali mendapat email untuk permintaan mengunggah dokumen persyaratan.



Hari ke-30 domain dihapus apabila Pelanggan tidak mengunggah dokumen persyaratan atau dokumen persyaratan yang diunggah ditolak.



Tidak ada pengembalian dana (refund) untuk domain yang aktif otomatis sementara apabila Pelanggan tidak berhasil melengkapi dokumen sesuai dengan persyaratan yang berlaku.



Persyaratan registrasi nama domain Indonesia dan contoh dokumen persyaratan dapat dilihat pada halaman Persyaratan Pendaftaran Nama Domain Indonesia.



Perpanjangan Domain



HyperCloudHost tidak bertanggung jawab terkait kehilangan kepemilikan domain yang dikarenakan kelalaian Pelanggan yang tidak melakukan perpanjangan domain dalam tenggang waktu yang telah diberikan.



Siklus perpanjangan nama domain hanya tersedia dari 1 tahun s.d. 9 tahun.



Pelanggan yang memiliki nama domain dengan siklus pendaftaran 10 tahun hanya dapat melakukan perpanjangan domain dengan siklus maksimal 9 tahun.



Domain akan masuk dalam periode Grace (Expired) selama 30 hari, di mana harga perpanjangan adalah harga perpanjangan normal yang tercantum pada situs HyperCloudHost.



Setelah melewati periode Grace (Expired), domain akan masuk ke periode Expired yang juga disebut Redemption Period selama 30 hari. Apabila Pelanggan tetap ingin melakukan perpanjangan, maka akan dikenakan biaya redemption ditambah dengan harga perpanjangan domain.



Selama masa Redemption Period pihak Registrar berhak untuk melelang, menjual, atau memindahtangankan domain ke pihak ketiga, di mana HyperCloudHost tidak dapat melakukan pencegahan maupun pengembalian domain yang telah diambil oleh pihak ketiga selama masa Redemption Period.



Domain yang telah melewati masa Redemption Period tidak dapat lagi diperpanjang oleh HyperCloudHost. Apabila Pelanggan tetap ingin mendaftarkan kembali nama domain tersebut, silakan tunggu hingga domain kembali tersedia. HyperCloudHost tidak bertanggung jawab dan tidak dapat membantu memantau kapan domain akan kembali tersedia maupun memberikan jaminan bahwa domain dapat digunakan kembali oleh Pelanggan.



Apabila terjadi kegagalan sistem sehingga domain gagal diperpanjang, dan Pelanggan tidak menghubungi pihak HyperCloudHost dalam waktu yang wajar sebelum domain jatuh ke pihak ketiga, maka kami tidak bertanggung jawab apabila domain tersebut diambil alih oleh pihak ketiga.



Pelanggan tidak diperkenankan menggunakan email HyperCloudHost sebagai Contact Domain (Owner atau Registrant, Administrative, Billing) dikarenakan informasi penting terkait domain akan dikirimkan ke email yang tercantum pada Contact Domain atau WHOIS.



Transfer Domain



Transfer domain dapat dilakukan Pelanggan secara mandiri melalui MyHyperCloudHost dengan menggunakan kode EPP yang tercantum, telah mematikan proteksi WHOIS, serta melakukan unlock pada domain yang ingin ditransfer.



Proses transfer domain tanpa melalui MyHyperCloudHost akan dilakukan setelah pihak HyperCloudHost menghubungi pemilik domain dan mendapatkan persetujuan untuk proses transfer domain.



HyperCloudHost tidak bertanggung jawab atas proses transfer domain yang disebabkan oleh kesalahan, kelalaian, keterlambatan, atau ketidaklengkapan tindakan dari Pelanggan.



Domain yang terindikasi dan/atau terbukti melakukan pelanggaran ToS tidak diperbolehkan melakukan transfer domain ke luar layanan HyperCloudHost sampai permasalahan dinyatakan selesai oleh HyperCloudHost.



Hosting



Pembayaran & Keterlambatan



Keterlambatan dalam melakukan pembayaran yang melebihi batas waktu 3 hari setelah masa expired akan menyebabkan akun hosting ditangguhkan (suspend).



Keterlambatan dalam melakukan pembayaran yang melebihi batas waktu 7 hari setelah masa expired akan menyebabkan akun hosting dibatalkan (terminate) dan semua data dapat dihapus oleh sistem secara permanen.



Domain Gratis



Domain gratis berlaku apabila disertai dengan pembelian Web Hosting atau Hosting Cloud. Tidak berlaku untuk pemesanan transfer (migrasi) Web Hosting, WordPress Hosting, atau Hosting Cloud dari penyedia lain ke HyperCloudHost.



Klaim domain gratis disertai dengan pembelian Web Hosting, WordPress Hosting, atau Hosting Cloud harus dilakukan saat awal pemesanan.



Pelanggan tidak mendapatkan domain gratis apabila domain yang dimasukkan saat melakukan pemesanan registrasi Web Hosting, WordPress Hosting, atau Hosting Cloud adalah domain yang telah aktif (terdaftar).



Domain gratis atas pemesanan registrasi Web Hosting, WordPress Hosting, atau Hosting Cloud tidak dapat diklaim secara terpisah atau setelah layanan berhasil diregistrasikan.



Berlaku untuk hosting dengan jangka waktu minimum 12 bulan, setelah itu Anda bebas untuk memindahkan domain ke akun lain dan juga mentransfer domain ke penyedia lain sesuai keinginan Anda.



Penggunaan Sumber Daya



Pengguna tidak diperkenankan:



Menggunakan layanan untuk kegiatan phishing, scam, fraud, mining, atau sejenisnya.



Menggunakan sumber daya berlebihan pada server hosting HyperCloudHost untuk kebutuhan request real-time, per detik, penggunaan IoT, atau sejenisnya. Penggunaan sumber daya dengan request tinggi disarankan menggunakan layanan VPS.



Menggunakan layanan untuk menyebarkan berita yang tidak benar atau menyesatkan.



Menggunakan 10% atau lebih dari sistem selama lebih dari 60 detik. Terdapat banyak aktivitas yang dapat menyebabkan berbagai permasalahan, termasuk: script CGI, FTP, PHP, HTTP, atau lain sebagainya.



Menjalankan cron entries dengan interval kurang dari 6 menit. Untuk pemakaian cron di bawah 6 menit hanya diperbolehkan pada layanan Hosting Cloud.



Menjalankan aplikasi chat real-time interaktif apa saja yang memerlukan sumber daya server. Layanan remote-host diperbolehkan.



Menggunakan layanan untuk aplikasi Computer Based Test (CBT) atau ujian berbasis online, seperti Moodle, Candy CBT, Sakai, atau aplikasi sejenis lainnya. Aplikasi tersebut hanya diperbolehkan pada layanan Hosting Cloud.



Menggunakan layanan untuk web SMM (Sosial Media Marketing), PPOB (Payment Point Online Banking), dan penggunaan aplikasi sejenis yang menggunakan cron dalam jumlah banyak. Aplikasi semacam ini hanya diperbolehkan pada layanan Hosting Cloud.



Menggunakan hosting untuk kegiatan jual beli email pada layanan streaming seperti Netflix, Spotify, HBO, YouTube Premium, atau sejenisnya baik bersifat email sementara atau tetap. Kegiatan ini mengakibatkan proses bulk (spamming) email dan akan mempengaruhi load dan reputasi IP server kami.



Menjalankan proses di sisi server stand-alone tanpa pengawasan pada setiap waktu. Hal ini termasuk daemon apa saja, seperti IRCD.



Menjalankan software apa pun yang berantar muka dengan jaringan IRC (Internet Relay Chat).



Menjalankan aplikasi bit torrent, tracker, atau client.



Ikut serta dalam kegiatan file sharing atau peer to peer.



Menjalankan server game seperti Counter Strike, Half-life, Battlefield, Minecraft, dan lain sebagainya.



Menggunakan layanan untuk aplikasi cheat, melakukan mining cryptocurrency, dan sejenisnya.



Menggunakan email pada web hosting untuk mengirimkan email lebih dari 100 email/jam/domain.



Apabila penggunaan sumber daya dianggap mengganggu stabilitas server, keamanan sistem, reputasi IP, atau pengalaman pelanggan lain, HyperCloudHost berhak melakukan pembatasan resource, isolasi akun, suspend sementara, terminate layanan, atau tindakan teknis lainnya, dengan atau tanpa pemberitahuan terlebih dahulu.



Serangan DDoS



HyperCloudHost berhak melakukan migrasi ke server lain yang sudah terpasang Anti-DDoS pada domain yang memiliki riwayat terkena DDoS untuk menjaga server tetap stabil. Dengan terbatasnya jumlah server yang terpasang Anti-DDoS, tidak menutup kemungkinan migrasi dilakukan ke lokasi Data Center yang berbeda negara.



Downtime, degradasi performa, pembatasan akses, atau suspend yang disebabkan oleh serangan DDoS, mitigasi keamanan, atau tindakan perlindungan jaringan tidak termasuk dalam pelanggaran SLA dan tidak menjadi dasar kompensasi.



Transfer (Migrasi) Hosting



Transfer (migrasi) hosting hanya dapat dilakukan apabila hosting berasal dari penyedia lain yang menggunakan cPanel.



HyperCloudHost memberikan bantuan transfer/migrasi data hosting secara keseluruhan dari layanan yang berasal dari penyedia lain. Data hosting yang dimaksud adalah Full Backup cPanel. Oleh karena itu, kami tidak dapat membantu melakukan pemindahan file, folder, atau database secara satuan ke layanan hosting HyperCloudHost.



HyperCloudHost tidak memberikan bantuan migrasi atau pemindahan file, folder, atau database pada sesama layanan hosting HyperCloudHost kecuali dilakukan dengan Full Backup cPanel.



Apabila Anda ingin memindahkan layanan hosting Anda dari HyperCloudHost ke penyedia layanan lain, Anda wajib melakukan pemindahan data secara mandiri.



HyperCloudHost tidak menjamin keberhasilan proses migrasi sepenuhnya. Pelanggan tetap bertanggung jawab untuk memastikan bahwa salinan data, file, database, email, dan konfigurasi penting telah dibackup secara mandiri sebelum proses migrasi dilakukan.



HyperCloudHost tidak bertanggung jawab atas kehilangan data, korupsi data, ketidaksesuaian konfigurasi, inkonsistensi aplikasi, ketidakcocokan versi, atau gangguan layanan yang timbul selama atau setelah proses migrasi, kecuali apabila secara tegas dinyatakan lain oleh HyperCloudHost.



Upgrade Hosting



Anda dapat melakukan upgrade layanan Hosting kapan pun selama layanan Hosting yang Anda gunakan masih aktif. Berikut perhitungan biaya upgrade:



Biaya yang dikreditkanBiaya 1 hari layanan Hosting lama x Jumlah sisa masa aktifBiaya yang didebitkanBiaya 1 hari layanan Hosting baru x Jumlah sisa masa aktifBiaya upgradeBiaya yang didebitkan - Biaya yang dikreditkan



Downgrade Hosting



Anda dapat melakukan downgrade layanan Hosting kapan pun selama layanan Hosting yang Anda gunakan masih aktif. Sisa biaya dari masa aktif layanan Hosting sebelumnya otomatis dikreditkan ke saldo akun HyperCloudHost Anda.



Hosting Gratis



Merupakan program dari HyperCloudHost dengan memberikan dukungan berupa layanan web hosting secara gratis kepada pelanggan HyperCloudHost. Setiap pelanggan yang melakukan permohonan layanan web hosting gratis menyetujui:



Pemohon harus memiliki akun HyperCloudHost.



Pelanggan mendapatkan layanan gratis berupa Web Hosting basic dengan siklus 1 bulan. Setelah itu akan dibebankan biaya perpanjangan dengan harga normal.



Pelanggan hanya mendapatkan hosting tanpa layanan domain, sertifikat SSL, atau layanan lainnya.



HyperCloudHost berhak untuk menerima atau menolak setiap permohonan yang diterima. Keputusan tersebut bersifat final.



HyperCloudHost berhak meninjau ulang terhadap penggunaan layanan web hosting gratis yang diberikan.



HyperCloudHost berhak untuk melakukan suspend atau terminate terhadap layanan web hosting gratis yang diberikan tanpa pemberitahuan terlebih dahulu.



Pelanggan yang ingin mendapatkan hosting gratis wajib mengikuti akun media sosial HyperCloudHost sesuai ketentuan program yang berlaku pada saat itu.



Pelanggan wajib membagikan cerita terkait layanan hosting gratis yang didapat di akun media sosial milik pemenang dan menandai atau menyebut HyperCloudHost jika disyaratkan oleh program.



Apabila periode hosting gratis yang diberikan oleh HyperCloudHost telah selesai, penerima akan dikenakan biaya normal perpanjangan hosting jika ingin melanjutkan layanan.



Layanan hosting gratis tidak tersedia garansi uang kembali.



Service Level Agreement (SLA)



<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 82 dari 151
FILE-INI          : part_082_dari_151.md
KATA-GLOBAL       : #331,176 s.d. #335,757 dari 650,101 kata
SHA256-ISI        : b1610235bb07
ID-KELUAR         : [BATAS-082]  --> cocokkan dengan ID-MASUK di awal part_083_dari_151.md
BERLANJUT-KE      : part_083_dari_151.md (dimulai di kata global #335,758)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... ingin melanjutkan layanan. Layanan hosting gratis tidak tersedia garansi uang kembali. Service Level Agreement (SLA)"
AWAL-BAGIAN-BARU  : "Kondisi Service Level Agreement (SLA) berlaku untuk layanan Web Hosting, WordPress Hosting, dan Hosting Cloud. ..."
=============================================================== -->
