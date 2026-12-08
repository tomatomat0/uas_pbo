# SahabatLele

Aplikasi desktop simulasi dan analisis pencegahan kanibalisme bibit ikan lele
(Python + CustomTkinter, arsitektur OOP).

## Menjalankan

```bash
pip install -r requirements.txt
python main.py
```

Python 3.10 atau lebih baru. Di Linux, paket Tk perlu terpasang (`sudo apt install python3-tk`).
Hasil simulasi tersimpan otomatis di folder `data_simulasi/` (JSON, bisa diekspor ke CSV).

## Halaman

| Halaman | Isi |
|---|---|
| Dashboard | Sapaan, kolam hasil terakhir, statistik populasi, survival rate, pengenalan tiga ukuran lele |
| Kolam dan Bibit | Form konfigurasi dengan petunjuk tiap parameter, validasi, dan pratinjau kolam langsung |
| Simulasi Kolam | Kolam animasi, jumlah per kategori, pertumbuhan, status pakan, risiko kanibalisme, mulai/jeda/reset |
| Hasil Simulasi | Survival rate, ringkasan, grafik populasi harian, perbandingan awal vs akhir, log harian, ekspor CSV |
| Bandingkan Strategi | 2–3 skenario pada kondisi awal identik, tabel dan grafik perbandingan |
| Riwayat | Daftar simulasi tersimpan, detail, buka ulang di halaman Hasil, ekspor CSV |

## Struktur

```
main.py                  titik masuk
models/                  Lele, Kolam, Strategi, exceptions   (backend, tidak diubah)
engine/simulator.py      SimulatorEngine                     (backend, tidak diubah)
storage/repository.py    SimulasiRepository                  (backend, tidak diubah)
ui/
  app_gui.py             jendela utama, sidebar, navigasi, state bersama
  controller.py          adapter GUI <-> backend (validasi, sesi simulasi, penyimpanan)
  pond_view.py           kolam Canvas + animasi ikan
  sprites.py             sprite pixel art tiga kategori lele (digambar lewat kode)
  charts.py, widgets.py, theme.py
  halaman_*.py           satu berkas per halaman
```

## Cara visualisasi mengikuti data simulasi

GUI tidak menghitung apa pun sendiri. `SesiSimulasi` (di `ui/controller.py`) memanggil
`SimulatorEngine.jalankan_hari()` satu hari sekali, lalu hasilnya diterjemahkan ke tampilan:

- Jumlah ikon per kategori = jumlah ikan dari engine dibagi skala (1 ikon = k ekor, supaya
  ratusan ikan tetap terbaca). Saat engine mengurangi populasi, ikon ikut menghilang.
- Ukuran sprite mengikuti `ukuran_rata2` dari engine.
- Indikator kanibalisme muncul hanya bila `korban_kanibal > 0`. Kategori korban dibaca dari
  jumlah yang berkurang, pemangsa adalah kategori dengan ukuran terbesar.
- Animasi sortir (jaring dan bak sortir) muncul hanya bila `catatan_strategi` melaporkan
  "Sortir dijalankan".
- Animasi berhenti total saat simulasi dijeda.

## Asumsi dan keterbatasan (perlu diketahui)

Backend tidak diubah, sehingga beberapa isian form dipetakan ke apa yang backend kenal:

- **Luas kolam** menjadi `kapasitas_maks` = luas x 100 ekor/m2 (`DAYA_TAMPUNG_PER_M2` di controller).
  Angka 100 adalah asumsi aplikasi, bukan angka SNI.
- **Porsi pakan harian** (% bobot ikan) dipetakan ke `pakan_cukup` (benar/salah). Mulai 3% dianggap
  cukup (`AMBANG_PAKAN_CUKUP`). Backend belum punya model pakan bertingkat.
- **Strategi pakan dan sortir** digabung dalam satu objek strategi di backend (Tanpa Intervensi,
  Sortir Rutin, Pakan Bertahap), jadi di GUI dipilih lewat satu dropdown.
- **Jenis kolam** (Terpal/Beton/Tanah) saat ini belum memengaruhi hasil karena
  `hitung_faktor_lingkungan()` ketiganya bernilai 1.0. Jenis kolam hanya memengaruhi tampilan.
- Repository mendukung JSON dan CSV; SQLite pada proposal belum ada di backend.
- Kanibalisme di engine selalu menimpa kategori terkecil, jadi grafik kategori lain relatif datar.
