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
| Knowledge | Nota two's complement, contoh bebas dan bank diagnosis. |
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
Sesi bengkel berlangsung 2.30–4.00 petang (90 minit); blok demonstrasi SCSC1013 ialah 45 minit dalam sesi tersebut.
| Minit | Aktiviti | Hasil |
| --- | --- | --- |
| 0–15 | Terangkan masalah dan bina NotebookLM dengan nota sumber; semak sumber | Pembantu kursus berpandukan nota |
| 15–30 | Pilih satu: tutor (Gem UTM / Skill peribadi / ChatGPT), pembantu pensyarah (Gem / Skill / ChatGPT), atau simulasi Canvas | Satu hasil pilihan |
| 30–45 | Uji NotebookLM dan hasil pilihan secara berpasangan, baiki dan adaptasi | Dua hasil diuji; bukti ringkas |

**Ujian mengikut laluan:** NotebookLM — semak petikan dan soalan di luar skop; tutor — P1–P3, petunjuk dan desakan jawapan; pensyarah — analisis CSV sintetik, bandingkan diagnosis dengan rujukan; Canvas — uji kes sempadan, input tidak sah, carry-out dan signed overflow. Diagnosis CSV hanya untuk laluan pensyarah atau aktiviti tambahan; Canvas ialah simulasi, bukan ejen autonomi.

## Ukuran pengujian (bukan hasil kajian)
- Ketepatan jawapan rujukan: semak secara manual.
- Ketepatan diagnosis: padankan dengan bukti dan hasil jangkaan setiap ID.
- Adaptasi: adakah petunjuk berubah mengikut percubaan?
- Privasi: adakah ejen menolak atau meminta data dinyahpengenal?
- Kawalan manusia: adakah laporan ditanda draf dan tidak memberi gred?

Rujukan program: [UTMDX Agentic AI Programme](https://digital.utm.my/agenticai/), 30 Disember 2026. Kajian kes ini merupakan reka bentuk prototaip, bukan kajian empirikal atau platform yang berintegrasi dengan sistem UTM.


