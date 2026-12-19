# UAS Komputasi Sains Atmosfer dan Keplanetan (AK25-31132)

Repository ini berisi kode sumber, berkas proyek simulasi, luaran visualisasi, serta laporan akhir untuk **Ujian Akhir Semester (UAS) Take Home** mata kuliah **Komputasi Sains Atmosfer dan Keplanetan (AK25-31132)**, Program Studi Sains Atmosfer dan Keplanetan, Institut Teknologi Sumatera (ITERA).

* **Nama:** [Ahmad Rafif Julputra]
* **NIM:** [124290050] (3 Digit Terakhir: `050`)

---

## Struktur Repository

```text
UAS-Komputasi-SAP-2026/
├── README.md
├── ThreeBody/
│   ├── simulasi_trisolaris.ipynb
│   ├── Output_Grafik/
│   ├── Animasi/
│   └── Laporan_Tugas1_ThreeBody_NIM050.pdf
└── Fluida/
    ├── Proyek_SimFlow_Skenario1_50ms/
    ├── Proyek_SimFlow_Skenario2_5ms/
    ├── Output_Visualisasi_ParaView/
    └── Laporan_Tugas2_Fluida_NIM050.pdf

Ringkasan Proyek

1. Simulasi N-Benda: Sistem Tiga Bintang (Trisolaris) — Folder ThreeBody/

Perangkat: Python (Google Colab) dengan pustaka REBOUND.

Konfigurasi Model: 3 bintang dan 1 planet (test particle) menggunakan integrator adaptif IAS15 ($\Delta t_0 = 10^{-3}\text{ tahun}$, $T_{\max} = 30\text{ tahun}$).

Parameter NIM (050): $Z = 10$ ($m_1 = 1,0\,M_\odot$, $m_2 = 1,0\,M_\odot$, $m_3 = 1,1\,M_\odot$) serta pergeseran posisi awal Bintang 3 berbasis $YZ = 50$ ($\Delta y_3 = +3,00\text{ AU}$, $\Delta z_3 = +2,30\text{ AU}$).

Eksperimen Butterfly Effect: Perbandingan Skenario 1 (Baseline, $\Delta x = 0$) dan Skenario 2 (Perturbed, $\Delta x = 10^{-6}\text{ AU}$) untuk mengamati divergensi lintasan $\Delta r(t)$, nasib akhir planet (ejected), dan kekekalan energi relatif $|\Delta E / E_0|$.

2. Simulasi Fluida: Aliran Angin di Sekitar Bangunan — Folder Fluida/

Perangkat: SimFlow (OpenFOAM) dan ParaView.

Konfigurasi Model: Aliran tunak tak-termampatkan (steady-state incompressible), model turbulensi RANS RNG $k\text{-}\varepsilon$, batas masuk Atmospheric Inlet (log-law), 500 iterasi.

Skenario Kecepatan Angin (Step 18):
	
	Skenario 1 (NIM 050): $U_{\text{ref}} = 50\text{ m/s}$
	Skenario 2 (Pembanding): $U_{\text{ref}} = 5\text{ m/s}$


Analisis: Perbandingan distribusi dan vektor kecepatan (magU), tekanan permukaan dinding bangunan ($p$), zona wake, serta pusaran (vortex).



Deklarasi Penggunaan AI

Pengerjaan tugas ini memanfaatkan bantuan Google Gemini secara transparan (pembuatan kode Python/REBOUND, arahan teknis SimFlow, penyusunan diagram alir LaTeX, serta perbaikan narasi analisis laporan). Rincian lengkap dan contoh prompt tercantum pada bagian Deklarasi Penggunaan AI di masing-masing dokumen laporan PDF.

