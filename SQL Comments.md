---
date: 2026-12-24 09:00:00 +0700
title: SQL Comments
group: SQL
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian, Jenis, dan contoh penggunaan pada SQL
---

## General

Komentar digunakn untuk menjelaskan kode SQL, atau untuk sementara mencegah eksekusi kode SQL (untuk debugging).

Komentar diabaikan oleh mesin database.

SQL mendukung komentar single-line `--`, dan komentar multi-line `/* */`.

**Catatan:** Kometar tidak didukung dalam database Microsoft Access.

## Atribut 

### SQL Single-line Komentar

Komentar single-line dimulai dengan `--` dan lanjutkan ke akhir baris.

Setiap Teks setelah `--` dan sampai akhir baris akan diabaikan.

Contoh berikut menggunakan kometar single-line sebagai penjelasan:
**Contoh**
```sql
-- Select all German Customers
SELECT * FROM Customers
WHERE Country = 'Germany';
```

Contoh berikut menggunlan komentar single-line untuk mengomentari akhir baris:
**Contoh**
```sql
SELECT * FROM Customers -- WHERE City='BEerlin';
```

Contoh berikut menggunakan komentar satu baris untuk mencegah sementara Eksekusi dari pernyataan SQL:
**Contoh**
```sql
-- SELECT 8 FROM Customers;
SELECT * FROM Products;
```

### SQL Multi-line Komentar
Komentar multi-line dimulai dengan `/*` dan berakhir dengan `*/`.

Setiap teks anatara `/*` dan `*/` akan diabaikan.

Contoh berikut ini menggunakan komentar multi-line sebagai penjelasan:
**Contoh**
```sql
/* Select all German customers
from Berlin */
SELECT * FROM Customers
WHERE Country = 'Germany' AND City = 'Berlin'
```

Contoh berikut menggunakan komentar multi-line untuk mengabaikan banyak pernyataan SQL:
**Contoh**
```sql
/* SELECT *FROM Customers;
SELECT * FROM Products;
SELECT * FROM Ordders;
SELECT * FROM Categories; */
SELECT * FROM Suppliers;
```

Untuk mengabaikan hanya bangian dari kode SQL, Anda juga dapat menggunkan komentar multi-line:
**Contoh**
```sql
SELECT CustomersName, /*City,*/ Country FROM Customers;
```

Contoh berikut menggunakan komentar multi-line untuk mengabaikan bagian dari pernyataan SQL:
**Contoh**
```sql
SELECT * FROM Customers WHERE (CustomerName LIKE 'L%'
OR CustomerName LIKE 'R%' /*OR CustomerName LIKE 'S%'
OR CustomerName Like 'T%' /*OR CustomerName LIKE 'W%')
AND COUNTRY='USA'
ORDER BY CustomerName;
```

## Example

### Code Snippet 1: Komentar satu baris sebagai penjelasan 
```sql
-- Menampilkan semua pelanggan 
SELECT * FROM Customers;
```

### Code Snippet 2: Komentar di akhir baris
```sql
SELECT * FROM Customers; -- WHERE Country = 'UK';
```

### Code Snippet 3: Menonaktifkan satu perintah
```sql
-- SELECT * FROM Suppliers;
SELECT * FROM Customers;
```

### Code Snippet 4: Komentar banyak baris sebagai penjelasan 
```sql
/*Menampilkan pelanggan
  yang berasal dari London */
SELECT * FROM Customers
WHERE City = 'London';
```

### Code Snippet 5: Menonaktifkan sebagai perintah
```sql
SELECT CustomersName, /* Addres, */ City FROM Cutomers;
```

## Security and Privacy
- Janagan menulisa kata sandi, kunci akses, atau data prbadi di dalam komentar.
- Simbol komentar sering dimanfaatkan dalam serangan SQL injection untuk memotong sisa query. Gunakan query berparameter.

## Technical Summary
Mesin basis data melewati isi komntar saat menjalankan perintah, sehingga komentar tidak memengaruhi hasil query. Hindari komentar bersarang (komentar di dalam komentar) karena dukungannya berbeda antar sistem.

## Specifications
| Aspek | Keterangan |
|---|---|
| Standar bahasa |ISO/IEC 9075 (SQL) |
| Satu baris | `-- teks` |
| Banyak baris | `/* teks */` |

## Compatibility
| Sistem | `--` | `/* */` | Catatan |
|---|---|---|---|
| SQL Server | Ya | Ya | Mendukung Komentar bersarang |
| MySQL | Ya | Ya | Perlu spasi setelah `--`, juga mendukung `#` |
| MariaDB | Ya | Ya | Mirip dengan MySQL |
| PostgreSQL | Ya | Ya | Mendukung komentar bersarang |
| Oracle Database | Ya | Ya | |
| Oracle Datbase | Ya | Ya | | 
| SQLite | Ya | Ya | |
| Microsoft Access | Tidak | Tidak | |

## Reference

Oracle.(n.d.).*Comments*.MySQL8.0 Reference Manual.Retrieved December 27,2026,from https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/comments.html
W3Schools.(n.d.).*SQLcomments*>Retrieved December 27,2026,from https://www.w3schools.com/sql/sql_comments.asp
