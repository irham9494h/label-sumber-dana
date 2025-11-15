# BAB 1 PENDAHULUAN

## 1.1 Latar Belakang

Perkembangan teknologi Internet of Things (IoT) telah membawa transformasi signifikan dalam berbagai sektor, termasuk monitoring lingkungan. Jaringan sensor IoT memungkinkan pengumpulan data lingkungan secara real-time dan kontinyu, seperti kualitas udara, suhu, kelembaban, tingkat polusi, dan parameter lingkungan lainnya. Data-data ini sangat penting untuk pengambilan keputusan dalam pengelolaan lingkungan, mitigasi bencana, dan perencanaan kebijakan publik.

Namun, implementasi jaringan sensor IoT untuk monitoring lingkungan menghadapi tantangan kritis terkait reliabilitas dan keandalan sensor. Sensor-sensor yang digunakan dalam jaringan monitoring lingkungan seringkali ditempatkan di lokasi yang sulit dijangkau, terpapar kondisi cuaca ekstrem, dan beroperasi dalam jangka waktu yang panjang tanpa pemeliharaan rutin. Kondisi ini menyebabkan sensor rentan mengalami kegagalan, baik karena kerusakan hardware, deplesi baterai, gangguan komunikasi, maupun drift kalibrasi.

Kegagalan sensor dalam jaringan monitoring lingkungan dapat menimbulkan konsekuensi serius. Data yang hilang atau tidak akurat dapat mengakibatkan kesalahan dalam analisis kondisi lingkungan, keterlambatan deteksi anomali atau bahaya lingkungan, dan pengambilan keputusan yang tidak tepat. Dalam konteks monitoring kualitas udara di perkotaan, misalnya, kegagalan sensor dapat menyebabkan keterlambatan peringatan dini terhadap polusi berbahaya yang mengancam kesehatan masyarakat. Pada sistem early warning bencana alam seperti banjir atau tanah longsor, kegagalan sensor dapat berakibat fatal karena menghambat evakuasi tepat waktu.

Pendekatan tradisional dalam menangani kegagalan sensor umumnya bersifat reaktif, yaitu melakukan perbaikan atau penggantian setelah sensor mengalami kegagalan. Pendekatan ini tidak efisien karena memerlukan biaya operasional tinggi untuk inspeksi rutin, waktu downtime yang lama, dan risiko kehilangan data kritis. Oleh karena itu, diperlukan pendekatan proaktif yang dapat memprediksi kegagalan sensor sebelum terjadi, sehingga tindakan preventif dapat dilakukan lebih awal.

Machine Learning (ML) menawarkan solusi potensial untuk permasalahan ini. Dengan kemampuannya menganalisis pola kompleks dalam data historis sensor, algoritma machine learning dapat mengidentifikasi indikator awal kegagalan sensor, seperti anomali dalam pembacaan data, penurunan kualitas sinyal, atau perubahan pola konsumsi energi. Berbagai penelitian telah menunjukkan keberhasilan penerapan machine learning dalam predictive maintenance di berbagai domain, namun penerapannya secara spesifik untuk prediksi kegagalan sensor dalam jaringan monitoring lingkungan masih memerlukan eksplorasi lebih lanjut.

Integrasi machine learning dengan IoT untuk prediksi kegagalan sensor menghadirkan tantangan tersendiri. Keterbatasan sumber daya komputasi pada perangkat IoT, volume data yang besar, kebutuhan prediksi real-time, dan variasi karakteristik kegagalan sensor memerlukan pendekatan yang cermat dalam pemilihan algoritma, feature engineering, dan arsitektur sistem. Selain itu, perlu dipertimbangkan trade-off antara akurasi prediksi, kompleksitas komputasi, dan konsumsi energi.

Penelitian ini penting dilakukan karena beberapa alasan. Pertama, meningkatkan reliabilitas jaringan monitoring lingkungan akan berdampak langsung pada kualitas data yang dihasilkan, yang merupakan fondasi bagi pengambilan keputusan berbasis data dalam pengelolaan lingkungan. Kedua, pendekatan prediktif dapat mengurangi biaya operasional dan pemeliharaan sistem monitoring secara signifikan. Ketiga, penelitian ini dapat memberikan kontribusi metodologis dalam pengembangan sistem IoT yang lebih intelligent dan self-aware. Keempat, dengan meningkatnya urgensi isu lingkungan global seperti perubahan iklim dan polusi, ketersediaan sistem monitoring yang andal menjadi semakin krusial.

Berdasarkan latar belakang tersebut, penelitian ini bertujuan untuk mengembangkan dan mengevaluasi sistem prediksi kegagalan sensor berbasis machine learning yang dapat diintegrasikan dengan jaringan IoT untuk monitoring lingkungan. Penelitian ini diharapkan dapat memberikan solusi praktis yang meningkatkan keandalan sistem monitoring lingkungan sekaligus memberikan kontribusi ilmiah dalam bidang IoT dan machine learning.

## 1.2 Rumusan Masalah

Berdasarkan latar belakang yang telah diuraikan, rumusan masalah dalam penelitian ini adalah:

1. Bagaimana karakteristik dan pola kegagalan sensor dalam jaringan IoT monitoring lingkungan yang dapat diidentifikasi dari data historis?

2. Fitur-fitur (features) apa saja yang paling signifikan dalam memprediksi kegagalan sensor pada jaringan monitoring lingkungan?

3. Algoritma machine learning mana yang paling efektif untuk memprediksi kegagalan sensor dalam jaringan IoT monitoring lingkungan ditinjau dari aspek akurasi, precision, recall, dan F1-score?

4. Bagaimana merancang arsitektur sistem yang mengintegrasikan model machine learning dengan infrastruktur IoT untuk prediksi kegagalan sensor secara real-time atau near real-time?

5. Seberapa besar peningkatan reliabilitas dan efisiensi operasional jaringan monitoring lingkungan dengan penerapan sistem prediksi kegagalan sensor berbasis machine learning?

## 1.3 Tujuan Penelitian

Tujuan yang ingin dicapai dalam penelitian ini adalah:

1. Mengidentifikasi dan menganalisis karakteristik serta pola kegagalan sensor dalam jaringan IoT monitoring lingkungan berdasarkan data historis operasional.

2. Menentukan fitur-fitur (features) yang paling berpengaruh dalam memprediksi kegagalan sensor melalui proses feature engineering dan feature selection.

3. Membandingkan dan mengevaluasi performa berbagai algoritma machine learning (seperti Random Forest, Support Vector Machine, Neural Networks, Gradient Boosting, dan lainnya) untuk prediksi kegagalan sensor, serta menentukan algoritma yang paling optimal.

4. Merancang dan mengimplementasikan arsitektur sistem yang mengintegrasikan model machine learning dengan infrastruktur IoT untuk melakukan prediksi kegagalan sensor secara efektif dan efisien.

5. Mengukur dan menganalisis dampak penerapan sistem prediksi kegagalan sensor terhadap peningkatan reliabilitas jaringan monitoring lingkungan dan efisiensi biaya operasional.

6. Menghasilkan rekomendasi praktis untuk implementasi sistem prediksi kegagalan sensor berbasis machine learning pada jaringan IoT monitoring lingkungan.

## 1.4 Manfaat Penelitian

Penelitian ini diharapkan memberikan manfaat bagi berbagai pihak, antara lain:

### 1.4.1 Manfaat Akademik

1. **Kontribusi Ilmiah**: Memberikan kontribusi pada pengembangan body of knowledge dalam bidang IoT, machine learning, dan predictive maintenance, khususnya dalam konteks monitoring lingkungan.

2. **Metodologi Penelitian**: Menyediakan kerangka metodologi yang dapat dijadikan referensi untuk penelitian serupa dalam penerapan machine learning pada sistem IoT.

3. **Basis Penelitian Lanjutan**: Menjadi landasan bagi penelitian-penelitian lanjutan terkait optimasi sistem IoT, anomaly detection, dan intelligent sensor networks.

4. **Publikasi Ilmiah**: Hasil penelitian dapat dipublikasikan dalam jurnal atau konferensi ilmiah untuk disebarluaskan kepada komunitas akademik.

### 1.4.2 Manfaat Praktis

1. **Bagi Pengelola Sistem Monitoring Lingkungan**:
   - Meningkatkan reliabilitas dan ketersediaan data monitoring lingkungan
   - Mengurangi downtime sistem akibat kegagalan sensor yang tidak terduga
   - Mengoptimalkan jadwal pemeliharaan dengan pendekatan predictive maintenance
   - Mengurangi biaya operasional dan pemeliharaan sistem monitoring

2. **Bagi Pengembang Teknologi IoT**:
   - Menyediakan framework dan best practices untuk mengintegrasikan machine learning dalam sistem IoT
   - Memberikan insight tentang pemilihan algoritma dan arsitektur sistem yang sesuai untuk aplikasi prediktif pada IoT
   - Mendorong pengembangan sistem IoT yang lebih intelligent dan autonomous

3. **Bagi Instansi Pemerintah dan Regulator**:
   - Meningkatkan kualitas data lingkungan untuk pengambilan kebijakan berbasis data
   - Memperkuat sistem early warning untuk bencana dan bahaya lingkungan
   - Mengoptimalkan alokasi anggaran untuk infrastruktur monitoring lingkungan

### 1.4.3 Manfaat bagi Masyarakat Luas

1. **Peningkatan Kualitas Informasi Lingkungan**: Masyarakat mendapatkan informasi kondisi lingkungan yang lebih akurat dan dapat diandalkan untuk kesehatan dan keselamatan.

2. **Respons Cepat terhadap Bahaya Lingkungan**: Sistem yang lebih andal memungkinkan deteksi dan peringatan dini yang lebih cepat terhadap polusi, bencana, atau kondisi lingkungan berbahaya.

3. **Kesadaran Lingkungan**: Data monitoring yang konsisten dan akurat dapat meningkatkan kesadaran masyarakat tentang kondisi lingkungan di sekitar mereka.

4. **Efisiensi Penggunaan Sumber Daya Publik**: Pengurangan biaya operasional sistem monitoring dapat mengalihkan anggaran publik untuk program-program lingkungan lainnya.

## 1.5 Batasan Masalah

Untuk menjaga fokus penelitian dan memastikan kedalaman analisis, penelitian ini dibatasi pada hal-hal berikut:

1. **Jenis Sensor**: Penelitian difokuskan pada sensor-sensor yang umum digunakan dalam monitoring lingkungan, seperti sensor kualitas udara (PM2.5, PM10, CO, NO2, O3), sensor suhu dan kelembaban, dan sensor tekanan atmosfer. Sensor-sensor khusus atau spesifik lainnya tidak termasuk dalam ruang lingkup penelitian.

2. **Jenis Kegagalan**: Penelitian ini fokus pada kegagalan sensor yang dapat dideteksi melalui pola data operasional, seperti:
   - Drift kalibrasi sensor
   - Degradasi performa sensor
   - Kegagalan komunikasi
   - Anomali pembacaan data
   - Penurunan kualitas sinyal
   
   Kegagalan fisik mendadak akibat faktor eksternal (seperti vandalisme atau bencana alam) tidak termasuk dalam fokus prediksi.

3. **Algoritma Machine Learning**: Penelitian akan membandingkan algoritma-algoritma supervised learning yang umum digunakan untuk klasifikasi dan prediksi, seperti:
   - Random Forest
   - Support Vector Machine (SVM)
   - Gradient Boosting (XGBoost, LightGBM)
   - Neural Networks (MLP, LSTM)
   - Logistic Regression
   
   Algoritma deep learning yang sangat kompleks atau memerlukan sumber daya komputasi ekstrem tidak termasuk dalam evaluasi.

4. **Data**: Penelitian menggunakan data historis dari jaringan monitoring lingkungan yang sudah ada atau dataset publik yang relevan. Jika diperlukan, data sintetis dapat dibangkitkan untuk melengkapi skenario tertentu.

5. **Lingkup Geografis**: Implementasi dan validasi sistem dilakukan pada skala terbatas (misalnya satu kota atau wilayah tertentu), bukan pada skala nasional atau global.

6. **Aspek Keamanan**: Meskipun penting, aspek keamanan siber (cybersecurity) dalam sistem IoT tidak menjadi fokus utama penelitian ini. Penelitian mengasumsikan infrastruktur IoT yang sudah memiliki mekanisme keamanan dasar.

7. **Implementasi Hardware**: Penelitian lebih fokus pada aspek algoritma dan software. Implementasi pada hardware IoT spesifik (seperti optimasi untuk microcontroller tertentu) tidak menjadi fokus utama, meskipun pertimbangan keterbatasan sumber daya tetap diperhatikan.

8. **Horizon Prediksi**: Prediksi kegagalan sensor dibatasi pada jangka waktu tertentu (misalnya 1-7 hari ke depan), bukan prediksi jangka panjang.

9. **Bahasa Pemrograman dan Platform**: Implementasi sistem menggunakan bahasa pemrograman dan platform yang umum digunakan dalam ekosistem IoT dan machine learning (seperti Python, Node.js, TensorFlow, scikit-learn).

## 1.6 Metode Penelitian

Penelitian ini menggunakan pendekatan Research and Development (R&D) dengan metode eksperimental. Secara garis besar, tahapan penelitian yang akan dilakukan adalah:

### 1.6.1 Studi Literatur
Melakukan kajian mendalam terhadap penelitian-penelitian terdahulu, teori, dan best practices terkait:
- Teknologi IoT dan sensor networks
- Machine learning untuk predictive maintenance
- Sistem monitoring lingkungan
- Failure prediction dan anomaly detection

### 1.6.2 Pengumpulan dan Preparasi Data
- Mengidentifikasi sumber data dari jaringan monitoring lingkungan yang ada atau dataset publik
- Melakukan data collection, cleaning, dan preprocessing
- Melakukan exploratory data analysis (EDA) untuk memahami karakteristik data
- Labeling data untuk supervised learning (identifikasi kasus kegagalan sensor)

### 1.6.3 Feature Engineering dan Selection
- Mengekstrak fitur-fitur relevan dari data sensor (statistical features, time-series features, dll)
- Melakukan feature selection untuk mengidentifikasi fitur yang paling berpengaruh
- Menangani imbalanced data jika diperlukan

### 1.6.4 Pengembangan Model Machine Learning
- Memilih dan mengimplementasikan berbagai algoritma machine learning
- Melakukan training model dengan data training
- Melakukan hyperparameter tuning untuk optimasi performa
- Validasi model menggunakan cross-validation

### 1.6.5 Evaluasi dan Komparasi Model
- Mengevaluasi performa model menggunakan metrik yang relevan (accuracy, precision, recall, F1-score, ROC-AUC)
- Membandingkan performa berbagai algoritma
- Memilih model terbaik berdasarkan hasil evaluasi

### 1.6.6 Perancangan Arsitektur Sistem
- Merancang arsitektur sistem yang mengintegrasikan model ML dengan infrastruktur IoT
- Mendesain data pipeline untuk real-time atau near real-time prediction
- Mempertimbangkan aspek scalability dan efficiency

### 1.6.7 Implementasi dan Testing
- Mengimplementasikan sistem prediksi kegagalan sensor
- Melakukan testing fungsional dan performa sistem
- Melakukan simulasi atau pilot deployment jika memungkinkan

### 1.6.8 Analisis Hasil dan Evaluasi Dampak
- Menganalisis hasil prediksi dan performa sistem secara keseluruhan
- Mengevaluasi dampak sistem terhadap reliabilitas dan efisiensi operasional
- Mengidentifikasi kelebihan, keterbatasan, dan area improvement

### 1.6.9 Dokumentasi dan Pelaporan
- Mendokumentasikan seluruh proses penelitian
- Menyusun laporan penelitian dan rekomendasi
- Menyiapkan publikasi ilmiah jika memungkinkan

---

**Catatan**: Dokumen ini merupakan draft Bab 1 Pendahuluan untuk skripsi tentang "Penerapan Machine Learning pada IoT untuk Prediksi Kegagalan Sensor dalam Jaringan Monitoring Lingkungan". Silakan disesuaikan dengan kebutuhan spesifik institusi, program studi, dan konteks penelitian Anda.
