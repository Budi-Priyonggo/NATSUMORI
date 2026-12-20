# SYSTEM: GilingTepung

**Owner / PIC:** TBD  
**Status:** Active

---

## 1. Struktur Workspace
```text
ServerScriptService
└── GilingTepung (Folder)
    ├── GilingTepungConfig (ModuleScript)
    ├── GilingTepungInventory (ModuleScript)
    └── GilingTepungServer (Script)

ReplicatedStorage
└── GilingTepungEvents (Folder)
    ├── SessionEvent (RemoteEvent)
    └── TurnProgressEvent (RemoteEvent)

StarterGui
└── GilingTepungGui (ScreenGui, DisplayOrder: 25, IgnoreGuiInset: true)
    ├── GilingTepungClient (LocalScript)
    └── Root (Frame)

Workspace & ServerStorage
├── Workspace.Penggiling Tepung (Stasiun penggilingan, attribute MillRole: UpperStone / HoleFill / IsRotating)
├── Workspace.Tanaman Gandum
└── ServerStorage.GilingTepungTools (Tepung Kasar, Tepung Sedang, Tepung Halus)
```

---

## 2. Dependencies & Integrasi
- **DataStore:** Tidak menggunakan DataStore terpisah (menggunakan `GilingTepungInventory` + Tool di `ServerStorage.GilingTepungTools` & Player Attributes via `Inventory.SyncAttributes`).
- **UI `DisplayOrder`:** `25` (`StarterGui.GilingTepungGui`).

---

## 3. API Contracts (Remotes)
| Remote | Arah | Keterangan |
|---|---|---|
| `GilingTepungEvents.SessionEvent` | Client <-> Server | Mulai/selesai sesi giling tepung berantai 3 tahap |
| `GilingTepungEvents.TurnProgressEvent` | Client <-> Server | Update progres putaran batu giling |

---

## 4. Known Issues / TODO
- Pastikan `ServerStorage.GilingTepungTools` memiliki template lengkap (`Tepung Kasar`, `Tepung Sedang`, `Tepung Halus`) beserta `Handle`.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-21 | FEAT | `GilingTepung.md` | Pemetaan awal struktur, path `Workspace.Penggiling Tepung`, UI DisplayOrder, dan remotes via MCP. |
