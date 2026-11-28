# IoneBrowser

[![GitHub release](https://img.shields.io/github/v/release/bayuf/ionebrowser-release?label=rilis&style=flat-square)](https://github.com/bayuf/ionebrowser-release/releases)
[![License: MIT](https://img.shields.io/badge/lisensi-MIT-blue?style=flat-square)](LICENSE)

Browser ujian terkunci (*lockdown exam browser*) untuk pelaksanaan CBT berbasis Android dengan perangkat milik siswa sendiri (BYOD).

[Unduh APK](https://github.com/bayuf/ionebrowser-release/releases) | [Spesifikasi Perangkat](#spesifikasi-perangkat) | [Pemasangan](#pemasangan) | [Panduan Penggunaan](#panduan-penggunaan) | [Batasan Teknis](#batasan-teknis) | [FAQ](#faq) | [Tech Stack](#tech-stack)

IoneBrowser mengunci layar ponsel Android pada halaman server ujian sekolah sejak sesi dimulai hingga pengawas membukanya kembali. Aplikasi berjalan lewat jaringan WiFi lokal sekolah dan dipasang langsung melalui berkas APK tanpa memerlukan akun Google maupun Play Store.

Alur kerja singkat:

1. Admin membuat konfigurasi ujian (alamat server, nama sekolah, nama kegiatan, dan kode pengawas) lalu membagikannya sebagai kode QR bertanda tangan digital.
2. Siswa memindai kode QR tersebut dari aplikasi IoneBrowser di ponsel masing-masing.
3. Saat ujian dimulai, layar terkunci pada halaman soal dan layanan penjaga aktif di latar belakang.
4. Percobaan keluar atau berpindah aplikasi dicatat di log lokal dan dapat menahan layar di gerbang pelanggaran hingga pengawas membukanya.
5. Sesi ujian berakhir setelah pengawas memasukkan kode pengawas di ponsel siswa.

## Spesifikasi Perangkat

| Kebutuhan | Keterangan |
| :--- | :--- |
| **Wajib** | Android 6.0 (API 23) atau lebih baru, kamera belakang (mendukung Camera2), koneksi WiFi, layar sentuh berfungsi normal, dan ruang penyimpanan kosong sekitar 50 MB. |
| **Disarankan** | Android 8.0 ke atas (WebView sistem pada Android 6 dan 7 sering merusak tata letak halaman ujian modern), RAM minimal 2 GB, kamera dengan autofocus, baterai penuh karena layar menyala terus selama sesi, serta fitur sematan layar (*screen pinning*) aktif. |
| **Tidak diperlukan** | Akun Google, Google Play Store, kartu SIM, paket data seluler (cukup WiFi lokal), NFC, maupun Bluetooth. |

## Pemasangan

1. Unduh berkas APK versi terbaru dari halaman [Releases GitHub](https://github.com/bayuf/ionebrowser-release/releases).
2. Buka berkas APK yang telah diunduh.
3. Saat Android meminta persetujuan pemasangan dari luar toko aplikasi (*Install unknown apps*), pilih **Izinkan**.
4. Selesaikan pemasangan dan buka IoneBrowser.

> [!NOTE]
> Peringatan Play Protect atau "Aplikasi berbahaya" wajar muncul karena berkas dipasang di luar Play Store dan memakai mekanisme penguncian layar. Pastikan berkas APK selalu diunduh dari halaman Releases resmi repositori ini. Jika pemasangan ditolak dengan pesan **"Aplikasi tidak diketahui telah diblokir"**, ikuti langkah penyelesaiannya di bagian [FAQ](#faq).

### Izin Aplikasi

Saat pertama kali dibuka, aplikasi meminta tiga izin berikut:

| Izin | Tujuan |
| :--- | :--- |
| **Kamera** | Wajib diaktifkan untuk memindai kode QR konfigurasi ujian. |
| **Lokasi** | Dibutuhkan oleh sistem Android agar aplikasi dapat membaca status dan mengelola koneksi WiFi. Aplikasi tidak mencatat atau melacak posisi GPS siswa. |
| **Notifikasi** | Khusus Android 13 ke atas, dipakai untuk menampilkan status layanan penjaga ujian yang berjalan di latar belakang. |

## Panduan Penggunaan

### Siswa

Pastikan baterai ponsel terisi penuh dan perangkat sudah terhubung ke WiFi ujian sekolah sebelum memasuki ruangan.

1. Buka IoneBrowser dan pastikan izin kamera sudah aktif.
2. Pindai kode QR yang ditampilkan pengawas. Jika tanda tangan QR sah, konfigurasi ujian langsung tersimpan.
3. Tekan **Mulai Ujian**. Layar akan terkunci pada halaman soal.
4. Selama sesi berlangsung, bar status di bagian atas layar menampilkan jam, status ujian, indikator baterai, dan tombol WiFi.
5. Jika perlu berpindah jaringan WiFi di tengah ujian, minta izin pengawas terlebih dahulu, tekan tombol WiFi di bar atas untuk memilih jaringan, lalu kembali ke halaman soal.
6. Setelah selesai mengerjakan, serahkan ponsel kepada pengawas untuk mengakhiri sesi. Siswa tidak dapat keluar dari aplikasi sendiri.

> [!WARNING]
> Jangan keluar dari aplikasi, berpindah ke aplikasi lain, atau menghapus aplikasi selama ujian berlangsung. Percobaan keluar dicatat sebagai pelanggaran dan dapat menahan layar di gerbang pelanggaran sampai pengawas membukanya dengan kode pengawas.

### Pengawas Ujian

Pengawas memegang kode QR konfigurasi dan kode pengawas. Kode pengawas harus dijaga kerahasiaannya karena berfungsi sebagai kunci untuk keluar dari ujian maupun membuka gerbang pelanggaran.

1. Tampilkan kode QR konfigurasi sebelum ujian dimulai agar seluruh siswa dapat memindainya.
2. Izinkan siswa memakai tombol WiFi di bar atas layar apabila mereka perlu berpindah jaringan saat sesi berlangsung.
3. Periksa perangkat siswa jika layar tertahan di gerbang pelanggaran, lalu masukkan kode pengawas apabila siswa diizinkan melanjutkan ujian.
4. Hubungi petugas IT atau admin jika aplikasi tertutup paksa atau mengalami gangguan perangkat yang tidak dapat diselesaikan di ruang ujian.
5. Masukkan kode pengawas di ponsel siswa yang sudah selesai mengerjakan untuk menutup sesi ujian.

<details>
<summary>Panduan Admin / Petugas IT</summary>

#### 1. Penyiapan awal di perangkat Admin (dilakukan sekali)

1. Buka menu **Pembuat QR** pada ponsel khusus Admin.
2. Buat **PIN Admin** saat pertama kali membuka menu tersebut. PIN ini mengunci Pembuat QR di perangkat Admin, tidak pernah dikirim keluar, dan tidak ikut tertanam di dalam kode QR.
3. Aplikasi secara otomatis membuat pasangan kunci digital Admin di *Android Keystore* perangkat tersebut untuk menandatangani setiap kode QR.

> [!CAUTION]
> PIN Admin tidak memiliki fitur pemulihan. Jika perangkat Admin hilang, rusak, atau direset, seluruh kunci berubah dan perangkat siswa yang pernah menerima konfigurasi lama harus direset terlebih dahulu sebelum bisa memindai QR baru.

#### 2. Membuat dan mengganti konfigurasi ujian

1. Buka **Pembuat QR** menggunakan PIN Admin.
2. Masukkan alamat server ujian beserta identitas sesi (nama sekolah dan nama kegiatan).
3. Tetapkan kode pengawas khusus di dalam konfigurasi agar tidak memakai kode bawaan.
4. Bagikan atau tampilkan kode QR yang dihasilkan kepada pengawas dan siswa.

#### 3. Menu Admin tersembunyi, reset, dan log pelanggaran

- Untuk membuka menu Admin pada perangkat yang belum dikonfigurasi, seret ke bawah di tepi atas daftar pada layar persiapan lalu tahan. Pada perangkat siswa yang sudah terkonfigurasi, gestur ini dinonaktifkan.
- Fitur reset aplikasi tersedia di halaman Admin dengan konfirmasi dua tahap untuk menghapus kunci Admin serta seluruh data lokal. Reset ditolak apabila sesi ujian sedang aktif. Jangan mereset perangkat Admin utama selama kuncinya masih dipakai perangkat siswa.
- Log pelanggaran tersimpan secara lokal di masing-masing ponsel siswa, hanya bertahan untuk satu kegiatan, dan terhapus jika aplikasi dicopot.

</details>

## Batasan Teknis

- Aplikasi tidak berjalan sebagai pengelola perangkat penuh (*Device Owner*), sehingga tidak dapat mencegah siswa mematikan paksa ponsel, mengaktifkan mode pesawat, atau mencopot aplikasi di luar sesi. Pengamanan bekerja melalui penguncian selama sesi dan pencatatan pelanggaran.
- Efektivitas *screen pinning* dan pembatasan latar belakang bergantung pada kebijakan masing-masing ROM Android (seperti Xiaomi, Oppo, Vivo, atau Infinix).
- Halaman soal dirender menggunakan WebView sistem bawaan Android di masing-masing perangkat.
- Satu perangkat hanya menyimpan satu konfigurasi ujian aktif dalam satu waktu; memindai QR baru akan menggantikan konfigurasi sebelumnya.
- Kunci penandatangan QR terikat pada satu perangkat Admin. Jika perangkat Admin berganti atau dibuatkan kunci baru, perangkat siswa yang masih menyimpan kunci lama harus direset sebelum memindai QR baru.
- Log pelanggaran hanya disimpan secara lokal di perangkat siswa, tidak dikirim ke server, dan ikut hilang ketika aplikasi dihapus.
- IoneBrowser hanya membuka halaman ujian dari server CBT; penyimpanan soal dan penilaian tetap dikelola di server sekolah.
- Aplikasi hanya tersedia untuk Android melalui berkas APK. Versi iOS maupun desktop belum tersedia.

## FAQ

<details>
<summary>1. Apakah siswa membutuhkan kuota internet?</summary>

Tidak. IoneBrowser cukup terhubung ke server ujian melalui jaringan WiFi lokal sekolah.

</details>

<details>
<summary>2. Mengapa kode QR ditolak saat dipindai?</summary>

Ada tiga penyebab umum: kode QR tidak ditandatangani oleh kunci Admin yang dikenali aplikasi, gambar QR buram atau terpotong, atau ponsel siswa masih menyimpan kunci Admin lama dari kegiatan sebelumnya. Untuk kasus terakhir, minta admin mereset aplikasi terlebih dahulu.

</details>

<details>
<summary>3. Bagaimana jika kamera ponsel tidak punya autofocus?</summary>

Pastikan izin kamera sudah aktif, pencahayaan ruangan cukup, dan gambar QR tampil utuh. Gerakkan ponsel maju dan mundur secara perlahan hingga kode QR terbaca.

</details>

<details>
<summary>4. Bagaimana jika siswa tidak sengaja keluar dari aplikasi di tengah ujian?</summary>

Kejadian tersebut tercatat di log pelanggaran dan layar dapat tertahan di gerbang pelanggaran. Siswa harus segera melapor ke pengawas agar pengawas memeriksa perangkat dan memasukkan kode pengawas.

</details>

<details>
<summary>5. Apakah aplikasi boleh dihapus setelah ujian selesai?</summary>

Boleh, dan penyiapan dapat diulang kembali pada kegiatan ujian berikutnya. Namun siswa dilarang menghapus aplikasi saat ujian masih berlangsung karena sesi akan terputus dan tercatat sebagai pelanggaran berat.

</details>

<details>
<summary>6. Apakah IoneBrowser bisa dipakai untuk server CBT sekolah mana saja?</summary>

Bisa. Aplikasi akan membuka alamat server ujian apa pun yang dikonfigurasi oleh admin di dalam kode QR.

</details>

<details>
<summary>7. Bagaimana jika Admin lupa PIN Admin?</summary>

PIN Admin hanya tersimpan di perangkat Admin dan tidak memiliki fitur pemulihan. Jika lupa, Admin harus melakukan reset dan penyiapan ulang dari awal.

</details>

<details>
<summary>8. Bagaimana jika muncul peringatan "Aplikasi tidak diketahui telah diblokir"?</summary>

Peringatan ini muncul karena fitur **Pemblokir Otomatis** (*Auto Blocker*) pada perangkat aktif. Buka **Pengaturan > Keamanan dan privasi > Pemblokir Otomatis**, nonaktifkan sementara fitur tersebut, lalu ulangi proses instalasi aplikasi. Setelah IoneBrowser terpasang, fitur ini dapat diaktifkan kembali.

</details>

## Tech Stack

| Komponen | Teknologi |
| :--- | :--- |
| Bahasa Pemrograman | Kotlin |
| Antarmuka (UI) | Android Views (XML) |
| Mesin Peramban | Android WebView (sistem bawaan perangkat) |
| Kamera & Kode QR | Camera2 API dan ZXing |
| Kriptografi & Tanda Tangan QR | Android Keystore |
| Penguncian Layar | Android Screen Pinning |
| Minimum SDK | Android 6.0 (API 23) |

## Informasi Teknis

| Keterangan | Detail |
| :--- | :--- |
| Nama Aplikasi | IoneBrowser (*dibaca: "IwanBrowser"*) |
| Package Name | `com.byou.IoneBrowser` |
| Repositori | [github.com/bayuf/ionebrowser-release](https://github.com/bayuf/ionebrowser-release) |
| Pengembang | Bayu Firmansyah |
| Lisensi | [MIT License](LICENSE) |
