---
date: 2026-12-24 09:00:00 +0700
title: Node.js GraphQL
group: Node.js
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian, GraphQL, cara membuat server dengan Node.js, dan contoh sederhana
---

## General
Grafik adalah bahasa query untuk API dan runtime untuk menjalankan kueri tersebut terhadap data anda. Teknologi ini dikembangkan oleh Facebook pada tahun 2012 dirilis secara publik pada tahun 2015.

### Fitur Utama
  - **Kueri yang ditentukan oleh klien:** Meminta data tepat sesuai yang anda butuhkan, tidak lebih.
  - **Satu endpoint:** Mengakses semua sumber daya melalui endpoint.
  - **Bertipe kuat:** Skema yang jelas mendefinisikan data dan operasi yang tersedia.
  - **Hirarkis:** Bentuk kueri sesuai dengan struktur data anda.
  - **Mendokumentasikan diri sendiri:** Skema berfungsi sekaligus sebagai dokumentasi

**Catatan:** Tidak seperti REST, Graph memungkinkan klien menentukan dengan tepat data apa yang mereka butuhkan, mengurangi pengambilan data yang berlebihan dan kurang mengambil data.

## Attribute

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
### Langkah 4: Jalankan dan Uji Server GraphQL Anda 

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

### Penanganan Mutasi
Mutasi digunakan untuk memodifikasi data di server. Mari kita tambahkan kemampuan untuk menambahkan, memperbarui, dan menghapus buku.

#### 1. Perbarui Skema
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

#### 2. Menerapkan Pemecahan Mutasi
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

#### 3. Menguji Mutasi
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
### Praktik Terbaik

#### 1. Penanganan Kesalahan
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
##### 2. Validasi Data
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
#### 3. N + 1 Masalah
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

### Langkah Selanjutnya
  - Terhubung ke database nyata (MongoDB, PostgreSQL, dll.)
  - Menerapkan otentikasi dan otorisasi
  - Tambahkan langganan untuk pembaruan real-time
  - Jelajahi Apollo Server untuk fitur yang lebih canggih
  - Pelajari tentang jahitan skema dan federasi untuk layanan mikro

**Tip:** Selalu gunakan variabel dalam operasi GraphQL anda untuk reusabilitas dan keamanan yang lebih baik.

### Skema dan Jenis Grafik
Skema GraphQL menetukan struktur API anda dan jenis data yang dapat diminita.

#### Sistem Jenis

Grafik menggunakan sistem jenis untuk menentukan bentuk data anda. Berikut adalah jenis saklar dasar:
| Jenis | Deskripsi | Contoh |
|---|---|---|
| Int | Bilangan bulat bertanda 32-bit |  `42` |
| Float | Nilai titik mengambang presisi ganda bertanda | `3.14` |
| String | Rangkaian karakter UTF-8 | `"Hello, GraphQL"` |
| Boolean | `true` atau `false` | `true`, `false` |
|  ID | Pengenal unik, diserialisasi sebagai String | `"5f8a8d8e8f8c8d8a8e8f8c"` |

## Example 

### Code Snippet 1: Menampilakn teks sapaan 
```Node.js
const { graphql, buildSchema } = reuire('graphql');

const schema = buildSchema(`
  type Query {
    halo: String
  }
`);

const root = {
  halo: () => 'Halo, GraphQL!'
};

const query = `{ halo }`;

graphql(schema, query, root).then((hasil) => {
  console.log(JSON.stringfy(hasil));
});
```

### Code Snippet 2: Menampilkan data satu buku
```Node.js
const { graphql, buildSchema } = require('graphql');

const schema = buildSchema(`
  tyep Buku {
    judul: String
    tahun: Int
  }
  type Query {
    buku: Buku
  }
`);

const root = {
  Buku: () => ({ judul: 'Laskar Pelangi', tahun: 2005 })
};

const query = `{ buku { judul } }`;

graphql(schema, query, root).then((hasil) => {
  console.log(JSON.stringify(hasil));
});
```

### Code Snippet 3: Menampilakn daftar
```Node.js
const { graphql, buildSchema } = reuire('graphql');

const schema = buildSchema(`
  type Query {
    buah: [String]
  }
`);

const root = {
  buah:() => ['Apel', 'Jeruk', 'Mangga']
};

const query = `{ buah }`;

graphql(schema, query, root).then((hasil) => {
  console.log(JSON.stringify(hasil));
});
```
### Code Snippet 4: Mengirim argumen
```Node.js
const { graphql, buildSchema } = require('graphql');

const schema = buildSchema(`
  type Query {
    sapa(nama: String!): String
  }
`);

const root = {
  sapa: ({ nama}) => `Halo, ${nam}!`;
};

const query = `{ sapa(nama: "Sari" }`;

graphql(schema, query, root).then((hasil) ==> {
  console.log(JSON.stringify(hasil));
});
```

### Code Snippet 5: Menambah data dengan muation
```Node.jd
const { graphql, buildSchema } = require('graphql');

const schema = buildSchema(`
  type Query {
    daftar: [String]
  }
`);

const root = {
  daftar: () => ['Sari]'
  tambah: ({ nama }) => ['Sari', nama]
};

const query = `muation { tambah(nama: "Budi" }`;

graphql(schema, query, root).then((hasil) ==> {
  console.log(JSON.stringify(hasil));
});
```

## Security and Privasi
- Terapkan autentifikasi dan otorisasi, terutama untuk mutation. Contoh server di atas belum memilikinya.
- Matikan GraphQL di server produksi
- Batasi kedalaman dan kompleksitas query agar server tidak kelebihan beban
- Jangan masukkan data sensisitif ke skema jika tidak perlu

## Technical Summary
Klie mengirim query ke satu endpint. Server memeriksanya terhadap skema, menjalankan resolver untuk setiap field yang diminta, lalu mengembalikan hasil dalam JSON.

## Specification
| Aspek | Keterangan |
|---|---|
| Spesifikasi | GraphQL Specification |
| Runtime | Node.js | 
| Paket | `express`, `express-graphql`, `graphql` 15 |
| Format respons | JSON |

## Compability
| Teknologi | Dukungan | Keteranagan |
|---|---|---|
| MongoDB, PostgretSQL | Ya | Diakses melalui resolver |
| REST API | Ya | Resolver dapat memanggil REST API |
| Apollo Server | Ya | Server alternatif dengan fitur lebih lengkap |
| React, aplikasi seluler | Ya | Sebagai klien melalui HTTP |

## Reference
GraphQL.(n.d.).*express-graphql*[Computer software].npm,Retrived December 27,2026,from https://npmjs.com/package/ecpress-graphql

W3Schools. (n.d.).*Node.jsGraphQL.Retrived December 27,2026,from https:??www.w3schools.com/nodejd/nodejs_graphql.asp

---
---
date: 2026-12-24 09:00:00 +0700
title: Node.js Socket.IO
group: Node.js
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian Socket.IO, aplikasi obrolan real time, dan contoh sederhana.
---

## General
Socket.IO adalh perpustakaan JavaScript yang kuat yang memungkinkan komunikasi real-time, dua arah, dan berbasis acara antara klien web dan server. Ini dirancang untuk bekerja pada setiap platform, browser, atau perangkat, yang berfokus sama pada keandalan dan kecepatan.

### Fitur Utama 
  - **Komunikasi dua arah waktu nyata** - Memungkinkan transfer data isntan antara klien dan server
  - **Rekoneksi otomatis** - Tangan pemutusan dan rekoneksi secara otomatis
  - **Dukungan kamar** - Mudah membuat saluran untuk komunikasi kelompok
  - **Dukungan biner** - Kirim dan terima data biner (ArrayBuffer, Blob, File, dll.)
  - **Multiplexing** - Tangani beberapa soket dengan namespaces
  - **Opesi Fallback** - Secara otomatis jatuh kembali ke HTTP lama-polling jika WebSockets tidak tersedia

**Contoh penggunaan:** Aplikasi obrolan real-time, Pemberitahuan langsung, Alat kolaboratif, Pemain online, Analisis langsung, Kolaborasi dokumen, Dasbor waktu nyata, Aplikasi IoT

Socket.IO terdiri dari dua bagian:

  - Sebuah perpustakaan sisi klien berjalan di browser
  - Perpustakaan sisi server untuk Node.js

## Atribut
### Instal Server-Side

Instal Sicket.IO dalam proyek Node.js Anda menggunakan npm atau benang:
```Nnode.js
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

### Menambahkan Usernames 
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
### Menambah Ruang Obrolan 
Mari kita tambahkan kemampuan untuk membuat dan bergabung dengan ruang obrolan yang berbeda. Pertama perbarui server:
```Node.js
// Di app.js, tambahkan penanganan room
const rooms = new Set(['general', 'random']);

io.on('connection', (socket) => {
  // ... kode yang sudah ada ...

  // Bergabung ke sebuah room
  socket.on('join room', (room) => {
    // Keluar dari semua room kecuali room bawaan socket
    socket.rooms.forEach(r => {
      if (r !== socket.id) {
        socket.leave(r);
        socket.emit('left room', r);
      }
    });

    // Bergabung ke room baru
    socket.join(room);
    socket.emit('joined room', room);

    // Beri tahu pengguna lain di dalam room
    socket.to(room).emit('room message', {
      username: 'System',
      message: `${socket.username} has joined the room`,
      timestamp: new Date().toISOString()
    });
  });

  // Menangani pembuatan room
  socket.on('create room', (roomName) => {
    if (!rooms.has(roomName)) {
      rooms.add(roomName);
      io.emit('room created', roomName);
    }
  });

  // Mengubah handler pesan agar dikirim ke room
  socket.on('chat message', (data) => {
    const room = Array.from(socket.rooms).find(r => r !== socket.id) || 'general';
    io.to(room).emit('chat message', {
      username: socket.username,
      message: data.message,
      timestamp: new Date().toISOString(),
      room: room
    });
  });
}); 
```
Perbarui klien untuk menangani kamar:
```Node.js
<div id="chat-container">
    <div id="sidebar">
        <h3>Rooms</h3>
        <ul id="room-list">
            <li class="room active" data-room="general">General</li>
            <li class="room" data-room="random">Random</li>
        </ul>
        <div id="create-room">
            <input type="text" id="new-room" placeholder="New room name" />
            <button id="create-room-btn">Create Room</button>
        </div>
    </div>
    <div id="chat-area">
        <div id="messages"></div>
        <form id="form">
            <input id="input" autocomplete="off" />
            <button>Send</button>
        </form>
    </div>
</div>

<script>
    // Penanganan  room
    const roomList = document.getElementById('room-list');
    const newRoomInput = document.getElementById('new-room');
    const createRoomBtn = document.getElementById('create-room-btn');
    let currentRoom = 'general';

    // Bergabung ke room saat mengklik room di daftar
    roomList.addEventListener('click', (e) => {
        if (e.target.classList.contains('room')) {
            const room = e.target.dataset.room;
            socket.emit('join room', room);
            currentRoom = room;
            document.querySelectorAll('.room').forEach(r => r.classList.remove('active'));
            e.target.classList.add('active');
        }
    });

    // Membuat room baru
    createRoomBtn.addEventListener('click', () => {
        const roomName = newRoomInput.value.trim();
        if (roomName && !document.querySelector(`[data-room="${roomName}"]`)) {
            socket.emit('create room', roomName);
            newRoomInput.value = '';
        }
    });

        // Menangani pembuatan room baru
    socket.on('room created', (roomName) => {
        const roomItem = document.createElement('li');
        roomItem.className = 'room';
        roomItem.dataset.room = roomName;
        roomItem.textContent = roomName;
        roomList.appendChild(roomItem);
    });

    // Menangani konfrimasi bergabung ke room
    socket.on('joined room', (room) => {
        const item = document.createElement('li');
        item.className = 'system-message';
        item.textContent = `You joined ${room}`;
        messages.appendChild(item);
        currentRoom = room;
        messages.scrollTop = messages.scrollHeight;
    });

    // Menangani pesan room
    socket.on('room message', (data) => {
        const item = document.createElement('li');
        item.className = 'system-message';
        item.textContent = data.message;
        messages.appendChild(item);
        messages.scrollTop = messages.scrollHeight;
    });
</script>

<style>
#chat-container {
    display: flex;
    max-width: 1200px;
    margin: 0 auto;
}

#sidebar {
    width: 250px;
    padding: 20px;
    background-color: #f5f5f5;
    border-right: 1px solid #ddd;
}

#chat-area {
    flex: 1;
    padding: 20px;
}

.room {
    padding: 8px;
    cursor: pointer;
    border-radius: 4px;
    margin: 4px 0;
}

.room:hover {
    background-color: #e9e9e9;
}

.room.active {
    background-color: #4CAF50;
    color: white;
}

#create-room {
    margin-top: 20px;
}

#new-room {
    width: 100%;
    padding: 8px;
    margin-bottom: 8px;
}

#create-room-btn {
    width: 100%;
    padding: 8px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

#create-room-btn:hover {
    background-color: #45a049;
}
</style>
```
### Menambahkan Indikator Daftar Pengguna dan Mengetik
Mari kita tingkatkan obrolan kami dengan daftar pengguna dan indikator pengetikan. Pertama, perbarui server untuk melacak pengguna dan status mengetik:
```Node.js
// Di app.js, lacak pengguna dan status mengetik
const usersInRooms = new Map();
const typingUsers = new Map();

io.on('connection', (socket) => {
   // ... Kode yang sudah ada ...

   // Menginisialisasi data pengguna
   socket.on('join room', (room) => {
     // ... kode yang sudah ada ...

     // Menganalisasi data pengguna untuk room tersebut
     if (!usersInRooms.has(room)) {
         usersInRooms.set(room, new Map());
         typingUsers.set(room, new Set());
     }

     // Menambahkan pengguna ke room
     usersInRooms.get(room).set(socket.id, {
         username: socket.username,
         id: socket.id
     });
    
     // Mengirim daftar pengguna yang diperbarui ke room
     updateUserList(room);
   });

   // Menangani status mengetik
   socket.on('typing', (isTyping) => {
     const room = Array.from(socket.rooms).find(r => r !== socket.id);
     if (!room) return;
    
     if (isTyping) {
         typingUsers.get(room).add(socket.username);
     } else {
         typingUsers.get(room).delete(socket.username);
     }
    
     // Memberitahu room tentang pengguna yang sedang mengetik
     io.to(room).emit('typing users', Array.from(typingUsers.get(room)));
   });

   // Menangani pemutusan koneksi
   socket.on('disconnect', () => {
     // Menghapus dari semua
     Array.from(usersInRooms.entries()).forEach(([room, users]) => {
         if (users.has(socket.id)) {
            users.delete(socket.id);
            typingUsers.get(room)?.delete(socket.username);
            updateUserList(room);
         }
     }
   });
   });

   // Fungsi bantu untuk memperbarui daftar pengguna pada sebuah room
   function updateUserList(room) {
     const users = Array.from(usersInRooms.get(room)?.values() || []);
     io.to(room).emit('user list', {
         room: room,
         users: users.map(u => ({
            username: u.username,
            isTyping: typingUsers.get(room)?.has(u.username) || false
         }))
     });
   }
   });
}); 
```
Memperbarui klien untuk menampilkan daftar pengguna dan menangani indikator pengetikan:
```Node.js
<div id="chat-container">
  <div id="sidebar">
    <h3>Rooms</h3>
    <ul id="room-list">
     <!-- Daftar room akan diisi di sini -->
    </ul>
    <div id="create-room">
     <input type="text" id="new-room" placeholder="New room name" />
     <button id="create-room-btn">Create Room</button>
    </div>
    <h3>Users in Room</h3>
    <ul id="user-list">
     <!-- Daftar pengguna akan diisi di sini -->
    </ul>
  </div>
  <div id="chat-area">
    <div id="typing-indicator"></div>
    <div id="messages"></div>
    <form id="form">
     <input id="input" autocomplete="off" placeholder="Type a message..." />
     <button>Send</button>
    </form>
  </div>
</div>

<script>
   // ... kode yang sudah ada ...

   const userList = document.getElementById('user-list');
   const typingIndicator = document.getElementById('typing-indicator');
   const messageInput = document.getElementById('input');
   let typingTimeout;

   // Menangani event mengetik
   messageInput.addEventListener('input', () => {
     // Pengguna sedang mengetik
     if (!typingTimeout) {
         socket.emit('typing', true);
     }
    
     // Menghapus timeout sebelumnya
     clearTimeout(typingTimeout);
    
     // Mengatur timeout untuk menandakan pengguna berhenti mengetik
     typingTimeout = setTimeout(() => {
         socket.emit('typing', false);
         typingTimeout = null;
     }, 1000);
   });

   // Menangani pengiriman formulir
   form.addEventListener('submit', (e) => {
     e.preventDefault();
     if (messageInput.value.trim()) {
         socket.emit('chat message', {
            message: messageInput.value,
            room: currentRoom
         });
         messageInput.value = '';
        
         // Menghapus status mengetik
         if (typingTimeout) {
            clearTimeout(typingTimeout);
            typingTimeout = null;
            socket.emit('typing', false);
         }
     }
   });

   // Memperbarui daftar pengguna
   socket.on('user list', (data) => {
     if (data.room === currentRoom) {
         userList.innerHTML = '';
         data.users.forEach(user => {
            const userItem = document.createElement('li');
            userItem.textContent = user.username;
            if (user.isTyping) {
               userItem.innerHTML += ' <span class="typing">typing...</span>';
            }
            userList.appendChild(userItem);
         });
     }
   });

   // Memperbarui indikator mengetik
   socket.on('typing users', (usernames) => {
     const typingUsers = usernames.filter(u => u !== currentUsername);
     if (typingUsers.length > 0) {
         typingIndicator.textContent = `${typingUsers.join(', ')} ${typingUsers.length > 1 ? 'are' : 'is'} typing...`;
         typingIndicator.style.display = 'block';
     } else {
         typingIndicator.style.display = 'none';
     }
   });
</script>

<style>
   /* Tamabahkan ke style yang sudah ada */
   #typing-indicator {
         color: #666;
         font-style: italic;
         font-size: 0.9em;
         padding: 5px 10px;
         display: none;
   }

   .typing {
         color: #666;
         font-size: 0.8em;
         font-style: italic;
   }

   #user-list {
         list-style: none;
         padding: 0;
         margin: 10px 0;
   }

   #user-list li {
         padding: 5px 10px;
         border-radius: 3px;
         margin: 2px 0;
   }

   #user-list li:hover {
         background-color: #f0f0f0;
   }
</style>
```

### Ikhtisar API Sisi Klien
Socket API sisi klien menyediakan metode untuk
  - `io()`-Menghubungkan ke server
  - `socket.emit()`-Mengirimkan acara ke server
  - `socket.on()`-Mendengarkan acara dari server
  - `socket.disconnect()-Disconnects dari server

### Acara Socket.IO
Socket.IO menggunakan arsitektur berbasis acara untuk berkomunikasi. Berikut adalah beberapa peristiwa penting:

#### Acara Built-in
  - `connect`-Dipicu saat koneksi berhasi terjalin
  - `disconnect`-Dipicu saat koneksi terputus
  - `error`-Dipicu saa terjadi error
  - `reconnect`-Dipicu saat penyambungan ulang berhasil
  - `reconnect-attempt`-Dipicu saat mencoba menyambung ulang

### Socket.IO Middleware
Socket.IO memungkinkan anda untuk menentukan fungsi middleware untuk otentikasi dan tujuan lainnya:
```Node.js
const io = new Server(server);

// Middleware untuk autentikasi
io.use((socket, next) => {
  const token = socket.handshake.auth.token;
  
  if (!token) {
    return next(new Error('Authentication error: Token missing'));
  }
  
  // Memverifikasi token (contoh menggunakan JWT)
  try {
    const user = jwt.verify(token, 'your-secret-key');
    socket.user = user;
    next();
  } catch (error) {
    next(new Error('Authentication error: Invalid token'));
  }
});

io.on('connection', (socket) => {
  console.log(`Pengguna terautentikasi terhubung: ${socket.user.username}`);
}); 
```

## Example

**Persiapan**
```Node.js
const { Server } = require('socket.io');
const { io } = require('socket.io-client')

const server = new Server(3000);
cosnt klien = io('http://localhost:3000';
```
### Code Snippet 1: Mendeteksi koneksi
```Node.jd
server.on('connection', () => console.log('Terhubung'));
```
### Code Snippet 2: Server pengirim sapaan
```Node.js
server.on('connection, (s) => s.emit('sapa', 'Halo klien'));
klien.on('sapa', (pesan) => console.log(pesan));
```
### Code Snippet 3: Klien mengirim pesan
```Node.js
server.on('connection', (s) => s.on('pesan',(isi) => console.log(isi)));
klien.emit('pesan', 'Halo server');
```
### Code Snippet 4: Menyiarkan pesan ke semua klien
```Node.js
server.on('connection', () => server.emit('info', 'Halo semua'));
klien.on('info', (pesan) => console.log(pesan));
```
### Code Snippet 5: Mengirim ke satu ruang
```Node.js
server.on('connection',(s) => {
  s.join('kelas-c');
  server.to('kelas-c').emit('info', 'Halo kelas C');
});
klien.on('info', (pesan) => console.log(pesan));
```

## Security and Privasi 
- Tampilkan pesan pengguna dengan `textContent`, bukan `innerHTML` , untuk mencegah cross site scripting (XSS)
- Validasi semua data dari klien dan terapkan sutentikasi
- Simpan kunci rahasia di environment variable, bukan di kode
- Gunakan HTTPS di server produksi

## Technical Summary
Klien dan server membuka satu koneksi, lalu saling bertukas event dengan `emit`
dan `on`.`io.emi` mengirim ke semua klien, `socket.emit` ke satu klien, `socket.broadcast.emit` ke semua kecuali pengirim, dan `io.to(room).emit` ke anggota ruang.

## Specification
| Aspek | Keterangan |
| Bahasa | JavaScript |
| Transport | WebSocket, HTTP long-polling |
| Versi yang diuji | Socket.IO 4.8 |

## Compatibility
| Versi Socket.IO | Node.js Versi | Dukungan Browser |
|---|---|---|
| v4x | v12.22.0+ | Chrome 49+, Firefox 53+, Safari 10+ |
| v3x | v10.0.0+ | Chrome 49+, Firefox 53+, Safari 10+ |
| v2x | v6.0.0+ | Chrome 5+, Firefox 6+, Safari 5.1+ |
**Catatan:** Untuk produksi, disarankan untuk menggunakan versi yang sama pada klien dan server.

**Socket.IO vs WebSockets Asli**
| Fitur | Socket.IO | WebSocket Bawaan |
|---|---|---|
| Mekanisme Fallback | Ya(HTTP long-polling, dll.) | Tidak |
| Koneksi ulang otomatis | Ya | Tidak (harus menerapkan) |
| Penyiaran | Built | Implementasi manual |
| Kmar/Nama | Built-in | implementasi manual |
| Dukungan Browser | Semua Browser | Browser modern saja |
| Ukuran paket | Lebih besar (adorloklub overhead | Lebih kecil |
| Data Biner | Didukung | Didukung |
Socket.IO lebih disukai ketika anda membutuhkan keandalan, kompabilitas, dan fitur tingkat yang lebih tinggi, sementara WebSockets asli lebih ringan dan memiliki lebih sedikit overhead.

## Reference 
Socket.IO.(n.d.).*Troubleshooting connection issues*. Retrived December 27,2026,from https://socket.io/docs/v4/troubleshooting-connection-issues

W3Schools.(n.d.).*Node.js Socket.IO*.Retrived December 27,2026,from https:??www.w3schools.com/nodejs/_socketio.asp

---
date: 2026-12-24 09:00:00 +0700
title: Node.js WebSockets
group: Node.js
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian WebSocket, cara memakainya di Node.js, dan contoh.
---
## General
WebSocket menyediakan koneksi yang tetap terbuka anatara klien dan server, sehingga keduanya bisa saling mengirim pesan secara real time. Ini berbeda dengan HTTP biasa, yang menunggu permintaan klien sebelum server menjawab.

Kelebihannya: data bisa langsung didorong ke klien, tidak perlu permintaan berulang, komunikasi dua arah, dan jeda rendah. Cocok untuk obrolan, dasrbor langsung, alat kolaborasi, game daring, dan IoT.

## Attribuet
**Instalasi
```Node.js
npm init -y
npm install ws
```
**Event penting**
| Event | Keterangan | 
|---|---|
| `connection` | Klien terhubung (di server) |
| `open` | Koneksi berhasil (di klien) |
| `message` | Pesan diterima |
| `error` | Terjadi kesalahan |
| `close` | Koneksi ditutup |

**Perintah Utama**
| Perintah | Fungsi |
|---|---|
| Perintah | Fungsi |
| `new webSocketServer({ port }) | Membuat server |
| `new WebSocket(utl)` | Membuat klien |
| `send()` | Mengirim pesan |
|`close()` | Menutup koneksi |

**Fitur Lanjutan**
WebSocket dapat mengirim data biner, memakai heartbeat(`ping` dan `pong`) untuk mendeteksi koneksi mati, serta kompresi `perMessagelate` untuk menghemat bandwith.

## Example

**Persiapan**
```Node
const { WebSocket, WebSocketServer } = require('ws');

const server = new WebSocketServer({ port: 8080 });
const klien + new WebSocket('ws://localhost:8080');
```

### Code Snippet 1: Mendeteksi koneksi
```Node.js
server.on('connection', () => console.log('Terhubung'));
```

### Code Snippet 2: Server mengirim sapaan
```Nodejs
server.on('connection', (ws) => ws.send('Halo klien'));
klien.on('message', (pesan) => console.log(`${pesan}`));
```

### Code snippet 3: Klie mengirim pesan
```Node.js
server.on('connection', (ws) => ws.on('message', (p) => console.log(`${p}`)));
Klien.on('open, () => klien.send('Halo server'));
```

### Code Snippet 4: Server memantulkan pesa(echo)
```Node.js
server.on('connection', (ws) => ws.on('message', (p) => ws.semd(`Balasan: ${p}`)));
klien.on('open', () => klien.send('Tes'));
klien.on('message', (p) => console.log(`${p}`));
```

### Code Snippet 5: Mengirim data JSON
```Node.js
server.on('connection', (ws) =>.send(JSON.string({ nama: 'Sari' })));
klien.on(message', (p) => console.log(JSON.parse(p).nama));
```

## Security and Privasi
- Autentikasi klien saat koneksi dibuka.
- Validasi setiap pesan yang masuk dan batasi jumlah pesen per klien
- Gunakan `wss://` (terenskripsi) di server produksi

## Technical Summary
Koneksi deawali dengan handshake HTTP (status 101), lalu beralih ke protokol WebSocket. Untuk mengirim ke semua klien, ulangi `server.clients` dan panggil `send()` pada masing-masing

## Specification
| Aspek | Keterangan |
|---|---|
| Protokol | WebSocket (RFC6455) |
| Alamat | `ws://` atau `wss:// |
| Library | `ws` |

## Compability 
| Teknologi | Dukungan | Keterangan 
|---|---|---|
| Browser modern | Ya | API `WebSocket` bawaan |
| Node.js | Ya | Server memakai perpustakaaan `ws` |
| Socket.IO | Tidak langsung | Protokolnya berbeda, klien WebSocket biasa tidak bisa terhubungm |

## Reference
Fette,I.,&Melnikov,A.(2001).*The WebSocket ptotocol*(RFC 6455.Internet Engineering Task Force. https://doi.org/10.1748/RFC6455

W3Schools. (n.d.).*Node,js WebSocket.Retrived December 28,2026,from https://www.w3schools.com/nodejs/nodejs_websocket.asp
