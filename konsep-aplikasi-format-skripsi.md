# Spesifikasi Aplikasi: Editor Skripsi dengan Format Terkunci

## 1. Ringkasan Produk
Aplikasi ini adalah **editor penulisan skripsi** yang fokus pada satu tujuan: memastikan dokumen selalu mengikuti pedoman format kampus.

Mahasiswa hanya menulis isi, sementara sistem otomatis menjaga:
- font
- spasi
- margin
- gaya heading
- penomoran halaman
- daftar isi

## 2. Tujuan dan Manfaat
### Tujuan
- Menghilangkan error format manual saat penyusunan skripsi.
- Menstandarkan hasil dokumen sesuai template kampus.
- Mempercepat proses finalisasi dokumen siap cetak.

### Manfaat
- Mahasiswa fokus pada kualitas isi, bukan teknis format.
- Dosen/penguji menerima dokumen yang lebih konsisten.
- Mengurangi revisi administratif yang berulang.

## 3. Alur Pengguna (User Flow)
1. Mahasiswa login.
2. Memilih **template kampus/prodi**.
3. Sistem membuat dokumen dengan struktur awal skripsi.
4. Mahasiswa menulis per-bagian dari sidebar.
5. Sistem mengunci aturan format otomatis selama penulisan.
6. Mahasiswa mengekspor dokumen ke **DOCX** atau **PDF**.

## 4. Aturan Format Otomatis (MVP)
### Font
- Times New Roman, ukuran 12.

### Spasi
- Line spacing 1.5.

### Margin
- Kiri 4 cm.
- Kanan 3 cm.
- Atas 3 cm.
- Bawah 3 cm.

### Paragraf
- Indentasi awal paragraf otomatis.
- Jarak antar paragraf konsisten.

### Kontrol Pengguna
- Pengguna **tidak dapat** mengubah font family, font size, line spacing, dan margin.

## 5. Struktur Skripsi Otomatis
Sidebar dokumen menampilkan struktur default:

- BAB I Pendahuluan
  - 1.1 Latar Belakang
  - 1.2 Rumusan Masalah
  - 1.3 Tujuan Penelitian
  - 1.4 Manfaat Penelitian
- BAB II Tinjauan Pustaka
- BAB III Metodologi
- BAB IV Hasil dan Pembahasan
- BAB V Kesimpulan

Pengguna tinggal klik bagian untuk mulai menulis konten.

## 6. Fitur Inti
### 6.1 Auto Heading dan Numbering
- Heading bab dan subbab dinomori otomatis (mis. 1.1, 1.2, dst).
- Konsisten antar dokumen tanpa format manual.

### 6.2 Auto Daftar Isi
- Daftar isi digenerasi otomatis dari heading.
- Update otomatis saat judul/subjudul berubah.

### 6.3 Auto Penomoran Halaman
- Bagian awal: nomor romawi.
- Bagian isi: nomor arab.

### 6.4 Export Dokumen
- Export ke **DOCX** dan **PDF**.
- Hasil siap cetak sesuai panduan.

## 7. Rekomendasi Stack (sesuai kebutuhan)
- **Frontend**: Next.js
- **Editor**: Tiptap
- **Backend**: Express.js
- **Database**: PostgreSQL
- **Generator DOCX**: `docx` atau `docxtemplater`

## 8. Arsitektur Sederhana
```text
Next.js (UI + Editor)
        ↓
Express API (Auth, Dokumen, Template)
        ↓
PostgreSQL (Data user, dokumen, template)
        ↓
Service Export (DOCX/PDF)
```

## 9. Modul Sistem
### Frontend
- Halaman login.
- Dashboard dokumen.
- Editor skripsi (Tiptap) dengan toolbar terbatas.
- Sidebar struktur bab/subbab.
- Tombol export DOCX/PDF.

### Backend API
- Autentikasi user.
- CRUD dokumen skripsi.
- Manajemen template format kampus.
- Endpoint export dokumen.

### Database
Tabel inti (minimal):
- `users`
- `campus_templates`
- `thesis_documents`
- `thesis_sections`
- `document_versions` (opsional untuk histori)

## 10. Aturan Editor (Implementation Notes)
Pada Tiptap, format dikunci dengan pendekatan:
- Menonaktifkan extension perubahan font/size.
- Menyediakan command custom hanya untuk heading/paragraf/list yang diperbolehkan.
- Menjalankan normalizer sebelum simpan/export untuk memastikan gaya tetap valid.

## 11. Pembeda Utama vs Word Biasa
Word bersifat bebas sehingga rawan inkonsistensi. Aplikasi ini menempatkan format sebagai sistem aturan, sehingga masalah berikut bisa ditekan:
- spasi berubah
- margin salah
- heading tidak konsisten
- daftar isi rusak
- nomor halaman tidak sesuai

## 12. Roadmap Pengembangan
### Fase 1 (MVP)
- Editor terkunci format.
- Struktur skripsi default.
- Auto heading + auto daftar isi.
- Export DOCX/PDF.

### Fase 2
- Multi-template lintas kampus.
- Auto sitasi (APA/IEEE).
- Auto daftar pustaka.

### Fase 3
- Kolaborasi dosen pembimbing.
- Komentar dan revisi per bagian.
- Riwayat perubahan dokumen.

## 13. Kriteria Keberhasilan (Success Metrics)
- ≥90% dokumen lolos pengecekan format dasar kampus tanpa revisi manual.
- Waktu final formatting turun signifikan (target >50%).
- Tingkat keluhan error format turun setiap semester.
