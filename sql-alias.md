---
date: 2026-12-28T20:38:00+07:00
title: SQL Alias
group: SQL
sorts: 1
terms: programing
owner: Alisa Andini Berliana Fitri
description: Using aliases to give temporary names to columns and tables in SQL
---

## General

SQL Alias adalah nama sementara untuk kolom atau tabel yang dibuat dengan kata kunci `AS`. Alias sering digunakan agar nama kolom lebih mudah dibaca, dan hanya berlaku selama query tersebut dijalankan.

Alias dapat dipakai pada kolom, pada tabel, dan pada gabungan beberapa kolom. Alias yang mengandung spasi harus diapit kurung siku atau tanda kutip ganda. Pada tabel, alias terasa manfaatnya saat melakukan join karena query menjadi lebih singkat dan mudah dibaca.

Alias berguna ketika:

- Ada lebih dari satu tabel yang terlibat dalam sebuah query
- Fungsi digunakan dalam query
- Nama kolom panjang atau sulit dibaca
- Dua kolom atau lebih digabungkan menjadi satu

## Attribute

### Syntax

Alias untuk kolom:

```sql
SELECT nama_kolom AS nama_alias
FROM nama_tabel;
```

Alias untuk tabel:

```sql
SELECT nama_kolom(s)
FROM nama_tabel AS nama_alias;
```

### Demo Database

Data dari tabel `Pelanggan` yang digunakan dalam contoh:

| IDPelanggan | NamaPelanggan | NamaKontak | Alamat | Kota | KodePos | Negara |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Alfreds Futterkiste | Maria Anders | Obere Str. 57 | Berlin | 12209 | Jerman |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de la Constitucion 2222 | Meksiko D.F. | 05021 | Meksiko |
| 3 | Antonio Moreno Taqueria | Antonio Moreno | Mataderos 2312 | Meksiko D.F. | 05023 | Meksiko |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | BR |
| 5 | Berglunds snabbkop | Christina Berglund | Berguvsvagen 8 | Lulea | S-958 22 | Swedia |

## Example

### code snipet 1

**Alias untuk kolom.** Mengganti judul kolom pada hasil query.

```sql
SELECT IDPelanggan AS ID, NamaPelanggan AS Pelanggan
FROM Pelanggan;
```

### code snipet 2

**Alias yang mengandung spasi.** Alias diapit tanda kutip ganda. SQL Server juga menerima kurung siku.

```sql
SELECT NamaProduk AS "Produk Terbaik Saya"
FROM Produk;
```

### code snipet 3

**Menggabungkan beberapa kolom.** `CONCAT` menyatukan empat kolom menjadi satu kolom bernama `AlamatLengkap`.

```sql
SELECT NamaPelanggan,
CONCAT(Alamat, ', ', KodePos, ' ', Kota, ', ', Negara) AS AlamatLengkap
FROM Pelanggan;
```

### code snipet 4

**Alias untuk tabel.** Nama tabel disingkat menjadi `p`.

```sql
SELECT p.NamaPelanggan, p.Kota
FROM Pelanggan AS p
WHERE p.Negara = 'Meksiko';
```

### code snipet 5

**Alias pada fungsi.** Menghitung jumlah pelanggan di setiap negara.

```sql
SELECT Negara, COUNT(*) AS JumlahPelanggan
FROM Pelanggan
GROUP BY Negara
ORDER BY JumlahPelanggan DESC;
```

## Security and Privacy

---

## Technical Summary

Alias dibuat dengan kata kunci `AS` dan hanya berlaku selama query dijalankan. Penulisan alias dan penggabungan kolom dapat berbeda antar sistem database.

## Spesifications

---

## Compability

| Kebutuhan | Sistem database | Penulisan |
| --- | --- | --- |
| Alias dengan spasi | Tergantung sistem database | `[ ]` atau `" "`, sebagian hanya mengizinkan salah satunya |
| Menggabungkan kolom | SQL Server | `Alamat + ', ' + Kota` |
| Menggabungkan kolom | MySQL | `CONCAT(Alamat, ', ', Kota)` |
| Menggabungkan kolom | Oracle | `Alamat \|\| ', ' \|\| Kota` |

## Reference

---
