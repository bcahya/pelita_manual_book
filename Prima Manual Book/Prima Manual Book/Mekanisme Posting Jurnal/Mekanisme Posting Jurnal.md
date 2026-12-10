# Mekanisme Posting Jurnal

Di iDempiere, user dapat mengatur mekanisme posting jurnal melalui konfigurasi **Client Accounting** dengan menggunakan opsi **I (Immediate)** atau **Q (Queue)**. Kedua opsi tersebut menentukan kapan sistem menjalankan proses posting jurnal setelah user melakukan Complete pada dokumen transaksi.

## Immediate (I)

Jika menggunakan opsi **Immediate**, sistem akan langsung menjalankan proses posting jurnal ketika user melakukan Complete pada dokumen transaksi. Setelah proses posting berhasil, jurnal akan terbentuk pada Accounting Fact (`Fact_Acct`) dan status dokumen berubah menjadi **Posted**. Dengan mekanisme ini, user tidak perlu menjalankan proses posting secara terpisah.

Berikut langkah-langkah konfigurasi posting jurnal menggunakan opsi Immediate:

1. Login ke sistem menggunakan akun **System Administrator**.
2. Buka menu **System Configurator**.
3. Masukkan `CLIENT_ACCOUNTING` pada field **Name**.
4. Pastikan **Tenant** yang digunakan adalah **System**.
5. Masukkan `I` pada field **Configured Value**.
6. Pilih **Client** pada field **Configuration Level**.

![posting](../posting_i.png "Konfigurasi Opsi I") {#Figure425}

7. Klik **Save**.

## Queue (Q)

Jika menggunakan opsi **Queue**, sistem tidak langsung menjalankan proses posting jurnal ketika user melakukan Complete pada dokumen transaksi. Sebaliknya, sistem akan memasukkan transaksi yang telah selesai ke dalam antrean posting untuk diproses lebih lanjut.

Proses posting jurnal akan dijalankan secara otomatis melalui **Accounting Processor** yang dikonfigurasi menggunakan Scheduler.

Berikut langkah-langkah konfigurasi Accounting Processor untuk menjalankan posting jurnal secara otomatis:

1. Buka menu **Accounting Processor**.
2. Masukkan nama Accounting Processor pada field **Name** sesuai dengan kebijakan perusahaan.
3. Tentukan jadwal eksekusi pada field **Schedule**, baik berdasarkan menit, jam, maupun hari, sesuai kebutuhan perusahaan.
4. Tentukan **Supervisor** yang bertanggung jawab atas Scheduler posting jurnal.
5. Tentukan durasi penyimpanan log pada field **Days to Keep Log**.

![acc](../acc_processor.png "Konfigurasi Accounting Processor") {#Figure426}

6. Klik **Save**.

Setelah Accounting Processor dikonfigurasi, sistem akan menjalankan proses posting jurnal secara otomatis sesuai jadwal yang telah ditentukan. Jika proses posting berhasil, jurnal akan terbentuk pada Accounting Fact (`Fact_Acct`) dan status dokumen berubah menjadi **Posted**.

Selanjutnya, lakukan konfigurasi Client Accounting untuk menggunakan opsi Queue dengan langkah berikut:

1. Login ke sistem menggunakan akun **System Administrator**.
2. Buka menu **System Configurator**.
3. Masukkan `CLIENT_ACCOUNTING` pada field **Name**.
4. Pastikan **Tenant** yang digunakan adalah **System**.
5. Masukkan `Q` pada field **Configured Value**.
6. Pilih **Client** pada field **Configuration Level**.

![posting](../posting_q.png "Konfigurasi Opsi Q") {#Figure427}

7. Klik **Save**.


>**Catatan:** Selama transaksi masih berada dalam antrean posting jurnal, user tidak dapat melakukan posting jurnal secara manual. Jika user mencoba menjalankan proses posting secara manual, sistem akan memblokir proses tersebut karena transaksi masih menunggu untuk diproses melalui Accounting Processor.

## Perbedaan Immediate dan Queue

Perbedaan kedua opsi tersebut terletak pada waktu pelaksanaan proses posting jurnal:

- **Immediate (I):** Sistem langsung menjalankan posting jurnal ketika user melakukan Complete pada dokumen transaksi.
- **Queue (Q):** Sistem memasukkan transaksi ke dalam antrean dan menjalankan posting jurnal secara otomatis melalui Accounting Processor sesuai jadwal Scheduler yang telah dikonfigurasi.