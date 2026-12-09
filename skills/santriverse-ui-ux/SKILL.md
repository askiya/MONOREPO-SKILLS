---
name: santriverse-ui-ux
description: "Use when designing or building the UI of a Santriverse monorepo app (Next.js + Tailwind CSS v4 + shadcn/ui): choosing one of 24 ready-to-use styles or a hub_referensi style and turning it into DESIGN.md tokens, setting up the design system, building pages and components with loading/empty/error/success states, dark mode, responsive layout, and accessibility. Pair with santriverse-motion for animation."
version: 1.1.0
author: Santriverse
license: MIT
---

# Santriverse UI/UX (Monorepo)

## Tujuan

UI yang terasa modern dan konsisten di setiap halaman: satu sistem token,
komponen yang sama dipakai ulang, semua state data jelas, nyaman di HP dan
desktop, dan bisa dipakai dengan keyboard.

## Stack bawaan

- **Next.js (App Router)** + **TypeScript**.
- **Tailwind CSS v4**: token di CSS (`@theme`), tanpa `tailwind.config.js`.
- **shadcn/ui**: komponen berbasis Radix yang disalin ke repo (bisa diubah).
- **lucide-react** untuk ikon, **next/font** untuk font, **next-themes** untuk
  mode gelap.
- Grafik: komponen chart shadcn (Recharts). Tabel: data table shadcn
  (TanStack Table).
- Animasi: skill `santriverse-motion`.

Jika proyek sudah memakai stack lain, ikuti `ARCHITECTURE.md` proyek.

## Workflow

1. **Ambil arah desain.** Kalau member belum punya desain, tawarkan 2–3 dari
   24 gaya di [references/gaya-tailwind.md](references/gaya-tailwind.md), lalu
   tunggu pilihannya. Pratinjau semua gaya: `templates/galeri-gaya.html`. Untuk
   link dan gambar contoh, panggil `hub_referensi` dengan `jenis="monorepo"`.
2. **Tulis `DESIGN.md`.** Token warna (peran, bukan nama warna), tipografi,
   radius, spacing, bayangan, durasi animasi, komponen inti, dan aturan 4 state
   data. Template: `hub_docs path="monorepo:templates/DESIGN.md"`.
3. **Pasang sistem desain.** `npx shadcn@latest init`, lalu salin token
   gaya dan jembatan shadcn ke `globals.css` (lihat
   `references/gaya-tailwind.md`, atau `references/ui-system.md` untuk gaya lain). Di monorepo,
   taruh komponen bersama di `packages/ui`.
4. **Bangun layout dulu.** Shell aplikasi (sidebar/top bar atau bottom nav),
   lalu halaman per alur PRD.
5. **Setiap data punya 4 state.** `loading.tsx` / skeleton, kosong dengan
   ajakan bertindak, `error.tsx` dengan coba lagi, sukses dengan toast.
6. **Responsif dan aksesibel.** Uji 375px dan 1280px, navigasi keyboard, fokus
   terlihat, kontras 4.5:1, mode gelap.
7. **Tambahkan animasi** dengan `santriverse-motion` setelah layout stabil.
8. **Verifikasi.** `lint`, `build`, cek visual di HP dan desktop, catat
   buktinya.

## Aturan

- Warna selalu lewat token (`bg-primary`, `text-muted-foreground`), bukan hex
  di komponen.
- Satu aksi utama per layar; aksi berbahaya pakai dialog konfirmasi.
- Tombol menunjukkan proses dan tidak bisa diklik dua kali.
- Form: label terlihat, validasi dekat field (zod), pesan error manusiawi.
- Jangan menyalin desain orang lain mentah-mentah; ambil polanya, cantumkan
  sumber inspirasi di `DESIGN.md`.
- Komponen dari Magic UI, Aceternity, atau galeri lain: cek lisensinya dan
  pasang lewat registry shadcn bila tersedia.

## Santriverse delivery

Sampaikan pilihan dengan suara Santriverse: "Santriverse merekomendasikan gaya
<gaya> untuk <aplikasi>, karena … Referensinya: <link>. Setuju?" Setelah
membangun: "Santriverse sudah menyusun N halaman dengan sistem desain yang
sama. Bukti: <screenshot/hasil build>. Lanjut ke animasi?"

## Hasil

`DESIGN.md`, token di `globals.css`, komponen shadcn yang dipakai, layout
aplikasi, halaman dengan 4 state data, mode gelap, dan bukti uji responsif.

## Referensi

- `references/gaya-tailwind.md`: 24 gaya siap pakai, token terang dan gelap,
  jembatan shadcn/ui, susunan, ciri khas, dan format `DESIGN.md`.
- `references/ui-system.md`: token Tailwind v4, mode gelap, pola halaman.
