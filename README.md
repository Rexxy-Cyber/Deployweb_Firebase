# Deploy Firebase
# Deploy HTML ke Firebase Hosting

**Panduan praktis deploy website dari Android menggunakan Termux**

[![Firebase Hosting](https://img.shields.io/badge/Firebase-Hosting-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/products/hosting)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![Terminal](https://img.shields.io/badge/Terminal-Termux-000000)](https://termux.dev/)

```
  ██████╗ ███████╗██████╗ ██╗      ██████╗ ██╗   ██╗
  ██╔══██╗██╔════╝██╔══██╗██║     ██╔═══██╗╚██╗ ██╔╝
  ██║  ██║█████╗  ██████╔╝██║     ██║   ██║ ╚████╔╝ 
  ██║  ██║██╔══╝  ██╔═══╝ ██║     ██║   ██║  ╚██╔╝  
  ██████╔╝███████╗██║     ███████╗╚██████╔╝   ██║   
  ╚═════╝ ╚══════╝╚═╝     ╚══════╝ ╚═════╝    ╚═╝   

  ███████╗██╗██████╗ ███████╗ ██████╗  █████╗ ███████╗███████╗
  ██╔════╝██║██╔══██╗██╔════╝ ██╔══██╗██╔══██╗██╔════╝██╔════╝
  █████╗  ██║██████╔╝█████╗   ██████╔╝███████║███████╗█████╗  
  ██╔══╝  ██║██╔══██╗██╔══╝   ██╔══██╗██╔══██║╚════██║██╔══╝  
  ██║     ██║██║  ██║███████╗ ██████╔╝██║  ██║███████║███████╗
  ╚═╝     ╚═╝╚═╝  ╚═╝╚══════╝╚═════╝ ╚═╝  ╚═╝╚══════╝╚══════╝
          ╔══════════════════════════════╗
          ║          Deploy Firebase          ║
          ║       HTML · CSS · JS · Termux    ║
          ║         •Hosting Firebase         ║
          ║           By Crex Modz            ║
          ╚══════════════════════════════╝
```

---

##  Daftar Isian 

- [1. Persiapan](#-1-persiapan)
- [2. Beri izin penyimpanan](#-2-beri-izin-penyimpanan)
- [3. Masuk ke folder website](#-3-masuk-ke-folder-website)
- [4. Login ke Firebase](#-4-login-ke-firebase)
- [5. Hubungkan project dan konfigurasi Hosting](#-5-hubungkan-project-dan-konfigurasi-hosting)
- [6. Deploy website](#-6-deploy-website)
- [7. Update website](#-7-update-website)
- [8. Menggunakan folder lain](#-8-menggunakan-folder-lain)
- [9. Troubleshooting](#-9-troubleshooting)

##  1. Persiapan

Siapkan terlebih dahulu:

- HP Android dan aplikasi **Termux**.
- Akun Google.
- Project yang sudah dibuat di [Firebase Console](https://console.firebase.google.com/).
- Folder website yang berisi file HTML, CSS, JavaScript, gambar, dan aset lainnya.

Contoh struktur folder:

```text
Internal Storage/
└── Download/
    └── website/
        ├── index.html
        ├── dashboard.css
        ├── dashboard.js
        ├── Login.html
        ├── admin.html
        └── assets/
```

> **Penting — keamanan:** Semua file di folder publik Firebase Hosting dapat diakses pengunjung. Jangan simpan password, private key, token rahasia, file database, atau data pribadi di folder ini. JavaScript yang dikirim ke browser juga dapat dilihat pengunjung.

##  2. Beri izin penyimpanan

Buka Termux, jalankan:

```bash
termux-setup-storage
```

Saat Android menampilkan permintaan izin, tekan **Izinkan**. Langkah ini cukup dilakukan sekali.

##  3. Masuk ke folder website

Untuk folder `Download/website`, jalankan:

```bash
cd ~/storage/downloads/website
```

Periksa lokasi:

```bash
pwd -P
```

Hasil yang diharapkan:

```text
/storage/emulated/0/Download/website
```

Lihat isi folder:

```bash
ls -la
```

Pastikan `index.html` dan file website kamu terlihat.

##  4. Login ke Firebase

Jika Firebase CLI belum terpasang, pasang terlebih dahulu:

```bash
npm install -g firebase-tools
```

Kemudian login:

```bash
firebase login
```

Ikuti URL yang muncul, buka browser, lalu login menggunakan akun Google yang memiliki akses ke project Firebase.

Untuk melihat project yang tersedia:

```bash
firebase projects:list
```

## 5. Hubungkan project dan konfigurasi Hosting

Pastikan posisi Termux masih di folder website, lalu jalankan:

```bash
firebase init hosting
```

Pilih konfigurasi berikut:

| Pertanyaan | Pilihan |
|---|---|
| Pilih metode setup | **Use an existing project** |
| Project Firebase | Pilih project tujuan |
| Public directory | `.` |
| Single-page app | `N` |
| GitHub automatic builds | `N`  |
| Overwrite `index.html` | `N`  |
| Install Agent Skills | `N`  |

**Kenapa public directory diisi `.`?**

Karena file `index.html` berada langsung di folder `website`. Tanda titik berarti folder saat ini. Jika file website berada di subfolder khusus, masukkan nama subfolder tersebut.

Setelah konfigurasi selesai, folder website akan memiliki file:

```text
website/
├── firebase.json
├── .firebaserc
├── index.html
├── dashboard.css
├── dashboard.js
└── ...
```

**Jangan hapus `firebase.json` dan `.firebaserc`.** Keduanya menyimpan konfigurasi Hosting dan project yang terhubung.

## 6. Deploy website

Jika konfigurasi sudah selesai, jalankan:

```bash
firebase deploy --only hosting
```

Tunggu proses upload sampai selesai. Jika berhasil, terminal menampilkan:

```text
✔ Deploy complete!

Hosting URL: https://PROJECT-ID.web.app
```

Buka alamat Hosting yang ditampilkan di browser. Ganti `PROJECT-ID` dengan alamat yang benar-benar diberikan Firebase CLI.

##  7. Update website

Setiap kali ingin memperbarui website yang sudah online:

1. Buka `Internal Storage/Download/website` lewat file manager atau editor.
2. Edit atau ganti file HTML, CSS, JavaScript, gambar, dan aset yang diperlukan.
3. Jangan hapus `firebase.json` dan `.firebaserc`.
4. Kembali ke Termux, lalu jalankan:

```bash
cd ~/storage/downloads/website
firebase deploy --only hosting
```

Selesai. Firebase akan menerbitkan isi folder publik terbaru.

> **Tidak perlu menjalankan `firebase init hosting` setiap kali update.** Inisialisasi cukup dilakukan saat menyiapkan folder tersebut pertama kali.

##  8. Menggunakan folder lain

Misalnya website baru berada di `Download/website-baru`:

```bash
cd ~/storage/downloads/website-baru
firebase init hosting
```

Pilih project Firebase yang dituju dan atur public directory sesuai lokasi file website. Jika `index.html` ada langsung di folder itu, gunakan `.`.

Setelah konfigurasi selesai:

```bash
firebase deploy --only hosting
```

Setiap folder yang ingin dideploy secara terpisah perlu memiliki konfigurasi Firebase sendiri.

##  9. Troubleshooting

###  `Not in a Firebase app directory`

Firebase tidak menemukan `firebase.json` di folder tempat perintah dijalankan.

**Solusi:**

```bash
cd ~/storage/downloads/website
ls -la
```

Pastikan `firebase.json` terlihat. Jika belum ada, jalankan `firebase init hosting` dari folder website yang benar.

###  Website menampilkan halaman yang salah

Periksa hal berikut:

- File halaman utama bernama `index.html`.
- `index.html` berada di folder publik yang benar.
- Path CSS, JavaScript, dan gambar sesuai dengan struktur folder.
- File terbaru sudah berhasil di-deploy.

###  Perubahan belum terlihat

- Pastikan terminal menampilkan `Deploy complete!`.
- Muat ulang halaman browser.
- Coba buka melalui tab samaran jika browser masih menampilkan cache lama.

---

##  Perintah cepat untuk update

Setelah setup awal selesai, cukup jalankan dua perintah ini setiap kali ingin menerbitkan perubahan:

```bash
cd ~/storage/downloads/website
firebase deploy --only hosting
```

**Selesai — website HTML kamu sudah siap dipublikasikan!**

Dokumentasi resmi: [Firebase Hosting](https://firebase.google.com/docs/hosting)
