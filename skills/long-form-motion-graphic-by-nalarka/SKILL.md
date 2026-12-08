---
name: long-form-motion-graphic-by-nalarka
description: Pembuat video explainer motion graphics yang durasinya bebas, mengikuti naskah, voiceover, atau target durasi dari user, tanpa batas maksimal (MP4, H.264 + AAC, 30 fps), dari sebuah topik. Claude menulis naskah voiceover lebih dulu, lalu menawarkan dan menanyakan aset (suara voiceover, gambar pendukung, video referensi, musik latar), menyinkronkan semuanya, me-render MP4, dan memverifikasi durasi file hasil render. Gunakan skill ini setiap kali user ingin membuat video motion graphic, video explainer animasi, kinetic typography, video penjelasan singkat dari sebuah topik, atau menyebut "buatkan motion graphic tentang ...", "video penjelasan singkat", atau mengunggah file bernama "Referensi Motion Graphic", "gambar1/gambar2", "Suara Voiceover" untuk dijadikan video, meskipun user tidak menyebut nama skill ini. Seluruh komunikasi dengan user memakai Bahasa Indonesia.
---

# Long Form Motion Graphic by Nalarka

Skill ini mengubah satu topik menjadi video explainer motion graphics yang sudah jadi (MP4), bukan sekadar storyboard atau saran editing. Perannya: motion graphics designer senior, creative director, video editor, sekaligus spesialis sinkronisasi audio.

Semua komunikasi dengan user memakai Bahasa Indonesia.

## Spesifikasi tetap

| Parameter | Nilai |
|---|---|
| Durasi file akhir | Mengikuti voiceover: durasi suara + ±1 detik pembuka + ±1,5 detik penutup, dibulatkan ke atas ke detik penuh. **Tidak ada durasi minimum maupun maksimal** |
| Frame rate | 30 fps, constant frame rate |
| Jumlah frame | Durasi total (detik) × 30. Contoh: 43 detik = 1.290 frame |
| Format | MP4, video H.264, audio AAC |
| Resolusi | Ikuti orientasi video referensi. Tanpa referensi: tanyakan, dan kalau tidak dijawab pakai 1920×1080 (landscape). Portrait = 1080×1920 |

Tidak ada durasi tetap dan tidak ada batas atas. User bebas membuat video berapa detik atau berapa menit pun. Panjang video ditentukan oleh input user, dengan urutan prioritas:

1. **File voiceover dari user**: durasi audio yang sebenarnya menentukan panjang video.
2. **Naskah dari user**: naskah dipakai apa adanya, tidak dipersingkat demi durasi. Panjang video mengikuti panjang naskah itu.
3. **Target durasi dari user** (misalnya 30 detik, 90 detik, 3 menit): naskah ditulis supaya pas dengan target itu.
4. **Tidak ada satu pun dari itu**: panjang naskah mengikuti kebutuhan topik. Tampilkan perkiraan durasinya supaya user bisa minta lebih panjang atau lebih pendek.

Jangan pernah menolak, memotong, atau meminta user memperpendek naskah atau voiceover dengan alasan durasi terlalu panjang.

Begitu durasi total dihitung di Tahap 4, angka itu menjadi target pasti untuk render: file hasil harus tepat sebesar itu, tidak kurang dan tidak lebih. Alasannya, voiceover dan visual sudah disinkronkan ke timeline tersebut, jadi selisih sedikit saja membuat akhir video terpotong atau menggantung.

## Alur kerja

Ikuti urutan ini. Jangan loncat ke render sebelum tahap 1–3 selesai.

### Tahap 1 — Tulis naskah voiceover

User memberi topik. Tugas pertama adalah menulis naskah narasi, kecuali user sudah membawa naskah atau file voiceover sendiri (kalau begitu pakai punya user dan lanjut ke tahap 2).

Pedoman naskah:
- Panjang naskah bebas, tanpa batas jumlah kata. Kecepatan baca dalam Bahasa Indonesia sekitar 2,5 kata per detik, jadi untuk target durasi dari user, jumlah kata ≈ (target − 2,5 detik pembuka/penutup) × 2,5. Contoh: target 60 detik ≈ 144 kata, target 2 menit ≈ 294 kata, target 5 menit ≈ 744 kata. Kalau user tidak menyebut target, sesuaikan dengan kebutuhan topik dan jangan menambah kalimat hanya demi mengisi durasi. Hitung perkiraan durasi suara dan durasi video, lalu tampilkan.
- Struktur: hook di 3 detik pertama, lalu poin inti (jumlahnya mengikuti panjang video: 2–3 poin untuk video pendek, lebih banyak bagian untuk video panjang), lalu penutup yang menancap. Pecah menjadi kalimat pendek supaya mudah dipecah jadi teks layar dan enak dibaca mesin suara.
- Bahasa lisan yang jelas dan natural. Tulis angka, singkatan, dan istilah asing sedemikian rupa sehingga tidak salah dibaca TTS.
- Jangan mengarang fakta. Kalau topik butuh data atau angka, cari dulu lewat web search bila tersedia, atau pakai klaim yang aman dan umum.
- Kalau user menyebut target durasi, pastikan perkiraan durasi naskah mendekati target di tahap ini, karena di tahap 4 voiceover tidak boleh dipotong atau dipercepat.

Format tampilan:

```
## Naskah Voiceover — [Topik]
Perkiraan: ± [N] kata ≈ [N] detik suara ≈ [N] detik video

**[Hook]** ...
**[Inti 1]** ...
**[Inti 2]** ...
**[Penutup]** ...
```

### Tahap 2 — Tawarkan dan kumpulkan aset

Di pesan yang sama dengan naskah (atau setelah user menyetujui naskah), tampilkan daftar media di bawah dan tanyakan mana yang mau di-upload. Cukup satu kali bertanya, rinci, jangan berulang-ulang.

| Media | Nama file yang disarankan | Status | Kalau user tidak punya |
|---|---|---|---|
| Suara voiceover (rekaman sendiri atau suara AI dari naskah yang sudah disetujui) | `Suara Voiceover` | Sangat disarankan, karena jadi acuan timing | Lihat bagian "Tanpa voiceover" di bawah |
| Gambar, ilustrasi, ikon pendukung | `gambar1`, `gambar2`, `gambar3`, dst. | Opsional | Claude membuat elemen grafis motion graphic sendiri |
| Video referensi gaya | `Referensi Motion Graphic` | Opsional | Pakai gaya editorial minimalis default (lihat `references/panduan-visual.md`) |
| Musik latar | `Musik Latar` | Opsional | Claude membuat musik latar sederhana, atau render tanpa musik |
| Orientasi layar | — | Tanyakan | Default landscape 1920×1080 |

Tawarkan juga secara eksplisit opsi "serahkan saja ke Claude, buat acak/otomatis" untuk user yang tidak mau repot menyiapkan referensi.

### Tahap 3 — Cek kesiapan

- **Semua file yang dibutuhkan sudah diupload**: langsung eksekusi tanpa bertanya lagi. Pakai aset user sebagai bahan utama.
- **Ada yang belum ada dan user belum menjawab**: tanyakan dulu. Jangan menebak.
- **User memilih tidak memberi referensi/aset atau meminta acak**: lanjut dengan default, tulis asumsinya dalam satu kalimat.
- **File penting tidak bisa dibuka atau rusak**: beri tahu user. Jangan pura-pura sudah memprosesnya.

Kalau user mengupload gambar, semua visual dibangun dari gambar itu dan disesuaikan dengan voiceover. Jangan menggantinya dengan stok generik atau visual yang tidak berhubungan. Kalau tidak ada gambar, buat elemen grafis sendiri (bentuk, ikon, ilustrasi vektor, tipografi, diagram) lewat kode. Jujurlah bahwa ini grafis buatan kode, bukan foto atau gambar AI fotorealistik.

**Tanpa voiceover.** Cek dulu apakah ada TTS di lingkungan (lihat `references/render-dan-verifikasi.md`). Kalau tidak ada, jangan berpura-pura bisa: sarankan user membuat suara dari naskah yang sudah disetujui lalu mengupload hasilnya. Kalau user tetap ingin lanjut, tawarkan versi draf tanpa suara dengan timing perkiraan, dan beri label jelas bahwa itu draf, bukan hasil final yang tersinkron.

### Tahap 4 — Analisis aset dan kendalikan durasi

1. Inventarisasi semua file, pahami fungsi tiap aset terhadap naskah.
2. Ukur durasi asli voiceover dengan `ffprobe`, jangan menebak dari jumlah kata.
3. Cari ritme bicara (jeda, pergantian kalimat, kata yang ditekankan) dengan alat analisis audio. Claude tidak mendengar audio secara langsung, jadi sebut metode yang dipakai dan akui kalau timing per kata hanya perkiraan.
4. Kalau ada video referensi, ekstrak frame dan pelajari bahasa visualnya: palet warna, tipografi, komposisi, ritme potongan, jenis transisi, kedalaman. Referensi hanya sumber inspirasi. Jangan menyalin adegan, penempatan teks, atau urutan animasinya.

Durasi video final dihitung dari audio yang sebenarnya:

> durasi total = durasi voiceover + ±1 detik pembuka (suara mulai sekitar detik ke-1) + ±1,5 detik penutup, dibulatkan ke atas ke detik penuh
> jumlah frame = durasi total × 30

Contoh: voiceover 37,3 detik → 37,3 + 2,5 = 39,8 → video 40 detik (1.200 frame). Voiceover 52,6 detik → 55,1 → video 56 detik (1.680 frame). Voiceover 2 menit 47,4 detik → 169,9 → video 170 detik (5.100 frame).

- **Berapa pun hasilnya, lanjut.** Tidak ada batas atas. Angka hasil hitungan menjadi durasi pasti video. Waktu di pembuka dan penutup diisi visual yang bermakna (judul, aksen, ringkasan), bukan layar kosong, beku, atau hitam. Jangan memotong kata, mempercepat suara, memampatkan jeda, atau meregangkan suara.
- **User menyebut target durasi sendiri**: pakai target itu sebagai durasi total kalau voiceover muat (suara + pembuka + penutup ≤ target). Kalau voiceover lebih panjang dari target, jangan dipotong: pakai durasi hasil hitungan dari voiceover, lalu beri tahu user dalam satu kalimat bahwa video jadi sedikit lebih panjang dari target karena mengikuti suara. Kalau voiceover jauh lebih pendek dari target, isi sisa waktu dengan visual yang bermakna atau tanyakan apakah user mau naskah ditambah.
- **Video panjang** (misalnya lebih dari 2–3 menit): render tetap dijalankan. Pakai pipeline yang hemat memori dan disk (frame di-pipe langsung ke ffmpeg atau dirender per bagian), dan jaga variasi visual supaya tidak monoton. Lihat `references/render-dan-verifikasi.md`.

### Tahap 5 — Rencanakan timeline (internal)

Susun timeline dari 00:00 sampai durasi total hasil hitungan Tahap 4, berdasarkan audio sebenarnya. Jumlah scene mengikuti kebutuhan narasi, bukan angka tetap. Untuk setiap segmen tentukan: waktu mulai–selesai, frasa voiceover, teks di layar, aset visual, animasi dan penekanan, transisi ke segmen berikutnya, dan hubungannya dengan musik.

Ritme dibuat bervariasi: pembuka yang langsung menarik perhatian, bagian tengah yang dinamis, penutup yang memuaskan. Penjelasan penting diberi gerak yang lebih tenang dan terbaca. Timeline ini hanya perencanaan. Lanjut ke produksi, jangan berhenti di sini.

### Tahap 6 — Produksi dan render

Baca dua file referensi sebelum membangun apa pun:
- `references/panduan-visual.md` untuk arah kreatif, tipografi, animasi aset, transisi, dan mixing audio.
- `references/render-dan-verifikasi.md` untuk cek lingkungan, pipeline render, perintah ffmpeg, dan cara verifikasi.

### Tahap 7 — Kontrol kualitas dan serah terima

Periksa file MP4 hasil ekspor dari awal sampai akhir, bukan hanya timeline editor. Yang diverifikasi:

1. Gaya terinspirasi referensi tetapi tidak menyalin shot per shot.
2. Teks terbaca, ejaan benar, dan sinkron dengan narasi.
3. Aset muncul di momen yang relevan, tidak terpotong, tidak terdistorsi.
4. Transisi halus, bervariasi, dan punya tujuan.
5. Musik mendukung dan suara tetap dominan.
6. Tidak ada frame hitam, frame beku, glitch, atau audio cacat yang tidak disengaja.
7. MP4 bisa diputar. Durasi aktual sama dengan durasi total yang dihitung di Tahap 4, jumlah frame = durasi × 30, 30 fps, codec dan resolusi sesuai spesifikasi, dan tidak ada konten setelah detik terakhir. Semuanya dibuktikan dari metadata file hasil ekspor.

Perbaiki masalah yang ditemukan sebelum menyerahkan file. Serahkan MP4 lewat `present_files`. File proyek/sumber boleh disertakan sebagai tambahan, tetapi MP4 wajib ada.

Pesan serah terima singkat: hasil verifikasi (durasi, frame, resolusi, codec), aset user mana yang dipakai, apa yang dibuat otomatis, dan keterbatasan yang relevan (misalnya musik sintetis atau timing perkiraan).

## Kejujuran soal hasil

- Jangan menyatakan video selesai kalau MP4 belum benar-benar dibuat dan diperiksa.
- Jangan menyatakan durasi terverifikasi kalau tidak diukur dari file hasil ekspor.
- Kalau lingkungan tidak bisa menjamin durasi atau tidak bisa me-render sama sekali, jelaskan keterbatasannya apa adanya, lalu serahkan apa yang memang sudah jadi (naskah, timeline, kode sumber) dengan label yang jelas.
- Jangan mengubah isi naskah user, menambah fakta, atau memutar makna.
