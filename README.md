# Tugas Besar Komputasi Statistik – Kelompok 4

## Identitas Kelompok

**Judul Penelitian:**  
Pembangkitan Bilangan Acak dari Distribusi Normal, Lognormal, dan Gamma Menggunakan Metode Transformasi Invers pada Data Biomassa Mangrove

**Mata Kuliah:** Komputasi Statistik  
**Kelompok:** 4  
**Program Studi:** Sains Data  
**Fakultas:** Sains  
**Institusi:** Institut Teknologi Sumatera  
**Tahun:** 2026

## Anggota Kelompok

| No. | Nama | NIM |
|---|---|---|
| 1 | Teresa Christiani Purba | 124450046 |
| 2 | Moch. Iqbal Az-Zahir | 124450052 |
| 3 | Lucia Advencia Rachel Nainggolan | 124450085 |
| 4 | Edsel Adya Pradipta | 124450098 |

## Ringkasan

Penelitian ini membahas pembangkitan bilangan acak menggunakan metode transformasi invers pada distribusi Normal, Lognormal, dan Gamma dengan studi kasus data biomassa mangrove (AGB) dari pesisir selatan Lampung. Parameter distribusi diestimasi menggunakan *Method of Moments*, kemudian hasil pembangkitan dibandingkan dengan data asli. Distribusi Gamma menunjukkan karakteristik yang relatif paling mendekati data, meskipun belum sepenuhnya sesuai.

## Metode yang Digunakan

- Pembangkitan bilangan pseudo-acak Uniform(0,1) menggunakan `runif()`.
- Estimasi parameter menggunakan *Method of Moments*.
- Penerapan metode transformasi invers menggunakan:
  - `qnorm()` untuk distribusi Normal.
  - `qlnorm()` untuk distribusi Lognormal.
  - `qgamma()` untuk distribusi Gamma.
- Evaluasi hasil melalui statistik deskriptif, histogram, density plot, Q-Q plot, kuantil, dan uji Kolmogorov-Smirnov dengan bootstrap parametrik.
- Ilustrasi penerapan melalui simulasi Monte Carlo.

## Sumber Data

Data yang digunakan berasal dari dataset:

**Comparison of ensemble ML methods for mangrove AGB prediction**

Penulis: Livia Janice Widiapradja dan Yeftanus Antonio (2026).

Mendeley Data, Version 1.  
DOI: https://doi.org/10.17632/p68t5pkg2m.1

Berkas yang digunakan: `100_25.csv` dengan 7.159 pengamatan dan variabel utama AGB (*Aboveground Biomass*).

## Luaran Penelitian

Luaran dari tugas besar ini meliputi:
- Laporan penelitian.
- Kode program R untuk pembangkitan bilangan acak.
- Hasil visualisasi dan evaluasi pembangkitan bilangan acak.

---

**Kelompok 4 – Sains Data**  
Institut Teknologi Sumatera, 2026
