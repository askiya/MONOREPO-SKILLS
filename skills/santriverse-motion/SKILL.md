---
name: santriverse-motion
description: "Use when adding animation to a Santriverse monorepo app (Next.js + React): Motion for React (formerly Framer Motion) for component, presence, layout and gesture animation; Tailwind CSS v4 with tw-animate-css for simple transitions; GSAP with @gsap/react, ScrollTrigger and SplitText for scroll storytelling; Lenis for smooth scrolling. Picks the right tool, keeps motion purposeful, fast, and reduced-motion safe."
version: 1.0.0
author: Santriverse
license: MIT
---

# Santriverse Motion (Monorepo)

## Tujuan

Animasi yang membuat aplikasi terasa hidup dan modern, tapi selalu punya
fungsi: menunjukkan perubahan, menjaga orientasi, mengonfirmasi aksi, atau
menarik perhatian ke langkah berikutnya. Cepat di HP, aman untuk pengguna yang
memilih reduced motion.

## Pilih alat

| Kebutuhan | Pakai |
|---|---|
| Hover, fokus, buka/tutup sederhana | **Tailwind** `transition` + **tw-animate-css** (`animate-in fade-in slide-in-from-bottom-2`) |
| Komponen muncul/hilang, daftar, modal, tab, gesture, layout berpindah | **Motion for React** (`motion/react`, dulu Framer Motion) |
| Scroll storytelling, teks pecah per baris, timeline panjang, pin | **GSAP** + `@gsap/react` + ScrollTrigger / SplitText |
| Scroll halus halaman panjang (landing) | **Lenis** (`lenis/react`) |
| Komponen animasi siap pakai | Magic UI, Aceternity UI, React Bits (cek lisensi, pasang lewat registry shadcn bila ada) |

Aplikasi kerja (dashboard, form, kasir): Tailwind + Motion. Landing dan profil:
boleh GSAP + Lenis.

## Workflow

1. Baca gaya dan aturan animasi di `DESIGN.md`; tetapkan token durasi
   (150/250/400 ms), easing, jarak, dan stagger.
2. Pasang paket yang dibutuhkan saja (`motion`, `gsap @gsap/react`, `lenis`,
   `tw-animate-css`).
3. Pasang `MotionConfig reducedMotion="user"` di provider client.
4. Terapkan per tujuan: feedback (press/hover), state (muncul/hilang), layout
   (pindah posisi), scroll (landing saja).
5. Jaga bundle: `LazyMotion` + `m` untuk Motion, impor GSAP hanya di komponen
   yang memakai, `next/dynamic` untuk efek berat.
6. Uji di HP kelas menengah, dengan reduced motion aktif, dan cek Lighthouse
   (INP, CLS) tidak memburuk.

## Aturan

- Animasikan `transform` dan `opacity`; hindari animasi `width`, `height`,
  `top`, blur besar.
- Komponen beranimasi adalah Client Component (`"use client"`), atau impor
  `motion/react-client` dari Server Component.
- Satu momen animasi utama per layar; jangan menunda pengguna bekerja.
- Animasi keluar antar halaman di App Router tidak selalu andal; utamakan
  animasi masuk (`template.tsx`) dan animasi di dalam halaman.
- Bersihkan animasi GSAP lewat `useGSAP` (otomatis saat unmount).

## Santriverse delivery

Tawarkan tingkat animasi sebelum membangun: "Santriverse merekomendasikan
animasi **Tenang** untuk dashboard (transisi halus, feedback tombol) dan
**Ekspresif** untuk landing (teks muncul per baris, reveal saat scroll). Mau
pakai yang mana?" Setelahnya laporkan animasi yang ditambahkan dan bukti uji.

## Hasil

Pilihan library beserta alasannya, token animasi, provider, komponen
beranimasi, perilaku reduced motion, dampak ke bundle/Lighthouse, dan bukti uji
di HP.

## Referensi

- `references/motion-recipes.md`: kode siap pakai Motion, Tailwind, GSAP, Lenis.
