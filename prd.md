# Product Requirements Document (PRD)
## Website Company Profile "Umroh Resmi Kediri - Jennaty"

### 1. Ringkasan Proyek
**Nama Proyek:** Jennaty Umroh Website Profile
**Kategori:** Travel Umroh
**Lokasi:** Kediri, Jawa Timur
**Platform:** Website (Landing Page / Single-Page Application)
**Deskripsi:**
Pembuatan website profil profesional untuk agen travel umroh "Jennaty" yang berlokasi di Kediri. Website ini dirancang untuk memberikan informasi komprehensif kepada calon jamaah terkait paket umroh, jadwal keberangkatan, dan fasilitas. Fokus utama website adalah membangun kepercayaan (*trust*) melalui testimoni dan mempermudah konversi pendaftaran melalui tombol *Call-to-Action* (CTA) WhatsApp.

---

### 2. Tujuan Proyek
*   Menjadi pusat informasi resmi (*landing page*) bagi audiens yang berasal dari media sosial Jennaty (Instagram, Facebook, TikTok).
*   Menyajikan katalog paket umroh dan jadwal keberangkatan secara terstruktur dan mudah dipahami.
*   Meningkatkan *conversion rate* pendaftaran umroh dengan mengarahkan calon jamaah langsung ke WhatsApp admin (0811-3501-984).
*   Menampilkan kredibilitas dan *social proof* melalui testimoni jamaah.

---

### 3. Target Pengguna
*   Masyarakat muslim (usia produktif hingga lansia) yang berdomisili di Kediri dan sekitarnya, serta masyarakat Indonesia pada umumnya.
*   Calon jamaah yang mencari travel umroh terpercaya dengan fasilitas jelas.
*   Pengguna perangkat *mobile* (mayoritas audiens dari Instagram/TikTok) dan *desktop*.

---

### 4. Spesifikasi Teknis & Desain
**Tumpukan Teknologi (Tech Stack) Rekomendasi:**
*   **Struktur:** HTML5 murni atau kerangka kerja ringan (Vite / React) jika butuh interaktivitas tinggi.
*   **Styling:** TailwindCSS untuk memastikan website sangat responsif, terutama untuk tampilan seluler.
*   **Interaktivitas:** JavaScript untuk slider testimoni, *accordion* FAQ, dan *routing* pesan WhatsApp otomatis.

**Sistem Desain (Design System):**
*   **Palet Warna:** 
    *   *Magenta/Pink* (Identitas Merek Utama)
    *   *Gold / Emas* (Kesan Premium, Elegan, dan Eksklusif)
    *   *White / Off-White* (Latar belakang yang bersih)
*   **Tipografi:**
    *   `Playfair Display` atau `Lora` (Serif): Untuk tajuk (Heading) agar terlihat klasik dan mewah.
    *   `Inter` atau `Poppins` (Sans-Serif): Untuk teks badan agar mudah dibaca di layar kecil.
*   **Gaya Visual:** Bersih, modern, menonjolkan foto-foto autentik jamaah Jennaty, suasana Makkah/Madinah, dengan transisi *scroll* yang halus.

---

### 5. Kebutuhan Fitur (Feature Requirements)

#### 5.1. Navigasi & Hero Section
*   **Navigasi (Sticky Header):** Terdapat Logo Jennaty, menu tautan ke (Paket, Jadwal, Fasilitas, Testimoni), dan tombol sekunder "Tanya Admin".
*   **Hero Section:** 
    *   Gambar/video latar belakang berkualitas tinggi (suasana ibadah atau Ka'bah).
    *   Headline persuasif (contoh: "Wujudkan Ibadah Umroh Nyaman dan Aman bersama Jennaty").
    *   Tombol CTA Utama: **"Daftar Umroh Sekarang"**.

#### 5.2. Layanan & Fasilitas
*   **Daftar Fasilitas:** Menampilkan ikon dan deskripsi singkat fasilitas yang didapat jamaah (contoh: Hotel â­4/â­5, Tiket Pesawat PP, Visa Umroh, Bus Full AC, Makan 3x Sehari, Muthaffif berpengalaman, Perlengkapan Umroh).

#### 5.3. Paket Umroh & Jadwal Keberangkatan
*   **Kartu Paket (Package Cards):** Menampilkan opsi paket (misal: Paket Reguler 9 Hari, Paket VIP, dll).
*   **Detail per Kartu:**
    *   Nama Paket & Harga.
    *   Bulan/Tanggal Keberangkatan.
    *   Maskapai & Hotel yang digunakan.
    *   Tombol CTA: **"Pilih Paket Ini"** (Mengarahkan ke WA dengan pesan *template* spesifik sesuai paket).

#### 5.4. Testimoni Jamaah (Social Proof)
*   **Carousel / Slider:** Menampilkan ulasan, kutipan pengalaman, atau embed video jamaah yang sudah berangkat menggunakan jasa Jennaty.
*   Tujuannya untuk membangun kepercayaan (krusial untuk bisnis travel umroh).

#### 5.5. Integrasi Ekosistem Media Sosial
*   **Social Section:** Bagian yang menampilkan ikon dan tautan langsung ke platform konten Jennaty:
    *   Instagram (`@umrohjennaty`)
    *   Facebook
    *   TikTok
*   **Widget Instagram (Opsional):** Menampilkan beberapa *feed* Instagram terbaru secara langsung di website.

#### 5.6. Integrasi Pemesanan & Footer
*   **Floating WhatsApp Button:** Tombol logo WhatsApp yang selalu melayang di sudut kanan bawah layar, terhubung ke nomor `+62 811-3501-984`.
*   **Footer:**
    *   Informasi kontak lengkap (Alamat di Kediri, Nomor Telepon/WA, Email).
    *   Logo legalitas/izin resmi dari Kemenag (sangat disarankan untuk kredibilitas).
    *   Tautan media sosial.
    *   Copyright.

---

### 6. Analisis Lanjutan & Rekomendasi
1.  **Fokus Mobile-First:** Karena *traffic* akan banyak didorong dari *link* di bio Instagram dan TikTok, desain harus 100% dioptimalkan untuk layar HP (tombol besar, teks mudah dibaca, *loading* cepat).
2.  **Kemudahan Kontak:** Pastikan tautan WhatsApp tidak hanya menuju nomornya, tetapi sudah menggunakan API *pre-filled message* seperti: `https://wa.me/628113501984?text=Halo%20Admin%20Jennaty,%20saya%20ingin%20tanya%20tentang%20paket%20Umroh...`
3.  **Aset:** Membutuhkan logo resolusi tinggi, foto/video dokumentasi asli dari Instagram Jennaty untuk menggantikan gambar *placeholder* saat pengembangan *prototype*.

