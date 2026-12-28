---
date: 2026-12-24 09:00:00 +0700
title: Dart Getter and Setter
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
