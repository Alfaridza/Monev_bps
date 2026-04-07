# Analisis dan Perancangan Sistem Monitoring Evaluasi (Monev) SOP

Dokumen ini memuat tahapan analisis dan perancangan (blue print) untuk pembangunan aplikasi **Sistem Monitoring dan Evaluasi Standar Operasional Prosedur (SOP)**. Karena saat ini aplikasi akan dikembangkan dalam framework (seperti Laravel), rancangan ini disesuaikan untuk diimplementasikan berbasis web.

---

## 1. Latar Belakang dan Tujuan Identifikasi
SOP yang sudah dibuat seringkali tidak diketahui tingkat kepatuhannya oleh para pelaksana di lapangan. Oleh karena itu, diperlukan sistem **Monitoring dan Evaluasi (Monev)** secara elektronik untuk:
1. **Mengukur tingkat kepatuhan** pegawai terhadap langkah-langkah kerja yang telah ditetapkan pada SOP.
2. **Mendokumentasikan temuan/kendala** (hambatan/penyimpangan) secara tersistem.
3. **Mempermudah pembuatan laporan (Dashboard)** evaluasi per departemen maupun institusi bagi Pimpinan.

---

## 2. Identifikasi Pengguna / Aktor Sistem

Dalam sistem ini, terdapat beberapa *Role* yang berperan beserta wewenangnya:

1. **Administrator (Super Admin)**
   - Mengelola master data sistem (Data Pegawai, Departemen, Role, Jabatan).
   - Mengelola pengaturan/konfigurasi sistem.

2. **Koordinator Mutu / Admin SOP**
   - Mengunggah dan mengelola daftar dokumen SOP yang berlaku.
   - Mengatur instrumen penilaian/indikator evaluasi untuk setiap SOP.
   - Membuat jadwal/periode evaluasi (misal: Monev Kuartal 1, Semester 1).

3. **Pelaksana SOP (Staf / Pegawai Eksekutor)**
   - Melihat SOP yang menjadi tanggung jawabnya.
   - Mengunggah bukti pelaksanaan kerja sesuai SOP (bila diperlukan *self-assessment*).

4. **Auditor / Evaluator / Atasan Langsung**
   - Melakukan evaluasi terhadap unit kerja berdasarkan instrumen SOP yang diujikan.
   - Mengisi nilai atau checklist kepatuhan (Patuh / Tidak Patuh / Cukup).
   - Mencatat temuan (Non-Conformity) beserta saran perbaikan.

5. **Pimpinan / Manajemen Puncak**
   - Mengakses *Dashboard Executive* untuk melihat statistik capaian kepatuhan.
   - Melihat grafik per bagian/departemen mana yang paling tinggi gap pelaksanaannya.

---

## 3. Kebutuhan Fungsional Sistem

Sistem dituntut dapat melakukan beberapa fungsi berikut:
- **Modul Manajemen SOP:** CRUD terhadap daftar SOP yang berlaku, lengkap dengan metadata (Nomor Seri, Tanggal Berlaku).
- **Modul Manajemen Instrumen:** Setiap SOP dapat dirincikan poin-poin/indikator apa saja yang dievaluasi (Contoh indikator: "Terdapat buku registrasi fisik").
- **Modul Penjadwalan Audit/Monev:** Pembuatan agenda penilaian untuk departemen pada jenjang waktu tertentu.
- **Modul Pelaksanaan Evaluasi (Audit Execution):** Form pengisian nilai kepatuhan indikator oleh auditor dan catatannya.
- **Modul Rekomendasi/Tindak Lanjut (CAPA):** Mencatat Tindakan Perbaikan dan Pencegahan (*Corrective Action and Preventive Action*) dari temuan yang tidak sesuai prosedur.
- **Modul Pelaporan & Dashboard:** Menampilkan persentase kepatuhan SOP per bulan/semester bentuk grafik (Pie Chart/Bar Chart).

---

## 4. Perancangan Sistem (UML & Arsitektur)

### A. Use Case Diagram

Diagram di bawah ini menggambarkan interaksi langsung antara pengguna dengan modul yang ada:

```mermaid
usecaseDiagram
    actor Admin
    actor "Admin Mutu" as Mutu
    actor Auditor
    actor Manajemen
    actor Staf

    usecase "Kelola Master Data" as UC1
    usecase "Manajemen SOP & Instrumen" as UC2
    usecase "Buat Jadwal Monev" as UC3
    usecase "Lakukan Audit/Self-Assessment" as UC4
    usecase "Tindak Lanjut Catatan (CAPA)" as UC5
    usecase "Akses Laporan & Dashboard" as UC6

    Admin --> UC1
    Mutu --> UC2
    Mutu --> UC3
    Staf --> UC4
    Auditor --> UC4
    Auditor --> UC5
    Manajemen --> UC6
    Mutu --> UC6
```

### B. Desain Basis Data (ERD)

Untuk implementasi database secara relasional (RDBMS), rancangan entitas dasarnya adalah sebagai berikut:

```mermaid
erDiagram
    USERS {
        int id PK
        string name
        string email
        string role
        int departemen_id FK
    }

    DEPARTEMEN {
        int id PK
        string nama_departemen
    }

    SOP {
        int id PK
        string nomor_dokumen
        string judul_sop
        int departemen_id FK
        date tanggal_efektif
        string file_path "pdf dokumen sop"
    }

    INSTRUMEN_MONEV {
        int id PK
        int sop_id FK
        string uraian_indikator "Contoh: Ada tidaknya cap registrasi"
        int bobot_nilai "Opsional jika pakai skoring matriks"
    }

    JADWAL_MONEV {
        int id PK
        string nama_periode "Contoh: Monev Q1 2024"
        date tanggal_mulai
        date tanggal_selesai
        string status "Draft / Berjalan / Selesai"
    }

    EVALUASI_HASIL {
        int id PK
        int jadwal_id FK
        int instrumen_id FK
        int user_id FK "Evaluator"
        int nilai "Contoh: 1 (Ya), 0 (Tidak)"
        string temuan_catatan
        string bukti_foto "Optional evidence"
    }
    
    TINDAK_LANJUT_CAPA {
        int id PK
        int evaluasi_id FK
        string deskripsi_tindakan
        string status_perbaikan "Open / Selesai"
        date batas_waktu
    }

    USERS }|--|| DEPARTEMEN : "termasuk_dalam"
    DEPARTEMEN ||--|{ SOP : "memiliki"
    SOP ||--o{ INSTRUMEN_MONEV : "mempunyai"
    JADWAL_MONEV ||--o{ EVALUASI_HASIL : "mencakup"
    INSTRUMEN_MONEV ||--o{ EVALUASI_HASIL : "dinilai_pada"
    EVALUASI_HASIL ||--o{ TINDAK_LANJUT_CAPA : "butuh_perbaikan"
```

---

## 5. Arsitektur dan Rekomendasi Teknologi

Mengingat direktori pekerjaan Anda saat ini menggunakan framework **Laravel**, berikut adalah tumpukan (*stack*) teknologi yang sangat disarankan untuk sistem pengelolaan Monev ini:

1. **Back-End (Server Side):** PHP dengan framework **Laravel 10 / 11**. Struktur arsitektur menggunakan pendekatan *MVC (Model-View-Controller)*. Disarankan menggunakan *Form Request Validation* untuk memastikan integritas input.
2. **Front-End / Tampilan:** Menggunakan Blade Templating bawaan Laravel yang dapat dipadukan dengan **Tailwind CSS** atau framework komponen UI lain (seperti Bootstrap, Vue.js, atau Livewire).
3. **Database:** MariaDB / MySQL. Sangat direkomendasikan menjalankan *migration* dan *seeding* otomatis pada Laravel agar struktur database konsisten.
4. **Grafik & Laporan:** Untuk bagian Dashboard/Chart dapat menggunakan pustaka **Chart.js** atau ApexCharts. Opsi cetak laporan (PDF/Excel) dapat menggunakan paket populer `barryvdh/laravel-dompdf` atau `maatwebsite/excel`.

---

## 6. Rencana Tahapan Pengembangan Berikutnya

1. **Instalasi dan Konfigurasi:** Inisialisasi Project Laravel dan setup Autentikasi (gunakan `Laravel Breeze` atau `Jetstream` agar cepat selesai).
2. **Setup Skema Database:** Pembuatan model, *migration*, dan relasi database `Users`, `Sop`, `Instrumen`, dst.
3. **Pengembangan Modul Master & SOP:** Membuat antarmuka CRUD file SOP dan daftar indikator penilaian.
4. **Pengembangan Modul Evaluasi (Transaksional):** Pembuatan form audit, logika perhitungan skor, serta upload bukti.
5. **Dashboard dan Laporan:** Pembuatan tampilan rangkuman *compliance* (kepatuhan).
