# NATSUMORI — AI AGENT RULES & ENGINEERING STANDARD

Dokumen ini adalah **Single Source of Truth** untuk seluruh AI Agent (Claude, Gemini, Codex, Cursor, dll.) dan programmer yang bekerja di project Roblox Studio **Natsumori**.

---

## 0. MANDATORY BOOT SEQUENCE (WAJIB SEBELUM CODING)
Setiap sesi baru atau sebelum mengubah fitur apa pun, AI **WAJIB** melakukan urutan berikut:
1. **Baca Konteks Sistem:** Baca `docs/PROJECT_MAP.md` (untuk tahu path exact tanpa boros token), `docs/core-contracts.md`, dan file `docs/systems/<TargetSistem>.md` yang relevan.
2. **Verifikasi Live Studio via MCP (Hemat Token):**
   - Panggil `list_roblox_studios` untuk memastikan terhubung ke place **NATSUMORI**.
   - Langsung panggil `inspect_instance` / `script_read` pada **target spesifik** dari `PROJECT_MAP.md`. **DILARANG** scan full-tree `Workspace` atau membaca folder `*Backup*` di `ServerStorage`.
3. **Fail-Fast:** Jika MCP terputus, Studio belum terbuka, atau target tidak ditemukan, **berhenti dan laporkan ke user**. Jangan menebak isi script.

---

## 1. ATURAN KERJA TIM & OWNERSHIP
- **System Ownership:** Fokus hanya pada folder/sistem yang ditugaskan. Jangan memodifikasi sistem milik anggota lain tanpa koordinasi.
- **Core Services (Lead-Only):** Script inti di `docs/core-contracts.md` (`YenService`, `PetService`, `HangoutInventory`, `InventoryGui`) hanya boleh diubah oleh **Lead Programmer** atau setelah disetujui via Pull Request. Anggota lain hanya boleh memanggil API-nya.
- **No Unrequested Refactors:** Jangan mengubah komentar, struktur, atau logic di luar cakupan tugas yang diminta.

---

## 2. STANDAR LUAU ENGINEERING (SENIOR LEVEL)
- Wajib `--!strict` di baris pertama setiap `Script`, `LocalScript`, dan `ModuleScript`.
- Gunakan `task` library (`task.wait`, `task.spawn`, `task.delay`), **dilarang** memakai `wait()`, `spawn()`, atau `delay()` lama.
- **Server-Authoritative:** Semua validasi data, transaksi Yen, inventory, dan state gameplay wajib divalidasi di Server. Terapkan rate-limit/debounce pada `RemoteEvent` & `RemoteFunction`.
- **Anti-Memory Leak:** Wajib `:Disconnect()` semua `RBXScriptConnection` saat cleanup/destroy dan `:Destroy()` instance sementara yang dibuat di runtime.
- **Error Handling:** Bungkus pemanggilan `DataStoreService` atau API eksternal dengan `pcall`.

---

## 3. STANDAR PENAMAAN (NAMING CONVENTION)
- **Services, Folders, Modules, RemoteEvents:** `PascalCase` (contoh: `DailyRewardServer`, `MochiInventoryService`, `ClaimReward`).
- **Variabel & Fungsi Lokal:** `camelCase` (contoh: `playerData`, `calculateReward()`).
- **Konstanta:** `UPPER_SNAKE_CASE` (contoh: `MAX_STREAK_DAYS`, `CLAIM_COOLDOWN`).
- **Suffix Baku:**
  - `*Server` → `Script` di `ServerScriptService`
  - `*Service` → `ModuleScript` logic server di `ServerScriptService`
  - `*Client` → `LocalScript` di `StarterPlayerScripts` / `StarterGui`
  - `*Config` → `ModuleScript` konfigurasi data di `ReplicatedStorage`
  - `*UI` → `ModuleScript` builder UI di `ReplicatedStorage`

---

## 4. STANDAR UI (NATSUMORI THEME)
- **Warna Dasar:** `Color3.fromRGB(40, 40, 40)` (Dark matte) — *atau palet khusus sistem jika terdokumentasi di `docs/systems/` (misal Japanese Cozy Pastel untuk `MochiSystem`)*.
- **Warna Aksen:** `Color3.fromRGB(255, 215, 0)` (Emas).
- **Tipografi:** `GothamSemibold` (Size `18` untuk teks standar).
- **Komponen:** Wajib gunakan `UICorner` (Radius `8`) dan `UIStroke` (Thickness `1`).
- **Responsif:** Gunakan `Scale` + `UIAspectRatioConstraint` / `UISizeConstraint` agar aman di PC, Tablet, dan HP (hindari menabrak `GuiService.TopbarInset` dan hotbar).
- **Larangan:** Dilarang memakai emoji atau karakter simbol aneh pada teks UI in-game.
- **Template:** Untuk modal/UI standar, clone struktur dan properti dari UI eksisting (`ReplicatedStorage.DailyRewardSystem.DailyRewardUI` atau `StarterGui.InventoryGui`).

---

## 5. PROTOKOL OUTPUT & EKSEKUSI MCP
- **Direct MCP Edit:** Aplikasikan perubahan langsung ke Roblox Studio via tool edit/write MCP setelah verifikasi, bukan sekadar copy-paste panjang di chat.
- **Ringkas:** Saat melaporkan perubahan kode, tampilkan ringkasan perubahan/delta secukupnya.

---

## 6. MANDATORY POST-TASK SYNC (WAJIB SETELAH SELESAI)
Setiap kali selesai menambah fitur, mengubah struktur folder, atau menambah/mengubah `RemoteEvent` / API Module via MCP, AI **WAJIB** meng-update file `docs/systems/<Sistem>.md` terkait sebelum mengakhiri respons:
1. Update bagian **Struktur Workspace** atau **API Contracts** jika ada script/remote/fungsi baru.
2. Tambahkan 1 baris ringkas di tabel **Changelog** paling atas (`Tanggal | Tipe (FEAT/FIX/SEC/UI) | Target | Deskripsi`).
3. Ingatkan user untuk melakukan `git add`, `git commit`, dan `git push` agar anggota tim lain mendapat konteks terbaru.
