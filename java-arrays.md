---
date: 2026-12-28T22:12:00+07:00
title: Java Arrays
group: Java
sorts: 1
terms: programing
owner: Alisa Andini Berliana Fitri
description: Declaring, accessing and changing arrays in Java
---

## General

Array digunakan untuk menyimpan beberapa nilai dalam satu variabel, sehingga tidak perlu mendeklarasikan variabel terpisah untuk setiap nilai. Array dideklarasikan dengan menuliskan tipe variabel diikuti kurung siku `[]`, dan nilainya dapat langsung diisi di dalam kurung kurawal `{ }`.

Elemen array diakses dan diubah menggunakan nomor indeks, yang dimulai dari 0. Banyaknya elemen diketahui dengan properti `length`. Array juga dapat dibuat dengan kata kunci `new` dengan menentukan ukurannya, lalu diisi kemudian.

## Attribute

### Deklarasi array

```java
String[] cars;
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
int[] myNum = {10, 20, 30, 40};
```

Baris-baris di atas adalah contoh bentuk penulisan, bukan satu program.

### Ilustrasi indeks

| Indeks | Elemen |
| --- | --- |
| 0 | Volvo |
| 1 | BMW |
| 2 | Ford |
| 3 | Mazda |

### Cara membuat array

| Cara | Kegunaan |
| --- | --- |
| `{"Volvo", "BMW"}` | Sintaks singkat, paling sering dipakai saat nilainya sudah diketahui |
| `new String[4]` | Membuat array kosong dengan 4 slot untuk diisi nanti |
| `new String[] {"Volvo", "BMW"}` | Membuat array sekaligus mengisi nilai, tanpa menentukan jumlah elemen |

Penulisan `new String[4] {"Volvo", "BMW", "Ford", "Mazda"}` tidak diperbolehkan.

## Example

### code snipet 1

**Membuat dan mengakses array.**

```java
String[] buah = {"Apel", "Pisang", "Ceri"};
System.out.println(buah[0]); // Apel
```

### code snipet 2

**Mengambil elemen terakhir.**

```java
int[] angka = {10, 20, 30, 40};
System.out.println(angka[angka.length - 1]); // 40
```

### code snipet 3

**Mengubah elemen.**

```java
String[] buah = {"Apel", "Pisang", "Ceri"};
buah[1] = "Mangga";
System.out.println(buah[1]); // Mangga
```

### code snipet 4

**Panjang array.**

```java
String[] hewan = {"Kucing", "Ayam"};
System.out.println(hewan.length); // 2
```

### code snipet 5

**Membuat array dengan new.**

```java
String[] warna = new String[2];
warna[0] = "Merah";
warna[1] = "Biru";
System.out.println(warna[1]); // Biru
```

## Security and Privacy

---

## Technical Summary

Array di Java menyimpan elemen dengan indeks mulai dari 0. Array yang dibuat dengan `new` memiliki jumlah elemen yang tetap.

## Spesifications

---

## Compability

---

## Reference

---
