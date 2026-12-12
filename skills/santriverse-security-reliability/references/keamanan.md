# Keamanan

Setiap topik: **Risiko** → **Cek** (cara menemukan di kode) → **Perbaikan** → **Verifikasi**.

## SQL injection

- **Risiko:** input pengguna ikut menjadi perintah SQL; data bisa dibaca, diubah, atau dihapus.
- **Cek:** cari `$queryRawUnsafe`, `$executeRawUnsafe`, `sql.raw`, template string berisi `${` di dalam SQL, dan `ORDER BY`/nama kolom dari query string.
- **Perbaikan:** pakai Prisma biasa atau `` prisma.$queryRaw`... ${nilai}` `` (berparameter). Nama kolom/arah urut diambil dari allowlist, bukan langsung dari input.

  ```ts
  const SORT = { nama: 'name', dibuat: 'createdAt' } as const;
  const key = SORT[req.query.sort as keyof typeof SORT] ?? 'createdAt';
  await prisma.user.findMany({ orderBy: { [key]: 'desc' } });
  ```
- **Verifikasi:** tes dengan input `' OR 1=1 --` mengembalikan 400 atau hasil kosong, bukan semua baris.

## Hardcoded credentials & environment variable

- **Risiko:** key/password di kode bocor lewat repo, build, atau bundle browser.
- **Cek:** cari pola `sk_`, `AKIA`, `eyJ`, `password =`, `apiKey:`, URL database berisi `user:pass@`; cek `.env*` tidak tracked (`git ls-files | grep .env`); variabel `NEXT_PUBLIC_*` tidak berisi secret.
- **Perbaikan:** baca dari `process.env`, validasi saat start (Zod) agar aplikasi gagal cepat bila kurang; sediakan `.env.example` berisi nama saja. Key yang sudah pernah ter-commit wajib di-rotate, menghapus dari riwayat saja tidak cukup.

  ```ts
  export const env = z.object({ DATABASE_URL: z.string().url(), JWT_SECRET: z.string().min(32) }).parse(process.env);
  ```
- **Verifikasi:** `git grep -nE "sk_live|AKIA|BEGIN PRIVATE KEY"` kosong; build gagal dengan pesan jelas bila env wajib hilang.

## JWT (JSON Web Token)

- **Risiko:** token dipalsukan (`alg: none`, secret lemah), tidak kedaluwarsa, atau dicuri dari `localStorage`.
- **Cek:** library verifikasi menetapkan algoritma; ada `exp`; `iss`/`aud` dicek; token disimpan di mana; ada cara mencabut sesi.
- **Perbaikan:** `jwtVerify(token, key, { algorithms: ['HS256'], issuer, audience })` (atau RS256/EdDSA untuk banyak layanan). Access token pendek (5–15 menit) + refresh token yang bisa dicabut di database. Simpan di cookie `HttpOnly; Secure; SameSite=Lax`. Jangan menaruh data sensitif di payload: JWT hanya ditandatangani, tidak dienkripsi.
- **Verifikasi:** token dengan signature diubah, `alg: none`, atau `exp` lewat ditolak 401.

## CORS policy

- **Risiko:** `Access-Control-Allow-Origin: *` bersama cookie/kredensial membuka API untuk situs lain.
- **Cek:** konfigurasi `cors()`/header di middleware; apakah origin dari request dipantulkan apa adanya.
- **Perbaikan:** allowlist origin eksplisit dari env; `credentials: true` hanya dengan origin spesifik; batasi method dan header. CORS bukan pengganti auth: server tetap memeriksa sesi.
- **Verifikasi:** request dengan `Origin: https://evil.example` tidak mendapat header `Access-Control-Allow-Origin`.

## SSL/TLS

- **Risiko:** data dan cookie terbaca di jaringan; sertifikat kedaluwarsa membuat situs mati.
- **Cek:** HTTP dialihkan ke HTTPS; header `Strict-Transport-Security`; koneksi database memakai `sslmode=require`; tidak ada `rejectUnauthorized: false` atau `NODE_TLS_REJECT_UNAUTHORIZED=0`.
- **Perbaikan:** TLS di reverse proxy/Cloudflare (mode Full strict), perpanjangan otomatis (Let's Encrypt), HSTS setelah HTTPS stabil, TLS 1.2+.
- **Verifikasi:** `curl -I http://domain` → 301 ke https; SSL Labs minimal A; pemantau kedaluwarsa sertifikat aktif.

## DDoS attack mitigation

- **Risiko:** banjir request membuat server atau tagihan meledak.
- **Cek:** apakah trafik lewat CDN/proxy (Cloudflare); endpoint mahal (pencarian, export, AI, upload) tanpa batas; ada autoscaling tanpa batas biaya.
- **Perbaikan:** taruh di belakang Cloudflare (proxy aktif, WAF, Bot Fight, rate limiting rules); batasi ukuran body dan waktu proses; cache halaman publik; antrikan pekerjaan berat; tetapkan batas maksimum instance dan anggaran. Sembunyikan IP asli server (firewall hanya menerima IP Cloudflare).
- **Verifikasi:** konfigurasi diperiksa di dashboard. **Jangan** melakukan uji DDoS sendiri; uji beban ringan hanya ke staging milik member dengan izin.

## Rate limiting

- **Risiko:** brute force login/OTP, scraping, biaya API pihak ketiga membengkak.
- **Cek:** endpoint login, register, OTP, reset password, kirim email/WA, AI, dan webhook publik tanpa limiter.
- **Perbaikan:** limiter berbasis Redis/Upstash (sliding window atau token bucket), kunci per IP **dan** per akun; balas `429` dengan `Retry-After`. Limiter di memori hanya untuk satu instance: tidak berlaku saat ada banyak instance/serverless.
- **Verifikasi:** tes mengirim N+1 request dalam jendela waktu → request terakhir 429.

## Throttling

- **Risiko:** satu pengguna/tenant menghabiskan kapasitas milik semua.
- **Cek:** pekerjaan berat (export, import, kirim massal) tanpa kuota per pengguna; panggilan ke API luar tanpa batas laju sendiri.
- **Perbaikan:** kuota per pengguna/tenant (mis. 3 export bersamaan), antrean dengan konkurensi terbatas, dan pembatas laju keluar agar sesuai kuota API pihak ketiga. Bedanya dengan rate limiting: throttling memperlambat/mengantrikan, bukan langsung menolak.
- **Verifikasi:** 10 export serentak dari satu akun → hanya kuota yang jalan, sisanya menunggu.

## JSON & payload

- **Risiko:** body raksasa menghabiskan memori; field tak terduga menimpa data (mass assignment); JSON rusak membuat server crash.
- **Cek:** batas ukuran body (`express.json({ limit })`, `bodySizeLimit` Next.js); `prisma.x.update({ data: req.body })` langsung; parsing tanpa try/catch.
- **Perbaikan:** batasi ukuran (mis. 100 KB untuk JSON, upload lewat presigned URL ke object storage); validasi dengan skema `.strict()` dan pilih field eksplisit; balas 400 dengan pesan aman untuk JSON rusak.

  ```ts
  const Input = z.object({ nama: z.string().max(100), email: z.string().email() }).strict();
  const data = Input.parse(await req.json());
  ```
- **Verifikasi:** body 5 MB → 413; field `role: "admin"` tambahan → 400.
