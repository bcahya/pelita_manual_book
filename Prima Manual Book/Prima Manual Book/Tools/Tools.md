# Tools
## Bank Statement
### Complete

Jika perlu meng-complete dokumen Bank Statement dalam jumlah banyak — puluhan bahkan ratusan — gunakan tools **SIS Complete Bank Statement**. Ikuti langkah berikut:

1. Buka menu **SIS Complete Bank Statement**
2. Input **date statement**
3. Pilih **Document Type** "Bank Statement"
4. Pilih **Bank Account** yang akan diproses

![SIS Complete Bank Statement](../SIS_Complete_Bank.png "SIS Complete Bank Statement") {#Figure100}

5. Klik **ok**

![Complete](../Complete_Bank_Stat.png "Complete Bank Statement") {#Figure102}

Sistem otomatis meng-complete seluruh dokumen dalam rentang waktu yang dikonfigurasi.
### Delete

Jika perlu menghapus dokumen Bank Statement yang tidak diperlukan atau merupakan duplikat, gunakan tools **SIS Delete Bank Statement**. Ikuti langkah berikut:

1. Buka menu **SIS Delete Bank Statement**
2. Input **date statement**
3. Pilih **Document Type** "Bank Statement"
4. Pilih **Bank Account** yang akan diproses

![SIS Delete Bank Statement](../SIS_Delete_Bank.png "SIS Delete Bank Statement") {#Figure101}

5. Klik **ok**

![Delete](../Success_Delete_Bank.png "Delete Bank Statement") {#Figure103}

Sistem otomatis menghapus seluruh dokumen dalam rentang waktu yang dikonfigurasi.

>**Catatan:** Proses Delete hanya dapat dilakukan pada dokumen Bank/Cash Statement berstatus **Draft**.

## Movement
### Complete

Jika perlu meng-complete dokumen Inventory Move dalam jumlah banyak gunakan tools **SIS Complete Inventory Move**. Ikuti langkah berikut:

1. Buka menu **SIS Complete Inventory Move**
2. Input **Movement Date**
3. Pilih **Document Type**

![Complete Movement](../SIS_Complete_Move.png "Complete Movement") {#Figure103}

4. Klik ok

![Berhasil Complete](../Move_Complete.png "Complete Inventory Move") {#Figure104}

Sistem otomatis meng-complete seluruh dokumen dalam rentang waktu yang dikonfigurasi.
### Delete

Jika perlu menghapus dokumen Inventory Move yang tidak diperlukan atau merupakan duplikat, gunakan tools **SIS Delete Inventory Move**. Ikuti langkah berikut:

1. Buka menu **SIS Delete Inventory Move**
2. Input **Movement Date**
3. Pilih **Document Type**

![Complete Movement](../SIS_Delete_Move.png "Complete Movement") {#Figure105}

4. Klik ok

![Berhasil Delete](../Succes_Delete_Move.png "Delete Inventory Move") {#Figure106}

Sistem otomatis menghapus seluruh dokumen dalam rentang waktu yang dikonfigurasi.

>**Catatan:** Proses Delete hanya dapat dilakukan pada dokumen Inventory Move berstatus **Draft**.
## Physical Inventory
### Complete
Jika perlu meng-complete dokumen Physical Inventory dalam jumlah banyak gunakan tools **SIS Complete Physical Inventory**. Ikuti langkah berikut:

1. Buka menu **SIS Complete Physical Inventory**
2. Input **Movement Date**
3. Pilih **Document Type**

![SIS Complete](../SIS_Complete_PhysInven.png "SIS Complete Physical Inventory"){#Figure107}

4. Klik ok

![Complete](../Complete_Phys_Inven.png "Berhasil Complete") {#Figure108}

Sistem akan otomatis melakukan **Complete** pada seluruh dokumen Physical Inventory sesuai rentang waktu yang telah dikonfigurasi.

Apabila terdapat product yang menggunakan ASI, tetapi ASI belum ditentukan pada saat transaksi, sistem akan otomatis melakukan **Auto Insert ASI** menggunakan ASI yang sudah tersedia (_existing ASI_) ketika dokumen diproses.

Mekanisme ini berlaku untuk Document Type **Physical Inventory** dengan kondisi field **Manual ASI Selection** tidak dicentang. Jika field **Manual ASI Selection** dicentang, user harus menentukan ASI secara manual.

![asi](../asi_so.png "Konfigurasi ASI di Document Type Physical Inventory") {#Figure431}
### Delete

Jika perlu menghapus dokumen Physical Inventory yang tidak diperlukan atau merupakan duplikat, gunakan tools **SIS Delete Physical Inventory**. Ikuti langkah berikut:

1. Buka menu **SIS Delete Physical Inventory**
2. Input **Movement Date**
3. Pilih **Document Type**

![SIS Delete](../SIS_Del_PhysInven.png "SIS Delete Physical Inventory") {#Figure109}

4. Klik **ok**

![Delete|406](../Delete_PhysInven.png "Berhasil Delete Physical Inventory") {#Figure110}

Sistem otomatis menghapus seluruh dokumen dalam rentang waktu yang dikonfigurasi.

>**Catatan:** Proses Delete hanya dapat dilakukan pada dokumen Physical Inventory yang berstatus **Draft**.

## Invoice
### Complete

Fitur SIS Complete Invoice digunakan untuk meng-complete dokumen invoice dalam jumlah banyak — bahkan hingga puluhan — sekaligus. Proses complete mengeksekusi logika bisnis, memperbarui stok, dan menghasilkan jurnal akuntansi secara otomatis.

Ikuti langkah berikut untuk meng-complete dokumen invoice:

1. Buka menu **SIS Complete Invoice**.
2. Input **Date Invoice**.
3. Pilih **Document Type**.
4. Pilih **Business Partner**.

![SIS Complete Invoice](../SIS_Complete_Inv.png "SIS Complete Invoice") {#Figure111}

5. Klik **OK**.

![Done complete](../Complete_Inv.png "Done Complete") {#Figure112}

Sistem otomatis meng-complete seluruh dokumen dalam rentang waktu yang dikonfigurasi. Setelah dokumen di-complete, nominal invoice tidak dapat diubah dan invoice resmi masuk ke dalam daftar piutang/utang bisnis, serta siap diproses Payment/Receipt.

>**Catatan:** Proses Complete hanya dapat dilakukan pada dokumen Invoice yang berstatus **Draft**.
### Delete

Fitur SIS Delete Invoice digunakan untuk menghapus baris atau seluruh dokumen invoice yang masih berstatus Draft atau In Progress. Gunakan fitur ini untuk menghapus tagihan yang salah input atau salah nominal sebelum terjurnal, serta membersihkan antrean dokumen dari modul Accounts Receivable atau Accounts Payable.

Ikuti langkah berikut untuk menghapus dokumen invoice:

1. Buka menu **SIS Delete Invoice**.
2. Input **Date Invoice**.
3. Pilih **Document Type**.
4. Pilih **Business Partner**.

![SIS Delete Invoice](../SIS_Del_Inv.png "SIS Delete Invoice") {#Figure113}

5. Klik **OK**.

![Delete](../Del_Inv.png "Done Delete") {#Figure114}

Sistem otomatis menghapus seluruh dokumen dalam rentang waktu yang dikonfigurasi.

>**Catatan:** Proses Delete hanya dapat dilakukan pada dokumen Invoice yang berstatus **Draft**.

## Asset

### Generate GL Journal Depreciation

Fitur **Generate GL Journal Depreciation** digunakan untuk men-generate depresiasi pada seluruh aset sesuai periode dan tanggal depresiasi masing-masing secara sekaligus. Dengan fitur ini, user tidak perlu men-generate depresiasi satu per satu — mengingat aset perusahaan bisa mencapai puluhan bahkan ratusan.

Fitur ini menyediakan dua pendekatan generate jurnal:

- **Periode Depresiasi** — Jika dipilih, field _Depreciation Date_ akan tersembunyi secara otomatis.
- **Depreciation Date** — Jika dipilih, field _Period_ akan tersembunyi secara otomatis.

Ikuti langkah berikut untuk men-generate GL Journal Depreciation:

1. Buka menu **SIS Generate GL Journal Depreciation**.
2. Pilih **Organization**.
3. Pilih **Periode Depresiasi** atau **Depreciation Date** sesuai pendekatan yang digunakan.
4. Pilih **Document Type**.

![Generate](../SIS_Gen_Dep_Ass.png "Generate Jurnal Depresiasi") {#Figure126}

5. Klik **OK**.

Sistem otomatis memproses depresiasi pada seluruh aset di periode yang telah dikonfigurasi.
## Contract Management

### Generate AP Invoice

Fitur **Generate AP Invoice** digunakan untuk men-generate invoice dari beberapa dokumen kontrak manajemen yang memiliki tanggal jatuh tempo yang sama sekaligus. Dengan fitur ini, user tidak perlu men-generate invoice satu per satu per kontrak — mengingat kontrak perusahaan bisa mencapai puluhan bahkan ratusan.

Ikuti langkah berikut untuk men-generate AP Invoice:

1. Buka menu **SIS Generate AP Invoice Contract Management**.
2. Pilih **Organization**.
3. Pilih **Document Type**.
4. Pilih **Schedule Date** invoice

![Generate](../Gen_Inv_Con.png "Generate Invoice") {#Figure127}

5. Klik **OK**.

Sistem otomatis men-generate invoice atas seluruh kontrak dengan periode yang telah dikonfigurasi. Setelah invoice ter-generate, tim payment dapat segera melakukan pembayaran atas kontrak-kontrak tersebut.
### Generate GL Journal Depreciation

Fitur **Generate GL Journal Depreciation** pada Contract Management digunakan untuk men-generate jurnal amortisasi pada seluruh kontrak sesuai periode masing-masing secara sekaligus. Dengan fitur ini, user tidak perlu men-generate amortisasi satu per satu per kontrak.

Ikuti langkah berikut untuk men-generate GL Journal Depreciation:

1. Buka menu **SIS Generate GL Journal Depreciation Contract Management**.
2. Pilih **Organization**.
3. Pilih **Document Type**.
4. Pilih **Schedule Date** depresiasi.

![generate](../gen_Dep_con.png "Generate Depresiasi") {#Figure128}

5. Klik **OK**.

Sistem otomatis memproses amortisasi pada masing-masing kontrak manajemen di periode yang telah dikonfigurasi

## SIS Complete Order Document

Fitur **SIS Complete Order Document** digunakan untuk meng-complete Purchase Order dan Sales Order dalam jumlah banyak sekaligus, sehingga user tidak perlu meng-complete setiap dokumen satu per satu.

Ikuti langkah berikut untuk menjalankan proses Complete Order Document:

1. Buka menu **SIS Complete Order Document**.
2. Tentukan **Date Ordered**.
3. Tentukan **Organisasi** _(opsional)_.
4. Tentukan **Document Type** _(opsional)_.
5. Tentukan **Business Partner** _(opsional)_.
6. Pada field **Sales Transaction**:
- Pilih **Yes** untuk memproses dokumen **Sales Order**.
- Pilih **No** untuk memproses dokumen **Purchase Order**.

7. Pada field **Import**:
- Pilih **Yes** jika PO yang akan di-complete adalah hasil **import PO Budget**.
- Pilih **No** jika PO yang akan di-complete bukan dari hasil import.

8. Tentukan **user** yang membuat PO pada field **Created By**.
9. Klik **OK**.

Sistem otomatis meng-complete seluruh dokumen sesuai parameter yang telah ditentukan. Berikut contoh Purchase Order dan Sales Order yang ter-complete dari proses tersebut:

![complete](../complete-po.png "Complete Purchase Order") {#Figure349}

![complete](../po_complete.png "Purchase Order Yang Ter-Complete") {#Figure350}

![complete](../complete_so.png "Complete Sales Order") {#Figure351}

![complete](../so_complete.png "Sales Order Yang Ter-Complete") {#Figure352}

## SIS Complete Payment and Receipt

Fitur **SIS Complete Payment and Receipt** digunakan untuk meng-complete Payment and Receipt berdasarkan document type dalam jumlah banyak sekaligus, sehingga user tidak perlu meng-complete setiap dokumen satu per satu. Ikuti langkah berikut untuk menjalankan proses Complete Payment and Receipt:

![complete](../complete_pay.png "SIS Complete Payment and Receipt") {#Figure353}

![complete](../complete_pay2.png "Payment Yang Ter-Complete") {#Figure354}