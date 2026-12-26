# Skrip Presentasi Proposal Skripsi (± 7–8 Menit)

**Judul:** Rancang Bangun Sistem Penyiraman Otomatis Tanaman Cabai Rawit Menggunakan Irigasi Tetes Berbasis *Internet of Things* (IoT)  
**Penyusun:** Addis Rofik Erlangga (NPM: 2023020100032)  
**Program Studi:** Teknik Informatika, Fakultas Teknik, Universitas Islam Madura  
**Estimasi Durasi:** ± 7–8 Menit (kecepatan bicara normal ~120–130 kata/menit)

---

## Slide 1 — Judul & Pembukaan (± 30 detik)

> "Assalamu’alaikum warahmatullahi wabarakatuh. Yang terhormat Bapak/Ibu dosen pembimbing dan Bapak/Ibu dosen penguji. Perkenalkan, saya **Addis Rofik Erlangga** dengan NPM **2023020100032**, mahasiswa Program Studi Teknik Informatika, Fakultas Teknik, Universitas Islam Madura. Pada kesempatan ini, izinkan saya mempresentasikan proposal skripsi saya yang berjudul **‘Rancang Bangun Sistem Penyiraman Otomatis Tanaman Cabai Rawit Menggunakan Irigasi Tetes Berbasis *Internet of Things* (IoT)’**."

---

## Slide 2 — Latar Belakang & Urgensi Masalah (± 50 detik)

> "Penelitian ini dilatarbelakangi oleh tingginya nilai strategis komoditas cabai rawit (*Capsicum frutescens L.*) di Indonesia. Menurut penelitian **Budiani dkk. (2024)** dan **Aryani dkk. (2022)**, tingkat konsumsi cabai rawit mencapai sekitar **4 kilogram per kapita per tahun**, namun produktivitasnya sangat bergantung pada kestabilan kadar air tanah.
>
> Pada praktik budidaya konvensional, sebagaimana diungkapkan dalam penelitian **Satria dkk. (2026)** dan **Belen dkk. (2026)**, penyiraman masih dilakukan secara manual berdasarkan perkiraan visual petani dengan jadwal dan volume yang tetap. Cara ini tidak responsif terhadap perubahan kelembaban tanah secara *real-time*, sehingga tanaman rawan mengalami cekaman kekeringan maupun *overwatering* yang memicu busuk akar dan kerontokan bakal bunga. Selain itu, studi **Prehata dkk. (2026)** juga menegaskan bahwa penyiraman konvensional menimbulkan pemborosan air dan tingginya beban tenaga kerja."

---

## Slide 3 — Kebutuhan Optimal Cabai Rawit & Potensi Irigasi Tetes (± 45 detik)

> "Berdasarkan penelitian **Samsu dkk. (2025)**, agar proses fisiologis, pembungaan, dan pembentukan buah berlangsung baik, tanaman cabai rawit membutuhkan kelembaban tanah optimal pada kisaran **50 hingga 70 persen**.
>
> Untuk menjaga kestabilan tersebut sekaligus menghemat air, metode irigasi tetes (*drip irrigation*) menjadi pilihan yang sangat efektif. Menurut penelitian **Muslim (2025)**, irigasi tetes mampu mencapai efisiensi penggunaan air sebesar **80 hingga 95 persen** dibandingkan penyiraman tradisional karena air dialirkan perlahan langsung ke zona perakaran. Sejalan dengan itu, penelitian **As’ari dan Qiram** membuktikan secara empiris bahwa irigasi tetes meningkatkan laju pertumbuhan bibit cabai rawit. Namun, karena masih dioperasikan secara manual, petani tetap harus membuka-tutup katup sendiri dan belum dapat menjamin kesesuaian volume tetesan dengan kondisi aktual tanah."

---

## Slide 4 — Celah Penelitian Terdahulu (*Research Gap*) (± 60 detik)

> "Berdasarkan tinjauan terhadap 20 jurnal terdahulu, kami memetakan empat celah penelitian utama yang menjadi dasar perancangan sistem ini:
>
> **Pertama**, dari sisi komoditas. Penelitian **Anugrah dkk. (2021)** dan **Tarigan dkk. (2023)** telah berhasil menerapkan irigasi tetes IoT—bahkan Tarigan dkk. mencapai akurasi kelembaban **98,2 persen**—begitu pula **Saputra dan Suryono (2024)** serta **Sutikno dkk. (2025)**, namun seluruhnya masih diterapkan pada tanaman terung dan jagung yang kebutuhan airnya berbeda dengan cabai rawit.
>
> **Kedua**, dari sisi aktuasi irigasi tetes pada cabai rawit. Penelitian **Komaling dkk. (2026)** baru terbatas pada pemantauan suhu dan kelembaban tanah melalui NodeMCU dan Telegram tanpa dilengkapi pompa irigasi tetes otomatis. Sementara itu, penelitian **Akbar dkk. (2025)**, **Syammarta dkk. (2025)**, dan **Firdaus dkk. (2026)** sudah membangun penyiraman otomatis cabai berbasis ESP32, tetapi belum mengkarakterisasi debit penetes dan efisiensi distribusi irigasi tetes secara terukur.
>
> **Ketiga**, dari sisi ketahanan sensor. Menurut **Budiani dkk. (2024)** dan **Komaling dkk. (2026)**, penggunaan sensor **DHT11** memiliki keterbatasan resolusi sehingga disarankan ditingkatkan ke **DHT22**. Demikian pula sensor kelembaban tanah resistif **YL-69** yang masih digunakan pada beberapa purwarupa sebelumnya rentan mengalami korosi elektroda ketika terendam terus-menerus.
>
> **Keempat**, dari sisi keamanan tangki air. Penelitian **Fajar dkk. (2023)** menemukan bahwa ketika air tangki habis tanpa peringatan, kelembaban tanah turun drastis hingga **29 persen**, sehingga **Fajar dkk. (2023)** dan **Prehata dkk. (2026)** menyarankan penambahan sensor pemantau ketinggian air tangki."

---

## Slide 5 — Tiga Kebaruan Utama Sistem (± 45 detik)

> "Untuk menutup keempat celah penelitian tersebut, penelitian ini menghadirkan tiga kebaruan yang terintegrasi dalam satu purwarupa:
>
> **Pertama**, penggunaan sensor **Capacitive Soil Moisture v2.0** yang tahan korosi dan dikalibrasi khusus pada rentang optimal cabai rawit **50 hingga 70 persen**, dipadukan dengan sensor **DHT22** yang lebih presisi—sebagai jawaban atas rekomendasi penelitian **Budiani dkk. (2024)**.
>
> **Kedua**, integrasi sensor ultrasonik **HC-SR04** pada tangki penampung air beserta notifikasi otomatis untuk mencegah kondisi tangki kosong atau *dry-run* pada pompa—sebagai tindak lanjut langsung dari temuan **Fajar dkk. (2023)** dan **Prehata dkk. (2026)**.
>
> **Ketiga**, penyediaan **antarmuka ganda**, yaitu layar lokal **LCD 16×2 I2C** di lahan sekaligus platform IoT jarak jauh berbasis **Blynk atau Firebase**, sehingga pemantauan tetap berjalan baik meskipun koneksi internet di lahan sedang tidak stabil."

---

## Slide 6 — Rumusan Masalah, Tujuan, & Target Kinerja (± 45 detik)

> "Dari celah tersebut, penelitian ini merumuskan empat fokus utama sekaligus target kinerja yang terukur:
>
> **Pertama**, merancang dan membangun sistem penyiraman otomatis irigasi tetes berbasis **ESP32** dengan sensor *Capacitive Soil Moisture v2.0*, DHT22, dan HC-SR04.
>
> **Kedua**, menguji kalibrasi ketiga sensor terhadap alat ukur standar dengan target akurasi **minimal 95 persen** atau galat relatif maksimal 5 persen, mengacu pada capaian sensor terkalibrasi di studi **Tarigan dkk. (2023)**.
>
> **Ketiga**, menguji respon kendali otomatis dalam menjaga kelembaban tanah tetap stabil di rentang **50 hingga 70 persen**—sesuai target **Samsu dkk. (2025)**—dengan waktu tunda pengiriman data IoT di bawah **5 detik**.
>
> **Keempat**, membandingkan efisiensi penggunaan air dan pertumbuhan vegetatif tanaman cabai rawit antara metode irigasi tetes otomatis dan penyiraman manual."

---

## Slide 7 — Arsitektur Tiga Lapisan IoT (± 45 detik)

> "Secara arsitektural, sistem dirancang dalam tiga lapisan fungsional yang saling terhubung:
>
> Pertama, **Lapisan Persepsi**, terdiri dari sensor *Capacitive Soil Moisture v2.0* untuk membaca kadar air media tanam, **DHT22** untuk suhu dan kelembaban udara mikro, serta **HC-SR04** untuk mengukur sisa ketinggian air tangki.
>
> Kedua, **Lapisan Kendali dan Aktuasi**, berpusat pada mikrokontroler **ESP32** dengan ADC 12-bit dan Wi-Fi terintegrasi. ESP32 memproses data sensor untuk mengendalikan modul *relay* 5V yang menggerakkan pompa DC 12V atau *solenoid valve* ke jaringan pipa irigasi tetes, sekaligus menampilkan status terkini di **LCD 16×2 I2C**.
>
> Ketiga, **Lapisan *Cloud* dan Aplikasi**, di mana data telemetri dikirim ke platform **Blynk atau Firebase** untuk divisualisasikan dalam grafik *real-time* pada *smartphone*, lengkap dengan kendali manual jarak jauh dan notifikasi peringatan."

---

## Slide 8 — Logika Kendali *Threshold* & Proteksi Pompa (± 45 detik)

> "Logika pengoperasian pompa menggunakan metode *threshold* histeresis untuk menjaga kestabilan air tanah dan mencegah keausan *relay*:
>
> Ketika kelembaban tanah terbaca **di bawah 50 persen** dan kapasitas air tangki mencukupi, *relay* akan aktif mengalirkan air melalui selang PE dan penetes (*emitter*) langsung ke sekitar perakaran cabai rawit. Sebaliknya, ketika kelembaban tanah telah mencapai **70 persen atau lebih**, pompa otomatis berhenti untuk menghindari genangan dan pembusukan akar.
>
> Untuk proteksi perangkat, apabila sensor HC-SR04 mendeteksi volume air tangki **di bawah 15 persen**, sistem menonaktifkan pompa secara protektif agar pompa tidak bekerja kering, lalu mengirimkan notifikasi pengisian ulang air ke *smartphone* pengguna."

---

## Slide 9 — Metode, Prosedur, & Pengujian Lapangan (± 50 detik)

> "Penelitian ini menggunakan metode eksperimental dan rancang bangun melalui enam tahapan, mulai dari studi literatur, perancangan skematik dan mekanik irigasi tetes, fabrikasi purwarupa pada polibag cabai rawit, hingga kalibrasi sensor terhadap *soil moisture meter* dan *thermohygrometer* standar.
>
> Selanjutnya dilakukan **pengujian lapangan komparatif selama 30 hari** dengan dua kelompok tanaman: **Kelompok A** menggunakan sistem irigasi tetes otomatis berbasis IoT, dan **Kelompok B** sebagai kontrol menggunakan penyiraman manual dua kali sehari. Pada tahap akhir, dilakukan analisis data kuantitatif meliputi akurasi sensor, debit *emitter*, *delay* pengiriman IoT, persentase penghematan volume air, serta laju pertumbuhan tinggi tanaman dan jumlah daun cabai rawit."

---

## Slide 10 — Penutup (± 20 detik)

> "Demikian pemaparan proposal skripsi yang dapat saya sampaikan. Besar harapan saya untuk memperoleh saran, kritik, dan masukan dari Bapak dan Ibu dosen pembimbing serta penguji demi penyempurnaan penelitian ini. Atas perhatiannya, saya ucapkan terima kasih. Wassalamu’alaikum warahmatullahi wabarakatuh."

---

## Ringkasan Cepat Sitasi untuk Sesi Tanya-Jawab (Q&A)

| Topik Pertanyaan Penguji | Rujukan Siap Jawab |
| :--- | :--- |
| Mengapa memilih rentang kelembaban **50–70%**? | Menurut **Samsu dkk. (2025)**, rentang optimal cabai rawit adalah 50%–70%. |
| Mengapa memakai **irigasi tetes**, bukan penyiraman biasa? | **Muslim (2025)** mencatat efisiensi air 80%–95%; **As’ari & Qiram** membuktikan irigasi tetes meningkatkan laju pertumbuhan bibit cabai rawit. |
| Mengapa **Capacitive v2.0** & **DHT22**, bukan YL-69 & DHT11? | **Budiani dkk. (2024)** menyarankan peningkatan dari DHT11 ke DHT22; YL-69 bersifat resistif sehingga rentan korosi elektrolisis saat tertanam lama. |
| Mengapa perlu sensor tangki **HC-SR04**? | **Fajar dkk. (2023)** menemukan kelembaban tanah turun ke 29% saat tangki kosong tanpa peringatan; bersama **Prehata dkk. (2026)** disarankan sensor level tangki. |
| Apa bedanya dengan penelitian **Komaling dkk. (2026)** & **Tarigan dkk. (2023)**? | **Komaling dkk. (2026)** hanya monitoring (tanpa aktuasi irigasi tetes), sedangkan **Tarigan dkk. (2023)** objeknya terong ungu, bukan cabai rawit. |

---

## Catatan Persiapan Sidang
- **Revisi Draf Proposal (Bab 3 Bagian B)**: Pada [`proposal/03_bab_3_metodologi_penelitian.md`](../proposal/03_bab_3_metodologi_penelitian.md) (dan `.docx`-nya), tempat pelaksanaan masih tertulis *Laboratorium Instrumentasi dan Komputasi, Departemen Fisika, FMIPA, Universitas Negeri Malang* — pastikan disesuaikan menjadi **Universitas Islam Madura** agar konsisten dengan halaman sampul.
- **Latihan Tempo**: Bacalah skrip sambil memakai *timer* agar durasi tetap nyaman di kisaran **7–8 menit** tanpa terburu-buru saat menyebut nama peneliti.
