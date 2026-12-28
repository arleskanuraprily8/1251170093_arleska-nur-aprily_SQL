---
date: 2026-12-24 09:00:00 +0700
title: Java Enums dan Enum Constructor
group: Java
sort: 1
terms: Progamming
owner: Arleska Nur Aprily
description: Pengertian enum, konstruktor enum, dan contoh pada Java
---

## General

`enum` adalah kelas khusus di Java yang berisi sekumpulan konstanta, yaitu nilai yang tidak berubah. Nama konstanta lazimnya ditulis dengan huruf kapital. Enum cocok untuk pilihan yang sudah pasti, seperti nama hari, warna, atau tingkatan.

## Attribute
| Bagian | Keterangan |
| `enum` | Kata kunci untuk membuat enum |
| Konstanta | Dipisahkan, diakses dengantitik, misalknay `Level.Low` |
| `value()` | Mengembalikan array berisi semua konstanta |
| `switch` | Sering dipakai untuk memeriksa nilai enum |

Enum dapa ditulis di luar atau di dalam kelas. Seperti kelas, enum bisa memiliki atribut dan metode. Namun enum tidak bisa dibuat dengan `new` dan tidak bida mewarisi kelas lain, meskipun bisa menimplementasika interface.

**Enum Constructor**
Konstruktor enum dijalankan otomatis saat konstanta dibuat tidak bisa dipanggil sendiri. Konstruktor enum bersifat `privat`, baik ditulis maupun tidak.
Dengan konstruktor, setiap konstanta bisa menyimpan datanya sendiri.
```java
public class Main {
  public static void main(String[] args) {
    for (Level l : Level.values()) {
      System.out.println(l + ": " + l.getDescription());
    }
  }
}

enum Level {
  LOW("Low level"),
  MEDIUM("Medium level"),
  HIGH("High level");

  private final String description;

  private Level(String description) {
    this.description = description;
  }

  public String getDescription() {
    return description;
  }
}
```
Hasil
```java 
LOW: Low level
MEDIUM: Medium level
HIGH: High level
```
## Example
Simpan salah satu contoh sebagai `Main.java`, lalu jalankan `java Main.java`.

### Code snippet 1: Mengambil satu nilai
```java
public class Main {
  public static void main(String[] args) {
    System.out.println(Warna.MERAH); // MERAH
  }
}

enum Warna { MERAH, HIJAU, BIRU }
```

### Code Snippet 2: Perulangan semua nilai 
```java
public class Main {
  public static void main(String[] args) {
    for (Hari h : Hari.values()) {
      System.out.println(h);
    }
  }
}

enum Hari { SENIN, SELASA, RABU }
```

### Code Snippet 3: Enum dalam switch
```java
public class Main {
  public static void main(String[] args) {
    Lampu l = Lampu.HIJAU;
    switch (l) {
      case MERAH: System.out.println("Berhenti"); break;
      case HIJAU: System.out.println("Jalan"); break;
    }
  }
}

enum Lampu { MERAH, HIJAU }
```

### Code Snippet 4: Enum dengan konstruktor
```java
public class Main {
  public static void main(String[] args) {
    System.out.println(Buah.APEL.ket); // Apel merah
  }
}

enum Buah {
  APEL("Apel merah"), PISANG("Pisang kuning");

  final String ket;
  Buah(String ket) { this.ket = ket; }
}
```

### Code Snippet 5: Konstruktor berisi angka
```java
public class Main {
  public static void main(String[] args) {
    for (Ukuran u : Ukuran.values()) {
      System.out.println(u + ": " + u.harga);
    }
  }
}

enum Ukuran {
  KECIL(5000), BESAR(10000);

  final int harga;
  Ukuran(int harga) { this.harga = harga; }
}
```
## Security and Privacy
- Jadikan atribut enum `f`inal` agar nilainya tidak bisa diubah saaat program berjalan.
- Jangan menyimpan kata sandi atau data rahasia di dalam konstanta enum.
- `valueOf()` menimbulkan errer jika teks tidak cocok, jadi periksa masukan dari pengguna.

## Technical Summary
Setiap konstanta enum adalah satu objek yang otomatis `public`, `static`, dan `final`. Objek tersebut dibuat satu kali saat enum pertama kali dimuat, dan saat itulah konstruktor dijalankan untuk setiap konstanta.

## Specification
| Aspek | Keterangan | 
|---|---|
| Bahasa | Java | 
| Tersedia sejak | Java 5 |
| Kelas Induk | `java.lang.Enum` |

## Compatibility
| Bahasa | Dukungan enum | Konstruktor |
|---|---|---|
| Java | Ya | Ya |
| Kotlin | Ya | Ya |
| C# | Ya | Tidak |
| TypeScript | Ya | Tidak |
| Python | Ya, lewat modul`enum` | Ya, lewat `__init__` |

## Reference 
W3Schools. (n.d.-a). Java enum constructor. Retrieved December 28, 2026, from https://www.w3schools.com/java/java_enum_constructor.asp

W3Schools. (n.d.-b). Java enums. Retrieved December 28, 2026, from https://www.w3schools.com/java/java_enums.asp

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
