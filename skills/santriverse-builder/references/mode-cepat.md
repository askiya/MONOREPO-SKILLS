# Mode Cepat (Awam / Non-IT — Jalur MVP Instan Monorepo)

Mode Cepat dirancang untuk member yang ingin membangun MVP aplikasi web modern (Next.js + Tailwind v4 + shadcn/ui) secara ringkas tanpa harus melewati 7 gerbang dokumen teknis satu per satu.

> **Prinsip Santriverse:** Cepat bukan berarti asal jadi. Standar kualitas (UI rapi anti-slop, dark/light mode, 4 state data, zero hardcoded secret di kode, build & typecheck lolos) **tetap dijalankan otomatis di balik layar**.

---

## Kapan Mode Cepat Aktif

- `hub_status` (dari MCP `santrihub`) atau `~/.santrihub/profile-active.json` bernilai `mode: "fast"`.
- Member memilih **⚡ Mode Cepat** di sidebar **Santri Code** atau Dashboard **SantriHub**.
- Member menjawab **"Mode Cepat"** pada Langkah 0.

---

## Alur 3 Langkah Ringkas

### Langkah 1 — Wawancara Pilihan Singkat (Maks 4 Pertanyaan)

Tanyakan **sekaligus dalam 1 pesan ringkas** berbentuk pilihan (A/B/C):

1. **Produk apa yang mau dibuat & target penggunanya?** *(jika belum disebut)*
2. **Kebutuhan data & login:**
   - **A.** Landing page / profil / katalog statis (tanpa login)
   - **B.** Web app + database & login (mis. Supabase / PostgreSQL)
3. **3–5 fitur utama versi pertama** *(Santriverse siapkan rekomendasi bawaan, member tinggal setuju atau sesuaikan)*
4. **Suasana tampilan:**
   - **A.** Bersih & korporat (Minimalis / Bento)
   - **B.** Hangat & komunitas (Editorial / Islami modern)
   - **C.** Berani & kreatif (High-contrast / SaaS modern)

> Jika di folder proyek sudah ada `PRD.md`, `DESIGN.md`, atau `ARCHITECTURE.md` (mis. dibuat dari Tab **Studio PRD** di Santri Code), langsung pakai dokumen tersebut dan lompat ke Langkah 2 tanpa mengulang wawancara.

---

### Langkah 2 — Bangun MVP End-to-End

1. Muat `santriverse-ui-ux` dan `santriverse-motion` bila perlu, lalu bangun halaman, komponen, dan alur utama langsung bisa dijalankan lokal (`npm run dev`).
2. Pastikan semua halaman memiliki 4 state data (loading, kosong, error, sukses), mobile-responsive, dan menghormati `prefers-reduced-motion`.
3. Simpan semua kunci API/secret di `.env.local` (dan tulis `.env.example` tanpa nilai rahasia).

---

### Langkah 3 — Cek Keamanan, Build & Panduan Rilis

1. Jalankan verifikasi nyata secara otomatis di balik layar: typecheck (`tsc --noEmit` / lint), `npm run build`, dan cek keamanan dasar (tidak ada secret di kode klien, validasi input, auth di server).
2. Laporkan ringkas hasil uji & cara melihat pratinjau lokal.
3. Tawarkan bantuan rilis (`pre-deploy-gate`) ke Vercel / Cloudflare / VPS hanya setelah member memberi izin eksplisit:
   > *"Santriverse sudah menyelesaikan MVP **<Nama Aplikasi>** dan memastikan build lolos bersih. Mau saya bantu cek kesiapan & panduan deploy online sekarang? (Ya / Uji lokal dulu)"*
