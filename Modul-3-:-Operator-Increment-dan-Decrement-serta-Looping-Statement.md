## Daftar Isi
* [Increment dan Decrement](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-3:-Operator-Increment-dan-Decrement-serta-Looping-Statement#increment-dan-decrement)
* [Apa Itu Looping?](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-3:-Operator-Increment-dan-Decrement-serta-Looping-Statement#apa-itu-looping?)
* [While Loops](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-3:-Operator-Increment-dan-Decrement-serta-Looping-Statement#while-loops)
* [Do-While Statement](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-3:-Operator-Increment-dan-Decrement-serta-Looping-Statement#do-while-loops)
* [For Loops](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-3:-Operator-Increment-dan-Decrement-serta-Looping-Statement#for-loops)
* [Nested Loops](https://github.com/praktikum-tiunpad-angkatan-2022/modul-algoritma-dan-pemrograman/wiki/Modul-3:-Operator-Increment-dan-Decrement-serta-Looping-Statement#nested-loops)

## Increment dan Decrement
Increment berarti menaikkan (menambah) nilai suatu variabel, sementara decrement adalah kebalikannya (menurunkan/mengurangi nilai suatu variabel). 
Untuk operator increment dan decrement dapat dilihat pada tabel berikut

![image](https://user-images.githubusercontent.com/34783503/193954827-2d30830a-768a-4563-a81b-a4d5d7e4b198.png)

Pre-increment dan pre-decrement operators melakukan increment atau decrement terhadap value dari suatu objek dan mengembalikan referensi pada hasil operasi tersebut.
Post-increment dan post-decrement membuat salinan objek, menambah atau mengurangi nilai objek dan mengembalikan salinan dari sebelum increment atau decrement.

Contoh kode : 
```
#include <iostream>
 
int main()
{
    int n1 = 1;
    int n2 = ++n1;
    int n3 = ++ ++n1;
    int n4 = n1++;
//  int n5 = n1++ ++;   // error
//  int n6 = n1 + ++n1; // undefined behavior
    std::cout << "n1 = " << n1 << '\n'
              << "n2 = " << n2 << '\n'
              << "n3 = " << n3 << '\n'
              << "n4 = " << n4 << '\n';
}
```
Hasil : 
```
n1 = 5
n2 = 2
n3 = 4
n4 = 4
```

## Apa Itu Looping?
Looping (Perulangan) merupakan bagian program yang diulang terus menerus hingga memenuhi suatu kondisi. Perulangan ini penting untuk kalkulasi yang membutuhkan langkah yang diulang dan untuk memproses input yang memiliki banyak data di dalamnya.

***Patut diperhatikan bahwa variabel yang dideklarasikan di dalam looping statements akan dihapus setelah looping tidak dijalankan, sementara variabel yang dideklarasikan di luar looping statements dapat digunakan di dalam dan luar looping***

## While Loops
Merupakan metode perulangan yang akan dijalankan selama kondisi yang didefinisikan terpenuhi. 
Sintaks untuk perulangan While Loops adalah sebagai berikut : 
```cpp
while (kondisi)
{
    statements
}
```
Contoh penggunaan while loops dan flowchartnya:
```cpp
#include <iostream>
using namespace std;

int main()
{ 
    const double RATE = 5;
    const double INITIAL_BALANCE = 10000;
    const double TARGET = 2 * INITIAL_BALANCE;

    double balance = INITIAL_BALANCE;
    int year = 0;

    while (balance < TARGET) 
    { 
        year++;
        double interest = balance * RATE / 100;
        balance = balance + interest;
    }
    cout << "The investment doubled after " << year << " years." << endl;

    return 0;
}
```
![image](https://user-images.githubusercontent.com/34783503/193735112-e428a95a-a5c3-467e-b8cf-76676d83e225.png)

## Do-While Loops
Merupakan metode perulangan yang akan dijalankan setidaknya sekali, baru kemudian mengecek kondisi setelah iterasi dijalankan.
Sintaks untuk perulangan Do-While Loops adalah sebagai berikut : 
```cpp
do
{
    statements
}
while (kondisi);
```
Contoh penggunaan Do-While Loops dan flowchartnya : 
```cpp
int value;
do
{
    cout << "Enter a value < 100: ";
    cin >> value;
}
while (value >= 100);
```
![image](https://user-images.githubusercontent.com/34783503/193737583-7b89c1df-86d8-48e2-920f-f28dd8b25353.png)

## For Loops
Merupakan metode perulangan yang dieksekusi sejumlah yang didefinisikan. Lebih banyak dikenal sebagai count-controlled loop dimana perulangan ini diulangi sejumlah jumlah yang didefinisikan (misal, jika didefinisikan perulangan ini harus diulangi 10 kali maka perulangan hanya akan berjalan 10 kali).
Sintaks untuk perulangan For Loops adalah sebagai berikut : 
```cpp
for (kondisi awal; kondisi akhir; update kondisi setelah setiap iterasi)
{
    statements
}
```
Contoh penggunaan For Loops dan flowchartnya : 
```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{ 
    const double RATE = 5;
    const double INITIAL_BALANCE = 10000;
    double balance = INITIAL_BALANCE;
    int nyears;
    cout << "Enter number of years: ";
    cin >> nyears;

    cout << fixed << setprecision(2);
    for (int year = 1; year <= nyears; year++)
    { 
        balance = balance * (1 + RATE / 100);
        cout << setw(4) << year << setw(10) << balance << endl;
    }

    return 0;
}
```
![image](https://user-images.githubusercontent.com/34783503/193736761-df93e798-8cc4-4c61-b0c0-9190e811b0d4.png)

## Nested Loops
Merupakan perulangan di dalam suatu perulangan. Contoh kasusnya adalah ketika ingin menampilkan tabel perpangkatan sebagai berikut : 

![image](https://user-images.githubusercontent.com/34783503/193738401-84af79b2-1040-4b3b-a8bf-934effe13871.png)

Maka didefinisikan pseudocode sebagai berikut : 
```
Print table header.
For x from 1 to 10
    Print table row.
    Print endl.
    For n from 1 to 4
        print x^n;
```
Jika diilustrasikan ke dalam flowchart maka akan terlihat seperti berikut : 

![image](https://user-images.githubusercontent.com/34783503/193739031-eb2da282-9e51-429a-b0f8-c1302bc1d185.png)

Contoh kode adalah sebagai berikut : 
```cpp
#include <iostream>
#include <iomanip>
#include <cmath>

using namespace std;

int main()
{ 
    const int NMAX = 4;
    const double XMAX = 10;

    // Print table header

    for (int n = 1; n <= NMAX; n++)
    {
        cout << setw(10) << n;
    }
    cout << endl;
    for (int n = 1; n <= NMAX; n++)
    {
        cout << setw(10) << "x ";
    }
    cout << endl << endl;
    
    // Print table body
    
    for (double x = 1; x <= XMAX; x++)
    {
        // Print table row
        for (int n = 1; n <= NMAX; n++)
        {
            cout << setw(10) << pow(x, n);
        }
        cout << endl;
    }

    return 0;
}
```
Dan Hasil Outputnya adalah sebagai berikut : 

![image](https://user-images.githubusercontent.com/34783503/193739603-55de5465-88a7-4f8b-b81d-013c3c718a6c.png)
