# Modul 11 - Destructor di Python

Project ini berisi contoh praktikum pemrograman dasar lanjutan tentang **destructor** dan masa hidup objek di Python. Contoh-contohnya memperlihatkan pembuatan objek, penggunaan `del`, lingkup variabel, serta pengelolaan file.

## Tujuan pembelajaran

Setelah mempelajari project ini, diharapkan kamu dapat:

- mengenali class, objek, atribut, dan method;
- memahami fungsi `__init__` dan `__del__`;
- menjelaskan hubungan antara referensi, lingkup variabel, dan masa hidup objek;
- memahami contoh sederhana pengelolaan file dari sebuah class.

## Daftar file

| File | Isi |
| --- | --- |
| `KonsepDestruktor.py` | Contoh dasar pembuatan objek dan pemanggilan `del`. |
| `DestruktorSkalaLingkup.py` | Objek dibuat sebagai variabel lokal di dalam fungsi. |
| `DestruktorSkalaLingkup2.py` | Fungsi mengembalikan objek agar tetap dapat digunakan di luar fungsi. |
| `LatihanDestruktor.py` | Simulasi objek koneksi database; belum melakukan koneksi database sungguhan. |
| `StudiKasus.py` | Class `FileManager` untuk menulis file `contoh.txt` dan menutupnya. |
| `TugasDestruktor.py` | Class `PengelolaFile` untuk menulis file `output.txt` dan menutupnya. |
| `contoh.txt` | File hasil penulisan dari `StudiKasus.py`. |
| `output.txt` | File hasil penulisan dari `TugasDestruktor.py`. |

## Konsep utama

### Class dan objek

Class adalah cetak biru untuk membuat objek. Misalnya, `Contoh` adalah class dan `obj = Contoh("Objek1")` membuat objek dari class tersebut.

### `self` dan atribut

`self` merujuk pada objek yang sedang digunakan. Baris `self.nama = nama` menyimpan nilai ke atribut `nama` milik objek.

### `__init__`

`__init__` adalah method khusus yang dijalankan ketika objek dibuat. Biasanya method ini digunakan untuk menyiapkan atribut dan sumber daya objek.

### `__del__` (destructor)

`__del__` adalah method khusus yang dapat dijalankan ketika objek dibersihkan oleh Python. Pada contoh project ini, method tersebut mencetak pesan atau menutup file.

Waktu pemanggilan `__del__` tidak selalu dapat dipastikan. `del nama_variabel` menghapus referensi dengan nama itu, bukan selalu langsung menghapus objek. Jika objek masih memiliki referensi lain, objek tetap dapat digunakan.

### Lingkup fungsi dan masa hidup objek

Variabel yang dibuat di dalam fungsi merupakan variabel lokal dan namanya hanya berlaku di dalam fungsi. Namun, objeknya masih dapat hidup setelah fungsi selesai jika fungsi mengembalikan objek dan hasilnya disimpan dalam variabel lain.

### Pengelolaan file

Pada `StudiKasus.py` dan `TugasDestruktor.py`, file dibuka dengan mode `"w"` (write). Mode ini membuat file baru atau **mengganti isi file yang sudah ada**. Jalankan program tersebut hanya jika kamu memang ingin membuat atau menimpa isi file hasilnya.

## Menjalankan contoh

Pastikan Python 3 sudah terpasang, lalu buka terminal di folder project dan jalankan salah satu perintah berikut:

```bash
python KonsepDestruktor.py
python DestruktorSkalaLingkup.py
python DestruktorSkalaLingkup2.py
python LatihanDestruktor.py
python StudiKasus.py
python TugasDestruktor.py
```

Jalankan **satu file setiap kali** agar keluaran tiap contoh mudah diamati. `StudiKasus.py` menulis ke `contoh.txt`, sedangkan `TugasDestruktor.py` menulis ke `output.txt`.

## Catatan praktik yang disarankan

Destructor berguna untuk mempelajari siklus hidup objek, tetapi umumnya jangan mengandalkannya sebagai satu-satunya cara untuk menutup file. Untuk file, Python menyediakan `with`, yang menutup file secara otomatis setelah blok selesai:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Halo!\n")
```

## Struktur project

```text
.
├── README.md
├── KonsepDestruktor.py
├── DestruktorSkalaLingkup.py
├── DestruktorSkalaLingkup2.py
├── LatihanDestruktor.py
├── StudiKasus.py
├── TugasDestruktor.py
├── contoh.txt
└── output.txt
```
