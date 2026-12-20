# SYSTEM: AdminAndMaintenance (BERGAULAdmin & BERGAULMaintenance)

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Lead-Only)

---

## 1. Struktur Workspace
```text
ServerScriptService
├── BERGAULAdmin (Folder)
│   ├── Permissions (ModuleScript)
│   ├── AdminService (ModuleScript)
│   ├── AdminServer (Script)
│   └── GlobalAnnouncements (ModuleScript)
└── BERGAULMaintenance (Folder)
    ├── Service (ModuleScript)
    ├── Server (Script)
    └── ResetFishing (BindableFunction)

ReplicatedStorage
├── BERGAULAdmin (Folder)
│   ├── Request (RemoteFunction)
│   └── Notice (RemoteEvent)
└── BERGAULMaintenance (Folder) -- Attributes: FishingEnabled, InventoryActionsEnabled, ShopEnabled
    ├── Request (RemoteFunction)
    └── Control (RemoteEvent)

StarterPlayer.StarterPlayerScripts
├── BERGAULAdminClient (LocalScript)
└── BERGAULMaintenanceClient (LocalScript)
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `AdminService` menyetel attribute `AdminRole` pada `Player` (dibaca oleh `Metaspace.ServerCode` untuk `RankLabel` di `OverheadUI`).
- **DataStore:** `"BERGAUL_Admin_v1"` (suffix `"_Studio"` di Studio).
- **Maintenance Flags (`ReplicatedStorage.BERGAULMaintenance` Attributes):**
  - `FishingEnabled` (`boolean`) — dicek oleh `FishingServer`.
  - `InventoryActionsEnabled` (`boolean`) — dicek oleh `HangoutInventoryServer`.
  - `ShopEnabled` (`boolean`) — dicek oleh `BERGAULMerchantServer`.
- **`ResetFishing` (`BindableFunction`):** Dipanggil oleh `BERGAULMerchantServer` saat membuka toko untuk membatalkan state memancing player.

---

## 3. API Contracts (Remotes / Module Functions)
| Remote / Bindable | Arah | Keterangan |
|---|---|---|
| `BERGAULAdmin.Request` | Client -> Server | Eksekusi perintah admin (divalidasi `Permissions`) |
| `BERGAULAdmin.Notice` | Server -> Client | Pengumuman global / notifikasi admin |
| `BERGAULMaintenance.Request` | Client -> Server | Query/ubah status maintenance |
| `BERGAULMaintenance.Control` | Server -> Client | Broadcast perubahan status maintenance |
| `ResetFishing` | Server -> Server (`BindableFunction`) | `(player: Player) -> boolean` |

---

## 4. Known Issues / TODO
- Lead-only system; jangan ubah permission atau maintenance flags tanpa izin Lead.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-21 | FEAT | `AdminAndMaintenance.md` | Pemetaan awal struktur `BERGAULAdmin` & `BERGAULMaintenance` dari Roblox Studio via MCP. |
