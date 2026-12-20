# CORE CONTRACTS & SHARED SERVICES (LEAD-OWNED)

> **PERHATIAN:** File ini mendokumentasikan service inti yang dipakai lintas sistem. Anggota tim **hanya boleh memanggil API** yang ada di sini. Perubahan internal pada service inti harus melalui **Lead Programmer (Onggo)**.

---

## 1. Struktur Core Services di Roblox Studio
```text
ServerScriptService
├── YenSystem (Folder)
│   ├── YenService (ModuleScript)      -- Manajemen mata uang Yen (server-authoritative)
│   └── YenServer (Script)
├── PetService (ModuleScript)          -- Sistem Pet (telur, hatch, equip, XP)
└── HangoutInventoryServer (Script)    -- Server inventory hangout (Equip, Discard, Favorite, Hotbar)

ReplicatedStorage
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
- **Modal Host:** Menu/modal baru dianjurkan menempel pada `StarterGui.InventoryGui.HangoutUI.ModalHost` agar tidak bentrok dengan sidebar HUD (`Fishdex/Backpack/Friends/Shop/Settings`).
- **Tool Attributes (`HangoutInventoryServer`):**
  - `UIItemId` (auto-GUID jika kosong), `DisplayName` (nama tampil di UI), `ItemType` (kategori item), `ProtectedItem` (`true` mencegah Discard), `Equippable` (`false` mencegah Equip).
- **HangoutClient (`StarterGui.InventoryGui.HangoutClient`):** Memakai `kind(tool)` untuk memilih ikon sprite dari `UIAssets.Atlas`. Koordinasikan dengan Lead jika menambah `Tool` baru dengan ikon khusus.
- **Cinematic Promo UI:** `NATSUMORICinematicClient` & `NatsumoriCinematicPromo` sengaja di-disable (`Enabled = false`). Jangan diaktifkan tanpa arahan Lead.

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
| **OrigamiSystem** | `OrigamiService` | `"Natsumori_OrigamiProfile_v1"` | — |
| **DailyRewardSystem** | `DailyRewardServer` | *(via `DailyRewardConfig.DataStoreName`)* | `"_Studio"` |
| **Emote & Dance** | `EmoteDataStore` | `"PlayerFavoriteEmotes_v1"` | — |
| **Leaderboard** | `PlayTimeLeaderboard` | `"GlobalPlayTime_v1"` (`OrderedDataStore`) | *(Override via `PlayTimeStoreOverride`)* |

---

## 4. UI `DisplayOrder` Registry (`StarterGui`)
| `ScreenGui` | `DisplayOrder` | Catatan |
|---|---|---|
| `Shop` | `0` | — |
| `EmoteSystemGui` | `0` | — |
| `TruthOrDareGui` | `15` | `IgnoreGuiInset = true` |
| `InventoryGui` | `20` | Sidebar HUD utama & `ModalHost` |
| `YenGui` | `21` | Panel saldo Yen |
| `GilingTepungGui` | `25` | `IgnoreGuiInset = true` |
| `SambungKataGui` | `40` | — |
| `OrigamiGui` | `50` | `IgnoreGuiInset = true` |
| *(Modal Tambahan)* | `>= 30` | Jika membuat `ScreenGui` terpisah di luar `ModalHost`, pakai `DisplayOrder >= 30` agar di atas `InventoryGui` |
