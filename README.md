# ASN Dict.

Kamus Inggris–Indonesia dan Indonesia–Inggris offline untuk Android. Fork dari [Kamus-Inggris-Indonesia](https://github.com/abdularis/Kamus-Inggris-Indonesia) oleh abdularis.

| | |
|---|---|
| **Pengembang** | Alpi Sukrian Nasution |
| **Perusahaan** | ASN Studio |
| **Rangkaian aplikasi** | ASN Suite |
| **Versi** | 1.3 (versionCode 4) — lihat [CHANGELOG.md](CHANGELOG.md) |
| **Application ID** | `com.asnstudio.asndict` |
| **Nama file APK** | `ASN Dict. v1.3.apk` |

## Deskripsi

ASN Dict. adalah aplikasi kamus dua arah yang berjalan sepenuhnya di perangkat, tanpa izin (permission) dan tanpa koneksi internet. Pengguna mengetik kata, hasil muncul seketika saat mengetik, dan setiap kata dapat diucapkan lewat mesin text-to-speech bawaan perangkat. Seluruh antarmuka berbahasa Indonesia dan menggunakan tema gelap.

## Fitur

- Pencarian dua arah (ENG → IND dan IND → ENG) dengan tombol tukar bahasa.
- Pencarian berbasis awalan (prefix) saat mengetik, mendukung beberapa kata sekaligus.
- Pengurutan hasil: kecocokan persis, lalu berawalan sama, lalu lainnya; yang lebih pendek lebih dulu.
- Pencarian bentuk turunan: kata seperti *running* menampilkan juga entri dasar *run* (khusus ENG → IND).
- Hasil dibatasi 30 entri; 200 pencarian terakhir disimpan dalam cache memori.
- Pengucapan kata dengan mengetuk kata (bahasa Inggris AS atau Indonesia), memakai mesin TTS perangkat; mesin disiapkan sejak aplikasi dibuka sehingga respons cepat.
- Kolom pencarian langsung aktif dengan kursor dan keyboard saat aplikasi dibuka.
- Urutan arti mengutamakan makna yang paling umum (mis. `slip` → "tergelincir, terpeleset" lebih dulu daripada "rok dalam"); daftar prioritas dapat ditambah di `tools/`.
- Sub-entry ditebalkan (bold) tanpa efek renggang agar berbeda jelas dari definisi. Tipografi: headword dan kolom pencarian 18 sp, definisi dan sub-entry 14,5 sp. Bobot font (Regular 400, SemiBold 600, Bold 700) memakai tiga berkas font statis Manrope sehingga tebal tampil benar di semua perangkat.
- Umpan balik sentuh (ripple) yang lembut pada tombol ikon: opasitas rendah dan terpotong rapi di lingkaran tombol.
- Mutu data dijaga skrip `tools/check_db.py` (dijalankan juga di CI): tidak ada headword ganda, tidak ada kata dasar yatim, dan tidak ada salah ketik yang sudah terdaftar di `tools/typo_fixes_*.txt` pada headword, contoh, maupun terjemahan.
- Pesan status: sedang menyiapkan kamus, kata tidak ditemukan, dan kegagalan membuka database.
- Tata letak adaptif untuk ponsel dan tablet (margin layar mengikuti lebar: sw600dp dan sw840dp).

Isi database (bersumber dari repositori Kamus-Inggris-Indonesia, lihat bagian Hak cipta dan [LICENSES.md](LICENSES.md)): 31.718 entri ENG → IND, 40.923 entri IND → ENG, dan 38.084 pemetaan bentuk kata ke kata dasar.

## Arsitektur

Aplikasi satu layar (single-activity) tanpa framework tambahan, ditulis dalam Java.

```
DictionaryActivity ──► Dictionary (singleton) ──► DbHelper ──► data.db (SQLite FTS3)
        │                    │ SearchHelper (query & urutan)
        ▼                    ▼
   WordAdapter ◄──── SearchResultListener
        │
        ├─ ResultFormatter / CustomTypefaceSpan   (penebalan teks)
        └─ SpeakerIconSpan                        (ikon speaker)
Speaker ──► TextToSpeech
```

- **`ui`** — `DictionaryActivity` (layar utama) dan `WordAdapter` (daftar hasil).
- **`data`** — `Dictionary` menjalankan pencarian pada satu thread latar dan mengirim hasil ke thread utama. Hasil basi dibuang dengan penghitung urutan. `SearchHelper` menyusun query FTS dan pengurutan. `DbHelper` menyalin database dari aset saat pertama kali dibuka; `Dictionary.warmUp()` membukanya di latar sejak aplikasi dibuka.
- **`util`** — `Speaker` (TTS), `ResultFormatter` dan `CustomTypefaceSpan` (teks tebal), `SpeakerIconSpan` (ikon sebaris).

Database dikemas sebagai `assets/databases/data.db.gz`. Tabel `data_en_id` dan `data_id_en` adalah tabel virtual FTS3 (`word`, `trans`); tabel `forms` (`form`, `base`) memetakan bentuk turunan ke kata dasar.

## Teknologi

| Komponen | Versi |
|---|---|
| Bahasa | Java 8 (source/target) |
| Android Gradle Plugin | 8.2.2 |
| Gradle | 8.5 (wrapper) |
| compileSdk / targetSdk | 34 |
| minSdk | 26 (Android 8.0) |
| JDK untuk build | 17 |
| Database | SQLite FTS3 bawaan Android |
| Font | Manrope Regular, SemiBold, dan Bold (font statis) |

## Dependency

| Dependency | Versi | Kegunaan |
|---|---|---|
| `androidx.appcompat:appcompat` | 1.6.1 | `AppCompatActivity`, `Toolbar`, tema |
| `com.readystatesoftware.sqliteasset:sqliteassethelper` | 2.0.1 | Menyalin dan membuka database dari aset |
| `junit:junit` (test) | 4.13.2 | Uji unit `SearchHelper` |

Informasi lisensi lengkap ada di [LICENSES.md](LICENSES.md).

## Struktur proyek

```
.
├── .github/workflows/build.yml         Workflow build APK debug
├── app/
│   ├── build.gradle
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── assets/databases/data.db.gz
│       │   ├── java/com/asnstudio/asndict/{ui,data,util}
│       │   └── res/{layout,drawable,values,font,color,animator,interpolator,mipmap-anydpi-v26}
│       └── test/java/com/asnstudio/asndict/data/SearchHelperTest.java
├── design/                              Sumber SVG ikon peluncur (tidak ikut build)
├── tools/                               Skrip dan data perawatan database: urutan arti, koreksi salah ketik, pemeriksa mutu (tidak ikut build)
├── gradle/wrapper/
├── build.gradle  settings.gradle  gradle.properties
├── gradlew  gradlew.bat
├── LICENSES.md  CHANGELOG.md
└── README.md
```

## Persyaratan sistem

- **Perangkat:** Android 8.0 (API 26) atau lebih baru. Untuk pengucapan, perangkat memerlukan mesin text-to-speech terpasang beserta data suara bahasa yang dipakai.
- **Build:** JDK 17, Android SDK Platform 34 dan Build-Tools yang sesuai, serta koneksi internet saat pertama kali mengunduh dependency.

## Konfigurasi dan build

1. Kloning repositori dan arahkan `ANDROID_HOME` (atau `local.properties` berisi `sdk.dir=...`) ke Android SDK.
2. Build APK debug:

   ```bash
   ./gradlew clean assembleDebug
   ```

   Hasil: `app/build/outputs/apk/debug/ASN Dict. v1.3.apk`, ditandatangani dengan debug keystore bawaan Android (`~/.android/debug.keystore`, dibuat otomatis oleh Gradle).
3. Jalankan uji unit:

   ```bash
   ./gradlew testDebugUnitTest
   ```

4. Periksa mutu database (opsional di lokal, wajib lolos di CI):

   ```bash
   python3 tools/check_db.py          # pemeriksaan wajib
   python3 tools/check_db.py --spell  # plus kandidat salah ketik baru (butuh hunspell-en-us)
   ```

5. Pasang ke perangkat:

   ```bash
   adb install -r "app/build/outputs/apk/debug/ASN Dict. v1.3.apk"
   ```

Tipe build `release` hanya menandatangani dengan debug keystore tanpa minifikasi; tidak ada konfigurasi keystore rahasia di repositori.

### Merawat database

- `tools/reorder_senses.py` menyusun urutan arti dari `tools/sense_priority_*.txt`.
- `tools/fix_typos.py` memperbaiki salah ketik berdasarkan `tools/typo_fixes_headword.txt` (headword) dan `tools/typo_fixes_text.txt` (contoh kalimat dan terjemahan IND → ENG). Bila entri benar sudah ada, kedua entri digabung tanpa menghilangkan arti. Skrip idempoten.
- `tools/check_db.py` memeriksa mutu data (lihat Fitur). Menemukan salah ketik baru: tambahkan pasangan `salah benar` ke berkas daftar, jalankan `fix_typos.py`, lalu `check_db.py`; daftar itu sekaligus menjadi pagar agar salah ketik yang sama tidak kembali.

### GitHub Actions

Workflow `Build Debug APK` berjalan pada setiap push dan dapat dijalankan manual (`workflow_dispatch`). Ia lebih dulu menjalankan `python3 tools/check_db.py` (build gagal bila database tidak lolos pemeriksaan mutu), lalu `./gradlew clean assembleDebug` dengan JDK 17 lalu mengunggah APK sebagai artifact **ASN Dict. v1.3 (debug)**. Tidak ada release, tag Git, deployment, maupun publikasi otomatis.

## Hak cipta

ASN Dict. adalah **fork** dari [Kamus-Inggris-Indonesia](https://github.com/abdularis/Kamus-Inggris-Indonesia) oleh **abdularis**.

- **Database kamus** (`app/src/main/assets/databases/data.db.gz`) bersumber dari repositori tersebut dan tetap tunduk pada ketentuan lisensi aslinya. Urutan arti pada sebagian entri disesuaikan di versi 1.1, dan salah ketik serta entri duplikat dikoreksi di versi 1.3; ini tidak mengubah status hak cipta data asal.
- **Aset baru dan aset yang dikustomisasi atau ditambahkan secara mandiri** (antarmuka, ikon aplikasi, skrip `tools/`, dokumentasi) © 2026 **Alpi Sukrian Nasution**, ASN Studio (ASN Suite).
- Komponen pihak ketiga tunduk pada lisensinya masing-masing.

Rincian, termasuk hal yang belum dapat diverifikasi (teks lisensi repositori asal), ada di [LICENSES.md](LICENSES.md).
