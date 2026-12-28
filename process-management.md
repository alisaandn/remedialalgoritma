---
date: 2026-12-28T09:00:00+07:00
title: Process Management
group: Node.js
sorts: 2
terms: programing
owner: Alisa Andini Berliana Fitri
description: Controlling the lifecycle of a Node.js application
---

## General

Manajemen proses di Node.js adalah pengendalian siklus hidup aplikasi, meliputi memulai dan menghentikan aplikasi, memulai ulang setelah *crash*, memantau performa, menangani sinyal sistem, dan mengelola *environment variable*.

Objek `process` memberikan informasi dan kontrol atas proses Node.js yang sedang berjalan. Untuk lingkungan produksi, *process manager* seperti PM2 digunakan agar aplikasi tetap berjalan dengan lancar. Node.js juga dapat menjalankan perintah sistem dan skrip lain melalui modul `child_process`.

Manajemen proses yang efektif penting untuk membangun aplikasi Node.js yang andal dan mudah dipelihara.

## Attribute

- **Informasi proses:** `process.pid`, `process.platform`, `process.version`, `process.memoryUsage()`, dan `process.argv`.
- **Menghentikan proses:** `process.exit(0)` untuk sukses dan `process.exit(1)` untuk error.
- **Event proses:** `beforeExit`, `SIGINT`, `SIGTERM`, dan `uncaughtException`.
- **PM2:** mendukung *load balancing*, pemantauan, dan manajemen log.
- **Environment variable:** pasangan *key-value* yang mengonfigurasi perilaku aplikasi.
- **Child process:** `exec` untuk perintah sederhana dan `spawn` untuk keluaran data yang besar.

## Example

### code snipet 1

Informasi proses (hasilnya berbeda di tiap komputer)

```javascript
console.log(process.pid); // nomor proses
console.log(process.platform); // sistem operasi
console.log(process.version); // versi Node.js
```

### code snipet 2

*Environment variable*

```javascript
const port = process.env.PORT || 3000;
console.log(port); // 3000 jika PORT belum diatur
```

### code snipet 3

Menghentikan program

```javascript
console.log('Program selesai'); // Program selesai
process.exit(0); // 0 artinya sukses
console.log('Baris ini tidak dijalankan');
```

### code snipet 4

Menangani Ctrl+C

```javascript
process.on('SIGINT', () => {
  console.log('Program dihentikan');
  process.exit(0);
});

console.log('Tekan Ctrl+C untuk berhenti');
setInterval(() => {}, 1000); // menjaga program tetap berjalan
```

### code snipet 5

Menjalankan perintah dengan *child process*

```javascript
const { exec } = require('child_process');

exec('node --version', (error, stdout) => {
  if (error) {
    console.error(error.message);
    return;
  }
  console.log(stdout); // versi Node.js
});
```

## Security and Privacy

- Jangan memasukkan data sensitif ke dalam sistem kontrol versi.
- Gunakan berkas `.env` untuk pengembangan lokal.
- Atur *environment variable* produksi melalui platform hosting.

## Technical Summary

- **Process object:** mengakses informasi sistem dan proses.
- **Process control:** memulai, menghentikan, dan mengelola siklus hidup aplikasi.
- **Environment variable:** mengonfigurasi aplikasi di berbagai lingkungan.
- **Performance monitoring:** melacak penggunaan memori dan CPU dengan `process.memoryUsage()` dan `process.cpuUsage()`.

## Spesifications

## Compability

| Teknologi | Kegunaan bersama Node.js |
| --- | --- |
| PM2 | Mengelola proses aplikasi di produksi |
| dotenv | Memuat *environment variable* dari berkas `.env` |
| Platform hosting | Mengatur *environment variable* produksi |

## Reference
