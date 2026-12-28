---
date: 2026-12-24 09:00:00 +0700
title: Java Enums dan Enum Constructor
group: Java
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian enum, konstruktor enum, dan contoh pada Java
---

## General

`enum` adalah kelas khusus di Java yang berisi sekumpulan konstanta, yaitu nilai yang tidak berubah. Nama konstanta lazimnya ditulis dengan huruf kapital. Enum cocok untuk pilihan yang sudah pasti, seperti nama hari, warna, atau tingkatan.

## Attribute
| Bagian | Keterangan |
| `enum` | Kata kunci untuk membuat enum |
| Konstanta | Dipisahkan, diakses dengantitik, misalknay `Level.Low` |
| `value()` | Mengembalikan array berisi semua konstanta |
| `switch` | Sering dipakai untuk memeriksa nilai enum |

Enum dapa ditulis di luar atau di dalam kelas. Seperti kelas, enum bisa memiliki atribut dan metode. Namun enum tidak bisa dibuat dengan `new` dan tidak bida mewarisi kelas lain, meskipun bisa menimplementasika interface.

**Enum Constructor**
Konstruktor enum dijalankan otomatis saat konstanta dibuat tidak bisa dipanggil sendiri. Konstruktor enum bersifat `privat`, baik ditulis maupun tidak.
Dengan konstruktor, setiap konstanta bisa menyimpan datanya sendiri.
