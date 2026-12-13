# Cerita Studio

Satu pintu untuk memilih cara membuat video cerita dan shorts vertikal. Skill ini menyatukan pengarahan naskah, pemilih variasi gaya TikTok/Reels, aturan produksi vertikal, dan QA gate tanpa memaksa semua proyek memakai renderer yang sama.

## Cara pakai

Minta `cerita-studio` membuat video, sebutkan ide atau narasi, durasi target, dan rasio bila sudah tahu. Asisten akan menawarkan pilihan dan menunggu konfirmasi mode sebelum produksi.

- **Stikman 2D** — pakai `stikman-cerita` yang sudah terpasang. Mendukung 16:9 dan 9:16; desain tokoh dapat diubah di salinan proyek.
- **Variasi Gaya TikTok / Reels (Style Chooser)** — pilih 3 kandidat gaya vertikal yang paling cocok dengan topik & tone (seperti `tool-reel-host`, `flat-vector`, `cut-paper`, `boil-line`, `chalkboard`, `stat-reveal`, `versus`, `line-graph`, `kinetic-black`, `case-file-moody`, `ps1-lowpoly`, `pixel-16bit`, dll.) dari 7 keluarga gaya. Lihat [pemilih gaya TikTok](references/gaya-tiktok.md).
- **Kartun 2.5D** — karakter datar dalam dunia 3D. Jalur Three.js/Remotion bersifat eksperimental; skill pendamping bukan pengganti dependensi renderer.
- **Caption saja** — subtitle dari VO yang tersedia. Mode per kata perlu timestamp yang tervalidasi; jika belum ada, gunakan subtitle per frasa. Cek safe area 9:16 agar teks tidak tertutup tombol platform.
- **Naskah & storyboard saja** — hook, alur cerita, shot list, dan arahan VO, tanpa render.

Contoh:
- “Pakai Cerita Studio untuk cerita 45 detik tentang anak yang belajar menepati janji. Target 9:16, tawarkan mode dulu. VO saya kirim sendiri.”
- “Pakai Cerita Studio buat video TikTok 35 detik tentang kenapa WiFi sering lemot, kasih 3 opsi gaya yang cocok dulu sebelum render.”

## Pengarahan cerita, aturan vertikal & QA Gate

- Pengarahan naskah, shot list, dan arahan Minimal Line Art: [references/pengarahan.md](references/pengarahan.md)
- Pemilih variasi gaya TikTok/Reels (7 keluarga gaya): [references/gaya-tiktok.md](references/gaya-tiktok.md)
- Aturan produksi vertikal (safe area 14%/20%/60px, audio -14 LUFS, host-in-corner puppet rigging, karaoke caption) & QA Gate 10 poin: [references/qa-dan-aturan-vertikal.md](references/qa-dan-aturan-vertikal.md)
- Koleksi properti PNG pilihan: [assets/kaomei-b1/README.md](assets/kaomei-b1/README.md)

## Batas paket

Paket ini berisi panduan orkestrasi, pemilih gaya, aturan QA, dan aset pilihan, bukan salinan renderer `stikman-cerita` atau repo upstream. Instalasi dependensi, generator suara, dan render end-to-end tidak termasuk. Mode Minecraft tidak diintegrasikan. Status backend harus diperiksa sebelum menjanjikan ekspor.

Lihat [sumber dan atribusi](references/sumber.md).
