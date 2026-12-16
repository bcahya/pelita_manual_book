# Contract Management

Contract Management digunakan untuk dua keperluan utama:

- Mencatat jadwal penerbitan AP Invoice untuk biaya yang sudah pasti dalam periode tertentu, sesuai dokumen kontrak dengan pihak ketiga.
- Membuat jadwal amortisasi otomatis untuk biaya yang bersifat recurring selama periode tertentu.

Sebelum memulai transaksi Contract Management, siapkan master data berikut:

- Cost Center (outlet/showroom/plant)
- Project (opsional)

Ikuti langkah berikut untuk membuat master data Cost Center:
1. Buka menu **Cost Center**
2. Input **Search Key** dan Name **sesuai** kebutuhan operasional

![Cost Center](../Cost_Center.png "Cost Center") {#Figure66}

3. Klik **save**

## Konfigurasi Product Biaya

Sebelum menggunakan Contract Management, buat master data product untuk komponen biaya pada kontrak. Ikuti langkah berikut:
1. Buka menu **Product**
2. Klik **new**
3. Input **nama product**
4. Input **Product Category**
5. Input **Product Type** — pilih **Expense** karena product berfungsi sebagai biaya kontrak
6. Pada field **Doc Type Invoice AP Contract Management**, buat Doc Type AP Invoice per masing-masing komponen kontrak.
7. Set **Charge AR Receipt Contract Management** jika product expense atas kontrak dapat diklaim kembali.

![Product](../Charge_Contract.png "Konfigurasi Product Expense") {#Figure67}

8. Masuk ke tab **Accounting**, lakukan konfigurasi akun berikut:
  - Product Expense → di-set sebagai Akun Kredit untuk GL Journal Amortization.
  - Amortization Expense → di-set sebagai Akun Debit untuk GL Jurnal Amortisasi.

![Konfigurasi Accouting](../Acc_Contract.png "Konfigurasi Accounting") {#Figure68}
## Langkah Akses Contract Management di Sistem

Ikuti langkah berikut untuk mengakses Contract Management di iDempiere:
1. Buka menu **SIS Contract Management**
2. Isi field pada **Header**:
  - **Period Type** — Pilih Year (Tahun) atau Month (Bulan).
  - **Cost Center** — Isi sesuai outlet atau showroom.
  - **Business Partner** — Isi rekanan yang bekerja sama dalam kontrak.
  - **Partner Location** — Terisi otomatis sesuai konfigurasi pada Business Partner.
  - **Nominal MOB Konsesi** — Tentukan nominal MOB untuk konsesi.
  - **Partner Bank Account** — Tentukan rekening bank yang akan digunakan.
  - **NPWP** — Nomor NPWP yang terisi otomatis sesuai konfigurasi pada Business Partner.
  - **NITKU** — Terisi otomatis sesuai konfigurasi NITKU pada Business Partner.
  - **Project** — **Opsional**, isi jika terkait pekerjaan pembangunan outlet atau showroom.
  - **Informasi tambahan** — Isi Luas Sewa, Harga per M2, Grace Periode, dan Harga per Tahun.
  - **Period Contract** — Tentukan periode selama masa kontrak
  - **Periode Sewa Awal** — Tentukan tanggal kontrak awal

![Contract Management](../header_contract_manag.png "Contract Management") {#Figure69}

3. Masuk ke tab **Contract Management Line**. 
4. Klik **New**, kemudian isi field berikut:
  - Product — Isi dengan produk biaya yang akan diproses.
  - Total Amount — Isi nilai kontrak sebelum pajak.
  - Percentage — Tentukan persentase dari total amount (jika ada)
  - UnAmortized — Centang jika biaya merupakan deposit yang dapat diklaim
  - Tax — Tentukan tax dari product yang akan diproses

![Line](../line_contract.png "Contract Management Line") {#Figure70}


5. Ulangi langkah 4 untuk komponen biaya lainnya
6. Jalankan **Generate Schedule** untuk membuat jadwal AP Invoice dan GL Amortization. Secara default, sistem mengikuti amount dan periode kontrak. Date schedule dan amount dapat diubah, namun total amount di AP Schedule dan GL Amortization harus tetap sama.
7. Hasil generate akan muncul di tab **AP Invoice Schedule** dan **GL Amortization**
8. Jika terdapat perubahan pada schedule, amount, atau periode, gunakan tombol aksi yang tersedia di Contract Management Line. Berikut fungsi masing-masing tombol:
  - Generate schedule — Meng-generate schedule untuk penerbitan AP Invoice dan GL Amortization
  - Update Amount Schedule Invoice — Memperbarui nominal jika terdapat perubahan.
  - Update Date Schedule Invoice — Memperbarui tanggal; jika ada kompensasi, tanggal dapat dimajukan atau dimundurkan
  - Decrease Period CM Invoice — Mengurangi periode; nominal akan ter-kalkulasi otomatis sesuai periode baru.
  - Update Date Schedule Amortisasi — Memperbarui tanggal amortisasi
  - SIS Update Total Amount Schedule CM — Memperbarui total amount schedule jika terdapat perubahan nominal di pertengahan periode; jika amount di AP Schedule Invoice diperbarui, amount di GL Amortisasi akan ikut disesuaikan secara otomatis.

![Process](../tools_contract.png "Process") {#Figure71}

9. Setelah schedule AP Invoice dan GL Amortization sudah sesuai, klik **Complete** pada dokumen Contract Management.
10. Sistem otomatis men-generate AP Invoice dan GL Amortization sesuai date schedule yang telah dikonfigurasi.
## Langkah Update Amount Contract

Dalam proses Contract Management, nilai kontrak dapat mengalami perubahan selama periode kontrak berlangsung. Salah satu penyebabnya adalah perubahan harga sewa di tengah masa kontrak.

Apabila terjadi perubahan nilai kontrak, user dapat melakukan **Update Amount** pada Contract Management sesuai dengan nilai kontrak terbaru. Proses update ini hanya berlaku untuk periode kontrak yang belum diproses atau belum digenerate menjadi transaksi.

Sebagai contoh, nilai kontrak awal sebesar Rp10.000.000 untuk periode 12 bulan. Setelah kontrak berjalan selama satu bulan, invoice telah diproses dan amortisasi juga sudah berjalan. Kemudian, pada bulan kedua terdapat perubahan nilai kontrak menjadi Rp9.000.000.

Perubahan nilai kontrak tersebut akan memengaruhi nilai invoice dan amortisasi untuk periode berikutnya. Namun, transaksi invoice dan amortisasi yang telah diproses sebelumnya tidak akan berubah karena transaksi tersebut sudah dilakukan.

Untuk melakukan update nilai kontrak, ikuti langkah berikut:

1. Buka menu **Contract Management**.
2. Pilih contract yang akan diproses.
3. Klik tombol **Update Amount Schedule Invoice**.
4. Pada field **Line No**, biarkan kosong.
5. Pada field **Amount**, masukkan nilai kontrak terbaru.

![update](../update_amt.png "Update Amount") {#Figure429}

6. Klik **OK**.

Setelah proses berhasil, sistem akan memperbarui **AP Schedule Invoice** dan **GL Amortization Schedule** yang belum digenerate berdasarkan nilai kontrak terbaru. Sistem juga akan menyesuaikan **Total Invoice Amount** dan **Total GL Amount**.

![update](../update_inv.png "AP Invoice Schedule Ter-Update") {#Figure430}

![update](../update_amor.png "GL Amortization Schedule Ter-Update") {#Figure431}

Dengan demikian, satu kali proses **Update Amount** akan memperbarui jadwal invoice dan amortisasi sekaligus. Transaksi yang telah digenerate sebelumnya tetap menggunakan nilai kontrak yang lama.
## Langkah Proses Kompensasi

Jika terdapat kompensasi, proses kompensasi dapat dilakukan atas kontrak lain melalui field **Add Compensation**. Ikuti langkah berikut:

1. Buka menu **SIS Contract Management**
2. Isi field pada **Header**
3. Masuk ke tab Contract Management **Line**. 
4. Klik New kemudian Isi field berikut:
  - Product — Isi dengan produk biaya yang akan diproses.
  - Centang field **Add Compensation**.
  - Pada field **Contract Management Compensation**, pilih dokumen kontrak yang akan dikompensasi.

![Kompensasi Produk](../Kompensasi.png "Konfigurasi Kompensasi") {#Figure73}

5. Klik **Generate Schedule**
6. Klik **complete** dokumen contract management
7. Masuk ke tab **AP Invoice Schedule**, lalu jalankan **Generate Invoice From Schedule**.

![Generate AP Invoice](../Generate_Kompensasi.png "Generate AP Invoice") {#Figure74}

7. Sistem membentuk 2 Invoice Line pada invoice: invoice amount awal dan invoice kompensasi yang mengurangi total amount invoice.

![Invoice](../Invoice_Kompensasi.png "Invoice yang terbentuk") {#Figure75}

8. Klik **complete** pada dokumen AP Invoice

## Langkah Klaim Deposit

Jika terdapat biaya deposit yang dapat diklaim, pastikan invoice atas biaya deposit tersebut sudah ter-generate sebelum melakukan klaim. Ikuti langkah berikut:
1. Setelah dokumen Contract Management di-complete, tombol **Claim CM to AR Receipt** akan muncul pada biaya deposit.

![Klaim Deposit](../klaim_contract.png "Klaim Deposit") {#Figure72}

2. Klik **Claim CM to AR Receipt**
3. Isi field yang tersedia:
  - Bank account
  - Document type
  - Document action
  - Transaction date
  
4. Klik **ok**

Sistem otomatis membentuk **Payment AR Receipt** atas klaim yang di-generate dan field **Claimed** akan tercentang secara otomatis.

![klaim](../klaimdepo_contract.png "AR Receipt") {#Figure160}

## Konfigurasi NITKU pada Business Partner

Pada menu Contract Management, terdapat field **NITKU** pada bagian header. Nilai NITKU diambil secara otomatis dari master data NITKU yang dikonfigurasi pada masing-masing Business Partner. Ketika Business Partner dipilih pada dokumen Contract Management, sistem akan mengisi field NITKU sesuai dengan data yang tersimpan pada Business Partner tersebut, sehingga user tidak perlu menginput atau memilih NITKU secara manual.

Oleh karena itu, user perlu memastikan bahwa master data NITKU pada masing-masing Business Partner sudah dikonfigurasi. Berikut langkah-langkah untuk mengatur NITKU pada Business Partner:

1. Buka menu **Business Partner**.
2. Pilih Business Partner yang akan dikonfigurasi.
3. Masuk ke tab **Location**.
4. Pada field **NITKU**, input nomor NITKU yang sesuai.

![bp](../nitku_bp.png "Konfigurasi NITKU di Business Partner") {#Figure377}

5. Klik **Save**.

Setelah konfigurasi tersimpan, ketika Business Partner tersebut dipilih pada dokumen Contract Management, field NITKU pada header akan terisi secara otomatis sesuai dengan data NITKU yang telah dikonfigurasi.

![bp](../nitku_contract.png "Implementasi NITKU di Contract Management") {#Figure378}
## Report Contract Management

Report Contract Management digunakan untuk menampilkan daftar dokumen Contract Management berdasarkan parameter pencarian yang dipilih. Gunakan report ini untuk memantau informasi kontrak yang telah dibuat tanpa perlu membuka setiap dokumen satu per satu.
### Langkah Akses Report Contract Management

1. Buka menu **SIS Report Contract Management**.
2. Input field berikut sesuai kebutuhan:
- **Business Partner**
- **Document Status**

![contract](../contract_manag.png "SIS Report Contract Management") {#Figure147}

3. Klik **OK**.

Report menampilkan seluruh informasi yang terdapat pada **Header Contract Management**.

![report](../report_contract.png "Report Contract Management") {#Figure148}
## Report Contract Management Detail

Report Contract Management Detail digunakan untuk menampilkan rincian setiap item pada dokumen Contract Management. Berbeda dengan Report Contract Management yang hanya menampilkan informasi header, report ini menampilkan seluruh data pada **Contract Management Line**.
### Langkah Akses Report Contract Management Detail

1. Buka menu **SIS Report Contract Management Detail**.
2. Input field berikut sesuai kebutuhan:

- **Contract Management**
- **Cost Center**
- **Schedule Date**

![detail](../contract_detail.png "SIS Report Contract Management Detail") {#Figure149}

3. Klik **OK**.

Report menampilkan seluruh informasi yang terdapat pada **Contract Management Line**.

![report detail](../report_contract_detail.png "Report Contract Management Detail") {#Figure150}

> **Catatan:** Seluruh parameter bersifat opsional. Jika parameter tidak diisi, sistem menampilkan seluruh data tanpa filter, kecuali parameter yang dikonfigurasi sebagai wajib pada implementasi.


## Konfigurasi Tax Access di Document Type SIS Contract Management

1. Buka menu **Document Type**.
2. Tentukan document type SIS Contract Management yang akan dikonfigurasi.
3. Centang field **Tax Rate Access** pada header untuk mengaktifkan pembatasan tax rate.
4. Klik **Generate Tax Rate Access**, kemudian tentukan tax rate yang akan diproses.

![gen](../tax_contract.png "Generate Tax Rate Access") {#Figure375}

5. Klik **SIS Generate Tax Rate Access**.
6. Tab **Tax Rate Access** akan menampilkan daftar tax rate yang telah dikonfigurasi.

![tax](../tax_cm.png "Tax Rate Access") {#Figure376}

Ulangi langkah di atas untuk setiap document type lain yang memerlukan konfigurasi. Jika transaksi tidak memerlukan pembatasan tax rate, konfigurasi ini tidak perlu dilakukan.