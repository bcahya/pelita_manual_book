# Allowance Penerimaan (Material Receipt)

Allowance adalah batas toleransi maksimum penerimaan barang (dalam persentase) yang diizinkan melebihi quantity Purchase Order tanpa memerlukan justifikasi tambahan. Jika quantity yang diterima melampaui batas ini, sistem otomatis menandai transaksi untuk memerlukan persetujuan dari PIC yang berwenang sebelum dokumen dapat di-finalisasi.
## Konfigurasi Allowance

**Allowance** dapat dikonfigurasi di level **Product Category** maupun **master Product**. Jika Allowance sudah dikonfigurasi di Product Category, informasi Allowance otomatis tersalin ke product baru yang dibuat dengan Product Category tersebut. Untuk product _existing_ yang menggunakan Product Category yang sama, informasi Allowance juga dapat diperbarui melalui proses update.

### Konfigurasi Allowance di Product Category

Ikuti langkah berikut untuk memperbarui Allowance pada product existing di Product Category tertentu:

1. Buka menu **Product Category**.
2. Tentukan **Product Category** yang akan dikonfigurasi.
3. Pada field **Allowance**, tentukan nilai Allowance (dalam persen).
4. Klik tombol **Update Allowance**.

![pc](../allowance_pc.png "Konfigurasi Allowance di Product Category") {#Figure431}

5. Klik **OK**.

Sistem otomatis memperbarui informasi Allowance pada seluruh product existing yang menggunakan Product Category tersebut.

### Konfigurasi Allowance di Master Product

Selain di Product Category, Allowance juga dapat dikonfigurasi langsung di master Product. Ikuti langkah berikut:

1. Buka menu **Product**.
2. Buat produk baru.
3. Tentukan **Product Category**.
4. Pada field **Allowance**, tentukan batas toleransi maksimum untuk produk tersebut dalam satuan persen.

![allowance](../Allowance_Product.png "Allowance di Produk") {#Figure131}

5. Klik **Save**.

Saat produk tersebut dibeli melalui Purchase Order, allowance akan berlaku otomatis saat penerimaan barang (Material Receipt).
## Implementasi Allowance
### Skenario Qty dalam batas Allowance

1. Buka menu **Purchase Order**.
2. Input **Business Partner**.
3. Input **Warehouse** untuk penempatan produk.
4. Masuk ke tab **PO Line**.
5. Pilih **produk** yang akan diproses.
6. Input **quantity** produk.
7. Klik **Save**. Saat disimpan, field **Allowance** di PO Line terisi otomatis sesuai konfigurasi di master produk.

![PO Line](../Allowance_PO_Line.png "PO Line") {#Figure132}

8. Klik **Complete** pada dokumen Purchase Order.
9. Masuk ke tab **Material Receipt**, lalu masuk ke **Receipt Line**.
10. Input quantity barang yang diterima _(masih dalam batas allowance)_.
11. Klik **Save**.
12. Klik **Complete** pada dokumen Material Receipt.
### Skenario Qty Melebihi Allowance

1. Buka menu **Purchase Order**.
2. Input **Business Partner**.
3. Input **Warehouse** untuk penempatan produk.
4. Masuk ke tab **PO Line**.
5. Pilih **produk** yang akan diproses.
6. Input **quantity** produk.
7. Klik **Save**. Saat disimpan, field **Allowance** di PO Line terisi otomatis sesuai konfigurasi di master produk.
8. Klik **Complete** pada dokumen Purchase Order.
9. Masuk ke tab **Material Receipt**, lalu masuk ke **Receipt Line**.
10. Input quantity barang yang diterima _(melebihi allowance)_.
11. Klik **Save** — sistem otomatis mencentang field **Need Approval** karena quantity melebihi batas allowance.

![Melebihi Allowance](../Lebih_dari_Allowance.png "Qty Melebihi Allowance") {#Figure133}

12. PIC yang berwenang harus mengklik menu **SIS Update Qty MR Line** untuk melakukan approval.
13. Klik **Complete** pada dokumen Material Receipt.

>**Catatan:** Jika PIC yang berwenang belum melakukan approval, dokumen Material Receipt tidak dapat di-complete dan tidak dapat diproses lebih lanjut.

Jika quantity MR yang diinput melebihi quantity PO namun masih dalam batas **Allowance**, proses MR/BPB tidak memerlukan approval.

Approval baru diperlukan ketika quantity MR melebihi batas Allowance. Dalam kondisi ini, **PIC yang berwenang** harus memberikan approval pada MR tersebut. Selama approval belum diberikan, MR/BPB tidak dapat diproses.