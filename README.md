# **Kawan Skill**
## Marketplace Jasa & Pertukaran Keahlian Antar-Mahasiswa

<p align="center">
  <img src="assets/logo.svg" alt="Logo Kawan Skill" width="110" />
</p>

<p align="center">
  <b>Platform marketplace berbasis web yang menghubungkan mahasiswa untuk saling memonetisasi keahlian (<i>Minta Tolong</i>) maupun bertukar pengetahuan secara gratis melalui fitur (<i>Tukar Skill</i>).</b>
</p>

<p align="center">
  <a href="https://github.com/ryhn-ap/kawan-skill/actions/workflows/deploy.yml">
    <img src="https://github.com/ryhn-ap/kawan-skill/actions/workflows/deploy.yml/badge.svg" alt="GitHub Pages Deploy" />
  </a>
  <!-- <img src="https://img.shields.io/badge/Status-Production%20Ready-0E8A80?style=for-the-badge" alt="Status" /> -->
  <img src="https://img.shields.io/badge/Frontend-HTML5%20%7C%20Tailwind%20%7C%20JS-FF8524?style=for-the-badge" alt="Frontend" />
  <img src="https://img.shields.io/badge/Backend-Supabase-3ECF8E?style=for-the-badge&logo=supabase" alt="Supabase" />
</p>

---

## Pengenalan Website

**Kawan Skill** adalah direktori dan marketplace jasa mikro berbasis web yang dirancang khusus untuk ekosistem mahasiswa. Melalui platform ini, pengunjung dapat mencari rekan mahasiswa berbakat berdasarkan kategori keahlian, mempekerjakan mereka untuk membantu menyelesaikan kebutuhan teknis maupun kreatif (*Minta Tolong*), atau menjalin kolaborasi belajar lintas disiplin secara gratiscuma (*Tukar Skill*).

Seluruh alur komunikasi dirancang ringkas dan praktis: pemohon cukup mengisi formulir kebutuhan singkat pada profil penyedia skill, lalu sistem otomatis menyusun draf pesan terstruktur yang langsung terhubung ke ruang obrolan **WhatsApp** penyedia.

---

## Latar Belakang & Alasan Pembuatan Proyek

Proyek ini lahir sebagai bagian dari tugas mata kuliah **Technopreneurship** berbasis kurikulum kewirausahaan praktis (*Wadhwani Foundation*), berangkat dari dua permasalahan nyata yang sering ditemui di lingkungan kampus:

1. **Dari Sisi Pencari Bantuan (*Demand*)**: Mahasiswa kerap menghadapi kendala teknis pada tugas atau proyek di luar bidang studinya (seperti desain grafis, pembuatan web, pemrograman, *video editing*, atau penulisan), namun kesulitan mencari rekan sebaya yang terpercaya, fleksibel, dan memiliki tarif ramah kantong mahasiswa.
2. **Dari Sisi Pemilik Keahlian (*Supply*)**: Banyak mahasiswa memiliki keterampilan praktis yang mumpuni, tetapi belum memiliki wadah terstruktur di lingkungan kampus untuk menyalurkan bakatnya, membangun portofolio kerja nyata, serta memperoleh penghasilan tambahan.

**Kawan Skill** hadir menjembatani kedua kebutuhan tersebut dengan mengutamakan kemudahan akses, transparansi tarif, dan budaya saling bantu antar-mahasiswa.

---

## Fitur Utama

* **Minta Tolong (Layanan Jasa Mikro Berbayar)**
  Pengunjung publik dapat menelusuri katalog, memfilter penyedia berdasarkan kategori maupun rentang tarif, serta memesan jasa secara langsung **tanpa wajib membuat akun**.
* **Tukar Skill (Kolaborasi & Barter Ilmu Gratis)**
  Wadah pertukaran keahlian antar-mahasiswa tanpa biaya (misalnya bertukar kemampuan desain UI/UX dengan bimbingan pemrograman) bagi pengguna yang telah masuk (*login*) dan memiliki profil aktif.
* **Status Ketersediaan Dinamis (*Availability Badge*)**
  Penyedia keahlian dapat memperbarui status kesibukan mereka secara mandiri (*Sedang Free*, *Sedang Menerima Pekerjaan*, *Sedang Bertukar Skill*, *Tidak Aktif*, atau *Liburan*). Tombol pemesanan hanya aktif saat penyedia berstatus **Sedang Free**.
* **Tampilan Dual Theme (Light Mode & Dark Mode)**
  Mendukung peralihan tema **Light Mode** (latar hangat berkontras tinggi sebagai tampilan bawaan) dan **Dark Mode** yang tersimpan otomatis sesuai preferensi pengguna.serta menu navigasi responsif untuk perangkat *mobile*.
* **Privasi Kontak & Integrasi WhatsApp Otomatis**
  Nomor WhatsApp penyedia tidak dipajang secara terbuka pada halaman publik untuk mencegah *spam*, melainkan terintegrasi langsung melalui tombol pengalihan pesan otomatis.
* **Sistem Ulasan Terverifikasi Berbasis Tautan Unik**
  Ulasan dan rating hanya dapat dikirim melalui tautan undangan khusus sekali pakai yang dibuat oleh penyedia skill setelah interaksi selesai, dilengkapi label pembeda antara **Pengguna Terdaftar** dan **Pengguna Eksternal**.

### Kategori Keahlian yang Tersedia
1. **Desain Grafis** (Logo, poster acara, infografis, konten media sosial)
2. **Web & Aplikasi** (*Landing page*, perbaikan skrip web, integrasi antarmuka)
3. **Bahasa Pemrograman** (Bimbingan Python, C++, Java, logika algoritma)
4. **Editing** (Video pendek/Reels, penyuntingan audio, video presentasi)
5. **Penulisan** (*Proofreading* dokumen, penyuntingan naskah, perapian sitasi)

---

## Keunggulan & Manfaat (Value Proposition)

* **Akses Cepat Tanpa Hambatan (*Low Friction*)**: Pencari jasa dapat langsung menjelajahi katalog dan menghubungi penyedia keahlian tanpa proses registrasi yang panjang.
* **Solusi Dua Jalur yang Inklusif**: Mengakomodasi mahasiswa yang membutuhkan jasa cepat dengan tarif mahasiswa sekaligus memfasilitasi mahasiswa yang ingin belajar bersama secara gratis lewat barter keahlian.
* **Tanpa Potongan Biaya Platform di Tahap Awal**: Negosiasi dan kesepakatan transaksi berlangsung langsung antar-rekan mahasiswa melalui WhatsApp dengan transparansi penuh.

---

## Teknologi yang Digunakan

Kawan Skill dibangun menggunakan pendekatan web modern yang ringan, responsif, dan efisien:

* **Frontend**: HTML5, Tailwind CSS, dan Vanilla JavaScript (ES Modules) dengan dukungan sistem tema ganda (*CSS Custom Properties*).
* **Backend & Database**: **Supabase** (PostgreSQL untuk penyimpanan data profil, keahlian, dan ulasan; Supabase Auth untuk autentikasi email; serta Supabase Storage untuk foto profil).
* **Integrasi Komunikasi**: WhatsApp Click-to-Chat API untuk pembuatan draf pesan otomatis.
* **Hosting & Otomasi Deploy**: **GitHub Pages** dengan alur *continuous deployment* melalui **GitHub Actions**.

---

## Tim Pengembang

Kawan Skill dikembangkan oleh tim mahasiswa beranggotakan **3 orang** dengan pembagian peran kolaboratif:

* **Teknis & Pengembangan Web (1 Orang)** — Bertanggung jawab atas perancangan antarmuka pengguna (UI/UX), pengembangan logika aplikasi web, integrasi basis data serta autentikasi Supabase, dan manajemen *deployment*.
* **Testing (1 Orang)** - Bertanggung jawab melakukan testing website baik dari desktop maupun mobile. Menguji UI/UX website, serta menguji setiap fitur yang ada.
* **Pemasaran, Riset & Penjaminan Mutu (1 Orang)** — Bertanggung jawab atas validasi kebutuhan pengguna di lingkungan kampus, kurasi data portofolio pengguna awal, serta strategi pengenalan produk.

---

<p align="center">
  Dibuat dengan semangat kolaborasi mahasiswa • <i>Kawan Belajar, Kawan Berkarya.</i>
</p>