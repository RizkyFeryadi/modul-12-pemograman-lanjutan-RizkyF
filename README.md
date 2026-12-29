# Modul 12 - Pewarisan Berganda pada Python

Repository ini berisi contoh dan latihan dari Modul 12 praktikum Pemrograman
Lanjutan. Materi utamanya adalah **inheritance** atau pewarisan pada Python.

README ini ditujukan untuk pemula. Tidak perlu memahami semuanya sekaligus:
jalankan contoh satu per satu, lalu amati metode mana yang bisa dipanggil oleh
setiap objek.

## Apa itu inheritance?

Inheritance adalah cara membuat sebuah kelas baru dengan mewarisi perilaku
(metode) dari kelas lain.

- **Class (kelas)** adalah cetak biru yang menjelaskan perilaku suatu objek.
- **Object (objek)** adalah sesuatu yang dibuat dari sebuah kelas.
- **Method (metode)** adalah fungsi yang ditulis di dalam kelas.
- **Kelas induk** adalah kelas yang memberikan metode untuk diwariskan.
- **Kelas anak** adalah kelas yang menerima warisan.

Contohnya, `class Anak(Induk):` berarti kelas `Anak` mewarisi kelas `Induk`.
Objek dari `Anak` dapat menggunakan metode miliknya sendiri dan metode yang
diwarisi dari `Induk`. Kata `self` di dalam metode merujuk pada objek yang
sedang menggunakan metode tersebut.

## Isi project

| File | Materi |
| --- | --- |
| `MultiLevelInheritancePadaPython.py` | Pewarisan bertingkat: kelas `C` mewarisi `B`, lalu `B` mewarisi `A`. |
| `KonsepMultipleInheritance.py` | Pewarisan berganda: kelas `C` mewarisi kelas `A` dan `B`. |
| `Latihan.py` | Contoh `Animal`, `Bird`, `Fish`, dan `Penguin`, termasuk pola pewarisan diamond. |
| `MethodResolutionOrder.py` | MRO, yaitu urutan Python mencari metode ketika beberapa kelas memiliki nama metode yang sama. |
| `StudiKasus.py` | Kelas aplikasi menggabungkan kemampuan pencatatan log dan autentikasi. |
| `Tugas.py` | Contoh kelas `Smartphone` yang mewarisi kemampuan dari `Phone` dan `Computer`. |

## Cara menjalankan contoh

Pastikan Python sudah terpasang. Buka terminal di folder project, lalu jalankan
salah satu file. Contohnya:

```powershell
python .\MultiLevelInheritancePadaPython.py
```

Ganti nama file pada perintah tersebut untuk mencoba contoh lainnya, misalnya:

```powershell
python .\MethodResolutionOrder.py
```

Setiap file adalah contoh mandiri. Program akan menampilkan hasil pemanggilan
metode di terminal.

## Konsep penting dalam modul

### Pewarisan bertingkat

Pada `MultiLevelInheritancePadaPython.py`, hubungan kelasnya adalah
`A <- B <- C`. Objek dari kelas `C` dapat menggunakan metode dari `C`, `B`,
dan `A`.

### Pewarisan berganda

Pada `KonsepMultipleInheritance.py`, kelas `C` mewarisi dua kelas sekaligus:
`A` dan `B`. Karena itu, objek `C` dapat menggunakan metode dari kedua kelas
induk tersebut.

### Pewarisan diamond dan MRO

Pada `Latihan.py`, `Bird` dan `Fish` sama-sama mewarisi `Animal`, lalu
`Penguin` mewarisi `Bird` dan `Fish`. Ini membentuk pola seperti belah
ketupat (diamond).

Jika beberapa kelas memiliki metode dengan nama yang sama, Python mengikuti
**MRO (Method Resolution Order)** untuk menentukan metode mana yang digunakan.
Urutannya dapat diperiksa dengan `NamaKelas.mro()`. Misalnya, pada
`MethodResolutionOrder.py`, `D` mencari metode mulai dari `D`, lalu `B`, `C`,
dan `A`. Karena `B` memiliki `greet()` terlebih dahulu dalam urutan itu,
`obj.greet()` memanggil metode milik `B`.

### Contoh penerapan

`StudiKasus.py` menunjukkan bahwa sebuah kelas dapat menggabungkan fitur dari
beberapa kelas lain. `Application` menggunakan metode `log()` dari `Logger`
dan metode `authenticate()` dari `Authenticator`.

**Catatan keamanan:** contoh autentikasi menggunakan nama pengguna dan kata
sandi yang ditulis langsung di dalam kode. Ini hanya untuk latihan. Jangan
menyimpan kata sandi seperti itu di aplikasi sungguhan.

## Ringkasan

- Pewarisan membantu kelas menggunakan kembali metode dari kelas lain.
- Pewarisan bertingkat membentuk rantai kelas.
- Pewarisan berganda memungkinkan satu kelas memiliki lebih dari satu kelas
  induk.
- MRO menentukan urutan Python mencari metode yang akan dipanggil.
- Cobalah mengubah nama metode atau menambahkan pemanggilan metode untuk
  melihat sendiri perubahan hasilnya.
