# SAKSI · Statistik Arus Kripto dan Stablecoin Indonesia

Prototipe interaktif **Dasbor SAKSI**, lampiran esai gagasan *SAKSI, Mencatat Arus Stablecoin Penduduk sebagai Lalu Lintas Devisa untuk Membaca Tekanan Rupiah Menjelang Keputusan MSCI* untuk lomba esai GENWRITE 2026.

> ⚠️ **Prototipe simulasi.** Ini bukan aplikasi atau data resmi Bank Indonesia, OJK, maupun DJP. Semua angka pekanan adalah ilustrasi. Satu-satunya data nyata adalah grafik bulanan 2025 di halaman publik, hasil olahan penulis atas estimasi Reuter (2026b).

**Coba langsung:** [tautan prototipe](https://claude.ai/artifact/YVn5MwHmQHCLxTuEhe1kbY) · dapat dibuka di peramban ponsel tanpa unduhan.

## Latar belakang

Sepanjang 2026, Bank Indonesia memperketat batas pembelian dolar tanpa dokumen dasar di bank. Namun penduduk punya jalur lain untuk memperoleh "dolar digital", yaitu membeli *stablecoin* seperti USDT dengan rupiah di pedagang aset kripto. Pembelian ini tidak dihitung dalam batas valas dan tidak dilaporkan sebagai transaksi devisa. Akibatnya, ketika investor asing keluar dari bursa menjelang keputusan reklasifikasi MSCI (paling lambat 30 Juni 2027), arus keluar dari tabungan penduduk lewat *stablecoin* tidak terlihat di statistik mana pun.

## Gagasan

SAKSI menetapkan 28 Pedagang Aset Keuangan Digital (PAKD) berizin OJK sebagai **pelapor lalu lintas devisa** untuk transaksi *stablecoin* dolar. Prinsipnya **mencatat, bukan membatasi**:

- PAKD mengirim **laporan agregat mingguan** tanpa identitas perorangan. Bahannya sudah tersimpan karena kewajiban *travel rule* anti pencucian uang.
- BI memantau **arus bersih mingguan** sebagai sinyal dini, dengan ambang peringatan dan premi USDT terhadap JISDOR sebagai indikator yang diuji.
- Laporan dicocokkan dalam **rekonsiliasi tiga lapis**: laporan PAKD, agregat pelaporan pajak kripto (CARF) dari DJP, dan estimasi rantai blok.
- BI menerbitkan **statistik bulanan** untuk publik, yang kelak mengisi pos *stablecoin* neraca pembayaran BPM7.

## Isi prototipe

Pengunjung memilih peran, lalu mencoba layar yang sesuai.

| Peran | Yang bisa dicoba |
|---|---|
| Analis Bank Indonesia | Dasbor sinyal dan ambang, rincian arus, panel dua jalur (jual bersih asing di bursa berdampingan dengan arus *stablecoin* penduduk), rekonsiliasi tiga lapis, penyusunan statistik bulanan |
| PAKD pelapor | Formulir laporan mingguan dengan validasi otomatis dan pengiriman |
| Pengawas OJK | Kepatuhan pelaporan 28 PAKD dan permintaan klarifikasi |
| Petugas DJP | Unggah agregat CARF tahun data 2026 (simulasi) |
| Publik | Statistik bulanan, termasuk grafik nyata arus 2025 |

Tersedia tiga skenario simulasi: **Tenang**, **Asing keluar**, dan **Dua jalur**. Nama PAKD disamarkan dengan kode.

## Privasi

- Hanya data agregat. Tidak ada layar yang menampilkan identitas pengguna perorangan.
- Sel dengan jumlah pengguna terlalu sedikit disembunyikan.
- Prototipe ini tidak mengirim data ke mana pun. Semua berjalan di peramban pengunjung.

## Struktur berkas

```
prototipe-SAKSI/
├── index.html   # seluruh prototipe dalam satu berkas (HTML, CSS, JavaScript murni)
├── buat-qr.py   # pembuat kode QR menuju tautan prototipe
└── README.md
```

## Menjalankan

Tidak perlu instalasi atau proses *build*. Buka `index.html` di peramban mana pun. Satu-satunya sumber luar adalah font Plus Jakarta Sans dari Google Fonts.

Untuk menerbitkannya lewat **GitHub Pages**, buka *Settings → Pages*, pilih cabang `main` dan folder root, lalu simpan.

## Membuat kode QR

```bash
pip install qrcode pillow
python3 buat-qr.py <url-prototipe> qr-prototipe-SAKSI.png
```

Buat ulang QR setiap kali tautan prototipe berubah, misalnya setelah pindah ke GitHub Pages.

## Rujukan data

Reuter, M. (2026b). *Estimated stablecoin flows and holdings, 2018–2025* (Data set). International Monetary Fund. https://www.imf.org/en/publications/wp/issues/2026/10/02/international-stablecoin-flows-capital-controls-and-currency-crises-579853

## Lisensi

Dibuat untuk keperluan lomba esai GENWRITE 2026. Hak cipta pada penulis.
