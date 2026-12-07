# Mekanisme Movement

**Inventory Move** digunakan untuk memindahkan persediaan dari satu locator ke locator lain, baik dalam warehouse yang sama maupun antar warehouse. Proses ini hanya mengubah lokasi penyimpanan barang dan **tidak mengubah nilai persediaan (inventory value).**

Sistem iDempiere menyediakan dua mekanisme perpindahan persediaan:

- **Movement Langsung** – Memindahkan produk langsung dari locator asal ke locator tujuan tanpa melalui locator In-Transit.
- **Movement Standard** – Memindahkan produk antar warehouse melalui warehouse dan locator **In-Transit** sebelum diterima di warehouse tujuan.

Pada **Movement Standard**, perpindahan barang terdiri dari dua tahap, yaitu **Delivery** (pengiriman) dan **Receipt** (penerimaan). Barang tidak langsung masuk ke warehouse tujuan, tetapi terlebih dahulu berada pada status **In-Transit**, sehingga proses perpindahan dapat dipantau dengan lebih akurat.

Karena proses Delivery dan Receipt saling terhubung, lakukan konfigurasi dua **Document Type**, yaitu **Movement Standard Delivery** dan **Movement Standard Receipt**.
## Konfigurasi Document Type

### Document Type Movement Langsung

1. Buka menu **Document Type**.
2. Klik **New**.
3. Isi **Name** sesuai kebutuhan operasional.
4. Pada field **Document Base Type**, pilih **Material Movement**.
5. Pada field **Internal Use Doc Type**, tentukan dokumen Internal Use yang digunakan.
6. Centang field **Auto Create Back Order**.
7. Klik **Save**.
### Document Type Movement Penerimaan (Receipt)

1. Buka menu **Document Type**.
2. Klik **New**.
3. Isi **Name** sesuai kebutuhan operasional.
4. Pada field **Document Base Type**, pilih **Material Movement**.
5. Pada field **Internal Use Doc Type**, tentukan dokumen Internal Use yang digunakan.
6. Centang field **Auto Create Back Order**.
7. **Auto Create Receipt Movement Doc** — Menentukan apakah sistem otomatis membuat dokumen Inventory Move Receipt saat RDO di-complete.
8. Centang field **Receipt**.
9. Apabila proses 
10. Klik **Save**.
### Document Type Movement Pengiriman (Delivery)

1. Buka menu **Document Type**.
2. Klik **New**.
3. Isi **Name** sesuai kebutuhan operasional.
4. Pada field **Document Base Type**, pilih **Material Movement**.
5. Pada field **Internal Use Doc Type**, tentukan dokumen Internal Use yang digunakan.
6. Pada field **Warehouse Intransit**, tentukan warehouse yang digunakan untuk intransit.
7. Pada field **Locator Intransit**, tentukan locator yang digunakan untuk intransit.
8. Pada field **Document Type Receipt**, pilih document Movement Penerimaan yang telah dikonfigurasi.
9. Klik **Save**.
## Implementasi Movement Standard

### Proses Pengiriman (Delivery)

1. Buka menu **Inventory Move**.
2. Tentukan **Document Type** yang akan digunakan.
3. Tentukan **Warehouse** asal dan **Warehouse** tujuan.
4. Klik **Save**.
5. Masuk ke **Move Line**.
6. Tentukan **produk** yang akan diproses.
7. Tentukan **Locator** asal dan **Locator** tujuan.
8. Tentukan **quantity** produk yang akan diproses.
9. Klik **Save**.
10. Klik **Complete** pada dokumen Movement.

Saat Movement di-complete, warehouse dan locator tujuan otomatis berubah menjadi warehouse dan locator **In-Transit** sesuai konfigurasi document type. Selain itu, field **Warehouse Reference** — yaitu warehouse tujuan movement — akan muncul secara otomatis.

![shipment](../wh_ref.png "Movement Delivery") {#Figure258}

Sistem juga otomatis membuat **Movement Receipt** dari In-Transit ke warehouse dan locator tujuan, beserta informasi **Movement Source/Target** sesuai alur perpindahan barang.

Selain itu, Inventory Move Receipt memuat informasi **Warehouse Reference**, yaitu warehouse asal dari dokumen Delivery. Dengan informasi ini, user dapat langsung mengetahui asal warehouse dari Inventory Move tersebut.

![shipment](../move_ship.png "Movement Delivery") {#Figure148}

### Proses Penerimaan (Receipt) Secara Manual

Ikuti langkah berikut untuk membuat Inventory Move Receipt secara manual yang mereferensikan Inventory Move Delivery:

1. Buka menu **Inventory Move**.
2. Klik **New**.
3. Tentukan **Document Type Receipt**.
4. Input dokumen **Inventory Move Delivery** pada field **Movement Reference**.
5. Field **Warehouse From** terisi otomatis sesuai warehouse tujuan dari Inventory Move Delivery.
6. Field **Warehouse To** terisi otomatis.
7. Klik **Save**.

Sistem otomatis menyalin Move Line dari Inventory Move Delivery, dengan **Locator tujuan** sesuai RDO Line.

8. Verifikasi **produk**, **quantity**, serta **Locator** asal dan tujuan.
9. Klik **Save**.
10. Klik **Complete** pada dokumen.


> **Catatan:** Inventory Move yang sudah digunakan sebagai **Movement Source** pada dokumen berstatus _Draft_, _Complete_, atau _Closed_ tidak dapat digunakan kembali sebagai Movement Source pada dokumen lain.
### Proses Penerimaan (Auto Receipt)

Setelah produk berpindah ke warehouse intransit, proses Movement Receipt untuk memindahkan produk ke warehouse dan locator tujuan. Ikuti langkah berikut:

1. Buka menu **Inventory Move**.
2. Cari dokumen dengan memfilter **Movement Source/Target** — input Movement Source/Target yang tercantum di dokumen Movement Delivery.
3. Masuk ke **Move Line**.
4. Tentukan **quantity** produk yang akan diproses.
5. Klik **Save**.
6. Klik **Complete** pada dokumen Movement.

Jika quantity yang diterima hanya sebagian (_parsial_), sistem otomatis membuat **back order** atas kekurangan quantity tersebut yang dapat ditelusuri melalui **Movement Source/Target**.

Proses penerimaan yang menggunakan **Intransit** dapat melibatkan ekspedisi atau tidak melibatkan ekspedisi. User menentukan mekanisme tersebut melalui konfigurasi **Document Type Material Movement**.

Pada **Document Type Material Movement**, terdapat field **Expedition** yang menentukan apakah proses perpindahan menggunakan ekspedisi.

- **Expedition = Y** → Sistem menjalankan proses perpindahan dengan melibatkan **Expedition**.
- **Expedition = N** → Sistem menjalankan proses perpindahan tanpa melibatkan **Expedition**.

Dengan konfigurasi tersebut, sistem akan menjalankan proses perpindahan Intransit sesuai mekanisme yang ditentukan pada Document Type Material Movement.
#### Penerimaan dengan Ekspedisi

Jika perpindahan barang melibatkan ekspedisi, proses penerimaan hanya dapat dilakukan setelah dokumen ekspedisi diproses melalui menu **SIS Expedition**. Jika penerimaan diproses sebelum ekspedisi selesai, Inventory Move tidak dapat di-complete.
#### Penerimaan tanpa Ekspedisi

Jika perpindahan barang tidak melibatkan ekspedisi, dokumen penerimaan dapat langsung diproses setelah Inventory Move Pengiriman di-complete.
## Ekspedisi

Movement dengan Ekspedisi digunakan untuk mencatat perpindahan barang antar warehouse yang melibatkan pihak ekspedisi atau proses pengiriman. Mekanisme ini memisahkan proses pengiriman dari proses penerimaan barang di warehouse tujuan, sehingga status barang dapat dipantau selama proses distribusi.
### Konfigurasi Ekspedisi

Sebelum melakukan movement dengan ekspedisi, lakukan konfigurasi pada warehouse asal. Ikuti langkah berikut:

1. Buka menu **Warehouse and Locators**.
2. Input **Search Key** dan **Name** untuk warehouse.
3. Input **alamat** warehouse.
4. Centang field **Source Expedition**.

![wh](../wh_eksped.png "Konfigurasi Warehouse") {#Figure208}

5. Klik **Save**.

### Mekanisme Ekspedisi

#### Membuat Dokumen Movement

1. Buka menu **Inventory Move**.
2. Tentukan **warehouse asal** yang telah dikonfigurasi dan **warehouse tujuan**.

![wh](../move_eksped.png "Warehouse di Inventory Move") {#Figure209}

3. Masuk ke **Move Line**.
4. Tentukan **produk** yang akan diproses.
5. Tentukan **quantity** produk.
6. Tentukan **Locator** asal dan **Locator** tujuan.
7. Klik **Save**.
8. Klik **Complete** pada dokumen Inventory Move.

Dokumen Inventory Move ini digunakan sebagai acuan oleh pihak gudang untuk memproses produk melalui ekspedisi.
#### Proses Pengiriman (Ekspedisi)

1. Buka menu **SIS Expedition**.
2. Tentukan **Document Date**.
3. Tentukan **Business Partner** — dalam hal ini adalah pihak ekspedisi.
4. Masuk ke tab **Line**.
5. Input dokumen **Inventory Move** yang akan diproses.
6. Tentukan **quantity** produk yang akan diproses.

![line](../line_eksped.png "Ekspedisi") {#Figure210}

7. Klik **Save**.
8. Klik **Complete** pada dokumen.

Saat nomor Inventory Move diinput, field **Warehouse** terisi otomatis sesuai warehouse tujuan awal (warehouse target) di Inventory Move tersebut — user tidak dapat menginput warehouse tujuan secara manual di dokumen ekspedisi.

Setelah dokumen di-complete, sistem otomatis menandai dokumen Inventory Move terkait dengan flag **SIS_Expedition = Y**, yang berarti dokumen tersebut tidak dapat digunakan untuk proses pengiriman ekspedisi lain. Field **Active** pada Line SIS Expedition juga tercentang secara otomatis.
#### Pembatalan Ekspedisi

Jika proses pengiriman mengalami kendala, lakukan pembatalan ekspedisi dengan langkah berikut:

1. Buka menu **SIS Expedition**.
2. Pilih dokumen ekspedisi yang akan dibatalkan.
3. Masuk ke tab **Line**.
4. Klik **Cancel Expedition**.

![batal](../batal_eskped.png "Pembatalan Ekspedisi") {#Figure211}

Saat ekspedisi dibatalkan, field **Active** pada Line akan ter-uncheck secara otomatis. Flag **SIS_Expedition** pada dokumen Inventory Move terkait juga direset, sehingga dokumen tersebut dapat ditautkan ke dokumen ekspedisi yang baru.

![batal](../move_eksp_batal.png "Inventory Move Batal") {#Figure212}

> **Catatan:** Jika pengiriman dilakukan secara bertahap, gunakan dokumen Movement yang berbeda untuk setiap tahap pengiriman agar setiap pengiriman memiliki dokumen ekspedisi dan penerimaan tersendiri.

#### Proses Penerimaan dari Ekspedisi

Perpindahan barang yang menggunakan mekanisme intransit melibatkan dua warehouse tujuan — warehouse intransit dan warehouse tujuan sebenarnya. Proses ini menghasilkan dua dokumen: dokumen pengiriman dan dokumen penerimaan.

Saat dokumen Inventory Move Pengiriman di-complete, warehouse tujuan otomatis berubah menjadi warehouse intransit dan sistem otomatis membuat dokumen penerimaan.
#### Penerimaan dengan Ekspedisi

Jika perpindahan barang melibatkan ekspedisi, proses penerimaan hanya dapat dilakukan setelah dokumen ekspedisi diproses melalui menu **SIS Expedition**. Jika penerimaan diproses sebelum ekspedisi selesai, Inventory Move tidak dapat di-complete.
#### Penerimaan tanpa Ekspedisi

Jika perpindahan barang tidak melibatkan ekspedisi, dokumen penerimaan dapat langsung diproses setelah Inventory Move Pengiriman di-complete.

### Ekspedisi dengan Rute

User dapat membuat transaksi ekspedisi berdasarkan rute yang telah dikonfigurasi. Ketika user memilih rute, sistem akan otomatis membuat Expedition Line berdasarkan Inventory Move Delivery yang memiliki Warehouse tujuan sesuai dengan Warehouse tujuan pada rute tersebut.

Sistem akan mengambil seluruh Inventory Move Delivery dari berbagai Warehouse asal selama Warehouse tujuannya sesuai dengan rute yang dipilih.

Inventory Move yang digunakan pada Expedition Line merupakan dokumen **Inventory Move Delivery** yang melibatkan mekanisme Intransit. Dengan demikian, alur proses pengiriman barang adalah **Movement Delivery → Expedition → Movement Receipt**.

Berikut langkah-langkah untuk membuat transaksi ekspedisi berdasarkan rute:

1. Buka menu **SIS Expedition**.
2. Tentukan **Document Date**.
3. Pilih **Business Partner** yang berperan sebagai pihak ekspedisi.
4. Pilih **Route** sesuai dengan rute pengiriman yang akan digunakan.
5. Klik tombol **Generate Expedition Line**.
6. Klik **OK** untuk menjalankan proses generate.
7. Sistem akan otomatis membuat Expedition Line berdasarkan Inventory Move Delivery yang memiliki Warehouse tujuan sesuai dengan Warehouse tujuan pada rute yang dipilih. Sistem juga akan mengambil seluruh Warehouse asal yang memenuhi kriteria tersebut.
8. Masuk ke tab **Line** untuk melihat daftar Inventory Move yang berhasil di-generate.
9. Tentukan **Movement Qty** sesuai dengan quantity yang akan diproses dalam ekspedisi.
10. Klik **Save**.
11. Klik **Complete**.

Setelah dokumen Expedition berstatus Complete, user dapat melanjutkan proses penerimaan barang melalui **Inventory Move Receipt** sesuai dengan alur Intransit.
### Informasi Tambahan Pada Ekspedisi

Saat proses perpindahan barang menggunakan ekspedisi, dokumen ekspedisi memuat informasi **supir**, **kernet**, **nama kendaraan**, dan **nomor polisi kendaraan**. Informasi ini penting untuk memastikan setiap pengiriman dapat ditelusuri — termasuk siapa yang mengantarkan dan kendaraan apa yang digunakan.

Supir dan kernet dikonfigurasi sebagai **User** di sistem, sehingga master data untuk setiap supir dan kernet harus dibuat terlebih dahulu. Begitu pula dengan kendaraan — master data kendaraan juga harus dikonfigurasi sebelum digunakan.
#### Konfigurasi Supir dan Kernet

Ikuti langkah berikut untuk membuat master data supir dan kernet:

1. Buka menu **User**.
2. Tentukan **nama** dan **Search Key** untuk supir atau kernet.
3. Pada field **Expedition Role**, tentukan apakah user tersebut berperan sebagai **supir** atau **kernet**.

![user](../supir.png "Supir dan Kernet") {#Figure301}

4. Klik **Save**.

#### Konfigurasi Kendaraan

Ikuti langkah berikut untuk membuat master data kendaraan:

1. Buka menu **Kendaraan Expedition**.
2. Input **Search Key** dengan nomor polisi kendaraan.
3. Input **Name** dengan nama kendaraan.

![kendaraan](../kendaraan.png "Nama dan Nomor Polisi Kendaraan") {#Figure302}

4. Masukkan kapasitas volume maksimum kendaraan pada field **Max Volume** — opsional.
5. Masukkan kapasitas tonase kendaraan dalam satuan kilogram (kg) — opsional.
6. Klik **Save**.

Setiap dokumen ekspedisi akan menampilkan informasi **nama supir**, **kernet**, **nomor kendaraan**, dan **jenis kendaraan**, sehingga perusahaan dapat memantau pengiriman barang secara lengkap dan akurat.

![informasi](../eks_tambahan.png "Informasi Supir, Kernet dan Kendaraan") {#Figure303}

## Pembatalan Sebagian

**Pembatalan Sebagian** digunakan untuk membatalkan produk tertentu pada dokumen **Inventory Move Delivery** tanpa harus membatalkan seluruh produk dalam satu dokumen. Pembatalan dilakukan pada level **Inventory Move Line** dengan ketentuan berikut:

- Pembatalan sebagian hanya dapat dilakukan jika dokumen Inventory Move Delivery sudah berstatus **Complete**.
- Pembatalan dilakukan **per line**, bukan per quantity. Jika satu line dibatalkan, seluruh quantity pada line tersebut ikut dibatalkan.

### Proses Pembatalan Sebagian

1. Buka menu **Inventory Move**.
2. Tentukan dokumen **Inventory Move Delivery** yang akan diproses dan berstatus **complete**.
3. Setelah dokumen berstatus Complete, sistem akan menampilkan button **Cancel Delivery**.

![cancel](../cancel_deliv.png "Cancel Delivery") {#Figure300}

4. Klik button **Cancel Delivery** untuk memulai proses pembatalan.
5. Pilih **Inventory Move Line** yang akan dibatalkan.

![sis](../sis_cancel.png "SIS Cancel Delivery) {#Figure301}

6. Klik **SIS Cancel Delivery**.

Setelah pembatalan dilakukan, sistem otomatis membentuk **Inventory Move pembalik** untuk Inventory Move Line yang dibatalkan dan menyesuaikan dokumen **Inventory Move Receipt** yang terkait.

![move](../move_pembalik.png "Inventory Move Pembalik") {#Figure302}

- **Inventory Move Line yang dibatalkan** — otomatis terhapus dari Inventory Move Receipt.
- **Inventory Move Line yang tidak dibatalkan** — tetap tersedia pada Inventory Move Receipt dan dapat dilanjutkan ke proses penerimaan.

Dengan demikian, jika dalam satu Inventory Move Delivery terdapat beberapa produk dan hanya sebagian yang dibatalkan, hanya produk yang tidak dibatalkan yang akan diproses pada Inventory Move Receipt. 

## Rute di Ekspedisi

Proses Ekspedisi menggunakan informasi rute untuk menentukan tujuan pengiriman product. Setiap ekspedisi dapat memiliki tujuan yang berbeda, sehingga user perlu menentukan rute sebelum melakukan pengiriman. User membuat rute sebagai master data yang terdiri dari warehouse asal dan warehouse tujuan.
### Membuat Rute

User dapat membuat rute dengan langkah berikut:

1. Buka menu **SIS Route**.
2. Klik **New**.
3. Isi **Search Key** dan **Name** untuk rute.
4. Tentukan **Warehouse Asal**.

![rute](../rute_head.png "Rute") {#Figure328}

5. Masuk ke tab **Route Line**.
6. Tentukan **Warehouse Tujuan**.

![rute](../rute_line.png "Rute") {#Figure329}

7. Klik **Save**.

### Konfigurasi Volume dan Tonase Product

Selain mengonfigurasi rute ekspedisi, user perlu melengkapi informasi volume dan tonase pada setiap Product yang akan diproses melalui ekspedisi.

Pada menu **Product**, buka data Product yang akan dikonfigurasi, kemudian lengkapi informasi berikut:

- **Volume**: Masukkan nilai volume masing-masing Product sesuai dengan kapasitas yang digunakan.
- **Tonase (kg)**: Masukkan berat masing-masing Product dalam satuan kilogram (kg).

![product](../vol_product.png "Konfigurasi Volume dan Tonase di Product") (#Figure421)

Sistem menggunakan informasi Volume dan Tonase yang telah dikonfigurasi pada Product Master untuk menghitung total volume dan tonase berdasarkan quantity Product pada proses **Inventory Move** dan **Expedition**. Informasi tersebut menjadi acuan dalam menyesuaikan kapasitas kendaraan dengan total muatan yang akan dikirim.

### Membuat Inventory Move dari RDO

Setelah user menentukan rute, warehouse asal, dan warehouse tujuan, user dapat membuat Inventory Move melalui **RDO** dengan langkah berikut:

1. Buka menu **SIS RDO**.
2. Tentukan **Warehouse** dan **Locator Asal**.
3. Tentukan **Rute Pengiriman**.

![rdo](../rdo_hed.png "Inventory Move dari RDO") {#Figure330}

4. Klik **Generate RDO Line**.
5. Pilih product yang akan diproses.
6. Klik **SIS Generate RDO Line**.
7. Masuk ke tab **Line**.
8. Tentukan **Warehouse Tujuan** untuk masing-masing product.
9. Klik **Save**.
10. Klik **Complete** pada dokumen.

Setelah RDO berstatus Complete, sistem akan membuat Inventory Move Delivery dan Inventory Move Receipt.

#### Inventory Move Delivery

User perlu memproses Inventory Move Delivery terlebih dahulu. Pada header Inventory Move terdapat informasi Volume. Sistem menghitung volume tersebut berdasarkan volume product pada Move Line.

![move](../vol_invendel.png "Informasi Volume di Inventory Move") {#Figure331}

Selain informasi volume, pada **Inventory Move Header** juga terdapat field **Tonase (kg)** yang menampilkan total tonase dari seluruh Product pada masing-masing line. Sistem menghitung nilai tonase header berdasarkan akumulasi tonase pada setiap Move Line.

![ton](../ton_header.png "Informasi Tonase di Header Inventory Move") {#Figure423}

Pada **Move Line**, field **Tonase (kg)** dihitung secara otomatis berdasarkan perkalian antara **Movement Qty** dengan nilai tonase per unit yang telah dikonfigurasi pada Product Master.

![ton](../ton_line.png "Informasi Tonase di Move Line") {#Figure424}

Setelah proses **Inventory Move Delivery** selesai, user dapat melanjutkan ke proses **Expedition** untuk memproses pengiriman barang.
#### Membuat Expedition

User dapat membuat dokumen ekspedisi dengan langkah berikut:

1. Buka menu **SIS Expedition**.
2. Tentukan **Business Partner**.
3. Tentukan **Supir** dan **Kernet** yang bertugas. User dapat memilih lebih dari satu nama pada field **Kernet** sesuai dengan kebutuhan operasional.
4. Tentukan **Kendaraan** yang digunakan.
5. Masuk ke tab **Line**.
6. Masukkan nomor **Inventory Move** yang akan diproses.
7. Klik **Save**.

Pada header Expedition terdapat informasi Volume. Sistem menghitung total volume berdasarkan volume Inventory Move yang terdapat pada Expedition Line.
#### Pembatalan Expedition Line

User dapat membatalkan ekspedisi pada masing-masing Expedition Line apabila diperlukan. Saat user membatalkan Inventory Move pada Expedition Line, sistem akan melakukan perhitungan ulang terhadap Volume pada header Expedition. Volume akan berkurang sesuai dengan volume Inventory Move yang dibatalkan.

Dengan demikian, informasi volume pada header Expedition selalu mengikuti Inventory Move yang masih aktif pada Expedition Line.

## Movement Product dengan BoM

Fitur Movement Product dengan BoM digunakan untuk memindahkan product jadi atau setengah jadi beserta komponen BoM (Bill of Material) yang membentuk product tersebut.

Product yang memiliki BoM dapat terdiri dari beberapa komponen, seperti Product Item dan Product Expense. Saat user melakukan movement dengan konfigurasi Move BOM Component, sistem akan memindahkan stock product jadi atau setengah jadi beserta stock komponen yang memiliki Product Type Item.

### Konfigurasi Move BOM Component

Sebelum melakukan Inventory Move, user perlu mengaktifkan konfigurasi Move FG BoM pada Document Type Inventory Move.

Field Move FG BoM terdapat pada Document Base Type Material Movement dan berfungsi untuk menentukan apakah sistem akan memindahkan komponen BoM saat user melakukan movement.

- Move FG BoM = Yes → Sistem memindahkan product jadi atau setengah jadi beserta komponen BoM yang memiliki Product Type Item.
- Move FG BoM = No → Sistem hanya memindahkan product jadi atau setengah jadi. Komponen BoM tidak ikut dipindahkan.

### Proses Inventory Move dengan BoM

Setelah konfigurasi **Move BOM Component** selesai, user dapat melakukan Inventory Move dengan langkah berikut:

1. Buka menu **Inventory Move**.
2. Pilih **Document Type** yang sudah dikonfigurasi dengan **Move FG BoM**.
3. Tentukan **Warehouse From** dan **Warehouse To**.
4. Klik **Save**.
5. Masuk ke tab **Move Line Special**.
6. Tentukan product yang akan diproses.
7. Isi quantity product yang akan dipindahkan.
8. Pilih **BoM** yang digunakan untuk product tersebut.
9. Tentukan **UoM** yang digunakan untuk product tersebut.

![move](../move_line_spc.png "Penentuan Product dan BoM") {#Figure326}

10. Klik **Save**.
11. Kembali ke **Header Inventory Move**.
12. Klik **Document Action**.
13. Pilih **Prepare**.
14. Klik **OK**.

![move](../move_line_spc2.png "Move Line Product BoM") {#Figure327}

Setelah user menjalankan **Prepare**, sistem akan membuat **Move Line** berdasarkan komponen pada BoM yang dipilih.

Sistem akan memindahkan stock product jadi atau setengah jadi sesuai quantity yang ditentukan. Selain itu, sistem juga akan memindahkan stock komponen BoM yang memiliki Product Type Item.

## Proses Input Move Line dengan Scan Barcode

Saat melakukan perpindahan barang, perusahaan dapat menggunakan fitur **scan barcode** untuk memindai kode artikel. Setelah artikel berhasil di-scan dan quantity ditentukan, user menekan **Enter** — sistem otomatis membuat Move Line atas produk tersebut dengan quantity sesuai yang diinput.

Sebelum menggunakan fitur ini, lakukan konfigurasi pada **Document Type Material Movement**. Terdapat field **Using Barcode** dengan ketentuan berikut:

- **Using Barcode = Y** — Movement menggunakan barcode.
- **Using Barcode = N** — Movement tidak menggunakan barcode dan berjalan seperti biasa.

### Mekanisme Scan Barcode di Inventory Move

1. Buka menu **Inventory Move**.
2. Tentukan **Document Type** yang telah dikonfigurasi.
3. Tentukan **Warehouse** asal dan **Warehouse** tujuan.
4. Klik **Save**.

Saat dokumen disimpan, field **Using Barcode** pada header Inventory Move otomatis tercentang.

5. Input kode artikel pada field **Product Value** atau scan melalui **barcode scanner**.
6. Tentukan **Qty Barcode**.

![qty](../qty_barcode.png "Qty Barcode") {#Figure334}

7. Klik **Enter** pada PC atau perangkat.

Setelah Enter diklik, sistem otomatis membuat **Move Line** atas produk tersebut dengan ketentuan berikut:

- **Locator asal dan tujuan** — sesuai konfigurasi di header.
- **Quantity** — sesuai Qty Barcode yang telah diinput.

![qty](../qty_up.png "Move Line") {#Figure335}

## Movement untuk Product dengan ASI

Proses **Inventory Move** dapat dilakukan untuk product yang menggunakan **ASI (Attribute Set Instance)** maupun product yang tidak menggunakan ASI.

### Movement Product Tanpa ASI

Untuk product yang tidak menggunakan ASI, sistem mengambil stock berdasarkan Warehouse dan Locator asal. Sistem menentukan stock yang akan dipindahkan berdasarkan metode yang dikonfigurasi pada Product Category, yaitu:

- FIFO (First In First Out) → Sistem mengambil stock yang pertama kali masuk.
- LIFO (Last In First Out) → Sistem mengambil stock yang terakhir kali masuk.

### Movement Product dengan ASI

Product yang menggunakan ASI memiliki identitas masing-masing berdasarkan ASI. Saat user menerima product, setiap ASI dapat memiliki identitas yang berbeda sehingga satu Material Receipt dapat terdiri dari beberapa ASI. Saat user melakukan Inventory Move untuk product dengan ASI, sistem akan menentukan stock berdasarkan ASI yang tersedia pada **Locator** asal.

User dapat menentukan ASI yang akan dipindahkan secara otomatis oleh sistem atau secara manual.
#### Penentuan ASI oleh Sistem

Jika user tidak menentukan ASI secara manual, sistem akan menentukan ASI berdasarkan metode pengambilan stock yang berlaku, yaitu FIFO atau LIFO. Sistem akan memilih ASI yang masih memiliki stock pada Locator asal sesuai dengan metode tersebut.
#### Penentuan ASI Secara Manual

User dapat menentukan ASI secara manual melalui konfigurasi **Manual ASI Selection** pada **Document Type Material Movement**.

![asi](../manual_asi_move.png "Konfigurasi ASI Manual di Document Type Movement") {#Figure352}

Apabila **Manual ASI Selection** dicentang pada Document Type, sistem akan mengaktifkan field **Manual ASI Selection** secara otomatis pada header Inventory Move. Dengan demikian, user dapat menentukan ASI yang akan diproses. Sebaliknya, jika field tersebut tidak dicentang, sistem akan menentukan ASI secara otomatis berdasarkan metode pengambilan stok yang berlaku.

![asi](../manual_asi.png "Konfigurasi ASI Manual") {#Figure336}

Selain itu, user perlu mengatur System Configurator **SIS_USING_DOCTYPE_MANUAL_ASI** untuk menentukan apakah konfigurasi Manual ASI Selection pada Document Type diterapkan secara otomatis pada header Inventory Move.

- SIS_USING_DOCTYPE_MANUAL_ASI = Y — Sistem menyalin konfigurasi Manual ASI Selection dari Document Type ke header Inventory Move.
- SIS_USING_DOCTYPE_MANUAL_ASI = N — Sistem tidak menyalin konfigurasi tersebut secara otomatis ke header Inventory Move.

![sys](../sys_manual_asi.png "Konfigurasi Sistem") {#Figure353}


> **Catatan:** Field **Manual ASI Selection** secara default bernilai **N** (tidak dicentang). Jika ASI akan diinput secara manual, pastikan field tersebut dicentang terlebih dahulu sebelum memulai transaksi.
### Langkah Menentukan ASI Secara Manual

1. Buat **Inventory Move**.
2. Tentukan **Warehouse** dan **Locator** asal serta tujuan.
3. Tentukan product dan quantity yang akan dipindahkan.
4. Masuk ke tab **Attributes**.
5. Klik kolom **Attribute Set Instance**.
6. Klik **Selection Existing Record**.
7. Pilih **ASI** yang akan dipindahkan.

![asi](../asi_m.png "Attribute Set Instance") {#Figure337}

9. Klik **Ok**.
10. Klik **Save**.
11. Field **Qty ASI** terisi otomatis sesuai **Movement Qty** pada masing-masing ASI. Field ini menampilkan total quantity dari seluruh ASI yang ada.
12. Klik **Complete**.

Setelah Inventory Move selesai diproses, sistem akan mengurangi stock ASI pada Locator asal dan menambahkan stock ASI yang sama pada Locator tujuan.

### Langkah Generate ASI di Inventory Move

1. Buat **Inventory Move**.
2. Tentukan **Warehouse** dan **Locator** asal serta tujuan.
3. Tentukan **produk** dan **quantity** yang akan dipindahkan.
4. Klik tombol **Setting (⚙)**.
5. Klik **Generate Attributes**.
6. Klik **Requery**.
7. Pilih **ASI** dan **Qty** yang akan dipindahkan. Untuk memfilter ASI berdasarkan Purchase Order, input nomor dokumen PO pada field **ASI Description**.

![asi](../gen_asi.png "Generate Attribute Set Instance") {#Figure375}

8. Klik **SIS Generate Attributes**.
9. Klik **Save**.
10. Field **Qty ASI** terisi otomatis sesuai **Movement Qty** pada masing-masing ASI. Field ini menampilkan total quantity dari seluruh ASI yang ada.
11. Klik **Complete**.

Pada tab **Attribute**, sistem menampilkan ASI yang berhasil ter-generate sesuai ASI yang dipilih, dengan quantity masing-masing ASI sesuai yang telah ditentukan.

![asi](../asi_gen.png "Hasil Generate Attribute Set Instance") {#Figure376}

Fitur ini memudahkan proses Inventory Move saat ASI ditentukan secara manual dan jumlah produk yang dipindahkan banyak. User dapat memilih lebih dari satu ASI untuk produk yang sama dalam satu proses.

Sistem otomatis menghitung selisih antara total quantity ASI yang di-generate dan quantity pada Move Line. Saat membuat ASI baru, sistem mengisi field **Remaining Qty** sesuai dengan quantity yang belum dialokasikan untuk menampung sisa quantity tersebut.

![qty](../qty_remaining.png "Qty Remaining") {#Figure411}

### Movement Receipt dengan Product ASI

Inventory Move di sistem dapat dilakukan secara **manual** maupun melalui **RDO**. Proses Inventory Move juga dapat berjalan secara **direct (langsung)** atau melibatkan **intransit**. Untuk Inventory Move yang melibatkan intransit, terdapat dua proses movement — **Inventory Move Delivery** dan **Inventory Move Receipt**.

Saat melakukan movement untuk produk yang memiliki ASI, user dapat memilih dua cara penentuan ASI:

- **Manual** — ASI ditentukan sendiri oleh user.
- **Otomatis** — ASI ditentukan oleh sistem berdasarkan mekanisme FIFO atau LIFO.

Jika ASI ditentukan secara manual di **Inventory Move Delivery**, ASI atas produk yang diproses pada Delivery dan Receipt akan **selalu sama** karena berada dalam satu rangkaian proses. ASI pada Inventory Move Delivery otomatis tersalin ke **Inventory Move Receipt** — meskipun Document Type Receipt tidak dikonfigurasi menggunakan ASI manual — karena ASI mengikuti ASI yang telah ditentukan di Inventory Move Delivery.

Berikut contoh implementasi ASI di Delivery dan Receipt:

**Inventory Move Delivery**

![move](../move_deliv.png "ASI pada Inventory Move Delivery") {#Figure361}

**Inventory Move Receipt**

![move](../move_receipt.png "ASI pada Inventory Move Receipt") {#Figure362}
## Informasi Cost Center Pada Movement

Setiap warehouse memiliki **Cost Center** tersendiri. Saat dilakukan Movement, persediaan di warehouse asal berkurang dan persediaan di warehouse tujuan bertambah.

Untuk membedakan akun persediaan berdasarkan warehouse atau Cost Center, jurnal Inventory Move menggunakan ketentuan berikut:

- **Debit** — Akun persediaan/aset untuk **Cost Center Warehouse Tujuan** (penambahan persediaan).
- **Kredit** — Akun persediaan/aset untuk **Cost Center Warehouse Asal** (pengurangan persediaan).

![cc move](../cost_center_movement.png "Informasi Cost Center di Jurnal Inventory Move") {#Figure347}

## Validasi Transaksi dengan Tanggal Tutup Outlet atau Warehouse

Outlet atau showroom dapat memiliki **tanggal tutup**. Setelah tanggal tutup ditentukan, transaksi mulai dari tanggal tersebut hingga seterusnya tidak dapat diproses. Jika user tetap melakukan transaksi pada tanggal tersebut, sistem menampilkan notifikasi bahwa outlet atau showroom sudah tutup.

Validasi ini berlaku untuk transaksi berikut:

- Purchase Order
- Sales Order
- Inventory Move
- RDO
- Physical Inventory
### Konfigurasi Tanggal Tutup Warehouse

1. Buka menu **Warehouse and Locator**.
2. Tentukan **warehouse** yang akan dikonfigurasi.
3. Pada field **Tanggal Showroom/Outlet Tutup**, tentukan tanggal tutup.

![tutup](../tutup_toko.png "Konfigurasi Tanggal Tutup Toko") {#Figure396}

4. Klik **Save**.

### Contoh Validasi pada Purchase Order

Berikut langkah transaksi Purchase Order yang diblokir karena tanggal transaksi bertepatan dengan tanggal tutup warehouse:

1. Buka menu **Purchase Order**.
2. Tentukan **Target Document Type** yang akan diproses.
3. Input **Business Partner**.
4. Input **Warehouse** untuk penempatan produk.
5. Tentukan **Product** pada header _(opsional)_.
6. Tentukan **Style** pada header _(opsional)_.
7. Tentukan **Proses Finish** pada header _(opsional)_.
8. Masuk ke tab **PO Line**.
9. Pilih **produk** yang akan diproses.
10. Input **quantity** produk.
11. Klik **Save**.
12. Klik **Complete** pada dokumen.

![tutup](../error_tutup_toko.png "Validasi Transaksi") {#Figure397}

Purchase Order tidak dapat di-complete karena tanggal transaksi bertepatan dengan tanggal tutup warehouse. User tetap dapat melakukan transaksi pada tanggal **sebelum** tanggal tutup warehouse.