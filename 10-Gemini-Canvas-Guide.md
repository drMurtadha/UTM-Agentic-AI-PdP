# Gemini Canvas
**Aktiviti tambahan: simulasi interaktif two's complement 8-bit**

Ini demonstrasi alat visual no-code yang dibina dengan bantuan AI, bukan ejen tutor autonomi dan bukan integrasi LMS.

> ℹ️ Tidak perlu mendaftar atau log masuk GitHub; baca sahaja. Butang salin tersedia di [laman bengkel](https://drmurtadha.github.io/UTM-Agentic-AI-PdP/#latihan).

## Bina
1. Buka [Gemini](https://gemini.google.com/) dengan akaun yang layak.
2. Buka Canvas dalam chat baharu melalui menu Tools atau Add files, mengikut UI akaun.
3. Tekan **Salin prompt Canvas** di [Pusat Prompt](https://drmurtadha.github.io/UTM-Agentic-AI-PdP/#prompt), atau salin prompt berikut. Lampirkan [09-NotebookLM-Knowledge.md](09-NotebookLM-Knowledge.md) sebagai nota jika disokong.

### Prompt untuk disalin
> Bina aplikasi simulasi pembelajaran interaktif responsif, satu halaman, untuk topik two's complement signed 8-bit. Gunakan HTML/CSS/JavaScript tanpa backend, API key, library pihak ketiga atau storan data. Sediakan:
>
> 1. Penukar nombor signed −128 hingga +127 kepada pola 8 bit, tunjuk langkah yang sesuai untuk nilai negatif. Untuk −128, jelaskan magnitud unsigned 128 dan +128 signed tidak sah. Bagi input di luar julat, papar ralat, jangan wrap secara senyap.
> 2. Penambah dua operand signed 8-bit. Paparkan pola setiap operand, hasil 8 bit, jumlah integer matematik sebenar, tafsiran hasil signed, carry-out (bit kesembilan) dan signed overflow secara berasingan.
> 3. Gunakan peraturan nilai unsigned u = ((n % 256) + 256) % 256; jumlah unsigned t = uA + uB; hasil 8 bit r = t % 256; carry-out = t >= 256; signed result = r >= 128 ? r-256 : r; signed overflow jika jumlah signed sebenar di luar [-128,127]. Semak dengan peraturan tanda.
> 4. Sediakan latihan bebas; minta pelajar meramalkan carry-out dan signed overflow sebelum mendedahkan keputusan. Gunakan nombor baharu yang tidak sama dengan soalan penilaian. Maklum balas menerangkan konsep dan tidak memberi gred rasmi.
> 5. Label bit dan keputusan dengan jelas; susun atur mesra mobil, ada butang reset, dan input integer sahaja.
> 6. Jangan minta, hantar atau simpan data peribadi. Sediakan ujian yang mengesahkan semua kes sempadan dan ralat input.

4. Semak preview dan pembetulan kod berdasarkan ujian di bawah. Jangan terus berkongsi aplikasi yang belum diuji.

## Uji
| Operand A | Operand B | Hasil 8 bit | Carry-out | Signed overflow |
| ---: | ---: | --- | ---: | --- |
| 100 | 50 | 10010110 | 0 | Ya |
| −2 | 3 | 00000001 | 1 | Tidak |
| 127 | 1 | 10000000 | 0 | Ya |
| −128 | −1 | 01111111 | 1 | Ya |
| −128 | 127 | 11111111 | 0 | Tidak |
| 0 | 0 | 00000000 | 0 | Tidak |
| 128 | 0 | Tolak input | — | — |

Semak bahawa 1.5, teks bukan nombor atau nilai di bawah −128 ditolak. Uji di telefon dan komputer. Minta peserta menerangkan dua contoh dengan carry-out dan overflow berbeza. Dokumentasikan setiap kegagalan dan baiki prompt atau kod.

## Guna
Gunakan perkongsian atau export Canvas jika tersedia dan diizinkan akaun. Semak pautan sebagai penerima, pastikan tiada kod yang menghantar input ke perkhidmatan luar. Jika perkongsian tiada, demonstrasikan preview pada komputer pengajar. Aplikasi latihan bukan alat gred rasmi. Jangan memasukkan data sebenar.

## Rujukan
- [UTMDX: Sesi P&P](https://digital.utm.my/agenticai/membina-ejen-bantuan-pengajaran-pembelajaran/)
- [Google: Canvas](https://support.google.com/gemini/answer/16047321)

Panduan dan prompt sahaja; aplikasi Canvas perlu dijana, diuji dan diterbitkan (jika sesuai) oleh peserta.
