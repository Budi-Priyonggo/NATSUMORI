# SYSTEM: MochiSystem

**Owner / PIC:** *(Isi nama anggota PIC)*  
**Status:** Active

---

## 1. Struktur Workspace
```text
ServerScriptService
└── MochiSystem (Folder)
    ├── MochiInventoryService (ModuleScript) -- DataStore inventory Raw & Processed dengan tracking Rarity
    └── MochiJamAndShopServer (Script)       -- Server-authoritative Jam Making (House1) & NPC Ingredient Shop

ReplicatedStorage
└── MochiSystem (Folder)
    ├── MochiIngredientConfig (ModuleScript) -- Palet Japanese Cozy Pastel, resep selai, rarity, harga Yen shop
    ├── Sounds (Folder)                      -- ChopSFX, SimmerSFX, StirSFX, PerfectSFX, MissSFX, FanfareSFX
    └── Remotes (Folder)                     -- RequestInventory, InventoryUpdated, OpenJamStation, StartJamMaking, JamAction, JamProgress, CancelJamMaking, OpenIngredientShop, BuyIngredient, GrantTestFruits

StarterPlayer.StarterPlayerScripts
└── MochiJamAndShopClient (LocalScript)      -- UI Japanese Cozy Pastel untuk Dapur Selai (House1) & NPC Ingredient Shop

Workspace
├── JamMakingStation                         -- Stasiun crafting selai (FirstPersonEyeAnchor, StandPoint, partikel)
└── MochiIngredientShopStall                 -- NPC Ingredient Shop di sebelah TumbukTepungStation
```

---

## 2. API Contracts & Integrasi
- **Currency:** Pembelian bahan di `MochiIngredientShopStall` & bonus Yen tip memanggil `YenService` di server.
- **UI Theme:** Menggunakan palet **Japanese Cozy Pastel** dari `MochiIngredientConfig`, 100% `Scale` + `UIAspectRatioConstraint`/`UISizeConstraint`.
- **Remotes (`ReplicatedStorage.MochiSystem.Remotes`):**
  - Inventory: `RequestInventory`, `InventoryUpdated`
  - Jam Crafting: `OpenJamStation`, `StartJamMaking`, `JamAction`, `JamProgress`, `CancelJamMaking`
  - Shop & Testing: `OpenIngredientShop`, `BuyIngredient`, `GrantTestFruits`

---

## 3. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-26 | FIX | `MochiJamAndShopServer` | Ganti `workspace:WaitForChild` langsung untuk `JamMakingStation` dan `MochiIngredientShopStall` dengan helper pencarian `Workspace` root -> `Workspace.Ga Tau` -> rekursif agar tidak *infinite yield*. |
| 2026-12-24 | SEC | `MochiInventoryService` | `SetAsync`/`GetAsync` -> `UpdateAsync` + lock sesi (lease 180s, release saat keluar/BindToClose). Gagal load/lock -> inventaris sesi dinonaktifkan (tidak menimpa data dengan default). Studio tanpa API -> mode memori. |
| 2026-12-11 | FIX | `MochiSystem` & `Sounds` | Perbaikan animasi jalan pasca-minigame (`KeyframeSequence` non-looping `Action2` lengan kanan + `:Stop(0)` & cleanup penuh di `exitFirstPersonPOV()`), serta update 6 SFX Creator Store. |
| 2026-12-11 | FEAT | `MochiSystem`, `JamMakingStation` | Upgrade Jam Crafting: First-Person POV + viewmodel tangan, penentuan Rarity server-authoritative, UI 100% `Scale`, `MochiJamSounds`, partikel `FruitSplash`/`CookSteam`/`CookSparkle`. |
| 2026-12-11 | FEAT | `MochiJamAndShopServer`, `MochiJamAndShopClient`, `JamMakingStation` | `StandPoint` & lock karakter, kamera samping (`enterSideCamera`), HUD ringkas, input Spasi/klik, animasi 3D pisau & sendok. |
| 2026-12-11 | FEAT | `MochiInventoryService`, Server & Client | Timing bar (Prep & Stir), dynamic heat drift (Simmer), Combo & Quality (`Poor`/`Normal`/`Excellent`), `ChefLevel`/`ChefXP`, UI juice. |
| 2026-12-10 | FEAT | `MochiSystem` | Implementasi awal pembuatan Selai Buah (Strawberry/Mango/Kiwi) & NPC Ingredient Shop. |
