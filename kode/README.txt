================================================================================
SiPus - Sistem Peminjaman Perpustakaan Mini
Tugas Besar Proyek Pemrograman dan Struktur Data
================================================================================

Kelompok   : 15
Kelas      : Pemrograman Struktur Data Kelas E
Anggota    : Qays Huraibi
Repositori : https://github.com/Q1cee/TB-PSD-Kelompok15.git
Video demo : lihat tautan_video.txt


1. TENTANG PROGRAM
--------------------------------------------------------------------------------
SiPus adalah aplikasi konsol (berbasis menu) berbahasa C++17 untuk mengelola
perpustakaan mini: data buku, data anggota, peminjaman, pengembalian beserta
denda keterlambatan, pencarian, pengurutan, dan laporan peminjaman.

Data buku, anggota, dan transaksi disimpan dalam array dinamis buatan sendiri
(new[] / delete[]); tidak memakai std::vector, std::list, std::map, std::sort.
Kapasitas awal setiap array adalah 4 dan digandakan otomatis saat penuh.


2. ISI REPOSITORI
--------------------------------------------------------------------------------
Struktur repositori:
  TUGAS-BESAR-PEMROG/
    kode/                 seluruh kode program (README.txt dan Makefile ada di sini)
    bukti/                bukti pengujian
    Laporan TB SiPus.docx laporan tugas besar
    riwayat_commit.txt    riwayat commit

PENTING: semua perintah kompilasi dan menjalankan program di dokumen ini
dijalankan DI DALAM folder kode. Dari folder utama repositori, make dan g++
tidak menemukan berkas .cpp (error "No makefile found" / "No such file").
  cd TUGAS-BESAR-PEMROG/kode

Isi folder kode (satu folder, tanpa subfolder):
  sipus.h        konstanta, struct, dan prototipe semua fungsi
  util.cpp       fungsi bantu: string, tanggal, validasi, pembacaan masukan
  buku.cpp       Modul Buku      : F1 (kelola), F5 (cari), F6 (urut)
  anggota.cpp    Modul Anggota   : F2
  transaksi.cpp  Modul Transaksi : F3 (pinjam), F4 (kembali + denda), F8 (rekursif)
  laporan.cpp    Modul Laporan   : F7 (rekap kategori x bulan)
  berkas.cpp     fitur tambahan  : simpan/muat data + data contoh
  menu.cpp       menu interaktif
  main.cpp       program utama dan menu utama
  uji.cpp        pengujian otomatis (68 kasus uji, punya main() sendiri)
  Makefile       perintah kompilasi singkat (opsional)
  .gitignore     daftar berkas yang tidak ikut diunggah ke Git

Bukti pengujian (folder bukti/, satu tingkat di atas kode):
  hasil_uji.png            tangkapan layar hasil uji (68 / 68 kasus uji lulus)
  hasil_asan_valgrind.png  tangkapan layar hasil uji memori (ASan)
  hasil_uji.txt            keluaran program uji   (dibuat dengan: make bukti-uji)
  hasil_asan.txt           keluaran uji_asan      (dibuat dengan: make bukti)
Dua berkas .txt di atas baru ada setelah perintah pembuatnya dijalankan.


3. KEBUTUHAN
--------------------------------------------------------------------------------
- Kompilator g++ yang mendukung C++17.
- Lingkungan yang dipakai selama pengerjaan:
    Windows (PowerShell), g++ 15.2.0 (MSYS2)  -> kompilasi dan pengujian biasa
    Ubuntu di WSL2,       g++ 15.2.0          -> uji memori (AddressSanitizer)
- AddressSanitizer tidak tersedia pada MinGW/MSYS2 di Windows. Uji memori
  dijalankan di Linux, macOS, atau WSL (atau Valgrind di Linux).
- make bersifat opsional; semua perintah g++ di bawah dapat dipakai langsung.


4. KOMPILASI
--------------------------------------------------------------------------------
Jalankan di folder kode (cd kode). Tidak boleh ada error maupun warning.

4.1 Program utama
  g++ -std=c++17 -Wall -Wextra -o sipus main.cpp menu.cpp buku.cpp anggota.cpp transaksi.cpp laporan.cpp berkas.cpp util.cpp

4.2 Program uji (tanpa main.cpp dan menu.cpp, karena uji.cpp punya main() sendiri)
  g++ -std=c++17 -Wall -Wextra -o uji uji.cpp buku.cpp anggota.cpp transaksi.cpp laporan.cpp berkas.cpp util.cpp

4.3 Dengan make (Linux / WSL / terminal MSYS2)
  make          membuat program utama
  make run      membuat lalu menjalankan program utama
  make uji      membuat lalu menjalankan 68 kasus uji
  make asan     uji memori dengan AddressSanitizer + UBSan (Linux/WSL)
  make bukti    simpan hasil ASan ke ../bukti/hasil_asan.txt
  make bukti-uji  simpan hasil uji biasa ke ../bukti/hasil_uji.txt
  make riwayat  buat ../riwayat_commit.txt dari git log
  make clean    hapus hasil kompilasi dan berkas data sementara
  make help     tampilkan daftar target

Jika make clean tidak berjalan di PowerShell, hapus manual:
  Remove-Item sipus.exe, uji.exe, sipus_data.txt -ErrorAction SilentlyContinue


5. MENJALANKAN
--------------------------------------------------------------------------------
  Windows (PowerShell) : .\sipus.exe
  Linux / WSL          : ./sipus

- Untuk mencoba cepat: menu 8 -> 3 (isi data contoh: 8 buku, 4 anggota,
  10 transaksi), lalu coba menu lainnya.
- Ketik  batal  pada isian mana pun untuk membatalkan operasi tersebut.
- Keluar lewat menu 0; program menanyakan apakah data disimpan (y/n).
- Data tersimpan di sipus_data.txt dan dimuat otomatis saat program dimulai.
  Untuk memulai dari data kosong, hapus berkas itu:
    PowerShell : Remove-Item sipus_data.txt
    Linux      : rm sipus_data.txt

Menjalankan di Ubuntu (WSL) dari proyek yang ada di drive Windows:
  cd "/mnt/c/Users/<nama-pengguna>/.../TUGAS-BESAR-PEMROG/kode"   (beri tanda kutip jika ada spasi)


6. FITUR DAN MENU
--------------------------------------------------------------------------------
Menu utama                        Fitur                                  Berkas
1. Kelola Buku                    F1 tambah, ubah, hapus, tampil         buku.cpp
2. Kelola Anggota                 F2 tambah, ubah, tampil                anggota.cpp
3. Daftar Buku (dengan urutan)    F6 urut kode / judul / jumlah dipinjam buku.cpp
4. Pinjam Buku                    F3 peminjaman dengan validasi          transaksi.cpp
5. Kembalikan Buku                F4 pengembalian, terlambat, denda      transaksi.cpp
6. Cari Buku                      F5 cari judul; cari kode (binary search) buku.cpp
7. Laporan                        F7 rekap kategori x bulan              laporan.cpp
                                  F8 total denda; riwayat anggota        transaksi.cpp
8. Berkas & Data Contoh           simpan, muat, isi data contoh          berkas.cpp
0. Keluar

Fungsi rekursif: binarySearchKode, totalDendaRekursif, riwayatAnggotaRekursif.


7. ATURAN DAN KONSTANTA (sipus.h)
--------------------------------------------------------------------------------
  Kode buku unik berformat BK-xxx; ID anggota unik berformat AG-xxx (xxx = angka)
  MAKS_PINJAM   = 3     maksimal buku yang dipinjam satu anggota
  LAMA_PINJAM   = 7     hari
  DENDA_HARIAN  = 1000  Rupiah per hari keterlambatan
  JML_KATEGORI  = 5     kategori: Pemrograman, Basis Data, Jaringan, Matematika, Umum
  JML_BULAN     = 12
  KAPASITAS_AWAL = 4

Buku hanya dapat dipinjam jika stok > 0. Buku yang masih dipinjam tidak boleh
dihapus (diperiksa di menu lewat bukuSedangDipinjam sebelum hapusBuku).
Denda = (lama pinjam - 7 hari) x Rp1.000, minimal Rp0.
Contoh: dipinjam 3/11/2026, kembali 13/11/2026 -> terlambat 3 hari -> Rp3.000.


8. FORMAT MASUKAN
--------------------------------------------------------------------------------
- Tanggal : hari bulan tahun, contoh  3 11 2026  (boleh juga 3/11/2026 atau
            3-11-2026); tanggal harus ada dan tahun 1900 sampai 2100.
- Kode/ID : BK-001 dan AG-001 (huruf kecil otomatis diubah menjadi besar).
- Teks    : tidak boleh kosong, maksimal 100 karakter, tidak boleh memuat tanda |.
- Angka   : harus angka bulat dalam rentang yang ditampilkan.
Masukan yang salah hanya menampilkan pesan dan pertanyaan diulang.


9. BERKAS DATA (sipus_data.txt)
--------------------------------------------------------------------------------
Teks biasa, satu record per baris, dipisah tanda |:
  BUKU|kode|judul|penulis|kategori|tahun|stok|totalDipinjam
  ANGGOTA|id|nama|prodi|sedangPinjam
  TRANSAKSI|nomor|idAnggota|kodeBuku|hP|bP|tP|hK|bK|tK|selesai|denda
Saat dimuat, data diperiksa lebih dulu. Jika berkas tidak valid, data yang sedang
dipakai tidak berubah.


10. PENGUJIAN
--------------------------------------------------------------------------------
10.1 Pengujian otomatis (68 kasus, semua lulus)
  Kelompok : F1 (11), F2 (6), F3 (9), F4 (11), F5 (8), F6 (4), F7 (6), F8 (4),
             simpan/muat berkas (6), memori dan data contoh (3).
  Kompilasi lalu jalankan program uji (lihat 4.2), di folder kode:
    Windows : .\uji.exe
    Linux   : ./uji
  Simpan keluarannya ke ../bukti/hasil_uji.txt:
    Linux / WSL / MSYS2 : make bukti-uji
    Windows PowerShell  : (jangan memakai > di PowerShell 5.1, hasilnya UTF-16)
      New-Item -ItemType Directory -Force ..\bukti | Out-Null
      .\uji.exe | Out-File -Encoding utf8 ..\bukti\hasil_uji.txt

10.2 Pengujian memori (Linux / WSL)
    g++ -std=c++17 -Wall -Wextra -g -fsanitize=address,undefined -o uji_asan uji.cpp buku.cpp anggota.cpp transaksi.cpp laporan.cpp berkas.cpp util.cpp
    mkdir -p ../bukti
    ./uji_asan > ../bukti/hasil_asan.txt 2>&1; echo "kode keluar uji_asan: $?"
    tail -4 ../bukti/hasil_asan.txt
    grep -c -E "ERROR|runtime error|leak" ../bukti/hasil_asan.txt
  Hasil yang diharapkan: kode keluar 0, "68 / 68 kasus uji lulus", dan angka 0.
  (Perintah yang sama tersedia sebagai: make bukti)


11. CATATAN DAN ASUMSI
--------------------------------------------------------------------------------
- Binary search membutuhkan array terurut; menu mengurutkan array menurut kode
  lebih dulu sebelum mencari berdasarkan kode.
- Transaksi yang bukunya sudah dihapus tidak dihitung pada rekap F7.
- Rekap F7 dapat dibatasi pada satu tahun (0 = semua tahun). Jika dua kategori
  sama-sama terpopuler, kategori dengan nomor lebih kecil yang ditampilkan.
- Git: gunakan terminal PowerShell untuk git push (Git di Ubuntu/WSL tidak
  memakai login GitHub yang tersimpan di Windows).


12. ALAT BANTU
--------------------------------------------------------------------------------
Penyelesaian Tugas Besar ini turut didukung oleh pemanfaatan kecerdasan buatan, 
yakni Claude AI dan Gemini, sebagai rekan diskusi teknis dalam memecahkan berbagai hambatan pengerjaan.
Kendala awal sudah dihadapi sejak fase penyiapan lingkungan pengembangan (development environment),
meliputi instalasi sistem operasi Ubuntu, integrasinya dengan Visual Studio Code, 
serta sinkronisasi proyek ke repositori GitHub menggunakan Git melalui VS Code. 
Di samping memfasilitasi proses debugging untuk mengatasi galat pada konfigurasi Linux maupun kode program, 
kedua AI tersebut juga berkontribusi dalam menyusun skenario pengujian (test cases) 
dan memetakan struktur proyek yang dijadikan landasan utama saat menulis berkas README.md serta Makefile.