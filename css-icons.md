---
date: 2026-12-29T09:00:00+07:00
title: CSS Icons
group: CSS
sorts: 1
terms: stylesheet
owner: Alisa Andini Berliana Fitri
description: Adding icons to HTML pages with Font Awesome, Bootstrap, and Google Icons
---

## General

Ikon dapat ditambahkan ke halaman HTML dengan mudah menggunakan *icon library*, yaitu dengan menambahkan nama kelas ikon ke elemen HTML *inline* seperti `<i>` atau `<span>`. Ikon tersebut berupa vektor yang dapat diskalakan dan dikustomisasi dengan CSS, misalnya ukuran, warna, dan bayangan.

*Icon library* yang dibahas adalah Font Awesome, Bootstrap (Glyphicons), dan Google Icons. Ketiganya dipasang dengan menambahkan kode pada bagian `<head>` halaman HTML.

## Attribute

| Library | Cara memasang | Contoh penulisan |
| --- | --- | --- |
| Font Awesome | Kode dari fontawesome.com di `<head>` | `<i class="fas fa-cloud"></i>` |
| Bootstrap (Glyphicons) | `<link>` Bootstrap 3.3.7 di `<head>` | `<i class="glyphicon glyphicon-cloud"></i>` |
| Google Icons | `<link>` Material Icons di `<head>` | `<i class="material-icons">cloud</i>` |

## Example

### code snipet 1

Ikon awan (Font Awesome)

```html
<head>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
</head>
<body>
  <i class="fas fa-cloud"></i>
</body>
```

### code snipet 2

Ikon hati berwarna (Font Awesome)

```html
<head>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
</head>
<body>
  <i class="fas fa-heart" style="color: red;"></i>
</body>
```

### code snipet 3

Ikon pengguna berukuran besar (Bootstrap)

```html
<head>
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
</head>
<body>
  <i class="glyphicon glyphicon-user" style="font-size: 40px;"></i>
</body>
```

### code snipet 4

Ikon dengan teks (Google Icons)

```html
<head>
  <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
</head>
<body>
  <p><i class="material-icons">attachment</i> Lampiran</p>
</body>
```

### code snipet 5

Ikon di dalam tombol (Google Icons)

```html
<head>
  <link rel="stylesheet" href="https://fonts.googleapis.com/icon?family=Material+Icons">
</head>
<body>
  <button><i class="material-icons">traffic</i> Lalu lintas</button>
</body>
```

## Security and Privacy

## Technical Summary

- Ikon ditampilkan dengan nama kelas pada elemen *inline*.
- Pada Google Icons, nama ikon ditulis di dalam elemen.
- Bootstrap dan Google Icons tidak perlu diunduh atau diinstal.

## Spesifications

## Compability

| Teknologi | Kompatibilitas |
| --- | --- |
| HTML | Ikon dipasang pada elemen *inline* seperti `<i>` atau `<span>` |
| CSS | Ukuran, warna, dan bayangan ikon dapat dikustomisasi |

## Reference
