# Modul 11: Destruktor di Python

Selamat datang! Folder ini berisi contoh-contoh sederhana untuk mempelajari
**destruktor** di Python. Materi ini cocok untuk pemula yang sudah mengenal
dasar kelas dan objek.

## Apa itu destruktor?

Destruktor adalah metode khusus bernama `__del__` yang dapat dipanggil Python
saat sebuah objek dibersihkan. Metode ini sering diperkenalkan sebagai tempat
untuk merapikan sumber daya yang dipakai objek, misalnya menutup file.

Metode `__init__` berjalan saat objek dibuat, sedangkan `__del__` dapat berjalan
saat objek tidak lagi digunakan. Perlu diingat, `del nama_objek` menghapus
referensi dengan nama tersebut; itu tidak selalu berarti objek langsung
dibersihkan saat itu juga. Karena itu, jangan mengandalkan `__del__` untuk
pekerjaan yang harus dilakukan tepat pada waktu tertentu.

## Isi folder

| File | Yang dipelajari |
| --- | --- |
| `KonsepDestruktor.py` | Membuat objek dan melihat pesan dari `__init__` serta `__del__`. |
| `LatihanDestruktor.py` | Contoh sederhana objek yang menggambarkan koneksi database. |
| `DestruktorSkalaLingkup.py` | Apa yang terjadi pada objek lokal setelah fungsi selesai. |
| `DestruktorSkalaLingkup2.py` | Mengembalikan objek dari fungsi agar tetap bisa digunakan. |
| `TugasDestruktor.py` | Menulis teks ke file dan menutup file melalui `__del__`. |
| `StudiKasus.py` | Contoh lain pengelola file dengan nama metode berbahasa Inggris. |
| `output.txt` | File teks yang digunakan oleh `TugasDestruktor.py`. |
| `contoh.txt` | File teks yang digunakan oleh `StudiKasus.py`. |

## Persiapan

Pastikan Python sudah terpasang. Tidak ada paket tambahan yang perlu diinstal
untuk menjalankan contoh-contoh di folder ini.

Untuk memeriksa Python dari terminal:

```bash
python --version
```

Pada sebagian komputer, perintahnya mungkin `py --version`.

## Menjalankan contoh

Buka terminal di folder ini, lalu jalankan salah satu file. Contohnya:

```bash
python KonsepDestruktor.py
```

Atau, di Windows jika perintah `python` tidak dikenali:

```bash
py KonsepDestruktor.py
```

Coba juga file lain, misalnya `python DestruktorSkalaLingkup.py` atau
`python TugasDestruktor.py`. Contoh pengelola file menulis atau menimpa isi
file teks yang disebutkan pada tabel.

## Catatan tentang penutupan file

Contoh dalam modul menggunakan `__del__` untuk memperlihatkan konsep
destruktor. Dalam program nyata, cara yang lebih mudah diandalkan untuk
membuka dan menutup file adalah pernyataan `with`:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Ini adalah contoh data.\n")
```

Setelah blok `with` selesai, Python menutup file secara otomatis, termasuk jika
terjadi kesalahan di dalam blok.

## Urutan belajar yang disarankan

1. Mulai dari `KonsepDestruktor.py` untuk mengenal `__init__` dan `__del__`.
2. Baca `LatihanDestruktor.py` sebagai contoh sederhana penggunaan kelas.
3. Bandingkan `DestruktorSkalaLingkup.py` dengan
   `DestruktorSkalaLingkup2.py` untuk memahami objek lokal dan nilai balik
   (`return`).
4. Terakhir, pelajari `TugasDestruktor.py` dan `StudiKasus.py` untuk melihat
   contoh pengelolaan file.
