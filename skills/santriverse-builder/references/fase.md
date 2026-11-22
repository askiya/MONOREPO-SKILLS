# Detail Fase Santriverse Builder

Setiap fase: **masukan → kerja → hasil → gerbang**. Gerbang selalu memakai
suara Santriverse dan menunggu jawaban member.

## 1. PRD

- **Masukan:** ide member, pengguna, masalah yang diselesaikan, jumlah data.
- **Kerja:** tanya maksimal 5 pertanyaan yang benar-benar mengubah desain
  (peran pengguna, data penting, fitur wajib versi pertama, perangkat utama,
  batas waktu). Sisanya pakai asumsi aman dan tulis sebagai asumsi.
- **Hasil:** `PRD.md` — tujuan, pengguna & peran, fitur MVP, di luar cakupan,
  alur utama, kriteria berhasil.
- **Gerbang:** "Santriverse sudah menyusun PRD dengan N fitur MVP. Ada yang mau
  diubah, atau lanjut ke desain UI/UX?"

## 2. Desain UI/UX

- **Masukan:** PRD, jenis pengguna, perangkat utama, kesan yang diinginkan.
- **Kerja:** `hub_referensi` → 2–3 gaya + link referensi → member memilih.
- **Hasil:** `DESIGN.md` (Monorepo) atau bagian desain di dokumen arsitektur
  (Apps Script): token warna, tipografi, spacing, radius, komponen inti, empat
  state data (loading, kosong, error, sukses), aturan animasi.
- **Gerbang:** "Santriverse merekomendasikan gaya <gaya> untuk <aplikasi>.
  Referensinya: <link>. Setuju, atau mau lihat gaya lain?"

## 3. Arsitektur & tugas

- **Hasil Apps Script:** struktur file `.gs`/HTML, sheet sebagai tabel, identitas
  eksekusi, trigger, kuota.
- **Hasil Monorepo:** `ARCHITECTURE.md` (stack, folder, database, auth, hosting)
  dan `TASKS.md` (tugas kecil berurutan, masing-masing bisa diuji).
- **Gerbang:** "Santriverse membagi pekerjaan menjadi N tugas. Mulai dari tugas 1?"

## 4. Build per tugas

- Satu tugas per putaran. Setelah tiap tugas: jalankan tes/lint/build yang ada,
  tunjukkan hasilnya, centang tugas di `TASKS.md`.
- Terapkan `DESIGN.md` di setiap layar; cek tampilan 375px dan desktop.
- **Gerbang tiap tugas:** "Santriverse menyelesaikan tugas N (<nama>). Bukti:
  <output>. Lanjut ke tugas N+1?"

## 5. Security

- Audit memakai skill/checklist fase 5, lalu laporkan temuan bernomor dengan
  risiko dan perbaikannya. Lihat `security.md`.
- **Gerbang:** "Santriverse menemukan N hal: X risiko tinggi, Y sedang. Mau
  diimplementasikan semua perbaikannya, atau pilih nomor tertentu?"

## 6. Performa & tes

- Ukur, jangan menebak: waktu muat, jumlah panggilan server/kuota, ukuran bundle.
- Uji alur utama dari PRD secara manual dan dengan tes otomatis bila ada.
- **Gerbang:** "Santriverse merekomendasikan N optimasi: … Terapkan sekarang?"

## 7. Deploy

- Jalankan gerbang pra-deploy (Monorepo: `pre-deploy-gate`; Apps Script:
  `apps-script-clasp-deployment`). Deploy hanya dengan izin eksplisit member.
- **Gerbang akhir:** "Santriverse siap membantu deploy ke <target>. Checklist
  rilis sudah lolos: <ringkas>. Lanjut deploy?"
