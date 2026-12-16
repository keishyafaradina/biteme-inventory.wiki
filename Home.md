Welcome to the biteme-inventory wiki!
# Dokumentasi Proyek BiteMe — F&B Inventory Management System

**BiteMe** adalah aplikasi web manajemen inventaris untuk operasional *Food and Beverage* (F&B) yang mengintegrasikan pengelolaan data *inventory*, menu dan komposisi bahan, transaksi penjualan, perubahan stok di luar penjualan, perhitungan stok seharusnya, *cross check stock*, penutupan operasional (*closing*), *dashboard*, serta riwayat aktivitas [2-4].

---

## Ringkasan Modul & Pembagian Tugas Tim

| Anggota | Branch | Cakupan Modul & Fitur |
| :--- | :--- | :--- |
| **Rizhib Khalifah Fikry Kurniawan** | `feature/auth-dashboard` | **Login & Dashboard (F-1 & F-9):** Autentikasi *username/password*, sesi & *logout*, ringkasan kondisi stok, informasi bahan mentah untuk stok rendah, dan 5 transaksi terbaru [5-7]. |
| **Rima Nur Azahran** | `feature/inventory-adjustment` | **Inventory & Stock Adjustments (F-2 & F-5):** CRUD data *inventory* (bahan siap pakai & bahan mentah), batas minimum stok, serta penambahan/pengurangan stok di luar transaksi penjualan beserta riwayatnya [8, 9]. |
| **Keishya Fara Dina** | `feature/menu-komposisi` | **Menu & Komposisi Resep (F-3):** CRUD data menu dan pengaturan komposisi takaran bahan *inventory* yang digunakan pada setiap menu [10]. |
| **Mauriela Dwiyanti Nurkholifah** | `feature/sales-closing` | **Penjualan, Cross Check, Closing & Riwayat (F-4, F-6, F-7, F-8, F-10):** Pencatatan penjualan, perhitungan stok seharusnya, *cross check* stok aktual & selisihnya, penutupan operasional (*closing*), dan halaman riwayat aktivitas [9-12]. |

---

## Aturan Alur Kerja Git & GitHub Tim

1. **Dilarang mengedit langsung di `main`:** Setiap anggota wajib bekerja pada *branch* fiturnya masing-masing agar tidak saling menimpa kode.
2. **Alur Perintah Standar:**
   - Ambil proyek (*clone* pertama kali): `git clone <url-repo>` 
   - Buat/pindah *branch*: `git checkout -b feature/<nama-fitur>` 
   - Simpan perubahan: `git add .` lalu `git commit -m "Pesan commit yang jelas dan spesifik"`  
   - Kirim ke GitHub: `git push origin feature/<nama-fitur>`  
3. **Aturan Pesan Commit:** Wajib menjelaskan perubahan secara spesifik (hindari pesan seperti `update` atau `fix bug`).
4. **Pull Request & Code Review:** Setiap *branch* yang selesai dikerjakan wajib diajukan melalui **Pull Request (PR)** dan diperiksa/dikomentari oleh minimal 1 anggota tim lain sebelum di-*merge* ke `main`.
5. **Merge Conflict:** Jika terjadi konflik saat penggabungan kode, diskusikan bersama versi yang benar, hapus tanda konflik (`<<<<<<<`, `=======`, `>>>>>>>`), lalu lakukan `git add .` dan `git commit`.