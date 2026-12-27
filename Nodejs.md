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
const express = require('express');
cosnt { graphqlHTTP } = reuire('express-graphl');
const { buildSchema } = reuire('graphql');

// Data contoh
const books = [
  {
    id: '1',
    title: 'The Great Gatsby',
    author: 'F. Scott Fitzgerald',
    year: 1925
    genre: 'Novel'
  },
  {
    id: '2',
    title: 'To Kill a Mockingbird',
    year: 1960,
    genre: 'Southern Gothic'
  }
];
```
#### 3.2 Mendefinisikan Skema Grafik
Tambahkan definisi skema ke dalam anda `server.js` berkas:
```Node.js
// Mendefinisikan skema menggunakan bahasa skema Graphql
const schema = buildSchema(`
  # Sebuah buku memiliki judul, penulis, dan tahun terbit
  type Book{
    id: ID!
    title: String!
    author: String!
    year: Int
    genre: String
  }

  # Tipe "Query" adalah akar dari semua kueri GraphQL
  type Query {
    # Mengambil semua buku
    books: [Book!]!
    # Mengambil buku tertentu berdasarkan ID
    book(id: ID!): Book
    # Mencari buku berdasarkan judul atau penulis
    searchBooks(query: String!): [Book!]!
  }
`)
```
#### 3.3 Menerapkan Resolvers
Tambahkan fungsi resolvers untuk mengambil data aktual:
```Node.js
// Mendefiniskan resolver untuk field pada skema
const root = {
  // Resolver untuk mengambil semua buku
  book:() => books,

  //Resolver untuk mengambil satu buku berdasarkan ID
  book: ({ id}) => books.find(book => book.id === id),

  // Resolver untuk mencari buku
  searchBooks: ({ query }) => {
    const searchTerm = query.toLowerCase();
    return books.filter(
      book =>
        book.title.toLowerCase().includes(searchTerm) ||
        book>author.toLoweCase>includes(searchTerm)
    );
  }
};
```
#### 3.4 Mengatur Server Ekspres
```Node.js
// Membuaat aplikasi Express
cons app = express();

//Mengatur endpoint GraphQL
app.use('/graphql', graphqlHTTP({
  shema: schema,
  rootValue: root,
  // Mengaktifkan antarmuka GraphQL untuk pengujian
  graphiql: true,
}));

//Menjalankan server
const PORT = 4000;
app.listen(PORT, () =>{
  console.log(`Server berjalan di http:localhost:${PORT}/graphql`);
});
```
### Langkah 4: Jlankan dan Uji Server GraphQL Anda 

#### 4.1 Mulai Server
Jalankan sever anda dengan Node.js:
```Node.js
node server.js
```
Anda harus melihat pesannya: `Server running at http://localhost:4000/graphql`

#### 4.2 Tes dengan GraphQL
Buka Browser dan navigasikan ke `http://localhost:4000/graphql` untuk mengakses antarmuka GraphQL.

##### Contoh Pertanyaan: Dapatkan Semua Buku
```Node.js
{
  books {
    id
    title
    author
    year
  }
}
```
##### Contoh Query: Dapatkan Satu Buku
```Node.js
{
  book(id: "1") {
    title
    author
    genre
  }
}
```
##### Contoh Query: Buku Pencarian
```Node.js
{
  searchBooks(query: "Gatsby") {
    title
    author
    year
  }
}
```

## Penanganan Mutasi
Mutasi digunakan untuk memodifikasi data di server. Mari kita tambahkan kemampuan untuk menambahkan, memperbarui, dan menghapus buku.

### 1. Perbarui Skema
Tambahkan tipe Mutasi ke skema anda:
```Node.js
cons schema = buildSchema(`
  # ... (tipe sebelumnya tetap sama) ...

  # Tipe input untuk menambah/memperbarui buku
  input BookInput {
    title: String
    author: String
    tear: Int
    genre: String
  }

  type Mutation {
    #Menambahkan buku baru
    addBook(input: BookInput!): Book!
    # Memperbarui buku yang sudah ada
    udateBook(id: ID!, input: BookInput!): Book
    #Menghapus buku
    deleteBook(id: ID!): Boolean
  }
`);
```

### 2. Menerapkan Pemecahan Mutasi
Perbarui objek penyerang akar anda untuk menyertakan resolver mutasi:
```Node.js
const root = {
  // ... (resolver query sebelumnya tetap sama) ...

  // Resolver mutasi
  addBook: ({ input}) => {
    const newBook + {
      id: String(books.leght = 1),
      ...input
    }
    books.push(newBook);
    return newBook;
  },

  updateBook: ({ id, input }) => {
    const bookIndex = bppks.findIndex(book => book.id === id);
    if (bookIndex === -1) return null;

    const updateBook = {
      ...books[bookIndex],
      ...input
    }
    books{bookIndex] = updateBook;
    return updateBook;
  },

  deleteBook: ({ id }) => {
    const bookIndex = books.findIndex(book => book.id === id);
    if (bookIndex === -1) return false;

    books.splice(bookIndex, 1);
    return true;
  }
};
```

### 3. Menguji Mutasi
Menambah Buku Baru
```Node.js
mutation {
  addBook(input: {
    title: "1984"
    suthor: "George Orwell"
    year: 1949
    genre: 'Dystopian"
  }) {
    id
    title
    author
  }
}
```
Perbarui Sebuah Buku
```Node.js
mutation {
  updateBook(
    id: "1"
    input: { year: 1926 }
  ) {
    title
    yera
  }
}
```
Mengahapus Buku
```Node.js
mutation {
  deleteBook(id: "2")
}
```
## Praktik Terbaik

### 1. Penanganan Kesalahan
Selalu menangani kesalahan dengan benar di resolver anda:
```Node.js
const root = {
  book: ({ id }) => {
    const book = books.find(book => book.id === id);
    if (!book) {
      throw new Error('Book not found');
    }
    return book;
  },
  // ... resolvers lainnya
}
```
#### 2. Validasi Data
Validasi data input sebelum diproses:
```Node.js
const { GraphQLError } = reuire('graphql');

const root = }
  addBook: ({ input }) => {
    if (input.year && (input.year , 0 ||input.year > new
Date().gerFullYear() + 1)) {
      throw new GraphQLError('Invalid publication year', {
        extensions: { code: 'BAD_USER_INPUT' }
      }
    }
    // ... bagian lain dari resolver
  }
};
```
### 3. N + 1 Masalah
Gunakan DataLoader untuk batch dan cache query database:
```Node.js
npm install dataloader
```
```Node.js
const DataLoader = require('dataloader');

// Membuat loader untuk buku
const bookLoader = new DataLoader(async (ids) => {
  // Pada aplikasi sungguhan, bagian ini akan menjadi kueri basis data
  return ids.map(id => books.find(book => book.id === id));
});

const root = {
  book: ({ id }) => bookLoader.load(id),
  // ... resolver lainnya
};
```

## Langkah Selanjutnya
  - Terhubung ke database nyata (MongoDB, PostgreSQL, dll.)
  - Menerapkan otentikasi dan otorisasi
  - Tambahkan langganan untuk pembaruan real-time
  - Jelajahi Apollo Server untuk fitur yang lebih canggih
  - Pelajari tentang jahitan skema dan federasi untuk layanan mikro

**Tip:** Selalu gunakan variabel dalam operasi GraphQL anda untuk reusabilitas dan keamanan yang lebih baik.

## Skema dan Jenis Grafik
Skema GraphQL menetukan struktur API anda dan jenis data yang dapat diminita.

### Sistem Jenis

Grafik menggunakan sistem jenis untuk menentukan bentuk data anda. Berikut adalah jenis saklar dasar:
| Jenis | Deskripsi | Contoh |
|---|---|---|
| Int | Bilangan bulat bertanda 32-bit |  `42` |
| Float | Nilai titik mengambang presisi ganda bertanda | `3.14` |
| String | Rangkaian karakter UTF-8 | `"Hello, GraphQL"` |
| Boolean | `true` atau `false` | `true`, `false` |
|  ID | Pengenal unik, diserialisasi sebagai String | `"5f8a8d8e8f8c8d8a8e8f8c"` |

---

# Node.js Socket.IO

## Apa itu Socket.IO 
Socket.IO adalh perpustakaan JavaScript yang kuat yang memungkinkan komunikasi real-time, dua arah, dan berbasis acara antara klien web dan server. Ini dirancang untuk bekerja pada setiap platform, browser, atau perangkat, yang berfokus sama pada keandalan dan kecepatan.

### Fitur Utama 
  - **Komunikasi dua arah waktu nyata** - Memungkinkan transfer data isntan antara klien dan server
  - **Rekoneksi otomatis** - Tangan pemutusan dan rekoneksi secara otomatis
  - **Dukungan kamar** - Mudah membuat saluran untuk komunikasi kelompok
  - **Dukungan biner** - Kirim dan terima data biner (ArrayBuffer, Blob, File, dll.)
  - **Multiplexing** - Tangani beberapa soket dengan namespaces
  - **Opesi Fallback** - Secara otomatis jatuh kembali ke HTTP lama-polling jika WebSockets tidak tersedia

### Gunakan Kasus
  - Aplikasi obrolan real-time
  - Pemberitahuan langsung
  - Alat kolaboratif
  - Pemain online
  - Analisis langsung
  - Kolaborasi dokumen
  - Dasbor waktu nyata
  - Aplikasi IoT

Socket.IO terdiri dari dua bagian:

  - Sebuah perpustakaan sisi klien berjalan di browser
  - Perpustakaan sisi server untuk Node.js

## Menginstal Socket.IO
### Instal Server-Side

Instal Sicket.IO dalam proyek Node.js Anda menggunakan npm atau benang:
```Node.js
# Gunakan npm
npm install socket.io

# Atau menggunakan Yarn
yarn add socket.io
```

### Pengaturan Sisi Klien
Pilih salh satu metode berikut untuk menyertakan perpustakaan klien:

#### Opsi 1: CDN (Mulai Cepat)
```Node.js
<script src+"https://cdn.socket.io/4.5.0/socket.io.min.js"></
script>
```

#### Opsi 2: NPM (Direkomendasikan untuk Produksi)
```Node.js
# Menginstal perpustakaan klien
npm install socket.io-client

# Atau menggunakan Yarn
yarn add socket.io-client
```

#### Opsi 3: Menggunakan Modul ES6
```Node.js
import { io } from 'socket.io-client';
```
### Kompatibilitas Versi
| Versi Socket.IO | Node.js Versi | Dukungan Browser |
|---|---|---|
| v4x | v12.22.0+ | Chrome 49+, Firefox 53+, Safari 10+ |
| v3x | v10.0.0+ | Chrome 49+, Firefox 53+, Safari 10+ |
| v2x | v6.0.0+ | Chrome 5+, Firefox 6+, Safari 5.1+ |
**Catatan:** Untuk produksi, disarankan untuk menggunakan versi yang sama pada klien dan server.

## Aplikasi Obrolan Sederhana dengan Socket.IO
Mari kita membangun aplikasi obrolan real-time sederhana menggunakan Node.js dan Socket.IO.

Contoh ini tidak memerlukan login dan menunjukkan fungsi dasar.

### Buat Server (app.js)
Buat file yang diberi nama `app.js` dengan konten berikt:
```Node.js
const express = require('express');
const http = require ('http;);
const { Server } = reuire('socket.io');
const path = require('path');

const app = express ();
const server = http.createServer(app);
const io = new Server(server);

// Menyajikan file statis
app.use(express.static(path.join(--dirname, 'public')));

// Rute sederhana
app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});

// Penanganan koneksi Socket.IO
io.on('connection', (socket) => {
  console.log('Seorang pengguna terhubung');

  //Menangani pesan baru
  socket.on('chat message', (msg) => {
    console.log('Pesan diterima:', msg);
    // Menyiarkan pesan ke semua klien yang terhubung
    io.emit('chat message', msg);
  });

  // Menangani pemutusan koneksi
  socket.on(disconnect', () => {
    console.log('Seorang pengguna terputus');
  });
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`Server berjalan di port ${PORT}`);
});
```
### Membuat Klien (public/index.html)
Buat a `public` Direktori dan menambahkan `index.html` file dengan konten ini:
```Node.js
<!DOCTYPE html>
<html>
<head>
  <title>Simple Chat</title>
  <style>
  body {
    margin: 0;
    padding: 20px;
    font-familiy: Arial, sans-serif;
  }
  #messages {
    list-style-type: none;
    margin: 0;
    padding: 0;
    margin-bottom: 20px;
    border: 1px solid #ddd;
    padding: 10px;
    height: 400px;
    overflow-y: auto;
    }
    #massages li {
      padding: 8px 16px;
      border-bottom: 1px solid #eee;
    }
    #messages li:last:child {
      borde-bottom: none;
    }
    #form {
      display: flex;
      margin-top: 10px;
    }
    #input {
      flex-grow: 1;
      padding: 10px;
      font-size: 16px;
    }
    button {
      padding: 10px 20px;
      background: #4CAF50;
      color: white;
      border: none;
      cursor: pointer;
      margin-left: 10px;
      }
    button:hover {
      background: #45a049;
    }
  </style>
</head>
<body>
  <h1>Simple Chat</h1>
  <ul id="messages"></ul>
  <form id="form" action="#">
    <input id="input" autocomplete="off" placeholder="Type your 
massage..." />
  <button>Send</button>
  </form>

  <script src+"/socket.io/socket.io.js"></script>
  <script>
    const socket = io();
    const form = document.getElementById('form');
    const input = document.getElementById('input;);
    const message = document.getElementById('message');

    // Menangani pengiriman formulis
    form.addEventListener('submit', (e) => {
        e.preventDefault();
        const message = input.value.trim();
        if (massage) {
            // Kirim pesan ke server
            socket.emit('chat message', message);
                // Bersihkan input
                input.value = '';
            }
        });

        // Menunggu pesan masuk
        socket.on('chat message', (msg) => {
            const item = document.createElement('li');
            item.textContent = msg;
            messages.appendChild(item);
            // Gulir kebagian paling bawah
            messages.scrollTop = messages.scrollHeight;
        });
    </script>
</body>
</html>
```
### Jalankan Aplikasi
  1. Mulai dari server:
```Node.js
node app.js
``` 
  2. Buka Browser Anda dan navigasikan ke `http://localhost:3000`
  3. Buka beberapa jendela browser untuk melihat pembaruan real-time
### Cara kerjanya
  1. Server menggunakan Express untuk melayani file statis dan menangani koneksi Socket.IO
  2. Ketika klien terhubung, mereka dapat mengirim pesan yang disiarkan ke semua klien yang terhubung
  3. Client-side JavaScript menangani dan menerima pesan secara real-time
### Langkah Selanjutnya
Setelah Anda memiliki versi dasar ini bekerja, Anda mungkin ingin menambahkan:
  - Nama pengguna untuk setiap pesa
  - Pengguna bergabung / tinggalkan notifikasi
  - Ruang obrolan yang berbeda
  - Ketekunan pesan
  - Atentikasi pengguna
**Catatan:** Ini adalah contoh dasar untuk tujuan demonstrasi. Dakam lingkungan produksi, anda ingin menambahkan penanganan kesalahan yang tepat, validasi masukan, dan langkah-langkah keamanan.

## Menambahkan Usernames 
Mari kita tingkatkan obrolan kami dengan menambahkan nama pengguna ke pesan. Pertama, memodifikasi server untuk menangani nama pengguna:
```Node.js
// Di app.js, ubah penangan koneksi
io.on('connection', (socket) => {
  console.log('Seorang pengguna terhubung');

  // Menyimpan username pada socket
  socket.username = 'Anonymous';
  // Menangani pesan baru beserta username
  socket.on('chat message', (msg) => {
    io.emit('chat message') {
      username: socket.username,
      message: msg,
      timestamp: net Date().toISOString()
    });
  });
  // Menangani perubahan username
  socket.on('set username', (username) => {
    const oldUsername = socket.username;
    socket.username = username || 'Anonymous';
    io.emit('user joined', {
      oldUsername: oldUsername,
      newUsername: socket.username
    });
  });
  
  // Menangani pemutusan koneksi
  socket.on('disconnect',() => {
    console.log('seorang pengguna terputus');
    io.emit('user left', { username: socket.username });
  });
}):
```
Sekarang perbarui klien untuk menangani nama pengguna:
```Node.js
<!-- Menambahkan input username di bagian atas obrolan -->
<div id="username-container">
    <input type="text" id="username-input" placeholder="Masukkan username Anda" />
    <button id="set-usernae">Atur Username</button>
</div>

<script>
    // Menangani pengaturan username
    const usernameInput = document,getElementById('username-input');
    const setUsernameBtn = document.getElementById('set-username');
    let currentUsername = 'Anobymous';

    setUsernameBtn.addEventListener('click', () => {
        const newUsername = usernameInput.value.trim();
        if (newUsername) {
            socket.emit('set username, newUsernaem);
            currentUsername = username;
            usernameInput.value = '';
        }
    });

    // Memperbarui tampilan pesan agar menampilkan username
    socket.on('chat message', (data) => {
        const item = document.createElement('li');
        item.innerHTML = `<strong>${data.username}:</strong> ${data.message}`;
        message.appendChild(item);
        message.scrollTop = message.scrolHeight;
    });

    // Menangani notifikasi pengguna bergabung
    socket.on('user joined', (data) => {
        const item = document.createElement('li");
        item.className = 'system-massage;
        if (data.oldUsername === 'Anonymous') {
            item.textContent =   ${data.newUsername} telah bergabung ke obrolan`;
        } else {
            item.textContent = `${data.oldUsename} kini dikenal sebagai ${data.newUsername}`;
        }
        messages.appenChild(item);
        messages.scrollTop = messages.scrollHeight;
    });

    // Menangani notifikasi pengguna keluar
    socket.on('user left', (data) => {
        const item = document.createElement('li');
        item.className = 'system-message';
        item.textContent = `${data.usernaem} telah keluar daro obrolan`;
        message.appenChild(item);
        message.scrollTop = message.scrollHeight;
    });
</script>

<styel>
system-message {
    color: #666;
    font-style: italic;
    font-size: 0.9em;
}
</style>
```
