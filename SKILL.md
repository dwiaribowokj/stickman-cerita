---
name: cerita-studio
description: Pilih dan jalankan alur naskah, animasi stikman, variasi gaya TikTok/Reels, kartun 2.5D, atau caption untuk video cerita dan shorts.
---

# Cerita Studio

Sebelum membuat video, **tawarkan menu dan tunggu konfirmasi mode**, bahkan bila permintaan awal mengisyaratkan mode tertentu. Jika pengguna sudah mengonfirmasi mode untuk proyek ini, jangan tanya ulang. Tanyakan durasi, rasio, dan sumber VO hanya jika belum jelas. Jangan memotong narasi diam-diam.

## Menu produksi

1. **Stikman 2D** — baca skill `stikman-cerita` dan gunakan renderer sumbernya; 9:16 atau 16:9, durasi mengikuti brief. Setelah mode dipilih, tawarkan gaya asli atau preset arahan **Minimal Line Art**; revisi tokoh di salinan proyek, bukan di sumber. Sebelum render penuh, minta persetujuan preview 15–20 detik (atau lebih pendek bila durasi target kurang dari itu).
2. **Variasi Gaya TikTok / Reels (Style Chooser)** — cocok saat pengguna ingin format vertikal 9:16 di luar stikman standar (mis. `tool-reel-host`, `flat-vector`, `cut-paper`, `boil-line`, `chalkboard`, `stat-reveal`, `versus`, `line-graph`, `kinetic-black`, `case-file-moody`, `ps1-lowpoly`, `pixel-16bit`, dll.). Ikuti [pemilih gaya TikTok](references/gaya-tiktok.md): tanyakan maksimal 4 hal yang belum jelas, tawarkan **3 kandidat gaya** beserta alasan & risikonya, lalu tunggu pilihan pengguna sebelum produksi. Jika memakai renderer lokal (`wieekun-flat-vector-short` / PyCairo) atau paket eksternal (`satyaxbt/reel-skills`), preflight dependensi terlebih dahulu dan minta izin sebelum mengkloning/memasang paket eksternal.
3. **Kartun 2.5D** — karakter 2D di dunia 3D. Alur opsional berbasis Three.js + Remotion; baca skill `threejs-3d-generator` dan `remotion-best-practices` sesuai kebutuhan. Integrasi renderer upstream belum diuji: preflight sebelum menjanjikan render.
4. **Caption saja** — olah VO yang tersedia. Gunakan timestamp per kata jika ada alignment yang terverifikasi; jika tidak, tawarkan subtitle per frasa dan jangan menyebutnya sinkron per kata. Overlay terpisah hanya jika tooling dan format ekspor terverifikasi. Untuk 9:16, patuhi safe area di [aturan vertikal & QA gate](references/qa-dan-aturan-vertikal.md).
5. **Naskah & storyboard saja** — ikuti [panduan pengarahan](references/pengarahan.md). Tawarkan prompt video per adegan sebagai opsi teks, tanpa menjalankan generator.

Untuk permintaan teks saja, langsung kerjakan tanpa menu produksi video. Berikan hasil utama yang diminta dan lengkapi secukupnya dengan narasi siap baca, storyboard ringkas, atau saran konkret untuk memperkuat hook, tempo, dan ending; hormati jika pengguna meminta hanya satu jenis output.

Caption per kata (karaoke highlight) dan karakter host di pojok (2D puppet rigging dengan sendi bahu/siku/leher, lip-sync, dan kedip alami) dapat menjadi opsi tambahan pada mode video, bukan pengganti renderer. Sebutkan opsi tambahan yang relevan dan terverifikasi tersedia, misalnya aset karakter kustom, motion graphics (cek `motionmaxxing`), subtitle, musik/SFX, dan VO pengguna. Bedakan skill terpasang dari tool atau layanan yang siap jalan. Jangan menjanjikan TTS sebelum diuji dan jangan mengirim teks/audio ke pihak ketiga tanpa izin.

## Alur gabungan & QA Gate

Setelah mode (dan gaya, bila mode 2) dikonfirmasi:
1. Susun hook 2 detik pertama dan beat cerita (1 scene = 1 ide); petakan tiap beat ke aksi yang terlihat dan shot konkret. Pakai VO sebagai acuan timing bila ada (potong jeda >0,4 dtk sebelum menyusun timing).
2. Jaga satu pilihan renderer per proyek dan pastikan animasi deterministik (fungsi waktu `t`).
3. Untuk video vertikal 9:16, patuhi aturan safe area (atas 14%, bawah 20%, sisi 60 px), loudness `-14 LUFS`, musik 15–18 dB di bawah VO, serta preview still/contact sheet sebelum render penuh.
4. Sebelum menyatakan selesai, jalankan [QA Gate 2 tahap](references/qa-dan-aturan-vertikal.md) (cek otomatis `ffprobe`/`ffmpeg` + checklist manual 10 poin) dan laporkan hasilnya secara jujur.
5. Gunakan folder proyek baru; jangan menimpa proyek lama. Jangan memasang dependensi atau menjalankan skrip upstream tanpa meninjau dan mendapat izin yang diperlukan.

Lihat [README](README.md), [pemilih gaya TikTok](references/gaya-tiktok.md), [aturan vertikal & QA gate](references/qa-dan-aturan-vertikal.md), dan [atribusi](references/sumber.md).
