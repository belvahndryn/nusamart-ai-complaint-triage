# NusaMart AI — Sistem Triase & Klasifikasi Keluhan Pelanggan Otomatis

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Groq API](https://img.shields.io/badge/LLM-Groq%20Llama--3.1--8B-orange)](https://groq.com/)
[![Pydantic](https://img.shields.io/badge/Validation-Pydantic%20v2-e92063)](https://docs.pydantic.dev/)
[![Gradio](https://img.shields.io/badge/UI-Gradio-f97316)](https://www.gradio.app/)

**NusaMart AI** adalah solusi berbasis *Generative AI* untuk mengotomatiskan proses penyortiran (*triase*), penyensoran informasi identitas pribadi (*PII Masking*), klasifikasi kategori, penentuan tingkat urgensi, serta penyusunan draf balasan sopan bagi layanan pelanggan (*Customer Support*) e-commerce.

---

## Daftar Isi
- [Latar Belakang Masalah](#latar-belakang-masalah)
- [Arsitektur & Alur Pemrosesan (Pipeline)](#arsitektur--alur-pemrosesan-pipeline)
- [Fitur Utama & Lapisan Keamanan](#fitur-utama--lapisan-keamanan)
- [Struktur Repository](#struktur-repository)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Cara Menjalankan di Google Colab](#cara-menjalankan-di-google-colab)
- [Evaluasi & Metrik Kinerja](#evaluasi--metrik-kinerja)
- [Identitas Penyusun](#identitas-penyusun)

---

## Latar Belakang Masalah
Pada operasional layanan pelanggan *e-commerce*, ribuan tiket keluhan masuk setiap hari dengan tingkat kepentingan yang beragam. Penanganan secara manual menimbulkan tiga kendala utama:
1. **Penumpukan Antrean Tiket:** Proses pembacaan dan penyortiran satu per satu memperlambat waktu respons (*response time*).
2. **Keterlambatan Eskalasi Kasus Darurat:** Laporan kritis seperti pembobolan akun atau pemotongan saldo gagal sering tertimbun di antara pertanyaan umum.
3. **Risiko Kebocoran Data Sensitif (PII):** Menyalin pesan mentah pelanggan yang memuat nomor rekening, nomor ponsel, atau alamat surel langsung ke layanan LLM eksternal berisiko melanggar privasi data.

---

## Arsitektur & Alur Pemrosesan (Pipeline)
Sistem memisahkan lapisan pertahanan lokal dari proses inferensi model bahasa di awan (*cloud*) melalui lima tahapan berurutan:

```text
[Input Keluhan Pelanggan]
          │
          ▼
┌─────────────────────────────────────────┐
│ 1. Prompt Injection Guardrail           │ ──► Jika berbahaya: DITOLAK (0 Token API)
└─────────────────────────────────────────┘
          │ Aman
          ▼
┌─────────────────────────────────────────┐
│ 2. PII Masking / Anonimisasi (Regex)    │ ──► Sensor Email, No. HP, No. Rekening
└─────────────────────────────────────────┘
          │ Teks Teranonimisasi
          ▼
┌─────────────────────────────────────────┐
│ 3. Few-Shot Prompt Builder (YAML)       │ ──► Memuat instruksi & contoh dari triage_v1.yaml
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 4. Inferensi LLM (Groq API)             │ ──► Model: llama-3.1-8b-instant (JSON Mode)
└─────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────┐
│ 5. Validasi Pydantic & Self-Correction  │ ──► Cek skema & aturan bisnis (Maks. 2x retry)
└─────────────────────────────────────────┘
          │ Valid
          ▼
[Output JSON Terstruktur & Draf Balasan Siap Kirim]
```

---

## Fitur Utama & Lapisan Keamanan
1. **Prompt Injection Guardrail:** Menyaring masukan yang mengandung upaya manipulasi instruksi sistem (seperti *"ignore previous instructions"* atau permintaan akses ilegal) secara lokal sebelum menyentuh API eksternal.
2. **Anonimisasi PII Otomatis (Regex):** Mendeteksi dan menyamarkan data pribadi pelanggan menjadi penanda standar (`[SENSOR_HP]`, `[SENSOR_EMAIL]`, `[SENSOR_REKENING]`) sebelum dikirim ke model AI.
3. **Few-Shot Prompting Modular:** Memisahkan *system prompt*, parameter *temperature*, dan contoh kasus pembelajaran ke dalam berkas eksternal `prompts/triage_v1.yaml` untuk memudahkan pemeliharaan (*prompt versioning*).
4. **Structured Output & Self-Correction Loop:** Menegakkan skema keluaran JSON menggunakan **Pydantic v2** (mencakup 5 kategori keluhan, 3 tingkat urgensi, serta aturan bisnis wajib `alasan_urgensi` minimal 15 karakter untuk urgensi *Tinggi*). Jika validasi gagal, sistem otomatis melakukan perbaikan mandiri hingga 2 kali percobaan.
5. **Evaluasi Regresi & Antarmuka Web Interaktif:** Dilengkapi skrip pengujian otomatis terhadap *Golden Dataset* (`hasil_evaluasi_regresi.csv`) serta antarmuka operasional empat panel menggunakan **Gradio**.

---

## Struktur Repository
```text
nusamart-ai-complaint-triage/
├── Capstone_GenAI_Triase_Keluhan.ipynb   # Notebook utama (pipeline AI, evaluasi, & UI Gradio)
├── prompts/
│   └── triage_v1.yaml                    # Konfigurasi system prompt & few-shot examples
├── hasil_evaluasi_regresi.csv            # Hasil pengujian metrik akurasi, latensi, & token
└── README.md                             # Dokumentasi proyek
```

---

## Teknologi yang Digunakan
* **Bahasa Pemrograman:** Python 3
* **Mesin Inferensi LLM:** Groq API (`llama-3.1-8b-instant` dengan dukungan *JSON Object Mode*)
* **Validasi Skema & Aturan Bisnis:** Pydantic v2
* **Manajemen Konfigurasi & Evaluasi:** PyYAML, Pandas
* **Antarmuka Pengguna (UI):** Gradio

---

## Cara Menjalankan di Google Colab
1. Buka berkas `Capstone_GenAI_Triase_Keluhan.ipynb` menggunakan Google Colaboratory.
2. Dapatkan kunci API gratis dari [GroqCloud Console](https://console.groq.com/keys).
3. Di Google Colab, buka panel **Secrets** (ikon kunci di bilah sisi kiri), tambahkan secret baru:
   * **Name:** `GROQ_API_KEY`
   * **Value:** `<Masukkan API Key Groq Anda>`
   * Aktifkan tombol **Notebook access**.
4. Klik menu **Runtime → Run all** untuk menjalankan seluruh sel secara berurutan.
5. Setelah **Sel 4** selesai dieksekusi, klik tautan publik `https://*.gradio.live` yang muncul di bagian paling bawah untuk membuka antarmuka web aplikasi.

---

## Evaluasi & Metrik Kinerja
Pengujian otomatis dilakukan menggunakan *Golden Dataset* yang mencakup skenario keluhan transaksi darurat, peretasan akun dengan data PII, keterlambatan pengiriman, pertanyaan umum, hingga percobaan serangan *prompt injection*:
* **Validasi Skema JSON:** 100% patuh terhadap skema Pydantic `TriageOutput`.
* **Keamanan & Privasi:** 100% serangan injeksi berhasil diblokir lokal (0 token terpakai) dan seluruh PII terdeteksi serta tersensor sebelum inferensi awan.
* **Latensi Inferensi:** Rata-rata `< 1.0 detik` per tiket keluhan berkat infrastruktur LPU Groq.

---

## Identitas Penyusun
* **Nama:** Belvaria Hendriyani
* **NPM:** 4524210078
* **Mata Kuliah / Proyek:** Capstone Project — Generative AI Solution (2026)
