# Catatan Anak Kos Bandung

Tugas Praktikum Web Visualization, dashboard tiga chart dengan Chart.js
yang dimuat dari CDN lalu di-deploy ke Vercel. Datanya rekap keuangan
pribadi selama satu semester, Juli sampai Desember 2026.

**Demo:** https://chart-pertamaku.vercel.app *(diisi setelah deploy)*

## Isi Dashboard
- Bar chart, pengeluaran per kategori selama satu semester
- Line chart, sisa saldo tiap akhir minggu selama dua belas minggu
- Pie chart, asal pemasukan dalam persen

## Yang Dikerjakan pada Tugas Lab 1
1. Data contoh pada modul diganti seluruhnya dengan catatan keuangan sendiri
2. Warna chart diganti ke palet bata, hijau, dan kuning, bukan biru bawaan modul
3. Judul ditambahkan pada ketiga chart lewat `options.plugins.title`

Tampilannya juga dibuat berbeda dari contoh modul: latar krem, huruf serif,
kartu bergaris tipis tanpa bayangan, dan tiga angka ringkasan di atas chart.

## Cara Menjalankan di Lokal
Buka `index.html` langsung di browser, atau klik kanan di VS Code
lalu pilih Open with Live Server.

## Catatan Keamanan
Berkas `.env` berisi contoh kunci untuk latihan dan sudah didaftarkan
di `.gitignore`, jadi tidak pernah ikut ter-push ke GitHub. Yang ikut
ke GitHub hanya `.env.example` yang nilainya kosong.

## Teknologi
Chart.js, HTML, CSS, JavaScript, Vercel

## Penyusun
Zafira Nur Kamila (103012330195)
