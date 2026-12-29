---
date: 2026-12-28T09:00:00 +0700
title: CSS Forms
group: CSS
sorts: 46
terms: Framework
owner: Arleska Nur Aprily
description: Cara menghias form HTML dengan CSS beserta contoh.
---

## General 
CSS dipakai menghias form HTML agar lebih rapi dan mudah digunakan.
Elemen yang bisa diatur antara lain, kolom teks, kata sandi, checkbox, tombol pilihan, input file, label `textarea`, `select`, dan tolmbol.

## Attribute

### Propert yang sering dipakai
| Properti | Fungsi |
|---|---|
| `width` | Mengatur lebar |
| `padding` | Jarak di dalam kolom |
| `margin` | Jarak di luar kolom |
| `border` | Garis tepi |
| `border-radius` | Sudut membuat |
| `background-color` | Warna latar |
| `color` | Warna teks |
| `font-size` | Ukuran huruf |
| box-sizing: border-box` | Memasukkan `padding` dan `border` ke dalam ukuran lebar |

### Memilih Jenis Input
`input` mengenai semua input. Untuk jenis tertentu, pakai attribute selector, misalnya `input[type=text]`, `input[type=password]`, atau `input[type=number]`.

### Fokus, Ikon, dan Animasi
- `:focus` mengatur tampilan saat kolom sedang aktif.
- Ikon di dalm kolom dibuat dengan `background-image`, `background-position`, `background-repeat: no-repeat`, dan `padding-left` yang lebih besar.
- `transition` dapat menganimasikan perubahan lebar, misalnya pada kolom pencarian.

### Elemen lain
- `textarea`: `resize: none` menghasilkan pegangan perubahan ukuran.
- `select`: dapat diberi `width`, `padding`, dan warna latar.
- Tombol: `input[type=button]`, `input[type=submit], dan `input[type=reset`, `cursor: pointer` mengubah kursor menjadi tangan.

### Form responsif
Dengan media query, label dan input yang semula bersebelahan dapat disusun atas bawa pada layar di bawah 600px.

## Example

### Code Snippet 1: Kolom selebar halaman
```html
<style>
  input { width: 100%; padding: 10px; box-sizing: border-box; }
</style>
<input type="text" placeholder="Nama">
```

### Code Snippet 2: Sudut membulat
```html
<style>
  input { border: 2px solid blue; border-radius: 8px; padding: 8px; }
</style>
<input type="text" placeholder="Email">
```

### Code Snippet 3: Warna saat fokus
```html
<style>
  input:focus { background-color: lightyellow; }
</style>
<input type="text" placeholder="Klik di sini">
```

### Code Snippet 4: Terxtarea tanpa bisa diubah ukurannya
```html
<style>
  textarea { width: 100%; height: 100px; resize: none; }
</style>
<textarea placeholder="Pesan"></textarea>
```

### Code Snippet 5:Tombol berwarna
```html
<style>
  input[type=submit] {
    background-color: green;
    color: white;
    border: none;
    padding: 10px 20px;
    cursor: pointer;
  }
</style>
<input type="submit" value="Kirim">
```

## Security and Privasi
- Tampilan CSS tidak memvalidasi data. Periksa input di server.
- Gunakan `type="password"` untuk kata sandi dan kirim form lewat HTTPS.

## Technical Summary
CSS hanya mengubaah tampilan form, bukan cara kerjanya. `outline: none` menghapus penanda fokus bawaan, sehingga pengguna keyboard sulit melihat posisi mereka. Jika dipakai, sediakan penanda pengganti, misalnya warna `border` pada `:focus`.

## Spesifications
| Aspek | Keterangan |
|---|---|
| Bahasa | CSS dan HTML |
| Selector utama | `input[type=...]`, `:focus` |
| Aturan responsif | `@media` |

## Compability
| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Chrome, Firefox, Safari, Edge | Ya | Tampilan bawaan `select` dan tombol bisa sedikit berbeda |
| Bootstrap | Ya | Menyediakan gaya form siap pakai |
| Sass | Ya | Membantu menulis CSS lebih rapi |

### Reference
W3Schools. (n.d.-a). CSS form elements. Retrieved December 28, 2026, from https://www.w3schools.com/css/css_form_elements.asp

W3Schools. (n.d.-b). CSS form focus and icons. Retrieved December 28, 2026, from https://www.w3schools.com/css/css_form_focus.asp

W3Schools. (n.d.-c). CSS form inputs. Retrieved December 28, 2026, from https://www.w3schools.com/css/css_form_inputs.asp

W3Schools. (n.d.-d). CSS forms. Retrieved December 28, 2026, from https://www.w3schools.com/css/css_forms.asp
