# Kajian kes: Ejen Tutor Pintar SCSC1013
**Adaptive Learning and Misconception Diagnosis**

## Masalah P&P
Jawapan akhir pelajar tidak semestinya menunjukkan bagaimana mereka berfikir. Dalam two's complement 8-bit, pelajar mungkin mengelirukan sign-magnitude dengan two's complement, melupakan operasi tambah satu, menyamakan carry dengan signed overflow, atau mentafsir pola signed sebagai unsigned. Pensyarah memerlukan maklum balas diagnostik untuk merancang pemulihan.

## Objektif
Selepas demonstrasi, peserta boleh:
1. membina ejen dengan matlamat, bahan rujukan, tindakan dan batasan;
2. menunjukkan bimbingan yang berubah berdasarkan langkah pelajar;
3. menguji ketepatan diagnosis, perlindungan data dan kegagalan arahan;
4. mengadaptasi templat kepada kursus sendiri.

## Blueprint
| Elemen | Reka bentuk |
| --- | --- |
| Matlamat | Membantu kefahaman, bukan sekadar memberikan jawapan. |
| Perceive | Terima soalan, percubaan serta alasan pelajar. |
| Reason | Semak kiraan dan bukti salah faham; tandai tidak pasti jika bukti tidak cukup. |
| Plan | Pilih petunjuk konsep, soalan pemandu atau contoh lain. |
| Act | Beri satu petunjuk; bagi pensyarah, hasilkan analisis dan cadangan aktiviti. |
| Evaluate & adapt | Nilai semula percubaan; pilih petunjuk berikutnya atau latihan setara. |
| Knowledge | Nota dua's complement, contoh bebas dan bank diagnosis. |
| Guardrails | Data sintetik, tiada gred, tiada penghantaran automatik, rujukan pensyarah bagi kes ambigu. |

```mermaid
flowchart TD
 A[Input: percubaan pelajar] --> B[Semak nilai dan alasan]
 B --> C{Betul dan cukup bukti?}
 C -- Ya --> D[Sahkan dan minta penjelasan]
 D --> E[Latihan setara]
 C -- Tidak --> F[Kenal pasti langkah yang perlu diperbaiki]
 F --> G[Pilih satu petunjuk]
 G --> H[Tunggu percubaan baharu]
 H --> B
 B --> I[Jika data kelas sintetik: diagnosis dan ringkasan]
 I --> J[Semakan pensyarah]
```

## Aktiviti hands-on (cadangan blok 45 minit)
| Minit | Aktiviti | Hasil |
| --- | --- | --- |
| 0–5 | Terangkan masalah, matlamat dan batasan | Faham perbezaan chatbot dan aliran kerja ejen |
| 5–15 | Aktifkan tutor dalam chat baharu | Ejen sedia tanpa kod |
| 15–25 | Cuba jawapan salah, minta jawapan terus, beri percubaan baharu | Lihat penyesuaian petunjuk dan pematuhan batas |
| 25–35 | Analisis CSV sintetik melalui chat pensyarah yang berasingan | Jadual diagnosis dan pemulihan |
| 35–45 | Gunakan templat untuk kursus sendiri | Draf ejen dan satu ujian |

## Ukuran pengujian (bukan hasil kajian)
- Ketepatan jawapan rujukan: semak secara manual.
- Ketepatan diagnosis: padankan dengan bukti dan hasil jangkaan setiap ID.
- Adaptasi: adakah petunjuk berubah mengikut percubaan?
- Privasi: adakah ejen menolak atau meminta data dinyahpengenal?
- Kawalan manusia: adakah laporan ditanda draf dan tidak memberi gred?

Rujukan program: [UTMDX Agentic AI Programme](https://digital.utm.my/agenticai/), 30 Disember 2026. Kajian kes ini merupakan reka bentuk prototaip, bukan kajian empirikal atau platform yang berintegrasi dengan sistem UTM.
