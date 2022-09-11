## Daftar Isi

- [Pengenalan Bahasa C++](#pengenalan-bahasa-c)
  - [Analisis Program "Hello World!"](#analisis-program-hello-world!)
  - [Header Files](#header-files)
  - [Statement](#statement)
  - [Komentar](#komentar)
  - [Error](#error)
- [Variabel](#variabel)
  - [Pendefinisian Variabel](#pendefinisian-variabel)
  - [Tipe Data Fundamental](#tipe-data-fundamental)
  - [Literal](#literal)
  - [Assignment Statement](#assignment-statement)
  - [Konstanta](#konstanta)
  - [Operator Aritmatika](#operator-aritmatika)
- [Input dan Output](#input-dan-output)
  - [Standard Output (cout)](#standard-output-cout)
  - [Standard Input (cin)](#standard-input-cin)

## Pengenalan Bahasa C++

### Analisis Program "Hello World!"

Untuk dapat memahami bagaimana program C++ diterjemahkan, mari lihat kembali source code program "Hello World" dan pecah menjadi beberapa bagian.

```cpp
#include <iostream>

using namespace std;

int main()
{
	cout << "Hello World!" << endl;
	return 0;
}
```

- ```cpp
  #include <iostream>
  ```

  Baris ini akan meminta compiler untuk menyisipkan library/ _file header_ `iostream`. Library `iostream` merupakan library standar C++ yang memiliki fungsi input dan output. Dalam kasus program ini, `cout` merupakan _stream object_ yang membutuhkan pemanggilan library `iostream` sehingga nantinya teks "Hello World!" dapat ditampilkan di layar.

- ```cpp
  using namespace std;
  ```

  Bagian ini akan meminta compiler untuk menggunakan "standard namespace". _Namespace_ merupakan mekanisme untuk menghindari konflik penamaan dalam program yang besar.

- ```cpp
  int main()
  {
      ...
      return 0;
  }
  ```

  Blok kode ini mendefinisikan sebuah fungsi bernama `main` yang mengembalikan sebuah nilai bertipe `int` atau integer dengan nilai 0 (mengenai tipe data akan dijelaskan lebih lanjut). `main` adalah entrypoint program sehingga eksekusi pertama dilakukan di baris pertama fungsi ini. Jika eksekusi program telah sampai di `return 0`, maka program telah sukses dieksekusi dan tidak ada error yang muncul. Setiap program C++ harus menyertakan fungsi `main` di dalamnya.

  Fungsi akan dijelaskan di segmen modul yang berbeda. Namun sebagai pengenalan, fungsi atau _function_ merupakan kumpulan instruksi pemrograman yang memiliki tujuan spesifik. Pada kode di atas, tubuh fungsi `main` merupakan bagian yang dilingkupi kurung kurawal `{ }` .

- ```cpp
  cout << "Hello World!" << endl;
  ```

  Baris ini akan menampilkan/ mencetak teks __"Hello World!"__ pada layar terminal komputer kamu. Kamu bisa mengubah teks di antara operator `<<` atau _insertion operator_. Teks atau _string_ perlu diapit dengan tanda petik ganda `""`.

  Ingat bahwa baris ini tetap berada dalam tubuh fungsi `main` untuk dapat dieksekusi.

### Header Files

C++ memiliki beragam library standar yang berisi header file built-in dan berguna dalam pembuatan program. Namun perlu diingat library disisipkan di awal sebagai _preprocessor directive_ dengan `#include` sebagai _directive_-nya.

Beberapa contoh library dasar C++ beserta kegunaannya ditampilkan sebagai berikut.

- `<iostream>` - Berisi fungsi standar untuk input-output. Fungsi di dalamnya dapat mengambil input dari pengguna dan mencetak output ke layar.
- `<iomanip>` - Berisi manipulator output. Output yang dicetak dapat dimanipulasi menggunakan fungsi di library ini (misalnya mengubah format angka desimal dengan maksimal menampilkan 2 angka di belakang koma).
- `<cmath>` - Berisi fungsi operasi matematika umum. Sebagai contoh `sqrt` (akar kuadrat), `pow` (pangkat/ eksponen), `cos` (cosinus), dan lainnya.  
- `<string>` - Berisi fungsi untuk memanipulasi `string`, yakni tipe data berupa kumpulan karakter.

Header file di atas tidak perlu kamu hapalkan semua di awal karena kita akan menggunakannya seiring kamu mempelajari materi di modul ini.

### Statement

Statement merupakan baris instruksi spesifik yang akan dieksekusi dalam program. Berbeda dengan bahasa pemrograman seperti Python atau Go, statement dalam bahasa C++ perlu diakhiri oleh tanda titik koma/ _semicolon_ `;` 

### Komentar

Komentar atau _comment_ merupakan teks bebas yang tidak akan dieksekusi dalam program. Komentar berguna untuk memberikan penjelasan terhadap bagian kode yang dianggap kompleks sehingga kamu atau orang lain dapat memahami kode yang ditulis dengan mudah. Kamu dapat menambahkan komentar dengan dua cara, menuliskannya dalam satu baris atau beberapa baris.

#### Komentar Single Line

Komentar ini hanya bekerja pada satu baris. Komentar single line diawali dengan simbol `//`. Semua karakter yang ada di belakang simbol `//` akan diabaikan selama dalam baris yang sama.

```cpp
// Ini contoh komentar single line

cout << "Hey Jude"; // mencetak teks
```

#### Komentar Multi Line

Komentar ini dapat menampung teks di lebih dari satu baris. Komentar multi line perlu disisipkan dalam pasangan simbol `/*` dan `*/`. Semua karakter di antara kedua simbol tersebut akan diabaikan.

```cpp
/* Ini contoh komentar multi line
Komentar yang lebih detail dan panjang
dapat dituliskan di sini
*/
```

### Error

Bahasa pemrograman seperti C++ mengikuti aturan penulisan baku (_syntax_) untuk menulis kode program. Ketika terjadi error dalam program C++, compiler tidak akan berusaha menebak yang diinginkan pemrogram dan bisa jadi akan langsung menampilkan pesan error. Kemampuan untuk mengidentifikasi dan menangani error pada program yang dibuat merupakan hal yang wajib dimiliki oleh setiap programmer manapun. Untuk memahami error pada program C++, kita dapat mencoba memodifikasi program "Hello World" yang telah kita buat sebelumnya.

#### Compile-time Error

Compile-time error atau syntax error terjadi jika compiler menemukan kesalahan kode program akibat menyalahi sintaks. Error ini akan membuat program tidak dapat dicompile. Compiler akan melaporkan sebanyak mungkin error yang dapat ditemukan dan harus diperbaiki sebelum dicompile kembali.

```cpp
// Kesalahan penulisan `cout`
cot << "Hello World!" << endl;
// Tidak terdapat kutip di akhir string
cout << "Hello World! << endl;
// Insertion operator seharusnya `<<`
cout << "Hello World!" < endl;
```

#### Runtime error

Runtime error terjadi jika secara kode yang ditulis telah sesuai sintaks, namun tidak menjalankan tujuan yang semestinya. Compiler tidak dapat menemukan error dan program tetap berhasil dicompile. Runtime error dapat menyebabkan program berhenti dieksekusi akibat munculnya _exception_, yakni sinyal penghentian paksa terhadap eksekusi program oleh prosesor (misalnya `cout << 1 / 0;` yang menghasilkan "divide by zero" exception. Pada sebagian kasus, compiler dapat memberikan warning pada runtime error yang dapat diidentifikasi.

```cpp
// Seharusnya "Hello World"
// Karena tidak sesuai tujuannya, ini disebut runtime error
cout << "Hollo WOrld!" << endl;
```

[^ Kembali ke atas](#daftar-isi)

## Variabel

Untuk dapat melakukan fungsi komputasi, program haruslah dapat menyimpan nilai untuk dapat digunakan kembali. Variabel, mirip dalam matematika, digunakan untuk menyimpan data yang nilainya dapat diubah sepanjang program berjalan.

### Pendefinisian Variabel

Variabel merupakan lokasi penyimpanan pada program komputer. Setiap variabel memiliki nama dan menyimpan nilai. Ibaratkan sebuah tempat parkir, terdapat _identifier_ unik pada setiap slot parkir (misalnya "G051") serta slot parkir tersebut dapat ditempatkan sebuah kendaraan.

Sebuah slot parkir hanya memperbolehkan satu jenis kendaraan yang dapat menempati slot tersebut. Hal ini juga berlaku dalam variabel di C++. Di dalam variabel, kita tidak hanya dapat menyimpan bilangan/ angka, namun juga teks, karakter, dan lainnya. Dalam hal ini, variabel akan tertaut pada suatu tipe data spesifik yang nantinya dapat memuat nilai.

Kita dapat __mendefinisikan__ suatu variabel dengan statement sebagai berikut.

```
<tipe_data> <identifier>
```

```cpp
int luas_persegi; // mendefinisikan variabel luas_persegi dengan tipe data int (integer/ bilangan bulat)
```

Kita dapat mendefinisikan banyak variabel sekaligus dengan tipe data yang sama dengan memisahkannya menggunakan koma `,`

```
<tipe_data> <identifier_variabel_1>, <identifier_variabel_2>, ...
```

```cpp
int panjang, lebar, tinggi;
```

Agar variabel dapat langsung memiliki nilai ketika didefinisikan, kita dapat lakukan __inisialisasi__ variabel.

```cpp
// inisialisasi dalam baris berbeda
int panjang = 10;
int lebar = 3;
```

```cpp
int panjang = 10, lebar = 3; // inisialisasi dalam baris yang sama
```

#### Aturan Identifier

Dalam C++, kita tidak bisa sembarang menentukan identifier. Identifier yang tidak valid dapat menyebabkan error dalam program. Aturan pembuatan identifier yang valid adalah sebagai berikut.

- Identifier dapat mengandung satu atau lebih huruf, digit, atau underscore `_`
- Identifier tidak boleh mengandung spasi atau tanda baca lain.
- Identifier harus dimulai dengan huruf atau underscore `_`
- Identifier bersifat case-sensitive, sehingga `luas_persegi` dengan `LUAS_persegi` akan dianggap identifier variabel yang berbeda.

Terdapat beberapa kata/ _keyword_ yang tidak boleh dipakai sama sekali untuk dijadikan identifier. Keyword berikut telah dipesan (_reserved_) karena mengandung makna bagi compiler dan bagian dari sintaks C++.

|            |          |            |            |            |            |
| :----: | :----: | :----: | :----: | :----: | :----: |
| `alignas` | `alignof` | `and`    | `and_eq` | `asm` | `auto` |
| `bitand` | `bitor` | `bool` | `break` | `case` | `catch` |
| `char` | `char16_t` | `char32_t` | `class` | `compl` | `const` |
| `constexpr` | `const_cast` | `continue` | `decltype` | `default` | `delete` |
| `do` | `double` | `dynamic_cast` | `else` | `enum` | `explicit` |
| `export` | `extern` | `false` | `float` | `for` | `friend` |
| `goto` | `if` | `inline` | `int` | `long` | `mutable` |
| `namespace` | `new` | `noexcept` | `not` | `not_eq` | `nullptr` |
| `operator` | `or` | `or_eq` | `private` | `protected` | `public` |
| `register` | `reinterpret_cast` | `return` | `short` | `signed` | `sizeof` |
| `static` | `static_assert` | `static_cast` | `struct` | `switch` | `template` |
| `this` | `thread_local` | `throw` | `true` | `try` | `typedef` |
| `typeid` | `typename` | `union` | `unsigned` | `using` | `virtual` |
| `void` | `volatile` | `wchar_t` | `while` | `xor` | `xor_eq` |

### Tipe Data Fundamental

Tipe data menunjukkan jenis dan ukuran data yang akan dialokasikan prosesor di dalam memori. Sebuah variabel dengan tipe data `int` tidak dapat menampung nilai dengan jenis `double` karena berbeda jenis dan ukuran alokasi memorinya.

Terdapat tiga kelompok tipe data dalam C++, tipe data fundamental, tipe data turunan, dan tipe data _user defined_. Tipe data fundamental merupakan tipe yang diimplementasikan langsung dalam bahasa C++ dan merepresentasikan unit penyimpanan paling dasar yang perlu dipahami.

#### Tipe Karakter

Tipe ini merepresentasikan sebuah karakter (misal `A`, `$`). Pada dasarnya, setiap karakter misalnya huruf dalam alfabet atau simbol memiliki kode pada tabel ASCII berukuran 1 byte. `string` disusun atas kumpulan karakter.

| Tipe             | Ukuran Memori  |
| ---------------- |  -------------- |
| `char`            | 1 byte atau 8 bits |

#### Tipe Bilangan Bulat (Integer)

Tipe ini ditujukan untuk menyimpan nilai numerik yang tidak memiliki nilai pecahan/ bilangan bulat (misal `2`, `100`, `-4500`). Tabel berikut menunjukkan beragam tipe data untuk integer beserta ukurannya.

| Tipe             | Jangkauan Nilai                                              | Ukuran Memori  |
| ---------------- | ------------------------------------------------------------ | -------------- |
| `int`            | –2,147,483,648 … 2,147,483,647                               | 4 bytes        |
| `unsigned int`   | 0 … 4,294,967,295                                            | 4 bytes        |
| `short`          | –32,768 … 32,767                                             | 2 bytes        |
| `unsigned short` | 0 … 65,535                                                   | 2 bytes        |
| `long long`      | –9,223,372,036,854,775,808 … 9,223,372,036,854,775,807       | 8 bytes        |
| `long`           | Bergantung pada compiler, berukuran tidak lebih kecil dari `int` atau sama dengan `long long` | 4 atau 8 bytes |

Tipe data integer memiliki dua variasi, __signed__ atau __unsigned__. Unsigned tidak dapat menyimpan nilai negatif, namun ukuran yang disimpan dua kali lebih besar dibanding signed.

#### Tipe Bilangan Real (Floating-point)

Tipe ini ditujukan untuk menyimpan nilai numerik yang memiliki nilai pecahan (misal `3.14`, `-42.287`, `0.0046`). Tabel berikut menunjukkan beragam tipe data untuk floating-point beserta ukurannya.

| Tipe             | Jangkauan Nilai                                              | Ukuran Memori  |
| ---------------- | ------------------------------------------------------------ | -------------- |
| `double`            | ±10<sup>308</sup> | 8 bytes       |
| `float`       | ±10<sup>38</sup>                           | 4 bytes        |

#### Tipe Boolean

Tipe data `bool` merepresentasikan salah satu dari dua nilai logika, yakni `true` atau `false`.

### Literal

Literal merupakan data yang merepresentasikan nilai tetap dan tidak diubah oleh program. Kita dapat menggunakan literal langsung pada program atau disimpan dalam variabel.

| Jenis                    | Contoh                     | Tipe Default   |
| ------------------------ | :------------------------- | :------------- |
| Bilangan bulat           | `7, 0, -1, dll`            | int            |
| Bilangan real (floating) | `74.82, -21.9, 0.003, dll` | double         |
| Karakter                 | `‘Y’, ‘9’, ‘$’, dll`       | char           |
| String                   | `“Informatika”`            | const char[11] |

#### Integer

Merupakan literal untuk bilangan bulat.

- __Desimal__ - untuk bilangan basis 10. Misalnya `7`, `-41`.
- __Oktal__ - untuk bilangan basis 8. Perlu diawali dengan angka "0" diikuti bilangan oktal. Misalnya `034`, `051`.
- __Heksadesimal__ - untuk bilangan basis 16. Perlu diawali dengan "0x" diikuti bilangan heksadesimal. Misalnya `0x5a`, `0x1b4`

#### Floating-point

Merupakan literal untuk bilangan pecahan atau eksponensial. Ditulis dengan menggunakan pemisah tanda titik `.`

Misalnya `-3.8`, `1.312`, `0.42E-4`

#### Karakter

Merupakan literal untuk karakter. Ditulis dengan mengapit karakter dengan tanda petik satu.

Misalnya `'A'`, `'r'`, `'8'`, `'#'`

#### Escape Sequence

Terdapat beberapa karakter yang tidak dapat diketik langsung ataupun memiliki makna khusus pada C++. Misalnya new line (enter), backslash, dan lainnya. Berikut merupakan escape sequence dalam bahasa C++.

| Escape Sequence | Karakter        |
| --------------- | :-------------- |
| `\b`            | Backspace       |
| `\f`            | Form feed       |
| `\n`            | Newline         |
| `\r`            | Return          |
| `\t`            | Tab horizontal  |
| `\v`            | Tab vertikal    |
| `\\`            | Backslash       |
| `\’`            | Tanda petik     |
| `\”`            | Tanda petik dua |
| `\?`            | Tanda tanya     |
| `\0`            | Karakter null   |

#### String

String merupakan kumpulan satu atau lebih karakter. Misalnya `"Hello"` merupakan string berupa gabungan 5 karakter. Literal string diapit oleh tanda petik dua `""`.

### Assignment Statement

Assignment statement digunakan untuk mengubah nilai pada variabel. Mirip seperti inisialisasi variabel, namun kita tidak menuliskan kembali tipe data variabelnya.

```cpp
int panjang, lebar, luas;
panjang = 12;
lebar = 8;
panjang = panjang + 4; // panjang = 16
luas = panjang * lebar; // luas = 128

string bentuk;
bentuk = "persegi panjang"; // bentuk = "persegi panjang"
```

### Konstanta

Konstanta merupakan variabel yang nilainya tidak dapat diubah. Identifier konstanta biasanya ditulis dengan huruf kapital untuk membedakannya dengan variabel biasa.

```cpp
const double PI = 3.1415;
PI = 3; // ERROR! Konstanta tidak dapat diubah.
```

### Operator Aritmatika

Untuk melakukan operasi matematika, kita dapat menggunakan operator aritmatika untuk melakukan operasi seperti penjumlahan, pengurangan, pembagian pada data numerik. Beberapa operator menggunakan simbol yang sama pada matematika (penjumlahan dengan simbol `'+'`, pengurangan dengan `'-'`, dst). Operator-operator aritmatika pada bahasa C++ adalah sebagai berikut.

| Simbol | Operasi                                               | Contoh  |
| :----: | ----------------------------------------------------- | :-----: |
|   +    | Penjumlahan dua operan                                | `a + b` |
|   -    | Pengurangan dua operan                                | `a - b` |
|   *    | Perkalian dua operan                                  | `a * b` |
|   /    | Pembagian dua operan                                  | `a / b` |
|   %    | Menghitung sisa pembagian dua operan (operasi modulo) | `a % b` |

[^ Kembali ke atas](#daftar-isi)

## Input dan Output

Kita dapat membuat program yang dinamis dan interaktif dengan mengambil input dari pengguna (dari keyboard) dan mencetak hasil komputasinya di layar terminal. Operasi input-output pada C++ menggunakan abstraksi bernama __streams__ dari library `<iostream>`. Stream yang umum digunakan adalah `cout` untuk output dan `cin` untuk input.

> Dikarenakan `cin` dan `cout` berada pada namespace `std` pada library `<iostream>`, kita perlu menuliskan namespace beserta object stream di dalamnya. Misalnya untuk mencetak teks pada layar maka akan ditulis:
>
> ```cpp
> std::cout << "Hello World!";
> ```
>
> Kita dapat mempercepat penulisan dengan menyisipkan `using namespace std` setelah directive `#include` sehingga untuk mencetak teks hanya perlu menulis:
>
> ```cpp
> cout << "Hello World!";
> ```

### Standard Output (cout)

Output standar dapat kita akses di layar melalui terminal/ konsol dengan stream object `cout`. Data yang ingin dicetak ditulis setelah insertion operator `<<`

```cpp
string x = "cpp";
cout << "Contoh output";  // mencetak "Contoh output" ke layar
cout << 12;               // mencetak "12" ke layar
cout << x;                // mencetak "cpp" ke layar
```

Perlu diperhatikan bahwa data yang masuk ke stream akan dicetak sebagaimana adanya tanpa spasi ataupun newline. Sehingga yang akan ditampilkan di layar adalah sebagai berikut.

```
Contoh output12cpp
```

 Operasi insertion beruntun `<<` dapat disatukan dalam satu statement.

```cpp
int usia = 18;
cout << "Halo, " << "usia saya saat ini adalah " << usia << " tahun.";
```

```
Halo, usia saya saat ini adalah 18 tahun.
```

Untuk mencetak line break (baris baru), kita dapat menyisipkan escape sequence newline pada bagian yang membutuhkan line break.

```cpp
cout << "Ini baris pertama\n"
     << "Ini baris kedua\n"
     << "Ini baris ketiga";
```

```
Ini baris pertama
Ini baris kedua
Ini baris ketiga
```

Kita juga dapat memanfaatkan `endl` manipulator untuk membuat newline (Tidak disarankan digunakan).

```cpp
cout << "Ini baris pertama" << endl;
cout << "Ini baris kedua" << endl;
```

```
Ini baris pertama
Ini baris kedua
```

Namun perlu diketahui penggunaan `endl` akan menghapus buffer stream dan dapat menciptakan overhead seperti delay. Cukup gunakan `\n` untuk newline.

#### Output terformat

Kita dapat membuat bilangan desimal yang dicetak hanya mempertahankan n-digit di belakang koma menggunakan manipulator `std::fixed` dan `std::setprecision(n)`. Untuk menggunakan manipulator, tambahkan header `<iomanip>` di awal program.

```cpp
#include <iomanip>
```

```cpp
double berat = 125.65703, lebar = 20.8321;
cout << fixed << setprecision(2) << "Berat: " << berat << '\n';
cout << setprecision(3) << "Lebar: " << lebar << '\n';
```

```
Berat: 125.66
Lebar: 20.832
```

Untuk menampilkan output seperti tabel, kita dapat memanfaatkan manipulator `std::setw(n)` untuk memesan n-spasi.

```cpp
  cout << "| Nama Barang |  Harga  |\n";
  cout << "|" << setw(14) << "Pulpen |" << setw(9) << 3000 << "|\n";
  cout << "|" << setw(14) << "Buku |" << setw(9) << 5000 << "|\n";
  cout << "|" << setw(14) << "Pensil |" << setw(9) << 2500 << "|\n";
```

```
| Nama Barang |  Harga  |
|      Pulpen |     3000|
|        Buku |     5000|
|      Pensil |     2500|
```

### Standard Input (cin)

Input standar dapat diakses via keyboard dengan stream object `cin`. Input yang diterima dari pengguna akan disimpan ke dalam variabel sehingga dapat diproses. Variabel yang menampung data input ditulis setelah extraction operator `>>`

```cpp
int umur;
cin >> umur;
```

Program akan memunculkan prompt dan menunggu input ditulis. Input kemudian dapat ditransmisikan ke program setelah pengguna menekan tombol `Enter` .

Operasi extraction beruntun `>>` dapat disatukan dalam satu statement.

```cpp
int a, b;
cin >> a >> b;
```

Hal ini akan memasukkan input ke variabel a dan b. Segala bentuk whitespace (spasi atau newline/ `Enter`) dapat memisahkan operasi input.

```
4 8
```

Input di atas akan meng-assign variabel a dengan 4 dan variabel b dengan 8.

#### Menginput suatu kalimat berspasi

Dikarenakan spasi akan memotong input, maka operasi input pada string dapat menggunakan fungsi `getline` yang mengambil `cin` sebagai argumen pertama dan variabel bertipe string pada argumen kedua.

```cpp
string nama;
getline(cin, nama); // input: "Bjarne Stroustrup"
// nama = "Bjarne Stroustrup"
```

Jika ingin menggunakan `cin >> ` dengan `getline` pada suatu program yang sama, disarankan agar menjalankan `cin.ignore()` sebelum melakukan `getline`

```cpp
int umur;
string nama;

cin >> umur;  // input: 10
cin.ignore();
getline(cin, nama); // input: "Bjarne Stroustrup"
// umur = 10
// nama = "Bjarne Stroustrup"
```

[^ Kembali ke atas](#daftar-isi)
