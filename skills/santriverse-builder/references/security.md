# Standar Minimum Security Santriverse

Laporkan temuan sebagai daftar bernomor: **risiko** (Tinggi/Sedang/Rendah),
apa masalahnya dalam bahasa awam, dampaknya, dan perbaikannya. Tutup dengan
pertanyaan apakah semua perbaikan diimplementasikan.

## Selalu cek

1. **Otorisasi di server** — setiap aksi mengecek siapa penggunanya dan apa
   perannya. Menyembunyikan tombol di UI bukan pengamanan.
2. **Secret** — token, API key, password, ID sensitif hanya di environment
   variable / Script Properties; tidak di kode, log, atau repo.
3. **Validasi input** — tipe, panjang, format, dan daftar nilai yang diizinkan,
   di server.
4. **Output aman** — data pengguna di-escape sebelum masuk HTML; tanpa
   `innerHTML` dari input mentah.
5. **Sesi & login** — cookie `HttpOnly`, `Secure`, `SameSite`; logout
   menghapus sesi; rate limit di login.
6. **Data pribadi** — kumpulkan seperlunya, batasi siapa yang bisa melihat.
7. **Pembayaran** — verifikasi signature webhook, cocokkan nominal & referensi,
   idempotent.
8. **Error** — pesan ke pengguna umum; detail teknis hanya di log server.
9. **Dependency** — versi terkunci, tanpa paket yang tidak dipakai.
10. **Header** (web) — CSP, `X-Content-Type-Options`, HTTPS.

## Rujukan per jenis proyek

- **Apps Script:** skill `apps-script-security` (identitas eksekusi, scope
  OAuth, `doGet`/`doPost`, Script Properties, LockService).
- **Keandalan & keamanan produksi** (rate limit, timeout, backoff, idempotency,
  N+1, index, connection pool, race condition, caching, CI/CD, Docker, dll.):
  skill `santriverse-security-reliability` (Monorepo) atau
  `apps-script-security-reliability` (Apps Script).
- **Monorepo:** `monorepo:checklists/keamanan.md`,
  `monorepo:docs/14-keamanan-secret/01-keamanan-secret.md`,
  `monorepo:docs/14-keamanan-secret/02-hardening-aplikasi-web.md`.
