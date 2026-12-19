# UAS Komputasi Sains Atmosfer dan Keplanetan (AK25-31132)

Repository ini berisi kode sumber, berkas proyek simulasi, luaran visualisasi, serta laporan akhir untuk **Ujian Akhir Semester (UAS) Take Home** mata kuliah **Komputasi Sains Atmosfer dan Keplanetan (AK25-31132)**, Program Studi Sains Atmosfer dan Keplanetan, Institut Teknologi Sumatera (ITERA).

- **Nama:** Ahmad Rafif Julputra
- **NIM:** 124290050 (3 Digit Terakhir: `050`)

---

## Struktur Repository

```text
UAS-Komputasi-SAP-2026/
├── README.md
├── ThreeBody/
├── Fluida/
    

## Ringkasan Proyek

### 1. Simulasi N-Benda: Sistem Tiga Bintang (*Trisolaris*) — Folder `ThreeBody/`
- **Perangkat:** Python (Google Colab) dengan pustaka `REBOUND`.
- **Konfigurasi Model:** 3 bintang dan 1 planet (*test particle*) menggunakan integrator adaptif **IAS15** (Δt₀ = 10⁻³ tahun, T_max = 30 tahun).
- **Parameter NIM (`050`):** Z = 10 (m₁ = 1,0 M☉, m₂ = 1,0 M☉, m₃ = 1,1 M☉) serta pergeseran posisi awal Bintang 3 berbasis YZ = 50 (Δy₃ = +3,00 AU, Δz₃ = +2,30 AU).
- **Eksperimen *Butterfly Effect*:** Perbandingan **Skenario 1 (*Baseline*, Δx = 0)** dan **Skenario 2 (*Perturbed*, Δx = 10⁻⁶ AU)** untuk mengamati divergensi lintasan Δr(t), nasib akhir planet (*ejected*), dan kekekalan energi relatif |ΔE / E₀|.

### 2. Simulasi Fluida: Aliran Angin di Sekitar Bangunan — Folder `Fluida/`
- **Perangkat:** SimFlow (OpenFOAM) dan ParaView.
- **Konfigurasi Model:** Aliran tunak tak-termampatkan (*steady-state incompressible*), model turbulensi **RANS RNG k-ε**, batas masuk *Atmospheric Inlet* (*log-law*), 500 iterasi.
- **Skenario Kecepatan Angin (Step 18):**
  - **Skenario 1 (NIM `050`):** U_ref = 50 m/s
  - **Skenario 2 (Pembanding):** U_ref = 5 m/s
- **Analisis:** Perbandingan distribusi dan vektor kecepatan (`magU`), tekanan permukaan dinding bangunan (`p`), zona *wake*, serta pusaran (*vortex*).

---

## Deklarasi Penggunaan AI

Pengerjaan tugas ini memanfaatkan bantuan **Google Gemini** secara transparan (pembuatan kode Python/REBOUND, arahan teknis SimFlow, penyusunan diagram alir LaTeX, serta perbaikan narasi analisis laporan). Rincian lengkap dan contoh *prompt* tercantum pada bagian **Deklarasi Penggunaan AI** di masing-masing dokumen laporan PDF.