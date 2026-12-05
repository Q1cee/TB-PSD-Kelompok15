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
SiPus adalah aplikasi konsol berbasis menu yang ditulis dalam C++17 untuk
mengelola perpustakaan mini. Cakupannya meliputi data buku, data anggota,
peminjaman, pengembalian beserta denda keterlambatan, pencarian, pengurutan,
dan laporan peminjaman.

Data buku, anggota, dan transaksi ditampung dalam array dinamis rancangan
sendiri (new[] / delete[]), tanpa std::vector, std::list, std::map, maupun
std::sort. Setiap array berkapasitas awal 4 dan otomatis digandakan ketika penuh.


2. ISI REPOSITORI
--------------------------------------------------------------------------------
Struktur repositori:
  TUGAS-BESAR-PEMROG/
    kode/                 seluruh kode program (termasuk README.txt dan Makefile)
    bukti/                bukti hasil pengujian
    Laporan-Kelompok15    laporan tugas besar
    riwayat_commit.txt    riwayat commit

PENTING: seluruh perintah kompilasi dan menjalankan program pada dokumen ini
harus dijalankan DI DALAM folder kode. Bila dijalankan dari folder utama
repositori, make dan g++ tidak akan menemukan berkas .cpp (muncul error
"No makefile found" / "No such file").
  cd TUGAS-BESAR-PEMROG/kode

Isi folder kode (satu folder, tanpa subfolder):
  sipus.h        konstanta, struct, dan prototipe seluruh fungsi
  util.cpp       fungsi bantu: string, tanggal, validasi, pembacaan masukan
  buku.cpp       Modul Buku      : F1 (kelola), F5 (cari), F6 (urut)
  anggota.cpp    Modul Anggota   : F2
  transaksi.cpp  Modul Transaksi : F3 (pinjam), F4 (kembali + denda), F8 (rekursif)
  laporan.cpp    Modul Laporan   : F7 (rekap kategori x bulan)
  berkas.cpp     fitur tambahan  : simpan/muat data + data contoh
  menu.cpp       menu interaktif
  main.cpp       program utama dan menu utama
  uji.cpp        pengujian otomatis (68 kasus uji, memiliki main() sendiri)
  Makefile       perintah kompilasi singkat (opsional)
  .gitignore     daftar berkas yang tidak diunggah ke Git

Bukti pengujian (folder bukti/, satu tingkat di atas kode):
  hasil_uji.png            tangkapan layar hasil uji (68 / 68 kasus uji lulus)
  hasil_asan_valgrind.png  tangkapan layar hasil uji memori (ASan)
  hasil_uji.txt            keluaran program uji   (dibuat dengan: make bukti-uji)
  hasil_asan.txt           keluaran uji_asan      (dibuat dengan: make bukti)
Kedua berkas .txt di atas baru muncul setelah perintah pembuatnya dijalankan.


3. KEBUTUHAN
--------------------------------------------------------------------------------
- Kompilator g++ dengan dukungan C++17.
- Lingkungan yang digunakan selama pengerjaan:
    Windows (PowerShell), g++ 15.2.0 (MSYS2)  -> kompilasi dan pengujian biasa
    Ubuntu di WSL2,       g++ 15.2.0          -> uji memori (AddressSanitizer)
- AddressSanitizer tidak tersedia pada MinGW/MSYS2 di Windows, sehingga uji
  memori dijalankan di Linux, macOS, atau WSL (atau memakai Valgrind di Linux).
- make bersifat opsional; seluruh perintah g++ di bawah dapat langsung digunakan.


4. KOMPILASI
--------------------------------------------------------------------------------
Jalankan di folder kode (cd kode). Hasil kompilasi harus bebas error maupun
warning.

4.1 Program utama
  g++ -std=c++17 -Wall -Wextra -o sipus main.cpp menu.cpp buku.cpp anggota.cpp transaksi.cpp laporan.cpp berkas.cpp util.cpp

4.2 Program uji (tanpa main.cpp dan menu.cpp, karena uji.cpp sudah memiliki main() sendiri)
  g++ -std=c++17 -Wall -Wextra -o uji uji.cpp buku.cpp anggota.cpp transaksi.cpp laporan.cpp berkas.cpp util.cpp

4.3 Dengan make (Linux / WSL / terminal MSYS2)
  make          membuat program utama
  make run      membuat lalu menjalankan program utama
  make uji      membuat lalu menjalankan 68 kasus uji
  make asan     uji memori dengan AddressSanitizer + UBSan (Linux/WSL)
  make bukti    menyimpan hasil ASan ke ../bukti/hasil_asan.txt
  make bukti-uji  menyimpan hasil uji biasa ke ../bukti/hasil_uji.txt
  make riwayat  membuat ../riwayat_commit.txt dari git log
  make clean    menghapus hasil kompilasi dan berkas data sementara
  make help     menampilkan daftar target

Apabila make clean tidak berjalan di PowerShell, hapus secara manual:
  Remove-Item sipus.exe, uji.exe, sipus_data.txt -ErrorAction SilentlyContinue


5. MENJALANKAN
--------------------------------------------------------------------------------
  Windows (PowerShell) : .\sipus.exe
  Linux / WSL          : ./sipus

- Untuk mencoba dengan cepat: pilih menu 8 -> 3 (mengisi data contoh: 8 buku,
  4 anggota, 10 transaksi), lalu jelajahi menu lainnya.
- Ketik  batal  pada isian mana pun untuk membatalkan operasi yang sedang berjalan.
- Untuk keluar, pilih menu 0; program akan menanyakan apakah data ingin
  disimpan (y/n).
- Data disimpan di sipus_data.txt dan dimuat otomatis ketika program dimulai.
  Untuk memulai dari data kosong, hapus berkas tersebut:
    PowerShell : Remove-Item sipus_data.txt
    Linux      : rm sipus_data.txt

Cara menjalankan di Ubuntu (WSL) untuk proyek yang berada di drive Windows:
  cd "/mnt/c/Users/<nama-pengguna>/.../TUGAS-BESAR-PEMROG/kode"   (gunakan tanda kutip bila path mengandung spasi)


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

Fungsi rekursif yang digunakan: binarySearchKode, totalDendaRekursif,
riwayatAnggotaRekursif.


7. ATURAN DAN KONSTANTA (sipus.h)
--------------------------------------------------------------------------------
  Kode buku bersifat unik dengan format BK-xxx; ID anggota bersifat unik dengan
  format AG-xxx (xxx = angka)
  MAKS_PINJAM   = 3     batas buku yang boleh dipinjam satu anggota
  LAMA_PINJAM   = 7     hari
  DENDA_HARIAN  = 1000  Rupiah per hari keterlambatan
  JML_KATEGORI  = 5     kategori: Pemrograman, Basis Data, Jaringan, Matematika, Umum
  JML_BULAN     = 12
  KAPASITAS_AWAL = 4

Buku hanya dapat dipinjam apabila stok > 0. Buku yang masih dipinjam tidak boleh
dihapus (pemeriksaannya dilakukan di menu melalui bukuSedangDipinjam sebelum
hapusBuku dipanggil).
Denda = (lama pinjam - 7 hari) x Rp1.000, dengan nilai minimal Rp0.
Contoh: dipinjam 3/11/2026 dan dikembalikan 13/11/2026 -> terlambat 3 hari
-> Rp3.000.


8. FORMAT MASUKAN
--------------------------------------------------------------------------------
- Tanggal : hari bulan tahun, misalnya  3 11 2026  (3/11/2026 atau 3-11-2026
            juga diterima); tanggal harus benar-benar ada dan tahunnya antara
            1900 sampai 2100.
- Kode/ID : BK-001 dan AG-001 (huruf kecil otomatis dikonversi menjadi huruf
            besar).
- Teks    : tidak boleh kosong, maksimal 100 karakter, dan tidak boleh memuat
            tanda |.
- Angka   : harus berupa bilangan bulat dalam rentang yang ditampilkan.
Jika masukan salah, program hanya menampilkan pesan lalu mengulang pertanyaan.


9. BERKAS DATA (sipus_data.txt)
--------------------------------------------------------------------------------
Berkas teks biasa, satu record per baris, dipisahkan tanda |:
  BUKU|kode|judul|penulis|kategori|tahun|stok|totalDipinjam
  ANGGOTA|id|nama|prodi|sedangPinjam
  TRANSAKSI|nomor|idAnggota|kodeBuku|hP|bP|tP|hK|bK|tK|selesai|denda
Ketika dimuat, data diperiksa terlebih dahulu. Apabila berkas tidak valid, data
yang sedang digunakan tidak berubah.


10. PENGUJIAN
--------------------------------------------------------------------------------
10.1 Pengujian otomatis (68 kasus, semua lulus)
  Kelompok : F1 (11), F2 (6), F3 (9), F4 (11), F5 (8), F6 (4), F7 (6), F8 (4),
             simpan/muat berkas (6), memori dan data contoh (3).
  Kompilasi dan jalankan program uji (lihat 4.2) di folder kode:
    Windows : .\uji.exe
    Linux   : ./uji
  Simpan keluarannya ke ../bukti/hasil_uji.txt:
    Linux / WSL / MSYS2 : make bukti-uji
    Windows PowerShell  : (hindari tanda > di PowerShell 5.1 karena hasilnya
                          berformat UTF-16)
      New-Item -ItemType Directory -Force ..\bukti | Out-Null
      .\uji.exe | Out-File -Encoding utf8 ..\bukti\hasil_uji.txt

10.2 Pengujian memori (Linux / WSL)
    g++ -std=c++17 -Wall -Wextra -g -fsanitize=address,undefined -o uji_asan uji.cpp buku.cpp anggota.cpp transaksi.cpp laporan.cpp berkas.cpp util.cpp
    mkdir -p ../bukti
    ./uji_asan > ../bukti/hasil_asan.txt 2>&1; echo "kode keluar uji_asan: $?"
    tail -4 ../bukti/hasil_asan.txt
    grep -c -E "ERROR|runtime error|leak" ../bukti/hasil_asan.txt
  Hasil yang diharapkan: kode keluar 0, tulisan "68 / 68 kasus uji lulus", serta
  angka 0.
  (Rangkaian perintah yang sama juga tersedia melalui: make bukti)


11. CATATAN DAN ASUMSI
--------------------------------------------------------------------------------
- Binary search memerlukan array yang terurut, sehingga menu mengurutkan array
  berdasarkan kode terlebih dahulu sebelum pencarian kode dilakukan.
- Transaksi yang bukunya telah dihapus tidak ikut dihitung pada rekap F7.
- Rekap F7 dapat dibatasi pada satu tahun (0 = semua tahun). Jika ada dua
  kategori dengan jumlah terpopuler yang sama, kategori bernomor lebih kecil
  yang ditampilkan.
- Git: gunakan terminal PowerShell untuk git push, sebab Git di Ubuntu/WSL tidak
  memakai login GitHub yang tersimpan di Windows.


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