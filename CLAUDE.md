# CLAUDE.md — Vault riset

Vault ini memakai pola LLM Wiki (Karpathy): `1. raw/` -> `2. wiki/` -> `3. output/`.
Claude menulis dan memelihara wiki. Peneliti memilih sumber, mengambil keputusan, dan bertanya.

Di awal setiap sesi, baca: `2. wiki/project-context.md`, `2. wiki/peta-bukti.md`, dan 10 entri teratas `2. wiki/log.md`.

## Folder

| Folder | Isi | Aturan |
|---|---|---|
| `1. raw/` | Bukti asal: paper, laporan, data asli (`data/`), hasil analisis beku (`hasil/`), transkrip anonim (`transkrip/`) | Jangan ubah, ganti nama, pindah, atau hapus. Hanya peneliti yang menyimpan berkas ke sini. |
| `analisis/` | Script, data olahan, dan keluaran program statistik | Bukan bukti. Lihat bagian Data dan analisis. |
| `2. wiki/` | Halaman sintesis yang dipelihara Claude | Ringkasan 3W untuk setiap berkas `1. raw/`; halaman konsep hanya dari sumber berstatus `masuk` di Peta Bukti. |
| `3. output/` | Deliverable (Bab 1, Bab 2, ...) | Dirakit hanya dari `2. wiki/`, bukan dari `1. raw/` atau ingatan model. |
| `.loop/<bab>/` | Artefak lima fase (plan, critique, verify, terverifikasi, cek-finish) | Bukan bukti; boleh dihapus setelah bab final. |

Nama bab di berkas dan folder: `bab-<n>`, mis. `3. output/bab-1.md` dan `.loop/bab-1/`.

## Prinsip kerja (Karpathy, diterjemahkan untuk riset)

1. **Pikir dulu.** Sebelum ingest atau menulis, nyatakan asumsi dan tafsiran lain yang mungkin. Bila ragu dan keraguan itu memengaruhi metode atau kesimpulan, berhenti dan tanya.
2. **Sederhana.** Tulis klaim minimum yang didukung sumber. Jangan menambah analisis spekulatif atau halaman yang tidak dibutuhkan Peta Bukti.
3. **Bedah.** Ubah hanya yang diminta. Jangan menulis ulang prosa peneliti.
4. **Berorientasi tujuan.** Setiap tugas punya kriteria selesai yang dapat dicek. Setiap klaim dapat ditelusuri: `output -> wiki -> raw -> halaman/bagian`.

## Integritas bukti

- Jangan mengarang sitasi, angka, kutipan, temuan, atau nomor halaman.
- Setiap klaim faktual menyebut sumbernya sebagai wikilink: `(sumber: [[1. raw/<berkas>.pdf#page=<n>]])`. Untuk berkas non-PDF, ganti `page=<n>` dengan judul bagian.
- Klaim tanpa sumber ditulis `[NEEDS SOURCE]`. Klaim yang belum dicek ditulis `[NEEDS VERIFICATION]`. Pilihan milik peneliti ditulis `[NEEDS USER DECISION]`.
- Pengetahuan umum model ditandai `(pengetahuan umum, belum bersumber)`, bukan disajikan sebagai bukti.
- Bila dua sumber bertentangan, tulis kontradiksinya. Jangan memilih diam-diam.
- Asosiasi tidak ditulis sebagai kausalitas. Beri *hedge* sesuai kekuatan bukti.
- Angka hasil analisis hanya diambil dari berkas di `1. raw/hasil/`. Jangan menghitung, membulatkan ulang, atau menyimpulkan angka sendiri.

## Wawancara grill-me: jawaban peneliti dulu

Aturan ini berlaku untuk setiap panggilan grill-me di vault ini (B2, B5, B7, B11) dan menggantikan format bawaan skill `grilling` yang menaruh rekomendasi (baris ➡️) di bawah setiap pertanyaan:

1. Tulis setiap pertanyaan tanpa rekomendasi, lalu tunggu jawaban peneliti.
2. Setelah peneliti menjawab, tanggapi jawaban itu: nyatakan setuju beserta alasannya, atau beri rekomendasi lain beserta alasannya.
3. Peneliti mengetik `ya` untuk menerima tanggapan itu, atau menulis jawaban lain.

## Kesepakatan arah riset (grill-me)

Bare minimum yang wajib disepakati lewat grill-me dan ditulis di `2. wiki/project-context.md`:
problem statement, research gap, research question, tujuan penelitian, kontribusi, novelty, dan grand theory.
Di putaran 1, sepakati juga scope (masuk dan tidak masuk) dan strategi pencarian, karena operasi Cari paper memakainya sebagai batas pencarian.
Dua poin lain punya tenggat sendiri: poin 3a (hipotesis atau proposisi) dan poin 8 (rencana data dan desain analisis).

- **Putaran 1, sebelum literatur dibaca:** isi ketujuh poin dan poin 8 dengan status `sementara`. Research gap dan novelty pada tahap ini masih dugaan; tulis begitu. Untuk poin 8, tanyakan Pendekatan dulu, lalu hanya pertanyaan cabang yang sesuai. Catat risiko akses data di Gap backlog.
- **Putaran 2, setelah scan 3W:** finalkan ketujuh poin. Research gap dan novelty wajib menyebut halaman wiki atau berkas `1. raw/` sebagai dasar. Novelty dibandingkan dengan temuan sumber yang ada.
- **Cek keselarasan di akhir putaran 2:** untuk setiap RQ, periksa rantai masalah → gap → RQ → tujuan → hipotesis atau proposisi → data dan analisis → kontribusi. Laporkan mata rantai yang kosong, atau yang tidak menjawab mata rantai sebelumnya. Contoh: RQ menanyakan dampak pada emisi, tetapi data yang direncanakan hanya data penerimaan pajak.
- Tulis ke `project-context.md` hanya setelah peneliti menyatakan sepakat.
- Poin yang sengaja tidak dipakai boleh berstatus `final: tidak dipakai` bila alasannya tertulis. Contoh: riset grounded theory tidak memakai grand theory di awal.
- Fase PLAN untuk bab mana pun tidak boleh mulai selama salah satu dari tujuh poin belum `final`. PLAN Bab 2 dan seterusnya juga menunggu poin 3a `final`. PLAN Bab 3 dan seterusnya juga menunggu poin 8 `final`.

## Format halaman wiki

Nama berkas huruf kecil dengan tanda hubung, mis. `efek-pajak-dividen.md`. Satu halaman satu konsep atau satu klaim-cluster.

```yaml
---
type: ringkasan-sumber | fakta | interpretasi | hipotesis | data | tema
bab: 2                      # satu bab utama yang dilayani halaman ini
rq: [RQ1]
sumber: ["[[1. raw/smith2021.pdf#page=4]]"]
confidence: Certain | Likely | Guessing
updated: YYYY-MM-DD
---
```

Aturan `sumber`:

- Tulis setiap sumber sebagai wikilink dalam tanda kutip, dengan path lengkap dan nama berkas persis seperti di `1. raw/`. Satu item untuk setiap halaman yang dirujuk.
- `page=<n>` adalah urutan halaman di berkas PDF, bukan nomor halaman cetak jurnal. Link ini membuka PDF tepat di halaman itu.
- Wikilink membuat berkas `1. raw/` punya backlink. Dengan begitu, Backlinks, Graph view, dan `kematangan-wiki.base` menunjukkan raw mana yang sudah dan belum dipakai wiki.

Tipe `hipotesis` juga dipakai untuk proposisi kualitatif. Tipe `data` adalah kartu data; tipe `tema` adalah tema hasil analisis kualitatif. Keduanya dijelaskan di bagian Data dan analisis.

## Data dan analisis (Bab 3–4)

Pakai cabang sesuai Pendekatan di poin 8 `project-context.md`. Riset campuran memakai kedua cabang.

### Cabang kuantitatif

| Lokasi | Isi | Aturan |
|---|---|---|
| `1. raw/data/` | Berkas data asli persis seperti diterima (xlsx, csv, dta, sav) dan dokumen resmi penyedia data, mis. codebook | Peneliti yang menyimpan. Berkas tidak dibuka lalu disimpan ulang di Excel, karena Excel dapat mengubah format tanggal dan angka. |
| `analisis/script/` | Script atau syntax program statistik, bernomor urut: `01-bersihkan`, `02-deskriptif`, `03-estimasi` | Semua pembersihan dan transformasi data lewat script. Tidak ada edit manual di sel Excel. |
| `analisis/data-olah/` | Data hasil script | Bukan bukti. Harus bisa dibuat ulang dengan menjalankan semua script dari awal. |
| `analisis/hasil/` | Tabel dan log keluaran program | Bukan bukti sampai dibekukan peneliti. |
| `1. raw/hasil/` | Hasil final yang dibekukan peneliti, nama `<YYYY-MM-DD>-<nama>.md` atau `.csv` | Hanya berkas di sini yang boleh menjadi `sumber` halaman hasil Bab 4. |

- Untuk setiap berkas di `1. raw/data/`, buat satu halaman `type: data` (kartu data): penyedia dan URL, tanggal unduh, versi, lisensi, unit analisis, periode, jumlah baris dan kolom, variabel yang dipakai, dan masalah data yang diketahui. Isian yang tidak diketahui ditulis `[NEEDS SOURCE]`.
- Claude boleh menulis dan menjalankan script di `analisis/script/`. Script menulis keluaran ke `analisis/data-olah/` dan `analisis/hasil/`, tidak pernah ke `1. raw/`.
- Bila program statistik peneliti berbasis menu (SPSS, EViews), peneliti menyimpan syntax atau log program di `analisis/script/`.
- Membekukan hasil: peneliti memeriksa keluaran di `analisis/hasil/`, lalu menyalin hasil final ke `1. raw/hasil/` dengan tanggal di depan nama. Bila analisis diulang, peneliti membuat berkas bertanggal baru. Berkas lama tetap.
- Halaman hasil (`type: fakta`) menyalin angka persis dari berkas di `1. raw/hasil/` dan menyebut tabel serta baris atau kolomnya.

**Data terbatas.** Data yang memuat identitas orang atau perusahaan, data internal instansi, atau data yang dilarang keluar dari instansi tidak disimpan di vault, karena Claude membaca isi vault. Jangan membuka folder data itu. Peneliti menjalankan analisis di luar vault dan hanya membekukan hasil agregat ke `1. raw/hasil/`. Claude boleh menulis script untuk data itu berdasarkan nama variabel yang diberikan peneliti.

### Cabang kualitatif

| Lokasi | Isi | Aturan |
|---|---|---|
| `analisis/transkrip-siap/` | Transkrip dan catatan lapangan `.md` yang sudah dianonimkan peneliti | Claude menambah ID segmen di akhir setiap paragraf, mis. `^w1-012`. Claude tidak mengubah isi teks. |
| `1. raw/transkrip/` | Transkrip beku yang disalin peneliti dari `analisis/transkrip-siap/` | Hanya berkas di sini yang boleh menjadi `sumber` halaman tema. |
| `1. raw/` | Dokumen pendukung (laporan, regulasi, arsip) | Sama dengan PDF paper. |

- Transkrip yang belum dianonimkan tidak boleh masuk vault, karena Claude membaca isi vault.
- Halaman `type: tema` berisi definisi tema, kutipan pendukung dengan link ke segmen (`[[1. raw/transkrip/informan-a.md#^w1-012]]`), daftar informan yang mendukung, dan kasus menyimpang. Kasus menyimpang dicatat, tidak dibuang.
- Claude boleh mengusulkan kode dan tema. Peneliti yang memutuskan kode dan tema final. Catat keputusan itu di halaman `tema` dan di `2. wiki/log.md`.

Isi: ringkasan 1–2 kalimat, isi utama dengan `[[wikilink]]`, lalu `## Halaman terkait`.

## Operasi

Entri log mengikuti format di kepala `2. wiki/log.md`.

**Cari paper** (deep-research / `/ars-3w` dengan pencarian)
Hasil pencarian adalah kandidat, bukan bukti. Tulis daftar kandidat (judul, penulis, tahun, DOI, WHY/HOW/WHAT dari abstrak) di `2. wiki/kandidat-paper.md`. Jangan menulis apa pun ke `1. raw/`; peneliti yang mengunduh PDF ke sana setelah memeriksa DOI-nya.

**Scan 3W** (perintah: "scan 3W")
1. Untuk setiap berkas di `1. raw/` yang belum punya ringkasan: baca sampai selesai, lalu buat satu halaman `ringkasan-sumber` dengan bagian WHY (masalah yang dijawab), HOW (metode), dan WHAT (temuan dan hal yang belum terjawab). Properti `sumber` berisi wikilink ke PDF itu. Setiap butir menyebut halaman PDF dengan format sitasi di bagian Integritas bukti.
2. Perbarui `2. wiki/sintesis-3w.md`: WHY yang sama, HOW yang berbeda, WHAT terkuat, dan gap yang belum terjawab, masing-masing dengan `[[wikilink]]` ke halaman ringkasan.
3. Perbarui `2. wiki/index.md` dan tambah entri di atas `2. wiki/log.md`.

**Ingest** (perintah: "ingest <berkas>")
1. Cek status berkas di `2. wiki/peta-bukti.md`. Bila bukan `masuk`, laporkan dan berhenti.
2. Baca bagian sumber yang dirujuk slot Peta Bukti.
3. Buat atau perbarui halaman konsep untuk slot Peta Bukti yang dilayani sumber itu. Tautkan ke halaman `ringkasan-sumber`-nya.
4. Tautkan halaman dengan `[[wikilink]]`, perbarui `2. wiki/index.md`, tambah entri di atas `2. wiki/log.md`.

**Query** (pertanyaan biasa)
Baca `2. wiki/index.md` dulu, jawab dari halaman wiki dengan menyebut halamannya. Bila jawabannya tidak ada di wiki, katakan. Tawarkan menyimpan jawaban yang berguna sebagai halaman baru.

**Lint** (perintah: "lint bab <n>")
Laporkan sebagai daftar bernomor: kontradiksi antarhalaman, halaman yatim (tanpa backlink), konsep yang disebut tetapi tidak punya halaman, halaman dengan `sumber` kosong, link `sumber` yang tidak menunjuk ke berkas yang ada di `1. raw/`, berkas `1. raw/` yang belum dirujuk halaman wiki mana pun, dan slot Peta Bukti yang masih kosong.

**Perintah academic-research-skills (ARS)**
Hasil ARS adalah bahan kerja, bukan bukti. Simpan di `2. wiki/` atau `.loop/<bab>/`, tidak langsung di `3. output/`. Klaim baru dari ARS masuk wiki lewat Ingest sebelum dipakai ACT. Jangan jalankan `/ars-full`: proses itu melewati grill-me, Peta Bukti, dan gerbang wiki matang.

Urutan ARS di B5, sekali per project, setelah ketujuh poin `final` lewat grill-me putaran 2:

1. `/ars-plan`: perbarui **Rencana output** di `project-context.md` (susunan bab, kolom poin yang dipakai, jenis karya, gaya sitasi) setelah peneliti sepakat. Ketujuh poin dibaca apa adanya; perubahan poin kembali ke grill-me.
2. `/ars-outline`: kerangka seluruh naskah di `2. wiki/kerangka-naskah.md`, dari halaman `2. wiki/` saja. Pakai konfigurasi naskah dari `/ars-plan` dan tanyakan hanya isian yang belum ada. Bagian kerangka tanpa halaman wiki ditandai gap dan dicatat di Gap backlog; literatur di luar wiki masuk lewat Cari paper.

## Gerbang "wiki matang" (per bab)

Fase ACT untuk sebuah bab baru boleh mulai bila semua syarat ini terpenuhi:
1. Setiap slot Peta Bukti untuk bab itu punya minimal satu halaman dengan `sumber` terisi. Slot itu memuat jenis bukti dari tabel "Jenis bukti per bab" di Peta Bukti, sesuai cabang, dan memenuhi "Ambang kecukupan bukti". Slot yang belum memenuhi ambang berstatus `lemah`.
2. Lint bab itu tidak menemukan halaman yatim.
3. Kontradiksi sudah dicatat di halaman yang relevan.
4. Gap bab itu di Gap backlog berstatus `DONE` atau diterima peneliti.
5. Peneliti menyetujui hasil wawancara grill-me sebelum output.

**Ambang kecukupan bukti.** Claude tidak menetapkan angka ambang. Bila diminta, Claude menghitung benchmark dari paper di `1. raw/`, misalnya jumlah studi yang dikutip per hipotesis atau jumlah informan, dan menyebut halaman sumber setiap angka. Bila tabel ambang di `peta-bukti.md` masih kosong, laporkan saat memeriksa gerbang. Jangan menganggap gerbang lulus.

## Lima fase output

| Fase | Isi | Artefak |
|---|---|---|
| PLAN | Dari bagian bab itu di `2. wiki/kerangka-naskah.md`: peta klaim `K<n> -> halaman wiki -> berkas raw#bagian`, plus daftar gap | `.loop/<bab>/plan.md` |
| ACT | Rakit draf hanya dari halaman wiki; tiap klaim diberi `[K<n>]` | `3. output/<bab>.md` |
| REVIEW | Kritik independen (ARS *quick review* atau subagent baru), bukan penilaian diri, lalu tabel triase (lihat Lulus REVIEW) | `.loop/<bab>/critique.md` |
| VERIFY | Cek: tiap `[K<n>]` ada di plan; tiap halaman yang dirujuk punya `sumber` yang menunjuk ke berkas yang ada di `1. raw/`; tiga klaim acak dicocokkan ke `1. raw/`; untuk Bab 4, setiap angka di draf dicocokkan ke berkas di `1. raw/hasil/` dan setiap kutipan ke segmen di `1. raw/transkrip/`; marker tersisa didaftar. Bila lulus, salin draf apa adanya ke `.loop/<bab>/terverifikasi.md` | `.loop/<bab>/verify.md` |
| FINISH | Hanya setelah REVIEW dan VERIFY lulus: satu kali `humanizer` untuk menyunting gaya, lalu `no-ai-slop` mode Detect untuk memeriksa tanpa menulis ulang, lalu perbaikan peneliti, lalu Cek FINISH. Klaim, hedge, penanda `[K<n>]`, dan rujukan sumber tetap seperti di versi terverifikasi. | `3. output/<bab>.md` + `.loop/<bab>/cek-finish.md` |

Maksimal tiga putaran ACT–REVIEW–VERIFY. Bila tetap gagal: berhenti, catat gap, serahkan ke peneliti.

### Lulus REVIEW

Kritik ARS berupa daftar masalah, bukan keputusan lulus. Setelah kritik tersimpan, tulis tabel triase di akhir `.loop/<bab>/critique.md`. Setiap masalah dari kritik masuk tepat satu kelas:

| Kelas | Isi | Tindakan |
|---|---|---|
| `blokir` | Klaim tanpa dukungan halaman wiki; klaim melebihi kekuatan bukti, termasuk asosiasi yang ditulis sebagai kausalitas; sumber disalahtafsirkan; kontradiksi antarsumber tidak ditulis; bab tidak menjawab poin Project Context yang ditetapkan untuk bab itu di Rencana output | ACT putaran berikutnya memperbaiki, misalnya menghapus atau melemahkan klaim |
| `gap` | Perbaikan butuh sumber yang belum ada di wiki | Catat di Gap backlog. Tidak mengulang ACT |
| `catatan` | Gaya, susunan, kecocokan dengan jurnal, atau isi yang menjadi tugas bab lain | Catat untuk peneliti |

- Bila ragu antara `blokir` dan kelas lain, pilih `blokir`. Hanya peneliti yang menurunkan atau menolak `blokir`, dengan alasan tertulis di tabel.
- REVIEW lulus bila tidak ada `blokir` yang terbuka dan peneliti menyetujui tabel triase.

### Cek FINISH

Suntingan gaya terjadi setelah VERIFY, jadi hasilnya dibandingkan dengan `.loop/<bab>/terverifikasi.md`. Ambil daftar perubahan dari `git diff --no-index --word-diff ".loop/<bab>/terverifikasi.md" "3. output/<bab>.md"` (kode keluar 1 berarti ada perbedaan, bukan galat), lalu periksa setiap perubahan. Tulis hasilnya di `.loop/<bab>/cek-finish.md`:

1. Penanda `[K<n>]`: jumlah dan urutannya sama dengan versi terverifikasi.
2. Rujukan sumber dan angka: sama persis.
3. Kalimat bertanda `[K<n>]` yang berubah: tampilkan versi lama dan baru. Kembalikan ke versi lama bila perubahan menambah atau membuang klaim, angka, nama, atau hedge, atau mengubah asosiasi menjadi sebab-akibat.
4. Kalimat tanpa `[K<n>]` yang kini memuat klaim faktual baru: kembalikan ke versi lama, atau hapus bila kalimat itu tidak ada di versi terverifikasi.

Daftarkan perubahan lain untuk peneliti. Bab final setelah keempat cek lulus dan peneliti menyetujui daftar itu.

## Return leg

Setelah sebuah bab selesai, tulis ke `2. wiki/log.md` dan Gap backlog di `2. wiki/project-context.md`: sumber yang kurang, keputusan yang diambil, dan pertanyaan baru.

## Selesai berarti terverifikasi

Sebelum menyatakan selesai: sebut berkas yang diubah, marker yang tersisa, dan pekerjaan yang tidak dikerjakan beserta alasannya.
