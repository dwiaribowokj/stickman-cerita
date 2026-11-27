# Cerita Studio

Satu pintu untuk memilih cara membuat video cerita. Skill ini menyatukan pengarahan naskah, pilihan visual, dan pengecekan hasil tanpa memaksa semua proyek memakai renderer yang sama.

## Cara pakai

Minta `cerita-studio` membuat video, sebutkan ide atau narasi, durasi target, dan rasio bila sudah tahu. Asisten akan menawarkan pilihan dan menunggu konfirmasi mode sebelum produksi.

- **Stikman 2D** — pakai `stikman-cerita` yang sudah terpasang. Mendukung 16:9 dan 9:16; desain tokoh dapat diubah di salinan proyek.
- **Kartun 2.5D** — karakter datar dalam dunia 3D. Jalur Three.js/Remotion bersifat eksperimental; skill pendamping bukan pengganti dependensi renderer.
- **Caption saja** — subtitle dari VO yang tersedia. Mode per kata perlu timestamp yang tervalidasi; jika belum ada, gunakan subtitle per frasa. Cek agar teks vertikal tidak tertutup tombol platform.
- **Naskah & storyboard saja** — hook, alur cerita, shot list, dan arahan VO, tanpa render.

Contoh: “Pakai Cerita Studio untuk cerita 45 detik tentang anak yang belajar menepati janji. Target 9:16, tawarkan mode dulu. VO saya kirim sendiri.”

## Pengarahan cerita

Untuk permintaan naskah, narasi, atau storyboard, Cerita Studio bisa melengkapi draf dengan hook, timing VO, aksi yang terlihat, dan saran perbaikan yang langsung bisa dipakai. Prompt generator per adegan bersifat opsional dan hanya berupa teks. Untuk produksi Stikman 2D, pilih gaya asli atau arahan Minimal Line Art, lalu tinjau preview sebelum render penuh.

Lihat [panduan pengarahan](references/pengarahan.md) dan [koleksi properti PNG](assets/kaomei-b1/README.md).

## Batas paket

Paket ini berisi panduan orkestrasi dan aset pilihan, bukan salinan renderer `stikman-cerita` atau repo upstream. Instalasi dependensi, generator suara, dan render end-to-end tidak termasuk. Mode Minecraft tidak diintegrasikan. Status backend harus diperiksa sebelum menjanjikan ekspor.

Lihat [sumber dan atribusi](references/sumber.md).
