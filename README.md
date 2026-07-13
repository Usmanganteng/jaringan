# MODUL PRAKTIKUM JARINGAN KOMPUTER
## "Membangun Jaringan Perusahaan Menggunakan Cisco Packet Tracer"

**Seri:** Modul Praktikum Cisco Networking Academy (Adaptasi Lokal)
**Level:** Pemula (Tidak memerlukan pengetahuan Cisco sebelumnya)
**Software:** Cisco Packet Tracer (versi 8.x ke atas)
**Bahasa:** Indonesia
**Target Peserta:** Siswa SMK Jurusan TKJ/TJKT, Mahasiswa Teknik Informatika/Sistem Komputer, dan pemula umum

---

## KATA PENGANTAR

Modul ini disusun sebagai panduan praktikum menyeluruh untuk membangun sebuah jaringan komputer skala perusahaan (enterprise) menggunakan simulator **Cisco Packet Tracer**. Modul ini ditulis dengan asumsi bahwa pembaca **belum pernah sama sekali** membuka aplikasi Cisco Packet Tracer maupun mengetik satu baris perintah CLI (Command Line Interface) Cisco.

Seluruh praktikum dalam modul ini dilakukan **100% menggunakan simulasi**, tanpa MikroTik, dan tanpa perangkat keras (hardware) fisik apa pun. Semua perangkat — Router, Switch, PC, Server, dan Printer — adalah perangkat virtual di dalam Cisco Packet Tracer.

Setiap langkah dijelaskan sedetail mungkin, termasuk alasan (rasionalisasi teknis) mengapa suatu perintah atau perangkat dipilih, sehingga peserta tidak hanya "mengikuti langkah" tetapi juga **memahami konsep** di baliknya.

---

## STUDI KASUS UTAMA MODUL

> **PT Cahaya Nusantara Teknologi** adalah sebuah perusahaan menengah yang bergerak di bidang jasa teknologi informasi. Perusahaan ini baru saja menempati gedung kantor baru dan membutuhkan jaringan komputer internal yang mencakup:
>
> - Koneksi antar-departemen (menggunakan Switch)
> - Konektivitas ke luar/antar-jaringan (menggunakan Router)
> - Layanan otomatisasi alamat IP (DHCP) untuk komputer karyawan
> - Alamat IP tetap (Static IP) untuk Server dan Printer
> - Server internal (contoh: Web Server / File Server)
> - Printer jaringan yang dapat diakses oleh seluruh PC
> - Sistem keamanan dasar berupa Firewall ACL (Access Control List) untuk membatasi akses antar-jaringan
>
> Anda berperan sebagai **Network Engineer Magang** yang ditugaskan untuk merancang, membangun, mengkonfigurasi, dan menguji jaringan tersebut menggunakan Cisco Packet Tracer sebelum diimplementasikan secara nyata.

Studi kasus ini akan digunakan secara berkesinambungan dari BAB 1 hingga BAB akhir modul.

---

## DAFTAR ISI

1. BAB 1 — Pengenalan Cisco Packet Tracer dan Konsep Jaringan Perusahaan
2. BAB 2 — Perencanaan dan Perancangan Topologi Jaringan
3. BAB 3 — Instalasi Perangkat dan Pengkabelan di Cisco Packet Tracer
4. BAB 4 — Konfigurasi Dasar Router dan Switch (CLI Fundamental)
5. BAB 5 — Konfigurasi Pengalamatan IP: Static IP dan DHCP
6. BAB 6 — Konfigurasi Firewall menggunakan Access Control List (ACL)
7. BAB 7 — Pengujian, Verifikasi, dan Troubleshooting Jaringan
8. Evaluasi Akhir Modul (Soal, Rubrik, Checklist, Lembar Observasi, Lembar Penilaian Guru)

---
---

# BAB 1 — PENGENALAN CISCO PACKET TRACER DAN KONSEP JARINGAN PERUSAHAAN

## 1.1 Pendahuluan

Sebelum membangun jaringan yang kompleks, seorang calon Network Engineer wajib memahami dua hal dasar: **apa itu jaringan komputer** dan **apa itu Cisco Packet Tracer** sebagai alat simulasinya. BAB ini akan mengantarkan peserta dari titik nol — mulai dari pengenalan aplikasi, antarmuka (interface), hingga istilah-istilah dasar yang akan terus digunakan pada bab-bab selanjutnya.

Cisco Packet Tracer adalah perangkat lunak simulasi jaringan yang dikembangkan oleh Cisco Systems untuk keperluan pembelajaran pada program Cisco Networking Academy. Melalui aplikasi ini, peserta dapat merancang topologi jaringan, menambahkan perangkat seperti Router dan Switch, menghubungkannya dengan kabel virtual, mengkonfigurasi perangkat menggunakan CLI yang identik dengan perangkat Cisco asli, serta menguji jaringan tersebut — semuanya tanpa memerlukan perangkat keras fisik.

## 1.2 Tujuan

Setelah menyelesaikan BAB 1, peserta diharapkan mampu:

1. Menjelaskan pengertian dan fungsi Cisco Packet Tracer.
2. Mengenali komponen-komponen utama antarmuka Cisco Packet Tracer.
3. Menjelaskan konsep dasar jaringan perusahaan (enterprise network).
4. Membedakan fungsi Router, Switch, PC, Server, dan Printer dalam sebuah jaringan.
5. Menjelaskan konsep dasar pengalamatan IP, DHCP, Static IP, dan Firewall/ACL secara umum sebelum praktik.

## 1.3 Dasar Teori

### 1.3.1 Apa itu Jaringan Komputer?

Jaringan komputer adalah kumpulan dua atau lebih perangkat komputer (atau perangkat lain seperti printer dan server) yang saling terhubung sehingga dapat bertukar data dan berbagi sumber daya (resource), misalnya file, printer, atau koneksi internet.

### 1.3.2 Apa itu Jaringan Perusahaan (Enterprise Network)?

Jaringan perusahaan adalah jaringan komputer yang dirancang untuk mendukung operasional sebuah organisasi/perusahaan. Berbeda dengan jaringan rumahan yang sederhana, jaringan perusahaan biasanya memiliki:

- Banyak departemen/divisi yang perlu dipisahkan secara logis.
- Server internal untuk menyimpan data atau menjalankan layanan (web, file, database).
- Kebijakan keamanan (security policy) berupa firewall/ACL.
- Manajemen alamat IP terpusat (DHCP) agar administrasi lebih efisien.
- Kombinasi antara alamat IP dinamis (untuk PC pengguna) dan alamat IP statis (untuk server/printer/perangkat jaringan).

### 1.3.3 Apa itu Cisco Packet Tracer?

Cisco Packet Tracer adalah software simulasi jaringan yang memungkinkan pengguna:

- Merancang topologi jaringan secara visual (drag and drop).
- Mengkonfigurasi perangkat Cisco menggunakan CLI (Command Line Interface) yang sama persis dengan perangkat asli (IOS Cisco).
- Melakukan simulasi pengiriman paket data untuk memahami cara kerja jaringan (mode Simulation).
- Menguji konektivitas dengan berbagai tools seperti ping, tracert, dan lainnya.

**Mengapa Cisco Packet Tracer digunakan dalam pembelajaran?**
Karena software ini gratis untuk peserta didik Cisco Networking Academy, tidak memerlukan perangkat keras Cisco yang mahal, dan aman untuk latihan karena kesalahan konfigurasi tidak akan merusak perangkat fisik apa pun.

### 1.3.4 Perangkat-Perangkat yang Akan Digunakan

| Perangkat | Fungsi Utama |
|---|---|
| **Router** | Menghubungkan dua jaringan (network) yang berbeda dan meneruskan (routing) paket data antar-jaringan. |
| **Switch** | Menghubungkan banyak perangkat dalam satu jaringan lokal (LAN) yang sama, meneruskan data berdasarkan MAC Address. |
| **PC** | Perangkat pengguna akhir (end device) yang digunakan karyawan untuk bekerja. |
| **Server** | Perangkat yang menyediakan layanan (service) seperti web, DHCP, atau file kepada perangkat lain. |
| **Printer** | Perangkat keluaran (output device) jaringan yang dapat diakses bersama oleh banyak PC. |

### 1.3.5 Konsep Dasar Pengalamatan IP

Setiap perangkat dalam jaringan TCP/IP memerlukan alamat IP (IP Address) agar dapat saling berkomunikasi. Ada dua metode utama pemberian alamat IP:

- **Static IP (IP Statis):** alamat IP yang dikonfigurasi secara manual oleh administrator dan tidak berubah. Biasanya digunakan untuk perangkat penting seperti Server, Printer, dan interface Router/Switch.
- **DHCP (Dynamic Host Configuration Protocol):** layanan yang memberikan alamat IP secara otomatis kepada perangkat client (PC). Cocok digunakan untuk PC karyawan agar administrator tidak perlu mengatur IP satu per satu secara manual.

### 1.3.6 Konsep Dasar Firewall dan ACL

**Firewall** adalah sistem keamanan yang mengatur lalu lintas data yang boleh atau tidak boleh masuk/keluar dari suatu jaringan. Pada perangkat Router Cisco, fungsi firewall sederhana dapat diimplementasikan menggunakan **ACL (Access Control List)** — yaitu kumpulan aturan (rule) yang mengizinkan (**permit**) atau menolak (**deny**) lalu lintas data berdasarkan kriteria tertentu seperti alamat IP sumber, alamat IP tujuan, atau jenis protokol.

## 1.4 Kompetensi

Kompetensi yang dibangun pada BAB ini termasuk dalam ranah:

- **Pengetahuan (Kognitif):** memahami konsep jaringan, perangkat, dan istilah dasar.
- **Keterampilan (Psikomotorik):** mengoperasikan antarmuka Cisco Packet Tracer.
- **Sikap (Afektif):** ketelitian dalam mengenali fungsi setiap komponen sebelum praktik lanjutan.

## 1.5 Alat dan Bahan

1. Laptop/PC dengan spesifikasi minimum: RAM 4GB, Processor Dual Core, Ruang penyimpanan 500MB kosong.
2. Sistem Operasi Windows 10/11 atau Linux (Packet Tracer tersedia untuk kedua OS).
3. Aplikasi **Cisco Packet Tracer** (unduh resmi melalui akun Cisco Networking Academy/Skills for All).
4. Koneksi internet (hanya diperlukan untuk instalasi awal, praktik selanjutnya dapat dilakukan secara offline).

> **Catatan Instruktur:** Pastikan seluruh siswa sudah menginstal Cisco Packet Tracer sebelum sesi praktikum dimulai, untuk menghindari waktu terbuang saat instalasi di kelas.

## 1.6 Topologi

Pada BAB 1 belum ada topologi yang dibangun karena bab ini berfokus pada pengenalan aplikasi. Topologi lengkap studi kasus PT Cahaya Nusantara Teknologi akan mulai dirancang pada BAB 2.

## 1.7 Diagram

```
[Gambar 1.1 Tampilan Splash Screen Cisco Packet Tracer]
[Gambar 1.2 Tampilan Utama (Workspace) Cisco Packet Tracer]
[Gambar 1.3 Bagian-bagian Antarmuka Cisco Packet Tracer]
```

## 1.8 Langkah Praktikum

### STEP 1
Buka aplikasi **Cisco Packet Tracer** dengan cara double-click pada ikon aplikasi di desktop, atau melalui Start Menu.

**Penjelasan:**
Membuka aplikasi adalah langkah pertama mutlak sebelum melakukan aktivitas apa pun. Pastikan aplikasi terbuka sepenuhnya (splash screen selesai) sebelum melanjutkan.

### STEP 2
Login menggunakan akun Cisco Networking Academy/Skills for All jika diminta (tergantung versi Packet Tracer yang digunakan).

**Penjelasan:**
Beberapa versi Packet Tracer (versi 8 ke atas) mewajibkan login untuk memverifikasi lisensi penggunaan edukasi. Jika versi yang digunakan tidak meminta login, langkah ini dapat dilewati.

### STEP 3
Amati tampilan utama (Workspace) Cisco Packet Tracer yang terbagi menjadi beberapa bagian:

- **Menu Bar** (baris menu di atas: File, Edit, Options, View, Tools, Help)
- **Toolbar** (ikon-ikon cepat seperti New, Open, Save)
- **Workspace** (area kerja utama di tengah, tempat topologi dibangun)
- **Device Type Selection Box** (kotak kategori perangkat di kiri bawah, seperti Network Devices, End Devices, Connections)
- **Device-Specific Selection Box** (kotak pilihan perangkat spesifik di sebelah kanan Device Type Selection Box)
- **Realtime/Simulation Mode Tab** (di pojok kanan bawah, untuk berpindah antara mode nyata dan mode simulasi paket)

**Penjelasan:**
Memahami tata letak antarmuka sejak awal akan mempermudah peserta menemukan perangkat dan fitur yang dibutuhkan pada praktikum-praktikum selanjutnya, tanpa harus meraba-raba setiap kali.

### STEP 4
Klik pada kategori **Network Devices** di Device Type Selection Box (ikon router berwarna).

**Penjelasan:**
Kategori ini berisi seluruh perangkat jaringan inti seperti Router, Switch, Hub, dan Wireless Devices. Mengenali lokasi kategori ini penting karena akan sangat sering digunakan.

### STEP 5
Klik pada kategori **End Devices** di Device Type Selection Box (ikon PC).

**Penjelasan:**
Kategori ini berisi perangkat pengguna akhir seperti PC, Laptop, Server, dan Printer — yaitu perangkat yang **menggunakan** layanan jaringan, bukan yang **mengatur** jaringan.

### STEP 6
Klik pada kategori **Connections** di Device Type Selection Box (ikon berbentuk kilat/petir).

**Penjelasan:**
Kategori ini berisi berbagai jenis kabel (Copper Straight-through, Copper Cross-over, Fiber, Console, dan lain-lain) yang digunakan untuk menghubungkan antar-perangkat. Pemilihan jenis kabel yang tepat akan dibahas secara rinci pada BAB 3.

### STEP 7
Simpan pekerjaan kosong ini sebagai latihan dengan klik **File > Save As**, beri nama `Latihan_BAB1_Pengenalan.pkt`, lalu simpan di folder yang mudah diakses.

**Penjelasan:**
Membiasakan diri menyimpan file `.pkt` (format file Packet Tracer) sejak awal adalah kebiasaan baik agar pekerjaan tidak hilang, terutama pada praktikum panjang di bab-bab berikutnya.

## 1.9 Penjelasan

Pada BAB 1, peserta telah dikenalkan pada aplikasi Cisco Packet Tracer secara menyeluruh: mulai dari cara membuka aplikasi, mengenali tata letak antarmuka, hingga menyimpan file kerja. Pemahaman ini menjadi fondasi wajib sebelum masuk ke tahap perancangan topologi dan konfigurasi perangkat yang lebih kompleks pada bab-bab selanjutnya.

## 1.10 Verifikasi

Untuk memverifikasi pemahaman BAB 1, peserta diminta untuk:

1. Menunjukkan lokasi **Network Devices**, **End Devices**, dan **Connections** kepada instruktur atau teman sekelompok.
2. Menjelaskan kembali dengan kata-kata sendiri fungsi Router, Switch, PC, Server, dan Printer.
3. Menunjukkan file `Latihan_BAB1_Pengenalan.pkt` yang berhasil tersimpan.

## 1.11 Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| Aplikasi tidak bisa dibuka | Instalasi tidak sempurna / file rusak | Uninstall lalu install ulang Packet Tracer dari sumber resmi |
| Diminta login tetapi lupa akun | Akun Cisco Networking Academy belum dibuat | Daftar akun gratis di situs resmi Skills for All |
| Aplikasi berjalan sangat lambat | Spesifikasi laptop kurang memadai/RAM penuh | Tutup aplikasi lain yang tidak diperlukan, restart laptop |

## 1.12 Latihan

1. Sebutkan minimal 3 perbedaan antara jaringan rumahan dan jaringan perusahaan.
2. Jelaskan mengapa Server sebaiknya menggunakan Static IP, bukan DHCP.
3. Buka kembali Cisco Packet Tracer dan coba eksplorasi menu **Options > Preferences**, catat 3 pengaturan yang Anda temukan.

## 1.13 Evaluasi

Evaluasi BAB 1 dilakukan melalui pengamatan langsung (observasi) instruktur terhadap kemampuan peserta mengenali antarmuka Packet Tracer, ditambah dengan tanya jawab lisan singkat mengenai fungsi dasar perangkat jaringan.

## 1.14 Kesimpulan

BAB 1 telah memberikan fondasi dasar berupa pengenalan Cisco Packet Tracer dan konsep dasar jaringan perusahaan. Peserta kini telah siap untuk melangkah ke tahap perancangan topologi jaringan yang akan dibahas pada BAB 2.

> **Tips:** Biasakan menyimpan pekerjaan (Ctrl+S) setiap 5–10 menit selama praktik untuk menghindari kehilangan data akibat aplikasi yang tiba-tiba tertutup.

> **Kesalahan Umum Siswa:** Banyak siswa pemula langsung menambahkan perangkat tanpa memahami dahulu fungsi masing-masing, sehingga topologi yang dibangun tidak sesuai kebutuhan.
> **Solusi:** Selalu pahami dahulu *tujuan* sebuah perangkat ditambahkan sebelum menyeretnya (drag) ke workspace.

---
---

# BAB 2 — PERENCANAAN DAN PERANCANGAN TOPOLOGI JARINGAN

## 2.1 Pendahuluan

Sebelum membangun jaringan secara fisik (atau dalam hal ini, secara simulasi), seorang Network Engineer wajib membuat **perencanaan topologi** terlebih dahulu. Perencanaan yang matang akan menghindarkan kesalahan pengalamatan IP, pemborosan perangkat, dan kesulitan troubleshooting di kemudian hari.

## 2.2 Tujuan

1. Peserta mampu merancang topologi jaringan sederhana untuk studi kasus perusahaan.
2. Peserta mampu menentukan kebutuhan perangkat berdasarkan studi kasus.
3. Peserta mampu merancang skema pengalamatan IP (IP Addressing Plan).
4. Peserta mampu membaca dan menggambarkan diagram topologi jaringan.

## 2.3 Dasar Teori

### 2.3.1 Apa itu Topologi Jaringan?

Topologi jaringan adalah gambaran struktur/susunan bagaimana perangkat-perangkat dalam suatu jaringan saling terhubung. Topologi dapat digambarkan secara **fisik** (physical topology — bagaimana kabel dan perangkat benar-benar tersusun) maupun **logis** (logical topology — bagaimana data mengalir).

### 2.3.2 Topologi Star

Modul ini menggunakan topologi **Star** sebagai dasar, karena merupakan topologi paling umum digunakan di jaringan perusahaan modern. Pada topologi Star, seluruh perangkat terhubung ke satu titik pusat (biasanya Switch), sehingga jika satu kabel PC terputus, PC lain tidak terganggu.

### 2.3.3 Segmentasi Jaringan

Pada jaringan perusahaan, umumnya jaringan dibagi menjadi beberapa segmen (subnet) sesuai kebutuhan, misalnya:

- Segmen untuk PC Karyawan (LAN Departemen)
- Segmen untuk Server
- Segmen untuk perangkat pendukung seperti Printer

Pada modul ini, untuk menjaga kesederhanaan sekaligus tetap mencakup seluruh materi wajib, seluruh perangkat akan diletakkan dalam **satu jaringan LAN (satu subnet)** yang terhubung melalui satu Switch dan satu Router yang menghubungkan LAN tersebut ke jaringan luar (disimulasikan sebagai WAN/Internet sederhana).

### 2.3.4 Skema Pengalamatan IP (IP Addressing Plan)

Berikut adalah rencana pengalamatan IP yang akan digunakan sepanjang modul ini:

| Perangkat | Jenis IP | Alamat IP | Subnet Mask | Keterangan |
|---|---|---|---|---|
| Router (Gi0/0 - LAN) | Static | 192.168.10.1 | 255.255.255.0 | Gateway untuk seluruh jaringan LAN |
| Router (Gi0/1 - WAN) | Static | 200.100.10.1 | 255.255.255.0 | Simulasi koneksi ke luar (ISP) |
| Switch (VLAN 1 Management) | Static | 192.168.10.2 | 255.255.255.0 | Untuk manajemen Switch (opsional) |
| Server | Static | 192.168.10.10 | 255.255.255.0 | DNS Gateway: 192.168.10.1 |
| Printer | Static | 192.168.10.11 | 255.255.255.0 | Gateway: 192.168.10.1 |
| PC0 - PC3 (Karyawan) | DHCP | 192.168.10.100 - 192.168.10.150 (pool) | 255.255.255.0 | Diberikan otomatis oleh Router (DHCP Server) |

> **Catatan Instruktur:** Rentang alamat IP di atas dapat disesuaikan dengan kebutuhan kelas, namun disarankan tetap konsisten agar mempermudah proses evaluasi.

## 2.4 Kompetensi

- Merancang topologi jaringan sesuai kebutuhan studi kasus.
- Menentukan dan mendokumentasikan skema IP Addressing.
- Berpikir sistematis sebelum melakukan implementasi teknis.

## 2.5 Alat dan Bahan

1. Aplikasi Cisco Packet Tracer (sudah terinstal dari BAB 1).
2. Kertas/aplikasi pengolah kata untuk mendokumentasikan rencana topologi (opsional, dianjurkan).
3. Tabel IP Addressing Plan (dapat mencontoh tabel pada sub-bab 2.3.4).

## 2.6 Topologi

Berikut adalah rancangan topologi yang akan dibangun pada BAB 3:

```
                         [Gambar 2.1 Rancangan Topologi Jaringan PT Cahaya Nusantara Teknologi]

        (Internet/WAN Simulasi)
                |
           [Router0]
          Gi0/0 |  Gi0/1 --- (ke arah WAN, opsional lanjutan)
                |
            [Switch0]
        /    |     |    \
     PC0    PC1   PC2   PC3      [Server0]      [Printer0]
   (DHCP)  (DHCP)(DHCP)(DHCP)   (Static IP)    (Static IP)
```

## 2.7 Diagram

```
[Gambar 2.2 Diagram Alir Perencanaan Jaringan: Analisis Kebutuhan -> Desain Topologi -> IP Addressing Plan -> Implementasi -> Pengujian]
```

## 2.8 Langkah Praktikum

### STEP 1
Identifikasi kebutuhan perusahaan berdasarkan studi kasus PT Cahaya Nusantara Teknologi (4 PC karyawan, 1 Server, 1 Printer, 1 Switch, 1 Router).

**Penjelasan:**
Identifikasi kebutuhan adalah langkah pertama dalam metodologi perancangan jaringan (network design methodology), agar perangkat yang digunakan sesuai kebutuhan nyata, tidak berlebihan maupun kurang.

### STEP 2
Gambarkan sketsa topologi di atas kertas atau aplikasi pengolah kata sebelum membuka Packet Tracer, sesuai contoh pada sub-bab 2.6.

**Penjelasan:**
Sketsa awal membantu peserta memvisualisasikan hasil akhir sebelum praktik teknis, sehingga mengurangi kemungkinan kesalahan saat menyusun perangkat di Packet Tracer.

### STEP 3
Tentukan skema pengalamatan IP sesuai tabel pada sub-bab 2.3.4, dan salin/tulis ulang tabel tersebut ke dalam catatan pribadi peserta.

**Penjelasan:**
Menuliskan ulang skema IP Address akan membantu peserta menghafal dan memahami alasan pemberian tiap alamat, bukan sekadar menyalin dari modul.

### STEP 4
Buka Cisco Packet Tracer, buat file baru melalui **File > New**, lalu simpan dengan nama `PT_CahayaNusantara_Jaringan.pkt`.

**Penjelasan:**
File ini akan digunakan secara berkelanjutan mulai BAB 3 hingga BAB 7, sehingga penting untuk memberi nama yang jelas dan konsisten.

## 2.9 Penjelasan

BAB 2 berfokus pada tahap perencanaan sebelum implementasi teknis. Sebuah jaringan yang baik selalu dimulai dari perencanaan matang, bukan langsung "coba-coba" menambahkan perangkat. Skema IP Addressing yang telah dirancang pada bab ini akan menjadi acuan mutlak pada seluruh konfigurasi di BAB 4, BAB 5, dan BAB 6.

## 2.10 Verifikasi

1. Peserta dapat menunjukkan sketsa topologi yang telah dibuat.
2. Peserta dapat menjelaskan kembali fungsi tiap baris pada tabel IP Addressing Plan.
3. File `PT_CahayaNusantara_Jaringan.pkt` berhasil dibuat dan tersimpan.

## 2.11 Troubleshooting

| Masalah | Penyebab | Solusi |
|---|---|---|
| Bingung menentukan subnet mask | Belum memahami konsep subnetting dasar | Gunakan subnet mask default /24 (255.255.255.0) terlebih dahulu sebagai pembelajaran awal |
| Rencana IP tumpang tindih (overlap) | Kurang teliti saat menuliskan rentang IP | Buat tabel terlebih dahulu sebelum konfigurasi, cek ulang tidak ada IP yang sama |

## 2.12 Latihan

1. Buatlah tabel IP Addressing Plan versi Anda sendiri jika jumlah PC karyawan ditambah menjadi 10 unit.
2. Jelaskan mengapa topologi Star lebih baik dibandingkan topologi Bus untuk jaringan perusahaan.

## 2.13 Evaluasi

Instruktur menilai hasil sketsa topologi dan tabel IP Addressing Plan yang dibuat peserta menggunakan rubrik kelengkapan dan ketepatan (lihat rubrik penilaian pada bagian akhir modul).

## 2.14 Kesimpulan

Perencanaan yang matang — mencakup identifikasi kebutuhan, desain topologi, dan skema IP Addressing — adalah kunci keberhasilan implementasi jaringan pada bab-bab selanjutnya.

> **Tips:** Selalu dokumentasikan skema IP Addressing dalam bentuk tabel sebelum mulai konfigurasi CLI, ini adalah kebiasaan profesional Network Engineer sesungguhnya.

> **Kesalahan Umum Siswa:** Langsung mengetik konfigurasi IP di CLI tanpa rencana, sehingga sering terjadi IP yang tumpang tindih antar-perangkat.
> **Solusi:** Wajib membuat tabel IP Addressing Plan tertulis sebelum membuka CLI perangkat mana pun.

---
---

# BAB 3 — INSTALASI PERANGKAT DAN PENGKABELAN DI CISCO PACKET TRACER

## 3.1 Pendahuluan

BAB 3 adalah tahap implementasi fisik (secara simulasi) dari rancangan yang telah dibuat pada BAB 2. Pada bab ini, peserta akan menambahkan seluruh perangkat (Router, Switch, PC, Server, Printer) ke dalam workspace Cisco Packet Tracer, kemudian menghubungkannya menggunakan kabel yang sesuai.

## 3.2 Tujuan

1. Peserta mampu menambahkan perangkat Router, Switch, PC, Server, dan Printer ke workspace.
2. Peserta mampu memilih jenis kabel yang tepat untuk setiap jenis koneksi.
3. Peserta mampu menghubungkan seluruh perangkat sesuai topologi rancangan BAB 2.
4. Peserta memahami indikator status koneksi (warna titik/link light) pada Packet Tracer.

## 3.3 Dasar Teori

### 3.3.1 Jenis-Jenis Kabel di Cisco Packet Tracer

| Jenis Kabel | Fungsi | Digunakan Untuk |
|---|---|---|
| **Copper Straight-through** | Menghubungkan dua perangkat **berbeda jenis** (Switch-Router, Switch-PC, Switch-Server) | PC ke Switch, Server ke Switch, Router ke Switch |
| **Copper Cross-over** | Menghubungkan dua perangkat **sejenis** (Switch-Switch, PC-PC, Router-Router) | Digunakan jika ada dua Switch yang harus dihubungkan langsung |
| **Console** | Menghubungkan PC ke port console Router/Switch untuk konfigurasi awal via kabel fisik (pada Packet Tracer, konfigurasi CLI biasa dilakukan langsung lewat tab CLI tanpa kabel console) | Manajemen perangkat |
| **Fiber** | Menghubungkan perangkat dengan port fiber optik | Koneksi jarak jauh berkecepatan tinggi |

> Sejak Cisco IOS versi tertentu dan Packet Tracer versi terbaru, fitur **Auto-MDIX** membuat port dapat otomatis mendeteksi jenis kabel yang benar meskipun jenis kabel yang dipasang "keliru". Namun, dalam modul ini, peserta tetap diwajibkan memilih kabel yang **benar secara konsep**, agar pemahaman dasar tetap terbentuk dengan baik.

### 3.3.2 Mengenal Port pada Perangkat

- **FastEthernet (Fa)**: port dengan kecepatan hingga 100 Mbps, umum ditemukan di Switch dan PC.
- **GigabitEthernet (Gi)**: port dengan kecepatan hingga 1000 Mbps (1 Gbps), umum ditemukan pada Router dan Switch modern.

### 3.3.3 Indikator Status Koneksi

Setelah kabel terpasang, akan muncul titik kecil berwarna di kedua ujung kabel:

- **Hijau**: koneksi aktif dan berfungsi normal.
- **Kuning/Oranye (berkedip)**: koneksi sedang dalam proses negosiasi (biasanya Spanning Tree Protocol pada Switch), akan berubah hijau setelah beberapa detik.
- **Merah**: koneksi bermasalah, biasanya karena interface belum diaktifkan (shutdown) atau jenis kabel salah.

## 3.4 Kompetensi

- Terampil menambahkan perangkat jaringan ke dalam workspace.
- Terampil memilih dan memasang jenis kabel yang sesuai.
- Mampu membaca indikator status koneksi.

## 3.5 Alat dan Bahan

1. File `PT_CahayaNusantara_Jaringan.pkt` yang telah dibuat pada BAB 2.
2. Rancangan topologi dan tabel IP Addressing Plan dari BAB 2.

## 3.6 Topologi

Topologi target akhir BAB 3 (belum dikonfigurasi IP, baru tahap fisik/kabel):

```
[Gambar 3.1 Topologi Fisik Sebelum Konfigurasi]

Router0 --- Switch0 --- PC0
                    |--- PC1
                    |--- PC2
                    |--- PC3
                    |--- Server0
                    |--- Printer0
```

## 3.7 Diagram

```
[Gambar 3.2 Diagram Alir Pemasangan Perangkat: Pilih Kategori Perangkat -> Pilih Model Perangkat -> Tempatkan di Workspace -> Ulangi untuk Semua Perangkat -> Hubungkan dengan Kabel]
```

## 3.8 Langkah Praktikum

### STEP 1
Klik menu **Network Devices** pada Device Type Selection Box (pojok kiri bawah).

**Penjelasan:**
Memilih Network Devices karena perangkat pertama yang akan ditambahkan adalah Router, yang termasuk dalam kategori perangkat jaringan inti (bukan perangkat pengguna akhir).

### STEP 2
Klik ikon **Router** pada Device-Specific Selection Box yang muncul di sebelah kanan Device Type Selection Box.

**Penjelasan:**
Router digunakan untuk menghubungkan beberapa jaringan yang berbeda (dalam kasus ini, jaringan LAN kantor dengan jaringan luar/WAN) dan bertugas meneruskan (routing) paket data antar-jaringan tersebut berdasarkan alamat IP tujuan.

### STEP 3
Pilih model **Cisco 1941** dari daftar model router yang tersedia (drag ke workspace atau klik lalu klik pada workspace).

**Penjelasan:**
Cisco 1941 dipilih karena merupakan router kelas menengah yang umum digunakan dalam kurikulum Cisco Networking Academy, memiliki dua port GigabitEthernet bawaan (Gi0/0 dan Gi0/1) yang cukup untuk kebutuhan studi kasus ini (satu untuk LAN, satu untuk simulasi WAN), serta mendukung fitur routing dan ACL yang akan dipelajari di BAB 6.

### STEP 4
Klik pada area **Workspace** (area kerja putih di tengah aplikasi) untuk menempatkan Router.

**Penjelasan:**
Router berhasil ditambahkan ke topologi dan akan tampil sebagai ikon Router dengan nama default **Router0**.

### STEP 5
Klik menu **Network Devices**, lalu klik ikon **Switches**, pilih model **Switch 2960**, lalu tempatkan di workspace di sebelah kanan Router0.

**Penjelasan:**
Switch diperlukan untuk menghubungkan banyak perangkat (PC, Server, Printer) dalam satu jaringan lokal (LAN) yang sama secara efisien, karena Router pada umumnya hanya memiliki sedikit port dan tidak dirancang untuk menghubungkan banyak end-device secara langsung. Model Switch 2960 dipilih karena merupakan switch access-layer standar yang mendukung fitur dasar switching serta VLAN dan port security untuk pembelajaran lanjutan.

### STEP 6
Klik menu **End Devices**, klik ikon **PC**, lalu tambahkan 4 unit PC (PC0, PC1, PC2, PC3) ke workspace di sekitar Switch0.

**Penjelasan:**
PC merepresentasikan komputer karyawan pada studi kasus PT Cahaya Nusantara Teknologi. Empat unit PC mewakili empat karyawan/departemen sesuai kebutuhan studi kasus. PC akan menerima IP secara otomatis melalui DHCP pada BAB 5.

### STEP 7
Klik menu **End Devices**, klik ikon **Server**, pilih **Generic Server**, lalu tambahkan satu unit Server (Server0) ke workspace.

**Penjelasan:**
Server digunakan untuk menyediakan layanan bagi perangkat lain dalam jaringan, misalnya sebagai DHCP Server tambahan atau Web Server. Pada studi kasus ini, Server0 akan dikonfigurasi dengan IP statis karena harus selalu memiliki alamat yang tetap agar dapat diakses secara konsisten oleh seluruh PC.

### STEP 8
Klik menu **End Devices**, klik ikon **Printer**, pilih **Generic Printer**, lalu tambahkan satu unit Printer (Printer0) ke workspace.

**Penjelasan:**
Printer ditambahkan sebagai perangkat jaringan bersama (shared network device) yang dapat diakses oleh seluruh PC karyawan. Sama seperti Server, Printer akan menggunakan IP statis agar seluruh PC dapat mengaturnya dengan alamat yang konsisten dan tidak berubah-ubah.

### STEP 9
Hubungkan seluruh perangkat menggunakan kabel yang sesuai. Klik menu **Connections**, pilih jenis kabel **Copper Straight-through**, lalu klik perangkat pertama, pilih port, klik perangkat kedua, pilih port. Lakukan untuk seluruh pasangan berikut:

**a. Router0 — Switch0**
```
Router0
  ↓
GigabitEthernet0/0
  ↓
Switch0
  ↓
FastEthernet0/1
```
*Alasan:* Router dan Switch adalah perangkat **berbeda jenis**, sehingga digunakan kabel **Straight-through**. Port GigabitEthernet0/0 pada Router dipilih karena akan dijadikan gateway LAN. Port FastEthernet0/1 pada Switch dipilih sebagai konvensi port pertama untuk uplink ke Router (best practice menyisakan port awal untuk perangkat penting).

**b. Switch0 — PC0**
```
PC0
  ↓
FastEthernet0
  ↓
Switch0
  ↓
FastEthernet0/2
```
*Alasan:* PC dan Switch adalah perangkat berbeda jenis, sehingga digunakan kabel Straight-through. Port FastEthernet0 adalah port jaringan default pada PC.

**c. Switch0 — PC1**
```
PC1 -> FastEthernet0 -> Switch0 -> FastEthernet0/3
```
*Alasan:* Sama seperti PC0, menggunakan kabel Straight-through dengan port berurutan pada Switch untuk memudahkan dokumentasi dan troubleshooting di kemudian hari.

**d. Switch0 — PC2**
```
PC2 -> FastEthernet0 -> Switch0 -> FastEthernet0/4
```

**e. Switch0 — PC3**
```
PC3 -> FastEthernet0 -> Switch0 -> FastEthernet0/5
```

**f. Switch0 — Server0**
```
Server0
  ↓
FastEthernet0
  ↓
Switch0
  ↓
FastEthernet0/6
```
*Alasan:* Server dan Switch berbeda jenis perangkat sehingga digunakan kabel Straight-through. Port khusus dialokasikan agar Server mudah diidentifikasi saat troubleshooting.

**g. Switch0 — Printer0**
```
Printer0
  ↓
FastEthernet0
  ↓
Switch0
  ↓
FastEthernet0/7
```
*Alasan:* Printer dan Switch berbeda jenis perangkat sehingga digunakan kabel Straight-through.

**Penjelasan umum STEP 9:**
Pemilihan kabel **Straight-through** untuk seluruh koneksi di atas didasarkan pada prinsip bahwa kabel ini digunakan ketika menghubungkan perangkat yang **berbeda kategori** (Router-Switch, PC-Switch, Server-Switch, Printer-Switch). Jika seandainya terdapat kebutuhan menghubungkan dua Switch secara langsung atau dua PC secara langsung (tanpa Switch di antaranya), maka kabel **Cross-over** yang harus digunakan.

### STEP 10
Perhatikan indikator titik hijau pada kedua ujung setiap kabel yang telah terpasang. Jika ada titik berwarna merah atau kuning berkedip, tunggu beberapa detik hingga proses negosiasi selesai.

**Penjelasan:**
Titik hijau menandakan link/koneksi fisik berhasil terjalin dengan baik antar-perangkat, sehingga siap untuk dikonfigurasi pada tahap berikutnya (BAB 4).

### STEP 11
Simpan pekerjaan dengan **Ctrl+S**.

**Penjelasan:**
Menyimpan pekerjaan setelah tahap pemasangan perangkat dan kabel penting dilakukan agar seluruh perangkat dan koneksi yang telah dibangun tidak hilang sebelum masuk tahap konfigurasi.

## 3.9 Penjelasan

BAB 3 telah membangun kerangka fisik (topologi) jaringan PT Cahaya Nusantara Teknologi sesuai rancangan BAB 2. Seluruh perangkat kini telah terhubung secara fisik, namun **belum memiliki konfigurasi IP apa pun**, sehingga perangkat belum dapat saling berkomunikasi. Tahap konfigurasi akan dimulai pada BAB 4.

## 3.10 Verifikasi

1. Pastikan seluruh titik indikator kabel berwarna **hijau**.
2. Hitung jumlah perangkat: 1 Router, 1 Switch, 4 PC, 1 Server, 1 Printer — total 8 perangkat.
3. Hitung jumlah kabel: total 7 kabel (1 Router-Switch, 4 PC-Switch, 1 Server-Switch, 1 Printer-Switch).

## 3.11 Troubleshooting

| Masalah | Penyebab | Solusi |
|---|---|---|
| Titik indikator berwarna merah terus-menerus | Interface pada Router belum diaktifkan (masih default shutdown) | Lanjutkan ke BAB 4 untuk mengaktifkan interface dengan perintah `no shutdown` |
| Tidak bisa memilih port yang diinginkan | Port sudah terpakai kabel lain | Pilih port lain yang masih kosong, port ditandai warna hijau/oranye pada daftar port |
| Salah memilih jenis kabel | Kurang teliti saat memilih kategori kabel di menu Connections | Hapus kabel dengan klik kanan > Delete, lalu ulangi dengan kabel yang benar |
| Perangkat tidak muncul di workspace setelah diklik | Klik dilakukan di luar area workspace | Pastikan klik dilakukan tepat di dalam area putih workspace |

## 3.12 Latihan

1. Tambahkan satu unit PC tambahan (PC4) dan hubungkan ke Switch0 menggunakan kabel dan port yang sesuai.
2. Jelaskan apa yang akan terjadi (dari sisi indikator koneksi) apabila Anda salah menggunakan kabel Cross-over untuk menghubungkan PC ke Switch pada versi Packet Tracer yang tidak mendukung Auto-MDIX.

## 3.13 Evaluasi

Instruktur menilai kelengkapan perangkat, ketepatan pemilihan jenis kabel, dan status indikator koneksi (hijau) pada topologi yang dibangun peserta.

## 3.14 Kesimpulan

BAB 3 berhasil membangun kerangka fisik jaringan lengkap dengan 8 perangkat dan 7 koneksi kabel sesuai rancangan. Jaringan ini siap untuk memasuki tahap konfigurasi logis pada BAB 4.

> **Tips:** Beri nama perangkat sesuai fungsinya (misalnya "Server-Kantor" alih-alih "Server0") menggunakan menu konfigurasi perangkat agar topologi lebih mudah dibaca — namun pada modul ini, nama default tetap dipertahankan agar konsisten dengan seluruh contoh perintah CLI di bab berikutnya.

> **Kesalahan Umum Siswa:** Menghubungkan PC langsung ke PC lain menggunakan kabel Straight-through.
> **Solusi:** Ingat kembali aturan dasar: perangkat sejenis (PC-PC, Switch-Switch) menggunakan kabel **Cross-over**; perangkat berbeda jenis menggunakan kabel **Straight-through**.

---
---

# BAB 4 — KONFIGURASI DASAR ROUTER DAN SWITCH (CLI FUNDAMENTAL)

## 4.1 Pendahuluan

Setelah seluruh perangkat terhubung secara fisik pada BAB 3, tahap selanjutnya adalah melakukan konfigurasi logis melalui CLI (Command Line Interface) pada Router dan Switch. BAB ini akan mengajarkan perintah-perintah CLI paling dasar yang menjadi fondasi seluruh konfigurasi Cisco IOS.

## 4.2 Tujuan

1. Peserta mampu mengakses CLI Router dan Switch melalui Cisco Packet Tracer.
2. Peserta memahami mode-mode operasi CLI Cisco IOS (User EXEC, Privileged EXEC, Global Configuration, Interface Configuration).
3. Peserta mampu mengkonfigurasi hostname, password dasar, dan mengaktifkan interface.
4. Peserta memahami fungsi setiap perintah dasar yang digunakan.

## 4.3 Dasar Teori

### 4.3.1 Mode Operasi Cisco IOS

Cisco IOS (Internetwork Operating System) memiliki beberapa tingkatan/mode operasi CLI:

| Mode | Prompt | Fungsi |
|---|---|---|
| **User EXEC Mode** | `Router>` | Mode dasar, hanya bisa melihat informasi terbatas, tidak bisa mengubah konfigurasi |
| **Privileged EXEC Mode** | `Router#` | Mode dengan akses penuh untuk melihat status perangkat, diakses dengan perintah `enable` |
| **Global Configuration Mode** | `Router(config)#` | Mode untuk melakukan konfigurasi menyeluruh pada perangkat, diakses dengan `configure terminal` |
| **Interface Configuration Mode** | `Router(config-if)#` | Mode untuk mengkonfigurasi port/interface tertentu |

### 4.3.2 Mengapa Ada Dialog "Continue with configuration dialog?"

Saat pertama kali membuka CLI Router atau Switch dalam kondisi baru (belum pernah dikonfigurasi), IOS akan menawarkan wizard konfigurasi otomatis berbasis tanya-jawab. Wizard ini **tidak digunakan** dalam praktik profesional karena kurang fleksibel dibandingkan konfigurasi manual melalui CLI, sehingga jawaban yang diberikan adalah **no** (tidak) agar peserta langsung masuk ke mode CLI manual.

## 4.4 Kompetensi

- Mengoperasikan CLI Cisco IOS pada Router dan Switch.
- Memahami hierarki mode konfigurasi.
- Mengkonfigurasi identitas dasar perangkat (hostname) dan mengaktifkan interface.

## 4.5 Alat dan Bahan

1. File `PT_CahayaNusantara_Jaringan.pkt` hasil BAB 3 (topologi fisik sudah lengkap).
2. Tabel IP Addressing Plan dari BAB 2.

## 4.6 Topologi

Topologi tetap sama seperti BAB 3, kini akan mulai dikonfigurasi secara logis mulai dari Router0 dan Switch0.

## 4.7 Diagram

```
[Gambar 4.1 Alur Mode Konfigurasi Cisco IOS: User EXEC -> enable -> Privileged EXEC -> configure terminal -> Global Config -> interface X -> Interface Config]
```

## 4.8 Langkah Praktikum

### STEP 1
Klik dua kali (double click) pada ikon **Router0** di workspace.

**Penjelasan:**
Mengklik perangkat akan membuka jendela konfigurasi perangkat tersebut, yang berisi beberapa tab seperti Physical, Config, dan CLI.

### STEP 2
Klik tab **CLI** pada jendela Router0 yang terbuka.

**Penjelasan:**
Tab CLI adalah tempat peserta mengetikkan perintah konfigurasi secara langsung, identik dengan cara mengkonfigurasi perangkat Cisco asli melalui kabel console.

### STEP 3
Akan muncul teks yang menanyakan:
```
Continue with configuration dialog? [yes/no]:
```
Ketik `no`, lalu tekan **Enter**.

**Penjelasan:**
Perintah `no` menolak wizard konfigurasi otomatis (auto-install) dan mengarahkan peserta langsung ke mode CLI manual (User EXEC Mode), yang memberikan kontrol penuh dan presisi atas konfigurasi perangkat — sesuai praktik industri sesungguhnya.

### STEP 4
Setelah muncul prompt `Router>`, ketik perintah:
```
enable
```
lalu tekan **Enter**.

**Penjelasan:**
Perintah `enable` digunakan untuk berpindah dari **User EXEC Mode** (`Router>`) ke **Privileged EXEC Mode** (`Router#`). Mode ini diperlukan karena banyak perintah penting, termasuk untuk masuk ke mode konfigurasi, hanya dapat diakses dari Privileged EXEC Mode.

### STEP 5
Pada prompt `Router#`, ketik perintah:
```
configure terminal
```
lalu tekan **Enter**.

**Penjelasan:**
Perintah `configure terminal` (dapat disingkat `conf t`) digunakan untuk masuk ke **Global Configuration Mode** (`Router(config)#`), yaitu mode di mana seluruh konfigurasi menyeluruh perangkat (seperti hostname, password, routing) dilakukan.

### STEP 6
Pada prompt `Router(config)#`, ketik perintah:
```
hostname Router-Kantor
```
lalu tekan **Enter**.

**Penjelasan:**
Perintah `hostname` digunakan untuk memberi nama identitas pada perangkat, memudahkan administrator mengenali perangkat saat mengelola banyak perangkat dalam jaringan besar. Setelah perintah ini dijalankan, prompt akan berubah menjadi `Router-Kantor(config)#`.

### STEP 7
Ketik perintah berikut untuk masuk ke mode konfigurasi interface LAN:
```
interface gigabitEthernet0/0
```
lalu tekan **Enter**.

**Penjelasan:**
Perintah `interface` (dapat disingkat `int`) digunakan untuk masuk ke **Interface Configuration Mode**, yaitu mode khusus untuk mengkonfigurasi satu port/interface tertentu — dalam hal ini, port GigabitEthernet0/0 yang telah dihubungkan ke Switch0 pada BAB 3.

### STEP 8
Pada prompt `Router-Kantor(config-if)#`, ketik perintah:
```
ip address 192.168.10.1 255.255.255.0
```
lalu tekan **Enter**.

**Penjelasan:**
Perintah `ip address` digunakan untuk memberikan alamat IP statis beserta subnet mask pada interface tersebut. Alamat 192.168.10.1 dipilih sesuai IP Addressing Plan pada BAB 2, sebagai **default gateway** untuk seluruh perangkat pada jaringan LAN 192.168.10.0/24.

### STEP 9
Ketik perintah:
```
no shutdown
```
lalu tekan **Enter**.

**Penjelasan:**
Secara default, seluruh interface pada Router Cisco dalam kondisi **shutdown (nonaktif)**. Perintah `no shutdown` (dapat disingkat `no shut`) mengaktifkan interface tersebut secara administratif, sehingga interface dapat mulai meneruskan lalu lintas data. Tanpa perintah ini, interface tidak akan berfungsi meskipun sudah diberi alamat IP.

### STEP 10
Ketik perintah:
```
exit
```
lalu tekan **Enter**.

**Penjelasan:**
Perintah `exit` digunakan untuk keluar dari mode konfigurasi saat ini menuju satu tingkat mode di atasnya — dalam hal ini, dari Interface Configuration Mode kembali ke Global Configuration Mode. Hal ini diperlukan untuk melanjutkan konfigurasi lain yang berada di luar konteks interface tersebut.

### STEP 11
Ulangi STEP 7–10 untuk interface **GigabitEthernet0/1** (interface WAN simulasi) dengan perintah:
```
interface gigabitEthernet0/1
ip address 200.100.10.1 255.255.255.0
no shutdown
exit
```

**Penjelasan:**
Interface kedua ini dikonfigurasi untuk mensimulasikan koneksi Router ke jaringan luar (WAN/ISP), sesuai rancangan IP Addressing Plan pada BAB 2. Meskipun pada modul ini tidak ada perangkat lain yang terhubung langsung ke interface ini, konfigurasi tetap dilakukan sebagai bagian dari pembelajaran arsitektur Router enterprise yang umumnya memiliki lebih dari satu jaringan yang terhubung.

### STEP 12
Ketik perintah:
```
exit
```
lalu tekan **Enter** untuk kembali ke Privileged EXEC Mode dari Global Configuration Mode.

**Penjelasan:**
Setelah seluruh konfigurasi dasar selesai pada level global, peserta kembali ke Privileged EXEC Mode untuk melakukan verifikasi menggunakan perintah `show`.

### STEP 13
Tutup jendela Router0, lalu klik dua kali pada ikon **Switch0** untuk membuka jendela konfigurasinya, lalu klik tab **CLI**.

**Penjelasan:**
Setelah Router selesai dikonfigurasi dasar, giliran Switch0 yang perlu diberi identitas dan (opsional) IP manajemen agar dapat dikelola dari jarak jauh di kemudian hari.

### STEP 14
Pada Switch0, ulangi langkah **STEP 3 hingga STEP 6** (menjawab `no` pada dialog wizard, `enable`, `configure terminal`, dan `hostname Switch-Kantor`).

**Penjelasan:**
Prinsip dan urutan mode konfigurasi pada Switch identik dengan Router, karena keduanya menjalankan sistem operasi Cisco IOS yang sama.

### STEP 15
Pada Switch0, ketik perintah berikut untuk memberi IP manajemen pada VLAN 1 (opsional namun disarankan):
```
interface vlan 1
ip address 192.168.10.2 255.255.255.0
no shutdown
exit
```

**Penjelasan:**
Switch pada dasarnya adalah perangkat Layer 2 yang tidak memerlukan IP Address untuk meneruskan data antar-perangkat. Namun, IP pada interface VLAN 1 diberikan agar Switch dapat **diakses dan dikelola dari jarak jauh** (misalnya melalui Telnet/SSH) oleh administrator jaringan — sebuah praktik umum di jaringan perusahaan nyata.

### STEP 16
Ketik perintah:
```
exit
```
untuk kembali ke Privileged EXEC Mode.

**Penjelasan:**
Sama seperti pada Router, perintah `exit` mengembalikan Switch ke mode Privileged EXEC setelah konfigurasi global selesai.

## 4.9 Penjelasan

BAB 4 telah membangun fondasi konfigurasi dasar pada Router0 dan Switch0, mencakup pemberian hostname dan pengaktifan interface dengan alamat IP statis. Tahap ini penting karena tanpa konfigurasi dasar ini, layanan lanjutan seperti DHCP (BAB 5) dan ACL (BAB 6) tidak akan dapat berfungsi.

## 4.10 Verifikasi

Pada prompt `Router-Kantor#`, ketik perintah:
```
show ip interface brief
```

**Penjelasan hasil:**
Perintah ini menampilkan ringkasan seluruh interface pada Router beserta alamat IP dan statusnya. Status yang diharapkan adalah:
```
Interface              IP-Address      OK?  Method  Status                Protocol
GigabitEthernet0/0     192.168.10.1    YES  manual  up                    up
GigabitEthernet0/1     200.100.10.1    YES  manual  up                    up
```
Kolom **Status: up** dan **Protocol: up** menandakan interface telah aktif secara administratif (karena `no shutdown`) maupun secara fisik (karena kabel terhubung dengan baik).

```
[Gambar 4.2 Hasil show ip interface brief pada Router0]
```

## 4.11 Troubleshooting

| Masalah | Penyebab | Solusi |
|---|---|---|
| Status interface "administratively down" | Lupa mengetik `no shutdown` | Masuk kembali ke interface tersebut, ketik `no shutdown` |
| Status Protocol "down" meski Status "up" | Kabel belum terhubung dengan benar ke perangkat lawan, atau interface lawan belum aktif | Periksa kembali koneksi fisik di BAB 3, pastikan interface Switch juga aktif |
| Salah ketik perintah, muncul pesan error `% Invalid input detected` | Kesalahan pengetikan perintah | Periksa kembali ejaan perintah, gunakan tombol **Tab** untuk melengkapi otomatis (auto-complete) |
| Prompt tidak berubah menjadi nama hostname baru | Perintah hostname salah ketik atau belum menekan Enter | Ulangi perintah `hostname [nama]` dengan benar |

## 4.12 Latihan

1. Konfigurasikan hostname Switch0 menjadi `SW-CahayaNusantara` alih-alih `Switch-Kantor`, lalu jelaskan apakah nama hostname mempengaruhi fungsi jaringan.
2. Jalankan perintah `show running-config` pada Router0 dan identifikasi baris mana yang menunjukkan konfigurasi interface GigabitEthernet0/0.

## 4.13 Evaluasi

Instruktur memverifikasi hasil `show ip interface brief` pada Router0 dan memastikan status seluruh interface menunjukkan **up/up**, serta memeriksa hostname yang telah dikonfigurasi sesuai instruksi.

## 4.14 Kesimpulan

BAB 4 telah berhasil mengkonfigurasi dasar Router0 dan Switch0, termasuk hostname dan aktivasi interface dengan IP statis. Jaringan kini memiliki fondasi Layer 3 (Router) yang siap untuk dilanjutkan dengan konfigurasi DHCP dan Static IP pada perangkat end-device di BAB 5.

> **Tips:** Gunakan tombol **Tab** pada keyboard untuk melengkapi perintah CLI secara otomatis (misalnya mengetik `conf t` lalu Tab akan melengkapi menjadi `configure terminal`), ini mempercepat proses pengetikan dan mengurangi kesalahan ejaan.

> **Kesalahan Umum Siswa:** Lupa mengetik `no shutdown` setelah memberikan IP address, sehingga interface tetap berstatus down meskipun sudah dikonfigurasi.
> **Solusi:** Jadikan `no shutdown` sebagai kebiasaan otomatis setiap kali selesai mengetik `ip address` pada interface manapun.

---
---

# BAB 5 — KONFIGURASI PENGALAMATAN IP: STATIC IP DAN DHCP

## 5.1 Pendahuluan

BAB 5 berfokus pada konfigurasi pengalamatan IP untuk seluruh perangkat end-device dalam jaringan: PC karyawan akan menggunakan **DHCP** (otomatis), sedangkan Server dan Printer akan menggunakan **Static IP** (manual), sesuai rancangan pada BAB 2.

## 5.2 Tujuan

1. Peserta mampu mengkonfigurasi Router sebagai DHCP Server.
2. Peserta memahami parameter-parameter konfigurasi DHCP.
3. Peserta mampu mengkonfigurasi IP statis pada PC (jika diperlukan sebagai perbandingan), Server, dan Printer.
4. Peserta mampu memverifikasi bahwa PC berhasil menerima IP dari DHCP.

## 5.3 Dasar Teori

### 5.3.1 Cara Kerja DHCP

DHCP bekerja melalui proses yang dikenal sebagai **DORA**:

1. **Discover**: Client (PC) mengirimkan permintaan (broadcast) mencari DHCP Server di jaringan.
2. **Offer**: DHCP Server menawarkan sebuah alamat IP yang tersedia kepada client.
3. **Request**: Client meminta secara resmi alamat IP yang ditawarkan tersebut.
4. **Acknowledge**: DHCP Server mengkonfirmasi dan client resmi menggunakan IP tersebut.

### 5.3.2 Mengapa Router Bisa Menjadi DHCP Server?

Cisco IOS pada Router memiliki fitur bawaan bernama **DHCP Pool**, yang memungkinkan Router berperan sebagai DHCP Server tanpa memerlukan perangkat/server tambahan — sangat efisien untuk jaringan skala kecil hingga menengah seperti pada studi kasus PT Cahaya Nusantara Teknologi.

### 5.3.3 Parameter DHCP Pool

| Parameter | Fungsi |
|---|---|
| `network` | Menentukan jaringan (subnet) dan subnet mask yang akan dibagikan oleh DHCP Pool |
| `default-router` | Menentukan alamat gateway yang akan diberikan kepada client |
| `dns-server` | Menentukan alamat DNS Server yang akan digunakan client |
| `ip dhcp excluded-address` | Mengecualikan rentang IP tertentu agar tidak dibagikan otomatis (biasanya untuk IP yang sudah dipakai statis, seperti Router, Switch, Server, Printer) |

## 5.4 Kompetensi

- Mengkonfigurasi DHCP Pool pada Router Cisco.
- Mengkonfigurasi IP statis pada Server dan Printer melalui tab Desktop/Config.
- Memverifikasi keberhasilan penerimaan IP secara otomatis maupun manual.

## 5.5 Alat dan Bahan

1. File `PT_CahayaNusantara_Jaringan.pkt` hasil BAB 4.
2. Tabel IP Addressing Plan dari BAB 2.

## 5.6 Topologi

Topologi tetap sama, kini seluruh end-device (PC, Server, Printer) akan diberi alamat IP.

## 5.7 Diagram

```
[Gambar 5.1 Diagram Proses DORA pada DHCP]
Client (PC) --Discover--> DHCP Server (Router)
Client (PC) <--Offer----- DHCP Server (Router)
Client (PC) --Request---> DHCP Server (Router)
Client (PC) <--Ack------- DHCP Server (Router)
```

## 5.8 Langkah Praktikum

### STEP 1
Buka kembali CLI **Router0** (Router-Kantor), pastikan berada pada mode Privileged EXEC (`Router-Kantor#`), lalu masuk ke Global Configuration Mode:
```
configure terminal
```

**Penjelasan:**
Konfigurasi DHCP Pool dilakukan pada Global Configuration Mode karena DHCP Pool bukan merupakan konfigurasi spesifik satu interface, melainkan layanan menyeluruh pada Router.

### STEP 2
Ketik perintah untuk mengecualikan alamat IP yang sudah digunakan secara statis, agar tidak dibagikan ulang oleh DHCP:
```
ip dhcp excluded-address 192.168.10.1 192.168.10.11
```

**Penjelasan:**
Perintah ini mencegah DHCP Server membagikan alamat IP dalam rentang 192.168.10.1 hingga 192.168.10.11 kepada client, karena rentang tersebut telah dialokasikan untuk Router (.1), Switch (.2), Server (.10), dan Printer (.11) sesuai IP Addressing Plan. Tanpa perintah ini, berisiko terjadi **konflik IP (IP conflict)** antara perangkat statis dengan PC yang menerima DHCP.

### STEP 3
Ketik perintah untuk membuat DHCP Pool baru:
```
ip dhcp pool LAN_KARYAWAN
```

**Penjelasan:**
Perintah `ip dhcp pool` membuat sebuah kumpulan (pool) konfigurasi DHCP dengan nama `LAN_KARYAWAN` (nama bebas ditentukan administrator, sebaiknya deskriptif). Setelah perintah ini, prompt akan berubah menjadi `Router-Kantor(dhcp-config)#`, menandakan peserta kini berada dalam mode konfigurasi khusus DHCP Pool.

### STEP 4
Ketik perintah:
```
network 192.168.10.0 255.255.255.0
```

**Penjelasan:**
Perintah `network` menentukan jaringan/subnet mana yang akan dilayani oleh DHCP Pool ini. Nilai ini harus sesuai dengan subnet LAN yang telah dikonfigurasi pada interface GigabitEthernet0/0 Router (BAB 4).

### STEP 5
Ketik perintah:
```
default-router 192.168.10.1
```

**Penjelasan:**
Perintah `default-router` menentukan alamat gateway yang akan diberikan kepada seluruh PC yang menerima IP dari DHCP Pool ini — dalam hal ini alamat interface LAN Router0 itu sendiri.

### STEP 6
Ketik perintah:
```
dns-server 8.8.8.8
```

**Penjelasan:**
Perintah `dns-server` menentukan alamat DNS Server yang akan digunakan client untuk menerjemahkan nama domain menjadi alamat IP. Nilai 8.8.8.8 digunakan sebagai contoh umum (Google Public DNS) untuk keperluan simulasi pembelajaran.

### STEP 7
Ketik perintah:
```
exit
```

**Penjelasan:**
Keluar dari mode konfigurasi DHCP Pool kembali ke Global Configuration Mode, karena konfigurasi DHCP telah selesai dan peserta akan melanjutkan ke konfigurasi lain.

### STEP 8
Tutup jendela CLI Router0, lalu klik dua kali pada ikon **PC0** di workspace, klik tab **Desktop**, lalu klik **IP Configuration**.

**Penjelasan:**
Tab Desktop pada perangkat PC menyediakan antarmuka grafis (GUI) sederhana untuk mengatur jaringan, mirip seperti pengaturan jaringan pada sistem operasi Windows sungguhan.

### STEP 9
Pada jendela IP Configuration, pilih opsi **DHCP** (bukan Static).

**Penjelasan:**
Memilih opsi DHCP akan membuat PC0 secara otomatis mengirimkan permintaan DHCP Discover ke jaringan dan menerima alamat IP dari DHCP Pool yang telah dikonfigurasi pada Router0, sesuai proses DORA yang telah dijelaskan pada sub-bab 5.3.1.

### STEP 10
Tunggu beberapa saat, perhatikan kolom IP Address, Subnet Mask, dan Default Gateway yang terisi otomatis.

**Penjelasan:**
Jika konfigurasi DHCP berhasil, PC0 akan menampilkan alamat IP dalam rentang 192.168.10.x (di luar rentang excluded-address), Subnet Mask 255.255.255.0, dan Default Gateway 192.168.10.1 — seluruhnya terisi tanpa perlu diketik manual oleh peserta.

### STEP 11
Ulangi **STEP 8–10** untuk **PC1, PC2, dan PC3**.

**Penjelasan:**
Seluruh PC karyawan menggunakan metode DHCP yang sama, karena tidak ada kebutuhan alamat IP tetap pada perangkat pengguna umum, sesuai prinsip efisiensi administrasi jaringan.

### STEP 12
Klik dua kali pada ikon **Server0**, klik tab **Desktop**, lalu klik **IP Configuration**. Pilih opsi **Static**, lalu isi:
```
IP Address     : 192.168.10.10
Subnet Mask    : 255.255.255.0
Default Gateway: 192.168.10.1
DNS Server     : 8.8.8.8
```

**Penjelasan:**
Server menggunakan **Static IP**, bukan DHCP, karena Server harus selalu memiliki alamat yang **tetap dan dapat diprediksi**. Jika Server menggunakan DHCP, ada kemungkinan alamat IP-nya berubah setiap kali me-restart, sehingga PC lain yang mengakses layanan Server tersebut (misalnya file sharing) akan kehilangan koneksi karena alamat tujuan sudah berubah.

### STEP 13
Klik dua kali pada ikon **Printer0**, lalu buka pengaturan IP Configuration-nya (pada perangkat Printer, biasanya melalui tab Config, bagian FastEthernet). Isi:
```
IP Address     : 192.168.10.11
Subnet Mask    : 255.255.255.0
Default Gateway: 192.168.10.1
```

**Penjelasan:**
Sama seperti Server, Printer menggunakan Static IP agar seluruh PC karyawan dapat menambahkan printer tersebut dengan alamat yang konsisten dan tidak berubah-ubah, memudahkan proses instalasi printer network di sisi PC.

## 5.9 Penjelasan

BAB 5 telah berhasil mengimplementasikan dua metode pengalamatan IP sekaligus dalam satu jaringan: **DHCP** untuk PC karyawan (efisiensi administrasi) dan **Static IP** untuk Server serta Printer (stabilitas dan konsistensi alamat). Kombinasi ini adalah praktik umum yang diterapkan di hampir seluruh jaringan perusahaan nyata.

## 5.10 Verifikasi

Pada CLI Router0 (`Router-Kantor#`), ketik perintah:
```
show ip dhcp binding
```

**Penjelasan hasil:**
Perintah ini menampilkan daftar alamat IP yang telah disewakan (leased) oleh DHCP Server kepada client, lengkap dengan MAC Address masing-masing PC. Jika PC0–PC3 muncul dalam daftar dengan alamat IP sesuai rentang 192.168.10.x, maka konfigurasi DHCP dinyatakan berhasil.

```
[Gambar 5.2 Hasil show ip dhcp binding pada Router0]
```

Selain itu, lakukan pengujian **ping** dari PC0 ke Server0 melalui Command Prompt PC (tab Desktop > Command Prompt):
```
ping 192.168.10.10
```

**Penjelasan hasil:**
Jika muncul balasan `Reply from 192.168.10.10: bytes=32 time<1ms TTL=128` sebanyak 4 kali, artinya PC0 berhasil berkomunikasi dengan Server0 melalui jaringan yang telah dibangun.

## 5.11 Troubleshooting

| Masalah | Penyebab | Solusi |
|---|---|---|
| PC tidak mendapatkan IP dari DHCP (0.0.0.0) | DHCP Pool belum dikonfigurasi dengan benar, atau interface Router down | Periksa kembali konfigurasi `ip dhcp pool`, pastikan interface GigabitEthernet0/0 berstatus up/up |
| PC mendapat IP namun tidak bisa ping ke Server | Default Gateway salah atau kabel belum benar-benar terhubung | Periksa ulang `default-router` pada DHCP Pool dan koneksi fisik ke Switch |
| Server/Printer tidak bisa diakses meski IP sudah statis | Salah subnet mask atau IP berada di luar jaringan 192.168.10.0/24 | Periksa kembali ejaan angka IP dan subnet mask sesuai IP Addressing Plan |
| Muncul IP APIPA (169.254.x.x) pada PC | PC gagal menerima balasan DHCP dari Router (DHCP Offer tidak diterima) | Pastikan DHCP Pool aktif, klik tombol "Fast Forward Time" pada Packet Tracer untuk mempercepat proses request ulang, atau pilih ulang opsi DHCP pada IP Configuration PC |

## 5.12 Latihan

1. Tambahkan `ip dhcp excluded-address` baru jika suatu saat PC5 ingin diberikan IP statis 192.168.10.50, jelaskan perintah yang harus ditambahkan.
2. Jelaskan mengapa Printer sebaiknya tidak menggunakan DHCP meskipun secara teknis bisa saja dikonfigurasi demikian.

## 5.13 Evaluasi

Instruktur memverifikasi hasil `show ip dhcp binding`, memastikan seluruh PC (PC0–PC3) mendapatkan IP secara otomatis, serta memeriksa hasil ping dari PC ke Server dan Printer berhasil (Reply, bukan Request Timed Out).

## 5.14 Kesimpulan

BAB 5 telah berhasil mengimplementasikan skema pengalamatan IP campuran (DHCP dan Static) sesuai kebutuhan studi kasus. Jaringan PT Cahaya Nusantara Teknologi kini telah memiliki konektivitas penuh antar-seluruh perangkat, dan siap dilanjutkan dengan penerapan kebijakan keamanan (Firewall ACL) pada BAB 6.

> **Tips:** Gunakan tombol **Fast Forward Time** (ikon jam di pojok kanan bawah Packet Tracer) apabila proses DHCP tampak lambat, untuk mempercepat simulasi waktu.

> **Kesalahan Umum Siswa:** Lupa mengetik perintah `ip dhcp excluded-address`, sehingga Router, Switch, Server, atau Printer bisa saja "direbut" alamat IP-nya oleh PC yang meminta DHCP.
> **Solusi:** Selalu konfigurasikan `excluded-address` **sebelum** membuat `ip dhcp pool`, sebagai kebiasaan standar.

---
---

# BAB 6 — KONFIGURASI FIREWALL MENGGUNAKAN ACCESS CONTROL LIST (ACL)

## 6.1 Pendahuluan

BAB 6 membahas penerapan kebijakan keamanan dasar pada jaringan menggunakan **ACL (Access Control List)** di Router Cisco, yang berfungsi sebagai firewall sederhana. Studi kasus yang akan diterapkan: **Printer0 hanya boleh diakses oleh jaringan PC karyawan, namun manajemen akses tertentu (misalnya dari luar/WAN) harus dibatasi**, serta memberikan contoh penerapan ACL Standard dan Extended.

## 6.2 Tujuan

1. Peserta memahami konsep Firewall dan ACL sebagai mekanisme keamanan jaringan.
2. Peserta mampu membedakan ACL Standard dan ACL Extended.
3. Peserta mampu mengkonfigurasi ACL dan menerapkannya pada interface Router.
4. Peserta mampu memverifikasi bahwa ACL bekerja sesuai kebijakan yang diinginkan.

## 6.3 Dasar Teori

### 6.3.1 Apa itu ACL (Access Control List)?

ACL adalah kumpulan aturan berurutan (sequential rules) yang dikonfigurasi pada Router untuk mengizinkan (**permit**) atau menolak (**deny**) lalu lintas data berdasarkan kriteria tertentu. Setiap paket data yang melewati interface yang telah diterapkan ACL akan dicocokkan dengan aturan-aturan tersebut secara berurutan dari atas ke bawah, dan akan mengikuti aturan pertama yang cocok (match).

> **Penting:** Pada akhir setiap ACL, terdapat aturan tersembunyi (implicit) yaitu **deny any** — artinya jika sebuah paket tidak cocok dengan aturan manapun yang telah dibuat, paket tersebut otomatis akan **ditolak**. Oleh karena itu, administrator harus berhati-hati dan memastikan ada aturan `permit` yang mengizinkan lalu lintas yang memang dibutuhkan.

### 6.3.2 Standard ACL vs Extended ACL

| Aspek | Standard ACL | Extended ACL |
|---|---|---|
| **Kriteria Penyaringan** | Hanya berdasarkan **alamat IP sumber** | Berdasarkan IP sumber, IP tujuan, jenis protokol (TCP/UDP/ICMP), dan nomor port |
| **Nomor ACL** | 1–99 (atau 1300–1999 untuk expanded) | 100–199 (atau 2000–2699 untuk expanded) |
| **Penempatan Ideal** | Sedekat mungkin dengan tujuan (destination) | Sedekat mungkin dengan sumber (source) |
| **Ketelitian** | Kurang detail, memblokir berdasarkan sumber secara keseluruhan | Sangat detail dan spesifik |

### 6.3.3 Istilah-Istilah Penting dalam ACL

- **permit**: mengizinkan lalu lintas data yang cocok dengan aturan tersebut untuk diteruskan.
- **deny**: menolak/memblokir lalu lintas data yang cocok dengan aturan tersebut.
- **host**: digunakan untuk menentukan satu alamat IP spesifik saja (setara dengan wildcard mask 0.0.0.0). Contoh: `host 192.168.10.10` berarti hanya IP 192.168.10.10 yang dimaksud.
- **any**: digunakan untuk mewakili seluruh alamat IP tanpa terkecuali (setara dengan 0.0.0.0 255.255.255.255).
- **in**: menerapkan ACL untuk memeriksa paket yang **masuk** ke dalam interface Router (inbound).
- **out**: menerapkan ACL untuk memeriksa paket yang **keluar** dari interface Router (outbound).
- **wildcard mask**: kebalikan dari subnet mask, digunakan untuk menentukan rentang IP mana yang diperiksa oleh ACL (bit 0 berarti harus cocok persis, bit 1 berarti boleh berbeda).

### 6.3.4 Studi Kasus ACL pada Modul Ini

Pada studi kasus PT Cahaya Nusantara Teknologi, kebijakan keamanan yang akan diterapkan adalah:

1. **Extended ACL**: Memblokir akses **ping (ICMP)** dari jaringan luar/WAN (200.100.10.0/24) menuju Server0 (192.168.10.10), namun tetap mengizinkan seluruh lalu lintas lain, sebagai simulasi pembatasan akses dari luar demi keamanan data internal perusahaan.
2. **Standard ACL** (sebagai pembelajaran tambahan/opsional): Membatasi akses manajemen Telnet Router hanya dari PC administrator tertentu (misalnya PC0).

**Alasan pemilihan ACL:** Extended ACL dipilih untuk kebutuhan utama karena kriteria yang dibutuhkan (memblokir protokol ICMP spesifik menuju IP tujuan spesifik dari jaringan sumber tertentu) memerlukan ketelitian yang hanya dapat dicapai dengan Extended ACL, sedangkan Standard ACL hanya mampu menyaring berdasarkan sumber saja sehingga tidak cukup presisi untuk kebutuhan ini.

## 6.4 Kompetensi

- Memahami konsep firewall dan filtering lalu lintas jaringan.
- Terampil mengkonfigurasi Standard dan Extended ACL.
- Mampu menerapkan (apply) ACL pada interface yang tepat dengan arah yang tepat (in/out).
- Mampu memverifikasi efektivitas ACL yang diterapkan.

## 6.5 Alat dan Bahan

1. File `PT_CahayaNusantara_Jaringan.pkt` hasil BAB 5.
2. Tabel IP Addressing Plan dari BAB 2.
3. Tabel kebijakan keamanan (security policy) dari sub-bab 6.3.4.

## 6.6 Topologi

Topologi tetap sama seperti BAB 5. ACL akan diterapkan pada interface **GigabitEthernet0/1** Router0 (interface yang menghadap ke arah WAN/luar).

## 6.7 Diagram

```
[Gambar 6.1 Diagram Arah ACL: Inbound (in) vs Outbound (out) pada Interface Router]

     Paket dari WAN
           |
           v  (arah IN - diperiksa saat masuk ke interface)
   [Gi0/1] Router0 [Gi0/0]
           |
           v  (arah OUT - diperiksa saat keluar dari interface)
        Paket ke LAN
```

## 6.8 Langkah Praktikum

### STEP 1
Buka CLI **Router0**, pastikan berada pada Privileged EXEC Mode, lalu masuk ke Global Configuration Mode:
```
configure terminal
```

**Penjelasan:**
Sama seperti konfigurasi sebelumnya, ACL dibuat mulai dari Global Configuration Mode sebagai definisi aturan, sebelum diterapkan pada interface tertentu.

### STEP 2
Ketik perintah untuk membuat Extended ACL dengan nomor 100:
```
access-list 100 deny icmp 200.100.10.0 0.0.0.255 host 192.168.10.10
```

**Penjelasan setiap bagian perintah:**
- `access-list 100` → nomor 100 menandakan ini adalah **Extended ACL** (rentang 100–199), sesuai kebutuhan penyaringan protokol spesifik.
- `deny` → aturan ini akan **menolak** lalu lintas yang cocok dengan kriteria berikut.
- `icmp` → jenis protokol yang disaring adalah ICMP (digunakan oleh perintah ping).
- `200.100.10.0 0.0.0.255` → alamat sumber beserta wildcard mask, berarti seluruh IP dalam jaringan 200.100.10.0/24 (mewakili jaringan luar/WAN).
- `host 192.168.10.10` → alamat tujuan spesifik, yaitu Server0, menggunakan kata kunci **host** karena hanya satu alamat IP yang dimaksud (setara wildcard 0.0.0.0).

### STEP 3
Ketik perintah untuk mengizinkan seluruh lalu lintas lain agar tidak seluruhnya terblokir oleh implicit deny:
```
access-list 100 permit ip any any
```

**Penjelasan:**
- `permit ip any any` → mengizinkan seluruh jenis protokol IP dari **any** (sumber mana pun) menuju **any** (tujuan mana pun). Baris ini **wajib ditambahkan** setelah baris `deny`, karena tanpa baris ini, seluruh lalu lintas lain yang tidak disebutkan secara eksplisit akan otomatis tertolak akibat aturan tersembunyi **implicit deny any** di akhir ACL, sehingga jaringan bisa menjadi lumpuh total (seluruh komunikasi terblokir), bukan hanya ping yang dimaksud untuk diblokir.

### STEP 4
Masuk ke interface tempat ACL akan diterapkan:
```
interface gigabitEthernet0/1
```

**Penjelasan:**
Interface GigabitEthernet0/1 dipilih karena merupakan interface yang menghadap ke arah jaringan luar/WAN (200.100.10.0/24), sehingga tepat untuk memeriksa lalu lintas yang **masuk** dari luar menuju jaringan internal perusahaan.

### STEP 5
Terapkan ACL pada interface dengan perintah:
```
ip access-group 100 in
```

**Penjelasan:**
- `ip access-group 100` → menerapkan (apply) ACL nomor 100 yang telah dibuat sebelumnya pada interface ini.
- `in` → ACL akan memeriksa paket yang **masuk (inbound)** ke interface GigabitEthernet0/1, yaitu paket yang datang dari jaringan luar menuju ke jaringan internal. Arah **in** dipilih karena kebijakan keamanan ini ditujukan untuk memfilter lalu lintas yang berasal dari luar sebelum masuk lebih jauh ke jaringan internal, sehingga lebih efisien dibandingkan memeriksa di sisi **out** interface LAN.

### STEP 6
Ketik perintah:
```
exit
```
untuk kembali ke Global Configuration Mode.

**Penjelasan:**
Keluar dari Interface Configuration Mode setelah penerapan ACL selesai, sebelum melanjutkan konfigurasi Standard ACL sebagai pembelajaran tambahan.

### STEP 7 (Opsional — Pembelajaran Tambahan Standard ACL)
Ketik perintah untuk membuat Standard ACL dengan nomor 10:
```
access-list 10 permit host 192.168.10.100
```

**Penjelasan:**
- `access-list 10` → nomor 10 menandakan **Standard ACL** (rentang 1–99).
- `permit host 192.168.10.100` → hanya mengizinkan satu alamat IP spesifik (contoh alamat DHCP pertama PC0) untuk lalu lintas yang akan dibatasi berikutnya (misalnya akses manajemen Telnet), mendemonstrasikan bahwa Standard ACL hanya mampu menyaring berdasarkan sumber saja, tanpa dapat menentukan tujuan maupun jenis protokol secara spesifik.

> **Catatan Instruktur:** STEP 7 bersifat demonstratif untuk memperkenalkan sintaks Standard ACL, dan tidak diterapkan (apply) pada interface manapun dalam studi kasus ini, karena kebutuhan utama keamanan pada modul ini terpenuhi oleh Extended ACL pada STEP 2–5. Instruktur dapat mengembangkan skenario lanjutan penerapan Standard ACL pada baris `line vty` untuk pembatasan akses Telnet, sebagai materi pengayaan.

### STEP 8
Ketik perintah:
```
end
```

**Penjelasan:**
Perintah `end` digunakan untuk keluar langsung dari mode konfigurasi apa pun menuju Privileged EXEC Mode, sebagai alternatif lebih cepat dibandingkan mengetik `exit` berulang kali di setiap tingkatan mode.

## 6.9 Penjelasan

BAB 6 telah menerapkan kebijakan keamanan dasar berupa Extended ACL yang memblokir akses ping (ICMP) dari jaringan luar menuju Server0, sekaligus tetap mengizinkan seluruh lalu lintas lain agar operasional jaringan tidak terganggu. Konsep Standard ACL turut diperkenalkan sebagai pembanding untuk memperkaya pemahaman peserta mengenai variasi kebutuhan filtering pada jaringan nyata.

## 6.10 Verifikasi

Pada CLI Router0, ketik perintah:
```
show access-list
```

**Penjelasan hasil:**
Perintah ini menampilkan seluruh ACL yang telah dikonfigurasi beserta jumlah paket yang telah cocok (matches) dengan tiap aturan, contoh:
```
Extended IP access list 100
    10 deny icmp 200.100.10.0 0.0.0.255 host 192.168.10.10
    20 permit ip any any
Standard IP access list 10
    10 permit host 192.168.10.100
```

```
[Gambar 6.2 Hasil show access-list pada Router0]
```

Selanjutnya, lakukan pengujian ping dari perangkat luar (dapat disimulasikan dengan menambahkan PC sementara pada jaringan 200.100.10.0/24, atau menggunakan fitur simulasi paket) menuju Server0:
```
ping 192.168.10.10
```

**Penjelasan hasil yang diharapkan:**
Ping akan **gagal (Request timed out)** karena telah diblokir oleh ACL 100, membuktikan kebijakan keamanan berhasil diterapkan. Sebaliknya, ping dari PC0–PC3 (jaringan internal) menuju Server0 harus tetap **berhasil**, karena ACL hanya diterapkan pada arah **in** di interface Gi0/1 (menghadap WAN), bukan pada interface LAN.

Selain itu, ketik perintah berikut untuk memastikan seluruh konfigurasi (hostname, interface, DHCP, ACL) telah tersimpan dengan benar dalam konfigurasi Router:
```
show running-config
```

**Penjelasan hasil:**
Perintah ini menampilkan seluruh konfigurasi aktif Router saat ini, termasuk baris `access-list`, `ip access-group`, `ip dhcp pool`, dan konfigurasi interface, sebagai bentuk dokumentasi menyeluruh dari seluruh pekerjaan BAB 4 hingga BAB 6.

## 6.11 Troubleshooting

| Masalah | Penyebab | Solusi |
|---|---|---|
| Seluruh lalu lintas jaringan terblokir setelah menerapkan ACL | Lupa menambahkan baris `permit ip any any` sehingga implicit deny memblokir semua | Tambahkan baris `access-list 100 permit ip any any` di akhir daftar ACL |
| ACL tidak berpengaruh sama sekali (ping dari luar tetap berhasil) | Lupa menerapkan `ip access-group 100 in` pada interface, atau salah arah (out) | Periksa kembali interface dan arah penerapan ACL, seharusnya `in` pada Gi0/1 |
| PC internal (LAN) ikut tidak bisa ping ke Server | ACL diterapkan pada interface atau arah yang salah (misalnya diterapkan di Gi0/0) | Pastikan ACL diterapkan hanya pada Gi0/1 (interface WAN), bukan Gi0/0 (interface LAN) |
| Muncul pesan error saat mengetik ulang access-list dengan nomor sama | ACL dengan nomor tersebut sudah pernah dibuat sebelumnya dan menumpuk baris baru di akhir, bukan menggantikan | Gunakan `no access-list 100` terlebih dahulu untuk menghapus ACL lama sebelum membuat ulang, atau gunakan named ACL untuk fleksibilitas edit |

## 6.12 Latihan

1. Ubah ACL agar yang diblokir bukan protokol ICMP, melainkan seluruh lalu lintas (`ip`) dari jaringan luar menuju Server0. Jelaskan perbedaannya dengan konfigurasi pada modul ini.
2. Buatlah Extended ACL tambahan yang memblokir akses dari jaringan luar menuju Printer0, dengan tetap mengizinkan akses dari jaringan LAN internal.
3. Jelaskan mengapa urutan (sequence) aturan dalam ACL sangat penting, berikan contoh kasus jika urutan `deny` dan `permit` tertukar.

## 6.13 Evaluasi

Instruktur menilai hasil `show access-list`, memastikan ACL 100 telah terkonfigurasi dengan benar, serta menguji langsung hasil ping dari simulasi jaringan luar (harus gagal) dan dari PC internal (harus berhasil) sebagai bukti ACL berfungsi sesuai kebijakan yang diinginkan.

## 6.14 Kesimpulan

BAB 6 telah berhasil menerapkan lapisan keamanan dasar pada jaringan PT Cahaya Nusantara Teknologi menggunakan Extended ACL, melindungi Server internal dari akses ping yang berasal dari luar jaringan, sekaligus tetap menjaga operasional normal jaringan internal. Konsep Standard ACL turut dipelajari sebagai pembanding. Jaringan kini telah lengkap dari sisi konektivitas maupun keamanan dasar, dan siap untuk pengujian menyeluruh pada BAB 7.

> **Tips:** Selalu terapkan prinsip "Extended ACL sedekat mungkin dengan sumber, Standard ACL sedekat mungkin dengan tujuan" saat merancang kebijakan ACL pada jaringan yang lebih kompleks dengan banyak Router.

> **Kesalahan Umum Siswa:** Menerapkan ACL pada arah dan interface yang salah, menyebabkan kebijakan keamanan tidak berjalan sesuai rencana atau bahkan memblokir lalu lintas yang seharusnya diizinkan.
> **Solusi:** Selalu gambarkan terlebih dahulu diagram arah `in`/`out` seperti pada sub-bab 6.7 sebelum mengetik perintah `ip access-group`.

---
---

# BAB 7 — PENGUJIAN, VERIFIKASI, DAN TROUBLESHOOTING JARINGAN

## 7.1 Pendahuluan

BAB 7 adalah tahap akhir dari siklus pembangunan jaringan: melakukan pengujian menyeluruh (end-to-end testing) terhadap seluruh konfigurasi yang telah dibangun dari BAB 3 hingga BAB 6, memastikan seluruh fungsi jaringan (konektivitas, DHCP, Static IP, dan ACL) berjalan sesuai rancangan awal pada BAB 2.

## 7.2 Tujuan

1. Peserta mampu melakukan pengujian konektivitas menyeluruh menggunakan berbagai perintah verifikasi.
2. Peserta mampu menginterpretasikan hasil setiap perintah verifikasi.
3. Peserta mampu melakukan troubleshooting sistematis jika ditemukan masalah.
4. Peserta mampu mendokumentasikan hasil pengujian sebagai laporan akhir praktikum.

## 7.3 Dasar Teori

### 7.3.1 Metodologi Troubleshooting Jaringan

Troubleshooting jaringan yang baik mengikuti pendekatan berlapis (layer-by-layer), umumnya mengacu pada model OSI, dimulai dari lapisan terbawah:

1. **Physical Layer**: Periksa kabel, indikator koneksi (hijau/merah), status interface fisik.
2. **Data Link Layer**: Periksa status Switch, VLAN, MAC Address Table.
3. **Network Layer**: Periksa alamat IP, subnet mask, default gateway, tabel routing.
4. **Aplikasi/Layanan**: Periksa layanan seperti DHCP, ACL, dan aplikasi di level atas.

### 7.3.2 Perintah-Perintah Verifikasi Utama

| Perintah | Fungsi |
|---|---|
| `ping [ip tujuan]` | Menguji konektivitas dasar antar-perangkat dengan mengirim paket ICMP Echo Request dan menunggu Echo Reply |
| `show ip interface brief` | Menampilkan ringkasan status seluruh interface beserta alamat IP-nya |
| `show running-config` | Menampilkan seluruh konfigurasi yang sedang aktif berjalan pada perangkat |
| `show access-list` | Menampilkan seluruh ACL yang telah dikonfigurasi beserta statistik paket yang cocok |
| `show ip dhcp binding` | Menampilkan daftar IP yang telah disewakan oleh DHCP Server |
| `tracert [ip tujuan]` (pada PC) | Menampilkan jalur (hop) yang dilalui paket data menuju tujuan |

## 7.4 Kompetensi

- Melakukan pengujian konektivitas menyeluruh secara sistematis.
- Menginterpretasikan hasil output berbagai perintah verifikasi Cisco IOS.
- Melakukan troubleshooting terstruktur berdasarkan model layer jaringan.

## 7.5 Alat dan Bahan

1. File `PT_CahayaNusantara_Jaringan.pkt` hasil BAB 6 (jaringan lengkap dengan seluruh konfigurasi).
2. Lembar Checklist Praktikum (tersedia pada bagian akhir modul).

## 7.6 Topologi

Topologi final yang telah lengkap dari BAB 3 hingga BAB 6, siap untuk diuji secara menyeluruh.

## 7.7 Diagram

```
[Gambar 7.1 Diagram Alur Troubleshooting Berlapis: Physical -> Data Link -> Network -> Aplikasi/Layanan]
```

## 7.8 Langkah Praktikum

### STEP 1
Klik pada mode **Realtime** (pastikan berada pada mode ini, bukan Simulation) di pojok kanan bawah aplikasi.

**Penjelasan:**
Mode Realtime memungkinkan pengujian berjalan seperti kondisi nyata (real-time), berbeda dengan mode Simulation yang menampilkan pergerakan paket data secara manual langkah demi langkah — cocok digunakan untuk pengujian akhir yang cepat dan menyeluruh.

### STEP 2
Buka **Command Prompt** pada PC0 melalui tab Desktop, lalu ketik:
```
ping 192.168.10.1
```

**Penjelasan:**
Pengujian pertama adalah memastikan PC0 dapat menjangkau **default gateway**-nya (Router0), sebagai langkah paling dasar sebelum menguji konektivitas yang lebih jauh. Jika langkah ini gagal, seluruh pengujian selanjutnya dipastikan akan gagal juga.

### STEP 3
Pada Command Prompt PC0 yang sama, ketik:
```
ping 192.168.10.10
```

**Penjelasan:**
Menguji konektivitas PC0 menuju Server0. Hasil yang diharapkan adalah **Reply** (berhasil), karena PC0 berada dalam jaringan internal (LAN) yang tidak terkena dampak ACL yang hanya diterapkan pada interface WAN (Gi0/1).

### STEP 4
Ketik:
```
ping 192.168.10.11
```

**Penjelasan:**
Menguji konektivitas PC0 menuju Printer0, memastikan seluruh PC karyawan dapat mengakses printer jaringan sesuai kebutuhan studi kasus.

### STEP 5
Ulangi STEP 2–4 pada **PC1, PC2, dan PC3** untuk memastikan konsistensi hasil pada seluruh PC karyawan.

**Penjelasan:**
Pengujian pada seluruh PC diperlukan untuk memastikan tidak ada PC yang mengalami masalah individual, misalnya akibat kesalahan pengkabelan yang hanya terjadi pada satu unit tertentu.

### STEP 6
Buka kembali CLI Router0, ketik:
```
show ip interface brief
```

**Penjelasan:**
Verifikasi ulang bahwa seluruh interface (Gi0/0 dan Gi0/1) tetap dalam status **up/up** setelah seluruh konfigurasi lengkap diterapkan.

### STEP 7
Ketik:
```
show running-config
```

**Penjelasan:**
Meninjau kembali keseluruhan konfigurasi akhir Router0 sebagai bentuk dokumentasi dan audit konfigurasi, memastikan seluruh baris konfigurasi hostname, interface, DHCP pool, dan access-list telah tersimpan dengan benar.

### STEP 8
Ketik:
```
show access-list
```

**Penjelasan:**
Memastikan ACL 100 masih terpasang dengan benar, dan meninjau counter/statistik jumlah paket yang telah cocok dengan aturan `deny` (menandakan ACL benar-benar aktif memproses lalu lintas).

### STEP 9
Simulasikan pengujian dari sisi luar jaringan (WAN) dengan menambahkan sementara satu unit PC baru (misalnya PC-Test) yang dihubungkan langsung ke interface GigabitEthernet0/1 Router0 dengan IP statis pada rentang 200.100.10.0/24 (misalnya 200.100.10.2), lalu lakukan ping menuju Server0:
```
ping 192.168.10.10
```

**Penjelasan:**
Pengujian ini adalah pembuktian akhir bahwa kebijakan ACL bekerja sesuai rancangan pada BAB 6 — hasil yang diharapkan adalah **Request timed out**, karena ping dari jaringan 200.100.10.0/24 menuju Server0 telah diblokir oleh ACL 100.

### STEP 10
Simpan seluruh hasil pengujian (dapat berupa screenshot dari setiap output CLI) sebagai bagian dari laporan akhir praktikum, lalu simpan file final dengan **Ctrl+S**.

**Penjelasan:**
Dokumentasi hasil pengujian merupakan bagian penting dari pekerjaan seorang Network Engineer profesional, digunakan sebagai bukti bahwa jaringan telah diuji dan berfungsi sesuai spesifikasi sebelum diserahkan kepada klien/pengguna (dalam hal ini, PT Cahaya Nusantara Teknologi).

## 7.9 Penjelasan

BAB 7 telah menyelesaikan siklus penuh pembangunan jaringan perusahaan — mulai dari perencanaan (BAB 2), implementasi fisik (BAB 3), konfigurasi dasar (BAB 4), pengalamatan IP (BAB 5), keamanan (BAB 6), hingga pengujian menyeluruh (BAB 7). Seluruh hasil pengujian pada bab ini menjadi bukti keberhasilan (proof of concept) bahwa rancangan jaringan pada BAB 2 telah berhasil diimplementasikan dengan benar.

## 7.10 Verifikasi

Checklist verifikasi akhir:

- [ ] Seluruh PC (PC0–PC3) berhasil mendapatkan IP dari DHCP.
- [ ] Seluruh PC berhasil ping ke Router0 (gateway).
- [ ] Seluruh PC berhasil ping ke Server0 dan Printer0.
- [ ] Interface Gi0/0 dan Gi0/1 pada Router0 berstatus up/up.
- [ ] ACL 100 berhasil memblokir ping dari jaringan luar (200.100.10.0/24) menuju Server0.
- [ ] Ping dari jaringan LAN internal ke Server0 tetap berhasil (tidak terdampak ACL).
- [ ] `show running-config` menampilkan seluruh konfigurasi sesuai rancangan.

## 7.11 Troubleshooting

| Masalah | Kemungkinan Layer Bermasalah | Solusi |
|---|---|---|
| Ping gagal total ke semua arah | Physical Layer — kabel tidak terhubung dengan baik | Periksa kembali seluruh kabel di BAB 3, pastikan indikator hijau |
| PC dapat IP namun tidak bisa ping ke Server | Network Layer — kesalahan gateway atau subnet | Periksa ulang IP Addressing Plan dan konfigurasi interface Router |
| ACL tidak berfungsi sesuai harapan | Aplikasi/Layanan — kesalahan urutan atau arah ACL | Tinjau ulang BAB 6, periksa `show access-list` dan `ip access-group` |
| DHCP tidak membagikan IP | Aplikasi/Layanan — DHCP Pool tidak aktif atau excluded-address salah | Tinjau ulang BAB 5, pastikan `ip dhcp pool` terkonfigurasi dan interface Gi0/0 aktif |

## 7.12 Latihan

1. Lakukan pengujian tambahan menggunakan perintah `tracert 192.168.10.10` dari PC0, jelaskan hasil yang muncul dan artinya.
2. Buatlah laporan singkat (maksimal 1 halaman) berisi ringkasan seluruh hasil pengujian yang telah dilakukan pada BAB 7.

## 7.13 Evaluasi

Instruktur menilai kelengkapan checklist verifikasi pada sub-bab 7.10, serta menilai laporan pengujian yang dibuat peserta menggunakan rubrik penilaian pada bagian akhir modul.

## 7.14 Kesimpulan

BAB 7 menandai selesainya seluruh rangkaian praktikum "Membangun Jaringan Perusahaan Menggunakan Cisco Packet Tracer". Peserta telah berhasil merancang, membangun, mengkonfigurasi, mengamankan, dan menguji sebuah jaringan perusahaan skala kecil-menengah secara menyeluruh menggunakan simulasi Cisco Packet Tracer, tanpa memerlukan perangkat keras fisik maupun MikroTik.

> **Tips:** Biasakan selalu melakukan pengujian dari lapisan (layer) terbawah ke atas (Physical → Data Link → Network → Aplikasi) agar troubleshooting lebih sistematis dan tidak membuang waktu memeriksa hal yang salah.

> **Kesalahan Umum Siswa:** Langsung menyalahkan konfigurasi ACL/DHCP ketika terjadi masalah, padahal penyebabnya adalah kabel yang belum terhubung dengan benar sejak BAB 3.
> **Solusi:** Selalu mulai troubleshooting dari pemeriksaan fisik (kabel dan indikator koneksi) sebelum memeriksa konfigurasi logis yang lebih kompleks.

---
---

# EVALUASI AKHIR MODUL

## A. Soal Pilihan Ganda (20 Soal)

1. Cisco Packet Tracer adalah perangkat lunak yang digunakan untuk...
 a. Mengedit video jaringan
 b. Simulasi jaringan komputer
 c. Membuat aplikasi mobile
 d. Mengelola basis data

2. Perangkat yang berfungsi menghubungkan beberapa jaringan berbeda adalah...
 a. Switch
 b. Router
 c. Printer
 d. Hub

3. Perangkat yang menghubungkan banyak PC dalam satu jaringan lokal adalah...
 a. Router
 b. Switch
 c. Modem
 d. Server

4. Jenis kabel yang digunakan untuk menghubungkan Router ke Switch adalah...
 a. Cross-over
 b. Straight-through
 c. Console
 d. Fiber only

5. Perintah untuk masuk ke Privileged EXEC Mode adalah...
 a. configure terminal
 b. enable
 c. exit
 d. interface

6. Perintah `configure terminal` digunakan untuk...
 a. Keluar dari mode konfigurasi
 b. Masuk ke Global Configuration Mode
 c. Menyimpan konfigurasi
 d. Menghapus konfigurasi

7. Fungsi perintah `no shutdown` pada interface adalah...
 a. Menonaktifkan interface
 b. Mengaktifkan interface secara administratif
 c. Menghapus IP address
 d. Mengganti hostname

8. Alamat IP yang tidak berubah dan dikonfigurasi manual disebut...
 a. DHCP
 b. Dynamic IP
 c. Static IP
 d. APIPA

9. Layanan yang memberikan IP secara otomatis kepada client disebut...
 a. DNS
 b. DHCP
 c. FTP
 d. HTTP

10. Perintah untuk membuat DHCP Pool pada Router Cisco adalah...
 a. ip dhcp pool [nama]
 b. dhcp create [nama]
 c. ip pool dhcp [nama]
 d. create dhcp [nama]

11. Perintah `ip dhcp excluded-address` berfungsi untuk...
 a. Menambahkan rentang IP DHCP
 b. Mengecualikan IP tertentu agar tidak dibagikan DHCP
 c. Menghapus DHCP Pool
 d. Mengaktifkan DHCP

12. ACL yang hanya dapat menyaring berdasarkan alamat IP sumber disebut...
 a. Extended ACL
 b. Standard ACL
 c. Dynamic ACL
 d. Reflexive ACL

13. ACL yang dapat menyaring berdasarkan IP sumber, tujuan, dan protokol disebut...
 a. Standard ACL
 b. Named ACL
 c. Extended ACL
 d. Basic ACL

14. Nomor access-list 1–99 digunakan untuk...
 a. Extended ACL
 b. Standard ACL
 c. Named ACL
 d. VLAN ACL

15. Kata kunci `host` dalam ACL digunakan untuk...
 a. Mewakili semua alamat IP
 b. Menentukan satu alamat IP spesifik
 c. Menentukan subnet tertentu
 d. Menghapus ACL

16. Kata kunci `any` dalam ACL digunakan untuk...
 a. Menentukan satu IP spesifik
 b. Mewakili seluruh alamat IP
 c. Memblokir semua akses
 d. Mengizinkan hanya subnet lokal

17. Perintah `ip access-group 100 in` digunakan untuk...
 a. Membuat ACL baru
 b. Menerapkan ACL pada arah masuk interface
 c. Menghapus ACL
 d. Melihat isi ACL

18. Perintah untuk melihat status seluruh interface Router adalah...
 a. show running-config
 b. show ip interface brief
 c. show access-list
 d. show ip dhcp binding

19. Perintah untuk melihat daftar IP yang telah disewakan oleh DHCP Server adalah...
 a. show ip dhcp binding
 b. show running-config
 c. show interfaces
 d. show version

20. Aturan tersembunyi di akhir setiap ACL yang menolak seluruh lalu lintas yang tidak cocok disebut...
 a. explicit permit
 b. implicit deny
 c. default allow
 d. auto block

**Kunci Jawaban:** 1-b, 2-b, 3-b, 4-b, 5-b, 6-b, 7-b, 8-c, 9-b, 10-a, 11-b, 12-b, 13-c, 14-b, 15-b, 16-b, 17-b, 18-b, 19-a, 20-b

## B. Soal Essay (10 Soal)

1. Jelaskan perbedaan fungsi Router dan Switch dalam sebuah jaringan perusahaan!
2. Jelaskan proses DORA pada mekanisme kerja DHCP!
3. Mengapa Server dan Printer sebaiknya menggunakan Static IP, bukan DHCP? Jelaskan dengan alasan teknis!
4. Jelaskan perbedaan Standard ACL dan Extended ACL beserta contoh kasus penggunaannya masing-masing!
5. Jelaskan fungsi dari perintah berikut secara berurutan: `enable`, `configure terminal`, `interface gi0/0`, `ip address`, `no shutdown`, `exit`!
6. Jelaskan apa yang dimaksud dengan implicit deny pada ACL, dan mengapa hal ini penting untuk dipahami administrator jaringan!
7. Jelaskan perbedaan kabel Straight-through dan Cross-over beserta contoh penggunaannya!
8. Jelaskan langkah-langkah troubleshooting sistematis apabila PC tidak dapat melakukan ping ke Server dalam jaringan yang sama!
9. Jelaskan mengapa perencanaan topologi dan IP Addressing Plan penting dilakukan sebelum konfigurasi teknis dimulai!
10. Jelaskan fungsi dari perintah `show running-config`, `show ip interface brief`, dan `show access-list` masing-masing!

## C. Studi Kasus (5 Kasus)

**Kasus 1:**
Sebuah perusahaan baru bernama PT Sinar Abadi ingin membangun jaringan dengan 6 PC, 1 Server, dan 1 Printer menggunakan 1 Router dan 1 Switch. Buatlah rancangan IP Addressing Plan lengkap (mengikuti format tabel pada BAB 2) untuk kebutuhan tersebut.

**Kasus 2:**
Setelah konfigurasi DHCP selesai, ternyata PC karyawan mendapatkan alamat IP 169.254.x.x. Jelaskan analisis Anda mengenai penyebab masalah ini dan langkah-langkah troubleshooting yang harus dilakukan.

**Kasus 3:**
Manajemen PT Cahaya Nusantara Teknologi meminta agar seluruh PC dari jaringan luar (WAN) tidak dapat mengakses Printer0 sama sekali (baik ping maupun protokol lain), namun PC internal tetap harus bisa mencetak dokumen seperti biasa. Buatlah konfigurasi ACL yang sesuai dengan kebutuhan ini.

**Kasus 4:**
Seorang siswa melaporkan bahwa setelah menerapkan ACL, seluruh PC di jaringan LAN internal juga tidak bisa lagi mengakses Server, padahal seharusnya hanya jaringan luar yang diblokir. Identifikasi kemungkinan kesalahan konfigurasi yang terjadi berdasarkan skenario ini beserta solusinya.

**Kasus 5:**
Perusahaan berencana menambahkan divisi baru dengan 10 PC tambahan yang memerlukan segmen jaringan terpisah dari divisi yang sudah ada, namun tetap dapat saling terhubung melalui Router yang sama. Jelaskan secara konseptual perubahan apa saja yang perlu dilakukan pada topologi, IP Addressing Plan, dan konfigurasi Router (petunjuk: kaitkan dengan konsep sub-interface/VLAN sebagai pengembangan lanjutan, tanpa perlu menuliskan konfigurasi CLI detail).

## D. Rubrik Penilaian Praktikum

| Aspek Penilaian | Bobot | Skor 4 (Sangat Baik) | Skor 3 (Baik) | Skor 2 (Cukup) | Skor 1 (Kurang) |
|---|---|---|---|---|---|
| Perencanaan Topologi & IP Addressing | 15% | Rancangan lengkap, sistematis, dan tepat | Rancangan lengkap namun kurang sistematis | Rancangan kurang lengkap | Tidak membuat rancangan |
| Instalasi Perangkat & Pengkabelan | 15% | Seluruh perangkat & kabel benar, indikator hijau semua | Sebagian kecil kabel salah namun sudah diperbaiki | Beberapa kabel salah dan belum diperbaiki | Banyak kesalahan pengkabelan |
| Konfigurasi Dasar Router/Switch | 15% | Seluruh konfigurasi benar dan interface up/up | Konfigurasi benar dengan sedikit kesalahan minor | Konfigurasi sebagian benar | Konfigurasi banyak kesalahan |
| Konfigurasi DHCP & Static IP | 15% | Seluruh PC dapat IP otomatis, Server/Printer statis benar | Sebagian besar berhasil dengan sedikit kendala | Sebagian kecil berhasil | Konfigurasi gagal total |
| Konfigurasi ACL/Firewall | 20% | ACL berfungsi tepat sesuai kebijakan keamanan | ACL berfungsi namun kurang presisi | ACL dibuat namun tidak berfungsi sesuai kebijakan | Tidak membuat ACL |
| Pengujian & Troubleshooting | 10% | Pengujian lengkap dan dianalisis dengan tepat | Pengujian lengkap namun analisis kurang mendalam | Pengujian sebagian dilakukan | Tidak melakukan pengujian |
| Dokumentasi & Laporan | 10% | Laporan lengkap, rapi, dan sistematis | Laporan lengkap namun kurang rapi | Laporan kurang lengkap | Tidak membuat laporan |

**Total Skor = Σ (Skor Aspek × Bobot)**, dikonversi ke skala 100.

## E. Checklist Praktikum

Gunakan checklist berikut untuk memastikan seluruh tahapan praktikum telah dikerjakan:

- [ ] BAB 1 — Mengenal antarmuka Cisco Packet Tracer
- [ ] BAB 2 — Membuat rancangan topologi dan IP Addressing Plan
- [ ] BAB 3 — Menambahkan seluruh perangkat (Router, Switch, 4 PC, Server, Printer)
- [ ] BAB 3 — Menghubungkan seluruh perangkat dengan kabel yang benar (indikator hijau)
- [ ] BAB 4 — Mengkonfigurasi hostname Router dan Switch
- [ ] BAB 4 — Mengaktifkan dan memberi IP pada interface Gi0/0 dan Gi0/1 Router
- [ ] BAB 5 — Mengkonfigurasi DHCP Pool pada Router
- [ ] BAB 5 — Mengkonfigurasi Static IP pada Server dan Printer
- [ ] BAB 5 — Memverifikasi seluruh PC mendapatkan IP otomatis
- [ ] BAB 6 — Mengkonfigurasi Extended ACL sesuai kebijakan keamanan
- [ ] BAB 6 — Menerapkan ACL pada interface dan arah yang benar
- [ ] BAB 7 — Melakukan pengujian ping menyeluruh
- [ ] BAB 7 — Melakukan verifikasi menggunakan show command
- [ ] BAB 7 — Menyusun laporan akhir praktikum
- [ ] File `.pkt` final tersimpan dengan baik

## F. Lembar Observasi Siswa

| No | Aspek yang Diamati | Ya | Tidak | Catatan |
|---|---|---|---|---|
| 1 | Siswa mampu membuka dan mengoperasikan Cisco Packet Tracer secara mandiri | | | |
| 2 | Siswa menunjukkan pemahaman terhadap fungsi Router, Switch, PC, Server, Printer | | | |
| 3 | Siswa mampu memilih jenis kabel dengan tepat | | | |
| 4 | Siswa mampu mengetikkan perintah CLI dasar tanpa banyak kesalahan | | | |
| 5 | Siswa mampu menjelaskan alasan/fungsi tiap perintah yang diketik (bukan sekadar menghafal) | | | |
| 6 | Siswa mampu mengkonfigurasi DHCP dan Static IP dengan benar | | | |
| 7 | Siswa mampu menjelaskan konsep ACL dan menerapkannya dengan tepat | | | |
| 8 | Siswa mampu melakukan troubleshooting mandiri saat menemui kendala | | | |
| 9 | Siswa aktif bertanya dan berdiskusi selama praktikum | | | |
| 10 | Siswa menyelesaikan seluruh tahapan praktikum tepat waktu | | | |

**Nama Siswa:** ______________________ **Kelas:** ______________ **Tanggal:** ______________

## G. Lembar Penilaian Guru/Instruktur

| Komponen Penilaian | Nilai (0–100) | Bobot | Nilai Akhir |
|---|---|---|---|
| Nilai Pengetahuan (Pilihan Ganda + Essay) | | 30% | |
| Nilai Keterampilan (Hasil Praktikum sesuai Rubrik Bagian D) | | 50% | |
| Nilai Sikap (Lembar Observasi Bagian F) | | 20% | |
| **Nilai Akhir Total** | | **100%** | |

**Predikat:**
- 90–100 : Sangat Kompeten
- 80–89 : Kompeten
- 70–79 : Cukup Kompeten
- < 70 : Belum Kompeten (perlu remedial)

**Catatan Instruktur:**

_______________________________________________________________
_______________________________________________________________
_______________________________________________________________

**Nama Instruktur:** ______________________ **Tanda Tangan:** ______________________ **Tanggal:** ______________

---
---

## PENUTUP

Modul "Membangun Jaringan Perusahaan Menggunakan Cisco Packet Tracer" ini telah menuntun peserta dari titik nol pengetahuan Cisco Packet Tracer hingga mampu merancang, membangun, mengkonfigurasi, mengamankan, dan menguji sebuah jaringan perusahaan skala kecil-menengah secara mandiri. Seluruh kompetensi ini merupakan fondasi penting bagi peserta yang ingin melanjutkan pembelajaran ke jenjang sertifikasi Cisco seperti **CCNA (Cisco Certified Network Associate)** di masa mendatang.

Selamat telah menyelesaikan modul ini. Teruslah berlatih dan bereksperimen dengan topologi yang lebih kompleks menggunakan Cisco Packet Tracer!

---

*Modul ini disusun untuk keperluan pembelajaran Jaringan Komputer berbasis simulasi Cisco Packet Tracer, tanpa memerlukan MikroTik maupun perangkat keras fisik.*
