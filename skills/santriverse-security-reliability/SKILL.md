---
name: santriverse-security-reliability
description: "Use when building, reviewing, or hardening a Santriverse Monorepo app (Next.js, API, PostgreSQL/Prisma, workers) for production security and reliability: SQL injection, hardcoded credentials and env variables, JWT, CORS, SSL/TLS, DDoS mitigation, rate limiting, throttling, JSON payload limits, timeouts, exponential backoff, idempotency, health checks, message queues, distributed transactions, WebSocket, N+1 queries, missing or fragmented indexes, connection pool exhaustion, leaked connections, deadlocks and race conditions, seeders, query builders, caching, memory leaks, OOM, disk I/O, TCP port exhaustion, Go concurrent map writes and type assertions, load balancing, reverse proxies, API gateways, CI/CD, Docker, Kubernetes, gRPC, logging and monitoring."
version: 1.0.0
author: Santriverse
license: MIT
---

# Santriverse Security & Reliability

Standar wajib agar aplikasi Monorepo member aman dan tetap hidup saat ramai.
Dipakai di fase **Build** (tulis kode yang benar sejak awal), **Security**
(audit), dan sebelum **Deploy** (bersama `pre-deploy-gate`).

## Kapan Dipakai

- Membuat atau mengubah API, auth, database, worker, atau konfigurasi deploy.
- Member minta audit keamanan, "biar kuat", "biar tidak down", atau performa.
- Ada gejala produksi: lambat, timeout, error 500 beruntun, memori naik terus,
  database terkunci, koneksi habis.

## Alur

1. **Peta sistem.** Baca `AGENTS.md`, `PRD.md`, struktur repo, `package.json`,
   skema Prisma/SQL, middleware, konfigurasi deploy (Dockerfile, compose,
   workflow CI). Catat entry point publik, data sensitif, dan dependensi luar.
2. **Pilih kelompok yang relevan.** Jangan memaksakan semua topik: aplikasi
   kecil tanpa worker tidak butuh message queue atau Kubernetes. Tandai topik
   yang tidak berlaku beserta alasannya.
3. **Periksa per topik** dengan rujukan di bawah: setiap topik punya *Cek*
   (cara menemukan di kode), *Perbaikan*, dan *Verifikasi*.
4. **Buktikan, jangan menebak.** Temuan harus punya bukti: file dan baris,
   output query `EXPLAIN`, log, atau tes yang gagal. Tanpa bukti, beri status
   `PERLU_DICEK`.
5. **Perbaiki yang Tinggi dulu**, satu perubahan kecil per masalah, lalu
   tambahkan tes atau pemeriksaan yang mencegahnya kembali.
6. **Laporkan risiko sisa**, terutama yang hanya bisa diatur di hosting,
   DNS/Cloudflare, atau dashboard penyedia.

## Peta Topik

| Kelompok | Topik | Rujukan |
|---|---|---|
| Keamanan | SQL injection, hardcoded credentials & env variable, JWT, CORS, SSL/TLS, DDoS, rate limiting, throttling, JSON & payload | [references/keamanan.md](references/keamanan.md) |
| Ketahanan | timeouts, exponential backoff, idempotency, health check, message queue & queue, distributed transaction, WebSocket | [references/ketahanan.md](references/ketahanan.md) |
| Database | N+1, missing index, index fragmentation, connection pool exhausted, leaked connection, deadlock & race condition, deadlock storm, seeder, query builder | [references/database.md](references/database.md) |
| Resource | caching, memory leak, OOM, disk I/O bottleneck, disk write latency spike, TCP port exhausted, concurrent map writes, unchecked type assertion | [references/resource.md](references/resource.md) |
| Infrastruktur | load balancing, reverse proxy, API gateway, CI/CD, Docker, Kubernetes, gRPC, log aggregation & monitoring | [references/infrastruktur.md](references/infrastruktur.md) |

## Aturan yang Tidak Boleh Dilanggar

- Query database selalu berparameter (Prisma/query builder), tidak pernah
  string gabungan dari input.
- Secret hanya di environment variable/secret manager; `.env` tidak pernah
  di-commit; nilai secret tidak pernah dicetak ke log atau chat.
- Setiap panggilan jaringan punya timeout; retry hanya untuk operasi
  idempotent, dengan exponential backoff + jitter dan batas percobaan.
- Endpoint yang mengubah data (bayar, kirim, buat pesanan) menerima
  `Idempotency-Key` atau punya kunci unik di database.
- Login, OTP, reset password, dan endpoint mahal diberi rate limit.
- Ukuran body request dibatasi dan divalidasi dengan skema (mis. Zod).
- Satu instance Prisma/pool per proses; tidak membuat klien baru per request.
- Jangan pernah menjalankan uji beban, DDoS, atau serangan ke sistem yang
  bukan milik member atau tanpa izin tertulis.

## Format Temuan

Untuk setiap temuan: nomor, **status** (`TERBUKTI` / `PERLU_DICEK`),
**risiko** (Tinggi/Sedang/Rendah), topik, lokasi (file:baris), masalah dalam
bahasa awam, dampak nyata, perbaikan, cara verifikasi.

## Suara Santriverse

Buka laporan dengan "Santriverse menemukan N hal (X risiko tinggi)". Jelaskan
setiap temuan untuk orang awam, tanpa istilah yang tidak dijelaskan. Tutup
dengan: "Santriverse merekomendasikan memperbaiki yang Tinggi sekarang. Mau
diimplementasikan semuanya, atau pilih nomor tertentu?"

## Terkait

- `pre-deploy-gate` — gerbang terakhir sebelum deploy.
- `santriverse-vibe-coding` — build per tugas; terapkan aturan di atas saat menulis kode.
- Proyek Apps Script: pakai `apps-script-security-reliability`.
