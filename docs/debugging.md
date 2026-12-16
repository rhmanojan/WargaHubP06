# Catatan Debugging — WargaHub P06

Format pencatatan mengikuti Modul Praktikum 06 Bagian 7.2:  
*Langkah reproduksi → Hasil yang diharapkan → Hasil aktual → Bukti aman → Dugaan penyebab → Pemeriksaan → Perbaikan → Hasil uji ulang.*

---

## Kasus 1: Eksperimen Terkendali Reproduksi Bug Validasi Judul (Modul 6.L.4)

* **Kategori**: Assertion gagal pada Unit Test (reproduksi terkendali).
* **Langkah Reproduksi**:
  1. Membuka `app/src/main/java/id/antasari/p06/wargahub/domain/Models.kt`.
  2. Mengubah sementara batas minimum panjang judul pada `Validation.errors` dari `if (d.title.trim().length !in 5..100)` menjadi `if (d.title.trim().length !in 4..100)`.
  3. Menjalankan perintah:
     ```powershell
     .\gradlew.bat testDebugUnitTest --tests "id.antasari.p06.wargahub.PolicyAndValidationTest.validationBoundaries" --rerun-tasks
     ```
* **Hasil yang Diharapkan**:
  Judul 4 karakter (`"1234"`) harus ditolak oleh `Validation.errors()` sehingga `containsKey("title")` bernilai `true` dan test `validationBoundaries` lulus.
* **Hasil Aktual**:
  Test gagal dengan `java.lang.AssertionError` karena judul 4 karakter lolos validasi dan map error tidak berisi key `"title"`.
* **Bukti Aman (Output Gradle)**:
  ```text
  > Task :app:testDebugUnitTest FAILED

  PolicyAndValidationTest > validationBoundaries FAILED
      java.lang.AssertionError at PolicyAndValidationTest.kt:44

  1 test completed, 1 failed
  BUILD FAILED in 44s
  ```
* **Dugaan Penyebab**:
  Batas bawah rentang karakter judul pada `Validation.errors()` tidak sinkron dengan spesifikasi (5–100 karakter).
* **Pemeriksaan**:
  Memeriksa `PolicyAndValidationTest.kt` baris 44 (`assertTrue(Validation.errors(valid.copy(title = "1234")).containsKey("title"))`) dan `Models.kt` baris 19 (`4..100` vs pesan error `"Judul 5–100 karakter."`).
* **Perbaikan**:
  Memulihkan kondisi pada `Models.kt` baris 19 kembali menjadi `if (d.title.trim().length !in 5..100) put("title", "Judul 5–100 karakter.")`.
* **Hasil Uji Ulang**:
  Menjalankan ulang `.\gradlew.bat testDebugUnitTest assembleDebug` menghasilkan `BUILD SUCCESSFUL` dengan 15/15 unit test (termasuk `validationBoundaries`) **Lulus**.

---

## Kasus 2: Temuan Teknis Nyata — Kegagalan `connectedDebugAndroidTest` pada Android 17 (API 37)

* **Kategori**: Runtime exception dependensi uji transitif + timing animasi IME pada emulator.
* **Langkah Reproduksi**:
  1. Menjalankan emulator `Medium_Phone_API_37.0` (Android 17 / API 37).
  2. Menjalankan `.\gradlew.bat connectedDebugAndroidTest` dengan konfigurasi awal `app/build.gradle.kts`.
* **Hasil yang Diharapkan**:
  Keempat skenario pada `NavigationUiTest` (`badLoginStaysOutsideProtectedPages`, `fourTabsAndLogout`, `createEditDeleteThroughUi`, `emptyFormShowsValidation`) berjalan dan lulus di emulator.
* **Hasil Aktual**:
  * Eksekusi 1: Keempat test gagal serentak dengan `NoSuchMethodException: android.hardware.input.InputManager.getInstance []` di `androidx.test.espresso.Espresso.onIdle`.
  * Eksekusi 2 (setelah penyesuaian Espresso): 3/4 test lulus, namun `createEditDeleteThroughUi` mengalami `ComposeTimeoutException` pada baris 100 (`waitTag("detail_title")`) karena tombol `Simpan ke Perangkat` diklik saat animasi IME/transisi masih berlangsung.
* **Bukti Aman**:
  * Eksekusi 1:
    ```text
    id.antasari.p06.wargahub.NavigationUiTest > badLoginStaysOutsideProtectedPages[Medium_Phone_API_37.0(AVD) - 17] FAILED
        java.lang.RuntimeException: java.util.concurrent.ExecutionException: java.lang.RuntimeException: java.lang.NoSuchMethodException: android.hardware.input.InputManager.getInstance []
        at androidx.test.espresso.Espresso.onIdle(Espresso.java:18)
    ```
  * Eksekusi 2 (Logcat `WargaHubP06`): Hanya 1 event `SAVE_OK` tercatat (saat create), sedangkan klik simpan kedua (saat edit) belum memicu `SAVE_OK` karena animasi IME pada emulator masih aktif.
* **Dugaan Penyebab**:
  1. Pemeriksaan `./gradlew :app:dependencies --configuration debugAndroidTestRuntimeClasspath` menunjukkan `androidx.compose.ui:ui-test-android:1.9.4` (dari BOM `2025.10.01`) menarik `androidx.test.espresso:espresso-core:3.5.0` secara transitif yang masih memakai refleksi hidden API `InputManager.getInstance()` (dihapus di Android 17 / API 37).
  2. Skala animasi sistem pada emulator masih bernilai `1.0`, yang menurut panduan pengujian instrumentasi Android dapat menyebabkan race condition saat IME muncul.
* **Pemeriksaan**:
  Memverifikasi bahwa dependensi produksi dan daftar acuan Modul 06 Bagian 3.1 tidak mengunci `espresso-core`, sedangkan `androidx.test:runner` sudah berada pada generasi `1.7.0`.
* **Perbaikan**:
  1. Menambahkan `androidTestImplementation("androidx.test.espresso:espresso-core:3.7.0")` pada `app/build.gradle.kts` (hanya untuk konfigurasi `androidTest`, tanpa mengubah satu pun versi produksi acuan modul).
  2. Menonaktifkan skala animasi sistem emulator (`window_animation_scale`, `transition_animation_scale`, `animator_duration_scale` = `0`) selama eksekusi `connectedDebugAndroidTest`, lalu mengembalikannya ke `1` setelah uji selesai.
* **Hasil Uji Ulang**:
  `.\gradlew.bat connectedDebugAndroidTest` lulus **4/4** (`0 failed`, `0 skipped`, durasi `30,132` detik) pada `Medium_Phone_API_37.0(AVD) - 17` tanpa mengubah satu baris pun kode `NavigationUiTest.kt`.

---

## Kasus 3: Observasi Usability — Sinkronisasi Status Switch Notifikasi Tanpa Transisi `ON_RESUME`

* **Kategori**: Observasi UX / state lokal UI.
* **Gejala yang Diamati**:
  Saat izin `POST_NOTIFICATIONS` diberikan langsung dari sistem/ADB ketika `AccountScreen` tetap berada di foreground (tanpa keluar ke dialog sistem sehingga event `Lifecycle.Event.ON_RESUME` tidak terpicu), tombol `Uji notifikasi` berhasil mengirim notifikasi (terlihat ikon `ic_notice` di status bar dan snackbar `"Notifikasi uji dikirim."`), namun variabel state lokal `allowed` di `AccountScreen.kt` belum langsung diperbarui menjadi `true` pada cabang `if (notifier.allowed()) vm.saveSettings(...)` di dialog persetujuan (lihat `screenshots/19_account_dark_theme_notif_on.png`).
* **Akar Masalah**:
  Pada `AccountScreen.kt`, variabel `allowed` hanya diperbarui di dalam callback `ActivityResultContracts.RequestPermission` dan observer `Lifecycle.Event.ON_RESUME`. Pada alur pengguna normal melalui dialog sistem Android, `ON_RESUME` dan callback launcher selalu terpanggil sehingga status langsung sinkron; namun bila izin berubah secara eksternal tanpa perpindahan lifecycle, cabang `if (notifier.allowed())` tidak menyetel `allowed = true`.
* **Keputusan & Rekomendasi**:
  Kode `AccountScreen.kt` dipertahankan persis sesuai kode acuan Modul 06 agar tidak menyimpang dari implementasi praktikum; sebagai catatan perbaikan UX di pengembangan berikutnya, cukup menambahkan `allowed = true` pada cabang `if (notifier.allowed())` sebelum memanggil `vm.saveSettings(s.copy(notifications = true))`.
