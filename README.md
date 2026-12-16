# WargaHub P06 — Jetpack Compose, Material 3, Autentikasi, Otorisasi, Permissions, dan Privasi

Proyek Praktikum 06 Pemrograman Mobile (`PTI23043` • 1 SKS)  
Program Studi Teknologi Informasi, UIN Antasari Banjarmasin.

---

## 1. Identitas Mahasiswa dan Praktikum

| Komponen | Keterangan |
|---|---|
| Nama | Rahman Nor Fauzan |
| NIM | 240104040145 |
| Kelas | TI 24A |
| Mata Kuliah | Praktikum Pemrograman Mobile (`PTI23043`, 1 SKS) |
| Pertemuan / Modul | Praktikum 06 |
| Dosen Pengampu | Muhayat, M.IT |
| Nama Proyek | `WargaHubP06` |
| Package / Application ID | `id.antasari.p06.wargahub` |
| Tanggal Build Final | 16 Desember 2026 |
| Versi Aplikasi | `versionCode = 1`, `versionName = "1.0"` |
| Lokasi APK Debug | `app/build/outputs/apk/debug/app-debug.apk` |

---

## 2. Lingkungan Pengembangan dan Konfigurasi Acuan

Seluruh versi pustaka produksi dipertahankan sesuai konfigurasi acuan tetap Modul Praktikum 06 (Bagian 3.1):

* **Sistem Operasi Host**: Windows 11 (amd64)
* **Gradle Wrapper**: `8.13`
* **Android Gradle Plugin (AGP)**: `8.13.1`
* **Gradle JDK**: Eclipse Adoptium OpenJDK `21.0.13+9-LTS` (`C:\Users\THIN15\.jdks\jdk-21.0.13+9`)
* **Java / Kotlin JVM Target**: Java `17` (`JvmTarget.JVM_17`)
* **Kotlin & Compose Compiler Plugin**: `2.2.21`
* **Compose BOM**: `2025.10.01` (Material 3 dari BOM; `material-icons-extended:1.7.8`)
* **Activity / Lifecycle / Navigation Compose**: `1.11.0` / `2.9.4` / `2.9.5`
* **KSP / Room 3 / SQLite Framework Driver**: `2.3.12` / `3.0.3` / `2.7.1` (`androidx.room3` + `AndroidSQLiteDriver`)
* **Android SDK**: `compileSdk = 36`, `buildToolsVersion = "36.0.0"`, `targetSdk = 36`, `minSdk = 26`
* **Perangkat Uji Aktual**: Emulator `Medium_Phone_API_37.0` (`sdk_gphone64_x86_64`, Android 17 / API 37, 1080×2400 px, 420 dpi)
* **Penyesuaian Uji Instrumentasi**: `androidTestImplementation("androidx.test.espresso:espresso-core:3.7.0")` ditambahkan khusus pada konfigurasi `androidTest` agar kompatibel dengan Android 17 (API 37) tanpa mengubah dependensi produksi acuan modul (rincian pada `docs/debugging.md`).

---

## 3. Cara Build, Uji, dan Menjalankan Aplikasi

Pastikan `JAVA_HOME` mengarah ke JDK 17/21 dan `local.properties` memuat `sdk.dir` yang valid. Jalankan perintah berikut dari root `WargaHubP06`:

```powershell
# Verifikasi Gradle & JDK
.\gradlew.bat --version

# Build APK debug dan ekspor skema Room 3 ke app/schemas/
.\gradlew.bat assembleDebug

# Jalankan Unit Test (JVM), Repository Test (Robolectric API 34), dan Compose Host Test
.\gradlew.bat testDebugUnitTest

# Kompilasi test instrumentation
.\gradlew.bat assembleDebugAndroidTest

# Jalankan test instrumentation pada emulator/perangkat aktif
.\gradlew.bat connectedDebugAndroidTest

# Jalankan analisis Android Lint
.\gradlew.bat lintDebug
```

Pemasangan APK debug secara manual melalui ADB:

```powershell
adb install -r app\build\outputs\apk\debug\app-debug.apk
adb shell am start -n id.antasari.p06.wargahub/.MainActivity
```

---

## 4. Akun Fixture Latihan

Aplikasi menggunakan kredensial fixture lokal dengan salt dan verifier PBKDF2-HMAC-SHA256 (120.000 iterasi, 256-bit) di `DemoAccounts.kt`:

| Email Demo | Nama | Peran | Kata Sandi Latihan |
|---|---|---|---|
| `nadia@demo.local` | Nadia | `WARGA` | `Warga#062026` |
| `raka@demo.local` | Raka | `WARGA` | `Warga#062026` |
| `petugas@demo.local` | Petugas Demo | `PETUGAS` | `Warga#062026` |

> **Peringatan**: Akun di atas adalah fixture praktikum lokal, bukan akun produksi. Jangan memasukkan data pribadi (NIK, kata sandi pribadi, alamat rumah rinci).

---

## 5. Ringkasan Fitur dan Matriks Hak Akses

### Alur Layar (Jetpack Compose + Material 3)
1. **Halaman Depan (`WelcomeScreen`)**: Identitas WargaHub, ringkasan peran, pernyataan demo lokal, dialog privasi (`PrivacyDialog`), dan tombol `Mulai`.
2. **Masuk (`LoginScreen`)**: Input email demo dan kata sandi (toggle tampil/sembunyi sandi, tidak disimpan di `rememberSaveable`), indikator progres, pesan error netral, dan tombol `Kembali`.
3. **Empat Tab Utama (`MainGraph`)**:
   * **Beranda (`HomeScreen`)**: Sapaan sesuai peran, ringkasan jumlah status dari database Room, tombol `Buat Laporan` (khusus `WARGA`), dan maksimal 3 laporan terbaru.
   * **Laporan (`ReportsScreen`)**: Daftar lokal (`LazyColumn` dengan key ID stabil), pencarian judul/lokasi, filter status (`SEMUA`, `BARU`, `DIPROSES`, `SELESAI`), tombol reset pencarian/filter, dan pembedaan keadaan kosong vs error baca.
   * **Layanan (`ServicesScreen`)**: Empat kartu panduan offline yang masing-masing membuka dialog informasi yang dapat ditutup.
   * **Akun (`AccountScreen`)**: Informasi akun demo, pengaturan `Tema gelap`, `Urutan ID terbaru dahulu`, `Notifikasi bukti simpan lokal` (meminta izin kontekstual setelah dialog penjelasan), `Uji notifikasi`, `Buka setelan notifikasi`, `Baca privasi`, dan `Keluar` (dengan konfirmasi).
4. **Tujuan Tambahan**: `FormScreen` (`form/{id}`) untuk buat/ubah laporan dengan validasi per-field dan `DetailScreen` (`detail/{id}`) untuk rincian, ubah/hapus (warga pemilik pada status `BARU`), atau naikkan status (petugas demo).

### Matriks Hak Akses (Ditegakkan di `Policy` & `ReportRepository`)
* **WARGA**: Membaca hanya laporan milik sendiri (`ownerId == user.id`), membuat laporan baru (`ownerId` diambil dari sesi), serta mengubah/menghapus laporan sendiri selama status masih `BARU`. Tidak dapat menaikkan status.
* **PETUGAS**: Membaca semua laporan pada perangkat ini dan menaikkan status satu arah (`BARU` → `DIPROSES` → `SELESAI`). Tidak dapat membuat, mengubah isi, atau menghapus laporan.
* **Tanpa Sesi**: Seluruh pemanggilan `ReportRepository` ditolak dengan `AccessDenied`.

---

## 6. Arsitektur dan Alur Data

### Alur Utama (`Compose → ViewModel → Repository → DAO/Room`)
1. **Lapisan UI (`ui/`)**: Composable membaca `StateFlow` dari ViewModel melalui `collectAsStateWithLifecycle()` dan mengirim aksi/event pengguna (`login`, `save`, `act`, `saveSettings`, `logout`).
2. **Lapisan State (`ViewModels.kt`)**:
   * `AppViewModel` mengelola `session`, `feed` (melalui `combine` + `flatMapLatest` ke `ReportRepository.observe()`), `settings`, `busy`, `settingsBusy`, `loginError`, dan `messages` (`Channel`).
   * `FormViewModel` menjaga draf formulir selama layar hidup (termasuk saat rotasi) dan mencegah ketukan ganda melalui flag `busy`.
   * `DetailViewModel` memuat ulang detail record dan mengeksekusi aksi hapus/naikkan status secara terisolasi.
3. **Lapisan Kebijakan & Repository (`domain/`, `security/`, `data/`)**:
   * `AuthRepository` memverifikasi PBKDF2 di `Dispatchers.Default`, menyimpan sesi hanya di memori (`MutableStateFlow<User?>`), dan menserialkan `login`/`logout`/`authorized` melalui `Mutex`.
   * `ReportRepository` memeriksa sesi, `Policy` (`canCreate`, `canRead`, `canEdit`, `canAdvance`), dan `Validation.errors()` sebelum mengakses `ReportDao`.
4. **Lapisan Persistensi (`data/`)**:
   * `WargaDatabase` (Room 3, `wargahub-p06.db`, `AndroidSQLiteDriver`) mengekspor skema otomatis ke `app/schemas/id.antasari.p06.wargahub.data.WargaDatabase/1.json`.
   * `Preferences` menyimpan preferensi non-sensitif (`dark`, `newest`, `notifications`) ke `wargahub_p06_preferences` pada `Dispatchers.IO`.

### Alur Sesi dan Permission
* **Sesi**: `WargaRoot` menggunakan `key(user?.id ?: "guest")` untuk memisahkan `GuestGraph` dan `MainGraph`. Saat `logout()` atau *force stop*, sesi dihapus dari memori dan `MainGraph` dibuang sepenuhnya sehingga tombol Back tidak dapat membuka layar terlindungi.
* **Permission Notifikasi**: Channel `local_receipts` dibuat sekali di `WargaHubApp.onCreate()`. Izin runtime `POST_NOTIFICATIONS` (API 33+) hanya diminta saat pengguna mengaktifkan switch notifikasi di tab Akun dan menyetujui dialog penjelasan. Penolakan atau pencabutan izin ditangani aman tanpa mengganggu CRUD. Notifikasi menggunakan `PendingIntent.FLAG_IMMUTABLE`, `VISIBILITY_SECRET`, dan teks umum tanpa isi/identitas laporan.

---

## 7. Lingkup Lokal dan Keterbatasan

* Aplikasi adalah **demonstrator MVP lokal satu perangkat** untuk pembelajaran, bukan layanan kelurahan produksi.
* Tidak ada koneksi server (`INTERNET` tidak diminta di `AndroidManifest.xml`), tidak ada registrasi publik, reset kata sandi, sinkronisasi multi-perangkat, kamera, kontak, galeri, maupun GPS.
* Penyimpanan privat Android dan penonaktifan Auto Backup (`allowBackup="false"`, `data_extraction_rules.xml`) bukan pengganti enkripsi database penuh maupun otorisasi sisi server.
* Sesi tidak dipulihkan setelah proses berakhir (*force stop*); login ulang selalu diperlukan.

---

## 8. Daftar Berkas Dokumentasi dan Bukti

* `docs/hasil-uji.md`: Matriks uji M01–M28, ringkasan pengujian otomatis dan lint, keputusan MVP, serta batas perangkat yang belum diuji.
* `docs/debugging.md`: Catatan debugging terstruktur (eksperimen reproduksi bug validasi terkendali dan temuan–perbaikan teknis `connectedDebugAndroidTest` pada API 37).
* `screenshots/`: 21 tangkapan layar aktual dari emulator (`01`–`21`).
* `app/schemas/id.antasari.p06.wargahub.data.WargaDatabase/1.json`: Skema Room 3 hasil ekspor KSP.
