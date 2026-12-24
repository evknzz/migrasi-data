<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 107 dari 151
FILE-INI          : part_107_dari_151.md
KATA-GLOBAL       : #445,913 s.d. #450,509 dari 650,101 kata (4,597 kata)
SHA256-ISI        : a96096b959a4
ID-MASUK          : [BATAS-106]  <-- cocokkan dengan ID-KELUAR di akhir part_106_dari_151.md
TERSAMBUNG-DARI   : part_106_dari_151.md (berakhir di kata global #445,912)
AKHIR-BAGIAN-LALU : "... Nextcloud, Velocity, dan overhead Geyser) memang sudah menyentuh plafon fisik single-thread CPU dan IOPS HDD."
AWAL-BAGIAN-INI   : "Playbook Optimasi & Pengujian Ulang Hapus total beban worldgen saat bermain dengan pregenerate + batas ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Playbook Optimasi & Pengujian Ulang
Hapus total beban worldgen saat bermain dengan pregenerate + batas peta
Pasang world border yang sesuai kapasitas disk (misalnya radius 2.500–4.000 blok dari spawn) lalu pregenerate seluruh isinya di luar jam main memakai Chunky (/chunky radius ..., /chunky start). Ini krusial terutama jika memakai TerraformGenerator, agar tidak ada lagi CPU yang tercekik akibat generasi chunk real-time.
Verifikasi: Cek progres /chunky progress hingga 100% selesai; setelah itu, teleportasi pemain ke titik acak di dalam border seharusnya tidak lagi memicu lonjakan CPU generasi chunk.

Pangkas ukuran chunk bubble dan batasi worker thread

Di server.properties: atur view-distance=6 (169 chunk/pemain, turun drastis dari 441) dan simulation-distance=4 (81 ticking chunk/pemain—memangkas 5,4× lipat beban aktif dibanding angka 10).

Di config/paper-global.yml: pada bagian pengaturan chunk system / chunk loading (chunk-loading-basic dan chunk-system), batasi laju load/generate chunk per pemain serta turunkan jumlah worker-threads (misalnya ke 1–2) agar proses pemuatan chunk tidak mencekik main thread laptop 2-core dan tidak membuat container lain ikut macet.
Verifikasi: Restart server dan ulangi skenario sebar 15 bot; drop sesaat saat teleportasi massal seharusnya terasa jauh lebih singkat dan tidak menjatuhkan TPS ke angka satu digit.

Matikan tabrakan pemain 
O
(
N
2
)
O(N 
2
 ) dan kendalikan ledakan mob cap

Di config/paper-global.yml: set collisions.enable-player-collisions: false untuk menghilangkan total perhitungan tabrakan antar-pemain.

Di config/paper-world-defaults.yml: atur collisions.max-entity-collisions: 2 dan misc.redstone-implementation: ALTERNATE_CURRENT.

Di spigot.yml: turunkan entity-tracking-range.players (misalnya ke 32 atau 24) dan perketat entity-activation-range.

Di bukkit.yml: pangkas spawn-limits.monsters (misalnya ke 25–35) dan naikkan ticks-per.monster-spawns ke 5–8.
Verifikasi: Uji 40 bot menumpuk kembali; jika sebelumnya 40 bot menghasilkan 8 TPS (~125 ms), MSPT seharusnya turun signifikan (dan lonjakan ke 80 bot tidak lagi naik 4× lipat).

Redam login storm dan kompresi ganda Velocity–Paper

Di config/paper-global.yml: turunkan misc.max-joins-per-tick ke 1 atau 2 agar puluhan pemain tidak diproses di satu tick yang sama (mencegah bot gagal masuk seperti botgila_37 dan botgila_41).

Jika backend Paper berada di belakang Velocity, set network-compression-threshold=-1 di server.properties Paper supaya kompresi tidak dikerjakan dua kali.

Di velocity.toml bagian [advanced], turunkan compression-level ke 1 atau 2 agar kompresi chunk awal tidak menghabiskan CPU.
Verifikasi: Ulangi login serentak 20–40 bot; semua bot harus berhasil masuk tanpa ada yang timeout, dan lonjakan ping awal turun lebih cepat ke angka baseline.

Rekam titik cekik asli saat tes sebar (CPU vs HDD vs GC)
Jalankan /spark profiler start --only-ticks-over 50 tepat sebelum menyebar bot (atau sebelum login), biarkan selama 30–60 detik saat spike terjadi, lalu hentikan dengan /spark profiler stop serta jalankan /spark gc. Secara bersamaan di terminal Ubuntu, pantau htop (khususnya persentase wa untuk I/O wait HDD) dan sensors untuk mengecek thermal throttling CPU laptop.
Verifikasi: Pastikan laporan Spark memperlihatkan 3 penyebab MSPT terbesar (apakah entity ticking, I/O chunk, jeda GC, atau plugin spesifik seperti SayanVanish, Multiverse-Inventories, atau InventoryRollbackPlus), serta angka wa di htop terkonfirmasi apakah HDD menjadi rem utamanya.

Lakukan stress test dengan pola pemain asli
Gunakan 15–20 bot yang masuk bertahap (jeda 1–2 detik per bot), lalu biarkan tersebar sambil bergerak pelan di dalam radius pregen selama 5–10 menit (bukan teleportasi diam serentak), sembari memastikan tugas berat lain di host seperti backup Pterodactyl atau sinkronisasi Nextcloud sedang tidak berjalan.
Verifikasi: Perhatikan nilai TPS rata-rata 5 menit di /spark tps; target aman untuk server produksi adalah MSPT konsisten di bawah 40 ms (menyisakan ruang napas 10 ms sebelum jatuh dari 20 TPS saat pemain asli melakukan aktivitas berat).

Kapan Harus Upgrade Hardware (Kalau Target Naik)
Kalau optimasi di atas sudah jalan namun kamu masih melihat wa (I/O wait) tinggi atau drop setiap kali pemain mengeksplorasi, tiga peningkatan ini punya dampak paling nyata dibanding sekadar menambah RAM (20 GB sudah lebih dari cukup):

Pindah penyimpanan server dari HDD 500 GB ke SSD (SATA/NVMe): Ini satu-satunya upgrade murah yang langsung memangkas habis gejala "drop sesaat" saat load/save chunk.

Gunakan kabel LAN ketimbang Wi-Fi wlp3s0: Menghilangkan variansi latensi dan bufferbloat saat banyak pemain menerima chunk bersamaan.

Pindah ke CPU single-thread lebih tinggi / hosting terpisah: Wajib jika targetmu memang ingin menampung 40–80 pemain aktif secara konsisten.

Kalau nanti kamu sempat menguji ulang skenario 15–20 bot bergerak setelah pregen dan penyetelan di atas, tempelkan hasil teratas dari /spark profiler beserta angka wa di htop—dari situ kita bisa langsung memotong plugin atau parameter terakhir yang paling menyita MSPT.

menurutmu dengan prossesor intel core i3 1115G4, kuat menampung berapa pemain aktif?

Jawaban tegasnya: untuk Survival SMP modern (PaperMC + plugin lengkap + Geyser Bedrock), Intel Core i3-1115G4 secara realistis sanggup menampung 10–15 pemain aktif dengan nyaman di 20 TPS pada kondisi homelab kamu sekarang—dan maksimal 20–25 pemain aktif jika sudah dioptimasi penuh dan pindah ke SSD. Melewati 30 pemain survival aktif dalam satu instance Paper sudah menyentuh plafon fisik prosesor ini.

Kenapa Angkanya di Situ? (Bedah Arsitektur i3-1115G4)
Banyak orang mengira Core i3 laptop pasti lemah untuk server Minecraft, padahal tidak sepenuhnya begitu. Ada dua sisi berlawanan di chip Tiger Lake ini:

Kelebihan utamanya adalah single-thread yang cukup tajam: Dengan fabrikasi 10 nm, 6 MB L3 Smart Cache, dan Max Turbo hingga 4,10 GHz, performanya per-core (skor Geekbench 6 Single-Core ~1.822, PassMark Single-Thread ~2.537) masih sangat mumpuni untuk menjalankan main tick thread Minecraft belasan pemain.

Tembok pembatasnya adalah jumlah core dan TDP laptop: i3-1115G4 hanya punya 2 core fisik / 4 thread dengan configurable TDP 12–28 W (clock dasar 1,70 GHz di 12 W hingga 3,00 GHz di 28 W). Dalam beban server nyata:

Core fisik ke-1 langsung dikunci oleh main tick loop Minecraft.

Sisa 1 core fisik (2 hyper-thread) diperebutkan oleh Garbage Collector JVM, Netty jaringan, chunk loading/saving, kompresi Velocity, translasi paket Geyser, ditambah container lain (Docker, Pterodactyl/Wings, Nextcloud).

Batas sustained clock 24/7: Di sasis laptop tipis seperti Acer Aspire A514-54G, saat beban CPU menyentuh 100% terus-menerus, prosesor tidak akan sanggup bertahan lama di 4,10 GHz. Begitu suhu dan power limit menekan frekuensi turun ke kisaran base clock, waktu tick (MSPT) ikut melar.

Estimasi Kapasitas Pemain Aktif (1 Instance Paper)
Skenario / Kondisi Server	Nyaman (19,5–20 TPS)	Batas Maksimal (16–19 TPS)	Catatan Bottleneck
Survival SMP homelab saat ini (HDD 500 GB + Geyser + plugin berat + container lain)	8–12 pemain	15–18 pemain	I/O HDD & rebutan core kedua saat eksplorasi/join
Survival SMP optimasi penuh (SSD + pregen Chunky + sim-dist=4, view-dist=6 + tuning Paper/Velocity)	15–20 pemain	20–25 pemain	Mentok di main thread & overhead Geyser/farm
Survival ringan / minim plugin (SSD + pregen, tanpa Geyser)	20–25 pemain	25–30 pemain	Batas keras 2 core fisik untuk GC + Netty + entity AI
Mode ringan (Lobby / Skyblock / Practice PvP)	30–40 pemain	45–50 pemain	Sedikit chunk & minim AI mob, beban murni paket jaringan
(Sebagai perbandingan, target 40–80 pemain Survival aktif dalam satu instance mustahil dipertahankan stabil di i3-1115G4—bahkan pada SSD sekalipun.)

Catatan Penting: 15 Bot Diam ≠ 15 Pemain Aktif
Hasil stress test kamu sebelumnya (15 bot = 20 TPS) itu persis di titik manis kemampuan i3-1115G4, tapi harus diberi faktor pengaman:

1 pemain survival aktif (lari eksplorasi, naik perahu/elytra, buka villager trading hall, bikin mob farm dan redstone) umumnya menyedot beban CPU & disk setara 2–3 bot yang diam.

Itu juga sebabnya angka puncak historis Asem Begete Network (15–18 pemain serentak) masih sejalan dengan batas atas kondisi HDD saat ini—server memang sanggup, tapi ruang napas (headroom) MSPT-nya sangat tipis saat beberapa pemain melakukan aktivitas berat bersamaan.

Kesimpulan Praktisnya
Kalau targetmu tetap komunitas kecil–menengah (10–20 pemain aktif), i3-1115G4 masih sangat layak—apalagi kamu punya RAM 20 GB yang sudah lebih dari cukup untuk alokasi heap Minecraft + Velocity + container. Langkah paling menguntungkan tanpa ganti prosesor adalah memindahkan penyimpanan server ke SSD NVMe (slot NVMe dan SATA 2,5" di Acer Aspire A514-54G bisa terpasang bersamaan) serta disiplin memakai pregen Chunky.

Sebaliknya, kalau rencana ke depan memang ingin menembus 30–80 pemain aktif, tidak ada optimasi software atau pemecahan server via Velocity di laptop yang sama yang akan cukup—karena semua instance tetap berebut 2 core fisik yang sama. Di titik itu, kamu wajib pindah ke CPU desktop/server dengan minimal 4–6 core kencang (IPC tinggi) untuk bisa bernapas lega.

saat ini server saya memiliki ping di 60-80ms saat pemain masuk, mengapa bisa segitu?

Ping 60–80 ms di server kamu sekarang sebenarnya sangat wajar dan tergolong sehat—bukan karena servernya lemot atau error. Angka itu adalah hasil alami dari rute memutar dua kali (hairpin) karena trafik publik harus melewati relay Azure Malaysia West (frps) di Kuala Lumpur sebelum kembali masuk ke homelab evknz (frpc) di kost Madiun.

Bedah Asal Angka 60–80 ms
Dengan setup play.evdev.my.id sekarang, setiap paket berjalan di jalur ini:
Pemain ↔ Azure Malaysia West (Kuala Lumpur) ↔ evknz (Wi-Fi wlp3s0) ↔ Velocity (25565) ↔ PaperMC TRPL Survival (25555)

Total latensinya merupakan penjumlahan dari tiap segmen:

Leg 1 — Pemain di Indonesia ↔ Azure Malaysia West (Kuala Lumpur): Di jalur backbone yang bersih saja, jarak jaringan Jakarta–Kuala Lumpur sudah di kisaran ~20–21 ms. Lewat ISP rumahan atau seluler (apalagi dari luar Jakarta), wajarnya berada di ~25–40 ms.

Leg 2 — Azure Malaysia West ↔ Homelab evknz via frp: Karena evknz berada di balik jaringan kost (tanpa port forwarding langsung), paket tidak berhenti di Kuala Lumpur, melainkan diteruskan balik menyeberang lagi ke Madiun. Ini menambah ~25–35 ms lagi—meskipun pemain dan servernya sama-sama di Indonesia.

Hop lokal & overhead aplikasi: Koneksi nirkabel Wi-Fi kost (wlp3s0), proses relay frps/frpc, dan penerusan lokal Velocity → PaperMC menyumbang sisa ~3–10 ms (terutama terasa saat jam ramai penghuni kost).

Totalnya: ~25–40 ms + ~25–35 ms + ~3–10 ms ≈ 53–85 ms, persis jatuh di angka 60–80 ms.

Kenapa Berasa di Batas Atas Saat Pemain Masuk?
Waktu pemain baru join, server harus memompa paket initial chunk cukup besar dari uplink Wi-Fi wlp3s0 menuju Azure lalu ke pemain. Kombinasi tiga hal kecil ini gampang mendorong ping ke 75–90+ ms sesaat:

Uplink Wi-Fi & bufferbloat: Trafik unggah dari laptop lewat Wi-Fi kost lebih rentan antrean (jitter) daripada koneksi kabel LAN, apalagi kalau ada penghuni lain yang lagi streaming atau download.

Kompresi & multiplexing: Kompresi zlib berulang dan antrean paket di satu koneksi fisik yang sama bisa menahan paket keepalive beberapa milidetik di belakang kiriman chunk.

Pengukuran KeepAlive: Nilai ping di daftar tab Minecraft tidak diukur terus-menerus per milidetik melainkan dari siklus paket keepalive—jadi sisa lonjakan saat login masih ikut terbaca beberapa detik pertama setelah pemain masuk.

Cara Memastikan Segmen Terlambat & Memangkasnya
Ukur Leg 1 dan Leg 2 terpisah
Dari terminal evknz, jalankan mtr -rw -c 20 <IP_Azure_Malaysia_West> (atau ping -c 10). Dari sisi pemain, jalankan ping -n 10 play.evdev.my.id. Selisih antara ping in-game (60–80 ms) dikurangi (Leg 1 + Leg 2) adalah overhead murni frp, Velocity, dan antrean server.

Pindahkan evknz dari Wi-Fi wlp3s0 ke kabel LAN
Ini langkah paling murah dan terasa untuk memangkas jitter dan lonjakan sesaat ketika pemain masuk berbarengan, terutama pada jam sibuk sore–malam.

Pastikan tidak ada kompresi ganda & cek setelan frpc.toml

Di server.properties Paper (TRPL Survival), biarkan network-compression-threshold=-1 karena Velocity sudah berjalan di mesin lokal yang sama (Velocity yang menangani kompresi ke arah luar).

Di frpc.toml, pastikan transport.useCompression dibiarkan false (default memang mati) supaya frp tidak mengompres ulang trafik Minecraft yang sudah terkompresi.

Karena transport.tcpMux aktif secara default (semua stream menumpang satu koneksi TCP fisik), kamu juga bisa memantau atau bereksperimen dengan transport.poolCount (mis. 5) untuk menyiapkan koneksi kerja siap pakai agar latensi pembukaan koneksi saat pemain baru masuk lebih rendah.

Cek batas fisik lokasi relay
Selama pemain dan server tetap berada di Indonesia sementara relay-nya di Kuala Lumpur (Malaysia West), ~60 ms sudah mendekati lantai fisik terbaik. Ping baru bisa turun drastis (mis. ke 25–45 ms) kalau nanti kuota Azure for Students mengizinkan pindah ke region Indonesia Central (Jakarta) atau memakai VPS relay lokal Indonesia—sebagai gambaran, selisih jalur backbone Indonesia Central ke Malaysia West saja sudah ~21 ms (atau ~17 ms ke Southeast Asia / Singapura).

Untuk Survival SMP, angka 60–80 ms itu masih sangat mulus (setara main di server publik Singapura/Malaysia dari Indonesia). Kalau kamu sempat cek hasil ping dari evknz ke IP VM Azure kamu, angkanya berhenti di berapa ms? Dari situ langsung ketahuan apakah yang lebih dominan Leg 1 (ISP pemain) atau Leg 2 (Wi-Fi/ISP kost).

bagaimana cara menurunkan ping rata-rata pemain?

Karena rute publik play.evdev.my.id saat ini memutar lewat Azure Malaysia West (Kuala Lumpur) lalu kembali ke evknz (Madiun), ping 60–80 ms sudah hampir menyentuh batas bawah fisik jaringan. Untuk menurunkannya secara nyata, pisahkan dua target: tuning gratis untuk memangkas jitter, lonjakan awal, dan sekitar 5–15 ms, serta memindahkan titik relay—satu-satunya cara memotong ping dasar secara drastis hingga kisaran 20–40 ms.

Ringkasan Dampak Setiap Cara
Metode	Estimasi Pengurangan	Biaya & Usaha	Catatan Utama
Pindah evknz dari Wi-Fi wlp3s0 ke kabel LAN	-3 hingga -10 ms + pangkas spike besar	Gratis (kabel LAN)	Paling ampuh meredam jitter jam ramai kost
Aktifkan TCP BBR + fq di evknz & VM Azure	Meredam lonjakan saat chunk awal	Gratis, 2 menit	Mengurangi antrean TCP, tidak memotong jarak fisik
Tuning frp (tcpMux, kcp/quic) & velocity.toml	-2 hingga -10 ms saat beban/login	Gratis, 5 menit	Efek kcp/quic wajib diuji A/B karena rawan throttle UDP
Pindah VM Azure ke Southeast Asia (Singapura)	~8–10 ms lebih rendah (teoritis)	Gratis (kredit Azure)	Selisih RTT dari Jakarta: 17 ms ke Singapura vs 21 ms ke KL (2× arah hairpin)
Pindah relay ke Jakarta (Indonesia Central / VPS lokal)	-25 hingga -40 ms	Kuota Azure / Rp59.000–Rp87.000/bln	Menghapus rute bolak-balik lintas negara
Urutan Langkah Optimasi (Dari Gratis hingga Paling Drastis)
Pindahkan evknz ke kabel LAN dan pastikan frpc tidak melewati Tailscale
Colokkan kabel Ethernet dari router kost ke evknz (lalu nonaktifkan sementara wlp3s0 atau naikkan prioritas metrik rute Ethernet) agar trafik tidak berebut kanal nirkabel. Selain itu, pastikan serverAddr di frpc.toml mengarah langsung ke IP publik VM Azure, bukan IP Tailscale (100.x.x.x), supaya trafik game tidak tersasar memutar melalui relay DERP Tailscale.
Verifikasi: Jalankan ip route get <IP_Publik_Azure> di terminal evknz—pastikan dev yang dipakai adalah interface Ethernet (enp...), bukan wlp3s0 atau tailscale0, lalu jalankan ping -c 20 <IP_Publik_Azure> dan pastikan angka mdev (jitter) turun di bawah 2–3 ms.

Aktifkan TCP BBR dan fq di kedua sisi (VM Azure frps dan evknz frpc)
Secara default Ubuntu masih memakai cubic yang mudah menahan laju pengiriman saat terjadi packet loss kecil, dan itu terasa sebagai lonjakan ping waktu pemain menerima initial chunk. Buat file konfigurasi /etc/sysctl.d/99-bbr.conf di kedua mesin:

Ini, TOML
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
Lalu terapkan langsung tanpa reboot dengan perintah:

Bash
sudo sysctl -p /etc/sysctl.d/99-bbr.conf
(Catatan: pengaturan ini hanya berlaku untuk koneksi TCP baru, jadi restart layanan frps/frpc setelah menerapkannya.)
Verifikasi: Jalankan sysctl net.ipv4.tcp_congestion_control (hasilnya harus bbr) dan periksa koneksi aktif lewat ss -tin state established untuk memastikan baris soket tunnel diawali bbr.

Tune velocity.toml agar paket masuk & kompresi tidak menumpuk di CPU
Pada velocity.toml bagian [advanced], nilai default compression-level = -1 sebenarnya memakai level zlib 6 yang cukup berat untuk prosesor i3-1115G4 saat puluhan paket chunk keluar serentak. Ubah ke 1 atau 2, lalu aktifkan tcp-fast-open = true (didukung di kernel Linux 4.14 ke atas) untuk mempercepat koneksi TCP baru saat pemain join:

Ini, TOML
[advanced]
compression-threshold = 256
compression-level = 1
tcp-fast-open = true
Pastikan network-compression-threshold=-1 tetap terpasang di server.properties Paper (TRPL Survival) agar tidak terjadi kompresi ganda.
Verifikasi: Restart Velocity, lalu minta pemain (atau bot) join ulang; lonjakan ping di detik-detik pertama seharusnya turun lebih cepat dibanding sebelumnya.

Uji A/B protokol dan multiplexing di frps.toml / frpc.toml

Opsi A — Matikan multiplexing TCP: Jika banyak pemain aktif bersamaan sering memicu head-of-line blocking pada satu koneksi tunnel, coba matikan tcpMux (wajib sama di kedua frps.toml dan frpc.toml) dan gunakan poolCount kecil agar koneksi baru langsung siap pakai:

Ini, TOML
# frps.toml
transport.tcpMux = false
transport.maxPoolCount = 5
Ini, TOML
# frpc.toml
transport.tcpMux = false
transport.poolCount = 3
Opsi B — Uji quic atau kcp (UDP): Jika ISP kost sering mengalami packet loss TCP yang membuat ping naik-turun, tambahkan quicBindPort = 7000 (atau kcpBindPort = 7000) di frps.toml dan buka port UDP 7000 di Azure NSG/UFW, lalu ubah serverPort = 7000 dan transport.protocol = "quic" (atau "kcp") di frpc.toml. Hati-hati: sebagian ISP/jaringan seluler membatasi trafik UDP, jadi langsung kembalikan ke "tcp" bila ping atau packet loss justru memburuk.

Pastikan transport.useCompression dibiarkan false karena Velocity sudah mengompres paket Minecraft.
Verifikasi: Bandingkan rata-rata ping in-game 5–10 pemain selama 5 menit sebelum dan sesudah perubahan—simpan konfigurasi hanya bila ping rata-rata atau kestabilannya benar-benar membaik.

Pindahkan titik relay lebih dekat (satu-satunya cara tembus di bawah 45 ms)

Jalur gratis (cek kuota Azure): Region Indonesia Central (Jakarta) secara resmi terdaftar di Azure dengan 3 availability zone; jika subscription Azure for Students kamu sekarang sudah diizinkan deploy di sana (atau bisa mencoba Southeast Asia / Singapura sebagai opsi kedua), ini langsung memangkas rute memutar. Dari data latensi backbone Microsoft, jarak RTT Indonesia Central ke Southeast Asia (Singapura) adalah 17 ms (16 ms arah sebaliknya), dibanding 21 ms ke Malaysia West (Kuala Lumpur). Karena trafik kamu melewati relay dua kali (hairpin), pindah ke Singapura saja berpotensi menghemat sekitar 8–10 ms total, sementara pindah ke Jakarta menghapus penyeberangan lintas negara sama sekali.

Jalur berbayar murah (VPS Jakarta): Jika kuota Azure Indonesia Central tetap terkunci, kamu bisa menyewa VPS kecil Jakarta khusus sebagai relay frps (atau WireGuard + port forward) sehingga target ping pemain Jawa/Indonesia realistis turun ke 25–45 ms. Beberapa opsi lokal ber-bandwidth tanpa batas antara lain Biznet Gio NEO Lite XS 1.1 (Rp59.000/bulan, 1 vCPU, 1 GB RAM, 60 GB SSD) atau IDCloudHost Cloud VPS eXtreme (NVMe) mulai Rp87.000/bulan. (Jika ingin ping paling rendah dan stabil sekaligus, memindahkan server Minecraft-nya langsung ke VPS Jakarta menghapus rute hairpin ke kost Madiun—tapi tentu mengorbankan kapasitas RAM 20 GB milik homelab kecuali biaya VPS dinaikkan.)
Verifikasi: Sebelum mengubah DNS play.evdev.my.id, jalankan ping -c 10 <IP_VPS_Baru> dari evknz sekaligus dari jaringan HP/pemain di Indonesia; jumlah keduanya ditambah ~3–5 ms akan langsung mencerminkan estimasi ping in-game baru kamu.

Hal yang Tidak Perlu Kamu Lakukan
Jangan berharap mengganti frp ke rathole (berbasis Rust) akan memangkas puluhan milidetik. Meskipun rathole menyalakan TCP_NODELAY secara default dan jauh lebih hemat RAM pada beban koneksi ekstrem, pada beban wajar latensi dasarnya setara dengan frp—apalagi pengembangannya praktis tidak banyak aktif sejak 2023. Fokus waktu terbaikmu tetap di kabel LAN + BBR + velocity.toml, lalu lokasi relay jika memang menargetkan ping di bawah 45 ms.

Kalau kamu sempat menjalankan ping -c 10 <IP_Azure_Malaysia_West> dari evknz setelah colok LAN (atau lewat Wi-Fi sekarang), boleh kirim hasilnya beserta nama ISP kostnya—dari angka itu bisa langsung dihitung batas ping terendah yang mungkin dicapai sebelum kamu memutuskan pindah region atau sewa VPS Jakarta.

untuk pilihan "Pindah VM Azure ke Southeast Asia (Singapura)" dan "Pindah relay ke Jakarta (Indonesia Central / VPS lokal)" tidak akan bisa kita implementasikan, karena tidak masuk cakupan azure student. mari kita kerjakan sisanya

Siap, kita tetap pakai relay Azure Malaysia West (85.211.177.143) dan fokus memeras performa maksimal dari sisi jaringan lokal, kernel Linux, Velocity, dan frp.

Supaya tahu pasti perubahan mana yang benar-benar menurunkan ping dan jitter (bukan cuma perasaan), jalankan berurutan dari Tahap 0 sampai Tahap 4—dan buat cadangan file config sebelum diedit.

Tahap 0 — Catat Baseline Saat Ini (di evknz)
Jalankan ini dulu sebelum mengubah apa pun untuk bahan perbandingan:

Bash
ip route get 85.211.177.143
ping -c 20 85.211.177.143
mtr -rw -c 20 85.211.177.143
(Kalau mtr belum terpasang, cukup lewati atau instal dulu dengan sudo apt install mtr-tiny.)

Catat dua angka dari output ping: nilai avg dan mdev (jitter).

Tahap 1 — Pastikan Rute evknz Lewat LAN & Tidak Memutar ke Tailscale
Colok kabel LAN dari router kost ke evknz. Cek nama interface Ethernet yang naik dan dapatkan IP dengan:

Bash
ip -br addr
ip -4 route show default
Pastikan interface kabel (mis. enp...) punya metrik rute lebih rendah daripada Wi-Fi wlp3s0—atau matikan sementara Wi-Fi kalau memang sudah stabil di LAN.

Cek target serverAddr di frpc.toml: Cari lokasi file frpc.toml dan unit systemd-nya dulu:

Bash
systemctl list-units --type=service '*frp*'
ps aux | grep frpc
Buka file frpc.toml yang tampil di perintah ps aux tadi, lalu pastikan serverAddr terisi langsung "85.211.177.143", bukan IP Tailscale (100.x.x.x).

Verifikasi: Jalankan ulang:

Bash
ip route get 85.211.177.143
ping -c 20 85.211.177.143
Pastikan output ip route get menampilkan dev enp... (bukan wlp3s0 atau tailscale0). Di kabel LAN yang sehat, angka mdev biasanya turun drastis (sering kali di bawah 2–3 ms).

Tahap 2 — Aktifkan TCP BBR + fq & TCP Fast Open (di evknz DAN Azure 85.211.177.143)
Jalankan blok perintah yang sama di kedua mesin (SSH ke VM Azure dan terminal evknz).

Cek dukungan kernel dan simpan state awal (untuk rollback):

Bash
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.ipv4.tcp_fastopen
Pastikan bbr muncul di daftar tcp_available_congestion_control.

Tulis file konfigurasi persisten dan terapkan:

Bash
sudo tee /etc/sysctl.d/99-mc-network.conf > /dev/null <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.ipv4.tcp_fastopen=3
EOF
sudo sysctl -p /etc/sysctl.d/99-mc-network.conf
net.core.default_qdisc=fq dan net.ipv4.tcp_congestion_control=bbr mengaktifkan pacing dan kontrol kongesti BBR, sedangkan net.ipv4.tcp_fastopen=3 mengaktifkan TCP Fast Open untuk klien dan server (0=nonaktif, 1=klien, 2=server, 3=keduanya).

Terapkan ke koneksi frp:
BBR hanya otomatis dipakai oleh koneksi TCP baru, jadi restart layanan frps di Azure dan frpc di evknz (ganti <nama_service> sesuai hasil systemctl list-units tadi):

Bash
sudo systemctl restart <nama_service_frp>
(Catatan: net.core.default_qdisc=fq hanya dipakai saat qdisc interface baru dibuat; kalau tc qdisc show masih menampilkan fq_codel, lakukan reboot sekali saat server kosong supaya fq aktif penuh di interface fisik.)

Verifikasi:

Bash
sysctl net.core.default_qdisc net.ipv4.tcp_congestion_control net.ipv4.tcp_fastopen
tc qdisc show
ss -tin state established '( dport = :7000 or sport = :7000 )'
(Ganti 7000 dengan bindPort/serverPort frp yang kamu pakai.) Pastikan baris detail soket aktif diawali bbr.

Tahap 3 — Optimasi velocity.toml & Pastikan Paper Tidak Kompresi Ganda
Buka panel Pterodactyl, masuk ke File Manager masing-masing server, lalu backup file sebelum mengedit:

Di container Velocity (velocity.toml):
Pada bagian [advanced], set nilai berikut (di default Velocity, compression-level = -1 sebenarnya memakai level zlib 6 yang cukup berat untuk i3-1115G4, dan tcp-fast-open default-nya false):

Ini, TOML
[advanced]
compression-threshold = 256
compression-level = 1
tcp-fast-open = true
Karena evknz berjalan di Linux dan net.ipv4.tcp_fastopen=3 sudah aktif di Tahap 2, opsi tcp-fast-open = true aman diaktifkan.

Di container PaperMC TRPL Survival (server.properties):
Pastikan baris ini bernilai -1:

Properties
network-compression-threshold=-1
Ini memastikan Paper tidak melakukan kompresi dua kali karena Velocity lokal sudah menanganinya ke arah pemain.

Verifikasi: Restart Paper (bila baris tadi berubah) lalu restart Velocity. Pastikan di log console tidak ada error parsing config dan pemain tetap bisa masuk normal ke play.evdev.my.id.

Tahap 4 — Audit & Uji A/B frps.toml / frpc.toml
Lakukan backup dulu (cp frps.toml frps.toml.bak dan cp frpc.toml frpc.toml.bak).

Pertama, cek isi blok [[proxies]] di frpc.toml: pastikan transport.useCompression diset false (atau tidak diaktifkan) karena trafik Minecraft sudah dikompres oleh Velocity.

Setelah itu, uji satu per satu (jangan ubah A dan B bersamaan) sambil mencatat ping rata-rata pemain selama 5 menit:

Opsi A — Matikan tcpMux + Pakai Connection Pool
Tujuannya mengurangi risiko head-of-line blocking saat banyak pemain menerima chunk bersamaan di satu stream tunnel. Hati-hati jangan tertukar: maxPoolCount khusus di frps.toml, sedangkan poolCount khusus di frpc.toml.

Tambah/ubah di frps.toml (Azure):

Ini, TOML
# pastikan tcpMux sama di frps dan frpc
transport.tcpMux = false
transport.maxPoolCount = 5
Tambah/ubah di frpc.toml (evknz):

Ini, TOML
transport.tcpMux = false
transport.poolCount = 3
(Konfigurasi transport.tcpMux wajib identik di kedua sisi.) Restart frps dulu, baru restart frpc, lalu cek status dan log: sudo journalctl -u <nama_service> -n 30 --no-pager.

Opsi B — Uji Protokol quic (UDP) bila Ping Masih Naik-Turun
Kalau di Opsi A ping tetap sering melonjak karena packet loss TCP dari jaringan kost, coba alihkan jalur kontrol/transport frp ke quic (UDP). Prioritaskan quic daripada kcp, karena kcp di frp punya catatan kendala salah pilih IP sumber balasan saat bindAddr = "0.0.0.0", sedangkan quic menjaga IP tujuan sebagai alamat balasan (IP_PKTINFO).

Buka port UDP baru (misalnya 7002) di Azure NSG (Inbound rule untuk VM 85.211.177.143) dan UFW VM Azure (sudo ufw allow 7002/udp).

Di frps.toml (Azure), pertahankan bindPort yang ada lalu tambahkan:

Ini, TOML
quicBindPort = 7002
Di frpc.toml (evknz), arahkan serverPort ke port QUIC tersebut dan ganti protokolnya:

Ini, TOML
serverPort = 7002
transport.protocol = "quic"
Restart frps lalu frpc, dan cek log pastikan muncul frps quic listen on ...:7002 serta frpc login sukses.

Aturan balik kanan: Jika ISP kost membatasi UDP atau ping/disconnect justru lebih buruk dibanding TCP+BBR, langsung kembalikan serverPort ke port TCP awal dan hapus baris transport.protocol = "quic".

Kalau sudah menjalankan Tahap 0 sampai Tahap 2, kirimkan output ip route get 85.211.177.143, ping -c 20 85.211.177.143, dan ss -tin ke sini—plus potong bagian relevan isi frps.toml & frpc.toml (hapus auth.token dulu sebelum ditempel)—supaya kita bisa langsung cek angka sebelum/sesudah dan rapikan Tahap 4 sesuai port yang sekarang aktif.

evankece325@evknz:~$ ip route get 85.211.177.143

85.211.177.143 via 192.168.1.1 dev enp2s0 src 192.168.1.3 uid 1000

cache

evankece325@evknz:~$ ping -c 20 85.211.177.143

PING 85.211.177.143 (85.211.177.143) 56(84) bytes of data.



--- 85.211.177.143 ping statistics ---

20 packets transmitted, 0 received, 100% packet loss, time 19448ms



evankece325@evknz:~$ mtr -rw -c 20 85.211.177.143

Start: 2026-12-19T18:31:30+0700

HOST: evknz Loss% Snt Last Avg Best Wrst StDev

1.|-- _gateway 0.0% 20 0.6 0.6 0.5 0.7 0.1

2.|-- 10.108.0.1 0.0% 20 4.1 4.3 3.8 6.5 0.7

3.|-- 180.250.252.49 0.0% 20 4.1 4.0 3.6 4.2 0.2

4.|-- 36.94.255.113 5.0% 20 14.3 15.9 13.8 29.5 4.2

5.|-- 36.94.255.114 0.0% 20 14.6 14.9 13.7 24.5 2.4

6.|-- be1201.ewa01.jkt32.ntwk.msn.net 0.0% 20 15.7 15.2 14.0 16.3 0.7

7.|-- be1124.owr01.jkt34.ntwk.msn.net 0.0% 20 33.4 33.3 32.4 34.2 0.5

8.|-- 51.10.70.252 0.0% 20 34.0 43.4 32.4 102.1 22.9

9.|-- be2.owr01.kul20.ntwk.msn.net 0.0% 20 33.2 33.4 32.5 34.1 0.6

10.|-- be1011.rwa02.kul20.ntwk.msn.net 0.0% 20 33.6 33.8 32.6 39.9 1.5

11.|-- ??? 100.0 20 0.0 0.0 0.0 0.0 0.0

evankece325@evknz:~$

Kabar bagus: dari output ini, jalur lokal evknz ke Azure sudah sangat bersih dan sudah memakai kabel LAN (enp2s0), jadi masalah ping 60–80 ms bukan berasal dari Wi-Fi, packet loss, maupun jitter lokal.

Bedah Hasil Diagnostik
Kabel LAN aktif (enp2s0): Rute ke 85.211.177.143 keluar lewat dev enp2s0 (IP 192.168.1.3, gateway 192.168.1.1), bukan wlp3s0 atau tailscale0. Latensi hop 1 ke router cuma 0.6 ms (StDev 0.1 ms).

100% packet loss di ping dan hop 11 (???) itu normal: Azure NSG / firewall VM secara default memblokir paket ICMP (echo request). Koneksi game kamu tetap jalan normal—itu bukan indikasi putus.

Anomali hop 4 dan hop 8 bukan packet loss / lag asli:

Hop 4 (36.94.255.113) mencatat 5.0% loss, tetapi hop 5 sampai hop 10 semuanya 0.0% loss. Artinya router hop 4 cuma membatasi balasan ICMP (rate-limiting).

Hop 8 (51.10.70.252) melonjak sampai Wrst 102.1 ms (StDev 22.9 ms), namun hop 9 (kul20) langsung balik datar di 33.4 ms (StDev 0.6 ms). Itu murni antrean balasan ICMP di router transit, bukan kemacetan jalur trafik utama.

Peta latensi sebenarnya:

Segmen	Hop di mtr	Avg RTT	StDev	Arti
evknz → Router	1 (_gateway)	0.6 ms	0.1 ms	LAN kabel sangat stabil
Router → Edge ISP & Peering Jakarta	2–6 (10.108.0.1 → jkt32.ntwk.msn.net)	4.0–15.2 ms	0.2–0.7 ms	Masuk ke backbone Microsoft Jakarta dalam ~15 ms
Backbone Microsoft Jakarta → KL	7–10 (jkt34 → rwa02.kul20.ntwk.msn.net)	33.3–33.8 ms	0.5–1.5 ms	Tambahan jarak fisik ~18 ms ke datacenter Azure Malaysia West
Apa Artinya untuk Target Ping?
Angka ~34 ms dari evknz ke Kuala Lumpur (rwa02.kul20) sudah sangat dekat dengan lantai fisik serat optik (Madiun → Jakarta ~15 ms + Jakarta → Kuala Lumpur ~18 ms). Dengan rute memutar (hairpin):

Leg 2 (evknz ↔ Azure KL): ~34 ms

Leg 1 (Pemain di Indonesia ↔ Azure KL): ~26–40 ms (tergantung ISP dan lokasi kota)

Total dasar fisik: ~60–74 ms

Artinya tidak ada trik jaringan lokal lagi yang bisa memotong rata-rata dasar jauh di bawah ~60–65 ms selama relay masih di Malaysia West. Fokus Tahap 2–4 sekarang adalah membuang overhead di atas lantai fisik itu supaya ping tetap rapat di ~65–72 ms dan tidak lagi melonjak ke 85–100+ ms saat pemain masuk atau menerima chunk bersamaan.

Langkah Lanjutan Sekarang
Ukur RTT asli sampai ke VM (hop 11) lewat TCP
Karena ICMP diblokir, jalankan mtr mode TCP ke port game publik agar angka asli hingga ke VM 85.211.177.143 terbaca (bukan berhenti di hop 10):

Bash
<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 107 dari 151
FILE-INI          : part_107_dari_151.md
KATA-GLOBAL       : #445,913 s.d. #450,509 dari 650,101 kata
SHA256-ISI        : a96096b959a4
ID-KELUAR         : [BATAS-107]  --> cocokkan dengan ID-MASUK di awal part_108_dari_151.md
BERLANJUT-KE      : part_108_dari_151.md (dimulai di kata global #450,510)
ALASAN-POTONG     : batas maksimal (akhir baris sebelumnya)
BLOK-KODE-TERBUKA : YA (periksa tutup ``` di bagian berikut)
AKHIR-BAGIAN-INI  : "... publik agar angka asli hingga ke VM 85.211.177.143 terbaca (bukan berhenti di hop 10): Bash"
AWAL-BAGIAN-BARU  : "sudo mtr --tcp -P 25565 -rw -c 20 85.211.177.143 Verifikasi: Hop 11 menampilkan 85.211.177.143 dengan ..."
=============================================================== -->
