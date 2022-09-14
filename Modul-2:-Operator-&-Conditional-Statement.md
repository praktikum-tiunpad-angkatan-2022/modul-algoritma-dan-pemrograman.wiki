## Daftar Isi

* [Operator Relasional](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-2:-Operator-&-Conditional-Statement#operator-relasional)
* [Operator Logika](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-2:-Operator-&-Conditional-Statement#operator-logika)
* [Conditional Statement](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-2:-Operator-&-Conditional-Statement#conditional-statement)

## Operator Relasional
Operator relasional atau kesetaraan merupakan operator yang digunakan untuk menentukan relasi atau hubungan antar dua nilai

| Simbol           | Keterangan                                                   |
| ---------------- | ------------------------------------------------------------ |
| `==`            | Equal (sama dengan)                             |
| `!=`   | Not Equal (tidak sama dengan)                                           |
| `<`          | Less than (kurang dari)                                             | 
| `<=` | Less than or equal (lebih kecil atau sama dengan)                                                  |
| `>`      | More than (lebih dari)       |
| `>=`      | More than or equal (lebih besar atau sama dengan)         |  


Apa bedanya `=` dan `==`?  
`=` merupakan assignment operator, digunakan untuk mengassign nilai pada variabel `angka = 5`  
`==` merupakan relational operator, digunakan untuk membandingkan dua nilai dan menghasilkan nilai **boolean**
***

### Equal
* `5 == 5` bernilai **TRUE**
* `7 == 5` bernilai **FALSE** 

### Not Equal
* `5 != 5` bernilai **FALSE**
* `7 != 5` bernilai **TRUE** 

### Less than
* `5 < 5` bernilai **FALSE**
* `3 < 5` bernilai **TRUE** 
* `7 < 5` bernilai **FALSE** 

### Less than or equal
* `5 <= 5` bernilai **TRUE**
* `3 <= 5` bernilai **TRUE**
* `7 <= 5` bernilai **FALSE** 

### More than
* `5 > 5` bernilai **FALSE**
* `3 > 5` bernilai **FALSE**
* `7 > 5` bernilai **TRUE** 

### More than or equal
* `5 >= 5` bernilai **TRUE**
* `3 > 5` bernilai **FALSE**
* `7 > 5` bernilai **TRUE**

## Operator Logika
Operator yang digunakan untuk membandingkan dua kondisi logika dan akan menghasilkan nilai **boolean** (TRUE & FALSE)

| Operator | Nama | Penjelasan |
| ---------|------| ---------- |
| `&&` |And| Menghasilkan **TRUE** jika keduanya **TRUE** |
| `\|\|` |Or| Menghasilkan **TRUE** jika salah satunya **TRUE** |
| `!`  |Not| Menghasilkan **TRUE** jika nilai awalnya **FALSE** |

### Tabel Kebenaran
`1 = true`
`0 = false`
| X | Y           | X && Y | X \|\| Y | !X   |
| --|-------------|--------| ------|------|
| 1| 1 | 1 | 1 | 0 |
| 1| 0 | 0 | 1 | 0 |
| 0| 1 | 0 | 1 | 1 |
| 0| 0 | 0 | 0 | 1 |  


## Conditional Statement
Merupakan metode dasar untuk menjalankan program pada kondisi yang berbeda dan tergantung pada input yang diberikan. Terdapat struktur kontrol serta pemilihan sehingga mengizinkan user untuk memilih dan mengeksekusi blok kode spesifik sehingga dapat mengabaikan blok kode yang lain.

### if
if merupakan percabangan yang hanya memiliki satu buah blok pilihan dimana blok **if** akan berjalan saat kondisi masukan benar dan akan dilewati apabila kondisi masukan salah
```cpp
#include <iostream>
using namespace std;

int main() {
    int harga;
    cout << "Masukkan harga : ";
    cin >> harga;

    if(harga > 50000) {
        cout << "Anda mendapat potongan sebesar Rp10,000"<<endl;
    }
    cout << "Terima Kasih sudah berbelanja";
}
```


### if-else
if-else merupakan conditional statement yang memiliki dua blok pilihan dimana blok pertama untuk kondisi benar dan blok kedua untuk kondisi salah
```cpp
#include <iostream>
using namespace std;

int main() {
    int angka;
    cout << "Masukkan angka : ";
    cin >> angka;

    if(angka > 10) {
        cout << "Angka lebih besar dari 10";
    }
    else {
        cout << "Angka kurang dari 10";
    }
} 
```

### if-else-if
Secara struktur sama seperti if-else, hanya saja pada if-else-if parameternya tidak hanya terbatas pada dua parameter saja.
```cpp
#include <iostream>
using namespace std;

int main() {
    int nilai;
    cout << "Nilai : ";
    cin >> nilai;

    if(nilai >= 80) {
        cout << "A";
    }
    else if(nilai >= 68) {
        cout << "B";
    }
    else if(nilai >= 56) {
        cout << "C";
    }
    else if(nilai >= 45) {
        cout << "D";
    }
    else if(nilai >= 0) {
        cout << "E";
    }
    else if (nilai > 100) {
        cout << "Nilai masukan anda salah";
    }
    else {
        cout << "Nilai masukan anda salah";
    }
}
```

### switch-case
merupakan bentuk lain dari conditional statement **if-else-if** yang menggunakan operator relasional `==`.

```cpp
#include <iostream>
using namespace std;

int main(){

    char huruf;

    cout << "Inputkan huruf mutu: ";
    cin >> huruf;

    switch (toupper(huruf)){
        case 'A':
            cout << "Luar biasa" << endl;
            break;
        case 'B':
            cout << "Bagus" << endl;
            break;
        case 'C':
            cout << "Lulus" << endl;
            break;
        case 'D':
            cout << "Remidi" << endl;
            break;
        case 'E':
            cout << "Coba lagi tahun depan" << endl;
            break;
        default:
            cout << "Huruf mutu Salah!" << endl;
    }
}
```