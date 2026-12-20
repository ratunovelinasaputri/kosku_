# Kosku – Aplikasi Manajemen Kos & Pembayaran Sewa (Java + Firebase Firestore)

## Cara menjalankan
1. Buka folder `Kosku` di **Android Studio (Koala / 2024.1+)**, biarkan Gradle sync (JDK 17).
2. Buat project di https://console.firebase.google.com
   - **Add app → Android**, package name: `com.kosku.app`
   - Unduh `google-services.json`, **timpa** file `app/google-services.json` (yang ada hanya placeholder).
   - **Build → Authentication → Sign-in method → Email/Password → Enable**
   - **Build → Firestore Database → Create database** (mode production), pilih region (mis. `asia-southeast2` Jakarta).
   - Tab **Rules** di Firestore: salin isi `firestore.rules` → **Publish**.
3. Run di emulator / HP (Android 10+, minSdk 29).

## Alur pakai
1. **Mulai** → daftar sebagai Pemilik (nama, nama kos, email, sandi).
2. Pemilik: tab **Kamar → Tambah kamar**, lalu ketuk kamar Kosong → **Tambah penyewa**
   (isi email + sandi awal; akun login penyewa otomatis dibuat).
3. Tagihan bulan berjalan dibuat otomatis saat pemilik membuka Beranda/Tagihan.
4. Penyewa login lewat tab **Penyewa** → bayar tagihan, buat pengaduan, lihat pengumuman.

## Struktur koleksi Firestore
users, rooms, tenants, bills (id = `{tenantId}_{yyyy-MM}`), complaints, expenses, announcements.
