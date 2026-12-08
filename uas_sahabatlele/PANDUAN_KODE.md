# Panduan Memahami Kode SahabatLele (dari awal sampai akhir)

Panduan ini ditulis untuk dibaca **berdampingan dengan kodenya**. Urutannya sengaja
mengikuti urutan yang paling masuk akal untuk dipelajari: dari yang paling dasar
(backend) naik ke yang paling atas (tampilan). Setiap bagian menjelaskan **apa isinya**,
**kenapa dibuat begitu**, dan **jebakan kecil** yang gampang terlewat.

Total kode: backend 6 berkas (bawaan tim). GUI 14 berkas di `ui/` + `main.py` (3.093 baris).

---

## 0. Peta besar

```
          ┌─────────────────────────── TAMPILAN (ui/) ───────────────────────────┐
 pengguna │ halaman_*.py  ──memakai──►  widgets.py, charts.py, pond_view.py      │
   klik   │      │                       theme.py, sprites.py                     │
          └──────┼────────────────────────────────────────────────────────────────┘
                 ▼
          ┌──────────── PENGHUBUNG (ui/controller.py) ────────────┐
          │ validasi form → bangun objek backend → jalankan engine │
          │ → terjemahkan hasil jadi "peristiwa" untuk tampilan    │
          └──────┬────────────────────────────────────────────────┘
                 ▼
          ┌──────────── BACKEND (tidak diubah) ───────────────────┐
          │ models/  (Lele, Kolam, Strategi)                       │
          │ engine/simulator.py  (SimulatorEngine = otak hitungan) │
          │ storage/repository.py (simpan JSON, ekspor CSV)        │
          └───────────────────────────────────────────────────────┘
```

**Aturan emas arsitektur ini:** tampilan **tidak pernah menghitung simulasi**. Semua
angka lahir di `SimulatorEngine`. Tampilan hanya meminta, lalu menggambar. Inilah yang
dimaksud "memisahkan tampilan dengan logika" di permintaan dosen.

**Urutan baca yang disarankan:**
1. Backend: `exceptions` → `lele` → `kolam` → `strategi` → `simulator` → `repository`
2. `ui/controller.py` (jembatan, paling penting untuk dipahami)
3. `theme` → `sprites` → `widgets` → `charts`
4. `pond_view.py` (kolam animasi)
5. Halaman satu per satu, lalu `app_gui.py` dan `main.py`

---

## 1. Backend (kode bawaan, tidak kami ubah)

### 1.1 `models/exceptions.py`

```python
class ValueError(Exception): ...          # punya .pesan dan .field
class InputTidakValidError(ValueError): ...
```

- **Jebakan #1:** kelas ini bernama `ValueError`, sama dengan `ValueError` bawaan Python.
  Di berkas yang memakai `from models.exceptions import ValueError`, nama bawaan
  Python **tertimpa**. Itu sebabnya di GUI saya menulis
  `from models.exceptions import ValueError as GalatDomain` agar tidak tertukar.
- `.field` menyimpan **nama isian** yang bermasalah. GUI memakainya untuk tahu isian mana
  yang salah.
- `InputTidakValidError` adalah anak dari `ValueError` buatan ini. Jadi
  `except GalatDomain` menangkap **keduanya**.

### 1.2 `models/lele.py` (OOP: kelas abstrak + pewarisan + polimorfisme)

`Lele` adalah kelas abstrak (`ABC`). Data: `kategori`, `_jumlah` (privat), `ukuran_rata2`.

| Kelas | laju tumbuh (pakan cukup / terbatas) | kerentanan dimangsa |
|---|---|---|
| `LeleBongsor` | 1.0 / 0.35 cm per hari | 0.8 |
| `LeleNormal` | 0.75 / 0.25 | 0.4 |
| `LeleKuntet` | 0.35 / 0.10 | 0.9 |

- `jumlah` adalah **property** read-only. Cara mengubahnya hanya lewat `ubah_jumlah(selisih)`,
  yang menjaga jumlah tidak pernah di bawah 0 (`max(0, hasil)`). Ini contoh **enkapsulasi**.
- `tumbuh()` dan `hitung_kerentanan_kanibal()` adalah method abstrak yang diisi beda oleh
  tiap anak kelas. Itulah **polimorfisme**: engine cukup memanggil `ikan.tumbuh(...)`
  tanpa peduli jenis ikannya.
- `tumbuh()` langsung `return` kalau `_jumlah <= 0` (kategori kosong tidak tumbuh).
- Pertumbuhan dikali `max(0.1, faktor_lingkungan)` supaya faktor tidak pernah nol atau negatif.
- Ukuran **tidak dibatasi atas**. Dengan 1 cm/hari, Bongsor bisa 38 cm dalam 30 hari
  (kurang realistis, tapi itu aturan backend).

### 1.3 `models/kolam.py`

`Kolam` (abstrak) punya `jenis_kolam`, `kapasitas_maks`, `kepadatan_saat_ini`.

- `perbarui_kepadatan(total)` menghitung **kepadatan = total ÷ kapasitas_maks** (jadi
  0.6 artinya terisi 60% dari kapasitas, bukan ekor/m²).
- Setter `kepadatan_saat_ini` menolak nilai negatif.
- `hitung_faktor_lingkungan()` abstrak. **Ketiga kolam** (`Terpal`, `Beton`, `Tanah`)
  mengembalikan `1.0`. Artinya **jenis kolam belum memengaruhi hasil sama sekali**.
  Ini keterbatasan backend yang saya laporkan, bukan bug GUI.
- Nama `jenis_kolam` bawaan: `"Kolam Terpal"`, dst. (ada kata "Kolam"). Ini yang muncul di
  ringkasan JSON.

### 1.4 `models/strategi.py`

`StrategiBudidaya` (abstrak) punya dua method wajib:
- `evaluasi_kecukupan_pakan(populasi, hari_ke) -> bool`
- `terapkan_strategi(populasi, hari_ke) -> str` (mengembalikan **catatan teks**)

Tiga strategi:

1. **`StrategiTanpaIntervensi(pakan_cukup)`**: pakan tetap, tidak ada sortir.
   (Ada method `evaluasi_kecakupan_pakan`, salah ketik "kecakupan", yang hanya
   meneruskan ke versi benar. Tidak dipakai siapa pun.)
2. **`StrategiSortirRutin(interval_hari=7, ambang_selisih_ukuran=3.0, pakan_cukup=True)`**
   - Sortir hanya jika `hari_ke % interval_hari == 0` (hari 7, 14, 21, ...).
   - Jika kategori aktif < 2 → catatan "hanya tersisa satu kategori".
   - Jika selisih (terbesar − terkecil) **≥ ambang** → sortir dijalankan:
     hitung `rata2_gabungan` = rata-rata **biasa** ukuran semua kategori aktif
     (tidak dibobot jumlah ikan), lalu tiap kategori jadi
     `(ukuran_lama + rata2_gabungan) / 2`. Jadi ukuran **dirapatkan setengah jalan**, bukan
     disamakan.
   - Selain itu hanya mencatat "selisih masih di bawah ambang".
3. **`StrategiPakanBertahap(hari_transisi=10, pakan_awal_cukup=False)`**:
   sebelum hari transisi pakan mengikuti `pakan_awal_cukup`; mulai hari transisi **selalu
   cukup**.

> Catatan penting: `terapkan_strategi` Sortir **mengubah ukuran langsung** (efek samping)
> dan dipanggil **sebelum** ikan tumbuh pada hari itu.

### 1.5 `engine/simulator.py` (otak seluruh hitungan)

Konstruktor: menerima `kolam`, `populasi` (list `Lele`), `strategi`, `sensitivitas_kanibal=0.05`.
Menolak populasi kosong, total < 2, atau sensitivitas negatif. (Ada parameter
`sensivitas_kanibal`, salah ketik, sisa kompatibilitas; kami memakai yang benar.)

**`jalankan_hari(hari_ke)` adalah inti. Urutan langkahnya PENTING:**

```
1. total_sekarang → perbarui kepadatan kolam
2. faktor_lingkungan dari kolam
3. pakan_cukup   = strategi.evaluasi_kecukupan_pakan(...)
4. catatan       = strategi.terapkan_strategi(...)     ← sortir terjadi DI SINI
5. tiap ikan .tumbuh(...)                              ← lalu tumbuh
6. korban        = _hitung_kanibalisme_harian(...)     ← kanibalisme paling akhir
7. perbarui kepadatan lagi, susun log harian (dict), simpan ke riwayat_harian
```

**Rumus kanibalisme** (`_hitung_kanibalisme_harian`), baca pelan-pelan:

```
terbesar = kategori aktif ukuran tertinggi,  terkecil = ukuran terendah
selisih  = ukuran_terbesar − ukuran_terkecil
jika selisih <= 0.5 → 0 korban (tidak ada kanibalisme)

skor = (selisih / max(1, ukuran_terkecil))       ← makin timpang, makin berbahaya
     × kerentanan(terkecil)                      ← 0.9 jika Kuntet
     × max(0.5, kepadatan)                       ← kolam padat lebih rawan (minimal 0.5)
     × (1.0 jika pakan cukup, 1.8 jika lapar)    ← lapar = 1.8x
     × max(0.1, faktor_lingkungan)
     × sensitivitas_kanibal

korban = round(jumlah_terkecil × min(0.5, skor))     ← maksimal 50% per hari
jika korban == 0 tetapi skor >= 0.08 dan jumlah > 1 → korban = 1
```

Kunci pemahaman: **korban selalu diambil dari kategori TERKECIL saat itu**, bukan
selalu Kuntet. (Biasanya memang Kuntet, tapi setelah sortir urutan bisa berubah.)
Konsekuensinya, kategori lain relatif datar di grafik.

Lainnya:
- `jalankan_simulasi(total_hari)` mengosongkan riwayat lalu mengulang hari 1..N,
  **berhenti dini** jika populasi ≤ 1. (GUI tidak memakai ini; GUI memanggil
  `jalankan_hari` satu hari sekali supaya bisa dianimasikan.)
- `hitung_survival_rate()` = sisa ÷ populasi_awal × 100.
- `buat_ringkasan()` mengembalikan dict (jenis kolam, strategi, populasi awal/akhir,
  total korban, hari terjalankan, survival).

**Struktur log harian** (ini data yang dibaca GUI):

```python
{"hari", "total_populasi", "kepadatan", "pakan_cukup", "korban_kanibal",
 "survival_rate", "catatan_strategi",
 "detail_kategori": {"LeleBongsor": {"jumlah", "ukuran_rata2"}, ...}}
```

### 1.6 `storage/repository.py`

- Membuat folder `data_simulasi` jika belum ada.
- `_bersihkan_nama_berkas`: huruf/angka/`-`/`_` dipertahankan, karakter lain jadi `_`
  (spasi di "Skenario 1" jadi `Skenario_1`). Kosong → error.
- `simpan_json(nama, ringkasan, riwayat)` menulis `{dibuat_pada, ringkasan, riwayat_harian}`.
  `ringkasan` boleh berisi **kunci tambahan** (itu yang kami manfaatkan).
- `muat_json`, `daftar_simpanan` (semua `*.json`, terurut nama).
- `ekspor_csv`: menulis hanya 7 kolom (`hari ... catatan_strategi`). `extrasaction="ignore"`
  membuat **`detail_kategori` tidak ikut** ke CSV. Itu batasan backend.

---

## 2. `ui/controller.py` (jembatan GUI ↔ backend, 406 baris)

Inilah berkas yang paling perlu kamu pahami. Isinya berurutan:

### 2.1 Konstanta di bagian atas (asumsi aplikasi)

| Konstanta | Nilai | Arti |
|---|---|---|
| `DAYA_TAMPUNG_PER_M2` | 100 | luas kolam × 100 = `kapasitas_maks` |
| `AMBANG_PAKAN_CUKUP` | 3.0 | porsi pakan ≥ 3% dianggap "cukup" |
| `UKURAN_MIN/MAKS` | 1 / 20 cm | rentang ukuran awal |
| `DURASI_MAKS` | 120 | hari |

**Kenapa ada?** Backend tidak punya konsep "luas" atau "porsi pakan persen". Backend hanya
mengenal `kapasitas_maks` dan `pakan_cukup` (benar/salah). Dua konstanta ini adalah
**penerjemah** dari bahasa pengguna ke bahasa backend, tanpa mengubah backend.
Keduanya asumsi, bukan angka resmi, dan mudah diganti.

### 2.2 `KonfigurasiSimulasi` (dataclass)

Satu objek yang memegang **semua isian form**. Nilai standar: kolam Terpal 10 m²,
600 bibit, 20% Bongsor, 25% Kuntet (Normal = sisanya), ukuran 8/6/4 cm, pakan 4%,
30 hari, Sortir Rutin (tiap 7 hari, ambang 3.0), transisi hari 10, sensitivitas 0.05.

Property turunan:
- `kapasitas_maks` = `int(luas × 100)` → default 1000.
- `pakan_cukup` = `porsi >= 3.0`.
- `jumlah_per_kategori()`: Bongsor = `round(600×20/100)` = 120, Kuntet = 150,
  **Normal = total − keduanya** = 330. (Normal dibuat dari selisih agar total selalu
  pas, tidak kena error pembulatan.)

Kenapa dataclass? Karena dataclass punya `==` otomatis. Halaman Simulasi memakainya untuk
mendeteksi "apakah pengaturan sudah berubah?" (`sesi.cfg != cfg`).

### 2.3 `validasi(cfg)`

Memeriksa berurutan dan melempar `InputTidakValidError(pesan, field=...)` pada masalah
pertama. Urutannya: nama → jenis kolam → luas → bibit ≥ 2 → **bibit > kapasitas**
(pesan menyarankan luas minimal berapa) → persen negatif → **Bongsor+Kuntet > 100%** →
**minimal dua kategori berisi** → rentang ukuran → **urutan ukuran Bongsor ≥ Normal ≥ Kuntet**
→ porsi pakan → durasi → strategi → parameter strategi → sensitivitas.

Ini lapisan validasi **GUI**. Backend punya validasinya sendiri (jumlah negatif,
dll.) sebagai pagar kedua.

### 2.4 `bangun_strategi` dan `bangun_engine`

- `bangun_strategi`: memilih kelas strategi dari `cfg.strategi`.
  **Jebakan #2:** untuk "Pakan Bertahap", `pakan_awal_cukup` diisi `cfg.pakan_cukup`.
  Jadi jika porsi pakan ≥ 3% (default 4%), pakan awal sudah cukup dan strategi bertahap
  **tidak ada bedanya** dengan pakan penuh. Bertahap baru bermakna jika porsi < 3%.
  Di halaman Perbandingan, Skenario C memakai pakan "Terbatas" justru karena ini.
- `bangun_engine`: `validasi` → buat kolam dari kamus `JENIS_KOLAM` → buat **tiga objek**
  Lele (meski jumlahnya 0, itu sah) → `SimulatorEngine(...)`.

### 2.5 `HasilSimulasi` (dataclass hasil)

Membungkus: `nama`, `ringkasan`, `riwayat`, `konfigurasi`, `dibuat_pada`, `path`.
- Property `survival`, `populasi_awal/akhir`, `total_kanibal` membaca dari `ringkasan`.
- `jumlah_awal_kategori()`: ambil dari `ringkasan["jumlah_awal_kategori"]`; jika tidak ada
  (file lama), hitung dari konfigurasi.
- `jumlah_akhir_kategori()`: dari log hari terakhir.
- `deret_populasi()`: menyusun data grafik, **menambahkan titik hari 0** (jumlah awal) di depan.
- `dari_payload()`: membaca dict JSON dari repository menjadi objek ini.

### 2.6 `PeristiwaHari` dan `tingkat_risiko`

`PeristiwaHari` = **satu hari simulasi yang sudah diterjemahkan** untuk tampilan: hari, log
mentah, jumlah & ukuran per kategori, `korban`, `kategori_korban`, `kategori_pemangsa`,
`sortir` (bool), `pakan_cukup`.

`tingkat_risiko(skor)`: skor < 0.03 "Rendah"; < 0.08 "Sedang"; selain itu "Tinggi".
Angka **0.08** dipilih karena itulah ambang engine memaksa minimal 1 korban. Nilai meter =
`min(1, skor/0.15)`.

### 2.7 `SesiSimulasi` (kelas terpenting)

Satu "permainan" simulasi. Konstruktor: menyalin `cfg` (`replace(cfg)`), membangun engine,
mencatat `jumlah_awal` dan `ukuran_awal`.

- `selesai`: `hari >= durasi` **atau** total populasi ≤ 1.
- `risiko_sekarang()`: **menyalin rumus kanibalisme** dari engine, tanpa mengubah
  state, untuk menampilkan indikator risiko. Ini **perkiraan** hari berikutnya: engine
  menghitung setelah sortir dan pertumbuhan, sedangkan indikator memakai ukuran
  sebelum keduanya.
- **`langkah()`** (jantung hubungan GUI-engine):
  1. potret jumlah & ukuran **sebelum** hari berjalan
  2. `hari += 1`, panggil `engine.jalankan_hari(hari)` ← **satu-satunya tempat hitungan terjadi**
  3. potret **sesudah**
  4. **kategori korban** = kategori yang jumlahnya paling banyak berkurang
  5. **pemangsa** = kategori ukuran terbesar (dari data sebelum hari berjalan)
  6. **sortir?** = `catatan_strategi.startswith("Sortir dijalankan")`
  7. kembalikan `PeristiwaHari`

  **Jebakan #3:** poin 6 membaca **teks catatan**. Kalau backend mengubah kalimatnya,
  animasi sortir diam-diam berhenti muncul. Backend tidak punya penanda sortir
  yang lebih rapi.
- `hasil()`: mengambil `buat_ringkasan()` lalu **menambahkan** kunci kami
  (`nama_skenario`, `strategi_ringkas`, `jumlah_awal_kategori`, `ukuran_awal_kategori`,
  `konfigurasi`, dst.). Aman karena `simpan_json` menerima dict apa saja.

### 2.8 `PenyimpananHasil`

Pembungkus `SimulasiRepository`.
- `simpan`: nama berkas = `YYYYMMDD-HHMMSS_<nama skenario>`.
- `daftar`: memuat semua JSON, **melewati berkas rusak** (`except (OSError, ValueError, KeyError)`;
  di sini `ValueError` adalah yang bawaan Python karena berkas ini tidak mengimpor yang
  buatan), lalu urut terbaru dulu.
- `ekspor_csv`: meneruskan ke repository.

---

## 3. Fondasi tampilan

### 3.1 `ui/theme.py` (design system)

- **Palet**: `CREAM` latar, `PANEL` kartu, `SAGE*` hijau sage, `WATER*` biru kehijauan,
  `BROWN*` cokelat muda, `AMBER/DANGER` aksen (dipakai seperlunya).
- **Warna kategori** (`WARNA_KATEGORI`): Bongsor cokelat arang, Normal khaki, Kuntet emas
  pucat. Dipakai di **tiga tempat sekaligus** (sprite, chip, grafik) supaya konsisten.
- `font()` dan `font_mono()`: memilih font pertama yang **tersedia** dari daftar
  (Segoe UI → ... → DejaVu Sans). **Harus dipanggil setelah jendela Tk dibuat** karena
  membaca daftar font sistem; karena itu bentuknya fungsi, bukan konstanta.
- `gelapkan()`, `terangkan()`: membuat turunan warna (dipakai sprite untuk garis tepi, perut).

### 3.2 `ui/sprites.py` (ikan pixel art tanpa file gambar)

Ikan **digambar lewat kode** pada grid piksel, lalu diperbesar dengan `NEAREST` (agar tetap
tajam/kotak).

- `BENTUK`: ukuran tiap kategori (panjang × tinggi sel): Bongsor 30×11, Normal 21×9,
  Kuntet 12×8, plus panjang ekor dan sungut. Lebar total grid = ekor + panjang + sungut + 2
  → **43, 31, 19 sel**. Inilah yang membuat tiga ikan terlihat berbeda ukuran.)
- `_profil(t)`: bentuk badan dari ekor (t=0) ke moncong (t=1): ramping di ekor, membesar,
  lalu **kepala pipih lebar** khas lele.
- `buat_dasar(kategori, frame)` (di-cache `lru_cache`), digambar berurutan:
  badan → perut lebih terang (30% bawah) → sirip punggung → **sirip ekor** → sungut →
  garis tepi → mata (Kuntet dan Bongsor bermata 2×2, Normal 1 piksel).
  `frame` 0/1 menggeser ekor naik/turun, itulah animasi mengibas.
- `ambil_gambar(kategori, frame, hadap_kanan, lebar_px)`: memperbesar, dan membalik
  horizontal jika ikan menghadap kiri (di-cache juga).
- `lebar_dasar(kategori, sel_px)`: lebar grid × ukuran satu sel.

### 3.3 `ui/widgets.py` (komponen bersama)

Fungsi pembuat: `kartu`, `label`, `petunjuk` (teks abu kecil), `tombol` (3 gaya:
utama/sekunder/cokelat), `entry`, `dropdown`, `segmen`, `slider`, `chip`,
`judul_kartu`. Tujuannya satu: **semua widget seragam**, tidak ada yang mengatur warna
sendiri-sendiri.

Kelas:
- `KartuStat`: kartu angka (judul, nilai besar, sub). Method `set(nilai, sub)`.
- `GaugeSurvival`: cincin persentase di `Canvas`. Busur dimulai dari atas (`start=90`),
  panjang `-3.6 × persen` derajat (100% = 360°). Warna: ≥85 hijau, ≥70 amber, selain itu merah.
- `MeterRisiko`: tiga segmen (hijau/amber/merah) + segitiga penunjuk.
- `Tabel`: pembungkus `ttk.Treeview` dengan gaya tema, mendukung **tag** warna baris
  (korban = merah, sortir = cokelat, terbaik = hijau muda).
- `Notifikasi`: pesan pojok kanan bawah, hilang sendiri (`after`). Jenis: info/sukses/
  peringatan/galat.
- `kotak_galat`: kotak merah di dalam form.
- `ikon_ikan` / `label_ikan`: sprite sebagai gambar CustomTkinter, di-cache.

> **Jebakan #4 (paling sering bikin layout aneh):** `CTkFrame` yang kosong atau tanpa
> tinggi eksplisit meminta ukuran bawaan **200 px**. Karena itu ada banyak
> `CTkFrame(..., width=1, height=1)` di kode: itu bukan salah ketik, tapi cara agar frame
> penanda/penutup tidak melebar jadi 200 px. Dulu kartu statistik jadi setinggi 215 px
> karena garis warna kecil di sisinya lupa diberi `height=1`.

### 3.4 `ui/charts.py` (Matplotlib di dalam Tkinter)

- `buat_kanvas()` membuat `Figure` + `FigureCanvasTkAgg`, dan memasang event `<Configure>`
  agar tata letak dihitung ulang tiap ukuran berubah (kalau tidak, legenda terpotong).
- `gambar_populasi_harian`: tiga garis kategori; ada logika kecil agar **label angka di
  ujung kanan tidak bertumpuk**. Parameter `kompak=True` memindah legenda ke bawah
  (dipakai di Riwayat yang sempit).
- `gambar_awal_akhir`: batang berpasangan awal vs akhir per kategori.
- `gambar_batang`: batang tunggal (Perbandingan). `gambar_garis_skenario`: garis total
  populasi tiap skenario.

---

## 4. `ui/pond_view.py` (kolam animasi, 469 baris)

`PondView` adalah `tk.Canvas`. **Prinsip: animasi adalah cermin data**, bukan hiasan.

### 4.1 Konsep kunci

- **1 ikon = k ekor.** `k = ceil(total / maks_ikon)` dengan `maks_ikon = 26`. Untuk 600 ikan,
  k = 24. Tanpa ini, 5.000 ikan akan menggambar 5.000 sprite dan kolam tak terbaca.
  Jumlah ikon per kategori = `max(1, round(jumlah / k))` (minimal 1 jika masih ada ikan).
  Efeknya: ikon bisa berkurang di hari yang tidak terduga karena pembulatan
  (mis. 130 → 126 ekor tetap 5 ikon, tapi 118 bisa jadi 5 sedangkan 150 jadi 6).
- **Ukuran sprite** = ukuran awal (relatif terhadap acuan 8/6/4 cm, dibatasi 0.75–1.35)
  × pertumbuhan (menjenuh sampai ±1.5×). Dijenuhkan agar ikan tetap muat di kolam walau
  engine membuat ukuran tumbuh tanpa batas. Angka cm sebenarnya ada di panel samping.

### 4.2 Siklus hidup

| Method | Fungsi |
|---|---|
| `mulai_sesi(jumlah, ukuran, ukuran_awal)` | kosongkan kolam, hitung k, isi ikan |
| `sinkron(jumlah, ukuran)` | samakan ikon dengan data (tambah/kurangi/ubah ukuran target) |
| `terapkan_peristiwa(ev, durasi_tick)` | tampilkan satu hari: kanibalisme + sortir + sinkron |
| `start()` / `stop()` | jalankan/hentikan loop animasi |
| `set_hud`, `set_kecepatan`, `atur_kolam` | teks "HARI x/N", kecepatan renang, jenis bingkai |

**Jebakan #5:** atribut internal dulu bernama `_w` dan `_h`, ternyata **bentrok dengan atribut
internal Tkinter** (`_w` = nama path widget). Karena itu diganti `_lw`/`_lh`.
Pelajarannya: jangan menamai atribut widget Tk dengan `_w`, `_h`, `_name`, dll. Untuk alasan
serupa, di jendela utama atribut data bernama `data`, bukan `state` (CTk punya method `state()`).

### 4.3 Loop animasi (`_tick`, ±30 fps)

Memakai `self.after(33, self._tick)`. **Aman** karena tidak memblokir GUI (satu langkah kecil
lalu menyerahkan kendali). Tiap tick: gerakkan ikan → geser gelombang → gambar efek → jadwalkan lagi.
`stop()` membatalkan jadwal (`after_cancel`) → **animasi benar-benar membeku saat jeda**
(sudah diuji: posisi ikan tidak berubah saat dijeda).

Gerak tiap ikan (`_gerak_ikan`): maju dengan `vx`, naik-turun dengan `sin(fase)`, memantul
di tepi air, kadang berbalik acak (peluang 0.4% per tick). Frame ekor berganti dari `fase`.
Kecepatan dasar: Bongsor 0.7, Normal 0.95, Kuntet 1.3 (kecil = lincah). Ukuran tampil
mengejar target dengan `g += (target − g) × 0.07` supaya tumbuh **mulus**.

### 4.4 Efek kanibalisme

Dipicu **hanya jika `ev.korban > 0`**. Langkahnya:
1. Pilih ikon korban dari kategori korban (maks 3 yang disorot agar tidak ramai).
2. Ikon yang memang harus hilang ditandai "mati" dan **menyusut** (`mati_mulai` ditunda
   setengah durasi supaya garis/tanda terlihat dulu).
3. Cari ikon pemangsa terdekat dari kategori pemangsa.
4. Tiap tick efek menggambar: **garis putus-putus merah** pemangsa→korban, **lingkaran
   berdenyut**, kotak merah **"!"**, dan teks melayang **"-N ekor"**.

Ada dua kasus halus: jika korban hari itu kecil (mis. 2 ekor) tetapi 1 ikon = 24 ekor,
ikon belum tentu hilang, tapi indikator tetap tampil, dan angka sebenarnya ada di teks.

### 4.5 Efek sortir

Dipicu jika `ev.sortir`. Setiap ikan menyimpan posisi asalnya, lalu selama durasi efek:
- fase 0–35%: jaring menyapu kolam, ikan **bergerak ke bak sortir** (interpolasi halus
  `_halus` = smoothstep)
- 35–65%: tertahan di bak
- 65–100%: kembali ke posisi asal

Gerak normal dijeda selama sortir. Bak digambar **di bawah** ikan (dulu menutupi ikan
sehingga terlihat "hilang"; diperbaiki dengan mengatur urutan layer `tag_raise/tag_lower`).
Ukuran yang "dirapatkan" tampak karena `sinkron` memberi target ukuran baru dari engine.

### 4.6 Latar

`_gambar_latar` menggambar rumput, bingkai (warna beda per jenis: Terpal biru tua,
Beton abu, Tanah cokelat), air dengan pita datar (tanpa gradient), kerikil, tanaman, daun
teratai. Memakai `random.Random(3)` yang seed-nya tetap, jadi pemandangan **tidak berubah-ubah**
tiap digambar ulang. 9 "gelombang" kecil bergeser pelan. `_gambar_hud` menggambar kotak
"HARI x/N" dan legenda "1 ikon = k ekor". Saat ukuran jendela berubah, posisi ikan
diskalakan proporsional.

---

## 5. Halaman satu per satu

Semua halaman turunan `Halaman` (`ui/halaman.py`): judul + isi yang bisa digulir
(`gulir=True`) atau tidak (Simulasi). Tiap halaman punya `on_show()` dan `on_hide()` yang
dipanggil `AplikasiGUI.tampilkan` saat halaman dibuka/ditinggalkan. Halaman beranimasi
memakainya untuk `start()/stop()` animasi sehingga **animasi tidak berjalan di halaman
yang tidak terlihat** (hemat CPU).

### 5.1 `halaman_dashboard.py`
Isi: kolam hero, kartu "Siap mencoba?", kartu "Simulasi terakhir", lima `KartuStat`,
tiga kartu "Kenali ukuran lele".

`perbarui()` memilih sumber tampilan dengan **prioritas**:
1. `app.data.hasil_terakhir` (simulasi yang baru selesai di sesi ini)
2. kalau kosong, simulasi tersimpan **terbaru** di disk (`simulasi_tersimpan_terbaru`, dimuat
   sekali lalu di-cache)
3. kalau tetap kosong: kolam dari **konfigurasi saat ini** + kartu bertulis "Belum ada simulasi".
   Ini **bukan data palsu**: itu populasi awal dari pengaturan nyata dan diberi keterangan jelas.

Tombol "Mulai Simulasi" → `app.mulai_simulasi()`.

### 5.2 `halaman_konfigurasi.py` (form + pratinjau)

- Semua isian disimpan di kamus `self.v` berisi `StringVar/DoubleVar`.
- **Alur "ketik → pratinjau"**: tiap variabel dipasangi `trace_add("write", ...)` →
  `_jadwalkan()` (debounce 120 ms, supaya tidak menghitung ulang tiap ketukan) →
  `_pratinjau()`.
- `_pratinjau()`: update label slider/chip → `_baca()` (ubah teks form jadi
  `KonfigurasiSimulasi`; koma desimal "2,5" diubah ke titik) → `validasi()`:
  - **gagal** → tampil kotak merah + status "Ada isian yang perlu diperbaiki"; kolam tidak berubah
  - **lolos** → kotak merah hilang, **`app.data.cfg = cfg`** (konfigurasi terakhir yang
    valid), pratinjau kolam diperbarui.
- Konsekuensi penting: `app.data.cfg` **selalu konfigurasi valid terakhir**. Isian setengah
  jadi tidak pernah bocor ke halaman lain.
- `_perbarui_kolam`: kalau nilai k tidak berubah, memakai `sinkron` (ikan ditambah/
  dikurangi, tidak mengacak ulang); kalau berubah, `mulai_sesi`. Supaya menggeser slider
  tidak membuat semua ikan melompat.
- Flag `_membangun` mencegah trace berjalan saat form baru diisi nilai awal.
- `on_show`: kalau `app.data.cfg` beda dari isi form, form diisi ulang dari `cfg`.
- "Mulai Simulasi" → `_mulai`: baca + validasi; jika gagal → kotak merah **dan** notifikasi;
  jika lolos → `app.mulai_simulasi()`.
- Slider: Bongsor/Kuntet 0–80%, pakan 0.5–8.0% (langkah 0.1), kerawanan 0.02–0.12
  (label Rendah <0.045, Sedang <0.085, selain itu Tinggi; default 0.05 = "Sedang").
- Parameter strategi tampil **dinamis** (`_info_strategi`): Sortir Rutin menampilkan
  interval+ambang, Pakan Bertahap menampilkan hari transisi.

### 5.3 `halaman_simulasi.py` (halaman terpenting)

Dua kolom: kiri kolam + catatan kejadian, kanan panel (kendali, populasi, kondisi).
Konstanta: kecepatan `1x/2x/4x` = **1500/750/350 ms per hari**; kecepatan renang
`1.0/1.5/2.2`.

**Status halaman:** `self.sesi` (objek `SesiSimulasi` atau `None`) dan `self.berjalan` (bool).

Alur tombol:
- **`_klik_main`** (satu tombol, tiga peran): berjalan → jeda; sudah selesai → reset;
  selain itu → mulai/lanjut.
- **`_jalankan`**: `berjalan=True`, `kolam.start()`, jadwalkan `_langkah` setelah 250 ms.
- **`_langkah`** (dipanggil berulang lewat `after`):
  1. `ev = sesi.langkah()` ← engine berhitung
  2. `kolam.terapkan_peristiwa(ev, durasi_tick = interval×0.8/33)` ← animasi selesai
     sebelum hari berikutnya
  3. `_perbarui_panel(ev)` dan `_tulis_catatan(ev)`
  4. selesai? → `_selesai()`, kalau tidak jadwalkan hari berikutnya
- **`_jeda`**: batalkan jadwal **dan** `kolam.stop()`.
- **`_selesai`**: ambil `sesi.hasil()` → simpan ke `app.data.hasil_terakhir` → simpan ke
  disk (`penyimpanan.simpan`) → notifikasi → tombol "Lihat Hasil" muncul. Jika gagal simpan
  (`OSError`), notifikasi peringatan, simulasi tetap dianggap selesai.
- **`reset`** membangun sesi baru dari `app.data.cfg`.
- **`mulai_otomatis`**: dipanggil dari Dashboard/Konfigurasi; membuat sesi baru bila perlu
  lalu langsung jalan.
- **`on_hide`**: bila sedang berjalan, **otomatis dijeda** saat kamu pindah halaman.
- **`on_show`**: bila belum ada sesi (atau masih hari 0 dan pengaturan berubah) → buat sesi baru;
  bila sedang berjalan dan pengaturan berubah → tampil peringatan "tekan Reset".
- **`_buat_sesi`**: jika `SesiSimulasi(...)` gagal validasi → notifikasi galat dan otomatis
  pindah ke halaman Konfigurasi.

`_perbarui_panel`: mengisi hari, progres, jumlah dan ukuran tiap kategori ("Rata-rata 9.0 cm
(+1.0)"), total dan persen bertahan, chip pakan, kepadatan, dan **meter risiko**.
Setelah simulasi selesai, risiko ditulis "Simulasi selesai" (tidak relevan lagi).

Catatan kejadian: kotak teks read-only; baris merah jika ada yang dimangsa, cokelat jika sortir.

### 5.4 `halaman_hasil.py`
`tampilkan(h)` mengisi seluruh halaman dari satu `HasilSimulasi`: gauge, tiga kartu angka,
**ringkasan bahasa awam** (`ringkasan_bahasa_awam`: menyebut kategori yang paling banyak
berkurang dan hari kejadian terbanyak), dua grafik, tabel log. Label gauge:
≥85% "Sangat baik", ≥70% "Cukup", selain itu "Perlu diperbaiki" (batas ini pilihan kami).

Halaman punya dua keadaan: **kosong** (belum ada hasil, ada tombol mulai) dan **terisi**.
Ekspor CSV: `ekspor_csv` ke folder data, lalu dialog "Simpan sebagai" untuk menyalin ke
lokasi pilihan pengguna. (Ingat: CSV hanya berisi 7 kolom dari backend.)

### 5.5 `halaman_perbandingan.py`
- `_KartuSkenario` (A, B, C): strategi, pakan (Cukup/Terbatas), dan parameter. Skenario C
  punya saklar "Ikut" (A dan B selalu ikut).
- `bangun_cfg(dasar)`: **menyalin konfigurasi dasar** dengan `replace(...)` lalu mengganti
  strategi dan pakan. Inilah jaminan **kondisi awal identik** untuk semua skenario.
  `porsi_untuk` mengubah "Cukup/Terbatas" jadi angka porsi (cukup ≥3, terbatas ≤1.8).
- `_jalankan`: tiap skenario → `SesiSimulasi(cfg).jalankan_semua()` (tanpa animasi, instan)
  → `hasil()`.
- "Terbaik" = survival tertinggi (seri dipecah populasi akhir). Jika survival sama persis,
  teks bilang "imbang". Baris terbaik di tabel diberi warna hijau muda.
- "Simpan ke Riwayat" menyimpan semua skenario (tidak otomatis, beda dengan Simulasi).

### 5.6 `halaman_riwayat.py`
`muat()` membaca semua JSON → tabel. Klik baris → `_pilih` mengisi panel detail + grafik
kompak. "Buka Hasil" mengirim objek ke halaman Hasil. Tidak ada tombol hapus (repository
tidak punya method hapus).

---

## 6. `ui/app_gui.py` dan `main.py`

### `AppState` (data bersama antarhalaman)
`penyimpanan`, `cfg` (konfigurasi valid terakhir), `hasil_terakhir`, plus cache simulasi
tersimpan terbaru. Disimpan di **`app.data`** (bukan `app.state`, lihat jebakan #5).

### `AplikasiGUI` (jendela utama)
- Membuat sidebar (logo sprite + 6 tombol menu), area isi, dan **semua halaman sekaligus**
  ditumpuk di sel grid yang sama (`row=0, column=0`).
- **`tampilkan(kunci, data=None)`**: memanggil `on_hide()` halaman lama → (jika ke
  Hasil dan ada data, isi dulu) → `tkraise()` halaman baru (mengangkatnya ke depan) →
  perbarui warna tombol menu aktif → `on_show()`. Inilah mekanisme "navigasi antarhalaman".
- `mulai_simulasi()`: pindah ke Simulasi, lalu `mulai_otomatis()`.
- `_tutup`: semua halaman `on_hide()` (hentikan animasi) lalu `destroy()`.

### `main.py`
Menambahkan folder proyek ke `sys.path` (agar `import models/engine/ui` jalan dari folder
mana pun), menentukan folder `data_simulasi` **absolut** di sebelah `main.py`, membuat
`AplikasiGUI`, lalu `mainloop()`. Di akhir ada `if __name__ == "__main__"`.

---

## 7. Menelusuri satu hari simulasi dengan angka nyata

Pengaturan standar: Bongsor 120 ekor @8 cm, Normal 330 @6 cm, Kuntet 150 @4 cm,
kolam 1000 kapasitas, pakan 4% (cukup), Sortir tiap 7 hari, sensitivitas 0.05.

**Hari 1** (klik "Mulai" → `_langkah` → `SesiSimulasi.langkah` → `engine.jalankan_hari(1)`):
1. Kepadatan = 600/1000 = **0.6**. Pakan cukup (4% ≥ 3%).
2. Strategi sortir: 1 bukan kelipatan 7 → "Pemantauan rutin".
3. Tumbuh: Bongsor 9.00, Normal 6.75, Kuntet 4.35.
4. Kanibalisme: selisih = 9.00 − 4.35 = **4.65**.
   `skor = (4.65/4.35) × 0.9 × 0.6 × 1.0 × 1.0 × 0.05 = 0.0289`
   `korban = round(150 × 0.0289) = round(4.33) = 4` → Kuntet jadi **146**, total **596**.
   (Persis seperti yang tampil di tabel log.)
5. GUI: ikon Kuntet hilang jika k=24 membuat pembulatan berubah, garis merah "!"
   dan "-4 ekor" muncul, catatan merah "Hari 1: 4 ekor Lele Kuntet dimangsa."

**Hari 7** (jadwal sortir):
1. Sebelum hari 7 ukuran: Bongsor 14.0, Normal 10.5, Kuntet 6.1. Selisih **7.9 ≥ 3.0**.
2. Sortir: rata-rata gabungan = (14 + 10.5 + 6.1)/3 = 10.2.
   Ukuran baru: Bongsor (14+10.2)/2 = **12.1**, Normal **10.35**, Kuntet **8.15**.
   Catatan: "Sortir dijalankan (selisih awal 7.90 > ambang 3.00)."
3. Lalu tumbuh (+1.0/+0.75/+0.35) → 13.1 / 11.1 / 8.5, selisih turun jadi ≈ 4.6.
4. Korban hari itu **2** (bukan 4) karena selisih relatif kecil (ukuran Kuntet lebih besar,
   pembagi lebih besar). Inilah **bukti sortir bekerja** dan bisa kamu lihat di grafik:
   penurunan Kuntet melambat setelah hari 7.
5. GUI: efek sortir (jaring, ikan ke bak sortir, banner) **dan** efek kanibalisme.

---

## 8. Hal rawan dan keterbatasan (jujur apa adanya)

1. **Jenis kolam tidak memengaruhi hasil** (faktor lingkungan semua 1.0). Hanya warna bingkai.
2. **Pakan hanya biner** di backend. Porsi persen kami → cukup/tidak dengan ambang 3%.
3. **Pakan Bertahap + porsi ≥ 3%** = sama dengan pakan penuh (jebakan #2).
4. **Indikator risiko = perkiraan**, bukan angka pasti engine (jebakan di 2.7).
5. **Deteksi sortir membaca teks catatan** (jebakan #3).
6. **CSV tanpa rincian kategori** (batas `ekspor_csv`).
7. **Ukuran ikan tumbuh tanpa batas** di backend; sprite dijenuhkan, angka cm apa adanya.
8. **Pemangsa** dipilih dari ukuran sebelum hari berjalan; engine memakai ukuran setelah
   tumbuh. Hampir selalu kategori yang sama, tetapi bisa berbeda tipis di hari sortir.
9. **Ikon ≠ ekor**: 1 ikon = k ekor; ikon bisa tampak naik-turun tipis karena pembulatan.
10. **Tidak ada SQLite** dan tidak ada hapus riwayat (repository belum mendukung).
11. Typo bawaan di backend (`evaluasi_kecakupan_pakan`, `sensivitas_kanibal`) tidak mengganggu.

---

## 9. Latihan untuk benar-benar paham

Coba satu per satu, lihat apa yang berubah:

1. Di `controller.py` ubah `DAYA_TAMPUNG_PER_M2` ke 50 → bibit 600 di 10 m² kini ditolak.
2. Di `halaman_simulasi.py` ubah `INTERVAL_HARI_MS` → simulasi jadi lebih cepat/lambat.
3. Di `sprites.py` ubah `BENTUK["LeleKuntet"]` jadi `panjang=16` → Kuntet makin panjang.
   (Hapus cache dengan menjalankan ulang program.)
4. Di `pond_view.py` ubah `maks_ikon` (26) → lebih banyak/sedikit ikon per kolam.
5. Jalankan Perbandingan dengan Skenario A pakan "Terbatas" dan lihat survival turun.
6. Buka satu berkas JSON di `data_simulasi/` dan cocokkan isinya dengan bagian 1.5 dan 2.7.
7. Tambahkan `print(ev)` di awal `_perbarui_panel` untuk melihat `PeristiwaHari` mentah tiap hari.

---

## 10. Hasil audit kebersihan kode

Pertanyaan: *apakah ke-14 berkas di `ui/` semuanya berguna?* Dicek dengan `pyflakes`,
`vulture`, dan pencarian manual nama yang didefinisikan tetapi tidak pernah dibaca.

**Semua 14 berkas dipakai dan punya peran sendiri.** Berkas terkecil pun bukan duplikat:
`halaman.py` (31 baris) adalah kelas dasar yang dipakai enam halaman; `theme.py` adalah
satu-satunya tempat warna dan font.

**Yang ditemukan dan sudah dibersihkan** (semuanya sisa proses pengerjaan, bukan fitur):

| Jenis | Yang dihapus |
|---|---|
| Import tak terpakai (11) | `Path`, `sprites` (app_gui); `field` (controller, pond_view); `label_pakan`, `label_sortir`, `chip` (dashboard); `chip`, `petunjuk` (perbandingan); `ctl` (simulasi); `Image` (widgets) |
| Parameter tak terpakai | `otomatis` di `mulai_simulasi`; `tandai_korban` di `sinkron` |
| Method tak terpakai | `PondView.ada_efek` |
| Field tak terpakai | `BentukIkan.skala_dasar`; `PeristiwaHari.risiko` (dihitung tiap hari tetapi tidak pernah dibaca) |
| Daftar yang ditulis tapi tak dibaca | `SesiSimulasi.peristiwa` |
| Kunci ringkasan redundan | `luas_m2`, `durasi_diminta` (sudah ada di `konfigurasi`) |
| Konstanta/varian tak terpakai | `theme.OK`; gaya tombol `"bahaya"` |
| Penugasan mubazir | `tingkat, nilai = "Rendah", 0.0` di panel risiko |

**Yang sengaja dibiarkan:**
- `lambda *a` di `halaman_konfigurasi.py`: dilaporkan alat sebagai "tak terpakai", tetapi
  `trace_add` Tkinter memang mewajibkan tanda tangan itu.
- Loop sirip punggung di `sprites.py` (`range(1, 2 + (1 if k in (1,) else 0) + 1)`) terlihat
  berbelit tetapi menghasilkan bentuk sirip yang dipakai; menyederhanakannya berisiko
  mengubah gambar.
- Beberapa konstanta warna (`SAND`, `WATER_LIGHT`, dst.) hanya dipakai di satu tempat. Itu
  wajar untuk design system.

**Validasi setelah pembersihan:**
- Hasil `SesiSimulasi` dibandingkan dengan `SimulatorEngine` langsung pada 18 kombinasi
  (3 jenis kolam × 3 strategi × 2 porsi pakan): **18/18 identik**, termasuk riwayat harian penuh.
- Uji alur GUI: validasi input, sinkron jumlah ikon dengan data engine, jeda membekukan
  animasi, simpan & muat riwayat, reset, dan kasus ekstrem (2 bibit, 5.000 bibit): lolos, 0 error.
