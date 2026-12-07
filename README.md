# Restorasi Buku & Komik — V5.2 · Offline · IQA + DeQA

**Untuk PC lain:** ekstrak seluruh ZIP, baca `MULAI_DI_PC_LAIN.txt`, lalu jalankan
`Pasang_Di_PC_Baru.bat` sekali pada Windows (Python 3.12 64-bit diperlukan).
Untuk NVIDIA + DeQA, gunakan `Pasang_GPU_NVIDIA.bat`. Library Python memerlukan
internet saat pemasangan awal; pemrosesan aplikasi selanjutnya berjalan offline.
`Restorasi_Buku_Offline_Lengkap_PC_Lain.zip` menyertakan seluruh bobot DeQA;
`Restorasi_Buku_Offline.zip` merupakan paket ringkas tanpa shard DeQA.

Klik **Jalankan_Aplikasi.bat** atau **Jalankan_Browser.bat** dari Windows. Dari terminal
WSL/Linux: `bash jalankan_browser.sh`. Buka **http://localhost:8765** jika belum terbuka.

1. Seret PDF/gambar dari **File Explorer Windows** ke area unggah, atau klik area itu.
   Berkas boleh berada di Desktop, Downloads, drive C/D, atau folder lain yang bisa
   dipilih browser. Tidak perlu menyalinnya sendiri ke WSL.
2. Default **Cetak Jelas HD 4×**. Pratinjau otomatis diproses. Pilih halaman lain jika perlu.
3. Gunakan **Detail 100%** untuk melihat tepi huruf pada skala sama.
4. Pilih halaman ini, rentang, atau seluruh buku → **Buat PDF HD** → **Unduh PDF hasil**.
   Browser Windows menyimpan hasil ke lokasi unduhan Anda.
5. Klik **Batalkan** untuk menghentikan pekerjaan. PDF hasil sebelumnya tetap utuh.
6. Buka **Kualitas Hasil · IQA / DeQA**, pilih penilai, lalu klik **Nilai hasil halaman ini**.
   Skor sebelum–sesudah, selisih, arah nilai yang lebih baik, dan unduhan CSV/JSON tersedia.
   Penilaian mengikuti halaman/mode pratinjau yang sudah selesai, bukan pengaturan yang
   belum diproses. Pratinjau baru menghapus skor lama.

## Integrasi dua repository

Source kedua repo tersimpan pada `third_party/`; revisi commit dikunci dalam
`third_party/sources.json`. Checkpoint dikunci SHA-256 pada `third_party/checkpoints.json`.

- [IQA-PyTorch](https://github.com/chaofengc/IQA-PyTorch): **NIQE** (statistik natural image),
  **BRISQUE** (fitur statistik + SVM), **MUSIQ KonIQ** (Transformer kualitas multi-skala).
  NIQE/BRISQUE lebih kecil lebih baik; MUSIQ lebih besar lebih baik. Ketiganya berjalan di CPU.
- [DeQA-Doc](https://github.com/Junjie-Gao19/DeQA-Doc): **checkpoint overall mPLUG-Owl2 7B**,
  inferensi **NF4 4-bit** pada GPU NVIDIA. Skor 1–5 lebih besar lebih baik, dihitung dari
  distribusi probabilitas excellent/good/fair/poor/bad. Varian sharpness/color/Qwen dan
  DeQA-Mix tidak diaktifkan pada integrasi ini. Bobot overall sekitar 16,4 GB.

Kedua repo menilai kualitas; SwinIR/Real-ESRGAN tetap menjalankan restorasi. Tidak ada
penulisan ulang isi halaman oleh LLM. Kedua gambar dinilai pada dimensi analisis sama,
sisi panjang maksimum 1600 px; DeQA kemudian memakai preprocessor resmi lokal
1024 × 1024 dengan padding persegi. File HD asli tidak diubah oleh penilaian.

Skor bukan akurasi karakter/OCR. Metrik gambar umum bisa tidak sesuai untuk teks,
dan metrik dapat berbeda pendapat; aplikasi tidak merata-ratakannya atau memaksa
hasil menjadi lebih baik. Tidak menghitung PSNR/SSIM terhadap scan rusak sebagai
seolah-olah scan tersebut adalah referensi bersih. Pada contoh Popular Computing,
hasil kanan memakai scan sumber + restorasi; kedua kontribusi masuk dalam penilaian.

Runtime IQA di `.venv-quality` dan DeQA di `.venv-deqa`, masing-masing subprocess.
Dependensi transformers lama DeQA tidak mengganti environment aplikasi restorasi.
Worker memakai path lokal, `local_files_only`, mode hub offline, dan memblokir koneksi
IP; tidak ada unduhan otomatis saat menilai. **Batalkan** menghentikan dan me-reap
subprocess agar RAM/VRAM dilepas. Ketidaksiapan bobot/dependensi ditampilkan jelas.

Untuk komputer baru, pemasangan satu kali dengan internet:

```bash
bash siapkan_kualitas.sh          # IQA: NIQE / BRISQUE / MUSIQ
bash siapkan_kualitas.sh --deqa   # termasuk DeQA-Doc overall + bobot 16,4 GB
.venv/bin/python quality_cli.py --status
```

Windows: `Siapkan_Kualitas.bat -Deqa`, kemudian buka `Jalankan_Aplikasi.bat` atau
`Jalankan_Desktop.bat`. DeQA diuji pada WSL/Linux dan RTX 4070 SUPER 12 GB; IQA
bisa memakai CPU. GPU lain memerlukan CUDA/bitsandbytes yang sesuai. Untuk penggunaan
tanpa internet setelah persiapan, seluruh source, bobot, dan environment tersebut
harus sudah tersedia lokal. Pemindahan ke komputer lain tetap memerlukan instalasi
dependensi yang sesuai OS/Python; ZIP tidak menyertakan virtual environment.
ZIP standar menyertakan source kedua repo dan bobot IQA. Shard DeQA 16,4 GB
tidak masuk ZIP standar; siapkan dengan perintah di atas pada komputer tujuan.
Untuk membuat paket lengkap termasuk shard DeQA, jalankan
`python package_release.py --with-deqa-weights` pada komputer yang bobotnya sudah lengkap.

CLI dan notebook juga tersedia:

```bash
.venv/bin/python quality_cli.py --before sebelum.png --after sesudah.png --provider both
unshare --user --map-root-user --net .venv/bin/python check_quality.py --with-deqa
```

`Restorasi_Buku_Offline.ipynb` memiliki sel penilaian opsional `RUN_QUALITY` dan pilihan
`QUALITY_PROVIDERS`. `INTEGRASI_KUALITAS.txt` merangkum pemakaian dan lokasi hasil.

Lisensi IQA-PyTorch pada revisi yang dipakai adalah **PolyForm Noncommercial 1.0.0**;
lihat `third_party/IQA-PyTorch/LICENSE` beserta notices-nya. Source DeQA-Score menyertakan
MIT LICENSE serta header Apache-2.0 pada sejumlah file. Checkpoint mPLUG-Owl2/Llama-2
mempunyai ketentuan model tersendiri; lisensi source tidak otomatis melisensikan bobot.

Tampilan sebelum–sesudah tetap berdampingan. Gunakan **− / +**, daftar persentase,
atau **Ctrl + roda mouse** untuk memperkecil/memperbesar kedua panel bersama. Zoom
tersedia dari 1% sampai 400%. Seret gambar atau gunakan scrollbar untuk menggeser
area yang diperiksa; posisi kedua panel terhubung. **Satu halaman** memuat seluruh
halaman dalam panel; **100%** memakai ukuran piksel aslinya.

**Layar penuh** memperbesar area perbandingan, tetap dengan kedua panel berdampingan.
Tekan **Esc** atau **Keluar layar penuh** untuk kembali. Zoom hanya mengatur tampilan;
gambar/PDF hasil tetap mempertahankan dimensi HD restorasi. Desktop Tk merender
hanya area yang terlihat agar zoom 400% pada gambar besar tetap ringan.

Desktop: tutup jendela lama lalu buka **Jalankan_Desktop.bat** atau
`bash jalankan_aplikasi.sh`. Cari baris **Zoom kedua panel** pada versi 5.1.
Browser: setelah pembaruan Python, hentikan server lama dengan **Ctrl+C**, lalu buka
peluncur kembali. Tekan **F5** pada browser untuk memuat tampilan terbaru.

Browser hanya menjadi tampilan lokal. Server mengikat alamat loopback komputer,
semua CSS/JavaScript, scan, serta model tersimpan lokal. Tidak memakai CDN, API,
atau internet ketika digunakan. Tahap pemasangan dependensi dilakukan satu kali.
Berkas unggahan disalin ke `data/uploads/` untuk diproses; berkas asal tidak diubah.

## HD dan model

**Cetak Jelas HD 4×**: latar dibersihkan, tekstur kertas dikurangi, tinta dipertegas
menggunakan kurva kontinu sehingga tepi huruf tetap bertingkat. Foto diproses terpisah
untuk menjaga warna dan gradasi. Input contoh 970 × 1371 menjadi **3880 × 5484 piksel**.

- **SwinIR lightweight x2** — deep learning berbasis Transformer untuk detail teks.
  Prediksi 2× dibatasi, dibersihkan, lalu dirender dengan antialiasing ke dimensi 4×.
- **Real-ESRGAN compact x4v3 + WDN** — CNN/GAN untuk noise dan detail gambar pada skala
  neural 4×, dicampur dengan scan sumber untuk menjaga bentuk.
- **Wiener** — dekonvolusi klasik untuk blur ringan; bukan deep learning.
- Pemisahan area gambar/teks bersifat **heuristik**, bukan segmentasi neural.

Penjelasan tersebut ada pada tab **Model & Cara Kerja** dan mengikuti mode yang dipilih.
Tab **Performa Model** merekam waktu setiap pratinjau serta ukuran outputnya. Waktu
meliputi pipeline/pemuatan pertama, bukan ukuran akurasi. Mode 2× dan CPU tersedia
bila membutuhkan proses lebih ringan. Huruf/angka yang informasinya sudah hilang tidak
dijamin pulih tepat. Tidak ada penggantian kata melalui OCR atau LLM.

## Scan contoh dan bukti hasil

PDF contoh berisi kompresi yang merusak bentuk huruf. Aplikasi menyertakan 32 JPEG
scan sumber dari [edisi yang sama di Internet Archive](https://archive.org/details/popular-computing-weekly-1983-01-06).
Pasangan sumber hanya dipakai jika SHA-256 PDF cocok. Panel kiri tetap PDF unggahan;
kanan memakai scan sumber + restorasi. Perbaikan berasal dari kualitas sumber dan
pemrosesan model. Buku lain diproses dari berkas Anda sendiri.

- `outputs/hd_v5/Contoh_Cetak_Jelas_HD_4x.pdf`: contoh **3 halaman** (1, 8, 30).
- `outputs/hd_v5/p30_comparison.png`: teks V4.1 dan V5, area/dimensi sama.
- `outputs/hd_v5/p01_comparison.png`: gambar V4.1 dan V5, area/dimensi sama.
- `outputs/hd_v5/offline_verification.json`: ekspor 3 halaman diuji tanpa jaringan publik.
- PDF V4 lengkap 32 halaman tetap tersedia di `outputs/hd_v4/PopularComputing_HD_V4.pdf`.
- `Restorasi_Buku_Offline.ipynb` / `Restorasi_Buku_HD_V5.ipynb`: notebook terbaru.

Tidak ada klaim ekspor penuh 32 halaman V5; pilih Seluruh buku jika ingin memprosesnya.
Laporan tidak dibuat atau diperbarui.

## Desktop lama dan perbaikan error

Desktop Tk: **Jalankan_Desktop.bat** atau `bash jalankan_aplikasi.sh`. Versi 5 mempunyai
penjelasan model, pembatalan, dan tombol **Pilih dari Windows** di WSL. Drag langsung
dari Windows direkomendasikan melalui tampilan browser lokal karena protokol drag
Windows dan jendela Linux WSL berbeda.

Error `cannot unpack non-iterable numpy.int32 object` pada pelurusan diperbaiki dengan
menerima bentuk keluaran Hough OpenCV `(N,4)` maupun `(N,1,4)`. Buka ulang aplikasi
untuk memuat kode yang baru. Pembatalan tetap tersedia pada pratinjau/ekspor/model/OCR.

## Persiapan dan pengujian

Environment komputer ini sudah siap. Komputer lain memerlukan Python 3.10–3.12 dan
`python -m pip install -r requirements-hd.txt` pada tahap persiapan. ZIP menyertakan
bobot/scan, bukan seluruh environment atau driver GPU. Untuk pemasangan offline,
siapkan wheelhouse pada OS/arsitektur/versi Python yang sama, lalu gunakan pip
`--no-index --find-links wheelhouse`. GPU otomatis; CPU didukung dan lebih lambat.

```bash
.venv/bin/python check_hd.py
.venv/bin/python check_cancel.py
.venv/bin/python check_desktop.py
unshare --user --map-root-user --net .venv/bin/python verify_v5.py
```

Uji browser pengembangan (`check_browser.py`) memakai Puppeteer/Chromium yang sudah
tersedia pada komputer pengembangan. Itu bukan dependensi runtime aplikasi. Uji
menjalankan File API drop, unggah, inferensi 4×, tab model, ekspor, dan pembatalan
pada namespace dengan loopback aktif serta jaringan publik tidak tersedia.
#   R e s t o r a s i B u k u  
 