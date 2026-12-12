# Infrastruktur

Setiap topik: **Risiko** → **Cek** → **Perbaikan** → **Verifikasi**. Pilih yang sesuai skala: aplikasi kecil di Vercel/Coolify tidak perlu Kubernetes.

## Load balancing

- **Risiko:** satu server menanggung semua trafik; saat mati, aplikasi mati.
- **Cek:** jumlah instance; apakah aplikasi menyimpan state di memori/disk lokal (sesi, upload, rate limit) sehingga rusak bila diperbanyak.
- **Perbaikan:** buat aplikasi stateless (sesi di database/Redis atau cookie bertanda tangan, file di object storage) agar bisa diperbanyak; load balancer dengan health check readiness; hindari sticky session kecuali untuk WebSocket.
- **Verifikasi:** matikan satu instance di staging → pengguna tidak terputus.

## Reverse proxy

- **Risiko:** server aplikasi terbuka langsung ke internet; IP klien salah terbaca; header keamanan tidak ada.
- **Cek:** port aplikasi (3000) bisa diakses publik; konfigurasi `trust proxy`; header `X-Forwarded-For` dipercaya dari siapa saja.
- **Perbaikan:** Nginx/Caddy/Traefik (Coolify memakai Traefik) di depan: TLS, kompresi, batas body, timeout, header keamanan (HSTS, CSP, `X-Content-Type-Options`). Aplikasi hanya mendengar di jaringan internal; `trust proxy` hanya untuk proxy yang dikenal, agar rate limit per IP tidak bisa diakali.
- **Verifikasi:** port aplikasi tertutup dari luar; IP klien di log benar.

## API gateway

- **Risiko:** setiap layanan mengulang auth, rate limit, dan logging dengan cara berbeda.
- **Cek:** ada banyak layanan backend yang diakses langsung oleh klien.
- **Perbaikan:** satu pintu masuk (Cloudflare, Kong, AWS API Gateway, atau route handler Next.js sebagai BFF) untuk auth, rate limit, CORS, validasi ukuran, dan request ID. Layanan di belakangnya tetap memeriksa otorisasi sendiri (jangan percaya buta pada gateway). Untuk satu aplikasi Next.js, middleware sudah cukup: gateway terpisah belum perlu.
- **Verifikasi:** request tanpa token ditolak di gateway; layanan internal tidak bisa diakses langsung dari internet.

## CI/CD

- **Risiko:** kode rusak atau berisi secret masuk produksi; deploy manual tidak bisa diulang.
- **Cek:** workflow `.github/workflows`; apakah test, lint, typecheck, build berjalan di setiap PR; secret di workflow; izin `GITHUB_TOKEN`.
- **Perbaikan:** pipeline: install terkunci (`pnpm install --frozen-lockfile`) → lint → typecheck → test → build → audit dependency → deploy hanya dari branch utama. Secret di GitHub Secrets, `permissions:` minimal, action di-pin ke versi/SHA, migrasi database sebagai langkah terpisah yang aman. Simpan cara rollback.
- **Verifikasi:** PR dengan tes gagal tidak bisa di-merge/deploy.

## Docker

- **Risiko:** image besar berisi secret/devDependencies, berjalan sebagai root, tidak bisa dibangun ulang sama persis.
- **Cek:** `Dockerfile` menyalin `.env`; tidak ada `.dockerignore`; `FROM node:latest`; tidak ada `USER`; tidak ada `HEALTHCHECK`.
- **Perbaikan:** multi-stage build (Next.js `output: 'standalone'`), base image ber-versi (`node:22-alpine`), `.dockerignore` berisi `.env*`, `node_modules`, `.git`; `USER node`; `HEALTHCHECK`; secret lewat env saat runtime, bukan `ARG`/`COPY`; batas memori/CPU di compose.
- **Verifikasi:** `docker history` tidak memuat secret; container berjalan sebagai non-root.

## Kubernetes

- **Risiko:** pod tanpa batas resource saling memakan; restart beruntun tanpa diketahui; secret terbuka.
- **Cek:** `resources.requests/limits`, `livenessProbe`/`readinessProbe`, jumlah replika, `PodDisruptionBudget`, Secret vs ConfigMap.
- **Perbaikan:** requests/limits untuk setiap container, probe ke endpoint health, minimal 2 replika + HPA, Secret (idealnya dari secret manager), NetworkPolicy, `securityContext` non-root dan read-only filesystem, rolling update. Untuk skala member pada umumnya, Coolify/Docker Compose cukup; Kubernetes hanya bila tim siap mengoperasikannya.
- **Verifikasi:** `kubectl describe` menunjukkan probe dan limit; hapus satu pod → trafik tetap jalan.

## gRPC

- **Risiko:** layanan internal terbuka tanpa TLS/auth; panggilan tanpa deadline menggantung; perubahan `.proto` merusak klien lama.
- **Cek:** server gRPC memakai kredensial insecure di luar jaringan lokal; panggilan tanpa deadline; field `.proto` dihapus/diubah nomornya.
- **Perbaikan:** TLS/mTLS antar layanan, auth lewat metadata, deadline di setiap panggilan, retry policy hanya untuk method idempotent, health checking protocol gRPC, kompatibilitas `.proto` (tambah field baru, jangan pakai ulang nomor; `reserved`). Untuk browser, pakai REST/gRPC-Web lewat gateway.
- **Verifikasi:** klien versi lama tetap bisa memanggil setelah perubahan skema.

## Log aggregation & monitoring

- **Risiko:** error tidak ketahuan sampai pengguna mengeluh; log tersebar dan tidak bisa dicari; log berisi data pribadi/secret.
- **Cek:** `console.log` acak tanpa struktur; tidak ada error tracking; password/token/NIK ikut di log; tidak ada alert.
- **Perbaikan:** log terstruktur JSON (pino) dengan `requestId`, level, dan redaksi field sensitif (`redact: ['req.headers.authorization', '*.password']`); kumpulkan ke satu tempat (Better Stack, Grafana Loki, Axiom); error tracking (Sentry); metrik dasar (latensi p95, error rate, CPU/memori, koneksi DB, panjang antrean) dengan alert ke Telegram/email; pemantau uptime.
- **Verifikasi:** picu error di staging → muncul di dashboard dengan `requestId` dan alert terkirim; log tidak memuat secret.
