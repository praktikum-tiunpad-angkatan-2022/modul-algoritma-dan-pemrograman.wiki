## Daftar Isi

- [Membuka Stream](#membuka-stream)
- [Membaca Data dari File](#membaca-data-dari-file)
- [Menulis ke File](#menulis-ke-file)
- [Karakter dan Tabel ASCII](#karakter-dan-tabel-ascii)

Dalam C++, library untuk melakukan input/ output didasarkan pada konsep *stream*. *Input stream* merupakan sumber dan *output stream* adalah tujuannya. Selain menerima input/ output dari terminal, kita juga dapat membaca dan menuliskan data ke file.

Untuk mengakses file, kita menggunakan *file stream*. Terdapat tiga tipe file stream, `ifstream` untuk input, `ofstream` untuk output, dan `fstream` untuk input dan output bersamaan.

Tambahkan header `fstream` untuk dapat menggunakan *file stream*.

```
#include <fstream>
```

## Membuka Stream

Untuk membaca apapun dari *file stream*, kita perlu membuka *stream*-nya terlebih dahulu. Cantumkan juga nama file yang akan dibaca.

```cpp
ifstream in_file;
in_file.open("input.txt");
```

Jika *stream* tidak dapat dibuat misalnya karena file nya tidak ada, kita dapat melakukan *error handling* dengan fungsi `fail()` sebagai berikut.

```cpp
ifstream in_file;
in_file.open("input.txt");

if (in_file.fail()) {
  cerr << "Error saat membuka file!" << endl;
  exit(1);
} else {
  // baca file di sini
}
```

Cara lain misalnya dengan fungsi `is_open()`

```cpp
if (in_file.is_open()) {
  // baca file di sini
} else {
  cout << "Tidak dapat membuka file!";
}
```

Ketika program berakhir, *stream* akan secara otomatis ditutup. Tetapi kita dapat menutup *stream* secara manual sebagai berikut.

```cpp
in_file.close();
```

## Membaca Data dari File

Untuk membaca data dari *file stream* sama seperti menggunakan `cin`.

```cpp
string nama;
double nilai;
in_file >> nama >> nilai;
```

Kita dapat memanfaatkan fungsi dalam header `<cctype>` untuk mengecek isi dari variabel.

```cpp
ifstream in("input.txt");
string s;
while (in >> s)
{
  if (isalpha(s[0]))
    cout << "Ini alfabet gan" << endl;
  else if (isdigit(s[0]))
    cout << "Ini angka kok" << endl;
  else
    cout << "Ini tipe lain?" << endl;
}
```

Beberapa fungsi dalam `<cctype>` sebagai berikut.

| Fungsi | Karakter yang diterima |
| --- | --- |
| isdigit | 0 ... 9 |
| isalpha | a ... z, A ... Z |
| islower | a ... z |
| isupper |  A ... Z |
| isalnum | a ... z, A ... Z, 0 ... 9 |
| isspace | whitespace (spasi, tab, newline, carriage return, form feed, vertical tab) |

Untuk membaca satu per satu karakter menggunakan fungsi `get()` sebagai berikut.

```cpp
char ch;
in_file.get(ch);
```

Untuk memproses seluruh karakter dalam file sebagai berikut.

```cpp
while(in_file.get(ch)) {
  // Proses datanya di sini
}
```

Untuk membaca satu baris teks, kita dapat menggunakan `getline`.

```cpp
string baris;
getline(in_file, baris);
```

Untuk memproses seluruh baris dalam file sebagai berikut.

```cpp
while(getline(in_file, baris)) {
  // Proses datanya di sini
}
```

## Menulis ke File

Untuk menulis ke file, kita dapat mendefinisikan variabel `ofstream` atau `fstream` lalu membukanya dengan fungsi `open()` ke file yang dituju. Operasi yang digunakan sama seperti `cout`.

```cpp
ofstream out_file;
out_file.open("output.txt");
out_file << nama << nilai << endl;
```

Untuk menulis hanya di akhir file, kita dapat menggunakan *stream indicator* `ios::app` ketika membuka *stream*.

```cpp
out_file.open("output.txt", ios::app);
```

Sama seperti `ifstream`, kita juga dapat menutup *stream* dalam `ofstream` secara manual sebagai berikut.

```cpp
out_file.close();
```

## Karakter dan Tabel ASCII

Pada dasarnya, setiap karakter pada komputer memiliki representasi numeriknya yang disebut ASCII code. Karakter huruf kapital dan huruf kecil juga memiliki nilai ASCII yang berbeda dari 0 - 127. Misalnya karakter `A` memiliki nilai desimal 65 sedangkan `a` memiliki nilai desimal 97.

Untuk mengetahui secara lengkap representasi karakter dan nilai ASCIInya disajikan pada tabel pada URL berikut.

[https://www.asciitable.com/](https://www.asciitable.com/)

Kita dapat melihat nilai ASCII dan mengonversinya ke char dan sebaliknya seperti berikut.

```cpp
cout << int('c') << endl; // 99
cout << char(104) << endl; // h
```