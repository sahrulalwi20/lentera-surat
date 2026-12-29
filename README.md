# 🏮 LENTERA SDN PULE 1

<div align="center">
<img src="./logo.png" alt="Logo LENTERA SDN PULE 1" width="180" />
  
**Layanan Elektronik Tata Persuratan dan Arsip — SD Negeri Pule 1** </div>

Aplikasi web modern berbasis *serverless* dan *Progressive Web App (PWA)* untuk mengelola pencatatan surat masuk, penerbitan nomor surat keluar otomatis sesuai regulasi kedinasan, serta pemantauan disposisi tindak lanjut secara *real-time*.

---

## ✨ Fitur Utama

- **📊 Dashboard Ringkasan Persuratan:** Statistik cepat surat yang perlu didisposisi, total surat masuk, total surat keluar, serta daftar aktivitas surat terbaru.
- **📥 Manajemen Surat Masuk:** Pencatatan nomor agenda, nomor surat asli, tanggal surat, tanggal terima, pengirim, perihal, sifat surat, status tindak lanjut, dan tautan arsip digital (Google Drive).
- **📤 Manajemen Surat Keluar & Penomoran Otomatis:** Cukup memasukkan nomor urut surat, sistem otomatis menyusun format nomor lengkap sesuai pengaturan:
  `Kode Surat / Nomor Surat / Kode Lembaga / Tahun`
- **📚 Master Kode Surat Dinas (Perbup No. 107 Tahun 2022):** Dilengkapi daftar klasifikasi kode surat dinas pendidikan yang dapat ditambah, dihapus, atau diatur melalui menu **Pengaturan**.
- **🔍 Pencarian & Filter Spesifik:** Filter surat masuk dan surat keluar berdasarkan **Nomor Surat/Agenda**, **Nama/Perihal Surat**, **Tanggal Surat**, serta status surat.
- **🔀 Lembar Disposisi:** Penerusan instruksi surat masuk kepada staf/bidang terkait lengkap dengan tenggat waktu penyelesaian.
- **🔐 Keamanan Dual-Admin Google Sign-In:** Autentikasi menggunakan akun Gmail resmi yang dikunci secara berlapis melalui aplikasi dan *Firebase Firestore Security Rules* (maksimal 2 akun Gmail Admin terdaftar).
- **📱 Responsif & PWA Ready:** Tampilan adaptif untuk layar desktop (sidebar kiri) maupun perangkat seluler (navigasi bawah melayang) dan dapat dipasang ke layar utama (*Add to Home Screen*).

---

## 🛠️ Teknologi yang Digunakan

- **Frontend:** HTML5, Tailwind CSS, Lucide Icons, Vanilla JavaScript (ES Modules)
- **Backend & Database:** Firebase Authentication (Google Provider) & Cloud Firestore
- **Hosting & Deployment:** GitHub + Vercel

---

## 📂 Struktur Repositori

```text
├── index.html          # Kode utama aplikasi (UI, logika, PWA manifest & Service Worker)
├── firestore.rules     # Aturan keamanan database Cloud Firestore
└── README.md           # Dokumentasi proyek
```

---

## 🚀 Panduan Konfigurasi & Deployment

### 1. Konfigurasi Firebase
1. Buat proyek baru di [Firebase Console](https://console.firebase.google.com/).
2. Aktifkan **Authentication > Sign-in method > Google**.
3. Aktifkan **Firestore Database** dalam mode produksi, lalu tempelkan isi file `firestore.rules` pada tab **Rules** (pastikan mengganti 2 alamat Gmail Admin Anda) dan klik **Publish**.
4. Salin konfigurasi Web App (`firebaseConfig`) dari menu **Project Settings**.

### 2. Penyesuaian `index.html`
Buka file `index.html` dan perbarui bagian konfigurasi di dalam `<script type="module">`:

```javascript
const IS_PREVIEW = false;

const ALLOWED_ADMIN_EMAILS = [
  "emailadmin1@gmail.com",
  "emailadmin2@gmail.com"
];

const firebaseConfig = {
  apiKey: "API_KEY_ANDA",
  authDomain: "PROJECT_ID.firebaseapp.com",
  projectId: "PROJECT_ID",
  storageBucket: "PROJECT_ID.appspot.com",
  messagingSenderId: "SENDER_ID",
  appId: "APP_ID"
};
```

### 3. Deploy ke Vercel
1. Hubungkan repositori GitHub ini ke [Vercel](https://vercel.com/) dan lakukan **Deploy**.
2. Salin domain Vercel yang dihasilkan (contoh: `lentera-sdnpule1.vercel.app`).
3. Tambahkan domain tersebut ke Firebase Console pada menu **Authentication > Settings > Authorized domains** agar proses login Google berjalan lancar.

---

© 2026 **SD Negeri Pule 1** — Layanan Elektronik Tata Persuratan dan Arsip.
