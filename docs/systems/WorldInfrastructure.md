# SYSTEM: WorldInfrastructure (Metaspace, DayNight, Audio, Promo)

**Owner / PIC:** TBD  
**Status:** Active (Promo sebagian Disabled)

---

## 1. Struktur Workspace
```text
ServerScriptService
├── Metaspace (Folder)
│   └── ServerCode (Script)
├── TugasDayNight (Folder)
│   └── DayNightController (Script)        -- Active (TweenService Siang/Sore/Malam, 35 menit/hari)
├── NatsumoriPromoStudioLoader (Script)
└── NatsumoriGameplayStudioServer (Script)

ReplicatedStorage
├── Metaspace (Folder) -- SettingsModule, GraphicsQuality, overheadUI/, overheadEvents/
└── Icon (ModuleScript)  -- Library TopbarPlus

StarterPlayer.StarterPlayerScripts
├── Metaspace (Folder) -- PlayerScript
├── NATSUMORIMusicClient (LocalScript)
├── ResponsiveGUI (LocalScript)
├── SimpleWalkAnimation (LocalScript)
├── AvatarContextMenu (LocalScript)
├── SyncNotify (LocalScript)
├── NatsumoriPromoPreview (LocalScript)
├── NatsumoriRealGameplayDirector (LocalScript)
├── NATSUMORICinematicClient (LocalScript) -- Disabled (Enabled = false)
└── NatsumoriCinematicPromo (LocalScript)   -- Disabled (Enabled = false)

StarterCharacterScripts
└── Metaspace.CharacterScript
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `Metaspace.ServerCode` membaca `player:GetAttribute("AdminRole")` dari `BERGAULAdmin` untuk menampilkan rank (`Owner` / `Developer` / `Admin`) pada `Head.OverheadUI.RankLabel`, serta membaca `player:GetAttribute("Level")` + `ReplicatedStorage.LevelSystem.LevelConfig` untuk menampilkan `Lv. XX - <Gelar>` berwarna tier pada `Head.OverheadUI.TeamLabel`.
- **DataStore:** Tidak ada.
- **TopbarPlus:** `ReplicatedStorage.Icon` dipakai lintas client untuk ikon topbar (jika diperlukan).

---

## 3. API Contracts (Remotes / Module Functions)
- `ReplicatedStorage.Metaspace.overheadEvents` — Event internal untuk sinkronisasi AFK/OverheadUI.
- `ReplicatedStorage.Sync` & `ReplicatedStorage.SyncStatus` (`RemoteEvent`) — Dipakai untuk sinkronisasi client (`SyncNotify`).

---

## 4. Known Issues / TODO
- **Konflik Lighting (`Resolved`):** `ServerScriptService.DayNightCycle` (legacy disabled) sudah dihapus; hanya `ServerScriptService.TugasDayNight.DayNightController` yang aktif mengatur `Lighting` secara tunggal.
- **Promo Scripts:** `NATSUMORICinematicClient` & `NatsumoriCinematicPromo` sengaja di-disable (`Enabled = false`) agar tidak menutupi UI utama. `NatsumoriGameplayStudioServer` sudah dijaga `if not Run:IsStudio() then return end`.
- **Bonus Audit (`Resolved`):** 12x free-model backdoor script di `Workspace.Semua Asset.Asset.Asset Kecil.Dermaga.Papan Dermaga.Boat Dock.Part.Mesh.Configuration.AccessoryDescription.Script` (`if not RunService:IsStudio() then task.wait(75) require(script.Parent.AssetId) end`) sudah dihapus, plus 3x fake error/phishing `CoreValidation` (+15 LocalScript) di `White Flower Bush`, 5x `CustomHitHandler` decompiled di `LampuMAP.Post`, dan 1x `Hierarchy` (disabled) + 2 module di `Beach Bar`.
- **Pre-Release Reminder:** `NatsumoriServer.CONFIG.MODE_TES = true` dan `PRODUK_LEWATI = 0` wajib diset sebelum rilis publik.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-30 | UI/PERF | `Lighting`, `TugasDayNight.DayNightController` | Naikkan tingkat kecerahan seluruh fase (`Siang`: `Ambient` 115/118/128, `OutdoorAmbient` 150/154/165, `Brightness` 2.4, `Exposure` 0.05; `Sore`/`Malam` ikut diperterang + baseline `Lighting` Edit mode disamakan) dan perluas auto-off siang hari ke **seluruh lampu map** (`daftarLampu`, ~227 lampu — bukan hanya `LampuMAP`). |
| 2026-12-27 | FEAT/UI | `Metaspace.ServerCode` | Sinkronkan `Head.OverheadUI.TeamLabel` secara real-time dengan `player:GetAttribute("Level")` (`Lv. XX - <Gelar>` + evolusi warna 8 tier dari `LevelConfig` + `UIStroke` gelap agar terbaca di siang/malam), menggantikan teks placeholder `"MetaSpace"`. |
| 2026-12-27 | PERF | `Workspace` / `DayNightController` / `GraphicsQuality` | Optimasi mobile (HP): hapus model sisa `Dance Gui & Sync Recreate`, `StreamingTargetRadius` `640→448`, `ModelStreamingMode.Persistent` (`8→0`), `MeshPart.RenderFidelity` `Precise→Automatic` (`1.110`), matikan `CastShadow` (`20.231→9.212`, `-11.019`), `CanTouch` non-collide (`1.559→40`), rapikan `Neon` ganda/tak terlihat (`384→253`), clamp 12 lampu `Kuil Utama` (`Range 50→36`), throttle `ParticleEmitter` (`5.032→1.822/dtk`), auto-off 133 lampu `LampuMAP` saat `Siang`, dan preset `MOBILE_AUTO` pada `GraphicsQuality` (perangkat touch). |
| 2026-12-27 | SEC | `White Flower Bush` / `LampuMAP` / `Beach Bar` | Hapus 26 script sisa free-model/malware (0 referensi): 3x `CoreValidation` (+15 LocalScript phishing), 5x `CustomHitHandler` (Synapse decompile), dan 1x `Hierarchy` disabled (+2 module `Layout`/`Type`). |
| 2026-12-27 | SEC | `Dermaga` / `DayNightCycle` | Hapus 12x free-model backdoor `require(script.Parent.AssetId)` di `Dermaga.Papan Dermaga.Boat Dock` dan hapus legacy disabled `ServerScriptService.DayNightCycle`. |
| 2026-12-27 | UI | `TugasDayNight.DayNightController` | Naikkan lighting fase `Malam` ke *Cozy Moonlight* (`Ambient` 55/65/95, `OutdoorAmbient` 85/98/130, `Brightness` 1.0, `Exposure` -0.05), ikut tween `VisualGrade` (`Brightness`/`Contrast`), serta auto-boost 208 lampu map (`PointLight`/`SpotLight`/`SurfaceLight`) saat `Sore`/`Malam` dengan clamp aman (`MAX_BRIGHTNESS=3.5`, `MAX_RANGE=42`, mengabaikan `Tool`/karakter/`IgnoreDayNight=true`). |
| 2026-12-21 | PERF | `Workspace` | Audit performa: anchor `+768` part statis (`Tanaman Gandum`, `Coral Reef`, `Ramen shop`, `VillageHouse2`, `Toko Kecil`, `Batu Lain`, `Alat Mochi`; sisa 164 kebanyakan NPC), matikan `Shadows` pada `56` lampu dekorasi (sisa 0), dan disable 3x `Bunga.Plant.Script` (loop CFrame server + `Hello world!`). |
| 2026-12-21 | DOCS | `WorldInfrastructure.md` | Verifikasi Studio: `DayNightCycle` sudah `Enabled = false`, hanya `TugasDayNight.DayNightController` yang aktif (tidak ada konflik Lighting). |
| 2026-12-21 | FEAT | `WorldInfrastructure.md` | Pemetaan awal Metaspace, DayNight, Audio, TopbarPlus, dan Promo scripts dari Roblox Studio via MCP. |
