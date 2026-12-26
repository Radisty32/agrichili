# **BAB 2**

**TINJAUAN PUSTAKA**

## A. Tanaman Cabai Rawit (Capsicum frutescens L.)

Cabai rawit (*Capsicum frutescens L.*) merupakan tanaman semusim atau berumur pendek dari famili *Solanaceae* yang memiliki nilai ekonomis tinggi di Indonesia [4]. Permintaan pasar terhadap cabai rawit cenderung tinggi dan stabil sepanjang tahun, dengan kebutuhan konsumsi nasional mencapai kurang lebih 4 kg/kapita/tahun [3]. Tanaman ini memiliki daya adaptasi yang luas, dapat tumbuh baik pada dataran rendah hingga dataran tinggi (ketinggian 100–500 mdpl memberikan pertumbuhan dan hasil buah terbaik), serta sangat sesuai untuk budidaya di lahan terbatas menggunakan media pot atau polibag [3], [4].

Pertumbuhan vegetatif dan generatif cabai rawit sangat dipengaruhi oleh faktor lingkungan mikro, terutama kelembaban tanah, suhu udara, kelembaban udara, dan intensitas cahaya [4], [7]. Kelembaban tanah yang ideal untuk pertumbuhan optimal tanaman cabai rawit berada pada rentang 50%–70%, sedangkan suhu lingkungan optimal berkisar antara 24°C–30°C [5], [18]. Apabila kelembaban tanah turun di bawah 50%, tanaman akan mengalami stres air yang menghambat pembukaan stomata dan fotosintesis; sebaliknya, kelembaban tanah yang terlalu tinggi secara berkepanjangan (> 80%) dapat mengurangi aerasi akar, memicu infeksi patogen tular tanah, dan menyebabkan kerontokan bunga [4], [5]. Oleh karena itu, pengendalian kadar air tanah secara presisi menjadi faktor penentu keberhasilan budidaya cabai rawit[6].

## B. Sistem Irigasi Tetes (Drip Irrigation)

Irigasi tetes merupakan metode irigasi mikro yang menyalurkan air secara perlahan dan terlokalisasi langsung ke daerah perakaran tanaman melalui jaringan pipa utama, pipa lateral, serta penetes (*emitter*) bertekanan rendah [1], [15]. Berbeda dengan irigasi permukaan atau penyiraman curah konvensional yang membasahi seluruh permukaan lahan, irigasi tetes hanya membasahi sebagian volume tanah di sekitar akar aktif sehingga kehilangan air akibat evaporasi permukaan, perkolasi dalam, dan limpasan dapat ditekan seminimal mungkin [2], [17].

Berdasarkan kajian implementasi di sektor pertanian, metode irigasi tetes terbukti mampu mencapai efisiensi penggunaan air hingga 80%–95% dibandingkan metode penyiraman tradisional [1]. Pada budidaya bibit cabai rawit, As'ari dan Qiram[2] menunjukkan bahwa penerapan sistem irigasi tetes mampu menjaga stabilitas kelembaban tanah dan mempercepat laju pertumbuhan tinggi tanaman serta jumlah daun meskipun berada pada kondisi pasokan air terbatas. Parameter fisik penting dalam merancang jaringan irigasi tetes adalah debit aliran penetes (*Q*) dan keseragaman distribusi air antar-penetes, di mana debit aliran secara dasar dinyatakan melalui Persamaan (1):

|  |  |
| --- | --- |
| *Q = V / t* | (1) |

dengan *Q* adalah debit aliran tetesan (mL/menit atau L/jam), *V* adalah volume air yang tertampung dari penetes (mL atau L), dan *t* adalah selang waktu pengukuran (menit atau jam).

## C. Internet of Things (IoT) dalam Pertanian Presisi

*Internet of Things* (IoT) adalah paradigma komputasi di mana objek fisik yang dilengkapi sensor, mikrokontroler, perangkat lunak, dan modul komunikasi jaringan saling terhubung melalui internet untuk mengumpulkan, memproses, dan mempertukarkan data secara otomatis [11], [13]. Dalam bidang pertanian, penerapan IoT melahirkan konsep pertanian presisi (*smart farming*) yang memungkinkan pemantauan parameter agroklimat dan pengendalian aktuator irigasi secara *real-time* tanpa bergantung pada kehadiran fisik petani di lahan [12], [19].

Pada sistem irigasi berbasis IoT, mikrokontroler membaca data analog maupun digital dari sensor lingkungan, menjalankan logika kendali lokal (seperti kendali batas ambang/*threshold* atau *fuzzy logic*), serta mengirimkan data telemetri ke platform *cloud* seperti Blynk, Firebase, atau server web melalui protokol HTTP/MQTT [6], [8], [19]. Penggunaan platform IoT seperti Blynk dan Firebase mempermudah visualisasi grafik historis, penyediaan tombol kendali manual jarak jauh (*override*), serta pengiriman notifikasi peringatan dini ke *smartphone* pengguna apabila terjadi anomali seperti kekosongan air di tangki atau kelembaban ekstrem [9], [14].

## D. Komponen Perangkat Keras dan Prinsip Kerja Sensor

Perancangan sistem penyiraman otomatis irigasi tetes berbasis IoT membutuhkan pemilihan komponen perangkat keras yang andal, hemat daya, dan memiliki tingkat akurasi pengukuran tinggi. Komponen utama yang digunakan dalam penelitian ini diuraikan sebagai berikut:

1. **Mikrokontroler ESP32:** ESP32 merupakan *System-on-Chip* (SoC) berdaya rendah dengan prosesor *dual-core* Xtensa LX6 32-bit berkecepatan hingga 240 MHz yang telah dilengkapi modul Wi-Fi 2,4 GHz dan Bluetooth terintegrasi [15]. Dibandingkan NodeMCU ESP8266, ESP32 memiliki jumlah pin GPIO lebih banyak serta resolusi *Analog-to-Digital Converter* (ADC) 12-bit (rentang nilai 0–4095) yang jauh lebih presisi untuk membaca keluaran tegangan analog sensor kelembaban tanah [8], [15]

2. ***Capacitive Soil Moisture Sensor v2.0*:** Berbeda dengan sensor resistif YL-69 yang mengukur konduktivitas listrik langsung menggunakan dua elektroda logam terbuka sehingga mudah terkorosi [6], sensor kapasitif v2.0 mengukur perubahan konstanta dielektrik media tanah berdasarkan prinsip kapasitansi [7], [20]. Karena permukaan sensor dilapisi bahan anti-korosi dan tidak mengalirkan arus DC langsung ke tanah, sensor ini memiliki umur pakai yang jauh lebih panjang dan stabilitas pembacaan yang lebih baik [9], [20]. Konversi nilai mentah ADC menjadi persentase kelembaban tanah (*M*) melalui kalibrasi dua titik (kondisi kering udara dan kondisi jenuh air) dinyatakan pada Persamaan (2):

|  |  |
| --- | --- |
| *M (%) = [ (ADC\_kering - ADC\_baca) / (ADC\_kering - ADC\_basah) ] × 100%* | (2) |

dengan *ADC\_baca* adalah nilai pembacaan ADC aktual, *ADC\_kering* adalah nilai ADC referensi saat sensor berada di udara/tanah kering mutlak, dan *ADC\_basah* adalah nilai ADC referensi saat sensor berada pada kondisi tanah jenuh air.

3. **Sensor Suhu dan Kelembaban Udara DHT22:** DHT22 (AM2302) adalah sensor digital yang memadukan elemen kapasitif pengukur kelembaban udara dan termistor pengukur suhu dengan keluaran sinyal digital terkalibrasi. Dibandingkan DHT11 yang memiliki akurasi ±2°C dan rentang terbatas [3] ,[18], DHT22 menawarkan rentang pengukuran suhu −40°C hingga 80°C (akurasi ±0,5°C) serta kelembaban relatif 0%–100% RH (akurasi ±2%), sehingga lebih sesuai untuk pemantauan iklim mikro tanaman cabai rawit [3], [7], [19]

4. **Sensor Ultrasonik HC-SR04:** HC-SR04 bekerja dengan memancarkan gelombang ultrasonik berfrekuensi 40 kHz melalui pin *Trigger* dan menangkap pantulannya melalui pin *Echo* [9]. Pada sistem irigasi tetes, sensor ini dipasang pada tutup tangki penampung untuk mengukur jarak permukaan air sehingga persentase volume air tersisa dapat dipantau secara *real-time* dan mencegah pompa bekerja dalam kondisi kering (*dry-run*) [9], [17]. Jarak permukaan air (*d*) dihitung berdasarkan kecepatan rambat bunyi di udara (*v* ≈ 343 m/s atau 0,0343 cm/µs) dan waktu tempuh pulsa (*Δt*) sesuai Persamaan (3):

|  |  |
| --- | --- |
| *d = (v × Δt) / 2* | (3) |

5. **Modul Relay 5V, Pompa Air DC 12V / Solenoid Valve, dan LCD 16×2 I2C:** Modul *relay* berfungsi sebagai sakelar elektromagnetik yang mengisolasi sinyal kendali tegangan rendah (3,3V/5V) dari ESP32 terhadap beban aktuator 12V DC berupa pompa air atau *solenoid valve* [8], [12]. Sementara itu, layar LCD 16×2 bermodul I2C hanya memerlukan dua jalur komunikasi (SDA dan SCL) untuk menampilkan data sensor serta status pompa secara lokal di lapangan, sehingga pengguna tetap dapat memeriksa kondisi sistem meskipun jaringan internet sedang terganggu [9], [18].

## E. Arsitektur Sistem Monitoring dan Kendali Otomatis

Arsitektur sistem penyiraman otomatis berbasis IoT yang dikembangkan terbagi menjadi tiga lapisan fungsional utama, yaitu lapisan persepsi (sensor lingkungan dan tangki air), lapisan kendali dan aktuasi (ESP32, *relay*, LCD lokal, dan jaringan irigasi tetes), serta lapisan *cloud* dan aplikasi (Blynk/Firebase dan antarmuka *smartphone*). Alur komunikasi data dan kendali antar-lapisan ditunjukkan pada Gambar 2.1.

![](./images/image2.png)

### Gambar 2.1 Arsitektur sistem penyiraman otomatis tanaman cabai rawit menggunakan irigasi tetes berbasis Internet of Things (IoT).

## F. Penelitian Terdahulu dan Celah Penelitian

Untuk memetakan perkembangan teknologi irigasi otomatis berbasis IoT sekaligus mengidentifikasi celah penelitian (*research gap*) secara objektif, dilakukan kajian terhadap 10 jurnal penelitian terdahulu yang paling relevan dalam rentang tahun 2021–2026. Ringkasan perbandingan metode, perangkat keras, hasil utama, dan kelemahan dari masing-masing penelitian disajikan pada Tabel 2.1.

### Tabel 2.1 Matriks Perbandingan Penelitian Terdahulu dan Celah Penelitian

| **No** | **Peneliti (Tahun)** | **Objek & Metode Irigasi** | **Perangkat Keras & Platform IoT** | **Hasil Utama & Kelemahan / Celah Penelitian** |
| --- | --- | --- | --- | --- |
| 1 | Anugrah dkk. (2021) [14] | Terung; Irigasi tetes otomatis | NodeMCU V3, Soil Moisture, Relay, LCD, Blynk | Berhasil kendali irigasi tetes; belum untuk cabai rawit, menyarankan basis data real-time (Firebase) & parameter suhu udara. |
| 2 | Pertiwi dkk. (2021) [11] | Cabai; Drip irigasi otomatis | Mikrokontroler, Soil Moisture, Pompa, Website | Pemantauan pertumbuhan & drip irigasi terhubung web; belum ada pemantauan ketinggian air tangki & layar lokal. |
| 3 | Tarigan dkk. (2023) [13] | Terong ungu; Irigasi tetes polibag | NodeMCU, Soil Moisture, Suhu Tanah, Blynk | Akurasi kelembaban 98,2% & suhu tanah 99,4%; objek bukan cabai rawit dan belum dilengkapi sensor tinggi air tangki. |
| 4 | Fajar dkk. (2023) [17] | Bibit jagung (tadah hujan); Irigasi tetes | NodeMCU ESP8266, Soil Moisture, pH, Web | Kelembaban terjaga 40%–80%; kelemahan: saat tangki kosong kelembaban jatuh ke 29%, menyarankan sensor air tangki. |
| 5 | As'ari & Qiram (2023) [2] | Cabai rawit; Irigasi tetes manual | Pipa irigasi tetes konvensional (tanpa IoT) | Membuktikan irigasi tetes meningkatkan laju pertumbuhan cabai rawit; namun belum otomatis & tanpa sensor IoT. |
| 6 | Budiani dkk. (2024) [3] | Cabai rawit; Penyiraman otomatis | NodeMCU, Soil Moisture, DHT11, pH, Web & Telegram | Notifikasi Telegram berjalan baik; masih menggunakan DHT11 (disarankan upgrade ke DHT22) dan belum fokus irigasi tetes. |
| 7 | Samsu dkk. (2025) [5] | Cabai rawit; Automatic Drip Irrigation (ADIS) | Mikrokontroler, Soil Moisture, pH, Web | Menjaga kelembaban optimal cabai 50%–70%, error pH 0,27%; belum mengintegrasikan DHT22, HC-SR04 tangki, & LCD lokal. |
| 8 | Syammarta dkk. (2025) [20] | Cabai; Penyiraman otomatis | ESP32, Capacitive Soil Moisture, LCD 16×2, Telegram | Kontrol jarak jauh via Telegram berjalan baik; belum menggunakan metode irigasi tetes & tanpa pemantau air tangki. |
| 9 | Dani dkk. (2026) [6] | Cabai rawit; Smart irrigation (Fuzzy Mamdani) | ESP32, YL-69, DHT22, L298N, Pompa DC, Web | Kontrol PWM pompa adaptif hemat air; masih memakai sensor resistif YL-69 (rentan korosi) dan tanpa sensor level tangki. |
| 10 | Belen dkk. (2026) [7] & Komaling dkk. (2026) [18] | Cabai rawit; Penyiraman otomatis / Monitoring greenhouse | ESP32/ESP8266, Capacitive/Soil Moisture, DHT22/DHT11, Blynk/Telegram | Komaling [18] hanya monitoring tanpa aktuasi irigasi tetes; Belen [7] belum mengkarakterisasi distribusi irigasi tetes & efisiensi air. |

Berdasarkan matriks pada Tabel 2.1 serta dukungan temuan dari penelitian Saputra & Suryono [15], Sutikno dkk. [16], Akbar dkk. [19], Alhamda dkk. [9], Prehata dkk. [8], Hartawan dkk. [10], dan Firdaus dkk. [12], terlihat tiga celah penelitian utama yang menjadi dasar kebaruan penelitian ini. Pertama, integrasi metode **irigasi tetes terkalibrasi** secara spesifik pada **tanaman cabai rawit** (rentang optimal 50%–70%) dengan karakterisasi debit dan efisiensi air terhadap penyiraman manual masih jarang dilakukan secara menyeluruh. Kedua, kombinasi sensor *Capacitive Soil Moisture v2.0* anti-korosi (menggantikan YL-69) dan *DHT22* (menggantikan DHT11) perlu dipadukan dengan **sensor ultrasonik HC-SR04** pada tangki air guna mencegah kegagalan penyiraman akibat tangki kosong. Ketiga, penyediaan antarmuka ganda berupa **LCD 16×2 I2C lokal** dan **aplikasi IoT (Blynk/Firebase) real-time** beserta notifikasi peringatan memastikan keandalan operasional sistem baik saat jaringan Wi-Fi stabil maupun saat terjadi gangguan koneksi.
