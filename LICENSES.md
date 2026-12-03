# Lisensi dan Atribusi

ASN Dict. (Alpi Sukrian Nasution, ASN Studio, ASN Suite) versi 1.3 adalah hasil **fork** dari repositori
[Kamus-Inggris-Indonesia](https://github.com/abdularis/Kamus-Inggris-Indonesia) oleh **abdularis**.
Dokumen ini memuat atribusi karya asal, atribusi karya baru, serta pemilik hak cipta, versi, lisensi, dan
kewajiban atribusi komponen pihak ketiga.

## 0. Asal-usul proyek dan pembagian atribusi

| Bagian | Sumber | Atribusi |
|---|---|---|
| Kerangka aplikasi, logika pencarian, dan **database kamus** (`app/src/main/assets/databases/data.db.gz`) | Repositori [abdularis/Kamus-Inggris-Indonesia](https://github.com/abdularis/Kamus-Inggris-Indonesia) | © abdularis, tunduk pada ketentuan lisensi repositori asal (lihat 0.1) |
| Perubahan pada database di versi 1.1 (urutan arti) dan 1.3 (koreksi salah ketik, penggabungan entri duplikat; lihat `CHANGELOG.md` dan `tools/`) | Turunan dari database di atas | Tidak mengubah status hak cipta data asal; tetap tunduk pada ketentuan lisensi repositori asal |
| Antarmuka (tema gelap, tipografi, tata letak), ikon aplikasi (`ic_launcher_*`, `design/`), optimasi performa, skrip `tools/`, dokumentasi, dan seluruh aset yang dibuat, dikustomisasi, atau ditambahkan secara mandiri | Karya baru | © 2026 **Alpi Sukrian Nasution** (ASN Studio, ASN Suite) |

### 0.1 Lisensi dan atribusi database

- Database kamus (31.718 entri ENG → IND, 40.923 entri IND → ENG, dan 38.084 pemetaan bentuk kata) **berasal dari repositori
  [Kamus-Inggris-Indonesia](https://github.com/abdularis/Kamus-Inggris-Indonesia) oleh abdularis**. Hak atas isi data tetap pada
  pemilik aslinya.
- Penggunaan, penyalinan, dan distribusi database ini **harus mengikuti ketentuan lisensi yang berlaku pada repositori asal**.
  Berkas lisensi repositori asal tidak ikut tersalin di repositori ini dan **tidak dapat diverifikasi dari lingkungan tempat
  dokumen ini disusun**, sehingga teks lisensi asal sengaja tidak dikutip atau dikarang di sini. Sebelum mendistribusikan APK atau
  repositori ini, periksa berkas `LICENSE`/README di repositori asal dan penuhi syaratnya (mis. menyertakan teks lisensi dan
  pemberitahuan hak cipta bila diwajibkan), lalu salin teksnya ke bagian ini.
- Repositori asal sendiri tidak mencantumkan sumber primer data kamus; bila pemilik asli data tersebut diketahui, atribusinya
  perlu ditambahkan.
- Kode sumber dan aset karya baru milik Alpi Sukrian Nasution (tabel 0) tidak otomatis melepas ketentuan lisensi repositori asal
  atas bagian yang diturunkan darinya.

## 1. Komponen pihak ketiga
### 1.1 Komponen yang ikut terpasang di APK

| Komponen | Versi | Pemilik hak cipta | Lisensi |
|---|---|---|---|
| AndroidX AppCompat (`androidx.appcompat:appcompat`) | 1.6.1 | The Android Open Source Project | Apache 2.0 |
| Pustaka AndroidX transitif dari AppCompat (annotation, core, fragment, lifecycle, savedstate, dan sejenisnya) | mengikuti POM AppCompat 1.6.1 | The Android Open Source Project | Apache 2.0 |
| SQLiteAssetHelper (`com.readystatesoftware.sqliteasset:sqliteassethelper`) | 2.0.1 | readyState Software Ltd dan The Android Open Source Project | Apache 2.0 |
| Font Manrope (`res/font/manrope_static_regular.ttf`, `manrope_static_semibold.ttf`, `manrope_static_bold.ttf`) | 4.505 | The Manrope Project Authors (https://github.com/googlefonts/manrope) | SIL Open Font License 1.1 |
| Ikon vektor `asn_ic_search`, `asn_ic_close`, `asn_ic_swap_horiz`, `asn_ic_volume_up` | tidak tercatat | Lihat catatan 2.2 | Apache 2.0 (lihat catatan 2.2) |

Kewajiban:

- **Apache 2.0:** menyertakan salinan lisensi (bagian 3.1) dan mempertahankan pemberitahuan hak cipta. Komponen di atas tidak diketahui membawa berkas NOTICE; periksa kembali bila versi dependency diubah.
- **OFL 1.1:** font boleh dibundel dan digunakan bersama perangkat lunak. Pemberitahuan hak cipta di atas dan teks lisensi (bagian 3.2) wajib menyertai setiap salinan font. Font tidak boleh dijual sendiri. Berkas font di proyek ini telah dimodifikasi: sejak versi 1.2 berupa tiga font statis (Regular 400, SemiBold 600, Bold 700) yang diturunkan dari variable font Manrope 4.505 (sumbu bobot sebelumnya sudah dibatasi 400–700) dengan alat fontTools, lalu tabel nama dan penanda gayanya disesuaikan; variable font `manrope_vf.ttf` tidak lagi dibundel. Nama font Manrope dipertahankan karena Manrope tidak mendeklarasikan Reserved Font Name pada pemberitahuan hak ciptanya.

### 1.2 Komponen yang ada di repositori tetapi bukan bagian APK

| Komponen | Versi | Pemilik hak cipta | Lisensi | Catatan |
|---|---|---|---|---|
| Gradle Wrapper (`gradle/wrapper/gradle-wrapper.jar`, `gradlew`, `gradlew.bat`) | 8.5 | Gradle Inc. | Apache 2.0 | Ikut dalam repositori; pertahankan pemberitahuan dan lisensi |
| Android Gradle Plugin | 8.2.2 | Google LLC | Apache 2.0 | Alat build, tidak didistribusikan |
| JUnit | 4.13.2 | JUnit contributors | Eclipse Public License 1.0 | Hanya untuk uji unit, tidak didistribusikan |
| Hamcrest Core (transitif JUnit) | 1.3 | Hamcrest contributors | BSD 3-Clause | Hanya untuk uji unit, tidak didistribusikan |
| `actions/checkout`, `actions/setup-java`, `actions/upload-artifact` | v4 | GitHub, Inc. | MIT | Dijalankan di CI, tidak didistribusikan |

## 2. Catatan dan hal yang belum dapat diverifikasi

1. **Pohon dependency transitif.** Daftar transitif di bagian 1 disusun dari pengetahuan tentang AppCompat 1.6.1, bukan dari hasil resolusi Gradle, karena lingkungan audit tidak memiliki akses jaringan. Untuk daftar pasti, jalankan `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`. AppCompat 1.6.1 umumnya juga menarik `org.jetbrains.kotlin:kotlin-stdlib` (JetBrains s.r.o., Apache 2.0).
2. **Ikon vektor.** Keempat ikon memiliki bentuk path yang sama dengan set Material Design Icons. Proyek asli tidak mencatat sumbernya, sehingga pemilik hak cipta dan lisensi pastinya tidak dapat dipastikan; Apache 2.0 adalah lisensi yang lazim untuk set tersebut. Pemilik proyek disarankan memastikan sumber ikon.
3. **Ikon peluncur** (`ic_launcher_foreground.xml` dan SVG di `design/`) adalah karya Alpi Sukrian Nasution (© 2026, ASN Studio). Palet warna: foreground `#f2f3f5`, background `#1c1d21`.
4. **Data kamus (`assets/databases/data.db.gz`).** Bersumber dari repositori [Kamus-Inggris-Indonesia](https://github.com/abdularis/Kamus-Inggris-Indonesia) (abdularis); lihat bagian 0.1. Repositori asal tidak mencantumkan penyusun atau lisensi data primernya, dan teks lisensi repositori asal belum dapat diverifikasi dari sini. Dokumen ini sengaja tidak mengarang sumber atau lisensi.
5. **Distribusi APK.** APK belum menyertakan teks lisensi di dalamnya (tidak ada layar "Tentang" dan berkas ini tidak dibundel sebagai aset). Bila APK dibagikan ke pihak lain, sertakan berkas ini bersamanya atau tambahkan layar lisensi.

## 3. Teks lisensi

### 3.1 Apache License 2.0

Berlaku untuk AndroidX, SQLiteAssetHelper, Gradle Wrapper, dan ikon vektor (lihat catatan 2.2).

Hak cipta: Copyright (C) The Android Open Source Project; Copyright (C) 2011 readyState Software Ltd; Copyright Gradle Inc.

```
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS
```

### 3.2 SIL Open Font License 1.1

Berlaku untuk font Manrope.

```
Copyright 2019 The Manrope Project Authors (https://github.com/googlefonts/manrope)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
https://openfontlicense.org


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```
