# Alat Bantu Guru SD

Alat bantu gratis untuk guru Sekolah Dasar di Indonesia: membuat catatan wali kelas rapor dan merekap absensi siswa. Satu berkas HTML, tanpa instalasi, tanpa akun, dan semua proses berjalan lokal di browser — data siswa tidak pernah dikirim ke mana pun.

## Fitur

### 1. Pembuat Catatan Wali Kelas
- Masukkan daftar nama siswa, satu nama per baris.
- Pilih kelas (1–6), semester, kategori capaian, mata pelajaran terkuat, mata pelajaran yang perlu ditingkatkan, dan catatan kehadiran tiap siswa.
- Hasilnya catatan wali kelas khusus SD dengan pola **apresiasi – saran – harapan**, tiga kalimat per siswa.
- Redaksi kalimat bervariasi antar siswa walaupun kategorinya sama, dengan bank kalimat yang besar.
- Tombol acak ulang variasi, salin per catatan, salin semua, dan unduh sebagai berkas `.txt`.

### 2. Rekap Absensi
- Tempel data absensi harian dengan kode **H** (Hadir), **S** (Sakit), **I** (Izin), **A** (Alfa), atau isi hitungan manual Sakit/Izin/Alfa per siswa.
- Menghitung total Hadir, Sakit, Izin, Alfa, dan persentase kehadiran tiap siswa beserta total kelas.
- Tabel hasil siap disalin ke Excel atau e-Rapor, dan bisa diunduh sebagai CSV.

### 3. e-Rapor SD Sat Set ASN
- Berkas `e-rapor.html`: nilai per Tujuan Pembelajaran (TP) + SAS, nilai akhir berbobot, deskripsi capaian otomatis dari TP terbaik dan TP di bawah KKTP, leger berperingkat, unduh CSV, cetak/PDF. Semua lokal di browser.

### 4. Jurnal Mengajar SD Sat Set ASN
- Berkas `jurnal-mengajar.html`: jurnal harian per jam pelajaran, absensi cepat H/S/I/A, nilai harian, refleksi, rekap bulanan, cetak/PDF, CSV, cadangan JSON. Lokal di browser.

### 5. Ujian CBT SD Sat Set ASN
- Berkas `ujian-cbt.html`: bank soal pilihan ganda, impor soal teks, ujian ber-timer dengan acak soal dan opsi, nilai otomatis, pembahasan, analisis butir, riwayat hasil, CSV, cetak soal dan kunci. Lokal di browser.

### 6. Bel Sekolah SD Sat Set ASN
- Berkas `bel-sekolah.html`: jadwal bel per profil hari dan ujian, bel otomatis dari speaker perangkat, pengumuman suara bahasa Indonesia, kalender libur. Halaman harus tetap terbuka.

## Cara memakai

1. Unduh berkas `index.html` dari repo ini.
2. Buka berkas itu di browser apa pun (Chrome, Edge, Firefox) di laptop atau HP. Tidak perlu internet setelah berkas terunduh, kecuali font tampilan.
3. Pilih tab **Catatan Wali Kelas** atau **Rekap Absensi**, isi datanya, lalu salin hasilnya.

Atau aktifkan GitHub Pages pada repo ini (Settings → Pages → Deploy from a branch → `main`), lalu alat ini bisa dibuka langsung dari alamat `https://<username>.github.io/alat-bantu-guru-sd/`.

## Privasi

Semua perhitungan berjalan di browser pengguna. Tidak ada server, tidak ada pelacakan, tidak ada data yang dikirim atau disimpan di luar perangkat. Nama siswa yang dimasukkan hanya hidup selama halaman terbuka.

## Kontribusi

Laporan bug dan usulan fitur sangat diterima lewat Issues. Usulan tambahan bank kalimat catatan wali kelas juga diterima lewat Pull Request.

## Lisensi

[MIT](LICENSE) — bebas dipakai, disalin, dan dikembangkan, termasuk untuk keperluan sekolah.
