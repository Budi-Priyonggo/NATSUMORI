# SYSTEM: MochiMaking (Garden & Alat Mochi)

**Owner / PIC:** TBD  
**Status:** Active

---

## 1. Struktur Workspace
```text
ServerScriptService
└── MochiMaking (Folder)
    ├── Inventory (ModuleScript)
    ├── Data (ModuleScript)
    ├── Main (Script)      -- Remote Request & Shop Processed items
    ├── Gathering (Script) -- Panen di MochiGarden
    └── Stations (Script)  -- Pengolahan di Alat Mochi

ReplicatedStorage
└── MochiMaking (Folder)
    ├── Config (ModuleScript) -- DataStoreName, RarityOrder, Items, RiceRecipe, FillingRecipes, MochiStages
    └── Remotes (Folder)
        ├── Request (RemoteFunction)
        ├── Updated (RemoteEvent)
        ├── Prompt (RemoteEvent)
        ├── Notice (RemoteEvent)
        ├── Gather (RemoteEvent)
        ├── Station (RemoteEvent)
        └── StationState (RemoteEvent)

StarterPlayer.StarterPlayerScripts
├── MochiClient (LocalScript)
├── MochiMakingClient (LocalScript)
├── MochiStationClient (LocalScript)
├── MochiShopClient (LocalScript)
├── MochiBagClient (LocalScript)
└── MochiClient_Backup_Sebelum_Buah (LocalScript) -- Backup lama

Workspace
├── MochiGarden
└── Alat Mochi
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `YenService` (dipakai `MochiMaking.Main` untuk `SpendYen` / refund `AddYen` saat beli bahan olahan).
- **DataStore:** `"Natsumori_MochiMaking_v2"` (suffix `"_Studio"`, didefinisikan di `ReplicatedStorage.MochiMaking.Config`).
- **Catatan Pemisahan Sistem:** `MochiMaking` terpisah dari `MochiSystem` (Jam Making di House1 & NPC Ingredient Shop) dan memakai DataStore berbeda.

---

## 3. API Contracts (Remotes / Module Functions)
| Remote | Arah | Payload / Parameter |
|---|---|---|
| `MochiMaking.Remotes.Request` | `RemoteFunction` | `(action: "State" \| "Buy" \| ..., payload: { itemId: string, qty: number }?)` |
| `MochiMaking.Remotes.Gather` | Client -> Server | Interaksi panen bahan baku di `Workspace.MochiGarden` |
| `MochiMaking.Remotes.Station` | Client -> Server | Aksi stasiun pengolahan di `Workspace.Alat Mochi` |
| `MochiMaking.Remotes.StationState` | Server -> Client | Sinkronisasi state stasiun |
| `MochiMaking.Remotes.Updated` | Server -> Client | Snapshot inventory terbaru |
| `MochiMaking.Remotes.Prompt` / `Notice` | Server -> Client | Prompt UI & notifikasi |

---

## 4. Known Issues / TODO
- Terdapat `StarterPlayerScripts.MochiClient_Backup_Sebelum_Buah` (arsip lama; jangan diedit, bisa dihapus jika sudah tidak diperlukan).

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-27 | PERF | `StarterPlayerScripts.Mochi{Making,Station,Shop,Bag}Client` | Disable 4 LocalScript legacy (`Enabled = false`) untuk menghentikan 3 loop `Heartbeat` yatim karena server `MochiMaking` sudah di-disable. |
| 2026-12-21 | FEAT | `MochiMaking.md` | Pemetaan awal struktur, DataStore, remotes, dan pemisahan dari MochiSystem via MCP. |
