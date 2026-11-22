# Standar Minimum UI/UX & Animasi Santriverse

Berlaku untuk gaya apa pun yang dipilih member.

## Tata letak

- Mobile-first: cek 375px dan 1280px. Tidak ada scroll horizontal.
- Satu aksi utama per layar; aksi lain sekunder atau di menu.
- Hierarki jelas: judul, ringkasan, isi. Maksimal 2 ukuran judul per layar.
- Jarak konsisten dari skala token (4/8/12/16/24/32).

## Komponen & state

- Setiap data dari server punya 4 state: **loading** (skeleton), **kosong**
  (ajakan bertindak), **error** (pesan + coba lagi), **sukses**.
- Tombol menunjukkan proses (disable + label "Menyimpan…") dan tidak bisa
  diklik dua kali.
- Form: label terlihat, validasi di dekat field, pesan error manusiawi.

## Aksesibilitas

- Kontras teks minimal 4.5:1; fokus keyboard terlihat.
- Target sentuh minimal 44×44px di mobile.
- Ikon tanpa teks wajib punya label (`aria-label`).

## Animasi

- Durasi 150–250ms untuk interaksi, 250–400ms untuk modal/halaman.
- Easing keluar: `cubic-bezier(.2,.8,.2,1)`; hindari bounce di aplikasi kerja.
- Animasikan `transform` dan `opacity` saja.
- Hormati `prefers-reduced-motion`: matikan gerakan besar.
- Animasi harus menjelaskan sesuatu (muncul, berpindah, tersimpan), bukan hiasan.

## Rekomendasi gaya

Pilih gaya dari `hub_referensi`. Jika member ingin gaya yang tidak ada di
katalog, jelaskan cirinya dan beri contoh hanya dari sumber yang benar-benar
dibuka.
