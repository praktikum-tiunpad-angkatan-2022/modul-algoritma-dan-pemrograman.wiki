## Daftar Isi

* Operator Relasional
* Operator Logika
* Conditional Statement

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
* `5 == 5` bernilai **FALSE**
* `7 == 5` bernilai **TRUE** 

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
| &&|And| Menghasilkan **TRUE** jika keduanya **TRUE** |
|  |Or| Menghasilkan **TRUE** jika salah satunya **TRUE** |
| ! |Not| Menghasilkan **TRUE** jika nilai awalnya **FALSE** |

| X | Y           | X && Y | X or Y | !X   |
| --|-------------|--------| ------|------|
| 1| 1 | 1 | 1 | 0 |
| 1| 0 | 0 | 1 | 0 |
| 0| 1 | 0 | 1 | 1 |
| 0| 0 | 0 | 0 | 1 |