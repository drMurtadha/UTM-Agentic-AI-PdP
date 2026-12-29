# Agentic AI untuk P&P | UTM
## Bengkel hands-on · 30 Disember 2026

**Kajian kes: Ejen Tutor SCSC1013 — Adaptive Learning & Misconception Diagnosis**

Bahan demonstrasi bagi sesi *Membina dan menguji ejen bantuan Pengajaran & Pembelajaran (P&P)*. Sesi akademik pimpinan Assoc. Prof. Ts. Dr. Mohd Shahizan bin Othman; bahan fasilitator disediakan untuk latihan.

- Program: [Agentic AI Programme, UTMDX](https://digital.utm.my/agenticai/)
- Lokasi: Dewan Al Ghazali, Pusat Islam UTM
- Masa: 2.30–4.00 petang (90 minit)
- Prasyarat: Komputer riba dan akaun Google UTM yang aktif untuk NotebookLM dan Gemini. Akaun ChatGPT adalah pilihan alternatif. Akaun Google peribadi dewasa boleh menggunakan Skills. Tiada API key, kod atau plugin diperlukan.

### Mula di sini · Bina, Uji, Guna (45 minit)
1. **0–15 minit:** Bina pembantu kursus [NotebookLM](08-NotebookLM-Guide.md) menggunakan [nota sumber](09-NotebookLM-Knowledge.md).
2. **15–30 minit:** Pilih satu hasil: tutor atau pembantu pensyarah menggunakan Gemini (Gems untuk UTM; Skills untuk akaun peribadi dewasa), ChatGPT, atau simulasi Gemini Canvas.
3. **30–45 minit:** Uji NotebookLM dan hasil pilihan bersama rakan, rekod bukti dalam [senarai semak](05-Testing-Checklist.md), baiki dan sesuaikan [templat](06-Agent-Template.md) kepada kursus sendiri.
4. Tutor: P1–P3; pembantu pensyarah: analisis CSV sintetik; Canvas: jadual kes ujian; NotebookLM: petikan dan soalan di luar skop.

Laluan ChatGPT asal: dalam chat baharu lampirkan [Ejen Tutor Pelajar](02-Student-Tutor.md), taip **Aktifkan ejen tutor**. Untuk diagnosis, dalam chat berasingan lampirkan [Ejen Pembantu Pensyarah](03-Lecturer-Assistant.md) dan [CSV](04-Synthetic-Dataset.csv); taip **Analisis data demonstrasi**. Membina kedua-dua ejen ChatGPT ialah aktiviti tambahan, bukan syarat blok 45 minit.

> Semua soalan, jawapan dan ID dalam bahan demonstrasi ialah contoh latihan atau data sintetik, bukan rekod atau skema peperiksaan sebenar. Jangan muat naik data peribadi atau bahan penilaian sulit. Tutor berasaskan arahan tidak menjamin kerahsiaan jawapan. Pensyarah bertanggungjawab terhadap penilaian akademik.

### Apakah yang dibina?
Prototaip ejen perbualan berpandukan matlamat yang menilai input, memilih tindakan, menyesuaikan petunjuk dan menyemak hasil. Ia tidak menjalankan tugas latar belakang, tidak mengakses LMS dan tidak membuat keputusan akademik secara autonomi.

### Pilihan platform tambahan · Build → Test → Use
Laluan ChatGPT asal kekal sebagai alternatif. Program rasmi [Sesi P&P UTMDX](https://digital.utm.my/agenticai/membina-ejen-bantuan-pengajaran-pembelajaran/) menggunakan Gemini dan NotebookLM. Peserta boleh memilih laluan berikut atau membandingkan platform:

| Platform | Panduan | Hasil peserta |
| --- | --- | --- |
| **A · ChatGPT** | Arahan asal di atas | Tutor adaptif dan pembantu diagnostik |
| **B · Gemini Gems / Skills** | [07-Gemini-Gems-Guide.md](07-Gemini-Gems-Guide.md) | Pilih tutor atau pembantu pensyarah; kedua-duanya jika masa mengizinkan |
| **C · NotebookLM / Gemini Notebook** | [08-NotebookLM-Guide.md](08-NotebookLM-Guide.md), [09-NotebookLM-Knowledge.md](09-NotebookLM-Knowledge.md) | Pembantu pembelajaran berpandukan nota |
| **D · Gemini Canvas** | [10-Gemini-Canvas-Guide.md](10-Gemini-Canvas-Guide.md) | Simulasi pembelajaran no-code |

**Nota akaun:** UTM (Workspace Education) menggunakan Gems; akaun peribadi dewasa menggunakan Skills. Peralihan Education dijadualkan tidak lebih awal daripada 1 Jun 2027. Akses bergantung pada tetapan pentadbir. [Rujukan Google](https://support.google.com/gemini/answer/18560919). Pilihan C dan D mengandungi panduan serta sumber/prompt, bukan notebook atau aplikasi yang telah diterbitkan.

Panduan etika: [Garis Panduan KBG dalam P&P UTM, Pekeliling Akademik Bil. 3/2024](https://utmcdex.utm.my/wp-content/uploads/2024/06/GP-KBG-PP-Terkini-1.pdf).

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


