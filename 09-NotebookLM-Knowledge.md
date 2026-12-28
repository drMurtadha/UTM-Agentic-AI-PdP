# Nota Sumber SCSC1013 · Two's Complement 8-bit
Bahan demonstrasi pembelajaran, bukan skema jawapan peperiksaan.

## A. Prinsip
**A1. Julat:** Integer signed 8-bit mempunyai julat −128 hingga +127.
**A2. Pengekodan negatif:** Untuk −n dengan magnitud 1 hingga 128, tulis n sebagai 8 bit unsigned, songsangkan setiap bit, tambah 1, dan kekalkan lapan bit terendah. +128 tidak boleh diwakili sebagai signed 8-bit.
**A3. Carry-out:** Carry-out daripada MSB ialah bit kesembilan penambahan. Simpan secara berasingan; ia tidak menentukan signed overflow.
**A4. Signed overflow:** Bagi penambahan signed, operand sama tanda yang menghasilkan tanda hasil berbeza menyebabkan overflow. Operand berlainan tanda tidak menyebabkan signed overflow.
**A5. Tafsiran signed:** Jika MSB 0, nilai seperti unsigned. Jika MSB 1, nilai ialah unsigned − 256. Pemberat MSB ialah −128, bukan tanda bebas.
**A6. Semakan:** Tambah nilai perpuluhan signed operand. Hasil di luar julat A1 menyebabkan signed overflow. Hasil binari yang disimpan ialah 8 bit terendah.

## C. Contoh bebas untuk pembelajaran
**C1.** −12: 00001100 → 11110011 → 11110100.
**C2.** 01100100 (+100) + 00110010 (+50) = 10010110; carry-out 0 tetapi signed overflow berlaku.
**C3.** 11111110 (−2) + 00000011 (+3) = 00000001; carry-out 1 tetapi tiada signed overflow.
**C4.** 11110000 mempunyai nilai unsigned 240; signed 240 − 256 = −16.
**C5.** 10000000 = −128, 01111111 = +127.

## Salah faham lazim
- MSB ditafsir sebagai tanda bebas (sign-magnitude).
- Berhenti selepas one's complement, tanpa +1.
- Carry-out digunakan sebagai satu-satunya syarat signed overflow.
- Pola signed dibaca sebagai unsigned.

## Aktiviti belajar
1. Pilih nilai negatif dalam julat dan tunjuk pengekodan dalam 8 bit.
2. Pilih pola 8 bit dan bandingkan tafsiran signed serta unsigned.
3. Bandingkan dua penambahan yang menghasilkan carry-out dan signed overflow berbeza.
4. Terangkan alasan pada setiap langkah; semak dengan julat dan kaedah alternatif.
