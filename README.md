<div align="center">

# 🌾 Optimalisasi Kapasitas Fiskal dan Moneter untuk Mendukung Ketahanan Pangan Inklusif di Sumatera
**Optimizing Fiscal and Monetary Capacity to Support Inclusive Food Security in Sumatra (2021–2024)**

[![R](https://img.shields.io/badge/Language-R_4.x-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![R Markdown](https://img.shields.io/badge/Workflow-R_Markdown-165CAA?style=for-the-badge&logo=markdown&logoColor=white)](https://rmarkdown.rstudio.com/)
[![Methods](https://img.shields.io/badge/Methods-DEA_%7C_Malmquist_Productivity_Index-0F766E?style=for-the-badge)]()
[![GitHub](https://img.shields.io/badge/Author-@qorinulhuda-181717?style=for-the-badge&logo=github)](https://github.com/qorinulhuda)

---

**Disusun oleh / Compiled by:** **Qorinul Huda**  
**Cakupan / Scope:** 10 Provinsi di Pulau Sumatera (`2021–2024`)

</div>

---

## 📌 Pendahuluan & Ringkasan Penelitian (*Introduction & Overview*)

Ketahanan pangan inklusif merupakan isu strategis dalam pembangunan nasional, terutama di tengah dinamika ekonomi global dan tantangan distribusi pangan antarwilayah. Penelitian ini menganalisis **efisiensi dan produktivitas kapasitas fiskal serta moneter** dalam mendukung ketahanan pangan inklusif di **10 provinsi di Pulau Sumatera** selama periode **2021–2024**.

Dengan mengintegrasikan **pendekatan deskriptif multivariat**, **Data Envelopment Analysis (DEA)**, dan **Malmquist Productivity Index (MPI)**, repositori ini mengevaluasi bagaimana alokasi dana transfer daerah dan stabilitas harga ditransformasikan menjadi kinerja sektor pertanian dan kesejahteraan petani, sekaligus merumuskan arah penguatan tata kelola dan digitalisasi pertanian berkelanjutan.

---

## 📊 Variabel Input & Output Model (*DEA & MPI Specification*)

| Kategori | Indikator / Variabel | Keterangan |
| :--- | :--- | :--- |
| **Input Fiskal** | Dana Bagi Hasil (**DBH**) | Transfer ke daerah berdasarkan potensi sumber daya/penerimaan |
| **Input Fiskal** | Dana Alokasi Umum (**DAU**) | Transfer pemerataan kemampuan keuangan antarprovinsi |
| **Input Fiskal** | Dana Alokasi Khusus (**DAK**) | Pendanaan kegiatan fisik/nonfisik prioritas daerah |
| **Input Moneter** | **Inflasi** | Representasi stabilitas harga dan tekanan biaya produksi/konsumsi |
| **Output** | **PDRB Sektor Pertanian** | Nilai tambah ekonomi sektor pertanian daerah |
| **Output** | Nilai Tukar Petani (**NTP**) | Indikator daya beli dan kesejahteraan petani |
| **Output** | Indeks Ketahanan Pangan (**IKP**) | Capaian ketersediaan, keterjangkauan, dan pemanfaatan pangan |
| **Output** | **Produksi Padi** | Capaian fisik komoditas pangan pokok utama |

---

## 🔍 Temuan Utama (*Key Empirical Findings*)

* **Efisiensi Statis (DEA):** Rata-rata skor efisiensi mencapai **0,978** pada asumsi *Constant Returns to Scale* (**CRS**) dan **0,992** pada asumsi *Variable Returns to Scale* (**VRS**). Sebanyak **6 provinsi** telah beroperasi secara efisien, sementara **4 provinsi** lainnya masih berada pada tingkat suboptimal.
* **Dinamika Produktivitas (MPI):** Pertumbuhan produktivitas total faktor selama 2021–2024 lebih banyak didorong oleh peningkatan **efisiensi teknis** (*technical efficiency change*) dibandingkan **kemajuan teknologi** (*technological change*).
* **Implikasi Kebijakan:** Diperlukan penguatan tata kelola anggaran dan efektivitas belanja publik yang dibarengi akselerasi **digitalisasi pertanian** guna mewujudkan ketahanan pangan yang inklusif dan berkelanjutan di Sumatera.

---

## 📂 Struktur Repositori (*Repository Structure*)

```text
├── Dataset.xlsx                      # Dataset panel 10 provinsi di Sumatera (2021–2024)
├── Fiskal Moneter Sumatera.Rmd       # Skrip R Markdown analisis deskriptif multivariat, DEA & MPI
└── README.md                         # Dokumentasi repositori penelitian
```[cite: 5]

---

## 💻 Panduan Reproduksibilitas (*Quick Start & Reproducibility*)

### 1. Prasyarat Paket R
Pastikan **R ($\ge 4.2.0$)** dan **RStudio** telah terpasang bersama paket pengolahan data, efisiensi DEA, dan indeks Malmquist:

```r
# Instalasi paket yang diperlukan jika belum tersedia
install.packages(c("tidyverse", "readxl", "rmarkdown", "knitr", "Benchmarking", "deaR", "psych"))
