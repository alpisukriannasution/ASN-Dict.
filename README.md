# ASN Dict.

Kamus Inggris–Indonesia dan Indonesia–Inggris luring untuk Android. Bagian dari **ASN Suite**.

Saya mengembangkan ASN Dict. sebagai *custom build* dari [Kamus-Inggris-Indonesia](https://github.com/abdularis/Kamus-Inggris-Indonesia) oleh abdularis. Rincian atribusi ada di [LICENSES.md](LICENSES.md).

| | |
|---|---|
| Versi | 1.3 (versionCode 4) |
| Pengembang | Alpi Sukrian Nasution, ASN Studio |
| Application ID | `com.asnstudio.asndict` |
| Android | minimum 8.0 (API 26); compileSdk dan targetSdk 34 |
| Berkas APK | `ASN Dict. v1.3.apk` |

## Deskripsi

Kamus dua arah yang berjalan sepenuhnya di perangkat, tanpa izin dan tanpa koneksi internet. Hasil muncul seketika saat mengetik, dan setiap kata dapat diucapkan lewat mesin text-to-speech perangkat. Antarmuka berbahasa Indonesia dengan tema gelap.

## Fitur

- Pencarian dua arah (ENG ↔ IND) dengan tombol tukar bahasa; pencarian awalan saat mengetik, mendukung beberapa kata.
- Urutan hasil: cocok persis, berawalan sama, lalu lainnya; yang lebih pendek lebih dulu. Maksimum 30 hasil; 200 pencarian terakhir di-cache di memori.
- Bentuk turunan: bentuk kata yang dipetakan ke kata dasar juga menampilkan entri kata dasarnya (khusus ENG → IND).
- Pengucapan dengan mengetuk kata (Inggris AS atau Indonesia); mesin TTS disiapkan sejak aplikasi dibuka.
- Kolom pencarian langsung aktif dengan keyboard saat aplikasi dibuka.
- Sub-entry tebal, headword dan kolom pencarian 18 sp, definisi 14,5 sp; tiga font statis Manrope (400, 600, 700) agar bobot tampil benar di semua perangkat.
- Tata letak adaptif ponsel dan tablet (sw600dp, sw840dp).

## Arsitektur

Satu activity, Java, tanpa framework tambahan.

```
DictionaryActivity ──► Dictionary (singleton) ──► DbHelper ──► data.db (SQLite FTS3)
        │                     └─ SearchHelper (query dan urutan)
        └─► WordAdapter ◄── SearchResultListener
              ├─ ResultFormatter / CustomTypefaceSpan   teks tebal
              └─ SpeakerIconSpan                        ikon speaker
Speaker ──► TextToSpeech
```

- **`ui`**: `DictionaryActivity`, `WordAdapter`.
- **`data`**: `Dictionary` menjalankan pencarian pada satu thread latar dan membuang hasil basi dengan penghitung urutan. `SearchHelper` menyusun query FTS dan pengurutan. `DbHelper` menyalin database dari aset saat pertama kali dibuka; `Dictionary.warmUp()` membukanya di latar sejak aplikasi dibuka.
- **`util`**: `Speaker`, `ResultFormatter`, `CustomTypefaceSpan`, `SpeakerIconSpan`.

### Format database

Aplikasi membaca `assets/databases/data.db.gz` (SQLite dikompres gzip) dengan skema berikut:

- Tabel virtual FTS3 `data_en_id` dan `data_id_en`, masing-masing berkolom `word` dan `trans`.
- Tabel `forms` (`form`, `base`) yang memetakan bentuk turunan ke kata dasar.

## Teknologi

| Komponen | Versi |
|---|---|
| Java (source/target) | 8 |
| Android Gradle Plugin | 8.2.2 |
| Gradle (wrapper) | 8.5 |
| JDK untuk build | 17 |
| `androidx.appcompat:appcompat` | 1.6.1 |
| `com.readystatesoftware.sqliteasset:sqliteassethelper` | 2.0.1 |
| `junit:junit` (uji unit `SearchHelper`) | 4.13.2 |
| Font Manrope (statis: Regular, SemiBold, Bold) | 4.505 |

## Struktur proyek

```
.github/workflows/build.yml
app/src/main/assets/databases/  tempat data.db.gz (berkas data tidak disertakan di repositori)
app/src/main/java/com/asnstudio/asndict/{ui,data,util}
app/src/main/res/
app/src/test/                   SearchHelperTest
design/                         sumber SVG ikon peluncur (tidak ikut build)
tools/                          skrip perawatan database (tidak ikut build)
CHANGELOG.md  LICENSES.md  README.md
```

## Build

Prasyarat: JDK 17 dan Android SDK Platform 34. Tentukan lokasi SDK lewat `ANDROID_HOME` atau `local.properties`. Pengucapan memerlukan mesin text-to-speech dan data suara bahasa terkait di perangkat.

**Berkas data.** Repositori ini tidak menyertakan `data.db.gz`. Sediakan berkas itu di `app/src/main/assets/databases/` dengan skema pada bagian [Format database](#format-database); tanpanya aplikasi tidak memiliki data untuk dicari.

```bash
./gradlew clean assembleDebug     # app/build/outputs/apk/debug/ASN Dict. v1.3.apk
./gradlew testDebugUnitTest       # uji unit
python3 tools/check_db.py         # pemeriksa mutu database
```

APK ditandatangani dengan debug keystore bawaan Android; tipe `release` hanya menandatangani dengan keystore yang sama, tanpa minifikasi. Saya tidak menyimpan keystore rahasia di repositori.

Workflow CI (`Build Debug APK`) berjalan pada *push* dan pemicu manual: menjalankan `tools/check_db.py`, membangun APK dengan JDK 17, lalu mengunggah artifact **ASN Dict. v1.3 (debug)**. Keduanya memerlukan berkas data pada lokasi di atas. Saya tidak mengotomatiskan rilis atau publikasi.

### Perawatan database

- `tools/reorder_senses.py`: menyusun urutan arti dari `tools/sense_priority_*.txt`.
- `tools/fix_typos.py`: memperbaiki salah ketik dari `tools/typo_fixes_headword.txt` (headword) dan `tools/typo_fixes_text.txt` (contoh dan terjemahan); idempoten.
- `tools/check_db.py`: memeriksa integritas SQLite, headword ganda, kata dasar yatim, dan salah ketik terdaftar. Opsi `--spell` menampilkan kandidat baru (memerlukan `hunspell-en-us`).

Untuk salah ketik baru: tambahkan pasangan `salah benar` ke daftar, jalankan `fix_typos.py`, lalu `check_db.py`.

## Lisensi

- **Karya saya** (antarmuka, ikon peluncur, skrip `tools/`, dokumentasi): © 2026 Alpi Sukrian Nasution, ASN Studio. Lisensi terbuka belum saya tetapkan; seluruh hak dicadangkan.
- **Proyek asal**: Kamus-Inggris-Indonesia oleh abdularis. Hak atas bagian yang diturunkan darinya tetap pada pemilik aslinya.
- **Komponen pihak ketiga**: tunduk pada lisensinya masing-masing.

Rincian: [LICENSES.md](LICENSES.md). Riwayat perubahan: [CHANGELOG.md](CHANGELOG.md).
