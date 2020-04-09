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


