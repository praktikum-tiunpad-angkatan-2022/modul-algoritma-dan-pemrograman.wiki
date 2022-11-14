## Daftar Isi

- [Record](#array)
    - [Pendefinisian Record](#pendefinisian-record)
    - [Penggunaan Record](#penggunaan-record)
- [Array dan Record](#array-dan-record)
    - [Array of Records](#array-of-records)
    - [Array Sebagai Member Record](#array-sebagai-member-record)
- [Nested Record](#nested-record)
- [Fungsi dan Record](#fungsi-dan-record)

## Record
Pada umumnya, array digunakan untuk mengumpulkan beberapa nilai dengan tipe data yang sama di satu tempat. Akan tetapi, untuk mengelompokkan beberapa data yang bertipe berbeda, kamu dapat menggunakan record.

Record adalah suatu tipe data yang merupakan kumpulan dari beberapa tipe data.

Sebagai contoh, kamu diminta untuk menyimpan nilai kuis, UTS, dan UAS dari sebuah mahasiswa. Sebuah record dapat digunakan sehingga nilai-nilai tersebut dapat digabungkan menjadi satu entitas.

### Pendefinisian Record

Pada C++, kita mendefinisikan sebuah tipe data record menggunakan keyword `struct`.

```cpp
// 1         2
struct NilaiMahasiswa { 
    string namaMahasiswa; // 3
    double nilaiKuis;
    double nilaiUTS;
    double nilaiUAS;
}; // 4
```

Keterangan:
1. Keyword `struct` digunakan sebagai penanda. 
2. `NilaiMahasiswa` merupakan **nama** dari tipe data record.
3. Didefinisikan variabel-variabel yang akan menjadi ***member*** record tersebut. Masing-masing *member* memiliki tipe data, sama seperti deklarasi variabel pada `main`.
4. Jangan lupa titik koma!

### Penggunaan Record

Perlu diperhatikan bahwa record merupakan tipe data, sama seperti tipe data integer atau string. Oleh karena itu, kita dapat menggunakannya dengan mendeklarasikan variabel bertipe data record tersebut.

```cpp
int main() {
    NilaiMahasiswa mahasiswa1;
}
```

karena variabel `mahasiswa1` bertipe data `NilaiMahasiswa`, variabel tersebut memiliki *member-member* `namaMahasiswa`, `nilaiKuis`, `nilaiUTS`, dan `nilaiUAS`. Untuk mengaksesnya, digunakan notasi dot (`.`) seperti berikut.

```cpp
struct NilaiMahasiswa { 
    string nama;
    double nilaiKuis;
    double nilaiUTS;
    double nilaiUAS;
};

int main() {
    NilaiMahasiswa mhsAmbis;
    
    mhsAmbis.nama = "Dicky Rahma Hermawan";
    mhsAmbis.nilaiKuis = 75.25;
    mhsAmbis.nilaiUTS = 70.50;
    mhsAmbis.nilaiUAS = 100.0;
    
    cout << mhsAmbis.nilaiUAS; // 100.0
    
    if (mhsAmbis.nilaiUTS <= 80) {
        cout << mahasiswa1.nama 
             << " perlu melakukan remedial UTS!";
        // Dicky Rahma Hermawan perlu melakukan remedial UTS!
    }   
}
```

[^ Kembali ke atas](#daftar-isi)

## Array dan Record

Ada dua bentuk interaksi antara array dan record, yaitu *array of records* dan array sebagai member record

### Array of Records

Untuk mengumpulkan banyak variabel record di satu tempat, dapat digunakan array.

Untuk mengakses member dari salah satu variabel record pada array, pertama digunakan kurung siku untuk mengakses elemen tertentu dari variabel array, kemudian operator dot untuk mengakses suatu member dari elemen struct tersebut.
```cpp
struct Ktp {
    string nama;
    int tahunLahir;
};

int main() {
    Ktp kumpulanKtp[10];
    
    for (int i = 0; i < 10; i++) {
        cin >> kumpulanKtp[i].nama >> kumpulanKtp[i].tahunLahir;
    }
}
```

### Array Sebagai Member Record
Sebuah record dapat memiliki array sebagai membernya.
```cpp
struct Mahasiswa {
    string nama;
    int[5] nilaiTugas;
};
```

Untuk mengakses salah satu indeks dari array tersebut, pertama digunakan dot operator untuk mengakses member array yang diinginkan, kemudian kurung siku untuk mengakses indeks tersebut.

```cpp
int main() {
    Mahasiswa mhsAmbis;
    
    cin >> mhsAmbis.nama;
    
    for (int i = 0; i < 5; i++) {
        cin >> mhsAmbis.nilaiTugas[i];
    }
}
```

[^ Kembali ke atas](#daftar-isi)

## Nested Record
Sebuah record dapat memiliki member yang merupakan record lain seperti contoh berikut.

```cpp
struct Alamat {
    int nomorBangunan;
    string namaJalan;
};

struct Ktp {
    string nama;
    int tahunLahir;
    Alamat alamatRumah;
};
```

Untuk mengakses member pada nested record, dilakukan operator dot berkali-kali.

```cpp
int main() {
    Ktp dataSaya;
    
    dataSaya.alamatRumah.nomorBangunan = 165;
    dataSaya.alamatRumah.namaJalan = "Hegarmanah";
}
```

Tidak ada batasan mengenai seberapa dalam nesting dapat dilakukan. Namun, pada C++, sebuah record tidak dapat memiliki diri sendiri sebagai membernya.

[^ Kembali ke atas](#daftar-isi)

## Fungsi dan Record
Karena record adalah sebuah tipe data, record dapat digunakan sebagai parameter maupun tipe data return dari suatu function.

Bagaimana caranya? silakan eksplorasi sendiri 😉

[^ Kembali ke atas](#daftar-isi)
