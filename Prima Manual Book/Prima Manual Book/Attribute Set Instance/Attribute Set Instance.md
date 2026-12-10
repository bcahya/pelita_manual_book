# Attribute Set Instance
## Attribute Set

Attribute Set adalah fitur yang memungkinkan pencatatan atribut tambahan pada produk di level lot, serial number, atau batch. Fitur ini sangat berguna untuk produk yang memerlukan pelacakan kualitas, tanggal kedaluwarsa, atau identifikasi individual.
## Komponen Attribute Set

1. Lot — Pengelompokan produk dalam satu batch produksi atau pengiriman. Produk dengan lot yang sama dianggap memiliki karakteristik yang sama.memiliki karakteristik yang sama.
2. Lot Control — Format dan urutan penomoran lot yang dibuat sistem secara konsisten. Tanpa Lot Control, operator harus mengetik nomor lot secara manual setiap kali menerima barang — rentan typo, tidak seragam, dan sulit dianalisis.
3. Guarantee Date — Tanggal sampai kapan produk dijamin kualitasnya (tanggal kedaluwarsa/best before). Atribut ini paling kritis untuk produk pangan, farmasi, dan bahan kimia.

## Fungsi Guarantee Date

Guarantee Date digunakan untuk:
- Mencatat tanggal kedaluwarsa produk saat penerimaan barang.
- Menjadi dasar perhitungan otomatis melalui Guarantee Days yang dikonfigurasi di level Product.
- Menjadi basis peringatan jika stok mendekati tanggal kedaluwarsa.

## Implementasi Attribute Set

### Konfigurasi Master Data Attribute Set

1. Buka menu **Attribute Set**
2. Centang field **Lot**
3. Centang field **Instance Attribute**
4. Pada field **Mandatory Type**, pilih **Always Mandatory**
5. Pada field **Attribute Set Type**, pilih **Material Management System**

![Attibute Set](../Attribute_Set_New.png "Attribute Set") {#Figure75}
  
6. Klik **Save**

### Konfigurasi Exclude di Attribute Set

Fitur **Exclude** digunakan untuk memberikan pengecualian pada tabel tertentu terhadap konfigurasi mandatory Attribute Set di level header. Jika suatu transaksi dikecualikan, field **Attribute Set** tidak wajib diinput saat memproses transaksi tersebut.

Saat membuat Attribute Set, sistem otomatis membuat tabel yang ada di tab **Exclude**, sehingga user tidak perlu mengkonfigurasi setiap tabel secara manual

  ![Exclude](../exclude_asi.png "Exclude") {#Figure76}

### Update Exclude pada Attribute Set

Jika master data Attribute Set sudah tersedia tetapi konfigurasi **Exclude** belum terbentuk, user dapat memperbarui konfigurasi tersebut melalui proses **SIS Create Attribute Set Exclude**.

Berikut langkah-langkah untuk memperbarui konfigurasi Exclude pada Attribute Set:

1. Buka menu **SIS Create Attribute Set Exclude**.
2. Pilih **Attribute Set** yang akan diproses.
3. Klik **OK**.

Sistem akan otomatis membuat atau memperbarui konfigurasi **Exclude** pada tab Exclude sesuai dengan Attribute Set yang dipilih.

### Setup Attribute Set Instance di Produk

1. Buka Menu Product
2. Input field-field sesuai kebutuhan
3. Pada field **Attribute Set**, pilih ASI yang konfigurasi
4. Klik **Save**
### Purchase Order & Penerimaan Barang

1. Buka menu **Purchase Order**
2. Input field-field mandatory
3. Masuk ke tab **PO Line**, input produk dan quantity produk yang akan diproses
4. Klik **Complete**
5. Masuk ke tab **Material Receipt**, lalu masuk ke Receipt Line
6. Pada tab **Attributes**, buat **Attribute Set Instance (ASI)** dan isi **Guarantee Date** sesuai konfigurasi.

![Guarantee Date](../Guarantee_Date.png "Guarantee Date") {#Figure77}

7. Klik **save**
8. Klik **complete** dokumen material receipt

Pada report Material Receipt, sistem menampilkan expired date yang merupakan Guarantee Date untuk masing-masing produk dan ASI.

Jika user perlu melakukan breakdown quantity pada attribute set lines, gunakan fitur Generate ASI untuk membagi quantity sesuai kebutuhan. Quantity hasil generate masih dapat diedit dan disesuaikan dengan quantity aktual penerimaan barang. Ikuti langkah berikut untuk melakukan generate Attribute Set Instance:

1. Masuk ke tab Material Receipt, lalu masuk ke Receipt Line.
2. Klik tombol setting (⚙), kemudian klik SIS Generate Distribute Attribute.

![Generate Distribute Attribute](../SIS_Generate_ASI.png "SIS Generate Attribute") {#Figure85}

3. Input total line dari ASI yang dibutuhkan.

![Distribute ASI](../Generate_ASI.png "Distribute ASI") {#Figure86}

4. Klik ok
5. Sistem otomatis membentuk line ASI sesuai konfigurasi yang diinput.

![Hasil Generate ASI](../Hasil_Generate_ASI.png "Hasil Generate ASI") {#Figure87}

Jika ASI menggunakan format **Description**, sistem menggunakan **Document Number Material Receipt** sebagai basis nomor ASI. Saat status dokumen masih _Draft_, ASI terbentuk menggunakan Document Number saat itu. Ketika Material Receipt di-complete, sistem otomatis melakukan **regenerate ASI** dengan memperbarui Document Number sesuai sequence yang berlaku saat dokumen di-complete. Dengan demikian, nomor ASI selalu selaras dengan Document Number Material Receipt yang final.

## Attribute Set Instance (ASI) Manual

Dalam kondisi tertentu, ASI pada product ditentukan secara manual — misalnya saat nomor batch/lot mengikuti batch dari supplier. Untuk mengakomodasi kondisi ini, user perlu menginput ASI secara manual di Receipt Line sebelum memproses MR/BPB.

Sebelum melakukan input ASI manual, lakukan konfigurasi pada **Document Type Material Receipt** terlebih dahulu:

1. Buka menu **Document Type**.
2. Tentukan Document Type Material Receipt yang akan dikonfigurasi.
3. Centang field **Manual ASI Setup** — menandakan bahwa ASI akan diinput secara manual.

![doc type](../mr_asi.png "Konfigurasi Document Type") {#Figure292}
### Penerimaan Barang dengan Input ASI Manual

1. Buka menu **Material Receipt**.
2. Tentukan dokumen yang akan diproses.
3. Masuk ke tab **Receipt Line**.
4. Masuk ke tab **Attributes**.
5. Klik **Attribute Set Instance**.
6. Centang field **New Record**.
7. Input nomor batch/lot pada field **Lot No**.

![asi](../asi_manual.png "Input ASI di Material Receipt") {#Figure293}

8. **Guarantee Date** terisi otomatis sesuai konfigurasi di master Attribute Set.
9. Klik **OK**.

![asi](../asi_mr2.png "ASI di Material Receipt") {#Figure294}

Jika konfigurasi **Manual ASI Setup** belum dilakukan pada Document Type, ASI tidak dapat diinput secara manual. Pastikan konfigurasi selesai sebelum memulai transaksi.

> **Catatan:** Guarantee Date terisi otomatis berdasarkan konfigurasi **Guarantee Date** pada Attribute Set. User menentukan masa berlaku produk dalam satuan hari, dan sistem menghitung tanggalnya secara otomatis berdasarkan tanggal dokumen ter-_create_.

![guarantee](../guarantee.png "Konfigurasi Guarantee Days di Attribute Set") {#Figure295}

## Batch Production

Batch Production digunakan untuk membentuk nomor atau informasi batch produksi berdasarkan **ASI (Attribute Set Instance)**. Dalam proses pembentukan Batch Production, sistem menggunakan **Sequence** sebagai dasar untuk menentukan urutan batch yang akan terbentuk.

Konfigurasi ini dilengkapi dengan informasi **Locator** yang digunakan sebagai referensi lokasi penyimpanan hasil produksi. Data Locator yang digunakan pada proses Batch Production mengikuti Locator yang dikonfigurasi pada masing-masing transaksi.
### Konfigurasi Sequence

Sebelum mengkonfigurasi ASI, lakukan konfigurasi **Sequence** yang akan digunakan dalam proses pembentukan Batch Production. Sequence berfungsi untuk menentukan urutan pembentukan batch dan menghasilkan nomor batch secara berurutan. Selain informasi sequence, konfigurasi ini juga memuat informasi **Locator** sebagai bagian dari proses Batch Production.

Ikuti langkah berikut untuk mengkonfigurasi Sequence Production:

1. Buka menu **Document Sequence**.
2. Centang field **Auto Numbering**.
3. Tentukan **Prefix**.
4. Tentukan **Suffix**.
5. Centang field **Restart sequence every Year**.
6. Pada field Date Column input **GuaranteeDate**.
7. Centang field **Locator Level**.
8. Pada field Locator Column input **M_Locator_ID**.

![sequence](../sequence_prod.png "Sequence Production") {#Figure305}

9. Klik **Save**.
### Konfigurasi ASI

ASI digunakan sebagai dasar informasi yang melekat pada produk atau hasil produksi. Pastikan ASI sudah dikonfigurasi sesuai kebutuhan sebelum menjalankan proses Batch Production.

Ikuti langkah berikut untuk mengkonfigurasi ASI:

1. Buka menu **Attribute Set**.
2. Tentukan **Sequence** yang akan digunakan.
3. Centang field **Guarantee Date** — jika akan ditambahkan informasi masa berlaku.
4. Centang field **Instance Attribute**.
5. Centang field **Mandatory Guarantee Date** — jika akan ditambahkan informasi masa berlaku.
6. Pada field **Guarantee Days**, input masa berlaku dalam satuan hari.
7. Pada field **Mandatory Type**, pilih **Always Mandatory**.
8. Pada field **Attribute Set Type**, pilih **Material Management System**.

![asi](../asi_prod.png "Attribute Set Production") {#Figure306}

9. Klik **Save**.

### Implementasi ASI di Produksi

Setelah ASI, Sequence, dan Locator dikonfigurasi, proses Batch Production dapat dijalankan melalui transaksi produksi. Saat Batch Production dijalankan, sistem menggunakan **ASI** sebagai informasi dasar batch dan **Sequence** untuk menentukan urutan pembentukan batch, sehingga nomor atau identitas batch terbentuk secara berurutan.

Berikut contoh produksi dengan ASI dan Sequence:

![prod](../production_asi.png "Production dengan ASI") {#Figure307}