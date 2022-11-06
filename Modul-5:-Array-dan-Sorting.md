## Daftar Isi

- [Array?](#array)
    - [Pendefinisian Array](#pendefinisian-array)
    - [Penggunaan Array](#penggunaan-array)
    - [Algoritma Umum pada Array](#algoritma-umum-pada-array)
- [Array Dua Dimensi](#array-dua-dimensi)
- [Sorting](#sorting)

## Array?

Bayangkan jika kamu memiliki data berupa 10 angka hasil nilai tugas sebuah mata kuliah. 

`80, 49, 76, 99, 95, 96, 80, 83, 15, 50`

Kamu mungkin berpikir bahwa masing-masing angka tersebut dapat disimpan dalam variabel berbeda seperti `nilaiTugas1, nilaiTugas2, nilaiTugas3, ...`. Namun, solusi tersebut tidak efisien karena kamu harus menulis kode yang berulang sepuluh kali. 

Sebagai jawaban dari permasalahan tersebut, kita dapat menggunakan sebuah array, yaitu **sebuah variabel yang memiliki serangkaian elemen dari jenis tipe data yang sama**. 

### Pendefinisian Array

Sebagai contoh, cara menyimpan angka nilai seperti yang di atas:

```cpp
// 1      2      3                          4
  int nilaiTugas[10] = { 80, 49, 76, 99, 95, 96, 80, 83, 15, 50 };
```

1) `int` menunjukkan **tipe data** dari masing-masing elemen array. Tipe data bisa berupa tipe data apapun, seperti `int`, `bool`, `string`, maupun tipe data struct (dijelaskan di pertemuan selanjutnya). Perhatikan bahwa tipe data semua elemen pada array harus sama.
2) `nilaiTugas` menunjukkan **nama** dari variabel.
3) `10` menunjukkan **ukuran** array tersebut. Perhatikan bahwa ukuran harus kita tentukan dan tidak akan bisa berubah setelah kita deklarasikan.
4) Angka-angka di dalam kurung kurawal merupakan **elemen-elemen** yang kita simpan. Perhatikan bahwa masing-masing elemen memiliki tipe data seperti yang ditentukan pada (1).

Selain cara yang di atas, ada beberapa cara lain untuk mendeklarasikan sebuah variabel array:

* Mendeklarasikan dengan ukuran array berdasarkan variabel lain
    ```cpp
    int size = 10;
    int numbers[size];
    ```
    Perlu berhati-hati bahwa meskipun nilai variabel `size` berubah, ukuran array `numbers` tetap tidak berubah. 
   
* Mendeklarasikan tanpa isi array
    ```cpp
    int numbers[10];
    ```
    Masing-masing elemen array harus diberi nilai sebelum digunakan.

* Mendeklarasikan tanpa memberi tahu ukuran array
    ```cpp
    int squares[] = { 0, 1, 4, 9, 16 };
    ```
    Dengan cara seperti ini, ukuran array diketahui dari jumlah elemen dalam kurawal, yang dalam hal ini adalah 5. 

### Penggunaan Array

Untuk mengakses salah satu elemen dari array, kita gunakan kurung siku `[]`. Perhatikan bahwa pengaksesan dimulai dari indeks ke-0 dan berakhir pada indeks ke-`n-1`. Jadi, jangan mengakses indeks di luar itu ya!

```cpp
int main() {
    int nilaiTugas[10] = { 80, 49, 76, 99, 95, 96, 80, 83, 15, 50 };
    cout << nilaiTugas[0] << '\n'    // 80
         << nilaiTugas[5] << '\n'    // 96
         << nilaiTugas[9] << '\n';   // 50
    
    cout << nilaiTugas[-1] << '\n'   // error
         << nilaiTugas[10] << '\n'   // error
}
```

Kita juga dapat mengubah salah satu elemen pada array. Elemen-elemen array yang lain tidak terpengaruh pada operasi ini.

```cpp
int main() {
    int nilaiTugas[10] = { 80, 49, 76, 99, 95, 96, 80, 83, 15, 50 };

    nilaiTugas[5] = 75;
    
    cout << nilaiTugas[0] << '\n'    // 80
         << nilaiTugas[5] << '\n'    // 75
         << nilaiTugas[9] << '\n';   // 50
    
}
```

Untuk mendapatkan ukuran dari sebuah array, kita dapat menggunakan fungsi `sizeof` seperti di bawah.

```cpp
int main() {
    int nilaiTugas[] = { 80, 49, 76, 99, 95, 96, 80, 83, 15, 50 };

    int n = sizeof(nilaiTugas)/sizeof(nilaiTugas[0]);
    cout << n; // 10
}
```

#### Array Sebagai Parameter Fungsi

Karena array juga merupakan tipe data, variabel array dapat digunakan sebagai parameter dalam fungsi. Perhatikan bahwa fungsi `sizeof` tidak dapat digunakan pada parameter fungsi sehingga ukuran array juga harus diberikan sebagai parameter.

```cpp
float avg(int arr[], int size) {
    float average = 0;
    for (int i = 0; i < size; i++) {
        average += arr[i];
    }

    return average / size;
}

int main() {
    int numbers[] = { 1, 2, 3, 4 };

    int n = sizeof(numbers)/sizeof(numbers[0]);
    cout << avg(numbers, n);
}
```

### Algoritma Umum pada Array
Berikut adalah algoritma-algoritma umum yang berhubungan dengan array. Tentunya permasalahan di dunia nyata tidak akan hanya menggunakan algoritma-algoritma ini, tetapi mereka menjadi *building blocks* dalam menyusun algoritma lain.

#### Looping ke masing-masing elemen array
```cpp
int main() {
    int nilaiTugas[] = { 80, 49, 76, 99, 95, 96, 80, 83, 15, 50 };
    
    int n = sizeof(nilaiTugas)/sizeof(nilaiTugas[0]);
    for (int i = 0; i < n; i++) {
        // Lakukan apa yang ingin kamu lakukan!
    }
```

#### Membuat ukuran array sesuai input pengguna
```cpp
int main() {
    int n;
    cin >> n;
    
    int arr[n];
    for (int i = 0; i < n; i++) {
        cin >> arr[i];
    }
}
```

#### Menukar elemen
Untuk menukar elemen, dibutuhkan variabel tambahan sebagai penyimpan nilai sementara. Misal kita ingin menukar elemen ke-0 dan ke-2 pada array.

```cpp
int main() {
    string kata[3] = { "Jawa Barat", "di", "Bandung" }

    string temp = kata[0];
    kata[0] = kata[2];
    kata[2] = temp;
    
    // sekarang variabel kata berisi { "Bandung", "di", "Jawa Barat" }
```

[^ Kembali ke atas](#daftar-isi)

## Array Dua Dimensi

**Array dua dimensi** atau **matrix** adalah susunan yang terdiri dari baris dan kolom. Array dua dimensi memungkinkan kita untuk menyimpan data berbentuk tabel dengan lebih mudah.

Sebagai contoh, terdapat tabel penghitungan medali pada suatu kompetisi.

| Country | Bronze | Silver | Gold |
| ------- | ------- | ------- | ------- |
| Canada | 0 | 3 | 0 |
| Italy | 0 | 0 | 1 |
| Germany | 0 | 0 | 1 |
| Japan | 1 | 0 | 0 |
| Kazakhstan | 0 | 0 | 1 |
| Russia | 3 | 1 | 1 |
| South Korea | 0 | 1 | 0 |
| United States | 1 | 0 | 1 |

Tabel tersebut dapat didefinisikan dalam bentuk array dua dimensi seperti berikut

```cpp
int main(){
    int countries = 8;
    int medals = 3;
    int counts[countries][medals] = 
    {
        { 0, 3, 0 },
        { 0, 0, 1 },
        { 0, 0, 1 },
        { 1, 0, 0 },
        { 0, 0, 1 },
        { 3, 1, 1 },
        { 0, 1, 0 },
        { 1, 0, 1 }
    }; 
}
```

Untuk mengakses nilai-nilai pada array dua dimensi, digunakan dua kurung siku, di mana kurung siku pertama menunjuk kepada baris dan yang kedua menunjuk pada kolom pada baris tersebut

```cpp
cout << counts[5][0]; // 3
```

[^ Kembali ke atas](#daftar-isi)

## Sorting
Sorting merupakan sebuah permasalahan klasik di mana kita ingin mengubah susunan elemen-elemen di array sehingga mereka memiliki urutan tertentu. [Terdapat banyak cara untuk mengurutkan suatu array](https://en.wikipedia.org/wiki/Sorting_algorithm#Popular_sorting_algorithms). 

Sebagai contoh, kita akan menggunakan **Bubble Sort**. Pada dasarnya, bubble sort secara terus-menerus menukar dua elemen jika keduanya berada pada urutan yang salah hingga array sudah terurut. 

![Visualisasi Bubble Sort](https://miro.medium.com/max/3840/1*p_wD00rbc6RkA8w6lqqCkg.gif)

Contoh di bawah adalah bubble sort untuk mengurutkan array secara ascending (kecil ke besar).

* Psuedocode
    ```c
    begin BubbleSort(list)

       for all elements of list
          if list[i] > list[i+1]
                swap(list[i], list[i+1])
          end if
       end for

       return list

    end BubbleSort
    ```

* Implementasi
    ```cpp
    void swap(int& a, int& b) {
        int temp = a
        a = b
        b = temp;
    }

    void bubbleSort(int arr[], int n) {
        for (int i = 0; i < n - 1; i++){
            for (int j = 0; j < n - i - 1; j++){
                if (arr[j] > arr[j + 1]){
                    swap(&arr[j], &arr[j + 1]);
                }
            }
        }
    }
    ```

Kamu dapat menggunakan [visualgo](https://visualgo.net/en/sorting) Untuk melihat visualisasi algoritma-algoritma sorting secara *step-by-step*.
