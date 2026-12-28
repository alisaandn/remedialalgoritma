---
date: 2026-12-28T22:12:00+07:00
title: Real-Life Example
group: Java
sorts: 3
terms: programing
owner: Alisa Andini Berliana Fitri
description: Practical uses of arrays in Java, such as finding averages and minimum or maximum values
---

## General

Array dapat digunakan untuk menyelesaikan masalah praktis, misalnya menghitung rata-rata usia, mencari usia terendah, melacak nilai tertinggi dan terendah, serta mencetak nomor kursi beserta orang yang duduk di sana.

Perulangan dipakai untuk memeriksa setiap elemen array. Pernyataan `continue` digunakan untuk melewati elemen tertentu, sedangkan `break` digunakan untuk menghentikan perulangan sepenuhnya.

## Attribute

### Pola penyelesaian

| Tujuan | Cara |
| --- | --- |
| Menghitung rata-rata | Jumlahkan semua elemen, lalu bagi dengan `length` |
| Mencari nilai terendah | Mulai dari elemen pertama, ganti jika menemukan yang lebih kecil |
| Mencari nilai tertinggi | Mulai dari elemen pertama, ganti jika menemukan yang lebih besar |
| Mencetak nomor dan isi | Gunakan `for` biasa agar indeks tersedia |

### continue dan break

| Pernyataan | Fungsi pada contoh materi |
| --- | --- |
| `continue` | Melewati angka negatif |
| `break` | Menghentikan perulangan saat menemukan nol |

## Example

### code snipet 1

**Rata-rata nilai ujian.**

```java
int[] nilai = {80, 90, 70};
double total = 0;
for (int n : nilai) {
  total += n;
}
System.out.println(total / nilai.length); // 80.0
```

### code snipet 2

**Usia termuda.**

```java
int[] usia = {25, 17, 30};
int termuda = usia[0];
for (int u : usia) {
  if (u < termuda) {
    termuda = u;
  }
}
System.out.println(termuda); // 17
```

### code snipet 3

**Harga termahal.**

```java
int[] harga = {5000, 12000, 8000};
int termahal = harga[0];
for (int h : harga) {
  if (h > termahal) {
    termahal = h;
  }
}
System.out.println(termahal); // 12000
```

### code snipet 4

**Menghitung siswa yang lulus.** Batas lulus pada contoh ini adalah 70.

```java
int[] nilai = {80, 55, 90, 65};
int lulus = 0;
for (int n : nilai) {
  if (n >= 70) {
    lulus++;
  }
}
System.out.println(lulus); // 2
```

### code snipet 5

**Melewati dan menghentikan perulangan.** Angka negatif dilewati, dan perulangan berhenti saat menemukan nol.

```java
int[] angka = {4, -2, 6, 0, 8};
for (int n : angka) {
  if (n < 0) {
    continue;
  }
  if (n == 0) {
    break;
  }
  System.out.println(n);
}
// 4, 6
```

## Security and Privacy

---

## Technical Summary

Kombinasi array, perulangan, dan percabangan dapat dipakai untuk mengolah sekumpulan data.

## Spesifications

---

## Compability

---

## Reference

---
