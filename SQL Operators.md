---
date: 2026-12-24 09:00:00 +0700
title: SQL Operators
group: SQL
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian, Jenis, dan contoh penggunaan operator pada SQL
---

## General
Operator SQL adalah kata kunci dan simbol yang digunakan untuk melakukan operasi dengan nilai data.

Operator SQL digunakan dalam pernyataan SQL seperti `SELCT`, `WHERE`, `LIKE`, dan seterusnya.

Operator SQL dikategorikan ke dalam jenis berikut:
  - Operator Aritmatika
  - Operator Perbandingan
  - Operator Gabungan
  - Operator Bitwise
  - Operator Logis

## Attribute

### Operator Aritmatika SQL
| Operator | Deskripsi | 
|---|---|
| `+` | Penjumlahan |
| `-` | Pengurangan | 
| `*` | Perkalian |
| `/` | Pembagian |
| `%` | Modulus |

### Operator Perbandingan SQL
| Operator | Deskripsi |
|---|---|
| `=` | Sama dengan |
| `>` | Lebih besar dari |
| `<` | Lebih kecil dari |
| `>=` | Lebih besar atau sama dengan |
| `<=` | Lebih kecil atau sama dengan |
| `<>` | Tidak atau sama dengan |

### Operator Gabungan SQL 
| Operator | Deskripsi |
|---|---|
| `+=` | Tambah lalu simpan |
|` -=` | Kurang lalu simpan |
| `*=` | Kali lalu simpan |
| `/=` | Bagi lalu simpan |
| `%=` | Modulus lalu simpan |
| `&=` | Bitwise AND lalu simpan |
| `^=` | Bitwise XOR (OR eksklusif) lalu simpan |
| `\|=` | Bitwise OR lalu simpan |

### Operator SQL Bitwise
| Operator | Deskripsi | 
|---|---|
| `&` | AND bitwise |
| `|\` | OR bitwise |
| `^` | OR eksklusif (XOR) bitwise | 
| `~` | Not bitwisw |

### Operator Logika SQL
| Operator | Deskripsi |
|---|---|
| `ALL` | TRUE jika semua nilai dari subquery memenuhi kondisi |
| `AND` | TRUE jika semua kondisi yang dipindahkan `AND` bernilai TRUE |
| `ANY` | TRUE juka ada nilai dari subquery yang memenuhi kondisi |
| `BETWEEN` | TRUE jika operand berada dalam rentang perbandingan |
| `EXISTS` | TRUE jika subquery menghasilkan satu baris data atau lebih |
| `IN` | TRUE jika operand sama dengan salah satu dari daftar ekspresi |
| `LIKE` | TRUE jika operan cocok dengan suatu pola |
| `NOT` | Menampilkan data jika kondisi TIDAK TRUE |
| `OR` | TRUE jika sal satu kondisi yang dipisahkan `OR bernilai TRUE |
| `SOME` | TRUE jika ada nilai dari subquery yang memenuhi kondisi |

## Example

### Code Snippet 1: Operator Aritmatika 
```sql 
SELECT 10 +5 AS hasil; -- hasilnya 15
```

### Code Snippet 2: Operator Perbandingan 
```sql
SELECT * FROMCustomers
WHERE CustomerID > 2;
```

### Code Snippet 3: Operator Gabungan 
```sql
DECLARE @angka int = 10
SET @angka += 5;
SELECT @angka AS hasil; -- hasinya 15
```

### Code Snippet 4: Operator Bitwise 
```sql
SELECT 6 & 3 AS hasil; -- hasinya 2
```

### Code Snippet 5:Operator Logis 
```sql
SELECT * FROM Customers
WHERE Country = 'Mexico' AND City = 'Mexico D.F';
```
Security and Privacy
- Jangan menggabungkan masukan pengguna langsung ke dalam kondisi `WHERE`. Masukan seperti `OR 1=1` dapat dimanfaatkan untuk SQL injection. Gunakan query berparameter.
- Periksa kondisi `WHERE` sebelum menjalankan `UPDATE` atau `DELETE` agar dua data yang berubah tidak melebihi yang dimaksud.

## Technical Summary
Operator dijalankan menurut prioritas, misalnya perkalian sbelum penjumlahan, serta `NOT`, lalu `AND`, lalu `OR`. Gunakan tanda kurung untuk memperjelas urutan. Perbandingan dengan `NULL` menggunakan `IS NULL`, bukan `= NULL`.

## Specifications
| Aspek | Keterangan |
|---|---|
| Standar bahasa | ISO/IEC 9075 (SQL) |
| Dialek contoh | Transact-SQL(SQL Server) |
| Operator bitwise dan gabungan | Dukungannya anatar sistem basis data |

## Compatibility 
| Sistem | Perbandingan dan logika | Operator gabungan | Catatan |
|---|---|---|---|
| SQL Server | Ya | Ya | Mendukung semua operator di atas |
| MySQL | Ya | Tidak | `^` berarti XOR |
| MariaDB | Ya | Tidak | Mirip dengan MySQL |
| PostgreSQL | Ya | Tidak | `^` berarti pangkat, XOR memakai `#` |
| Oracle Database | Ya | Tidak | Modulus memakai `MOD()` |
| SQLite | Sebagian | Tidak | Tidak mendukung `ALL`, `ANY`, `SOME` |

## Reference
Microsoft.(n.d.).*Operators(Transact-SQL)*.McrosoftLearn.RetrievedDecember27,26,from https://learn.microsoft/sql/t-sql/language-elements/operators-transact-sql
W3Schools.(n.d.).*SQLoperators*.RetrievedDecember27,2026,from https://www.w3schools/sql/sql_operators.asp
