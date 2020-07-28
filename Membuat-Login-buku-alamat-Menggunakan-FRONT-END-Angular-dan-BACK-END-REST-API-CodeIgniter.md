# Welcome to the Project UAS-TWL wiki!
## Membuat Login buku alamat Menggunakan FRONT END Angular dan BACK END REST API CodeIgniter

1. Pertama membut folder untuk file login dan buku-alamatnya nanti. dengan mengitikan perintah `ng new admin-apl` Saat melakukan instalasi pastikan perangkat terhubung ke internet. Kemudian pilih Yes > CSS. 

2. Kemudian masuk pada folder admin-apl dengan perintah “cd admin-apl” untuk membuat folder tambahan. Kemudian ketikkan perintah ng s - -open.

3. buat folder login, buku-alamat, detail-alamat, dialog-konfirmasi, material, tambah-alamat dalam NPM dengan perintah “ng g c (namafolder)” seperti gambar di bawah ini.

4. pilih template angular yang diinginkan.

5. Sehingga isi folder didalam admin-apl akan menjadi seperti di bawah ini.

6. Jalankan XAMPP terlebih dahulu untuk menjalankannya di browser.

7. ketikkan perintah “ ng serve “ pada folder admin-apl untuk mengaktifkan halaman angular pada browser.

8. Buka file material.ts dengan sublimetext kemudian isi dengan kode script seperti gambar di bawah ini.

9. Buka file app.module.ts dan import modul-modul material design seperti gambar di bawah ini.

10. Buka file app.component.ts lalu sesuaikan kode nya seperti gambar di bawah ini.

11. Lalu pada app.component.css kita buat script seperti gambar di bawah ini.

12. File pada app routing.module.ts ketikan kodenya seperti berikut:

13. Buka file login.component.ts dan sesuaikan kode menjadi seperti gambar di bawah ini. Pada kode dibawah ini terdapat kode alert untuk memberi peringatan jika email atau password belum dimasukkan atau salah.

14. Berikutnya buka file login.component.html seperti gambar di bawah ini. File ini berguna untuk tampilan pada halaman login nanti.

15. Tambahkan modul FormsModule pada app.module.ts agar [(ngModel)] dapat berjalan.

16. Buka broser masukan url localhost:4200 dan tampillanya akan seperti gambar di bawah ini. Terdapat peringatan untuk mengisi email dan password. Jika belum diisi atau pengisian salah maka tidak bisa masuk pada buku alamat dan tetap pada halaman login.

17. Jika login berhasil, klik tombol masuk dan masuk pada halaman buku alamat.

18. Buat file untuk buku alamat. Agar setelah login berhasil kita akan masuk pada halaman aplikasi buku alamat. Kita mulai isi kode pada file buku-alamat.component.css seperti gambar di bawah ini.

19. Buka file buku-alamat.component.html dan ketikkan kode seperti gambar di bawah ini untuk membuat tampilan pada halaman buku alamat.

20. 
21. 
22. 
23. 
24. 
25. 
1. 1. 1. 1. 1. 1. 1. 