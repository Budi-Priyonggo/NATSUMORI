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
- **Tema Standar:** Dark matte (`40, 40, 40`) + aksen Emas (`255, 215, 0`) dengan font `GothamSemibold`.
- **Tema Khusus:** Sistem bertema cozy/kuliner seperti `MochiSystem` menggunakan palet *Japanese Cozy Pastel* (terdokumentasi di `MochiIngredientConfig`).
- *(Catatan tambahan dari Tim UI / Desain akan ditambahkan di bagian ini oleh Lead.)*

---

## 3. Catatan Lintas Sistem (Untuk Diketahui Semua Programmer)
- **Mata Uang Tunggal:** Semua transaksi ekonomi wajib memakai `YenService` (`ServerScriptService.YenSystem.YenService`).
- **Pembagian Area Kuliner:**
  - `MochiSystem`: Pembuatan Selai Buah (`JamMakingStation` di House1) + NPC Ingredient Shop (`MochiIngredientShopStall`).
  - `MochiMaking`: Kebun Mochi (`MochiGarden`) + stasiun pengolahan Mochi (`Alat Mochi`).
  - `GilingTepung`: Panen gandum (`Tanaman Gandum`) & penggilingan tepung (`GilinganTepung`).
