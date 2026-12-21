# Inventory Move POP

## Document Type Movement POP

Saat Production Order Planning (POP) melibatkan banyak warehouse, tidak semua user memiliki hak akses ke seluruh warehouse. Umumnya, satu user hanya memiliki akses ke satu warehouse saat produk akan dipindahkan (_movement_). Untuk mengatasi hal ini, sistem menyediakan konfigurasi **Document Type Movement** per warehouse and locator, sehingga setiap user tetap dapat mengakses dokumen movement sesuai aksesnya.

Document Type yang dikonfigurasi di Document Type POP dapat menggunakan **Document Type Movement General** yang khusus diperuntukkan untuk POP. Jika konfigurasi Document Type Movement tidak dilakukan di locator, sistem otomatis menggunakan Document Type Movement yang dikonfigurasi di Document Type POP.

Berikut contoh implementasinya di Production Order Planning (POP):

![POP](../pop_move_cut.png "Inventory Move di POP") {#Figure208}

## Konfigurasi Document Type Transfer dan Terima POP

Pada Production Order Planning, routing melibatkan perpindahan barang dari warehouse ke **intransit**, kemudian dari intransit ke gudang atau pabrik tujuan. Karena kedua proses ini menggunakan document type yang berbeda, lakukan konfigurasi berikut:

- **Document Type Transfer (Out)** — Digunakan untuk perpindahan dari warehouse ke intransit.
- **Document Type Penerimaan (In)** — Digunakan untuk perpindahan dari intransit ke gudang tujuan.

Konfigurasi dilakukan melalui menu **Warehouse and Locator** untuk masing-masing warehouse dan locator. Berikut langkah-langkahnya:

### Konfigurasi pada Warehouse Locator

1. Buka menu **Warehouse and Locator**.
2. Tentukan **Search Key** dan **Name** untuk warehouse.
3. Tentukan **Address** warehouse.
4. Klik **Save**.
5. Masuk ke tab **Locator**.
6. Pilih locator yang akan dikonfigurasi.
7. Pada field **DocType Movement Out**, pilih Document Type sesuai konfigurasi.
8. Pada field **DocType Movement In**, pilih Document Type sesuai konfigurasi.

![wh](../wh_locator.png "Konfigurasi DocType Movement di Locator") {#Figure391}

9. Tentukan Document Type pada field **DocType Movement Out 01** untuk pergerakan POP System 01.
10. Tentukan Document Type pada field **DocType Movement In 01** untuk pergerakan POP System 01.
11. Klik **Save**.
12. Ulangi langkah 2–5 untuk locator lainnya yang perlu dikonfigurasi.

Berikut contoh penerapan konfigurasi Document Type **Movement Out** dan **Movement In** pada transaksi **Production Order Planning (POP)**:

![wh](../mov_out.png "Movement Dari Gudang Bahan Baku") {#Figure315}

![wh](../mov_in.png "Movement Dari Intransit ke Warehouse Tujuan") {#Figure316}

### Penerapan Konfigurasi pada POP dari MPS

Ketika POP dibuat dari MPS, sistem akan membagi POP berdasarkan persentase distribusi yang telah dikonfigurasi sebelumnya, yaitu menjadi **POP 01 (System 01)** dan **POP 02 (General)**.

Masing-masing POP akan menggunakan konfigurasi Document Type Inventory Move yang berbeda sesuai pengaturan pada Locator, dengan ketentuan sebagai berikut:

- **POP 01 (System 01):** Inventory Move menggunakan konfigurasi **DocType Movement Out 01** dan **DocType Movement In 01** pada Locator.
- **POP 02 (General):** Inventory Move menggunakan konfigurasi **DocType Movement Out 02** dan **DocType Movement In 02** pada Locator.

Dengan konfigurasi tersebut, sistem dapat membedakan Document Type Inventory Move yang digunakan untuk POP System 01 dan POP General secara otomatis sesuai jenis POP yang dihasilkan dari MPS. Berikut contoh Inventory Move yang dihasilkan dari POP **System 01**:

![move](../move_01.png "Inventory Move dengan Doc Type 01") {#Figure432}
## Implementasi Inventory Move POP

Sistem membuat **Inventory Move** secara otomatis saat user menjalankan **Generate MO**. Pada proses tersebut, sistem akan membuat **Manufacturing Order (MO)**, **Requisition** apabila stok tidak mencukupi, dan Inventory Move.

Sistem membuat Inventory Move berdasarkan konfigurasi **Routing**, sehingga perpindahan barang dari satu locator ke locator lainnya mengikuti alur yang telah ditentukan. Document Type Inventory Move mengikuti konfigurasi pada warehouse dan Document Type Production Order Planning (POP) sesuai pengaturan yang telah dijelaskan sebelumnya.
#### Langkah Memproses Inventory Move dari POP

1. Buka menu **Inventory Move**.
2. Cari Inventory Move berdasarkan nomor **POP** atau **MO (Manufacturing Order)**.
3. Pilih dokumen Inventory Move yang akan diproses.
4. Verifikasi informasi pada header Inventory Move.
5. Pastikan informasi **POP**, **MO**, **Warehouse From**, dan **Warehouse To** sudah sesuai.
6. Masuk ke tab **Move Line**.
7. Verifikasi data pada Move Line. Field **Target Qty** menunjukkan quantity yang telah dihitung oleh sistem berdasarkan kebutuhan produksi.
8. Klik **Save**.
9. Klik **Complete** dokumen.
#### Penerimaan Sebagian

Jika user melakukan penerimaan sebagian dan Document Type dikonfigurasi **Auto Back Order**, sistem akan membuat Inventory Move baru untuk memenuhi sisa quantity yang belum diterima secara otomatis.

Jika konfigurasi **Auto Create Back Order** tidak diaktifkan, user harus membuat Inventory Move untuk sisa quantity secara manual. Namun, Inventory Move yang dibuat secara manual tersebut tidak terhubung dengan POP maupun MO yang sedang diproses.

Pada menu **Inventory Move**, terdapat penambahan field **POP Parent** yang menunjukkan dokumen POP induk dari proses produksi. Field ini digunakan untuk mengakomodasi proses produksi dengan skema **CMT**, di mana sistem membuat POP turunan untuk memproduksi _semi-finished goods_ secara internal, bukan melalui pihak ketiga.

![move](../pop_parent.png "POP Parent di Header Inventory Move") {#Figure355}

Dengan adanya field **POP Parent**, user dapat mengetahui POP induk yang terkait dengan Inventory Move pada setiap POP turunan, sehingga hubungan antara proses produksi induk dan turunannya dapat ditelusuri dengan lebih mudah.

Inventory Move yang dihasilkan melalui proses Generate POP tidak dapat dihapus. Jika user mencoba menghapus Inventory Move tersebut, sistem akan menampilkan notifikasi bahwa dokumen berasal dari POP.

![error](../error_move_pop.png "Delete Inventory Move dari Generate POP") {#Figure412}

Apabila Inventory Move sudah tidak digunakan, user dapat melakukan proses Void untuk membatalkan dokumen tersebut.

Inventory Move yang dihasilkan melalui proses Generate MO akan memiliki penanda berupa flag **Generated** pada Inventory Move Header. Sistem secara otomatis mencentang flag tersebut untuk Inventory Move yang dibuat melalui proses Generate MO dari POP. 

![move](../move_pop.png "Inventory Move dari Generate MO") {#Figure414}

Sementara itu, Inventory Move yang dibuat secara manual tidak akan memiliki tanda centang pada flag **Generated**. Hal ini tetap berlaku meskipun Inventory Move tersebut telah direlasikan dengan POP dan MO, karena proses pembuatannya tidak mengikuti routing yang telah ditentukan oleh sistem.

![move](../move_manual_pop.png "Inventory Move Manual dengan Relasi POP") {#Figure415}
### Inventory Move POP Manual

Dalam proses Production Order Planning, terdapat kondisi di mana user perlu membuat **Inventory Move secara manual**. Karena Inventory Move ini berkaitan dengan Production Order Planning, dokumen yang dibuat harus terhubung ke **POP** dan **MO** terkait. Oleh karena itu, user wajib menginput nomor dokumen POP dan MO yang akan diproses.

Ikuti langkah berikut untuk membuat Inventory Move POP Manual:

1. Buka menu **Inventory Move**.
2. Tentukan **Document Type** yang akan digunakan.
3. Tentukan **Warehouse** asal dan **Warehouse** tujuan.
4. Pada field **Production Order Planning**, input nomor dokumen **POP**.
5. Pada field **Production Order Planning Line**, tentukan line POP yang diproses.
6. Pada field **Manufacturing Order**, input nomor dokumen **MO**.

![move](../move_pop_manual.png "Konfigurasi di Header Inventory Move") {#Figure356}

7. Klik **Save**.
8. Masuk ke **Move Line**.
9. Tentukan **produk** yang akan diproses.
10. Tentukan **Locator** asal dan **Locator** tujuan.
11. Tentukan **quantity** produk yang akan diproses.
12. Klik **Save**.
13. Klik **Complete** pada dokumen Movement.

Inventory Move yang dibuat secara manual tetap terhubung dengan **Manufacturing Order (MO)** dan **Production Order Planning (POP)** terkait. Karena mereferensikan POP dan MO, dokumen tersebut otomatis muncul pada tab **Movement** di POP, bersama dokumen Inventory Move lainnya.

![move](../move_manual.png "Inventory Move POP Manual") {#Figure418}

Dengan demikian, user dapat mengetahui seluruh movement atas POP tersebut, termasuk yang dibuat secara manual, sehingga proses penelusuran movement menjadi lebih mudah.
## Warehouse Production

Dalam proses Production Order Planning, bahan mentah melewati beberapa tahap produksi sebelum menjadi barang jadi. Setiap tahap produksi menggunakan warehouse yang berbeda. Untuk menandai warehouse mana yang digunakan pada tahap produksi tertentu, lakukan konfigurasi pada field **Warehouse Production**.

Contoh: produk bahan mentah yang dibeli akan ditempatkan di **gudang bahan baku**. Untuk menyatakan bahwa gudang tersebut digunakan untuk proses bahan, user mengkonfigurasi field Warehouse Production dengan nilai **Bahan**.

Field Warehouse Production berfungsi sebagai **identitas tahap produksi** suatu warehouse. Terdapat 8 pilihan Warehouse Production yang tersedia:

- Bahan
- Bordir
- Cutting
- Finishing
- QC Serie
- Sablon
- Sewing
- Washing

![wp](../wp.png "Warehouse Production") {#Figure331}

Jika warehouse dikonfigurasi dengan Warehouse Production **Cutting**, warehouse tersebut digunakan khusus untuk proses _cutting_. Ketentuan yang sama berlaku untuk seluruh tahap produksi lainnya hingga proses _finishing_.

## Konsolidasi Movement

Fitur **Konsolidasi Movement** digunakan untuk menggabungkan beberapa kebutuhan perpindahan barang ke dalam satu dokumen **Inventory Move**, selama memiliki **Warehouse From** dan **Warehouse To** yang sama. Dengan fitur ini, jumlah dokumen movement berkurang sehingga proses pengiriman, penerimaan, dan administrasi gudang menjadi lebih efisien.
### Konfigurasi Konsolidasi

Saat sistem men-generate Material Movement, sistem membandingkan informasi perpindahan setiap artikel. Jika beberapa artikel memiliki kombinasi **Warehouse From** dan **Warehouse To** yang sama, sistem menggabungkannya ke dalam **satu dokumen Inventory Move**.

Ikuti langkah berikut untuk mengkonfigurasi konsolidasi movement:

1. Buka menu **Document Type**.
2. Cari dokumen **Production Order Planning**.
3. Pada field **Consolidate Movement**, lakukan konfigurasi:
- **Y** — Movement akan dikonsolidasi.
- **N** — Movement tidak dikonsolidasi.

![konfigurasi](../konfig_pop_consolidate.png "Konfigurasi Document Type POP") {#Figure154}

4. Klik **Save**.
### Implementasi Konsolidasi Movement

Meskipun beberapa artikel digabung dalam satu dokumen movement, **quantity setiap artikel tetap dihitung secara independen** sesuai konfigurasi di level product. Sistem tidak menjumlahkan quantity antar artikel yang berbeda — setiap artikel tetap menggunakan quantity hasil perhitungan sesuai konfigurasi BoM, Routing, atau kebutuhan produksinya masing-masing.

Contoh:

|Artikel|Warehouse From|Warehouse To|Qty Movement|
|---|---|---|---|
|Tepung Terigu|Gudang Bahan|Gudang Produksi|20 Kg|
|Gula Pasir|Gudang Bahan|Gudang Produksi|20 Kg|
|Ragi|Gudang Bahan|Gudang Produksi|10 Kg|

![movement](../move_consolidate.png "Konsolidasi Movement") {#Figure155}

Karena seluruh artikel memiliki Warehouse From dan Warehouse To yang sama, sistem menghasilkan **satu dokumen Inventory Move** dengan tiga line — masing-masing quantity mengikuti kebutuhan artikel tersebut.

Jika konsolidasi movement tidak dikonfigurasi, setiap artikel akan memiliki dokumen Inventory Move tersendiri as existing saat ini meskipun locator asal dan tujuannya sama.

## Allowance Movement POP

Pada proses **Production Order Planning (POP)**, sistem akan membuat Inventory Move berdasarkan routing masing-masing Product, mulai dari kebutuhan bahan baku, WIP, hingga Finished Good.

POP memiliki konfigurasi **Allowance** yang digunakan untuk memberikan toleransi kelebihan quantity pada proses Production dan Movement. Dengan konfigurasi ini, user dapat memproses Movement Qty melebihi Target Qty selama masih berada dalam batas Allowance yang telah ditentukan.

Konfigurasi Movement Allowance dilakukan melalui menu **Document Type** pada Document Type Manufacturing Order.

Berikut langkah-langkah untuk mengonfigurasi Movement Allowance:

1. Buka menu **Document Type**.
2. Pilih Document Type **Manufacturing Order** yang akan dikonfigurasi.
3. Pada field **POP Movement Allowance (%)**, masukkan nilai persentase allowance.

![move](../allow_move.png "Konfigurasi Movement Allowance") {#Figure424}

4. Klik **Save**.

### Mekanisme Movement Allowance

Setelah Movement Allowance dikonfigurasi, sistem akan mengizinkan user memproses Movement Qty melebihi Target Qty selama tidak melampaui batas allowance yang ditentukan. Ketentuan penggunaan Movement Allowance adalah sebagai berikut:

- User dapat memproses Movement Qty melebihi Target Qty selama masih dalam batas allowance.
- Jika Movement Qty yang diproses melebihi batas allowance, sistem akan memblokir transaksi dan menampilkan informasi mengenai **Available Qty** yang masih dapat diproses.
- Ketentuan allowance berlaku untuk Inventory Move hasil Generate POP maupun Inventory Move yang dibuat secara manual selama memiliki relasi dengan Manufacturing Order (MO) dan POP.
- Jika quantity yang diproses sudah memenuhi batas Target Qty beserta allowance yang diizinkan, sistem tidak akan mengizinkan penambahan Movement Qty kembali.

![move](../block_move.png "Validasi Movement") {#Figure425}

Dengan demikian, konfigurasi Movement Allowance memberikan toleransi kelebihan quantity dalam proses movement tanpa melampaui batas yang telah ditentukan pada Document Type Manufacturing Order.