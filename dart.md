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

## Compability 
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
date: 2026-12-24 09:00:00 +0700
title: Dart Factory Constructor
group: Dart
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian, contoh, keamanan, dan penggunaan getter dan setter pada Dart
---

## General
**Getter** adalah metode khusus yang membaca nilai.

**Setter** adalah metode khusu yang mengubah nilai.

Dari luar, getter dan setter terlihat seperti bidang normal.

Anda menggunakannya tanpa tanda kurung `()`.


## Attribute
Getter dibuat dengan `get` kata kunci:

**Contoh**
```dart
class Person {
  String fristName;
  String lastName;

  Person(this.firstNmae, this.lastNmae);

  String get full Name {
    return '$firstName $lastName';
  }
}

void main() {
  var person - Person('John', 'Doe'):
  print(person.fullNmae);
}
```

Perhatikan bahawa kami menulis `person.fullName`, tidak `person.fullName()`.

### Properti yang Dipasang
Seorang pemula tidak menyimpan nilai.

Ini menghitung nilai setiap kali anda membacanya.

Ini disebut **properti yang dihitung**.

Getter pendek sering ditulis dengan sintaksis panah `=>`:

**Contoh**
```dart
class Rectangle {
  double width;
  double height;

  rectangle (this.width, this.height);

  double get area => width * height;
}

void main() {
  var rect = Rectangle(4, 5);
  print(rect.area);
}
```

### Bidang Pribadi
Nama yang dimulai dengan underscore `_` adalh pribadi.

Di Dart, pribadi berarti pribadi ke **perpustakaan**

Sebuat perpustakaan biasanya satu `dart` berkas.

Kode dalam file yang sama dapat menggunakan nama pribadi, tetapi kode dalam file lain tidak bisa.

Pola yang umum adalah field privat dengan getter publik.

File lain dapat membaca nilainya, tetapi mereka tidak dapat mengubahnya:

**Contoh**
```dart
class BankAccount {
  double _balance = 0;

  double get balance => _balance;

  void deposit(double amount) {
    _balance += amount;
  }
}

void mai () {
  var account = BankAccount();
  account.deposit(100);
  account.deposit(50);
  print(account.balance);
}
```

**Catatan:** Dart tidak memiliki `private` atau `public` kata kunci.

Underscore pada awal nama dalah satu-satunya hal yang membuatnya pribadi

Tidak ada setter untul `balance` jadi anda mendapatkan kesalahan jika anda mencoba untuk menetapkan untuk itu:

**Contoh**
```dart
class BankAccount {
  double _balance = 0;

  double get balance => _balance;
}

void main () {
  var account = BankAccount();
  account.balance = 1000;
}
```
Krena tidak ada setter untuk `balance`, perintah `account.balane = 1000;` akan menimbukan error

### Setter
Anda membuat setter dengan `set` kata kunci.

Setter memiliki tepat satu parameter: nilai baru.

Anda menyebutnya dengan operator penugsan normal `=`:

**Contoh**
```dart
class Temperature {
  double celsius = 0;

  double get fahrenheit => celsius * 9 /5 + 32;

  set fahreinheit(double value) {
    celsius = (value - 32) 8 5 / 9;
  }
}

void main () {
  var temp = Temperature();
  temp.fahrenheit = 212;
  print(temp.celsius);
  print(temp.fahreinheit);
}
```

Getter dan setter memiliki nama yang sama, `fahrenheit`.

### Periksa nilai dalam Setter
Setter adalah tempat yang baik untuk memerikasa nilai sebelum Anda menyimpannya.

Ini disebut **validasi**.

Dalam contoh ini, usia hanya berubah jika nilai buruk tidak negatis:

**Contoh**
```dart
class Person {
  String name;
  int _age = 0;

  Person(this.name);

  int get age => _age;

  set age(int value) {
    if (value < 0) {
      print('Age cannot be negative');
    } else {
      _age = value;
    }
  }
}

void main () {
  var person = Person('Linus');
  person.age = 30;
  print(person.age);

  person.age = -5;
  print(person.age);
}
```

**Catatan:** Hanya menulis getter dan setter ketika mereka melakukan sesuatu yang berguna.

Jika getter dan setter hanya membaca dan menulis bidang, bidang publik lebih sederhana.

## Example

### Code Snippet 1: Getter nama
```dart
class Siswa {
  String nama = 'Sari';

  String get sapaan => 'Halo, $nama';
}

void main() {
  var siswa = Siswa();
  print(siswa.sapaan); // Halo, Sari
}
```

### Code Snippet 2: Menghitung luas persegi
```dart
calss Persegi {
  int sisi = 4;

  int get luas => sisi * sisi;
}

void main() {
  var persegi = Persegi();
  print(persegi.luas; //16
}
```

### Code Snippet 3: Setter sederhana
```dart 
class Buku {
  String _judul = '';

  String get judul => _judul;

  set judul(String nilai) {
    _judul =nilai;
  }
}

void main() {
  var buku = Buku();
  buku.judul ='Belajar Dart';
  print(buku.judul); // Belajar Dart
}
```

### Code Snippet 4: Setter dengan pemeriksaan 
```dart
class Nilai {
  int _angka = 0;

  int get angka => _angka;

  set angka(int nilaiBaru) {
    if (nilaiBaru .= 0 && nilai Baru <= 100) {
      _angka = nilaiBaru;
    }
  }
}

void main() {
  var nilai = Nilai();
  nilai.angka = 85;
  nilai.angka=150; // ditolak
  print(nilai.angka); // 85
}
```

### Code Snippet 5: bernilai benar atau salah
```dart
class Stok {
  int jumlah = 0;

  bool get habis => jumlah == 0;
}

void main() {
  var stok = Stok();
  print(stok,habis); // true

  stok.jumlah = 10;
  print(stok.habis); //false
}
```

## Security and Privacy
- Gunakan field privasi dan setter dengan validasi agar data tidak diisi nilai yang tidak sah.
- Privasi `_` di Dart hanya membatasi akses antar perpustakaan dalam kode. Ini bukan pengodean, sehingga data sensitif tetap harus dilindungi dengan cara lain.

## Technical Summary
Getter dan setter diakses seperti field, tetapi menjalankan kode. Getter terhitung dijalankan setiap kali dibaca. Filed `final hanya meiliki getter bawaan, sedangkan field biasa memiliki getter dan setter bawaan.

## Specification
| Aspek | Getter | Setter |
|---|---|---|
| Kata kunci | `get` | `set` |
| Parameter | Tidak ada | Tepat satu
| Pemanggilan | `objek,nam` | `objek.nam = nilai` |

## Compatibility
| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Dart dan Flutter | Ya | Fitur bawaan bahasa |
|Kotlin | Ya | Properti dengan `get()` dan `set()` |
| C# | Ya | Sintaksis property |
| JavaScript | Ya | Kata kunci `get` dan `set` |
| Javs | Konsep serupa | Metode `getX()` dan `setX()` |

## Reference 
Dart.(n.d.).*Methods*.Retrived December 27,2026,from https://dart.dev/language/methods
W3Schools.(n.d.).*Dart getter and Setter*.Retrived December 27,2026,from https://www.w3schools.com/dart/dart_getters_setters.php
