# Spek Ricks Clips Style Kit — Adaptasi Indonesia

Satu YouTube Short animasi gaya Ricks Clips (@RicksClips3000) dari nol
sampai file MP4 jadi. Format 1080x1920 (9:16), 30 fps, 40–65 detik,
narasi Bahasa Indonesia. Cerita dan alur ditentukan sendiri. Hasil akhir
file video yang sudah dirender dan diperiksa sendiri, bukan berhenti di
naskah atau rencana.

Sumber gaya: repo Xbruza/ricksclips-style-kit (MIT, @caesarscales) —
RULEBOOK.md, docs/01_STYLE_BIBLE.md, docs/02_SCRIPT_WRITING.md,
docs/03_HOOK_WRITING.md, docs/04_PIPELINE.md, dan characters/rick.js
(renderer karakter, dipakai apa adanya). Yang ditiru hanya gayanya;
cerita, naskah, dan tokoh buatan sendiri.

## Bagian 1 — Cerita dan Naskah

Niche: kisah nyata aneh, diceritakan sebagai CERITA, bukan explainer.
Wajib 1 tokoh spesifik, 1 trik/celah/keanehan, 1 twist di akhir.
Jalur topik, urut prioritas:

1. Uang: penipuan, judi, lotre, taruhan, perampokan, celah aturan
2. Teknologi kuno yang kedengaran mustahil
3. Psikologi / trik otak
4. Aturan, pekerjaan, atau institusi aneh

Judul: tulis 3, ambil yang paling kedengaran mustahil. Pola:
"[Benda/orang] yang [melakukan hal mustahil]",
"Kenapa [hal yang sempurna] Tidak Berhasil",
"[Pekerjaan/tempat/aturan] yang Tidak Diinginkan Siapa Pun".
Kalau judulnya bisa jadi judul pelajaran sekolah, tulis ulang.

Alur naskah:

1. Hook, kalimat pertama, 8–20 kata: aksi + satu detail absurd. Tanpa intro.
2. Konteks singkat: siapa, di mana, bagaimana masalahnya mulai.
3. Tokoh utama diejek lewat kutipan pendek yang lucu.
4. Eskalasi dengan penanda waktu ("minggu berikutnya...", "lalu satu
   malam... lalu semuanya").
5. Satu momen "Tunggu, kenapa...?" yang mewakili kebingungan penonton.
6. Twist.
7. Satu analogi sehari-hari untuk menjelaskan.
8. Penutup: satu gambar fisik pendek yang nyambung ke hook. Kata terakhir
   mengakhiri video. Tanpa CTA, tanpa outro.

Aturan naskah:

- 145–250 kata, ±3,7 kata per detik, hampir tanpa jeda.
- Present tense, pakai "kamu" kalau bisa, angka spesifik di mana-mana.
- Satu lelucon tiap ±10 detik (perbandingan hiperbolis).
- Setiap klausa harus bisa diperagakan: ada kata kerja yang bisa dilakukan
  tokoh, atau benda yang bisa ditunjukkan kamera. Kalimat abstrak ditulis ulang.
- Semua fakta harus bisa dicek. Jangan mengarang detail. Yang tidak pasti dibuang.

## Bagian 2 — Karakter

- Pakai rick.js. Jangan menggambar karakter sendiri.
- Kepala putih bulat, sedikit lebih lebar dari tinggi, tanpa hidung.
- Outline coklat-hitam tebal (±6% lebar kepala), lebih tebal di bawah.
- Badan bentuk pir, baju dilukis di badan. Tangan-kaki coklat tebal,
  tangan dan sepatu kecil gelap.
- Mata oval gelap tinggi, alis tebal melengkung yang SELALU terlihat,
  senyum lebar dengan deretan gigi putih.
- Topi menempel di kepala, alis tetap kelihatan di bawahnya.
- Wajah putih murni di semua adegan: kartu karakter dirender tanpa
  pencahayaan. Lampu dan color grade tidak boleh mengenai karakter.
- Cast baru untuk tiap video. Bedakan tokoh lewat baju, topi, rambut,
  kumis/jenggot, dan properti di tangan.
- Minimal 3 karakter di layar pada ≥25% frame. Setiap shot punya seseorang
  yang bisa bereaksi.
- HANYA karakter yang 2D. Koin, kertas, asap, debu, keringat, kilau, tanda
  seru, confetti: semuanya geometri 3D ber-outline tinta.

API rick.js: `rick(ctx, outfit, {pose, expr, look, L, R, propL, propR,
headTilt, blink, talk, walk, squash})` setelah ctx.translate + ctx.scale.
Satuan: radius kepala = 100, titik asal di antara kaki, atas = y negatif.

- pose: stand, sit
- expr: neutral, grin, beam, smile, smugsmile, smirk, sly, bored, sleepy,
  stern, angry, shock, nervous, think, laugh, wink
- lengan (L/R): hang, hip, wave, up, point, hold, holdUp, staff, chin,
  mouth, cross, thumb
- outfit: overalls, suit, trench, lab, toga, hoodie, vest, pilot, school, tee
- topi/rambut: cap, fedora, hardhat, straw, pilot, beanie, tophat, hair,
  bun, long, pigtails, curly, spiky, bald
- properti: pipe, clipboard, flask, pitchfork, wrench, briefcase, scroll,
  phone, book, magnifier, coffee, coin

## Bagian 3 — Gerak (Pembeda Utama)

Sesuatu bergerak di setiap frame. Target: ≥95% frame bergerak, momen diam
terpanjang <0,5 detik, sesuatu yang baru mulai tiap ±1 detik.

Tujuh lapisan gerak. Setiap shot menumpuk minimal 4, selalu termasuk A
atau D, plus F dan G:

- A. Aksi cerita: tokoh melakukan persis yang diucapkan narator, TEPAT di kata itu.
- B. Wajah: ekspresi berubah tiap 0,3–0,8 detik sesuai makna, mata melirik,
  kedip, mulut bergerak saat kutipan.
- C. Badan: goyang pelan, pindah tumpuan, properti di tangan bergerak.
- D. Reaktor: tokoh lain tertawa, mendekat, masuk, menunjuk, jatuh.
- E. Properti/efek: percikan, kilau, tuangan, asap, uap, kertas
  beterbangan, benturan, hujan uang.
- F. Lingkungan hidup: air, cuaca, api, jam, burung, serangga, kerumunan.
  Selalu menyala.
- G. Parallax: benda latar depan dekat lensa saat kamera meluncur.

Larangan:

- Jangan pakai anggukan atau lompatan yang berdenyut per suku kata sebagai
  pengganti akting.
- Karakter masuk ke pose lalu diam di pose itu, tanpa pantulan.
- Setiap kata benda dan kata kerja di narasi dapat visualnya. Ide abstrak
  jadi benda fisik berlabel (misal kotak bertulisan "HUKUM").

## Bagian 4 — Kamera dan Transisi

- Satu penerbangan kamera tanpa henti. Bergerak di ≥83% frame, tidak pernah parkir.
- Komposisi baru tiap ≤2,2 detik, lewat gerakan kamera, bukan cut.
- Hard cut maksimal 2 per video, tepat di awal kata.
- Pola tiap komposisi: gerak cepat dengan easing 0,3–0,6 detik untuk masuk,
  lalu drift pelan dengan roll ±1–3 derajat dan sedikit getar handheld.
  Guncangan nyata hanya saat benturan.
- Jangan pakai gerak lurus yang lambat.

Transisi (digilir, jangan diulang berturut-turut): dissolve bergerak 6–10
frame kedua shot bergerak searah; tarik mundur dari detail makro; tilt naik
dari detail ke wajah; mengikuti benda; orbit; wipe oleh benda latar depan;
menembus pintu/jendela atau masuk ke dalam benda; mengintip lewat lubang
(cermin, jendela bulat); whip cepat dengan motion blur; menyelam ke
tampilan X-ray/potongan.

Framing:

- Selang-seling skala: makro -> lebar -> wajah. Jangan dua medium shot berturut-turut.
- Ukuran kepala biasanya kecil (±7% lebar frame). Close-up besar hanya untuk
  reaksi dan punchline. Wajah maksimal ±60% lebar frame.
- Setiap frame menampilkan wajah atau benda cerita yang sedang beraksi.
  Tidak boleh ada frame yang cuma kaki, badan, atau topi, wajah terpotong,
  zoom berlebihan, atau set kosong.
- Arahkan kamera ke wajah: berdiri ≈ y 1,55–1,6 m, duduk ≈ 1,35–1,4 m.
- Hitungan 9:16: setengah lebar yang terlihat = d · tan(hfov/2),
  hfov = 2·atan(tan(vfov/2)·0,5625). Di jarak 2–4 m itu cuma ±0,4–0,9 m,
  jadi jaga dua tokoh dalam ±0,5–0,7 m dari titik fokus.
- Semua posisi kamera harus di dalam dinding dan plafon set.
- Kilatan putih: 0–1 per video, hanya untuk sumber cahaya nyata.

Beat struktur di layar:

- Frame 0 = hook sedang terjadi, kamera sudah bergerak cepat. Beat visual
  kedua muncul sebelum detik 2,5. Jangan establishing shot.
- Bagian penjelasan tetap fisik: tur mekanisme, tokoh memperagakan, properti
  metafora, atau reka ulang di set baru. Jangan ada tokoh yang cuma berdiri bicara.
- Satu shot potongan/X-ray/mekanisme per video.
- Penutup = tontonan terbesar di video, lalu wajah reaksi atau papan ironis,
  lalu selesai ±0,3 detik setelah kata terakhir.

## Bagian 5 — Dunia dan Tampilan

- Set 3D padat dan detail dengan outline tinta hitam, tekstur dilukis
  (bata, papan, wallpaper, kain).
- Tiap set punya: arsitektur nyata (lis, kusen, teras), tanah bertekstur
  dengan barang berserakan 3D, properti di tiap sudut, sesuatu yang hidup,
  kabut tipis dan depth of field, cahaya atau cuaca yang mendukung cerita.
- Cerah (kecerahan rata-rata ≈ 0,64). Malam = biru jenuh yang terbaca,
  bukan abu gelap.
- Minimal 4 keluarga warna per frame. Jangan grade satu warna atau tint
  oranye berat.
- Preset cahaya per mood: kunci emas + bayangan ungu untuk drama, biru
  bulan untuk penjelasan, panggung hangat, sel dingin, oranye api.
- 3–6 papan tulisan di dalam dunia yang membawa lelucon atau fakta.
- Setiap analogi "ini seperti..." ditampilkan dengan tokoh dan set sendiri.
- Latar belakang tetap terbaca tapi dilembutkan depth of field.

Caption:

- 1–2 kata sekaligus, font Lilita One, putih dengan outline hitam.
- Di tengah, y ≈ 1250–1350 dari 1920.
- Muncul dengan pop 88% -> 100%.

## Bagian 6 — Audio

- Narasi: TTS, pencerita energik, rentang nada lebar, satu take.
- Rapikan jeda hanya dengan memangkas bagian diam. Jangan pernah memotong
  kata. Lebih baik video sedikit lebih panjang.
- Kompres suara ±3:1 supaya tiap kata sama jelasnya.
- Musik: ringan dan playful (ukulele, pizzicato, akustik, jazz ringan),
  terus-menerus, ±20 dB di bawah suara, ganti mood di twist. Pakai track
  berlisensi bebas dan catat lisensinya.
- SFX: ±8 kali per 10 detik, ±12 dB di bawah suara. Whoosh di gerakan
  kamera, denting di momen reveal, foley kartun tepat di aksi. Kira-kira
  1 dari 3 pergantian adegan diberi SFX.
- Master: -14 LUFS, true peak -2 dBTP.
- Selesai ±0,3 detik setelah kata terakhir.

## Bagian 7 — Pipeline

1. RISET: baca file repo, unduh rick.js. Pilih cerita, cek faktanya.
2. NASKAH: tulis sesuai Bagian 1. Hitung jumlah kata.
3. SUARA: buat narasi TTS. Cek durasi, target 40–65 detik. Kalau meleset,
   ubah kecepatan TTS, jangan potong cerita.
4. TIMING: dapatkan waktu tiap kata. Pakai Whisper kalau ada. Kalau tidak:
   hitung envelope RMS audio (hop 10–20 ms), cari jeda diam ≥0,22 detik,
   pasang awal kalimat di akhir jeda terdekat, lalu bagi waktu per kata di
   antaranya menurut panjang kata dan tanda baca.
5. TIMELINE: buat tabel kata-per-kata sebelum menulis kode adegan. Tiap
   klausa wajib punya (a) aksi cerita dan (b) gerakan kamera. Kolom: waktu
   mulai, klausa, set, tokoh + pose + ekspresi, aksi, reaktor, efek,
   gerakan kamera, transisi, SFX.
6. CAST: rancang tokoh, render lembar desain, periksa sebelum lanjut.
7. DUNIA: bangun set 3D gaya toon dengan outline tinta (three.js atau
   Blender). Karakter dari rick.js digambar ke canvas per kombinasi pose ×
   ekspresi, lalu dipasang sebagai kartu datar tanpa pencahayaan di dalam dunia 3D.
8. RENDER: jalankan animasi dan caption dari jam audio supaya tidak lepas
   sinkron. Caption digambar ke dalam frame, bukan overlay HTML. Gabungkan
   suara, musik, dan SFX.
9. FINISHING (ffmpeg): H.264, yuv420p, loudnorm I=-14:TP=-2. Glow wajah
   tipis, opsional:
   `format=gbrp,split[a][b];[b]curves=all='0/0 0.5/0 1/1',gblur=sigma=20[g];[a][g]blend=all_mode=screen:all_opacity=0.4`
10. QA: lihat Bagian 8.

## Bagian 8 — Cek Sebelum Selesai (Semua Harus Ya)

- Cerita dengan tokoh, trik, dan twist, bukan explainer.
- Frame 0 langsung hook, kamera bergerak.
- Tiap klausa punya aksi cerita + gerakan kamera di timeline.
- Tiap shot punya ≥4 lapisan gerak, termasuk A/D + F + G.
- Wajah putih murni; ≥3 karakter di ≥25% frame.
- Hanya karakter yang 2D.
- ≥4 keluarga warna, cerah, 3–6 papan tulisan.
- Satu frame dari tengah SETIAP shot sudah diambil dan dilihat: tidak ada
  yang kosong, terpotong, cuma topi, atau zoom berlebihan.
- Komposisi berganti tiap ≤2,2 detik, hard cut ≤2.
- Caption terbaca dan sinkron dengan suara.
- Audio: musik ±20 dB di bawah suara, -14 LUFS, tidak ada kata terpotong.
- Durasi akhir ≈ durasi suara + 0,3–0,5 detik.

## Laporan Akhir

Sebutkan: judul, path file MP4, durasi, sumber fakta cerita, lisensi musik,
dan hasil tiap poin cek di atas. Kalau ada langkah yang gagal atau
dilewati, tulis terus terang. Jangan mengaku selesai kalau video belum
benar-benar dirender dan diperiksa.
