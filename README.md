# AI Cat & Dog Image Generator (Google Colab)

Notebook Google Colab untuk men-generate dataset citra **kucing dan anjing fotorealistis** secara otomatis dan menyimpannya langsung ke **Google Drive**. Dibuat untuk mendukung kebutuhan dataset penelitian deteksi citra asli vs hasil generasi AI (misalnya menggunakan arsitektur **MobileNetV2 + CBAM**).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bintang-r/ai-cat-dog-image-generator/blob/main/generate_ai_cat_dog_colab.ipynb)

---

## Fitur Utama

1. **Multi-Provider & Pilihan Model AI (`#@param` Dropdown)**
   * **Gratis (GPU T4 Colab, Tanpa API Key):**
     * `local_gpu:stabilityai/sdxl-turbo` — Sangat cepat (~1,5–2 detik/gambar, 4 *inference steps*).
     * `local_gpu:SG161222/Realistic_Vision_V5.1_noVAE` — Fokus fotorealisme tinggi untuk tekstur bulu & pencahayaan alami (20 *inference steps*).
   * **API Berbayar (Opsional):**
     * Google Gemini / Imagen (`gemini:gemini-2.5-flash-image`, `gemini-imagen:imagen-3.0-generate-002`)
     * OpenAI (`openai:gpt-image-1-mini`, `openai:gpt-image-1`, `openai:dall-e-3`)
2. **Input API Token Aman:** Token tidak disimpan di dalam notebook; bisa dimasukkan lewat input tersembunyi (`getpass`) saat sel dijalankan (khusus mode API).
3. **Terintegrasi Google Drive:** Seluruh hasil otomatis disimpan ke `MyDrive/dataset_ai_hewan/` agar aman meskipun sesi Colab terputus.
4. **Batas 500 Gambar per Sesi & Auto-Resume:**
   * Setiap kali dijalankan, proses otomatis berhenti setelah menghasilkan **500 gambar baru** (default seimbang: 250 kucing + 250 anjing).
   * Jika dijalankan kembali di sesi berikutnya, penomoran file (`cat_0001.jpg`, `dog_0001.jpg`, dst.) dan pencatatan di `metadata.csv` otomatis melanjutkan dari nomor terakhir.
5. **Format Seragam (`.jpg`):** Semua gambar dikonversi ke `RGB` dan disimpan sebagai `.jpg` (`quality=95`) agar konsisten dengan dataset foto asli (seperti Oxford-IIIT Pet / Kaggle Dogs vs Cats) sehingga model klasifikasi tidak bias terhadap format file.

---

## Struktur Output di Google Drive

```text
MyDrive/dataset_ai_hewan/
├── cat/
│   ├── cat_0001.jpg
│   ├── cat_0002.jpg
│   └── ...
├── dog/
│   ├── dog_0001.jpg
│   ├── dog_0002.jpg
│   └── ...
└── metadata.csv
```

Kolom pada `metadata.csv`:
`filename, label, provider, model, prompt, created_at`

---

## Cara Penggunaan di Google Colab

1. Buka [Google Colab](https://colab.research.google.com/) dan upload file `generate_ai_cat_dog_colab.ipynb` (atau klik badge **Open In Colab** di atas).
2. **Aktifkan GPU (wajib untuk mode `local_gpu` gratis):**
   Buka menu **Runtime → Change runtime type → pilih `T4 GPU` → Save**.
3. Jalankan **Sel 1** (*Install Library*) dan **Sel 2** (*Mount Google Drive*). Izinkan akses Google Drive saat diminta.
4. Pada **Sel 3** (*Konfigurasi*):
   * Pilih `PILIH_MODEL` (default: `local_gpu:stabilityai/sdxl-turbo`).
   * Pastikan `JUMLAH_PER_SESI = 500` dan `TARGET_HEWAN = "seimbang_cat_dog"`.
   * Kosongkan `API_TOKEN_INPUT` jika memakai `local_gpu`.
5. Jalankan **Sel 4** (*Prompt Builder*), **Sel 5** (*Generate 500 Gambar*), dan **Sel 6** (*Cek Total & Preview*).
6. Untuk mengumpulkan **1.500 gambar**, cukup jalankan ulang notebook ini sebanyak **3 sesi** (disarankan mengganti model antar sesi, misalnya Sesi 1–2 pakai `sdxl-turbo` dan Sesi 3 pakai `Realistic_Vision_V5.1_noVAE` agar variasi generator lebih kaya).
