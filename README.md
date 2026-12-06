# Toko Beras Berkualitas

Toko statis berbasis GitHub Pages dengan opsi pemesanan WhatsApp dan pencatatan pesanan ke Firebase Firestore. Halaman admin tersedia di `admin.html`.

## Firebase

1. Di Firebase Console untuk project `dahyat10-ad252`, pastikan **Authentication > Sign-in method > Email/Password** aktif dan buat akun untuk `105841112425@student.unismuh.ac.id`. Jangan menaruh kata sandi di repository.
2. Buka **Firestore Database > Rules**, ganti rules dengan isi `firestore.rules`, lalu tekan **Publish**. Rules mengizinkan pengunjung membuat pesanan tervalidasi (maksimal 10 baris, 50 karung per baris), tetapi hanya akun admin di atas yang dapat membaca atau mengubah statusnya. Setiap subtotal dan total pesanan harus cocok dengan harga katalog. Jika nama atau harga produk berubah, perbarui katalog di `index.html` dan pemetaan `validProduct` di rules.
3. Buka **Authentication > Settings > Authorized domains** dan tambahkan domain GitHub Pages yang menyajikan situs, misalnya `105841112425-maker.github.io` (atau domain kustom Anda). Tambahkan `localhost` hanya jika menguji lokal.
4. Firebase web config ada di `firebase-config.js`. Konfigurasi web/API key ini memang dipakai browser; perlindungan data dilakukan oleh Firestore Security Rules, bukan dengan menyembunyikan config.

## Deploy ke GitHub Pages

Pastikan GitHub Pages di repository memakai branch publikasi yang benar (umumnya `main`, folder `/ (root)`). Push perubahan ke branch tersebut; jika perubahan dibuat di branch fitur, gabungkan branch itu ke `main` agar Pages menerbitkannya. Setelah deploy, buka toko dan `https://<domain-pages>/admin.html`.

Sebelum deploy, Firebase Console steps di atas harus selesai. Uji pesanan dengan mengirimkan satu pesanan lalu masuk ke panel admin untuk memastikan pesanan tampil dan status dapat diperbarui.
