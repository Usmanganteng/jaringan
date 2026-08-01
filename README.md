# 🧭 Step-by-Step Belajar Cisco (Packet Tracer)

Lanjutan dari materi ACL. Fokus: **VLAN → Inter-VLAN Routing → Routing Dinamis (RIP/OSPF)**.
Setiap step ada topologi yang harus dibuat + command yang harus dicoba di CLI Packet Tracer.

---

## TAHAP 1: VLAN Dasar

### Step 1 — Pahami Konsepnya Dulu (tanpa PT)
- Baca/tonton kenapa 1 switch fisik perlu dipecah jadi beberapa jaringan logis (VLAN)
- Pahami: broadcast domain, kenapa VLAN mengurangi broadcast traffic
- Catat: VLAN ID (1–4094), VLAN 1 = default

### Step 2 — Topologi Latihan
Buat di Packet Tracer:
```
PC1 --- Switch --- PC2
PC3 ---/       \--- PC4
```
1 switch, 4 PC.

### Step 3 — Buat VLAN di Switch
```
enable
configure terminal
vlan 10
 name Marketing
vlan 20
 name IT
exit
```

### Step 4 — Assign Port ke VLAN
```
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
exit

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
exit
```
- PC1 & PC2 → VLAN 10
- PC3 & PC4 → VLAN 20

### Step 5 — Tes
- Set IP address di masing-masing PC (satu subnet, misal `192.168.10.x` untuk VLAN 10, `192.168.20.x` untuk VLAN 20)
- Ping PC1 → PC2 (harus **berhasil**, sama VLAN)
- Ping PC1 → PC3 (harus **gagal**, beda VLAN, belum ada routing)

✅ **Checkpoint:** kalau PC beda VLAN gak bisa saling ping, berarti VLAN sudah benar.

---

## TAHAP 2: Trunking (Kalau Pakai 2 Switch)

### Step 6 — Tambah Switch Kedua
Topologi:
```
PC1 --- SW1 === SW2 --- PC3
PC2 ---/         \--- PC4
```
Hubungkan SW1-SW2 pakai kabel, port itu jadi trunk.

### Step 7 — Konfigurasi Trunk
Di kedua switch, pada port yang menghubungkan SW1-SW2:
```
interface fastEthernet 0/3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
```

### Step 8 — Tes Lagi
- PC1 (SW1, VLAN10) ping ke PC yang di SW2 VLAN10 → harus berhasil
- Ini membuktikan trunk berhasil bawa VLAN antar switch

---

## TAHAP 3: Inter-VLAN Routing

Pilih salah satu metode (disarankan coba dua-duanya biar paham beda konsepnya):

### Metode A — Router-on-a-Stick

**Step 9 — Topologi**
```
Router --- Switch --- PC (VLAN10)
                   \-- PC (VLAN20)
```
Router hanya pakai **1 interface fisik**, tapi dipecah jadi sub-interface.

**Step 10 — Konfigurasi Switch**
Port ke router harus trunk:
```
interface fastEthernet 0/1
 switchport mode trunk
```

**Step 11 — Konfigurasi Router (Sub-interface)**
```
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit

interface gigabitEthernet 0/0
 no shutdown
```

**Step 12 — Set Gateway di PC**
- PC VLAN10 → gateway `192.168.10.1`
- PC VLAN20 → gateway `192.168.20.1`

**Step 13 — Tes**
- Ping PC VLAN10 → PC VLAN20 → **harus berhasil sekarang**

✅ **Checkpoint:** ini bukti paling penting kalau Inter-VLAN Routing jalan.

### Metode B — Layer 3 Switch (SVI)
Kalau switch di Packet Tracer support (misal 3560/3650):
```
enable
configure terminal
ip routing

interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
```
Lalu tes ping sama seperti Metode A.

---

## TAHAP 4: Routing Statis (Review Sebelum Dinamis)

### Step 14 — Topologi 2 Router
```
PC1 --- R1 --- R2 --- PC2
```
Beda network di tiap sisi.

### Step 15 — Static Route
```
ip route 192.168.20.0 255.255.255.0 <next-hop-ip>
```
Lakukan di kedua router (arah berlawanan). Tes ping ujung ke ujung.

---

## TAHAP 5: Routing Dinamis — RIP

### Step 16 — Ganti Static Jadi RIP
Hapus static route dulu (`no ip route ...`), lalu:
```
router rip
 version 2
 network 192.168.10.0
 network 192.168.20.0
 no auto-summary
```
Lakukan di semua router yang terlibat.

### Step 17 — Verifikasi
```
show ip route
show ip protocols
```
Pastikan muncul route dengan kode `R` (artinya dari RIP).

---

## TAHAP 6: Routing Dinamis — OSPF

### Step 18 — Topologi Sama, Ganti Protokol
```
router ospf 1
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
```

### Step 19 — Verifikasi
```
show ip route
show ip ospf neighbor
```
Route dari OSPF ditandai kode `O`.

### Step 20 — Bandingkan
- Catat: RIP pakai hop count (max 15 hop), OSPF pakai cost (bandwidth)
- Coba topologi dengan 3+ router, lihat mana yang pilih jalur "lebih pintar"

---

## 🎯 Target Akhir Tiap Tahap

| Tahap | Bisa dibilang lulus kalau... |
|---|---|
| VLAN Dasar | PC beda VLAN gak bisa ping, PC 1 VLAN bisa ping |
| Trunking | VLAN yang sama di switch beda tetap bisa saling ping |
| Inter-VLAN Routing | PC beda VLAN sekarang **bisa** saling ping lewat router |
| Static Routing | 2 network beda router bisa saling ping pakai `ip route` |
| RIP | `show ip route` menunjukkan route kode `R` otomatis |
| OSPF | `show ip route` menunjukkan route kode `O`, neighbor OSPF terbentuk |

---

## Tips Praktik
- Selalu simpan file `.pkt` tiap tahap dengan nama beda (misal `vlan-step1.pkt`) biar bisa dibuka ulang kalau lupa
- Kalau ping gagal, urutan cek: IP address benar? → gateway benar? → interface `no shutdown`? → VLAN/trunk benar?
- `show run` itu sahabat terbaik buat cek konfigurasi yang sudah diketik
