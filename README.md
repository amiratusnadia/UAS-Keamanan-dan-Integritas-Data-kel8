**UAS Keamanan dan Integritas Data -Kelompok 8**

**Deskripsi Proyek:**
Proyek ini meupakan mplementasi sistem keamanan dan integritas dokumen untuk memenuhi tugas UAS mata kuliah Keamanan dan Integritas Data. Sistem ini menerapkan beberapa metode kriptografi untuk menjaga kerahasiaan, keutuhan, dan keaslian dokumen yang dikirimkan.

**Algoritma yang Digunakan**
1. SHA-256 -menghasilkan nilai hash sebagai sidik jari digital dokumen
2. AES-GCM -Mengenkripsi dan mendeskripsi dokumen sekaligus menjaga integritas data.
3. Ed25519 -Membuat dan memverifikasi tanda tangan digital.
4. OpenPGP (Kleopatra) -Mengenkripsi dan menandatangani laporan untuk pengiriman kepada dosen

**Anggota Kelompok 8**
- Zahwa Aulia Savila 			(25031554270)
- Amiratus Nadia Fallah 		(25031554237)
- Kameliatuz Zahra			(25031554263)
- Tarra Afifah Zahra Ghaida		(25031554270)

**Identitas Kunci OpenPGP**
Nama: kameliatuz zahra
Email: 25031554263@mhs.unesa.ac.id
Fingerprint: 0C08 3712 834E D56E 8EB0 7CFE DDFA 4FDA 5FA3 2D15

**Cara Menjalankan**
1. Buka notebook menggunakan Google Colab atau Jupyter Notebook.
2. Pastikan Python dan library yang diperlukan sudah tersedia.
3. Jalankan setiap cell secara berurutan dari atas ke bawah.
4. Perhatikan output untuk melihat hasil implementasi dan pengujian

**Keamanan:**
File kunci privat, password, dan kunci AES tidak disertakan dalam repository publik. Repository ini hanya menyediakan kode implementasi dan kunci publik yang diperlukan untuk proses verifikasi.
