# Alat Bantu Guru SD

Alat bantu gratis untuk guru Sekolah Dasar di Indonesia, enam alat dalam satu tempat: Catatan Wali Kelas, Rekap Absensi, e-Rapor, Jurnal Mengajar, Ujian CBT, dan Bel Sekolah. Tanpa instalasi, tanpa akun, semua proses berjalan lokal di browser — data siswa tidak pernah dikirim ke server mana pun. Buka langsung di https://satset-asn.github.io/alat-bantu-guru-sd/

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

1. Buka https://satset-asn.github.io/alat-bantu-guru-sd/ di browser apa pun, laptop atau HP.
2. Pilih salah satu dari enam tab alat, isi datanya, lalu salin, unduh, atau cetak hasilnya.
3. Rekap absensi dan catatan wali dari halaman utama bisa dikirim satu klik ke e-Rapor.

Bisa juga diunduh berkas HTML-nya dari repo ini dan dibuka luring, kecuali font tampilan.

## Privasi

Semua perhitungan berjalan di browser pengguna. Tidak ada server dan tidak ada pelacakan. Data tersimpan lokal di browser perangkat pengguna (localStorage) agar tidak hilang saat halaman ditutup, tidak pernah dikirim ke mana pun, dan bisa dihapus lewat tombol reset atau cadangan di tiap alat.

## Kontribusi

Laporan bug dan usulan fitur sangat diterima lewat Issues. Usulan tambahan bank kalimat catatan wali kelas juga diterima lewat Pull Request.

## Lisensi

[MIT](LICENSE) — bebas dipakai, disalin, dan dikembangkan, termasuk untuk keperluan sekolah.
