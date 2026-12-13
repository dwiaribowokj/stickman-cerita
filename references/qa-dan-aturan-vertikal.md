# Aturan Produksi Vertikal (TikTok/Reels/Shorts) & QA Gate

Panduan dasar agar setiap video vertikal (Stikman 2D, Flat-Vector, Host Explainer, maupun gaya reel lainnya) siap tayang tanpa tertutup UI platform, tidak meleset timing, dan lolos pemeriksaan kualitas.

## 1. Format & Safe Area (9:16)
- **Resolusi & codec:** `1080 × 1920`, `24–30 fps`, H.264 (`yuv420p`), audio AAC (`44.1 kHz` / `48 kHz`).
- **Hook & pacing:** hook wajib muncul dalam **2 detik pertama**. Durasi ideal explainer TikTok **30–45 detik** (maksimal 90 detik).
- **Frame pertama & terakhir:**
  - Frame pertama harus sudah terlihat seperti video jadi (otomatis jadi cover/autoplay).
  - Tahan frame terakhir sekitar **0,5 detik** agar loop tidak terasa terpotong mendadak.
- **Safe Area UI Platform** (jangan taruh teks penting, wajah/host, atau angka di luar area ini):
  - **Atas:** kosongkan **14%** (~270 px)
  - **Bawah:** kosongkan **20%** (~380 px)
  - **Samping kiri & kanan:** margin minimal **60 px**
  - Latar belakang dan dekorasi boleh melebar penuh; informasi penting tidak boleh.

## 2. Caption & Karaoke Highlight
- Ukuran caption minimal **50–56 px** (tebal/bold), maksimal **2 baris**, **3–6 kata** per blok.
- Kontras teks terhadap latar minimal **4.5:1**; pakai panel/pill gelap transparan atau outline tebal bila latar ramai.
- **Word-highlight (karaoke):** sorot **1 kata aktif/penting** per blok (warna aksen atau sedikit scale-up). Jangan menganimasikan huruf satu per satu di layar HP karena terbaca berisik.
- Pastikan timestamp kata berasal dari rekaman VO final (mis. Whisper word-level JSON); bersihkan token tanda baca tunggal agar highlight tidak kosong.

## 3. Audio & Mixing
- Target loudness VO sekitar **-14 LUFS** (true peak **≤ -1 dBTP**).
- Musik latar berada **15–18 dB di bawah VO** dengan ducking otomatis saat suara bicara.
- Potong jeda hening/napas yang lebih panjang dari **0,4 detik** sebelum menyusun timing visual; visual mengikuti ritme suara, bukan sebaliknya.

## 4. Karakter Host di Pojok (2D Puppet Rigging)
Jika memakai host/maskot di pojok (gaya `tool-reel-host` / explainer):
- Bangun karakter dari bagian terpisah dengan titik putar jelas: **bahu, siku, leher** (hindari sekadar menggeser piksel PNG statis).
- **Sinkronisasi hidup:** mulut terbuka mengikuti energi/kata VO, mata berkedip alami tiap **3–5 detik**, kepala mengangguk/miring ringan saat penekanan, dan ganti pose lengan setiap pindah poin/babak.
- Semua nilai animasi harus **deterministik** (fungsi dari waktu timeline `t` dengan seed tetap), sehingga render ulang menghasilkan frame identik.

## 5. QA Gate Sebelum Pengiriman
Jalankan kedua tahap dan laporkan hasil secara jujur (jangan menandai siap kirim jika ada bagian yang gagal).

### A. Cek Otomatis (`ffprobe` / `ffmpeg`)
- Resolusi `1080×1920`, fps konsisten, codec `h264` + `aac`, `yuv420p`.
- Decode penuh tanpa error (`ffmpeg -v error -xerror -i final.mp4 -f null -`).
- Cek loudness (`volumedetect` / `loudnorm`) dan pastikan tidak ada frame hitam atau frame beku yang tidak disengaja.
- Render contact sheet / preview grid dan **tinjau gambarnya secara langsung**.

### B. Checklist Manual (10 Poin)
| Cek | Lulus jika |
|---|---|
| First frame | Sudah terlihat seperti video jadi, hook langsung terbaca |
| Safe area | Tidak ada teks, wajah, atau angka di 14% atas, 20% bawah, atau 60 px samping |
| Teks & kontras | Tidak ada teks terpotong/meluber, ukuran ≥50–56 px, kontras terbaca jelas |
| Sinkronisasi | Kata, caption, gerak mulut/pose, dan pergantian babak pas sampai akhir |
| Fakta & sumber | Angka/klaim penting punya sumber jelas di catatan proyek |
| Konsistensi gaya | Palet warna, tipografi, dan gaya gerak konsisten dari babak awal sampai akhir |
| Gerak bermakna | Ada elemen yang bergerak tiap 1–2 detik; jeda diam hanya bila disengaja |
| Audio | VO jernih, musik ducking halus, tidak ada suara klik di potongan |
| Frame akhir | Tahan ±0,5 detik, CTA tidak tertutup tombol UI |
| Lisensi aset | Semua aset eksternal dicatat sumber dan lisensinya |

### Format Laporan Ringkas
```text
QA gate: <nama-file.mp4>
otomatis: <N> lulus, <M> catatan
manual:   <N>/10 lulus
verdict:  ship | rework
```
