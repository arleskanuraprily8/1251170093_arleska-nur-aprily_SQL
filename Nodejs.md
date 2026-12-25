Arleska Nur Aprily (1251170093)

# Node.js GraphQL

## Apa itu GraphQL?
Grafik adalah bahasa query untuk API dan runtime untuk menjalankan kueri tersebut terhadap data anda. Teknologi ini dikembangkan oleh Facebook pada tahun 2012 dirilis secara publik pada tahun 2015.

### Fitur Utama
  - **Kueri yang ditentukan oleh klien:** Meminta data tepat sesuai yang anda butuhkan, tidak lebih.
  - **Satu endpoint:** Mengakses semua sumber daya melalui endpoint.
  - **Bertipe kuat:** Skema yang jelas mendefinisikan data dan operasi yang tersedia.
  - **Hirarkis:** Bentuk kueri sesuai dengan struktur data anda.
  - **Mendokumentasikan diri sendiri:** Skema berfungsi sekaligus sebagai dokumentasi

**Catatan:** Tidak seperti REST, Graph memungkinkan klien menentukan dengan tepat data apa yang mereka butuhkan, mengurangi pengambilan data yang berlebihan dan kurang mengambil data.

## Memulai dengan Grafik di Node.js
### Prasyarat
  - Node.js (v14 atau kemudian direkomendasikan)
  - Pengetahuan dara JavaScript dan Node.js
  - npm atau manajer paket benang

### Langkah 1: Menyiapkan Proyek Baru
Buat kategori baru dan inisialkan proyek Node.js:
```Node.js
mkdir graphql-server
cd graphql-server
npm init -y
```

### Langkah 2: Instal Paket yang Diperlukan
Instal dependensi yang diperlukan:
```Node.js
npm install express express-graphql graphql
```
Ini menginstal:
  - `express`: Web framwork untuk Node.js
  - `express-graphql`: Middleware untuk membuat server HTTP GraphQL
  - `graphql`: Implementasi referensi JavaScript dari Grafik

### Langkah 3: Buat Server Grafik dasar
#### 3.1 Tentukan Model Data Anda 
Buat file baru `server.js` dan mulai dengan mendefiniskan model data anda menggunakan GraphQL's Schema Definition Language (ADL):
```Node.js
cost express = require('express');
cost { graphIHTTP } = reuire('express-graphI
