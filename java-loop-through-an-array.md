---
date: 2026-12-28T22:12:00+07:00
title: Loop Through an Array
group: Java
sorts: 2
terms: programing
owner: Alisa Andini Berliana Fitri
description: Iterating over array elements with for and for-each loops in Java
---

## General

Elemen array dapat dijelajahi satu per satu menggunakan perulangan `for`, dengan properti `length` untuk menentukan berapa kali perulangan dijalankan. Perulangan juga dapat digunakan untuk menghitung jumlah semua elemen di dalam array.

Selain itu ada perulangan `for-each`, yang khusus digunakan untuk menjelajahi elemen array atau struktur data lainnya. `for-each` lebih mudah ditulis dan dibaca, tetapi hanya memberikan nilai, bukan posisinya (indeks).

## Attribute

### Sintaks for-each

```java
for (type variable : arrayname) {
  // blok kode yang akan dijalankan
}
```

Tanda titik dua (`:`) dibaca "di dalam", sehingga perulangan ini berarti "untuk setiap variabel di dalam array".

### Perbandingan for dan for-each

| Kebutuhan | Perulangan yang tepat |
| --- | --- |
| Hanya membaca elemen | `for-each` |
| Membutuhkan indeks | `for` biasa |
| Mengubah elemen | `for` biasa |

## Example

### code snipet 1

**Menampilkan teks dengan for.**

```java
String[] buah = {"Apel", "Pisang", "Ceri"};
for (int i = 0; i < buah.length; i++) {
  System.out.println(buah[i]);
}
// Apel, Pisang, Ceri (masing-masing satu baris)
```

### code snipet 2

**Menampilkan angka dengan for.**

```java
int[] angka = {5, 10, 15};
for (int i = 0; i < angka.length; i++) {
  System.out.println(angka[i]);
}
// 5, 10, 15
```

### code snipet 3

**Menghitung jumlah.**

```java
int[] angka = {2, 4, 6};
int total = 0;
for (int i = 0; i < angka.length; i++) {
  total += angka[i];
}
System.out.println(total); // 12
```

### code snipet 4

**Perulangan for-each.**

```java
String[] warna = {"Merah", "Hijau", "Biru"};
for (String w : warna) {
  System.out.println(w);
}
// Merah, Hijau, Biru
```

### code snipet 5

**Menampilkan nomor urut.**

```java
String[] siswa = {"Andi", "Budi"};
for (int i = 0; i < siswa.length; i++) {
  System.out.println((i + 1) + ". " + siswa[i]);
}
// 1. Andi
// 2. Budi
```

## Security and Privacy

---

## Technical Summary

Perulangan `for` memberikan akses ke indeks dan nilai, sedangkan `for-each` hanya memberikan nilai.

## Spesifications

---

## Compability

---

## Reference

---
