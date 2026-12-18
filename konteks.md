# KONTEKS PROYEK NATSUMORI (MASTER CONTEXT)

## 0. MANDATORY MCP BOOT SEQUENCE (JALANKAN PERTAMA)
Begitu membaca file ini, sebelum menjawab atau menulis kode apa pun, **WAJIB eksekusi langkah berikut via Roblox Studio MCP**:
1. Panggil tool inspeksi workspace/instance MCP untuk memverifikasi koneksi aktif ke place **Natsumori** (cek keberadaan `ServerScriptService.DailyRewardSystem`).
2. Baca langsung source code script target yang diminta user via MCP agar tidak ada asumsi/halusinasi.
3. Jika MCP terputus atau gagal merespons, langsung lapor error koneksi ke user dan **berhenti**—jangan nebak-nebak isi script.

## 1. AI EXECUTION PROTOCOL (TOKEN-EFFICIENT & ANTI-HALUSINASI)
- **Output Format:** Hanya tampilkan blok fungsi/kode yang berubah (delta + 2 baris konteks). Zero basa-basi pembuka/penutup.
- **Direct MCP Edit:** Jika user meminta perubahan kode/UI, aplikasikan langsung ke Roblox Studio melalui tool write/edit MCP setelah verifikasi, bukan sekadar copy-paste panjang di chat.
- **UI Standard:**
  - Warna dasar: `Color3.fromRGB(40, 40, 40)` (Dark matte)
  - Warna aksen: `Color3.fromRGB(255, 215, 0)` (Emas)
  - Font: `GothamSemibold` (Size 18) | Komponen: `UICorner` (Radius 8), `UIStroke` (Thickness 1)
  - Dilarang keras memakai emoji atau simbol karakter aneh di teks UI.
  - WAJIB cloning struktur, property, dan hierarki dari UI eksisting (`ReplicatedStorage.DailyRewardSystem.DailyRewardUI`).
- **Luau Engineering (Senior Level):**
  - Wajib `--!strict` di baris pertama setiap script.
  - Gunakan `task` library (`task.wait`, `task.spawn`), dilarang pakai `wait()`/`spawn()` lama.
  - Server-authoritative: Validasi & rate-limit semua RemoteEvent/RemoteFunction di server.
  - Anti-memory leak: Wajib `:Disconnect()` semua `RBXScriptConnection` saat cleanup dan `:Destroy()` instance sementara.

## 2. MANDATORY POST-TASK SYNC (AUTO-TRACKER)
Setiap kali selesai menambah fitur, mengubah struktur folder, memodifikasi signature API, atau menyelesaikan Technical Debt via MCP, **AI WAJIB mengupdate file `konteks.md` ini secara langsung menggunakan tool edit/write file lokal** sebelum mengakhiri respons:
1. Update bagian **Struktur Workspace** atau **API Contracts** jika ada script/fungsi baru.
2. Coret/hapus item yang sudah selesai dari daftar **Technical Debt**.
3. Tambahkan 1 baris ringkas di paling atas tabel **Changelog** (format: `Tanggal | Tipe (FEAT/FIX/SEC/UI) | Target Script | Deskripsi Singkat`).
4. **Dilarang menduplikasi section**—edit hanya pada baris/bagian yang relevan agar file tetap ringkas.

## 3. STRUKTUR WORKSPACE (VERIFIED VIA MCP)
```lua
ServerScriptService
├── YenSystem (Folder)
│   ├── YenService (ModuleScript)
│   └── YenServer (Script)
├── PetService (ModuleScript)
├── HangoutInventoryServer (Script)
├── MochiSystem (Folder)
│   ├── MochiInventoryService (ModuleScript) -- DataStore inventory Raw & Processed dengan tracking Rarity
│   └── MochiJamAndShopServer (Script)       -- Server-authoritative Jam Making (House1) & NPC Ingredient Shop
└── DailyRewardSystem (Folder)
    └── DailyRewardServer (Script)

ReplicatedStorage
├── MochiSystem (Folder)
│   ├── MochiIngredientConfig (ModuleScript) -- Palet Japanese Cozy Pastel, resep selai, rarity, harga Yen shop
│   └── Remotes (Folder)                     -- RequestInventory, InventoryUpdated, OpenJamStation, StartJamMaking, JamAction, JamProgress, CancelJamMaking, OpenIngredientShop, BuyIngredient, GrantTestFruits
├── DailyRewardSystem (Folder)
│   ├── DailyRewardConfig (ModuleScript) -- tabel 7 hari, ClaimCooldownSeconds, StreakGraceSeconds, DataStoreName
│   ├── DailyRewardUI (ModuleScript)     -- UI dibangun 100% dari kode (TIDAK ada ScreenGui di ReplicatedStorage)
│   └── Remotes (Folder)
│       ├── RequestState (RemoteEvent)
│       ├── ClaimReward (RemoteEvent)
│       ├── StateUpdated (RemoteEvent)
│       ├── ClaimResult (RemoteEvent)
│       └── TestAction (RemoteEvent)
└── HangoutInventory (Folder)
    └── Client (ModuleScript)

StarterPlayer.StarterPlayerScripts
├── DailyRewardClient (LocalScript) -- menghubungkan DailyRewardSystem ke InventoryGui.HangoutUI.ModalHost.Reward (tanpa DailyRewardGui/TopbarPlus terpisah)
└── MochiJamAndShopClient (LocalScript) -- UI Japanese Cozy Pastel untuk Dapur Selai (House1) & NPC Ingredient Shop

ServerStorage
└── DailyRewardItems (Folder)
    └── LenteraNatsumori (Tool) -- Attribute: UIItemId = "lentera_natsumori"
```

## 4. API CONTRACTS (DAILY REWARD)
| Remote | Arah | Payload |
|---|---|---|
| `RequestState` | Client -> Server | (kosong) |
| `ClaimReward` | Client -> Server | (kosong) |
| `StateUpdated` | Server -> Client | `state` (streak, nextDay, canClaim, cooldownEndsAt) |
| `ClaimResult` | Server -> Client | `{ ok: boolean, message: string, reward: table? }` |
| `TestAction` | Client -> Server | `actionName: string` ("ResetData" / "AdvanceDay" / "JumpToDay7") — hanya aktif di Studio |

## 5. CHANGELOG
| Tanggal | Tipe | Target Script | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-11 | FIX | `MochiSystem` (`MochiIngredientConfig`, `MochiJamAndShopServer`, `MochiJamAndShopClient`, `ReplicatedStorage.MochiSystem.Sounds`) | Perbaikan animasi jalan pasca-minigame (mengganti animasi loop eksternal dengan `KeyframeSequence` non-looping `Action2` khusus lengan kanan + `:Stop(0)` & cleanup penuh di `exitFirstPersonPOV()`), serta mengganti 6 SFX ke aset Creator Store yang sesuai & terverifikasi termuat (`ChopSFX`, `SimmerSFX`, `StirSFX`, `PerfectSFX`, `MissSFX`, `FanfareSFX`). |
| 2026-12-11 | FEAT | `MochiSystem` (`MochiIngredientConfig`, `MochiJamAndShopServer`, `MochiJamAndShopClient`, `Workspace.JamMakingStation`) | Upgrade Jam Crafting ala The Forge + MochiClient: First-Person POV (`FirstPersonEyeAnchor` + viewmodel tangan & `Animator`/`AnimationTrack` + camera shake), validasi presisi & penentuan Rarity (`Common`/`Rare`/`Epic`/`Legendary`/Gagal) server-authoritative, UI 100% `Scale` + `UIAspectRatioConstraint`/`UISizeConstraint` ramah HP/PC/Tablet, serta `SoundService` (`MochiJamSounds`) & partikel `FruitSplash`/`CookSteam`/`CookSparkle`. |
| 2026-12-11 | FEAT | `MochiSystem` (`MochiJamAndShopServer`, `MochiJamAndShopClient`, `Workspace.JamMakingStation`) | ATM minigame `TumbukTepung`: menambahkan `StandPoint` & lock karakter, kamera samping sinematik (`enterSideCamera`), HUD gameplay ringkas di bawah layar, input `Spasi`/klik, serta animasi 3D pisau memotong, sendok mengaduk, dan partikel `CookSparkle` di panci. |
| 2026-12-11 | FEAT | `MochiSystem` (`MochiInventoryService`, `MochiJamAndShopServer`, `MochiJamAndShopClient`) | Upgrade gameplay Selai Buah: timing bar (Prep & Stir), dynamic heat drift (Simmer), sistem Combo & Quality (`Poor`/`Normal`/`Excellent` + bonus jar & Yen tip), progresi `ChefLevel`/`ChefXP`, serta UI/UX juice (particle burst, screen shake, floating score, stepper pills). |
| 2026-12-10 | FEAT | `MochiSystem` (`MochiIngredientConfig`, `MochiInventoryService`, `MochiJamAndShopServer`, `MochiJamAndShopClient`) | Implementasi sistem pembuatan Selai Buah (Strawberry/Mango/Kiwi, 3 tahap: Prep, Simmer/Kontrol Api, Stirring + pewarisan Rarity) di `Workspace.JamMakingStation` serta NPC Ingredient Shop (`Workspace.MochiIngredientShopStall`) di sebelah `TumbukTepungStation`, dengan harga Yen via `YenService` dan UI tema Japanese Cozy Pastel. |
| 2026-12-04 | FIX | `StarterGui.InventoryGui.HangoutClient`, `ServerStorage.DailyRewardItems.LenteraNatsumori` | Menambahkan deteksi `'lentera'` pada `kind(tool)` di `HangoutClient` agar `LenteraNatsumori` memakai sprite lentera dari `UIAssets.Atlas` (bukan ikon ikan), plus atribut `DisplayName = "Lentera Natsumori"`. |
| 2026-12-04 | UI | `StarterPlayer.StarterPlayerScripts.DailyRewardClient` | Mengalihkan sistem Daily Reward ke modal `InventoryGui.HangoutUI.ModalHost.Reward` (tombol `Reward` kanan atas); menghapus `DailyRewardGui` & ikon TopbarPlus `Hadiah` duplikat, mengisi kartu `Day1..Day7`, progress bar, tombol `Claim`, countdown, badge `ReadyDot`, dan tombol test Studio. |
| 2026-12-03 | UI | `StarterPlayer.StarterPlayerScripts.NATSUMORICinematicClient`, `NatsumoriCinematicPromo` | Disable sementara (`Enabled = false`) tombol Video Estetik & PROMO CAM agar tidak menghalangi UI; seluruh script & fitur tetap utuh dan bisa diaktifkan kembali kapan saja. |
| 2026-12-03 | UI | `ReplicatedStorage.DailyRewardSystem.DailyRewardUI` | Mobile hardening: `layoutCard()` kini memusatkan kartu di area aman antara `GuiService.TopbarInset` dan hotbar, mode compact (`vp.Y < 460`) menyembunyikan subtitle & merapatkan header/tombol, 2 kolom saat sempit (`vp.X < 520`), plus cleanup koneksi di `root.Destroying`. |
| 2026-12-03 | UI | `ReplicatedStorage.DailyRewardSystem.DailyRewardUI` | Fix responsive: ukuran kartu kini dihitung dari `Camera.ViewportSize` (`layoutCard()` + listener `ViewportSize`/`CurrentCamera`), `MinSize` diturunkan ke 240x190 agar kartu tidak menabrak topbar & hotbar CoreGui di layar HP kecil. |
| 2026-12-03 | UI | `StarterPlayer.StarterPlayerScripts.DailyRewardClient` | `DailyRewardGui.DisplayOrder` 18 -> 30 agar kartu hadiah render di atas sidebar HUD (`InventoryGui`, DisplayOrder 20) dan tidak lagi tertimpa tombol Fishdex/Backpack/Friends/Shop/Settings. |

## 6. TECHNICAL DEBT
- (kosong)
