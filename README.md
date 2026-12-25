# BGG Video Maker

Alat untuk tim Bandung Good Guide: upload voice over, footage, dan foto lama, pilih gaya (Zine BGG, Arsip Collage, Fakta Kilat, Satu Foto) dan platform (Instagram Reels, TikTok, YouTube Shorts, YouTube 16:9), lalu render dan download video utuh.

- Semua diproses di Chrome laptop pengguna. Tidak ada server, file tidak diunggah ke mana pun (kecuali transkrip opsional lewat Gemini API key milik pengguna).
- Buka `index.html` lewat GitHub Pages, atau download file ini lalu buka langsung di Chrome.
- Render berjalan real-time (sepanjang durasi video). Biarkan tab tetap terbuka di depan.

## Link per orang
- Sapaan: `?nama=Acil&sapa=Kang`
- Kode Gemini untuk subtitle otomatis: tambahkan `&k=KODE_GEMINI` (disimpan di browser orang itu, lalu dihapus dari alamat). Siapa pun yang dapat link ini bisa memakai kode tersebut.

## Musik
`music/` berisi 29 lagu dari FreePD (freepd.com, lisensi CC0 / public domain: bebas dipakai, termasuk komersial, tanpa wajib kredit), dikelompokkan per gaya. Daftar di `music/music.json`.

## Efek suara
`sfx/` berisi efek suara pendek (woosh transisi, kertas, pop/UI, ketikan, klik, hit) dari folder Drive SFX BGG, terdaftar di `sfx/sfx.json`. Dalam satu video tidak ada satu pun file suara yang dipakai dua kali; kalau stoknya habis, momen itu dibiarkan tanpa suara. Tambah suara baru di folder Drive, lalu minta Claude memperbarui `sfx/`.

Font tulisan: Avenir kalau terpasang di komputer (Mac), selain itu Nunito Sans Black (pengganti gratis yang paling mirip logo BGG).
