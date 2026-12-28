---
date: 2026-12-24 09:00:00 +0700
title: SQL Stored Procedures
group: SQL
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian, sintaks, contoh, keamanan, dan kompabilitas stored procedure pada SQL
---

# General

## Apa itu Stored Procedures?
Prosedur yang disimpan adalah kode SQL precompil yang dapat disimpan dan digunakan kembali.

Jika anda memiliki query SQL yang anda tulis berulang-ulang, simpan itu sebagai prosedur yang disimpan, dan kemudian hanya menyebutnya untuk mengeksekusinya.

Prosedur yang disimpan juga dapat memiliki parameter, sehingga dapat bertindak berdasarkan nilai parameter (s) yang dilewati.

### Manfaat Utama Stored Procedures

- **Penggunaan ulang kode** - Prosedur yang sama dapat disebut dari berbagai aplikasi
- **Peningkatan Kinerja** - Prosedur yang disimpan sudah ditentukan sebelumnya dan berjalan lebih cepat
- **Keamanan Database** - Anda dapat mengatur isn pengguna untuk menjalankan prosedur tertentu (batas akses langsung ke tabel)
- **Pemeliharaan Wadah** - Saat memperbarui prosedur, secara otomatis memperbarui semua penggunanya

## Attribut 

### Syntax Stored Produres (SQL Server)

```sql
CREATE PROCEDURE nama_prosedur
  @parameter1 datatype,
  @parameter2 datatype
AS
BEGIN
  -- Pernyataan SQL yang akan dieksekusi
  SELECT kolom1, kolom2
  FROM nama_tabel
  WHERE kolomN = @parameterN;
END;
```
  
## Eksekusi Stored Procedures

```sql
EXEC nama_prosedur @parameter1 = 'nilai1', @parameter2 = 'nilai2';
```

## Menghapus Stored Procedures
Untuk menghapus prosedur yang disimpan, gunakan `DROP PROCEDURE` pernyataan:
```sql
DROP PROCEDURE nama_prosedur;
```

**Catatan:** Untuk memastikan bahwa `DROP PROCEDURE` Tidak mengembalikan kesalahan, juka prosedurnya hilang,tambahkan `IF EXISTS` klausa:

```sql
DROP PROCEDURE IF EXISTS nama_prosedur;
```

### Database Demo 
Di bawah ini adalah pilihan dari tabel "Pelanggan" di database sampel Northwind:
| CustomerID | Customer Name | ContactName | Addres | City | Postal Code | Country |
|---|---|---|---|---|---|---|
| 1 | Alfreds Futterkiste | Maria Andres | Obere Str. 57 | Berlin | 12209 | Germany |
| 2 | Ana Trujillo Emparedados y helados | Ana Trujillo | Avda. de Constitucion 2222 | Mexico D.F. | 05021 | Mexico |
| 3 | Antonio Moreno Taqueria | Antonio Moreno | Mataderos 2312 | Mexico D.F. | 05023 | Mexico |
| 4 | Around the Horn | Thomas Hardy | 120 Hanover Sq. | London | WA1 1DP | UK |

### Contoh Stored Procedures dengan Satu Parameter
SQL berikut menciptakan prosedur yang disimpan bernama "GetCustomersByity" yang dapat digunakan unruk memilih pelanggan dari kota dalam tabel "Pelanggan":
```sql
CREATE PROCEDURE GetCustomerByCity
  @City nvarchar(50)
AS
BEGIN
  SELECT * FROM Customers
  WHERE City = @city;
  END;
```
Di sini kita melakukan prosedur yang tersimpan dengan melewati kota (`London`) sebagai parameter, dan prosedur yang disimpan mengembalikan detail yang relevan dan tabel "Pelaggan": 

```sql
EXEC GetCustomersByCity @City = 'London';
```

### Stored Procedures Dengan Beberapa Parameter
Menambahkan beberapa parameter itu mudah. Hanya daftar setiap parameter dan data jenis yang dipisahkan oleh koma seperti yang ditunjukkan di bawah ini. 

SQL berikut menciptakan prosedur yang tersimpan yang memilih Pelanggan dari Kota tertentu dengan Kode Pos tertentu dari tabel "Pelanggan":

```sql
CREATE PROCEDURE GetCustomersCity
  @City nvarchar(50),
  @PostalCode nvarchar(10)
AS
BEGIN
  SELECT * FROM Customers
  WHERE City = @City AND PostalCode = @PostalCode;
END;
```
Eksekusi prosedur yang disimpan di atas sebagai berikut:

```sql
EXEC GetCustomersByCity @City = 'London', @PostalCode = 'WA1 1DP';
```

---

## Example

### Code Snippet 1: Menampilkan semua pelanggan

```sql
CREATE PROCEDURE GetAllCustomers
AS
BEGIN
  SELECT * FROM Customers;
END;
GO

EXEC GetAllCustomers;
```
### Code Snippet 2: Mencari pelanggan berdasarkan negara
```sql
CREATE PROCEDURE GetCustomersByCountry
  @Country nvarchar(50)
AS
BEGIN
  SELECT CustomerName, City FROM Customers
  WHERE Country = @Country;
END;
GO

EXEC GetCostumersByCountry @Country = 'Mexico';
```
### Code Snippet 3: Mencari pelanggan berdasarkan ID
```sql
CREATE PROCEDURE GetCustomerByID
  @CustomerID int
AS
BEGIN
  SELECT * FROM Customers
  WHERE CustomersID = @CustomerID;
END;
GO

EXEC GetCustomerByID @CustomerID = 1;
```
### Code Snippet 4: Mencari potongan nama pelanggan
```sql
CREATE PROCEDURE SearchCustomereName
  @Keyword nvachar(50)
AS
BEGIN
  SELECT CustomerName, ContactName FROM Customers
  WHERE CustomerName LIKE '%' + @Keyword + '%';
END;
GO

EXEC SearchCustomerName @Keyword ='Horn';
```
### Code Snippet 5. Menghitung jumlah pelanggan per negara
```sql
CREATE PROCEDURE CountCustomerByCountry
  @Country nvarchar(50)
AS
BEGIN
  SELECT COUNT(*) AS TotalCustomers FROM Customers
  WHERE Country = @Country;
END;
GO

EXEC CountCustomersByCountry @Country = 'Mexico';
```

## Security and Privacy
- **Pembatasan akses:** berikan izin `EXECUTE` kepada pengguna, misalnya `GRANT EXECUTE ON GetAllCustomers TO nama_pengguna;`.
- **SQL injection:** penggunaan parameter membantu mencegah serangan, tetapi prosedur tetap rentan jika menyusun SQL dinamis dengan menggabungkan masukan pengguna secara langsung.
- - **Privasi data:** tampilkan hanya kolom yang diperlukan. Hindari `SELECT*` pada tabel yang memuat data pribadi.
 
## Technical Summary

- Strored procedure disimpan dan dijalankan di server baris data.
- Parameter data berupa masukan (*input*) atau keluaran (*output*).
- Pada SQL server, sercana eksekusi dibuat saat prosedur dijalankan dan disimpan di *cache* untuk dipakai ulang.
- `Go` bukan perintah SQL, melainkan pemisah *batch* pada alat seperti SQL Server Mnagement Studio.

## Specifications

| Aspek | Keterangan |
|---|---|
| Bahasa | Transact-SQL (T-SQL) untuk contoh dalam dokumen ini |
| Membuat | `CACHE PROCEDURE` |
| Mengubah | `ALTER PROCEDURE` |
| Menjalankan | `EXEC` atau `EXECUTE` |
| Menghapus | `DROP PROCEDURE` |

## Compatibility
| Sistem basis data | Dukungan | Cara menjalanka | Catatan |
|---|---|---|---|
| SQL Server | Ya | `EXEC` | Sintaks yang digunakan dalam dokumen ini |
| MySQL | Ya | `CALL` | Parameter tanpa awalan `@`, umunya memerlukan `DELIMITER` |
| MariaDB | Ya | `CALL` | Mirip dengan MySQL |
| PostgreSQL | Ya (versi 11 ke atas) | `CALL` | Umumnya memakai PL/pgSQL |
| Oracle Database | Ya | `EXEC` (SQL*Plus) atau blok `BEGIN ... END` | Memakai PL/SQL |
| SQLite | Tidak | Tidak tersedia | Logika ditulis di aplikasi |

## Reference
Microsoft. (n.d.). CREATE PROCEDURE (Transact-SQL). Microsoft Learn. Retrieved December 27, 2026, from https://learn.microsoft.com/en-us/sql/t-sql/statements/create-procedure-transact-sql

W3Schools. (n.d.). SQL stored procedures. Retrieved December 27, 2026, from https://www.w3schools.com/sql/sql_stored_procedures.asp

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

## Compability 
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
