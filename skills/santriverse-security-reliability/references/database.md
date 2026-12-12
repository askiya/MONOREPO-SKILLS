# Database (PostgreSQL + Prisma)

Setiap topik: **Risiko** → **Cek** → **Perbaikan** → **Verifikasi**.

## N+1 query problem

- **Risiko:** 1 query daftar + N query per baris; halaman 100 baris = 101 query, lambat saat data tumbuh.
- **Cek:** `await` query di dalam `for`/`map`; relasi diambil per item; log query Prisma (`log: ['query']`) menunjukkan pola berulang.
- **Perbaikan:** ambil sekaligus dengan `include`/`select` relasi, atau `findMany({ where: { id: { in: ids } } })` lalu gabung di memori; GraphQL pakai DataLoader.

  ```ts
  const kelas = await prisma.kelas.findMany({ include: { santri: { select: { id: true, nama: true } } } });
  ```
- **Verifikasi:** hitung query per request di tes (event `query` Prisma) → konstan, tidak bertambah per baris.

## Missing database indexes

- **Risiko:** sequential scan pada tabel besar; query yang tadinya 5 ms jadi detik.
- **Cek:** kolom di `WHERE`, `JOIN`, `ORDER BY`, dan foreign key tanpa `@@index`; `EXPLAIN ANALYZE` menunjukkan `Seq Scan` pada tabel besar; `pg_stat_statements` untuk query terlambat.
- **Perbaikan:** `@@index([tenantId, createdAt])` sesuai urutan filter → urut; indeks unik untuk aturan bisnis; di produksi buat dengan `CREATE INDEX CONCURRENTLY` lewat migrasi SQL agar tabel tidak terkunci. Jangan mengindeks semua kolom: setiap indeks memperlambat tulis.
- **Verifikasi:** `EXPLAIN ANALYZE` sebelum/sesudah menunjukkan `Index Scan` dan waktu turun.

## Database index fragmentation

- **Risiko:** indeks dan tabel membengkak (bloat) setelah banyak UPDATE/DELETE; query melambat dan disk penuh.
- **Cek:** `pg_stat_user_tables` (`n_dead_tup`, `last_autovacuum`); ukuran indeks dibanding jumlah baris; extension `pgstattuple`.
- **Perbaikan:** pastikan autovacuum aktif dan disetel untuk tabel sibuk; `REINDEX INDEX CONCURRENTLY` di jam sepi untuk indeks yang bloat; hindari pola update massal yang tidak perlu. (Di MySQL/SQL Server istilahnya fragmentation; perbaikannya `OPTIMIZE TABLE`/rebuild.)
- **Verifikasi:** ukuran indeks dan waktu query kembali normal setelah reindex.

## Database connection pool exhausts

- **Risiko:** semua koneksi terpakai, request baru menunggu lalu timeout: aplikasi "hidup tapi tidak bisa apa-apa".
- **Cek:** serverless/Next.js membuat `new PrismaClient()` per request atau per hot reload; jumlah instance × `connection_limit` melebihi `max_connections`; transaksi panjang yang menahan koneksi.
- **Perbaikan:** satu PrismaClient global per proses (simpan di `globalThis` saat dev); di serverless pakai pooler (Supabase Supavisor/PgBouncer mode transaction, `?pgbouncer=true&connection_limit=1`) atau Prisma Accelerate; set `pool_timeout`; persingkat transaksi.

  ```ts
  export const prisma = globalThis.prisma ?? new PrismaClient();
  if (process.env.NODE_ENV !== 'production') globalThis.prisma = prisma;
  ```
- **Verifikasi:** uji beban ringan di staging; `SELECT count(*) FROM pg_stat_activity` stabil di bawah batas.

## Leaked database connections

- **Risiko:** koneksi tidak dikembalikan ke pool saat error, pool habis perlahan sampai aplikasi macet.
- **Cek:** `pool.connect()`/`getConnection()` tanpa `release()` di `finally`; transaksi manual tanpa rollback di jalur error; `pg_stat_activity` banyak sesi `idle in transaction`.
- **Perbaikan:** selalu `try { ... } finally { client.release() }`, atau pakai API yang mengelola koneksi sendiri (`prisma.$transaction(async (tx) => ...)`); set `idle_in_transaction_session_timeout`.
- **Verifikasi:** tes memaksa error di tengah transaksi lalu memeriksa jumlah koneksi aktif kembali seperti semula.

## Deadlock & race condition

- **Risiko:** race condition: dua request membaca nilai yang sama lalu sama-sama menulis (stok minus, saldo salah, nomor ganda). Deadlock: dua transaksi saling menunggu kunci.
- **Cek:** pola baca → hitung di aplikasi → tulis; cek "sudah ada?" lalu insert tanpa constraint unik; transaksi yang mengunci tabel dengan urutan berbeda.
- **Perbaikan:**
  - Update atomik di database: `update({ data: { stok: { decrement: 1 } }, where: { id, stok: { gt: 0 } } })`.
  - Constraint `UNIQUE` sebagai penjaga terakhir, tangani error `P2002`.
  - Optimistic locking (kolom `version`) atau `SELECT ... FOR UPDATE` untuk alur kompleks.
  - Kunci baris selalu dengan urutan yang sama (mis. id terkecil dulu); transaksi sesingkat mungkin; retry transaksi yang gagal karena deadlock/serialization (`40P01`, `40001`) dengan backoff.
- **Verifikasi:** tes 50 request paralel membeli stok 10 → tepat 10 berhasil, stok 0, tidak minus.

## Database deadlock storm

- **Risiko:** banyak deadlock beruntun saat ramai; retry serentak memperparah, database tercekik.
- **Cek:** log Postgres `deadlock detected` berulang; job massal yang meng-update baris yang sama dengan request pengguna; retry tanpa jitter.
- **Perbaikan:** semua perbaikan deadlock di atas, plus: pecah update massal jadi batch kecil berurutan; pindahkan ke worker dengan konkurensi terbatas; retry dengan jitter dan batas; `lock_timeout` agar gagal cepat daripada menumpuk; pantau jumlah deadlock (`pg_stat_database.deadlocks`).
- **Verifikasi:** uji beban di staging, jumlah deadlock per menit mendekati nol.

## Database seeder

- **Risiko:** seeder menimpa/menghapus data produksi, membuat akun admin dengan password bawaan, atau berisi data pribadi asli.
- **Cek:** `prisma/seed.ts` dijalankan otomatis di deploy; `deleteMany()` tanpa penjaga environment; password literal.
- **Perbaikan:** seeder idempotent (`upsert`), menolak jalan di produksi kecuali flag eksplisit, data sintetis (faker) saja, akun admin awal dari env dan wajib ganti password, pisahkan seed data referensi (wajib) dari data contoh (dev saja).

  ```ts
  if (process.env.NODE_ENV === 'production' && process.env.ALLOW_SEED !== 'yes') throw new Error('Seed produksi ditolak');
  ```
- **Verifikasi:** seed dijalankan dua kali → data sama, tidak dobel.

## Query builder

- **Risiko:** query builder (Kysely, Knex, Drizzle) aman hanya selama tidak memakai fungsi raw dengan input; builder dinamis bisa membuat query tanpa `WHERE` (update/hapus semua).
- **Cek:** `sql.raw`, `knex.raw` berisi input; `whereRaw`; filter opsional yang bila kosong menghapus kondisi; `.update()`/`.delete()` tanpa where.
- **Perbaikan:** gunakan binding parameter; allowlist untuk kolom dinamis; penjaga eksplisit yang menolak update/delete tanpa kondisi; filter tenant selalu ditambahkan di satu fungsi pusat, bukan di tiap pemanggil.
- **Verifikasi:** tes filter kosong tidak mengembalikan/mengubah data tenant lain.
