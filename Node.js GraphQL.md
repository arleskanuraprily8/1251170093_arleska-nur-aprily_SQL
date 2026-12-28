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

## Compatibility
| Teknologi | Dukungan | Keteranagan |
|---|---|---|
| MongoDB, PostgretSQL | Ya | Diakses melalui resolver |
| REST API | Ya | Resolver dapat memanggil REST API |
| Apollo Server | Ya | Server alternatif dengan fitur lebih lengkap |
| React, aplikasi seluler | Ya | Sebagai klien melalui HTTP |

## Reference
GraphQL.(n.d.).*express-graphql*[Computer software].npm,Retrived December 27,2026,from https://npmjs.com/package/ecpress-graphql

W3Schools. (n.d.).*Node.jsGraphQL.Retrived December 27,2026,from https:??www.w3schools.com/nodejd/nodejs_graphql.asp
