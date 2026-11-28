<div align="center">

# CIVITAS

### Laporan warga yang tidak bisa diabaikan.

Platform pengaduan publik dengan **klasifikasi otomatis**, **SLA countdown yang terbuka untuk umum**,<br>
dan **riwayat berantai SHA-256** yang bisa diverifikasi siapa pun.

<br>

![Techcomfest 2027](https://img.shields.io/badge/Techcomfest-2027-14213D?style=for-the-badge&labelColor=000000)
![Sub-Tema](https://img.shields.io/badge/Sub--Tema_1-Smart_Governance-FCA311?style=for-the-badge&labelColor=14213D)
![SDG 16](https://img.shields.io/badge/SDG-16-14213D?style=for-the-badge&labelColor=FCA311)

![React](https://img.shields.io/badge/React-14213D?style=flat-square&logo=react&logoColor=FCA311)
![TypeScript](https://img.shields.io/badge/TypeScript-14213D?style=flat-square&logo=typescript&logoColor=FCA311)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-14213D?style=flat-square&logo=tailwindcss&logoColor=FCA311)
![Supabase](https://img.shields.io/badge/Supabase-14213D?style=flat-square&logo=supabase&logoColor=FCA311)
![Vercel](https://img.shields.io/badge/Vercel-14213D?style=flat-square&logo=vercel&logoColor=FCA311)

[**Buka Aplikasi**](#) &nbsp;·&nbsp; [**Video Demo**](#) &nbsp;·&nbsp; [**Cara Kerja**](#-cara-kerja) &nbsp;·&nbsp; [**Fitur**](#-fitur-utama)

</div>

<br>

---

## Masalah

Kabel listrik putus, jalan berlubang, sampah menumpuk. Warga sudah melapor, lalu laporan itu menghilang.

| Yang terjadi sekarang | Akibatnya |
| --- | --- |
| Tidak ada tenggat penanganan yang jelas | Laporan darurat menunggu sama lama dengan laporan biasa |
| Laporan dilempar dari satu instansi ke instansi lain | Tidak ada yang bertanggung jawab |
| Warga tidak tahu laporannya sampai di mana | Kepercayaan pada layanan publik turun |
| Riwayat penanganan bisa diubah tanpa jejak | Keterlambatan mudah disembunyikan |

## Solusi

Civitas mengubah setiap laporan menjadi **tiket terstruktur** yang punya prioritas, tenggat, penanggung jawab, dan riwayat yang tidak bisa dimanipulasi. Semuanya dapat dipantau publik.

<div align="center">

| 🎯 **Efisien** | ⏱️ **Akuntabel** | 🔐 **Transparan** |
| :---: | :---: | :---: |
| Prioritas dan instansi tujuan ditentukan otomatis | Tenggat SLA terlihat oleh semua orang | Riwayat berantai SHA-256 dengan tombol verifikasi |

</div>

---

## Fitur Utama

### 1. Pelaporan tanpa hambatan
Warga melapor tanpa login. Isi judul, deskripsi, lokasi (kelurahan/RT), foto opsional, dan boleh melapor secara anonim. Setiap laporan langsung mendapat kode pelacakan, misalnya `CVT-2K9F4A`.

### 2. Smart Triage berbasis aturan
Mesin kata kunci menentukan kategori, instansi, skor urgensi, dan prioritas, **lengkap dengan alasannya**. Tanpa model AI yang sulit dijelaskan, setiap keputusan bisa ditelusuri.

> **Laporan:** "Kabel listrik putus dan menjuntai ke jalan, banyak anak-anak lewat."
>
> | Kategori | Instansi | Skor | Prioritas | SLA |
> | --- | --- | :---: | :---: | :---: |
> | Listrik | PLN | 9 | **Darurat** | 4 jam |
>
> *Terdeteksi kata kunci: `listrik`, `kabel`, `kabel putus`, `menjuntai`, `anak-anak`*

### 3. SLA Countdown publik
Setiap tiket punya tenggat sesuai prioritas, dan hitung mundurnya terbuka untuk umum.

| Prioritas | Tenggat SLA |
| --- | :---: |
| Darurat | 4 jam |
| Tinggi | 24 jam |
| Sedang | 3 hari |
| Rendah | 7 hari |

| Status SLA | Kondisi |
| --- | --- |
| 🟢 Aman | Kurang dari 75% waktu terpakai |
| 🟡 Hampir lewat | 75% sampai 99% waktu terpakai |
| 🔴 Terlambat | Tenggat terlewati dan tiket belum selesai |

### 4. Anti lempar-lemparan
Petugas yang mengalihkan tiket ke instansi lain **wajib menulis alasan**. Setiap pengalihan dihitung dan tampil di tiket maupun dashboard, sehingga instansi yang sering melempar tanggung jawab terlihat jelas.

### 5. Eskalasi otomatis
Tiket yang melewati SLA otomatis ditandai terlambat secara publik dan masuk ke daftar prioritas admin. Label terlambat tidak bisa dihilangkan hanya dengan mengubah status tiket.

### 6. Riwayat anti-manipulasi (SHA-256)
Setiap perubahan dicatat sebagai blok yang menyimpan hash blok sebelumnya.

```mermaid
flowchart LR
    G["Genesis<br/>prev: 0000…"] --> E1["#1 Tiket dibuat<br/>hash: a3f9…c21e"]
    E1 --> E2["#2 Diterima<br/>prev: a3f9…c21e<br/>hash: 7b04…e58d"]
    E2 --> E3["#3 Dialihkan ke PUPR<br/>prev: 7b04…e58d<br/>hash: d1c8…09af"]
    E3 --> E4["#4 Selesai<br/>prev: d1c8…09af<br/>hash: 42ee…b7a3"]
```

Tombol **Verifikasi Integritas** menghitung ulang seluruh rantai dari awal. Jika satu data diubah, rantai putus dan sistem menunjuk log yang bermasalah.

| Hasil | Tampilan |
| --- | --- |
| Semua hash cocok | 🟢 *Integritas terverifikasi. Riwayat tidak pernah dimanipulasi.* |
| Ada data berubah | 🔴 *Peringatan. Terdeteksi manipulasi pada log #3.* |

Log bersifat **append-only** sampai ke level database, karena `UPDATE` dan `DELETE` pada tabel log diblokir oleh trigger.

### 7. Dashboard transparansi publik
Persentase selesai tepat waktu, rata-rata waktu respons, jumlah tiket terbuka dan terlambat, tren kategori, serta jumlah pengalihan per instansi. Masyarakat tidak hanya bisa mengadu, tetapi juga menilai kinerja penanganannya.

### 8. Mode Demo
Berpindah peran Warga, Petugas, atau Admin tanpa registrasi, dengan data simulasi yang sudah terisi.

---

## Cara Kerja

```mermaid
flowchart TD
    A["Warga membuat laporan"] --> B["Smart Triage<br/>kategori, instansi, urgensi"]
    B --> C{"Ada laporan serupa?<br/>(opsional)"}
    C -- Ya --> D["Dukung laporan yang ada"]
    C -- Tidak --> E["Tiket terbit + kode pelacakan<br/>SLA mulai berjalan"]
    D --> E
    E --> F["Petugas menangani<br/>terima, proses, alihkan, selesai"]
    F --> G{"Melewati SLA?"}
    G -- Ya --> H["Eskalasi ke admin<br/>label terlambat publik"]
    G -- Tidak --> I["Tiket selesai"]
    H --> I
    I --> J["Publik memantau<br/>lacak tiket, dashboard, verifikasi hash"]
```

Setiap panah yang mengubah tiket menambahkan satu blok baru ke rantai audit.

---

## Peran Pengguna

| Peran | Yang bisa dilakukan |
| --- | --- |
| **Warga** | Membuat laporan, melacak tiket dengan kode |
| **Petugas** | Mengelola antrean instansinya, mengubah status, mengalihkan tiket dengan alasan |
| **Admin** | Memantau semua laporan, menangani eskalasi, melihat kinerja seluruh instansi |

---

## Kesesuaian dengan Sub-Tema

Sub-Tema 1, **Smart Governance & Public Service**, menekankan transparansi, akuntabilitas, dan efisiensi pelayanan publik.

| Fokus tema | Jawaban Civitas |
| --- | --- |
| Efisiensi | Klasifikasi dan prioritas otomatis, antrean berdasarkan urgensi dan sisa SLA |
| Akuntabilitas | SLA countdown publik, eskalasi otomatis, penghitung pengalihan |
| Transparansi | Dashboard kinerja instansi dan riwayat yang bisa diverifikasi |
| Bebas manipulasi | Log berantai SHA-256 dan tabel log append-only |

---

## Teknologi

| Lapisan | Teknologi |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, Recharts, React Hook Form, Zod |
| Backend dan data | Supabase (PostgreSQL, Auth, Row Level Security) |
| Integritas | Web Crypto API (SHA-256), trigger append-only di PostgreSQL |
| Hosting | Vercel |

---

## Struktur Repositori

```text
civitas/
├── src/
│   ├── components/     komponen UI yang dipakai ulang
│   ├── pages/          landing, lapor, lacak, petugas, dashboard
│   ├── lib/
│   │   ├── triage.ts   aturan klasifikasi dan SLA
│   │   └── audit.ts    rantai hash SHA-256 dan verifikasi
│   ├── data/           data simulasi
│   └── state/          context aplikasi
├── supabase/
│   └── schema.sql      tabel, trigger, dan kebijakan akses
├── .env.example
└── README.md
```

---

## Menjalankan Secara Lokal

**Prasyarat:** Node.js 18 atau lebih baru dan akun Supabase.

```bash
# 1. Clone
git clone https://github.com/<username>/civitas.git
cd civitas

# 2. Pasang dependensi
npm install

# 3. Atur environment
cp .env.example .env
# isi VITE_SUPABASE_URL dan VITE_SUPABASE_ANON_KEY

# 4. Jalankan
npm run dev
```

Untuk database, buka SQL Editor di Supabase lalu jalankan isi `supabase/schema.sql`.

---

## Status Pengerjaan

- [x] Pemilihan ide dan rancangan fitur
- [ ] Design system dan komponen
- [ ] Landing page
- [ ] Form aduan dan Smart Triage
- [ ] Lacak tiket, SLA countdown, dan verifikasi integritas
- [ ] Dashboard petugas
- [ ] Dashboard publik dan eskalasi
- [ ] Integrasi Supabase dan akses per peran
- [ ] Pengujian, optimasi, dan video demo

---

## Keamanan dan Data

- Seluruh data pada demo adalah **data simulasi**. Tidak ada data pribadi nyata.
- Nama pelapor pada tampilan publik disamarkan, misalnya `Budi S.`
- Kunci rahasia disimpan di environment variable dan tidak masuk ke repositori.
- Akses data diatur dengan Row Level Security di Supabase.
- Penggunaan AI dalam pengembangan dilakukan sesuai ketentuan lomba. Seluruh kode dapat dijelaskan dan dipertanggungjawabkan oleh tim.

---

<div align="center">

### Tim

**Alif** &nbsp;·&nbsp; **Tifa** &nbsp;·&nbsp; **Kaisa**

Dibuat untuk **Techcomfest 2027**, Web Application Competition<br>
*Champions of the Deep: Pioneer of Ultimate Tech Core*

</div>
