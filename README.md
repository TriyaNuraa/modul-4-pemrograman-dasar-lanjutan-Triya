# Modul 4 - Pemrograman Dasar Lanjutan

Kumpulan program latihan Python untuk mempelajari modul, package, tipe data,
modul bawaan, serta penggunaan package pihak ketiga.

## Materi dan berkas

- `ContohTipeData.py` — contoh tipe data dasar Python.
- `matematika.py`, `main.py`, dan `AliasingModul.py` — membuat, menggunakan,
  dan memberi alias pada modul buatan sendiri. `main.py` menjalankan kalkulator
  sederhana melalui terminal.
- `my_package/` dan `main_package.py` — contoh package lokal dan cara
  mengimpor modul di dalamnya.
- `ImportModul_BuiltIn.py`, `ImportModul_math.py`, `PaketModulBawaan.py`,
  `LatihanImportMath.py`, dan `LatihanImportDateTime.py` — contoh penggunaan
  modul bawaan `math` dan `datetime`.
- `InstalPaketPIP.py` dan `TestRequest.py` — contoh instalasi/penggunaan
  package `requests` dan HTTP GET.
- `expl.py` — contoh fungsi untuk menghitung akar kuadrat dengan metode
  Newton-Raphson.

Setiap berkas merupakan contoh latihan mandiri dan dapat dijalankan sesuai
materinya.

## Persiapan

Pastikan Python 3 sudah terpasang. Sebagian besar contoh hanya menggunakan
standard library. Untuk contoh yang memakai `requests`, pasang dependensinya:

```bash
python -m pip install requests
```

## Menjalankan program

Jalankan perintah dari folder proyek. Contohnya:

```bash
python main.py
python main_package.py
python ImportModul_math.py
python LatihanImportDateTime.py
```

Program latihan yang meminta masukan akan menunggu input melalui terminal.
`InstalPaketPIP.py` dan `TestRequest.py` mengakses layanan internet; hasilnya
bergantung pada ketersediaan jaringan dan layanan tujuan.
