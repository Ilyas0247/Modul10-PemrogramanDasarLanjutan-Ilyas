# Modul 10 - Magic Methods Python

Kumpulan contoh dan latihan praktikum Pemrograman Dasar Lanjutan tentang **magic methods** di Python. Materi ini ditujukan untuk pemula yang sudah mengenal dasar class dan object.

## Tujuan Pembelajaran

Setelah mencoba program-program di folder ini, diharapkan dapat:

- Menjelaskan hubungan class, object, atribut, dan `self`.
- Memahami cara kerja magic method (juga disebut *dunder method*, dari *double underscore*).
- Mengatur perilaku object saat digunakan dengan `print()`, `len()`, `==`, `+`, dan `*`.
- Membuat object baru sebagai hasil operasi pada object lain.

## Apa Itu Magic Method?

Magic method adalah metode khusus dengan nama yang diawali dan diakhiri dua garis bawah, contohnya `__init__` dan `__add__`. Python memanggilnya secara otomatis ketika operasi yang sesuai dilakukan.

Contohnya, ekspresi:

```python
hasil = point1 + point2
```

meminta Python menjalankan `point1.__add__(point2)`. Kita menentukan sendiri perilaku operasi tersebut di dalam class.

| Magic method | Dipanggil oleh | Kegunaan |
| --- | --- | --- |
| `__init__(self, ...)` | `NamaClass(...)` | Menyiapkan atribut object saat object dibuat |
| `__str__(self)` | `str(object)` atau `print(object)` | Menyediakan tampilan yang mudah dibaca |
| `__repr__(self)` | `repr(object)` | Menyediakan representasi object yang informatif, berguna saat debugging |
| `__eq__(self, other)` | `object1 == object2` | Menentukan cara membandingkan kesamaan dua object |
| `__add__(self, other)` | `object1 + object2` | Menentukan cara menjumlahkan object |
| `__mul__(self, other)` | `object * nilai` | Menentukan cara mengalikan object |
| `__len__(self)` | `len(object)` | Menentukan nilai panjang atau ukuran object |

`self` mengacu pada object yang sedang digunakan. Parameter `other` biasanya mengacu pada object di sisi kanan operasi, sedangkan `scalar` pada contoh perkalian adalah bilangan pengali.

## Daftar Program

| File | Materi dan contoh |
| --- | --- |
| `MagicMethod_init.py` | `__init__` untuk menyimpan nama dan umur pada object `Person` |
| `MagicMethod_str.py` | `__str__` untuk menampilkan informasi `Person` dengan format yang mudah dibaca |
| `MagicMethod_repr.py` | `__repr__` untuk menampilkan representasi `Person` yang informatif |
| `MagicMethod_eq.py` | `__eq__` untuk membandingkan nama dan umur dua object `Person` |
| `MagicMethod_len.py` | `__len__` agar `len(book)` menghasilkan jumlah halaman |
| `MagicMethod_add.py` | `__add__` untuk menjumlahkan koordinat dua object `Point` |
| `Latihan_MagicMethod.py` | Latihan gabungan: `Rectangle` menggunakan `__str__`, `__repr__`, `__eq__`, `__add__`, dan `__mul__` |
| `Implementasi_MagicMethods.py` | Studi kasus `Vector`: representasi, penjumlahan, perkalian skalar, dan panjang vektor |
| `StudiKasus_ImplementasiMagicMethods.py` | Contoh studi kasus `Vector` yang sama |
| `Tugas_MagicMethod.py` | Tugas `Time`: format tampilan, representasi, perbandingan, dan penjumlahan waktu |

## Menjalankan Program

Pastikan Python 3 sudah terpasang. Buka terminal di folder project, kemudian jalankan file yang ingin dipelajari, misalnya:

```bash
python MagicMethod_add.py
```

Di beberapa komputer Windows, perintahnya mungkin:

```bash
py MagicMethod_add.py
```

Setiap file adalah contoh mandiri. Coba ubah nilai object di bagian bawah file, jalankan kembali, lalu amati perbedaan hasilnya.

## Contoh Hasil

### Penjumlahan `Point`

Pada `MagicMethod_add.py`, `Point(1, 2) + Point(3, 4)` menghasilkan:

```text
Point(4, 6)
```

`__add__` menjumlahkan atribut `x` dengan `x` dan `y` dengan `y`, lalu mengembalikan object `Point` baru.

### Panjang `Vector`

Pada contoh `Vector`, panjang dihitung menggunakan rumus:

```text
√(x² + y²)
```

Jadi panjang `Vector(3, 4)` adalah `5`. Implementasi `__len__` mengubah hasil perhitungan menjadi `int`, sehingga bagian desimal dibuang jika hasilnya bukan bilangan bulat.

### Penjumlahan `Time`

Pada `Tugas_MagicMethod.py`, `10:45:30 + 02:30:40` menghasilkan `13:16:10`. Kelebihan 60 detik dibawa menjadi satu menit, dan kelebihan 60 menit dibawa menjadi satu jam. Jam menggunakan modulo 24, sehingga hasil setelah tengah malam kembali ke rentang `00` sampai `23`; tanggal tidak disimpan.

## Hal yang Perlu Diperhatikan

- Operasi pada contoh mengasumsikan object yang diberikan memiliki tipe dan atribut yang sesuai. Contohnya, `Point.__add__` mengharapkan object lain memiliki atribut `x` dan `y`.
- `Time` belum memvalidasi apakah jam, menit, dan detik yang diberikan masuk akal.
- Penjumlahan `Rectangle` dilakukan dengan menjumlahkan panjang dan lebar masing-masing. Ini adalah aturan yang dipilih untuk latihan, bukan aturan matematika universal.
- `Implementasi_MagicMethods.py` dan `StudiKasus_ImplementasiMagicMethods.py` saat ini berisi contoh yang sama.

## Saran Urutan Belajar

1. Pelajari `MagicMethod_init.py` untuk memahami pembuatan object dan atribut.
2. Bandingkan `MagicMethod_str.py` dengan `MagicMethod_repr.py`.
3. Coba `MagicMethod_eq.py` untuk melihat kapan dua object dianggap sama.
4. Pelajari `MagicMethod_add.py` dan `MagicMethod_len.py`.
5. Lanjutkan ke latihan `Rectangle`, studi kasus `Vector`, dan tugas `Time`.

Pertanyaan untuk latihan:

1. Berapa hasil `len(Vector(5, 12))`?
2. Apa hasil perbandingan dua `Person` yang namanya sama tetapi umurnya berbeda?
3. Apa yang terjadi jika penjumlahan `Time` melewati pukul 24?
4. Mengapa metode operasi mengembalikan object baru?
