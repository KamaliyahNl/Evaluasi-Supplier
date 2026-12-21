# Evaluasi-Supplier
Proyek ini adalah model evaluasi dan pemeringkatan 100 supplier packaging menggunakan Microsoft Excel. Setiap supplier dinilai dengan metode pembobotan (*weighted scoring*), diperingkat, lalu dikelompokkan ke dalam tier, dan hasilnya dirangkum dalam sebuah dashboard. Seluruh data bersifat fiktif, sehingga tidak mewakili perusahaan mana pun.

## Latar Belakang

Pemilihan supplier packaging memengaruhi biaya pengadaan, mutu kemasan, dan kelancaran produksi. Keputusan yang hanya mengandalkan harga berisiko menimbulkan produk cacat atau keterlambatan pasokan. Proyek ini dibuat agar supplier dapat dibandingkan secara objektif dengan tetap mengutamakan daya saing harga. Harga diberi bobot 45%, kualitas produk 30%, dan ketepatan waktu pengiriman 25%.

## Struktur Data

File `Evaluasi_Supplier.xlsx` terdiri dari empat sheet. `Database_Supplier` adalah data utama yang memuat identitas supplier (kode, nama, kategori material, kota, dan kontak), syarat pembelian (harga penawaran, MOQ, *term of payment*, dan *lead time*), skor harga, kualitas, dan ketepatan waktu pada skala 1–100, serta skor akhir, ranking, tier, dan status vendor. `Parameter_Bobot` menyimpan bobot kriteria dan panduan tier, `Pivot` merangkum jumlah supplier per tier, dan `Dashboard` menampilkan ringkasan, grafik, serta lima supplier dengan skor tertinggi dan terendah.

Tier A diberikan untuk skor minimal 85, Tier B untuk skor 75 sampai di bawah 85, Tier C untuk skor 65 sampai di bawah 75, dan Tier D untuk skor di bawah 65.

## Hasil

Rata-rata skor akhir 100 supplier adalah 76,49. Sebanyak 11 supplier masuk Tier A, 50 Tier B, 36 Tier C, dan 3 Tier D. Peringkat teratas ditempati CV Harmoni Box (94,20), UD Agung Corrugated (93,90), dan CV Jaya Persada (87,60).

Di antara tujuh kategori material, Kaleng & Metal Packaging memiliki rata-rata skor tertinggi (79,55), sedangkan Plastik & Flexible Packaging terendah (73,93). Seluruh supplier Tier D berasal dari kategori terendah tersebut, yaitu CV Mandiri Persada (55,15), PT Cipta Teknik (62,55), dan PT Harmoni Persada (64,45).

## Strategi Rekomendasi

Supplier Tier A sebaiknya diprioritaskan untuk alokasi volume terbesar dan kontrak jangka panjang dengan evaluasi tahunan. Supplier Tier B dipertahankan sebagai vendor aktif atau cadangan utama, disertai negosiasi harga berkala dan evaluasi per semester. Supplier Tier C perlu menjalankan rencana perbaikan (CAPA) pada aspek harga, kualitas, atau ketepatan waktu dalam tiga bulan, lalu ditinjau per kuartal.

Penanganan Tier D disesuaikan dengan kelemahannya. PT Cipta Teknik dan PT Harmoni Persada memiliki skor kualitas tinggi (99 dan 93), tetapi lemah pada harga dan ketepatan waktu, sehingga masih layak diberi kesempatan negosiasi harga dan perbaikan jadwal pengiriman. CV Mandiri Persada lemah pada ketiga kriteria, sehingga alokasi pesanannya sebaiknya dikurangi bertahap sambil mencari pengganti, terutama untuk kategori Plastik & Flexible Packaging.
