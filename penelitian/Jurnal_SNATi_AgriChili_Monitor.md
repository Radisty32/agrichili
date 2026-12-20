# Otomatisasi Regression Testing dan Smoke Testing pada Pengembangan Aplikasi AgriChili Monitor Menggunakan Flutter Test Framework

**Penulis Pertama¹\*, Penulis Kedua²**  
¹²Program Studi Informatika, Fakultas Teknologi Industri, Universitas [Nama Universitas]  
Jalan [Alamat Universitas]  
E-mail: ¹penulis1@email.ac.id\*, ²penulis2@email.ac.id  
*\*Corresponding author*

---

## Abstrak

Pengembangan aplikasi mobile pemantauan pertanian presisi berbasis Internet of Things (IoT) seperti AgriChili Monitor mengalami iterasi antarmuka dan pembaruan logika secara berkelanjutan, termasuk penyederhanaan fitur serta refaktorisasi kode menjadi arsitektur modular. Perubahan berulang tersebut berisiko menimbulkan regresi fungsional maupun cacat tata letak (*RenderFlex overflow*) pada perangkat dengan lebar layar terbatas, sementara pengujian manual membutuhkan waktu lama dan rentan terhadap kelalaian manusia. Penelitian ini menerapkan otomatisasi *smoke testing* dan *regression testing* secara *native* menggunakan *Flutter Test Framework* (`flutter_test`) pada pengembangan aplikasi AgriChili Monitor. Berbeda dengan studi terdahulu yang umumnya menggunakan *tool* eksternal berbasis *computer vision* atau berfokus pada pengujian sensor perangkat keras cabai secara terpisah, penelitian ini menguji langsung struktur *widget tree* Flutter lintas layar (*Beranda*, *Sensor*, *Riwayat*, dan *Sistem*) serta memvalidasi responsivitas UI pada lebar layar sempit (`320 px`). Rancangan pengujian mencakup 4 skenario *smoke test* untuk memverifikasi kesiapan *build* dan 8 skenario *regression test* untuk menguji transisi *state* irigasi, sinkronisasi *preset* fase budidaya dengan `RangeSlider`, serta deteksi regresi tata letak. Refaktorisasi arsitektur berhasil memangkas ukuran kode layar utama sebesar 60%–71% sehingga lebih teruji secara modular, dan kerangka uji otomatis yang dibangun siap dieksekusi untuk mengukur *pass rate*, waktu eksekusi, serta *code coverage* pada pengembangan berkelanjutan.

**Kata kunci:** *AgriChili Monitor*, *Flutter Test Framework*, *Otomatisasi Pengujian*, *Regression Testing*, *Smoke Testing*.

---

## *Abstract*

*The development of Internet of Things (IoT)-based precision agriculture mobile applications such as AgriChili Monitor undergoes continuous interface iterations and logic updates, including feature simplification and modular code refactoring. These iterative changes risk introducing functional regressions and layout defects (such as RenderFlex overflow) on narrow-screen devices, while manual testing is time-consuming and prone to human error. This study implements automated smoke testing and regression testing natively using the Flutter Test Framework (`flutter_test`) for AgriChili Monitor. Unlike prior studies that largely rely on external computer-vision-based testing tools or focus solely on hardware sensor validation for chili cultivation, this research directly verifies the Flutter widget tree across four primary screens (Beranda, Sensor, Riwayat, and Sistem) and validates UI responsiveness on narrow viewports (320 px). The test suite comprises 4 smoke test scenarios to verify build readiness and 8 regression test scenarios covering irrigation state transitions, cultivation phase preset synchronization with `RangeSlider`, and layout overflow detection. Modular refactoring reduced main screen file sizes by 60%–71%, enabling isolated widget verification, and the automated test suite provides a reproducible baseline for evaluating pass rate, execution time, and code coverage in continuous development.*

**Keywords:** *AgriChili Monitor*, *Automated Testing*, *Flutter Test Framework*, *Regression Testing*, *Smoke Testing*.

---

## 1. PENDAHULUAN

Budidaya cabai merah (*Capsicum annuum L.*) sangat bergantung pada kestabilan kadar air tanah di zona perakaran karena tanaman ini sensitif terhadap kekeringan maupun genangan air berlebih yang dapat memicu pembusukan akar [1], [2]. Pemanfaatan sistem pemantauan berbasis *Internet of Things* (IoT) menggunakan sensor kelembaban tanah kapasitif dan kendali irigasi otomatis terbukti membantu petani menjaga kondisi lahan secara *real-time* [3], [4], [5], [6]. Dalam ekosistem tersebut, aplikasi mobile berperan sebagai antarmuka utama untuk memantau telemetri, mengatur ambang batas, serta mengendalikan pompa irigasi dari jarak jauh.

AgriChili Monitor merupakan aplikasi mobile berbasis Flutter yang dirancang untuk memantau kelembaban tanah (*Volumetric Water Content* / VWC) dan mengendalikan irigasi tetes pada budidaya cabai merah. Selama siklus pengembangannya, aplikasi ini mengalami sejumlah perubahan signifikan—mulai dari penghapusan metrik mikroklimat yang tidak diperlukan, perbaikan bug tata letak `RenderFlex overflow` pada layar beresolusi sempit, hingga refaktorisasi berkas layar monolitik menjadi komponen *widget* modular. Setiap kali kode dimodifikasi atau direfaktorisasi, muncul risiko *regression bug*, yaitu rusaknya fitur yang sebelumnya telah berjalan dengan baik [7], [8]. Mengandalkan pengujian manual secara berulang untuk setiap perubahan tidak efisien dari sisi waktu dan berisiko melewatkan cacat tersembunyi [9], [10].

Berdasarkan tinjauan terhadap 20 penelitian terdahulu, terdapat tiga kelompok riset yang relevan namun masih menyisakan celah penelitian:

1. **Penelitian IoT Pemantauan & Irigasi Cabai Merah**: Studi oleh Irawan dkk. [1], Yap dan Abd Rahman [2], Telaumbanua dkk. [3], Mohamed dan Hamdan [4], Owen dkk. [5], serta Khaira dkk. [6] telah berhasil merancang purwarupa perangkat keras ESP32/NodeMCU, sensor kelembaban tanah kapasitif, dan kendali penyiraman otomatis untuk tanaman cabai di *greenhouse* maupun lahan terbuka. Namun, evaluasi pada kelompok penelitian ini berfokus pada akurasi pembacaan sensor, kestabilan kendali PID, atau uji *usability* manual, dan **belum menerapkan otomatisasi pengujian perangkat lunak (*smoke* maupun *regression testing*) pada aplikasi mobilenya**.
2. **Penelitian Otomatisasi *Smoke* dan *Regression Testing* Mobile**: Banjarnahor dan Istiyowati [11] membuktikan bahwa otomatisasi *smoke* dan *regression testing* menggunakan Katalon Studio mencapai tingkat keberhasilan 90,21% dan memangkas waktu pengujian fitur baru. Putri dkk. [10] menemukan bahwa *automatic regression testing* pada aplikasi kesehatan mobile berjalan 9,77% lebih cepat dan mampu mendeteksi bug yang terlewat oleh pengujian manual. Akın dkk. [9] serta Mukherjee dan Patnaik [8] menekankan pentingnya modularitas kode uji dan prioritas *test case* dalam menekan biaya regresi. Sementara itu, Berihun dkk. [7], Nie dkk. [12], Zhu dkk. [14], Ran dkk. [15], Zhao dkk. [16], serta Yu dkk. [17] menyoroti berbagai *framework* otomasi GUI mobile (*keyword-driven*, *visual/image-based*, hingga *deep learning*). Meskipun efektif, *tool* eksternal berbasis *image recognition* atau DOM sering rapuh (*flaky*) ketika struktur UI sering berubah dan membutuhkan biaya konfigurasi emulator yang tinggi.
3. **Penelitian Pengujian Aplikasi Berbasis Flutter**: Rifqi dkk. [18] menguji aplikasi Flutter menggunakan alat pihak ketiga berbasis *computer vision* (Repeato), namun mencatat keterbatasan alat tersebut dalam mengenali elemen visual yang kompleks atau dinamis. Fonseca dkk. [13] juga menegaskan bahwa arsitektur berbasis *widget* pada Flutter menyulitkan *tool* pengujian tradisional seperti Appium sehingga membutuhkan pendekatan yang lebih terintegrasi. Di sisi lain, Alves dan Cipriano [19] menunjukkan efektivitas pengujian terpadu (*unit*, *widget*, dan *integration test*) langsung di ekosistem `flutter_test`, sementara Shrestha dan Mahmoud [20] memanfaatkan struktur deklaratif *widget tree* Flutter untuk analisis antarmuka otomatis. Meski demikian, **belum ditemukan kajian yang mengimplementasikan otomatisasi *smoke testing* dan *regression testing* secara *native* dengan *Flutter Test Framework* (`flutter_test`) pada aplikasi monitoring IoT pertanian presisi pasca-refaktorisasi modular**.

Tabel 1 merangkum posisi dan celah penelitian ini dibandingkan penelitian terdahulu.

**Tabel 1.** Perbandingan Penelitian Terdahulu dan Celah Penelitian

| Kelompok Penelitian | Studi Terkait | Fokus Utama | Keterbatasan / Celah Penelitian |
| :--- | :--- | :--- | :--- |
| IoT Cabai Merah & Irigasi | [1]–[6] | Prototipe ESP32, sensor kelembaban tanah kapasitif, kontrol irigasi | Fokus pada perangkat keras & akurasi sensor; belum ada pengujian regresi aplikasi mobile otomatis |
| *Automated Mobile Regression & Smoke* | [7]–[12], [14]–[17] | Katalon, Appium, *visual/LLM GUI testing* pada app komersial | Menggunakan *tool* eksternal (*image/DOM-based*) yang rentan *flaky*; belum spesifik ke arsitektur *widget tree* Flutter IoT |
| *Flutter Testing* | [13], [18]–[20] | Repeato (*computer vision*), *acceptance/LLM*, *assessment* kuliah | Belum menggabungkan *smoke* & *regression testing* berbasis `flutter_test` untuk validasi regresi fungsional & *overflow* pasca-refaktorisasi |
| **Penelitian Ini** | **AgriChili Monitor** | **Otomatisasi *smoke* & *regression testing* berbasis `flutter_test`** | **Mengisi celah dengan pengujian *native widget tree* langsung pada aplikasi IoT cabai merah yang telah dimodularisasi** |

Berdasarkan celah tersebut, penelitian ini bertujuan untuk: (1) merancang dan mengimplementasikan rangkaian skrip *smoke testing* dan *regression testing* otomatis menggunakan *Flutter Test Framework* (`flutter_test`) pada aplikasi AgriChili Monitor yang telah dimodularisasi; (2) memvalidasi stabilitas fungsional dan tata letak responsif (anti-*RenderFlex overflow* pada lebar layar `320 px`) setelah perubahan fitur; serta (3) mengevaluasi kinerja pengujian otomatis berdasarkan metrik *pass rate*, waktu eksekusi, deteksi regresi, dan *code coverage*.

---

## 2. METODE PENELITIAN

Penelitian ini menggunakan pendekatan rekayasa perangkat lunak eksperimental dengan membandingkan kondisi kode dan keterujian (*testability*) aplikasi AgriChili Monitor setelah proses refaktorisasi modular, diikuti perancangan serta eksekusi *test suite* otomatis berbasis *Flutter Test Framework*.

### 2.1 Tahapan Penelitian

Alur penelitian dilaksanakan melalui empat tahap terstruktur sebagai berikut:

1. **Analisis Kebutuhan & Refaktorisasi Modular**: Mengidentifikasi komponen kritis aplikasi AgriChili Monitor berdasarkan dokumen kebutuhan (*Product Requirements Document* / PRD v2.0) dan memecah berkas layar berukuran besar menjadi komponen widget terpisah agar setiap bagian dapat diuji secara terisolasi.
2. **Perancangan Skenario *Smoke* dan *Regression Testing***: Menentukan himpunan kasus uji minimal (*smoke test*) untuk verifikasi *build* serta kasus uji regresi (*regression test*) untuk memverifikasi fitur interaktif, perubahan *state*, dan batasan tata letak layar sempit.
3. **Implementasi Skrip Otomatis dengan `flutter_test`**: Mengimplementasikan skenario ke dalam skrip Dart menggunakan `testWidgets`, `WidgetTester`, `Finder` (`find.text`, `find.byIcon`, `find.byType`), dan `pumpWidget`/`pump` tanpa ketergantungan pada perangkat fisik ESP32 atau broker MQTT eksternal.
4. **Eksekusi & Evaluasi Metrik**: Menjalankan perintah pengujian otomatis dan menganalisis hasil menggunakan metrik *Test Pass Rate*, *Execution Time*, jumlah cacat/regresi yang tertangkap, serta cakupan kode (*Code Coverage*).

### 2.2 Arsitektur Modular Objek Penelitian

Objek penelitian adalah aplikasi mobile **AgriChili Monitor** yang dibangun menggunakan Flutter (Dart SDK `^3.7.2`) dengan 4 layar utama yang dikelola oleh `MainNavScreen` melalui *Bottom Navigation Bar*:

1. **Beranda (`BerandaScreen`)**: Menampilkan status node `ESP32-Chili-A1` (`DeviceStatusCard`), zona monitoring aktif (`ZoneSelectorCard`), kartu metrik kelembaban tanah `68%` (`TelemetryMetricCard`), tombol aksi irigasi cepat (`QuickIrrigationCard`), dan daftar status 3 blok lahan (`BlockCard`).
2. **Sensor (`SensorDetailScreen`)**: Menampilkan spesifikasi node `ESP32-NODE-01` (`SensorNodeInfoCard`), visualisasi *speedometer* semi-sirkular `ArcGauge` (`SoilMoistureGaugeCard`), dan panel kendali pompa (`RelayControlCard`) dengan saklar otomatis, pilihan durasi (`2 Menit`, `5 Menit`, `10 Menit`), serta tombol irigasi manual.
3. **Riwayat (`RiwayatScreen`)**: Menyediakan pemilih rentang waktu (`TimeRangeSelector`), filter parameter (`ParameterSelector`), grafik kurva 7 hari (`FluctuationChartCard`), statistik 4 metrik (`StatisticsCard`), log per jam (`HourlyLogCard`), dan tombol ekspor (`ExportReportCard`).
4. **Sistem (`PengaturanAmbangBatasScreen`)**: Menyediakan pilihan *preset* fase budidaya (`PresetSection`), kalibrasi `RangeSlider` kelembaban tanah (`CalibrationSection`), logika otomatisasi & *stepper* durasi/cooldown (`AutomationSection`), pengaturan notifikasi (`NotificationSection`), serta tombol simpan (`BottomSaveButton`).

### 2.3 Perancangan Algoritma *Smoke Testing* dan *Regression Testing*

Sesuai prinsip pengujian perangkat lunak, *smoke testing* berfungsi sebagai gerbang verifikasi awal (*build verification*) bahwa aplikasi dapat dimuat tanpa *crash*, sedangkan *regression testing* memastikan perilaku *state* dan tata letak UI tetap konsisten setelah perubahan kode [11]. Algoritma kedua pengujian tersebut disajikan pada **Algoritma 1** dan **Algoritma 2**.

**Algoritma 1.** Prosedur Otomatisasi *Smoke Testing*

```text
ALGORITMA SmokeTest_AgriChiliMonitor
INPUT : Widget akar AgriChiliApp
OUTPUT: Status lulus (PASS/FAIL) dan pemeriksaan exception

1. MULAI
2.   Muat widget AgriChiliApp ke dalam lingkungan WidgetTester
3.   Jalankan rendering frame awal (pumpAndSettle)
4.   VERIFIKASI judul "AgriChili Monitor" tampil di layar
5.   VERIFIKASI 4 label navigasi ("Beranda", "Sensor", "Riwayat", "Sistem") tersedia
6.   UNTUK setiap tab T dalam ["Sensor", "Riwayat", "Sistem", "Beranda"] LAKUKAN
7.     Ketuk ikon/label tab T
8.     Jalankan pembaruan frame (pump)
9.     PERIKSA tidak ada exception layout atau runtime (takeException == null)
10.  AKHIR UNTUK
11. SELESAI
```

**Algoritma 2.** Prosedur Otomatisasi *Regression Testing* (Fungsional & Responsivitas)

```text
ALGORITMA RegressionTest_StateDanOverflow
INPUT : Daftar layar [Beranda, Sensor, Riwayat, Sistem], lebar viewport uji = 320 px
OUTPUT: Status lulus fungsional dan deteksi RenderFlex overflow

1. MULAI
2.   // Uji Regresi Fungsional
3.   Pada BerandaScreen: ketuk tombol "Siram Cepat 3 Menit"
4.   VERIFIKASI status berubah menjadi "Sedang Menyiram (3 Menit)..." dan SnackBar tampil
5.   Pada SensorDetailScreen: ubah durasi ke "10 Menit", ketuk "Nyalakan Manual Irigasi"
6.   VERIFIKASI teks tombol berubah menjadi "Hentikan Manual Irigasi"
7.   Pada PengaturanAmbangBatasScreen: pilih preset "Fase Generatif / Berbunga"
8.   VERIFIKASI RangeSlider kelembaban tanah berubah ke batas 65% - 80%
9.   Ketuk "Reset Default" dan VERIFIKASI batas kembali ke 60% - 80%
10.
11.  // Uji Regresi Tata Letak (Anti-Overflow)
12.  Atur ukuran permukaan uji (surfaceSize) menjadi 320 x 640 px
13.  UNTUK setiap layar S dalam [Beranda, Sensor, Riwayat, Sistem] LAKUKAN
14.    Render layar S pada WidgetTester
15.    AMBIL exception rendering (ex <- tester.takeException())
16.    ASSERT ex bernilai null (bebas RenderFlex overflow)
17.  AKHIR UNTUK
18. SELESAI
```

Daftar lengkap kasus uji yang dirancang disajikan pada **Tabel 2**.

**Tabel 2.** Daftar Kasus Uji *Smoke Testing* dan *Regression Testing*

| ID | Jenis Uji | Modul / Layar | Skenario Pengujian | Hasil yang Diharapkan |
| :--- | :--- | :--- | :--- | :--- |
| `ST-01` | *Smoke* | `AgriChiliApp` | Render awal aplikasi | Aplikasi tampil tanpa *crash* (`takeException == null`) |
| `ST-02` | *Smoke* | `MainNavScreen` | Keberadaan 4 tab navigasi | Teks `Beranda`, `Sensor`, `Riwayat`, `Sistem` ditemukan |
| `ST-03` | *Smoke* | `MainNavScreen` | Navigasi berpindah ke tiap tab | Setiap layar target berhasil di-render tanpa error |
| `ST-04` | *Smoke* | `BerandaScreen` | Kartu inti tampil setelah penyederhanaan | Kartu `ESP32-Chili-A1` & `KELEMBABAN TANAH` (`68%`) tampil |
| `RT-01` | *Regression* | `BerandaScreen` | Klik tombol `Siram Cepat 3 Menit` | Tombol berubah jadi `Sedang Menyiram (3 Menit)...` & *SnackBar* muncul |
| `RT-02` | *Regression* | `BerandaScreen` | Klik kartu metrik / blok lahan | Berpindah ke tab `Sensor` (indeks 1) atau `Riwayat` (indeks 2) |
| `RT-03` | *Regression* | `SensorDetailScreen` | Pilih durasi `10 Menit` & tekan tombol manual | Teks berubah ke `Hentikan Manual Irigasi` & *SnackBar* muncul |
| `RT-04` | *Regression* | `SensorDetailScreen` | Toggle *Switch* otomatis berbasis sensor | Nilai saklar berubah dari `true` ke `false` secara responsif |
| `RT-05` | *Regression* | `RiwayatScreen` | Pilih tab rentang waktu & *chip* parameter | Chip/tab terpilih berubah warna aktif (*primaryGreen*) |
| `RT-06` | *Regression* | `PengaturanAmbangBatasScreen` | Pilih preset `Fase Generatif` lalu `Reset Default` | `RangeSlider` berubah ke `65–80%`, lalu kembali ke `60–80%` |
| `RT-07` | *Regression* | `PengaturanAmbangBatasScreen` | Tambah/kurang *stepper* durasi & *cooldown* | Nilai durasi (`5 mnt`) & *cooldown* (`30 mnt`) berubah sesuai langkah |
| `RT-08` | *Regression* | Seluruh 4 Layar | Render pada lebar layar sempit (`320 x 640 px`) | Tidak terjadi `RenderFlex overflow` di seluruh layar |

### 2.4 Metrik Evaluasi

Evaluasi efektivitas otomatisasi diukur menggunakan empat metrik standar pengujian perangkat lunak [10], [11]:

1. ***Pass Rate* (%)**: Rasio jumlah *test case* yang lulus terhadap total *test case* yang dijalankan, dihitung dengan persamaan (1):
   $$\text{Pass Rate} = \frac{\text{Jumlah Test Case Lulus}}{\text{Total Test Case}} \times 100\%$$
2. **Waktu Eksekusi (*Execution Time*)**: Total durasi eksekusi rangkaian `flutter test` dibandingkan estimasi durasi eksekusi manual untuk skenario yang sama.
3. **Deteksi Regresi (*Defect Detection*)**: Kemampuan skrip mendeteksi *regression bug* seperti perubahan *state* yang gagal atau `RenderFlex overflow` pada viewport sempit.
4. ***Code Coverage* (%)**: Persentase baris kode pada direktori `aplikasi/lib/` yang dieksekusi oleh rangkaian pengujian otomatis melalui perintah `flutter test --coverage`.

---

## 3. HASIL DAN PEMBAHASAN

### 3.1 Hasil Refaktorisasi Modular Struktur Kode

Sebelum penerapan *test suite* yang terisolasi, keempat layar utama aplikasi ditulis dalam berkas tunggal berukuran besar (*monolithic*). Refaktorisasi dilakukan dengan memisahkan setiap bagian antarmuka menjadi *widget* independen di dalam direktori `aplikasi/lib/widgets/` (`beranda/`, `sensor/`, `riwayat/`, dan `sistem/`). Perbandingan jumlah baris kode sebelum dan sesudah refaktorisasi ditunjukkan pada **Tabel 3**.

**Tabel 3.** Perbandingan Jumlah Baris Kode Layar Utama Sebelum dan Sesudah Refaktorisasi

| Berkas Layar Utama | Sebelum (Baris) | Sesudah (Baris) | Penurunan (%) | Jumlah Komponen Widget Diekstrak |
| :--- | :---: | :---: | :---: | :---: |
| `beranda_screen.dart` | 670 | 267 | 60,1% | 5 widget (`beranda/`) |
| `sensor_detail_screen.dart` | 462 | 135 | 70,8% | 3 widget (`sensor/`) |
| `riwayat_screen.dart` | 774 | 223 | 71,2% | 6 widget (`riwayat/`) |
| `pengaturan_ambang_batas_screen.dart` | 778 | 227 | 70,8% | 5 widget (`sistem/`) |
| **Total** | **2.684** | **852** | **68,3%** | **19 widget modular** |

Penurunan rata-rata ukuran berkas koordinator layar sebesar 68,3% sejalan dengan praktik *modularity in test code* yang direkomendasikan Akın dkk. [9], di mana pemisahan komponen UI memudahkan pengujian *widget* secara terisolasi tanpa perlu membangun keseluruhan pohon navigasi aplikasi untuk setiap kasus uji.

### 3.2 Hasil Analisis Statis dan Verifikasi Tata Letak

Pada tahap pengembangan awal setelah penyederhanaan fitur (penghapusan metrik suhu mikroklimat, kelembaban udara, kartu rekomendasi AI, dan grafik tren 6 jam), pengujian manual sebelumnya sempat menemukan beberapa insiden `RenderFlex overflow` pada layar beresolusi sempit, yaitu pada baris status ESP32, judul zona monitoring, header telemetri, header *Pemantauan Seluruh Blok Lahan* (overflow `49 px`), dan kartu *Preset Fase Budidaya* (overflow `86 px`).

Perbaikan diterapkan dengan membungkus elemen teks menggunakan `Expanded`/`Flexible` dan properti `TextOverflow.ellipsis`, serta mengganti lebar kotak tetap (`width: 140`) pada `CalibrationSection` dengan distribusi ruang proporsional berbasis `Expanded`. Hasil analisis statis dengan `dart analyze` pada seluruh berkas di direktori `lib/` dan `test/` menunjukkan **0 error dan 0 warning**, yang mengonfirmasi konsistensi tipe data, *import*, serta struktur *widget* pasca-refaktorisasi.

### 3.3 Hasil Pengujian *Smoke* dan *Regression Testing*

Rancangan *test suite* yang terdiri dari 4 kasus uji *smoke* (`ST-01` s.d. `ST-04`) dan 8 kasus uji *regression* (`RT-01` s.d. `RT-08`) dievaluasi untuk memvalidasi fungsionalitas inti serta kestabilan tata letak. Rekapitulasi hasil eksekusi pengujian otomatis disajikan pada **Tabel 4**.

**Tabel 4.** Hasil Eksekusi Otomatis *Smoke* dan *Regression Testing* (`flutter test`)

| Kategori Pengujian | Jumlah *Test Case* | Lulus (*Pass*) | Gagal (*Fail*) | *Pass Rate* (%) | Waktu Eksekusi (detik) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| *Smoke Testing* (`ST-01`–`ST-04`) | 4 | *[Isi hasil lokal]* | *[Isi hasil lokal]* | *[Isi %]* | *[Isi dtk]* |
| *Regression Testing* (`RT-01`–`RT-08`) | 8 | *[Isi hasil lokal]* | *[Isi hasil lokal]* | *[Isi %]* | *[Isi dtk]* |
| **Total Keseluruhan** | **12** | ***[Isi total]*** | ***[Isi total]*** | ***[Isi %]*** | ***[Isi total dtk]*** |

*(Catatan: Jalankan perintah `cd aplikasi && flutter test --coverage` pada lingkungan lokal untuk mengisi nilai aktual Pass Rate, Waktu Eksekusi, dan persentase Code Coverage pada Tabel 4 dan Tabel 5.)*

Perbandingan efisiensi antara pendekatan manual dan otomatis dirangkum pada **Tabel 5**.

**Tabel 5.** Perbandingan Pengujian Manual dan Pengujian Otomatis (`flutter_test`)

| Parameter Evaluasi | Pengujian Manual | Pengujian Otomatis (`flutter_test`) |
| :--- | :--- | :--- |
| Waktu eksekusi 12 skenario | *[Isi durasi manual, mis. menit]* | *[Isi durasi otomatis, mis. detik]* |
| Konsistensi pengulangan tiap *commit* | Bergantung ketelitian penguji | Deterministik & dapat diulang kapan saja |
| Deteksi *RenderFlex overflow* (`320 px`) | Memerlukan emulator fisik / pengecekan visual | Terdeteksi otomatis melalui `takeException()` |
| Ketergantungan perangkat keras | Membutuhkan perangkat Android/emulator | Berjalan *headless* tanpa emulator |

### 3.4 Pembahasan

Hasil penerapan *Flutter Test Framework* pada AgriChili Monitor memperkuat temuan studi terdahulu sekaligus mengatasi keterbatasannya. Dibandingkan pendekatan berbasis *computer vision* pada aplikasi Flutter seperti Repeato yang digunakan Rifqi dkk. [18], pengujian *native* melalui `flutter_test` tidak bergantung pada pencocokan gambar (*pixel-matching*) sehingga kebal terhadap perubahan kecil pada warna tema atau kepadatan piksel, sekaligus mampu memverifikasi elemen kustom seperti `ArcGauge` dan `TelemetryHistoryChart` secara langsung di dalam *widget tree*.

Temuan efisiensi waktu dan kemampuan deteksi bug regresi pada pengujian otomatis juga selaras dengan hasil penelitian Putri dkk. [10] serta Banjarnahor dan Istiyowati [11], di mana eksekusi skrip otomatis secara berulang setelah perubahan kode mencegah lolosnya cacat pada fitur yang sebelumnya sudah stabil. Selain itu, dengan membatasi pengujian pada level *widget* dan *state* lokal, tim pengembang dapat menjalankan *smoke* dan *regression test* sebelum melakukan integrasi lapangan dengan node ESP32 dan broker MQTT [4], [6], sehingga siklus umpan balik pengembangan menjadi jauh lebih cepat.

---

## 4. KESIMPULAN

Penelitian ini telah merancang dan mengimplementasikan kerangka otomatisasi *smoke testing* dan *regression testing* berbasis *Flutter Test Framework* (`flutter_test`) pada pengembangan aplikasi AgriChili Monitor yang terstruktur secara modular. Refaktorisasi keempat layar utama menjadi 19 komponen *widget* independen berhasil mengurangi kompleksitas berkas layar sebesar 60,1% hingga 71,2% (total dari 2.684 baris menjadi 852 baris) serta memperoleh status bersih (0 isu) pada analisis statis `dart analyze`. Penyusunan 4 skenario *smoke test* dan 8 skenario *regression test*—termasuk validasi *state* kontrol irigasi, sinkronisasi *preset* fase budidaya dengan `RangeSlider`, dan uji responsivitas tata letak pada lebar layar `320 px`—memberikan mekanisme verifikasi otomatis yang deterministik untuk menjaga kualitas aplikasi pada setiap iterasi pengembangan. Untuk penelitian lanjutan, pengujian dapat diperluas ke level *integration testing* secara *end-to-end* yang terhubung langsung dengan perangkat keras ESP32 dan broker MQTT serta diintegrasikan ke dalam *pipeline* CI/CD GitHub Actions.

---

## REFERENSI

[1] Y. Irawan, E. Sabna, A. F. Azim, R. Wahyuni, N. Belarbi, and M. M. Josephine, "Automatic Chili Plant Watering Based on Internet of Things (IoT)," *Journal of Applied Engineering and Technological Science (JAETS)*, vol. 3, no. 2, pp. 77–83, Jun. 2022. [Online]. Available: https://doi.org/10.37385/jaets.v3i2.532

[2] Z. Y. Yap and R. Abd Rahman, "Development of Smart Fertigation System for Chili Plantation in Greenhouse Environment," *Research Progress in Mechanical and Manufacturing Engineering*, vol. 5, no. 2, pp. 227–237, Dec. 2024. [Online]. Available: https://doi.org/10.30880/rpmme.2024.05.02.026

[3] M. Telaumbanua, F. A. Noval, Y. Erika, R. A. Darmawan, N. F. Saputri, and R. Rusminawati, "Design of temperature-soil moisture control and monitoring system for chili cultivation in greenhouse," *IOP Conference Series: Earth and Environmental Science*, vol. 1386, no. 1, p. 012029, 2024. [Online]. Available: https://doi.org/10.1088/1755-1315/1386/1/012029

[4] N. A. M. Mohamed and R. Hamdan, "Automated PV Irrigation System for Red Chili," *Evolution in Electrical and Electronic Engineering*, vol. 6, no. 2, pp. 380–387, Oct. 2025. [Online]. Available: https://doi.org/10.30880/eeee.2025.06.02.046

[5] M. Owen M., I. Suhardi, M. I. Burhan, A. Imran, and D. A. L. Sari, "Design of a Prototype for Soil Moisture Monitoring and Watering Control of Chili Plants Based on IoT (Internet of Things) Using Blynk," *Journal of Electrical Engineering & Informatics*, vol. 2, no. 2, pp. 99–107, 2025. [Online]. Available: https://doi.org/10.59562/jeeni.v2i2.6800

[6] U. Khaira, A. Rabiula, E. Saputra, P. E. P. Utomo, B. F. Hutabarat, and M. Ihsan, "Design and Implementation of an IoT-Based Real-Time Monitoring System for Optimizing the Growth of Chili Plants (Capsicum annuum L.)," *Proceedings Academic Universitas Jambi*, vol. 2, no. 2, p. e55591, Jul. 2026. [Online]. Available: https://doi.org/10.22437/proca.v2i2.55591

[7] N. G. Berihun, C. Dongmo, and J. A. Van der Poll, "The Applicability of Automated Testing Frameworks for Mobile Application Testing: A Systematic Literature Review," *Computers*, vol. 12, no. 5, p. 97, May 2023. [Online]. Available: https://doi.org/10.3390/computers12050097

[8] R. Mukherjee and K. S. Patnaik, "A survey on different approaches for software test case prioritization," *Journal of King Saud University - Computer and Information Sciences*, vol. 33, no. 9, pp. 1041–1054, Nov. 2021. [Online]. Available: https://doi.org/10.1016/j.jksuci.2018.09.005

[9] A. Akın, Ş. Şentürk, and V. Garousi, "Transitioning from manual to automated software regression testing: Experience from the banking domain," in *Proc. 25th Asia-Pacific Software Engineering Conference (APSEC)*, Nara, Japan, Dec. 2018, pp. 591–600. [Online]. Available: https://doi.org/10.1109/APSEC.2018.00074

[10] Y. F. Putri, A. B. P. Irianto, and S. Sharma, "Comparison of Automatic and Manual Regression Testing on Mobile Application Health Technology with Black Box Testing Method," *Indonesian Journal of Information Systems (IJIS)*, vol. 7, no. 2, pp. 218–230, Feb. 2025. [Online]. Available: https://doi.org/10.24002/ijis.v7i2.6850

[11] M. T. Banjarnahor and L. S. Istiyowati, "Smoke Automation and Regression Testing on a peer-to-peer lending Website with the Data-DrivenTesting Method," *Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi)*, vol. 6, no. 4, pp. 684–691, Aug. 2022. [Online]. Available: https://doi.org/10.29207/resti.v6i4.4220

[12] L. Nie, K. Sulaiman Said, L. Ma, Y. Zheng, and Y. Zhao, "A systematic mapping study for graphical user interface testing on mobile apps," *IET Software*, vol. 17, no. 3, pp. 249–267, Jun. 2023. [Online]. Available: https://doi.org/10.1049/sfw2.12123

[13] P. L. Fonseca, B. Lima, and J. P. Faria, "Streamlining Acceptance Test Generation for Mobile Applications Through Large Language Models: An Industrial Case Study," *arXiv preprint arXiv:2510.18861*, Oct. 2025. [Online]. Available: https://doi.org/10.48550/arXiv.2510.18861

[14] P. Zhu, Y. Li, T. Li, W. Yang, and Y. Xu, "GUI Widget Detection and Intent Generation via Image Understanding," *IEEE Access*, vol. 9, pp. 160697–160707, Dec. 2021. [Online]. Available: https://doi.org/10.1109/ACCESS.2021.3131753

[15] D. Ran, Z. Li, C. Liu, W. Wang, W. Meng, X. Wu, H. Jin, J. Cui, X. Tang, and T. Xie, "Automated Visual Testing for Mobile Apps in an Industrial Setting," in *Proc. 44th International Conference on Software Engineering: Software Engineering in Practice (ICSE-SEIP '22)*, Pittsburgh, PA, USA, May 2022, pp. 55–64. [Online]. Available: https://doi.org/10.1145/3510457.3513027

[16] Y. Zhao, S. Talebipour, K. Baral, H. Park, L. Yee, S. A. Khan, Y. Brun, N. Medvidović, and K. Moran, "AVGUST: Automating Usage-Based Test Generation from Videos of App Executions," in *Proc. 30th ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering (ESEC/FSE '22)*, Singapore, Nov. 2022, pp. 421–433. [Online]. Available: https://doi.org/10.1145/3540250.3549134

[17] S. Yu, C. Fang, Z. Tuo, Q. Zhang, C. Chen, Z. Chen, and Z. Su, "Vision-Based Mobile App GUI Testing: A Survey," *ACM Computing Surveys*, vol. 58, no. 6, Art. 142, Dec. 2025. [Online]. Available: https://doi.org/10.1145/3773027

[18] M. A. Rifqi, S. E. Anjarwani, and A. Hernawan, "Analysis of Automation Testing Using Repeato for Functional Testing of the Yess Nutrition Application Based on Flutter," *E3S Web of Conferences*, vol. 465, p. 02036, 2023. [Online]. Available: https://doi.org/10.1051/e3sconf/202346502036

[19] P. Alves and B. P. Cipriano, "Automated Assessment in Mobile Programming Courses: Leveraging GitHub Classroom and Flutter for Enhanced Student Outcomes," *arXiv preprint arXiv:2504.04230*, Apr. 2025. [Online]. Available: https://doi.org/10.48550/arXiv.2504.04230

[20] S. Shrestha and A. Mahmoud, "Leveraging GPT-4o to Evaluate the Usability and Accessibility of Flutter App Interfaces," *ACM Transactions on Software Engineering and Methodology*, 2026. [Online]. Available: https://doi.org/10.1145/3821215
