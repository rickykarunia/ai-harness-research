# AI Harness Workflow: Agentic AI for Research

## Tentang dokumen ini

Dokumen ini memandu Anda memakai template vault riset dari awal.

- **Bagian A**: instalasi. Kerjakan sekali per laptop. Waktu: 45–60 menit.
- **Bagian B**: alur kerja riset, dari arah riset sampai bab yang siap ditinjau.

Panduan ini untuk Windows dan macOS. Langkah yang berbeda di kedua sistem punya blok **Windows** dan blok **Mac**. Kerjakan hanya blok untuk laptop Anda.

Template ini ada di [https://github.com/rickykarunia/ai-harness-research](https://github.com/rickykarunia/ai-harness-research). Bila Git, Obsidian, dan Claude Code sudah terpasang, langsung ke [A11. Siapkan vault](#a11-siapkan-vault).

Workflow ini memakai pola LLM Wiki: sumber asli di `1. raw`, sintesis di `2. wiki`, dan hasil akhir di `3. output`. Setiap klaim di hasil akhir dapat ditelusuri ke halaman sumbernya.

Dokumen ini memakai aturan tulis ASD-STE100 yang diadaptasi ke bahasa Indonesia. Satu kalimat berisi satu instruksi. Label menu dan perintah ditulis sama dengan yang tampil di layar.

## Istilah

| Istilah                  | Arti dalam dokumen ini                                                                                                                                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Terminal                 | Windows: aplikasi Windows Terminal dengan PowerShell. Mac: aplikasi Terminal bawaan macOS.                                                                                                                                                                         |
| Vault                    | Folder project yang dibuka di Obsidian.                                                                                                                                                                                                                            |
| Claude Code              | Aplikasi Claude yang berjalan di Terminal.                                                                                                                                                                                                                         |
| Sesi Claude              | Claude Code yang sedang berjalan setelah Anda mengetik `claude`.                                                                                                                                                                                                 |
| Plugin Claude Code       | Paket tambahan untuk Claude. Satu plugin berisi satu atau lebih skill. Dipasang dari GitHub di langkah A9.                                                                                                                                                         |
| Plugin Obsidian          | Fitur tambahan untuk aplikasi Obsidian. *Core plugin* sudah ada di Obsidian dan hanya perlu diaktifkan. Workflow ini memakai core plugin **Bases**, **Graph view**, dan **Backlinks**. Anda tidak perlu memasang plugin Obsidian dari GitHub.  |
| Skill                    | Instruksi kerja yang Anda panggil dengan `/nama-skill`.                                                                                                                                                                                                          |
| Repositori GitHub        | Folder kode di situs GitHub. Plugin dan skill di dokumen ini berasal dari repositori GitHub.                                                                                                                                                                       |
| `1. raw/`              | Folder sumber asli. Isinya tidak boleh diubah.                                                                                                                                                                                                                     |
| `2. wiki/`             | Folder halaman sintesis. Claude menulis dan memelihara folder ini.                                                                                                                                                                                                 |
| `3. output/`           | Folder hasil akhir, misalnya Bab 1.                                                                                                                                                                                                                                |
| `analisis/`            | Folder kerja untuk script, data olahan, keluaran program statistik, dan transkrip yang sedang disiapkan. Isinya bukan bukti sampai Anda membekukannya ke `1. raw/`.                                                                                              |
| `kematangan-wiki.base` | Tabel Obsidian Bases yang menampilkan halaman wiki per bab. Tabel ini menandai halaman tanpa sumber, halaman tanpa tautan masuk, halaman berstatus `Guessing`, dan berkas di `1. raw/` (PDF, data, hasil, transkrip) yang belum dirujuk halaman wiki mana pun. |

---

# Bagian A — Instalasi (sekali per laptop)

## A1. Periksa syarat

Pastikan Anda punya semua item ini:

1. Laptop dengan salah satu sistem ini:
   - Windows 10 versi 1809 atau lebih baru, atau Windows 11.
   - macOS 13.0 atau lebih baru. Claude Code tidak berjalan di macOS yang lebih lama.
2. Akun Claude berbayar: Pro, Max, Team, Enterprise, atau Console.
3. Koneksi internet yang stabil.

> **PERHATIAN:** Akun Claude gratis tidak dapat memakai Claude Code. Siapkan akun berbayar sebelum mulai.

## A2. Buka Terminal

**Windows:**

1. Tekan tombol **Windows**.
2. Ketik `Terminal`.
3. Klik **Terminal**.

**Mac:**

1. Tekan **Command + Space**.
2. Ketik `Terminal`.
3. Tekan **Return**.

Anda memakai Terminal untuk langkah A3 sampai A10.

## A3. Instal Git

Git mengunduh plugin dan skill dari GitHub di langkah A9 dan A10. Instal Git sebelum langkah lain.

**Windows:**

1. Ketik perintah ini di Terminal, lalu tekan **Enter**:

   ```powershell
   winget install --id Git.Git -e --source winget
   ```

2. Tunggu sampai instalasi selesai.
3. Tutup Terminal.
4. Buka Terminal lagi.
5. Ketik perintah ini untuk memeriksa hasil:

   ```powershell
   git --version
   ```

Hasil yang benar: Terminal menampilkan `git version` diikuti nomor versi.

**Mac:**

1. Ketik perintah ini di Terminal, lalu tekan **Return**:

   ```bash
   xcode-select --install
   ```

2. Klik **Install** di jendela yang muncul.
3. Tunggu sampai instalasi selesai.
4. Ketik `git --version` untuk memeriksa hasil.

> **CATATAN:** Bila Terminal menampilkan pesan bahwa command line tools sudah terpasang, Git sudah ada. Lanjut ke langkah 4.

## A4. Instal Python

**Windows:**

1. Ketik perintah ini untuk memasang Python install manager:

   ```powershell
   winget install 9NQ7512CXL7T -e --accept-package-agreements --disable-interactivity
   ```

2. Tutup Terminal.
3. Buka Terminal lagi.
4. Ketik perintah ini untuk memasang Python:

   ```powershell
   py install 3.15
   ```

5. Ketik perintah ini untuk memeriksa hasil:

   ```powershell
   py list
   ```

Hasil yang benar: daftar berisi Python 3.15.

> **CATATAN:** Bila `py` menampilkan pesan "can't open file", hapus aplikasi lama "Python launcher" dari **Settings > Apps > Installed apps**. Lalu ulangi langkah 4.

**Mac:**

1. Buka [https://www.python.org/downloads/macos/](https://www.python.org/downloads/macos/) di browser.
2. Klik installer macOS untuk Python 3.15 versi terbaru.
3. Buka berkas `.pkg` yang Anda unduh.
4. Ikuti petunjuk instalasi sampai selesai.
5. Buka folder **Applications > Python 3.15** di Finder.
6. Klik dua kali **Install Certificates.command**. Tunggu sampai jendela Terminal yang terbuka selesai bekerja.
7. Ketik perintah ini di Terminal untuk memeriksa hasil:

   ```bash
   python3.15 --version
   ```

Hasil yang benar: Terminal menampilkan `Python 3.15` diikuti nomor versi.

> **CATATAN:** Jangan ubah atau hapus Python bawaan macOS. Python itu dipakai sistem.

## A5. Instal Pandoc

**Windows:**

1. Ketik perintah ini:

   ```powershell
   winget install --source winget --exact --id JohnMacFarlane.Pandoc
   ```

2. Tutup Terminal.
3. Buka Terminal lagi.
4. Ketik perintah ini untuk memeriksa hasil:

   ```powershell
   pandoc --version
   ```

Hasil yang benar: baris pertama berisi `pandoc` diikuti nomor versi.

**Mac:**

1. Buka [https://pandoc.org/installing.html](https://pandoc.org/installing.html) di browser.
2. Klik tautan unduhan untuk macOS.
3. Unduh berkas `.pkg` untuk Mac Anda.
4. Buka berkas `.pkg` itu.
5. Ikuti petunjuk instalasi sampai selesai.
6. Tutup Terminal.
7. Buka Terminal lagi.
8. Ketik `pandoc --version` untuk memeriksa hasil.

> **CATATAN:** Bila Homebrew sudah terpasang, Anda boleh mengetik `brew install pandoc` sebagai ganti langkah 1–5.

## A6. Instal Obsidian

**Windows:**

1. Buka [https://obsidian.md/download](https://obsidian.md/download) di browser.
2. Klik **Download for Windows**.
3. Buka berkas `.exe` yang Anda unduh.
4. Ikuti petunjuk instalasi sampai selesai.

**Mac:**

1. Buka [https://obsidian.md/download](https://obsidian.md/download) di browser.
2. Klik tombol unduhan untuk macOS.
3. Buka berkas `.dmg` yang Anda unduh.
4. Seret ikon **Obsidian** ke folder **Applications**.

## A7. Instal Claude Code

1. Ketik perintah untuk sistem Anda di Terminal.

   Windows:

   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```

   Mac:

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```

2. Tutup Terminal.
3. Buka Terminal lagi.
4. Ketik perintah ini untuk memeriksa hasil:

   ```powershell
   claude --version
   ```

Hasil yang benar: Terminal menampilkan nomor versi diikuti `(Claude Code)`.

## A8. Masuk ke akun Claude

1. Ketik `claude` di Terminal.
2. Ikuti petunjuk di layar.
3. Masuk ke akun Claude Anda di browser yang terbuka.
4. Kembali ke Terminal.

Hasil yang benar: Terminal menampilkan kotak input sesi Claude.

## A9. Pasang plugin Claude Code dari GitHub

Langkah ini dikerjakan di sesi Claude, bukan di Obsidian. Setiap perintah `marketplace add` mengunduh satu repositori GitHub. Claude Code memakai Git untuk unduhan ini.

Ketik setiap perintah di bawah ini di dalam sesi Claude. Ketik satu perintah, lalu tekan **Enter**. Bila Claude meminta pilihan cakupan (*scope*), pilih **Install for you (user scope)**. Opsi ini membuat plugin berlaku di semua vault Anda.

1. Plugin riset akademik (ARS):

   ```text
   /plugin marketplace add Imbad0202/academic-research-skills
   /plugin install academic-research-skills@academic-research-skills
   ```

2. Plugin wawancara (grill-me):

   ```text
   /plugin install mattpocock-skills@claude-plugins-official
   ```

3. Plugin Obsidian:

   ```text
   /plugin marketplace add obsidianmd/obsidian-skills
   /plugin install obsidian@obsidian-skills
   ```

4. Ketik `/exit` untuk menutup sesi Claude.
5. Ketik perintah ini di Terminal untuk memeriksa hasil:

   ```powershell
   claude plugin list
   ```

Hasil yang benar: daftar berisi `academic-research-skills`, `mattpocock-skills`, dan `obsidian`.

## A10. Pasang skill gaya tulisan dari GitHub

Dua skill ini memeriksa gaya tulisan di akhir workflow:

- `humanizer` menyunting teks agar tidak terbaca seperti tulisan AI.
- `no-ai-slop` mendeteksi pola tulisan AI tanpa menulis ulang teks.

Ketik setiap perintah di bawah ini di Terminal, bukan di sesi Claude. Perintah di bawah untuk Windows. Untuk Mac, lihat blok **Mac** di akhir langkah ini.

1. Unduh `humanizer` ke folder skill Claude:

   ```powershell
   git clone https://github.com/blader/humanizer.git "$HOME\.claude\skills\humanizer"
   ```

2. Unduh repositori `no-ai-slop`:

   ```powershell
   git clone https://github.com/petergyang/no-ai-slop.git "$HOME\git-repo\no-ai-slop"
   ```

3. Salin folder skill `no-ai-slop` ke folder skill Claude:

   ```powershell
   Copy-Item -Recurse "$HOME\git-repo\no-ai-slop\skills\no-ai-slop" "$HOME\.claude\skills\no-ai-slop"
   ```

4. Ketik dua perintah ini untuk memeriksa hasil:

   ```powershell
   Test-Path "$HOME\.claude\skills\humanizer\SKILL.md"
   Test-Path "$HOME\.claude\skills\no-ai-slop\SKILL.md"
   ```

Hasil yang benar: kedua perintah menampilkan `True`.

**Mac:** ketik perintah ini satu per satu, sebagai ganti langkah 1–4 di atas.

```bash
mkdir -p ~/.claude/skills ~/git-repo
git clone https://github.com/blader/humanizer.git ~/.claude/skills/humanizer
git clone https://github.com/petergyang/no-ai-slop.git ~/git-repo/no-ai-slop
cp -R ~/git-repo/no-ai-slop/skills/no-ai-slop ~/.claude/skills/no-ai-slop
ls ~/.claude/skills/humanizer/SKILL.md ~/.claude/skills/no-ai-slop/SKILL.md
```

Hasil yang benar: perintah terakhir menampilkan dua path berkas `SKILL.md`, tanpa pesan `No such file or directory`.

## A11. Siapkan vault

> **PERHATIAN:** Jangan simpan vault di folder yang disinkronkan otomatis. Di Windows, folder `Documents` sering disinkronkan ke OneDrive. Di Mac, folder `Desktop` dan `Documents` sering disinkronkan ke iCloud Drive. Sinkronisasi dapat membuat berkas bentrok saat Claude dan Obsidian menulis.

1. Buat folder `riset` di folder pengguna Anda.
   - Windows: buka File Explorer, ketik `%USERPROFILE%` di address bar, tekan **Enter**, lalu buat folder baru bernama `riset`.
   - Mac: ketik `mkdir ~/riset` di Terminal.
2. Buka Terminal di folder `riset`.
   - Windows: klik kanan folder `riset` di File Explorer, lalu klik **Open in Terminal**.
   - Mac: ketik `cd ~/riset` di Terminal.
3. Pilih satu cara di bawah: **Cara 1**, **Cara 2**, atau **Cara 3**. Dalam contoh, nama project adalah `nama-project-anda`. Ganti dengan nama project Anda.

### Cara 1: Use this template (disarankan bila Anda punya akun GitHub)

Cara ini membuat repositori baru milik Anda sendiri. Riwayat dan perubahan Anda terpisah dari template.

1. Buka [https://github.com/rickykarunia/ai-harness-research](https://github.com/rickykarunia/ai-harness-research) di browser.
2. Masuk ke akun GitHub Anda.
3. Klik **Use this template > Create a new repository**.
4. Isi **Repository name** dengan nama project Anda, misalnya `nama-project-anda`.
5. Pilih **Private**.
6. Klik **Create repository**.
7. Di halaman repositori baru, klik **Code**, lalu salin URL HTTPS.
8. Buka Terminal di folder `riset`, lalu ketik perintah ini. Ganti URL dengan URL yang Anda salin.

   ```powershell
   git clone https://github.com/<akun-anda>/nama-project-anda.git
   ```

> **CATATAN:** Pilih **Private** karena vault akan berisi rencana riset Anda. Berkas di `1. raw`, `3. output`, dan `analisis` tidak ikut ter-push ke GitHub, karena `.gitignore` mengecualikannya. Simpan cadangan berkas itu di tempat lain.

### Cara 2: Clone langsung

Pakai cara ini bila Anda tidak punya akun GitHub tetapi Git sudah terpasang.

1. Buka Terminal di folder `riset`.
2. Ketik perintah ini:

   ```powershell
   git clone https://github.com/rickykarunia/ai-harness-research.git nama-project-anda
   ```

3. Masuk ke folder project:

   ```powershell
   cd nama-project-anda
   ```

4. Putuskan sambungan ke template:

   ```powershell
   git remote remove origin
   ```

> **CATATAN:** Langkah 4 mencegah `git push` mengarah ke repositori template. Anda tidak punya izin menulis ke repositori template.

### Cara 3: Unduh ZIP

Pakai cara ini bila Anda tidak memakai Git untuk vault.

1. Buka [https://github.com/rickykarunia/ai-harness-research](https://github.com/rickykarunia/ai-harness-research) di browser.
2. Klik **Code > Download ZIP**.
3. Ekstrak berkas ZIP ke folder `riset`.
4. Ganti nama folder `ai-harness-research-main` dengan nama project Anda, misalnya `nama-project-anda`.

### Buka vault di Obsidian

1. Buka Obsidian.
2. Klik **Open folder as vault**.
3. Pilih folder project Anda, misalnya `%USERPROFILE%\riset\nama-project-anda` (Windows) atau `~/riset/nama-project-anda` (Mac).
4. Di Obsidian, buka **Settings > Core plugins**.
5. Pastikan **Bases**, **Graph view**, dan **Backlinks** aktif.

> **PERHATIAN:** Jangan ubah, ganti nama, atau hapus berkas di folder `1. raw`. Folder `1. raw` adalah bukti asli.

## A12. Pemeriksaan akhir

Jalankan setiap perintah ini di Terminal. Bandingkan hasilnya dengan kolom kanan.

| Perintah                                                           | Hasil yang benar                                         |
| ------------------------------------------------------------------ | -------------------------------------------------------- |
| `git --version`                                                  | `git version ...`                                      |
| `py list` (Windows) atau `python3.15 --version` (Mac)          | Python 3.15                                              |
| `pandoc --version`                                               | `pandoc ...`                                           |
| `claude --version`                                               | `... (Claude Code)`                                    |
| `claude plugin list`                                             | Tiga plugin dari A9                                      |
| `Test-Path "$HOME\.claude\skills\humanizer\SKILL.md"` (Windows)  | `True`                                                 |
| `Test-Path "$HOME\.claude\skills\no-ai-slop\SKILL.md"` (Windows) | `True`                                                 |
| `ls ~/.claude/skills/*/SKILL.md` (Mac)                           | Path `SKILL.md` untuk `humanizer` dan `no-ai-slop` |

Bila satu baris gagal, lihat bagian **Masalah dan solusi** di akhir dokumen.

---

# Bagian B — Alur kerja riset

## Alur workflow

| Langkah           | Kegiatan                  | Perintah utama                                         | Perintah ARS opsional                                                                                                          | Hasil                                                                    |
| ----------------- | ------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| B2                | Sepakati arah awal        | `/grill` (grill-me)                                  | —                                                                                                                             | `project-context.md`: poin 1–8 + scope, status `sementara`          |
| B3                | Cari paper                | `/ars-3w`                                            | —                                                                                                                             | `kandidat-paper.md`: kandidat ber-DOI                                  |
| B3                | Unduh PDF                 | Anda, lewat browser                                    | —                                                                                                                             | `1. raw/`: sumber asli                                                 |
| B4                | Scan 3W teks lengkap      | `scan 3W`                                            | —                                                                                                                             | Ringkasan per paper + `sintesis-3w.md`                                 |
| B5                | Finalkan arah riset       | `/grill` (grill-me)                                  | —                                                                                                                             | `project-context.md`: ketujuh poin `final`                           |
| B5                | Susun bab                 | `/ars-plan`                                          | —                                                                                                                             | **Rencana output** di `project-context.md`                       |
| B5                | Kerangka naskah           | `/ars-outline`                                       | —                                                                                                                             | `kerangka-naskah.md` + gap di Gap backlog                              |
| B5                | Peta bukti per bab        | `/grill` (grill-me)                                  | —                                                                                                                             | `peta-bukti.md`                                                        |
| B6                | Ingest                    | `ingest <berkas>`                                    | `/ars-lit-review`: bab tinjauan pustaka                                                                                      | Halaman konsep di `2. wiki/`                                           |
| B7                | Periksa kematangan wiki   | `lint bab <n>` + Bases + `/grill`                  | —                                                                                                                             | Keputusan "wiki matang"                                                  |
| B8                | PLAN                      | `Jalankan fase PLAN ...`                             | —                                                                                                                             | `.loop/bab-<n>/plan.md`                                                |
| B8                | ACT                       | `Jalankan fase ACT ...`                              | —                                                                                                                             | `3. output/bab-<n>.md`                                                 |
| B8                | REVIEW                    | `/ars-reviewer quick` (Bab 3: `methodology-focus`) | —                                                                                                                             | `.loop/bab-<n>/critique.md`                                            |
| B8                | VERIFY                    | `Jalankan fase VERIFY ...`                           | `/ars-citation-check`: daftar pustaka                                                                                        | `.loop/bab-<n>/verify.md`                                              |
| B8                | FINISH                    | `/humanizer`, `/no-ai-slop`, `pandoc`            | `/ars-format-convert`: LaTeX/PDF                                                                                             | `3. output/bab-<n>.md` + `.docx`                                     |
| B9                | Return leg                | `Tulis return leg ...`                               | —                                                                                                                             | Gap dan keputusan kembali ke `2. wiki/`                                |
| B11               | Persiapan Bab 2–4        | `/grill` (grill-me) + perintah B11                   | —                                                                                                                             | Poin 3a dan 8 `final`; data, hasil beku, atau transkrip di `1. raw/` |
| Setelah semua bab | Naskah lengkap dan revisi | —                                                     | `/ars-reviewer`, `/ars-abstract`, `/ars-disclosure`, `/ars-revision-coach`, `/ars-revision`, `/ars-rebuttal-audit` | Lihat B10                                                                |

Langkah B2–B4 dan B5 langkah 1–9 dikerjakan sekali per project. B5 langkah 10–12 dan B6–B9 diulang untuk setiap bab. Sebelum Bab 2, Bab 3, dan Bab 4, kerjakan bagian B11 yang sesuai.

Teks di dalam kotak adalah perintah. Salin perintah ke sesi Claude, lalu tekan **Enter**. Ganti teks dalam tanda `< >` dengan isi Anda.

Untuk memanggil grill-me: ketik `/grill`, pilih **grill-me** dari daftar, lalu tambahkan teks perintah setelah nama skill.

Di vault ini, grill-me menunggu jawaban Anda dulu. Claude baru memberi rekomendasi setelah Anda menjawab. Bila rekomendasi muncul sebelum Anda menjawab, abaikan rekomendasi itu dan ketik perintah ini:

```text
Ikuti aturan Wawancara grill-me di CLAUDE.md. Ulangi pertanyaan tanpa rekomendasi.
```

## B1. Mulai

1. Buka vault project Anda di Obsidian.
2. Buka Terminal di folder project.
   - Windows: buka folder project di File Explorer, klik kanan di area kosong folder, lalu klik **Open in Terminal**.
   - Mac: ketik `cd ~/riset/nama-project-anda` di Terminal. Ganti nama folder dengan nama project Anda.
3. Ketik `claude`, lalu tekan **Enter**.

> **CATATAN:** Workflow ini memakai Obsidian Desktop. Obsidian dan Claude Code membuka folder yang sama. Jangan sunting catatan di Obsidian saat Claude sedang menulis catatan itu. Tunggu sampai Claude selesai.

## B2. Sepakati arah awal riset

Tujuan: menyepakati tujuh poin minimum riset dan rencana data awal. Poin research gap dan novelty masih dugaan karena literatur belum dibaca.

1. Panggil grill-me dengan perintah ini:

   ```text
   Sepakati arah riset saya tentang <topik>, putaran 1 sesuai CLAUDE.md. Bare minimum: problem statement, research gap, research question, tujuan penelitian, kontribusi, novelty, grand theory, rencana data dan desain analisis (poin 8, mulai dari pendekatan), lalu scope (masuk dan tidak masuk) dan strategi pencarian. Minta saya menjawab sendiri dulu sebelum Anda memberi rekomendasi. Setelah saya sepakat, tulis hasilnya di 2. wiki/project-context.md dengan status sementara.
   ```

2. Jawab setiap pertanyaan dengan 1–3 kalimat.
3. Baca rekomendasi Claude setelah Anda menjawab.
4. Ketik `ya` untuk menerima rekomendasi. Tulis jawaban lain bila Anda tidak setuju.
5. Buka `2. wiki/project-context.md` di Obsidian.
6. Pastikan poin 1–8 berstatus `sementara`. Poin 3a boleh kosong.

> **CATATAN:** Anda boleh menjawab "belum tahu". Poin itu tetap berstatus `sementara`. Claude mencatatnya di Gap backlog.

## B3. Cari dan unduh paper

Tujuan: menemukan paper yang relevan dengan research question sementara, lalu menyimpannya di `1. raw`.

1. Ketik perintah ini:

   ```text
   /ars-3w Cari paper untuk research question di 2. wiki/project-context.md. Tulis shortlist dengan DOI dan WHY/HOW/WHAT dari abstrak di 2. wiki/kandidat-paper.md. Jangan simpan apa pun di 1. raw/.
   ```

2. Buka `2. wiki/kandidat-paper.md` di Obsidian.
3. Pilih kandidat yang relevan.
4. Buka DOI kandidat di browser.
5. Pastikan judul di halaman DOI sama dengan judul di daftar.
6. Cari tombol unduh PDF di halaman penerbit.
7. Simpan PDF ke folder `1. raw` di vault Anda.
8. Ulangi langkah 4–7 untuk setiap kandidat yang Anda pilih.

> **PERHATIAN:** DOI yang tidak dapat dibuka, atau judul yang berbeda, adalah tanda rujukan buatan AI. Jangan pakai kandidat itu.

> **PERHATIAN:** Unduh hanya paper *open access* atau paper yang boleh Anda akses lewat langganan kampus. Jangan unduh dari situs bajakan.

> **CATATAN:** Claude tidak dapat menyimpan berkas ke `1. raw`. Aturan ini sengaja dipasang. Anda yang memilih dan menyimpan setiap sumber.

## B4. Scan 3W atas PDF

Tujuan: Claude membaca setiap PDF dan meringkasnya dalam bingkai WHY, HOW, dan WHAT.

1. Ketik perintah ini:

   ```text
   Scan 3W atas semua PDF di 1. raw/.
   ```

2. Buka **Graph view** di Obsidian selama Claude bekerja. Di panel **Filters**, aktifkan **Attachments** agar PDF di `1. raw/` tampil terhubung ke halaman ringkasannya.
3. Buka satu halaman ringkasan paper.
4. Pilih satu butir WHAT.
5. Klik link sumber di butir itu. PDF terbuka di halaman yang dirujuk.
6. Pastikan isi PDF mendukung butir itu.
7. Buka `2. wiki/sintesis-3w.md`.
8. Baca bagian gap yang belum terjawab.

> **CATATAN:** Bila Anda menambah PDF baru nanti, ulangi B4. Claude hanya memproses PDF yang belum punya ringkasan.

## B5. Finalkan arah riset dan relevansi

Tujuan: menyusun bab, menetapkan research gap dan novelty dari bukti, lalu memilih sumber yang relevan untuk setiap bab.

Kerjakan langkah 1–9 sekali per project. Saat kembali ke B5 untuk bab berikutnya, mulai dari langkah 10.

1. Panggil grill-me dengan perintah ini:

   ```text
   Finalkan arah riset di 2. wiki/project-context.md, putaran 2 sesuai CLAUDE.md, berdasarkan 2. wiki/sintesis-3w.md. Research gap dan novelty wajib menyebut sumber. Periksa keselarasan antarpoin untuk setiap RQ.
   ```

2. Jawab setiap pertanyaan.
3. Buka `2. wiki/project-context.md`.
4. Pastikan ketujuh poin berstatus `final`.
5. Baca hasil cek keselarasan dari Claude. Perbaiki setiap mata rantai yang kosong sebelum lanjut.
6. Pastikan research gap dan novelty punya isian **Sumber**.
7. Susun bab. Ketik perintah ini:

   ```text
   /ars-plan Susun rencana bab untuk riset di 2. wiki/project-context.md. Ketujuh poin sudah final: pakai apa adanya dan jangan ubah. Mulai dari tabel Rencana output dan sesuaikan dengan pedoman kampus saya. Setelah saya sepakat, perbarui tabel Rencana output, termasuk kolom Poin Project Context yang dipakai, serta isian Jenis karya dan Gaya sitasi.
   ```

   Jawab pertanyaan per bab. Setelah selesai, pastikan tabel **Rencana output** berisi bab yang Anda sepakati.
8. Buat kerangka naskah. Ketik perintah ini:

   ```text
   /ars-outline Buat kerangka naskah dari Rencana output di 2. wiki/project-context.md. Pakai konfigurasi naskah dari /ars-plan; tanyakan hanya yang belum ada. Sumber hanya halaman 2. wiki/; jangan cari literatur baru. Tandai bagian kerangka yang belum punya halaman wiki sebagai gap, dan catat gap itu di Gap backlog pada 2. wiki/project-context.md. Simpan kerangka di 2. wiki/kerangka-naskah.md.
   ```

9. Buka `2. wiki/kerangka-naskah.md`. Pastikan setiap bagian merujuk halaman wiki atau ditandai gap.
10. Panggil grill-me dengan perintah ini:

    ```text
    Susun peta bukti untuk <Bab n: judul bab> sesuai CLAUDE.md, berdasarkan bagian bab itu di 2. wiki/kerangka-naskah.md dan tabel Jenis bukti per bab: sumber mana yang masuk, keluar, atau ragu. Tulis di 2. wiki/peta-bukti.md.
    ```

11. Buka `2. wiki/peta-bukti.md`. Periksa kolom **Status** pada tabel **Status sumber**.
12. Isi tabel **Ambang kecukupan bukti** di `2. wiki/peta-bukti.md`. Baca **Petunjuk mengisi ambang** di bawah tabel itu. Bila Anda bingung, ikuti langkah **Bila masih bingung**.

## B6. Ingest ke wiki

Tujuan: Claude membuat halaman konsep hanya dari sumber berstatus `masuk`.

1. Ketik perintah ini:

   ```text
   Ingest semua sumber berstatus masuk di 2. wiki/peta-bukti.md.
   ```

2. Perhatikan halaman baru di **Graph view**.
3. Buka satu halaman konsep baru.
4. Periksa properti `sumber` di bagian atas halaman. Isinya berupa link ke PDF di `1. raw/`, misalnya `[[1. raw/smith2021.pdf#page=4]]`.
5. Klik link itu. Pastikan PDF terbuka di halaman yang mendukung isi halaman konsep.

## B7. Periksa kematangan wiki

Tujuan: memutuskan apakah wiki cukup untuk menyusun bab.

1. Ketik perintah ini:

   ```text
   lint bab <n>
   ```

2. Buka `2. wiki/kematangan-wiki.base` di Obsidian.
3. Klik nama tampilan di kiri atas tabel, lalu pilih **Belum matang**.
4. Pilih tampilan **Raw belum dirujuk wiki**. PDF yang muncul di sini belum dipakai halaman wiki mana pun. Putuskan apakah PDF itu perlu di-ingest atau berstatus `keluar` di Peta Bukti.
5. Panggil grill-me dengan perintah ini:

   ```text
   Periksa gerbang "wiki matang" untuk Bab <n> sesuai CLAUDE.md. Tanya saya hanya untuk keputusan yang tersisa.
   ```

6. Jawab setiap pertanyaan.

> **PERHATIAN:** Jangan lanjut ke B8 sebelum gerbang lulus. Tutup gap dulu, atau catat di Gap backlog bahwa Anda menerima gap itu.

## B8. Rakit bab dengan lima fase

Bab boleh dirakit dalam urutan apa pun, asalkan gerbang "wiki matang" bab itu sudah lulus di B7. Kelima fase di dalam satu bab harus berurutan. Ketik setiap perintah setelah fase sebelumnya selesai.

1. PLAN:

   ```text
   Jalankan fase PLAN untuk Bab <n>, berdasarkan bagian Bab <n> di 2. wiki/kerangka-naskah.md.
   ```

2. ACT:

   ```text
   Jalankan fase ACT untuk Bab <n>.
   ```

3. REVIEW:

   ```text
   /ars-reviewer quick 3. output/bab-<n>.md. Naskah ini hanya Bab <n>, bukan paper utuh; peran bab ini ada di Rencana output pada 2. wiki/project-context.md. Simpan kritiknya di .loop/bab-<n>/critique.md.
   ```

   Untuk Bab 3 (metodologi), ganti `quick` dengan `methodology-focus`.

   Setelah kritik tersimpan, ketik perintah ini:

   ```text
   Triase kritik Bab <n> sesuai Lulus REVIEW di CLAUDE.md.
   ```

   Baca tabel triase di akhir `.loop/bab-<n>/critique.md`. Setujui tabel itu, atau tulis alasan bila Anda menolak atau menurunkan sebuah `blokir`. REVIEW lulus bila tidak ada `blokir` yang terbuka.
4. VERIFY:

   ```text
   Jalankan fase VERIFY untuk Bab <n>.
   ```

5. FINISH, sunting gaya. Ketik perintah ini:

   ```text
   /humanizer Sunting gaya 3. output/bab-<n>.md. Jangan ubah klaim, angka, penanda [K<n>], dan rujukan sumber. Pertahankan setiap hedge, misalnya "cenderung" atau "berasosiasi dengan", karena kekuatannya sudah disesuaikan dengan bukti.
   ```

6. FINISH, periksa gaya. Ketik perintah ini:

   ```text
   /no-ai-slop Periksa 3. output/bab-<n>.md dalam mode Detect. Jangan tulis ulang teks.
   ```

7. Baca daftar pola yang ditemukan. Perbaiki sendiri pola yang Anda setujui. Jangan menambah angka, nama, atau klaim baru saat memperbaiki.
8. FINISH, cek hasil suntingan. Ketik perintah ini:

   ```text
   Jalankan Cek FINISH untuk Bab <n> sesuai CLAUDE.md.
   ```

9. Buka `.loop/bab-<n>/cek-finish.md`. Baca daftar perubahan, lalu setujui atau minta kalimat tertentu dikembalikan ke versi terverifikasi.
10. Ketik `!` di sesi Claude, lalu ketik perintah ini untuk membuat berkas Word:

    ```text
    pandoc "3. output/bab-<n>.md" -o "3. output/bab-<n>.docx"
    ```

11. Buka `3. output/bab-<n>.md` di Obsidian.
12. Pilih satu penanda `[K<n>]`.
13. Telusuri penanda itu ke `.loop/bab-<n>/plan.md`, lalu ke halaman wiki, lalu ke berkas di `1. raw/`.

> **CATATAN:** Bila masih ada `blokir` terbuka di REVIEW, atau VERIFY gagal, ulangi ACT. ACT berikutnya memperbaiki setiap `blokir`. Masalah berkelas `gap` tidak membuat ACT diulang; masalah itu dicatat di Gap backlog. Batasnya tiga putaran. Setelah tiga putaran gagal, berhenti dan catat gap di Gap backlog.

## B9. Return leg

Tujuan: hasil kerja satu bab menjadi bahan kerja bab berikutnya.

1. Ketik perintah ini:

   ```text
   Tulis return leg untuk Bab <n>.
   ```

2. Buka `2. wiki/log.md` di Obsidian.
3. Buka `2. wiki/project-context.md`.
4. Baca tabel **Gap backlog**.
5. Pilih langkah berikutnya: cari sumber baru (B3), atau lanjut ke bab berikutnya (B5 langkah 10 untuk peta bukti bab itu, B11 bila bab itu Bab 2, 3, atau 4, lalu B6–B9).

## B10. Kapan memakai perintah academic-research-skills

Plugin academic-research-skills (ARS) punya 16 perintah. Workflow ini memakai empat perintah sebagai langkah wajib. Perintah lain bersifat opsional atau tidak dipakai.

Aturan untuk semua perintah ARS:

- Hasil perintah ARS adalah bahan kerja, bukan bukti. Bukti tetap berkas di `1. raw/`.
- Simpan hasil ARS di `2. wiki/` atau `.loop/bab-<n>/`. Jangan simpan hasil ARS langsung di `3. output/`.
- Tulis berkas tujuan di dalam perintah. Contoh: `Simpan hasilnya di .loop/bab-2/outline.md.`
- Klaim baru dari ARS masuk wiki lewat Ingest (B6) sebelum ACT memakainya.

### Perintah wajib

| Perintah | Langkah | Kapan dipakai | Hasil |
| ----------------------- | ---------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `/ars-3w` | B3 | Anda mencari kandidat paper di luar vault. | Daftar kandidat dengan WHY/HOW/WHAT dari abstrak. |
| `/ars-plan` | B5, sekali per project | Ketujuh poin sudah `final`. | Dialog tanya-jawab per bab. Hasilnya mengisi **Rencana output** di `project-context.md`. Tujuh poin tetap disepakati lewat grill-me. |
| `/ars-outline` | B5, sekali per project | `/ars-plan` selesai. | Kerangka seluruh naskah dari halaman `2. wiki/` saja, di `2. wiki/kerangka-naskah.md`. Fase PLAN tiap bab membaca bagian bab itu. |
| `/ars-reviewer quick` | B8 REVIEW | Draf bab selesai di fase ACT. | Kritik singkat atas draf. Untuk Bab 3, mode `methodology-focus`. |

> **CATATAN:** `/ars-3w` di B3 membaca abstrak hasil pencarian. Perintah "scan 3W" di B4 adalah operasi vault, bukan perintah ARS. Operasi itu membaca PDF di `1. raw/` sampai selesai.

### Perintah opsional, urut sesuai tahap riset

| Perintah | Tahap | Kapan dipakai | Catatan |
| ----------------------- | ----------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `/ars-lit-review` | Setelah B6 | Anda menyusun bab tinjauan pustaka dan hasil `/ars-3w` terlalu sedikit. | Hasil: bibliografi beranotasi. Simpan di `2. wiki/`. Unduh PDF-nya ke `1. raw/` dan jalankan B4–B6 sebelum ACT memakainya. |
| `/ars-citation-check` | B8 VERIFY | Bab sudah punya daftar pustaka. | Melaporkan rujukan yang hilang, rujukan yang tidak cocok, dan kesalahan format. |
| `/ars-format-convert` | B8 FINISH | Anda butuh LaTeX atau PDF, atau gaya sitasi lain. | Untuk `.docx`, perintah `pandoc` di B8 sudah cukup. |
| `/ars-reviewer` | Setelah semua bab selesai | Naskah lengkap siap untuk pembimbing atau jurnal. | Simulasi panel lima reviewer. Waktunya lebih lama dari mode `quick`. |
| `/ars-abstract` | Setelah semua bab final | Anda butuh abstrak dan kata kunci. | Bahasa bawaan: Mandarin dan Inggris. Tulis di perintah: `dalam bahasa Indonesia dan Inggris`. |
| `/ars-disclosure` | Sebelum kirim ke jurnal | Jurnal meminta pernyataan penggunaan AI. | Perintah ini hanya mengenal 15 venue, mis. Nature, Science, dan NeurIPS. Untuk jurnal lain, hasilnya bisa `UNKNOWN`. |
| `/ars-revision-coach` | Setelah komentar pembimbing atau reviewer masuk | Anda butuh peta revisi dan kerangka surat tanggapan. | Perintah ini tidak menulis revisi. |
| `/ars-revision` | Setelah `/ars-revision-coach` | Anda butuh draf revisi dan tanggapan poin per poin. | Klaim baru masuk wiki dulu (B6). Lalu ulangi B8. |
| `/ars-rebuttal-audit` | Sebelum kirim surat tanggapan | Anda sudah punya draf tanggapan untuk reviewer. | Perintah ini memeriksa draf. Perintah ini tidak menulis tanggapan baru. |

### Perintah yang tidak dipakai

| Perintah                                                            | Alasan                                                                                                                                     |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `/ars-full`                                                       | Perintah ini menjalankan seluruh proses dari riset sampai naskah final. Proses itu melewati grill-me, Peta Bukti, dan gerbang wiki matang. |
| `/ars-mark-read`, `/ars-unmark-read`, `/ars-cache-invalidate` | Perintah ini butuh berkas Material Passport. Hanya `/ars-full` yang membuat berkas itu.                                                  |

---

## B11. Persiapan Bab 2–4: poin bertenggat, data, dan transkrip

Tujuan: menyiapkan bukti yang tidak berasal dari paper. Kerjakan bagian yang sesuai dengan **Pendekatan** di poin 8 `2. wiki/project-context.md`. Riset campuran mengerjakan B11c, B11d, dan B11e.

### B11a. Finalkan hipotesis atau proposisi (sebelum PLAN Bab 2)

1. Panggil grill-me dengan perintah ini:

   ```text
   Finalkan poin 3a di 2. wiki/project-context.md sesuai CLAUDE.md, berdasarkan 2. wiki/sintesis-3w.md dan halaman wiki Bab 2. Minta saya menjawab sendiri dulu sebelum Anda memberi rekomendasi.
   ```

2. Jawab setiap pertanyaan.
3. Pastikan poin 3a berstatus `final`.

### B11b. Finalkan rencana data dan desain analisis (sebelum PLAN Bab 3)

1. Panggil grill-me dengan perintah ini:

   ```text
   Finalkan poin 8 di 2. wiki/project-context.md sesuai CLAUDE.md. Tanyakan hanya cabang yang sesuai dengan pendekatan saya. Minta saya menjawab sendiri dulu sebelum Anda memberi rekomendasi.
   ```

2. Jawab setiap pertanyaan.
3. Pastikan poin 8 berstatus `final`.

### B11c. Siapkan data kuantitatif

> **PERHATIAN:** Data terbatas tidak boleh disimpan di vault. Data terbatas adalah data yang memuat identitas orang atau perusahaan, data internal instansi, atau data yang dilarang keluar dari instansi. Simpan data itu di folder lain, misalnya `%USERPROFILE%\riset\data-terbatas` (Windows) atau `~/riset/data-terbatas` (Mac). Jalankan analisis di folder itu. Simpan hanya tabel hasil agregat ke `1. raw/hasil` (B11e).

1. Buat folder `data` di dalam folder `1. raw`.
2. Simpan berkas data asli ke `1. raw/data`.
3. Simpan codebook atau dokumentasi dari penyedia data ke folder yang sama.

   > **PERHATIAN:** Jangan buka lalu simpan ulang berkas data di Excel. Excel dapat mengubah format tanggal dan angka.
   >
4. Ketik perintah ini:

   ```text
   Buat kartu data untuk setiap berkas di 1. raw/data/ sesuai CLAUDE.md.
   ```

5. Buka setiap kartu data di `2. wiki/`.
6. Ganti setiap `[NEEDS SOURCE]` dengan informasi yang Anda ketahui, misalnya tanggal unduh.
7. Ketik perintah ini:

   ```text
   Tulis script <program statistik di poin 8> untuk membersihkan data di analisis/script/ sesuai CLAUDE.md. Variabel yang saya pakai: <daftar variabel>.
   ```

8. Jalankan script itu di program statistik Anda. Bila programnya Python atau R, Anda boleh mengizinkan Claude menjalankannya.
9. Ulangi langkah 7–8 untuk script deskriptif dan script estimasi.

> **CATATAN:** Semua perubahan data dilakukan lewat script. Jangan mengedit sel data secara manual. Dengan script, setiap langkah pengolahan dapat diperiksa dan diulang.

### B11d. Siapkan transkrip kualitatif

> **PERHATIAN:** Anonimkan transkrip sebelum transkrip masuk ke vault. Claude membaca isi vault. Pastikan formulir persetujuan informan mengizinkan pemrosesan dengan alat AI bila aturan etik kampus mengharuskannya.

1. Anonimkan transkrip di luar vault. Ganti nama orang, nama instansi, dan detail yang dapat mengenali informan dengan kode, misalnya `Informan A`.
2. Simpan setiap transkrip sebagai berkas `.md` di folder `analisis/transkrip-siap`.
3. Ketik perintah ini:

   ```text
   Tambahkan ID segmen ke setiap transkrip di analisis/transkrip-siap/ sesuai CLAUDE.md. Jangan ubah isi teks.
   ```

4. Buka satu transkrip.
5. Pastikan teksnya tidak berubah dan setiap paragraf berakhir dengan ID, misalnya `^w1-012`.
6. Buat folder `transkrip` di dalam folder `1. raw`.
7. Salin semua transkrip ke `1. raw/transkrip`.
8. Ketik perintah ini:

   ```text
   Usulkan kode dan tema dari transkrip di 1. raw/transkrip/ sesuai CLAUDE.md. Saya yang memutuskan kode dan tema final.
   ```

9. Periksa setiap usulan tema. Terima, ubah, atau tolak tema itu.
10. Pastikan setiap halaman tema punya kutipan dengan link ke segmen transkrip.

### B11e. Bekukan hasil analisis kuantitatif

1. Buka keluaran program di folder `analisis/hasil`.
2. Periksa angka di keluaran itu dengan tampilan hasil di program statistik Anda.
3. Buat folder `hasil` di dalam folder `1. raw`.
4. Salin hasil final ke `1. raw/hasil`. Beri tanggal di depan nama berkas, misalnya `2026-12-13-regresi-utama.md`.
5. Ketik perintah ini:

   ```text
   Buat halaman hasil dan pembahasan Bab 4 dari berkas di 1. raw/hasil/ sesuai CLAUDE.md.
   ```

6. Buka satu halaman hasil.
7. Klik link di properti `sumber`.
8. Pastikan angka di halaman hasil sama dengan angka di berkas `1. raw/hasil/`.

> **CATATAN:** Bila Anda mengulang analisis, buat berkas bertanggal baru. Jangan timpa berkas lama.

## Masalah dan solusi

| Masalah                                                                 | Penyebab                                                                                                   | Solusi                                                                                                                                                                                                   |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `git`, `py`, `pandoc`, atau `claude` tidak dikenali             | Terminal belum memuat PATH baru                                                                            | Tutup Terminal. Buka Terminal lagi.                                                                                                                                                                      |
| `py` menampilkan "can't open file" (Windows)                          | Python launcher lama masih terpasang                                                                       | Hapus "Python launcher" dari **Installed apps**.                                                                                                                                                   |
| `python3.15` tidak dikenali (Mac)                                     | Installer Python belum selesai, atau Terminal belum dibuka ulang                                           | Tutup Terminal. Buka Terminal lagi. Bila masih gagal, ulangi A4.                                                                                                                                         |
| Claude Code menolak login                                               | Akun tidak berbayar                                                                                        | Pakai akun Pro, Max, Team, Enterprise, atau Console.                                                                                                                                                     |
| Claude menampilkan "Invalid API key" padahal Anda sudah login (Windows) | Variabel `ANTHROPIC_API_KEY` ada di Windows. Claude memakai variabel ini, bukan login Anda.              | Di Terminal, ketik `[Environment]::SetEnvironmentVariable("ANTHROPIC_API_KEY", $null, "User")`. Tutup Terminal. Buka Terminal lagi. Lakukan ini hanya bila Anda tidak memakai API key untuk alat lain. |
| Claude menampilkan "Invalid API key" padahal Anda sudah login (Mac)     | Baris `export ANTHROPIC_API_KEY=...` ada di `~/.zshrc`. Claude memakai variabel ini, bukan login Anda. | Hapus baris itu dari `~/.zshrc`. Tutup Terminal. Buka Terminal lagi. Lakukan ini hanya bila Anda tidak memakai API key untuk alat lain.                                                                |
| Skill tidak muncul saat mengetik `/`                                  | Sesi dibuka sebelum plugin atau skill terpasang                                                            | Ketik `/exit`. Ketik `claude` lagi.                                                                                                                                                                  |
| `git clone` menampilkan "already exists"                              | Folder tujuan sudah ada dari percobaan sebelumnya                                                          | Lanjutkan ke langkah berikutnya. Skill sudah terunduh.                                                                                                                                                   |
| `/plugin marketplace add` gagal                                       | Git belum terpasang, atau Terminal belum dibuka ulang                                                      | Ulangi langkah A3. Buka Terminal baru. Ketik `claude` lagi.                                                                                                                                            |
| `claude` gagal karena masalah instalasi                               | Instalasi tidak lengkap                                                                                    | Ketik `claude doctor`. Ikuti saran di hasilnya.                                                                                                                                                        |
| Claude ingin mengubah berkas di `1. raw/`                             | Perintah Anda meminta perubahan sumber                                                                     | Tolak permintaan itu. Berkas `1. raw/` tidak boleh diubah.                                                                                                                                             |
| Claude ingin membuka folder data terbatas di luar vault                 | Perintah Anda menyebut folder itu                                                                          | Tolak permintaan itu. Beri Claude nama variabel saja. Lihat B11c.                                                                                                                                        |
| Claude meminta izin memasang paket Python untuk membaca Excel           | Python belum punya paket pembaca Excel                                                                     | Izinkan. Paket itu hanya dipakai untuk membaca berkas data. Bila Anda menolak, isi kartu data sendiri dari codebook.                                                                                     |

## Langkah lanjutan

1. Pasang Zotero dan Better BibTeX untuk mengelola referensi.
2. Ulangi B6–B9 untuk setiap bab.
3. Ulangi B3–B4 setiap kali Anda menemukan sumber baru.
