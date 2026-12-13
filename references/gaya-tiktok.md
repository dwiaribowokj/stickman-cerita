# Pemilih Gaya TikTok / Reels (Style Chooser)

Gunakan panduan ini saat pengguna ingin membuat video vertikal 9:16 (TikTok, Reels, Shorts) namun belum menentukan gaya visual, atau ingin variasi di luar stikman standar. **Jangan menebak gaya lalu langsung render** — tanyakan singkat, pilihkan 3 kandidat terbaik beserta risiko jujurnya, lalu tunggu konfirmasi.

## 1. Pertanyaan cepat (tanyakan hanya yang belum jelas)
1. **Topiknya tentang apa?** Cerita tokoh, explainer cepat, angka/tren, daftar tool/produk, misteri/kasus, atau kutipan/opini.
2. **Nuansa/tone yang diinginkan?** Santai/lucu, serius/informatif, hangat, nostalgia/retro, premium, atau misterius.
3. **Sumber audio?** VO + timestamp kata, musik saja, atau tanpa suara.
4. **Target mesin render?** 2D/flat/paper cepat di CPU biasa; gaya 3D berat butuh GPU atau waktu render jauh lebih lama.

## 2. Pemetaan topik ke variasi gaya (7 keluarga)

| Jika videonya tentang | Kandidat gaya terbaik (urut prioritas) | Keluarga |
|---|---|---|
| Cerita tokoh / fabel / cerita sekolah | `stickman`, `boil-line`, `cartoon-explainer`, `cut-paper`, `cartoon-3d`, `claymation` | Flat & Sticker / Paper / 3D |
| Explainer cepat / fakta / listicle TikTok | `tool-reel-host`, `flat-vector`, `sticker-explainer`, `boil-line`, `variety-captions` | Flat & Sticker / Paper |
| Daftar tool, aplikasi, atau produk | `tool-reel-host`, `ui-launch`, `sticker-explainer`, `flat-vector` | Flat & Sticker / UI |
| Angka besar, perbandingan, atau duel | `stat-reveal`, `versus`, `bar-race`, `line-graph` | Data & Charts |
| Tren harga, grafik, atau kronologi | `line-graph`, `timeline-rail`, `vox-editorial`, `retro-collage` | Data & Charts / Paper |
| Cara kerja sistem / teknologi / mesin | `isometric-2-5d`, `blueprint`, `cutaway-xray`, `chalkboard` | Flat / Paper / 3D |
| Misteri, investigasi, atau kasus | `case-file-moody`, `liminal-horror`, `retro-collage` | 3D & Cinematic / Paper |
| Nostalgia, game, atau tech lawas | `ps1-lowpoly`, `pixel-16bit`, `synthwave-vhs`, `crt-matrix`, `lego-brick` | Game & Retro |
| Coding / software / terminal | `code-live-split`, `ascii-art`, `cyber-hud`, `ui-launch` | Pixel & ASCII / UI |
| Kutipan kuat / opini singkat | `kinetic-quote`, `kinetic-black`, `glitch-cut` | UI & Type / Data |
| Esai budaya / storytelling editorial | `cut-paper`, `ink-zine`, `collage-annotated`, `single-line-art`, `vox-editorial` | Paper & Print |

## 3. Filter cepat sebelum menawarkan 3 kandidat
- **Tanpa VO dan tanpa musik:** hindari `kinetic-black`, `kinetic-quote`, `variety-captions`, `audio-viz` (gaya ini hidup dari ritme suara).
- **Topik serius/sensitif:** hindari `variety-captions`, `cartoon-explainer`, `stickman`, `glitch-cut`, `roblox-blocky`.
- **Server/laptop tanpa GPU:** prioritaskan gaya 2D (`flat-vector`, `tool-reel-host`, `stickman`, `cut-paper`, `boil-line`, `chalkboard`, `stat-reveal`, `versus`, `kinetic-black`).
- **Aturan praktis:** pilih gaya paling ringan yang tetap melayani ceritanya — 1 scene = 1 ide, 2 detik pertama harus langsung terbaca bahkan tanpa suara.

## 4. Format rekomendasi ke pengguna
Tawarkan **3 kandidat** dengan format ringkas:
1. **Nama gaya** — alasan 1 baris kenapa cocok untuk topik ini, plus 1 baris risiko/batasannya (mis. waktu render, kebutuhan aset, atau ketergantungan pada VO).

Setelah pengguna memilih, terapkan aturan produksi vertikal & QA gate di [qa-dan-aturan-vertikal.md](qa-dan-aturan-vertikal.md). Jika pengguna ingin memakai paket renderer eksternal penuh dari [satyaxbt/reel-skills](https://github.com/satyaxbt/reel-skills) (66 style HTML/Canvas/Three.js), preflight Node.js ≥22 + Chrome/Brave + FFmpeg terlebih dahulu dan minta izin sebelum mengkloning atau memasang paket eksternal.
