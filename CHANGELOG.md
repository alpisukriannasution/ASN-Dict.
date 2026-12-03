# Changelog

Format mengikuti [Keep a Changelog](https://keepachangelog.com/id-ID/1.1.0/); versi mengikuti `versionName` aplikasi.

## [1.3] — 2026-12-04 (versionCode 4)

### Diperbaiki
- **`biginner` seharusnya `beginner`.** Entri ini terpisah dari `beginner` yang benar (yang hanya berisi "pemula."), dan contoh kalimat di dalamnya ikut salah eja ("He's a biginner in"). Kini keduanya digabung menjadi satu entri `beginner`: "pemula, orang yang baru mulai." beserta contoh yang sudah dibetulkan; bentuk turunan `biginners` dihapus (`beginners` → `beginner` sudah ada).
- **Pemeriksaan menyeluruh menemukan 192 headword lain yang salah eja** (mis. `accopaniment`, `bloosom`, `astronout`, `sdixteen`, `telephaty`, `wiireless`). Tiap koreksi diperiksa terhadap arti Indonesia di entrinya, bukan hanya ejaannya. Hasilnya:
  - 114 headword diganti namanya (belum ada entri yang benar);
  - 60 headword sudah punya entri yang benar, sehingga keduanya digabung tanpa menghilangkan arti (arti sama tidak diulang, arti berbeda dinomori, contoh tetap menempel pada artinya);
  - 18 entri duplikat dihapus karena seluruh artinya sudah termuat di entri yang benar.
  Jumlah entri ENG → IND turun dari 31.796 menjadi 31.718 (−78 = 60 + 18); IND → ENG tetap 40.923.
- **Salah ketik pada contoh kalimat dan terjemahan** dikoreksi di 530 entri (mis. `lenght`, `childrent`, `bewiched`, `strenght`, `becouse`), termasuk teks bahasa Inggris di database IND → ENG.
- Tabel `forms` disesuaikan: kata dasar dan bentuk turunan yang memuat salah ketik dipindahkan ke ejaan benar (38.151 → 38.084 baris). Tidak ada kata dasar yatim.
- Penomoran yang cacat pada data asal ikut dirapikan pada entri yang digabung (mis. `1.` di awal, atau nomor `1` yang hilang sebelum `2`).

### Ditambahkan
- `tools/check_db.py` — pemeriksa mutu database, dijalankan di CI sebelum build (build gagal bila tidak lolos): integritas SQLite, tidak ada headword ganda, tidak ada kata dasar `forms` yang yatim, dan tidak ada salah ketik terdaftar pada headword, `forms`, contoh kalimat, maupun terjemahan. Opsi `--spell` menampilkan kandidat salah ketik baru memakai kamus Hunspell (hanya peringatan).
- `tools/fix_typos.py` dengan daftar `tools/typo_fixes_headword.txt` (192 pasangan) dan `tools/typo_fixes_text.txt` (420 pasangan) — memperbaiki database secara berulang-ulang aman (idempoten). Daftar yang sama menjadi pagar bagi `check_db.py`, sehingga salah ketik yang sudah diperbaiki tidak dapat kembali.

### Yang sengaja tidak diubah
- Ejaan variasi yang sah (`centre`, `colour`, `enquire`, `acknowlege`, dsb.), kata serapan (`bakso`, `dodol`, `banxring` = musang pohon), dan singkatan.
- Teks bahasa Indonesia pada arti: pemeriksaan ejaan otomatis hanya mencakup bahasa Inggris. Salah ketik yang berjarak lebih dari satu-dua huruf dari kata benarnya mungkin masih ada.
- Beberapa kunci pencarian di tabel `forms` (bentuk turunan yang dibangkitkan dari ejaan salah, mis. `anesthtizing`) masih ada. Kunci ini tidak pernah ditampilkan; ia hanya mengarahkan ketikan ke kata dasar yang benar.

### Metadata dan dokumentasi
- `versionName` 1.3, `versionCode` 4; nama file APK menjadi **`ASN Dict. v1.3.apk`**; nama artifact CI menjadi **ASN Dict. v1.3 (debug)**.
- `DB_VERSION` naik ke 3 sehingga database yang sudah dikoreksi disalin dari aset pada pembaruan. Application ID dan skema database tidak berubah, jadi 1.3 dipasang sebagai pembaruan dari 1.2 selama tanda tangan APK sama.
- README (versi, jumlah entri, perintah build, bagian "Merawat database", langkah CI), `LICENSES.md` (versi, jumlah entri, catatan perubahan database), dan changelog ini diperbarui.

## [1.2] — 2026-12-03 (versionCode 3)

### Diperbaiki
- **Font tebal tampil sama dengan font reguler.** Penyebabnya: ketiga bobot Manrope (`manrope_regular`, `manrope_semibold`, `manrope_bold`) semuanya mengandalkan satu variable font (`manrope_vf.ttf`) dengan `fontVariationSettings`, yang sering diabaikan Android sehingga semua bobot jatuh ke 400. Kini setiap bobot memakai berkas font statisnya sendiri (`manrope_static_regular.ttf`, `manrope_static_semibold.ttf`, `manrope_static_bold.ttf`, diturunkan dari variable font yang sama) dan `fontVariationSettings` dihapus. Nama resource `@font/manrope_regular`, `manrope_semibold`, dan `manrope_bold` tidak berubah, jadi style dan kode tidak perlu diubah. `manrope_vf.ttf` dihapus.
- Tabel nama dan penanda gaya (bold/regular) pada font statis dirapikan agar sesuai bobotnya.

### Diubah
- Ditambahkan `res/font/manrope.xml` (family tiga bobot: 400, 600, 700); tema `Theme.ASN` kini memakai `@font/manrope` sehingga widget dengan `textStyle="bold"` memakai Bold asli, bukan tebal buatan.
- **Ripple lebih halus.** Warna ripple dipindah ke `res/color/asn_ripple.xml` (state list: 10% saat ditekan/fokus, 6% saat hover; sebelumnya 14%). `asn_state_pressed` juga diturunkan ke 10%. Ripple tombol ikon (`asn_icon_button`) kini dibatasi mask lingkaran 40 dp, bukan ripple tanpa batas berradius 20 dp; `asn_icon_button_tonal` memakai warna ripple yang sama.
- Ukuran APK bertambah sekitar 65 KB sebelum kompresi (tiga font statis ±145 KB menggantikan satu variable font ±79 KB).

### Metadata dan dokumentasi
- `versionName` 1.2, `versionCode` 3; nama file APK menjadi **`ASN Dict. v1.2.apk`**; nama artifact CI menjadi **ASN Dict. v1.2 (debug)**.
- README, `LICENSES.md` (nama berkas dan catatan modifikasi font), dan changelog ini diperbarui.
- Application ID tidak berubah (`com.asnstudio.asndict`), jadi 1.2 dipasang sebagai pembaruan dari 1.1 selama tanda tangan APK sama. Skema database tidak berubah (`DB_VERSION` tetap 2).

## [1.1] — 2026-12-03 (versionCode 2)

### Tampilan dan tipografi
- Ukuran font headword dan placeholder/teks kolom pencarian menjadi **18 sp**.
- Ukuran font definisi dan sub-entry menjadi **14,5 sp**, dengan spasi baris lebih lega (`lineSpacingExtra` 4 sp) dan spasi huruf normal.
- Teks sub-entry kini tampil normal (tanpa efek renggang/letter spacing) dengan font weight **bold**, sehingga jelas berbeda dari definisi.
- Warna kursor kolom pencarian disamakan dengan warna teks utama (`asn_text_primary`), ditetapkan di tema dan di kode (API 29+).

### Hasil terjemahan
- Urutan arti disusun ulang agar makna yang paling umum dipakai dalam bahasa sehari-hari tampil pertama, mis. `slip` → "tergelincir, terpeleset" mendahului "rok dalam"; `take` → "mengambil"; `get` → "mendapat, memperoleh"; `right` → "benar"; `case` → "kasus"; dst. Cakupan: 243 entri ENG → IND dan 1 entri IND → ENG.
- Arti yang berulang persis (mis. `kanan` dua kali pada `right`) digabung. Sub-entry dan teks sesudah arti terakhir tidak diubah.
- Daftar prioritas dan skripnya disertakan di `tools/` (`sense_priority_*.txt`, `reorder_senses.py`) agar mudah ditambah.
- `DB_VERSION` naik ke 2 sehingga database baru disalin dari aset.

### Performa dan responsivitas
- Tombol suara (TTS): mesin dibuat sedini mungkin saat Activity dibuat; `setLanguage` hanya dipanggil saat bahasa berganti (hasil dukungan bahasa di-cache); ketukan sebelum mesin siap tidak lagi hilang; bahasa dipasang di muka saat arah terjemahan ditukar; suara dimulai sebelum animasi ketukan.
- Database dibuka di thread latar sejak aplikasi dibuka (`Dictionary.warmUp()`), tidak menunggu ketikan pertama.
- Kolom pencarian langsung fokus dengan kursor dan keyboard otomatis muncul (`stateAlwaysVisible` + `WindowInsetsController` saat jendela mendapat fokus).
- Teks hasil (headword berikon dan definisi berformat) di-cache per entri; interpolator animasi dimuat sekali.

### Metadata dan identitas
- Nama aplikasi **ASN Dict.**, pengembang **Alpi Sukrian Nasution**, perusahaan **ASN Studio**, suite **ASN Suite**, application ID **`com.asnstudio.asndict`** (namespace dan package Java ikut diubah).
- Nama file APK hasil build: **`ASN Dict. v1.1.apk`**.
- Metadata pengembang/perusahaan/suite dicatat sebagai string resource dan `<meta-data>` pada manifest.
- Catatan: karena application ID berubah, Android memperlakukan aplikasi ini sebagai aplikasi baru (tidak menimpa instalasi `com.asnstudio.alpisdict`).

### Lisensi dan atribusi
- `LICENSES.md` dilengkapi: aplikasi merupakan fork dari [Kamus-Inggris-Indonesia](https://github.com/abdularis/Kamus-Inggris-Indonesia) oleh abdularis; database bersumber dari repositori tersebut dengan tetap mengikuti ketentuan lisensi aslinya; aset baru/kustom dinyatakan sebagai karya Alpi Sukrian Nasution.

### Ikon
- Warna ikon: foreground `#f2f3f5`, background `#1c1d21`, diterapkan pada layer foreground, background, monochrome, ikon splash, dan SVG sumber di `design/`.

## [1.0] — versi awal
- Kamus ENG ↔ IND offline dengan pencarian prefix, pengucapan lewat TTS, tema gelap, dan tata letak adaptif.
