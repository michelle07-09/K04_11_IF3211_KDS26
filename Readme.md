# Pemodelan Komputasi Larutan Rehidrasi Oral (ORS) WHO
## Analisis Mol, Molaritas, dan Keseimbangan Ion pada Kondisi Dehidrasi

**Mata Kuliah:** IF3211 Domain-Specific Computation  
**Kelas:** K04 | Kelompok 11  
**Program Studi:** Sistem dan Teknologi Informasi  
**Institut Teknologi Bandung**  
**Tahun Akademik:** 2025/2026

---

## Deskripsi Proyek

Repositori ini berisi implementasi pemodelan komputasi berbasis Python untuk menganalisis komposisi Larutan Rehidrasi Oral (Oral Rehydration Solution / ORS) yang direkomendasikan oleh World Health Organization (WHO). Proyek ini merupakan luaran dari tugas proyek mata kuliah IF3211 Domain-Specific Computation dengan topik Mol, Molaritas, dan Larutan Biologis.

Model yang dikembangkan mencakup empat domain analisis utama:

1. Verifikasi kuantitatif formula ORS WHO 2003 menggunakan perhitungan mol dan molaritas
2. Simulasi pengenceran serial (serial dilution) ion Na+ sepanjang saluran pencernaan
3. Analisis komparatif profil elektrolit plasma pada kondisi normal, dehidrasi, dan pasca-rehidrasi
4. Perbandingan numerik formula ORS WHO 1975 dan formula revisi WHO 2003

Pemilihan ORS sebagai studi kasus didasarkan pada relevansinya yang tinggi terhadap konsep mol, molaritas, dan larutan biologis, serta tersedianya data klinis terstandar yang dapat digunakan sebagai referensi validasi komputasi.

---

## Struktur Repositori

```
K04_11_IF3211_KDS26/
|
|-- ORS_Mol_Molaritas_LarBiologis.ipynb     # Notebook utama (kode program)
|-- K04_11_KDS26.pdf                        # Laporan ilmiah
|-- README.md                               # Dokumentasi repositori ini
|-- Kode_K04_11_KDS26.ipynb                 # Kode
|-- requirements.txt                        # Daftar dependensi Python
|-- Slide_Kelompok 11                       # Slide presentasi
```

---

## Isi Notebook

Notebook terdiri dari lima bagian yang berurutan:

**Bagian 1 — Perhitungan Mol dan Massa Molar**

Implementasi fungsi `hitung_mol`, `hitung_jumlah_molekul`, dan `hitung_massa`. Setiap komponen ORS WHO 2003 (NaCl, KCl, Natrium Sitrat, Glukosa) dihitung jumlah mol dan jumlah partikelnya berdasarkan massa dan massa molar menggunakan persamaan n = m / Mr.

**Bagian 2 — Perhitungan Molaritas dan Verifikasi Formula WHO**

Implementasi fungsi `hitung_molaritas` dan `mol_dari_molaritas`. Molaritas setiap ion dihitung menggunakan M = n / V, kemudian dijumlahkan untuk mendapatkan total osmolaritas larutan dan dibandingkan dengan target WHO 2003 sebesar 245 mOsm/L.

**Bagian 3 — Simulasi Pengenceran Serial**

Implementasi fungsi `serial_dilution` yang menerapkan rumus Cn = C0 / f^n. Simulasi dilakukan pada ion Na+ dengan faktor pengenceran 2 melewati tujuh segmen saluran pencernaan (mulut hingga kolon). Hasil ditampilkan dalam dua skala: linear dan logaritmik.

**Bagian 4 — Analisis Profil Ion Plasma**

Perbandingan konsentrasi ion plasma (Na+, K+, Cl-, HCO3-, Glukosa) pada tiga kondisi: normal, dehidrasi akibat diare, dan estimasi pasca-ORS. Visualisasi menggunakan grouped bar chart dan heatmap persen penyimpangan dari kondisi normal.

**Bagian 5 — Perbandingan Formula ORS 1975 vs 2003**

Perhitungan molaritas dan osmolaritas pada kedua formula secara terpisah, dilanjutkan dengan kuantifikasi perbedaan kontribusi tiap komponen. Penurunan osmolaritas 21,2% dianalisis per komponen menggunakan bar chart perbandingan.

---

## Cara Menjalankan Notebook

### Prasyarat

Python versi 3.8 atau lebih baru diperlukan. Instalasi dependensi dilakukan dengan perintah berikut:

```bash
pip install -r requirements.txt
```

### Menjalankan Notebook

```bash
jupyter notebook ORS_Mol_Molaritas_LarBiologis.ipynb
```

Atau jika menggunakan JupyterLab:

```bash
jupyter lab ORS_Mol_Molaritas_LarBiologis.ipynb
```

Seluruh sel dijalankan secara berurutan dari atas ke bawah. Tidak ada dependensi eksternal selain library yang tercantum di `requirements.txt`.

---

## Dependensi

| Library    | Versi Minimum | Kegunaan                              |
|------------|---------------|---------------------------------------|
| numpy      | 1.21.0        | Operasi numerik dan array             |
| pandas     | 1.3.0         | Tabulasi dan manipulasi data          |
| matplotlib | 3.4.0         | Visualisasi grafik                    |
| seaborn    | 0.11.0        | Visualisasi statistik dan heatmap     |

---

## Pertanyaan Penelitian

Penelitian ini menjawab empat pertanyaan utama:

1. Bagaimana pemodelan komputasi berbasis mol dan molaritas dapat memverifikasi komposisi formula ORS WHO 2003?
2. Bagaimana simulasi pengenceran serial menggambarkan distribusi konsentrasi ion ORS sepanjang saluran pencernaan?
3. Sejauh mana formula ORS WHO memulihkan keseimbangan ion plasma dari kondisi dehidrasi menuju kondisi normal secara kuantitatif?
4. Apa perbedaan kuantitatif antara formula ORS WHO 1975 dan 2003 berdasarkan perhitungan molaritas?

---

## Hasil Utama

- Total osmolaritas ORS WHO 2003 yang dihitung secara komputasi: 248,9 mOsm/L (referensi WHO: 245 mOsm/L, galat 1,6%)
- Konsentrasi Na+ ORS turun secara eksponensial dari 75 mmol/L (awal) menjadi 1,172 mmol/L (kolon) melalui enam langkah pengenceran serial
- Penyimpangan ion plasma kondisi pasca-ORS rata-rata lebih kecil dibandingkan kondisi dehidrasi di semua ion yang dianalisis
- Penurunan osmolaritas ORS 1975 ke 2003: 21,2% (330,6 menjadi 249,0 mOsm/L)

---

## Sumber Data

| Data                        | Sumber                                                    |
|-----------------------------|-----------------------------------------------------------|
| Formula ORS WHO 2003        | WHO/UNICEF Joint Statement, 2004                          |
| Formula ORS WHO 1975        | WHO, 1975                                                 |
| Ion plasma normal           | Ganong's Review of Medical Physiology, 26th ed.           |
| Ion plasma dehidrasi        | Nelson Textbook of Pediatrics, Kliegman et al., 2020      |
| Massa molar komponen        | IUPAC Atomic Weights of the Elements, 2021                |

---

## Referensi

1. WHO/UNICEF. (2004). Clinical Management of Acute Diarrhoea: WHO/UNICEF Joint Statement. Geneva: World Health Organization.
2. Hahn, S., Kim, Y., & Garner, P. (2001). Reduced osmolarity oral rehydration solution for treating dehydration due to diarrhoea in children: systematic review. BMJ, 323(7304), 81-85.
3. Nalin, D.R., & Cash, R.A. (1968). Oral maintenance therapy for cholera in adults. The Lancet, 292(7564), 370-373.
4. Kliegman, R.M., et al. (2020). Nelson Textbook of Pediatrics (21st ed.). Philadelphia: Elsevier.
5. Ganong, W.F. (2019). Ganong's Review of Medical Physiology (26th ed.). New York: McGraw-Hill Education.
6. IUPAC. (2021). Atomic weights of the elements 2021. Pure and Applied Chemistry, 93(12), 1515-1544.
7. Harris, D.C. (2015). Quantitative Chemical Analysis (9th ed.). New York: W.H. Freeman and Company.

---

## Link

- Link Github: https://github.com/michelle07-09/K04_11_IF3211_KDS26
- Link Youtube: https://youtu.be/xvz8ff4d6ns?si=VbLxPYlmgiMkMg2E
- Link Website: https://ors.alisyeager.workers.dev/
