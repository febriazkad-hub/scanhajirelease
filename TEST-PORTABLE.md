# Menguji ScanHaji portable

Gunakan salinan uji terpisah dan data sintetis. Jangan gunakan foto paspor atau profil operator asli.

1. Buka [rilis stabil terbaru](https://github.com/febriazkad-hub/scanhajirelease/releases/latest) atau halaman rilis versi yang hendak diuji. Unduh ZIP portabel dari **Assets** dan ekstrak seluruh isinya ke folder baru yang dapat ditulis. Buka launcher di akar folder, misalnya `ScanHaji v<versi>.exe` untuk paket dengan launcher berversi.
2. Pada Windows 10 mulai 1903 atau Windows 11 dengan Framework bawaan, aplikasi harus terbuka tanpa meminta Desktop Runtime 10. Versi pada jendela harus sesuai dengan versi rilis yang diuji. Jangan menghapus runtime sistem untuk pengujian.
3. Jika Framework 4.8 belum tersedia pada PC lama, launcher memandu unduhan Microsoft Framework 4.8 Runtime; pilih Tidak untuk membatalkan tanpa mengubah data.
4. Matikan internet lalu impor contoh XLS/XLSX sintetis dengan kolom seperti SISKOHAT melalui Data Jemaah. Periksa sheet/tahun, porsi 10 digit termasuk nol depan, tanggal dan jumlah baris; Terapkan Data.
5. Tutup/buka dan pastikan data/pengaturan tetap tersedia. Tutup lalu pindahkan seluruh folder ke PC lain dan ulangi. Data/settings tetap di akar folder.
6. Periksa biodata, MRZ, tombol scan/impor dan pratinjau pada skala 100%/125% serta ukuran layar kecil.

Simpan screenshot versi, hasil impor sintetis, dan tampilan pratinjau pada skala yang diuji.

## Auto-update dan upgrade

Aktifkan internet pada versi lama yang dapat berjalan; tunggu update siap lalu tutup. Setelah updater selesai, buka launcher versi hasil pembaruan di akar folder. Periksa versi, coba impor sintetis lagi, dan pastikan data serta pengaturan uji tetap ada. Bandingkan cadangan Backups/updates.

### Uji pembaruan manual jika auto-update tidak tersedia

1. Pakai dua folder uji yang terpisah. Di versi lama, buat data sintetis dan ubah satu pengaturan yang mudah diperiksa. Pilih **Keluar ScanHaji** dari tray, bukan sekadar menutup jendela. Jika proses updater berjalan untuk folder itu, tunggu sampai selesai sebelum membuat cadangan penuh folder lama.
2. Ekstrak ZIP versi tujuan ke folder uji baru. Salin `Data/` dan `settings.json` dari cadangan ke akar folder baru, bukan ke `current/`. Jangan salin EXE, `Update.exe`, atau `current/` lama. Pastikan lokasi foto dan crop pada profil uji hanya menunjuk folder dummy sebelum memproses gambar.
3. Buka launcher berversi di akar folder baru. Periksa versi, data sintetis, dan pengaturan tadi. Keluar penuh, buka lagi dari launcher yang sama, lalu ulangi pemeriksaan. Simpan screenshot tanpa data asli. Jangan hapus cadangan lama jika ada yang tidak sesuai.

Cadangan pembaruan mencakup `Data/` dan berkas pengaturan. Folder foto atau hasil crop di luar `Data/` tidak ikut cadangan ini. Cadangkan folder tersebut secara terpisah; jika jalurnya berubah saat pindah PC, pilih ulang folder foto melalui **Pilih Paspor**.

## Cakupan pengujian CI

Catat tag, nama ZIP, versi Windows, dan hasil tiap uji. Pengecekan paket di CI tidak menggantikan uji membuka launcher akar dari ZIP publik di Windows.

CI menjalankan EXE final setelah ILRepack, memastikan target Framework 4.8, mscorlib dan CLR Windows digunakan, tanpa CoreCLR maupun DLL pihak ketiga terpisah. DOTNET_ROOT menunjuk folder kosong dan PATH tanpa SDK saat menjalankan paket. Job impor tidak memasang Desktop Runtime 10 x86.

CI menguji Framework 4.7.2 ditolak, 4.8/4.8.1 diterima, panduan asli dan pembatalan. Pengujian impor/validasi/persistensi/MRZ/UI dan kegagalan updater dipertahankan. Updater native diuji dari paket publik 2.2.0, 2.3.0, 2.4.0 dan 2.5.0 ke Framework 4.8, membandingkan hash Data/settings/snapshot dan menjalankan impor setelah update.

Uji ini tidak menjamin semua file Siskohat atau kebijakan PC. Jika muncul 0x800711C7, pengelola Application Control perlu memeriksa berkas yang ditolak.

## Riwayat uji regresi 2.5.1

- Buka folder kosong atau cari nama file tanpa hasil: foto/biodata/porsi lama harus hilang.
- Jika foto hilang atau rusak, paspor lama tidak boleh tersisa untuk dikirim.
- Saat scan ulang, hasil OCR sebelumnya tidak boleh siap dikirim sampai ada hasil baru.
- Jika paspor A selesai dikirim setelah operator memilih B, B tetap terpilih. Transfer A harus selalu berisi foto, biodata dan MRZ A.
- CI memicu pergantian paspor pada paket pertama dan kegagalan socket, memeriksa seluruh manifest final, serta menguji upgrade 2.5.0 ke versi baru.
