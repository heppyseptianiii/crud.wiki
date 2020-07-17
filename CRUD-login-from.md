langkah-langkah menambahkan CRUD pada login form berdasarkan login form pertemuan sebelumnya

1. Pada file models/M_user Tambahkan fungsi getUser ,
saveUser ,
updateUser ,
deleteUser .
![](https://user-images.githubusercontent.com/62324524/87819137-f25bb480-c895-11ea-9a6b-bf796094bb97.png)
2.  Buat controller login pada file Controllers/login dan sesuaikan codingan seperti dibawah
![](https://user-images.githubusercontent.com/62324524/87819139-f2f44b00-c895-11ea-9edb-f6d6330bc1c3.png)


3. Tambahkan fungsi add_new, save, edit, updateData, delete pada controller/user dan sesuaikan codinganya
![](https://user-images.githubusercontent.com/62324524/87819140-f38ce180-c895-11ea-9d14-77eaf8468fff.png)

4. Isikan code pada views/user_form seperti dibawah ini
![](https://user-images.githubusercontent.com/62324524/87819141-f4257800-c895-11ea-8972-96a26f776177.png)

5. pada views/user_view sesuaikan codingan seperti berikut
![](https://user-images.githubusercontent.com/62324524/87819143-f4257800-c895-11ea-87a4-655991dedefd.png)



6. Buat file user_view_edit.php pada folder views  dan  buat codingan seperti berikut

![](https://user-images.githubusercontent.com/62324524/87819144-f4be0e80-c895-11ea-9b3a-2c38aa3db8c2.png)
7. Buat file user_tambah_data.php pada folder views dan buat codingan seperti berikut

![](https://user-images.githubusercontent.com/62324524/87819116-ed970080-c895-11ea-8e4f-a716fb679841.png)

## Hasil :

Halaman Berhasil Login  

![](https://user-images.githubusercontent.com/62324524/87819123-ef60c400-c895-11ea-9d10-2ea2026ee271.png)
Halaman Tambah data  
![](https://user-images.githubusercontent.com/62324524/87819125-eff95a80-c895-11ea-8a19-b7ba0f23e616.png)

Halaman Utama setelah kita menambahkan data  
![](https://user-images.githubusercontent.com/62324524/87819127-eff95a80-c895-11ea-9277-9690ff69e8d8.png)

Halaman Edit data  
![](https://user-images.githubusercontent.com/62324524/87819128-f091f100-c895-11ea-9515-5f7c1ab71c85.png)

Halaman utama setelah kita mengedit sebuah data  

![](https://user-images.githubusercontent.com/62324524/87819130-f12a8780-c895-11ea-9c76-277307a7b9fb.png)
Alert delete data  
![](https://user-images.githubusercontent.com/62324524/87819132-f1c31e00-c895-11ea-9043-d1a7af462fce.png)

Halaman utama setelah kita hapus salah satu data 
![](https://user-images.githubusercontent.com/62324524/87819134-f1c31e00-c895-11ea-86a7-ce027ed658b2.png)