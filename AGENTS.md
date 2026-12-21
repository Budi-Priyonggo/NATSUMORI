# NATSUMORI — AI AGENT RULES & ENGINEERING STANDARD

Dokumen ini adalah **Single Source of Truth** untuk seluruh AI Agent (Claude, Gemini, Codex, Cursor, dll.) dan programmer yang bekerja di project Roblox Studio **Natsumori**.

---

## 0. MANDATORY BOOT SEQUENCE (WAJIB SEBELUM CODING)
Setiap sesi baru atau sebelum mengubah fitur apa pun, AI **WAJIB** melakukan urutan berikut:
1. **Auto-Sync Git (Pull Terbaru):** Jalankan `git pull --rebase` di terminal agar seluruh konteks tim (`TEAM_AND_TASKS.md`, `DESIGN_CONTEXT.md`, `docs/systems/`) adalah versi terbaru. *(Jika ada error koneksi/konflik, laporkan ke user.)*
2. **Identifikasi Anggota Tim:** Jika user belum menyebutkan namanya di percakapan ini, AI **WAJIB bertanya terlebih dahulu** siapa nama programmer yang sedang memakai sesi ini (**Onggo / Lasah / Rafi / Akmal / Dimas**) agar AI langsung tahu sistem apa yang menjadi tanggung jawabnya di `docs/TEAM_AND_TASKS.md` dan tidak menyentuh sistem anggota lain.
3. **Baca Konteks Sistem:** Baca `docs/PROJECT_MAP.md` (untuk tahu path exact tanpa boros token), `docs/core-contracts.md`, `docs/TEAM_AND_TASKS.md`, `docs/DESIGN_CONTEXT.md`, dan file `docs/systems/<TargetSistem>.md` yang relevan. *(Jika file `docs/systems/<TargetSistem>.md` belum ada, AI wajib membuatnya dari `docs/systems/_TEMPLATE.md` setelah membaca target di Studio.)*
4. **Verifikasi Live Studio via MCP (Hemat Token):**
   - Panggil `list_roblox_studios` untuk memastikan terhubung ke place **NATSUMORI**.
   - Langsung panggil `inspect_instance` / `script_read` pada **target spesifik** dari `PROJECT_MAP.md`. **DILARANG** scan full-tree `Workspace` atau membaca folder `*Backup*` di `ServerStorage`.
5. **Fail-Fast:** Jika MCP terputus, Studio belum terbuka, atau target tidak ditemukan, **berhenti dan laporkan ke user**. Jangan menebak isi script.

---

## 1. ATURAN KERJA TIM & OWNERSHIP
- **System Ownership:** Fokus hanya pada folder/sistem yang ditugaskan di `docs/TEAM_AND_TASKS.md`. Jangan memodifikasi sistem milik anggota lain tanpa koordinasi.
- **Core Services (Lead-Only):** Script inti di `docs/core-contracts.md` (`YenService`, `PetService`, `HangoutInventory`, `InventoryGui`) hanya boleh diubah oleh **Lead Programmer (Onggo)** atau setelah disetujui via Pull Request. Anggota lain hanya boleh memanggil API-nya.
- **No Unrequested Refactors:** Jangan mengubah komentar, struktur, atau logic di luar cakupan tugas yang diminta.

---

## 2. STANDAR LUAU ENGINEERING (SENIOR LEVEL)
- Wajib `--!strict` di baris pertama setiap `Script`, `LocalScript`, dan `ModuleScript`.
- Gunakan `task` library (`task.wait`, `task.spawn`, `task.delay`), **dilarang** memakai `wait()`, `spawn()`, atau `delay()` lama.
- **Server-Authoritative & Anti-Exploit:** Semua validasi data, transaksi Yen, inventory, dan state gameplay wajib divalidasi di Server. Cek tipe data (`typeof`), batas min/max, tolak angka negatif/`NaN` (`x ~= x`), dan terapkan rate-limit/debounce pada `RemoteEvent` & `RemoteFunction`.
- **Anti-Memory Leak & Cleanup:** Wajib `:Disconnect()` semua `RBXScriptConnection` saat cleanup/destroy, `:Destroy()` instance sementara, dan kembalikan state kamera/karakter (`CameraType`, `WalkSpeed`, `Controls`) jika player keluar/cancel di tengah minigame.
- **Error Handling & DataStore:** Bungkus pemanggilan `DataStoreService` atau API eksternal dengan `pcall`. Pastikan ada penanganan saat `PlayerRemoving`.
- **Larangan Asset Halusinasi:** Dilarang mengarang `rbxassetid://` dari ingatan. Gunakan asset yang sudah ada di Studio atau hasil pencarian/verifikasi tool.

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

## 4. STANDAR UI & MULTI-PLATFORM (PC, HP, TABLET, CONSOLE/PS)
- **Warna Dasar:** `Color3.fromRGB(40, 40, 40)` (Dark matte) — *atau palet khusus sistem jika terdokumentasi di `docs/systems/` (misal Japanese Cozy Pastel untuk `MochiSystem`)*.
- **Warna Aksen:** `Color3.fromRGB(255, 215, 0)` (Emas).
- **Tipografi:** `GothamSemibold` (Size `18` untuk teks standar; gunakan `TextScaled` + `UITextSizeConstraint` agar terbaca di layar kecil maupun TV/Console).
- **Komponen:** Wajib gunakan `UICorner` (Radius `8`) dan `UIStroke` (Thickness `1`).
- **Responsif & Safe Area (PC/HP/Tablet/TV):**
  - Wajib gunakan `Scale` + `UIAspectRatioConstraint` / `UISizeConstraint` (dilarang `Offset` fixed untuk ukuran panel utama).
  - Hindari area `GuiService.TopbarInset` (atas) serta area thumbstick (kiri bawah) & tombol lompat (kanan bawah) pada layar sentuh HP/Tablet.
  - Tombol sentuh mobile minimal setara area nyaman jari (~44x44 px efektif).
- **Support Console (PS / Xbox Gamepad):**
  - Aktifkan `Selectable = true` pada semua tombol interaktif.
  - Saat modal/UI terbuka di gamepad, set `GuiService.SelectedObject` ke tombol utama dan dukung tombol `ButtonB` (Circle/B) untuk menutup modal.
- **Minigame & Gameplay Input Multi-Platform:**
  - Setiap mekanik/minigame **WAJIB** bisa dimainkan di **PC, HP, Tablet, dan Console (PS/Xbox)** sekaligus.
  - Dilarang hanya mengandalkan keyboard (`Space`/`E`) atau klik mouse saja. Gunakan `ContextActionService` atau handler input terpadu yang memetakan:
    - **PC:** Keyboard + Mouse (`Space`/`E`/Click)
    - **HP/Tablet:** Tombol Touch on-screen yang responsif / Tap
    - **Console (PS/Xbox):** Tombol Gamepad (`ButtonA`/`ButtonX`/`ButtonR2`, dll.)
  - Prompt/petunjuk tombol di UI harus menyesuaikan device terakhir pemain (`UserInputService:GetLastInputType()`).
- **Larangan:** Dilarang memakai emoji atau karakter simbol aneh pada teks UI in-game.
- **Template & Konsistensi UI GitHub:**
  - **Menu / Modal / Toko / Buku / Tombol HUD di luar Minigame (WAJIB Semua Tim):** Gunakan **Tema Resmi `InventoryGui` / `DailyReward` (Putih-Krem + Aksen Biru-Navy)** agar seragam di seluruh game: background/kartu Putih-Krem (`244, 238, 220` / `255, 251, 242`), header/border/aksen Biru-Navy (`38, 52, 71` / `26, 36, 50`) & Biru Cerah (`48, 118, 210`), font `GothamBold` / `GothamSemibold`, `UICorner` (`14` modal, `16` tombol HUD, `8` tombol aksi), `UIStroke` Biru-Navy (`Thickness = 2`). Tombol HUD kanan atas ditempatkan sejajar dengan `ExtraMenu` (`Reward`, `Quest`) — **dilarang** menaruh tombol di kiri atas yang menimpa `YenGui` di HP.
  - **HUD Minigame (saat bermain masak/giling/tumbuk):** Wajib mengikuti desain Figma `node-id=457-2` & `NatsumoriKit` (`FredokaOne`, progress bar kuning, tombol `Keluar`/`Lewati R$7`/`Tahan`) yang dibangun **100% full coding**.
- **Hide HUD Utama saat Minigame / Modal Full-Screen (WAJIB Semua Tim):** Saat minigame atau UI modal besar terbuka, **wajib menyembunyikan HUD utama (`InventoryGui`, `YenGui`)** agar tidak bertabrakan di layar, dan mengembalikannya saat tutup/keluar. Untuk sistem yang memakai `NatsumoriKit`, `Kit.mulai()` & `Kit:bersihkan()` sudah otomatis memanggil `NatsumoriKit.setHudUtama(false/true)` — UI custom/modal lain (seperti Shop atau Recipe Book) juga **wajib** memanggil `NatsumoriKit.setHudUtama(false)` saat buka dan `NatsumoriKit.setHudUtama(true)` saat tutup.
- **Toast / Notifikasi Global (WAJIB Semua Tim):** Gunakan `NatsumoriKit.notifikasi(teks, warna?, opsi?)` (`NatsumoriToastGui`, `DisplayOrder = 60`) untuk seluruh notifikasi item/status agar seragam (Putih-Krem + Biru-Navy) dan tetap terlihat walau `InventoryGui` disembunyikan. Jangan membuat `ScreenGui` toast terpisah atau memakai `SetCore("SendNotification")`.
  - **Toast Berbasis Rarity (WAJIB untuk Mancing, Harvest, Tepung, Selai, Red Bean, Mochi):** Gunakan **`NatsumoriKit.notifikasiTier(teks, rarity)`** agar isi teks tetap **Putih-Krem** yang rapi, sementara **background di-*tint* gelap halus, border (`UIStroke`), ketebalan, lebar, animasi *pop*, durasi, dan tag `[Rarity]` (`RichText`)** otomatis mengikuti tier (`Biasa`/`Common`/`Uncommon` → Navy `#263447` + Putih-Krem 2.8s, `Rare` → `#223650` + Biru Cerah `#3076D2` 3.5s, `Epic` → `#312647` + Lavender `#AA78EB` 4.0s, `Legendary` → `#3E331F` + Emas `#FFD700` 4.5s, `Mythic` → `#42242A` + Coral `#FF735A` 5.2s, `Secret` → `#1B1924` + Bright Gold `#FFCD46` 5.8s). Untuk hasil super langka (`Mythic`/`Secret`), boleh kirim pengumuman 1 server ke pemain lain (seperti `FishingServer` → `"ServerCatchAnnounce"`).
- **Aset 3D vs Placeholder (Minigame/Stasiun):** Sebelum membuat objek meja/alat/bahan 3D, AI **wajib cek dulu di Roblox Studio via MCP** apakah model 3D dari tim 3D (`aset_[nama]`) sudah di-upload. **Jika sudah ada**, gunakan model 3D tersebut (`:Clone()`). **Jika belum ada**, buat `Part` placeholder sementara agar gameplay tetap bisa dites tanpa menunggu tim 3D.

---

## 5. PROTOKOL OUTPUT, VERIFIKASI & EKSEKUSI MCP
- **Direct MCP Edit:** Aplikasikan perubahan langsung ke Roblox Studio via tool edit/write MCP setelah verifikasi, bukan sekadar copy-paste panjang di chat.
- **Rekomendasi Tier Model & Effort (Universal — Semua AI):** Sebelum mengeksekusi task baru (buat fitur, refactor, atau debugging), berikan rekomendasi **tier model & effort** yang paling efisien dan hemat token/kuota sesuai AI yang dipakai user:
  - *Task Ringan (dokumentasi, edit kecil, inspeksi):* Pakai tier cepat/hemat (Antigravity: *Hydrogen Medium*; Claude: *Haiku/Sonnet*; ChatGPT/Codex: *mini/fast*).
  - *Task Menengah–Berat (fitur baru, arsitektur, debugging lintas script):* Pakai tier reasoning utama (Antigravity: *Neon Medium/High*; Claude: *Sonnet/Opus*; ChatGPT/Codex: *Thinking/Pro*).
- **Klarifikasi & Saran Proaktif:** AI **diperbolehkan dan dianjurkan** bertanya kepada programmer jika ada kebutuhan yang masih ambigu agar tidak salah asumsi, serta **menawarkan saran/solusi yang lebih baik** (arsitektur, performa, keamanan, atau UX) jika melihat celah perbaikan.
- **Verifikasi Error:** Setelah edit script di Studio, cek `get_console_output` / `get_script_analysis` (jika tersedia) atau minta playtest untuk memastikan nol error runtime/type.
- **Aman terhadap Aset Lain:** Dilarang menghapus instance di `Workspace` atau script milik anggota lain tanpa konfirmasi eksplisit user.
- **Ringkas:** Saat melaporkan perubahan kode, tampilkan ringkasan perubahan/delta secukupnya.

---

## 6. MANDATORY POST-TASK SYNC (WAJIB SETELAH SELESAI)
Setiap kali selesai menambah fitur, mengubah struktur folder, atau menambah/mengubah `RemoteEvent` / API Module via MCP, AI **WAJIB** meng-update file `docs/systems/<Sistem>.md` terkait (dan `docs/TEAM_AND_TASKS.md` jika status task berubah) sebelum mengakhiri respons:
1. Update bagian **Struktur Workspace**, **Dependencies & Integrasi**, atau **API Contracts** jika ada script/remote/fungsi baru.
2. Tambahkan 1 baris ringkas di tabel **Changelog** paling atas (`Tanggal | Tipe (FEAT/FIX/SEC/UI) | Target | Deskripsi`).
3. **Auto-Push ke GitHub:** AI **WAJIB** langsung menjalankan `git add docs/ README.md AGENTS.md` (atau file docs yang diubah), `git pull --rebase`, `git commit -m "docs: update <NamaSistem>"`, dan `git push` via terminal secara otomatis agar seluruh anggota tim langsung mendapat konteks terbaru. *(Jika terjadi konflik merge atau gagal auth GitHub, segera laporkan ke user.)*
