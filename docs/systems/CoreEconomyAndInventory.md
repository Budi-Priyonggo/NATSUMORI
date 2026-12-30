# SYSTEM: CoreEconomyAndInventory (YenSystem, HangoutInventory, BERGAULShops, Leaderboard)

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Lead-Only)

---

## 1. Struktur Workspace
```text
ServerScriptService
├── YenSystem (Folder)
│   ├── YenService (ModuleScript)
│   └── YenServer (Script)
├── HangoutInventoryServer (Script)
├── ItemHoldServer (Script) -- Pegang item produksi (buah/tepung/selai/anko/mochi) langsung di tangan kanan
├── BagVisualService (ModuleScript)
├── BERGAULMerchantServer (Script)
└── PlayTimeLeaderboard (Script)

ReplicatedStorage
├── YenSystem (Folder)
│   └── BalanceChanged (RemoteEvent)
├── HangoutSystem (Folder) -- UIBuilder, UIAssets, ItemAction, ActionResult, InventoryPreferences, dll.
├── HangoutInventory (Folder)
│   └── Client (ModuleScript)
└── BERGAULShops (Folder)
    ├── Catalogue (ModuleScript)
    ├── BagConfig (ModuleScript)
    ├── Request (RemoteFunction)
    ├── Open (RemoteEvent)
    └── BagModels (Folder)

StarterGui / StarterPlayerScripts
├── StarterGui.YenGui (DisplayOrder: 21, YenClient)
├── StarterGui.InventoryGui (DisplayOrder: 20, HangoutClient, InventoryClient, HangoutUI.ModalHost)
├── StarterGui.Shop (DisplayOrder: 0)
└── StarterPlayerScripts.BERGAULMerchantClient (LocalScript)

Workspace
├── Semua Asset.BERGAULMerchants (NPC Merchant dengan ProximityPrompt & Attribute ShopKind)
└── Semua Asset.Asset.Asset Kecil.Leaderboard.leaderboard321
    ├── Meshes/untitled_Cube.0562 (SurfaceGui "PlaytimeBoard" — TOP PLAYTIME)
    └── Meshes/untitled_Cube.056  (SurfaceGui "LevelBoard" — TOP LEVEL oleh LevelSystem.LevelLeaderboard)
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `YenService`, `FishingInventoryService` (dipakai `HangoutInventoryServer` & `BERGAULMerchantServer`), `BERGAULMaintenance.ResetFishing`.
- **DataStore:**
  - `YenService`: `"BERGAUL_Yen_v1"` (key `"Player_" .. UserId`, bypass di Studio dengan saldo awal `100_000_000`).
  - `PlayTimeLeaderboard`: `OrderedDataStore` `"GlobalPlayTime_v1"` (bisa di-override lewat attribute `PlayTimeStoreOverride`).
- **Maintenance Flags (`ReplicatedStorage.BERGAULMaintenance`):** `InventoryActionsEnabled`, `ShopEnabled`.

---

## 3. API Contracts (Remotes / Module Functions)
- **YenService & HangoutInventoryServer:** Lihat detail lengkap di [core-contracts.md](../core-contracts.md).
- **`BERGAULShops.Open` (`Server -> Client`):** `(shopKind: string, token: string, npcPosition: Vector3)`
- **`BERGAULShops.Request` (`RemoteFunction`, `Client -> Server`):** `(action: "State" | "Buy" | "Sell" | "Equip" | "Close", token: string, payload: any)`

---

## 4. Known Issues / TODO
- Perubahan internal pada sistem ini hanya boleh dilakukan oleh Lead Programmer (Onggo).

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-30 | FIX/UI | `HangoutSystem.UIBuilder` | Hilangkan garis potong (*seam*) gelap transparan di bawah topbar Roblox saat modal (`Backpack`/`Reward`/`Quest`/dll.) dibuka dengan memindahkan layer gelap `Overlay` ke `HangoutOverlayGui` (`IgnoreGuiInset = true`, `ScreenInsets = None`, `DisplayOrder = 19`) yang tersinkron ke `root.Overlay.Visible`. |
| 2026-12-30 | UI | `HangoutSystem.UIBuilder` | Samakan font, ukuran, & outline `HUD.Hotbar` utama dengan `HotbarDropBar` saat Backpack dibuka (`Number` `TextSize 16` + stroke `C.Paper`, `Name1..5` `FredokaOne` `TextScaled` `9..14`, tanda `+` `TextSize 45`). |
| 2026-12-30 | UI | `InventoryGui.HangoutClient` | Samakan ukuran (`UIScale`) & `Position` `HotbarDropBar` saat Backpack dibuka dengan `HUD.Hotbar` utama (`syncDropBarToHotbar()`), hapus cap skala `0.46x`, serta sisakan ruang bawah di `layout()` agar panel Backpack tidak bertumpuk di semua resolusi (desktop & mobile portrait). |
| 2026-12-30 | UI | `InventoryGui.{HangoutClient, InventoryClient}` | Nonaktifkan keybind `E` untuk membuka Inventory/Backpack (sisa `B` & tombol HUD), serta perbesar ukuran slot grid Backpack: landscape `5 cols (108x96)` → `4 cols (138x114)`, portrait `4 cols (111x100)` → `3 cols (154x124)`. |
| 2026-12-28 | UI | `InventoryGui.HangoutClient` | Samakan tampilan `HotbarDropBar` persis dengan `HUD.Hotbar` utama (bingkai `C.Navy` + outline `C.Sand` + `Inner` `C.Cream` + `NumberCircle` `A.Number` + font `FredokaOne`), skala kompak `0.46x` (`296x69`, `overlap=false` di bawah Backpack). |
| 2026-12-28 | UI | `InventoryGui.HangoutClient` | Sembunyikan `HUD.Hotbar` utama saat `Backpack` terbuka (digantikan `HotbarDropBar` kompak) dan tampilkan kembali saat `Backpack` ditutup. |
| 2026-12-28 | PERF/UI | `FishingInventoryService`, `HangoutInventoryServer`, `InventoryGui.HangoutClient` | Perkecil `HotbarDropBar` (`0.55x` kompak tanpa judul, `overlap=false` di bawah Backpack), perbesar tombol `X` (`30x30`), hapus tag `AKTIF` (cukup border emas di slot hotbar yang dipegang), serta hilangkan jeda klik `X`/drag dengan `mutateLight` (update in-memory + simpan di write/release berikutnya), cooldown hotbar `0`, dan optimistic update client (`~0.03–0.06s`). |
| 2026-12-28 | UI/FEAT | `InventoryGui.HangoutClient` | `HotbarDropBar` kini selalu tampil saat Backpack dibuka (Backpack digeser ke atas `0.42`): tombol `X` merah per slot untuk kosongkan, drag slot keluar bar = kosongkan / ke slot lain = pindah, klik slot = pakai/pegang. Badge `#1..#5` di slot Backpack untuk item yang ada di hotbar, tag `AKTIF` + border emas di `HUD.Hotbar` untuk item yang sedang dipegang, dan `Atur hotbar…` tanpa pilih item langsung masuk mode kosongkan slot. |
| 2026-12-28 | UI/FIX | `InventoryGui.HangoutClient`, `FishProfile`, `InventoryPreferences` | Set default awal Hotbar Slot 1 = `tool:FishingRod` (slot `2..5` kosong), dan render gambar icon penuh (`artwork` & `renderProdIcon` + `xQty` + warna rarity + `ZIndex` descendant) pada `HotbarDropBar` & `HotbarDragGhost` saat drag & drop item ke hotkeys. |
| 2026-12-28 | FIX | `InventoryGui.HangoutClient`, `FishProfile`, `InventoryPreferences` | Perbaiki 2 bug: (1) pindahkan deklarasi `HotbarDropBar`/drag setelah helper `make`/`round`/`outline` di `HangoutClient` agar Backpack bisa dibuka normal, (2) izinkan prefix `prod:` pada `FishProfile.Validate()` (hilangkan error `InvalidHotbar`) & kosongkan default 5 slot hotbar awal (`{"","","","",""}`) sampai pemain mengisi sendiri. |
| 2026-12-28 | FEAT/UI | `FishingInventoryService`, `HangoutInventoryServer`, `InventoryGui.HangoutClient` | Tambah `SetHotbarProd` (key persisten `prod:<itemId>` di `InventoryHotbar`) agar item `Bahan` & `Olahan` bisa dimasukkan ke hotkey `1..5` + tombol `Atur hotbar…` + **Drag & Drop** dari `Backpack` ke floating `HotbarDropBar` (PC & Mobile touch, highlight border emas saat hover). |
| 2026-12-28 | FEAT | `ServerScriptService.ItemHoldServer`, `HangoutSystem.HoldItemAction`, `InventoryGui.HangoutClient` | Tambah fitur pegang item produksi (Buah, Tepung, Selai, Anko, Mochi, Beras Ketan, Red Bean) langsung di tangan kanan karakter (`HeldProdModel`, auto-scale dari aset 3D tim `Workspace.Asset Minigame` & `ServerStorage.PenggilinganTools`, replikasi server, validasi `NatsumoriServer`, auto-lepas saat stok habis / equip `Tool`). |
| 2026-12-27 | FEAT | `Leaderboard.leaderboard321`, `LevelSystem.LevelLeaderboard` | Aktifkan papan fisik kedua (`Meshes/untitled_Cube.056` @ `247.35, 33.99, 133.03`) sebagai `LevelBoard` (`TOP LEVEL`, `OrderedDataStore` `GlobalLevel_v1`) berdampingan dengan `PlaytimeBoard`, menggantikan placeholder `"Top Rebirths!"`. |
| 2026-12-27 | PERF | `HangoutSystem.{FishingUIAssets, UIAssets}` | Hapus dead module `FishingUIAssets` (`-1,46 MB` join payload; total client source `3,64→2,17 MB`) dan optimasi `decode()` base64 di `UIAssets` memakai `buffer.fromstring` + `bit32` (terverifikasi identik byte-per-byte). |
| 2026-12-27 | FIX | `InventoryGui.{HangoutClient, InventoryClient}` | Blok hotkey buka inventory (`B`/`E`) saat `player:GetAttribute('AdminFlying') == true` agar tidak terbuka diam-diam ketika terbang dan mendadak muncul saat keluar mode terbang (`V`). |
| 2026-12-27 | UI/FIX | `HangoutSystem.UIAssets`, `InventoryGui.HangoutClient` | Tambah `stripWhiteBg()` (flood-fill transparan dari tepi luar) untuk `EditableImage` `Fish`, `Shrimp`, & `Box` agar bebas kotak putih (highlight/mata di dalam ikan tetap utuh), dan perbaiki `detail.TypePill.Type` (`TextScaled`, `UITextSizeConstraint 10..19`) agar label `Uncommon • Ikan` tidak terpotong. |
| 2026-12-26 | FIX | `YenService` | Tambah cabang `RunService:IsStudio()` di `ApplyTransaction()` (update saldo + receipts di memori) agar konsisten dengan `load()`/`save()` dan tidak kick pemain saat transaksi di Studio. |
| 2026-12-21 | FIX | `YenGui`, `Shop` | Audit: disable `StarterGui.YenGui.LocalScript` (`print("Hello world!")`) dan ubah `StarterGui.Shop.ResetOnSpawn = false` agar konsisten dengan `ScreenGui` lain. |
| 2026-12-21 | FEAT | `CoreEconomyAndInventory.md` | Pemetaan awal struktur, dependencies, dan kontrak API dari Roblox Studio via MCP. |
