<div align="center">

# 📱 IoneBrowser
### *(dibaca: "IwanBrowser")*

**Aplikasi browser ujian terkunci (Lockdown Exam Browser) yang simpel dan aman untuk ujian CBT di HP Android siswa.**

<p>
  <a href="https://github.com/bayuf/ionebrowser-release/releases"><b>⬇️ Unduh APK</b></a> •
  <a href="#-syarat-hp-cek-sebelum-ujian">Syarat HP</a> •
  <a href="#-cara-pasang-di-hp">Cara Pasang</a> •
  <a href="#-panduan-untuk-siswa">Panduan Siswa</a> •
  <a href="#-panduan-pengawas--admin">Pengawas & Admin</a> •
  <a href="#-pertanyaan-yang-sering-muncul-faq">FAQ</a>
</p>

</div>

---

## 👋 Apa itu IoneBrowser?

**IoneBrowser** adalah aplikasi pendamping untuk ujian berbasis komputer/HP (**CBT**) di sekolah. Dengan aplikasi ini, kamu bisa mengerjakan ujian langsung dari HP Android milikmu sendiri (**BYOD**), tanpa perlu akun Google, tanpa Play Store, dan cukup terhubung ke WiFi jaringan lokal sekolah.

Selama ujian berlangsung, IoneBrowser akan **mengunci tampilan layar** hanya pada halaman ujian dari awal sampai sesi selesai, sehingga ujian berjalan lebih fokus, tertib, dan adil.

### 🔄 Alur Singkat Cara Kerjanya

1. **Admin** membuat pengaturan ujian (alamat server, nama sekolah, & nama kegiatan) dalam bentuk **Kode QR** resmi.
2. **Siswa** memindai (*scan*) Kode QR tersebut di aplikasi IoneBrowser.
3. **Siswa memulai ujian** — layar otomatis terkunci di halaman ujian dengan penjaga aktif di latar belakang.
4. **Jika mencoba keluar atau pindah aplikasi**, sistem akan mencatat pelanggaran dan layar bisa tertahan sampai **Pengawas** membukanya.
5. **Sesi ujian berakhir** hanya setelah **Pengawas** memasukkan **Kode Pengawas** di HP siswa.

---

## 📋 Syarat HP (Cek Sebelum Ujian!)

> [!TIP]
> **Ringkasan cepat untuk siswa:** HP Android minimal versi **6.0**, punya **kamera belakang** dan **WiFi**. Biar ujian makin lancar, disarankan **RAM minimal 2 GB** dan **Android 8 ke atas**.

| Kategori | Detail Spesifikasi |
| :--- | :--- |
| ✅ **Wajib Ada** | • **Android 6.0 (API 23)** atau lebih baru<br>• **Kamera belakang** (mendukung Camera2) untuk memindai Kode QR<br>• **WiFi** untuk terhubung ke jaringan server sekolah<br>• **Layar sentuh** berfungsi normal<br>• Ruang penyimpanan kosong sekitar **50 MB** |
| 🌟 **Disarankan (Biar Lancar)** | • **RAM 2 GB** atau lebih<br>• **Android 8 ke atas** *(di Android 6 & 7, tampilan soal kadang kurang rapi karena WebView bawaan sudah lama)*<br>• Kamera dengan **autofocus** agar QR cepat terbaca<br>• **Baterai penuh & sehat** *(layar akan menyala terus selama ujian)*<br>• Fitur **sematan layar (*screen pinning*)** aktif di pengaturan HP |
| ❌ **Tidak Dibutuhkan** | • Akun Google & Google Play Store *(install langsung pakai file APK)*<br>• Kartu SIM & kuota internet *(cukup pakai WiFi lokal sekolah)*<br>• NFC, Bluetooth, atau sensor khusus lainnya |

---

## ⬇️ Cara Pasang di HP

Ikuti langkah mudah berikut untuk memasang IoneBrowser di HP Android kamu:

1. **Unduh file APK resmi** versi terbaru dari halaman **[Releases GitHub](https://github.com/bayuf/ionebrowser-release/releases)**.
2. **Buka file APK** yang sudah selesai diunduh.
3. Jika muncul permintaan izin *"Pasang aplikasi tidak dikenal"* (*Install unknown apps*), pilih **Izinkan / Allow**.
4. Tunggu proses pemasangan selesai, lalu buka aplikasi **IoneBrowser**.

> [!NOTE]
> **Muncul peringatan "Aplikasi Berbahaya" atau Play Protect?**
> Tenang, itu **wajar**! Peringatan tersebut muncul karena IoneBrowser dipasang langsung dari file APK (di luar Play Store) dan memiliki fitur pengunci layar ujian. Pastikan kamu **selalu mengunduh APK hanya dari halaman Releases resmi di repositori ini**.

### 🔐 Izin Aplikasi Saat Pertama Kali Dibuka

Saat pertama kali dibuka, aplikasi akan meminta 3 izin berikut:

| Izin | Untuk Apa? |
| :--- | :--- |
| 📷 **Kamera** | **Wajib diberikan.** Dipakai untuk memindai (*scan*) Kode QR pengaturan ujian dari pengawas. |
| 📍 **Lokasi** | **Bukan untuk melacak posisimu!** Android mewajibkan izin ini agar aplikasi bisa mengenali dan mengelola koneksi WiFi. |
| 🔔 **Notifikasi** | *(Khusus Android 13 ke atas)* Untuk menampilkan pemberitahuan dari layanan penjaga ujian. |

---

## 🎓 Panduan untuk Siswa

Ikuti langkah-langkah ini agar ujianmu berjalan lancar tanpa kendala:

1. **Siapkan HP sebelum masuk ruang ujian** — pastikan baterai penuh dan terhubung ke WiFi ujian sekolah.
2. **Buka IoneBrowser** dan pastikan izin kamera sudah aktif.
3. **Scan Kode QR** yang ditampilkan oleh pengawas di layar persiapan. Jika QR sah, pengaturan ujian akan langsung tersimpan.
4. **Tekan tombol Mulai Ujian.** Layar HP kamu akan otomatis terkunci di halaman soal ujian.
5. **Kenali bar status di bagian atas layar** selama ujian berlangsung:
   - 🕒 **Jam berjalan**
   - 🟢 **Status ujian**
   - 🔋 **Indikator baterai**
   - 📶 **Tombol WiFi**
6. **Perlu ganti jaringan WiFi di tengah ujian?** Minta izin pengawas terlebih dahulu, lalu tekan **tombol WiFi** di bagian atas layar untuk membuka panel WiFi HP, pilih jaringan yang benar, dan kembali ke soal.
7. **Selesai mengerjakan?** **Serahkan HP ke pengawas** untuk mengakhiri sesi ujian. Kamu tidak bisa keluar dari aplikasi sendiri.

> [!WARNING]
> **Jangan keluar dari aplikasi atau berpindah ke aplikasi lain selama ujian!**
> Percobaan keluar akan dicatat sebagai **pelanggaran**. Layar HP bisa langsung terkunci di **gerbang pelanggaran** dan tidak bisa dipakai lagi sampai pengawas memeriksa serta membukanya dengan Kode Pengawas.

---

## 🛡️ Panduan Pengawas & Admin

<details>
<summary><b>👨‍🏫 Panduan untuk Pengawas Ujian (Klik untuk membuka)</b></summary>
<br>

Pengawas memegang dua hal penting: **Kode QR Konfigurasi** dan **Kode Pengawas**.

1. **Tahap Persiapan**
   - Tampilkan **Kode QR Konfigurasi** agar seluruh siswa dapat memindainya sebelum ujian dimulai.
2. **Selama Ujian Berlangsung**
   - **Ganti WiFi:** Jika siswa mengalami kendala jaringan, izinkan siswa menekan tombol **WiFi** di strip atas layar ujian untuk memilih jaringan yang benar.
   - **Gerbang Pelanggaran:** Jika layar siswa tertahan karena terdeteksi keluar/pindah aplikasi, periksa kejadiannya terlebih dahulu. Masukkan **Kode Pengawas** jika siswa diizinkan melanjutkan ujian.
   - **Kendala Teknis:** Jika aplikasi tertutup paksa atau HP bermasalah dan tidak bisa diatasi di tempat, segera hubungi **Petugas IT / Admin**.
3. **Mengakhiri Sesi Ujian**
   - Masukkan **Kode Pengawas** di HP siswa yang sudah selesai agar siswa dapat keluar dari sesi ujian secara sah.

> [!IMPORTANT]
> **Jaga kerahasiaan Kode Pengawas!** Kode ini adalah kunci untuk keluar dari ujian dan membuka gerbang pelanggaran. Jangan pernah membagikannya kepada siswa.

</details>

<details>
<summary><b>💻 Panduan untuk Admin / Petugas IT (Klik untuk membuka)</b></summary>
<br>

#### 1. Penyiapan Awal di HP Admin *(Cukup Sekali Saja)*
1. Buka menu **Pembuat QR** di HP khusus Admin.
2. Buat **PIN Admin** saat pertama kali dibuka. PIN ini mengunci Pembuat QR di HP tersebut, tidak pernah keluar dari HP Admin, dan tidak ikut masuk ke dalam Kode QR.
3. Bersamaan dengan itu, aplikasi otomatis membuat **pasangan kunci digital Admin** yang tersimpan aman di *Android Keystore* HP Admin untuk menandatangani setiap Kode QR.

> [!CAUTION]
> **Jaga HP Admin dan ingat PIN Admin baik-baik.** PIN Admin tidak memiliki fitur pemulihan. Jika HP Admin hilang atau direset, seluruh kunci berubah dan HP siswa yang sudah menerima konfigurasi lama harus direset dulu sebelum bisa menerima QR baru.

#### 2. Membuat & Mengganti Konfigurasi Ujian
1. Buka **Pembuat QR** menggunakan PIN Admin.
2. Masukkan **alamat server ujian** serta identitas sesi (**nama sekolah** dan **nama kegiatan**).
3. **Sangat disarankan** menetapkan **Kode Pengawas khusus** di dalam konfigurasi agar tidak menggunakan kode bawaan.
4. Bagikan atau tampilkan **Kode QR** yang dihasilkan kepada pengawas dan siswa.

#### 3. Menu Admin Tersembunyi & Reset Aplikasi
- **Cara membuka menu admin:** Pada layar persiapan di HP yang **belum dikonfigurasi**, lakukan gestur rahasia dengan **menyeret ke bawah di tepi atas daftar lalu tahan**. *(Di HP siswa yang sudah terkonfigurasi, gestur ini otomatis nonaktif demi keamanan).*
- **Reset Aplikasi:** Tersedia di Halaman Admin dengan konfirmasi dua tahap untuk menghapus kunci admin dan seluruh data aplikasi. Fitur ini ditolak jika ujian sedang aktif. **Jangan lakukan reset di HP Admin utama** jika kunci masih dipakai oleh perangkat siswa.
- **Log Pelanggaran:** Tersimpan secara lokal di masing-masing HP siswa dan hanya bertahan selama satu kegiatan (hilang jika aplikasi dihapus).

</details>

---

## ❓ Pertanyaan yang Sering Muncul (FAQ)

<details>
<summary><b>1. Apakah IoneBrowser butuh kuota internet?</b></summary>
<br>
Tidak butuh. Aplikasi cukup terhubung ke server ujian yang biasanya berada di jaringan WiFi lokal sekolah.
</details>

<details>
<summary><b>2. Kenapa muncul peringatan berbahaya saat meng-install APK?</b></summary>
<br>
Karena aplikasi dipasang langsung dari file APK (bukan dari Google Play Store) dan punya fitur pengunci layar serta penjaga latar belakang. Ini normal untuk aplikasi ujian sejenis. Pastikan selalu mengunduh dari halaman Releases resmi di GitHub ini.
</details>

<details>
<summary><b>3. Kenapa aplikasi minta izin Lokasi? Apakah lokasi siswa dilacak?</b></summary>
<br>
Tidak sama sekali. Sistem operasi Android mengaitkan pengelolaan dan pembacaan informasi jaringan WiFi dengan izin Lokasi. Jadi izin ini murni dipakai untuk keperluan jaringan WiFi, bukan untuk melacak keberadaanmu.
</details>

<details>
<summary><b>4. Kenapa Kode QR ditolak saat di-scan?</b></summary>
<br>
Ada tiga kemungkinan:
- Kode QR tidak dibuat oleh kunci Admin resmi yang dikenali aplikasi.
- Gambar Kode QR rusak, buram, atau terpotong.
- HP kamu masih menyimpan kunci Admin lama dari kegiatan sebelumnya. Jika ini terjadi, minta Admin/Petugas IT untuk mereset aplikasi terlebih dahulu.
</details>

<details>
<summary><b>5. Kamera HP tidak bisa membaca Kode QR, harus bagaimana?</b></summary>
<br>
Pastikan izin kamera sudah diberikan, ruangan cukup terang, dan gambar QR tampil utuh. Jika kamera HP belum memiliki fitur <i>autofocus</i>, gerakkan HP maju dan mundur secara perlahan sampai QR terbaca.
</details>

<details>
<summary><b>6. Bagaimana kalau tidak sengaja keluar dari aplikasi di tengah ujian?</b></summary>
<br>
Kejadian tersebut akan tercatat sebagai pelanggaran dan layar bisa tertahan di gerbang pelanggaran. Segera lapor ke pengawas agar pengawas bisa memeriksa dan memasukkan Kode Pengawas (atau memanggil petugas IT jika diperlukan).
</details>

<details>
<summary><b>7. Apakah aplikasi boleh dihapus setelah ujian selesai?</b></summary>
<br>
<b>Boleh!</b> Memang seperti itulah cara kerjanya—penyiapan bisa diulang kembali di kegiatan ujian berikutnya. Namun, <b>dilarang keras menghapus aplikasi di tengah ujian</b> karena sesi kamu akan terputus dan itu termasuk pelanggaran berat yang langsung terlihat oleh pengawas.
</details>

<details>
<summary><b>8. Kenapa tampilan soal di HP Android 6 atau 7 terlihat aneh/berantakan?</b></summary>
<br>
Komponen penampil halaman web (<i>WebView</i>) bawaan di HP Android lawas umumnya sudah terlalu tua untuk menampilkan halaman ujian modern. Solusinya, gunakan HP dengan Android 8 ke atas.
</details>

<details>
<summary><b>9. Apakah normal jika baterai HP cepat berkurang saat ujian?</b></summary>
<br>
Ya, normal. Selama ujian, layar HP menyala terus-menerus, halaman ujian aktif, dan layanan penjaga berjalan di latar belakang. Pastikan kamu mengisi baterai hingga penuh sebelum ujian dimulai.
</details>

<details>
<summary><b>10. Apakah ada versi untuk iPhone (iOS) atau Laptop?</b></summary>
<br>
Belum ada. Saat ini IoneBrowser hanya tersedia untuk perangkat <b>Android</b>.
</details>

<details>
<summary><b>11. Apakah bisa dipakai untuk server ujian CBT selain milik sekolah tertentu?</b></summary>
<br>
Bisa. Secara teknis, IoneBrowser akan membuka alamat server ujian apa pun yang diatur oleh Admin di dalam Kode QR konfigurasi.
</details>

<details>
<summary><b>12. Bagaimana jika Admin lupa PIN Admin?</b></summary>
<br>
PIN Admin hanya tersimpan di HP Admin dan tidak punya fitur lupa PIN / pemulihan. Jika lupa, Admin harus melakukan penyiapan ulang dari awal.
</details>

<details>
<summary><b>13. Bagaimana jika muncul peringatan "Aplikasi tidak diketahui telah diblokir"?</b></summary>
<br>
Peringatan ini muncul karena fitur <b>Pemblokir Otomatis</b> (Auto Blocker) pada perangkat aktif. Untuk mengatasinya, buka <b>Pengaturan > Keamanan dan privasi > Pemblokir Otomatis</b>, nonaktifkan sementara fitur tersebut, lalu ulangi proses instalasi aplikasi. Setelah aplikasi terpasang, fitur ini dapat diaktifkan kembali.
</details>
---

## ⚠️ Batasan Aplikasi yang Perlu Diketahui

Agar penggunaan berjalan realistis dan transparan, berikut beberapa batasan teknis dari IoneBrowser:

- **Bukan pengelola perangkat penuh (*Device Owner*):** Aplikasi tidak bisa melarang siswa mematikan paksa HP, mengaktifkan mode pesawat, atau menghapus aplikasi di luar sesi. Pengamanan ditegakkan melalui penguncian di dalam sesi dan deteksi pelanggaran.
- **Kekuatan penguncian tergantung merek/ROM HP:** Setiap merek HP (seperti Xiaomi, Oppo, Vivo, Infinix, dll.) memperlakukan *screen pinning* dan aplikasi latar belakang secara berbeda, sehingga tingkat keketatan penjagaan bisa sedikit bervariasi antar perangkat.
- **Tampilan mengikuti WebView bawaan HP:** Aplikasi tidak membawa mesin peramban sendiri, melainkan memakai WebView sistem di masing-masing HP.
- **Satu konfigurasi aktif:** Satu perangkat hanya menyimpan satu konfigurasi ujian dalam satu waktu. Berganti server atau kegiatan cukup memindai QR baru.
- **Kunci Admin terikat pada 1 HP Admin:** Jika HP Admin berganti atau rusak dan kunci baru dibuat, aplikasi di perangkat siswa yang pernah terkonfigurasi harus direset terlebih dahulu sebelum memindai QR dari kunci baru.
- **Log pelanggaran bersifat lokal & sementara:** Catatan pelanggaran hanya tersimpan di HP siswa, tidak dikirim ke server, dan akan hilang saat aplikasi dihapus.
- **Pendamping CBT, bukan server ujian:** IoneBrowser tidak menyimpan soal dan tidak mengoreksi nilai; seluruh data ujian tetap dikelola oleh server CBT sekolah.
- **Khusus Android & distribusi via APK:** Tidak tersedia untuk iOS/Desktop, dan peringatan Play Protect dapat muncul selama pemasangan dilakukan via *sideload* APK.

---

## ℹ️ Informasi Teknis & Kredit

| Keterangan | Detail |
| :--- | :--- |
| **Nama Aplikasi** | IoneBrowser *(dibaca: "IwanBrowser")* |
| **Package Name** | `com.byou.IoneBrowser` |
| **Versi Saat Ini** | [![GitHub release](https://img.shields.io/github/v/release/bayuf/ionebrowser-release?label=&style=flat-square)](https://github.com/bayuf/ionebrowser-release/releases)|
| **Platform** | Android (Minimal Android 6.0 / API 23) |
| **Repositori Resmi** | [github.com/bayuf/ionebrowser-release](https://github.com/bayuf/ionebrowser-release) |
| **Pengembang** | **Bayu Firmansyah** |
| **Lisensi** | [MIT License](LICENSE) |

---

<div align="center">

Dikembangkan dengan ❤️ oleh **Bayu Firmansyah** • Dirilis di bawah **Lisensi MIT**

</div>
