# Skrip Presentasi Proposal Skripsi (± 7 Menit)

**Judul:** Rancang Bangun Sistem Penyiraman Otomatis Tanaman Cabai Rawit Menggunakan Irigasi Tetes Berbasis *Internet of Things* (IoT)  
**Penyusun:** Addis Rofik Erlangga (NPM: 2023020100032)  
**Program Studi:** Teknik Informatika, Fakultas Teknik, Universitas Islam Madura  
**Estimasi Durasi:** ± 7 Menit (kecepatan bicara normal ~120–130 kata/menit)

---

## Slide 1 — Judul & Pembukaan (± 30 detik)

> "Assalamu’alaikum warahmatullahi wabarakatuh. Yang terhormat Bapak/Ibu dosen pembimbing dan dosen penguji. Perkenalkan, saya **Addis Rofik Erlangga** dengan NPM **2023020100032**, mahasiswa Program Studi Teknik Informatika, Fakultas Teknik, Universitas Islam Madura. Pada kesempatan kali ini, izinkan saya mempresentasikan proposal skripsi saya yang berjudul **‘Rancang Bangun Sistem Penyiraman Otomatis Tanaman Cabai Rawit Menggunakan Irigasi Tetes Berbasis *Internet of Things* (IoT)’**."

---

## Slide 2 — Latar Belakang & Urgensi Masalah (± 45 detik)

> "Penelitian ini dilatarbelakangi oleh pentingnya cabai rawit (*Capsicum frutescens L.*) sebagai komoditas hortikultura strategis di Indonesia dengan tingkat konsumsi mencapai 4 kilogram per kapita per tahun. Namun, cabai rawit sangat sensitif terhadap ketersediaan air tanah. Pada praktik budidaya konvensional, penyiraman masih dilakukan secara manual dengan jadwal dan volume yang tetap berdasarkan perkiraan visual petani. Cara ini tidak responsif terhadap fluktuasi kelembaban tanah secara *real-time*, sehingga tanaman rawan mengalami kekeringan atau justru kelebihan air yang memicu busuk akar, sekaligus menyebabkan pemborosan air dan tingginya beban tenaga kerja."

---

## Slide 3 — Kebutuhan Optimal Cabai Rawit & Potensi Irigasi Tetes (± 40 detik)

> "Untuk tumbuh optimal, tanaman cabai rawit membutuhkan kelembaban tanah pada rentang **50 hingga 70 persen** dan suhu lingkungan sekitar **24 hingga 30 derajat Celsius**. Di sisi lain, metode irigasi tetes (*drip irrigation*) terbukti secara ilmiah mampu mencapai efisiensi penggunaan air sebesar **80 hingga 95 persen** dibandingkan penyiraman tradisional, karena air dialirkan langsung secara perlahan ke zona perakaran sehingga menekan penguapan. Namun, agar penyiraman benar-benar sesuai kebutuhan aktual tanah, irigasi tetes ini perlu diotomatisasi dengan teknologi IoT."

---

## Slide 4 — Celah Penelitian Terdahulu (± 50 detik)

> "Berdasarkan kajian terhadap 20 jurnal terdahulu dalam rentang tahun 2021 hingga 2026, kami mengidentifikasi beberapa celah penelitian. Pertama, penelitian Anugrah (2021) dan Tarigan (2023) telah menerapkan irigasi tetes IoT, tetapi pada tanaman terung, bukan cabai rawit. Kedua, As'ari dan Qiram (2023) membuktikan irigasi tetes mempercepat pertumbuhan cabai rawit, namun masih dioperasikan secara manual. Ketiga, penelitian Fajar dkk. (2023) menemukan bahwa saat air tangki habis tanpa peringatan, kelembaban tanah turun drastis hingga 29 persen. Keempat, studi pada cabai rawit seperti Budiani (2024), Komaling (2026), dan Dani (2026) masih memiliki keterbatasan pada penggunaan sensor DHT11, sensor kelembaban resistif YL-69 yang rentan korosi, atau belum mengintegrasikan aktuasi irigasi tetes dengan pemantauan tangki air."

---

## Slide 5 — Tiga Kebaruan Utama Sistem (± 40 detik)

> "Untuk menutup celah penelitian tersebut, penelitian ini menawarkan tiga kebaruan utama yang terintegrasi. Pertama, penggunaan sensor **Capacitive Soil Moisture v2.0** yang anti-korosi dan dikalibrasi khusus pada rentang optimal cabai rawit, dipadukan dengan sensor suhu dan kelembaban udara **DHT22**. Kedua, penambahan sensor ultrasonik **HC-SR04** pada tangki air untuk proteksi pompa agar tidak bekerja dalam kondisi kering (*dry-run*). Ketiga, penyediaan **antarmuka ganda** berupa layar lokal **LCD 16×2 I2C** di lahan dan aplikasi IoT jarak jauh agar sistem tetap andal meski koneksi internet terganggu."

---

## Slide 6 — Rumusan Masalah & Target Kinerja (± 45 detik)

> "Berdasarkan hal tersebut, terdapat empat rumusan masalah sekaligus target kinerja dalam penelitian ini. Pertama, merancang dan membangun sistem penyiraman otomatis irigasi tetes berbasis ESP32 dengan ketiga sensor tersebut. Kedua, menguji kalibrasi sensor dengan target akurasi minimal **95 persen** atau galat relatif maksimal 5 persen. Ketiga, menguji respon kendali otomatis untuk menjaga kelembaban tanah stabil di rentang **50 hingga 70 persen** dengan waktu tunda pengiriman data IoT di bawah **5 detik**. Keempat, membandingkan efisiensi penggunaan air dan pertumbuhan vegetatif cabai rawit antara metode otomatis dan manual."

---

## Slide 7 — Arsitektur Tiga Lapisan IoT (± 45 detik)

> "Secara garis besar, sistem dirancang dalam tiga lapisan arsitektur. Pada **Lapisan Persepsi**, terdapat sensor Capacitive Soil Moisture v2.0, DHT22, dan ultrasonik HC-SR04 yang membaca kondisi media tanam, iklim mikro, dan kapasitas tangki. Data tersebut dikirim ke **Lapisan Kendali dan Aktuasi** yang berpusat pada mikrokontroler **ESP32** dengan ADC 12-bit dan Wi-Fi terintegrasi, untuk menggerakkan modul relay 5V, pompa DC atau *solenoid valve* pada jaringan irigasi tetes, serta menampilkan data pada LCD 16×2. Selanjutnya, pada **Lapisan Cloud dan Aplikasi**, data dikirim ke Blynk atau Firebase untuk pemantauan grafik *real-time* di *smartphone* dan pengiriman notifikasi peringatan."

---

## Slide 8 — Logika Kendali & Proteksi Pompa (± 45 detik)

> "Mekanisme operasi sistem menggunakan logika histeresis batas ambang (*threshold*) yang aman bagi tanaman dan perangkat. Apabila kelembaban tanah terbaca **di bawah 50 persen** dan air tangki mencukupi, relay akan aktif mengalirkan air melalui selang PE dan penetes (*emitter*) tepat ke sekitar akar cabai rawit. Ketika kelembaban mencapai **70 persen atau lebih**, pompa akan berhenti otomatis untuk mencegah *overwatering*. Sementara itu, jika sensor HC-SR04 mendeteksi volume air tangki **di bawah 15 persen**, pompa akan dinonaktifkan secara protektif dan sistem segera mengirimkan notifikasi peringatan ke pengguna."

---

## Slide 9 — Tahapan Pelaksanaan & Pengujian (± 50 detik)

> "Penelitian ini menggunakan metode eksperimental dan rancang bangun melalui lima tahapan utama. Dimulai dari tahap **perancangan** skematik dan mekanik irigasi tetes, dilanjutkan **fabrikasi** dan instalasi pada polibag cabai rawit, lalu **kalibrasi** sensor terhadap alat ukur standar hingga mencapai target akurasi minimal 95 persen. Tahap keempat adalah **pengujian lapangan komparatif selama 30 hari**, membandingkan kelompok tanaman dengan irigasi tetes IoT melawan kelompok kontrol penyiraman manual dua kali sehari. Terakhir, pada tahap **analisis data**, kami mengevaluasi galat sensor, debit penetes, *delay* IoT, persentase efisiensi air, serta pertumbuhan tinggi tanaman dan jumlah daun."

---

## Slide 10 — Penutup (± 20 detik)

> "Demikian pemaparan proposal skripsi yang dapat saya sampaikan. Besar harapan saya untuk mendapatkan saran, kritik, dan masukan yang membangun dari Bapak dan Ibu dosen penguji demi penyempurnaan penelitian ini. Atas perhatiannya saya ucapkan terima kasih. Wassalamu’alaikum warahmatullahi wabarakatuh."

---

## Catatan Persiapan Sidang
- **Revisi Dokumen Word:** Pada Bab 3 bagian B (Tempat dan Waktu Penelitian) di draf proposal Word, pastikan nama instansi sudah diubah menjadi **Universitas Islam Madura** agar konsisten dengan halaman sampul.
- **Latihan Tempo:** Gunakan *timer* saat latihan membaca skrip ini agar ritme bicara tetap tenang dan selesai tepat di kisaran 6,5–7 menit.