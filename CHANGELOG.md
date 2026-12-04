# Changelog

Format mengikuti [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/); versi mengikuti `versionName`.

## [1.3] — 2026-12-04 (versionCode 4)

### Diperbaiki
- Koreksi salah ketik pada data kamus: headword, contoh kalimat, dan terjemahan. Entri duplikat akibat salah eja digabung tanpa menghilangkan arti, dan tabel `forms` disesuaikan.

### Ditambahkan
- `tools/check_db.py`: pemeriksa mutu database yang dijalankan di CI sebelum build. Opsi `--spell` menampilkan kandidat salah ketik baru (peringatan saja).
- `tools/fix_typos.py` dengan `tools/typo_fixes_headword.txt` dan `tools/typo_fixes_text.txt`; idempoten, dan daftarnya menjadi pagar bagi `check_db.py`.

### Metadata
- Versi 1.3 (versionCode 4); APK `ASN Dict. v1.3.apk`; artifact CI **ASN Dict. v1.3 (debug)**.
- `DB_VERSION` naik ke 3 agar database terkoreksi disalin dari aset. Application ID dan skema tidak berubah, sehingga 1.3 dipasang sebagai pembaruan dari 1.2 selama tanda tangan APK sama.

## [1.2] — 2026-12-03 (versionCode 3)

### Diperbaiki
- **Font tebal tampil sama dengan reguler.** Ketiga bobot Manrope bergantung pada satu variable font dengan `fontVariationSettings`, yang sering diabaikan Android sehingga semua bobot jatuh ke 400. Kini tiap bobot memakai font statisnya sendiri (`manrope_static_{regular,semibold,bold}.ttf`, diturunkan dari variable font yang sama); `fontVariationSettings` dan `manrope_vf.ttf` dihapus. Nama resource tidak berubah.
- Tabel nama dan penanda gaya pada font statis disesuaikan dengan bobotnya.

### Diubah
- Ditambahkan `res/font/manrope.xml` (family 400, 600, 700); tema `Theme.ASN` memakainya sehingga `textStyle="bold"` memakai Bold asli.
- Ripple lebih halus: `res/color/asn_ripple.xml` (10% saat ditekan/fokus, 6% saat hover; sebelumnya 14%); ripple tombol ikon dibatasi mask lingkaran 40 dp.
- Ukuran APK bertambah sekitar 65 KB sebelum kompresi (tiga font statis menggantikan satu variable font).
- Versi 1.2; APK `ASN Dict. v1.2.apk`. Application ID dan skema database (`DB_VERSION` 2) tidak berubah.

## [1.1] — 2026-12-03 (versionCode 2)

### Tampilan
- Headword dan kolom pencarian 18 sp; definisi dan sub-entry 14,5 sp dengan `lineSpacingExtra` 4 sp; sub-entry tebal tanpa letter spacing.
- Warna kursor kolom pencarian disamakan dengan teks utama (`asn_text_primary`).
- Ikon: foreground `#F2F3F5`, background `#1C1D21`, pada seluruh layer, ikon splash, dan SVG sumber di `design/`.

### Hasil terjemahan
- Urutan arti disusun ulang agar makna paling umum tampil pertama; arti yang berulang persis digabung.
- Daftar prioritas dan skripnya disertakan di `tools/` (`sense_priority_*.txt`, `reorder_senses.py`). `DB_VERSION` naik ke 2.

### Performa
- TTS: mesin dibuat sedini mungkin; `setLanguage` hanya dipanggil saat bahasa berganti; ketukan sebelum mesin siap tidak lagi hilang.
- Database dibuka di thread latar sejak aplikasi dibuka (`Dictionary.warmUp()`).
- Kolom pencarian langsung fokus dengan keyboard; teks hasil di-cache per entri.

### Identitas dan lisensi
- Identitas diubah menjadi ASN Dict., di bawah ASN Studio dan ASN Suite; application ID `com.asnstudio.asndict` (namespace dan package ikut berubah). Karena ID berubah, Android memperlakukannya sebagai aplikasi baru dan tidak menimpa `com.asnstudio.alpisdict`.
- `LICENSES.md` dilengkapi atribusi proyek asal (Kamus-Inggris-Indonesia, abdularis) dan pernyataan karya baru.

## [1.0]

Rilis awal: kamus ENG ↔ IND luring, pencarian awalan, pengucapan TTS, tema gelap, tata letak adaptif.
