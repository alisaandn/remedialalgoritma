---
date: 2026-12-28T09:00:00+07:00
title: ES6+ Features
group: Node.js
sorts: 1
terms: programing
owner: Alisa Andini Berliana Fitri
description: Modern JavaScript features (ES6 and later) supported by Node.js
---

## General

ES6 (ECMAScript 2015) dan versi setelahnya menambahkan fitur baru ke JavaScript sehingga kode menjadi lebih ekspresif, ringkas, dan aman. Node.js memiliki dukungan yang sangat baik untuk fitur JavaScript modern.

Fitur yang dibahas meliputi `let` dan `const` untuk variabel dengan *block scope*, *arrow function*, *template literal*, *destructuring*, operator *spread* dan *rest*, *default parameter*, *class*, Promise dan `async`/`await`, ES Modules, *enhanced object literal*, *optional chaining*, serta *nullish coalescing*.

Fitur-fitur ini membantu menulis kode yang lebih bersih, mudah dibaca, mudah dipelihara, dan menghindari jebakan umum JavaScript.

## Attribute

- **let / const:** `let` dapat diubah nilainya, sedangkan `const` tidak dapat di-*reassign*.
- **Arrow function:** sintaks ringkas dengan pengikatan `this` secara leksikal. Tidak digunakan untuk method objek yang membutuhkan `this`, fungsi konstruktor, dan *event handler* yang memerlukan `this` merujuk ke elemen.
- **Template literal:** interpolasi `${expression}` dan string multi-baris.
- **Destructuring:** mengambil nilai dari *array* atau properti objek.
- **Spread / rest:** memecah atau menggabungkan beberapa elemen menggunakan `...`.
- **Default parameter:** dipakai jika argumen bernilai `undefined` atau tidak diberikan.
- **Class:** mendukung pewarisan, *static method*, *getter*, *setter*, dan *private field*.
- **Promise:** memiliki status *pending*, *fulfilled*, dan *rejected*.
- **ES Modules:** mendukung *default* dan *named export/import*.
- **Optional chaining (`?.`) dan nullish coalescing (`??`):** akses properti dan pemberian nilai *default* yang lebih aman.

## Example

### code snipet 1

`let` dan `const`

```javascript
let skor = 70;
skor = 90; // let boleh diubah
const NAMA = 'Andi'; // const tidak boleh diubah
console.log(NAMA, skor); // Andi 90
```

### code snipet 2

*Arrow function*

```javascript
const kali = (a, b) => a * b;
console.log(kali(4, 5)); // 20
```

### code snipet 3

*Template literal* dan parameter *default*

```javascript
const sapa = (nama = 'Tamu') => `Halo, ${nama}!`;
console.log(sapa()); // Halo, Tamu!
console.log(sapa('Budi')); // Halo, Budi!
```

### code snipet 4

*Destructuring* dan *spread*

```javascript
const siswa = { nama: 'Sari', umur: 16 };
const { nama, umur } = siswa;
console.log(nama, umur); // Sari 16

const angka = [1, 2];
console.log([...angka, 3]); // [ 1, 2, 3 ]
```

### code snipet 5

`async`/`await`

```javascript
const ambilData = () => Promise.resolve('Data diterima');

async function tampilkan() {
  const hasil = await ambilData();
  console.log(hasil); // Data diterima
}

tampilkan();
```

## Security and Privacy

## Technical Summary

- Operasi sekuensial digunakan jika suatu proses bergantung pada hasil sebelumnya.
- Operasi paralel, misalnya dengan `Promise.all`, digunakan jika proses saling independen.
- Perhatikan *rate limit* saat memanggil API secara paralel.
- Kesalahan pada `async`/`await` ditangani dengan `try`/`catch`.

## Spesifications

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| Fitur ES6+ | Didukung dengan baik oleh versi modern Node.js (10+) |
| ES2020 ke atas | Didukung oleh versi Node.js yang lebih baru |
| `async`/`await` | Diperkenalkan pada ES2017 |
| *Private field* | ES2022+ |
| ES Modules | Gunakan ekstensi `.mjs` atau `"type": "module"`; versi lama memerlukan `--experimental-modules` |
| CommonJS | Dapat berdampingan dengan ES Modules dalam satu proyek |

## Reference
