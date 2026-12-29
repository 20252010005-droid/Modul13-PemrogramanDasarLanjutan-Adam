# Modul 13 — Variabel Kelas dan Variabel Instance

Kumpulan contoh program praktikum Python untuk mempelajari variabel kelas (sering disebut variabel statis), variabel instance, serta method yang bekerja dengan data pada class atau object.

Contoh-contoh di project ini menggunakan class sederhana seperti `Mobil`, `Pegawai`, `Buku`, `Kalkulator`, `Mahasiswa`, `Perusahaan`, dan `Karyawan`. Beberapa file menyediakan menu interaktif melalui terminal.

## Tujuan Pembelajaran

Setelah mencoba program-program ini, diharapkan Anda dapat:

- Memahami hubungan antara class sebagai cetakan dan object sebagai hasil cetakannya.
- Membedakan variabel kelas yang digunakan bersama dengan variabel instance yang dimiliki object tertentu.
- Menggunakan `self` untuk mengakses data milik object.
- Memahami `@staticmethod` dan `@classmethod` serta kapan keduanya digunakan.
- Membaca alur program yang menggunakan input, kondisi, perulangan, list, dan pencarian object.

## Daftar File

| File | Isi |
|---|---|
| `VariabelStatis.py` | Variabel kelas `jumlah_roda` dan variabel instance `merek` pada class `Mobil`. |
| `VariabelInstance.py` | Atribut instance yang berbeda untuk setiap object, termasuk atribut `warna`. |
| `AksesStaticVariable_InstanceVariable.py` | Penghitung jumlah mahasiswa bersama dan nama yang berbeda untuk setiap object mahasiswa. |
| `ImplementasiStaticVariabledanPenggunaannya.py` | Variabel kelas `pi` dan static method untuk menghitung luas serta keliling lingkaran. |
| `StudiKasus.py` | Contoh jumlah pegawai, variabel perusahaan, dan perbedaan mengubah variabel kelas dengan membuat atribut instance bernama sama. |
| `Latihan.py` | Program menu untuk menambahkan buku dan menghitung jumlah serta rata-rata harga buku. |
| `Tugas.py` | Program menu sederhana untuk mengelola karyawan dan menghitung jumlah serta total gaji perusahaan. |

## Persiapan

Yang diperlukan:

- Python 3
- Terminal atau command prompt

Program-program ini hanya menggunakan fitur bawaan Python; tidak perlu memasang paket tambahan.

Periksa instalasi Python dengan:

```bash
python --version
```

Di beberapa komputer, perintahnya mungkin `py --version`.

## Menjalankan Program

Buka terminal di folder project, lalu jalankan file yang ingin dipelajari. Contoh:

```bash
python VariabelStatis.py
```

Untuk file menu interaktif:

```bash
python Latihan.py
```

atau:

```bash
python Tugas.py
```

Ketik angka sesuai pilihan menu. Untuk keluar, pilih `3` pada `Latihan.py` atau `5` pada `Tugas.py`.

## Ringkasan Konsep

### Class, object, dan `__init__`

Class adalah cetakan untuk membuat object. Misalnya, `Mobil` merupakan class, sedangkan `mobil1 = Mobil("Toyota")` membuat sebuah object.

Method khusus `__init__` dijalankan ketika object dibuat. Parameter `self` merujuk pada object yang sedang dibuat atau digunakan. Karena itu, `self.merek = merek` menyimpan merek pada object tersebut.

### Variabel kelas dan variabel instance

Variabel yang ditulis di dalam class tetapi di luar method, seperti `jumlah_roda = 4`, adalah variabel kelas. Nilai ini dapat dibaca bersama oleh object-object dari class tersebut.

Variabel yang dibuat melalui `self`, seperti `self.merek = merek`, adalah variabel instance. Setiap object dapat memiliki nilainya sendiri.

Contoh: semua mobil dapat membaca jumlah roda yang sama, tetapi masing-masing dapat mempunyai merek dan warna yang berbeda.

Untuk memperjelas bahwa nilai yang diubah adalah nilai bersama milik class, akses dengan nama class, misalnya `Pegawai.perusahaan`. Jika menulis `pegawai1.perusahaan = "PT DEF"`, Python membuat atau mengubah atribut khusus pada `pegawai1`; object lain tetap membaca nilai class. Atribut instance tersebut menutupi variabel kelas dengan nama yang sama saat diakses melalui object.

### `self`, `@classmethod`, dan `@staticmethod`

- Method biasa menerima `self` dan biasanya membaca atau mengubah data satu object.
- Method dengan `@classmethod` menerima `cls`, yaitu class yang memanggilnya. Ini berguna untuk membaca atau memperbarui data bersama milik class.
- Method dengan `@staticmethod` tidak menerima `self` atau `cls` secara otomatis. Gunakan ketika tugas method tidak memerlukan data dari object tertentu; contohnya rumus lingkaran pada `Kalkulator`.

### Program menu dan data statistik

`input()` membaca masukan pengguna sebagai teks. `int()` dan `float()` mengubah teks menjadi bilangan bulat atau desimal. `if`/`elif` memilih tindakan berdasarkan menu, `while True` mengulang menu, dan `break` menghentikan perulangan.

Pada `Latihan.py`, jumlah buku dan total harga diperbarui setiap object `Buku` dibuat. Program menghitung rata-rata dari total harga dibagi jumlah buku. Program ini tidak menyimpan daftar object buku, sehingga judul dan penulis yang dimasukkan tidak dapat ditampilkan kembali sebagai daftar.

Pada `Tugas.py`, object `Karyawan` disimpan dalam list `daftar_karyawan`. Program dapat menampilkan semua karyawan atau mencari karyawan berdasarkan ID. Ketika gaji naik, total gaji perusahaan juga diperbarui.

## Saran Urutan Belajar

1. Jalankan `VariabelStatis.py` dan `VariabelInstance.py`; bandingkan nilai yang sama dan nilai yang berbeda antar-object.
2. Coba `AksesStaticVariable_InstanceVariable.py` untuk melihat penghitung object.
3. Pelajari `StudiKasus.py` dan amati perbedaan perubahan nilai melalui class dan melalui object.
4. Jalankan `ImplementasiStaticVariabledanPenggunaannya.py` dan cocokkan hasilnya dengan rumus lingkaran.
5. Terakhir, coba menu di `Latihan.py` dan `Tugas.py`, lalu ikuti bagaimana data diperbarui.

## Catatan

Program menu mengharapkan masukan angka yang sesuai. Masukan teks pada pilihan menu atau nilai numerik dapat menyebabkan error karena konversi dengan `int()` atau `float()` belum dilengkapi validasi.

Project ini merupakan bahan belajar praktikum. Cobalah mengubah nilai, menambah object, dan menelusuri baris program untuk memahami dampaknya.
