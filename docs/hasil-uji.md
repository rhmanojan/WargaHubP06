# Hasil Pengujian dan Evaluasi MVP — WargaHub P06

## 1. Identitas Pengujian

| Kolom | Keterangan |
|---|---|
| Nama / NIM | Rahman Nor Fauzan / 240104040145 |
| Kelas | TI 24A |
| Tanggal Pengujian | 16 Desember 2026 |
| Identitas APK | `app/build/outputs/apk/debug/app-debug.apk` (`id.antasari.p06.wargahub`, `versionCode=1`, `versionName=1.0`, ukuran 18.779.291 byte) |
| Skema Room 3 | `app/schemas/id.antasari.p06.wargahub.data.WargaDatabase/1.json` (`identityHash: 7d29a99a17e75556c79a11031f59bd91`) |
| Commit Sumber | Commit lokal awal repository `WargaHubP06` (lihat `git rev-parse --short HEAD` pada laporan akhir) |

## 2. Lingkungan Uji

| Parameter | Nilai Aktual |
|---|---|
| OS Host | Windows 11 x64 |
| JDK Build | Eclipse Adoptium OpenJDK `21.0.13+9-LTS` (target bytecode Java/Kotlin 17) |
| Gradle / AGP / Kotlin | Gradle `8.13` / AGP `8.13.1` / Kotlin & Compose Plugin `2.2.21` |
| Room 3 / KSP / SQLite | Room `3.0.3` / KSP `2.3.12` / `sqlite-framework:2.7.1` |
| SDK Build | `compileSdk = 36`, `buildToolsVersion = "36.0.0"`, `targetSdk = 36`, `minSdk = 26` |
| Emulator Uji (API 33+) | `Medium_Phone_API_37.0` (`sdk_gphone64_x86_64`, Android 17 / API 37, 1080×2400 px, 420 dpi) |
| Orientasi & Skala Font Uji | Portrait (`user_rotation=0`), Landscape (`user_rotation=1`), Font `1.0x` dan `1.3x` |
| Perangkat API 26–32 | **Tidak tersedia** pada lingkungan uji saat ini (M22 ditandai `Belum Diuji`) |

---

## 3. Ringkasan Pengujian Otomatis dan Lint

| Suite / Perintah | Lingkungan Eksekusi | Jumlah Test | Lulus | Gagal | Dilewati | Durasi | Status |
|---|---|---:|---:|---:|---:|---:|---|
| `PolicyAndValidationTest` (`testDebugUnitTest`) | JVM Host (JDK 21) | 5 | 5 | 0 | 0 | 1,020 dtk | **Lulus** |
| `RepositoryTest` (`testDebugUnitTest`) | Robolectric SDK 34 + `AndroidSQLiteDriver` | 6 | 6 | 0 | 0 | 10,058 dtk | **Lulus** |
| `ComposeHostTest` (`testDebugUnitTest`) | Robolectric SDK 34 + Compose Graphics Native | 4 | 4 | 0 | 0 | 29,061 dtk | **Lulus** |
| `NavigationUiTest` (`connectedDebugAndroidTest`) | Emulator `Medium_Phone_API_37.0` (API 37) | 4 | 4 | 0 | 0 | 30,132 dtk | **Lulus** |
| `assembleDebug` & `assembleDebugAndroidTest` | Gradle 8.13 + KSP 2.3.12 | — | — | — | — | — | **Berhasil** |
| `lintDebug` | Android Lint Debug | — | — | 0 Error | 10 Warning | — | **Lulus** |

### Catatan `lintDebug`
* **0 Error**, **10 Warning** (tidak ada error aksesibilitas, keamanan, permission, API level, maupun manifest).
* 9 dari 10 warning adalah saran pembaruan versi (`OldTargetApi`, `AndroidGradlePluginVersion`, `GradleDependency`, `NewerVersionAvailable`) yang sengaja dipertahankan sesuai konfigurasi acuan tetap Modul 06 Bagian 3.1 dan 10.3.
* 1 warning `UseKtx` pada `Preferences.kt:27` dipertahankan karena kode secara eksplisit memeriksa nilai kembalian boolean dari `.commit()` menggunakan `check(...)`, sedangkan KTX `SharedPreferences.edit(commit = true) { ... }` mengembalikan `Unit`.

---

## 4. Matriks Skenario Pengujian Manual dan Otomatis (M01–M28)

Data fiktif yang dibuat melalui UI selama pengujian:
* Nadia (`nadia@demo.local`): `P06-A-001 Lampu jalan padam` (diubah menjadi `P06-A-001 Lampu padam diperbarui`, ID 1) dan `P06-A-002 Drainase tersumbat` (ID 2, kemudian dihapus).
* Raka (`raka@demo.local`): `P06-B-001 Sampah menumpuk` (ID 3).

| ID | Kondisi & Aksi Uji | Hasil Aktual | Status | Bukti |
|---|---|---|---|---|
| **M01** | Buka aplikasi tanpa sesi; buka dialog privasi, tutup, tekan `Mulai`. | Halaman Depan tampil dengan teks batas simulasi lokal; dialog privasi memuat penjelasan lengkap dan dapat ditutup; tidak ada dialog izin sistem. | **Lulus** | `01_welcome_screen.png`, `02_privacy_dialog.png` |
| **M02** | Login dengan `nadia@demo.local` dan sandi salah (`SalahSandi123`). | Pesan netral `"Perhatian: Email atau kata sandi salah; periksa isian."` tampil; layar Beranda tidak dibuka; Logcat mencatat `AUTH_REJECTED` tanpa sandi/email. | **Lulus** | `03_login_error.png`, `NavigationUiTest.badLoginStaysOutsideProtectedPages` |
| **M03** | Login benar sebagai Nadia (`nadia@demo.local` / `Warga#062026`). | Beranda menampilkan `"Halo, Nadia"`, ringkasan ruang warga, dan 4 tab (`Beranda`, `Laporan`, `Layanan`, `Akun`) dapat dibuka. | **Lulus** | `04_home_nadia_empty.png` |
| **M04** | Pindah 4 tab berulang; buka/tutup panduan pada tab Layanan. | Tujuan tab konsisten tanpa duplikasi back stack; dialog `"Panduan laporan"` terbuka dan tertutup bersih. | **Lulus** | `11_services_guide_dialog.png`, `NavigationUiTest.fourTabsAndLogout` |
| **M05** | Data uji bersih (`pm clear`), buka Beranda dan tab Laporan. | Menampilkan `"Total laporan: 0"` dan kartu `"Belum ada laporan"` (berbeda dari kondisi error); tombol `Tambah Laporan` tampil untuk warga. | **Lulus** | `04_home_nadia_empty.png`, `05_reports_empty.png` |
| **M06** | Input invalid pada form: judul `"Abcd"` (4), kategori kosong, lokasi `"Rt"` (2), deskripsi 19 karakter; tekan Simpan lalu Kembali. | Pesan error tampil per-field (`Judul 5–100 karakter.`, `Pilih kategori laporan.`, dst.); input dipertahankan; database tetap kosong. | **Lulus** | `06_form_validation_error.png`, `NavigationUiTest.emptyFormShowsValidation`, `RepositoryTest.invalidInputNeverWrites` |
| **M07** | Nadia membuat `P06-A-001 Lampu jalan padam` (ID 1) dan `P06-A-002 Drainase tersumbat` (ID 2). | Dua ID berbeda tersimpan; jumlah laporan dan rincian pada daftar sesuai. | **Lulus** | `07_reports_nadia_two_items.png` |
| **M08** | Cari `"Drainase"`, filter status `DIPROSES`, lalu tekan `Reset pencarian dan filter`. | Pencarian hanya menampilkan `P06-A-002`; filter `DIPROSES` menampilkan `"Hasil tidak ditemukan"`; reset memulihkan kedua laporan tanpa menghapus data. | **Lulus** | `08_reports_search_filter.png` |
| **M09** | Nadia mengubah judul `P06-A-001` (status `BARU`) menjadi `P06-A-001 Lampu padam diperbarui`. | ID (1) dan `createdAt` tetap; judul pada rincian dan daftar terbarui; jumlah laporan tetap. | **Lulus** | `09_detail_nadia_edited.png`, `RepositoryTest.crudAndReopen` |
| **M10** | Buka dialog hapus `P06-A-002` lalu tekan `Batal`. | Dialog tertutup dan record `P06-A-002` tetap tersimpan. | **Lulus** | `10_delete_dialog_confirm.png` |
| **M11** | Buka dialog hapus `P06-A-002` lalu tekan `Ya, hapus`. | Record `P06-A-002` terhapus, tampilan kembali aman ke daftar, hanya `P06-A-001` yang tersisa. | **Lulus** | `NavigationUiTest.createEditDeleteThroughUi`, `RepositoryTest.crudAndReopen` |
| **M12** | Logout Nadia; login Raka; cek daftar; buat `P06-B-001`; uji panggilan langsung ID Nadia di `RepositoryTest`. | Raka awalnya melihat 0 laporan (`P06-A-001` tidak muncul); setelah membuat `P06-B-001` (ID 3), hanya miliknya tampil; akses langsung ke ID Nadia melempar `AccessDenied`. | **Lulus** | `12_reports_raka_isolated.png`, `RepositoryTest.anotherCitizenCannotReadEditOrDelete` |
| **M13** | Login Petugas Demo; periksa daftar dan uji operasi tulis isi pada `RepositoryTest`. | Petugas melihat kedua laporan (`P06-A-001` dan `P06-B-001`); tombol Tambah/Ubah/Hapus tidak tampil; pemanggilan langsung `save`/`delete` ditolak `AccessDenied`. | **Lulus** | `13_reports_petugas_all.png`, `RepositoryTest.citizenCannotAdvanceAndStaffCannotRewriteContent` |
| **M14** | Petugas menaikkan status `P06-A-001` dua kali (`BARU` → `DIPROSES` → `SELESAI`). | Status naik bertahap hingga `SELESAI`; tombol naikkan status hilang; pemanggilan `advance` lanjutan ditolak `AccessDenied`. | **Lulus** | `14_detail_petugas_advance_selesai.png`, `RepositoryTest.citizenCannotAdvanceAndStaffCannotRewriteContent` |
| **M15** | Login kembali sebagai Nadia dan buka `P06-A-001` berstatus `SELESAI`. | Nadia tetap dapat membaca laporan; tombol `Ubah laporan` dan `Hapus laporan` tidak tampil; pesan larangan tampil; `save`/`delete` di Repository ditolak. | **Lulus** | `15_detail_nadia_locked_selesai.png`, `RepositoryTest.processedReportCannotBeEditedByOwner` |
| **M16** | Logout dari tab Akun, tekan tombol Back, buka ulang dari launcher. | Kembali ke Halaman Depan; tombol Back tidak membuka `MainGraph`; pembukaan ulang tetap menampilkan Halaman Depan tanpa sesi. | **Lulus** | `NavigationUiTest.fourTabsAndLogout`, `RepositoryTest.logoutClosesRepositoryAndMissingIdIsSafe` |
| **M17** | Setelah simpan data/pengaturan, lakukan `am force-stop`, buka ulang dan login kembali sebagai Nadia. | Sesi memori bersih sehingga aplikasi meminta login ulang; setelah login, `P06-A-001`, status `SELESAI`, dan tema gelap pulih utuh. | **Lulus** | `20_home_dark_theme_after_forcestop.png` |
| **M18** | Ubah tema ke gelap dan ubah urutan ID, rotasi layar, lalu buka ulang setelah force stop. | Tema gelap dan preferensi urutan tersimpan di `wargahub_p06_preferences.xml` dan pulih setelah buka ulang; kedua tema terbaca jelas. | **Lulus** | `16_account_light_theme.png`, `19_account_dark_theme_notif_on.png`, `20_home_dark_theme_after_forcestop.png` |
| **M19** | API 37 (33+): Aktifkan switch notifikasi → pilih `Nanti`, lalu ulangi → `Lanjutkan` → tolak di dialog izin sistem. | Dialog penjelasan tampil sebelum prompt sistem; memilih `Nanti` atau menolak izin tidak memaksa pengguna, tidak crash, dan fitur laporan tetap berjalan. | **Lulus** | `17_permission_consent_dialog.png`, `18_permission_system_dialog.png` |
| **M20** | API 37 (33+): Izinkan `POST_NOTIFICATIONS`, aktifkan pilihan, jalankan `Uji notifikasi`. | Snackbar `"Notifikasi uji dikirim."` tampil; notifikasi muncul di status bar (`ic_notice`) dengan teks umum `"Operasi lokal selesai..."` tanpa judul/lokasi/identitas laporan (`dumpsys notification`). | **Lulus** | `19_account_dark_theme_notif_on.png` |
| **M21** | Cabut izin `POST_NOTIFICATIONS` (`pm revoke`) lalu kembali ke tab Akun. | Status memperbarui menjadi `"Notifikasi sistem belum aktif. Fitur utama tetap tersedia."` tanpa crash; CRUD tetap berjalan normal. | **Lulus** | Verifikasi emulator M21 |
| **M22** | Aktifkan/uji notifikasi pada perangkat Android API 26–32 (jalur tanpa dialog runtime `POST_NOTIFICATIONS`). | **Belum Diuji** — hanya tersedia system image emulator Android 17 (API 37) pada mesin praktikum. Rencana uji: memasang system image/perangkat API 28–32, membuka Akun, mengaktifkan notifikasi (memastikan dialog runtime tidak dipanggil), lalu menguji blokir notifikasi global/channel dari setelan sistem. | **Belum Diuji** | Rencana uji dicatat jujur |
| **M23** | Isi draf `"P06-A-003 Uji Rotasi"` pada Form lalu rotasi ke landscape (`user_rotation=1`) dan kembali ke portrait. | Draf judul tetap terjaga pada `FormViewModel` setelah rotasi; halaman dapat digulir dan field/tombol tetap terjangkau. | **Lulus** | `21_form_landscape_rotation.png` |
| **M24** | Ketukan berulang saat operasi login/simpan/hapus/status berlangsung (`busy=true`). | Diperiksa pada kode `AppViewModel`, `FormViewModel`, `DetailViewModel` (guard `if (busy) return` ditetapkan sebelum `launch`, tombol `enabled = !busy`, dan `BackHandler(enabled = busy)`) serta tidak muncul duplikasi record selama pengujian. | **Lulus** | `ViewModels.kt`, `FormAndDetail.kt`, `NavigationUiTest` |
| **M25** | Akses ID tidak sah (`-99`) atau ID akun lain melalui `get`/`forEdit`/`save`. | Seluruh panggilan melempar `AccessDenied`; tidak terjadi crash dan tidak membuat record pengganti. | **Lulus** | `RepositoryTest.logoutClosesRepositoryAndMissingIdIsSafe`, `RepositoryTest.anotherCitizenCannotReadEditOrDelete` |
| **M26** | Pemeriksaan privasi pada `AndroidManifest.xml`, Logcat (`WargaHubP06`), `wargahub_p06_preferences.xml`, dan `dumpsys notification`. | Manifest hanya meminta `POST_NOTIFICATIONS` (`allowBackup="false"`, tanpa `INTERNET`/kamera/lokasi); Logcat hanya memuat `AUTH_REJECTED`/`SAVE_OK`/`ACTION_OK`; preferences hanya berisi `dark`, `newest`, `notifications`; notifikasi bebas konten laporan. | **Lulus** | Output Logcat & `wargahub_p06_preferences.xml` pada laporan |
| **M27** | Aktifkan mode pesawat (`airplane-mode enable`) setelah aplikasi terpasang, lalu akses daftar laporan. | Seluruh fitur inti (data lokal, tab, pembacaan laporan) tetap berjalan penuh secara luring. | **Lulus** | Verifikasi emulator M27 |
| **M28** | Uji aksesibilitas: skala font `1.3x` pada tema gelap dan terang, pemeriksaan `contentDescription` ikon/switch, dan hasil `lintDebug`. | Teks dan status terbaca utuh pada skala font `1.3x` tanpa terpotong; `Switch` memiliki `contentDescription`, ikon dekoratif `contentDescription = null`, `ErrorText` memakai `LiveRegionMode.Polite`; 0 isu aksesibilitas pada `lintDebug`. Catatan: uji interaktif TalkBack suara tidak dijalankan otomatis pada emulator headless. | **Lulus (parsial TalkBack)** | Verifikasi font `1.3x` & `lintDebug` |

---

## 5. Checklist Keputusan MVP

* [x] Build debug berhasil dari kode final, skema Room 3 (`1.json`) dihasilkan, dan `app-debug.apk` terpasang pada emulator.
* [x] Seluruh alur halaman (Depan → Login → 4 Tab → Form/Rincian → Logout) bekerja pada perangkat uji tanpa tombol placeholder.
* [x] Skenario M01–M21 dan M23–M28 lulus pada emulator API 37 (dengan catatan jujur TalkBack audio belum diuji manual dan M22 API 26–32 berstatus **Belum Diuji** beserta rencana uji).
* [x] Unit test JVM (`5/5`), Repository test Robolectric (`6/6`), Compose host test (`4/4`), dan Instrumentation UI test emulator (`4/4`) seluruhnya **Lulus**.
* [x] Hak akses negatif ditolak di lapisan Repository (tidak bergantung UI); logout, pencabutan izin, kondisi kosong, dan error tertangani.
* [x] Persistensi dibuktikan dengan record buatan pengguna melalui UI (`P06-A-001`, `P06-A-002`, `P06-B-001`) setelah `force-stop` dan login ulang.
* [ ] Pengujian usability oleh satu pengguna lain secara terpisah belum dilakukan pada sesi kerja mandiri ini (rencana uji: meminta 1 rekan mahasiswa menyelesaikan tugas tambah–cari–rincian tanpa arahan dan mencatat temuan interaksi).

**Keputusan**: **Kandidat MVP Lokal** — seluruh fungsi inti, keamanan otorisasi lokal, persistensi Room 3, izin kontekstual, privasi, dan 19/19 test otomatis telah lulus penuh pada Android 17 (API 37), dengan batas kompatibilitas perangkat API 26–32 (M22), uji TalkBack audio, dan uji pengguna pihak kedua yang belum diverifikasi secara langsung dan dicatat secara transparan.
