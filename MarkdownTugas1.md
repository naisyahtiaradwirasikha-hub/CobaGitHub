**LANGKAH-LANGKAH MEMBUAT REPOSITORY, MARKDOWN, PROFILE README, DAN JUGA FITUR-FITUR GITHUB**

**I. LANGKAH-LANGKAH MEMBUAT REPOSITORY**
1. Buka www.github.com , kemudian masuk ke Classroom yang kalian inginkan

![Tampilan GitHub](Images/image%20(1).png)

2. Klik tanda “+” di sebelah kanan atas dan klik “New repository”

![Tampilan New Repository](Images/image%20(2).png)

3. Akan muncul tampilan seperti ini, kemudian isi bagian repository name, description, dan aktif kan READ ME. Jika semua sudah seperti gambar, klik tombol “Create repository”.

![Tampilan Create Repository](Images/image%20(3).png)

4. Jika sudah, kembali ke beranda dan klik garis tiga di pojok kiri atas. Kemudian, pilih repository yang tadi sudah di buat. 

![Tampilan Create Repository](Images/image%20(4).png)

5. Akan muncul repository yang telah anda buat yang berarti anda berhasil buat repository.

![Tampilan Create Repository](Images/image%20(5).png)

**II. LANGKAH-LANGKAH MEMBUAT READ ME, MARKDOWN, DAN FITUR TAMBAH GAMBAR KE REPOSITORY**
**A. Cara Menambahkan Repository ke File untuk dimasukkan ke VSCode**
1. Buka “Anaconda Prompt”, lalu ketik “dir”.  Akan muncul seperti pada gambar.

![Tampilan Create Repository](Images/image%20(6).png)

2. Pilih folder penyimpanan yang di inginkan dengan cara mengetik ‘ cd “nama file” ‘

![Tampilan Create Repository](Images/image%20(7).png)

3. Kembali ke GitHub dan salin kode repository seperti pada gambar.

![Tampilan Create Repository](Images/image%20(8).png)

4. Selanjutnya, kembali ke Anaconda prompt dan ketik “git clone ‘Tempel liink repository tadi’ “ seperti pada gambar.

![Tampilan Create Repository](Images/image%20(9).png)

5. Selanjutnya, ketik “dir” dan pilih folder repository yang tadi telah di buat, dengan cara mengetik “cd ‘nama repository’ “ seperti pada gambar. lalu ketik, “git config --global user.email"(ketik email yang anda gunakan)” “. Kemudian ketik “ git init “.

![Tampilan Create Repository](Images/image%20(10).png)

**B. Langkah Membuat READ ME**
1. Tahap selanjutnya, buka VSCode dan klik menu file di pojok kiri atas lalu klik Open folder.

![Tampilan Create Repository](Images/image%20(11).png)

2. Pilih folder repository yang sudah anda buat tadi dengan cara menekan file dan menekan select data.

![Tampilan Create Repository](Images/image%20(12).png)

3. Tahap selanjutnya klik README.md dan isi profil READ ME sesuai yang anda inginkan.

![Tampilan Create Repository](Images/image%20(13).png)

4. Klik file  di pojok kiri atas dan klik save atau bisa langsung dengan ctrl + s.

![Tampilan Create Repository](Images/image%20(14).png)

**C. Langkah Membuat MARKDOWN dan   Fitur Tambah Gambar Ke Repository**
1. Klik New File dan beri nama pada file markdown tersebut

![Tampilan Create Repository](Images/image%20(15).png)

2. klik New Folder dan buat serta berikan nama pada folder untuk mengupload file gambar jika markdown ingin memakai gambar, gunanya agar github orang lain dapat melihat gambar anda. 

![Tampilan Create Repository](Images/image%20(16).png)

3. Kemudian, buka folder image pada komputer dan pindahkan gambar yang ingin di taruh di repository

![Tampilan Create Repository](Images/image%20(17).png)

4. Kembali ke VSCode dan ketik apapun yang anda inginkan serta panggil gambar dengan cara mengetik ![keterangan gambar](nama file gambar yang ingin ditaruh) . akan muncul tampilan seperti di bawah ini.

![Tampilan Create Repository](Images/image%20(18).png)

5. Jika sudah, save file dengan cara klik file di kiri pojok atas dan klik Save atau bisa ctrl+s.

![Tampilan Create Repository](Images/image%20(19).png)

6. Jika sudah, buka anaconda prompt, masuk dulu ke folder project anda dengan cara mengetik cd (folder project anda). setelah itu ketik git add . lalu, git commit -m "link code repository". dan yang terakhir ketik git push origin main (jika menggunakan gambar). jika tidak menggunakan gambar cukup ketik git push 

7. Setelah itu, buka repository GitHub dan cek apakah sudah terupload atau belum. Selesai 