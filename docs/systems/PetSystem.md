# SYSTEM: PetSystem

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Lead-Only)

---

## 1. Struktur Workspace
```text
ServerScriptService
├── PetService (ModuleScript) -- DataStore, ekonomi telur, hatch, equip, XP
├── PetsServer (Script)       -- Remote handler PetsRequest
└── PetFollower (ModuleScript)

ReplicatedStorage
└── PetSystem (Folder)
    ├── PetDatabase (ModuleScript)
    ├── PetRNG (ModuleScript)
    ├── PetUI (ModuleScript)
    ├── PetsRequest (RemoteFunction)
    ├── PetsUpdated (RemoteEvent)
    └── OpenPetShop (BindableEvent)

StarterPlayer.StarterPlayerScripts
└── PetClient (LocalScript)
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `YenService` (untuk pembelian telur di `PetService.BuyEgg`).
- **DataStore:** `"BERGAUL_Pets_v1"` (suffix `"_Studio"` saat di Roblox Studio; fallback `memoryOnly` jika DataStore Studio gagal).
- **Player Attributes:** `PetsLoaded`, `PetCount`, `EquippedPet`, `PetRevision`, `PetLuckBonus`, `PetsJSON`.

---

## 3. API Contracts (Remotes / Module Functions)
- **Module API (`PetService`):** Lihat detail lengkap di [core-contracts.md](../core-contracts.md).
- **`PetSystem.PetsRequest` (`RemoteFunction`, `Client -> Server`):**
  - `action`: `"State" | "BuyEgg" | "Hatch" | "Equip" | "Unequip" | "Favorite" | "Release"`
  - `argument`: `eggId: string` (BuyEgg/Hatch) atau `uid: string` (Equip/Favorite/Release).
- **`PetSystem.PetsUpdated` (`Server -> Client`):** Mengirim `Database.PublicState(data)`.

---

## 4. Known Issues / TODO
- Perubahan internal hanya oleh Lead Programmer (Onggo).

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-30 | UI | `ReplicatedStorage.PetSystem.PetUI` | Restyle seluruh panel Pet (header, tab Koleksi/Telur, kartu pet, detail, kartu telur, popup reveal) ke tema resmi Putih-Krem + Biru-Navy + Biru Cerah selaras UI Backpack, plus `Selectable = true` untuk Console. |
| 2026-12-27 | FIX | `ServerScriptService.PetFollower` | Perbaiki race condition `[Pet] karakter belum siap`: tambahkan antrean `pending` + retry otomatis via `CharacterAdded` & polling ringan saat karakter/root/humanoid belum siap, plus cleanup koneksi saat `PlayerRemoving`. |
| 2026-12-21 | FEAT | `PetSystem.md` | Pemetaan awal struktur, DataStore, Attributes, dan kontrak API dari Roblox Studio via MCP. |
