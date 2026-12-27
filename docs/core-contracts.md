# CORE CONTRACTS & SHARED SERVICES (LEAD-OWNED)

> **PERHATIAN:** File ini mendokumentasikan service inti yang dipakai lintas sistem. Anggota tim **hanya boleh memanggil API** yang ada di sini. Perubahan internal pada service inti harus melalui **Lead Programmer (Onggo)**.

---

## 1. Struktur Core Services di Roblox Studio
```text
ServerScriptService
├── YenSystem (Folder)
│   ├── YenService (ModuleScript)      -- Manajemen mata uang Yen (server-authoritative)
│   └── YenServer (Script)
├── LevelSystem (Folder)
│   ├── LevelService (ModuleScript)    -- Sistem Level Karakter Lv 1..999, XP, & syarat unlock fitur/resep
│   ├── LevelServer (Script)
│   └── LevelLeaderboard (Script)      -- Papan fisik TOP LEVEL (OrderedDataStore)
├── PetService (ModuleScript)          -- Sistem Pet (telur, hatch, equip, XP)
├── NatsumoriServer (ModuleScript)     -- Pondasi server rantai produksi Mochi, DataStore tas, & router ProcessReceipt
└── HangoutInventoryServer (Script)    -- Server inventory hangout (Equip, Discard, Favorite, Hotbar)

ReplicatedStorage
├── NatsumoriKit (ModuleScript)        -- Shared UI/HUD, kamera, animasi, input multi-platform, & helper aset 3D minigame
├── HangoutSystem (Folder)             -- ItemAction, ActionResult, UIBuilder, UIAssets, InventoryPreferences
└── HangoutInventory (Folder)
    └── Client (ModuleScript)

StarterGui
└── InventoryGui (ScreenGui)           -- DisplayOrder: 20, memuat HangoutUI.ModalHost & HangoutClient

StarterPlayer.StarterPlayerScripts
├── NATSUMORICinematicClient           -- (Disabled sementara: Enabled = false)
└── NatsumoriCinematicPromo            -- (Disabled sementara: Enabled = false)
```

---

## 2. API Contracts (Server-Side)

### A. `YenService` (`ServerScriptService.YenSystem.YenService`)
Semua penambahan/pengurangan Yen dari shop, minigame, atau reward **wajib** memakai module ini:
- `YenService.GetBalance(player: Player): number?`
  - Mengembalikan saldo Yen saat ini (`nil` jika session belum siap/keluar).
- `YenService.AddYen(player: Player, amount: number): (boolean, number | string)`
  - Menambah Yen (`amount > 0`, integer, max `2_000_000_000`). Return `(true, newBalance)` atau `(false, "InvalidAmount" | "DataNotReady" | "BalanceLimit")`.
- `YenService.SpendYen(player: Player, amount: number): (boolean, number | string)`
  - Mengurangi Yen. Return `(true, newBalance)` atau `(false, "InvalidAmount" | "DataNotReady" | "InsufficientFunds")`.
- `YenService.ApplyTransaction(player: Player, id: string, delta: number): (boolean, number | string)`
  - Transaksi idempoten tahan crash (menyimpan receipt `id` max 64 karakter langsung ke DataStore). Cocok untuk transaksi penting/bernilai besar di server live.

### B. `PetService` (`ServerScriptService.PetService`)
- `PetService.Ready(player: Player): boolean`
- `PetService.State(player: Player): table?` — Mengembalikan `Database.PublicState(data)`.
- `PetService.AddXp(player: Player, amount: number): boolean` — Menambah XP ke semua pet milik player.
- `PetService.BuyEgg(player: Player, eggId: string): (boolean, string)` — Membeli telur memakai `YenService`.
- `PetService.Hatch(player: Player, eggId: string): (boolean, table | string)` — Menetaskan telur (`{ pet, rarity }`).
- `PetService.Equip(player: Player, uid: string): (boolean, table | string)`
- `PetService.Unequip(player: Player): (boolean, string?)`
- `PetService.Favorite(player: Player, uid: string): (boolean, string?)`
- `PetService.Release(player: Player, uid: string): (boolean, string?)`
- `PetService.Refresh(player: Player)` — Memaksa sinkronisasi state ke client & `PetFollower`.

### C. `HangoutInventoryServer` & `InventoryGui`
- **Modal Host & Hide HUD Utama:** Menu/modal standar dianjurkan menempel pada `StarterGui.InventoryGui.HangoutUI.ModalHost`. Namun untuk **minigame atau modal full-screen terpisah** (Shop, Recipe Book, Minigame), **wajib** menyembunyikan `InventoryGui` & `YenGui` dengan memanggil `NatsumoriKit.setHudUtama(false)` saat dibuka dan `NatsumoriKit.setHudUtama(true)` saat ditutup (sudah otomatis di `NatsumoriKit.mulai()`).
- **Tool Attributes (`HangoutInventoryServer`):**
  - `UIItemId` (auto-GUID jika kosong), `DisplayName` (nama tampil di UI), `ItemType` (kategori item), `ProtectedItem` (`true` mencegah Discard), `Equippable` (`false` mencegah Equip).
- **HangoutClient (`StarterGui.InventoryGui.HangoutClient`):**
  - Memakai **4 Tab Kategori** di `Backpack`: **`Semua`** | **`Mancing`** *(Tool: FishingRod, ikan, lentera)* | **`Bahan`** *(`Player.Inventaris`: `beras_ketan`, `redbean`, `buah_*`)* | **`Olahan`** *(`Player.Inventaris`: `tepung_*`, `selai_*`, `anko`, `mochi_*`)*.
  - Semua item yang ditambah/dikurangi lewat `NatsumoriServer` otomatis tampil live di `InventoryGui.Backpack` (dengan badge warna, jumlah `xQty`, info harga jual `MochiPriceConfig`, serta **auto-toast global** via `NatsumoriKit.notifikasi` di `DisplayOrder 60` sehingga tetap terlihat saat toko/modal terbuka). **Anggota tim dilarang membuat `Tool` untuk bahan panen/olahan** (kecuali bonus opsional **Mochi jadi** pegang/makan oleh Lasah) — cukup pakai `NatsumoriServer.tambah/ambil`.
  - Memakai `kind(tool)` untuk ikon `Tool` dari `UIAssets.Atlas`. Koordinasikan dengan Lead jika menambah `Tool` baru dengan ikon khusus.
- **Cinematic Promo UI:** `NATSUMORICinematicClient` & `NatsumoriCinematicPromo` sengaja di-disable (`Enabled = false`). Jangan diaktifkan tanpa arahan Lead.

### D. `NatsumoriServer` (`ServerScriptService.NatsumoriServer`)
Modul server bersama untuk seluruh rantai produksi (**Penggilingan, Selai, Red Bean, Mochi, Harvest**):
- `NatsumoriServer.siap(plr: Player): boolean` — `true` jika DataStore inventaris player sudah selesai dimuat.
- `NatsumoriServer.tas(plr: Player): Folder` — Mengembalikan folder `Player.Inventaris` (`IntValue` tersinkron).
- `NatsumoriServer.jumlah(plr: Player, item: string): number` — Cek jumlah item saat ini.
- `NatsumoriServer.ambilSemua(plr: Player): { [string]: number }` — Snapshot seluruh item dengan jumlah `> 0`.
- `NatsumoriServer.tambah(plr: Player, item: string, n: number): boolean` — Tambah/kurangi item tervalidasi (integer, clamp `0..1_000_000`, menandai dirty untuk DataStore).
- `NatsumoriServer.ambil(plr: Player, item: string, n: number): boolean` — Ambil `n > 0` item jika saldo cukup.
- `NatsumoriServer.setJumlah(plr: Player, item: string, n: number): boolean` — Set jumlah exact (`>= 0`).
- `NatsumoriServer.simpan(plr: Player): boolean` — Paksa simpan ke DataStore (`UpdateAsync` + `UserIds` RTBF).
- `NatsumoriServer.daftar(cfg: MinigameConfig): Folder` — Daftarkan minigame (`Mulai`, `MintaMulai`, `Selesai`, `LewatiBerhasil`, `Pesan`, `ProximityPrompt`, anti-exploit jarak & rate-limit).
- `NatsumoriServer.daftarProduk(productId: number, handler: (plr: Player, info: table) -> boolean)` — Daftarkan Developer Product tambahan ke router tunggal `MarketplaceService.ProcessReceipt`.

### E. `LevelService` (`ServerScriptService.LevelSystem.LevelService`)
Modul server-authoritative untuk Level Karakter (`Lv 1..999`), progres XP lintas aktivitas, dan validasi syarat level fitur/resep baru:
- `LevelService.IsReady(plr: Player): boolean` — `true` jika DataStore level player sudah dimuat.
- `LevelService.GetLevel(plr: Player): number` — Mengembalikan level saat ini (`1..999`; juga otomatis tersinkron ke `plr:GetAttribute("Level")` & `leaderstats.Level`).
- `LevelService.GetXP(plr: Player): (number, number)` — Mengembalikan `(xpSekarang, xpKeLevelBerikutnya)`.
- `LevelService.MeetsLevel(plr: Player, requiredLevel: number): boolean` — Validasi server apakah level player memenuhi syarat fitur/resep (`>= requiredLevel`).
- `LevelService.AddXP(plr: Player, amount: number, source: string?): (boolean, number, boolean)` — Menambah XP tervalidasi (`(ok, newLevel, leveledUp)`).
- `LevelService.AwardActivity(plr: Player, activity: string, qty: number?, meta: table?): (boolean, number, boolean)` — Menambah XP sesuai tabel aktivitas terpusat di `ReplicatedStorage.LevelSystem.LevelConfig`.

---

## 3. DataStore Registry (Cegah Bentrok Nama & Key)
| Sistem | Script | Nama DataStore | Suffix Studio |
|---|---|---|---|
| **YenSystem** | `YenService` | `"BERGAUL_Yen_v1"` | *(Bypass di Studio)* |
| **PetSystem** | `PetService` | `"BERGAUL_Pets_v1"` | `"_Studio"` |
| **FishingSystem** | `FishingInventoryService` | `"BERGAUL_FishingInventory_v1"` | `"_Studio"` |
| **BERGAULAdmin** | `AdminService` | `"BERGAUL_Admin_v1"` | `"_Studio"` |
| **MochiSystem (Jam)** | `MochiInventoryService` | `"Natsumori_MochiInventory_v1"` | `"_Studio"` |
| **MochiMaking** | `MochiMaking.Data` | `"Natsumori_MochiMaking_v2"` | `"_Studio"` |
| **MochiProductionChain** | `NatsumoriServer` | `"Natsumori_ProductionInv_v1"` *(RTBF Key: `User_{UserId}`)* | `"_Studio"` |
| **OrigamiSystem** | `OrigamiService` | `"Natsumori_OrigamiProfile_v1"` | — |
| **DailyRewardSystem** | `DailyRewardServer` | *(via `DailyRewardConfig.DataStoreName`)* | `"_Studio"` |
| **Emote & Dance** | `EmoteDataStore` | `"PlayerFavoriteEmotes_v1"` | — |
| **Leaderboard (Playtime)** | `PlayTimeLeaderboard` | `"GlobalPlayTime_v1"` (`OrderedDataStore`) | *(Override via `PlayTimeStoreOverride`)* |
| **LevelSystem** | `LevelService` | `"Natsumori_Level_v1"` *(RTBF Key: `User_{UserId}`)* | `"_Studio"` |
| **Leaderboard (Top Level)** | `LevelService` / `LevelLeaderboard` | `"GlobalLevel_v1"` (`OrderedDataStore`) | `"_Studio"` *(atau `LevelStoreOverride`)* |

---

## 4. UI `DisplayOrder` Registry (`StarterGui`)
| `ScreenGui` | `DisplayOrder` | Catatan |
|---|---|---|
| `Shop` | `0` | — |
| `EmoteSystemGui` | `0` | — |
| `TruthOrDareGui` | `15` | `IgnoreGuiInset = true` |
| `InventoryGui` | `20` | Sidebar HUD utama & `ModalHost` |
| `YenGui` | `21` | Panel saldo Yen |
| `LevelGui` | `22` | Panel HUD Level & progress bar XP (dibuat oleh `StarterPlayerScripts.LevelClient`, ikut disembunyikan `NatsumoriKit.setHudUtama`) |
| `GilingTepungGui` | `25` | `IgnoreGuiInset = true` |
| `SambungKataGui` | `40` | — |
| `MochiShopGui` | `45` | `IgnoreGuiInset = true` (dibuat oleh `StarterPlayerScripts.NatsumoriShopClient`) |
| `MochiRecipeBookGui` | `46` | `IgnoreGuiInset = true` (dibuat oleh `StarterPlayerScripts.MochiRecipeBookClient`, tombol `Resep [K]`) |
| `OrigamiGui` | `50` | `IgnoreGuiInset = true` |
| `NatsumoriUI` | `55` | `IgnoreGuiInset = true` (dibuat otomatis oleh `ReplicatedStorage.NatsumoriKit`) |
| `NatsumoriMochiGui` | `56` | `IgnoreGuiInset = true` (HUD kayu hangat 4 babak + `Quality Indicator` oleh `StarterPlayerScripts.MochiClient`) |
| `NatsumoriToastGui` | `60` | `IgnoreGuiInset = true` (toast global `NatsumoriKit.notifikasi`, selalu terlihat di atas modal & HUD) |
| *(Modal Tambahan)* | `>= 30` | Jika membuat `ScreenGui` terpisah di luar `ModalHost`, pakai `DisplayOrder >= 30` agar di atas `InventoryGui` |
