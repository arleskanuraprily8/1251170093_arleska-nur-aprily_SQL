---
date: 2026-12-24 09:00:00 +0700
title: Java OOP Visuals
group: Java
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Empat konsep utama OOP pada Java dengan gambar sederhana dan contoh.
---

## General
Object Oriented programming (OOP) memiliki empat konsep utama: Encapsulation, Inheritance, Polymorphism dan Abstraction. Halaman sumber menjelasakan lewat gambar dengan contoh `Animal`, `Pig`, dan `Dog`, di mana setiap objek digambarkan sebagai kotak berisi data dan metode.

## Attribute 
| Konsep | Inti | Kata kunci |
|---|---|---|
| Encapsulation | Data yang dibuat privat dan diubah lewat metode publik | `private` |
| Inheritance | Kelas anak mewarisi atribut dan metode kelas induk | `extends` |
| Polymorphism  | Pemanggilan metode yang sama memberi hasil berbeda sesuai objek | `@Override` |
| Abstraction | Rincian disembunyikan, hanya hal penting yang ditampilkan | `abstract`, `interface` |
 
 ### Gambaran pewarisan 
 ```mermaid
classDiagram
  Animal <|-- Pig
  Animal <|-- Dog
  class Animal {
    +animalSound()
  }
  class Pig {
    +animalSound()
  }
  class Dog {
    +animalSound()
  }
```

## Example 

### Code Snippet 1: Class dan object
```java
public class Main {
  public static void main(String[] args) {
    Kucing k = new Kucing();
    System.out.println(k.nama); // Momo
  }
}

class Kucing {
  String nama = "Momo";
}
```

### Code Snippet 2: Encapsulation
```java
public class Main {
  public static void main(String[] args) {
    Siswa s = new Siswa();
    s.setNama("Sari");
    System.out.println(s.getNama()); // Sari
  }
}

class Siswa {
  private String nama;

  public void setNama(String n) { nama = n; }
  public String getNama() { return nama; }
}
```

### Code Snippet 3: Inheritance
```java
public class Main {
  public static void main(String[] args) {
    new Kelinci().makan(); // Makan
  }
}

class Hewan {
  void makan() { System.out.println("Makan"); }
}

class Kelinci extends Hewan { }
```

### Cose Snippet 4: Polymorphism
```java
public class Main {
  public static void main(String[] args) {
    Hewan a = new Kucing();
    Hewan b = new Sapi();
    a.suara(); // Meong
    b.suara(); // Moo
  }
}

class Hewan {
  void suara() { System.out.println("..."); }
}

class Kucing extends Hewan {
  void suara() { System.out.println("Meong"); }
}

class Sapi extends Hewan {
  void suara() { System.out.println("Moo"); }
}
```

### Code Snippet 5: Abstraction 
```java
public class Main {
  public static void main(String[] args) {
    Bentuk b = new Persegi();
    System.out.println(b.luas()); // 16
  }
}

abstract class Bentuk {
  abstract int luas();
}

class Persegi extends Bentuk {
  int luas() { return 4 * 4; }
}
```

## Security and Privacy
- Jadikan data sensitif `private` dan validasi nilainya di dalam setter.
- `private` hanya membatasi akses dalam kode, bukan mengenkripsi data.

## Technical Summary
Class adalah cetakan, sedangkan objekct adalah hasil cetakannya. Pada polymorphism, Java menentukan metode yang dijalankan berdasarkan jenis objek saat program berjalan. Kelas `abstract` tidak dapat dibuat objeknya secara langsung.

## Specifications
| Aspek | Keterangan | 
|---|---|
| Bahasa | Java |
| Paradigma | Beroientasi objek |
| Pewarisan kelas | Satu kelas induk, boleh banyak *interface* |

## Compatibility

| Bahasa | Class dan inheritance | Catatan | 
|---|---|---|
| Java | Ya | Mendukung keempat konsep |
| C++ | Ya | Mendukung pewarisan ganda | 
| Python | Ya | Privasi berdasarkan kesepakatan penamaan |
| Dart | Ya | Privat ditandai `_` |

## Reference 

W3Schools. (n.d.-a). *Java OOP*. Retrieved December 28, 2026, from https://www.w3schools.com/java/java_oop.asp

W3Schools. (n.d.-b). *Java OOP visuals*. Retrieved December 28, 2026, from https://www.w3schools.com/java/java_oop_visuals.asp
