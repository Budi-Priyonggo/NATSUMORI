# SYSTEM: Penggilingan (Eksisting: GilingTepung)

**Owner / PIC:** Rafi  
**Status:** Active (Struktur sudah dirapikan ke `Penggilingan` & `AlatPenggiling`; transisi penuh ke `NatsumoriKit`/`NatsumoriServer` menyusul)

---

## 1. Struktur Workspace
```text
ServerScriptService
└── Penggilingan (Folder)
    ├── PenggilinganConfig (ModuleScript)       -- --!strict
    ├── PenggilinganInventory (ModuleScript)    -- --!strict
    └── PenggilinganServer (Script)             -- --!strict

ReplicatedStorage
└── PenggilinganEvents (Folder)
    ├── SessionEvent (RemoteEvent)
    └── TurnProgressEvent (RemoteEvent)

StarterGui
└── PenggilinganGui (ScreenGui, DisplayOrder: 25, IgnoreGuiInset: true)
    ├── PenggilinganClient (LocalScript)        -- --!strict, support PC/Mobile/Gamepad
    └── Root (Frame)

Workspace & ServerStorage
├── Workspace.AlatPenggiling (Stasiun penggilingan, attribute MillRole: UpperStone / HoleFill / IsRotating, ProximityPrompt: PenggilinganPrompt)
│   └── InteractiveVisuals.StorageJar (termasuk JarLid placeholder kayu)
├── Workspace.Tanaman Gandum
└── ServerStorage.PenggilinganTools (Tepung Kasar, Tepung Sedang, Tepung Halus)
```

---

## 2. Dependencies & Integrasi
- **DataStore:** Tidak menggunakan DataStore terpisah (menggunakan `PenggilinganInventory` + Tool di `ServerStorage.PenggilinganTools` & Player Attributes via `Inventory.SyncAttributes`).
- **UI `DisplayOrder`:** `25` (`StarterGui.PenggilinganGui`).
- **Multi-Platform:** PC (`MouseButton1`), Mobile (`Touch`), Console (`ButtonA`/`ButtonX`/`ButtonR2` hold & putar, `ButtonB` tutup modal, `Selectable = true`, `GuiService.SelectedObject`).

---

## 3. API Contracts (Remotes)
| Remote | Arah | Keterangan |
|---|---|---|
| `PenggilinganEvents.SessionEvent` | Client <-> Server | Mulai/selesai sesi giling tepung berantai 3 tahap |
| `PenggilinganEvents.TurnProgressEvent` | Client <-> Server | Update progres putaran batu giling |

---

## 4. Known Issues / TODO
- Pastikan `ServerStorage.PenggilinganTools` memiliki template lengkap (`Tepung Kasar`, `Tepung Sedang`, `Tepung Halus`) beserta `Handle`.
- `StorageJar.JarLid` saat ini berupa `Part` placeholder kayu; ganti dengan mesh tutup 3D jika aset dari tim 3D sudah siap.
- Integrasi penuh ke `NatsumoriKit` + `NatsumoriServer` (`beras_ketan` -> `tepung_kasar`/`tepung_halus`, tombol `"Lewati R$7"`, HUD Figma `457-2`) akan dilakukan pada tahap migrasi berikutnya.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-24 | FEAT | `Penggilingan` (Studio) & `GilingTepung.md` | Rename struktur `GilingTepung` -> `Penggilingan` (`Workspace.AlatPenggiling`, `PenggilinganEvents`, `PenggilinganGui`, `PenggilinganTools`, `PenggilinganPrompt`), tambah `--!strict` di 4 script, dan tambah dukungan Gamepad PS/Xbox di `PenggilinganClient`. |
| 2026-12-24 | FIX | `AlatPenggiling.HoleFill`, `FallingGrainPart`, `PenggilinganClient` | Selaraskan posisi tuang mangkuk, partikel butiran jatuh (`SpreadAngle 6,6`), dan `HoleFill` tepat ke lubang asli `Cylinder.001` (`dx=+0.465`, diameter `0.24`). |
| 2026-12-24 | FIX | `AlatPenggiling.InteractiveVisuals.StorageJar.JarLid` | Tambahkan part tutup kayu `JarLid` (`VisibleTransp = 0`) yang otomatis menutup toples saat `StageCompleted`. |
| 2026-12-21 | FEAT | `GilingTepung.md` | Pemetaan awal struktur, path `Workspace.Penggiling Tepung`, UI DisplayOrder, dan remotes via MCP. |
