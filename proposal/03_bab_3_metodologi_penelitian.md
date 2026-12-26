# **BAB 3**

**METODOLOGI PENELITIAN**

## A. Rancangan Penelitian

Penelitian ini menggunakan metode *eksperimental dan rancang bangun (engineering design)* dengan pendekatan kuantitatif untuk merancang, memfabrikasi, mengkalibrasi, serta menguji kinerja sistem penyiraman otomatis tanaman cabai rawit menggunakan irigasi tetes berbasis IoT. Tahapan penelitian dilaksanakan secara sistematis meliputi: (1) studi literatur dan analisis celah penelitian, (2) perancangan arsitektur perangkat keras, perangkat lunak, dan mekanik irigasi tetes, (3) fabrikasi purwarupa dan instalasi pada polibag cabai rawit, (4) kalibrasi dan karakterisasi akurasi sensor, (5) pengujian lapangan komparatif selama 30 hari antara kelompok perlakuan irigasi tetes otomatis berbasis IoT dan kelompok kontrol penyiraman manual, serta (6) analisis data dan penarikan kesimpulan.

## B. Tempat dan Waktu Penelitian

Perancangan, perakitan perangkat keras, kalibrasi sensor, dan pemrograman sistem dilaksanakan di Laboratorium Instrumentasi dan Komputasi, Departemen Fisika, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Malang. Pengujian lapangan pada tanaman cabai rawit dilaksanakan di lahan uji skala terbatas (polibag) selama 6 bulan, dengan rincian jadwal kegiatan sebagaimana ditunjukkan pada Tabel 3.1.

### Tabel 3.1 Jadwal Kegiatan Penelitian

| **No** | **Kegiatan Penelitian** | **Bulan ke-** | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1** | **2** | **3** | **4** | **5** | **6** |
| 1 | Studi literatur & penyusunan proposal | ✓ | ✓ |  |  |  |  |
| 2 | Pengadaan komponen & persiapan bibit cabai rawit |  | ✓ |  |  |  |  |
| 3 | Perancangan & fabrikasi perangkat keras & mekanik irigasi tetes |  | ✓ | ✓ |  |  |  |
| 4 | Pemrograman ESP32 & integrasi platform IoT |  |  | ✓ |  |  |  |
| 5 | Kalibrasi sensor & uji fungsional laboratorium |  |  | ✓ | ✓ |  |  |
| 6 | Pengujian lapangan (30 hari) & pengambilan data |  |  |  | ✓ | ✓ |  |
| 7 | Analisis data, evaluasi kinerja & penulisan skripsi |  |  |  |  | ✓ | ✓ |

## C. Prosedur Penelitian

**1. Alat dan Bahan**

Alat dan bahan yang digunakan dalam perancangan, fabrikasi, kalibrasi, serta pengujian sistem disajikan pada Tabel 3.2 beserta justifikasi penggunaannya.

### Tabel 3.2 Daftar Alat dan Bahan Penelitian beserta Justifikasi Penggunaan

| **No** | **Jenis Barang** | **Justifikasi Penggunaan** |
| --- | --- | --- |
|  | **Alat** |  |
| 1 | Mikrokontroler ESP32 DevKit V1 | Unit pemroses utama, pembaca ADC 12-bit, pengendali logika threshold, dan konektivitas Wi-Fi IoT. |
| 2 | Sensor Capacitive Soil Moisture v2.0 | Mengukur persentase kelembaban tanah secara anti-korosi dan tahan lama. |
| 3 | Sensor DHT22 (AM2302) | Mengukur suhu (°C) dan kelembaban udara relatif (% RH) di sekitar tanaman dengan akurasi tinggi. |
| 4 | Sensor Ultrasonik HC-SR04 | Mengukur ketinggian/volume air tersisa pada tangki penampung untuk mencegah tangki kosong. |
| 5 | Modul Relay 5V (1–2 Channel) | Sakelar kendali untuk menghidupkan dan mematikan pompa air DC / solenoid valve secara otomatis. |
| 6 | Pompa Air DC 12V & Solenoid Valve | Mendorong dan mengatur buka-tutup aliran air dari tangki ke jaringan pipa irigasi tetes. |
| 7 | LCD 16×2 dengan Modul I2C | Menampilkan pembacaan sensor dan status penyiraman secara lokal di lokasi lahan. |
| 8 | Adaptor 12V DC & Step-Down Buck 5V | Menyuplai daya stabil 12V untuk pompa/valve dan 5V untuk ESP32 serta seluruh modul sensor. |
| 9 | Soil Moisture Meter Digital & Thermohygrometer Standar | Alat ukur pembanding terstandar untuk proses kalibrasi sensor kelembaban tanah dan DHT22. |
| 10 | Gelas Ukur, Stopwatch, Penggaris & Multimeter | Mengukur debit penetes (emitter), volume air total, tinggi tanaman, serta tegangan/arus rangkaian. |
| 11 | Laptop (Arduino IDE) & Smartphone Android | Menulis dan mengunggah program ke ESP32 serta memantau dashboard aplikasi Blynk/Firebase. |
|  | **Bahan** |  |
| 1 | Bibit Cabai Rawit (Capsicum frutescens L.) | Objek uji penelitian (kelompok perlakuan irigasi tetes IoT dan kelompok kontrol manual). |
| 2 | Media Tanam (Tanah, Sekam, Kompos) & Polibag | Wadah dan media pertumbuhan standar tanaman cabai rawit skala lahan terbatas. |
| 3 | Selang PE 4/7 mm, Pipa Utama, Konektor & Emitter | Komponen jaringan distribusi irigasi tetes yang mengalirkan air langsung ke zona perakaran. |
| 4 | Tangki Penampung Air (Kapasitas 20 Liter) | Sumber pasokan air untuk jaringan irigasi tetes selama proses pengujian. |
| 5 | Kabel Jumper, PCB, Kotak Panel Waterproof (IP65) | Koneksi elektrikal dan pelindung rangkaian elektronik dari percikan air serta sinar matahari. |

**2. Variabel Penelitian**

Variabel yang diamati dan dikendalikan dalam penelitian ini terdiri atas tiga kategori sebagai berikut:

a. **Variabel Bebas:** Metode penyiraman (sistem irigasi tetes otomatis berbasis IoT dengan batas ambang kelembaban tanah 50%–70% dibandingkan dengan metode penyiraman manual konvensional) serta variasi kadar air tanah pada saat kalibrasi sensor.

b. **Variabel Terikat:** Tingkat akurasi dan galat relatif sensor (kelembaban tanah, suhu udara, kelembaban udara, dan ketinggian air tangki), waktu respon aktuasi penyiraman, kestabilan kelembaban tanah (%), waktu tunda (*delay*) pengiriman data IoT, total volume dan efisiensi penggunaan air (%), serta parameter pertumbuhan vegetatif tanaman cabai rawit (tinggi tanaman dan jumlah daun).

c. **Variabel Kontrol:** Jenis varietas dan umur bibit cabai rawit yang seragam, komposisi dan volume media tanam pada setiap polibag, jenis air siraman, lokasi penempatan tanaman dengan paparan cahaya matahari yang sama, serta tegangan catu daya sistem.

Alur keseluruhan tahapan pelaksanaan penelitian ditunjukkan pada Diagram Alir Penelitian pada Gambar 3.1.

![](./images/image3.png)

### Gambar 3.1 Diagram alir penelitian rancang bangun sistem penyiraman otomatis irigasi tetes berbasis IoT.

**3. Perancangan dan Fabrikasi Sistem**

Tahap perancangan dan fabrikasi sistem mencakup tiga subsistem utama yang saling terintegrasi:

a. **Perancangan Perangkat Keras:** Mikrokontroler ESP32 dihubungkan dengan sensor *Capacitive Soil Moisture v2.0* pada pin ADC (GPIO 34), sensor DHT22 pada pin digital (GPIO 4), sensor ultrasonik HC-SR04 pada pin GPIO 5 (*Trig*) dan GPIO 18 (*Echo*), LCD 16×2 I2C pada pin GPIO 21 (SDA) dan GPIO 22 (SCL), serta modul *relay* 5V pada pin GPIO 26 untuk mengendalikan pompa air DC 12V / *solenoid valve*. Seluruh rangkaian elektronik ditempatkan di dalam kotak panel tahan air (*waterproof*) agar aman dari kelembaban lingkungan. Diagram blok perangkat keras ditunjukkan pada Gambar 3.2.

![](./images/image4.png)

### Gambar 3.2 Diagram blok rangkaian perangkat keras sistem penyiraman otomatis berbasis ESP32.

b. **Perancangan Mekanik Irigasi Tetes:** Tangki air berkapasitas 20 liter dihubungkan dengan pompa air DC 12V menuju pipa utama dan selang distribusi PE berukuran 4/7 mm. Pada ujung selang di setiap polibag cabai rawit dipasang penetes (*drip emitter*) yang dapat diatur debit tetesannya agar jatuh tepat pada jarak 3–5 cm dari pangkal batang (zona perakaran). Sensor ultrasonik HC-SR04 dipasang secara vertikal di bagian dalam tutup tangki menghadap permukaan air.

c. **Perancangan Perangkat Lunak dan Logika Kontrol:** Pemrograman ESP32 dilakukan menggunakan perangkat lunak Arduino IDE (bahasa C/C++). Logika kendali otomatis menerapkan mekanisme histeresis batas ambang (*threshold*) khusus cabai rawit: apabila pembacaan kelembaban tanah < 50% dan ketinggian air tangki berada di atas batas minimum (≥ 15% kapasitas), maka *relay* aktif untuk membuka aliran irigasi tetes. Penyiraman dihentikan secara otomatis ketika kelembaban tanah mencapai ≥ 70%. Apabila tinggi air tangki < 15%, pompa dinonaktifkan secara protektif untuk mencegah kerusakan (*dry-run*) dan sistem mengirimkan notifikasi peringatan ke aplikasi *smartphone* (Blynk/Firebase). Data seluruh sensor diperbarui pada LCD 16×2 setiap 2 detik dan dikirim ke server IoT setiap 5 detik.

**4. Pengujian dan Karakterisasi Sistem**

Pengujian dan karakterisasi dilakukan secara bertahap untuk memvalidasi performa setiap subsistem sebelum dan selama pengujian lapangan:

a. **Kalibrasi Sensor Kelembaban Tanah, DHT22, dan HC-SR04:** Sensor *Capacitive Soil Moisture v2.0* dikalibrasi dengan membandingkan hasil pembacaan persen kelembaban terhadap alat ukur standar *Soil Moisture Meter* digital pada 10 variasi kadar air tanah (kering hingga jenuh). Sensor DHT22 dibandingkan terhadap *thermohygrometer* terkalibrasi, sedangkan sensor HC-SR04 dibandingkan terhadap pengukuran penggaris/mistar pada ketinggian air 5 cm hingga 35 cm.

b. **Karakterisasi Debit Irigasi Tetes dan Respon Aktuator:** Pengujian dilakukan dengan menampung air keluaran dari masing-masing *emitter* menggunakan gelas ukur selama 5 menit untuk menghitung debit aliran sesuai Persamaan (1) serta memeriksa keseragaman antar-penetes. Selain itu, dilakukan pengujian skenario *threshold* (< 50%, 50%–70%, dan > 70%) serta simulasi tangki air rendah (< 15%) untuk memverifikasi ketepatan aksi *relay* dan proteksi pompa.

c. **Pengujian Konektivitas IoT dan Pengujian Lapangan Komparatif:** Pengujian kualitas layanan IoT meliputi pengukuran waktu tunda (*delay*) pengiriman data dari ESP32 ke dashboard Blynk/Firebase serta tingkat keberhasilan pengiriman paket data selama 24 jam. Selanjutnya, dilakukan pengujian lapangan selama 30 hari menggunakan dua kelompok sampel tanaman cabai rawit dalam polibag (Kelompok A: irigasi tetes otomatis berbasis IoT; Kelompok B: penyiraman manual 2 kali sehari) untuk mencatat total volume air terpakai, kestabilan kelembaban tanah harian, tinggi tanaman (cm), dan jumlah helai daun setiap 5 hari sekali.

**5. Metode Analisis Data**

Data hasil kalibrasi, pengujian teknis, dan pengujian lapangan diolah secara kuantitatif menggunakan perangkat lunak Microsoft Excel dan Python (atau perangkat lunak statistik setara) dengan persamaan evaluasi sebagai berikut:

a. **Galat Relatif (Error) dan Akurasi Sensor:** Tingkat ketelitian pembacaan masing-masing sensor terhadap alat ukur standar dihitung menggunakan Persamaan (4) dan Persamaan (5):

|  |  |
| --- | --- |
| *Error (%) = | (X\_ukur - X\_standar) / X\_standar | × 100%* | (4) |
| *Akurasi (%) = 100% - Rata-rata Error (%)* | (5) |

dengan *X\_ukur* adalah nilai pembacaan sensor pada sistem dan *X\_standar* adalah nilai pengukuran alat pembanding standar. Sistem dinyatakan layak apabila akurasi rata-rata mencapai ≥ 95%.

b. **Efisiensi Penggunaan Air (Water Use Efficiency):** Persentase penghematan air oleh sistem irigasi tetes otomatis berbasis IoT terhadap metode penyiraman manual selama 30 hari dihitung melalui Persamaan (6):

|  |  |
| --- | --- |
| *Efisiensi Air (%) = [ (V\_manual - V\_otomatis) / V\_manual ] × 100%* | (6) |

dengan *V\_manual* adalah total volume air yang digunakan pada penyiraman manual (liter) dan *V\_otomatis* adalah total volume air yang dikonsumsi oleh sistem irigasi tetes otomatis berbasis IoT (liter).

c. **Analisis Kinerja IoT dan Pertumbuhan Tanaman:** Stabilitas kelembaban tanah dianalisis melalui grafik deret waktu (*time-series*) dan simpangan baku terhadap rentang target 50%–70%. Waktu tunda pengiriman data dihitung dari rata-rata selisih waktu kirim ESP32 dan waktu terima pada server IoT. Sementara itu, perbandingan laju pertumbuhan tinggi tanaman dan jumlah daun antara Kelompok A dan Kelompok B dianalisis secara deskriptif kuantitatif untuk mengevaluasi dampak agronomis sistem yang dirancang.
