1. Pertama install NodeJS dan Angular terlebih dahulu.
2. Membuat project baru Angular dilakukan menggunakan command line (cmd).
_ng new buku-alamat_
Perintah tersebut akan menghasilkan output Would you like to add Angular routing? (y/N). Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

3. Selanjutnya akan muncul pertanyaan Which stylesheet format would you like to use?. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:
<img width="960" alt="4-ng new" src="https://user-images.githubusercontent.com/62317618/78863614-3dc72100-7a64-11ea-9ab6-7a339e24719a.PNG">

4. Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:
<img width="960" alt="4-ng serve" src="https://user-images.githubusercontent.com/62317618/78863655-559ea500-7a64-11ea-8832-d1f0395771fc.PNG">

5. Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:
<img width="196" alt="4-struktur" src="https://user-images.githubusercontent.com/62317618/78863751-87177080-7a64-11ea-9373-abc8919c5484.PNG">

6. Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
<img width="960" alt="5-ng add angular" src="https://user-images.githubusercontent.com/62317618/78863813-a6ae9900-7a64-11ea-8fb4-ac976ff3c63d.PNG">

7. Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:

   - Memasukkan modul komponen Material Desain kedalam modul app.module.ts
    Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
    <img width="653" alt="5-masang module1" src="https://user-images.githubusercontent.com/62317618/78863959-ec6b6180-7a64-11ea-9bf9-6cc02ee2c871.PNG">

   - Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:
    <img width="552" alt="5-masang desain1" src="https://user-images.githubusercontent.com/62317618/78864070-1755b580-7a65-11ea-9fc6-d67c7adf8c13.PNG">

8. Tambahkan CSS pada file app.component.css dengan kode berikut ini:
<img width="322" alt="7-1" src="https://user-images.githubusercontent.com/62317618/78864241-70bde480-7a65-11ea-9c66-23099dfea589.PNG">

9. Tambahkan modul komponen Button pada app.module.ts :
<img width="554" alt="7-2" src="https://user-images.githubusercontent.com/62317618/78864297-921ed080-7a65-11ea-822a-55eb3035edf6.PNG">

10. Tambahkan button pada app.component.html didalam Toolbar : 
<img width="468" alt="7-3" src="https://user-images.githubusercontent.com/62317618/78864403-c2666f00-7a65-11ea-81cb-60a7439148ad.PNG">

11. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
<img width="668" alt="8-1" src="https://user-images.githubusercontent.com/62317618/78864473-e2962e00-7a65-11ea-9baf-edf6535c292f.PNG">

12. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
<img width="736" alt="8-2" src="https://user-images.githubusercontent.com/62317618/78864528-fb064880-7a65-11ea-9344-495312c1b776.PNG">

13. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
<img width="281" alt="8-3" src="https://user-images.githubusercontent.com/62317618/78864573-12453600-7a66-11ea-903a-f3409e0195b7.PNG">

14. Membuat List Menu

List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.

Desain yang akan dibuat adalah seperti pada gambar diatas. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini Pada app.module.ts & Pada app.component.html.

15. Dialog Penambahan Alamat
Untuk menambahkan dialog ikuti langkah berikut:

Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
<img width="731" alt="9-1" src="https://user-images.githubusercontent.com/62317618/78864708-605a3980-7a66-11ea-9784-095b71eb99e2.PNG">

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
<img width="503" alt="9-2" src="https://user-images.githubusercontent.com/62317618/78864741-723bdc80-7a66-11ea-863c-06aa5a150aef.PNG">

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah.
Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
<img width="332" alt="9-3" src="https://user-images.githubusercontent.com/62317618/78864799-9c8d9a00-7a66-11ea-82f9-4dec48caed27.PNG">

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
<img width="722" alt="9-4" src="https://user-images.githubusercontent.com/62317618/78864855-bb8c2c00-7a66-11ea-81a8-729c7ec45db9.PNG">
<img width="630" alt="9-5" src="https://user-images.githubusercontent.com/62317618/78864858-bd55ef80-7a66-11ea-977a-884228e69e21.PNG">

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
<img width="734" alt="9-6" src="https://user-images.githubusercontent.com/62317618/78864879-ce066580-7a66-11ea-9ff3-2504eb5977a9.PNG">

Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
<img width="427" alt="9-7" src="https://user-images.githubusercontent.com/62317618/78864884-cfd02900-7a66-11ea-9614-4fe949350e65.PNG">
Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.



