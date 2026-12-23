# Master Production Schedule

Master Production Schedule (MPS) adalah rencana produksi utama yang menentukan produk apa yang akan diproduksi, kapan diproduksi dan berapa jumlah yang diproduksi.

Master Production Schedule (MPS) ini menjadi penghubung antara forecast permintaan, sales order, kapasitas produksi dan kebutuhan material. 

Fungsi adanya MPS di sistem iDempiere adalah untuk:
1. Menjadwalkan produksi finished goods
2. Menentukan target produksi per periode
3. Mengontrol kapasitas produksi
4. Menghindari overstock maupun kekurangan stock

## Konfigurasi Sebelum Proses MPS

Sebelum menjalankan proses Master Production Schedule, pastikan beberapa hal berikut sudah disiapkan:
1. Template CSV sebagai sumber data produksi
2. Product yang akan dijadwalkan produksinya
3. Date schedule sebagai acuan tanggal rencana produksi

	![Konfigurasi MP](../MPS_1.png "Template csv Production Schedule") {#Figure25}

## Konfigurasi Document MPS

Sebelum menjalankan proses Generate MPS, lakukan konfigurasi Document Type MPS terlebih dahulu.
1. Nama Document Type MPS
2. Document Base MPS
3. Document Type POP, dibedakan menjadi 2, yaitu:
  - POP 1 -> Non System 01
  - POP 2 -> System 01

	![Document MPS](../Doc_MPS.png "Konfigurasi Document MPS") {#Figure26}


## Konfigurasi Distribusi

Pada proses Generate MPS, sebelumnya user harus menentukan nilai **Distribution** melalui menu **SIS Generate MPS** untuk mengatur proporsi pembagian antara System 01 dan General.

Saat ini, konfigurasi Distribution dilakukan melalui master data karena setiap artikel dapat memiliki persentase distribusi yang berbeda. Dengan demikian, user tidak perlu lagi menentukan distribusi secara manual saat Generate MPS.

### Langkah Membuat Master Distribution

1. Buka menu **SIS Distribution Percent**.
2. Tentukan nilai **Distribution** dalam satuan persen.
3. Pilih **Product** yang akan menggunakan konfigurasi distribusi tersebut.
4. Tentukan periode berlaku melalui field **Valid From** dan **Valid To**.
5. Klik **Save**.

### Penerapan Distribution pada MPS

Ketika user membuat MPS, sistem akan otomatis menyalin nilai Distribution dari master data ke masing-masing **MPS Line** sesuai product yang diproses.

Dengan demikian, setiap product dalam satu dokumen MPS dapat memiliki persentase distribusi yang berbeda. Nilai Distribution pada MPS Line juga dapat diubah sesuai kebutuhan, sedangkan nilai awal yang ditampilkan oleh sistem mengikuti konfigurasi pada master **SIS Distribution Percent**.
## Langkah Proses Master Production Schedule

1. Buka menu **Generate MPS**
2. Pilih organisasi yang akan digunakan
3. Pilih file **CSV** sebagai sumber data produksi


	![Generate MPS](../SIS_MPS.png "SIS Generate MPS") {#Figure27}


	
4. Jalankan proses **Generate MPS**.
5. Setelah proses berhasil, sistem akan membentuk dokumen MPS berdasarkan:
  - Tanggal produksi
  - Quantity produk
  - Mapping data pada file CSV

	![MPS](../MPS_2.png "Hasil Generate MPS") {#Figure28}


	
6. Tentukan **Warehouse 1** dan **Warehouse 2**. Kedua warehouse ini menentukan **BoM** yang digunakan pada POP berdasarkan **Production Warehouse**.

![mps](../wh_mps.png "Warehouse MPS") {#Figure430}

7. Setelah dokumen MPS di-Complete, sistem otomatis membentuk: POP 1 dan POP 2


	![MPS](../pop_mps.png "Hasil Generate MPS untuk Masing-Masing POP") {#Figure29}

8. Document Date pada POP yang terbentuk akan mengikuti Date Schedule yang telah ditentukan sebelumnya.
9. Dokumen POP yang terbentuk memiliki status **Draft** dan dapat di-Complete secara manual sesuai kebutuhan

Proses MPS akan menghasilkan dua dokumen Production Order Planning (POP):
- POP 1 → untuk pendistribusian Non System 01
- POP 2 → untuk pendistribusian System 01