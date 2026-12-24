<!-- ==================== PENANDA-AWAL-BAGIAN ====================
BAGIAN            : 53 dari 151
FILE-INI          : part_053_dari_151.md
KATA-GLOBAL       : #209,226 s.d. #213,228 dari 650,101 kata (4,003 kata)
SHA256-ISI        : da96806f1376
ID-MASUK          : [BATAS-052]  <-- cocokkan dengan ID-KELUAR di akhir part_052_dari_151.md
TERSAMBUNG-DARI   : part_052_dari_151.md (berakhir di kata global #209,225)
AKHIR-BAGIAN-LALU : "... pastikan kabel terpasang rapat dan lampu indikator port Ethernet menyala sebelum lanjut ke langkah berikutnya."
AWAL-BAGIAN-INI   : "Pindahkan Sesi SSH ke IP LAN Baru atau Tailscale (100.77.122.17) Jika Anda masuk ke terminal ..."
=============================================================== -->
<!-- MULAI-ISI-MURNI -->
Pindahkan Sesi SSH ke IP LAN Baru atau Tailscale (100.77.122.17)
Jika Anda masuk ke terminal menggunakan IP Wi-Fi lama (192.168.1.3), buka sesi SSH baru menggunakan IP LAN milik enp2s0 atau IP Tailscale 100.77.122.17.
Verifikasi: Jalankan ss -tn state established '( sport = :22 )' pada sesi baru dan pastikan kolom Local Address menampilkan IP enp2s0 atau 100.77.122.17, bukan 192.168.1.3.

Nonaktifkan Timer & Watchdog Wi-Fi Homelab
Matikan timer systemd untuk wifi-watchdog dan wifi-quality, serta nonaktifkan pemanggilan homelab-wifi-guard.sh di dalam homelab-watchdog.sh agar skrip otomasi tidak menyalakan ulang radio Wi-Fi:

Bash
sudo systemctl disable --now homelab-wifi-watchdog.timer homelab-wifi-quality.timer 2>/dev/null || true
sudo sed -i 's|^/usr/local/bin/homelab-wifi-guard.sh|# &|' /usr/local/bin/homelab-watchdog.sh
Verifikasi: Jalankan grep -n 'wifi-guard' /usr/local/bin/homelab-watchdog.sh && systemctl list-timers --all | grep wifi dan pastikan baris homelab-wifi-guard.sh sudah diawali tanda # serta tidak ada timer Wi-Fi yang aktif.

Cadangkan 99-wifi.yaml dan Matikan Interface wlp3s0
Pindahkan konfigurasi Wi-Fi Netplan ke folder cadangan, terapkan Netplan agar sistem hanya memakai 90-lan.yaml, lalu matikan interface wlp3s0 dan blokir radio Wi-Fi di tingkat kernel agar tetap mati setelah reboot:

Bash
sudo mkdir -p /root/netplan-backup
sudo mv /etc/netplan/99-wifi.yaml /root/netplan-backup/
sudo netplan apply
sudo ip link set wlp3s0 down
sudo rfkill block wifi
Verifikasi: Jalankan ip -4 -br addr show && ip route show default && rfkill list wifi. Pastikan wlp3s0 berstatus DOWN tanpa alamat IP, rute default hanya melewati dev enp2s0, dan rfkill menampilkan Soft blocked: yes.

Setelah koneksi LAN aktif dan Wi-Fi mati, jalankan docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;" lalu kirimkan hasilnya agar kita bisa langsung menghijaukan indikator node Pterodactyl yang masih merah.

evankece325@evknz:~$ ip -4 -br addr show && ip route show default

lo UNKNOWN 127.0.0.1/8

wlp3s0 UP 192.168.1.3/24 metric 600

tailscale0 UNKNOWN 100.77.122.17/32

pterodactyl0 UP 172.25.0.1/16

br-dd7967963f1c UP 172.20.0.1/16

br-ec381b8728d3 UP 172.21.0.1/16

docker0 UP 172.17.0.1/16

br-2b24161908aa UP 172.19.0.1/16

br-2c2b5deeca44 UP 172.18.0.1/16

br-caa7a5039f3e UP 172.22.0.1/16

default via 192.168.1.1 dev wlp3s0 proto dhcp src 192.168.1.3 metric 600

Interface enp2s0 tidak muncul di hasil ip -4 -br addr show karena perintah tersebut hanya menampilkan interface yang sudah mendapatkan alamat IPv4. Pada pengecekan sebelumnya, enp2s0 sudah aktif secara konfigurasi (UP), tetapi masih berstatus NO-CARRIER—artinya belum ada sinyal koneksi fisik (Layer 1) antara port Ethernet laptop dan router/switch. Biarkan Wi-Fi (wlp3s0) tetap menyala sampai enp2s0 mendapatkan IP agar sesi SSH Anda tidak terputus.

Lakukan pemeriksaan dan perbaikan fisik berikut:

Cek Status Deteksi Kabel Fisik (Link detected)
Jalankan perintah berikut untuk memeriksa apakah kartu jaringan laptop mendeteksi sinyal listrik dari kabel LAN:

Bash
sudo ethtool enp2s0 | grep -E 'Speed|Duplex|Auto-negotiation|Link detected' ; networkctl status enp2s0
Verifikasi: Periksa baris Link detected:. Jika tertulis no, sinyal fisik dari kabel atau port router belum masuk ke NIC laptop.

Periksa Kabel RJ45 dan Pindahkan Port LAN di Router/Modem

Pastikan kedua ujung konektor RJ45 terpasang rapat (berbunyi klik) dan lampu LED indikator di port LAN router menyala.

Periksa nomor port di modem/ONT: Pada banyak router/ONT bawaan ISP (seperti Huawei atau ZTE), port LAN 3 dan LAN 4 sering kali dikunci untuk layanan IPTV/STB atau dinonaktifkan sehingga tidak memberikan sinyal DHCP internet. Coba pindahkan kabel ke port LAN 1 atau LAN 2, atau uji dengan kabel LAN cadangan.

Verifikasi: Lampu indikator port LAN menyala dan perintah sudo ethtool enp2s0 | grep "Link detected" berubah menjadi Link detected: yes.

Picu Permintaan DHCP pada enp2s0
Setelah Link detected berstatus yes, segarkan interface Ethernet melalui systemd-networkd agar segera memperoleh alamat IP:

Bash
sudo networkctl reconfigure enp2s0 && sleep 3 && ip -4 -br addr show
Verifikasi: Interface enp2s0 muncul di output ip -4 -br addr show dengan status UP dan alamat IP lokal (192.168.1.x/24). Setelah IP LAN ini muncul, Anda baru dapat berpindah sesi SSH ke IP tersebut dan mematikan wlp3s0.

evankece325@evknz:~$ sudo ethtool enp2s0 | grep -E 'Speed|Duplex|Auto-negotiation|Link detected' ; networkctl status enp2s0

Speed: 1000Mb/s

Duplex: Full

Auto-negotiation: on

Link detected: yes

● 2: enp2s0

Link File: /run/systemd/network/10-netplan-enp2s0.link

Network File: /run/systemd/network/10-netplan-enp2s0.network

State: routable (configured)

Online state: online

Type: ether

Path: pci-0000:02:00.0

Driver: r8169

Vendor: Realtek Semiconductor Co., Ltd.

Model: RTL8111/8168/8211/8411 PCI Express Gigabit Ethernet Controller

Alternative Names: enx088fc389a1de

Hardware Address: 08:8f:c3:89:a1:de (COMPAL INFORMATION (KUNSHAN) CO., LTD.)

MTU: 1500 (min: 68, max: 9194)

QDisc: pfifo_fast

IPv6 Address Generation Mode: eui64

Number of Queues (Tx/Rx): 1/1

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

ESCOC



n-enp2s0.link

n-enp2s0.network











.

ress Gigabit Ethernet Controller



RMATION (KUNSHAN) CO., LTD.)

















8.1.1)

9:a1de















ESCOD

● 2: enp2s0

Link File: /run/systemd/network/10-netplan-enp2s0.link

Network File: /run/systemd/network/10-netplan-enp2s0.network

State: routable (configured)

Online state: online

Type: ether

Path: pci-0000:02:00.0

Driver: r8169

Vendor: Realtek Semiconductor Co., Ltd.

Model: RTL8111/8168/8211/8411 PCI Express Gigabit Ethernet Controller

Alternative Names: enx088fc389a1de

Hardware Address: 08:8f:c3:89:a1:de (COMPAL INFORMATION (KUNSHAN) CO., LTD.)

MTU: 1500 (min: 68, max: 9194)

QDisc: pfifo_fast

IPv6 Address Generation Mode: eui64

Number of Queues (Tx/Rx): 1/1

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

ESCOC



n-enp2s0.link

n-enp2s0.network











.

ress Gigabit Ethernet Controller



RMATION (KUNSHAN) CO., LTD.)

















8.1.1)

9:a1de















ESCOC



























































ESCOD



n-enp2s0.link

n-enp2s0.network











.

ress Gigabit Ethernet Controller



RMATION (KUNSHAN) CO., LTD.)

















8.1.1)

9:a1de















ESCOD

● 2: enp2s0

Link File: /run/systemd/network/10-netplan-enp2s0.link

Network File: /run/systemd/network/10-netplan-enp2s0.network

State: routable (configured)

Online state: online

Type: ether

Path: pci-0000:02:00.0

Driver: r8169

Vendor: Realtek Semiconductor Co., Ltd.

Model: RTL8111/8168/8211/8411 PCI Express Gigabit Ethernet Controller

Alternative Names: enx088fc389a1de

Hardware Address: 08:8f:c3:89:a1:de (COMPAL INFORMATION (KUNSHAN) CO., LTD.)

MTU: 1500 (min: 68, max: 9194)

QDisc: pfifo_fast

IPv6 Address Generation Mode: eui64

Number of Queues (Tx/Rx): 1/1

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

ESCOD

● 2: enp2s0

Link File: /run/systemd/network/10-netplan-enp2s0.link

Network File: /run/systemd/network/10-netplan-enp2s0.network

State: routable (configured)

Online state: online

Type: ether

Path: pci-0000:02:00.0

Driver: r8169

Vendor: Realtek Semiconductor Co., Ltd.

Model: RTL8111/8168/8211/8411 PCI Express Gigabit Ethernet Controller

Alternative Names: enx088fc389a1de

Hardware Address: 08:8f:c3:89:a1:de (COMPAL INFORMATION (KUNSHAN) CO., LTD.)

MTU: 1500 (min: 68, max: 9194)

QDisc: pfifo_fast

IPv6 Address Generation Mode: eui64

Number of Queues (Tx/Rx): 1/1

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

ESCOD

● 2: enp2s0

Link File: /run/systemd/network/10-netplan-enp2s0.link

Network File: /run/systemd/network/10-netplan-enp2s0.network

State: routable (configured)

Online state: online

Type: ether

Path: pci-0000:02:00.0

Driver: r8169

Vendor: Realtek Semiconductor Co., Ltd.

Model: RTL8111/8168/8211/8411 PCI Express Gigabit Ethernet Controller

Alternative Names: enx088fc389a1de

Hardware Address: 08:8f:c3:89:a1:de (COMPAL INFORMATION (KUNSHAN) CO., LTD.)

MTU: 1500 (min: 68, max: 9194)

QDisc: pfifo_fast

IPv6 Address Generation Mode: eui64

Number of Queues (Tx/Rx): 1/1

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

Activation Policy: up

Required For Online: yes

DHCPv4 Client ID: IAID:0x5de26c15/DUID

DHCPv6 Client IAID: 0x5de26c15

DHCPv6 Client DUID: DUID-EN/Vendor:0000ab118f930372da5179dd



Des 13 09:26:03 evknz systemd-networkd[146996]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Link UP

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Link UP

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 17:30:30 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:32 evknz systemd-networkd[370513]: enp2s0: Gained IPv6LL

Des 13 17:30:33 evknz systemd-networkd[370513]: enp2s0: Lost carrier

Des 13 17:30:36 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:42 evknz systemd-networkd[370513]: enp2s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired fro>

ESCOD

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

Activation Policy: up

Required For Online: yes

DHCPv4 Client ID: IAID:0x5de26c15/DUID

DHCPv6 Client IAID: 0x5de26c15

DHCPv6 Client DUID: DUID-EN/Vendor:0000ab118f930372da5179dd



Des 13 09:26:03 evknz systemd-networkd[146996]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Link UP

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Link UP

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 17:30:30 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:32 evknz systemd-networkd[370513]: enp2s0: Gained IPv6LL

Des 13 17:30:33 evknz systemd-networkd[370513]: enp2s0: Lost carrier

Des 13 17:30:36 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:42 evknz systemd-networkd[370513]: enp2s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired fro>

ESCOD

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

Activation Policy: up

Required For Online: yes

DHCPv4 Client ID: IAID:0x5de26c15/DUID

DHCPv6 Client IAID: 0x5de26c15

DHCPv6 Client DUID: DUID-EN/Vendor:0000ab118f930372da5179dd



Des 13 09:26:03 evknz systemd-networkd[146996]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Link UP

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Link UP

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 17:30:30 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:32 evknz systemd-networkd[370513]: enp2s0: Gained IPv6LL

Des 13 17:30:33 evknz systemd-networkd[370513]: enp2s0: Lost carrier

Des 13 17:30:36 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:42 evknz systemd-networkd[370513]: enp2s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired fro>

ESCOD

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

Activation Policy: up

Required For Online: yes

DHCPv4 Client ID: IAID:0x5de26c15/DUID

DHCPv6 Client IAID: 0x5de26c15

DHCPv6 Client DUID: DUID-EN/Vendor:0000ab118f930372da5179dd



Des 13 09:26:03 evknz systemd-networkd[146996]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Link UP

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Link UP

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 17:30:30 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:32 evknz systemd-networkd[370513]: enp2s0: Gained IPv6LL

Des 13 17:30:33 evknz systemd-networkd[370513]: enp2s0: Lost carrier

Des 13 17:30:36 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:42 evknz systemd-networkd[370513]: enp2s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired fro>

ESCOD

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

Activation Policy: up

Required For Online: yes

DHCPv4 Client ID: IAID:0x5de26c15/DUID

DHCPv6 Client IAID: 0x5de26c15

DHCPv6 Client DUID: DUID-EN/Vendor:0000ab118f930372da5179dd



Des 13 09:26:03 evknz systemd-networkd[146996]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Link UP

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Link UP

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 17:30:30 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:32 evknz systemd-networkd[370513]: enp2s0: Gained IPv6LL

Des 13 17:30:33 evknz systemd-networkd[370513]: enp2s0: Lost carrier

Des 13 17:30:36 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:42 evknz systemd-networkd[370513]: enp2s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired fro>

ESCOD

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

Activation Policy: up

Required For Online: yes

DHCPv4 Client ID: IAID:0x5de26c15/DUID

DHCPv6 Client IAID: 0x5de26c15

DHCPv6 Client DUID: DUID-EN/Vendor:0000ab118f930372da5179dd



Des 13 09:26:03 evknz systemd-networkd[146996]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Link UP

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Link UP

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 17:30:30 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:32 evknz systemd-networkd[370513]: enp2s0: Gained IPv6LL

Des 13 17:30:33 evknz systemd-networkd[370513]: enp2s0: Lost carrier

Des 13 17:30:36 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:42 evknz systemd-networkd[370513]: enp2s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired fro>

ESCOD

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

Activation Policy: up

Required For Online: yes

DHCPv4 Client ID: IAID:0x5de26c15/DUID

DHCPv6 Client IAID: 0x5de26c15

DHCPv6 Client DUID: DUID-EN/Vendor:0000ab118f930372da5179dd



Des 13 09:26:03 evknz systemd-networkd[146996]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Link UP

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Link UP

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 17:30:30 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:32 evknz systemd-networkd[370513]: enp2s0: Gained IPv6LL

Des 13 17:30:33 evknz systemd-networkd[370513]: enp2s0: Lost carrier

Des 13 17:30:36 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:42 evknz systemd-networkd[370513]: enp2s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired fro>

ESCOD

Auto negotiation: yes

Speed: 1Gbps

Duplex: full

Port: tp

Address: 192.168.1.8 (DHCPv4 via 192.168.1.1)

2404:c0:be01:2d6f:a8f:c3ff:fe89:a1de

fe80::a8f:c3ff:fe89:a1de

Gateway: 192.168.1.1

fe80::1

DNS: 182.8.64.13

182.8.64.11

2404:c0:d400::5:1

2404:c0:b200::3:1

Activation Policy: up

Required For Online: yes

DHCPv4 Client ID: IAID:0x5de26c15/DUID

DHCPv6 Client IAID: 0x5de26c15

DHCPv6 Client DUID: DUID-EN/Vendor:0000ab118f930372da5179dd



Des 13 09:26:03 evknz systemd-networkd[146996]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Link UP

Des 13 10:08:05 evknz systemd-networkd[175447]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Link UP

Des 13 15:06:21 evknz systemd-networkd[370513]: enp2s0: Configuring with /run/systemd/network/10-netplan-enp2s0.network.

Des 13 17:30:30 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:32 evknz systemd-networkd[370513]: enp2s0: Gained IPv6LL

Des 13 17:30:33 evknz systemd-networkd[370513]: enp2s0: Lost carrier

Des 13 17:30:36 evknz systemd-networkd[370513]: enp2s0: Gained carrier

Des 13 17:30:42 evknz systemd-networkd[370513]: enp2s0: DHCPv4 address 192.168.1.8/24, gateway 192.168.1.1 acquired fro>

lines 17-45/45 (END)

Kabel LAN sudah aktif di kecepatan penuh 1000Mb/s (Full Duplex) dan enp2s0 telah memperoleh IP 192.168.1.8 dari gateway 192.168.1.1. (Jika layar terminal masih tertahan di tampilan lines 17-45/45 (END) milik networkctl, tekan tombol q terlebih dahulu untuk kembali ke prompt shell.)

Sekarang aman untuk memindahkan fokus koneksi sepenuhnya ke LAN dan mematikan Wi-Fi:

Pastikan Sesi SSH Anda Tidak Menggunakan IP Wi-Fi Lama (192.168.1.3)
Periksa alamat lokal yang dipakai koneksi SSH Anda saat ini:

Bash
ss -tn state established '( sport = :22 )'
Verifikasi: Jika kolom Local Address masih menampilkan 192.168.1.3:22, buka sesi SSH baru ke 192.168.1.8 atau 100.77.122.17 sebelum menjalankan langkah berikutnya agar terminal tidak terputus.

Matikan Watchdog Wi-Fi dan Nonaktifkan wlp3s0 Secara Permanen
Hentikan timer/skrip pemantau Wi-Fi agar tidak menyalakan ulang radio secara otomatis, cadangkan konfigurasi Netplan Wi-Fi, lalu matikan interface wlp3s0:

Bash
sudo systemctl disable --now homelab-wifi-watchdog.timer homelab-wifi-quality.timer 2>/dev/null || true
sudo sed -i 's|^/usr/local/bin/homelab-wifi-guard.sh|# &|' /usr/local/bin/homelab-watchdog.sh
sudo mkdir -p /root/netplan-backup
sudo mv /etc/netplan/99-wifi.yaml /root/netplan-backup/
sudo netplan apply
sudo ip link set wlp3s0 down
sudo rfkill block wifi
Verifikasi: Jalankan ip -4 -br addr show && ip route show default && rfkill list wifi. Pastikan wlp3s0 sudah hilang dari daftar IPv4, rute default hanya melewati dev enp2s0, dan rfkill menampilkan Soft blocked: yes.

Cek Konfigurasi Node Pterodactyl untuk Menghijaukan Status Merah
Setelah migrasi ke LAN selesai, periksa pengaturan fqdn dan protokol (scheme) Node yang tersimpan di database Panel:

Bash
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"
Verifikasi: Tempelkan hasil query tabel nodes di atas agar kita bisa langsung menyelaraskan alamat Node dan menghijaukan indikatornya.

evankece325@evknz:~$ ss -tn state established '( sport = :22 )'

Recv-Q Send-Q Local Address:Port Peer Address:Port

evankece325@evknz:~$

Output kosong pada ss -tn menunjukkan tidak ada sesi SSH TCP yang terikat ke IP Wi-Fi lama (192.168.1.3), sehingga mematikan interface Wi-Fi sekarang aman dan tidak akan memutus sesi terminal Anda.

Nonaktifkan Watchdog Wi-Fi dan Matikan wlp3s0 Secara Permanen
Jalankan perintah berikut untuk mematikan timer/skrip pemantau Wi-Fi (agar tidak menyalakan ulang radio secara otomatis), mencadangkan berkas Netplan Wi-Fi, dan memblokir perangkat keras Wi-Fi:

Bash
sudo systemctl disable --now homelab-wifi-watchdog.timer homelab-wifi-quality.timer 2>/dev/null || true
sudo sed -i 's|^/usr/local/bin/homelab-wifi-guard.sh|# &|' /usr/local/bin/homelab-watchdog.sh
sudo mkdir -p /root/netplan-backup
sudo mv /etc/netplan/99-wifi.yaml /root/netplan-backup/
sudo netplan apply
sudo ip link set wlp3s0 down
sudo rfkill block wifi
Verifikasi: Perintah selesai tanpa pesan galat dan berkas 99-wifi.yaml berpindah ke /root/netplan-backup/.

Pastikan Seluruh Trafik Berfokus pada Kabel LAN (enp2s0)
Periksa interface aktif, tabel rute default, dan status blokir radio Wi-Fi:

Bash
ip -4 -br addr show && ip route show default && rfkill list wifi
Verifikasi: Interface wlp3s0 sudah hilang dari daftar IPv4, rute default hanya melewati 192.168.1.1 dev enp2s0, dan rfkill menampilkan Soft blocked: yes.

Periksa Konfigurasi Node di Database Pterodactyl
Setelah migrasi ke LAN selesai, cek nilai fqdn dan protokol (scheme) yang terdaftar pada tabel nodes agar indikator merah pada Panel dapat langsung diselaraskan:

Bash
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"
Verifikasi: Terminal menampilkan baris konfigurasi node Pterodactyl Anda; tempelkan hasilnya di sini untuk langkah penyesuaian alamat node.

bisakah jangan matikan wifi? saya ingin jika sewaktu-waktu lan terputus, maka sistem akan mencari wifi yang dapat tersambung

Bisa. Dengan mengatur prioritas route metric pada Netplan (systemd-networkd), kabel LAN (enp2s0) akan menjadi jalur utama untuk seluruh trafik, sementara Wi-Fi (wlp3s0) tetap menyala dalam mode siaga (failover) dan otomatis memindai serta menyambung ke daftar SSID yang tersimpan apabila koneksi LAN terputus.

Pastikan Wi-Fi Tidak Terblokir dan Konfigurasi Netplan Wi-Fi Tetap Ada
Jika Anda belum menjalankan perintah pemblokiran Wi-Fi sebelumnya, langkah ini memastikan radio Wi-Fi tetap aktif; jika sempat terjalankan, perintah ini akan memulihkannya secara otomatis:

Bash
sudo rfkill unblock wifi
[ -f /root/netplan-backup/99-wifi.yaml ] && sudo mv /root/netplan-backup/99-wifi.yaml /etc/netplan/
sudo sed -i 's|^# /usr/local/bin/homelab-wifi-guard.sh|/usr/local/bin/homelab-wifi-guard.sh|' /usr/local/bin/homelab-watchdog.sh
sudo systemctl enable --now homelab-wifi-watchdog.timer homelab-wifi-quality.timer 2>/dev/null || true
Verifikasi: Jalankan rfkill list wifi && ls -l /etc/netplan/99-wifi.yaml dan pastikan status menunjukkan Soft blocked: no serta berkas 99-wifi.yaml berada di /etc/netplan/.

Atur Prioritas Jalur (route-metric) di Netplan untuk Failover Otomatis
Linux selalu memilih interface dengan nilai metric terendah sebagai jalur internet utama. Tetapkan route-metric: 100 untuk LAN (enp2s0) dan route-metric: 600 untuk Wi-Fi (wlp3s0) agar seluruh trafik melewati kabel LAN selama kabel terhubung, dan langsung berpindah ke Wi-Fi begitu sinyal LAN hilang (NO-CARRIER):

Bash
sudo tee /etc/netplan/90-lan.yaml > /dev/null <<'EOF'
network:
  version: 2
  renderer: networkd
  ethernets:
    enp2s0:
      dhcp4: true
      optional: true
      dhcp4-overrides:
        route-metric: 100
EOF

sudo tee /etc/netplan/99-wifi.yaml > /dev/null <<'EOF'
network:
  version: 2
  renderer: networkd
  wifis:
    wlp3s0:
      dhcp4: true
      optional: true
      dhcp4-overrides:
        route-metric: 600
      access-points:
        "Alhambra2-back":
          password: "b3rsamakam1"
        "MHS-PNM":
          password: "sustainability"
        "Alitha 2":
          password: "02051978"
EOF

sudo chmod 600 /etc/netplan/90-lan.yaml /etc/netplan/99-wifi.yaml
sudo netplan apply
Verifikasi: Jalankan ip route show default dan pastikan terdapat dua rute default dengan dev enp2s0 ... metric 100 berada di urutan pertama (utama) dan dev wlp3s0 ... metric 600 di urutan kedua (cadangan).

Uji Simulasi Failover dan Periksa Konfigurasi Node Pterodactyl
Saat kabel LAN terpasang, wpa_supplicant akan otomatis mencari dan menjaga koneksi Wi-Fi ke salah satu SSID terkuat (Alhambra2-back, MHS-PNM, atau Alitha 2) di latar belakang; jika kabel LAN dicabut atau router port mati, systemd-networkd langsung menghapus rute metric 100 sehingga trafik berpindah ke Wi-Fi tanpa jeda pemindaian ulang. Setelah tabel rute terverifikasi, cek pengaturan Node di database Pterodactyl agar indikator merah pada Panel dapat segera diperbaiki:

Bash
ip -4 -br addr show && ip route show default
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"
Verifikasi: Kedua interface (enp2s0 dan wlp3s0) berstatus UP dengan IPv4 masing-masing, rute enp2s0 memiliki metric 100, dan tabel nodes menampilkan nilai fqdn serta scheme yang sedang digunakan oleh Pterodactyl.

apakah sistem prioritas lan dan pindah ke wifi ketika jaringan atau kabel lan terputus tersinkronisasi dengan sistem otomasisasi lainnya? seperti sistem yang kita punya sekarang tentang sinkron setingan network ip ke node-node ketika berpindah jaringan?

Sebagian sudah otomatis selaras di level kernel OS dan Tailscale, tetapi skrip otomasi homelab Anda (homelab-wifi-guard.sh serta skrip sinkronisasi IP/Node) belum otomatis mengikuti logika prioritas route-metric tersebut.

Dampak Perpindahan LAN ke Wi-Fi terhadap Infrastruktur Anda
Otomatis Tersinkronisasi (OS, Tailscale, & Cloudflare Tunnel): Saat kabel LAN (enp2s0, metric 100) terputus, systemd-networkd langsung menghapus rute utama dan memindahkan seluruh trafik keluar ke Wi-Fi (wlp3s0, metric 600) dalam hitungan detik. Karena Tailscale (100.77.122.17) dan Cloudflare Tunnel (quick-tunnel) bekerja di atas lapisan routing tersebut, keduanya otomatis menyambung ulang menggunakan antarmuka aktif tanpa mengubah IP Tailscale Anda. Seluruh dashboard admin Docker yang sudah dikunci ke 100.77.122.17 dan 127.0.0.1 tetap dapat diakses tanpa perubahan konfigurasi.

Berpotensi Bentrok (homelab-wifi-guard.sh & homelab-wifi-watchdog.py): Kedua skrip ini dirancang khusus untuk memantau wlp3s0. Selama Wi-Fi terhubung standby di latar belakang saat LAN aktif, skrip ini aman. Namun, jika suatu saat Wi-Fi gagal terhubung ke SSID mana pun saat server sedang memakai LAN, skrip guard berpotensi melakukan reset radio Wi-Fi (nmcli radio wifi off/on) atau mengirim peringatan putus jaringan palsu ke Discord padahal koneksi LAN sebenarnya normal.

Tidak Otomatis Mengikuti Metric (Skrip Sinkronisasi IP ke Node/Layanan): Skrip kustom yang bertugas menyinkronkan IP lokal ke konfigurasi Node Pterodactyl atau NEXTCLOUD_TRUSTED_DOMAINS hanya akan selaras jika skrip tersebut mendeteksi IP berdasarkan rute default aktif (ip route get 1.1.1.1), bukan mengunci nama antarmuka wlp3s0. Selain itu, jika Node Pterodactyl diarahkan ke IP Tailscale (100.77.122.17), konfigurasi Node tidak perlu lagi diubah-ubah saat server berpindah antara IP LAN (192.168.1.8) dan IP Wi-Fi (192.168.1.3).

Langkah Audit & Penyelarasan Skrip Otomasi
Periksa Seluruh Daftar Skrip Homelab dan Timer Systemd Aktif
Tampilkan semua berkas skrip di /usr/local/bin/homelab-* beserta jadwal timer yang berjalan untuk memastikan skrip mana saja yang menyentuh pengaturan jaringan atau sinkronisasi IP:

Bash
ls -1 /usr/local/bin/homelab-* && echo "--- TIMERS ---" && systemctl list-timers 'homelab-*' --no-pager
Verifikasi: Terminal menampilkan daftar lengkap seluruh skrip homelab-* dan status timer systemd aktif beserta waktu eksekusi berikutnya.

Audit Cara Skrip Mendeteksi IP dan Mengubah Konfigurasi Layanan
Cari seluruh referensi pembacaan rute jaringan, pengubahan APP_URL, NEXTCLOUD_TRUSTED_DOMAINS, maupun query database Node pada skrip otomasi Anda:

Bash
grep -rnE 'ip route|ip addr|192\.168|nodes|APP_URL|NEXTCLOUD_TRUSTED_DOMAINS|config\.yml' /usr/local/bin/homelab-* 2>/dev/null || true
Verifikasi: Output menampilkan baris kode yang bertugas menyinkronkan IP; pastikan skrip mengambil IP dari rute default aktif (ip route get 1.1.1.1) dan memeriksa status enp2s0 sebelum mengeksekusi aksi pemulihan pada wlp3s0.

Periksa Konfigurasi Node Pterodactyl yang Tersimpan di Database
Cek alamat fqdn dan protokol (scheme) yang saat ini dipakai oleh Panel untuk mengecek status daemon Wings (penyebab indikator Node masih berwarna merah):

Bash
docker exec ptero-db mariadb -upterodactyl -pevankece123 -D panel -e "SELECT id, name, fqdn, scheme, daemonListen, behind_proxy FROM nodes;"
Verifikasi: Terminal menampilkan tabel berisi nilai fqdn, scheme, dan daemonListen milik Node Anda.

Silakan tempelkan output ketiga perintah di atas agar kita dapat menyesuaikan logika skrip sinkronisasi IP/watchdog terhadap skema failover LAN-WiFi sekaligus menghijaukan status Node Pterodactyl.

evankece325@evknz:~$ ls -1 /usr/local/bin/homelab-* && echo "--- TIMERS ---" && systemctl list-timers 'homelab-*' --no-pager

/usr/local/bin/homelab-apply-guardrails.sh

/usr/local/bin/homelab-apply-hardening.sh

/usr/local/bin/homelab-backup-config.sh

/usr/local/bin/homelab-battery-guard.py

/usr/local/bin/homelab-cf-sync.py

/usr/local/bin/homelab-cpu-governor.py

/usr/local/bin/homelab-db-optimize.sh

/usr/local/bin/homelab-ddos-guard.sh

/usr/local/bin/homelab-discord-notify.sh

/usr/local/bin/homelab-disk-health.sh

/usr/local/bin/homelab-docker-maintenance.sh

/usr/local/bin/homelab-docker-updates.py

/usr/local/bin/homelab-doctor

/usr/local/bin/homelab-dr-drill.py

/usr/local/bin/homelab-fd-zombie-monitor.py

/usr/local/bin/homelab-generate-docs.py

/usr/local/bin/homelab-iowait-guard.py

/usr/local/bin/homelab-jvm-align.py

/usr/local/bin/homelab-log-optimize.sh

/usr/local/bin/homelab-mc-hibernator.py

/usr/local/bin/homelab-mc-lag-profiler.py

/usr/local/bin/homelab-mc-plugin-check.py

/usr/local/bin/homelab-mc-world-audit.py

/usr/local/bin/homelab-monthly-report.py

/usr/local/bin/homelab-nc-cleanup.sh

/usr/local/bin/homelab-perm-guard.py

/usr/local/bin/homelab-pre-update-snapshot.sh

/usr/local/bin/homelab-rollback.sh

/usr/local/bin/homelab-security-audit.sh

/usr/local/bin/homelab-security-report.sh

/usr/local/bin/homelab-set-rtcwake.sh

/usr/local/bin/homelab-smart-backup.sh

/usr/local/bin/homelab-sqlite-audit.sh

/usr/local/bin/homelab-ssl-check.py

/usr/local/bin/homelab-sync-ip.sh

/usr/local/bin/homelab-telemetry-collect.py

/usr/local/bin/homelab-tune-mc.sh

/usr/local/bin/homelab-watchdog.sh

/usr/local/bin/homelab-web-action-runner.py

/usr/local/bin/homelab-weekly-digest.py

/usr/local/bin/homelab-wifi-guard.sh

/usr/local/bin/homelab-wifi-quality.py

/usr/local/bin/homelab-wifi-watchdog.py

/usr/local/bin/homelab-wol-enable.sh

/usr/local/bin/homelab-zram-balancer.py

/usr/local/bin/homelab-zram-setup.sh

--- TIMERS ---

NEXT LEFT LAST PASSED UNIT ACTIVATES

Sun 2026-12-13 17:37:… 8s Sun 2026-12-13 17:36:… 51s ago homelab-watchdog.timer homelab-watchdog.servi…

Sun 2026-12-13 17:37:… 22s Sun 2026-12-13 17:37:… 7s ago homelab-ip-watchdog.t… homelab-ip-watchdog.se…

Sun 2026-12-13 17:37:… 43s Sun 2026-12-13 17:35:… 1min 16s ago homelab-fd-monitor.ti… homelab-fd-monitor.ser…

Sun 2026-12-13 17:37:… 43s Sun 2026-12-13 17:35:… 1min 16s ago homelab-telemetry.tim… homelab-telemetry.serv…

Sun 2026-12-13 17:38:… 59s Sun 2026-12-13 17:23:… 14min ago homelab-backup-retry.… homelab-backup-retry.s…

Sun 2026-12-13 17:40:… 3min 40s Sun 2026-12-13 17:30:… 6min ago homelab-cf-sync.timer homelab-cf-sync.service

Sun 2026-12-13 18:04:… 27min Sun 2026-12-13 12:04:… 5h 32min ago homelab-disk-health.t… homelab-disk-health.se…

Mon 2026-12-14 03:15:… 9h Sun 2026-12-13 03:15:… - homelab-sqlite-audit.… homelab-sqlite-audit.s…

Mon 2026-12-14 04:50:… 11h Sun 2026-12-13 06:01:… 11h ago homelab-mc-world-audi… homelab-mc-world-audit…

Mon 2026-12-14 05:10:… 11h Sun 2026-12-13 06:01:… 11h ago homelab-ssl-check.tim… homelab-ssl-check.serv…

Mon 2026-12-14 06:45:… 13h Sun 2026-12-13 06:45:… 10h ago homelab-perm-guard.ti… homelab-perm-guard.ser…

Mon 2026-12-14 06:45:… 13h Sun 2026-12-13 06:45:… 10h ago homelab-security-repo… homelab-security-repor…

Tue 2026-12-15 03:45:… 1 day 10h Thu 2026-12-10 11:39:… - homelab-db-optimize.t… homelab-db-optimize.se…

Wed 2026-12-16 05:30:… 2 days Sun 2026-12-13 06:01:… 11h ago homelab-mc-plugin-che… homelab-mc-plugin-chec…

Wed 2026-12-16 06:15:… 2 days Sun 2026-12-13 06:15:… 11h ago homelab-nc-cleanup.ti… homelab-nc-cleanup.ser…

Thu 2026-12-17 06:30:… 3 days Sun 2026-12-13 06:30:… 11h ago homelab-docker-update… homelab-docker-updates…

Sun 2026-12-20 04:00:… 6 days Sun 2026-12-13 06:01:… 11h ago homelab-security-audi… homelab-security-audit…

Sun 2026-12-20 04:15:… 6 days Sun 2026-12-13 06:01:… 11h ago homelab-docker-cleanu… homelab-docker-cleanup…

Sun 2026-12-20 04:30:… 6 days Sun 2026-12-13 06:01:… 11h ago homelab-docs-gen.timer homelab-docs-gen.servi…

Sun 2026-12-20 05:45:… 6 days Sun 2026-12-13 06:01:… 11h ago homelab-log-vacuum.ti… homelab-log-vacuum.ser…

Sun 2026-12-20 07:15:… 6 days Sun 2026-12-13 07:15:… 10h ago homelab-dr-drill.timer homelab-dr-drill.servi…

Sun 2026-12-20 08:00:… 6 days Sun 2026-12-13 08:00:… 9h ago homelab-weekly-digest… homelab-weekly-digest.…

Fri 2027-01-01 07:00:… 2 weeks 4 days Fri 2026-12-11 12:14:… - homelab-monthly-repor… homelab-monthly-report…



23 timers listed.

Pass --all to see loaded but inactive timers, too.

evankece325@evknz:~$

Terdapat tiga komponen otomasi jaringan yang aktif berjalan pada daftar tersebut: homelab-ip-watchdog.timer (berjalan setiap menit), homelab-sync-ip.sh, dan homelab-wifi-guard.sh (dipanggil setiap menit oleh homelab-watchdog.timer). Jika homelab-sync-ip.sh otomatis menyinkronkan IP antarmuka ke database Pterodactyl tiap menit, skrip ini juga yang berpotensi menimpa perubahan FQDN Node Anda dan membuat indikatornya tetap merah.

Lakukan pemeriksaan berikut untuk melihat cara kerja ketiga skrip tersebut sekaligus memastikan status Node di database Pterodactyl:

<!-- AKHIR-ISI-MURNI -->
<!-- ==================== PENANDA-AKHIR-BAGIAN ===================
BAGIAN            : 53 dari 151
FILE-INI          : part_053_dari_151.md
KATA-GLOBAL       : #209,226 s.d. #213,228 dari 650,101 kata
SHA256-ISI        : da96806f1376
ID-KELUAR         : [BATAS-053]  --> cocokkan dengan ID-MASUK di awal part_054_dari_151.md
BERLANJUT-KE      : part_054_dari_151.md (dimulai di kata global #213,229)
ALASAN-POTONG     : baris kosong di luar blok kode (aman)
BLOK-KODE-TERBUKA : Tidak
AKHIR-BAGIAN-INI  : "... berikut untuk melihat cara kerja ketiga skrip tersebut sekaligus memastikan status Node di database Pterodactyl:"
AWAL-BAGIAN-BARU  : "Periksa Isi homelab-sync-ip.sh, homelab-ip-watchdog.service, dan homelab-wifi-guard.sh Jalankan perintah berikut untuk mengecek bagaimana skrip mendeteksi IP ..."
=============================================================== -->
