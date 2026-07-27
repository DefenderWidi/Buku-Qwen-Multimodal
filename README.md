# Question Answering Multimodal Berbasis Qwen dan RAG

[![Repository Size](https://img.shields.io/github/repo-size/DefenderWidi/Buku-Qwen-Multimodal)](https://github.com/DefenderWidi/Buku-Qwen-Multimodal)
[![Last Commit](https://img.shields.io/github/last-commit/DefenderWidi/Buku-Qwen-Multimodal)](https://github.com/DefenderWidi/Buku-Qwen-Multimodal/commits/main)
[![Top Language](https://img.shields.io/github/languages/top/DefenderWidi/Buku-Qwen-Multimodal)](https://github.com/DefenderWidi/Buku-Qwen-Multimodal)
[![License](https://img.shields.io/github/license/DefenderWidi/Buku-Qwen-Multimodal)](./LICENSE)
![Final Project](https://img.shields.io/badge/Final%20Project-2026-blue)
![Institution](https://img.shields.io/badge/Institution-ITS-0066B3)

Repositori ini berisi sumber LaTeX buku Tugas Akhir berjudul:

> **Question Answering Multimodal Citra dan Audio Berbasis Model Qwen dengan Metode Retrieval-Augmented Generation (RAG)**

Tugas Akhir ini disusun oleh **Defender Artha Widiprasetyo** sebagai salah satu persyaratan untuk memperoleh gelar Sarjana Teknik pada Program Studi S-1 Teknik Komputer, Departemen Teknik Komputer, Fakultas Teknologi Elektro dan Informatika Cerdas, Institut Teknologi Sepuluh Nopember.

## Identitas Tugas Akhir

| Informasi | Keterangan |
|---|---|
| Kode Tugas Akhir | EC234801 |
| Penulis | Defender Artha Widiprasetyo |
| NRP | 5024221032 |
| Program Studi | S-1 Teknik Komputer |
| Departemen | Teknik Komputer |
| Fakultas | Fakultas Teknologi Elektro dan Informatika Cerdas |
| Institusi | Institut Teknologi Sepuluh Nopember |
| Tahun | 2026 |
| Dosen Pembimbing I | Ir. Arta Kusuma Hernanda, S.T., M.T. |
| Dosen Pembimbing II | Reza Fuad Rachmadi, S.T., M.T., Ph.D. |

## Ringkasan Penelitian

Large Language Model memiliki kemampuan memahami pertanyaan dan menghasilkan jawaban dalam bahasa alami. Namun, pengetahuan yang tersimpan dalam parameter model bersifat statis dan dapat menghasilkan jawaban yang tidak sesuai dengan fakta atau sumber dokumen.

Penelitian ini mengembangkan sistem **question answering multimodal** berbasis keluarga model Qwen dan metode **Retrieval-Augmented Generation (RAG)**. Sistem menggunakan dokumen tekstual sebagai basis pengetahuan, sedangkan citra dan audio digunakan sebagai masukan pengguna pada pipeline multimodal.

Dokumen diproses melalui tahapan ekstraksi teks, preprocessing, chunking, embedding, normalisasi vektor, dan pengindeksan menggunakan FAISS. Ketika pertanyaan diterima, sistem mengambil konteks yang relevan dari indeks pengetahuan dan menggabungkannya dengan pertanyaan serta konteks citra atau audio sebelum jawaban akhir dihasilkan.

Penelitian ini juga mengevaluasi pengaruh metode chunking dan konfigurasi representasi numerik model terhadap kualitas keluaran, kualitas retrieval, latency, dan kebutuhan memori GPU.

## Tujuan Penelitian

Penelitian ini bertujuan untuk:

1. Merancang dan mengimplementasikan sistem question answering multimodal berbasis model Qwen dan RAG.
2. Mengevaluasi kemampuan sistem dalam menjawab pertanyaan berdasarkan dokumen sumber.
3. Mengevaluasi pemrosesan input citra dan audio pada skenario non-retrieval.
4. Menganalisis pengaruh metode chunking terhadap kualitas jawaban, kualitas retrieval, dan latency.
5. Menganalisis pengaruh konfigurasi representasi numerik model terhadap kualitas keluaran, latency, dan kebutuhan memori GPU.
6. Menentukan konfigurasi sistem berdasarkan trade-off antara kualitas, waktu respons, dan kebutuhan sumber daya.

## Arsitektur Sistem

Sistem menggunakan arsitektur modular yang terdiri atas beberapa komponen utama:

- **Qwen2.5-1.5B-Instruct** sebagai model generatif teks dan pembentuk jawaban akhir.
- **Qwen2-VL-2B-Instruct** sebagai model vision-language untuk memahami input citra.
- **Qwen2-Audio-7B-Instruct** sebagai model audio-language untuk memahami input audio.
- **all-MiniLM-L6-v2** sebagai model embedding teks.
- **FAISS IndexFlatIP** sebagai indeks vektor untuk pencarian konteks dokumen.
- **FastAPI** sebagai backend dan endpoint sistem.
- **RAG** sebagai mekanisme penggabungan retrieval dokumen dan generasi jawaban.

Alur utama sistem dapat diringkas sebagai berikut:

```text
Input pengguna
        ↓
Validasi teks, citra, atau audio
        ↓
Pemrosesan modalitas
        ↓
Pembentukan query atau enriched query
        ↓
Embedding dan normalisasi L2
        ↓
Retrieval Top-k menggunakan FAISS
        ↓
Reranking dan relevance gating
        ↓
Penyusunan prompt
        ↓
Generasi jawaban menggunakan Qwen
        ↓
Jawaban dan informasi sumber
```

## Skenario Pengujian

Penelitian menggunakan lima kelompok pipeline dan delapan skenario evaluasi.

### Skenario Non-Retrieval

- Image-Only
- Audio-Only

### Skenario Berbasis RAG

- Text-Only RAG dengan fixed-size chunking
- Text-Only RAG dengan recursive chunking
- Text-Image RAG dengan fixed-size chunking
- Text-Image RAG dengan recursive chunking
- Text-Audio RAG dengan fixed-size chunking
- Text-Audio RAG dengan recursive chunking

Setiap kelompok data uji terdiri atas 10 data. Dataset mencakup pertanyaan teks, citra antarmuka layanan digital ITS, rekaman audio, pasangan teks-citra, dan pasangan teks-audio.

## Konfigurasi Chunking

Penelitian membandingkan dua konfigurasi chunking.

### Structure-Aware Fixed-Size Chunking

Konfigurasi utama menggunakan:

```text
Chunk size : 1000 karakter
Overlap    : 200 karakter
Min length : 120 karakter
Min words  : 20 kata
```

Metode ini mempertahankan batas paragraf apabila memungkinkan dan menggunakan sliding window untuk paragraf yang melebihi ukuran maksimum.

### Recursive Chunking

Konfigurasi pembanding menggunakan:

```text
Chunk size : 512 karakter
Overlap    : 128 karakter
Min length : 120 karakter
Min words  : 20 kata
```

Pemotongan dilakukan secara bertingkat menggunakan separator paragraf, baris baru, kalimat, tanda baca, spasi, dan karakter.

Statistik indeks yang dihasilkan:

| Statistik | Fixed-Size | Recursive |
|---|---:|---:|
| Jumlah dokumen | 15 | 15 |
| Jumlah chunk | 609 | 1.859 |
| Rata-rata karakter per chunk | 990,24 | 399,46 |
| Rata-rata kata per chunk | 131,50 | 53,48 |

## Konfigurasi Representasi Numerik Model

Konfigurasi utama yang dibandingkan dalam penelitian adalah:

- **FP32**
- **FP16**
- **4-bit NormalFloat 4 atau NF4**

Pengujian tambahan juga dilakukan menggunakan:

- **INT8 Weight-Only A16W8**
- **FP32 Strict**

Perbandingan dilakukan untuk menganalisis pengaruh representasi numerik terhadap:

- kualitas keluaran;
- kualitas retrieval;
- latency;
- kebutuhan memori GPU;
- overhead kuantisasi dan dekuantisasi.

## Metrik Evaluasi

Metrik evaluasi disesuaikan dengan karakteristik setiap skenario.

| Aspek | Metrik |
|---|---|
| Kualitas jawaban RAG | BLEU-1 dan ROUGE-L F1 |
| Kualitas retrieval | Context Precision dan Context Recall |
| Pemahaman citra | Cosine Similarity |
| Pemahaman audio | Cosine Similarity |
| Efisiensi waktu | Latency |
| Efisiensi sumber daya | Kebutuhan memori GPU |

## Temuan Utama

Hasil penelitian menunjukkan beberapa temuan utama:

- Sistem RAG mampu mengambil konteks yang relevan dan menghasilkan jawaban yang sesuai dengan dokumen sumber pada berbagai skenario.
- Konfigurasi **FP16** memberikan keseimbangan kualitas keluaran yang baik pada banyak skenario RAG, terutama pada konfigurasi fixed-size.
- Konfigurasi **4-bit NF4** memberikan kebutuhan memori GPU paling rendah.
- Pengurangan presisi tidak selalu menghasilkan latency lebih rendah karena terdapat overhead kuantisasi, dekuantisasi, dan perbedaan dukungan kernel pada GPU.
- Pengujian tambahan menunjukkan bahwa **INT8 Weight-Only A16W8** dapat menurunkan latency pada beberapa skenario fixed-size.
- Pemilihan konfigurasi terbaik perlu mempertimbangkan trade-off antara kualitas keluaran, waktu respons, dan kebutuhan memori GPU.
- Metode chunking yang lebih granular tidak selalu memberikan hasil terbaik pada seluruh skenario.

## Lingkungan Implementasi dan Pengujian

### Perangkat Keras

| Komponen | Spesifikasi |
|---|---|
| Prosesor | Intel Xeon E5-2673 v4 |
| GPU | NVIDIA GeForce RTX 5080 |
| Memori GPU | 16 GB |
| RAM | 32 GB |
| Penyimpanan | NVMe SSD 50 GB |
| CUDA | 13.0 |

### Perangkat Lunak

| Komponen | Versi |
|---|---|
| Python | 3.11 |
| Transformers | 4.48.3 |
| SentenceTransformers | 5.2.3 |
| FAISS | 1.13.2 |
| BitsAndBytes | 0.49.2 |
| RAGAS | 0.4.3 |
| Backend | FastAPI |

## Struktur Repositori

```text
Buku-Qwen-Multimodal/
├── abstrak/
├── bab/
├── gambar/
├── lainnya/
├── lampiran/
├── program/
├── pustaka/
├── sampul/
├── main.tex
├── README.md
├── LICENSE
└── .gitignore
```

## Dokumen Tugas Akhir

Dokumen hasil kompilasi dapat diakses melalui:

- [`5024221032-Undergraduate_Thesis.pdf`](./5024221032-Undergraduate_Thesis.pdf)

Apabila nama PDF di dalam repositori berbeda, tautan tersebut perlu disesuaikan dengan nama file yang digunakan.

## Kompilasi LaTeX

Pastikan distribusi LaTeX telah tersedia, misalnya TeX Live, MiKTeX, atau MacTeX.

Kompilasi dapat dilakukan menggunakan `latexmk`:

```bash
latexmk -pdf main.tex
```

Untuk membersihkan file hasil kompilasi sementara:

```bash
latexmk -c
```

Untuk membersihkan seluruh file hasil kompilasi, termasuk PDF:

```bash
latexmk -C
```

Apabila `latexmk` tidak tersedia, kompilasi dapat dilakukan menggunakan rangkaian berikut:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Hasil akhir kompilasi akan tersimpan sebagai:

```text
main.pdf
```

## Pembaruan Dokumen

Setelah melakukan perubahan pada isi Tugas Akhir, jalankan:

```bash
git add .
git commit -m "Update buku tugas akhir"
git push origin main
```

## Catatan

Repositori ini berisi sumber penulisan dan dokumentasi Tugas Akhir. Beberapa data penelitian, model, dokumen basis pengetahuan, hasil eksperimen mentah, atau berkas berukuran besar dapat tidak disertakan karena keterbatasan ukuran, lisensi, privasi, dan kebutuhan penyimpanan.

Hasil penelitian berlaku pada konfigurasi perangkat keras, perangkat lunak, dataset, model, parameter retrieval, dan prosedur evaluasi yang digunakan dalam penelitian ini. Hasil tersebut tidak dimaksudkan sebagai generalisasi mutlak untuk seluruh model, perangkat, atau domain penggunaan.

## Sitasi

Apabila repositori atau penelitian ini digunakan sebagai referensi, gunakan informasi berikut:

```bibtex
@thesis{widiprasetyo2026qwenrag,
  author      = {Defender Artha Widiprasetyo},
  title       = {Question Answering Multimodal Citra dan Audio Berbasis Model Qwen dengan Metode Retrieval-Augmented Generation (RAG)},
  institution = {Institut Teknologi Sepuluh Nopember},
  school      = {Departemen Teknik Komputer},
  type        = {Undergraduate Thesis},
  address     = {Surabaya},
  year        = {2026}
}
```

## Lisensi

Sumber LaTeX pada repositori ini menggunakan ketentuan lisensi yang tercantum pada file [`LICENSE`](./LICENSE).

Template awal penulisan buku berasal dari Template LaTeX Buku Tugas Akhir ITS dan telah disesuaikan untuk kebutuhan penelitian ini. Hak cipta atas dokumen Tugas Akhir, isi penelitian, data, gambar, dan hasil analisis tetap mengikuti ketentuan penulis, sumber asli, dan Institut Teknologi Sepuluh Nopember.

## Penulis

**Defender Artha Widiprasetyo**  
NRP 5024221032  
Program Studi S-1 Teknik Komputer  
Departemen Teknik Komputer  
Institut Teknologi Sepuluh Nopember  
Surabaya, 2026
