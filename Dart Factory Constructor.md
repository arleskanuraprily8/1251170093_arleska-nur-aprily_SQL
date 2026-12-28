---
date: 2026-12-24 09:00:00 +0700
title: Dart Factory Constructor
group: Dart
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian, contoh, keamanan, dan penggunaan factory constructor pada Dart
---

## General
Sebuah konstruktor normal selalu menciptakan objek baru dari kelasnya sendiri.

**Konstruktor pabrik** lebih fleksibel, dan ditandai dengan `factory` kata kunci.

Bekerja seperti fungsi yang haru `return` suatu objek, dan dapat memutuskan objek mana yang akan kembali.

Konstruktor pabrik dapat:

  - memeriksa atau mengubah argumen sebelum suatu objek dibuat
  - mengembalikan benda yang sudah ada, bukan yang baru
  - mengembalikan objek dari subclass
  - membuat objek dari data, seperti peta

## Attribute

### Pabrik sederhana
Konstruktor pabrik ini membersihkan nama sebelum memanggil konstruktor normal:
**Contoh**
```dart
class Person {
  final String name;

  Person._(this.name);

  factory Person(String name) {
    var clean = name.trim();
    if (clean.isEmpty) {
      clean = `Unknown`;
    }
    return Person._(clean;
  }
}

void main () {
  print(Person('  Liam  ').name);
  print(Person('').name);
}
```

  - `Person._()` adalah seorang kontruktor benama `_`.
  - Nama yang dimulai dengan underscore `_` adalah pribadi, yang berarti hanya dapat digunakan dalam file yang sama.
  - Pabrik tersebut `Person ()` memiliki tubuh dengan kode normal, dan berakhir dengan `return`.
  - Di luar file, satu-satunya  cara untuk membuat `Person` adalah melalui pabrik, sehingga setiap nama selalu dibersihkan.

**Catatan:** Konstruktor tidak dapat digunakan `this`, karena belum ada objek ketika dimulai.

Ia dapat menggunakan `this.x` singkatan atau daftar intializer juga.

### Kembalikan Objek Cached

Konstruktor pabrik dapat mengembalikan objek yang dibuat sebelumnya.

Ini disebut **caching**, dan menyimpan memori ketika objek yang sama diperlukan berkali-kali.

Dalam contoh ini, kelas menyimpan semua warna yang telah dibuatnya dalam Peta:

**Contoh**
```dart
class Color {
  final String name;

  static final Map<String, Color> _cache = {};

  Color._(this.name) {
    print('Creating $name');
  }

  factory Color(String name) {
    return _cache.putIfAbsent(name, () => Color._(name));
  }
}

void main ()
  var a = Color('red');
  var b = Color('red');
  var c = Color('blue');

  print(identical(a, b));
  print(identical(a, c)):
}
```

kata kunci `static` berarti bahwa hanya ada satu `_cache`, dibagi oleh seluruh kelas, dan tidak satu untuk setiap objek.

Anda akan mempelajari lebih lanjut tentang hal itu di bab statis.

Metode tersebut `putIfAbsent`() mengembalikan warna yang sudah ada di Peta, atau membuat yang baru dan menambahkannya.

### Mengembalikan Subtipe

Sebuah konstruktor pabrik dapat mengembalikan obejek subclass.

Subkelas adalah kelas yang didasarkan pada kelas lain, dan diciptakan dengan `extends` kata kunci.

Anada akan belajar tentang subclass dalam bab Warisan.

Di sini, pabrik `Animal.fromSound() memutuskan jenis hewan mana yang akan dibuat:

**Contoh**
```dart
class Animal {
  Animal();

  factory Animal.fromSound(String sound) {
    if (sound == 'woof') {
      return Dog();
    }
    if (sound == 'meow') {
      return Cat();
    }
    return Animal ();
  }

  String describe() => 'An animal';
}

class Cat extends Anima }
  @override
  String describe() => 'Acat';
}

void main() {
  print(Animal.fromSound('woof').describe());
  print(Animal.fromSound('meow').describe());
  print(Animal.fromSound(;moo').describe());
}
```

Kode yang memanggil `Animal.fromSound()` tidak perlu tahu tentang `Dog` atau `Cat`.

Seperti yang Anada lihat, konstruktor pabrik juga bisa menjadi konstruktor bernama.

### Membuat Objek dari Peta
Penggunaan yang paling umum dari konstruktor pabrik adalah untuk membuat objek dari peta.
Dta dari internet sering datang sebagai `JSON`, format teks yang Dart berubah menjadi Map dengan kunci string.

Dengan konvensi, pabrik ini disebut `fromJson`:

**Contoh**
```dart
class User {
  final String name;
  final int age;

  User(this.name, this.age);

  factory User.fromJson(Map<String, dynamic> json) {
    return User(json['name'] as String, json['age'] as int);
  }

  @override
  String toString() => 'User($name, $age)';
}

void main () {
  var data = {'name': 'Emma', 'age' : 28};

  var user - User.fromJson(data):
  print(user);
}
```

Jenisnya `dynamic` berarti bahwa nilai-nilai dalam peta bisa jadi jenis apapun.

Yang `as` Kata kunci memberitahu Dart yang mengetik setiap nilai yang dimiliki.

Sebuah pabrik bekerja dengan baik disini, karena dapat membaca dam memeriksa peta sebelum menciptakan objek.

Anda dapat menggunakannya dengan `map()` untuk mengubah daftar Maps menjadi daftar objek:

**Contoh**
```dart
class User {
  final String name;
  final int age;

  User(this.name. this.age); 

  factory User.fromJson(Map<String, dynamic> json) {
    return User(json['name'] as String, json['age'] as int);
  }
  @override
String toString() => 'User($name, $age)';}

void main () {
  var data = [
    {'name': 'Liam', 'age': 31}},
    {'name': 'Olivia', 'age': 24},
  ];

  var users = data.map((item) => User.fromJson(item)).tolist();
  print(users);
}
```

## Example

### Code Snippet 1: Nama kosong diberi nilai bawaan
```dart
class Mahasiswa {
  final String nama;

  Mahasiswa._(this.nam);

  factory Mahasiswa(String nama) {
    if (nama.isEmpty) {
      return Mahasiswa._('Tanpa Nama');
    }
    return Mahasiswa._(nama);
  }
}

void main () {
  print(Mahasiswa('Sari').nama); //Sari
  prin(Mahasiswa('').nama);      // Tanpa Nama
}
```

### Code Snippet 2: Nilai tak boleh negatif
```dart
class Nilai {
  final int angka;

  Nilai._(this.angka);

  factory Nilai(int angka) {
    if (angka < 0) {
      return Nilai._(0);
    }
    return Nilai._(angka);
  }
}

void main(0 {
  print(Nilai(80).angka); // 80
  print(Nilai(-5).angka); // 0
}
```

### Code Snippet 3: Menggunakan objek yang sama
```dart
class Buku {
  final String judul;

  static final Map<String, Buku> _daftar = {};

  Buku._(this.judul);

  factory Buku(String judul) {
    return _daftar.puIfAbsent(judl,() => Buku._(judul));
  }
}

voi mai() {
  var a = Buku('Dart Dasar');
  var b = Buku('Dart Dasar');

  print(identical(a, b)); //true
}
```

### Code Snippet 4: Memilih subclass
```dart
class Kendaraan {
  Kendaraan();

  factory Kendaraan.dariRoda(int roda) {
    if (roda == 2) {
      return Motor();
    }
    return Mobil();
  }

  String Mobil() => 'Kendaraan';
}

Class Motor extends Kendaraan {
  @override
  String info() => 'Motor';
}
```

### Code Snippet 5: Membuat objek dari Map
```dart
class Produk {
  final String nama;
  final int harga;

  Produk(this.nama, this.harga);

  factory Produk.fromMap(Map<String, dynamic> dat) {
    return Produk(data['nam'] as String, data [;harga'] as int);
  }
}

void main() {
  var produk = Produk.fromMap({'nama: 'Pensil', 'harga': 3000});
  print(${produk.nama}: ${produk.harga}'); // Pensil; 3000
}
```

## Security and Privacy
- Periksa data dari luar misalnya JSON) sebelum dipakai.`as` akan menimbulkan error jika tipenya tidak sesuai
- Jakngan mencetak data pribadi lewat `tiString()` atau menyimpannya di cache lebih lama dari yang diperlukan

## Technical Summary
Factory tidak wajib membuat objek baru, ia dapat mengembalikan objek lama atau objek subclass. Krena belum ada objek saat dijalankan, factory tidak dapat mengakses `this`. Cache yang tidak pernah dikosongkan akan terus bertambah besar.

## Specification
| Aspek | Keterangan |
|---|---|
| Bahasa | Dart |
| Kata kunci | `factory` |
| Nilai kembalian | OBjek dari kelas tersebut atau subtipenya |
| Bentuk | `factory NamaKelas(...)` atau `factory NamaKelas.nama(...)` |

## Compatibility 
| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Dart (aplikasi native dan web | Ya | Fitur bawaan bahasa |
| Flutter | Ya | Sering dipakai untuk `fromJson` |
| Java | Konsep serupa | Statistic factory method |
| Kotlin | Konsep serupa | Fungsi di `companion object |
| C# | Konsep serupa | static factory method |

## Reference

Dart. (n.d.).*Constructors*.Retrived December 27,26,from https://dart.dev/language/constructors
W3Schools. (n.d.).*Dartfactoryconstructors*.Retrived December 27, 2026,from https://www.w3schools.com/dart/dart_factory_constructorts.php

---
