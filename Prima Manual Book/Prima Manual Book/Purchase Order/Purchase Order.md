# Purchase Order

Purchase Order adalah dokumen yang digunakan untuk mencatat dan mengelola proses pemesanan barang atau jasa kepada supplier. Dokumen ini memuat informasi mengenai supplier, produk yang dipesan, jumlah, harga, tanggal pemesanan, metode pembayaran, dan informasi pendukung lainnya.

Di iDempiere, Purchase Order berfungsi sebagai dasar proses pengadaan barang — mulai dari pembuatan pesanan hingga penerimaan barang dan penagihan (Invoice). Dengan Purchase Order, perusahaan memastikan seluruh transaksi pembelian terdokumentasi dengan baik dan sesuai proses bisnis yang telah ditetapkan. 

Purchase Order dapat terbentuk dari transaksi **Requisition**. Tim purchasing membuat Requisition yang memuat produk dan quantity yang dibutuhkan, kemudian melakukan **Generate PO From Requisition**.
## Requisition

Requisition adalah dokumen yang digunakan untuk mengajukan kebutuhan pembelian barang atau jasa sebelum proses pembelian dilakukan melalui Purchase Order.

Pada Requisition, user dapat menentukan informasi berikut:

- **Product** atau item yang akan dibeli.
- **Quantity** yang dibutuhkan.
- **Warehouse** atau lokasi tujuan.
- **Business Partner (BP)** yang akan digunakan sebagai vendor.

Satu Requisition dapat memiliki beberapa Requisition Line, sehingga kebutuhan pembelian yang berbeda dapat dicatat dalam satu dokumen. Ikuti langkah berikut untuk membuat Requisition:

1. Buka menu **Requisition**.
2. Input **Warehouse** tujuan.
3. Tentukan **tanggal transaksi**.
4. Masuk ke **Requisition Line**.
5. Tentukan **Business Partner** yang akan digunakan.
6. Tentukan **produk** yang akan diproses.
7. Tentukan **quantity** yang dibutuhkan.

![line](../req_line.png "Requisition Line") {#Figure315}

8. Klik **Save**.
9. Klik **Complete** pada dokumen.

Setelah Requisition selesai diproses, langkah berikutnya adalah **Generate PO From Requisition** untuk membuat Purchase Order dari Requisition.

Sebelum melakukan generate, perlu diperhatikan bahwa produk yang diproses di Requisition kemungkinan belum memiliki price list. Untuk mengakomodasi kondisi ini, lakukan konfigurasi **SIS_StandardPL_ID** terlebih dahulu — price list yang dikonfigurasi akan dijadikan sebagai **standar price list** untuk produk yang belum memiliki price list saat di-generate ke Purchase Order.

![config](../std_pl.png "Konfigurasi Price List") {#Figure316}

Saat PO terbentuk dari proses generate, sistem otomatis menggunakan price list yang dikonfigurasi pada **SIS_StandardPL_ID**. User masih dapat mengedit price di PO Line sesuai kebutuhan. Dengan demikian, meskipun produk belum memiliki price list, proses Generate PO From Requisition tetap dapat dijalankan.

## Konfigurasi Purchasing di Product

Pada saat membuat Requisition, khususnya melalui proses **Production Order Planning (POP)**, setiap product yang perlu dibeli harus memiliki konfigurasi Purchasing dan Business Partner pada master product.

Dalam satu product, Business Partner yang digunakan untuk pembelian dapat lebih dari satu. Namun, konfigurasi **Current Vendor** pada master product hanya dapat menampung satu Business Partner.

Apabila user belum mengonfigurasi Purchasing pada product, sistem akan menggunakan Business Partner default yang ditentukan melalui System Configurator **SIS_DEFAULT_BP_ID_ON_REQUISITION**.

Untuk mengatur Business Partner default tersebut, lakukan konfigurasi dengan langkah-langkah berikut:

1. Login ke tenant masing-masing perusahaan.
2. Buka menu **System Configurator**.
3. Klik **New**.
4. Pada field **Name**, masukkan **SIS_DEFAULT_BP_ID_ON_REQUISITION**.
5. Pada field **Configured Value**, masukkan **C_BPartner_ID** sesuai dengan Business Partner yang akan dijadikan default.
6. Pada field **Configuration Level**, pilih **Client**.
7. Pastikan konfigurasi dibuat pada tenant perusahaan yang bersangkutan, bukan pada tenant **System**.
8. Klik **Save**.

![sistem](../bp_req.png "Konfigurasi Business Partner Default Requisition") {#Figure399}

Dengan konfigurasi tersebut, apabila Business Partner belum ditentukan pada tab **Purchasing** di master product, sistem akan menggunakan Business Partner default yang telah dikonfigurasi saat proses pembuatan Requisition.

## Generate PO From Requisition

Fitur **Generate PO From Requisition** digunakan untuk membuat Purchase Order berdasarkan Requisition Line yang telah dibuat. Proses generate PO dapat dilakukan dengan memilih satu atau beberapa Requisition Line — termasuk dari satu maupun beberapa Requisition. 

Pada window Generate PO From Requisition, sistem menampilkan informasi Qty dan Applied Qty:

- Qty menunjukkan jumlah product dalam UOM Base.
- Applied Qty menunjukkan jumlah product dalam UOM yang digunakan pada proses purchasing, baik UOM Base maupun UOM Conversion.
- Jika user menggunakan UOM Conversion, nilai Applied Qty mengikuti quantity dalam UOM Conversion yang digunakan pada purchasing.
- Production Order Planning — Informasi nomor Production Order Planning atas requisition.
- Warehouse — Menentukan Warehouse tujuan pada transaksi Requisition. User dapat menggunakan field ini untuk memfilter data Requisition berdasarkan Warehouse yang dipilih.

Dengan demikian, Qty menjadi acuan jumlah product dalam UOM Base, sedangkan Applied Qty menunjukkan quantity yang digunakan pada transaksi Purchase Order sesuai UOM purchasing.

Sistem mengelompokkan Requisition Line berdasarkan Business Partner (BP) dengan ketentuan berikut:

- Jika beberapa Requisition Line memiliki BP yang sama, sistem menggabungkan seluruh Requisition Line tersebut ke dalam satu Purchase Order.
- Jika Requisition Line memiliki BP yang berbeda, sistem membuat Purchase Order terpisah untuk masing-masing BP.

Berikut contoh PO yang terbentuk dari beberapa dokumen Requisition dengan BP yang sama dan berbeda:

![multi](../multi_req.png "PO Multi Requisition") {#Figure230}

![beda bp](../multi_bp.png "PO Multi Requisition dan Multi Business Partner") {#Figure231}

Terdapat relasi antara quantity Requisition dan Purchase Order. Saat membuat Requisition, quantity yang diinput otomatis ter-set di Purchase Order pada tab **Requisition Line** sesuai quantity di Requisition. Jika menggunakan UoM Conversion, quantity yang ter-set adalah quantity dalam satuan **UoM Base**.

Berikut contoh relasi quantity Requisition dengan Purchase Order:

![qty](../req_pr_po.png "Qty Requisition pada Purchase Order") {#Figure275}

Saat melakukan Generate PO From Requisition, terdapat kemungkinan user memilih Target Document Type yang tidak sesuai dengan produk yang akan diproses. Contoh: produk yang diproses adalah produk aksesoris, namun Target Document Type yang dipilih adalah Purchase Order Bahan Mentah.

![po](../po_bb.png "Konfigurasi di Document Type Purchase Order") {#Figure338}

Untuk mencegah kesalahan tersebut, aktifkan konfigurasi Product Access atau Product Category Access pada Document Type Purchase Order. Dengan konfigurasi ini, sistem hanya memproses produk yang sesuai dengan filter yang telah dikonfigurasi. 

Jika produk pada Requisition berada di luar Product Access atau Product Category Access yang dikonfigurasi, Purchase Order tetap ter-generate namun PO Line tidak akan ter-create. Saat sistem mencoba membuat PO Line secara otomatis, PO juga tidak dapat diproses lebih lanjut.

![po](../po_kosong.png "PO Hasil Generate") {#Figure339}

### PO From Requisition

Purchase Order (PO) yang dibuat dari Requisition dapat diproses dengan quantity penuh maupun sebagian dari quantity Requisition. Namun, terdapat beberapa ketentuan yang perlu diperhatikan dalam menentukan quantity PO, yaitu:

1. **Product dengan Minimum Order Quantity (MOQ)**
    
    - Jika Qty Requisition lebih kecil dari MOQ, Qty PO dapat diproses hingga sebesar MOQ, baik secara penuh maupun sebagian, sesuai ketentuan sistem. Dengan demikian, Qty PO dapat lebih besar dari Qty Requisition apabila Qty Requisition berada di bawah MOQ.
    - Jika Qty Requisition lebih besar dari MOQ, Qty PO maksimal adalah Qty Requisition.

2. **Product tanpa MOQ**  
    Qty PO yang dapat diproses mengikuti Qty Requisition. Sistem tidak mengizinkan total Qty PO melebihi Qty Requisition.
    
3. **Product dengan MOQ dan Order Pack Quantity**  
    Jika Qty Requisition lebih besar dari MOQ dan product memiliki konfigurasi Order Pack Quantity, sistem akan menyesuaikan Qty PO berdasarkan MOQ dan kelipatan Order Pack Quantity, dengan tetap memperhatikan batas Qty Requisition.
    
    **Contoh:** MOQ sebesar 100 dan Order Pack Quantity sebesar 10. Jika Qty PO diinput 102, sistem akan menyesuaikannya menjadi 110. Apabila user mengubah Qty PO menjadi 102, sistem akan kembali menyesuaikannya menjadi 110 sesuai ketentuan Order Pack Quantity.

Satu Requisition dapat digenerate menjadi beberapa Purchase Order sesuai kebutuhan perusahaan. Namun, sistem akan memvalidasi total quantity PO yang telah diproses agar tidak melebihi quantity yang diperbolehkan pada Requisition.

**Contoh:**  
Satu Requisition memiliki Qty 200 tanpa konfigurasi MOQ. Requisition tersebut diproses menjadi dua PO:

- PO pertama: Qty 150
- PO kedua: Qty 70

PO pertama dapat diproses karena Qty 150 masih berada dalam batas Qty Requisition. Setelah PO pertama diproses, Qty yang masih tersedia untuk digenerate menjadi PO adalah 50. Oleh karena itu, PO kedua hanya dapat diproses maksimal sebanyak 50. Jika Qty PO kedua tetap 70, sistem akan menolak proses tersebut karena total Qty PO melebihi Qty Requisition.

Dengan demikian, user perlu memastikan Qty yang akan diproses pada setiap PO tidak melebihi quantity yang masih tersedia pada Requisition, dengan tetap memperhatikan ketentuan MOQ dan Order Pack Quantity jika berlaku.
## MOQ (Minimum Order Quantity)

Sistem menggunakan **Minimum Order Quantity (MOQ)** untuk menentukan batas minimum quantity yang dapat dipesan pada Purchase Order berdasarkan quantity pada Requisition.
### MOQ Dikonfigurasi

Jika produk memiliki konfigurasi MOQ dan **Qty Requisition < MOQ**, user dapat mengisi **Qty PO Release** lebih besar dari Qty Requisition dengan ketentuan Qty PO Release minimal memenuhi nilai MOQ.

Contoh:

- Qty Requisition = 10
- MOQ = 20
- Qty PO Release = 20 → **Diperbolehkan**, karena Qty Requisition lebih kecil dari MOQ dan Qty PO Release telah memenuhi nilai MOQ.

Namun, jika **Qty Requisition sudah sama dengan atau lebih besar dari MOQ**, Qty PO Release tidak boleh melebihi Qty Requisition.
### MOQ Tidak Dikonfigurasi

Jika produk tidak memiliki konfigurasi MOQ, sistem membatasi **Qty PO Release** agar tidak melebihi Qty Requisition.

Contoh 1:

- Qty Requisition = 10
- MOQ = tidak dikonfigurasi
- Qty PO Release = 10 → **Diperbolehkan**.

Contoh 2:

- Qty Requisition = 10
- MOQ = tidak dikonfigurasi
- Qty PO Release = 15 → **Tidak diperbolehkan**, karena melebihi Qty Requisition.
## Proses Purchase Order Manual

1. Buka menu **Purchase Order**
2. Tentukan **Target Document Type** yang akan diproses.
3. Input **Business Partner**
4. Kolom **Address** akan terisi secara otomatis berdasarkan alamat yang telah dikonfigurasi pada **Location** di master **Business Partner**.
5. Input **warehouse** untuk penempatan produk
6. Tentukan **Product** pada header jika diperlukan (opsional)
7. Tentukan **Style** pada header jika diperlukan (opsional)
8. Tentukan **Proses Finish** pada header jika diperlukan (opsional)


![style](../product_style.png "Konfigurasi Product dan Style") {#Figure389}

8. Masuk ke tab **PO Line**
9. Pilih **product** yang akan diproses
10. Input **quantity** product
11. Klik **save**
12. Klik **complete** pada dokumen
## Pengelolaan Purchase Order
### Perubahan Business Partner pada Purchase Order

Apabila terjadi kesalahan pemilihan **Business Partner (Supplier)**, perubahan Business Partner tidak dilakukan secara langsung pada dokumen Purchase Order, melainkan melalui menu **SIS Change BP PO**. Ikuti langkah berikut:

1. Pastikan dokumen PO masih berstatus **Draft**.
2. Pilih dokumen yang akan dilakukan perubahan
3. Klik ikon **Setting** (⚙), kemudian pilih **SIS Change BP PO**. 

![SIS Change BP PO](../SIS_Change_BP.png "SIS Change BP PO") {#Figure93}

4. Input **Business Partner** baru yang akan menggantikan Business Partner sebelumnya.

![Input Business Partner](../BP_Change.png "Business Partner"){#Figure94}

5. Klik **ok**

![Perubahan BP](../After_Cha_BP.png "Perubahan Business Partner") {#Figure101}

Sistem otomatis memperbarui informasi Business Partner pada dokumen Purchase Order.

**Catatan:** Perubahan Business Partner hanya dapat dilakukan pada Purchase Order yang masih berstatus **Draft**.
### Perubahan Warehouse pada Purchase Order

Jika terdapat perubahan tujuan gudang pada Purchase Order, lakukan perubahan melalui menu **SIS Change Warehouse Order**. Ikuti langkah berikut:

1. Buka menu Purchase Order
2. Cari dan pilih dokumen PO yang akan diubah warehousenya.
3. Klik ikon **Setting** (⚙), kemudian pilih **SIS Change Warehouse Order** 

![SIS Change WH](../Change_WH.png "SIS Change Warehouse") {#Figure96}

4. Pilih **Warehouse** baru sebagai tujuan penerimaan barang.

![Change Warehouse](../SIS_Change_WH.png "Change Warehouse Order"){#Figure95}

5. Klik **ok**

Sistem otomatis mencatat warehouse baru di tab **Listing PO Warehouse** pada dokumen PO. Tab ini berfungsi sebagai riwayat perubahan warehouse sehingga setiap perubahan dapat terlacak dengan baik.

![Listing WH](../Listing_WH.png "Listin Warehouse") {#Figure96}

**Catatan:** Perubahan Warehouse hanya dapat dilakukan pada Purchase Order yang masih berstatus **Complete** dan **Material Receipt** masih draft.
### Close Purchase Order

Dalam periode pembelian bulanan maupun tahunan, perusahaan dapat memiliki banyak dokumen Purchase Order (PO). Untuk memudahkan pengelolaan dokumen, PO yang telah berstatus **Complete** dan proses pembeliannya telah selesai dapat ditutup secara otomatis oleh sistem.

Proses auto close dijalankan melalui scheduler pada menu **SIS Close Document PO**. Sebelum menjalankan proses tersebut, user perlu menentukan konfigurasi **Closed In Days PO** pada Document Type Purchase Order.

![close](../close_po2.png "Konfigurasi Closed In Days di Document Type Purchase Order") {#Figure394}

Nilai Closed In Days PO digunakan untuk menentukan jumlah hari sejak **Date Ordered** sebelum PO dapat ditutup secara otomatis. Setelah melewati periode yang ditentukan, PO yang memenuhi kondisi akan diproses menjadi Closed oleh sistem.

Proses penutupan PO dilakukan melalui menu **SIS Close Document PO**. Ikuti langkah berikut:

1. Buka menu **SIS Close Document PO**
2. Input **Date Order From** dan **To**
3. Input **Document Type** yang akan diproses
4. Input **Business Partner** yang akan diproses

![Close PO](../Close_PO.png "Close Document PO") {#Figure97}

5. Klik **ok**

![PO Close](../PO_Close.png "PO Ter-Close") {#Figure98}

Proses **Close PO** juga dapat dijalankan melalui **Scheduler**. Jika menggunakan Scheduler, PO otomatis berstatus _Closed_ sesuai konfigurasi **Closed In Days** pada Document Type Purchase Order. Ikuti langkah berikut untuk mengkonfigurasi Scheduler Close PO:

1. Buka menu **Scheduler**.
2. Input **Name** dengan **SIS Close Document PO**.
3. Pada field **Process**, input **SIS Close Document PO**.
4. Pada field **Schedule**, tentukan jadwal eksekusi (menit, jam, atau hari).
5. Pada field **Days to Keep Log**, tentukan berapa lama log hasil eksekusi akan disimpan oleh sistem.

![plv](../sch_close_po.png "Konfigurasi Scheduler Auto Closed PO") {#Figure406}

6. Klik **Save**.
7. Klik **Not Schedule**.
8. Klik **Ok**.

Setelah berstatus **Closed**, dokumen tidak dapat digunakan untuk transaksi lanjutan dan dinyatakan selesai sesuai proses bisnis yang berlaku.

> **Catatan:** Proses **Close** hanya dapat dilakukan pada Purchase Order yang  berstatus **Complete**.
### Menghapus Purchase Order

Purchase Order dapat dihapus jika dokumen tidak lagi diperlukan, misalnya karena:

- Terjadi kesalahan input data.
- Purchase Order dibuat secara tidak sengaja (duplicate).
- Transaksi dibatalkan sebelum diproses lebih lanjut.
- Alasan operasional lainnya sesuai kebijakan perusahaan.

Lakukan penghapusan melalui menu **SIS Delete Document PO**. Ikuti langkah berikut:

1. Buka menu **SIS Delete Document PO**
2. Input **Date Order From** dan **To**
3. Input **Document Type** yang akan diproses
4. Input **Business Partner** yang akan diproses

![SIS Delete PO](../SIS_Delete_PO.png "SIS Delete Document PO") {#Figure99}

5. Klik **ok**

![PO Delete](../PO_Delete.png "PO Terhapus") {#Figure100}

> **Catatan:** Hanya Purchase Order berstatus **Draft** yang dapat dihapus melalui menu ini.

## Mekanisme Diskon di Purchase Order

Pada Purchase Order, sistem menggunakan **Price List** sebagai dasar perhitungan harga produk. Oleh karena itu, produk harus memiliki Price List sebelum user dapat menerapkan diskon.

User dapat menginput diskon dengan dua metode:
### Diskon dalam Value  

User menginput nominal diskon langsung pada field **Discount Value**. Sistem mengurangi Price List dengan nilai diskon tersebut untuk mendapatkan **Price Actual**, kemudian otomatis menghitung persentase diskonnya.

![value](../diskon_value.png "Diskon dalam Value") {#Figure256}
### Diskon dalam Persentase  

User menginput diskon dalam bentuk persentase (%) pada field **Discount %**. Sistem menghitung **Discount Value** berdasarkan Price List, kemudian menghitung **Price Actual**. Sistem juga otomatis menghitung nilai diskon dalam bentuk nominalnya.

![persen](../diskon_persen.png "Diskon dalam Persentase") {#Figure257}

Price List merupakan harga dasar, sedangkan diskon digunakan untuk mendapatkan harga setelah diskon (**Price Actual**). Kedua metode input diskon saling mengisi secara otomatis — jika user menginput salah satu, sistem otomatis menghitung yang lainnya.

### Konfigurasi Accounting Schema

Untuk transaksi yang memiliki diskon, tentukan terlebih dahulu akun yang digunakan untuk mencatat diskon tersebut. Lakukan konfigurasi dalam dua tahap berikut.

#### Konfigurasi Akun Diskon di Level Product

1. Buka menu **Product**.
2. Tentukan **product** yang akan dikonfigurasi.
3. Masuk ke tab **Accounting**.
4. Pada field **Trade Discount Granted**, tentukan akun atas diskon.

![diskon](../diskon_acc.png "Konfigurasi Account di Product") {#Figure368}

5. Klik **Save**.

#### Konfigurasi di Accounting Schema

Setelah akun ditentukan, aktifkan pencatatan diskon pada Accounting Schema:

1. Buka menu **Accounting Schema**.
2. Centang field **Post Trade Discount**.

![diskon](../diskon.png "Konfigurasi Accounting Schema") {#Figure369}

3. Klik **Save**.

Setelah kedua konfigurasi selesai, saat transaksi memiliki diskon, akun diskon tersebut otomatis muncul pada jurnal transaksi.
## Purchase Order Expense

PO Expense adalah Purchase Order yang digunakan untuk mencatat pengadaan barang atau jasa yang bersifat _expense_ dan tidak memerlukan proses penerimaan barang melalui Material Receipt (MR).

Berbeda dengan PO untuk pembelian barang persediaan, PO Expense tidak menambah stok. Oleh karena itu, setelah PO Expense diproses, transaksi tidak dilanjutkan ke proses Generate Material Receipt. Namun, PO Expense tetap dapat digunakan sebagai dasar pembuatan **AP Invoice**.
### Konfigurasi Product Expense

Product yang digunakan pada PO Expense harus dikonfigurasi sebagai _Expense_ agar transaksi tidak diperlakukan sebagai pembelian barang yang masuk ke stok. Berikut konfigurasi yang perlu diperhatikan pada Master Product:

- **Product Type** — Gunakan tipe **Expense**.
- **Purchase** — Aktifkan jika product dapat digunakan dalam transaksi purchasing.
- **UoM** — Tentukan sesuai kebutuhan transaksi, misalnya _Each_, _Hour_, _Service_, atau UoM lainnya.
- **Accounting** — Konfigurasi akun expense sesuai kebutuhan agar transaksi invoice tercatat ke akun yang tepat.
### Konfigurasi Document Type Purchase Order Expense

Sebelum membuat PO Expense, lakukan konfigurasi pada **Document Type** yang akan digunakan. Ikuti langkah berikut:

1. Buka menu **Document Type**.
2. Klik **New**.
3. Pada field **Document Base Type**, pilih **Purchase Order**.
4. Centang field **PO Expense**.

![doc type](../doc_po_expense2.png "Konfigurasi Document Type PO Expense") {#Figure285}

5. Pada field **Document Type Invoice Expense**, pilih Document Type AP Invoice yang digunakan untuk transaksi PO Expense.
6. Klik **Save**.

### Proses Purchase Order Expense

1. Buka menu **Purchase Order**.
2. Tentukan **Document Type** dengan PO Expense.
3. Input **Business Partner**.
4. Input **Warehouse**.
5. Masuk ke tab **PO Line**.
6. Pilih **product expense** yang akan diproses.

![po](../po_expense.png "PO Expense") {#Figure289}

7. Input **quantity** produk.
8. Klik **Save**.
9. Klik **Complete** pada dokumen.

Purchase Order (PO) dengan tipe **PO Expense** yang telah berstatus _Complete_ tidak akan menghasilkan dokumen Material Receipt (MR), baik secara otomatis maupun manual.

Sistem tidak mengizinkan pembuatan MR atas PO Expense. Apabila user mencoba membuat MR secara manual berdasarkan PO Expense tersebut, sistem akan menampilkan validasi bahwa PO Expense tidak diperbolehkan untuk membuat Material Receipt.

![mr](../error_mr_po_ex.png "Validasi Material Receipt atas PO Expense") {#Figure387}
### Invoice Purchase Order Expense

Invoice atas PO Expense dapat diproses melalui dua mekanisme — satu PO atau multi PO.
#### Satu Purchase Order

1. Buka menu **Purchase Invoice and Credit/Debit Note**.
2. **Target Document Type** akan terisi otomatis sesuai konfigurasi di document type Purchase Order.
3. Tentukan **Business Partner**.
4. Klik **Create Lines From**.
5. Input nomor PO yang akan diproses.


![invoice](../satu_inv_po_expense.png "Satu PO Expense") {#Figure286}

6. Klik **Save**.
7. Masuk ke **Invoice Line**.
8. Periksa **quantity** dan **price** yang ter-generate.
9. Klik **Complete**.

#### Multi Purchase Order

1. Buka menu **SIS Generate Invoice PO Expense**.
2. Klik **Requery**.
3. Tentukan nomor dokumen PO yang akan diproses.
4. **Document Type** akan terisi otomatis sesuai konfigurasi di Document Type Purchase Order.
5. Klik **SIS Generate Invoice PO Expense**.


![invoice](../inv_po_expense.png "Multi PO Expense") {#Figure287}

Invoice berhasil ter-generate dari dokumen Purchase Order yang ditentukan. Berikut contoh jurnal atas invoice dari PO Expense:

![jurnal](../jurnal_po_expense.png "Jurnal Invoice PO Expense") {#Figure288}
## Return to Vendor

Return to Vendor digunakan untuk mengembalikan barang kepada vendor atas barang yang sebelumnya diterima melalui proses pembelian. Saat proses ini dijalankan, sistem mengurangi stok, mencatat transaksi pengembalian, dan menjaga konsistensi data inventory serta transaksi pembelian.

Proses Return to Vendor dimulai dari pembuatan master **RMA Type**, kemudian **Vendor RMA**, **Return to Vendor**, dan **AP Credit Memo**. Proses dari Vendor RMA hingga AP Credit Memo dapat dilakukan dalam satu rangkaian proses. Namun, **RMA Type** sebagai master data harus dibuat terlebih dahulu.
### Konfigurasi RMA Type

Sebelum melakukan **Return to Vendor**, buat terlebih dahulu **RMA Type** sebagai kategori atau alasan pengembalian barang. Langkah konfigurasi:

1. Buka menu **RMA Type**.
2. Isi **Name** sesuai kebutuhan operasional.

![rma](../rma_type.png "RMA Type") {#Figure197}

3. Klik **Save**.
### Konfigurasi Document Type Vendor RMA

Sebelum melakukan proses Vendor RMA, lakukan konfigurasi pada Document Type Vendor RMA:

1. Buka menu **Document Type**.
2. Klik **New**.
3. Isi **Name** sesuai kebutuhan operasional.
4. Pada field **Document Base Type**, pilih **Purchase Order**.
5. Pada field **SO Sub Type** — Pilih **Return Material** untuk klasifikasi dokumen RMA.
6. Centang field **Auto Return Material**.
7. Tentukan **Document Type** dan **Document Action** atas return.

![vendor rma](../doc_rma.png "Document Type Vendor RMA") {#Figure293}

8. Klik **Save**.

### Konfigurasi Document Type Return to Vendor

1. Buka menu **Document Type**.
2. Klik **New**.
3. Isi **Name** sesuai kebutuhan operasional.
4. Pada field **Document Base Type**, pilih **Material Delivery**.
5. Centang field **Document Number Is Controlled**.
6. Centang field **MR. Auto Invoice AP**

![ap cn](../ap_cn_doc_type.png "Konfigurasi AP Credit Memo") {#Figure241}

7. Pada field **MR. Document Type Invoice AP**, pilih document AP Credit Memo yang telah dikonfigurasi.
8. Pada field **MR. Document Action Invoice AP**, pilih document action untuk menentukan status invoice credit memo yang ter-generate — _Prepare_ atau _Complete_
9. Klik **Save**.

### Proses Vendor RMA

Vendor RMA berfungsi sebagai dokumen otorisasi pengembalian barang kepada vendor dan menghubungkan proses Return to Vendor dengan Material Receipt yang menjadi referensi. UoM yang dikonfigurasi di Vendor RMA otomatis disalin ke dokumen **Return to Vendor** dan **AP Credit Memo**, sehingga UoM pada ketiga dokumen tetap selaras.

Ikuti langkah berikut untuk membuat Vendor RMA:

1. Buka menu **Vendor RMA**.
2. Pilih **Document Type**.
3. Tentukan **RMA Type**.
4. Pada field **Receipt**, pilih dokumen **Material Receipt** yang akan direferensikan.

![vendor rma](../vendor_rma2.png "Header Vendor RMA") {#Figure198}

5. Klik **Create Lines From**.
6. Tentukan **quantity** produk yang akan di-return.
7. Klik **Create Line From RMA**.
8. Sistem otomatis membuat RMA Line berdasarkan line yang dipilih.
9. Verifikasi **quantity** dan **UoM** di RMA Line.
10. Klik **Save**.
11. Klik **Complete**.

Saat Vendor RMA di-complete, sistem otomatis membuat dokumen **Return to Vendor** dengan status sesuai konfigurasi Document Type Vendor RMA.
### Langkah Proses Return to Vendor

1. Buka menu **Return to Vendor**.
2. Cari dokumen Return to Vendor yang ter-create dengan menginput nomor dokumen **Vendor RMA**.
3. Informasi dari Vendor RMA — termasuk quantity, price, UoM, dan informasi Business Partner — otomatis tersalin ke **Return to Vendor Line**.

![return to vendor](../rtv_2.png "Return to Vendor Line") {#Figure199}

4. Klik **Complete**.

Setelah dokumen Return to Vendor di-complete, sistem otomatis:

- Mengurangi stok sesuai quantity barang yang dikembalikan.
- Mencatat transaksi pengeluaran barang dari warehouse.
- Membentuk jurnal akuntansi Return to Vendor.

![jurnal](../jurnal_rtv2.png "Jurnal Return to Vendor") {#Figure190}

- Menyimpan riwayat transaksi pada tab **Transactions** dan **Located At** di menu Product.
- Membuat dokumen **AP Credit Memo** dengan status _Complete_.
### AP Credit Memo

Setelah proses Return to Vendor selesai, sistem otomatis:

- Membuat dokumen **AP Credit Memo**.
- Menyalin seluruh informasi transaksi dari Return to Vendor ke **Invoice Line** pada AP Credit Memo.

![ap cm](../cn_rtv2.png "AP Credit Memo Line") {#Figure244}

- Menyelesaikan dokumen dengan status _Complete_.
- Membentuk jurnal akuntansi AP Credit Memo sesuai transaksi yang dihasilkan.

![credit](../jurnal_cn_rtv.png "Jurnal AP Credit Memo") {#Figure191}

Sistem kemudian menjalankan proses **Matching** antara transaksi Return to Vendor dan AP Credit Memo untuk memastikan nilai transaksi pembelian telah direkonsiliasi sehingga tidak terdapat saldo atau akun pembelian yang masih menggantung.

![match](../jurnal_match_cn.png "Jurnal Match Receipt") {#Figure192}
#### Allocation AP Credit Memo

Selain membuat **AP Credit Memo**, sistem juga melakukan proses **Allocation** secara otomatis terhadap invoice pembelian yang masih memiliki saldo outstanding. Mekanisme allocation berjalan sebagai berikut:
##### Invoice masih outstanding

Sistem mengalokasikan **AP Credit Memo** dengan invoice pembelian sehingga saldo tagihan berkurang sesuai nilai pengembalian barang.

![ap cn](../ap_cn_ots.png "Allocation AP Credit Memo Outstanding") {#Figure215}
##### Invoice telah dibayar sebagian (Partial Payment)  

Sistem tetap melakukan allocation antara **AP Credit Memo** dan invoice pembelian. Allocation dilakukan terhadap sisa tagihan yang masih outstanding sehingga nilai hutang tersisa berkurang sesuai nominal AP Credit Memo.

![ap cn](../ap_cn_paysebagian.png "Allocation AP Credit Memo (Partial Payment)") {#Figure216}
##### Invoice telah dibayar penuh (Fully Paid)  

Sistem tetap membuat **AP Credit Memo**, namun tidak melakukan allocation karena invoice pembelian telah lunas dan seluruh nilainya telah dialokasikan ke transaksi pembayaran sebelumnya. Dalam kondisi ini, AP Credit Memo tetap tersedia sebagai saldo kredit yang dapat dimanfaatkan pada transaksi berikutnya sesuai kebijakan perusahaan.

![ap cn](../ap_cn_payfull.png "Allocation AP Credit Memo (Fully Paid)"){#Figure217}

Pada **AP Credit Memo**, terdapat penambahan field **RMA** pada bagian header. Field ini menghubungkan AP Credit Memo dengan dokumen **Vendor RMA** terkait.

![ap cn](../rma_ap.png "Informasi RMA di AP Credit Memo"){#Figure353}

Dengan adanya field **RMA**, user dapat mengetahui Vendor RMA yang menjadi dasar transaksi AP Credit Memo, sehingga transaksi pengembalian barang kepada vendor dapat ditelusuri dengan lebih mudah.
## Informasi Product Return di Purchase Order

Saat dilakukan Return to Vendor berdasarkan Material Receipt yang berasal dari Purchase Order, informasi return tersebut otomatis tercatat di **PO Line**. Field **Qty Return** pada PO Line terisi otomatis sesuai quantity produk yang di-return. Jika tidak ada return, nilai Qty Return akan tetap **0**.

![qty return](../return_po.png "Informasi Qty Return") {#Figure287}

Informasi dokumen Return to Vendor juga ditampilkan pada tab **Return to Vendor** di Purchase Order. Tab ini muncul secara otomatis dan menampilkan detail dokumen return jika terdapat produk yang dikembalikan kepada vendor.

![return](../return_po2.png "Informasi Return to Vendor di Purchase Order") {#Figure288}

## Otorisasi Print Out Purchase Order

Terdapat ketentuan dalam melakukan **print out Purchase Order** sebagai berikut:

- **Print Out Pertama** → semua user yang memiliki akses dapat melakukan print out.
- **Print Out Kedua dan seterusnya** → tidak semua role dapat melakukannya; hanya role yang diberikan akses khusus yang dapat melakukan print out copy tersebut, dan tetap harus menggunakan **otorisasi**.

Otorisasi printout pada Purchase Order hanya berlaku untuk dokumen PO berstatus **Complete**. Untuk dokumen PO yang masih berstatus _Draft_ atau _In Progress_, printout kedua, ketiga, dan seterusnya dapat dilakukan tanpa otorisasi.
### Konfigurasi Akses Copy Print Out di Role

Akses untuk melakukan print out kedua dikonfigurasi di **master data Role** dengan langkah berikut:

1. Buka menu **Role**.
2. Tentukan **role** yang akan diberikan akses.
3. Centang field **Allow Print Copy Document**.

![role](../role_print.png "Konfigurasi Role Print Copy") {#Figure306}

4. Klik **Save**.

### Langkah Print Out Pertama

1. Buka menu **Purchase Order**.
2. Tentukan **dokumen** yang akan di-print.
3. Klik **Setting**, kemudian klik **Print Document PO**.
4. Tentukan **report** yang akan diproses.
5. Klik **OK**.

![po](../po_1.png "Print Out Pertama") {#Figure307}
### Langkah Print Out Copy (Kedua, Ketiga, dst.)

1. Buka menu **Purchase Order**.
2. Tentukan **dokumen** yang akan di-print.
3. Klik **Setting**, kemudian klik **Print Document PO**.
4. Tentukan **report** yang akan diproses.
5. Input **username** dan **password** sebagai otorisasi.

![po](../user_print.png "OtorusasiPrint Out Kedua") {#Figure308}

6. Klik **OK**.

![po](../po_kedua.png "Print Out Kedua") {#Figure309}

History user yang melakukan print out akan muncul di **tab Print Log**, yang menampilkan informasi **tanggal, waktu, user,** dan **format report** yang diproses.

### Print Preview Purchase Order

User dapat menggunakan fitur **Preview** pada proses pencetakan **Purchase Order (PO)** untuk menampilkan dokumen PO dalam format preview.

Pada **Printout Document PO**, user dapat mencentang opsi **Preview** sebelum menjalankan proses printout. Sistem akan menampilkan tanda **“PREVIEW”** pada hasil printout untuk menunjukkan bahwa dokumen tersebut merupakan dokumen preview dan bukan dokumen final.

![preview](../preview.png "Opsi Preview") {#Figure315}

![preview](../print_preview.png "Printout Preview") {#Figure316}

User dapat menjalankan fitur **Preview** pada PO dengan status **Draft** maupun **Complete**. Sistem juga mengizinkan user mencetak PO dalam mode Preview tanpa melalui proses otorisasi.
## Purchase Order Valas (Valuta Asing)

Purchase Order Valas menggunakan mata uang selain Rupiah — contohnya US Dollar. Karena menggunakan mata uang asing, lakukan konfigurasi **Currency Rate** terlebih dahulu sebelum memulai transaksi. Sistem menggunakan rate tersebut untuk mengkonversi harga ke Rupiah.

Ikuti langkah berikut untuk mengkonfigurasi Currency Rate:

1. Buka menu **Currency Rate**.
2. Tentukan **Currency From** dan **Currency To**.
3. Pilih **Currency Type**.
4. Tentukan periode **Valid From** dan **Valid To**.
5. Isi **Multiply Rate** atau **Divide Rate** sesuai metode konversi yang digunakan. Hanya salah satu field yang perlu diisi.

Sistem menggunakan **Currency Rate** berdasarkan **Currency Type default** yang telah dikonfigurasi di sistem untuk transaksi Purchase Order Valas. Saat ini, hanya satu Currency Type yang dapat diset sebagai default. Oleh karena itu, saat membuat transaksi Purchase Order, user tidak perlu memilih Currency Type — sistem otomatis mengambil Currency Type default yang telah dikonfigurasi.

Jika pada Currency Type default tersebut belum terdapat rate yang berlaku pada tanggal transaksi, sistem tidak dapat memproses Purchase Order.

Pada Purchase Order Valas, sebagian besar produk yang diproses tidak memiliki price list sehingga harga ditentukan langsung saat transaksi. Untuk mencegah harga yang diinput melebihi anggaran, lakukan konfigurasi **Max Purchasing Price** pada master product.

![max](../max_purchase.png "Konfigurasi Max Purchasing Price") {#Figure312}

**Max Purchasing Price** dinyatakan dalam satuan **Rupiah**. Saat transaksi, sistem mengkalkulasi harga valas yang diinput dengan Currency Rate, kemudian membandingkan hasilnya dengan Max Purchasing Price:

- Jika amount masih dalam batas Max Purchasing Price → PO dapat diproses.
- Jika amount melebihi Max Purchasing Price → sistem menampilkan pesan error dan PO tidak dapat diproses.

![max](../lebih_price.png "Contoh Jika Melebihi Max Purchasing Price") {#Figure313}

## Field Price di Purchase Order Line

Saat membuat Purchase Order, terdapat tiga kondisi harga produk yang dapat diproses. Masing-masing kondisi memiliki ketentuan yang berbeda terkait kemampuan user dalam mengedit harga.
### Produk tanpa Price List

Aktifkan field **Allow Product Without Price List** di Document Type Purchase Order agar produk tanpa price list tetap dapat diproses dalam transaksi. Jika field ini tidak diaktifkan, sistem akan memblokir transaksi untuk produk yang tidak memiliki price list.

Saat produk diinput, user menginput harga secara manual pada field **Price**. Harga masih dapat diedit selama dokumen berstatus _Draft_ atau _In Progress_. Setelah dokumen di-complete, seluruh field otomatis menjadi _disabled_ dan tidak dapat diubah lagi.
### Produk dengan Price List (tanpa kontrak)

Untuk produk yang sudah memiliki price list namun tidak terikat kontrak, sistem otomatis mengisi harga berdasarkan price list yang berlaku. User masih dapat mengedit field **Price List** maupun **Price Entered** sesuai kebutuhan selama dokumen belum di-complete.

### Produk dengan Price Contract

Untuk produk yang terikat **Price Contract**, sistem mengunci harga secara otomatis saat produk diinput di PO Line. User tidak dapat mengedit price karena harga telah ditetapkan berdasarkan kontrak yang sudah disepakati. Perubahan harga di PO Line tidak diperbolehkan untuk menjaga konsistensi dengan nilai kontrak.

## Informasi Cost Center di Purchase Order

Di iDempiere, **Cost Center** merepresentasikan warehouse — keduanya memiliki data yang sama. Untuk mencegah user lupa menginput Cost Center saat membuat Purchase Order, sistem otomatis mengisi field **Cost Center** di header Purchase Order sesuai warehouse yang dipilih.

![cc po](../cost_center_po.png "Informasi Cost Center di Purchase Order") {#Figure348}

Informasi Cost Center ini juga otomatis tersalin ke:

- **PO Line**
- **Material Receipt**
- **Purchase Invoice**

Dengan demikian, seluruh transaksi tersebut dapat ditelusuri dan dikelompokkan berdasarkan **Cost Center**.

## Purchase Order Project

Sebelum memulai suatu project, user biasanya perlu membuat Purchase Order (PO) untuk memenuhi kebutuhan material maupun biaya lainnya yang berkaitan dengan project tersebut. Oleh karena itu, setiap PO yang berhubungan dengan project perlu memiliki relasi ke master Project yang telah dibuat sebelumnya.

Pada header Purchase Order, field **Project** secara default tidak bersifat mandatory karena tidak semua transaksi PO berkaitan dengan project. Namun, kondisi tersebut memungkinkan user lupa mengisi Project pada PO yang sebenarnya digunakan untuk kebutuhan project.

Untuk meminimalisir kesalahan tersebut, sistem menyediakan konfigurasi tambahan pada **Document Type Purchase Order** yang berfungsi untuk menentukan apakah field Project wajib diisi.

### Konfigurasi Document Type Purchase Order Project

Berikut langkah-langkah untuk mengaktifkan validasi Project pada Purchase Order:

1. Buka menu **Document Type**.
2. Pilih Document Type Purchase Order yang akan digunakan khusus untuk transaksi project.
3. Centang field **Project**.

![project](../project_po.png "Konfigurasi Document Type") {#Figure387}

4. Klik **Save** untuk menyimpan konfigurasi.

### Mekanisme Validasi

Apabila field **Project** pada Document Type dicentang, maka field Project pada header Purchase Order akan menjadi mandatory. Dengan demikian, user wajib menentukan Project ketika membuat PO menggunakan Document Type tersebut.

Jika user belum mengisi Project, sistem akan menampilkan validasi sehingga dokumen PO tidak dapat disimpan maupun di-Complete sebelum Project ditentukan.

Sebaliknya, apabila field Project pada Document Type tidak dicentang, maka field Project pada header Purchase Order tetap bersifat opsional.

![project](../error_po_project.png "Apabila Project Belum di Konfigurasi") {#Figure388}

## Open Closed PO

Fitur **Open PO** pada iDempiere digunakan untuk membuka kembali Purchase Order (PO) yang memiliki status **Closed**. Fitur ini memungkinkan user mengaktifkan kembali PO yang sebelumnya telah ditutup agar dapat digunakan dan diproses kembali sesuai kebutuhan. Button **Open PO** tersedia pada bagian PO Header dan hanya akan muncul ketika dokumen PO berstatus **Closed**.

Berikut langkah-langkah untuk membuka kembali PO:

1. Buka menu **Purchase Order**.
2. Cari dan pilih PO yang memiliki status **Closed**.
3. Buka dokumen PO tersebut.
4. Pada PO Header, klik button **Open PO** untuk menjalankan proses pembukaan kembali.
5. Setelah proses berhasil, status PO akan berubah dari **Closed** menjadi **Completed**.

Setelah proses Open PO berhasil, user dapat menggunakan kembali PO tersebut untuk kebutuhan transaksi sesuai dengan kondisi dan ketentuan yang berlaku.