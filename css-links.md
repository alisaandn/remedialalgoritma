---
date: 2026-12-29T09:00:00+07:00
title: CSS Links
group: CSS
sorts: 2
terms: stylesheet
owner: Alisa Andini Berliana Fitri
description: Styling HTML links with CSS
---

## General

Link HTML dapat diberi gaya dengan berbagai properti CSS, seperti `color`, `text-decoration`, `background-color`, `font-size`, `font-weight`, dan `font-family`.

Link juga dapat diberi gaya berbeda sesuai statusnya, yaitu `:link`, `:visited`, `:hover`, dan `:active`. Properti `text-decoration` paling sering digunakan untuk menghapus garis bawah, sedangkan `background-color` digunakan untuk memberi warna latar pada link.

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

## Technical Summary

- `:hover` harus ditulis setelah `:link` dan `:visited`.
- `:active` harus ditulis setelah `:hover`.

## Spesifications

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| HTML | CSS diterapkan pada elemen link `<a>` |

## Reference
