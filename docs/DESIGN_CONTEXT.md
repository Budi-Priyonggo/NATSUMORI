# NATSUMORI — OVERALL DESIGN & UI CONTEXT

> **Untuk AI Agent:** Dokumen ini berisi konteks keseluruhan proyek (arahan UI/UX, tema visual, dan desain game lintas tim) yang dikelola oleh **Lead Programmer (Onggo)**. Ikuti arahan ini saat membuat atau memodifikasi fitur/UI baru.

---

## 1. Gambaran Umum Game
- **Judul Place:** `NATSUMORI [SUARA🎙️]`
- **Genre:** Social Hangout & Cozy Japanese Village (memancing, membuat mochi/selai, origami, minigame sosial, pet, dan ekonomi Yen).
- **Platform Target:** PC, Mobile (HP/Tablet), dan Console (PS/Xbox). Semua UI dan kontrol minigame wajib mendukung keempat platform tersebut.

---

## 2. Arahan Tim UI & Visual
- **UI Utama (`InventoryGui`):**
  - Menggunakan `StarterGui.InventoryGui.HangoutUI.ModalHost` sebagai wadah modal utama agar menu baru tidak bertabrakan dengan sidebar HUD (`Fishdex`, `Backpack`, `Friends`, `Shop`, `Settings`).
  - `DisplayOrder` harus mengikuti Registry di [core-contracts.md](core-contracts.md).
- **Tema Standar Menu, Toko, Modal & Tombol HUD (Semua Tim):** Putih-Krem (`244, 238, 220` / `255, 251, 242`) + Aksen Biru-Navy (`38, 52, 71` / `26, 36, 50`) & Biru Cerah (`48, 118, 210`) dengan font `GothamBold` / `GothamSemibold`, menyamakan `StarterGui.InventoryGui` (`Reward`, `Quest`, `ModalHost`) dan `DailyReward`. Tombol HUD ditempatkan sejajar di `ExtraMenu` kanan atas agar tidak menimpa `YenGui` di layar HP.
- **Tema Khusus:** Sistem bertema cozy/kuliner seperti `MochiSystem` menggunakan palet *Japanese Cozy Pastel* (terdokumentasi di `MochiIngredientConfig`).
- **Standar Visual & UX Minigame Kuliner (Figma `Mini Game Mochi` — `node-id=457-2`):**
  - **Referensi Figma:** [Map-Hangout (`node-id=457-2`)](https://www.figma.com/design/tr79t8yoOuu0bi6Ns1fWEd/Map-Hangout?node-id=457-2)
  - **Tipografi & Palet Warna Figma:** Font **`FredokaOne`** (putih, garis tepi hitam); palet warna `#805039`, `#E9C7A8`, `#593522`, `#B51F2B`, `#D98289`, `#D98D00`.
  - **Layout HUD Seragam:**
    - Tengah atas: judul langkah + 1 kalimat instruksi + progress bar kuning berlatar hitam.
    - Kanan atas: tombol merah `"Keluar"` & tombol oranye `"Lewati R$7"`.
    - Tengah bawah: tombol hijau `"Tahan untuk ..."` (khusus langkah aduk/giling).
  - **Aturan Interaksi & Kamera:** Kamera top-down sedikit miring; hanya **1 objek aktif per langkah** (sorotan kuning + panah kuning melengkung); wajib mendukung PC (klik/tarik/putar), Mobile (tap/drag/tahan tombol hijau), dan Console. Detail alur lihat [MochiProductionChain.md](systems/MochiProductionChain.md).

---

## 3. Catatan Lintas Sistem (Untuk Diketahui Semua Programmer)
- **Mata Uang Tunggal:** Semua transaksi ekonomi wajib memakai `YenService` (`ServerScriptService.YenSystem.YenService`).
- **Pembagian Area Kuliner:**
  - `MochiSystem`: Pembuatan Selai Buah (`JamMakingStation` di House1) + NPC Ingredient Shop (`MochiIngredientShopStall`).
  - `MochiMaking`: Kebun Mochi (`MochiGarden`) + stasiun pengolahan Mochi (`Alat Mochi`).
  - `GilingTepung`: Panen gandum (`Tanaman Gandum`) & penggilingan tepung (`GilinganTepung`).
