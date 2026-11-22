# Katalog Referensi UI/UX Santriverse

Katalog ini dibaca MCP `santri-skills` lewat tool `hub_referensi`, digabung
dengan katalog pola aplikasi di GOOGLE-APPSCRIPT-SKILLS (id tidak boleh sama). AI agent
memakainya untuk memberi rekomendasi gaya UI/UX yang cocok dengan aplikasi
member, lengkap dengan link dan gambar referensi.

Isi utama ada di [`catalog.json`](catalog.json). Perubahan di sini langsung
dipakai member setelah cache SantriHub diperbarui; tidak perlu rilis aplikasi.

## Menambah atau mengubah gaya

Setiap gaya adalah satu objek di `styles`:

| Field | Isi |
|---|---|
| `id` | huruf kecil, angka, tanda `-` (contoh `neo-brutalism`) |
| `nama` | nama yang dibaca member |
| `ringkas` | satu kalimat penjelasan |
| `kata_kunci` | kata yang dipakai mencocokkan permintaan member (Indonesia + Inggris) |
| `cocok` / `hindari` | jenis aplikasi yang cocok / tidak cocok |
| `ciri` | ciri visual utama |
| `warna`, `tipografi`, `animasi` | arahan singkat |
| `cara_bangun` | cara membangunnya: `{ "monorepo": "…", "appscript": "…" }` |
| `pustaka` | komponen/animasi siap pakai: `{ "nama", "url", "catatan" }` |
| `contoh` | situs nyata: `{ "nama", "url", "catatan" }` |
| `galeri` | kumpulan inspirasi: `{ "nama", "url" }` |
| `gambar` | gambar contoh (lihat di bawah) |

Aturan: semua `url` wajib `https://` dan sudah dicek bisa dibuka. Jangan
memasukkan link yang belum pernah dibuka.

## Menambah gambar referensi

1. Simpan gambar di `design-references/images/<id-gaya>/`, contoh
   `images/minimalis/dashboard-kasir.webp` (WebP/PNG/JPG, maksimal ~500 KB).
2. Tambahkan ke `gambar` gaya itu:

   ```json
   { "file": "images/minimalis/dashboard-kasir.webp", "keterangan": "Dashboard kasir minimalis" }
   ```

   Atau gambar dari luar repo: `{ "url": "<link https ke gambar>", "keterangan": "…" }`.

`hub_referensi` mengubah `file` menjadi link `raw.githubusercontent.com` agar
AI agent dan member bisa membukanya. Pakai hanya gambar yang boleh Anda
bagikan (buatan sendiri, berlisensi, atau screenshot untuk referensi internal).
