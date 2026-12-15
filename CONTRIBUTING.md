# Panduan Kontribusi & Definition of Done (DoD) — ShopNGo

Dokumen ini menetapkan standar kualitas (*Quality Gates*) dan aturan kolaborasi repositori yang wajib dipatuhi oleh seluruh anggota tim pengembang sebelum menggabungkan (*merge*) kode ke branch utama (`main`).

---

## 1. Alur Branching (GitFlow)
* `main` — Berisi kode produksi yang stabil dan telah lulus seluruh pengujian UAT. Dilarang melakukan *direct push* ke branch ini.
* `develop` — Branch integrasi harian untuk menggabungkan fitur-fitur yang telah selesai ditinjau.
* `feature/<id-tiket>-<nama-fitur>` — Branch kerja per tiket (contoh: `feature/US-03-search-autocomplete`, `feature/US-08-ewallet-payment`).

---

## 2. Aturan Cross-Peer Review
Setiap *Pull Request (PR)* wajib mengikuti skema peninjauan silang antar-modul untuk menjaga objektivitas dan mencegah *groupthink*:
* **Sub Tim A (Katalog, Search, Filter & Detail Produk)** ditinjau oleh **Sub Tim B (Keranjang Belanja & Payment)**, dan sebaliknya.
* **Ukuran PR:** Maksimal perubahan **200–400 baris kode** per PR agar proses inspeksi tetap teliti.
* **Author:** Wajib menyertakan deskripsi perubahan, referensi tiket (`US-XX`), serta anotasi pada bagian logika yang kompleks.
* **Reviewer:** Dilarang memberikan komentar kosong seperti *"LGTM"* tanpa inspeksi logika, keamanan, dan *edge cases*.

---

## 3. Definition of Done (DoD) — Checklist Wajib
Sebuah tiket atau *User Story* baru dinyatakan **Done** dan boleh di-*merge* ke `main` apabila memenuhi seluruh kriteria berikut:

- [ ] **Cross-Team Peer Review:** Kode telah diperiksa dan mendapatkan minimal **1 Approve** dari *Primary Reviewer* lintas sub-tim.
- [ ] **Static Code Analysis:** Lolos pengecekan otomatis (*ESLint* / *Prettier* / *SonarQube*) dengan **0 error kritikal** dan bebas dari celah keamanan (*security vulnerability*).
- [ ] **Automated Unit Testing:** Seluruh *unit test* berjalan sukses dengan cakupan kode (*Code Coverage*) minimal **80%**.
- [ ] **Dokumentasi API Terkini:** Spesifikasi *endpoint* baru atau yang mengalami perubahan telah diperbarui di **Swagger / Postman Collection**.
- [ ] **Lolos Internal UAT (Staging):** Skenario utama (Registrasi/Login, Pencarian & Filter Produk, Keranjang Belanja, serta Pembayaran E-Wallet) berhasil dijalankan di lingkungan *Staging* tanpa *crash*.
- [ ] **Bebas Technical Debt Sembrono:** Tidak ada kode sementara (*hardcoded* atau *workaround* kategori *Reckless*) yang ditinggalkan di branch utama.