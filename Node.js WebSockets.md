---
date: 2026-12-24 09:00:00 +0700
title: Node.js WebSockets
group: Node.js
sort: 1
terms: Programming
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
