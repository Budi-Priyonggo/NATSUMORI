# SYSTEM: Penggilingan (Minigame 1 — Tepung Ketan)

**Owner / PIC:** Rafi  
**Status:** Active — Integrated with `NatsumoriServer` & `NatsumoriKit` (Ready Playtest)

---

## 1. Struktur Workspace
```text
ServerScriptService
└── Penggilingan (Folder)
    ├── PenggilinganConfig (ModuleScript)       -- --!strict (3 tahap: beras_ketan -> tepung_kasar -> tepung_sedang -> tepung_halus, rate-limit config)
    ├── PenggilinganInventory (ModuleScript)    -- --!strict (server-authoritative via NatsumoriServer)
    └── PenggilinganServer (Script)             -- --!strict (validasi berantai, rollback atomik, rate-limit & clamp clientAngle)

ReplicatedStorage
└── PenggilinganEvents (Folder)
    ├── SessionEvent (RemoteEvent)
    └── TurnProgressEvent (RemoteEvent)

StarterGui & StarterPlayerScripts
├── StarterGui.PenggilinganGui (ScreenGui, DisplayOrder: 25, IgnoreGuiInset: true)
│   ├── PenggilinganClient (LocalScript)        -- --!strict, NatsumoriKit HUD/toast global, PC/Mobile Touch/Gamepad
│   └── Root (Frame)
└── StarterPlayerScripts.JapaneseHouseDoorClient (LocalScript) -- --!strict, membuka celah visual pintu depan Japanese House saat runtime via EditableMesh (non-destruktif)

Workspace
├── Workspace.AlatPenggiling (Stasiun penggilingan, attribute MillRole: UpperStone / HoleFill / IsRotating, ProximityPrompt: PenggilinganPrompt)
│   └── InteractiveVisuals.StorageJar (termasuk JarLid placeholder kayu)
├── Workspace.Semua Asset.Asset.Building.Japanese House (Gedung 1 — sudah dilengkapi WalkableSetup: lantai kayu engawa & interior, ramp tangga halus, collider dinding dengan bukaan pintu depan 9 stud, DoubleSided = true)
└── Workspace.Tanaman Gandum
```

---

## 2. Dependencies & Integrasi
- **Inventaris & DataStore:** Menggunakan `ServerScriptService.NatsumoriServer` (`siap`, `jumlah`, `ambil`, `tambah` -> sinkron ke `Player.Inventaris` & DataStore `Natsumori_ProductionInv_v1`). Tidak lagi memakai Tool fisik (`ServerStorage.PenggilinganTools`) maupun `FishingInventoryService.SetHotbar`.
- **Item ID (3 Tahap Berantai):**
  - Tahap 1: `1 beras_ketan` -> `1 tepung_kasar` (`common`)
  - Tahap 2: `1 tepung_kasar` -> `1 tepung_sedang` (`uncommon`, harga jual `80` Yen di `MochiPriceConfig`)
  - Tahap 3: `1 tepung_sedang` -> `1 tepung_halus` (`rare`)
- **UI & Notifikasi Global:** Menggunakan `ReplicatedStorage.NatsumoriKit`:
  - `NatsumoriKit.setHudUtama(false)` saat minigame dibuka dan `NatsumoriKit.setHudUtama(true)` saat ditutup / reset / `Destroying` / `PlayerRemoving` (dengan guard reference-count lokal).
  - `NatsumoriKit.notifikasiTier(teks, rarity)` untuk notifikasi hasil giling.
  - `NatsumoriKit.notifikasi(teks)` untuk pesan error/peringatan (menggantikan frame `Toast` lokal).
- **UI `DisplayOrder`:** `25` (`StarterGui.PenggilinganGui`), toast global di `DisplayOrder 60` (`NatsumoriToastGui`).
- **Multi-Platform:** PC (`MouseButton1`), Mobile (`Touch` memakai `input.Position` + topbar inset agar tidak loncat), Console (`ButtonA`/`ButtonX`/`ButtonR2` hold & putar, `ButtonB` tutup modal, `Selectable = true`, `GuiService.SelectedObject`).

---

## 3. API Contracts (Remotes)
| Remote | Arah | Keterangan |
|---|---|---|
| `PenggilinganEvents.SessionEvent` | Client <-> Server | Mulai/selesai sesi giling tepung berantai 3 tahap (`Opened`, `StageStarted`, `PourConfirmed`, `GrindCompleted`, `StageCompleted`, `Error`, `Closed`) |
| `PenggilinganEvents.TurnProgressEvent` | Client -> Server | Update progres putaran batu giling (rate-limit `0.04s`, validasi finite/`NaN`, clamp delta sudut `clientAngle`) |

---

## 4. Known Issues / TODO
- `StorageJar.JarLid` saat ini berupa `Part` placeholder kayu; ganti dengan mesh tutup 3D jika aset dari tim 3D sudah siap.
- Folder lama `ServerStorage.PenggilinganTools` sudah tidak dipakai oleh script dan dapat dibersihkan setelah playtest selesai.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-24 | FIX | `Japanese House.WalkableSetup.FrontStairsRamp`, `StarterPlayerScripts.JapaneseHouseDoorClient` | Perbaiki arah kemiringan `FrontStairsRamp` (hapus rotasi 180° agar pemain bisa langsung naik tangga tanpa lompat) dan tambahkan `JapaneseHouseDoorClient` (`--!strict`) untuk membuka bukaan pintu depan secara visual via `EditableMesh` (non-destruktif, pertahankan `SurfaceAppearance`). |
| 2026-12-24 | FEAT | `Workspace.Semua Asset.Asset.Building.Japanese House` | Modifikasi aset `Japanese House` agar bisa dimasuki: aktifkan `DoubleSided = true` & `CanCollide = false` (non-destruktif, tetap `Anchored = true`) pada 7 `MeshPart`, tambahkan folder `WalkableSetup` berisi lantai kayu `WoodPlanks` (engawa + interior bebas z-fighting), ramp tangga halus `FrontStairsRamp`, collider dinding dengan celah pintu depan 9 stud, dan bersihkan rumput Terrain di footprint rumah. |
| 2026-12-24 | FEAT | `ReplicatedStorage.MochiPriceConfig` | Daftarkan `tepung_sedang` (`"Tepung Ketan Sedang"`, `80` Yen, kategori `"Olahan"`) agar seluruh 3 tahap output `Penggilingan` bisa dijual di Shop & tampil harganya di `InventoryGui`. |
| 2026-12-24 | FEAT | `PenggilinganConfig`, `PenggilinganInventory`, `PenggilinganServer`, `PenggilinganClient` | Integrasi penuh ke `NatsumoriServer` (`beras_ketan` -> `tepung_kasar` -> `tepung_sedang` -> `tepung_halus`, hapus Tool fisik & `FishingInventoryService`), integrasi `NatsumoriKit` (`setHudUtama`, `notifikasi`, `notifikasiTier`), perbaikan input `Touch` pakai `input.Position`, dan penambahan rate-limit + clamp sudut `clientAngle` di `turnProgressEvent`. |
| 2026-12-24 | FEAT | `Penggilingan` (Studio) & `GilingTepung.md` | Rename struktur `GilingTepung` -> `Penggilingan` (`Workspace.AlatPenggiling`, `PenggilinganEvents`, `PenggilinganGui`, `PenggilinganTools`, `PenggilinganPrompt`), tambah `--!strict` di 4 script, dan tambah dukungan Gamepad PS/Xbox di `PenggilinganClient`. |
| 2026-12-24 | FIX | `AlatPenggiling.HoleFill`, `FallingGrainPart`, `PenggilinganClient` | Selaraskan posisi tuang mangkuk, partikel butiran jatuh (`SpreadAngle 6,6`), dan `HoleFill` tepat ke lubang asli `Cylinder.001` (`dx=+0.465`, diameter `0.24`). |
| 2026-12-24 | FIX | `AlatPenggiling.InteractiveVisuals.StorageJar.JarLid` | Tambahkan part tutup kayu `JarLid` (`VisibleTransp = 0`) yang otomatis menutup toples saat `StageCompleted`. |
| 2026-12-21 | FEAT | `GilingTepung.md` | Pemetaan awal struktur, path `Workspace.Penggiling Tepung`, UI DisplayOrder, dan remotes via MCP. |
