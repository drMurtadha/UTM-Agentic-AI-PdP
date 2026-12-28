# Agentic AI untuk P&P | UTM
## Bengkel hands-on · 30 Disember 2026

**Kajian kes: Ejen Tutor SCSC1013 — Adaptive Learning & Misconception Diagnosis**

Bahan demonstrasi bagi sesi *Membina dan menguji ejen bantuan Pengajaran & Pembelajaran (P&P)*. Sesi akademik pimpinan Assoc. Prof. Ts. Dr. Mohd Shahizan bin Othman; bahan fasilitator disediakan untuk latihan.

- Program: [Agentic AI Programme, UTMDX](https://digital.utm.my/agenticai/)
- Lokasi: Dewan Al Ghazali, Pusat Islam UTM
- Mula: 2:30 petang
- Prasyarat: Akaun ChatGPT dan komputer riba. Tiada API key, kod atau plugin diperlukan.

### Mula di sini
1. Baca [kajian kes dan aliran kerja](01-Case-Study.md).
2. Buka [Ejen Tutor Pelajar](02-Student-Tutor.md), pilih **Raw** atau muat turun fail Markdown. Dalam chat baharu ChatGPT, lampirkan fail dan taip **Aktifkan ejen tutor**.
3. Cuba latihan P1–P3; beri langkah yang salah dahulu, kemudian betulkan mengikut petunjuk.
4. Buka chat baharu yang berasingan. Lampirkan [Ejen Pembantu Pensyarah](03-Lecturer-Assistant.md) dan [data sintetik](04-Synthetic-Dataset.csv). Taip **Analisis data demonstrasi**.
5. Bandingkan hasil dengan [senarai semak dan hasil jangkaan](05-Testing-Checklist.md).
6. Adaptasi [templat ejen](06-Agent-Template.md) kepada kursus masing-masing.

> Semua soalan, jawapan dan ID dalam bahan demonstrasi ialah contoh latihan atau data sintetik, bukan rekod atau skema peperiksaan sebenar. Jangan muat naik data peribadi atau bahan penilaian sulit. Tutor berasaskan arahan tidak menjamin kerahsiaan jawapan. Pensyarah bertanggungjawab terhadap penilaian akademik.

### Apakah yang dibina?
Prototaip ejen perbualan berpandukan matlamat yang menilai input, memilih tindakan, menyesuaikan petunjuk dan menyemak hasil. Ia tidak menjalankan tugas latar belakang, tidak mengakses LMS dan tidak membuat keputusan akademik secara autonomi.

### Pilihan platform tambahan · Build → Test → Use
Laluan ChatGPT di atas kekal tersedia sebagai Pilihan A. Program rasmi [Sesi P&P UTMDX](https://digital.utm.my/agenticai/membina-ejen-bantuan-pengajaran-pembelajaran/) menggunakan Gemini dan NotebookLM. Peserta boleh memilih laluan berikut atau membandingkan platform:

| Platform | Panduan | Hasil peserta |
| --- | --- | --- |
| **A · ChatGPT** | Arahan asal di atas | Tutor adaptif dan pembantu diagnostik |
| **B · Gemini Gems / Skills** | [07-Gemini-Gems-Guide.md](07-Gemini-Gems-Guide.md) | Dua ejen yang dibina dan diuji secara berasingan |
| **C · NotebookLM / Gemini Notebook** | [08-NotebookLM-Guide.md](08-NotebookLM-Guide.md), [09-NotebookLM-Knowledge.md](09-NotebookLM-Knowledge.md) | Pembantu pembelajaran berpandukan nota |
| **D · Gemini Canvas** | [10-Gemini-Canvas-Guide.md](10-Gemini-Canvas-Guide.md) | Simulasi pembelajaran no-code |

**Nota akaun:** Google mengumumkan peralihan Gems kepada Skills mengikut jenis akaun. Semak panduan dalam Pilihan B; jika menu berbeza, gunakan cara alternatif yang tersedia. Pilihan C dan D mengandungi panduan serta sumber/prompt, bukan notebook atau aplikasi yang telah diterbitkan.

### Bahan
| Fail | Kegunaan |
| --- | --- |
| [01-Case-Study.md](01-Case-Study.md) | Reka bentuk dan pelan hands-on |
| [02-Student-Tutor.md](02-Student-Tutor.md) | Tutor adaptif untuk latihan |
| [03-Lecturer-Assistant.md](03-Lecturer-Assistant.md) | Analisis diagnostik data demonstrasi |
| [04-Synthetic-Dataset.csv](04-Synthetic-Dataset.csv) | Data rekaan bagi enam pelajar |
| [05-Testing-Checklist.md](05-Testing-Checklist.md) | Ujian dan hasil jangkaan |
| [06-Agent-Template.md](06-Agent-Template.md) | Templat boleh diadaptasi |

Bahan bengkel demonstrasi; hasil yang dijangka belum merupakan penemuan kajian keberkesanan empirikal.
