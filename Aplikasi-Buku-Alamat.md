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
16. Dialog Detail Alamat
Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
<img width="649" alt="10-1" src="https://user-images.githubusercontent.com/62317618/78865096-2f2e3900-7a67-11ea-9426-82948b6c78f8.PNG">

Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
<img width="735" alt="10-2" src="https://user-images.githubusercontent.com/62317618/78865060-22114a00-7a67-11ea-87d4-be2c8a535e4a.PNG">

Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
<img width="485" alt="10-3" src="https://user-images.githubusercontent.com/62317618/78865066-23db0d80-7a67-11ea-9f94-f11e7c8c024a.PNG">

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
<img width="549" alt="10-4" src="https://user-images.githubusercontent.com/62317618/78865068-2473a400-7a67-11ea-9ebd-7e90205ed983.PNG">

Membuat Dialog Konfirmasi Hapus Data

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
<img width="549" alt="10-5" src="https://user-images.githubusercontent.com/62317618/78865070-250c3a80-7a67-11ea-9e63-8c9b403c99d7.PNG">

Kedua, Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
<img width="681" alt="10-6" src="https://user-images.githubusercontent.com/62317618/78865071-263d6780-7a67-11ea-8e57-98212f438363.PNG">
<img width="683" alt="10-7" src="https://user-images.githubusercontent.com/62317618/78865075-276e9480-7a67-11ea-83a3-9cc607e87c73.PNG">

Ketiga, tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
<img width="727" alt="10-8" src="https://user-images.githubusercontent.com/62317618/78865078-28072b00-7a67-11ea-88bd-2b4f853a98b0.PNG">

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
<img width="726" alt="10-9" src="https://user-images.githubusercontent.com/62317618/78865081-29385800-7a67-11ea-9423-ac85b7a07c07.PNG">

Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.

17. Membuat API menggunakan Codeigniter
Saya sarankan Anda menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
Pastikan isi folder rest-api adalah seperti berikut ini:
<img width="960" alt="13-1" src="https://user-images.githubusercontent.com/62317618/78865545-022e5600-7a68-11ea-820f-d336591d6987.PNG">

Mengatur Koneksi HTTP Angular

Sekarang kita tinggalkan dulu aplikasi API Codeigniter. Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
<img width="727" alt="13-2" src="https://user-images.githubusercontent.com/62317618/78865551-03f81980-7a68-11ea-8239-044544472a9c.PNG">

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
<img width="408" alt="13-3" src="https://user-images.githubusercontent.com/62317618/78865552-0490b000-7a68-11ea-8e8c-188ab8de7da6.PNG">

Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
<img width="377" alt="13-4" src="https://user-images.githubusercontent.com/62317618/78865555-05294680-7a68-11ea-9397-5e93a42fe13b.PNG">

Gambar diatas menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.

18. Menampilkan Data Server

Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular. Ikuti langkah berikut.
Menyediakan Data pada API

Kita kembali pada aplikasi API Codeigniter. Skenario pada penyediaan data ini adalah sebagai berikut:

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
<img width="960" alt="14-1" src="https://user-images.githubusercontent.com/62317618/78866028-df507180-7a68-11ea-9683-25fe9d702826.PNG">

Buatlah data sample dengan mengeksekusi kode sql berikut ini:
INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456');

Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
$db['default'] = array(
	'dsn'	=> '',
	'hostname' => 'localhost',
	'username' => 'root',
	'password' => '',
	'database' => 'buku_alamat',
	'dbdriver' => 'mysqli',
	'dbprefix' => '',
	'pconnect' => FALSE,
	'db_debug' => (ENVIRONMENT !== 'production'),
	'cache_on' => FALSE,
	'cachedir' => '',
	'char_set' => 'utf8',
	'dbcollat' => 'utf8_general_ci',
	'swap_pre' => '',
	'encrypt' => FALSE,
	'compress' => FALSE,
	'stricton' => FALSE,
	'failover' => array(),
	'save_queries' => TRUE
);

Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Api extends BD_Controller {
    function __construct()
    {
        parent::__construct();
        header("Access-Control-Allow-Origin: *");
        $this->methods['users_get']['limit'] = 500; // 500 requests per hour per user/key
        $this->methods['users_post']['limit'] = 100; // 100 requests per hour per user/key
        $this->methods['users_delete']['limit'] = 50; // 50 requests per hour per user/key        
        $this->load->helper(array('form', 'url'));        
        date_default_timezone_set('Asia/Jakarta');
    }
    publick function status_get()
    {
    		$this->response('OK',200);
    }
	public function data_get()
	{
		//mengambil tabel alamat pada database buku_alamat
		$data=$this->db->get('alamat');		
		$this->response($data->result(),200);
	}
	public function data_post()
	{
		$data=$this->post();
		$result=$this->db->insert('alamat',$data);
		$this->response($result,200);
	}
	public function data_put()
	{
		$data=$this->put();
		$id=$this->uri->segment(3);
		$this->db->where('id',$id);
		$result=$this->db->update('alamat',$data);
		$this->response($result,200);
	}
	public function data_delete()
	{
		$id=$this->uri->segment(3);
		$this->db->where('id',$id);
		$result=$this->db->delete('alamat');
		$this->response($result,200);
	}	
}

Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.
Menampilkan Data pada Aplikasi Angular

Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:

Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:

 import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
@Injectable({
  providedIn: 'root'
})
export class ApiService {
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  constructor(private http: HttpClient) { }
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  baca()
  {
    return this.http.get(this.apiUrl+'data');
  }  
}

kedua, Update file app.component.ts.

 //Sebelum
  getData()
  {
    this.api.status().subscribe(res=>{
      console.log(res);
    })
  }
 //ganti menjadi
  dataAlamat:any=[];
  getData()
  {
    this.api.baca().subscribe(res=>{
      this.dataAlamat=res;
    })
  }
 

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

Ketiga, update file app.component.html sehingga seperti pada kode berikut:

 .
 .
 ...
  <mat-list>
        <mat-list-item *ngFor="let item of dataAlamat">
          <img matListAvatar src="assets/avatar.png" alt="...">
          <h3 matLine> {{item.nama}} </h3>
          <p matLine>
          {{item.kota}}           
          </p>
          <p matLine>
            {{item.email}}
          </p>
          <button mat-icon-button [matMenuTriggerFor]="menu">
            <mat-icon>more_vert</mat-icon>
          </button>
          <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item (click)="konfirmasiHapus()">Delete</button>
          </mat-menu>
        </mat-list-item>
      </mat-list>
 ...

Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

19. Menambahkan Data Baru
Sekarang kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Ikuti langkah berikut:

Pertama, buka kembali file api.service.ts dan sesuaikan kode.
Kedua, buka file tambah-alamat.component.ts. Sesuaikan kode.
Ketiga, buka file tambah-alamat.component.html dan sesuaikan.
Keempat, tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan.

20. Membuat List Daftar Alamat Otomatis Diperbarui

Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode.

21. Menampilkan Data

Tahap ini kita akan menampilkan detail data yang tersimpan. Pada tahap sebelumnya kita sudah membuat dialog untuk menampilkan data. Kita akan melakukan modifikasi kode agar data yang ditampilkan merupakan data yang sebenarnya. Ikuti langkah berikut:

Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
Kedua, buka file app.component.ts dan sesuaikan kode.
Ketiga, buka file detail-alamat.component.ts dan sesuaikan kode .
Keempat, buka file detail-alamat.component.html dan sesuaikan kode.

22. Memperbarui Data

Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Lakukan langkah berikut:

Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
Kedua, sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir,
Ketiga, sesuaikan file tambah-alamat.component.ts.

23. Menghapus Data

Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:

24. Mendistribusikan Aplikasi ke Website

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:

ng build --base-href ./
<img width="583" alt="19-1" src="https://user-images.githubusercontent.com/62317618/78866472-a49b0900-7a69-11ea-82eb-5470f36c9bfa.PNG">


<img width="844" alt="19-2" src="https://user-images.githubusercontent.com/62317618/78866573-d613d480-7a69-11ea-9571-220c075025f5.PNG">

File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.

<img width="960" alt="has" src="https://user-images.githubusercontent.com/62317618/78866868-66eab000-7a6a-11ea-8069-863028ab03d9.PNG">

<img width="960" alt="hasil5" src="https://user-images.githubusercontent.com/62317618/78866897-723ddb80-7a6a-11ea-93df-c987a0a41635.PNG">
<img width="960" alt="hasil2" src="https://user-images.githubusercontent.com/62317618/78866903-74079f00-7a6a-11ea-9f2a-0af0610bb4bd.PNG">
<img width="960" alt="hasil3" src="https://user-images.githubusercontent.com/62317618/78866906-74a03580-7a6a-11ea-8d7e-38292a54c2ad.PNG">
<img width="960" alt="hasil4" src="https://user-images.githubusercontent.com/62317618/78866907-7538cc00-7a6a-11ea-8964-19ceb1fbf50b.PNG">

terima kasih :)




