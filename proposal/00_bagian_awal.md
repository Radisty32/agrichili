**PROPOSAL SKRIPSI**

**RANCANG BANGUN SISTEM PENYIRAMAN OTOMATIS TANAMAN CABAI RAWIT MENGGUNAKAN IRIGASI TETES BERBASIS INTERNET OF THINGS (IoT)**

**![](./images/image1.png)**

**DISUSUN OLEH**

**ADDIS ROFIK ERLANGGA**

**NPM : 2023020100032**

**PROGRAM STUDI TEKNIK INFORMATIKA**

**FAKULTAS TEKNIK**

**UNIVERSITAS ISLAM MADURA**

**2026/2027**

**RINGKASAN**

Cabai rawit (*Capsicum frutescens L.*) merupakan komoditas hortikultura bernilai ekonomi tinggi di Indonesia yang sangat sensitif terhadap ketersediaan air tanah, dengan rentang kelembaban tanah optimal sebesar 50%–70%. Praktik penyiraman konvensional secara manual masih banyak menghadapi kendala berupa ketidaktepatan waktu dan volume pemberian air, pemborosan air, serta tingginya kebutuhan tenaga kerja. Di sisi lain, berbagai penelitian sistem irigasi berbasis *Internet of Things* (IoT) sebelumnya masih memiliki sejumlah celah, antara lain penggunaan sensor kelembaban tanah resistif (YL-69) yang rentan korosi, sensor suhu DHT11 dengan akurasi terbatas, ketiadaan integrasi sensor ketinggian air tangki yang berisiko menyebabkan kekosongan air pada sistem irigasi tetes, serta belum terintegrasinya mekanisme distribusi irigasi tetes terkalibrasi khusus untuk cabai rawit dengan tampilan lokal dan pemantauan jarak jauh secara bersamaan. Penelitian ini bertujuan merancang, membangun, dan menguji sistem penyiraman otomatis tanaman cabai rawit menggunakan metode irigasi tetes berbasis IoT yang mampu menjaga kelembaban tanah pada rentang optimal 50%–70% serta meningkatkan efisiensi penggunaan air. Metode penelitian meliputi tahap studi literatur, perancangan perangkat keras dan lunak menggunakan mikrokontroler ESP32, sensor *Capacitive Soil Moisture v2.0*, sensor suhu dan kelembaban udara DHT22, sensor ultrasonik HC-SR04 untuk pemantauan ketinggian air tangki, modul *relay* 5V sebagai pengendali pompa DC/*solenoid valve* pada jaringan irigasi tetes, LCD 16×2 I2C sebagai tampilan lokal, serta platform IoT (Blynk/Firebase) untuk pemantauan dan notifikasi *real-time*. Pengujian dilakukan melalui kalibrasi sensor terhadap alat ukur standar, pengujian respon aktuator berdasarkan *threshold* kelembaban tanah, evaluasi kualitas konektivitas IoT, serta perbandingan efisiensi penggunaan air dan pertumbuhan vegetatif tanaman cabai rawit antara metode irigasi tetes otomatis dan penyiraman manual.

**Kata kunci:** cabai rawit, irigasi tetes, *Internet of Things*, ESP32, *capacitive soil moisture*.

**DAFTAR ISI**

**Halaman**

**HALAMAN SAMPUL i**

**LEMBAR PERSETUJUAN ii**

**RINGKASAN iii**

**DAFTAR ISI iv**

**BAB 1. PENDAHULUAN 1**

A. Latar Belakang 1

B. Rumusan Masalah 4

C. Hipotesis Penelitian 4

D. Manfaat Penelitian 5

E. Ruang Lingkup Penelitian 5

F. Definisi Operasional 6

**BAB 2. TINJAUAN PUSTAKA 7**

A. Tanaman Cabai Rawit (Capsicum frutescens L.) 7

B. Sistem Irigasi Tetes (Drip Irrigation) 8

C. Internet of Things (IoT) dalam Pertanian Presisi 9

D. Komponen Perangkat Keras dan Prinsip Kerja Sensor 9

E. Arsitektur Sistem Monitoring dan Kendali Otomatis 12

F. Penelitian Terdahulu dan Celah Penelitian 13

**BAB 3. METODOLOGI PENELITIAN 16**

A. Rancangan Penelitian 16

B. Tempat dan Waktu Penelitian 16

C. Prosedur Penelitian 17

1. Alat dan Bahan 17

2. Variabel Penelitian 19

3. Perancangan dan Fabrikasi Sistem 20

4. Pengujian dan Karakterisasi Sistem 22

5. Metode Analisis Data 23

**DAFTAR PUSTAKA 25**
