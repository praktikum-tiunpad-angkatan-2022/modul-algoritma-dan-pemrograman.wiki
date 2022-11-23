## Daftar Isi

- [Pointer](#pointer)
- [Deklarasi Pointer](#deklarasi-record)
- [References](#references)
- [Aritmatika Pointer](#aritmatika-pointer)
  * [Increment dan Decrement](#increment-dan-decrement)
  * [Penjumlahan dan Pengurangan](#penjumlahan-dan-pengurangan)
  * [Pointer Differencing](#pointer-differencing)
- [Keyword New](#keyword-new)
- [Pointer to Record](#pointer-to-record)

## Pointer
Pointer merupakan variabel yang menyimpan alamat memori dari suatu objek. Pointer digunakan secara luas di C dan C++ untuk tiga tujuan utama:
1. untuk mengalokasikan objek baru di heap,
2. untuk meneruskan fungsi ke fungsi lain
3. untuk mengiterasi elemen dalam array atau struktur data lainnya.

Pointer menggunakan operator dereference (\*) , address of (&) , dan arrow (->). Operator (\*) dan (->) digunakan untuk mengakses memori yang ditunjuk, dan operator (&) digunakan untuk mendapatkan alamat di memori.

Operator dereference (*) digunakan untuk mengakses memori dari suatu variabel, sementara operator arrow (->) digunakan untuk mengakses memori dari variabel dalam suatu record.

## Deklarasi Pointer
Variabel penunjuk dapat dibuat menggunakan sintaks (*) tertentu, misal int `*pointer_to_int;`.
Ketika sebuah variabel bertipe pointer (int *), ia hanya berisi alamat memori. Alamat memori adalah lokasi di mana data dari tipe dasar (int) disimpan.

```cpp
int var = 20;
int *ptr;
ptr = &var;
cout << var << endl;
//Outputs 20 (Nilai dari var)
cout << ptr << endl;
//Outputs 0x234f119 (lokasi memori var)
cout << *ptr << endl;
//Outputs 20 (Nilai variabel yang alamat memorinya disimpan dalam pointer ptr)
//Bintang pada variabel saat cout merupakan operator dereference
```

Tanda bintang (*) digunakan untuk mendeklarasikan sebuah pointer dengan tujuan sederhana untuk menunjukkan bahwa itu adalah sebuah pointer. Jangan bingung dengan operator **dereference**, yang digunakan untuk mendapatkan nilai yang terletak di alamat yang ditentukan. Mereka hanyalah dua hal berbeda yang diwakili dengan tanda yang sama.

## References
References merupakan variabel dengan nama yang berbeda namun memiliki alamat memori yang sama dengan yang ditunjuk. Jika reference dimanipulasi maka variabel yang ditunjuk/variabel asli juga ikut berubah.
```
int num = 4;
int &refNum = num;

cout << num << ' ' << refNum << '\n';
num--;
cout << num << ' ' << refNum << '\n';
refNum *= num;
cout << num << ' ' << refNum << '\n';
```

## Aritmatika Pointer

### Increment dan Decrement
Pointer dapat bertambah atau berkurang (prefix dan postfix). Increment sebuah pointer memajukan nilai pointer ke elemen dalam array satu elemen melewati elemen yang saat ini diarahkan ke elemen. Decrement pointer memindahkannya ke elemen sebelumnya dalam array.
Aritmatika pointer tidak diizinkan jika tipe yang ditunjuk pointer tidak lengkap. void selalu merupakan tipe yang tidak lengkap.

```cpp
char* str = new char[10]; // str = 0x010
++str; // str = 0x011 in this case sizeof(char) = 1 byte
int* arr = new int[10]; // arr = 0x00100
++arr; // arr = 0x00104 if sizeof(int) = 4 bytes
void* ptr = (void*)new char[10];
++ptr; // void is incomplete
```

### Penjumlahan dan Pengurangan
Nilai integer dapat ditambahkan ke pointer; mereka bertindak sebagai penambahan, tetapi dengan angka tertentu dan bukan dengan 1. Nilai bilangan bulat juga dapat dikurangkan dari pointer, bertindak sebagai pengurangan pointer. Seperti halnya increment/decrement, penunjuk harus menunjuk ke tipe yang lengkap.

```cpp
char* str = new char[10]; // str = 0x010
str += 2; // str = 0x010 + 2 * sizeof(char) = 0x012
int* arr = new int[10]; // arr = 0x100
arr += 2; // arr = 0x100 + 2 * sizeof(int) = 0x108, assuming sizeof(int) == 4.
```

### Pointer Differencing
Perbedaan antara dua pointer dengan tipe yang sama dapat dihitung. Kedua pointer harus berada dalam objek array yang sama; jika tidak, hasilnya tidak terdefinisi.

Diberikan dua pointer P dan Q dalam array yang sama, jika P adalah elemen ke-i dalam array, dan Q adalah elemen ke-j, maka P - Q akan menjadi i - j. Jenis hasilnya adalah std::ptrdiff_t, dari <cstddef>.

```cpp
char* start = new char[10]; // str = 0x010
char* test = &start[5];
std::ptrdiff_t diff = test - start; //Equal to 5.
std::ptrdiff_t diff = start - test; //Equal to -5; ptrdiff_t is signed.
```

## Keyword New
Merupakan keyword untuk memerintahkan komputer untuk mengalokasikan alamat memori baru untuk suatu variabel tanpa nilai.

```cpp
int *pNum;
pNum = new int; 
//kode di atas membuat alokasi variabel dan memori baru, namun tanpa nama dan value;

cout << pNum << '\n';
cout << *pNum << '\n';

// value assignment
*pNum = 3;

cout << pNum << '\n';
cout << *pNum << '\n';
```

## Pointer to Record
Pointer dapat digunakan untuk mencatat alamat dari record.

Hal ini digunakan untuk membuat struktur data LinkedList ( akan dipelajari pada mata kuliah struktur data).

```cpp
#include<iostream>
using namespace std;

struct Koordinat{
  int x;
  int y;
}

typedef Koordinat* ptrKoordinat;

int main(){
  Koordinat pos;
  ptrKoordinat ptr_pos = nullptr; //lokasi memori null

  ptr_pos = &pos;
  *ptr_pos.x = 8;

  cout << pos.x << '\n';
  cout << *ptr_pos.x << '\n';

  // perhatikan bahwa operator arrow (->) menggantikan kombinasi operator * dan .
  ptr_pos->y = 5;

  cout << pos.y << '\n';
  cout << ptr_pos->y << '\n';

  return 0;
}
```