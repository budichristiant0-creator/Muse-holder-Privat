# Panduan Build APK — Muse Holder

Aku pilihkan jalur **cloud (GitHub Actions)** sebagai jalur utama, karena
laptop Franss RAM 4 GB dan CPU lama — Android Studio + emulator di situ
bakal sangat berat, bahkan kemungkinan tidak jalan. Build di cloud gratis,
laptop cuma dipakai upload file dan unduh APK.

## Jalur A — Cloud, disarankan (tanpa Android Studio)

### 1. Buat repo GitHub
1. Buka github.com → New repository → nama misal `muse-holder` → Private.
2. Jangan centang "Add a README" (biar tidak bentrok).

### 2. Upload proyek ini ke repo itu
Paling gampang lewat web GitHub:
1. Di halaman repo kosong, klik **"uploading an existing file"**.
2. Pilih **semua isi** folder `muse-holder` ini (termasuk folder
   `.github` yang tersembunyi — pastikan ikut ter-upload).
3. Commit langsung ke `main`.

Catatan: kalau upload lewat web dan folder `.github` tidak kelihatan,
pakai GitHub Desktop atau `git` dari laptop — tapi tetap, build-nya
nanti jalan di server GitHub, bukan di laptop.

### 3. Tunggu build selesai
1. Buka tab **Actions** di repo → klik run **"Build Muse Holder APK"**.
2. Tunggu sampai centang hijau (biasanya 3–6 menit pertama kali).
3. Kalau merah, klik run-nya, baca baris error paling bawah — kirim
   screenshot-nya ke Mia.

### 4. Unduh APK
1. Di halaman run yang hijau, scroll ke bawah ke bagian **Artifacts**.
2. Unduh **Muse-Holder-debug-apk** (file zip) → ekstrak → dapat
   `app-debug.apk`.
3. Kirim APK itu ke HP (WA / Telegram / kabel USB).

### 5. Pasang di HP
1. Di HP, update dulu **Android System WebView** di Play Store
   (ini syarat multi-profile, kalau tidak login bisa saling menimpa).
2. Buka file APK → izinkan **"Install unknown apps"** untuk aplikasi
   yang membukanya (Chrome / file manager).
3. Pasang → buka **Muse Holder** → tap **+ Akun** → login Muse di
   tiap akun seperti biasa.

## Jalur B — Lokal, Android Studio (hanya kalau laptop kuat)

1. Instal Android Studio Ladybug atau lebih baru (JDK 17 ikut di dalamnya).
2. Open → pilih folder `muse-holder` → tunggu Gradle sync selesai.
3. Colok HP (USB debugging aktif) → Run ▶.
4. Untuk APK: Build → Build App Bundle(s) / APK(s) → Build APK(s),
   file ada di `app/build/outputs/apk/debug/app-debug.apk`.
5. Di laptop 4 GB, tutup semua aplikasi lain dulu, dan **jangan pakai
   emulator** — selalu Run langsung ke HP fisik.

## Kalau gagal

| Gejala | Kemungkinan penyebab |
|---|---|
| Actions merah di langkah Gradle | Versi dependensi berubah / tidak ada internet saat sync — kirim log error-nya |
| APK terpasang tapi peringatan multi-profile muncul | Android System WebView di HP ketinggalan — update di Play Store |
| Login akun kedua menimpa akun pertama | Peringatan di atas belum teratasi, atau WebView HP tidak mendukung MULTI_PROFILE |
| Aplikasi force close saat buka akun | Kirim merek/versi Android HP-nya, biar dicek |

## Setelah APK jadi

- Login tiap akun sekali saja — sesi tersimpan di Profile masing-masing.
- Mode **Pantau** untuk lihat semua akun bareng, tap nama akun untuk
  fullscreen satu akun.
- Logout satu akun: tombol ⎋ di kartu akun itu (menghapus Profile-nya).
