---
date: 2026-12-28T09:00:00+07:00
title: TypeScript
group: Node.js
sorts: 3
terms: programing
owner: Alisa Andini Berliana Fitri
description: Using TypeScript with Node.js
---

## General

TypeScript adalah *superset* dari JavaScript yang menambahkan *static typing* opsional. TypeScript membantu menangkap error lebih awal serta menulis kode yang lebih aman dan mudah dipelihara.

Untuk menggunakannya di Node.js, pasang TypeScript dan definisi tipe, tulis kode dalam berkas `.ts`, lalu kompilasi menjadi JavaScript. Konfigurasi proyek diatur melalui `tsconfig.json`.

TypeScript cocok untuk basis kode besar, API yang membutuhkan keamanan tipe, proyek jangka panjang, dan struktur data yang kompleks.

## Attribute

- **Tipe dasar:** `boolean`, `number`, `string`, *array*, *tuple*, dan *enum*.
- **Interface dan type alias:** mendefinisikan bentuk data, termasuk properti opsional.
- **Opsi kompiler:** `target`, `module`, `strict`, `outDir`, dan `rootDir`.
- **Manfaat:** keamanan tipe, dukungan IDE yang lebih baik, kode yang mendokumentasikan diri, *refactoring* lebih mudah, dan penerapan bertahap.

## Example

### code snipet 1

Tipe dasar

```typescript
let nama: string = 'Andi';
let umur: number = 16;
let aktif: boolean = true;
console.log(nama, umur, aktif); // Andi 16 true
```

### code snipet 2

*Array* bertipe

```typescript
let nilai: number[] = [80, 90];
nilai.push(100);
console.log(nilai); // [ 80, 90, 100 ]
```

### code snipet 3

*Function* dengan tipe

```typescript
function tambah(a: number, b: number): number {
  return a + b;
}

console.log(tambah(3, 4)); // 7
```

### code snipet 4

*Interface* (tanda `?` berarti properti boleh tidak diisi)

```typescript
interface Siswa {
  id: number;
  nama: string;
  email?: string;
}

const siswa: Siswa = { id: 1, nama: 'Sari' };
console.log(siswa.nama); // Sari
```

### code snipet 5

Server HTTP sederhana. Setelah dijalankan, buka `http://localhost:3000`. Untuk pemeriksaan tipe, instal `@types/node`.

```typescript
import http from 'http';

const server = http.createServer((req, res) => {
  res.end('Halo, TypeScript!');
});

server.listen(3000, () => {
  console.log('Server berjalan di port 3000');
});
```

## Security and Privacy

## Technical Summary

Perintah untuk menyiapkan proyek:

```bash
npm init -y
npm install --save-dev typescript @types/node
npx tsc --init
```

## Spesifications

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| JavaScript | TypeScript adalah *superset* JavaScript dan dapat diterapkan bertahap |
| Node.js | Kode `.ts` dikompilasi menjadi JavaScript |
| Express | Digunakan bersama paket tipe `@types/express` |

## Reference
