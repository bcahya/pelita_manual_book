# Routing

Routing adalah konfigurasi yang menentukan alur proses suatu produk, mulai dari bahan baku, tahapan produksi, hingga menjadi produk jadi. Routing juga mengatur lokasi setiap proses dijalankan dan lokasi penyimpanan hasil proses tersebut.

Tanpa routing, proses produksi tetap dapat berjalan, tetapi perpindahan stok tidak tercatat secara otomatis dan alurnya menjadi tidak terstruktur. Kondisi ini dapat menyebabkan bahan baku tersimpan di lokasi yang salah dan hasil produksi tidak tercatat dengan benar.
## Pengaturan Warehouse & Locator

Sebelum membuat routing, pastikan konfigurasi **Warehouse** dan **Locator** sudah sesuai.

Warehouse merepresentasikan area penyimpanan fisik produk atau gudang. Di dalam warehouse terdapat struktur lokasi yang disebut Locator untuk menentukan posisi penyimpanan secara lebih detail, seperti rak, baris, atau bin.
### Langkah Pengaturan Warehouse & Locator

1. Buka Menu **Warehouse & Locator**
2. Klik **New**
3. Centang field **Disallow Negative Inventory** jika warehouse tersebut tidak diizinkan memiliki stok negatif.
4. Centang field **Disable Insufficient Inventory Popup**, untuk menonaktifkan popup peringatan saat stok tidak mencukupi.
5. Isi data Warehouse:
  - **Nama Warehouse**, contoh: WH-Bahan Baku
  - **Alamat Warehouse**, contoh: Jakarta

Di dalam warehouse terdapat line bernama Locator. Locator harus dibuat terlebih dahulu sebelum digunakan pada routing.  Ikuti langkah dibawah untuk mengatur locator:

  - Klik tab **Line Locator**
  - Klik **New**
  - Isi nama locator gudang
  - Isi field X, Y, Z sesuai kebutuhan operasional:
    * X untuk kolom rak
    * Y untuk baris rak
    * Z untuk slot dalam satu baris
  - Centang field **Default** untuk menetapkan locator utama gudang. Setiap warehouse hanya dapat memiliki **satu locator default**. Jika user mencoba menetapkan locator lain sebagai default, sistem menampilkan pesan error.

4. Isi field berikut sesuai locator yang digunakan
  - Locator Stock
  - Locator Pre Manufacture
  - Locator Post Manufacture
  - Reservation Locator
5. Klik **Save**

Jika satu produk diproduksi di lebih dari satu gudang, misalnya Jakarta dan Surabaya, buat konfigurasi BoM (Bill of Material) terpisah sesuai lokasi produksi masing-masing. Routing nantinya akan mengikuti konfigurasi BoM tersebut.

> **Catatan:** Jika warehouse sudah memiliki transaksi, konfigurasi Disallow Negative Inventory tidak dapat diubah menjadi tidak dicentang. Sistem akan menampilkan pesan error bahwa warehouse sudah digunakan dalam transaksi.
### Production Warehouse

Perusahaan memiliki banyak warehouse, namun tidak semua digunakan untuk proses produksi. Untuk mempermudah pemilihan warehouse saat produksi, lakukan konfigurasi **Production Warehouse** di menu Warehouse and Locator.

Ikuti langkah berikut untuk mengkonfigurasi Production Warehouse:

1. Buka menu **Warehouse and Locator**.
2. Pada field **Production Warehouse**, lakukan konfigurasi:
- **Y** — Warehouse tersebut merupakan Production Warehouse.
- **N** — Warehouse tersebut bukan Production Warehouse.

![wh](../wh_po.png "Konfigurasi di Warehouse") {#Figure186}

3. Klik **Save**.

Warehouse yang digunakan untuk produksi berkaitan dengan **Routing** yang digunakan untuk memproses Production Order Planning (POP). Lakukan konfigurasi **Production Warehouse** untuk setiap artikel yang memiliki BoM dan akan diproses produksi.

Sistem mengambil data **Warehouse To** yang terdaftar dalam routing berdasarkan ketentuan berikut:

- **Routing Action _Manufacture_** — Digunakan untuk produk yang diproduksi secara internal.
- **Set field Subcontracting** — Digunakan untuk produk subcon (_Semi Finished Goods_ yang dikerjakan oleh vendor atau pihak ketiga).

Agar tampilan lebih sederhana, warehouse  difilter berdasarkan flag **Production Warehouse** yang telah dikonfigurasi dan sesuai routing pada produk tersebut. Setelah dikonfigurasi, hanya warehouse dengan flag Production Warehouse yang terdaftar di routing yang akan muncul pada pilihan Production Warehouse di **Bill of Material**.

Berikut contoh implementasi filter Production Warehouse di Bill of Material:
![bom](../po_bom.png "Filter Production Warehouse di BoM") {#Figure187}

### Informasi Warehouse Manager

Di iDempiere, field **Warehouse Manager (MIC)** pada menu Warehouse and Locator digunakan untuk menetapkan **Manager in Charge (MIC)** yang bertanggung jawab terhadap suatu warehouse. Informasi ini dapat digunakan sebagai referensi dalam proses yang membutuhkan penanggung jawab warehouse, termasuk pada report atau dokumen transaksi.

#### Membuat Master User

Sebelum mengkonfigurasi Warehouse Manager, buat master user untuk masing-masing user terlebih dahulu. Ikuti langkah berikut:

1. Buka menu **User**.
2. Tentukan **Name** dan **Search Key** untuk user tersebut.
3. Centang field **Manager** jika user berperan sebagai manager.
4. Centang field **Supervisor** jika user berperan sebagai supervisor.

![user](../wh_manager.png "User Manager atau Supervisor") {#Figure406}

5. Klik **Save**.

#### Konfigurasi Warehouse Manager

Setelah master user dibuat, tentukan manager pada masing-masing warehouse. Ikuti langkah berikut:

1. Buka menu **Warehouse and Locator**.
2. Tentukan **warehouse** yang akan dikonfigurasi.
3. Masuk ke tab **Warehouse Manager**.
4. Pada field **Manager**, tentukan user yang bertanggung jawab atas warehouse tersebut.

![wh](../wh_manag.png "Konfigurasi Warehouse Manager") {#Figure339}

5. Klik **Save**.

Jika informasi MIC digunakan dalam report atau dokumen transaksi, sistem otomatis mengambil data PIC berdasarkan warehouse yang telah dikonfigurasi.

### Konfigurasi Kapasitas Locator

Setiap locator atau gudang memiliki kapasitas penyimpanan yang berbeda-beda. Kapasitas ini juga dapat ditentukan berdasarkan **Sub Brand**, sehingga produk yang termasuk dalam Sub Brand tertentu memiliki kapasitas tersendiri di locator tersebut.

Ikuti langkah berikut untuk mengkonfigurasi kapasitas locator:

1. Buka menu **SIS Sub Brand Capacity**.
2. Tentukan **Warehouse** yang akan dikonfigurasi.
3. Tentukan **Locator** yang akan dikonfigurasi.
4. Masuk ke tab **Line**.
5. Pada field **SIS Sub Brand**, tentukan Sub Brand yang akan dikonfigurasi.
6. Tentukan kapasitas pada field **Capacity**.
7. Masuk ke tab **Capacity Allowance**.
8. Tentukan **Allowance** dalam bentuk persentase.
9. Tentukan **Date Effective Allowance**.
10. Klik **Save**.

Kapasitas per locator per Sub Brand akan ditampilkan pada **Report Capacity Locator**. Report ini menampilkan informasi stok yang tersedia di locator, kapasitas, allowance, dan status kapasitas — apakah over kapasitas atau tidak.

Saat dilakukan **Inventory Move**, sistem otomatis memeriksa kapasitas dan allowance di setiap locator:

- Jika masih ada ruang — Inventory Move dapat diproses.
- Jika kapasitas sudah penuh dan melebihi allowance — Sistem menampilkan pesan error bahwa locator sudah over kapasitas dan Inventory Move tidak dapat diproses.

Dengan mekanisme ini, user dapat memastikan setiap locator tidak melebihi kapasitas yang telah ditentukan.

### Konfigurasi Alamat Warehouse (Outlet)

Setiap Warehouse atau Outlet perlu memiliki informasi alamat yang sesuai dengan lokasi operasionalnya. Informasi ini digunakan sebagai identitas lokasi Warehouse atau Outlet dalam sistem. Berikut langkah-langkah untuk mengonfigurasi alamat pada Warehouse atau Outlet:

1. Buka menu **Warehouse and Locator**.
2. Pilih Warehouse atau Outlet yang akan dikonfigurasi.
3. Klik field **Address** untuk membuka detail alamat.
4. Masukkan detail alamat pada field **Address 1**.
5. Pilih **City** sesuai dengan lokasi Warehouse atau Outlet.
6. Masukkan kode pos pada field **ZIP**.
7. Pilih **Country** sesuai dengan negara lokasi.
8. Masukkan nama kecamatan apabila diperlukan (opsional).
9. Masukkan nama kelurahan apabila diperlukan (opsional).
10. Klik **OK**.
11. Klik **Save**.

> **Catatan:** Pengisian kecamatan dan kelurahan bersifat opsional dan dapat disesuaikan dengan kebutuhan data alamat masing-masing Warehouse atau Outlet.
## Jenis Routing Action
 
Routing memiliki beberapa jenis action yang digunakan untuk menentukan alur perpindahan barang.

| Action      | Fungsi                                              |
| ----------- | --------------------------------------------------- |
| Buy         | Proses pengadaan material melalui pembelian         |
| Manufacture | Proses memproduksi artikel                          |
| Pull From   | Menarik barang dari gudang sebelumnya (alur mundur) |
| Push To     | Mengirim barang ke gudang berikutnya (alur maju)    |
"Action Routing"{#Tabel4}

**Penggunaan Action Berdasarkan Jenis Produk**
- Raw Material dan Semi Finished Goods. Menggunakan action **Pull From**, dimulai dari proses pembelian atau proses sebelumnya hingga ke area pre-production.
- Finished Goods. Menggunakan action **Push To** dengan tujuan gudang induk atau gudang penjualan.
## Jenis Operation Routing

Routing memiliki tiga jenis operation:

| Operation Type                        | Fungsi                                                                      |
| ------------------------------------- | --------------------------------------------------------------------------- |
| Take from stock                       | Mengambil langsung dari stok yang tersedia                                  |
| Take from stock Trigger another rules | Mengambil dari stok, lalu menjalankan aturan lain jika stok tidak mencukupi |
| Trigger another rules                 | Langsung menjalankan aturan lain tanpa pengecekan stok                      |
"Operation Routing"{#Tabel5}

### Implementasi Routing Action dan Operation Type

Routing Action dan Operation Type saling berkaitan. Terdapat dua kombinasi yang sudah ditetapkan sistem dan tidak dapat menggunakan Operation Type lain:

1. **Pull From** — Wajib menggunakan Operation Type **Take from Stock Trigger Another Rules**. Sistem otomatis menset default Operation Type ini saat Routing Action _Pull From_ dipilih, sehingga mencegah kesalahan pemilihan type.

![pull from](../pull_from.png "Operation Type untuk Pull From") {#Figure220}

2. **Push To** — Wajib menggunakan Operation Type **Trigger Another Rules**. Sistem otomatis menset default Operation Type ini saat Routing Action _Push To_ dipilih.

![push to](../push_to.png "Operation Type untuk Push To") {#Figure221}

Untuk Routing Action **Buy** dan **Manufacture**, konfigurasi Operation Type tidak diperlukan. Setelah proses pembelian atau produksi selesai, produk langsung dipindahkan ke warehouse tujuan. User hanya perlu menginput **Warehouse To** dan **Locator To**.

![buy](../buy.png "Routing Action Buy") {#Figure222}

![manufacture](../manuf.png "Routing Action Manufacture"){#Figure223} 
## Langkah Pengaturan Routing di Sistem

1. Buka Menu **SIS Routing**
2. Klik **New**
3. Isi Field **Search Key** dan **Nama** pada Header
4. Simpan header terlebih dahulu sebelum menambahkan line routing
5. Klik tab **Line**
6. Isi setiap field sesuai konfigurasi berikut:

![Routing Line](../Routing_Line.png "Konfigurasi Routing") {#Figure64}

Berikut field yang harus dikonfigurasi:

| Field          | Keterangan                                      |
| -------------- | ----------------------------------------------- |
| Routing Action | Aksi yang dijalankan sistem pada tahap tertentu |
| Warehouse      | Gudang asal material atau komponen              |
| Locator        | Lokasi pengambilan material atau komponen       |
| Warehouse To   | Gudang tujuan hasil produksi                    |
| Locator To     | Lokasi penyimpanan hasil produksi               |
"Field Routing Line"{#Tabel6}

7. Ulangi untuk setiap tahapan proses dan pastikan **Line No** berurutan
8. Simpan setiap line sebelum menambahkan ke line berikutnya
9. Klik **Save**
## Implementasi Routing

Setiap jenis produk, seperti Raw Material, Semi Finished Goods, dan Finished Goods, umumnya memiliki routing yang berbeda karena proses produksinya dilakukan di warehouse yang berbeda.

Sebelum menjalankan produksi, lakukan konfigurasi routing pada level Product Category. Pastikan routing setiap produk sudah sesuai dengan alur produksi yang berlaku.

Satu routing dapat digunakan untuk beberapa produk selama proses produksi dan perpindahan barang menggunakan warehouse serta locator yang sama.
### Langkah Implementasi Routing di Product Category

1. Buka Menu **Product Category**

	![Routing Product Category](../Routing_ProductCategory.png "Konfigurasi di Product Category") {#Figure65}

2. Pada Tab **Routing**, lakukan konfigurasi sesuai dengan alur produksi.
3. Klik **Save**

Routing juga dapat dikonfigurasi langsung pada level **Product**. Berikut langkah implementasi routing di Product:

1. Buka Menu **Product**

	![Routing Product](../Routing_Product.png "Konfigurasi di Level Product") {#Figure66}

2. Pada Tab **Routing**, konfigurasi sesuai dengan alur produksi. 
3. Klik **Save**

### Field "Copy Routing"

Field **Copy Routing** berfungsi untuk menyalin routing yang telah dikonfigurasi di level Product Category ke produk-produk yang menggunakan kategori tersebut. Jika Product Category belum memiliki konfigurasi routing, user dapat menambahkan routing terlebih dahulu, kemudian menyalinnya ke produk yang sudah ada (_existing_).

Ikuti langkah berikut untuk menjalankan Copy Routing di Product Category:

1. Buka menu **Product Category**
2. Pada Tab **Routing**, lakukan konfigurasi sesuai dengan alur produksi.
3. Klik tombol **Copy Routing**

![Routing](../Copy_Rout.png "Copy Routing") {#Figure67}

4. Klik **ok**
5. Klik **save**

Di belakang layar, sistem memperbarui routing pada seluruh produk yang menggunakan Product Category tersebut. Namun, jika produk sudah memiliki konfigurasi routing sebelumnya, sistem mempertahankan routing yang ada dan tidak menimpanya.

> **Catatan:** Copy Routing hanya berfungsi untuk menyalin, bukan memperbarui. Produk yang sudah memiliki routing tidak akan ter-update meskipun Copy Routing dijalankan.

Field **Copy PC Routing** memiliki pilihan **Overwrite** dengan ketentuan berikut:

- **Jika Overwrite dicentang** — Sistem menghapus routing yang ada di product, kemudian menyalin konfigurasi routing dari Product Category ke product tersebut.
- **Jika Overwrite tidak dicentang** _(default)_ — Sistem mempertahankan routing yang sudah ada di product dan tidak menyalin konfigurasi routing dari Product Category.

![Overwrite](../Overwrite_Routing.png "Field Overwrite") {#Figure68}
### Manufacturing Order

Manufacturing Order adalah dokumen perintah produksi yang terhubung langsung dengan routing.

Saat manufacturing order dibuat, sistem akan membaca routing dan otomatis menyiapkan seluruh tahapan operasi sesuai urutan proses produksi.

Ketika Production Order Planning dibuat, sistem otomatis menghasilkan manufacturing order berdasarkan urutan operasi yang sudah dikonfigurasi. Dengan routing yang tepat:

- Perpindahan stok tidak perlu dilakukan secara manual.
- Lokasi barang dapat dipantau secara real-time.
- Sistem mencatat seluruh perpindahan produk secara otomatis.
- Laporan produksi menjadi lebih akurat karena setiap proses tercatat di sistem.