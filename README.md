# Ekonomi Indonesia dalam Tiga Chart

Tugas Praktikum Web Visualization. Dashboard satu halaman berisi tiga chart
Chart.js yang dimuat dari CDN, lalu di-deploy ke Vercel.

**Demo:** https://chart-pertamaku.vercel.app *(diisi setelah deploy)*

## Isi Dashboard
- Bar chart mendatar, PDB per kapita enam negara Asia Tenggara tahun 2024
- Line chart, laju inflasi tahunan Indonesia dari 2015 sampai 2024
- Pie chart, sumbangan tiap sektor terhadap PDB Indonesia tahun 2024

## Sumber Data
World Bank Open Data, diambil lewat World Bank Indicators API pada
18 Desember 2026. Gratis, terbuka, tanpa registrasi.

- Alamat API: https://api.worldbank.org/v2
- PDB per kapita 2024, kode indikator `NY.GDP.PCAP.CD`
- Inflasi 2015 sampai 2024, kode indikator `FP.CPI.TOTL.ZG`
- Struktur PDB 2024, kode indikator `NV.AGR.TOTL.ZS`, `NV.IND.TOTL.ZS`,
  dan `NV.SRV.TOTL.ZS`
- PDB total 2024, kode indikator `NY.GDP.MKTP.CD`

Seluruh angka pada halaman diambil apa adanya dari API tersebut, tanpa diubah.
Sisa 4,30 persen pada pie chart adalah pajak dikurangi subsidi atas produk.

## Yang Dikerjakan pada Tugas Lab 1
1. Data contoh pada modul diganti seluruhnya dengan data nyata World Bank
2. Warna chart diganti ke palet pastel, dan batang Indonesia dibedakan
   supaya langsung terlihat posisinya
3. Judul ditambahkan pada ketiga chart lewat `options.plugins.title`

Tambahan di luar tugas wajib:
- Bar chart dibuat mendatar dengan nilai tertulis di ujung batang, karena PDB
  per kapita Singapura jauh lebih tinggi sehingga batang negara lain jadi sulit
  dibaca kalau memakai batang tegak
- Angka dan persentase ditulis langsung di ketiga chart, jadi terbaca tanpa
  perlu hover. Legenda pie chart memuat persentase sekaligus jumlahnya dalam
  miliar US$, dihitung dari PDB total 2024 sebesar 1.396,3 miliar US$
- Ilustrasi di bagian atas digambar sendiri memakai SVG

## Cara Menjalankan di Lokal
Buka `index.html` langsung di browser, atau klik kanan di VS Code lalu pilih
Open with Live Server.

## Catatan Keamanan
Berkas `.env` berisi contoh nilai untuk latihan dan sudah didaftarkan di
`.gitignore`, jadi tidak pernah ikut ter-push ke GitHub. Yang ikut ke GitHub
hanya `.env.example` yang nilainya kosong.

## Teknologi
Chart.js, HTML, CSS, JavaScript, Vercel

## Penyusun
Zafira Nur Kamila (103012330195)
