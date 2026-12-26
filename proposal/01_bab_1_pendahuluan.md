# **BAB 1**

**PENDAHULUAN**

## A. Latar Belakang

Sektor pertanian Indonesia menghadapi tantangan ganda berupa meningkatnya kebutuhan pangan nasional dan semakin terbatasnya ketersediaan sumber daya air akibat variabilitas iklim serta fenomena kekeringan seperti El Nino [1], [2]. Salah satu komoditas hortikultura strategis yang bernilai ekonomi tinggi dan sangat dibutuhkan masyarakat Indonesia adalah cabai rawit (*Capsicum frutescens L.*), dengan tingkat konsumsi mencapai sekitar 4 kg/kapita/tahun [3], [4]. Tanaman cabai rawit dapat dibudidayakan di dataran rendah maupun dataran tinggi hingga ketinggian optimal 100–500 mdpl, bahkan pada lahan terbatas di perkotaan menggunakan media pot atau polibag [3], [4], [5]. Namun demikian, produktivitas cabai rawit sangat bergantung pada kestabilan iklim mikro dan kadar air tanah. Tanaman cabai rawit membutuhkan kelembaban tanah optimal pada kisaran 50%–70% agar proses fisiologis, pembungaan, dan pembentukan buah berlangsung optimal [5].

Pada praktik budidaya konvensional, penyiraman tanaman cabai rawit umumnya masih dilakukan secara manual berdasarkan perkiraan visual petani dengan jadwal dan volume air yang tetap [6], [7]. Metode penyiraman manual tersebut tidak responsif terhadap fluktuasi kondisi kelembaban tanah dan suhu lingkungan secara *real-time* [6]. Akibatnya, tanaman sering mengalami cekaman kekeringan (kekurangan air) yang menghambat pertumbuhan vegetatif, atau sebaliknya mengalami kelebihan air (*overwatering*) yang memicu pembusukan akar serta meningkatkan kerentanan terhadap penyakit dan kerontokan bakal bunga [4], [7]. Selain itu, penyiraman konvensional menyebabkan pemborosan air yang signifikan akibat penguapan dan limpasan permukaan serta membutuhkan tenaga kerja dan waktu pemantauan yang besar [8], [9].

Untuk mengatasi pemborosan air tersebut, metode irigasi tetes (*drip irrigation*) telah terbukti menjadi salah satu solusi pengairan paling efisien di sektor pertanian modern. Irigasi tetes mengalirkan air secara perlahan dan terukur langsung ke zona perakaran tanaman melalui pipa distribusi dan penetes (*emitter*), sehingga mampu mencapai efisiensi penggunaan air sebesar 80%–95% dibandingkan metode penyiraman tradisional [1]. Penerapan irigasi tetes pada bibit tanaman cabai rawit juga terbukti secara empiris mampu menjaga kestabilan kelembaban tanah dan meningkatkan laju pertumbuhan tanaman di tengah gangguan pasokan air [2]. Meskipun demikian, apabila sistem irigasi tetes masih dioperasikan secara manual tanpa sensor dan kendali otomatis, petani tetap harus membuka dan menutup katup secara langsung serta belum dapat menjamin kesesuaian volume tetesan dengan kadar air tanah aktual [2], [10].

Perkembangan teknologi *Internet of Things* (IoT) membuka peluang besar untuk mengotomatisasi sistem irigasi sekaligus menyediakan pemantauan kondisi lahan secara *real-time* dari jarak jauh [11], [12]. Sejumlah penelitian terdahulu telah mengembangkan sistem irigasi otomatis berbasis IoT dengan berbagai pendekatan. Penelitian Tarigan dkk. [13], Anugrah dkk. [14], Saputra & Suryono [15], Sutikno dkk. [16], serta Fajar dkk. [17]berhasil merancang sistem irigasi tetes otomatis berbasis IoT menggunakan NodeMCU ESP8266 maupun ESP32 dengan tingkat akurasi sensor kelembaban tanah mencapai 98,2% [13]. Namun, seluruh penelitian tersebut masih diterapkan pada komoditas selain cabai rawit, yakni tanaman terong ungu [13], [14]dan tanaman jagung [15],[16], [17], yang memiliki karakteristik kebutuhan air dan profil perakaran berbeda dengan cabai rawit.

Di sisi lain, penelitian IoT yang telah secara spesifik berfokus pada tanaman cabai rawit masih menyisakan beberapa celah penelitian (*research gap*) yang penting untuk disempurnakan. Pertama, dari sisi mekanisme aktuasi dan distribusi air, penelitian Komaling dkk.[18] baru terbatas pada sistem pemantauan suhu dan kelembaban tanah cabai rawit berbasis NodeMCU ESP8266 dan notifikasi Telegram tanpa dilengkapi sistem aktuasi irigasi tetes otomatis. Sementara itu, penelitian Akbar dkk. [19], Syammarta dkk. [20], Belen dkk. [7], dan Firdaus dkk. [12]telah menerapkan penyiraman otomatis cabai berbasis ESP32, tetapi masih menggunakan pola penyiraman curah konvensional atau berfokus pada miniatur *greenhouse* tanpa karakterisasi debit dan efisiensi distribusi irigasi tetes yang terukur. Kedua, dari sisi ketahanan dan akurasi sensor, penelitian Dani dkk. [6] masih menggunakan sensor kelembaban tanah tipe resistif YL-69 yang rentan mengalami korosi elektroda akibat reaksi elektrolisis ketika terendam terus-menerus di tanah lembab, sedangkan Budiani dkk. [3] dan Komaling dkk. [18] masih menggunakan sensor DHT11 yang memiliki resolusi lebih rendah sehingga disarankan untuk ditingkatkan menggunakan sensor DHT22 [3]. Selain itu, penelitian Hartawan dkk. [10]dan Prehata dkk.[8] menegaskan bahwa penentuan batas ambang (*threshold*) penyiraman yang spesifik serta kalibrasi sensor secara akurat masih menjadi tantangan utama agar katup atau pompa bekerja presisi.

Ketiga, pada sistem irigasi tetes berbasis penampung air, ketiadaan pemantauan ketersediaan air tangki menjadi kelemahan operasional yang krusial. Fajar dkk. [17] menemukan bahwa ketika air pada tangki habis dan irigasi tetes terhenti tanpa peringatan, kelembaban tanah turun drastis hingga 29%, sehingga sangat disarankan penambahan sensor pemantau ketinggian air tangki [8], [17]. Keterbatasan lain juga terlihat pada ketergantungan penuh terhadap koneksi internet yang dapat mengganggu pemantauan jika tidak dilengkapi tampilan lokal di lapangan [18]. Meskipun Samsu dkk. [5] dan Pertiwi dkk.[11] telah mengimplementasikan *drip irrigation* berbasis IoT pada cabai dengan pemantauan web, sistem tersebut belum mengintegrasikan sensor kelembaban tanah kapasitif anti-korosi, sensor suhu/kelembaban udara DHT22, sensor ultrasonik pemantau tangki air, dan layar lokal LCD 16×2 secara terpadu.

Berdasarkan uraian permasalahan dan celah penelitian tersebut, penelitian skripsi ini memfokuskan pada rancang bangun sistem penyiraman otomatis tanaman cabai rawit menggunakan metode irigasi tetes berbasis IoT yang terintegrasi. Sistem dirancang menggunakan mikrokontroler ESP32, sensor *Capacitive Soil Moisture v2.0* yang tahan korosi dan terkalibrasi khusus pada rentang optimal cabai rawit (50%–70%), sensor suhu dan kelembaban udara DHT22, sensor ultrasonik HC-SR04 untuk memantau kapasitas air tangki penampung beserta notifikasi otomatis, aktuator pompa DC/*solenoid valve* yang mengalirkan air ke jaringan pipa dan *emitter* irigasi tetes, serta antarmuka ganda berupa LCD 16×2 I2C di lokasi dan aplikasi pemantauan *real-time* berbasis IoT (Blynk/Firebase). Dengan posisi penelitian ini, sistem diharapkan mampu menutup kelemahan penelitian sebelumnya sekaligus menghasilkan purwarupa irigasi presisi yang andal, hemat air, dan mudah dioperasikan pada budidaya cabai rawit.

## B. Rumusan Masalah

Berdasarkan latar belakang dan celah penelitian yang telah diuraikan, rumusan masalah dalam penelitian ini adalah sebagai berikut:

1. Bagaimana merancang dan membangun sistem penyiraman otomatis tanaman cabai rawit (*Capsicum frutescens L.*) menggunakan metode irigasi tetes berbasis *Internet of Things* (IoT) dengan mikrokontroler ESP32, sensor *Capacitive Soil Moisture v2.0*, DHT22, dan HC-SR04?

2. Bagaimana tingkat akurasi hasil kalibrasi sensor kelembaban tanah, sensor suhu dan kelembaban udara, serta sensor ketinggian air tangki pada sistem yang dirancang?

3. Bagaimana kinerja respon kendali penyiraman otomatis irigasi tetes dalam menjaga kestabilan kelembaban tanah tanaman cabai rawit pada rentang optimal 50%–70% serta kinerja pemantauan jarak jauh berbasis IoT?

4. Bagaimana perbandingan efisiensi penggunaan air dan pertumbuhan vegetatif tanaman cabai rawit antara sistem irigasi tetes otomatis berbasis IoT dan metode penyiraman manual?

## C. Hipotesis Penelitian

Berdasarkan rumusan masalah dan kajian pustaka mengenai irigasi tetes serta teknologi IoT, hipotesis yang diajukan dalam penelitian ini adalah sebagai berikut:

1. Sistem penyiraman otomatis berbasis ESP32 yang terintegrasi dengan sensor *Capacitive Soil Moisture v2.0*, DHT22, HC-SR04, jaringan irigasi tetes, LCD 16×2 I2C, dan platform IoT dapat dirancang dan berfungsi secara otomatis maupun manual jarak jauh secara *real-time*.

2. Hasil kalibrasi sensor *Capacitive Soil Moisture v2.0*, DHT22, dan HC-SR04 terhadap alat ukur pembanding standar diperkirakan memiliki tingkat akurasi ≥ 95% (galat relatif ≤ 5%), selaras dengan performa sensor terkalibrasi pada studi irigasi IoT sebelumnya [13].

3. Kendali otomatis berbasis batas ambang (*threshold*) mampu mengaktifkan irigasi tetes ketika kelembaban tanah < 50% dan menghentikannya ketika mencapai ≥ 70%, sehingga menjaga kelembaban media tanam tetap stabil pada kisaran optimal cabai rawit dengan waktu tunda pengiriman data IoT di bawah 5 detik.

4. Penerapan sistem irigasi tetes otomatis berbasis IoT diperkirakan mampu menghemat penggunaan air secara signifikan dibandingkan metode penyiraman manual sekaligus mendukung pertumbuhan vegetatif (tinggi tanaman dan jumlah daun) cabai rawit yang lebih baik [1], [2]

## D. Manfaat Penelitian

Hasil penelitian ini diharapkan dapat memberikan kontribusi baik secara teoretis maupun praktis sebagai berikut:

1. **Manfaat Teoretis:** Menambah khazanah ilmu pengetahuan di bidang fisika instrumentasi, komputasi, dan pertanian presisi (*smart farming*), khususnya mengenai kalibrasi sensor kapasitif, karakterisasi debit irigasi tetes, dan integrasi arsitektur IoT multi-sensor pada budidaya cabai rawit.

2. **Manfaat Praktis bagi Petani dan Masyarakat:** Menyediakan purwarupa alat penyiraman otomatis hemat air yang terjangkau dan mudah dipantau melalui *smartphone* maupun layar lokal, sehingga mengurangi beban kerja manual dan risiko gagal panen akibat ketidakteraturan penyiraman.

3. **Manfaat bagi Pengembangan Selanjutnya:** Menjadi acuan desain perangkat keras dan lunak yang modular untuk pengembangan lanjutan seperti integrasi kendali adaptif berbasis *fuzzy logic*, fertigasi otomatis, atau suplai energi panel surya.

## E. Ruang Lingkup Penelitian

Agar pembahasan dan pengujian penelitian tetap terarah pada permasalahan yang diangkat, ruang lingkup penelitian dibatasi sebagai berikut:

1. Objek tanaman yang digunakan adalah bibit tanaman cabai rawit (*Capsicum frutescens L.*) yang dibudidayakan pada media tanah dalam polibag skala prototipe (lahan terbatas).

2. Mikrokontroler yang digunakan adalah ESP32 DevKit V1 dengan konektivitas Wi-Fi 2,4 GHz, sedangkan sensor yang digunakan meliputi sensor *Capacitive Soil Moisture v2.0*, sensor suhu dan kelembaban udara DHT22, serta sensor ultrasonik HC-SR04 pada tangki air penampung.

3. Metode penyiraman yang diimplementasikan adalah irigasi tetes (*drip irrigation*) bertekanan rendah menggunakan pompa air DC 12V / *solenoid valve* yang dikendalikan melalui modul *relay* 5V dengan logika kendali *threshold* kelembaban tanah (aktif < 50%, berhenti ≥ 70%).

4. Sistem ini berfokus pada penyiraman air bersih dan pemantauan lingkungan (kelembaban tanah, suhu udara, kelembaban udara, serta tinggi air tangki), tidak mencakup pencampuran pupuk cair (fertigasi) maupun deteksi hama/penyakit tanaman.

5. Pengujian pertumbuhan tanaman difokuskan pada fase vegetatif awal (tinggi tanaman dan jumlah daun) selama periode pengujian lapangan 30 hari dibandingkan terhadap kelompok kontrol dengan penyiraman manual.

## F. Definisi Operasional

Untuk menyamakan persepsi terhadap istilah-istilah kunci yang digunakan dalam proposal ini, berikut disajikan definisi operasional:

1. **Sistem Penyiraman Otomatis:** Rangkaian perangkat keras dan lunak yang mampu melakukan pembacaan kadar air tanah secara kontinu serta mengaktifkan atau menonaktifkan aliran air ke tanaman tanpa intervensi manual manusia berdasarkan nilai batas ambang yang telah diprogram.

2. **Irigasi Tetes (*Drip Irrigation*):** Metode pemberian air irigasi secara perlahan berupa tetesan air berdebit rendah melalui jaringan pipa dan penetes (*emitter*) yang diletakkan tepat di sekitar zona perakaran tanaman untuk meminimalkan kehilangan air akibat penguapan.

3. ***Internet of Things* (IoT):** Konsep konektivitas perangkat fisik (sensor dan aktuator pada ESP32) ke jaringan internet sehingga data lingkungan dapat dikirim ke server *cloud*, disimpan, dipantau secara *real-time*, dan dikendalikan dari jarak jauh melalui aplikasi *smartphone*.

4. **Kelembaban Tanah (*Soil Moisture*):** Persentase kadar air yang terkandung dalam pori-pori media tanam di sekitar akar cabai rawit yang diukur berdasarkan perubahan kapasitansi dielektrik tanah oleh sensor *Capacitive Soil Moisture v2.0*.

5. **Efisiensi Penggunaan Air:** Persentase penghematan total volume air yang dikonsumsi oleh sistem irigasi tetes otomatis berbasis IoT dibandingkan dengan total volume air yang digunakan pada metode penyiraman manual selama periode waktu yang sama.
