# Cerita Studio

Satu pintu untuk memilih cara membuat video cerita. Skill ini menyatukan pengarahan naskah, pilihan visual, dan pengecekan hasil tanpa memaksa semua proyek memakai renderer yang sama.

## Cara pakai

Minta `cerita-studio` membuat video, sebutkan ide atau narasi, durasi target, dan rasio bila sudah tahu. Asisten akan menawarkan pilihan dan menunggu konfirmasi mode sebelum produksi.

- **Stikman 2D** — pakai `stikman-cerita` yang sudah terpasang. Mendukung 16:9 dan 9:16; desain tokoh dapat diubah di salinan proyek.
- **Kartun 2.5D** — karakter datar dalam dunia 3D. Jalur Three.js/Remotion bersifat eksperimental; skill pendamping bukan pengganti dependensi renderer.
- **Caption saja** — subtitle dari VO yang tersedia. Mode per kata perlu timestamp yang tervalidasi; jika belum ada, gunakan subtitle per frasa. Cek agar teks vertikal tidak tertutup tombol platform.
- **Naskah & storyboard saja** — hook, alur cerita, shot list, dan arahan VO, tanpa render.

Contoh: “Pakai Cerita Studio untuk cerita 45 detik tentang anak yang belajar menepati janji. Target 9:16, tawarkan mode dulu. VO saya kirim sendiri.”

## Batas paket

Paket ini berisi panduan orkestrasi, bukan salinan renderer `stikman-cerita` atau repo upstream. Instalasi dependensi, generator suara, dan render end-to-end tidak termasuk. Mode Minecraft tidak diintegrasikan. Status backend harus diperiksa sebelum menjanjikan ekspor.

Lihat [sumber dan atribusi](references/sumber.md).
