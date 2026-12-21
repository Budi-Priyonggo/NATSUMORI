# SYSTEM: WorldInfrastructure (Metaspace, DayNight, Audio, Promo)

**Owner / PIC:** TBD  
**Status:** Active (Promo sebagian Disabled)

---

## 1. Struktur Workspace
```text
ServerScriptService
├── Metaspace (Folder)
│   └── ServerCode (Script)
├── DayNightCycle (Script)                 -- Disabled (Enabled = false, digantikan TugasDayNight)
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
- **Core Services:** `Metaspace.ServerCode` membaca `player:GetAttribute("AdminRole")` dari `BERGAULAdmin` untuk menampilkan rank (`Owner` / `Developer` / `Admin`) pada `Head.OverheadUI.RankLabel`.
- **DataStore:** Tidak ada.
- **TopbarPlus:** `ReplicatedStorage.Icon` dipakai lintas client untuk ikon topbar (jika diperlukan).

---

## 3. API Contracts (Remotes / Module Functions)
- `ReplicatedStorage.Metaspace.overheadEvents` — Event internal untuk sinkronisasi AFK/OverheadUI.
- `ReplicatedStorage.Sync` & `ReplicatedStorage.SyncStatus` (`RemoteEvent`) — Dipakai untuk sinkronisasi client (`SyncNotify`).

---

## 4. Known Issues / TODO
- **Konflik Lighting (`Resolved`):** `ServerScriptService.DayNightCycle` sudah terverifikasi `Enabled = false`; hanya `ServerScriptService.TugasDayNight.DayNightController` yang aktif mengatur `Lighting` secara tunggal.
- **Promo Scripts:** `NATSUMORICinematicClient` & `NatsumoriCinematicPromo` sengaja di-disable (`Enabled = false`) agar tidak menutupi UI utama.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-21 | DOCS | `WorldInfrastructure.md` | Verifikasi Studio: `DayNightCycle` sudah `Enabled = false`, hanya `TugasDayNight.DayNightController` yang aktif (tidak ada konflik Lighting). |
| 2026-12-21 | FEAT | `WorldInfrastructure.md` | Pemetaan awal Metaspace, DayNight, Audio, TopbarPlus, dan Promo scripts dari Roblox Studio via MCP. |
