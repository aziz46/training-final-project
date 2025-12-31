# Minutes of Meeting (MOM) - Gathering Requirement Sistem Undian

**Tanggal:** 31 Desember 2025  
**Peserta:** Mas Syakur (Developer), Mbak (Klien/Representatif)  
**Topik:** Pembahasan Teknis & UI/UX Sistem Pengundian (Lottery)

## Ringkasan Pembahasan
Meeting membahas detail kebutuhan tampilan dan alur sistem pengundian, khususnya terkait data yang ditampilkan, mekanisme pengundian, dan kebutuhan verifikasi oleh Dinsos.

## Poin-Poin Penting

### 1. Data yang Ditampilkan
- **Keputusan:** Data yang dimunculkan pada layar pengundian hanya **Nama** dan **NIK**.
- **Catatan:** Data lain seperti alamat, kode unik, dan nomor HP tidak perlu ditampilkan di layar utama pengundian untuk menjaga kesederhanaan, meskipun data tersebut ada di database.

### 2. Mekanisme Pengundian (Drawing Mechanism)
- **Metode:** Pengundian dilakukan secara **manual** dengan tombol "GO" (Mulai) dan "STOP" (Berhenti).
- **Alasan:** Pihak Dinas Sosial (Dinsos) memerlukan kontrol manual untuk memulai dan menghentikan acakan angka guna memastikan transparansi dan membuktikan bahwa sistem tidak di-*setting* (rigged).

### 3. Tampilan Antarmuka (UI/UX)
**A. Hadiah Utama (Grand Prize)**
- Terdapat deretan nomor kupon undian yang berjalan/mengacak (*shuffle*).
- Ketika tombol "STOP" ditekan:
  1. Angka berhenti mengacak.
  2. Muncul Nomor Kupon Undian pemenang.
  3. Muncul **NIK** dan **Nama** pemenang di bawahnya.

**B. Hadiah Hiburan / Massal (Small Prizes)**
- Digunakan untuk undian dengan jumlah pemenang banyak (misal: 500 pemenang).
- Sistem menampilkan kolom pengacakan nomor.
- **Batching:**
  - Referensi sistem lama: Sekali "STOP" memunculkan 5 pemenang, total tampilan per halaman 25 pemenang.
  - **Requirement Baru:** Jumlah pemenang per klik/tampilan boleh diperbanyak (tidak harus 5), **ASALKAN** teks Nama dan NIK tetap **terbaca jelas**.
- **Alasan Keterbacaan:** Dinsos sering melakukan verifikasi acak (spot check) dengan mencocokkan nama di layar dengan database (Excel/Flashdisk) yang mereka pegang.

### 4. Platform
- Sistem akan diinstall dalam bentuk aplikasi **Desktop**.

## Action Items
1. [ ] Desain mockup tampilan untuk Grand Prize (fokus 1 pemenang).
2. [ ] Desain mockup tampilan untuk Hadiah Hiburan (fokus legibilitas daftar pemenang banyak).
3. [ ] Pastikan fitur tombol Start/Stop manual terimplementasi di logika pengundian.
