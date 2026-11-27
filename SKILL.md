---
name: cerita-studio
description: Pilih dan jalankan alur naskah, animasi stikman, kartun 2.5D, atau caption untuk video cerita dan shorts.
---

# Cerita Studio

Sebelum membuat video, **tawarkan menu dan tunggu konfirmasi mode**, bahkan bila permintaan awal mengisyaratkan mode tertentu. Jika pengguna sudah mengonfirmasi mode untuk proyek ini, jangan tanya ulang. Tanyakan durasi, rasio, dan sumber VO hanya jika belum jelas. Jangan memotong narasi diam-diam.

## Menu produksi

1. **Stikman 2D** — baca skill `stikman-cerita` dan gunakan renderer sumbernya; 9:16 atau 16:9, durasi mengikuti brief. Setelah mode dipilih, tawarkan gaya asli atau preset arahan **Minimal Line Art**; revisi tokoh di salinan proyek, bukan di sumber. Sebelum render penuh, minta persetujuan preview 15–20 detik (atau lebih pendek bila durasi target kurang dari itu).
2. **Kartun 2.5D** — karakter 2D di dunia 3D. Alur opsional berbasis Three.js + Remotion; baca skill `threejs-3d-generator` dan `remotion-best-practices` sesuai kebutuhan. Integrasi renderer upstream belum diuji: preflight sebelum menjanjikan render.
3. **Caption saja** — olah VO yang tersedia. Gunakan timestamp per kata jika ada alignment yang terverifikasi; jika tidak, tawarkan subtitle per frasa dan jangan menyebutnya sinkron per kata. Overlay terpisah hanya jika tooling dan format ekspor terverifikasi. Untuk 9:16, cek area aman agar caption tidak tertutup UI platform.
4. **Naskah & storyboard saja** — ikuti [panduan pengarahan](references/pengarahan.md). Tawarkan prompt video per adegan sebagai opsi teks, tanpa menjalankan generator.

Untuk permintaan teks saja, langsung kerjakan tanpa menu produksi video. Berikan hasil utama yang diminta dan lengkapi secukupnya dengan narasi siap baca, storyboard ringkas, atau saran konkret untuk memperkuat hook, tempo, dan ending; hormati jika pengguna meminta hanya satu jenis output.

Caption per kata juga bisa menjadi opsi tambahan pada mode video, bukan pengganti renderer. Sebutkan opsi tambahan yang relevan dan terverifikasi tersedia, misalnya aset karakter kustom, motion graphics (cek `motionmaxxing`), subtitle, musik/SFX, dan VO pengguna. Bedakan skill terpasang dari tool atau layanan yang siap jalan. Jangan menjanjikan TTS sebelum diuji dan jangan mengirim teks/audio ke pihak ketiga tanpa izin.

## Alur gabungan

Setelah mode dikonfirmasi, buat hook dan beat cerita; petakan tiap beat ke aksi yang terlihat dan shot yang konkret. Pakai VO sebagai acuan timing bila ada. Jaga satu pilihan renderer per proyek. Untuk 9:16, periksa framing dan safe zone subtitle di cuplikan. Jangan menyatakan audio, sinkronisasi, atau render berhasil tanpa memeriksa hasilnya. Gunakan folder proyek baru. Jangan memasang dependensi atau menjalankan skrip upstream tanpa meninjau dan mendapat izin yang diperlukan.

Lihat [README](README.md) dan [atribusi](references/sumber.md).
