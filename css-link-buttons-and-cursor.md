---
date: 2026-12-29T09:00:00+07:00
title: CSS Link Buttons and Cursor
group: CSS
sorts: 3
terms: stylesheet
owner: Alisa Andini Berliana Fitri
description: Creating link buttons and changing cursor styles with CSS
---

## General

CSS dapat digunakan untuk membuat link HTML tampil sebagai tombol atau kotak dengan menggabungkan beberapa properti, seperti `background-color`, `color`, `border`, `padding`, `text-align`, `text-decoration`, dan `display`.

Selain itu, properti `cursor` dapat digunakan untuk mengubah tampilan kursor mouse, yang berguna pada link.

## Attribute

- **`background-color` dan `color`:** warna latar dan warna teks tombol.
- **`border`:** garis tepi tombol.
- **`padding`:** jarak antara teks dan tepi tombol.
- **`text-decoration: none`:** menghapus garis bawah link.
- **`display`:** `inline-block` atau `block` untuk bentuk tombol.
- **Nilai `cursor`:** `auto`, `crosshair`, `default`, `e-resize`, `help`, `move`, `n-resize`, `ne-resize`, `nw-resize`, `pointer`, `progress`, `s-resize`, `se-resize`, `sw-resize`, `text`, `w-resize`, dan `wait`.

## Example

### code snipet 1

Tombol merah

```html
<style>
a {
  background-color: #f44336;
  color: white;
  padding: 14px 25px;
  text-decoration: none;
  display: inline-block;
}
a:hover { background-color: red; }
</style>

<a href="https://google.com">Klik Saya</a>
```

### code snipet 2

Tombol dengan garis tepi

```html
<style>
a {
  color: black;
  border: 2px solid green;
  padding: 10px 20px;
  text-decoration: none;
  display: inline-block;
}
a:hover { background-color: green; color: white; }
</style>

<a href="https://google.com">Daftar</a>
```

### code snipet 3

Tombol sudut bulat

```html
<style>
a {
  background-color: blue;
  color: white;
  padding: 10px 20px;
  border-radius: 20px;
  text-decoration: none;
  display: inline-block;
}
</style>

<a href="https://google.com">Masuk</a>
```

### code snipet 4

Tombol selebar halaman

```html
<style>
a {
  background-color: black;
  color: white;
  padding: 12px;
  text-align: center;
  text-decoration: none;
  display: block;
}
</style>

<a href="https://google.com">Lanjutkan</a>
```

### code snipet 5

Dua tombol berdampingan

```html
<style>
a {
  background-color: green;
  color: white;
  padding: 10px 20px;
  text-decoration: none;
  display: inline-block;
}
</style>

<a href="https://google.com">Ya</a>
<a href="https://google.com">Tidak</a>
```

## Security and Privacy

## Technical Summary

## Spesifications

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| HTML | Tombol dibuat dari elemen link `<a>` |

## Reference
