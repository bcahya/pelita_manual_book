# Request Distribution Order 

Request Distribution Order (RDO) adalah instrumen pengendalian distribusi yang digunakan untuk memonitor, mengalokasikan, dan mendistribusikan barang **non-produksi** ke warehouse tujuan secara terstruktur dan dapat ditelusuri.

## Konfigurasi Request Distribution Order (RDO)

Sebelum proses RDO dijalankan, pastikan konfigurasi berikut sudah diselesaikan:
1. Warehouse dan Locator tujuan sudah didefinisikan dengan jelas.
2. Document Type untuk delivery, receipt dan cancel delivery sudah dikonfigurasi agar sistem dapat mencatat pergerakan barang secara akurat.
3. Produk yang akan didistribusikan sudah diinput melalui menu **Product Access** menggunakan fitur **Generate Product**.
4. Field **Organization** wajib diisi pada seluruh transaksi operasional untuk menjaga integritas data. 

## Konfigurasi Sistem

1. Buka menu **System Configurator**.
2. Klik **New**.
3. Isi field **Name** dengan **SIS_RDO_Cancel_Delivery_DocType_ID**.
4. Isi field **Configured Value** dengan **Doc Type ID** yang akan digunakan sesuai kebijakan perusahaan.

![sys](../Screenshot_2026-08-18_173456.png "Konfigurasi Cancel Delivery RDO") {#Figure246}

5. Pilih **Configuration Level** = **Client**.
6. Klik **save**.
## Konfigurasi Document Type RDO

Pada konfigurasi Document Type RDO, terdapat beberapa field utama yang wajib diisi:

| Field                        | Keterangan                                                                                                                                                                                                                                                       |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document type delivery       | Digunakan untuk mencatat barang keluar dari warehouse asal                                                                                                                                                                                                       |
| Document type receipt        | Digunakan untuk mencatat penerimaan barang di warehouse tujuan                                                                                                                                                                                                   |
| Document type pembatalan RDO | Document type untuk mencatat pembatalan transaksi RDO                                                                                                                                                                                                            |
| Product Access               | Apabila **Di-Centang** maka transaksi akan difilterberdasarkan produk sesuai konfigurasi                                                                                                                                                                         |
| Check SubBrand Capacity      | Apabila **Di-Centang**, sistem akan memeriksa kapasitas locator sebelum melakukan complete RDO. Jika kapasitas masih mencukupi, sistem mengizinkan transaksi diproses. Jika kapasitas terlampaui, sistem menolak transaksi dan menampilkan error **Over Capacity |
| RDO Type                     | Menentukan tipe RDO. Terdapat dua tipe: **Outlet** dan **Pusat**                                                                                                                                                                                                 |
| Multi Warehouse Tujuan       | - Jika dicentang, satu RDO dapat memiliki lebih dari satu warehouse tujuan. - Jika tidak dicentang, RDO hanya dapat memiliki satu warehouse tujuan.                                                                                                              |
"Konfigurasi RDO"{#Tabel4}
## Alur Proses Request Distribution Order di Sistem

1. Lakukan assign produk melalui fitur **Generate Product** pada menu **Product Access**.
2. Buka menu **SIS RDO**


	![RDO](../RDO_1.png "RDO") {#Figure30}


	
3. Jalankan proses **Generate RDO Line** untuk menampilkan daftar produk yang sudah dikonfigurasi.

4. Pilih produk yang akan didistribusikan sesuai kebutuhan.


	![Generate RDO](../Generate_RDO_Line.png "Generate RDO Line") {#Figure31}




5. Validasi **quantity** distribusi.
6. Tentukan **Warehouse dan Locator Tujuan**.
7. Klik **Complete Document** untuk menyelesaikan proses RDO.

Setelah dokumen di-complete, sistem akan otomatis membuat dokumen:

- Inventory Move Delivery
- Inventory Move Receipt, sesuai konfigurasi di document type.

Kedua dokumen tersebut akan terbentuk dalam status **Draft** dan perlu diproses lebih lanjut sesuai alur operasional.
## Back Order Pada RDO

Jika quantity distribusi yang diproses lebih kecil dari quantity permintaan, sistem akan otomatis membuat Back Order untuk sisa quantity yang belum terpenuhi.

Dengan mekanisme ini, proses distribusi tetap dapat dilanjutkan tanpa harus membuat dokumen baru secara manual.

## Mekanisme Pembatalan RDO

Transaksi RDO hanya dapat dibatalkan jika dokumen **Receipt (penerimaan)** belum di-complete. Jika dokumen Receipt sudah di-complete, RDO tidak dapat dibatalkan.

Ikuti langkah berikut untuk membatalkan transaksi RDO:

1. Buka menu **SIS RDO**.
2. Pilih dokumen yang akan diproses.
3. Klik **Document Action Void**.

Berikut ketentuan pembatalan berdasarkan status dokumen Delivery:

- **Jika dokumen Delivery sudah di-complete** — Sistem otomatis membuat dokumen Movement pembalik atas Delivery tersebut dengan status complete.

![pembalik](../doc_pembalik.png "Document Movement Pembalik") {#Figure246}

- **Jika dokumen Delivery belum di-complete** — Status dokumen Receipt yang sebelumnya _In Progress_ otomatis ter-_void_.

![recipt](../receipt.png "Document Receipt Void") {#Figure247}

## RDO Multi Movement Tujuan

Saat melakukan RDO, warehouse tujuan untuk setiap produk dapat berbeda-beda. Untuk mengakomodasi kondisi ini, sistem mendukung **RDO dengan multi warehouse tujuan**.

RDO menggunakan mekanisme **intransit** — sebelum dipindahkan ke warehouse tujuan, sistem terlebih dahulu memindahkan produk dari gudang asal ke warehouse intransit.

Untuk RDO dengan multi warehouse tujuan, sistem membuat **satu dokumen Inventory Move Delivery** yang memuat seluruh produk yang diproses di RDO Line.

Ikuti langkah berikut untuk memproses RDO dengan multi warehouse tujuan:

1. Buka menu **SIS RDO**.
2. Tentukan **warehouse** dan **locator** asal.
3. Tentukan **Sales Region**.
4. Klik **Generate RDO Line**.
5. Tentukan **produk** dan **quantity** yang akan diproses.
6. Klik **SIS Generate RDO Line**.
7. Masuk ke tab **Line**.
8. Tentukan **warehouse** dan **locator** tujuan untuk produk yang akan diproses. Jika **Sales Region** ditentukan di header, Warehouse dan Locator tujuan otomatis menyesuaikan dengan Sales Region tersebut.

![wh](../rdo_line.png "Penentuan Warehouse Tujuan") {#Figure306}

8. Klik **Save**.
9. Ulangi langkah 7–8 untuk produk lainnya.
10. Klik **Complete**.

Saat RDO di-complete, sistem otomatis membuat dokumen **Inventory Move Delivery** dan **Inventory Move Receipt** (sesuai konfigurasi di document type). 

![deliv](../deli_rdo.png "Inventory Move Delivery") {#Figure307}

![receipt](../receipt_rdo.png "Inventory Move Receipt") {#Figure308}

Dokumen Inventory Move Receipt yang ter-create dikonsolidasikan berdasarkan **warehouse tujuan** — jika beberapa produk dalam satu RDO memiliki warehouse tujuan yang sama, sistem menggabungkannya dalam satu dokumen. Dengan demikian, jumlah dokumen Inventory Move yang terbentuk sesuai dengan jumlah warehouse tujuan yang berbeda pada RDO Line.

Pada tab **RDO Delivery** dan **RDO Receipt**, terdapat penambahan field **Warehouse Target** untuk menampilkan informasi warehouse yang menjadi tujuan atau asal pergerakan barang.

- **RDO Delivery**: Field Warehouse Target menampilkan Warehouse tujuan pengiriman barang.
- **RDO Receipt**: Field Warehouse Target menampilkan Warehouse asal penerimaan barang.

Penambahan field ini memudahkan user untuk mengetahui informasi Warehouse asal dan Warehouse tujuan yang sebenarnya pada setiap transaksi RDO.
## Mekanisme Inventory Move Receipt

Pada mekanisme RDO sebelumnya, saat RDO di-complete sistem otomatis membuat dokumen **Inventory Move Delivery** dan **Receipt**. Saat ini telah dilakukan penyesuaian — penerimaan (_receipt_) dapat dilakukan secara manual, sehingga saat RDO di-complete sistem **tidak lagi** otomatis membuat Inventory Move Receipt.

Untuk mengakomodasi hal ini, terdapat tambahan konfigurasi pada **Document Type RDO** melalui field **Auto Create Receipt Movement Doc**:

- **Auto Create Receipt Movement Doc = Y** — Saat RDO di-complete, sistem otomatis membuat Inventory Move Delivery dan Receipt.
- **Auto Create Receipt Movement Doc = N** — Saat RDO di-complete, sistem hanya membuat Inventory Move Delivery. Inventory Move Receipt dibuat secara manual.

### Langkah Membuat Inventory Move Receipt Manual

Ikuti langkah berikut untuk membuat Inventory Move Receipt secara manual yang mereferensikan Inventory Move Delivery:

1. Buka menu **Inventory Move**.
2. Klik **New**.
3. Tentukan **Document Type**.
4. Input dokumen **Inventory Move Delivery** pada field **Movement Reference**.
5. Informasi RDO otomatis tersalin ke Inventory Move Receipt.
6. Field **Warehouse From** terisi otomatis sesuai warehouse tujuan dari Inventory Move Delivery.
7. Field **Warehouse To** terisi otomatis.
8. Klik **Save**.

Sistem otomatis menyalin Move Line dari Inventory Move Delivery, dengan **Locator tujuan** sesuai RDO Line.

9. Verifikasi **produk**, **quantity**, serta **Locator** asal dan tujuan.
10. Klik **Save**.
11. Klik **Complete** pada dokumen.

Untuk memproses Inventory Move Receipt dari Generate RDO, user dapat memproses Inventory Move seperti mekanisme sebelumnya — seluruh informasi pada Inventory Move bersumber dari RDO dan RDO Line.

> **Catatan:** Inventory Move yang sudah digunakan sebagai **Movement Source** pada dokumen berstatus _Draft_, _Complete_, atau _Closed_ tidak dapat digunakan kembali sebagai Movement Source pada dokumen lain.
## RDO Sub Brand

Pada proses Inventory Move, terdapat kebutuhan untuk mendistribusikan produk berdasarkan kategori **Sub Brand** tanpa perlu menentukan produk satu per satu. Setiap produk sudah memiliki kategori Sub Brand yang telah diidentifikasi oleh perusahaan, sehingga user cukup menentukan Sub Brand yang akan diproses.

### Mekanisme RDO Sub Brand

1. Buka menu **SIS RDO**.
2. Tentukan **Document Type**.
3. Tentukan **Warehouse** dan **Locator** asal.
4. Tentukan **Sub Brand**.
5. Klik **Save**.
6. Masuk ke tab **RDO Line**.
7. Tentukan **quantity** yang akan diproses.
8. Tentukan **Warehouse** dan **Locator** tujuan.
9. Klik **Save**.
10. Klik **Complete** pada dokumen.

Saat RDO di-complete, sistem otomatis membuat **Inventory Move Delivery** dengan mekanisme intransit — warehouse dan locator tujuan dari pengiriman adalah **intransit**.

Karena distribusi dilakukan berdasarkan kategori Sub Brand, user menginput produk satu per satu melalui **scan barcode**. Ikuti langkah berikut:

1. Buka menu **Inventory Move**.
2. Tentukan dokumen **Inventory Move** yang ter-create dari RDO.
3. Pada field **Product Value**, lakukan scan barcode atau input manual kode produk.
4. Tentukan **Qty Barcode**.
5. Klik **Enter**.

Setelah Enter diklik, sistem otomatis membuat **Move Line** dengan ketentuan berikut:

- **Locator asal dan tujuan** — sesuai konfigurasi header (_intransit_).
- **Quantity** — sesuai Qty Barcode yang diinput.

6. Verifikasi **produk** dan **quantity** yang diproses.
7. Klik **Save**.
8. Klik **Complete** pada dokumen.

> **Catatan:** 
> - Quantity yang diproses tidak boleh melebihi quantity yang dikonfigurasi di RDO Line. Jika melebihi, Inventory Move Delivery tidak dapat di-complete.
> - Jika **Product Value** yang diinput sama dengan input sebelumnya, sistem mengakumulasi quantity pada Move Line yang sudah ada.
> - Jika **Product Value** berbeda, sistem membuat Move Line Delivery baru.

### Langkah Inventory Move Delivery dengan Barcode

1. Buka menu **Inventory Move**.
2. Tentukan **Document Type** yang telah dikonfigurasi.
3. Tentukan **Warehouse** asal dan **Warehouse** tujuan.
4. Klik **Save**.

Saat dokumen disimpan, field **Using Barcode** pada header Inventory Move otomatis tercentang.

5. Input kode artikel pada field **Product Value** atau scan melalui **barcode scanner**.
6. Tentukan **Qty Barcode**.

![qty](../qty_barcode.png "Qty Barcode") {#Figure334}

7. Klik **Enter** pada PC atau perangkat.

Setelah Enter diklik, sistem otomatis membuat **Move Line** atas produk tersebut dengan ketentuan berikut:

- **Locator asal dan tujuan** — sesuai konfigurasi di header.
- **Quantity** — sesuai Qty Barcode yang telah diinput.

![qty](../qty_up.png "Move Line") {#Figure335}
### Langkah Inventory Move Receipt (Penerimaan) Manual — RDO Sub Brand

Setelah Inventory Move Delivery selesai diproses, lakukan penerimaan secara manual:

1. Buka menu **Inventory Move**.
2. Klik **New**.
3. Tentukan **Document Type**.
4. Input dokumen **Inventory Move Delivery** sebelumnya pada field **Movement Source/Target**.
5. Informasi RDO otomatis tersalin ke Inventory Move Receipt.
6. Field **Warehouse From** terisi otomatis sesuai warehouse tujuan dari Inventory Move Delivery.
7. Field **Warehouse To** terisi otomatis sesuai warehouse saat user login.
8. Klik **Save**.

Sistem otomatis menyalin Move Line dari Inventory Move Delivery, dengan **Locator tujuan** sesuai RDO Line.

9. Verifikasi **produk**, **quantity**, serta **Locator** asal dan tujuan.
10. Klik **Save**.
11. Klik **Complete** pada dokumen.

> **Catatan:** Jika penerimaan RDO dilakukan sebagian, sistem akan mengurangi Qty Delivered dengan jumlah yang telah diterima sebelumnya saat user melakukan penerimaan berikutnya.

## Penerimaan dengan Mempertimbangkan Kapasitas Locator

Setiap locator memiliki kapasitas untuk menampung product. User dapat mengatur kapasitas dan allowance (batas tambahan kapasitas) pada masing-masing locator melalui menu **SIS Subbrand Capacity** yang dijelaskan pada bab Routing.

Konfigurasi kapasitas dan allowance membantu user mengontrol penerimaan barang agar tidak melebihi kapasitas locator.

### Konfigurasi Check SubBrand Capacity

Setelah menentukan kapasitas dan allowance, user perlu melakukan konfigurasi pada **Document Type Inventory Move Receipt** melalui field **Check SubBrand Capacity**.

- **Check SubBrand Capacity = Yes** — Sistem memeriksa kapasitas locator tujuan sebelum memproses Inventory Move Receipt. Jika kapasitas masih mencukupi, sistem mengizinkan transaksi diproses. Jika kapasitas terlampaui, sistem menolak transaksi dan menampilkan error **Over Capacity**.
- **Check SubBrand Capacity = No** — Sistem tidak memeriksa kapasitas locator tujuan saat memproses Inventory Move Receipt.

Konfigurasi kapasitas ini hanya berlaku untuk product yang memiliki **Subbrand**. Product yang tidak menggunakan Subbrand tidak mengikuti pemeriksaan kapasitas berdasarkan konfigurasi tersebut.

## Tipe RDO

Mekanisme RDO dibedakan menjadi dua tipe: **RDO Pusat** dan **RDO Outlet**. Perbedaan utamanya terletak pada fungsi warehouse di header:

- **RDO Pusat** — Warehouse di header berfungsi sebagai **Warehouse From** (asal).
- **RDO Outlet** — Warehouse di header berfungsi sebagai **Warehouse To** (tujuan).

Tipe RDO dikonfigurasi di Document Type RDO.
### Konfigurasi Document Type RDO

1. Buka menu **Document Type**.
2. Pada field **Document Base Type**, pilih **SIS RDO**.
3. Pada field **RDO. Document Type Delivery**, tentukan document type Delivery.
4. Pada field **RDO. Document Type Receipt**, tentukan document type Receipt.
5. Tentukan **RDO Type**.

![rdo](../tipe_rdo.png "RDO Type") {#Figure380}

6. Klik **Save**.
### RDO Pusat

RDO Pusat memiliki dua mekanisme: **multi warehouse tujuan** dan **satu warehouse tujuan**.
#### Konfigurasi Multi Warehouse Tujuan

1. Buka menu **Document Type**.
2. Pada field **Document Base Type**, pilih **SIS RDO**.
3. Pada field **RDO. Document Type Delivery**, tentukan document type Delivery.
4. Pada field **RDO. Document Type Receipt**, tentukan document type Receipt.
5. Tentukan **RDO Type**.
6. Pada field **Multi Warehouse To**:
- **Dicentang** — Warehouse To dapat ditentukan lebih dari satu.
- **Tidak dicentang** — Warehouse To ditentukan di header pada field **Warehouse To**.

![rdo](../multi_wh_to.png "Konfigurasi Multi Warehouse Tujuan") {#Figure381}

7. Klik **Save**.

#### Proses RDO Pusat dengan Multi Warehouse Tujuan

Pada mekanisme ini, user menentukan warehouse tujuan di RDO Line untuk masing-masing produk.

1. Buka menu **SIS RDO**.
2. Tentukan **Document Type** — pastikan RDO Type adalah **Pusat**.
3. Tentukan **Warehouse** dan **Locator** asal.
4. Klik **Generate RDO Line**.
5. Tentukan **produk** dan **quantity** yang akan diproses.
6. Klik **SIS Generate RDO Line**.
7. Masuk ke tab **Line**.
8. Tentukan **Warehouse** dan **Locator** tujuan untuk produk yang akan diproses.

![rdo](../rdo_wh_multi.png "RDO Pusat dengan Multi Warehouse Tujuan") {#Figure382}

9. Klik **Save**.
10. Ulangi langkah 8–9 untuk produk lainnya.
11. Klik **Complete**.

Saat RDO di-complete, sistem otomatis membuat dokumen **Inventory Move Delivery** dan **Inventory Move Receipt** (jika dikonfigurasi auto receipt).

> **Catatan:** Warehouse dan Locator tujuan wajib diisi. Jika belum ditentukan, RDO Line tidak dapat disimpan dan dokumen RDO tidak dapat di-complete.
#### Proses Inventory Move Delivery

1. Buka menu **SIS RDO**.
2. Tentukan RDO yang sudah diproses sebelumnya.
3. Masuk ke tab **Delivery**.
4. Klik **Inventory Move** yang ter-create.
5. Pada menu Inventory Move, verifikasi informasi di header.
6. Masuk ke **Move Line**.
7. Verifikasi dan tentukan **quantity** produk yang akan diproses.
8. Klik **Save**.
9. Klik **Complete** pada dokumen.

#### Proses Inventory Move Receipt Manual

Setelah Delivery selesai, lakukan penerimaan ke warehouse tujuan:

1. Buka menu **Inventory Move**.
2. Klik **New**.
3. Tentukan **Document Type**.
4. Input dokumen **Inventory Move Delivery** sebelumnya pada field **Movement Source/Target**.
5. Informasi RDO otomatis tersalin ke Inventory Move Receipt.
6. Field **Warehouse From** terisi otomatis sesuai warehouse tujuan dari Inventory Move Delivery.
7. Field **Warehouse To** terisi otomatis sesuai warehouse tujuan.
8. Klik **Save**.

Sistem otomatis menyalin Move Line dari Inventory Move Delivery, dengan **Locator tujuan** sesuai RDO Line.

9. Verifikasi **produk**, **quantity**, serta **Locator** asal dan tujuan.
10. Klik **Save**.
11. Klik **Complete** pada dokumen.

#### Proses RDO Pusat dengan Satu Warehouse Tujuan

1. Buka menu **SIS RDO**.
2. Tentukan **Document Type** — pastikan RDO Type adalah **Pusat**.
3. Tentukan **Warehouse** dan **Locator** asal.
4. Tentukan **Warehouse To** dan **Locator To**.

![rdo](../rdo_wh_1.png "RDO Pusat dengan Satu Warehouse Tujuan") {#Figure383}

5. Klik **Generate RDO Line**.
6. Tentukan **produk** dan **quantity** yang akan diproses.
7. Klik **SIS Generate RDO Line**.
8. Masuk ke tab **Line**.
9. Verifikasi **produk** dan **quantity** yang akan diproses.
10. Klik **Save**.
11. Klik **Complete** pada dokumen.

Proses Inventory Move Delivery dan Receipt sama seperti sebelumnya. Inventory Move Receipt dapat dibuat otomatis atau manual sesuai konfigurasi di Document Type RDO.

### RDO Outlet

Pada RDO Outlet, Warehouse From dapat multi, sedangkan Warehouse To hanya satu. Artinya, beberapa gudang bahan dapat mengirimkan produk ke satu outlet atau showroom. Karena warehouse asal dapat berbeda untuk setiap produk, lakukan konfigurasi rute pada setiap produk — sistem mengambil informasi Warehouse From dari rute tersebut.
#### Konfigurasi Master Rute

1. Buka menu **SIS Route**.
2. Klik **New**.
3. Isi **Search Key** dan **Name** untuk rute.

![rute](../header_rute.png "Rute") {#Figure328}

5. Masuk ke tab **Route Line**.
6. Tentukan **Warehouse Tujuan**.

![rute](../rute_line.png "Rute") {#Figure329}

7. Klik **Save**.

#### Konfigurasi Rute pada Product

1. Buka menu **Product**.
2. Tentukan **product** yang akan dikonfigurasi.
3. Masuk ke tab **Product Route**.
4. Tentukan **rute** untuk product tersebut.
5. Tentukan **Warehouse Asal**.

![rdo](../product_rute.png "Konfigurasi Rute di Product") {#Figure384}

5. Klik **Save**.

#### Proses RDO Outlet

1. Buka menu **SIS RDO**.
2. Tentukan **Document Type** — pastikan RDO Type adalah **Outlet**.
3. Tentukan **Warehouse** dan **Locator** tujuan.

![rdo](../rdo_outlet.png "Warehouse Tujuan RDO Outlet") {#Figure385}

4. Klik **Generate RDO Line**.
5. Tentukan **produk** dan **quantity** yang akan diproses.
6. Klik **SIS Generate RDO Line**.
7. Masuk ke tab **Line**.
8. Verifikasi **produk** dan **quantity** yang akan diproses.
9. **Warehouse** dan **Locator From** terisi otomatis sesuai warehouse asal pada rute.
10. **Warehouse** dan **Locator To** terisi otomatis sesuai warehouse tujuan di header.

![rdo](../rdo_ot_2.png "RDO Line atas RDO Outlet") {#Figure386}

11. Klik **Save**.
12. Klik **Complete** pada dokumen.

Saat RDO di-complete, sistem otomatis membuat dokumen **Inventory Move Delivery** dan **Inventory Move Receipt** (jika dikonfigurasi auto receipt). Proses Inventory Move Delivery dan Receipt sama seperti sebelumnya, dan Receipt dapat dibuat otomatis atau manual sesuai konfigurasi di Document Type RDO.

## RDO untuk POP

Pada proses Production Order Planning (POP), sistem akan membuat Inventory Move secara otomatis ketika Manufacturing Order (MO) digenerate, berdasarkan Routing yang telah ditentukan pada masing-masing produk.

Namun, pada kondisi tertentu, perpindahan bahan baku untuk kebutuhan produksi dilakukan secara manual melalui RDO. Untuk menghubungkan transaksi RDO dengan POP, sistem menyediakan field **Production Order Planning** dan **Manufacturing Order** pada header RDO. Melalui field tersebut, user dapat menentukan POP dan MO yang akan dipenuhi oleh transaksi RDO. Berikut langkah-langkah untuk membuat RDO untuk POP dengan satu warehouse tujuan:

1. Buka menu **SIS RDO**.
2. Tentukan **Document Type** — pastikan RDO Type adalah **Pusat**.
3. Tentukan **Warehouse** dan **Locator** asal.
4. Tentukan **Warehouse To** dan **Locator To**.
5. Pada field **Production Order Planning**, pilih dokumen POP yang akan direlasikan.
6. Pada field **Manufacturing Order**, pilih MO yang terkait dengan POP tersebut

![rdo](../rdo_pop.png "RDO atas POP") {#Figure393}

7. Klik **Save**.
8. Klik **Generate RDO Line**.
9. Tentukan **produk** dan **quantity** yang akan diproses.
10. Klik **SIS Generate RDO Line**.
11. Masuk ke tab **Line**.
12. Verifikasi **produk** dan **quantity** yang akan diproses.
13. Klik **Save**.
14. Klik **Complete** pada dokumen.

Setelah RDO di-Complete, sistem akan membuat dokumen **Inventory Move Delivery** secara otomatis. Informasi **POP, POP Line, dan MO** pada Inventory Move Delivery akan terisi otomatis berdasarkan POP dan MO yang telah ditentukan pada header RDO.

![rdo](../deliv_pop.png "Inventory Move Delivery RDO atas POP") {#Figure394}

Hal yang sama berlaku pada proses penerimaan. Ketika **Inventory Move Receipt** dibuat secara manual atau terbentuk secara otomatis sesuai konfigurasi Auto Receipt pada Document Type RDO, informasi POP, POP Line, dan MO akan tersalin secara otomatis ke header Inventory Move Receipt.

Dengan demikian, Inventory Move Delivery dan Inventory Move Receipt yang terbentuk dari RDO memiliki relasi dengan POP dan MO terkait, sehingga transaksi perpindahan bahan baku untuk kebutuhan produksi dapat ditelusuri berdasarkan dokumen produksinya.

## Auto Close RDO

Dalam periode RDO mingguan atau bulanan, perusahaan dapat memiliki banyak dokumen RDO, terutama karena jumlah outlet cukup banyak. RDO terdiri dari dua tipe, yaitu **Outlet** dan **Pusat**. Untuk memudahkan pengelolaan dokumen, RDO yang memenuhi kondisi tertentu dapat ditutup secara otomatis oleh sistem.

Proses auto close dapat dijalankan melalui **Scheduler** dan menu **SIS Close RDO**. Sebelum menjalankannya, tentukan konfigurasi **Closed In Days** pada Document Type SIS RDO.

### Konfigurasi Closed In Days di Document Type SIS RDO

1. Buka menu **Document Type**.
2. Tentukan Document Type **SIS RDO** yang akan dikonfigurasi.
3. Pada field **Closed In Days (Complete)**, tentukan jangka waktu RDO berstatus _Complete_ akan di-_close_.
4. Pada field **Closed In Days (Draft)**, tentukan jangka waktu RDO berstatus _Draft_ akan di-_void_.
5. Pada field **Closed In Days (Prepare)**, tentukan jangka waktu RDO berstatus _Prepare/In Progress/Invalid_ akan di-_close_.
6. Klik **Save**.

Nilai **Closed In Days** menentukan jumlah hari sejak **Document Date** sebelum RDO dapat ditutup otomatis. Setelah melewati periode tersebut, RDO yang memenuhi kondisi diproses menjadi _Closed_ oleh sistem.

#### Syarat RDO yang Dapat Di-close

- RDO berstatus **Draft**.
- RDO berstatus **Complete** namun Movement Delivery masih berstatus **Draft/In Progress**.

Selain kedua kondisi tersebut, sistem tidak melakukan close RDO.

> **Catatan:** Jika **Closed In Days** diset **0**, RDO dengan document type tersebut tidak akan diproses (baik berstatus Draft, Prepare, maupun Complete).

### Close RDO Manual

Proses penutupan RDO juga dapat dilakukan secara manual. Ikuti langkah berikut:

1. Buka menu **SIS Close Document RDO**.
2. Tentukan **Document Date**. Sistem menghitung selisih antara Document Date RDO dengan batas waktu yang ditentukan di document type.
3. Tentukan **Document Type** yang akan diproses.
4. Klik **OK**.

### Close RDO melalui Scheduler

Jika menggunakan Scheduler, RDO otomatis berstatus _Closed_ sesuai konfigurasi **Closed In Days** pada Document Type SIS RDO. Ikuti langkah berikut untuk mengkonfigurasi Scheduler:

1. Buka menu **Scheduler**.
2. Input **Name** dengan **SIS Close RDO**.
3. Pada field **Process**, input **SIS Close RDO**.
4. Pada field **Schedule**, tentukan jadwal eksekusi (menit, jam, atau hari).
5. Pada field **Days to Keep Log**, tentukan berapa lama log hasil eksekusi disimpan oleh sistem.
6. Klik **Save**.
7. Klik **Not Schedule**.
8. Klik **OK**.

Setelah berstatus _Closed_, dokumen tidak dapat digunakan untuk transaksi lanjutan dan dinyatakan selesai sesuai proses bisnis yang berlaku.

## RDO System 01

Fitur RDO System 01 digunakan untuk mengakomodasi proses RDO yang melibatkan dua sistem, yaitu **System 01** dan **General**. Distribusi quantity antara kedua sistem ditentukan melalui konfigurasi sistem.

Ketika dokumen RDO berhasil dicomplete, sistem akan otomatis membuat Inventory Move dengan dua Document Type, yaitu Movement Delivery (General) dan Movement Delivery 01 (System 01). Quantity pada masing-masing Inventory Move akan dibagi sesuai dengan proporsi distribusi yang telah dikonfigurasi sebelumnya.

### Konfigurasi Proporsi Distribusi

Sebelum melakukan transaksi RDO, user perlu mengatur proporsi distribusi antara System 01 dan General melalui menu **System Configurator** dengan langkah berikut:

1. Buka menu **System Configurator**.
2. Klik **New**.
3. Isi field **Name** dengan **SIS_DEFAULT_DISTRIBUTION**.
4. Isi field **Configured Value** dengan nilai angka distribusi sesuai kebijakan perusahaan.
5. Klik **Save**.

### Konfigurasi Document Type

Setelah mengatur proporsi distribusi, tentukan Document Type yang akan digunakan untuk membuat Inventory Move General dan System 01.

1. Buka menu **Document Type**.
2. Pilih Document Type RDO yang akan dikonfigurasi.
3. Pada field **RDO. Document Type Delivery**, tentukan Document Type untuk Movement Delivery General.
4. Pada field **Document Type Movement Deliver 01**, tentukan Document Type untuk Movement Delivery System 01.
5. Klik **Save**.

### Transaksi RDO dengan Multi Warehouse Tujuan

Setelah konfigurasi selesai, user dapat melakukan transaksi RDO dengan beberapa warehouse tujuan melalui langkah berikut:

1. Buka menu **SIS RDO**.
2. Klik **New**.
3. Pilih Document Type yang telah dikonfigurasi sebelumnya.
4. Tentukan **Warehouse** dan **Locator From**.
5. Klik **Generate RDO Line**.
6. Pilih product yang akan diproses.
7. Tentukan quantity yang akan diproses.
8. Klik **SIS Generate RDO Line**.
9. Buka tab **RDO Line**.
10. Tentukan **Warehouse** dan **Locator Tujuan** untuk masing-masing line.
11. Klik **Save**.
12. Klik **Complete**.

Setelah RDO berhasil dicomplete, sistem akan otomatis membuat dua Inventory Move berdasarkan Document Type yang telah dikonfigurasi, yaitu Movement Delivery (General) dan Movement Delivery 01 (System 01).

Quantity pada kedua Inventory Move tersebut akan didistribusikan sesuai dengan proporsi yang telah ditentukan pada konfigurasi SIS_DEFAULT_DISTRIBUTION. Dengan demikian, satu dokumen RDO dapat menghasilkan Inventory Move untuk General dan System 01 sesuai pembagian quantity yang berlaku.