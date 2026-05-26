# Praktikum Kecerdasan Buatan - Pertemuan 9

Repositori ini berisi implementasi Algoritma Genetika (Genetic Algorithm) dasar untuk menyelesaikan studi kasus optimasi Knapsack Problem. Program ini merupakan tugas dari mata kuliah Praktikum Kecerdasan Buatan (KB) Pertemuan 9.

## Identitas Mahasiswa
- **Nama:** Hafizh Naufal Raditya
- **NIM:** H1D024061
- **Program Studi:** Informatika
- **Instansi:** Universitas Jenderal Soedirman (UNSOED)

---

## Deskripsi Program

Program ini mensimulasikan tahapan-tahapan Algoritma Genetika secara manual tanpa menggunakan library optimasi khusus. Untuk menjaga kerapian kode, siklus evolusi dipecah ke dalam beberapa modul terpisah:

1. `inisiasipopulasi.py`: Berfungsi untuk membangkitkan kromosom biner secara acak sebagai populasi awal.
2. `EvaluasiFitness.py`: Menghitung skor *fitness* berdasarkan total harga barang. Modul ini akan memberikan penalti (nilai 0) jika total bobot kombinasi barang melebihi batas kapasitas maksimal tas.
3. `selection.py`: Berisi algoritma seleksi *parent* menggunakan metode *Roulette Wheel Selection* dan *Tournament Selection*.
4. `crossover.py`: Berisi metode persilangan genetik untuk menghasilkan keturunan, meliputi *One-Point*, *Two-Point*, dan *Uniform Crossover*.
5. `mutation.py`: Berisi fungsi untuk memutasi gen secara acak guna menjaga keragaman populasi, meliputi *Swap*, *Inversion*, dan *Uniform Mutation*.
6. `main.py`: File eksekusi utama yang menggabungkan seluruh tahapan (inisialisasi, evaluasi, seleksi, crossover, dan mutasi) dan menjalankannya secara iteratif selama beberapa generasi.

---

## Cara Menjalankan Program

### 1. Kebutuhan Environment
Pastikan Python telah terinstal di sistem. Program ini memerlukan library `matplotlib` dan `numpy`. Jika belum terinstal, jalankan perintah berikut pada terminal:
```bash
pip install matplotlib numpy
