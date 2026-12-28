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
- **Privasi data:** tampilkan hanya kolom yang diperlukan. Hindari `SELECT*` pada tabel yang memuat data pribadi.
 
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
