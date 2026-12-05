# Makefile SiPus - Tugas Besar Proyek Pemrograman dan Struktur Data
#
# Pemakaian:  make [target]      (daftar target: make help)
#
# PENTING: jalankan make dari DALAM folder kode (folder yang berisi berkas .cpp):
#            cd kode
#            make run
#
# Catatan:
#  - Makefile ini diuji di Linux (Ubuntu / WSL). Di Windows, pakai dari terminal
#    MSYS2 yang sudah memasang paket make. Jika make tidak tersedia, gunakan
#    perintah g++ pada README.txt; hasilnya sama.
#  - Program uji (uji.cpp) punya main() sendiri, sehingga dikompilasi tanpa
#    main.cpp dan menu.cpp.

CXX       = g++
CXXFLAGS  = -std=c++17 -Wall -Wextra
ASANFLAGS = -g -fsanitize=address,undefined

# Folder bukti dan riwayat commit ada satu tingkat di atas folder kode.
BUKTI     = ../bukti
RIWAYAT   = ../riwayat_commit.txt

ifeq ($(OS),Windows_NT)
    EXE = .exe
endif

MODUL = buku anggota transaksi laporan berkas util
SRC   = $(MODUL:%=%.cpp)
OBJ   = $(MODUL:%=%.o)

.PHONY: all run uji build-asan asan bukti bukti-uji riwayat clean help

all: sipus

# ---------------------------------------------------------------- program utama
sipus: main.o menu.o $(OBJ)
	$(CXX) $(CXXFLAGS) -o sipus$(EXE) $^

run: sipus
	./sipus$(EXE)

# Tiap .cpp dikompilasi sendiri menjadi .o, lalu digabung (link) menjadi satu program.
%.o: %.cpp sipus.h
	$(CXX) $(CXXFLAGS) -c $< -o $@

# ---------------------------------------------------------------- pengujian
uji: uji.o $(OBJ)
	$(CXX) $(CXXFLAGS) -o uji$(EXE) $^
	./uji$(EXE)

# ---------------------------------------------------------------- uji memori (Linux/WSL)
build-asan:
	$(CXX) $(CXXFLAGS) $(ASANFLAGS) -o uji_asan$(EXE) uji.cpp $(SRC)
	$(CXX) $(CXXFLAGS) $(ASANFLAGS) -o sipus_asan$(EXE) main.cpp menu.cpp $(SRC)

asan: build-asan
	./uji_asan$(EXE)

# Menyimpan hasil uji ASan ke ../bukti/hasil_asan.txt, lalu menampilkan ringkasannya.
# Angka terakhir (jumlah baris ERROR/runtime error/leak) harus 0.
bukti: build-asan
	mkdir -p $(BUKTI)
	./uji_asan$(EXE) > $(BUKTI)/hasil_asan.txt 2>&1; echo "kode keluar uji_asan: $$?"
	tail -4 $(BUKTI)/hasil_asan.txt
	grep -c -E "ERROR|runtime error|leak" $(BUKTI)/hasil_asan.txt || true

# Menyimpan keluaran program uji biasa ke ../bukti/hasil_uji.txt.
bukti-uji: uji.o $(OBJ)
	$(CXX) $(CXXFLAGS) -o uji$(EXE) $^
	mkdir -p $(BUKTI)
	./uji$(EXE) > $(BUKTI)/hasil_uji.txt 2>&1; echo "kode keluar uji: $$?"
	tail -3 $(BUKTI)/hasil_uji.txt

# ---------------------------------------------------------------- lain-lain
# Membuat ../riwayat_commit.txt (jalankan setelah semua commit, termasuk commit partner).
riwayat:
	git log --pretty=format:"%h | %an | %ad | %s" --date=short > $(RIWAYAT)

clean:
	rm -f sipus uji sipus_asan uji_asan *.exe *.o sipus_data.txt uji_tmp_sipus.txt

help:
	@echo "Target yang tersedia:"
	@echo "  make            membuat program utama (sipus)"
	@echo "  make run        membuat lalu menjalankan program utama"
	@echo "  make uji        membuat lalu menjalankan 68 kasus uji"
	@echo "  make asan       uji memori: AddressSanitizer + UBSan (Linux/WSL)"
	@echo "  make bukti      simpan hasil ASan ke ../bukti/hasil_asan.txt"
	@echo "  make bukti-uji  simpan hasil uji biasa ke ../bukti/hasil_uji.txt"
	@echo "  make riwayat    buat ../riwayat_commit.txt dari git log"
	@echo "  make clean      hapus hasil kompilasi dan berkas data sementara"
