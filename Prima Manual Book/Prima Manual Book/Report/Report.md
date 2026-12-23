# Report

Terdapat tiga kelompok report utama: **Purchase Order (PO)**, **Material Receipt (MR)**, dan **BG/DP Vendor**. Setiap report memiliki template cetak (_print format_) tersendiri yang disesuaikan dengan kebutuhan proses bisnis masing-masing tim.

Pengelompokan report ini bertujuan agar dokumen yang dihasilkan sesuai dengan format dan informasi yang relevan per tim, sekaligus mempermudah proses approval, pencetakan, dan pengarsipan dokumen.
## Report Purchase Order (PO)

Report PO digunakan untuk mencetak dokumen Purchase Order yang telah dibuat di sistem. Report ini dibedakan menjadi dua template sesuai tim pengguna — **tim SCI** dan **tim PPG** — karena kedua tim memiliki jenis kebutuhan pembelian dan format dokumen yang berbeda.
### Purchase Order (PO) tim SCI

#### PO ATK

Pembelian Alat Tulis Kantor untuk kebutuhan administrasi dan operasional kantor.

![po atk](../po_atk_sci.png "PO ATK SCI") {#Figure136}
#### PO Bahan Mentah

Pembelian bahan baku yang digunakan sebagai input proses produksi.

![PO Bahan mentah](../po_bahan_mentah_sci.png "PO Bahan Mentah") {#Figure136}
#### PO Barang Jadi

Pembelian barang jadi dari vendor/pihak ketiga, baik untuk dijual kembali maupun melengkapi kebutuhan produk akhir.

![barang jadi](../po_barang_jadi_sci.png "PO Barang Jadi") {#Figure137}
#### PO Belanja Outlet

Pembelian kebutuhan operasional outlet/toko, misalnya perlengkapan display dan kebutuhan harian outlet.

![belanja outlet](../po_belanja_outlet_sci.png "PO Belanja Outlet") {#Figure138}
#### PO Biaya

Pembelian yang bersifat jasa atau biaya non-barang, misalnya jasa service, sewa, dan biaya operasional lainnya.

![biaya](../po_biaya_sci.png "PO Biaya") {#Figure139}
#### PO Inventaris

Pembelian aset atau inventaris kantor/pabrik seperti peralatan kerja dan perlengkapan tetap.

![inventaris](../po_umum.png "PO Inventaris") {#Figure140}
#### PO Barang Kemas

Pembelian bahan/material kemasan (_packaging_) untuk pengemasan produk.

![kemas](../po_kemas_sci.png "PO Kemas") {#Figure141}
#### PO Perlengkapan

Pembelian perlengkapan penunjang operasional di luar kategori ATK dan inventaris.

![perlengkapan](../po_perlengkapan_sci.png "PO Perlengkapan") {#Figure142}
### Purchase Order (PO) tim PPG

#### PO ATK

Pembelian Alat Tulis Kantor untuk kebutuhan administrasi tim PPG.

![atk ppg](../po_atk.png "PO ATK PPG") {#Figure143}
#### PO Aksesoris

Pembelian aksesoris produksi garment seperti kancing, resleting, label, dan material pelengkap lainnya.

![aksesoris](../po_aksesoris_ppg.png "PO Aksesoris") {#Figure144}
#### PO Inventaris

Pembelian aset atau inventaris yang digunakan pada area produksi PPG.

![inventaris](../po_atk.png "PO Inventaris") {#Figure145}
#### PO Kendaraan

Pembelian yang berkaitan dengan kendaraan operasional, misalnya suku cadang, bahan bakar, dan perawatan kendaraan.

![kendaraan](../po_atk.png "PO Kendaraan") {#Figure145}
#### PO Knitting

Pembelian bahan baku, benang, atau suku cadang mesin untuk kebutuhan proses knitting.

![knit](../po_knitting.png "PO Knitting") {#Figure146}
#### PO Umum

Pembelian kebutuhan umum PPG yang tidak termasuk dalam kategori khusus lainnya.

![umum](../po_umum.png "PO Umum") {#Figure146}
#### PO Woven

Pembelian bahan baku atau material untuk kebutuhan proses woven. 

![woven](../po_wov_up.png "PO Woven") {#Figure147}

### PO Kecil

Printout PO Kecil dirancang untuk kebutuhan operasional yang memerlukan dokumen PO dengan tampilan ringkas, sehingga informasi penting tetap tersedia tanpa menggunakan format PO yang kompleks. Langkah Akses Printout PO Kecil

1. Buka menu **Print Rekap PO Budget**.
2. Tentukan **periode PO**.
3. Tentukan **filter** yang dibutuhkan. Seluruh field bersifat opsional, sehingga filter dapat digunakan sesuai kebutuhan.
4. Klik **OK**.

Berikut contoh printout PO Kecil:

![po kecil](../po_kecill.png "Printout PO Kecil") {#Figure229}

#### PO Kecil Di Bawah 1 Juta

Ikuti langkah berikut untuk mengakses PO Kecil Di Bawah 1 Juta:

1. Buka menu **Purchase Order**.
2. Klik tombol **Setting (⚙)**.
3. Klik **PrinT Document PO**.
4. Pada Process Detail Report, pilih **PO Kecil Dibawah 1 Juta** 
5. Klik **OK**.

![po kecil](../po_kecil_under.png "PO Kecil Di Bawah 1 Juta") {#Figure280}


#### Rekapitulasi PO Kecil

Ikuti langkah berikut untuk mengakses rekapitulasi PO kecil:

1. Buka menu **Print Report PO Kecil **.
2. Tentukan **Periode Date**
3. Tentukan **filter** yang dibutuhkan. Seluruh field bersifat opsional, sehingga filter dapat digunakan sesuai kebutuhan.
4. Klik **OK**.

Berikut contoh report rekapitulasi PO kecil:

![rekap](../rekap_po_kecil.png "Rekapitulasi PO Kecil") {#Figure289}
## Report Requisiton

Ikuti langkah berikut untuk mengakses report requisition:

1. Buka menu **Requisition**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document Requisition**.
4. Klik **OK**.

![pr](../print_requisition.png "Requisition") {#Figure242}
## Report Material Receipt (MR/BPB)

Report MR digunakan untuk mencetak dokumen permintaan material yang diajukan secara internal oleh divisi produksi ke bagian gudang/persediaan. Permintaan ini diproses lebih lanjut menjadi Purchase Order jika stok tidak mencukupi, atau dipenuhi langsung dari stok gudang. Klasifikasi report MR adalah sebagai berikut:
### Material Receipt (MR) Tim PPG
#### MR Aksesoris

Permintaan material aksesoris produksi seperti kancing, resleting, dan label.

![aksesoris](../mr_aksesoris.png "MR Aksesoris") {#Figure148}
#### MR Knitting

Permintaan material/bahan baku untuk kebutuhan proses produksi knitting.

![knit](../bpb_knit.png "MR Knitting") {#Figure149}
#### MR Woven

Permintaan material/bahan baku untuk kebutuhan proses produksi woven. 

![woven](../bpb_wov.png "MR Woven") {#Figure150}
#### MR Sisa Cutting

Pencatatan penggunaan sisa hasil cutting (kain/material sisa potong) untuk dimanfaatkan kembali dalam proses produksi.

![sisa cutting](../bpb_knit.png "MR Sisa Cutting") {#Figure151}
#### MR FID

Permintaan material terkait proses/divisi FID sesuai klasifikasi internal perusahaan.

![FID](../mr_fid.png "MR FID") {#Figure151}
#### MR FB

Permintaan material terkait proses/divisi FB sesuai klasifikasi internal perusahaan.

![FB](../mr_fb.png "MR FB") {#Figure152}

### Material Receipt (MR) Tim SCI

#### MR Umum

![umum](../mr_umum.png "BPB Umum") {#Figure260}
#### MR Inventaris Outlet

![umum](../mr_inv_outlet.png "BPB Umum") {#Figure261}
#### MR Inventaris Kantor

![umum](../mr_inv_kantor.png "BPB Umum") {#Figure262}
#### MR Barang Kemas

![umum](../mr_brg_kemas.png "BPB Umum") {#Figure263}
#### MR Bahan Mentah

![umum](../mr_bm.png "BPB Umum") {#Figure264}
#### MR Barang Jadi

![umum](../mr_brg_jadi.png "BPB Umum") {#Figure265}
#### MR ATK

![umum](../mr_atk.png "BPB Umum") {#Figure266}

#### MR Perlengkapan

![umum](../mr_perlengkapan.png "BPB Umum") {#Figure267}

### Material Receipt (MR) PO Kecil

Material Receipt (MR) atau BPB untuk PO Kecil menggunakan format **thermal**. Berikut contoh format MR/BPB PO Kecil:

![mr](../mr_po_kecil.png "Material Receipt PO Kecil"){#Figure281}

## Report Surat Jalan (Movement)

Ikuti langkah berikut untuk mengakses report surat jalan:

1. Buka menu **Inventory Move**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Document Movement**.
4. Klik **OK**.
### Surat Jalan tim PPG

#### SJ Bahan Knitting ke Gudang Titip

![knit](../sj_knit.png "SJ Knitting ke Gudang Titip") {#Figure232}
#### SJ Bahan Knitting ke CMT

![knit](../sj_knit.png "SJ Knitting ke CMT") {#Figure233}
#### SJ Bahan Knitting ke Pabrik

![knit](../sj_knit.png "SJ Knitting ke Pabrik") {#Figure234}
#### SJ Bahan Knitting ke Gudang Bahan

![knit](../sj_knit_bahan.png "SJ Knitting ke Gudang Bahan") {#Figure235}
#### SJ Bahan Woven ke Gudang Bahan

![woven](../sj_wov_bahan.png "SJ Woven ke Gudang Bahan") {#Figure236}
#### SJ Bahan Woven ke CMT

![wov](../sj_woven.png "SJ Woven ke CMT") {#Figure237}
#### SJ Bahan Woven ke Gudang Bahan

![WOV](../sj_wov_cmt.png "SJ Woven ke Gudang Bahan") {#Figure238}

#### SJ Aksesoris ke Outlet

![aks](../sj_aks_outlet.png "SJ Aksesoris ke Outlet") {#Figure239}
#### SJ Aksesoris By Gudang Ekspedisi

![aks](../sj_aks_ekspedisi.png "SJ Aksesoris ke Gudang Ekspedisi") {#Figure240}
#### SJ Aksesoris ke CMT

![aks](../aks_cmt.png "SJ Aksesoris ke CMT") {#Figure241}
#### SJ Aksesoris ke Pabrik

![aks](../aks_pabrik.png "SJ Aksesoris ke Pabrik") {#Figure242}

#### SJ Finished Goods

Report Surat Jalan Finished Goods memuat informasi harga yang diambil dari konfigurasi **ICPL Offline** pada masing-masing outlet atau warehouse. Harga yang ditampilkan ditentukan berdasarkan ICPL yang dikonfigurasi di warehouse tujuan.

Berikut contoh Surat Jalan Finished Goods:

![sj](../sj_fg.png "Surat Jalan Finished Goods") {#Figure274}
### Surat Jalan tim SCI

#### SJ 1/2 Jadi Gudang Surabaya ke Outlet

![sj sci](../sj_sfg_sby.png "SJ Barang Setengah Jadi Gudang Surabaya ke Outlet") {#Figure270}

#### SJ 1/2 Jadi Gudang Area ke Outlet

![sj sci](../sj_sfg_area.png "SJ Barang Setengah Jadi Gudang Area ke Outlet") {#Figure271}

#### SJ 48 ke Outlet

![sj sci](../sj_48.png "SJ 48 ke Outlet") {#Figure272}

#### SJ 58

![sj sci](../sj_58.png "SJ 58") {#Figure273}

#### SJ ATK

![sj sci](../sj_atk.png "SJ ATK") {#Figure274}

#### SJ Inventaris Outlet

![sj sci](../sj_inv_outlet.png "SJ Inventaris Outlet") {#Figure275}

#### SJ Barang Jadi dan Mentah Gudang Area ke Outlet

![sj sci](../sj_brg_jadi_area.png "SJ Barang Jadi dan Mentah GD Area ke Outlet") {#Figure276}

#### SJ Barang Jadi dan Mentah Gudang Surabaya ke Outlet

![sj sci](../sj_brg_jadi_sby.png "SJ Barang Jadi dan Mentah GD Surabaya ke Outlet") {#Figure277}

## Report BG (DP Vendor)

Report BG digunakan untuk mencetak dokumen uang muka (_Down Payment_/DP) yang diberikan kepada vendor sebagai bagian dari proses pembayaran atas Purchase Order. Report ini terdiri dari dua jenis template:
### DP Vendor BG

Digunakan untuk mencetak dokumen DP kepada satu vendor (Business Partner) dalam satu dokumen transaksi.

![satu vendor](../print_dp_bg.png "DP Vendor BG") {#Figure153}
### DP Vendor BG Multi BP

Digunakan untuk mencetak dokumen DP yang mencakup lebih dari satu vendor dalam satu dokumen transaksi, misalnya pada pembayaran DP gabungan.

![multi](../print_multi_bp.png "DP Vendor BG Multi BP") {#Figure154}

## Report Print Journal Status

**Print Journal Status** adalah laporan yang menampilkan status pencatatan (_posting_) jurnal akuntansi dari seluruh dokumen transaksi. Report ini membantu tim Finance memantau apakah transaksi sudah berhasil diposting ke General Ledger (GL) atau masih terdapat dokumen yang gagal diposting.
### Fungsi Print Journal Status

- **Memantau status posting jurnal** — Mengetahui apakah dokumen sudah berhasil diposting (_Posted = Yes_) atau belum (_Posted = No_).
- **Mendeteksi kegagalan posting** — Mengidentifikasi dokumen yang gagal diposting akibat kesalahan konfigurasi, seperti akun belum tersedia, periode sudah tutup, atau costing belum terbentuk, sehingga dapat segera ditindaklanjuti.
- **Rekonsiliasi transaksi dengan General Ledger** — Memastikan seluruh transaksi operasional telah menghasilkan jurnal di GL dan membantu proses _closing_ bulanan agar tidak ada transaksi yang terlewat.
### Export Print Journal Status

1. Buka menu **SIS Export Print Journal Status**.
2. Input parameter berikut sesuai kebutuhan:
- **Date Acct** — Tanggal akuntansi.
- **Posted** — Pilih jika ingin menampilkan jurnal yang sudah ter-posting.
- **Posting Error** — Pilih jika ingin menampilkan jurnal yang gagal diposting.
- **Processing** — Status proses dokumen.

![parameter](../parameter_print_jurnal.png "Parameter") {#Figure161}

3. Klik **Start**.

Sistem menampilkan pop-up hasil export dalam format **Excel**. Klik dokumen tersebut untuk mengunduhnya.

![journal](../export_print.png "Export Print Journal Status") {#Figure430}
### Print Journal Status

1. Buka menu **SIS Print Journal Status**.
2. Input parameter berikut sesuai kebutuhan:
- **Periode** — Tanggal transaksi.
- **Posted** — Pilih jika ingin menampilkan jurnal yang sudah ter-posting.
- **Posting Error** — Pilih jika ingin menampilkan jurnal yang gagal diposting.
- **Processing** — Status proses dokumen.

3. Klik **Start**.

Sistem menampilkan hasil export dalam bentuk **preview**. User tetap dapat mengunduh hasil export tersebut dalam format **PDF**.

![journal](../print_journal.png "Print Journal Status") {#Figure431}


> Jika hanya **Date Acct** yang diisi, sistem menampilkan seluruh jurnal — baik yang sudah ter-posting maupun yang belum — pada hasil export.

#### Informasi yang Ditampilkan pada Hasil Export


![export](../export_jurnal.png "Hasil Export Format Excel") {#Figure162}

| Informasi         | Keterangan                                                       |
| ----------------- | ---------------------------------------------------------------- |
| **Document No**   | Nomor dokumen transaksi                                          |
| **Table**         | Tabel asal transaksi (Invoice, Order, Inventory, Movement, dll.) |
| **Date Account**  | Tanggal akuntansi                                                |
| **Posted**        | Status posting jurnal                                            |
| **Processing**    | Status proses dokumen                                            |
## Laporan Cross Check Selisih Ayat Silang

Laporan Crosscheck Ayat Silang digunakan untuk memverifikasi keseimbangan jurnal akuntansi di iDempiere. Laporan ini memastikan setiap transaksi yang telah diposting ke **General Ledger (GL)** membentuk pasangan ayat jurnal (debet dan kredit) yang benar dan seimbang.

### Fungsi Laporan Kros Cek Ayat Silang

- Memastikan setiap jurnal memiliki total **debet = kredit**.
- Memverifikasi bahwa posting transaksi dari modul operasional (Purchase, Sales, Inventory, Asset, Production, Payment, dan lain-lain) telah menghasilkan jurnal sesuai konfigurasi accounting.
- Membantu proses rekonsiliasi sebelum penutupan periode (_Period Closing_).
- Memudahkan auditor atau tim Finance menelusuri asal jurnal jika ditemukan selisih atau ketidaksesuaian.

### Langkah Akses Laporan Cross Check Selisih Ayat Silang

1. Buka menu **SIS Laporan Kros Cek Selisih Ayat Silang**.
2. Input **Account** — Pilih akun yang akan dicek. Sistem hanya menampilkan akun dengan konfigurasi **Reconcile Account** yang dicentang.
3. Input **Transaction Date** — Tanggal transaksi.

![parameter](../par_ayat_silang.png "Parameter Laporan Cross Check Ayat Silang") {#Figure166}

4. Klik **start**.

![report](../ayat_sila.png "Laporan Ayat Silang") {#Figure167}

Sistem menampilkan informasi berikut pada laporan:

- Tanggal transaksi
- Saldo awal
- Nomor dokumen
- Jenis dokumen
- Nilai debet
- Nilai kredit
- Organization

Laporan Crosscheck Ayat Silang adalah laporan kontrol akuntansi yang memverifikasi hubungan antar akun dalam jurnal, memastikan keseimbangan debet dan kredit, serta membantu analisis asal-usul transaksi sehingga proses rekonsiliasi dan audit dapat dilakukan lebih cepat dan akurat.
## Report Invoice Vendor (Purchase Invoice)

Report Invoice Vendor digunakan untuk menampilkan daftar dokumen Invoice Vendor (_Accounts Payable Invoice_) yang telah dibuat di iDempiere. Gunakan report ini untuk memantau transaksi tagihan dari vendor serta memudahkan proses rekonsiliasi dengan Purchase Order, Material Receipt, maupun pembayaran.

Report Invoice Vendor dibagi menjadi dua jenis berdasarkan tipe transaksi:
### Invoice Vendor Lain-Lain

Report ini menampilkan seluruh transaksi invoice pembelian dari vendor yang menambah nilai kewajiban perusahaan kepada vendor (_Accounts Payable_). Ikuti langkah berikut untuk mengaksesnya:

1. Buka menu **Purchase Invoice and Credit/Debit Note**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Invoice**.
4. Klik **OK**.

![vendor](../inv_vll.png "Invoice Vendor Lain-Lain") {#Figure167}
### Invoice Vendor Credit Note Lain-Lain

Report ini menampilkan transaksi Credit Note Vendor — dokumen yang digunakan untuk mengurangi nilai tagihan vendor akibat kondisi tertentu, seperti:

- Retur barang kepada vendor.
- Koreksi harga pembelian.
- Koreksi kuantitas.
- Pembatalan sebagian nilai invoice.
- Pemberian potongan (_allowance_) dari vendor.

Ikuti langkah berikut untuk mencetak Invoice Vendor Credit Note Lain-Lain:

1. Buka menu **Purchase Invoice and Credit/Debit Note**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Invoice**.
4. Klik **OK**.

![vendor](../inv_vcn.png "Invoice Vendor Credit Note Lain-Lain") {#Figure168}
## Report Invoice Buyer (Sales Invoice)

Report Invoice Buyer digunakan untuk menampilkan seluruh transaksi Invoice Penjualan (_Accounts Receivable Invoice_) yang dibuat kepada buyer atau pelanggan. Gunakan report ini untuk memantau transaksi penjualan yang telah ditagihkan, baik berupa invoice penjualan maupun credit note.

Report Invoice Buyer dibagi menjadi dua jenis:
### Invoice Buyer Lain-Lain

Report ini digunakan untuk mencatat tagihan atas transaksi non-reguler, seperti penjualan jasa, biaya administrasi, penggantian biaya (_reimbursement_), atau transaksi lain yang memerlukan penagihan kepada buyer tanpa melalui proses Sales Order.

Ikuti langkah berikut untuk mengaksesnya:

1. Buka menu **Purchase Invoice and Credit/Debit Note**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Invoice**.
4. Klik **OK**.

![buyer lain-lain](../inv_bll.png "Invoice Buyer Lain-Lain") {#Figure198}
### Invoice Buyer Credit Note

Report ini menampilkan transaksi Credit Note yang diterbitkan kepada buyer — dokumen yang digunakan untuk mengurangi nilai piutang kepada buyer akibat adanya koreksi transaksi.

Ikuti langkah berikut untuk mencetak Invoice Buyer Credit Note:

1. Buka menu **Purchase Invoice and Credit/Debit Note**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Invoice**.
4. Klik **OK**.

![credit memo](../inv_bcn.png "Invoice Buyer Credit Note"){#Figure199}

### Sales Invoice PPG

Ikuti langkah berikut untuk mencetak Sales Invoice PPG:

1. Buka menu **Purchase Invoice and Credit/Debit Note**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Invoice**.
4. Pilih **Sales Invoice PPG**.
5. Klik **OK**.

![invoice](../sales_invoice_ppg.png "Invoice Buyer PPG"){#Figure200}
## Export GL Distribution Data

Export GL Distribution Data adalah proses mengekspor hasil distribusi akun (GL Distribution) yang telah diproses sistem menjadi jurnal akuntansi. Fitur ini digunakan untuk mengirimkan hasil distribusi ke sistem lain, melakukan rekonsiliasi, atau menyimpan hasil distribusi dalam format file (Excel atau CSV).
### Tujuan Export GL Distribution Data

- Mengekspor jurnal hasil distribusi ke sistem ERP atau aplikasi keuangan lain.
- Melakukan rekonsiliasi hasil distribusi dengan General Ledger.
- Menyediakan data distribusi sebagai bahan audit.
- Membuat arsip jurnal distribusi dalam format Excel atau CSV.
- Memudahkan analisis alokasi biaya berdasarkan akun atau cost center.
### Langkah Export GL Distribution 

1. Buka menu **SIS Export GL Distribution**.
2. Klik **Start**.
3. Klik file yang muncul.
4. Klik **Download** untuk mengunduh file tersebut.

![export](../gl_distribute.png "Export GL Distribution") {#Figure170}

Sistem menghasilkan file dalam format **Excel** yang memuat informasi akun asal dan akun target yang didistribusikan. Data diambil dari jurnal yang telah diposting dan dipengaruhi oleh aturan GL Distribution.

## Report Account Element

**Export Account Element** adalah fitur di iDempiere yang digunakan untuk mengekspor data Account Element (_Chart of Accounts/COA_) ke dalam file spreadsheet (Microsoft Excel). Laporan ini bertujuan untuk melakukan review, dokumentasi, maupun keperluan migrasi dan sinkronisasi data akun ke sistem lain.

Data yang diekspor memuat seluruh daftar akun beserta atributnya sesuai konfigurasi pada Accounting Schema.
### Langkah Export Account Element

1. Buka menu **SIS Export Account Element**.
2. Klik **Start**.
3. **Download** file yang muncul.

![export](../export_coa.png "Proses Export Account Element") {#Figure178}

Informasi yang Ditampilkan pada Hasil Export

- **Account** — Kode akun.
- **Name Account** — Nama akun.
- **Description** — Deskripsi akun _(jika tersedia)_.
- **Account Type** — Jenis akun: Asset, Liability, Equity, Revenue, Expense, atau Memo.
- **Document Controlled** — Status kontrol dokumen oleh sistem.
- **Summary Level** — Menunjukkan apakah akun merupakan akun ringkasan (_summary_) atau akun transaksi (_posting_).

Berikut contoh hasil export Account Element:

![hasil](../hasil_coa.png "Hasil Export Account Element") {#Figure179}

> **Catatan:** Export Account Element hanya mengekspor data master akun (_Chart of Accounts_) dan tidak menampilkan saldo akun maupun transaksi jurnal. Gunakan laporan ini sebagai referensi konfigurasi, bukan sebagai laporan keuangan.

## Laporan Buku Besar Pembantu

Buku Besar Pembantu adalah laporan yang menampilkan rincian transaksi untuk setiap akun secara lebih detail dibandingkan Buku Besar (_General Ledger_). Gunakan laporan ini untuk menelusuri mutasi transaksi beserta saldo setiap Business Partner, akun, maupun dimensi akuntansi sesuai kebutuhan analisis.

Laporan ini berfungsi sebagai laporan pendukung untuk merekonsiliasi saldo akun pada General Ledger dengan rincian transaksi yang membentuk saldo tersebut.

Data pada Buku Besar Pembantu bersumber dari tabel akuntansi (_Fact_Acct_) yang terbentuk setelah dokumen berhasil diposting (_Posted = Yes_). Dokumen yang masih berstatus _Draft_, _In Progress_, atau belum diposting tidak akan ditampilkan.
### Langkah Export Buku Besar Pembantu

1. Buka menu **SIS Export Buku Besar Pembantu**.
2. Input parameter berikut sesuai kebutuhan:
- **Account Date** — Tanggal akun transaksi.
- **Business Partner** — Opsional, untuk memfilter berdasarkan Business Partner.
- **Business Partner Group** — Opsional, untuk memfilter berdasarkan Business Partner Grup.
- **Cost Center** — Opsional, untuk memfilter berdasarkan Cost Center.
- **Product** — Opsional, untuk memfilter berdasarkan produk yang digunakan dalam transaksi.
- **Account** — Akun yang digunakan dalam transaksi.
- **Bank** — Opsional, untuk memfilter berdasarkan Bank.
- **Bank Account** — Opsional, untuk memfilter berdasarkan Bank Account.

3. Klik start

Berikut contoh hasil export Buku Besar Pembantu:

![report](../buku_besar_pembantu.png "Laporan Buku Besar Pembantu") {#Figure181}

Informasi yang Ditampilkan pada Hasil Export

- **Company** — Tenant.
- **No Reff** — Nomor dokumen.
- **Description** — Deskripsi transaksi _(jika tersedia)_.
- **Date Acct** — Tanggal transaksi.
- **Acc Value** — Kode akun.
- **Acc Name** — Nama akun.
- **Debit** — Nilai debit.
- **Kredit** — Nilai kredit.
- **Saldo Awal** — Saldo awal periode.
- **Saldo Berjalan** — Saldo setelah setiap transaksi diposting.
- **Artikel** — Kode produk.
- **Nama Barang** — Nama produk.
- **Cost Center** — Value cost center.
- **Nama Cost Center** — Nama cost center.
- **BPartner** — Value Business Partner.
- **Nama BPartner** — Nama Business Partner.
- **Warehouse** — Warehouse saat transaksi dilakukan.

Saldo diperbarui secara berurutan berdasarkan tanggal posting, sehingga user dapat memantau perubahan saldo setelah setiap transaksi diposting.

## Report Slip Setoran

**Report Printout Payment AP Bank** adalah laporan yang digunakan untuk mencetak informasi pembayaran vendor yang dilakukan melalui transaksi AP Payment dengan metode **Bank Transfer**. Laporan ini dirancang untuk diintegrasikan dengan Slip Setoran Bank, sehingga informasi pembayaran dari iDempiere dapat digunakan sebagai dokumen pendukung saat melakukan penyetoran atau transfer dana melalui bank.

Laporan ini berfungsi sebagai media verifikasi sebelum transaksi dikirim ke bank, sekaligus sebagai dokumen arsip atas pembayaran yang telah diproses.
### Konfigurasi Report Printout Payment AP Bank

Sebelum mencetak Report Printout Payment AP Bank, lakukan konfigurasi hak akses report dan template report pada masing-masing rekening bank. Konfigurasi ini memastikan sistem menampilkan jenis report yang sesuai dengan metode pembayaran yang digunakan perusahaan.
#### Konfigurasi Report Detail Access pada Role

1. Buka menu **Role**.
2. Pilih role yang akan diberikan akses untuk mencetak report.
3. Buka tab **Report Detail Access**.
4. Tambahkan report **SIS Printout Payment AP Bank**.
5. Pada field **Process Detail Report**, pilih jenis report yang akan digunakan sesuai kebutuhan perusahaan.

![role](../bank_role.png "Konfigurasi SIS Printout Payment AP Bank di Role") {#Figure182}

Lakukan konfigurasi ini untuk setiap jenis report pembayaran bank yang digunakan, misalnya:

- BCA BG
- BCA Transfer
- BCA Setoran
- Mandiri Transfer
- BNI Transfer
- atau template pembayaran bank lainnya.

Setelah dikonfigurasi, report akan tersedia dan dapat dipilih pada proses pembayaran sesuai hak akses user.
#### Konfigurasi Bank Report Template

Setelah konfigurasi pada Role selesai, hubungkan report dengan masing-masing rekening bank. Ikuti langkah berikut:

1. Buka menu **Bank/Cash**.
2. Pilih rekening bank yang akan digunakan untuk transaksi pembayaran.
3. Buka tab **Bank Report Template**.
4. Tambahkan konfigurasi report baru.
5. Pada field **Process Detail Report**, pilih report yang telah dikonfigurasi sebelumnya, misalnya BCA BG, BCA Transfer, BCA Setoran, atau report lain sesuai kebutuhan.

![bank](../bank_payment.png "Konfigurasi Process Detail Report Pada Bank") {#Figure183}

6. Klik **Save**.

Lakukan konfigurasi ini pada setiap rekening bank yang digunakan untuk transaksi pembayaran. Dengan demikian, setiap rekening bank dapat menggunakan template printout yang berbeda sesuai format Slip Setoran Bank yang dipersyaratkan masing-masing bank.
### Langkah Cetak Report Slip Setoran

1. Buka menu **SIS Printout Payment AP Bank**.
2. Input parameter berikut sesuai kebutuhan:
- **Bank**
- **Process Detail Report**
- **Transaction Date**
- **Bank Account** _(opsional)_
- **Payment** _(opsional)_

![parameter](../parameter_slip.png "Parameter Report Slip") {#Figure184}

3. Klik **Start**.

![hasil](../report_slip.png "Report Payment Bank") {#Figure185}

Data pada laporan diambil dari dokumen AP Payment yang telah dibuat di sistem, meliputi informasi pembayaran, Business Partner, rekening bank, dan nilai pembayaran. Informasi ini digunakan sebagai dasar pengisian atau pencetakan **Slip Setoran Bank** saat proses transfer atau penyetoran ke bank.

Dengan mekanisme ini, perusahaan dapat menggunakan lebih dari satu format printout pembayaran tanpa perlu mengubah report secara manual setiap kali menggunakan rekening bank yang berbeda.

## Report Journal Harian

Laporan Jurnal Harian menampilkan seluruh jurnal yang terbentuk pada periode tertentu berdasarkan **Accounting Date**. Gunakan laporan ini untuk melihat seluruh transaksi yang telah diposting ke General Ledger beserta akun debit dan kredit yang terpengaruh.

### Tujuan Report Journal Harian

- Menampilkan seluruh jurnal yang telah diposting pada periode tertentu.
- Memastikan setiap transaksi telah menghasilkan jurnal sesuai konfigurasi sistem.
- Melakukan verifikasi keseimbangan nilai debit dan kredit.
- Mendukung proses rekonsiliasi sebelum _closing_ periode.
### Langkah Proses Report Journal Harian

1. Buka menu **SIS Export Journal Harian**.
2. Input parameter berikut:
- Account date
- Transaction date

![parameter](../par_harian.png "Parameter Journal Harian") {#Figure183}

3. Klik start

![jurnal](../ayat_sil.png "Report Jurnal Harian) {#Figure184}

Report yang dihasilkan dalam format **Excel** dengan kolom-kolom berikut:

- **Company** — Tenant.
- **Document Number** — Nomor dokumen.
- **Date Acct** — Tanggal transaksi.
- **Acc Value** — Kode akun.
- **Acc Name** — Nama akun.
- **DValue** — Nilai debit.
- **CValue** — Nilai kredit.
- **PcsPrice** — Harga per satuan.
- **Qty** — Quantity.
- **Balance** — Saldo.
- **Artikel** — Kode produk.
- **Nama Barang** — Nama produk.
- **Cost Center** — Value cost center.
- **Nama Cost Center** — Nama cost center.
- **BPartner** — Value Business Partner.
- **Nama BPartner** — Nama Business Partner.

Setiap transaksi ditampilkan sesuai urutan tanggal posting sehingga memudahkan proses penelusuran jurnal.
## Laporan Kartu Hutang PPG

Laporan Kartu Hutang menyajikan rincian transaksi hutang kepada vendor (Business Partner) selama periode tertentu. Gunakan laporan ini untuk menampilkan setiap transaksi yang membentuk hutang beserta nilai tagihan, komponen pajak, dan nilai pembayaran terkait.
### Tujuan

- Menampilkan rincian transaksi hutang kepada setiap vendor.
- Memverifikasi nilai tagihan sebelum dilakukan pembayaran.
- Menampilkan komponen pajak dan biaya yang membentuk nilai hutang.
- Mendukung proses rekonsiliasi transaksi hutang dengan dokumen sumber.
- Menjadi dokumen pendukung dalam proses audit dan pemeriksaan transaksi.
### Langkah Proses Laporan Kartu Hutang

1. Buka menu **SIS Print Kartu Hutang**.
2. Input parameter berikut:
- Business Partner
- Transaction date
- Organization
- Process Detail Report — Opsional, pilih _Print Kartu Hutang_.

![parameter](../parameter_kartu_hutang.png "Parameter Laporan Kartu Hutang") {#Figure184}

3. Klik start

![report](../kartu_hutang.png "Laporan Kartu Hutang") {#Figure185}

Laporan Kartu Hutang menampilkan informasi transaksi secara rinci, antara lain:

- Nomor Dokumen
- Tanggal Dokumen
- Business Partner
- Deskripsi Tagihan
- DPP (Dasar Pengenaan Pajak)
- PPN
- PPh
- Biaya Administrasi _(jika ada)_
- Nilai Invoice
- Nilai Pembayaran
- Periode

Jika transaksi memiliki komponen pajak atau biaya administrasi, seluruh nilai tersebut ditampilkan pada laporan sehingga user dapat mengetahui komposisi nilai hutang dari setiap transaksi. Seluruh data ditampilkan berdasarkan transaksi yang telah berstatus **Posted**.
## Report BPB FG Toko

Report BPB FG Toko adalah report untuk movement artikel yang memiliki **Bill of Material (BoM)** ke outlet atau toko. Artikel yang dipindahkan merupakan **Finished Goods (FG)** atau **Semi Finished Goods (SFG)**. Namun, quantity yang berkurang pada movement ini bukan artikel FG atau SFG-nya, melainkan **bahan baku atau komponen** yang terdapat di Bill of Material artikel tersebut.
### Langkah Akses Report BPB FG Toko

1. Buka menu **Inventory Move**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Dokumen Movement**.
4. Klik **BPB FG Toko**.
5. Klik **OK**.

Berikut contoh Report BPB FG pada Toko atau Outlet:

![report bpb fg](../bpb_fg.png "Report BPB FG ke Toko atau Outlet") {#Figure201}

## Kartu Hutang SCI

Laporan Kartu Hutang adalah laporan kontrol untuk memantau posisi kewajiban perusahaan kepada vendor. Laporan ini menampilkan transaksi pembentuk hutang, pembayaran atau alokasi yang telah dilakukan, serta saldo hutang yang masih _outstanding_. Dengan mengacu pada tanggal jatuh tempo, laporan ini membantu Finance mengidentifikasi hutang yang akan jatuh tempo maupun yang telah _overdue_, sehingga dapat menentukan prioritas pembayaran.
### Langkah Akses Laporan Kartu Hutang SCI

1. Buka menu **SIS Kartu Hutang**.
2. Tentukan **Organisasi**.
3. Tentukan **Business Partner** yang akan dicek.

![parameter](../param_hutang_sci.png "Parameter"){#Figure216}

4. Klik **Start**.


![print](../kartu_hutang_sci_fix.png "Report Kartu Hutang") {#Figure217}

Laporan Kartu Hutang menampilkan informasi transaksi secara rinci, antara lain:

- **Business Partner** — Menampilkan vendor yang memiliki transaksi hutang.
- **Document Date / Invoice Date** — Menampilkan tanggal transaksi atau tanggal invoice.
- **Aging** — Menampilkan periode jatuh tempo pembayaran. Aging dihitung berdasarkan **Payment Term** yang digunakan pada Business Partner ditambah tanggal invoice.
- **Invoice Amount** — Menampilkan nilai awal invoice.
- **Payment** — Menampilkan pembayaran yang telah mengurangi hutang.
- **Days Due** — Menampilkan jumlah hari keterlambatan atau sisa hari menuju jatuh tempo.

## Report Kontra Bon

**Report Kontra Bon** digunakan untuk menampilkan informasi tagihan vendor yang telah tercatat dalam sistem dan dapat digunakan sebagai dasar proses pengecekan serta administrasi pembayaran kepada vendor.
### Langkah Akses Report Printout Kontra Bon

1. Buka menu **SIS Kontra Bon**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Kontra Bon**.
4. Klik **OK**.

Berikut contoh Report Printout Kontra Bon:

![kontra bon](../kontra_bon.png "Printout Kontra Bon") {#Figure220}

## Printout Payment

Report Payment digunakan untuk menampilkan dan memantau transaksi pembayaran dan penerimaan yang diproses melalui menu **Payment and Receipt**. Gunakan report ini untuk mengecek detail transaksi, Business Partner, rekening yang digunakan, nominal pembayaran, dan alokasi terhadap invoice. Data report juga dapat digunakan sebagai dasar rekonsiliasi dengan **Bank/Cash Statement** dan pengecekan transaksi payment yang belum dialokasikan.
### Langkah Akses Printout Payment

1. Buka menu **Payment and Receipt**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Document Payment**.
4. Klik **Pembayaran ke Vendor**
5. Klik **OK**.

Berikut contoh Report Printout Payment:

![payment](../payment_vendor.png "Printout Payment") {#Figure221}

## Laporan Outstanding Invoice Supplier SCI

Langkah Akses Report Outstanding Invoice:

1. Buka menu **SIS Kontra Bon**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Report Outstanding Invoice Supplier**.
4. Klik **OK**.

Berikut contoh Report Outstanding Invoice:

![ots](../lap_ots_inv.png "Laporan Outstanding Invoice") {#Figure255}

## Export Outstanding Movement

Langkah Akses Export Outstanding Movement:

1. Buka menu **SIS Export Outstanding Movement**.
2. Tentukan **Movement Date**.
3. Tentukan field-field filter yang dibutuhkan. Seluruh field bersifat opsional — gunakan filter sesuai kebutuhan
4. Klik **OK**.

Berikut contoh report export outstanding movement:

![move window](../ots_move.png "Export Outstanding Movement") {#Figure274}

## Export Summary Movement

Langkah Akses Export summary movement:

1. Buka menu **SIS Export Summary Movement**.
2. Tentukan field-field filter yang dibutuhkan. Field bersifat opsional — gunakan filter sesuai kebutuhan

![move](../parameter_sum_move.png "Parameter SIS Export Summary Movement") {#Figure411}

3. Klik **OK**.

Berikut contoh report export summary movement:

![summary](../summary_mov.png "Report Summary Movement") {#Figure277}

## Laporan Listing Perubahan ICPL

Langkah Akses Laporan Listing Perubahan ICPL:

1. Buka menu **SIS Report Product ICPL Impact**.
2. Tentukan **Price List**.
3. Klik **OK**.

Berikut contoh report listing product yang terdapat perubahan ICPL:

![icpl](../list_icpl_update.png "Report Listing Perubahan ICPL") {#Figure278}

## Laporan Export Purchase Order

Langkah Akses Laporan Export Purchase Order:

1. Buka menu **SIS Export PO**.
2. Tentukan **Date Ordered**.
3. Input **parameter** yang tersedia sesuai kebutuhan.
4. Klik **OK**.

Berikut contoh export purchase order:

![export po](../po_non_price.png "Laporan Export PO") {#Figure290}

## Laporan Export Purchase Order Price

Langkah Akses Laporan Export Purchase Order Price:

1. Buka menu **SIS Export PO Price**.
2. Tentukan **Date Ordered**.
3. Input **parameter** yang tersedia sesuai kebutuhan.
4. Klik **OK**.

Berikut contoh export purchase order price:

![export po](../po_price.png "Laporan Export PO Price") {#Figure427}

## Laporan Harga Jual Artikel Per ICPL

Langkah Akses Laporan Harga Jual Artikel Per ICPL:

1. Buka menu **SIS Report Harga Jual Artikel Per ICPL**.
2. Tentukan **ICPL** yang akan diproses.
3. Tentukan **Valid From** dari ICPL yang akan diproses.

![report](../parameter_icpl.png "Parameter ICPL") {#Figure291}

4. Klik **OK**.

Berikut contoh report harga jual artikel per ICPL:

![report](../harga_jual_icpl.png "Report Harga Jual Artikel per ICPL") {#Figure292}

## Report PO Project

Langkah Akses Report Project yang mencakup PO Besar dan PO Kecil:

1. Buka menu **Project**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Printout PO Project**.
4. Klik **OK**.

Berikut contoh Report Project:

![po project](../po_project.png "Report PO Project") {#Figure305}

## Report Cost History

Report Cost History digunakan untuk menampilkan histori perubahan biaya seluruh product dalam periode tertentu, sehingga user dapat memantau, menganalisis, dan memvalidasi nilai cost product yang terbentuk.

Ikuti langkah berikut untuk mengakses Report Cost History:

1. Buka menu **SIS Report Cost History**.
2. Tentukan **Product Category** atau **Product** yang akan dicek.
3. Tentukan **tanggal update**.
4. Tentukan **Cost Element**.
5. Klik **OK**.

Berikut contoh Report Cost History:

![cost](../cost_history.png "Report Cost History"){#Figure311}

## Report Rekap Pembayaran Vendor CMT

Langkah Akses Report Rekap Pembayaran Vendor CMT:

1. Buka menu **SIS Report Rekap Pembayaran Vendor CMT**.
2. Tentukan **document date**.
3. Tentukan **Business Partner**.
4. Tentukan **Production Order Planning**.
5. Tentukan **Warehouse Production**.
6. Klik **OK**.

Berikut contoh Report Rekap Pembayaran Vendor CMT:

![cmt](../rekap_pay_cmt.png "Report Rekap Pembayaran CMT") {#Figure313}

## Report Waste

**Report Waste** digunakan untuk menampilkan informasi rekapitulasi transaksi waste berdasarkan kebutuhan analisis. Report Waste terdiri dari tiga jenis report, yaitu:
### Report Rekap Waste per Outlet

Report **Rekap Waste per Outlet** digunakan untuk menampilkan informasi rekapitulasi waste berdasarkan outlet pada periode tertentu. Langkah Akses Report Rekap Waste per Outlet:

1. Buka menu **SIS Report Rekap Waste per Outlet**.
2. Tentukan **warehouse**.
3. Tentukan **Subbrand**.
4. Tentukan **Period**.
5. Klik **OK**.

Sistem akan menampilkan data rekapitulasi waste berdasarkan outlet sesuai dengan parameter yang telah ditentukan.

![waste](../waste_out.png "Report Waste Per Outlet") {#Figure316}
### Report Rekap Waste per Reason

Report **Rekap Waste per Reason** digunakan untuk menampilkan informasi rekapitulasi waste berdasarkan **reason** atau alasan terjadinya waste pada periode tertentu. Langkah Akses Report Rekap Waste per Reason:

1. Buka menu **SIS Report Rekap Waste per Reason**.
2. Tentukan **warehouse**.
3. Tentukan **Subbrand**.
4. Tentukan **Total Period**.
5. Tentukan reason type
6. Klik **OK**.

Sistem akan menampilkan data rekapitulasi waste berdasarkan reason sesuai dengan parameter yang telah ditentukan.

![waste](../waste_re.png "Report Waste Per Reason") {#Figure317}
### Report Rekap Waste per Outlet MIC

Report **Rekap Waste per Outlet MIC** digunakan untuk menampilkan informasi rekapitulasi waste berdasarkan outlet MIC dan guidance waste/reject pada periode tertentu. Langkah Akses Report Rekap Waste per Outlet MIC:

1. Buka menu **SIS Report Rekap Waste per Outlet MIC**.
2. Tentukan **warehouse**.
3. Tentukan **SIS Guidance Waste/Reject**.
4. Tentukan **Period**.
5. Klik **OK**.

Sistem akan menampilkan data rekapitulasi waste berdasarkan outlet MIC sesuai dengan parameter yang telah ditentukan.

![waste](../waste_mic.png "Report Waste Per Outlet MIC") {#Figure318}

## Report Bank Statement Detail

Ikuti langkah berikut untuk mengakses Laporan Bank Statement Detail:

1. Buka menu **SIS Bank Statement Detail**.
2. Tentukan **Bank** atau **Bank Account** yang akan dicek.
3. Tentukan **Statement Date**.
4. Klik **OK**.

Berikut contoh Laporan Bank Statement Detail:

![bs](../bs_detail.png "Report Bank Statement Detail") {#Figure332}

## Report View Penyelesaian Invoice

Ikuti langkah berikut untuk mengakses View Penyelesaian Invoice:

1. Buka menu **View Penyelesaian Invoice**.
2. Tentukan **Invoice** yang akan dicek.
3. Tentukan **Organisasi**.
4. Klik **OK**.

Berikut contoh Laporan Penyelesaian Invoice:

![invoice](../view_penyelesaian_inv.png "Report View Penyelesaian Invoice") {#Figure336}

## Laporan Listing Invoice

Ikuti langkah berikut untuk mengakses Laporan Listing Invoice:

1. Buka menu **Laporan Listing Invoice**.
2. Tentukan **sumber transaksi** yang akan dicek: **Bank Statement** atau **Payment and Receipt**.
3. Klik **OK**.

Berikut contoh Laporan Listing Invoice:

![listing](../listing_invoice.png "Laporan Listing Invoice") {#Figure415}

## Report Monitoring Production

Report Monitoring Production digunakan untuk memantau progress produksi yang sedang berjalan — termasuk informasi tahap produksi yang sudah dicapai, quantity, dokumen Inventory Move, dan tanggal produksi.

Ikuti langkah berikut untuk mengakses Report Monitoring Production:

1. Buka menu **SIS Report Monitoring Production**.
2. Tentukan **Document Date**.
3. Klik **OK**.

Berikut contoh Laporan Monitoring Production:

![prod](../mon_prod.png "Report Monitoring Production") {#Figure337}

## Laporan Kapasitas per Locator

Ikuti langkah berikut untuk mengakses Report Kapasitas per Locator:

1. Buka menu **SIS Report Capacity Locator**.
2. Tentukan **Locator**.
3. Tentukan **Sales Region** — Opsional.
4. Tentukan **SIS Subbrand** — Opsional.
5. Tentukan **Warehouse Type** — Bazar, Konter atau Showroom.
6. Klik **OK**.

Berikut contoh Laporan Kapasitas per Locator:

![kapasitas](../kap_loc.png "Report Kapasitas per Locator") {#Figure340}

## Report Print Out Ekspedisi

Ikuti langkah berikut untuk mengakses Print Out Ekspedisi:

1. Buka menu **SIS Expedition**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document Expedition**.
4. Pada Process Detail Report, pilih **Faktur Ekspedisi** 
5. Klik **OK**.

Berikut contoh Print Out Ekspedisi:

![eks](../print_eks.png "Report Print Out Ekspedisi") {#Figure341}

## Report Export Currenct Stock Qty On Hand

Ikuti langkah berikut untuk mengakses Report Export Currenct Stock Qty On Hand:

1. Buka menu **SIS Report Export Currenct Qty Stock On Hand**.
2. Tentukan **Locator**.
3. Tentukan **Product** — Opsional.
4. Klik **OK**.

Berikut contoh Report Export Currenct Stock Qty On Hand:

![on hand](../stock_oh.png "Report Current Stock Qty On Hand") {#Figure342}

## Print Out Stock Opname

Ikuti langkah berikut untuk mengakses Report Print Out Stock Opname:

1. Buka menu **Physical Inventory**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document Physical Inventory**.
4. Pada Process Detail Report, pilih **Rekap Opname** 
5. Klik **OK**.

Berikut contoh Print Out Stock Opname:

![so](../rekap_opname.png "Print Out Stock Opname") {#Figure365}

## Print Out RDO

Ikuti langkah berikut untuk mengakses Report Print Out RDO:

1. Buka menu **SIS RDO**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document RDO**.
4. Pada Process Detail Report, pilih **Request Distribution Order FG SCI atau Request Distribution Order FG PPG** 
5. Klik **OK**.

Berikut contoh Print Out RDO:

**Request Distribution Order FG SCI**

![rdo](../rdo_sci.png "Print Out RDO") {#Figure366}

**Request Distribution Order FG PPG**

![rdo](../rdo_ppg.png "Print Out RDO") {#Figure367}

## Report Listing Asset Depreciation

Ikuti langkah berikut untuk mengakses Report Listing Asset Depreciation:

1. Buka menu **SIS Report Listing Asset Depreciation**.
2. Tentukan **Organisasi**.
3. Tentukan **Periode**.
4. Tentukan **Warehouse** — Opsional
5. Centang Show All Data
6. Klik **OK**.

Berikut contoh Report Listing Asset Depreciation:

![list](../listing_aset_depre.png "Listing Asset Depreciation") {#Figure367}

## Print Out Sales Order PPG

Ikuti langkah berikut untuk mengakses Report Print Out Sales Order:

1. Buka menu **Sales Order**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document SO**.
4. Pada Process Detail Report, pilih **Faktur Penjualan** 
5. Klik **OK**.

Berikut contoh Print Out Sales Order PPG:

![so](../so_ppg.png "Print Out Sales Order") {#Figure374}

## Print Out Sales Order SCI

Ikuti langkah berikut untuk mengakses Report Print Out Sales Order SCI:

1. Buka menu **Sales Order**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document SO**.
4. Pada Process Detail Report, pilih **Faktur Putus FG** 
5. Klik **OK**.

Berikut contoh Print Out Sales Order SCI:

![so](../so_sci.png "Print Out Sales Order SCI") {#Figure389}

## Print Out MOWO (POP)

Ikuti langkah berikut untuk mengakses Print Out MOWO (POP):

1. Buka menu **Production Order Planning**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document POP**.
4. Pada Process Detail Report, pilih **POP Sheet** 
5. Klik **OK**.

Berikut contoh Print Out MOWO (POP):

![pop](../print_pop_up.png "Print Out POP") {#Figure391}

## Print Out Bank Statement

Ikuti langkah berikut untuk mengakses Print Out Bank Statement:

1. Buka menu **Bank/Cash Statement**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Bank Statement**.
4. Pada Process Detail Report, pilih **Bank Masuk** atau  **Bank Keluar**
5. Klik **OK**.

Berikut contoh Print Out Bank Statement:

![bank](../print_bank_masuk.png "Print Out Bank Masuk") {#Figure392}

![bank](../print_bank_keluar.png "Print Out Bank Keluar") {#Figure393}

## Report Pengajuan Pembayaran ke Vendor

Ikuti langkah berikut untuk mengakses Report Pengajuan Pembayaran ke Vendor:

1. Buka menu **Payment and Receipt**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Document Payment**.
4. Klik **Pengajuan Pembayaran DPP**
5. Klik **OK**.

Berikut contoh Report Pengajuan Pembayaran ke Vendor:

![payment](../pembayaran_vendor_dpp.png "Pengajuan Pembayaran ke Vendor") {#Figure394}

## Export View Routing POP Line

Ikuti langkah berikut untuk mengakses Report View Routing POP Line:

1. Buka menu **Production Order Planning**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Export View Routing di POP Line**.
4. Klik **OK**.

Berikut contoh Report View Routing POP Line:

![view routing](../routing_export.png "Report View Routing di POP Line") {#Figure395}


## Report Rekapitulasi Asset

Ikuti langkah berikut untuk mengakses Report Rekapitulasi Asset:

1. Buka menu **SIS Report Rekapitulasi Asset**.
2. Tentukan **Organisasi**.
3. Tentukan field-field filter yang dibutuhkan. Seluruh field bersifat opsional — gunakan filter sesuai kebutuhan.

![rekap aset](../param_rekap_aset.png "Parameter Report Rekapitulasi Asset") {#Figure396}

4. Klik **OK**.

Berikut contoh Report Rekapitulasi Asset:

![rekap aset](../rekap_aset.png "Report Rekapitulasi Asset") {#Figure397}

## Report Detail Penyusutan Asset

Ikuti langkah berikut untuk mengakses Report Detail Penyusutan Asset:

1. Buka menu **SIS Report Detail Penyusutan Asset**.
2. Tentukan **Organisasi**.
3. Tentukan field-field filter yang dibutuhkan. Seluruh field bersifat opsional — gunakan filter sesuai kebutuhan.

![detail aset](../param_penyusutan.png "Parameter Report Detail Penyusutan Asset") {#Figure402}

4. Klik **OK**.

Berikut contoh Report Detail Penyusutan Asset:

![detail aset](../detail_penyusutan_aset.png "Report Detail Penyusutan Asset") {#Figure403}

## Print Out RMA Vendor

Ikuti langkah berikut untuk mengakses Print Out RMA Vendor:

1. Buka menu **Vendor RMA**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document RMA**.
4. Pilih **Vendor RMA PPG atau SCI**.
5. Klik **OK**.

Berikut contoh Print Out RMA Vendor PPG:

![rma](../RMA_PPG.png "Print Out RMA Vendor PPG") {#Figure407}


Berikut contoh Print Out RMA Vendor SCI:

![rma](../print_vendor_rma_sci.png "Print Out RMA Vendor SCI") {#Figure408}

## Report Payment Detail

Ikuti langkah berikut untuk mengakses Report Payment Detail:

1. Buka menu **Payment Details**.
2. Tentukan field-field filter yang dibutuhkan. Field bersifat opsional — gunakan filter sesuai kebutuhan.
3. Klik **OK**.

Berikut contoh Report Payment Details:

![PAY](../payment_detail.png "Report Payment Details") {#Figure409}

## Report Pembelian Bahan PPG

Report Pembelian Bahan PPG tersedia dalam dua format, yaitu **PDF** dan **Excel**. Kedua report diakses melalui menu yang berbeda.

### Report Pembelian Bahan PPG (PDF)

Ikuti langkah berikut untuk mengakses Report Pembelian Bahan PPG:

1. Buka menu **SIS Print Report Pembelian Bahan PPG**.
2. Tentukan **Date Ordered** dan **Business Partner**.
3. Klik **OK**.

Berikut contoh Report Pembelian Bahan PPG:

![pembelian](../pembelian_bahan_ppg.png "Report Report Pembelian Bahan PPG") {#Figure410}
### Report Pembelian Bahan PPG (Excel)

Ikuti langkah berikut untuk mengakses Report Excel Pembelian Bahan PPG:

1. Buka menu **SIS Print Report Excel Pembelian Bahan PPG**.
2. Tentukan **Date Ordered** dan **Business Partner**.
3. Klik **OK**.

Berikut contoh Report Excel Pembelian Bahan PPG:

![pembelian](../excel_pembelian_bahan_ppg.png "Report Report Pembelian Bahan PPG (Excel)") {#Figure411}
## Report Pembelian Bahan SCI

Ikuti langkah berikut untuk mengakses Report Pembelian Bahan SCI:

1. Buka menu **SIS Print Report Pembelian Bahan SCI**.
2. Tentukan **filter** yang dibutuhkan. Gunakan filter sesuai kebutuhan.
3. Klik **OK**.

Berikut contoh Report Pembelian Bahan SCI:

![order](../pembelian_bahan_sci.png "Report Pembelian Bahan SCI") {#Figure412}

## Report Kontra Bon

Ikuti langkah berikut untuk mengakses Report Kontra Bon:

1. Buka menu **SIS Report Kontra Bon**.
2. Tentukan **Document Date**.
3. Tentukan **Business Partner**.
4. Tentukan **Document Status**.
5. Klik **OK**.

Berikut contoh Report Kontra Bon:

![kontra](../report_kontra_bon.png "Report Kontra Bon") {#Figure413}

## Print Out Pembayaran Dari Buyer (Cash)

Ikuti langkah berikut untuk mengakses Printout Pembayaran dari Buyer (Cash):

1. Buka menu **Payment and Receipt**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Document Payment**.
4. Klik **Pembayaran dari Buyer Cash**
5. Klik **OK**.

Berikut contoh Printout Pembayaran dari Buyer (Cash):

![pay](../pembayaran_dari_buyer.png "Printout Pembayaran dari Buyer Cash") {#Figure414}

## Print Out Kas Keluar

Ikuti langkah berikut untuk mengakses Printout Kas Keluar:

1. Buka menu **Bank/Cash Statement**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Bank Statement**.
4. Pada Process Detail Report, pilih **Cash Keluar**.
5. Klik **OK**.

Berikut contoh Printout Kas Keluar:

![bs](../kas_keluar.png "Printout Kas Keluar") {#Figure415}

## Print Out HPP (Harga Pokok Penjualan)

Ikuti langkah berikut untuk mengakses Printout HPP:

1. Buka menu **Production Order Planning**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document POP**.
4. Pilih **POP HPP**.
5. Klik **OK**.

Berikut contoh Printout HPP:

![hpp](../hpp_pop.png "Printout HPP") {#Figure416}

## Print Out Return to Vendor

Ikuti langkah berikut untuk mengakses Printout Return to Vendor:

1. Buka menu **Return to Vendor**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document Return Vendor**.
4. Pilih **Retur Vendor**.
5. Klik **OK**.

Berikut contoh Printout Retur Vendor:

![hpp](../rtv_vendor.png "Printout Return to Vendor") {#Figure417}

## Laporan Harga Vendor Termurah (6) Bulan

Ikuti langkah berikut untuk mengakses Laporan Harga Vendor Termurah:

1. Buka menu **SIS Harga Vendor Termurah**.
2. Tentukan **Artikel/Product** yang akan dicek.
3. Tentukan **Supplier/Business Partner**.
4. Tentukan **periode listing harga** yang akan dicek dalam format **bulan (Month)**.
5. Klik **OK**.

Berikut contoh Laporan Harga Vendor Termurah:

![harga](../harga_termurah.png "Laporan Harga Vendor Termurah") {#Figure418}

## Export Print Journal Status

Ikuti langkah berikut untuk mengakses Export Print Journal Status:

1. Buka menu **SIS Export Print Journal Status**.
2. Tentukan **Periode** yang akan dicek.
3. Tentukan **Status Jurnal** yang akan dicek.
4. Klik **OK**.

Berikut contoh Export Print Journal Status:

![jurnal](../print_jurnal.png "Export Print Journal Status") {#Figure419}

## Export Transaksi Bank Detail

Ikuti langkah berikut untuk mengakses Export Transaksi Bank Detail:

1. Buka menu **SIS Export Export Transaksi Bank Detail**.
2. Tentukan **Accounting Date**.
3. Tentukan **Bank**.
4. Tentukan **Bank Account** yang akan dicek.
5. Klik **OK**.

Berikut contoh Export Transaksi Bank Detail:

![jurnal](../trx_bank_detail.png "Export Transaksi Bank Detail") {#Figure420}

## Print Out DP Vendor Cash

Ikuti langkah berikut untuk mengakses Print Out DP  Vendor Cash:

1. Buka menu **Payment and Receipt**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Document Payment**.
4. Klik **DP Vendor Cash**
5. Klik **OK**.

Berikut contoh Print Out DP  Vendor Cash:

![dp](../dp_cash.png "Print Out DP Vendor Cash") {#Figure421}
## Print Out DP Vendor Valas BG

Ikuti langkah berikut untuk mengakses Print Out DP Vendor Valas BG:

1. Buka menu **Payment and Receipt**.
2. Klik tombol **Setting (⚙)**.
3. Klik **Print Document Payment**.
4. Klik **DP Vendor Valas (BG)**
5. Klik **OK**.

Berikut contoh Print Out DP Vendor Valas BG:

![dp](../dp_valas_bg.png "Print Out DP Vendor Valas (BG)") {#Figure422}

## Laporan Summary Penjualan Aktual Per Toko / Area

Ikuti langkah berikut untuk mengakses Laporan Summary Penjualan Aktual Per Toko / Area:

1. Buka menu **SIS Report Summary Penjualan Aktual Per Toko / Area**.
2. Tentukan **Order Date**.
3. Tentukan **Showroom/Warehouse**.
4. Tentukan field-field lain sesuai kebutuhan.
5. Klik **OK**.

Berikut contoh Laporan Summary Penjualan Aktual Per Toko / Area:

![penjualan](../summary_penjualan.png "Laporan Summary Penjualan Aktual Per Toko / Area") {#Figure423}

## Report Jobs POS Activities

Report Jobs POS Activities digunakan untuk memantau dokumen **POS Order** yang belum terproses atau masih _pending_. Report ini dirangkum (_summary_) berdasarkan **warehouse**, sehingga user dapat mengetahui jumlah dokumen pending beserta warehouse asalnya. Ikuti langkah berikut untuk mengakses Report Jobs POS Activities:

1. Buka menu **SIS Report Jobs POS Activities**.
2. Klik **OK**.

Berikut contoh Report Jobs POS Activities:

![pos](../job_pos.png "Report Jobs POS Activities") {#Figure423}

## Report Tanda Terima & Giro

Ikuti langkah berikut untuk mengakses Report Tanda Terima & Giro:

1. Buka menu **SIS Export Tanda Terima & Giro**.
2. Tentukan **Transaction Date**.
3. Tentukan **Business Partner**.
4. Tentukan **Bank**.
5. Klik **OK**.

Berikut contoh Report Tanda Terima & Giro:

![giro](../tanda_terima.png "Report Tanda Terima dan Giro") {#Figure424}

## Report Cross Check Selisih Rekening Koran

Ikuti langkah berikut untuk mengakses Report Cross Check Selisih Rekening Koran:

1. Buka menu **SIS Report Cross Check Selisih Rekening Koran**.
2. Tentukan **Period**.
3. Tentukan **Organization**.
4. Tentukan **Account Element** dan **Account Element 2**.
5. Klik **OK**.

Berikut contoh Report Cross Check Selisih Rekening Koran:

![rek](../selisih_rek_koran.png "Report Cross Check Selisih Rekening Koran") {#Figure425}

## Report Listing Return Toko

Ikuti langkah berikut untuk mengakses Report Listing Return Toko:

1. Buka menu **SIS Print Listing Retur Toko**.
2. Tentukan **Movement Date**.
3. Tentukan **Warehouse**.
4. Klik **OK**.

Berikut contoh Report Listing Return Toko:

![listing](../listing_retur_toko.png "Report Listing Return Toko") {#Figure426}

## Report Listing Penerimaan Toko Kecil

Ikuti langkah berikut untuk mengakses Report Listing Penerimaan Toko Kecil:

1. Buka menu **SIS Print Listing Penerimaan Toko Kecil**.
2. Tentukan **Movement Date**.
3. Tentukan **Warehouse**.
4. Klik **OK**.

Berikut contoh Report Listing Return Toko:

![listing](../listing_terima_toko.png "Report Listing Penerimaan Toko Kecil") {#Figure427}

## Laporan Export Summary RDO

Ikuti langkah berikut untuk mengakses Export Summary RDO:

1. Buka menu **SIS Export Summary RDO**.
2. Tentukan  field-field filter yang dibutuhkan. Seluruh field bersifat opsional — gunakan filter sesuai kebutuhan
3. Klik **OK**.

Berikut contoh Export Summary RDO:

![sum](../sum_rdo.png "Export Summary RDO") {#Figure428}

## Export Harga Jual Artikel Per ICPL

Langkah Akses Export Harga Jual Artikel Per ICPL:

1. Buka menu **SIS Export Harga Jual Artikel Per ICPL**.
2. Tentukan **ICPL** yang akan diproses.
3. Tentukan  field-field filter yang dibutuhkan. Seluruh field bersifat opsional — gunakan filter sesuai kebutuhan
4. Klik **OK**.

Berikut contoh Export Harga Jual Artikel Per ICPL:

![report](../export_hrg_artikel.png "Export Harga Jual Artikel per ICPL") {#Figure429}

## Export Product

Tools **Export Product** digunakan untuk mengunduh data **header product** dan **account** berdasarkan **Product Category**, **Sub Brand**, atau **MClass**. Dengan tools ini, user tidak perlu mengunduh product satu per satu karena seluruh data dapat diunduh sekaligus. Langkah Akses Export Product

1. Buka menu **SIS Export Product**.
2. Tentukan **Product Category** yang akan diproses.
3. Tentukan **Sub Brand** yang akan diproses _(opsional)_.
4. Tentukan **MClass** yang akan diproses _(opsional)_.
5. Klik **OK**.

Berikut contoh hasil Export Product:

![report](../export_product.png "Export Product") {#Figure430}

## Report Manufacturing Order

Langkah Akses Report Manufacturing Order:

1. Buka menu **SIS Manufacturing Order**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document MO**.
4. Klik **OK**.

Berikut contoh Report Manufacturing Order:

![report](../print_mo.png "Report Manufacturing Order") {#Figure431}

## Report Production

Langkah Akses Report Production:

1. Buka menu **Production (Single Product)**.
2. Klik tombol **Setting (⚙)**.
3. Klik **SIS Print Document Production**.
4. Klik **OK**.

Berikut contoh Report Production:

![report](../print_prod.png "Report Production") {#Figure432}
## Report Listing Production Outlet

Langkah Akses Report Listing Production Outlet:

1. Buka menu **SIS Report Listing Production Outlet**.
2. Tentukan **Movement Date**.
3. Tentukan **Warehouse**.
4. Tentukan **Locator**.
5. Tentukan **Document Type** yang akan diproses _(opsional)_.
6. Klik **OK**.

Berikut contoh Report Listing Production Outlet:

![report](../print_list_prod.png "Report Listing Production Outlet") {#Figure433}