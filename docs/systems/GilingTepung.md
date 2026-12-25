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
│   ├── PenggilinganClient (LocalScript)        -- --!strict, HUD tema kayu hangat HTML (`FredokaOne`), NatsumoriKit HUD/toast global, PC/Space/Mobile Touch/Gamepad
│   └── Root (Frame)                            -- BagBadge, TopHud (ttl/sub/ProgressTrack/stp), SideActions (Keluar/Lewati), HoldButton, StepsStrip (6 langkah), StartOverlay, EndOverlay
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
| `PenggilinganEvents.SessionEvent` | Client <-> Server | Mulai/selesai sesi giling tepung 6 langkah (`Opened`, `StageStarted`, `RefineStarted`, `PourConfirmed`, `GrindCompleted`, `StageCompleted`, `ContinueRefine`, `Error`, `Closed`) |
| `PenggilinganEvents.TurnProgressEvent` | Client -> Server | Update progres putaran batu giling (rate-limit `0.04s`, validasi finite/`NaN`, clamp delta sudut `clientAngle`) |

---

## 4. Known Issues / TODO
- `StorageJar.JarLid` saat ini berupa `Part` placeholder kayu; ganti dengan mesh tutup 3D jika aset dari tim 3D sudah siap.
- Folder lama `ServerStorage.PenggilinganTools` sudah tidak dipakai oleh script dan dapat dibersihkan setelah playtest selesai.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-25 | FIX | `PenggilinganServer`, `PenggilinganClient`, `PenggilinganInventory`, `PenggilinganConfig` | Fix bug macet/infinite yield akibat `AlatPenggiling` dipindah ke subfolder (`Workspace.Ga Tau.AlatPenggiling`): pencarian rekursif `findStationInWorkspace()`/`findStationModel()`, proteksi `require`/`WaitForChild` + auto-cleanup `setHudUtama(true)`, `TurnEventMinInterval = 0.035`, serta fix prioritas tombol hijau `Tahan untuk giling` (`HoldButton.InputBegan` + prioritas `isHoldingGamepadGrind` di `RenderStepped`). |
| 2026-12-24 | FEAT | `AlatPenggiling.InteractiveVisuals.{StorageJar, JarStand, SpoutEmitterPart}`, `PenggilinganClient` | Posisikan `StorageJar` di atas rak kayu `JarStand` tepat di bawah ujung corong `StoneMill_LV_BaseTray` (`Z = 158.12`, mulut `Y = 30.96`), arahkan `SpoutFlourEmitter` + `SpoutMistEmitter` + `Beam` aliran tepung melengkung langsung masuk ke mulut toples (krem berbutir untuk `tepung_kasar`, putih halus + kabut debu untuk `tepung_halus`), tambah getaran halus toples saat `grind` aktif, dan sesuaikan `CameraPoint` agar toples terlihat utuh di atas `HoldButton`. |
| 2026-12-24 | FEAT | `PenggilinganGui`, `PenggilinganClient`, `PenggilinganServer`, `CameraPoint` | Rombak penuh alur gameplay 6 langkah ala `Penggilingan Beras Ketan.html`: (1) Highlight & klik mangkuk beras (pantulan), (2) Panah lengkung kuning & klik lubang (`pourOver` angkat-geser-miring-tuang), (3) Animasi wadah turun ke meja, (4) Putar melingkar (`input.Position` untuk Touch) atau tahan tombol hijau/`Space`/Gamepad sambil mengisi wadah, (5) `ChoiceBar` (`Ambil` vs `Giling lagi` via `ContinueRefine` server-authoritative), (6) Klik wadah untuk tutup kayu + confetti + camera shake + commit `NatsumoriServer`; plus kalibrasi ulang POV `CameraPoint` move-proof. |
| 2026-12-24 | UI | `StarterGui.PenggilinganGui`, `PenggilinganClient` | Restyle penuh `PenggilinganGui` mengadopsi palet kayu hangat & layout `Penggilingan Beras Ketan.html` (`FredokaOne`, stroke `#1c1c1c`, `BagBadge` sinkron `NatsumoriServer`, `TopHud` + progress bar kuning + `Langkah X / 6`, `SideActions` `Keluar`/`Lewati`, `HoldButton` hijau ber-fill bar + support Space/Touch/Gamepad, `StepsStrip` 6 langkah `idle`/`now`/`done`, `StartOverlay` & `EndOverlay` krem `#fff6e2`). |
| 2026-12-24 | FIX | `Japanese House.WalkableSetup.FrontStairsRamp`, `StarterPlayerScripts.JapaneseHouseDoorClient` | Perbaiki arah kemiringan `FrontStairsRamp` (hapus rotasi 180° agar pemain bisa langsung naik tangga tanpa lompat) dan tambahkan `JapaneseHouseDoorClient` (`--!strict`) untuk membuka bukaan pintu depan secara visual via `EditableMesh` (non-destruktif, pertahankan `SurfaceAppearance`). |
| 2026-12-24 | FEAT | `Workspace.Semua Asset.Asset.Building.Japanese House` | Modifikasi aset `Japanese House` agar bisa dimasuki: aktifkan `DoubleSided = true` & `CanCollide = false` (non-destruktif, tetap `Anchored = true`) pada 7 `MeshPart`, tambahkan folder `WalkableSetup` berisi lantai kayu `WoodPlanks` (engawa + interior bebas z-fighting), ramp tangga halus `FrontStairsRamp`, collider dinding dengan celah pintu depan 9 stud, dan bersihkan rumput Terrain di footprint rumah. |
| 2026-12-24 | FEAT | `ReplicatedStorage.MochiPriceConfig` | Daftarkan `tepung_sedang` (`"Tepung Ketan Sedang"`, `80` Yen, kategori `"Olahan"`) agar seluruh 3 tahap output `Penggilingan` bisa dijual di Shop & tampil harganya di `InventoryGui`. |
| 2026-12-24 | FEAT | `PenggilinganConfig`, `PenggilinganInventory`, `PenggilinganServer`, `PenggilinganClient` | Integrasi penuh ke `NatsumoriServer` (`beras_ketan` -> `tepung_kasar` -> `tepung_sedang` -> `tepung_halus`, hapus Tool fisik & `FishingInventoryService`), integrasi `NatsumoriKit` (`setHudUtama`, `notifikasi`, `notifikasiTier`), perbaikan input `Touch` pakai `input.Position`, dan penambahan rate-limit + clamp sudut `clientAngle` di `turnProgressEvent`. |
| 2026-12-24 | FEAT | `Penggilingan` (Studio) & `GilingTepung.md` | Rename struktur `GilingTepung` -> `Penggilingan` (`Workspace.AlatPenggiling`, `PenggilinganEvents`, `PenggilinganGui`, `PenggilinganTools`, `PenggilinganPrompt`), tambah `--!strict` di 4 script, dan tambah dukungan Gamepad PS/Xbox di `PenggilinganClient`. |
| 2026-12-24 | FIX | `AlatPenggiling.HoleFill`, `FallingGrainPart`, `PenggilinganClient` | Selaraskan posisi tuang mangkuk, partikel butiran jatuh (`SpreadAngle 6,6`), dan `HoleFill` tepat ke lubang asli `Cylinder.001` (`dx=+0.465`, diameter `0.24`). |
| 2026-12-24 | FIX | `AlatPenggiling.InteractiveVisuals.StorageJar.JarLid` | Tambahkan part tutup kayu `JarLid` (`VisibleTransp = 0`) yang otomatis menutup toples saat `StageCompleted`. |
| 2026-12-21 | FEAT | `GilingTepung.md` | Pemetaan awal struktur, path `Workspace.Penggiling Tepung`, UI DisplayOrder, dan remotes via MCP. |
