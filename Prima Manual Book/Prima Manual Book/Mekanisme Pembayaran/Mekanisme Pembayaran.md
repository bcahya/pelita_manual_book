# Mekanisme Pembayaran

Setelah AP Invoice berstatus _Completed_, perusahaan dapat melakukan pembayaran kepada vendor melalui menu **Payment and Receipt**. Proses ini digunakan untuk menyelesaikan kewajiban perusahaan atas invoice yang telah diterbitkan.

iDempiere mendukung beberapa mekanisme pembayaran, antara lain:

- Pembayaran satu invoice
- Pembayaran multi invoice
- Pembayaran multi Business Partner (_Business Partner Pembayar_)
- Pembayaran menggunakan valuta asing (valas)
## Konfigurasi Document Type

### Document Type Payment dan Receipt Multi BP

- **Dicentang (Y)** — Pembayaran dan penerimaan dengan document type tersebut diizinkan untuk multi BP, artinya BP Payment dan Receipt dan BP Invoice dapat berbeda.
- **Tidak dicentang (N)** — Pembayaran hanya dapat dilakukan dengan BP yang sama dengan BP pada invoice. Jika BP di Payment and Receipt dan Invoice berbeda, sistem otomatis memblokir transaksi tersebut.

Sesuaikan konfigurasi ini dengan kebutuhan operasional perusahaan.
### Auto Generate Bank/Cash Statement

Konfigurasi ini memungkinkan sistem otomatis membuat **Bank Statement** setelah transaksi Payment berhasil di-complete.

- **Dicentang (Y)** — Saat Payment berstatus _Completed_, sistem otomatis membuat Bank Statement berdasarkan Payment tersebut.
- **Tidak dicentang (N)** — Saat Payment berstatus _Completed_, sistem tidak membuat Bank Statement secara otomatis. Bank Statement harus dibuat melalui proses **Bank/Cash Statement** secara manual.

![auto bs](../auto_bank_statement.png "Konfigurasi Auto Generate Bank Statement") {#Figure283}

Konfigurasi Auto Bank Statement bersifat **opsional**. Jika diaktifkan, Bank Statement terbentuk otomatis saat Payment selesai. Jika tidak diaktifkan, tidak ada otomasi generate Bank Statement dari Payment.

Untuk menentukan Document Type Bank Statement yang digunakan, lakukan langkah berikut:

1. Buka menu **Bank/Cash**.
2. Pilih **Bank/Cash** yang akan dikonfigurasi.
3. Buka tab **Account**.
4. Pada field **Document Type Bank Statement**, pilih Document Type untuk **Bank Masuk**. Sistem hanya menampilkan Document Type dengan flag **IsBankMasuk = Y**.
5. Pada field **Document Type Bank Statement Out**, pilih Document Type untuk **Bank Keluar**. Sistem hanya menampilkan Document Type dengan flag **IsBankMasuk = N**.

![bs](../doc_type_bs.png "Konfigurasi Document Type Bank/Cash Statement") {#Figure319}

6. Klik **Save**.

Setelah konfigurasi selesai, sistem akan menggunakan Document Type yang telah ditentukan pada **Bank/Cash Account** saat membuat Bank Statement secara otomatis dari transaksi Payment.

### Konfigurasi Bank Account Access

Perusahaan umumnya memiliki lebih dari satu bank untuk transaksi, dan satu bank dapat memiliki lebih dari satu Bank Account. Saat melakukan transaksi pembayaran, user dapat memfilter bank yang ditampilkan melalui konfigurasi **Bank Account Access**. Filter ini berbasis Bank Account, sehingga sistem otomatis menampilkan bank yang terkait dengan Bank Account yang dikonfigurasi.

Konfigurasi ini tersedia di Document Type AP Payment dan AR Receipt. Field Bank Account Access berfungsi membatasi Bank Account yang dapat diproses pada transaksi sesuai konfigurasi.
#### Langkah Konfigurasi di Document Type AP Payment

1. Buka menu **Document Type**.
2. Tentukan Document Type **AP Payment** yang akan dikonfigurasi.
3. Centang field **Bank Account Access**.

![bank](../bank_access.png "Konfigurasi Bank Account Access") {#Figure392}

4. Klik **Generate Bank Account Access**.
5. Pilih **Bank Account** yang akan diproses pada document type tersebut.
6. Klik **OK**.

Setelah dikonfigurasi, tab **Bank Account Access** menampilkan Bank Account yang telah dipilih. Bank yang muncul pada **Payment and Receipt** akan sesuai dengan konfigurasi tersebut. 

![bank](../bank_acc_access.png "Bank Account Access di Document Type") {#Figure393}

Langkah konfigurasi pada Document Type AR Receipt sama dengan langkah di atas.
## Pembayaran Multi BP (Business Partner)

Mekanisme **Multi Business Partner** digunakan ketika pembayaran dilakukan kepada Business Partner yang berbeda dengan vendor pada invoice. Kondisi ini umumnya diterapkan jika terdapat vendor induk, perusahaan afiliasi, atau pihak ketiga yang bertindak sebagai penerima pembayaran.

Untuk melakukan pembayaran Multi Business Partner, lakukan langkah-langkah berikut:

1. Buka menu **Payment and Receipt**.
2. Tentukan **Document Type**.
3. Pilih **Bank** yang digunakan untuk pembayaran.
4. Pilih **Bank Account** yang digunakan untuk pembayaran.
5. Tentukan **Transaction Date**.
6. Pilih **Business Partner** sebagai pihak yang melakukan atau menerima pembayaran.
7. Buka tab **Allocate**.
8. Input **invoice** yang akan dibayarkan — sistem hanya menampilkan invoice yang memiliki currency yang sama dengan Bank Account yang dipilih.

![invoice](../inv_info.png "Invoice Info") {#Figure413}

9. Klik **save**.
10. Klik **complete**.

>**Catatan:** Payment Date tidak boleh lebih awal dari Invoice Date. Jika Payment Date < Invoice Date, sistem otomatis memblokir transaksi dan menampilkan pesan bahwa Payment Date tidak boleh sebelum Invoice Date.

Setelah pembayaran diselesaikan, sistem membentuk **satu jurnal AP Payment** menggunakan **Business Partner** yang tercantum pada dokumen pembayaran.

![payment](../payment_multi_bp.png "Jurnal Payment Multi BP") {#Figure168}

Selanjutnya, pada proses **Payment Allocation**, sistem secara otomatis mengalokasikan pembayaran ke masing-masing invoice dan membentuk jurnal hutang usaha sesuai **vendor pada setiap invoice**. Dengan mekanisme ini, seluruh invoice tetap terlunasi berdasarkan vendor masing-masing meskipun pembayaran dilakukan melalui satu Business Partner.

![allocation](../allocat_multi_bp.png "Payment Allocation") {#Figure169}

Untuk pembayaran atas beberapa invoice, sistem mengkalkulasi total amount seluruh invoice yang ada di payment tersebut. Ketentuan yang sama berlaku untuk **AR Receipt** — total payment akan dikalkulasi secara otomatis.

![calculate](../calculate_inv.png "Kalkulasi Payment atas Beberapa Invoice") {#Figure187}

## AR Receipt Multi BP

Fitur **Payment Multi BP** juga berlaku pada transaksi **AR Receipt**. Jika flag **Payment Multi BP** dicentang, user dapat membuat Receipt dengan Business Partner yang berbeda dari Business Partner pada Invoice.

Ketika proses Allocation dilakukan, sistem akan mengalokasikan jurnal ke masing-masing Business Partner yang terkait, yaitu Business Partner pada Receipt dan Business Partner pada Invoice.

Mekanisme penggunaan Multi BP pada AR Receipt sama dengan Payment Multi BP. Perbedaannya hanya terletak pada pemilihan **Document Type** yang digunakan sesuai dengan jenis transaksi Receipt.
## Pembayaran DP (Down Payment)

**Down Payment (DP)** atau **Pre Payment** adalah pembayaran yang dilakukan kepada vendor sebelum barang atau jasa diterima maupun sebelum invoice vendor diterbitkan.

Di iDempiere, transaksi DP atau Pre Payment diproses melalui menu **Payment and Receipt** dengan mengacu pada **Purchase Order (PO)**. Nomor PO digunakan sebagai referensi untuk menjaga keterkaitan antara proses pembelian dan pembayaran sehingga seluruh transaksi dapat ditelusuri hingga proses penyelesaian invoice.

Selain dengan PO, iDempiere juga mendukung **Pre Payment tanpa PO** yang dikonfigurasi di level **Document Type**.
### Konfigurasi Document Type Pre Payment

Pada Document Type AP Payment, terdapat field **Pre Payment** dengan ketentuan berikut:

- **Dicentang (Y)** — Pre Payment dapat dilakukan tanpa Purchase Order.
- **Tidak dicentang (N)** — Pre Payment hanya dapat diproses jika sudah terdapat Purchase Order.

![dp](../Screenshot_2026-08-26_152920.png "Document Type Pre Payment tanpa PO") {Figure270}

Sesuaikan konfigurasi ini dengan kebutuhan operasional perusahaan.
### Langkah Pre Payment dengan PO

1. Buka menu **Payment and Receipt**.
2. Pilih **Bank** yang digunakan untuk pembayaran.
3. Tentukan **Bank Account** yang akan digunakan.
4. Tentukan **Document Type** yang akan digunakan.
5. Pilih **Business Partner** yang akan diproses.
6. Pada field **Order**, input nomor PO yang akan diproses.
7. Input payment amount
8. Klik **Complete** pada dokumen Payment and Receipt.

![dp](../pre_payment.png "Pre Payment") {#Figure188}

Saat nomor PO diinput, field **Prepayment** terisi otomatis. Berikut contoh jurnal transaksi pembayaran DP (_Pre Payment_):

![jurnal](../jurnal_dp.png "Jurnal Pre Payment") {#Figure189}

Konfigurasi akun yang digunakan dalam transaksi dapat disesuaikan dengan kebijakan tim Finance.
### Langkah Pre Payment tanpa PO

1. Buka menu **Payment and Receipt**.
2. Pilih **Bank** yang digunakan untuk pembayaran.
3. Tentukan **Bank Account** yang akan digunakan.
4. Tentukan **Document Type** yang akan digunakan.
5. Pilih **Business Partner** yang akan diproses.
6. Input **Payment Amount**.
7. Klik **Save**.

![save](../Screenshot_2026-08-26_153133.png "Pre Payment tanpa PO") {#Figure271}

8. Klik **Complete** pada dokumen Payment and Receipt.

Saat dokumen disimpan, field **Prepayment** terisi otomatis. Berikut contoh jurnal transaksi pembayaran DP (_Pre Payment_):

![jurnal](../Screenshot_2026-08-26_153407.png "Jurnal Pre Payment") {#Figure272}

### Pre Payment Multi Currency

Purchase Order valas (valuta asing) juga mendukung mekanisme **Down Payment (DP)**. DP dibayarkan perusahaan dalam mata uang **Rupiah**, sedangkan Purchase Order menggunakan mata uang **valas**. Karena perbedaan mata uang ini, terdapat penyesuaian saat melakukan Payment Allocation atas DP ke invoice PO valas.

#### Langkah DP atas PO Valas

1. Buka menu **Payment and Receipt**.
2. Pilih **Bank** yang digunakan untuk pembayaran.
3. Tentukan **Bank Account** yang akan digunakan.
4. Tentukan **Document Type** yang akan digunakan.
5. Pilih **Business Partner** yang akan diproses.
6. Input nomor dokumen Purchase Order pada field **Order**.
7. Input **Payment Amount**.
8. Klik **Save**.
9. Klik **Complete** pada dokumen Payment and Receipt.

Setelah DP diproses, lakukan rekonsiliasi melalui Bank Statement. Langkah lengkapnya dapat dilihat pada sub bab **Bank Statement atas Pre Payment**. Setelah Bank Statement diproses, lanjutkan ke Payment Allocation.

### Payment Allocation DP (Rupiah) dengan Invoice Valas

1. Buka menu **Payment Allocation**.
2. Tentukan **Business Partner**.
3. Centang field **Multi Currency**.
4. Tentukan **Payment** yang akan diproses. Sistem juga menampilkan informasi **BG Number** pada window tersebut sebagai referensi transaksi.
5. Tentukan **invoice** yang akan diproses atas payment tersebut.
6. Pada kolom **Applied Invoice**, input nilai sesuai nominal pada payment dengan **nilai minus**.
7. Klik **Process**.

Setelah diproses, sistem membuat dokumen **Allocation**, yang ditampilkan di bagian bawah menu sebelah kanan. Setelah Pre Payment dialokasikan ke invoice tertentu, tagihan pada invoice tersebut berkurang senilai Pre Payment. Saat dilakukan payment atas invoice tersebut, sisa tagihan sudah dikurangi oleh Pre Payment.
## Bank Statement atas Pre Payment

Setelah Pre Payment diproses, lakukan rekonsiliasi (Bank Statement) atas Pre Payment tersebut. Rekonsiliasi harus diproses terlebih dahulu karena syarat untuk melakukan Allocation adalah Pre Payment sudah ter-rekonsiliasi. Ikuti langkah berikut untuk melakukan rekonsiliasi manual:

1. Buka menu **Bank/Cash Statement**.
2. Tentukan **Bank Account**.
3. Tentukan **Document Type**.
4. Klik **Create Lines From**.
5. Tentukan **Pre Payment** yang akan diproses.
6. Klik **OK**.
7. Masuk ke **Statement Line**.
8. Validasi **Statement Line Date** dan **Statement Amount**.
9. Klik **Complete** pada dokumen.

Jika Document Type AP Pre Payment dikonfigurasi dengan **Auto Bank Statement**, Bank Statement otomatis ter-create saat Pre Payment di-complete, dan informasinya tampil di header **Payment and Receipt**. Dengan demikian, Bank Statement dapat langsung diproses. Setelah Bank Statement diproses, lanjutkan ke proses Allocation.

## Allocation atas Pre Payment

Lakukan Allocation untuk mengalokasikan Pre Payment ke invoice yang akan diproses. Ikuti langkah berikut:

1. Buka menu **Payment Allocation**.
2. Tentukan **Business Partner**.
3. Tentukan **Payment** yang akan diproses. Sistem juga akan menampilkan informasi **BG Number** pada window tersebut sebagai referensi transaksi.
4. Tentukan **invoice** yang akan diproses atas payment tersebut.
5. Pada kolom **Applied Invoice**, input nilai sesuai nominal pada payment.
6. Field **Trade Discount** tidak perlu diinput. Field ini bersifat _read-only_ dan terisi otomatis oleh sistem.

![allocation](../payment_allo.png "Payment Allocation") {#Figure406}

6. Klik **Process**.

![allocation](../allo_dp.png "Allocation Pre Payment") {#Figure407}

Setelah diproses, sistem membuat dokumen **Allocation**, yang ditampilkan di bagian bawah menu sebelah kanan. Setelah Pre Payment dialokasikan ke invoice tertentu, tagihan pada invoice tersebut berkurang senilai Pre Payment. Saat dilakukan payment atas invoice tersebut, sisa tagihan sudah dikurangi oleh Pre Payment.
## Pembayaran Valuta Asing (Valas)

Sebelum melakukan pembayaran menggunakan mata uang asing, perusahaan harus mengonfigurasi **Currency Rate** sebagai dasar konversi nilai transaksi ke mata uang dasar perusahaan. Sistem akan menggunakan konfigurasi tersebut untuk menentukan kurs yang berlaku pada saat pembayaran.

Lakukan konfigurasi **Currency Rate** sebagai berikut:

1. Buka menu **Currency Rate**.
2. Tentukan **Currency From** dan **Currency To**.
3. Pilih **Currency Type**.
4. Tentukan periode **Valid From** dan **Valid To**.
5. Isi **Multiply Rate** atau **Divide Rate** sesuai metode konversi yang digunakan. Hanya salah satu field yang perlu diisi.

![currency](../currency_rate.png "Currency Rate") {#Figure170}

6. Klik **save**.

Setelah konfigurasi selesai, lakukan pembayaran dengan langkah-langkah berikut:

1. Buka menu **Payment and Receipt**.
2. Tentukan **Document Type**.
3. Pilih **Bank** yang digunakan untuk pembayaran.
4. Pilih **Bank Account** yang digunakan.
5. Tentukan **Transaction Date**.
6. Pilih **Business Partner**.
7. Tentukan **Currency** yang digunakan untuk pembayaran.
8. Pilih **Currency Type** agar sistem mengambil nilai kurs sesuai konfigurasi **Currency Rate**.
9. Jika diperlukan, aktifkan **Override Currency Conversion Rate** untuk memasukkan nilai kurs secara manual. Fitur ini bersifat opsional dan akan mengesampingkan kurs yang diperoleh dari konfigurasi sistem.

![payment](../payment_valas_header.png "Header Payment") {#Figure171}

10. Buka tab **Allocate**.
11. Pilih invoice yang akan dibayarkan.
12. Klik **save**.
13. Klik **complete**. 

Pada saat pembayaran dialokasikan, sistem akan membentuk jurnal pembayaran sesuai nilai kurs yang digunakan. 

![payment](../payment_valas.png "Jurnal Payment Valas") {#Figure172}

Apabila terjadi selisih kurs antara saat pencatatan invoice dan saat pembayaran, sistem akan mencatat Realized Gain atau Realized Loss sesuai hasil konversi mata uang.

![allocat](../allocat_valas.png "Payment Allocation Valas") {#Figure173}

Konfigurasi akun untuk **Realized Gain/Loss** maupun **Unrealized Gain/Loss** dilakukan pada **Accounting Schema**. Seluruh akun yang digunakan dalam proses pembayaran dapat disesuaikan dengan kebijakan akuntansi masing-masing perusahaan.

## Tanggal Pencairan

**Tanggal Pencairan** pada Payment adalah tanggal yang menentukan kapan transaksi pembayaran dapat direlease atau dianggap siap untuk direalisasikan sesuai mekanisme pembayaran yang digunakan. Tanggal pencairan dapat dikonfigurasi di menu **Payment and Receipt**.

Release Date berbeda dengan **Payment Date**:

- **Tanggal Pencairan** — Tanggal ketika pembayaran dijadwalkan untuk dilepas atau diproses.
- **Payment Date** — Tanggal transaksi pembayaran dilakukan.
- **Posting Date/Accounting Date** — Tetap mengikuti tanggal akuntansi yang digunakan pada transaksi, bukan tanggal pencairan.

Tanggal pencairan bersifat _updatable_ — dapat diedit kapan pun, termasuk setelah dokumen Payment and Receipt di-complete. Berikut implementasi Tanggal Pencairan di menu Payment and Receipt:

![release date](../tanggal_cair.png "Tanggal Pencairan") {#Figure221}

# Bank/Cash Transfer

Fitur Bank/Cash Transfer digunakan untuk memindahkan dana antar rekening bank maupun kas di sistem. Proses ini hanya memindahkan saldo antar akun kas/bank milik perusahaan dan tidak melibatkan Business Partner maupun penyelesaian piutang atau utang.

Setiap transaksi Bank/Cash Transfer memperbarui saldo pada rekening asal dan rekening tujuan, serta menghasilkan jurnal akuntansi sesuai konfigurasi akun pada masing-masing Bank/Cash.
## Konfigurasi Bank/Cash Transfer

Sebelum melakukan bank/cash transfer, perlu dilakukan konfigurasi untuk **Business Partner** saat proses bank/cash transfer:

| Parameter              | Configured Value                                                   |
| ---------------------- | ------------------------------------------------------------------ |
| SIS_BANKTRANSFER_BP_ID | **C_BPartner_ID** yang akan digunakan sesuai kebijakan perusahaan. |

"System Configurator"{#Tabel16}

Nilai **C_BPartner_ID** yang diinput harus sesuai dengan data Business Partner yang terdaftar pada master Business Partner. Jika nilai yang diinput tidak valid atau tidak ditemukan pada master Business Partner, sistem akan menampilkan error ketika dokumen **Bank/Cash Transfer** diproses.

![error](../error_bt.png "Pesan Error Ketika C_BPartner_ID Tidak Sesuai") {#Figure390}

Oleh karena itu, sebelum melakukan transaksi, pastikan nilai C_BPartner_ID telah sesuai dan Business Partner yang dimaksud sudah tersedia pada master data.
## Konfigurasi Charge Bank/Cash Transfer

Transaksi Bank/Cash Transfer dapat memiliki konfigurasi **Charge** yang berbeda, yang akan berpengaruh pada jurnal ayat silang yang terbentuk. Konfigurasi Charge dilakukan di level **Document Type**.

Ikuti langkah berikut untuk mengkonfigurasi Charge pada Document Type:

1. Buka menu **Document Type**.
2. Tentukan Document Type dengan **Document Base Type Bank/Cash Transfer** yang akan dikonfigurasi.
3. Pada field **Charge Bank Transfer**, tentukan charge atas transaksi pada document type tersebut.

![charge](../charge_bc_tf.png "Konfigurasi Charge Bank/Cash Transfer") {#Figure306}

4. Klik **Save**.

Saat transaksi Bank atau Cash Transfer diproses, jurnal ayat silang yang terbentuk menggunakan charge yang telah dikonfigurasi. Ketentuan ini juga berlaku untuk transaksi **Petty Cash** dan **Kartu Fleet** — charge harus dikonfigurasi terlebih dahulu karena pengisian Petty Cash dan Kartu Fleet dilakukan melalui menu **Bank/Cash Transfer**.
## Langkah Proses Bank/Cash Transfer

1. Buka menu **Bank/Cash Transfer**.
2. Input field pada header:
- **Bank From** — Bank sumber dana.
- **From Bank Account** — Rekening bank sumber dana.
- **From Bank Currency** — Terisi otomatis mengikuti currency pada master Bank Account.
- **Amount** — Nominal yang akan dipindahkan berdasarkan currency.
- **Bank To** — Bank tujuan transfer.
- **To Bank Account** — Rekening bank tujuan transfer.
- **To Bank Currency** — Terisi otomatis mengikuti currency pada master Bank Account.
- **Currency Type** — Rate currency yang digunakan _(field muncul jika transfer lintas currency)_.
- **Override Currency Conversion Rate** — Menentukan kurs secara manual _(field muncul jika transfer lintas currency)_.
- **Rate** — Nilai kurs yang digunakan _(field muncul jika transfer lintas currency)_.
- **To Amount** — Nominal dana di rekening tujuan.

![header](../header_bankcash_tf.png "Header Bank/Cash Transfer") {#Figure179}

3. Tentukan **BG Number** – Opsional. Informasi BG Number yang diinput akan otomatis tersalin ke transaksi Payment and Receipt serta Bank Statement.
4. Klik **Complete** pada dokumen.

Saat dokumen Bank/Cash Transfer di-complete, sistem otomatis membuat dua dokumen dengan status _Complete_:

- **AP Payment** — Merepresentasikan dana keluar (pengurangan saldo) dari **Bank/Cash From**.
- **AR Receipt** — Merepresentasikan dana masuk (penambahan saldo) ke **Bank/Cash To**.

![apar](../ap-ar_bankcash_tf.png "AP Payment dan AR Receipt") {#Figure180}

Sistem membentuk kedua dokumen tersebut secara otomatis, sehingga user tidak perlu membuat AP Payment maupun AR Receipt secara manual.

Berikut jurnal yang terbentuk atas AP Payment dan AR Receipt untuk Bank/Cash Transfer:

![ap payment](../jurnal_ap_bank_tf.png "Jurnal AP Payment atas Bank/Cash Transfer") {#Figure181}

![ar|697](../jurnal_ar_bank_tf.png "Jurnal AR Receipt atas Bank/Cash Transfer") {#Figure182}

Atas AP Payment dan AR Receipt tersebut, sistem otomatis melakukan proses **matching** terhadap akun yang dikonfigurasi di **Charge**. Berikut proses matching atas akun tersebut di dokumen AP Payment dan AR Receipt:

![ap](../ap.png "AP Payment") {#Figure231}

![ar](../ar.png "AR Receipt") {#Figure232}

# Konfigurasi Matching Akun Ayat Silang

Proses matching di iDempiere dapat dilakukan secara **full** maupun **partial**. Untuk mengaktifkan fitur ini, lakukan konfigurasi berikut di sistem:

1. **SIS_MATCHING_PARTIAL_SEQUENCE_ID**

![konfig](../konfiq_partial.png "Konfigurasi Partial Matching") {#Figure200}

2. **SIS_MATCHING_SEQUENCE_ID**

![konfig](../konfig_full.png "Konfigurasi Matching") {#Figure201}

Setelah konfigurasi selesai, rekonsiliasi dapat dilakukan secara parsial atau sebagian. Field ini berfungsi sebagai penanda (_sequence/group ID_) untuk mengelompokkan transaksi matching parsial yang berasal dari proses yang sama.

## Payment dengan Organisasi Berbeda

Mekanisme ini digunakan ketika invoice tercatat pada satu organisasi, namun pembayaran dilakukan oleh organisasi lain.

Contoh:

- **Beard Papa** — Organisasi yang memiliki kewajiban kepada vendor, dengan nilai invoice sebesar Rp100.000.
- **Roti'O** — Organisasi yang melakukan pembayaran kepada vendor atas nama Beard Papa.

Dalam kondisi ini, kewajiban kepada vendor tetap berasal dari **Beard Papa**, sedangkan dana yang digunakan untuk pembayaran berasal dari **Roti'O**.
### Implementasi Payment dengan Organisasi Berbeda

- Invoice dibuat dengan organisasi **Beard Papa** sebesar Rp100.000.
- Pembayaran dilakukan oleh **Roti'O** menggunakan rekening Bank Roti'O.

Karena invoice berasal dari Beard Papa sedangkan pembayaran berasal dari Roti'O, transaksi ini harus memperhatikan pencatatan **antar-organisasi**.

Berikut contoh jurnal Invoice, Payment, dan Allocation yang terbentuk dengan organisasi yang berbeda:

Jurnal Invoice

![invoice](../Invoice_BP.png "Jurnal Invoice") {#Figure281}

Jurnal Payment

![payment](../payment_ro.png "Jurnal Payment") {#Figure282}

Jurnal Payment Allocation

![allocation](../allocat_ro.png "Jurnal Payment Allocation") {#Figure283}

Saat pembayaran dilakukan, invoice vendor pada **Beard Papa** dinyatakan lunas. Namun, **Beard Papa** masih memiliki kewajiban kepada **Roti'O** sebesar **Rp100.000**.

## Reverse Payment and Receipt

Proses **Reverse** pada Payment and Receipt digunakan untuk membalik transaksi yang sudah diproses. Sistem menyediakan dua metode reverse, yaitu **Reverse Correct** dan **Reverse Accrual**.

### Reverse Correct

**Reverse Correct** digunakan untuk membatalkan transaksi Payment atau Receipt dengan membuat transaksi pembalik yang mengoreksi transaksi awal.

Jurnal saat AP Payment Complete:

![pay](../pay_cor.png "Jurnal Payment Awal") {#Figure321}

Ketika user melakukan **Reverse Correct**, sistem membuat transaksi pembalik dengan jurnal:

![pay](../pay_cor2.png "Jurnal Payment Reverse") {#Figure322}

Dengan demikian, jurnal reverse akan mengembalikan saldo akun ke kondisi sebelum Payment diproses.

### Reverse Accrual

**Reverse Accrual** digunakan untuk membalik transaksi Payment atau Receipt melalui transaksi accrual. Sistem membuat transaksi pembalik berdasarkan transaksi awal sehingga nilai transaksi awal dapat dikoreksi.

Jurnal AP Payment awal:

![pay](../pay_acc.png "Jurnal Payment Awal") {#Figure323}

Saat dilakukan **Reverse Accrual**, sistem membuat jurnal pembalik:

![pay](../pay_acc2.png "Jurnal Payment Reverse") {#Figure324}

Jurnal tersebut membalik jurnal Payment sehingga transaksi awal tidak lagi memengaruhi saldo akun.

### Impact Bank Statement

Apabila Payment atau Receipt yang akan di-reverse sudah memiliki **Bank Statement**, sistem akan melakukan **Void** terhadap Bank Statement tersebut.

![pay](../pay_rev.png "Payment Reverse") {#Figure325}

![bank](../bank_voi.png "Bank Statement Void") {#Figure326}

Dengan demikian, histori transaksi tetap tersedia, sementara transaksi dan Bank Statement yang terkait tidak lagi dianggap sebagai transaksi aktif.

## Informasi Rekonsiliasi di Payment and Receipt

Payment atau Receipt pada akhirnya akan diproses rekonsiliasi. Saat proses rekonsiliasi dilakukan, field **Reconciled** pada menu **Payment and Receipt** otomatis tercentang, yang menandakan bahwa payment atau receipt tersebut sudah direkonsiliasi.

![rekon](../rekon1.png "Informasi Rekonsiliasi di menu Payment and Receipt") {#Figure389}

Selain itu, header Payment and Receipt kini memuat informasi **Bank Statement Line**. Dengan informasi ini, user dapat langsung mengetahui payment atau receipt tersebut direkonsiliasi pada Bank Statement mana, serta apakah transaksinya berupa bank masuk atau bank keluar, tanpa perlu mencarinya di menu **Bank/Cash Statement**.

## Pelunasan Lebih dari Tagihan

Dalam transaksi Purchase Order, perusahaan dapat melakukan **Down Payment (DP)**. DP dapat dibuat sebelum maupun sesudah Purchase Order terbentuk, dan saat membuat Payment DP, user dapat merelasikannya ke Purchase Order atau tidak. Setelah DP dibuat, pelunasan dilakukan sebesar nilai Purchase Order dikurangi DP.

Namun, saat barang diterima, nilai tagihan (invoice) yang datang bisa berbeda dari nilai Purchase Order. Akibatnya, total DP dan pelunasan dapat melebihi nilai invoice sehingga muncul **kelebihan bayar**.

Di iDempiere, selisih ini diselesaikan melalui proses **refund (bank masuk)** menggunakan **Receipt**, kemudian dilakukan **Payment Allocation manual** untuk menutup outstanding. Setelah proses selesai, tidak ada lagi outstanding pada invoice maupun payment.

### Contoh Simulasi

Data transaksi:

- Nilai Purchase Order: **Rp200.000**
- DP: **Rp20.000**
- Pelunasan setelah PO diproses: **Rp180.000**
- Nilai invoice yang diterima: **Rp190.000**

![dp](../po_dp.png "Purchase Order") {#Figure415}

![dp](../invoice_dp.png "Purchase Invoice") {#Figure416}

Karena invoice hanya Rp190.000, terdapat kelebihan bayar sebesar **Rp10.000** (DP + Pelunasan = Rp200.000, dikurangi invoice Rp190.000).

### Langkah Penyelesaian

**1. Allocation Payment DP dan Pelunasan ke Invoice**

Lakukan **Payment Allocation manual** dengan menyesuaikan nilai tagihan: **DP + Pelunasan − Selisih**. Karena invoice hanya Rp190.000, nilai yang dialokasikan dari Payment Pelunasan adalah **Rp170.000** (Rp20.000 DP + Rp170.000 = Rp190.000). Selisih Rp10.000 akan di-refund.

![dp](../allocation_invoice.png "Payment Allocation DP dan Pelunasan") {#Figure417}

**2. Cek Outstanding pada Payment Pelunasan**

Setelah allocation diproses, Payment Pelunasan memiliki **outstanding Rp10.000**.

![dp](../ots_pelunasan.png "Outstanding Payment") {#Figure418}

**3. Buat Receipt (Bank Masuk) atas Refund**

User perlu membuat dokumen **Receipt (Bank Masuk)** untuk memproses refund atas kelebihan pembayaran dengan mereferensikan Payment DP yang sebelumnya telah dibuat.

Berikut langkah-langkah untuk membuat Receipt:

1. Buka menu **Payment and Receipt**.
2. Tentukan **Document Type** sesuai dengan jenis transaksi Receipt.
3. Pilih **Bank** dan **Bank Account** yang digunakan.
4. Input nomor dokumen Payment DP pada field **DP Reference**.
5. Sistem akan otomatis mengisi **Payment Amount** sesuai dengan nominal selisih kelebihan pembayaran yang akan di-refund.

![dp](../dp_reff.png "AR Receipt atas Kelebihan Bayar") {#Figure419}

6. Klik **Save**.
7. Klik **Complete**.

Setelah dokumen Receipt berstatus Complete, sistem akan otomatis membuat dokumen **Allocation** dengan mencocokkan Payment DP yang masih memiliki outstanding dengan Receipt refund. Proses Allocation ini akan mengalokasikan kelebihan pembayaran terhadap nilai refund sehingga outstanding pada Payment DP dan Receipt dapat terselesaikan.

![dp](../allocation_dp.png "Allocation atas AR Receipt dan DP Payment") {#Figure420}


![dp](../allocate_dp.png "Closing Outstanding") {#Figure421}

Setelah allocation terbentuk, dokumen Payment yang outstanding dan Receipt refund dinyatakan selesai dan tidak muncul lagi pada daftar outstanding. Dengan demikian, tidak ada outstanding pada invoice maupun payment tersebut.