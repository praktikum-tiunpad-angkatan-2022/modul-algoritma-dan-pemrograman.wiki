## Daftar Isi

* [Pengenalan Fungsi](#pengenalan-fungsi)
  * [Pengertian Fungsi](#pengertian-fungsi)
  * [Tujuan Fungsi](#tujuan-fungsi)
* [Pendefinisian Fungsi](#pendefinisian-fungsi)
* [Prototype Fungsi](#prototype-fungsi)
* [Parameter Fungsi](#parameter-fungsi)
  * [Pass by Value](#pass-by-value)
  * [Pass by Reference](#pass-by-reference)
* [Pemanggilan Fungsi](#pemanggilan-fungsi)
* [Jenis Fungsi](#jenis-fungsi)
  * [Value-returning Function](#value-returning-function)
  * [Non Value-returning Function](#non-value-returning-function)

## Pengenalan Fungsi

Setelah beberapa kali mengikuti praktikum, kamu mungkin setidaknya pernah mencoba menggunakan _function_ saat membuat program. Fungsi merupakan hal dasar yang membangun suatu program yang kompleks. Bayangkan ada suatu program pemesanan makanan yang memanfaatkan banyak fungsi, seperti fungsi untuk input antrian pelanggan, memilih menu, menghitung total harga, dan lainnya. Fungsi-fungsi ini menjalankan tugas-tugas spesifiknya secara terpisah dengan fungsi lain sehingga suatu proses kompleks dapat dibagi menjadi proses-proses yang lebih kecil. 

### Pengertian Fungsi

Fungsi adalah suatu blok perintah untuk melakukan tugas spesifik yang dapat menerima _input_, memprosesnya, lalu mengembalikan _output_. 

Secara umum, fungsi dibedakan menjadi dua, yakni fungsi _Standard Library_ dan fungsi yang dibuat pengguna (_user-defined_). **Fungsi _Standard Library_** adalah fungsi _default_ yang telah disertakan dalam _library_ standar, contohnya adalah fungsi `pow()` dan `sqrt()` yang terdapat pada _library_ <math.h>. Sedangkan **fungsi yang dibuat oleh pengguna** (_user-defined_) adalah fungsi yang tidak didefinisikan sebelumnya pada _Compiler_ dan dibuat khusus oleh programmer untuk mencapai tujuan tertentu.

Selain itu, pada bagian selanjutnya kita juga akan membahas fungsi yang mengembalikan nilai (_value-returning_) dan fungsi yang tidak mengembalikan nilai (_non value-returning_).

### Tujuan Fungsi

* Membuat program menjadi lebih modular. Dengan kata lain, fungsi yang sudah didefinisikan dapat dipanggil kembali sehingga kode **tidak ditulis berulang kali**.
* Meningkatkan _readability_ suatu _source code_. Kode yang kompleks dan memiliki alur yang rumit sulit dipahami oleh programmer lain sehingga perlu dibagi menjadi bagian-bagian kecil.
* Memudahkan saat dibutuhkan penambahan fitur baru pada program.
* Memudahkan proses _debugging_ atau perbaikan program karena _scope_ pencarian dapat dibatasi hanya pada bagian yang terdapat _bug_ saja.

## Pendefinisian Fungsi

Sebelum fungsi dapat digunakan dan bisa dipanggil, perlu dilakukan pendefinisan terlebih dahulu. **Pendefinisian** ditujukan untuk mendefinisikan apa yang fungsi tersebut lakukan ketika fungsi tersebut dipanggil.

Berikut adalah sintaks untuk melakukan pendefinisan fungsi:

    <return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...)
    {
        statement;
        statement;
        ...
        ...
        ...
    }
    

Berikut adalah contoh fungsi untuk mencetak string **"Teknik Informatika 2022 Universitas Padjadjaran"**:

```cpp
#include <iostream>
using namespace std;

// Pendefinisian fungsi
void cetak() {
    cout << "Teknik Informatika 2022 Universitas Padjadjaran";
}
 
int main() {
    cetak();
}
```

## Prototype Fungsi

Selain menggunakan pendefisian langsung seperti cara sebelumnya, fungsi juga dapat dibuat dengan prototype. **Prototype fungsi** (atau biasa disebut _interface_ fungsi) adalah deklarasi dari sebuah fungsi tanpa definisinya. Deklarasi sebuah fungsi berisi return type, nama fungsi, dan parameter dari fungsi tersebut. Penggunaan prototype bertujuan untuk mempersingkat penulisan fungsi sebelum fungsi utama dari suatu program. Dengan kata lain, prototype memungkinkan pendefinisian fungsi dilakukan pada bagian akhir dari kode program.

Untuk menuliskan prototipe fungsi, sintaksnya sebagai berikut:

    <return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...);    

Contoh kode program menggunakan prototipe fungsi:

```cpp
#include <iostream>
using namespace std;

// Prototype fungsi
void cetak();
 
int main() {
    cetak();
} 

// Pendefinisian fungsi cetak()
void cetak() {
    cout << "Teknik Informatika 2022 Universitas Padjadjaran";
}
```

## Parameter Fungsi

**Parameter** pada fungsi bersifat layaknya input yang diberikan kepada sebuah fungsi. Jumlah parameter pada sebuah fungsi dapat dibuat sebanyak-banyaknya sesuai kebutuhan.

Penulisan parameter fungsi sama dengan pendefinisian variabel dan tiap parameter dipisahkan oleh tanda `,`.

    <tipe_data> <nama_parameter_1> , <tipe_data> <nama_parameter_2>, ...
    
Perlu diketahui, pada C++ argumen dari fungsi dapat dikirimkan dalam bentuk _value_ atau _reference_. Berikut kita akan membahas perbedaan dari pemanggilan fungsi menggunakan metode __Pass by Value__ dan __Pass by Reference__.

### Pass by Value
Pada metode ini, nilai aktual yang dikirim sebagai argumen tidak berubah setelah dilakukan operasi pada fungsi yang memanggilnya. Mari kita perhatikan contoh berikut:
```cpp
#include<iostream>
using namespace std;

void passByValue(int x) {
   x = 25;
   cout << "Nilai x pada fungsi passByValue: " << x << "\n";
}

int main() {
   int x = 10;
   passByValue(x);
   cout << "Nilai x pada fungsi utama: " << x << "\n";
}
```
```cpp
Nilai x pada fungsi passByValue: 25
Nilai x pada fungsi utama: 10
```

### Pass by Reference

Nilai aktual yang dikirim sebagai argumen diubah setelah dilakukan operasi pada fungsi yang memanggilnya. Pada metode __Pass by Reference__, fungsi akan membuat salinan referensi dari variabel terkait ke bagian _stack_ di memori. Metode ini menggunakan referensi alamat dari variabel untuk mendapatkan nilai. Jadi, ketika nilai diubah menggunakan referensi, maka nilai variabel yang sebenarnya juga ikut berubah. Mari kita perhatikan contoh berikut:
```cpp
#include<iostream>
using namespace std;

void passByReference(int &x) {
   x = 25;
   cout << "Nilai x pada fungsi passByReference: " << x << "\n";
}

int main() {
   int x = 10;
   passByReference(x);
   cout << "Nilai x pada fungsi utama: " << x << "\n";
}
```
```cpp
Nilai x pada fungsi passByReference: 25
Nilai x pada fungsi utama: 25
```

## Pemanggilan Fungsi

Pemanggilan fungsi dilakukan dengan menulis nama fungsinya diikuti dengan tanda `()`. Apabila fungsi tersebut memiliki parameter, maka di dalam tanda `()` ditambahkan argumen yang setiap argumennya dipisahkan dengan tanda `,`. Selain itu, argumen-argumen yang dimasukkan harus sesuai dengan tipe data parameter yang sudah didefinisikan sebelumnya.

Contoh pemanggilan fungsi:
```cpp
#include <iostream>
#include <math.h>
using namespace std;

void cetak() {
    cout << "Teknik Informatika 2022 Universitas Padjadjaran\n";
}

int jumlah(int a, int b) {
    int hasil = a + b;
    return hasil;
}

int main() {
    int hasil;

    cetak();
 
    hasil = jumlah(3, 11);
    cout << hasil << "\n";   

    cout << pow(5, 3);
}
```

## Jenis Fungsi

Jenis fungsi juga dapat dibedakan berdasarkan pengembalian nilai dari suatu fungsi.

### Value-returning Function

__Value-returning Function__ adalah fungsi yang mengembalikan hasil dari perhitungan pada fungsi menggunakan sintaks _return_. _Return value_ adalah nilai yang dikembalikan ketika fungsi telah selesai dieksekusi. Jika kamu menginginkan fungsi yang menghasilkan suatu _output_, kamu bisa menambahkan _keyword_ `return` dan mendefinisikan _return type_ dari fungsi tersebut. Fungsi yang memiliki _return type_ selain `void` pasti memiliki _return value_. Selain itu, nilai yang dikembalikan memiliki tipe data yang bersesuaian dengan _return type_\-nya.

Berikut adalah sintaks untuk mendefinisikan __Value-returning Function__:
```cpp
<return_type> <nama_fungsi>(<parameter1>, <parameter2>, ...) {
    statement;
    statement;
    ...
    ...
    ...
    return value-returning-expression;
}

```
`<return_type>` diatas adalah tipe data yang dikembalikan, dapat berupa `int`, `double`, `string`, dan lainnya.  Agar lebih paham, mari kita lihat contoh berikut ini:
```cpp
// Program pencetak bilangan terkecil dari tiga input bilangan.

#include <iostream>
using namespace std;

// Fungsi minimum yang mengembalikan bilangan terkecil dari tiga bilangan.
int  minimum(int, int, int);	// Prototipe fungsi

int main() {
    int  num1, num2, num3;
    int  min;

    cout << "Masukkan tiga angka lalu tekan enter\n";
    cin  >> num1  >> num2  >> num3;
    min = minimum(num1, num2, num3); // Pemanggilan fungsi
    cout  << "Bilangan terkecil: " << min;
}

// Pendefinisian fungsi
int minimum(int num1, int num2, int num3) {
    if (num1 <= num2 && num1 < num3)
        return num1;
    else if (num2 <= num1 && num2 < num3)
	return num2;
    else
	return num3;
}
```
Fungsi diatas memiliki tiga parameter, menerima tiga argumen dari fungsi utama (_main_), menghitung bilangan minimal, dan mengembalikan hasil dengan tipe data `int`. Saat menemui _statement_ `return` pada fungsi, maka fungsi tersebut akan berhenti dieksekusi, kemudian kembali ke bagian kode yang memanggil fungsi tersebut. Setelah fungsi selesai dieksekusi, hasil dari fungsi tersebut di-_assign_ ke variabel `min` dan dicetak pada fungsi utama.

### Non Value-returning Function

__Non Value-returning Function__ adalah fungsi yang tidak mengembalikan nilai atau biasa disebut __Void Function__. Sebagai contoh, kamu ditugaskan untuk membuat fungsi pencetak string seperti berikut:
```
-------
|Hello|
-------
```
Namun, `string` yang berbeda dapat menggantikan kata "Hello" diatas. Berikut adalah implementasi fungsi diatas:
```cpp
#include <iostream>
using namespace std;

void box_string(string str) {
    int n = str.length();
    for (int i = 0; i < n + 2; i++) {
        cout << "-";
    }
    cout << "\n";

    cout << "|" << str << "|" << "\n";
    
    for (int i = 0; i < n + 2; i++){
        cout << "-";
    }
    cout << "\n";
}

int main() {
    string str;
    cout << "Masukkan string: ";
    getline(cin, str);
    box_string(str);
}
```
```cpp
Masukkan string: Jatinangor Sumedang
---------------------
|Jatinangor Sumedang|
---------------------
```
Fungsi ini tidak menghitung nilai apapun, tetapi melakukan suatu operasi tertentu dan mengembalikannya ke pemanggil. Harus diingat bahwa pada contoh diatas tidak diperlukan statement _return_ karena __Void Function__ otomatis selesai dieksekusi pada akhir blok fungsi. Karena tidak ada _return value_, maka kamu tidak bisa memanggil fungsi ini pada suatu ekspresi. Sebagai contoh:
* Kamu bisa memanggil `box_string("Unpad")`.
* Kamu tidak bisa melakukan _assign_, seperti `hasil = box_string("Unpad")` karena fungsi ini tidak mengembalikan nilai (error). 