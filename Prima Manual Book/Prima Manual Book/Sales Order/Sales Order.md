# Sales Order

**Sales Order** merupakan dokumen yang digunakan untuk mencatat dan mengelola pesanan customer sebelum barang diproses untuk pengiriman. Sales Order menjadi dasar dalam proses pemenuhan pesanan, termasuk proses **Shipment** dan pembuatan **Sales Invoice**.
## Konfigurasi Document Type Sales Order

Sebelum melakukan transaksi Sales Order, perlu dilakukan konfigurasi pada **Document Type Sales Order**. Konfigurasi ini digunakan untuk menentukan jenis order, sumber ICPL, serta proses otomatis yang dijalankan setelah Sales Order di-complete. Field yang perlu dikonfigurasi meliputi:

- **SO ICPL Type 1** — Digunakan untuk menentukan jenis ICPL yang digunakan pada Sales Order, yaitu ICPL Offline, Online, Intercompany, atau Stock Opname.
- **SO Sub Type**  — Dipilih Standard Order untuk transaksi Sales Order reguler.
- **PO/SO Generate MR/Shipment**  — Digunakan untuk mengaktifkan proses auto generate Shipment berdasarkan Sales Order saat dokumen di-complete.

![so](../doc_so.png "Konfigurasi Document Type Sales Order") {#Figure279}

- **Document Action Shipment**  — Digunakan untuk menentukan status dokumen Shipment yang dihasilkan secara otomatis, sesuai dengan proses operasional yang diterapkan.
## Konfigurasi ICPL pada Warehouse

ICPL yang digunakan pada Sales Order ditentukan berdasarkan konfigurasi **Document Type** dan **Warehouse**. Document Type Sales Order akan mengambil informasi ICPL yang telah dikonfigurasi pada Warehouse.

Pada Warehouse, user perlu melakukan konfigurasi ICPL sesuai kebutuhan operasional, meliputi:

- ICPL Offline
- ICPL Online
- ICPL Stock Opname
- ICPL Intercompany

Setelah konfigurasi dilakukan, informasi ICPL yang sesuai akan terisi secara otomatis pada saat user membuat Sales Order berdasarkan Warehouse yang dipilih.
## Konfigurasi Auto Generate Sales Invoice

Fitur **Auto Invoice AP/AR** digunakan untuk membentuk Sales Invoice secara otomatis setelah dokumen Shipment di-complete. Dengan konfigurasi ini, user tidak perlu membuat Sales Invoice secara manual.

Konfigurasi dilakukan pada **Document Type MM Shipment** dengan langkah berikut:

1. Buka menu **Document Type**.
2. Pilih **MM Shipment** yang digunakan untuk transaksi Sales Order.
3. Centang **Auto Invoice AP/AR** untuk mengaktifkan proses auto generate invoice.
4. Pada field **Document Type Invoice AP/AR**, pilih Document Type invoice yang akan digunakan.
5. Pada field **Document Action Invoice AP/AR**, tentukan status invoice yang dihasilkan secara otomatis, yaitu **Prepare** atau **Complete**.

![shipment](../doc_shipment.png "Konfigurasi Document Type Shipment") {#Figure280}


6. Klik **Save**.

## Validasi Tanggal Transaksi

Allow Future Doc merupakan fitur yang digunakan untuk menentukan apakah Date Ordered pada transaksi dapat menggunakan tanggal di masa mendatang (_future date_).

![allow future date](../allow_date_so.png "Konfigurasi Allow Future Date") {#Figure279}

- Jika Allow Future Doc dicentang (_checked_), transaksi diperbolehkan menggunakan _future date_ pada Date Ordered.
- Jika Allow Future Doc tidak dicentang (_unchecked_), transaksi tidak diperbolehkan menggunakan _future date_ pada Date Ordered.
## Proses Sales Order

1. Buka menu **Sales Order**.
2. Pilih **Document Type** sesuai kebutuhan transaksi.
3. Input informasi pada bagian **Header**.
4. Pilih **Warehouse** yang digunakan untuk transaksi.
5. Sistem akan mengisi informasi **ICPL** dan **Price List** secara otomatis berdasarkan konfigurasi Warehouse.
6. Buka tab **Order Line**.
7. Input **Product** dan **Quantity**.

![so](../so_line.png "Sales Order") {#Figure281}

8. Klik **Save**.
9. Klik **Complete** dokumen.

Setelah Sales Order di-complete, sistem akan membentuk **Shipment** secara otomatis apabila konfigurasi **PO/SO Generate MR/Shipment** telah diaktifkan pada Document Type Sales Order.

### Sales Order dengan Product ASI

Untuk transaksi Sales Order pada produk yang menggunakan **ASI**, lakukan konfigurasi pada Document Type terlebih dahulu.

#### Konfigurasi Document Type

1. Buka menu **Document Type**.
2. Pilih **MM Shipment** yang digunakan untuk transaksi Sales Order.
3. Centang **Auto Invoice AP/AR** untuk mengaktifkan proses auto generate invoice.
4. Pada field **Document Type Invoice AP/AR**, pilih document type invoice yang akan digunakan.
5. Pada field **Document Action Invoice AP/AR**, tentukan status invoice yang dihasilkan secara otomatis: _Prepare_ atau _Complete_.
6. Centang field **Using Attribute**.
7. Klik **Save**.

#### Langkah Sales Order dengan ASI Manual

Setelah Document Type dikonfigurasi, ikuti langkah berikut:

1. Buka menu **Sales Order**.
2. Pilih **Document Type** sesuai kebutuhan transaksi.
3. Input informasi pada bagian **Header**.
4. Pilih **Warehouse** yang digunakan untuk transaksi.
5. Sistem otomatis mengisi **ICPL** dan **Price List** berdasarkan konfigurasi Warehouse.
6. Buka tab **Order Line**.
7. Input **Product** dan **Quantity**.
8. Masuk ke tab **Attributes**.
9. Klik kolom **Attribute Set Instance**.
10. Klik **Select Existing Record**.
11. Pilih **ASI** yang akan dijual.
12. Sistem otomatis mengisi field **Qty ASI** berdasarkan nilai **Movement Qty** dari masing-masing ASI. Field ini menampilkan total quantity dari seluruh ASI yang terkait dengan Order Line tersebut.
13. Klik **OK**.
14. Klik **Save**.
15. Klik **Complete** pada dokumen.

Informasi ASI otomatis tersalin ke **Shipment**, sehingga user tidak perlu menentukan ASI kembali saat proses Shipment.

#### Langkah Sales Order dengan Generate ASI

1. Buka menu **Sales Order**.
2. Pilih **Document Type** sesuai kebutuhan transaksi.
3. Input informasi pada bagian **Header**.
4. Pilih **Warehouse** yang digunakan untuk transaksi.
5. Sistem otomatis mengisi **ICPL** dan **Price List** berdasarkan konfigurasi Warehouse.
6. Buka tab **Order Line**.
7. Input **Product** dan **Quantity**.
8. Klik button **Generate Attributes**.
9. Klik **Requery**.
10. Pilih **ASI** dan **Qty** yang akan dipindahkan. Untuk memfilter ASI berdasarkan Purchase Order, input nomor dokumen PO pada field **ASI Description**.

![asi](../so_asi.png "Generate Attribute Set Instance") {#Figure375}

8. Klik **SIS Generate Attributes**.
9. Klik **Save**.
10. Field **Qty ASI** terisi otomatis sesuai **Qty** pada masing-masing ASI. Field ini menampilkan total quantity dari seluruh ASI yang ada.
11. Klik **Complete**.

Pada tab **Attribute**, sistem menampilkan ASI yang berhasil ter-generate sesuai ASI yang dipilih, dengan quantity masing-masing ASI sesuai yang telah ditentukan.
## Proses Shipment

Shipment merupakan dokumen yang digunakan untuk mencatat proses pengiriman barang kepada customer. Informasi Shipment yang terbentuk secara otomatis akan mengacu pada Sales Order, termasuk **Product, Quantity, Price**, dan informasi terkait lainnya. Proses Shipment:

1. Buka dokumen **Shipment** yang terbentuk dari Sales Order.
2. Periksa informasi shipment.
3. Klik **Save** apabila terdapat perubahan yang diperlukan.
4. Klik **Complete** untuk menyelesaikan dokumen Shipment.

Apabila konfigurasi **Auto Invoice AP/AR** telah diaktifkan pada Document Type Shipment, sistem akan membentuk **Sales Invoice** secara otomatis setelah Shipment di-complete.
## Proses Sales Invoice

Sales Invoice yang terbentuk secara otomatis akan mengacu pada informasi transaksi sebelumnya, termasuk **Product, Quantity, Price**, dan informasi terkait lainnya. Proses Sales Invoice:

1. Buka **Sales Invoice** yang terbentuk dari Shipment.
2. Periksa informasi invoice.
3. Klik **Save** apabila diperlukan.
4. Klik **Complete** untuk menyelesaikan Sales Invoice.

Status Sales Invoice setelah terbentuk akan mengikuti konfigurasi **Document Action Invoice AP/AR** pada Document Type Shipment.
## Customer Return

Customer Return digunakan untuk memproses pengembalian barang dari customer atas barang yang sebelumnya dikirim melalui proses penjualan. Saat proses ini dijalankan, sistem menambah stok, mencatat transaksi pengembalian, dan menjaga konsistensi data inventory serta transaksi penjualan.

Proses Customer Return dimulai dari **Sales Order**, kemudian dilanjutkan dengan pembuatan **RMA Type**, **Customer RMA**, **Customer Return**, dan **AR Credit Memo**. Proses dari Customer RMA hingga AR Credit Memo dapat dilakukan dalam satu rangkaian proses.
### Konfigurasi Document Type Customer RMA

Sebelum melakukan proses Customer RMA, lakukan konfigurasi pada Document Type Customer RMA:

1. Buka menu **Document Type**.
2. Klik **New**.
3. Isi **Name** sesuai kebutuhan operasional.
4. Pada field **Document Base Type**, pilih **Sales Order**.
5. Centang field **Auto Return Material**.
6. Tentukan **Document Type** dan **Document Action** atas return.

![doc type](../doc_CUS_rma.png "Document Type Customer RMA") {#Figure294}

7. Klik **Save**.
### Konfigurasi Document Type Customer Return

Sebelum melakukan transaksi Customer Return, perlu dilakukan konfigurasi **Document Type** yang digunakan untuk proses penerimaan barang retur dari customer. Langkah konfigurasi:

1. Buka menu **Document Type**.
2. Klik **New**.
3. Isi **Name** sesuai kebutuhan operasional.
4. Pada field **Document Base Type**, pilih **Material Receipt**.
5. Centang **Document Number Is Controlled**.
6. Centang **MR. Auto Invoice AP/AR** untuk mengaktifkan pembentukan invoice secara otomatis.
7. Pada field **MR. Document Type Invoice AP/AR**, pilih Document Type **AR Credit Memo** yang telah dikonfigurasi.
8. Pada field **MR. Document Action Invoice AP/AR**, tentukan status Credit Memo yang terbentuk secara otomatis, yaitu **Prepare** atau **Complete**.

![cr](../doc_cut_return.png "Konfigurasi Document Type Customer Return") {#Figure282}


9. Klik **Save**.
### Proses Customer Return

#### Customer RMA

Customer RMA berfungsi sebagai dokumen otorisasi pengembalian barang dari customer dan menghubungkan proses Customer Return dengan Shipment yang menjadi referensi. UoM yang dikonfigurasi di Customer RMA otomatis disalin ke dokumen **Customer Return** dan **AR Credit Memo**, sehingga UoM pada ketiga dokumen tetap selaras. Ikuti langkah berikut untuk membuat Customer RMA:

1. Buka menu **Customer RMA**.
2. Pilih **Document Type**.
3. Tentukan **RMA Type**.
4. Pada field **Shipment**, pilih dokumen **Shipment** yang akan direferensikan.
5. Klik **Create Lines From**.

![rma](../cus_rma.png "Customer RMA") {#Figure295}

6. Tentukan **quantity** produk yang akan di-return.
7. Klik **Create Line From RMA**.
8. Sistem otomatis membuat RMA Line berdasarkan line yang dipilih.
9. Verifikasi **quantity** dan **UoM** di RMA Line.
10. Klik **Save**.
11. Klik **Complete**.

Saat Customer RMA di-complete, sistem otomatis membuat dokumen **Customer Return** dengan status sesuai konfigurasi Document Type Customer RMA.
#### Customer Return

1. Buka menu **Customer Return**.
2. Cari dokumen Customer Return yang ter-create dengan menginput nomor dokumen **Customer RMA**.
3. Informasi dari Customer RMA — termasuk quantity, price, UoM, dan informasi Business Partner — otomatis tersalin ke **Customer Return Line**.

![return](../cus_return.png "Customer Return") {#Figure296}

4. Klik **Complete**.

![jurnal return](../jurnal_cus_ret.png "Jurnal Customer Return") {#Figure297}
### Pembentukan AR Credit Memo

Saat **Customer Return** di-complete, sistem akan membentuk **AR Credit Memo** secara otomatis apabila konfigurasi **MR. Auto Invoice AP/AR** telah diaktifkan pada Document Type Customer Return.

AR Credit Memo yang terbentuk akan menggunakan **Document Type AR Credit Memo** dan **Document Action** sesuai dengan konfigurasi pada field **MR. Document Type Invoice AP/AR** dan **MR. Document Action Invoice AP/AR**.

![cn customer return](../cn_so.png "Credit Memo Customer Return") {#Figure298}

![jurnal credit memo](../jurnal_cn_so.png "Jurnal Credit Memo") {#Figure299}

Pada menu **AR Credit Memo**, terdapat penambahan field **RMA** pada bagian header. Field ini menghubungkan AR Credit Memo dengan dokumen **Customer RMA** terkait.

![ap cn](../rma_ar.png "Informasi RMA di AR Credit Memo"){#Figure354}

Dengan adanya field **RMA**, user dapat mengetahui Customer RMA yang menjadi dasar transaksi AR Credit Memo, sehingga transaksi pengembalian barang dari customer dapat ditelusuri dengan lebih mudah.
## Informasi Customer Return di Sales Order

Saat customer melakukan return produk berdasarkan Shipment yang berasal dari Sales Order, informasi return tersebut otomatis tercatat di **Order Line**. Field **Qty Return** pada Order Line terisi otomatis sesuai quantity produk yang di-return. Jika tidak ada return, nilai Qty Return akan tetap **0**.

![qty return](../return_so.png "Informasi Qty Return") {#Figure285}

Informasi dokumen Customer Return juga ditampilkan pada tab **Customer Return** di Sales Order. Tab ini muncul secara otomatis dan menampilkan detail dokumen return jika terdapat produk yang dikembalikan oleh customer.

![return](../return_so2.png "Informasi Customer Return di Sales Order") {#Figure286}


### Informasi Cost Center di Sales Order

Di iDempiere, **Cost Center** merepresentasikan warehouse — keduanya memiliki data yang sama. Untuk mencegah user lupa menginput Cost Center saat membuat Sales Order, sistem otomatis mengisi field **Cost Center** di header Sales Order sesuai warehouse yang dipilih.

![cc so](../cost_center_so.png "Informasi Cost Center di Sales Order") {#Figure349}

Informasi Cost Center ini juga otomatis tersalin ke:

- **Order Line**
- **Shipment**
- **Sales Invoice**

Dengan demikian, seluruh transaksi tersebut dapat ditelusuri dan dikelompokkan berdasarkan **Cost Center**.

## POS Order dengan Price Actual

Transaksi POS Order merupakan transaksi yang diproses di luar sistem iDempiere melalui aplikasi Sky, kemudian diinput ke dalam sistem. Pada transaksi ini, user menginput harga jual atau **Price Actual** sesuai dengan harga transaksi di aplikasi Sky.

Harga actual dapat berbeda dengan harga pada Price List. Selisih antara kedua harga tersebut akan dihitung oleh sistem sebagai diskon. Saat ini, transaksi Sales Order tetap mewajibkan penggunaan Price List. Oleh karena itu, sebelum memproses POS Order, user harus memastikan bahwa produk dan warehouse yang digunakan sudah memiliki Price List (ICPL) yang sesuai. Jika Price List belum tersedia, transaksi Sales Order tidak dapat diproses.

Pada saat Sales Invoice dibuat, nilai piutang usaha (Account Receivable) akan mengikuti harga actual. Sementara itu, selisih antara harga pada Price List dan harga actual akan dicatat sebagai diskon yang mengurangi pendapatan.

### POS Order melalui Sales Order

1. Buka menu **Sales Order**.
2. Pilih transaksi POS Order yang akan diproses.
3. Verifikasi Warehouse, Target Document Type, Price List, Tax, dan field lainnya.
4. Buka tab **Order Line**.
5. Verifikasi Product dan Qty.
6. Tentukan **Price Entered** sesuai harga actual. Jika terdapat selisih dengan harga pada Price List, sistem akan menghitung selisih tersebut sebagai diskon secara otomatis.

![pos](../pos_line.png "Penentuan Harga Actual") {#Figure364}

7. Klik **Save**.
8. Klik **Complete** untuk menyelesaikan dokumen Sales Order.

### Proses Shipment (Customer)

Setelah Sales Order dicomplete, sistem dapat membuat Shipment secara otomatis sesuai konfigurasi pada Document Type POS Order. Jika Shipment tidak terbentuk secara otomatis, lakukan langkah berikut:

1. Buka menu **Sales Order**.
2. Pilih transaksi POS Order yang telah diproses.
3. Klik **Zoom Across** (ikon kaca pembesar dengan tanda plus).
4. Pilih **Shipment (Customer)** untuk membuka dokumen Shipment terkait.

![ship](../shipment.png "Shipment") {#Figure365}

5. Buka tab **Shipment Line**.
6. Verifikasi Product dan Qty.
7. Klik **Complete** untuk menyelesaikan dokumen Shipment.

### Proses Sales Invoice

Setelah Shipment diproses, sistem dapat membuat Sales Invoice secara otomatis sesuai konfigurasi pada Document Type Shipment. Untuk memproses invoice, lakukan langkah berikut:

1. Buka menu **Shipment (Customer)**.
2. Pilih transaksi Shipment yang telah diproses.
3. Klik **Zoom Across** (ikon kaca pembesar dengan tanda plus).
4. Pilih **Sales Invoice and Credit/Debit Note** untuk membuka dokumen invoice terkait.

![invoice](../sale_invoice.png "Sales Invoice") {#Figure366}

5. Buka tab **Invoice Line**.
6. Verifikasi Product, Qty, dan Price.
7. Klik **Complete** untuk menyelesaikan dokumen Sales Invoice.

Setelah Sales Invoice dicomplete, sistem akan membentuk jurnal akuntansi sesuai konfigurasi akun yang berlaku. Pada transaksi POS Order dengan perbedaan antara Price Actual dan Price List, nilai piutang usaha mengikuti harga actual, sedangkan selisih harga dicatat sebagai diskon yang mengurangi pendapatan.

Berikut contoh jurnal Sales Invoice apabila terdapat selisih antara Price Actual dan Price List yang dihitung sebagai diskon:

![sales](../jurnal_sales_invoice.png "Jurnal Sales Invoice") {#Figure367}

## POS Order dengan Force Price List

Pada transaksi POS Order, **Price Actual** biasanya mengikuti harga aktual di showroom atau outlet, yang dapat berbeda dengan **Price List**. Ketentuan ini berlaku untuk Sales Order **offline** dan **online**.

Untuk Sales Order **intercompany**, perlakuan harga berbeda. Price List yang digunakan adalah Price List intercompany, di mana harga yang ditetapkan user menjadi harga aktual sekaligus Price List, sehingga **tidak ada selisih** antara Price Actual dan Price List. Perbedaan perlakuan ini dikonfigurasi di level **Document Type Sales Order** melalui flag **Force Price List**:

- **Force Price List = Y** — Price Actual otomatis sama dengan Price List.
- **Force Price List = N** — Price Actual dapat berbeda dengan Price List.

![force](../force_pl.png "Konfigurasi Force Price List di Document Type") {#Figure379}
### Implementasi Sales Order dengan Force Price List

1. Buka menu **Sales Order**.
2. Pilih transaksi **POS Order** yang akan diproses.
3. Tentukan **Warehouse**, **Target Document Type**, **Tax**, dan field lainnya.
4. Buka tab **Order Line**.
5. Tentukan **produk** yang akan diproses.
6. Tentukan **quantity** produk.
7. Klik **Save**.

Saat dokumen disimpan, **Price Entered**, **Unit Price**, dan **List Price** terisi otomatis sesuai Price List.

![pc](../price_list_ic.png "Price Actual dengan ICPL Intercompany") {#Figure368}