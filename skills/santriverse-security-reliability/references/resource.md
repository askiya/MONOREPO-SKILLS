# Resource (memori, disk, jaringan, konkurensi)

Setiap topik: **Risiko** → **Cek** → **Perbaikan** → **Verifikasi**.

## Caching

- **Risiko:** tanpa cache, database dibebani query yang sama berulang. Cache yang salah lebih berbahaya: data pengguna A tampil ke pengguna B, atau data basi tidak pernah diperbarui.
- **Cek:** halaman/endpoint publik yang selalu query database; `Cache-Control: public` pada respons yang berisi data pribadi; kunci cache tanpa user/tenant; cache tanpa TTL.
- **Perbaikan:** urutan: CDN untuk aset dan halaman publik → cache Next.js (`revalidate`, `revalidateTag`) → Redis untuk data mahal. Kunci cache menyertakan tenant/user bila datanya pribadi; respons pribadi `Cache-Control: private, no-store`; setiap entri punya TTL; invalidasi saat data berubah; cegah cache stampede (satu proses mengisi, yang lain menunggu, atau stale-while-revalidate).
- **Verifikasi:** login sebagai dua pengguna berbeda → tidak pernah melihat data satu sama lain; ubah data → cache diperbarui dalam TTL.

## Memory leak

- **Risiko:** memori naik terus sampai proses mati/restart berulang.
- **Cek:** `Map`/array global yang terus diisi (cache tanpa batas, daftar sesi); `setInterval`/listener yang tidak pernah dilepas; closure menahan objek besar; `new PrismaClient()` berulang.
- **Perbaikan:** cache memori pakai batas (`lru-cache` dengan `max` dan `ttl`); lepas listener/interval saat selesai (`AbortController`, `clearInterval`, `removeListener`); `useEffect` React mengembalikan fungsi cleanup.
- **Verifikasi:** pantau RSS/heap selama uji beban 30 menit → datar, tidak naik terus; heap snapshot (`node --inspect`) dibandingkan.

## OOM (out of memory)

- **Risiko:** proses dibunuh sistem/container (`exit 137`, `JavaScript heap out of memory`).
- **Cek:** membaca seluruh file/hasil query ke memori (`findMany()` tanpa `take`, `readFile` file besar, export CSV dibangun sebagai string); limit memori container lebih kecil dari heap Node.
- **Perbaikan:** pagination berbasis kursor, stream untuk file/export (`pipeline`, `Readable.from`), proses batch; set `--max-old-space-size` sekitar 75% limit container; batasi ukuran upload.
- **Verifikasi:** export 100 ribu baris di staging → memori stabil.

## Disk I/O bottleneck

- **Risiko:** aplikasi menunggu disk (log berlebihan, file sementara, database di disk lambat).
- **Cek:** `iostat`/metrik penyedia (IOPS, await tinggi); log debug aktif di produksi; upload ditulis ke disk lokal dulu; swap aktif.
- **Perbaikan:** log level `info` di produksi, log ke stdout (biar dikumpulkan platform); upload langsung ke object storage (presigned URL); database di disk SSD/volume dengan IOPS memadai atau database terkelola; tambah RAM agar data panas muat di cache.
- **Verifikasi:** metrik I/O wait turun setelah perubahan.

## Disk write latency spikes

- **Risiko:** sesekali tulis ke disk melonjak (checkpoint database, backup, volume penuh), request ikut tersendat.
- **Cek:** grafik latensi tulis bertepatan dengan jadwal backup/cron; disk hampir penuh; checkpoint Postgres terlalu sering.
- **Perbaikan:** jadwalkan backup dan job berat di jam sepi; jaga disk terisi < 80% dengan alert; setel `checkpoint_timeout`/`max_wal_size` (atau serahkan ke database terkelola); pisahkan volume log dan data.
- **Verifikasi:** alert disk aktif; tidak ada lonjakan latensi saat jam sibuk.

## TCP port exhausted

- **Risiko:** server kehabisan port sementara untuk koneksi keluar (`EADDRNOTAVAIL`, `ECONNRESET` acak) karena membuka koneksi baru untuk setiap panggilan.
- **Cek:** HTTP client tanpa keep-alive; klien baru per request (axios/SDK dibuat di dalam handler); banyak koneksi `TIME_WAIT` (`ss -s`, `netstat`).
- **Perbaikan:** satu klien yang dipakai ulang dengan keep-alive dan batas koneksi (undici `Agent`, `keepAlive: true`); pool database (lihat database.md); timeout agar koneksi menggantung dilepas.
- **Verifikasi:** jumlah `TIME_WAIT` stabil saat uji beban.

## Concurrent map writes (Go)

- **Risiko:** di layanan Go, map biasa yang ditulis dari beberapa goroutine membuat program **crash** (`fatal error: concurrent map writes`), bukan sekadar data salah.
- **Cek:** map global/field struct yang diakses dari handler HTTP atau goroutine tanpa mutex; jalankan tes dengan `go test -race`.
- **Perbaikan:** lindungi dengan `sync.RWMutex`, pakai `sync.Map` untuk pola baca-banyak, atau satu goroutine pemilik data yang menerima lewat channel. (Di Node.js tidak terjadi karena event loop satu thread, tapi race antar-request tetap ada: lihat database.md.)
- **Verifikasi:** `go test -race ./...` bersih.

## Unchecked type assertions (Go/TypeScript)

- **Risiko:** Go: `v := x.(T)` panik saat tipe tidak cocok dan menjatuhkan proses. TypeScript: `as User` atau `any` dari JSON luar membuat data salah lolos ke logika.
- **Cek:** Go: assertion tanpa bentuk `v, ok :=`. TS: `as`, `any`, `JSON.parse(...)` langsung dipakai.
- **Perbaikan:** Go: `v, ok := x.(T); if !ok { return error }`, plus `recover` di middleware agar satu panik tidak menjatuhkan server. TS: validasi data luar dengan skema (Zod) sebelum dipakai; aktifkan `strict`.
- **Verifikasi:** tes dengan input bertipe salah → error 400 rapi, proses tetap hidup.
