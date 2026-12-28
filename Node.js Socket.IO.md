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
Socket.IO adalah perpustakaan JavaScript yang kuat yang memungkinkan komunikasi real-time, dua arah, dan berbasis acara antara klien web dan server. Ini dirancang untuk bekerja pada setiap platform, browser, atau perangkat, yang berfokus sama pada keandalan dan kecepatan.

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

### Aplikasi Obrolan Sederhana dengan Socket.IO
Mari kita membangun aplikasi obrolan real-time sederhana menggunakan Node.js dan Socket.IO.

Contoh ini tidak memerlukan login dan menunjukkan fungsi dasar.

#### Buat Server (app.js)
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
#### Membuat Klien (public/index.html)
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
#### Jalankan Aplikasi
  1. Mulai dari server:
```Node.js
node app.js
``` 
  2. Buka Browser Anda dan navigasikan ke `http://localhost:3000`
  3. Buka beberapa jendela browser untuk melihat pembaruan real-time
#### Cara kerjanya
  1. Server menggunakan Express untuk melayani file statis dan menangani koneksi Socket.IO
  2. Ketika klien terhubung, mereka dapat mengirim pesan yang disiarkan ke semua klien yang terhubung
  3. Client-side JavaScript menangani dan menerima pesan secara real-time
#### Langkah Selanjutnya
Setelah Anda memiliki versi dasar ini bekerja, Anda mungkin ingin menambahkan:
  - Nama pengguna untuk setiap pesa
  - Pengguna bergabung / tinggalkan notifikasi
  - Ruang obrolan yang berbeda
  - Ketekunan pesan
  - Atentikasi pengguna
**Catatan:** Ini adalah contoh dasar untuk tujuan demonstrasi. Dakam lingkungan produksi, anda ingin menambahkan penanganan kesalahan yang tepat, validasi masukan, dan langkah-langkah keamanan.

#### Menambahkan Usernames 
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
#### Menambahkan Indikator Daftar Pengguna dan Mengetik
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
