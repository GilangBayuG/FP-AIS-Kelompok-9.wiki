## **a.	Application Communication Diagram** <br>
Tujuan dari Application Communication Diagram adalah untuk menggambarkan interkoneksi dan komunikasi antara aplikasi dan komponen aplikasi dari system. Berdasarkan konsep TOGAF maka application component merupakan jantung dari model ini. <br>
Komponen-komponen tersebut mempunyai layanan (services) yang memungkinkan terjadinya pertukaran antar komponen. Information service dapat berupa realisasi business service. Pertukaran message berisi data dari business entity. <br>
**Application Communication Diagram (GO-SEND)** <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/appcomgosend.png" width="800"> <br>
**Application Communication Diagram (GO-PAY)** <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/appcomgopay.png" width="500"><br>

## **b.	Application Migration Diagram** <br>
Application Migration Diagram melakukan identifikasi migrasi aplikasi dari kondisi terkini ke target komponen. Diagram ini bermanfaat dalam melakukan estimasi biaya migrasi dengan lebih presisi karena mempertimbangkan aplikasi dan antarmuka yang dibutuhkan secara bertahap. <br>
Diagram migrasi aplikasi bertujuan untuk menelusuri versi SI sekarang dan yang akan datang secara bertahap. Ini bermanfaat dalam memperlihatkan komponen yang sama yang terdapat di beberapa versi dari aplikasi dan hubungan antar komponen yang ada. <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/appmig.png" width="500">

## **c.	Application and User Location Diagram** <br>
Application and User Location Diagram menunjukkan distribusi geografis aplikasi. Diagram ini dapat digunakan untuk menunjukkan dimana aplikasi digunakan, dan pengguna mana yang menggunakan. Diagram ini mengindikasi dimana aplikasi akan diimplementasikan, dites, dan di-deploy. <br>
Tujuan diagram ini adalah merepresentasikan business location dengan jelas, di mana aplikasi dan user saling berinterasksi, begitu juga dengan infrastruktur lokasi. Dalam visualisasi-nya, diagram ini biasanya menampilkan di mana server berlokasi dan di mana aplikasi dijalankan. <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/apploc.png" width="800">

## **d.	System Use Case Diagram** <br>
System Use Case Diagram menampilkan hubungan antara konsumen dan penyedia layanan aplikasi. Layanan aplikasi dikonsumsi oleh aktor atau layanan aplikasi lainnya dan diagram kasus penggunaan aplikasi memberikan kekayaan tambahan dalam menggambarkan fungsionalitas aplikasi dengan mengilustrasikan bagaimana dan kapan fungsionalitas itu digunakan. <br>
Tujuan dari System Use Case Diagram adalah untuk membantu menggambarkan dan memvalidasi interaksi antara aktor dan peran mereka dengan aplikasi. Seiring perkembangan arsitektur, use case dapat berkembang dari informasi fungsional untuk memasukkan detail realisasi teknis. Kasus penggunaan sistem arsitektur juga dapat digunakan kembali dalam pekerjaan desain sistem yang lebih rinci. <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/sucd.png" width="400">

## **e.	Process System Realization Diagram** <br>
Process System Realization Diagram bertujuan menggambarkan dengan jelas urutan kejadian ketika beberapa aplikasi terlibat dalam pelaksanaan proses bisnis. Hal ini dapat meningkatkan diagram komunikasi aplikasi dengan menambahkan batasan pengurutan dan titik penyerahan antara batch dan pemrosesan waktu nyata. <br>
Diagram ini biasa digunakan apabila sebuah perusahaan ingin mengidentifikasi urutan kompleks yang dapat disederhanakan, dan mengidentifikasi kemungkinan titik rasionalisasi dalam arsitektur untuk memberikan informasi yang lebih tepat waktu kepada pengguna bisnis. Ini juga dapat mengidentifikasi peningkatan efisiensi proses yang dapat mengurangi lalu lintas interaksi antar aplikasi. <br>
### e.1. Process System Realization Diagram (Order GO-SEND) <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/psrdorder.png" width="400"> <br>
### e.2. Process System Realization Diagram (Invoicing) <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/psrdinvoice.png" width="400"> <br>
### e.3. Process System Realization Diagram (Pembayaran) <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/psrdpay.png" width="400"> <br>
### e.4. Sequence Diagram (Order GO-SEND) <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/sdorder.png" width="1000"> <br>
### e.5. Sequence Diagram (Pembayaran) <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/sdpay.png" width="800"> <br>

## **f.	Enterprise Manageability Diagram** <br>
Enterprise manageability diagram menunjukkan bagaimana satu atau lebih aplikasi berinteraksi dengan komponen aplikasi dan teknologi yang mendukung manajemen operasional suatu solusi. Diagram ini sebenarnya merupakan filter pada application communication diagram, khusus untuk enterprise management class software. Analisis dapat mengungkapkan duplikasi dan kesenjangan, dan peluang dalam operasi manajemen layanan TI suatu organisasi. Ini akan mengidentifikasi aplikasi sementara, area pementasan, dan infrastruktur yang diperlukan untuk mendukung migrasi (misalnya, lingkungan berjalan paralel, dll). Berikut ini merupakan enterprise manageability diagram GO-SEND: <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/emd.png" width="400">
## **g.	Data Architecture Diagram** <br>
### g.1. Logical Data Diagram
Logical data model dibuat berdasarkan conceptual data diagram, di mana pada diagram ini mendefinisikan lebih lanjut penjelasan logika dari data. Desain
dari model ini mengkonsentrasikan data yang akan persisten (biasanya disimpan dalam database relasional). Model ini masih belum merepresentasikan blueprint final dari database. Berikut ini merupakan logical data diagram GO-SEND: <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/ldd.png" width="600">
### g.2. Data Dissemination Diagram
Tujuan dari data dissemination diagram yaitu menunjukan relasi antara entitas data, servis bisnis dan komponen aplikasi. Diagram ini menunjukan entitas
logis yang akan direalisasikan secara fisik oleh komponen aplikasi. Ini memungkinkan kita untuk meningkatkan kesempurnaan dari efektivitas pengukuran dan footprint IT. Selain itu, dengan menetapkan nilai bisnis ke data, indikasi kekritisan bisnis komponen aplikasi dapat diperoleh. Selain itu,
diagram dapat menunjukkan replikasi data dan kepemilikan sistem dari master reference untuk data. <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/ddd.png" width="600"> <br>

### g.3. Data Security Diagram
Data security diagram menentukan aktor mana yang bisa mengakses data perusahaan tertentu. Hal ini bisa direpresentasikan dalam diagram terspesialisasi. Data security diagram juga digunakan untuk menganalisa level dari confidence atau risiko ketika perusahaan lain (subkontraktor, mitra) bisa mengakses sistem informasi perusahaan, atau ketika data di-hosting di lua perusahaan (misalnya cloud computing). Berikut ini merupakan data security diagram GO-SEND: <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/dsd.png" width="600">

### g.4. Data Migration Diagram
Tujuan dari Data Migration Diagram adalah untuk menunjukkan aliran data dari sumber ke aplikasi target. Diagram akan memberikan representasi visual
dari penyebaran sumber/target dan berfungsi sebagai alat untuk mengaudit data dan membangun ketertelusuran. Diagram ini dapat diuraikan atau ditingkatkan sedetail yang diperlukan. Misalnya, diagram dapat berisi hanya keseluruhan tata letak lanskap migrasi atau dapat masuk ke tingkat detail
elemen metadata aplikasi individual. Berikut ini merupakan data migration diagram GO-SEND: <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/dmd.png" width="400">


<br>

# Arsitektur Teknologi Sistem:
## **a.	Environment and Location Diagram** <br>
Environments and locations diagram menggambarkan lokasi mana yang menampung aplikasi mana , mengidentifikasi teknologi dan/atau aplikasi apa yang
digunakan di lokasi mana, dan akhirnya mengidentifikasi lokasi dari mana pengguna bisnis biasanya berinteraksi dengan aplikasi. Diagram ini juga harus menunjukkan keberadaan dan lokasi lingkungan penerapan yang berbeda, termasuk lingkungan non-produksi, seperti pengembangan dan pra-produksi. Berikut ini merupakan environments and locations diagram GO-SEND & GO-PAY: <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/eld.png" width="600">

## **b.	Network Computing Hardware Diagram** <br>
Dimulai dengan transformasi ke sistem client-server dari mainframe dan kemudian dengan munculnya e-Business dan J2EE , perusahaan besar bergerak
terutama ke lingkungan komputasi jaringan terdistribusi berbasis jaringan, dengan firewall dan zona demiliterisasi . Saat ini, sebagian besar aplikasi memiliki front-end web, dan melihat arsitektur penerapan aplikasi ini, sangat umum untuk menemukan tiga lapisan berbeda dalam lanskap jaringan: lapisan presentasi web , logika bisnis atau lapisan aplikasi , dan lapisan belakang . -akhiri lapisan penyimpanan data. Ini adalah praktik umum untuk aplikasi yang akan digunakan dan di-host di lingkungan infrastruktur bersama dan umum. Oleh karena itu, menjadi sangat penting untuk mendokumentasikan pemetaan antara aplikasi logis dan komponen teknologi (misalnya, server) yang mendukung aplikasi baik di lingkungan pengembangan maupun produksi. Tujuan dari diagram perangkat keras komputasi jaringan adalah untuk menunjukkan tampilan logis yang disebarkan dari komponen aplikasi logis dalam lingkungan komputasi jaringan terdistribusi. Berikut ini merupakan network computing hardware diagram GO-SEND: <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/nchd.png" width="1000">

## **c.	Processing Diagram** <br>
Processing diagram berfokus pada unit kode/konfigurasi yang dapat diterapkan dan bagaimana ini diterapkan ke platform teknologi . Unit penyebaran
mewakili pengelompokan fungsi bisnis, layanan, atau komponen aplikasi. Diagram pemrosesan menjawab pertanyaan-pertanyaan berikut: <br>
* Perangkat komponen aplikasi mana yang perlu dikelompokkan untuk membentuk unit penerapan?
* Bagaimana satu unit penerapan terhubung/berinteraksi dengan yang lain (LAN, WAN, dan protokol yang berlaku)?
* Bagaimana konfigurasi aplikasi dan pola penggunaan menghasilkan persyaratan beban atau kapasitas untuk komponen teknologi yang berbeda?
Processing diagram akan menggunakan penerapan dengan cara yang lebih umum, untuk menampilkan unit penerapan. Unit penyebaran dapat disajikan sebagai
instans komponen di mana komponen aplikasi disebarkan, atau sebagai komponen utilitas fisik yang akan menjadi host yang di-deploy application component (misalnya, server aplikasi). <br>
Asosiasi antara unit deployment ini akan mewakili koneksi (misalnya, jaringan), sedangkan arus informasi akan menunjukkan sifat informasi yang dipertukarkan. Dalam diagram ini, indikasi tentang persyaratan kapasitas disediakan. Berikut ini merupakan processing diagram GO-SEND: <br>
<img src="https://github.com/GilangBayuG/FP-AIS-Kelompok-9/blob/main/image/pd.png" width="800">