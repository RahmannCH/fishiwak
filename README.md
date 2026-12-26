<p align="center">
  <img src="docs/readme/readme-banner.svg" alt="Banner Fishiwak" width="100%" />
</p>

<h1 align="center">Fishiwak</h1>

<p align="center">
  <strong>Visualisasi algoritma A* untuk persoalan rute TSP.</strong><br>
  <em>Halaman web, logika Python, dan laporan dalam satu repo.</em>
</p>

<p align="center">
  <a href="https://fishiwak.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a> •
  <a href="#status-dan-batasan">Status dan Batasan</a>
</p>

## Tentang

Fishiwak adalah website algoritma yang menggabungkan halaman visualisasi, file Python untuk logika A* pada persoalan TSP, dan laporan tertulis. Nama file di root menunjukkan tiga lapis itu dengan jelas, `index.html` dan `fish_astar.html` untuk tampilan, `tsp_astar.py` dan `app.py` untuk logika, serta `LAPORAN.md` untuk penjelasan tertulisnya.

Demo publik berjalan di [fishiwak.vercel.app](https://fishiwak.vercel.app/).

## Visualisasi

![Tampilan Hero Visualisasi](docs/readme/01-hero-visualisasi.svg)

*Hero Visualisasi dari demo publik.*

![Tampilan Proses Astar](docs/readme/02-proses-astar.svg)

*Proses Astar dari demo publik.*

![Tampilan Hasil Rute](docs/readme/03-hasil-rute.svg)

*Hasil Rute dari demo publik.*

![Tampilan Mobile](docs/readme/04-mobile.svg)

*Mobile dari demo publik.*

Screenshot asli dari demo publik, diurutkan dari layar utama ke layar pendukung.

## Fitur Utama

### 1. Halaman Visualisasi

- `index.html` menjadi pintu masuk website dan `fish_astar.html` halaman visualisasi A* khusus.
- Aset pendukung visual ada di folder `assets/`.

### 2. Logika A* dan TSP di Python

- `tsp_astar.py` memuat logika pencarian rute yang menjadi inti project.
- `app.py` menjadi file aplikasi Python pendamping di root repo.

### 3. Laporan Tertulis

- `LAPORAN.md` mendokumentasikan project dalam bentuk laporan, terpisah dari README ini.

## Cara Memakai

1. Buka live demo untuk melihat visualisasinya langsung di browser.
2. Ikuti kontrol pada halaman untuk menjalankan atau mengamati proses pencarian rute.
3. Baca `LAPORAN.md` di repo untuk penjelasan tertulis dan konteks algoritmanya.
4. Untuk menjalankan bagian Python, ikuti petunjuk pada laporan dan file `app.py` di repo.

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Antarmuka | HTML | index.html dan fish_astar.html |
| Logika | Python | tsp_astar.py dan app.py |
| Dokumentasi | Markdown | LAPORAN.md |
| Deployment | Vercel | Domain fishiwak.vercel.app |

## Arsitektur

Repo memisahkan tampilan web, logika Python, dan laporan. Hubungan persis antara `app.py` dan halaman HTML, termasuk apakah halaman memanggil backend atau berjalan statis, mengikuti isi source dan laporan di repo.

## Struktur Direktori

```text
fishiwak/
├── index.html       # Pintu masuk website
├── fish_astar.html  # Halaman visualisasi A*
├── tsp_astar.py     # Logika A* untuk TSP
├── app.py           # Aplikasi Python pendamping
├── LAPORAN.md       # Laporan tertulis
├── assets/          # Aset pendukung
└── anti-slop/       # Folder pendukung repo
```

## Menjalankan Lokal

```bash
git clone https://github.com/RahmannCH/fishiwak.git
cd fishiwak
python -m http.server 8000
```

Buka `http://localhost:8000` untuk halaman webnya. Perintah menjalankan bagian Python mengikuti `LAPORAN.md` dan `app.py`, karena dependensinya belum dirinci di README ini.

## Status dan Batasan

- Status: project algoritma dengan demo publik dan laporan, dokumentasi README ini ringkasan awal.
- Detail parameter, jumlah titik, dan hasil rute tidak diklaim di sini karena harus dibaca dari source dan laporan.
- Belum ada klaim performa atau optimalitas rute pada README ini.

## Lisensi

MIT untuk kode, lihat file [LICENSE](LICENSE). Aset di folder `assets/` mengikuti hak pemilik aslinya bila bukan buatan sendiri.
