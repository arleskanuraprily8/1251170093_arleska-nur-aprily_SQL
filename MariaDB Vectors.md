---
date: 2026-12-24 09:00:00 +0700
title: MariaDB Vectors
group: MariaDB
sort: 1
terms: Programming
owner: Arleska Nur Aprily
description: Pengertian, sintaks, contoh, keamanan, dan kompabilitas stored procedure pada SQL
---

## General 
Vector adalah daftar angka yang berurutan. Model AI dapat mengubah isi, misalnya teks, menjadi vector (embedding), sehingga isi yang maknanya mirip memiliki vector yang berdekatan.

MariaDB Vertor membuat MariaDB Server dapat berfungsi sebagai basis data vector relasional: vector disimpan dan dicari langsung di dalam basis data. Fitur ini cocok untuk pencarian semantik dan Retrieval-Augmented Generation (RAG).

Fitur ini diperkenalkan pada MariaDB Community Server 11.7 dan tersedia pada versi LTS mulai 11.8.

## Attribute
| Bagian | Keterangan |
|---|---|
| `VECTOR(n) | Tipe data untuk vektor berisi `n` angka |
| `VECTOR INDEX` | Indeks untuk mempercepat pencarian kemiripan |
| `DISTANCE` | Jenis jarak: `eunclidean` (bawaan) atau `cosine` |
| `M` | Pengaturan indeks. Makin besar makin akurat, tetapi lebih lambat dan boros memori |
| `VEC_FromText()` | Mengubah teks seperti``[123]`` menjadi vector |
| `VEC_DISTANCE_EUCLIDEAN()` | Menghitung jarak Euclidean |
| `VEC_DISTANCE_COSINE() | Menghitung jarak cosine |
| `VEC_DISTANCE() | Mengikuti jenis indeks yang dipakai |

Indeks vector memakai algoritma HNSW yang dimodifikasi, yaitu pencarian tetangga terdekat secara perkiraan.

**Membuat Tabel**
```MariaDB
CREATE TABLE embeddings (
  doc_id BIGINT UNSIGNED PRIMARY KEY,
  embedding VECTOR(1536) NOT NULL,
  VECTOR INDEX (embedding) M=8 DISTANCE=cosine
);
```

**Agar Indeks Terpakai**
Gunakan `ORDER BY VEC_DISTANCE...(kolom, vector)` secara menaik bersama `LIMIT`. Jika fungsi jarak dibungkus perhitungan lain, atau hanya dipakai di `WHERE`, seluruh tabel akan diperiksa.

## Example

**Persiapan**
```MariaDB
CREATE TABLE buah (
  id INT PRIMARY KEY,
  nama VARCHAR(20),
  v VECTOR(3) NOT NULL,
  VECTOR INDEX (v)
);
```

### Code Snippet 1: Menambah satu data
```MariaDB
INSERT INTO buah VALUES (1, 'Apel', VEC_FromText('[1,2,3]'));
```

### Code Snippet 2: Menambah beberapa data
```MariaDB
INSERT INTO buah VALUES
  (2, 'Jeruk', VEC_FromText('[2,3,4]')),
  (3, 'Pisang', VEC_FromText('[8,8,8]'));
```

### Code Snippet 3: Melihat vector
```MariaDB
SELECT nama, VEC_ToText(v) FROM buah;
```

### Code Snippet 4: Mencari yang paling mirip
```MariaDB
SELECT nama FROM buah
ORDER BY VEC_DISTANCE_EUCLIDEAN(v, VEC_FromText('[1,2,3]'))
LIMIT 2;
```

### Code Snippet 5: Menghitung jarak consine
```MariaDB
SELECT VEC_DISTANCE_COSINE(
  VEC_FromText('[1,2,3]'),
  VEC_FromText('[3,5,7]')
);
```

## Security and Privacy
- Embedding dibuat dari data asli, jadi perlakukan sebagai data sensitif jika sumbernya sensitif.
- Batasi hak akses pengguna basis data
- Periksa kebijakan privasi layanan AI sebelum mengirim data untuk dibuatkan embedding.

## Technical Summary
Vector disimpan sebagai bilangan pecahan 32-bit, sedangkan indeksnya memakai `int16`. Jarak yang lebih kecil berarti data lebih mirip. MariaDB tidak menyediakan fungsi dot product.

## Specifications
| Aspek | Keterangan |
|---|---|
| Tipe data | `VECTOR(n) |
| Algoritma indeks | HNSW yang dimodifikasi |
| Jarak | Euclidean dan cosine |

## Compatibility 
| Teknologi | Dukungan 
|---|---|
| MariaDB Community Server | 11.7 ke atas (LTS mulai 11.8) |
| MariaDB Enterprise Server | 11.4.5-3 ke atas |
| Framework AI | Terintegrasi beberapa framework |

## Referance
MariaDB. (n.d.-a). Vector overview. MariaDB Documentation. Retrieved December 28, 2026, from https://mariadb.com/docs/server/reference/sql-structure/vectors/vector-overview

MariaDB. (n.d.-b). Vectors. MariaDB Documentation. Retrieved December 28, 2026, from https://mariadb.com/docs/server/reference/sql-structure/vectors
