# Studio Tint Foto

Aplikasi web untuk mewarnai banyak foto sekaligus ala tint ikon iOS. Foto diproses di perangkat dan tidak diunggah ke server.

## Fitur
- Hingga 500 foto
- Gaya Gelap, Terang, dan Warnai
- Pengaturan warna, kepekatan, kekuatan tint, kecerahan, dan kontras
- Nama asli dipertahankan dan bisa diubah, dengan awalan atau akhiran
- Hasil ZIP yang dipecah per bagian
- Simpan langsung ke folder (browser yang mendukung, misalnya Chrome di komputer)
- Format JPG, PNG, atau WebP

## Cara pakai
Buka lewat GitHub Pages, atau buka `index.html` di browser komputer.

## APK Android (debug)
APK dibuat otomatis oleh GitHub Actions (Capacitor).
1. Push ke branch `main`, atau buka tab **Actions** → **Build Debug APK** → **Run workflow**.
2. Tunggu build selesai, lalu unduh artifact **studio-tint-foto-debug**.
3. Ekstrak ZIP-nya dan pasang `app-debug.apk` di HP (izinkan pemasangan dari sumber tidak dikenal).

Di aplikasi Android, tombol simpan membuka menu bagikan agar hasil bisa disimpan ke Files, Drive, dan lainnya.

## Batasan
- Data EXIF tidak ikut tersimpan.
- GIF animasi menjadi gambar diam.
- HEIC tidak didukung sebagian browser.
