# Fit-M
Aplikasi kesehatan offline: profil & BMI, tracking GPS (jalan, lari, sepeda, lainnya), pengingat jika terlalu lama bergerak, riwayat aktivitas / keluhan / makanan / obat, serta saran penanganan kesehatan.

## Fitur
- **Ikon & penutup**: ikon aplikasi (hati + tangan) dibuat adaptif dari `assets/` (icon-only, icon-foreground, icon-background), nama peluncur "Fit-M", logo di header, dan tombol ✕ di pojok kanan atas untuk menutup aplikasi.
- **Streak 🔥**: hitungan hari beruntun bergerak 30 menit atau lebih, tampil di Beranda. **Tombol +1 🥤** untuk menambah gelas air langsung dari Beranda.
- **Pengingat foto**: kartu Progres foto (ringkas; foto muncul saat diketuk) berkedip lembut bila foto bulan ini belum ada dan tanggal sudah lewat 15.
- **Cadangan data** (Profil): Ekspor semua data dan foto ke file .json (dibagikan lewat menu Bagikan, mis. ke Drive atau WhatsApp) dan Pulihkan dari file tersebut saat ganti HP.
- **Beranda personal**: foto profil besar (ketuk untuk ganti, kamera atau galeri) dengan sapaan sesuai waktu (pagi, siang, sore, malam), nama, dan tanggal hari ini.
- **Progres foto bulanan** (Beranda › Progres foto bulanan, juga di Profil): simpan satu foto tiap bulan beserta berat badan dan catatan, lihat riwayat per bulan dengan selisih berat, perbandingan awal vs terbaru, dan layar penuh saat foto diketuk. Foto dikompres dan tersimpan di HP.
- **Target berat badan** (menu utama Target; ringkasan program juga tampil di Beranda): pilih turun, naik, atau jaga berat; atur target kg dan laju per minggu. Aplikasi menghitung target kalori, protein, rencana aktivitas mingguan, dan workout (sirkuit untuk turun, latihan kekuatan untuk naik, campuran untuk jaga) per level. Progres tampil di Beranda: bilah progres, kurva berat aktual vs rencana vs target, perubahan 7 hari, estimasi tanggal tercapai, dan input cepat berat badan.
- **Gerak**: rekam jarak, durasi, kecepatan/pace, kalori, dan rute lewat GPS. Bisa dijeda; ada catat manual tanpa GPS.
- **Pengingat**: notifikasi istirahat bila bergerak melebihi batas (otomatis menyesuaikan umur, IMT, dan kondisi), plus pengingat minum.
- **Obat**: jadwal minum obat per jam dan hari, notifikasi berulang dengan tombol *Sudah diminum*, *Tunda 10 mnt*, dan *Terlewat*, daftar dosis hari ini, kepatuhan 7 hari, dan tercatat otomatis di Riwayat.
- **Gaya hidup & latihan** (Saran › Gaya hidup / Latihan): quote harian, checklist kebiasaan baik, tips agar sehat dan bahagia; panduan yoga 8 gerakan, olahraga ringan, dan workout 3 level (pemula, menengah, lanjut) dengan langkah tiap gerakan. Tiap gerakan dilengkapi ilustrasi (awal dan akhir untuk gerakan dinamis). Level dikunci sesuai kondisi, dan gerakan yang berisiko diberi peringatan.
- **Grafik**: cincin target harian, kurva halus (berat, tensi, gula, tidur), grafik batang (jarak, kalori), dan kurva kecepatan tiap sesi. Tema neon gelap atau terang.
- **Riwayat**: satu linimasa untuk aktivitas, keluhan, makanan, obat, dan pengukuran (tensi, gula, berat, tidur).
- **Saran**: penanganan di rumah, obat bebas umum, dan tanda bahaya untuk 22 topik; menu makanan; daftar aktivitas sesuai kondisi.

## Cara membuat APK
1. Buat repo GitHub baru, unggah seluruh isi folder ini.
2. Buka tab Actions > Build APK > Run workflow.
3. Unduh artifact "Fit-M-APK" (app-debug.apk) lalu pasang di HP.
4. Saat pertama kali merekam atau menambah jadwal obat, izinkan notifikasi. Di tab Obat, izinkan juga "Alarm & pengingat" bila diminta agar bunyi tepat waktu.

## Ikon aplikasi
Ikon (simbol hati + tangan, tulisan Fit-M) ada di `assets/` (`icon-only.png`, `icon-foreground.png`, `icon-background.png`) dan dibuat otomatis oleh langkah build. Nama di bawah ikon di HP adalah **Fit-M** (dari `capacitor.config.json`). Untuk versi tanpa tulisan di dalam ikon, salin tiga file dari `assets/alternatif-tanpa-nama/` ke `assets/` (timpa).

## Catatan
- Pelacakan berjalan saat aplikasi terbuka (layar dijaga tetap menyala). Pengingat istirahat tetap dibunyikan sebagai notifikasi walau layar mati.
- Data lama dari Sehat Harian otomatis ikut terbaca.
- Saran kesehatan bersifat umum, bukan pengganti dokter.

Isi aplikasi ada di `www/index.html`. Data tersimpan di perangkat.
MHRN_KI
