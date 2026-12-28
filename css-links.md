---
date: 28-12-2026
title: CSS Links
group: CSS
sorts: 2
terms: stylesheet
owner: Alisa Andini Berliana Fitri
description: Styling HTML links with CSS
---

## General

**1. Menambahkan Icon**

- Icon dapat ditambahkan ke halaman HTML menggunakan **icon library**.
- Cukup tambahkan nama class icon ke elemen HTML seperti `<i>` atau `<span>`.
- Icon berbentuk vektor sehingga dapat diperbesar atau diperkecil tanpa kehilangan kualitas.
- Tampilan icon dapat dikustomisasi menggunakan CSS, seperti ukuran, warna, dan bayangan.

**2. Jenis Icon Library**

**a. Font Awesome**

- Untuk menggunakan Font Awesome, tambahkan kode `<script>` pada bagian `<head>` HTML.
- Contoh:

```html
<script src="https://kit.fontawesome.com/yourcode.js" crossorigin="anonymous"></script>
```

\- Penggunaan:

```html
<i class="fas fa-cloud"></i>
<i class="fas fa-heart"></i>
<i class="fas fa-car"></i>
```

**b. Bootstrap Icons (Glyphicons)**

- Untuk menggunakan Bootstrap Icons, tambahkan link CSS Bootstrap pada bagian `<head>`.
- Tidak perlu mengunduh atau menginstal library secara terpisah.
- Contoh:

```html
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
```

\- Penggunaan:

```html
<i class="glyphicon glyphicon-cloud"></i>
<i class="glyphicon glyphicon-user"></i>
```

**c. Google Icons (Material Icons)**

- Untuk menggunakan Google Icons, tambahkan link CSS Material Icons pada bagian `<head>`.
- Tidak perlu mengunduh atau menginstal library secara terpisah.
- Contoh:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
```

\- Penggunaan:

```html
<i class="material-icons">cloud</i>
<i class="material-icons">favorite</i>
<i class="material-icons">attachment</i>
```

**3. Mengatur Tampilan Icon**

Icon dapat dikustomisasi menggunakan CSS, antara lain:

- `color`: mengubah warna icon.
- `font-size`: mengubah ukuran icon.

Contoh:

```html
<!-- Icon hati berwarna merah -->
<i class="fas fa-heart" style="color: red;"></i>

<!-- Icon pengguna berukuran besar -->
<i class="glyphicon glyphicon-user" style="font-size: 40px;"></i>
```

**4. Menambahkan Icon pada Elemen HTML**

Icon juga dapat digunakan bersama elemen HTML lainnya, seperti teks dan tombol.

Contoh:

```html
<!-- Icon dengan teks -->
<p><i class="material-icons">attachment</i> Lampiran</p>

<!-- Icon di dalam tombol -->
<button><i class="material-icons">traffic</i> Lalu lintas</button>
```
## Attribute

- **`:link`:** link yang belum dikunjungi.
- **`:visited`:** link yang telah dikunjungi.
- **`:hover`:** link saat kursor berada di atasnya.
- **`:active`:** link pada saat diklik.

## Example

### code snipet 1

Warna dan huruf tebal

```html
<style>
a { color: hotpink; font-weight: bold; }
</style>

<a href="https://google.com">Buka Google</a>
```

### code snipet 2

Warna sesuai status

```html
<style>
a:link { color: red; }
a:visited { color: green; }
a:hover { color: hotpink; }
a:active { color: blue; }
</style>

<a href="https://google.com">Buka Google</a>
```

### code snipet 3

Garis bawah saat disorot

```html
<style>
a { text-decoration: none; }
a:hover { text-decoration: underline; }
</style>

<a href="https://google.com">Buka Google</a>
```

### code snipet 4

Warna latar

```html
<style>
a { background-color: yellow; }
a:hover { background-color: lightgreen; }
</style>

<a href="https://google.com">Buka Google</a>
```

### code snipet 5

Membesar saat disorot

```html
<style>
a:hover { font-size: 150%; cursor: pointer; }
</style>

<a href="https://google.com">Buka Google</a>
```

## Security and Privacy
---

## Technical Summary
---

## Spesifications
---

## Compability

HTML : CSS diterapkan pada elemen link `<a>`

## Reference
CSS icons. (n.d.). Www.W3schools.Com. Retrieved December 29, 2026, from https://www.w3schools.com/css/css_icons.asp
