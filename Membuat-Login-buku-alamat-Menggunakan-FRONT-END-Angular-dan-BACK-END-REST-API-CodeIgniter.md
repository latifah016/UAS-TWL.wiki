# Welcome to the Project UAS-TWL wiki!
## Membuat Login buku alamat Menggunakan FRONT END Angular dan BACK END REST API CodeIgniter

1. Pertama membut folder untuk file login dan buku-alamatnya nanti. dengan mengitikan perintah `ng new admin-apl` Saat melakukan instalasi pastikan perangkat terhubung ke internet. Kemudian pilih Yes > CSS. <br><br>
![](https://github.com/latifah016/UAS-TWL/blob/master/01.PNG)

2. Kemudian masuk pada folder admin-apl dengan perintah “cd admin-apl” untuk membuat folder tambahan. Kemudian ketikkan perintah ng s - -open. <br><br>
![](https://github.com/latifah016/UAS-TWL/blob/master/02.PNG)

3. buat folder login, buku-alamat, detail-alamat, dialog-konfirmasi, material, tambah-alamat dalam NPM dengan perintah “ng g c (namafolder)” seperti gambar di bawah ini. <br><br>
![](https://github.com/latifah016/UAS-TWL/blob/master/03.PNG)

4. pilih template angular yang diinginkan. <br> <br>
![](https://github.com/latifah016/UAS-TWL/blob/master/04.PNG)

5. Sehingga isi folder didalam admin-apl akan menjadi seperti di bawah ini. <br> <br>
![](https://github.com/latifah016/UAS-TWL/blob/master/05.PNG)

6. Jalankan XAMPP terlebih dahulu untuk menjalankannya di browser. <br> <br>
![](https://github.com/latifah016/UAS-TWL/blob/master/06.PNG)

7. ketikkan perintah “ ng serve “ pada folder admin-apl untuk mengaktifkan halaman angular pada browser. <br> <br>
![](https://github.com/latifah016/UAS-TWL/blob/master/07.PNG)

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

20. Kemudian buka file buku-alamat.component.ts dan tambahkan pula kode seperti gambar di bawah ini.

21. Buat kode seperti gambar di bawah pada file detail-alamat.component.html untuk tampilan detail pada halaman buku alamat.

22. Masukan lagi kode seperti dibawah pada file detail-alamat.component.ts.

23. Membuat alert atau peringatan saat ingin menghapus data pada file dialog-konfirmasi.component.html seperti gambar di bawah ini.

24. Ketikan kode seperti di bawah pada file dialog-konfirmasi.component.ts.

25. Lengkapi kode seperti di berikut untuk menambah data user pada buku alamat kita buka file tambah-alamat.component.html

26. Tambahkan kode untuk file tambah-alamat.component.ts seperti berikut:

27. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3 , sebagai backend CI3 pada aplikasi buku alamat dan login. Lalu ekstraksi file aplikasi. Ubah nama folder menjadi rest-api. kemudian semua data-data dan restapi dijadikansatu folder dan tambahkan folder database.

28. Buka CMD pastika patch file pada project yang di buat, ketikan  perintah `ng g service api` untuk mebuat rest api, kemudia ubahlah file api.service.ts seperti berikut:

29. Buat database baru pada localhost/phpmyadmin di browser seperti gambar di bawah ini . Jangan lupa masukkan file pada folder database yang kita buat sebelumnya sebagai arsip pada github saat dipush.

30. Tampilan untuk menambah data user.

31. Tampilan setelah data disimpan akan muncul pada halaman buku alamat.

32. Tampilan pada menu detail.

33. Tampilan untuk mengedit data pada buku alamat.

34. Tampilaan Alert saat hendak menghapus data.

35. Tampilan ketika data berhasil di hapus dari buku alamat.


### 36. Selesai, Mohon maaf apabila ada kekurangan.... karena keterbatsan waktu dan ketidak pahamanan saya serta laptop yang tidak memadai. 