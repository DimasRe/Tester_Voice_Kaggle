# Transkripsi Rekaman Rapat KKN dengan faster-whisper

Percobaan sederhana untuk mengubah rekaman suara rapat KKN menjadi teks secara otomatis (speech-to-text) memakai model **Whisper** melalui library **faster-whisper**, dijalankan di **Kaggle Notebook** dengan GPU.

Hasilnya berupa transkrip per segmen lengkap dengan stempel waktu (timestamp), sehingga mudah dipakai sebagai bahan notulen rapat.

---

## Hasil Uji Coba

| Item | Nilai |
|---|---|
| File audio | `Testerhama.m4a` (rekaman rapat KKN) |
| Durasi audio | 12,9 menit |
| Model | Whisper `medium` (faster-whisper, `float16`) |
| Perangkat | GPU Tesla T4 (Kaggle) |
| Bahasa terdeteksi | Indonesia (`id`, probabilitas 1,00) |
| Waktu memuat model | ± 12 detik |
| Waktu transkripsi | 29,1 detik |
| Jumlah segmen | 178 segmen |
| Kecepatan | ± 26,7x lebih cepat dari durasi asli (real-time) |

Artinya, rekaman rapat hampir 13 menit bisa ditranskrip dalam waktu kurang dari setengah menit.

---

## Alur Kerja Notebook

1. **Cek file input**: menampilkan semua file di `/kaggle/input`.
2. **Cek GPU**: memastikan GPU (Tesla T4) aktif lewat `nvidia-smi`.
3. **Instal library**: `pip install faster-whisper`.
4. **Konfigurasi**: pilih ukuran model, bahasa, durasi uji, dan petunjuk ejaan (lihat bagian Konfigurasi).
5. **Cari file audio**: otomatis mengambil file audio pertama di `/kaggle/input` (format `.m4a`, `.mp3`, `.wav`, `.ogg`, `.flac`, `.aac`, `.mp4`, `.webm`, `.opus`). Jika tidak ada file, notebook membuat **audio rapat contoh (dummy)** dengan gTTS agar alur tetap bisa diuji.
6. **Decode audio**: audio diubah lewat `ffmpeg` menjadi mono 16 kHz (format yang dibutuhkan Whisper), lalu ditampilkan pratinjau 1 menit pertama.
7. **Muat model**: model dimuat di GPU (`float16`). Jika GPU gagal, otomatis pindah ke CPU (`int8`). Library CUDA (cuBLAS dan cuDNN) dimuat lebih dulu untuk menghindari error library tidak ditemukan.
8. **Transkripsi**: audio ditranskrip dengan:
   - `beam_size=5` untuk hasil yang lebih akurat,
   - `vad_filter=True` (Voice Activity Detection) untuk melewati bagian hening minimal 500 ms,
   - `condition_on_previous_text=False` untuk mengurangi teks berulang (halusinasi),
   - `initial_prompt` sebagai petunjuk ejaan istilah rapat KKN.

---

## Cara Menjalankan di Kaggle

1. Unggah rekaman rapat sebagai **Kaggle Dataset** (atur visibilitas ke **Private**, lihat bagian Privasi).
2. Buka notebook `tester-voice.ipynb` di Kaggle, lalu klik **Add Input** dan pilih dataset tersebut.
3. Di panel **Settings**:
   - **Accelerator**: pilih **GPU T4 x2** (atau GPU yang tersedia).
   - **Internet**: aktifkan (**On**), karena notebook perlu mengunduh library dan model Whisper.
4. Klik **Run All**.
5. Transkrip akan tampil di output sel terakhir.

### Menjalankan secara lokal (opsional)

Notebook ini dibuat untuk Kaggle, tetapi tetap bisa dijalankan di komputer sendiri atau Google Colab:

- Pastikan `ffmpeg` sudah terpasang.
- Isi `AUDIO_MANUAL` dengan path file audio, misalnya `AUDIO_MANUAL = "rapat.m4a"`. Tanpa ini, notebook akan memakai audio dummy karena folder `/kaggle/input` tidak ada.
- Tanpa GPU, model akan berjalan di CPU dan jauh lebih lambat. Gunakan model `small` untuk uji coba.

---

## Konfigurasi

Semua pengaturan ada di sel konfigurasi:

| Parameter | Default | Keterangan |
|---|---|---|
| `MODEL_SIZE` | `"medium"` | `"small"` (cepat), `"medium"` (seimbang), `"large-v3"` (paling akurat, cocok untuk audio bising) |
| `LANGUAGE` | `"id"` | `"id"` untuk Bahasa Indonesia; `None` untuk deteksi otomatis (coba jika banyak bahasa daerah) |
| `DURASI_UJI` | `None` | `None` = proses seluruh audio; isi angka (misal `60`) untuk memproses N detik pertama saja |
| `AUDIO_MANUAL` | `None` | Isi path jika ingin memakai file audio tertentu |
| `INITIAL_PROMPT` | Istilah rapat KKN | Petunjuk ejaan untuk Whisper: nama orang, nama desa, istilah yang sering muncul |

---

## Format Output

Setiap segmen ditampilkan dengan format:

```
[progres%] [mulai → selesai] teks yang diucapkan
```

Contoh (ilustrasi):

```
Bahasa: id (prob 1.00)

[  2.1%] [00:00.00 → 00:16.40] Baik, kita mulai rapat program kerja minggu ini.
[  3.5%] [00:16.40 → 00:27.10] Agenda pertama tentang persiapan posyandu.
...
Selesai: 178 segmen, 29.1 detik untuk 12.9 menit audio (≈26.7x real-time)
```

---

## Tips Meningkatkan Akurasi

- **Lengkapi `INITIAL_PROMPT`** dengan nama anggota KKN, nama desa/dusun, nama perangkat desa, dan nama program kerja. Whisper akan lebih tepat menuliskan ejaannya.
- **Naikkan ke `large-v3`** jika rekaman bising (banyak suara latar, kipas, atau orang berbicara bersamaan).
- **Set `LANGUAGE = None`** jika rapat banyak memakai bahasa daerah bercampur Bahasa Indonesia.
- **Rekam lebih dekat ke pembicara** atau letakkan perekam di tengah meja. Kualitas rekaman sangat memengaruhi hasil.
- Gunakan `DURASI_UJI = 60` untuk mencoba pengaturan baru dengan cepat sebelum memproses seluruh rekaman.

---

## Privasi Data

Rekaman rapat KKN berisi suara dan kemungkinan nama anggota kelompok, perangkat desa, atau warga. Karena itu:

- Atur dataset Kaggle sebagai **Private**.
- Minta izin peserta rapat sebelum rekaman diproses atau dibagikan.
- Jika notebook diunggah ke GitHub, **jangan sertakan file audio maupun hasil transkrip**. Bersihkan output notebook sebelum dipublikasikan (*Edit → Clear All Outputs*), karena transkrip ikut tersimpan di dalam file `.ipynb`.

Contoh `.gitignore`:

```
*.m4a
*.mp3
*.wav
*.srt
transkrip*.txt
```

---

## Keterbatasan dan Rencana Pengembangan

Keterbatasan saat ini:

- Transkrip hanya **ditampilkan di output**, belum disimpan ke file.
- Belum ada **identifikasi pembicara** (siapa berbicara kapan).
- Akurasi menurun pada audio bising, suara yang saling tumpang tindih, atau istilah lokal yang tidak ada di `INITIAL_PROMPT`.

Ide pengembangan:

- [ ] Menyimpan transkrip ke file `.txt` dan subtitle `.srt` di `/kaggle/working/`.
- [ ] Menambahkan *speaker diarization* (misalnya dengan pyannote.audio) untuk membedakan pembicara.
- [ ] Membuat ringkasan atau **notulen otomatis** (agenda, keputusan, pembagian tugas) dari transkrip.
- [ ] Memproses beberapa file rekaman rapat sekaligus.

---

## Struktur Proyek

```
.
├── tester-voice.ipynb   # Notebook transkripsi
└── README.md            # Dokumentasi ini
```

---

## Teknologi yang Digunakan

- [faster-whisper](https://github.com/SYSTRAN/faster-whisper): implementasi Whisper berbasis CTranslate2 yang lebih cepat dan hemat memori
- [OpenAI Whisper](https://github.com/openai/whisper): model speech-to-text
- [FFmpeg](https://ffmpeg.org/): decode berbagai format audio
- [gTTS](https://pypi.org/project/gTTS/): membuat audio contoh jika tidak ada rekaman
- Kaggle Notebook dengan GPU Tesla T4
