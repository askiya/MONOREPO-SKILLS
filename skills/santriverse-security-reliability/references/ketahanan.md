# Ketahanan

Setiap topik: **Risiko** → **Cek** → **Perbaikan** → **Verifikasi**.

## Timeouts

- **Risiko:** satu layanan luar yang lambat menahan semua request sampai server kehabisan worker/koneksi.
- **Cek:** `fetch`/axios tanpa `signal`/`timeout`; query tanpa `statement_timeout`; transaksi Prisma tanpa `timeout`; fungsi serverless tanpa batas durasi.
- **Perbaikan:** setiap panggilan keluar punya batas, dan batas dalam lebih pendek dari batas luar (proxy 60 dtk > handler 30 dtk > fetch 10 dtk).

  ```ts
  const res = await fetch(url, { signal: AbortSignal.timeout(10_000) });
  ```
  Postgres: `ALTER ROLE app SET statement_timeout = '15s';` dan `idle_in_transaction_session_timeout`.
- **Verifikasi:** mock layanan yang tidak pernah membalas → handler gagal rapi setelah batas, tidak menggantung.

## Exponential backoff

- **Risiko:** retry langsung dan serentak memperparah gangguan (thundering herd).
- **Cek:** loop retry tanpa jeda, tanpa batas, atau me-retry error 4xx.
- **Perbaikan:** retry hanya untuk error sementara (timeout, 429, 502/503/504) dan operasi idempotent; jeda `base * 2^n` + jitter acak, batas percobaan dan batas total waktu; hormati `Retry-After`.

  ```ts
  for (let n = 0; n < 5; n++) {
    try { return await call(); } catch (e) {
      if (!isTransient(e) || n === 4) throw e;
      await sleep(Math.min(30_000, 500 * 2 ** n) * (0.5 + Math.random()));
    }
  }
  ```
- **Verifikasi:** tes dengan layanan yang gagal 2x lalu sukses → berhasil di percobaan ke-3; error 400 tidak di-retry.

## Idempotency

- **Risiko:** klik ganda, retry jaringan, atau webhook terkirim dua kali → pesanan/pembayaran ganda.
- **Cek:** endpoint POST yang membuat transaksi; handler webhook payment; job queue yang bisa diulang.
- **Perbaikan:** klien mengirim header `Idempotency-Key` (UUID); server menyimpan kunci + hasil dengan `UNIQUE` lalu mengembalikan hasil yang sama untuk kunci yang sama. Webhook: simpan `event_id` unik dan lewati yang sudah diproses. Job: desain agar dijalankan dua kali hasilnya sama (upsert, bukan insert).
- **Verifikasi:** kirim request yang sama dua kali paralel → hanya satu baris tercipta.

## Health check

- **Risiko:** load balancer terus mengirim trafik ke instance yang rusak; masalah baru ketahuan dari keluhan pengguna.
- **Cek:** ada endpoint `/health` (atau `/api/health`); apakah dipakai oleh platform/pemantau.
- **Perbaikan:** dua jenis: **liveness** (`/health/live`, proses hidup, tanpa cek dependensi) dan **readiness** (`/health/ready`, cek database dengan `SELECT 1` ber-timeout pendek). Jangan bocorkan versi/detail internal; pasang pemantau uptime luar (UptimeRobot, Better Stack).
- **Verifikasi:** matikan database di staging → readiness 503, liveness tetap 200.

## Message queue & queue

- **Risiko:** pekerjaan berat (email massal, PDF, AI, impor) di dalam request membuat timeout dan hilang bila server restart.
- **Cek:** request yang memproses ratusan item atau memanggil layanan lambat secara sinkron.
- **Perbaikan:** request hanya mencatat pekerjaan lalu membalas 202; worker memprosesnya dari antrean (BullMQ + Redis, pg-boss di Postgres, Cloudflare Queues, QStash). Wajib: retry dengan backoff, **dead-letter queue** untuk yang terus gagal, job idempotent, batas konkurensi, dan pemantauan panjang antrean.
- **Verifikasi:** matikan worker, kirim job, nyalakan lagi → job tetap diproses sekali.

## Distributed transaction

- **Risiko:** satu langkah sukses, langkah lain gagal (uang terpotong tapi pesanan tidak tercatat), karena database dan layanan luar tidak bisa di-commit bersama.
- **Cek:** kode yang menulis ke database lalu memanggil API luar (atau sebaliknya) tanpa penanganan gagal di tengah.
- **Perbaikan:** hindari two-phase commit. Pakai **transactional outbox** (tulis data + event ke tabel `outbox` dalam satu transaksi; worker mengirim event) atau **saga** (setiap langkah punya aksi kompensasi). Status eksplisit (`PENDING` → `PAID` → `FULFILLED`) dan rekonsiliasi berkala.
- **Verifikasi:** simulasikan crash setelah commit database → event tetap terkirim saat worker jalan.

## WebSocket

- **Risiko:** koneksi tanpa auth, pesan tanpa validasi, koneksi menumpuk tanpa batas, origin asing bisa terhubung.
- **Cek:** handshake memeriksa sesi dan `Origin`; validasi pesan; batas ukuran pesan; heartbeat; batas koneksi per pengguna.
- **Perbaikan:** autentikasi saat handshake (cookie/token jangka pendek), allowlist origin, validasi skema setiap pesan, `maxPayload`, ping/pong untuk memutus koneksi mati, otorisasi per channel/room. Banyak instance: pakai pub/sub (Redis) atau layanan terkelola (Supabase Realtime, Pusher, Ably). Klien reconnect dengan backoff.
- **Verifikasi:** koneksi tanpa sesi ditolak; pesan 10 MB diputus; klien yang mati tidak menumpuk.
