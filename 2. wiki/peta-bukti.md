# Peta Bukti

> Diisi lewat grill-me (titik wawancara 2), berdasarkan `project-context.md`.
> Claude hanya meng-ingest sumber berstatus `masuk`.

## Slot bukti

| Bab | RQ | Klaim yang harus dibuktikan | Jenis bukti yang dibutuhkan | Sumber kandidat | Status slot |
|---|---|---|---|---|---|

Status slot: `kosong` | `terisi` | `lemah`

## Status sumber

| Berkas raw | Slot yang dilayani | Status | Alasan |
|---|---|---|---|

Status sumber: `masuk` | `keluar` | `ragu`

## Jenis bukti per bab

Kolom "Jenis bukti yang dibutuhkan" di tabel slot diambil dari sini. Pakai kolom yang sesuai dengan Pendekatan di poin 8 `project-context.md`. Riset campuran memakai kedua kolom.

| Bab | Kuantitatif | Kualitatif |
|---|---|---|
| 1 | Data atau bukti bahwa masalah nyata; sintesis gap dari `sintesis-3w.md`; strategi pencarian yang tercatat; perbandingan dengan studi terdekat untuk novelty | Sama dengan kuantitatif |
| 2 | Grand theory dari karya primer; definisi setiap variabel; per hipotesis: mekanisme teori dan temuan terdahulu beserta arah efeknya, termasuk temuan yang bertentangan | Lensa teori atau konsep peka (*sensitizing concepts*); per proposisi atau fokus: studi terdahulu dan konteks kasus, termasuk temuan yang bertentangan |
| 3 | Definisi operasional setiap variabel dan studi yang memakai ukuran yang sama; kartu data (`type: data`); justifikasi desain, model, dan uji asumsi; alternatif yang ditolak | Alasan pemilihan kasus atau informan; teknik pengumpulan dan analisis data; teknik keabsahan data; prosedur anonimisasi dan persetujuan informan |
| 4 | Hasil beku di `1. raw/hasil/`; per hipotesis: halaman hasil (`type: fakta`) dan halaman pembahasan (`type: interpretasi`) yang membandingkan hasil dengan temuan Bab 2 | Transkrip anonim di `1. raw/transkrip/`; per tema: halaman `type: tema` dengan kutipan dari beberapa informan, kasus menyimpang, dan perbandingan dengan Bab 2 |
| 5 | Halaman hasil dan pembahasan Bab 4. Tidak ada berkas `1. raw/` baru. | Halaman tema dan pembahasan Bab 4. Tidak ada berkas `1. raw/` baru. |

## Ambang kecukupan bukti

Diisi peneliti bersama pembimbing, bukan oleh Claude. Bila pengajar sudah menulis nilai awal, pakai nilai itu kecuali pembimbing menyepakati nilai lain. Slot yang belum memenuhi ambang berstatus `lemah`.

| Ukuran | Ambang | Alasan |
|---|---|---|
| Sumber minimal per slot | | |
| Studi terdahulu minimal per hipotesis atau proposisi | | |
| Informan atau sumber data minimal per tema (kualitatif) | | |
| Jenis sumber yang diterima | | |

### Petunjuk mengisi ambang

**Sumber minimal per slot**
- Bedakan klaim inti dan klaim pendukung. Klaim inti dipakai di problem statement, research gap, dan hipotesis. Klaim pendukung berisi definisi dan konteks. Klaim inti butuh ambang lebih tinggi.
- Lihat 2–3 paper terdekat di `1. raw/`. Hitung berapa sumber yang mereka kutip untuk klaim sejenis. Pakai angka terendah sebagai batas bawah.
- Uji satu sumber hilang: bila satu sumber ternyata salah atau ditarik, apakah klaim masih berdiri? Bila tidak, slot itu butuh sumber tambahan.

**Studi terdahulu minimal per hipotesis atau proposisi**
- Buka `kandidat-paper.md`. Hitung studi yang meneliti hubungan yang sama.
- Bila studinya sedikit, karena topiknya baru, ambang boleh rendah. Tulis kelangkaan itu sebagai bagian dari research gap.
- Bila studinya banyak, ambang harus lebih tinggi. Wajib ada minimal satu temuan yang tidak searah, bila literatur memuatnya.
- Lihat bagian pengembangan hipotesis di paper terdekat. Hitung berapa studi yang mereka kutip per hipotesis.

**Informan atau sumber data minimal per tema**
- Pakai prinsip kejenuhan data (*data saturation*): tambah informan sampai wawancara baru tidak lagi memunculkan kode baru. Catat di `2. wiki/log.md` wawancara ke berapa kode baru berhenti muncul.
- Tema yang hanya didukung satu informan ditulis sebagai temuan individual, bukan tema.
- Lihat studi kualitatif sejenis di `1. raw/`. Catat jumlah informan mereka.

**Jenis sumber yang diterima**
- Mulai dari pedoman prodi atau kampus. Pedoman itu mungkin mensyaratkan indeks tertentu, misalnya SINTA atau Scopus.
- Untuk klaim inti: jurnal *peer-reviewed*, data resmi, dan laporan resmi lembaga.
- Working paper dan prosiding boleh dipakai, dengan `confidence: Likely`.
- Berita dan blog hanya untuk konteks. Keduanya tidak boleh menjadi satu-satunya sumber klaim inti.

### Bila masih bingung

1. Ketik perintah ini:

   ```text
   Hitung benchmark ambang dari paper di 1. raw/ sesuai petunjuk di 2. wiki/peta-bukti.md. Sebutkan halaman sumber untuk setiap angka. Jangan tetapkan ambangnya.
   ```

2. Bawa hasil benchmark ke pembimbing. Sepakati angka ambangnya.
3. Tulis angka dan alasannya di tabel di atas.
4. Catat kesepakatan itu di tabel **Keputusan** di `project-context.md`.
5. Bila Anda belum bisa bertemu pembimbing, pakai angka benchmark terendah sebagai ambang sementara. Catat "ambang belum disepakati pembimbing" di Gap backlog.
