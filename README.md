# SIMUTEH – Sistem Mutu Teh (Computer Vision, UMMI)

Repositori praktikum Computer Vision, studi kasus pemeriksaan mutu daun teh.
NIM 2330511009 · SEED 1009 · dataset sintetis (tidak disertakan di repositori).

## Struktur
```
notebook/   B1-B5 (P1-P4), P5_tepi.ipynb, P6_morfologi.ipynb
src/        praproses.py, utils_cv.py, utils_tepi.py, bercak.py
hasil/      param_praproses.json, param_bercak.json, tabel dan gambar hasil
data/       data/sintetis/ (hanya lokal, masuk .gitignore)
```

## Tag
| Tag | Isi |
|---|---|
| v0.1-praproses | Evaluasi P1-P4: praproses citra |
| v0.2-tepi | P5: gradien, operator tepi, Canny, keputusan pemakaian tepi |
| v0.3-morfologi | P6: morfologi, komponen terhubung, modul `bercak.py` |

## Ringkasan hasil P5-P6
_(isi setelah notebook dijalankan: operator tepi terbaik, parameter Canny terpilih, kombinasi k dan SE terpilih, galat persen bercak, akurasi kelas)_

## Cara memakai `analisis_daun`
```python
import sys; sys.path.append("src")
import json
from praproses import praproses
from bercak import analisis_daun
from utils_cv import baca

PARAM = json.load(open("hasil/param_praproses.json"))
hasil = analisis_daun(praproses(baca("contoh.png"), PARAM))
print(hasil["jumlah_bercak"], hasil["persen_bercak"], hasil["kelas"])
```
Keluaran: `mask_daun`, `mask_bercak`, `jumlah_bercak`, `persen_bercak`, `kelas` (Sehat / Bercak Ringan / Bercak Berat), dan `bercak` (daftar ukuran tiap bercak dalam piksel dan mm²).
Parameter dapat diubah lewat argumen kedua, contoh `analisis_daun(img, {"k": 4.0, "se_open": 5})`.

## Menjalankan ulang
```bash
pip install -r requirements.txt
```
Letakkan dataset di `data/sintetis/`, buka notebook dari folder `notebook/`, lalu Restart & Run All.