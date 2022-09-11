## Daftar Isi

- [Apa itu pemrograman?](#apa-itu-pemrograman)
- [Apa itu algoritma?](#apa-itu-algoritma)
  - [Pseudocode](#pseudocode)
- [Berkenalan dengan Lingkungan Pemrograman](#berkenalan-dengan-lingkungan-pemrograman)
- [Panduan Tugas](#panduan-tugas)

## Apa itu pemrograman?

Seberapa sering kamu menggunakan komputer? Pernahkah kamu berpikir bagaimana program komputer dibuat?

Komputer pada dasarnya merupakan sebuah mesin yang didesain untuk menyimpan data, berinteraksi dengan periferal yang terhubung, dan mengeksekusi program.

Program komputer menginstruksikan urutan langkah yang dibutuhkan untuk mengerjakan sebuah task pada komputer. Program yang nantinya dieksekusi oleh komputer disebut _software_.

Kegiatan dalam perancangan dan pengimplementasian suatu program komputer disebut sebagai _pemrograman_. Agar dapat dipahami oleh komputer, instruksi program disusun menggunakan bahasa yang dikhususkan untuk pemrograman, misalnya C++, Java, Python, dst.

[^ Kembali ke atas](#daftar-isi)

## Apa itu algoritma?

Agar program komputer dapat menghasilkan keluaran yang diinginkan dari sebuah permasalahan komputasi, diperlukan suatu algoritma.

Algoritma pada dasarnya merupakan urutan langkah sistematis yang tidak ambigu (_unambiguous_), dapat dieksekusi (_executable_), dan memiliki batasan (_terminating_).

- __Unambiguous__. Setiap instruksi harus secara jelas mendefinisikan apa yang dikerjakan dan apa langkah selanjutnya yang dilakukan.
- __Executable__. Langkah dan tujuan akhir secara praktik dapat dikerjakan. 
- __Terminating__. Memiliki batasan proses dalam mencapai hasil tertentu.

Algoritma juga perlu memiliki masukan (_input_) serta keluaran (_output_) yang terdefinisi dengan jelas sesuai tujuan dirancangnya program.

### Pseudocode

Kita dapat merancang algoritma melalui _pseudocode_ sebelum menuliskannya dengan bahasa pemrograman. Pseudocode merupakan deskripsi informal dari urutan langkah yang disusun untuk menyelesaikan permasalahan. Pseudocode dimaksudkan untuk dapat dengan mudah dipahami oleh manusia.

Contoh:

> Kamu diminta untuk menyelesaikan sebuah permasalahan investasi. Modal awal yang diberikan adalah Rp100.000,-. Setiap tahunnya, pemilik modal dipastikan akan memperoleh bunga sebesar 5%. Berapa tahun yang dibutuhkan agar saldo akhir berjumlah dua kali dari modal awal?

Untuk menyelesaikan masalah di atas, kita dapat menggunakan dua pendekatan. Pendekatan pertama yakni menghitung saldo secara berulang di setiap tahunnya. Sedangkan pada pendekatan kedua, kita dapat menggunakan rumus bunga berbunga (_compound interest_). Kedua pendekatan ini benar dan tidak menyalahi ciri algoritma.

Menggunakan pseudocode, kita dapat membuat urutan langkah untuk pendekatan pertama.

```
tahun = 0, saldo = 100000
while saldo < 200000
	tahun = tahun + 1
	bunga = saldo x 0.05 (atau 5% bunga)
	saldo = saldo + bunga
tahun merupakan hasilnya
```

Tidak terdapat aturan baku untuk membuat pseudocode. Selama dapat dibaca oleh manusia, pseudocode dapat memudahkan kita untuk menjelaskan logika dari algoritma yang kita rancang.

Secara umum, proses membuat program dapat dijabarkan sebagai berikut.

- Memahami masalah yang akan diselesaikan dan tujuan yang diharapkan
- Merancang dan mendeskripsikan algoritma
- Menguji algoritma dengan input sederhana
- Menerjemahkannya ke dalam bahasa pemrograman (dalam praktikum ini C++)
- Melakukan compiling dan pengetesan terhadap program

[^ Kembali ke atas](#daftar-isi)

## Berkenalan dengan Lingkungan Pemrograman

Dalam praktikum ini, kita akan spesifik menggunakan bahasa C++ untuk membuat program. Namun demikian, prinsip dasar dari setiap bahasa pemrograman adalah sama. C++ dipilih karena memiliki keseimbangan terhadap abstraksi pada bahasa tingkat tinggi dengan cara kerja sistem komputer di tingkat rendah.

C++ merupakan bahasa pemrograman tingkat tinggi yang pada awalnya dikembangkan oleh Bjarne Stroustrup pada tahun 1980-an. C++ digunakan dalam pengembangan sistem perangkat lunak, misalnya database dan sistem operasi serta sistem terbenam, yakni komputer untuk mengontrol perangkat misalnya mesin automobil atau robot.

__Compiler C++__ dibutuhkan untuk mentranslasikan deskripsi level tinggi (yakni source code C++) menjadi instruksi yang dapat dimengerti komputer.

Pada bagian berikutnya, kita akan mencoba menuliskan program sederhana dan menjalankannya via terminal.

- __Langkah 1__. Untuk memulai membuat program, kamu dapat membuka code editor (misalnya Visual Studio Code). Klik `File > Open Folder`, pilih folder yang nantinya akan digunakan untuk menyimpan source code mu.

-  __Langkah 2__. Ketik `Ctrl + N` untuk membuka tampilan editor untuk file baru. Sebagai permulaan, kita dapat membuat program sederhana yang menampilkan teks: "Hello World!" pada layar. Berikut merupakan kode yang dapat kamu copy ke editor.

  ```cpp
  #include <iostream>
  using namespace std;
  
  int main() {
    cout << "Hello World!" << endl;
    return 0;
  }
  ```

  Save file ini dengan nama `hello.cpp` dengan mengetikkan `Ctrl + S`.

- __Langkah 3__. Kamu telah berhasil membuat source code program C++. Namun kita perlu melakukan compiling dan mengeksekusi program ini untuk tahu hasilnya. Masih di code editor, ketikkan ``Ctrl + ` `` sehingga tab terminal akan terbuka. Untuk melakukan compiling kode menjadi program yang dapat dieksekusi, ketikkan command berikut di terminal.

  ```bash
  g++ hello.cpp -o hello
  ```

  Jika kamu perhatikan, akan ada file baru berekstensi .exe (atau file executable pada linux) di dalam folder program.

- __Langkah 4__. Kita dapat menjalankan program ini dengan mengetikkan command berikut di terminal.

  ```bash
  ./hello
  ```

  Kamu akan dapat melihat teks "Hello World!" yang muncul pada layar terminal. Selamat kamu telah berhasil membuat program dengan C++! 

Untuk mengetahui apa yang terjadi dengan source code yang kamu buat menjadi program yang dapat dijalankan, kita dapat melihat diagram berikut.

![git-flow](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/blob/master/images/cpp-flow.png?raw=true)

__Compiler__ akan mengubah source code menjadi __machine code__ yang dapat dipahami komputer. Namun, machine code ini perlu digabungkan dengan library C++ untuk mengeksekusi fungsi spesifik program, misalnya menampilkan ke layar. __Linker__ akan menyatukan machine code dari program mu dengan bagian yang dibutuhkan dalam library C++ dan melakukan _build_. Hasil build merupakan file program yang dapat dieksekusi.

[^ Kembali ke atas](#daftar-isi)

## Panduan Tugas

Pada setiap akhir praktikum, akan diberikan tugas yang perlu kamu kerjakan. Tugas ini akan diberikan via GitHub Classroom sehingga persiapan seperti pembuatan akun GitHub dan instalasi Git harus dilakukan sebelumnya. Silakan ikuti langkah di server Discord Praktikum Algoritma dan Pemrograman 2022 pada channel `#announcement` jika kamu belum melakukannya.

Ikuti panduan di bawah ini untuk menerima dan mengerjakan tugas.

- Perhatikan URL tugas yang diberikan asisten pada akhir pertemuan praktikum sesuai kelasmu. Kamu juga akan diberitahu mengenai deadline pengumpulan tugas (biasanya H-1 pertemuan selanjutnya pukul 23.59).

- Akses link tersebut. Untuk pertama kali, pilih identifier sesuai nama dan npm kamu. Kemudian klik tombol **Accept this assignment** pada laman yang muncul.

- Kamu akan diminta menunggu beberapa saat. Pada laman ini kamu juga dapat melihat deadline tugas. Lakukan reload laman untuk mendapat link repo.

- Klik link repo. Kamu akan diarahkan pada repo baru untuk tugas kamu. Lakukan clone agar kamu dapat mengerjakan secara local di komputermu.

  ```bash
  git clone <URL repositori tugas di GitHub>
  ```

- Baca dengan cermat `README` pada laman repo. Di sana akan dijelaskan secara rinci mengenai soal yang perlu kamu kerjakan.

  > **PENTING!** Isi juga identitasmu pada bagian yang diminta.

- Jika kamu telah memahami isi `README`, buka file-file soal yang kosong lalu buat program yang sesuai.

- Jalankan program kamu dan pastikan hasilnya sesuai output yang diminta. Jika terdapat input, urutan input harus sesuai.

- Penilaian tugas praktikum akan dilakukan secara otomatis sesuai test case yang disediakan asisten. Autograding akan dilakukan untuk setiap soal selain soal _freeform_. Untuk mengetahui bagaimana program kamu sesuai dengan spesifikasi yang diminta asisten, lakukan push source code kamu ke GitHub.
  
  Lakukan konfigurasi git terlebih dahulu di terminal.

  ```bash
  git config --global user.name "username_github_kamu"
  git config --global user.email "email_github_kamu"
  ```

  Jika sudah, lakukan push dengan command berikut.

  ```bash
  git add .
  git commit -m "menambah jawaban"
  git push -u origin main
  ```

- Setelah repo kamu push, coba perhatikan laman repo. GitHub akan menjalankan autograding workflow untuk menilai tugas kamu.

    | Simbol | Keterangan |
    | :----: | ---------- |
    | :yellow_circle: | autograding sedang berjalan.            |
    | :x: | sebagian atau seluruh test cases gagal. |
    | :heavy_check_mark: | seluruh test cases berhasil.            |

  > **PENTING!** Kesalahan output seperti adanya spasi tambahan akan menyebabkan jawaban gagal dicek GitHub.

- Kamu masih dapat mengubah file repo kamu dan push berkali-kali sampai seluruh test cases berhasil. Perhatikan pula deadline tugas karena keterlambatan pengumpulan juga akan mempengaruhi nilai.

[^ Kembali ke atas](#daftar-isi)