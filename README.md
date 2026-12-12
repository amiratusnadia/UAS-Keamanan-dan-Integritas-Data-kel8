# UAS Keamanan dan Integritas Data – Kelompok 8

## Deskripsi Proyek

Proyek ini merupakan implementasi sistem keamanan dan integritas dokumen untuk memenuhi tugas UAS mata kuliah Keamanan dan Integritas Data.

Sistem ini menerapkan beberapa metode kriptografi untuk menjaga kerahasiaan, keutuhan, dan keaslian dokumen yang dikirimkan.

## Algoritma yang Digunakan

1. **SHA-256** – Menghasilkan nilai hash sebagai sidik jari digital dokumen.
2. **AES-GCM** – Mengenkripsi dan mendekripsi dokumen sekaligus menjaga integritas data.
3. **Ed25519** – Membuat dan memverifikasi tanda tangan digital.
4. **OpenPGP (Kleopatra)** – Mengenkripsi dan menandatangani laporan untuk pengiriman kepada dosen.

## Anggota Kelompok

**Kelompok 8**

- Zahwa Aulia Savila 			(25031554270)
- Amiratus Nadia Fallah 		(25031554237)
- Kameliatuz Zahra			(25031554263)
- Tarra Afifah Zahra Ghaida		(25031554270)

## Struktur Repository

- `UAS_KID_Notebook_ID_KEL8.ipynb` – Notebook implementasi dan pengujian.
- `kunci_publik_Kelompok_8.pem` – Kunci publik Ed25519.
- `Kelompok_8_0x36E7D77A26017AA4_public.asc` – Kunci publik OpenPGP.

## Identitas Kunci OpenPGP

- **Nama:** Kelompok 8
- **Email:** 25031554270@mhs.unesa.ac.id
- **Fingerprint:** `8D31 E9B0 2791 88D0 A44A AE81 36E7 D77A 2601 7AA4`

## Cara Menjalankan

1. Buka notebook menggunakan Google Colab atau Jupyter Notebook.
2. Pastikan Python dan library yang diperlukan sudah tersedia.
3. Jalankan setiap cell secara berurutan dari atas ke bawah.
4. Perhatikan output untuk melihat hasil implementasi dan pengujian.

## Keamanan

File kunci privat, password, dan kunci AES tidak disertakan dalam repository publik. Repository ini hanya menyediakan kode implementasi dan kunci publik yang diperlukan untuk proses verifikasi.

---

**Mata Kuliah:** Keamanan dan Integritas Data  
**Kelompok:** 8
