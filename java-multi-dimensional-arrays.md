---
date: 2026-12-28T22:12:00+07:00
title: Java Multi-Dimensional Arrays
group: Java
sorts: 4
terms: programing
owner: Alisa Andini Berliana Fitri
description: Working with arrays of arrays in Java, including access, modification and loops
---

## General

Multidimensional array adalah array yang berisi array lain, dan dapat digunakan untuk menyimpan data dalam bentuk tabel dengan baris dan kolom. Pada array dua dimensi, setiap baris ditulis di dalam kurung kurawalnya sendiri.

Untuk mengakses atau mengubah elemen diperlukan dua indeks: yang pertama untuk baris dan yang kedua untuk kolom, keduanya dimulai dari 0. Setiap baris boleh memiliki panjang yang berbeda. Semua elemen dapat dikunjungi dengan perulangan `for` atau `for-each` bertingkat.

## Attribute

### Deklarasi dan ilustrasi

```java
int[][] myNumbers = { {1, 4, 2}, {3, 6, 8} };
```

| | Kolom 0 | Kolom 1 | Kolom 2 |
| --- | --- | --- | --- |
| Baris 0 | 1 | 4 | 2 |
| Baris 1 | 3 | 6 | 8 |

### Panjang baris dan kolom

| Ekspresi | Hasil |
| --- | --- |
| `myNumbers.length` | Jumlah baris |
| `myNumbers[0].length` | Jumlah kolom pada baris 0 |

## Example

### code snipet 1

**Mengakses elemen.** Indeks pertama adalah baris, indeks kedua adalah kolom.

```java
int[][] myNumbers = { {5, 7, 9}, {2, 4, 6} };
System.out.println(myNumbers[1][2]); // 6
```

### code snipet 2

**Mengubah nilai elemen.**

```java
int[][] myNumbers = { {5, 7, 9}, {2, 4, 6} };
myNumbers[0][1] = 10;
System.out.println(myNumbers[0][1]); // 10
```

### code snipet 3

**Jumlah baris dan kolom.** Panjang tiap baris boleh berbeda.

```java
int[][] myNumbers = { {1, 2}, {3, 4, 5} };
System.out.println(myNumbers.length); // 2
System.out.println(myNumbers[0].length); // 2
System.out.println(myNumbers[1].length); // 3
```

### code snipet 4

**Perulangan for di dalam for.**

```java
int[][] myNumbers = { {1, 2}, {3, 4} };
for (int row = 0; row < myNumbers.length; row++) {
  for (int col = 0; col < myNumbers[row].length; col++) {
    System.out.println("myNumbers[" + row + "][" + col + "] = " + myNumbers[row][col]);
  }
}
// myNumbers[0][0] = 1
// myNumbers[0][1] = 2
// myNumbers[1][0] = 3
// myNumbers[1][1] = 4
```

### code snipet 5

**Perulangan for-each.**

```java
int[][] myNumbers = { {10, 20}, {30, 40, 50} };
for (int[] row : myNumbers) {
  for (int num : row) {
    System.out.println(num);
  }
}
// 10, 20, 30, 40, 50 (masing-masing satu baris)
```

## Security and Privacy

---

## Technical Summary

Array dua dimensi diakses dengan pola `array[baris][kolom]`, dan panjang setiap baris tidak harus sama.

## Spesifications

---

## Compability

---

## Reference

---
