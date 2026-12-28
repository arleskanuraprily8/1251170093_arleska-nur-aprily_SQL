---
date: 2026-12-24 09:00:00 +0700
title: Tailwind Gap
group: Tailwind
sort: 1
terms: Programming
owner: Arleska Nur Aprily
description: Utility Tailwind CSS v2 untuk mengatur jarak antar item pada grid dan flexbox.
---

## General
Utility `gap` di Tailwind CSS dipakai untuk mengatur jarak (gutter) anatar item pada layout grid dan flexbox. Dokumen ini memakai Tailwind CSS versi 2.

## Attribute
| Class | Properti CSS | Arah jarak |
|---|---|---|
| `gap-{ukuran}` | `gap` | Antar baris dan antar kolom |
| `gap-x-{ukuran}` | `colum-gap` | Anatr-kolom | 
| `gap-y-{ukuran}` | `row-gap` | Antar baris |

**Contoh Ukuran**
| Class | Nilai |
|---|---|
| `gap-0` | `0px` |
| `gap-px` | `1px` |
| `gap-1` | `0.25rem` |
| `gap-2` | `0.5rem` |
| `gap-4` | `1rem` |
| `gap-8` | `2rem` |
| `gap-96` | `24rem` |

Skala ukurannya mengikuti skala spancing Tailwind.

**Responsif**
Tambahkan awalan ukuran layar, misalnya `md:gap-6`, agar jarak berubah mulai dari layar ukuran sedang.

**Kustomisasi**
Skala `gap` dapat ditambahkan di `tailwind.config.js`.
```javascript
module.exports = {
  theme: {
    extend: {
      gap: { '13': '3.25rem' },
    },
  },
}
```
Secara bawaan hanya varian responsif yang dibuat. Varian lain, seperti `hover`, diatur di bagian `variants`. Utility ini bisa dimatikan dengan `gap: false` di `corePlugins`.

## Example

**Persiapan**
```javascript
<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
```

### Code Snippet 1: Jarak di semua arah
```javascript
<div class="grid grid-cols-2 gap-4">
  <div class="bg-blue-200">1</div>
  <div class="bg-blue-200">2</div>
  <div class="bg-blue-200">3</div>
  <div class="bg-blue-200">4</div>
</div>
```

### Code Snippet 2: Jarak antar kolom
```javascript
<div class="grid grid-cols-3 gap-x-8">
  <div class="bg-red-200">A</div>
  <div class="bg-red-200">B</div>
  <div class="bg-red-200">C</div>
</div>
```

### Code Snippet 3: Jarak antar baris
```javascript
<div class="grid grid-cols-1 gap-y-2">
  <div class="bg-green-200">Satu</div>
  <div class="bg-green-200">Dua</div>
</div>
```

### Code Snippet 4: Jarak pada flexbox
```javascript
<div class="flex gap-6">
  <button class="bg-gray-200">Simpan</button>
  <button class="bg-gray-200">Batal</button>
</div>
```

### Code Snippet 5: Jarak responsif 
```javascript
<div class="grid grid-cols-2 gap-2 md:gap-8">
  <div class="bg-yellow-200">Kiri</div>
  <div class="bg-yellow-200">Kanan</div>
</div>
```

## Security and Privacy
- `gap` hanya mengatur tampilan dan tidak memproses data.
- Jika memuat CSS dari CDN, pakai versi yang jelas dan sumber terpercaya. Untuk produksi, leboh baik pasang Tailwind di proyek sendiri.

## Technical Summary 
Class `gap` diterjemahkan menjadi properti CSS `gap`, `column-gap`, atau `row-gap`. Jarak hanya muncul di antara item, bukan di tepi luar wadah. Wadahnya harus memakai `grid` atau `flex`.

## Specifications
| Aspek | Keterangan |
|---|---|
| Framework | Tailwind CSS v2 |
| Properti dasar | `gap`, `row-gap`, `column-gap` |
| Konfigurasi | `tailwind.config.js |

## Compatibility
| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Gird pada browser modern | Ya | Didukung luas |
| Flexbox `gap` | Ya | Perlu yang lebih baru, misalnya Safari 14.1 ke atas |
| Internet Explore 11 | Tidak | Tailwind v2 tidak mendukung IEII |
| React, Vue | Ya | Ditulis `classname` atau `class` |

## Reference 
Tailwind CSS. (n.d.). Gap (Version 2). Retrieved December 29, 2026, from https://v2.tailwindcss.com/docs/gap
