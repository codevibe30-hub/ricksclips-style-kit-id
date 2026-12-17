# Adaptasi Pipeline Kita

Spek gaya ada di [SPEK.md](SPEK.md). Dokumen ini mencatat cara kit itu
dijalankan di pipeline kita, yang berbeda dari kit aslinya:

- **Render di GitHub Actions, bukan di VM dan bukan Blender PC.**
  Adegan three.js dirender per window frame di runner GitHub Actions,
  chunk ditarik ke VM, lalu finalisasi (concat + mux audio + loudnorm)
  di VM. VM tidak pernah merender video.
- **VO Speko atau TTS gratis, bukan ElevenLabs.** Narasi Bahasa Indonesia
  pencerita energik satu take; durasi dicek 40–65 detik, kecepatan TTS
  yang diubah kalau meleset, cerita tidak dipotong.
- **Caption Lilita One** 1–2 kata, putih outline hitam, y ≈ 1250–1350 dari
  1920, pop 88% -> 100%, digambar ke dalam frame (bukan overlay HTML),
  timing dari jam audio / waktu kata.
- **Pipeline three.js:** set 3D toon ber-outline tinta; karakter dari
  `characters/rick.js` digambar ke canvas per kombinasi pose × ekspresi,
  dipasang sebagai kartu datar tanpa pencahayaan di dunia 3D supaya wajah
  tetap putih murni. Hanya karakter yang 2D; properti dan efek geometri 3D.
- **Audio:** musik playful berlisensi bebas dicatat lisensinya, ±20 dB di
  bawah suara, ganti mood di twist; SFX ±8 per 10 detik ±12 dB di bawah
  suara; master -14 LUFS, true peak -2 dBTP; selesai ±0,3 detik setelah
  kata terakhir.
- **QA dari file final:** frame tengah tiap shot dilihat sendiri; target
  gerak ≥95% frame, kamera bergerak ≥83% frame, komposisi baru ≤2,2 detik,
  hard cut ≤2.

Yang tidak diadopsi dari kit asli: render Blender/PC GPU, TTS ElevenLabs,
materi `reference/` milik kreator asli, dan desain karakter persis kreator
asli — cerita, naskah, dan tokoh buatan sendiri, yang ditiru hanya gayanya.
