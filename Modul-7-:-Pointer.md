## Daftar Isi

- [Pointer](#pointer)
- [Deklarasi Pointer](#deklarasi-record)
- [Keyword New](#keyword-new)
- [Pointer to Record](#pointer-to-record)

## Pointer
Pointer merupakan variabel yang menyimpan alamat memori dari suatu objek. Pointer digunakan secara luas di C dan C++ untuk tiga tujuan utama:
1. untuk mengalokasikan objek baru di heap,
2. untuk meneruskan fungsi ke fungsi lain
3. untuk mengiterasi elemen dalam array atau struktur data lainnya.

Pointer menggunakan operator dereference (*) , address of (&) , dan arrow (->). Operator (*) dan (->) digunakan untuk mengakses memori yang ditunjuk, dan operator (&) digunakan untuk mendapatkan alamat di memori.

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