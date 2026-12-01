Deploy Firebase

Deploy HTML ke Firebase Hosting

Panduan praktis deploy website dari Android menggunakan Termux

echo -e "\e[1;33m"
echo "  ██████╗ ███████╗██████╗ "
echo "  ██╔══██╗██╔════╝██╔══██╗"
echo "  ██║  ██║█████╗  ██████╔╝"
echo "  ██║  ██║██╔══╝  ██╔═══╝ "
echo "  ██████╔╝███████╗██║     "
echo "  ╚═════╝ ╚══════╝╚═╝     "
echo -e "\e[0m"
echo -e "\e[1;37m╔══════════════════════════════╗\e[0m"
echo -e "\e[1;37m║\e[0m  \e[1;33m🔥 Deploy Firebase\e[0m          \e[1;37m║\e[0m"
echo -e "\e[1;37m║\e[0m  \e[0;90mHTML · CSS · JS · Termux\e[0m    \e[1;37m║\e[0m"
echo -e "\e[1;37m║\e[0m  \e[0;32m● hosting ready\e[0m             \e[1;37m║\e[0m"
echo -e "\e[1;37m╚══════════════════════════════╝\e[0m"

Daftar Isi

• 1. Persiapan
• 2. Beri izin penyimpanan
• 3. Masuk ke folder website
• 4. Login ke Firebase
• 5. Hubungkan project dan konfigurasi Hosting
• 6. Deploy website
• 7. Update website
• 8. Menggunakan folder lain
• 9. Troubleshooting

1. Persiapan

Siapkan terlebih dahulu:

• HP Android dan aplikasi Termux.
• Akun Google.
• Project yang sudah dibuat di Firebase Console.
• Folder website yang berisi file HTML, CSS, JavaScript, gambar, dan aset lainnya.

Contoh struktur folder:

Internal Storage/
└── Download/
    └── website/
        ├── index.html
        ├── dashboard.css
        ├── dashboard.js
        ├── Login.html
        ├── admin.html
        └── assets/

Penting — keamanan: Semua file di folder publik Firebase Hosting dapat diakses pengunjung. Jangan simpan password, private key, token rahasia, file database, atau data pribadi di folder ini. JavaScript yang dikirim ke browser juga dapat dilihat pengunjung.

2. Beri izin penyimpanan

Buka Termux, jalankan:

termux-setup-storage

Saat Android menampilkan permintaan izin, tekan Izinkan. Langkah ini cukup dilakukan sekali.

3. Masuk ke folder website

Untuk folder Download/website, jalankan:

cd ~/storage/downloads/website

Periksa lokasi:

pwd -P

Hasil yang diharapkan:

/storage/emulated/0/Download/website

Lihat isi folder:

ls -la

Pastikan index.html dan file website kamu terlihat.

4. Login ke Firebase

Jika Firebase CLI belum terpasang, pasang terlebih dahulu:

npm install -g firebase-tools

Kemudian login:

firebase login

Ikuti URL yang muncul, buka browser, lalu login menggunakan akun Google yang memiliki akses ke project Firebase.

Untuk melihat project yang tersedia:

firebase projects:list

5. Hubungkan project dan konfigurasi Hosting

Pastikan posisi Termux masih di folder website, lalu jalankan:

firebase init hosting

Pilih konfigurasi berikut:

Pertanyaan
Pilihan
Pilih metode setup
Use an existing project
Project Firebase
Pilih project tujuan
Public directory
.
Single-page app
N
GitHub automatic builds
N
Overwrite index.html
N
Install Agent Skills
N

Kenapa public directory diisi .?

Karena file index.html berada langsung di folder website. Tanda titik berarti folder saat ini. Jika file website berada di subfolder khusus, masukkan nama subfolder tersebut.

Setelah konfigurasi selesai, folder website akan memiliki file:

website/
├── firebase.json
├── .firebaserc
├── index.html
├── dashboard.css
├── dashboard.js
└── ...

Jangan hapus firebase.json dan .firebaserc. Keduanya menyimpan konfigurasi Hosting dan project yang terhubung.

6. Deploy website

Jika konfigurasi sudah selesai, jalankan:

firebase deploy --only hosting

Tunggu proses upload sampai selesai. Jika berhasil, terminal menampilkan:

✔ Deploy complete!

Hosting URL: https://PROJECT-ID.web.app

Buka alamat Hosting yang ditampilkan di browser. Ganti PROJECT-ID dengan alamat yang benar-benar diberikan Firebase CLI.

7. Update website

Setiap kali ingin memperbarui website yang sudah online:

1. Buka Internal Storage/Download/website lewat file manager atau editor.
2. Edit atau ganti file HTML, CSS, JavaScript, gambar, dan aset yang diperlukan.
3. Jangan hapus firebase.json dan .firebaserc.
4. Kembali ke Termux, lalu jalankan:
cd ~/storage/downloads/website
firebase deploy --only hosting

Selesai. Firebase akan menerbitkan isi folder publik terbaru.

Tidak perlu menjalankan firebase init hosting setiap kali update. Inisialisasi cukup dilakukan saat menyiapkan folder tersebut pertama kali.

8. Menggunakan folder lain

Misalnya website baru berada di Download/website-baru:

cd ~/storage/downloads/website-baru
firebase init hosting

Pilih project Firebase yang dituju dan atur public directory sesuai lokasi file website. Jika index.html ada langsung di folder itu, gunakan ..

Setelah konfigurasi selesai:

firebase deploy --only hosting

Setiap folder yang ingin dideploy secara terpisah perlu memiliki konfigurasi Firebase sendiri.

9. Troubleshooting

Not in a Firebase app directory

Firebase tidak menemukan firebase.json di folder tempat perintah dijalankan.

Solusi:

cd ~/storage/downloads/website
ls -la

Pastikan firebase.json terlihat. Jika belum ada, jalankan firebase init hosting dari folder website yang benar.

Website menampilkan halaman yang salah

Periksa hal berikut:

• File halaman utama bernama index.html.
• index.html berada di folder publik yang benar.
• Path CSS, JavaScript, dan gambar sesuai dengan struktur folder.
• File terbaru sudah berhasil di-deploy.

Perubahan belum terlihat

• Pastikan terminal menampilkan Deploy complete!.
• Muat ulang halaman browser.
• Coba buka melalui tab samaran jika browser masih menampilkan cache lama.

Perintah cepat untuk update

Setelah setup awal selesai, cukup jalankan dua perintah ini setiap kali ingin menerbitkan perubahan:

cd ~/storage/downloads/website
firebase deploy --only hosting

Selesai — website HTML kamu sudah siap dipublikasikan!

Dokumentasi resmi: Firebase Hosting
