Membuat Project Baru Aplikasi Buku Alamat
Langkah-langkah yang harus dilakukan sebagai berikut :
1. Pertama membuat project baru dengan nama buku-alamat menggunakan command line(cmd)
![1](https://user-images.githubusercontent.com/62319630/78643487-89e85900-78de-11ea-8c2b-bde828c75138.PNG)

Kemudian akan menghasilkan output Would you like to add Angular routing?(y/N) lalu ketikan y
selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilih CSS untuk membuat pengaturan style desain menggunakan CSS.
![1a](https://user-images.githubusercontent.com/62319630/78644091-8903f700-78df-11ea-97c0-a9216c9c9ece.PNG)
Setelah terminal  masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:
![2](https://user-images.githubusercontent.com/62319630/78643479-8523a500-78de-11ea-9ac7-4485d0fabd0b.PNG)
Tanda proses tersebut berhasil adalah munculnya informasi Compiled successfully. Buka browser dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![3](https://user-images.githubusercontent.com/62319630/78644511-2eb76600-78e0-11ea-8e20-9169ecc87245.PNG)
Kemudian akan ada struktur file pada angular, file tersebut berada pada folder app, dan berisi beberapa file sebagai berikut
![4](https://user-images.githubusercontent.com/62319630/78644505-2c550c00-78e0-11ea-87c6-02058cd8235b.PNG)

2. Kedua, memasang template dengan menggunakan material desain , yaitu menggunakan perintah ng add @angular/material
Kemudian MD akan  memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi.
![5](https://user-images.githubusercontent.com/62319630/78645116-29a6e680-78e1-11ea-9428-d1edbb891a00.PNG)

3. Ketiga, menerapkan template dalam aplikasi, Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
![6](https://user-images.githubusercontent.com/62319630/78645109-26abf600-78e1-11ea-811b-df819086c7d5.PNG)
![7](https://user-images.githubusercontent.com/62319630/78645370-a3d76b00-78e1-11ea-801b-4da0db130605.PNG)
Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
![8](https://user-images.githubusercontent.com/62319630/78645383-a9cd4c00-78e1-11ea-867f-008599fa577e.PNG)

4. Keempat, membuat Desain UI dan membuat Toolbar,
Selanjutnya menambahkan tombol Buat Alamat yang diletakan pada sisi kanan toolbar
![9](https://user-images.githubusercontent.com/62319630/78645386-aafe7900-78e1-11ea-8cd7-4ab1b474b7b5.PNG)
Menambahkan CSS pada file app.component.css dengan kode berikut ini:
![10](https://user-images.githubusercontent.com/62319630/78645393-acc83c80-78e1-11ea-9445-aa065bb4420f.PNG)
Kemudian ,Menambahkan modul komponen Button pada app.module.ts
![11](https://user-images.githubusercontent.com/62319630/78645397-adf96980-78e1-11ea-805b-4769612bb379.PNG)
![12](https://user-images.githubusercontent.com/62319630/78645405-af2a9680-78e1-11ea-8f5c-e78ce4d001e0.PNG)
Lalu, Menambahkan button pada app.component.html didalam Toolbar
![13](https://user-images.githubusercontent.com/62319630/78645411-afc32d00-78e1-11ea-91e7-19da21207b78.PNG)

5. Kelima, membuat card daftar alamat, menggunakan komponen card, list, icon dan button
Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
![14](https://user-images.githubusercontent.com/62319630/78645415-b05bc380-78e1-11ea-8ef7-bbb2a413c30a.PNG)
![15](https://user-images.githubusercontent.com/62319630/78645419-b2258700-78e1-11ea-84dc-130500efe1e2.PNG)
Selanjutnya, Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![16](https://user-images.githubusercontent.com/62319630/78647799-42190000-78e5-11ea-9ef1-231bb259e73c.PNG)
Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![17](https://user-images.githubusercontent.com/62319630/78647726-2ca3d600-78e5-11ea-8ac4-46fc1d82e0c7.PNG)

6. Keenam, membuat list menu dengan daftar menu yang berisi Detail, Edit dan Delete
Menambahkan kode pada bagian berikut ini:
Pada app.module.ts 
![18](https://user-images.githubusercontent.com/62319630/78647737-30375d00-78e5-11ea-88f9-f5a12e5bbab9.PNG)
![19](https://user-images.githubusercontent.com/62319630/78647742-32012080-78e5-11ea-849b-02cf22d948b5.PNG)
![20](https://user-images.githubusercontent.com/62319630/78647745-33324d80-78e5-11ea-9082-a4082578920e.PNG)
Selanjutnya Menambahkan kode berikut pada app.component.html
![21](https://user-images.githubusercontent.com/62319630/78647750-33cae400-78e5-11ea-94e5-42a9aa931546.PNG)

7. Ketuju, membuat dialog penambahan alamat, tampilan dialog yang telah dibyat seperti gambar berikut
![22](https://user-images.githubusercontent.com/62319630/78649002-02ebae80-78e7-11ea-8720-5fd91dc3e07f.PNG)
Untuk menambahkan dialog ikuti langkah berikut:
Menambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![23](https://user-images.githubusercontent.com/62319630/78649003-03844500-78e7-11ea-9809-176d9b6b6f79.PNG)
![24](https://user-images.githubusercontent.com/62319630/78649005-041cdb80-78e7-11ea-9dd3-f0a7e84a1f01.PNG)
Kemudian, Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
![25](https://user-images.githubusercontent.com/62319630/78649007-054e0880-78e7-11ea-8688-4ed750c8befc.PNG)
Kemudian file tambah alamat secara otomatis akan muncul seperti dibawah ini
![26](https://user-images.githubusercontent.com/62319630/78648965-f8311980-78e6-11ea-870f-490e7710ef2c.PNG)
Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
![27](https://user-images.githubusercontent.com/62319630/78648973-fb2c0a00-78e6-11ea-92a4-7044437df365.PNG)
![28](https://user-images.githubusercontent.com/62319630/78648978-fbc4a080-78e6-11ea-8ae3-9e5494d12dfe.PNG)
Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
![22a](https://user-images.githubusercontent.com/62319630/78650103-a6898e80-78e8-11ea-875a-50ac7a702d19.PNG)
Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
![29](https://user-images.githubusercontent.com/62319630/78648983-fcf5cd80-78e6-11ea-9350-026197c7a205.PNG)
Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![30](https://user-images.githubusercontent.com/62319630/78648985-fd8e6400-78e6-11ea-950e-f4e66bfb2667.PNG)
![31](https://user-images.githubusercontent.com/62319630/78648988-febf9100-78e6-11ea-97e5-78fcdb3ef743.PNG)
Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.
Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![32](https://user-images.githubusercontent.com/62319630/78648992-ff582780-78e6-11ea-8a74-b596efb015bf.PNG)
Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

8. Kedelapan, membuat dialog detail alamat, dibawah ini dialog detail alamat yang sudah dibuat
![33](https://user-images.githubusercontent.com/62319630/78648994-00895480-78e7-11ea-84fd-97b523a29c26.PNG)
untuk membuatnya ikuti langkah berikut :
Membuat komponen baru dengan menuliskan perintah berikut ini pada terminal.
![34](https://user-images.githubusercontent.com/62319630/78648997-0121eb00-78e7-11ea-9ace-7cf532d6f912.PNG)
Kemudian file detail alamat secara otomatis akan muncul seperti dibawah ini
![35](https://user-images.githubusercontent.com/62319630/78649000-01ba8180-78e7-11ea-8b89-aad4bafb1ce0.PNG)
Menambahkan kode HTML berikut ini pada detail-alamat.component.html:
![36](https://user-images.githubusercontent.com/62319630/78651406-80fd8480-78ea-11ea-87ad-e4f216ae7d44.PNG)
Menambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![37](https://user-images.githubusercontent.com/62319630/78651414-835fde80-78ea-11ea-96bf-d8b8efe60ac0.PNG)
![38](https://user-images.githubusercontent.com/62319630/78651420-84910b80-78ea-11ea-8926-3cd4202d014e.PNG)
Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![39](https://user-images.githubusercontent.com/62319630/78651422-8529a200-78ea-11ea-90db-d4cd2dce84b5.PNG)
9. Kesembilan, membuat dialog konfirmasi Hapus Data, berikut dialog konfirmasi hapus data yang sudah dibuat
![40](https://user-images.githubusercontent.com/62319630/78651428-85c23880-78ea-11ea-85cb-6fb66e2e680a.PNG)
Untuk membuatnya ikuti langkah berikut ini:
Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
![41](https://user-images.githubusercontent.com/62319630/78651431-86f36580-78ea-11ea-9e37-0ae25707e50c.PNG)
Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
![42](https://user-images.githubusercontent.com/62319630/78651433-88249280-78ea-11ea-903c-d6dc20c065a5.PNG)
![43](https://user-images.githubusercontent.com/62319630/78651438-89ee5600-78ea-11ea-90f7-cec1df56f1df.PNG)
Ketiga, menambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![44](https://user-images.githubusercontent.com/62319630/78651441-8b1f8300-78ea-11ea-8b0b-2da2bbfdcbbc.PNG)
Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![45](https://user-images.githubusercontent.com/62319630/78651446-8bb81980-78ea-11ea-981a-95bebc69d874.PNG)
![46](https://user-images.githubusercontent.com/62319630/78651448-8ce94680-78ea-11ea-811d-33089e1aa525.PNG)
Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.

9. Membuat API menggunakan Codeneigniter, sebelum itu instalisasi Codeneighter terlebih dahulu dengan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
Dan memastikan isi folder rest-api adalah seperti berikut ini:
![1](https://user-images.githubusercontent.com/62319630/78743045-bad09880-7987-11ea-9652-eda96e00c5ab.PNG)
Kemudian mengatur koneksi HTTP Angular, ikuti langkah berikut :
Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
![2](https://user-images.githubusercontent.com/62319630/78743049-bc9a5c00-7987-11ea-805c-36cec439131c.PNG)
Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
![3](https://user-images.githubusercontent.com/62319630/78743050-bdcb8900-7987-11ea-88d9-a6603358c4f3.PNG)
Maka file api servis akan muncul secara otomatis
![4](https://user-images.githubusercontent.com/62319630/78743062-c8861e00-7987-11ea-9ba5-8b264d026bce.PNG)
Kemudian Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
![5](https://user-images.githubusercontent.com/62319630/78742993-a1c7e780-7987-11ea-90b8-d3a1f3a4c668.PNG)
Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut:
![6](https://user-images.githubusercontent.com/62319630/78742997-a42a4180-7987-11ea-9679-e6f1e6fc92e2.PNG)
Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
![7](https://user-images.githubusercontent.com/62319630/78743001-a68c9b80-7987-11ea-9727-874224730fbb.PNG)
Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

Selanjutnya, menjalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
Gambar dibawah menunjukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.
![8](https://user-images.githubusercontent.com/62319630/78743006-a8565f00-7987-11ea-8c24-a637b2ed858a.PNG)
![9](https://user-images.githubusercontent.com/62319630/78743012-aa202280-7987-11ea-9088-b97588f72b07.PNG)

10. Selanjutnya, menampilkan data dari server, ikuti langkah berikut 
Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![10](https://user-images.githubusercontent.com/62319630/78743014-ab514f80-7987-11ea-8a02-e1731dd24f23.PNG)
Membuat data sample dengan mengeksekusi kode sql berikut ini:
![11](https://user-images.githubusercontent.com/62319630/78743017-ac827c80-7987-11ea-822a-9c9b3c264da4.PNG)
![12](https://user-images.githubusercontent.com/62319630/78743022-ae4c4000-7987-11ea-9861-5d491df35966.PNG)
Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![13](https://user-images.githubusercontent.com/62319630/78743025-af7d6d00-7987-11ea-8df3-f665872f0c01.PNG)
Berikutnya membuka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![14](https://user-images.githubusercontent.com/62319630/78743027-b1dfc700-7987-11ea-9c70-1e5d36601663.PNG)
Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.

11. Selanjutnya , menampilkan data pada aplikasi angular, ikuti langkah berikut
Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:
![15](https://user-images.githubusercontent.com/62319630/78743031-b4422100-7987-11ea-9e93-e3d12ddbd527.PNG)
kedua, Update file app.component.ts.
![16](https://user-images.githubusercontent.com/62319630/78743035-b4dab780-7987-11ea-8b05-4925656f6e48.PNG)
Selanjutnya, menjalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
Gambar di bawah adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.
![17](https://user-images.githubusercontent.com/62319630/78743036-b60be480-7987-11ea-9754-313022e477ea.PNG)
Ketiga, update file app.component.html sehingga seperti pada kode berikut:
![18](https://user-images.githubusercontent.com/62319630/78743038-b7d5a800-7987-11ea-92ae-15f60226f28d.PNG)
Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.
Gambar dibawah merupakan contoh tampilan data yang berhasil diambil dari server.
![19](https://user-images.githubusercontent.com/62319630/78743042-ba380200-7987-11ea-878e-17e637f9299a.PNG)

12. Menambahkan Data Baru, ikuti langkah berikut.
Pertama, membuka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.
![20](https://user-images.githubusercontent.com/62319630/78748497-61239a80-7996-11ea-9bf9-e6c9db5d1508.PNG)
Kedua, membuka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).
Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.
![21](https://user-images.githubusercontent.com/62319630/78748502-6385f480-7996-11ea-98b5-18a3199f17a7.PNG)
Ketiga, membuka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
 menggunakan [(ngModel)] untuk mengambil data input. 
Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).
![22](https://user-images.githubusercontent.com/62319630/78748506-64b72180-7996-11ea-8c63-3782ba148316.PNG)
Keempat, menambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
![23](https://user-images.githubusercontent.com/62319630/78748507-654fb800-7996-11ea-8d55-69417cf35d5c.PNG)

13. Membuat List Daftar Alamat Otomatis Diperbarui,  Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, membuka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
![24](https://user-images.githubusercontent.com/62319630/78748509-6680e500-7996-11ea-90e8-216941293e20.PNG)

14.Selanjutnya, Menampilkan Data yang terseimpan ikuti langkah berikut.
Pertama, menyesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
Dimana detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).
![25](https://user-images.githubusercontent.com/62319630/78748511-67197b80-7996-11ea-9a19-60821ea8350c.PNG)
Kedua, membuka file app.component.ts dan sesuaikan kode dengan kode berikut:
Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
![26](https://user-images.githubusercontent.com/62319630/78748516-68e33f00-7996-11ea-873d-c56ab158ac2f.PNG)
Ketiga, membuka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
![27](https://user-images.githubusercontent.com/62319630/78748518-6a146c00-7996-11ea-8711-2e13b94f9d92.PNG)
Keempat, membuka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.
![28](https://user-images.githubusercontent.com/62319630/78748524-6aad0280-7996-11ea-8164-c64fa4359b61.PNG)

15. Memperbarui Data, dengan langkah-langkah berikut ini
Pertama, membuka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![29](https://user-images.githubusercontent.com/62319630/78748527-6b459900-7996-11ea-9fe9-f406709a96b1.PNG)
Kedua, menyesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
![30](https://user-images.githubusercontent.com/62319630/78748529-6c76c600-7996-11ea-9454-7bf9269afd1a.PNG)
Sebelum itu, membuat fungsi ubah() terlebih dahulu pada api.service.ts, seperti gambar dibawah ini
![31](https://user-images.githubusercontent.com/62319630/78800266-75db4f00-79e5-11ea-899d-b507fbf1ac20.PNG)
Ketiga, sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
![32](https://user-images.githubusercontent.com/62319630/78800275-77a51280-79e5-11ea-85bd-284bb780ff52.PNG)
Kemudian, Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. selanjutnya melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:
Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.
![33](https://user-images.githubusercontent.com/62319630/78800287-7a076c80-79e5-11ea-863d-8c83618f05a4.PNG)
berikut adalah tampilan yang sudah diperbarui
![34](https://user-images.githubusercontent.com/62319630/78800290-7aa00300-79e5-11ea-9ad1-6803379bc652.PNG)

16. Menghapus Data, Untuk menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. menyesuaikan kode sehigga menjadi seperti berikut:
![35](https://user-images.githubusercontent.com/62319630/78800296-7bd13000-79e5-11ea-8a8f-75c0d7e091cb.PNG)
Terlebih dahulu membuat fungsi hapus(id) pada api.service.ts seperti berikut
![36](https://user-images.githubusercontent.com/62319630/78800302-7e338a00-79e5-11ea-8cf7-e30d6d98cb30.PNG)
Selanjutnya, memastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![37](https://user-images.githubusercontent.com/62319630/78800304-7ecc2080-79e5-11ea-8dfa-f75c94b8c073.PNG)

17. Mendistribusikan Aplikasi ke Website, Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
![38](https://user-images.githubusercontent.com/62319630/78800312-8095e400-79e5-11ea-947e-39cf4530eb94.PNG)
Perintah tersebut akan menciptakan folder dist pada proyek Angular.
![39](https://user-images.githubusercontent.com/62319630/78800315-812e7a80-79e5-11ea-8462-53ff6fdb9610.PNG)
File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Kemudian memindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. 
![40](https://user-images.githubusercontent.com/62319630/78800317-81c71100-79e5-11ea-8903-19fe06ed5b20.PNG)
 Terakhir, mengakses melalui browser dengan alamat localhost/buku-alamat. Danaplikasi Angular yangkita buat  berhasil didistribusikan dalam web seperti gambar dibawah ini
![41](https://user-images.githubusercontent.com/62319630/78800324-82f83e00-79e5-11ea-97cd-6bfc93b5a838.PNG)
