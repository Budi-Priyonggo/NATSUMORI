# SYSTEM: DailyRewardSystem

**Owner / PIC:** Lead Programmer  
**Status:** Active (Production-Ready)

---

## 1. Struktur Workspace
```text
ServerScriptService
└── DailyRewardSystem (Folder)
    └── DailyRewardServer (Script)

ReplicatedStorage
└── DailyRewardSystem (Folder)
    ├── DailyRewardConfig (ModuleScript) -- Tabel 7 hari, ClaimCooldownSeconds, StreakGraceSeconds, DataStoreName
    └── Remotes (Folder)
        ├── RequestState (RemoteEvent)
        ├── ClaimReward (RemoteEvent)
        ├── StateUpdated (RemoteEvent)
        ├── ClaimResult (RemoteEvent)
        └── TestAction (RemoteEvent)

StarterPlayer.StarterPlayerScripts
└── DailyRewardClient (LocalScript)      -- Menghubungkan DailyRewardSystem ke InventoryGui.HangoutUI.ModalHost.Reward

ServerStorage
└── DailyRewardItems (Folder)
    └── LenteraNatsumori (Tool)          -- Attribute: UIItemId = "lentera_natsumori", DisplayName = "Lentera Natsumori"
```

---

## 2. API Contracts (Remotes)
| Remote | Arah | Payload |
|---|---|---|
| `RequestState` | Client -> Server | *(kosong)* |
| `ClaimReward` | Client -> Server | *(kosong)* |
| `StateUpdated` | Server -> Client | `state` (`streak`, `nextDay`, `canClaim`, `cooldownEndsAt`) |
| `ClaimResult` | Server -> Client | `{ ok: boolean, message: string, reward: table? }` |
| `TestAction` | Client -> Server | `actionName: string` (`"ResetData"` / `"AdvanceDay"` / `"JumpToDay7"`) — hanya aktif di Studio |

---

## 3. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-28 | FEAT | `DailyRewardServer`, `HangoutClient`, `DailyRewardClient` | Tambah auto-open modal Daily Reward 1x per hari kalender (WIB UTC+7) lewat field DataStore `lastAutoOpenDay` (race-free `consumeAutoOpen` + `HangoutUI.OpenModal` BindableEvent). Join ke-2+ di hari yang sama tidak auto-open lagi. |
| 2026-12-27 | FIX | `DailyRewardUI` | Hapus legacy unused `ReplicatedStorage.DailyRewardSystem.DailyRewardUI` (tidak lagi direferensikan; UI sudah memakai `ModalHost.Reward`). |
| 2026-12-27 | UI | `DailyRewardClient` | Tambah baris icon hadiah (`IconRow`) pada kartu `Day1..Day7` saat `DIKLAIM` / `SIAP DIKLAIM`: koin `¥` emas (Yen), icon telur sesuai warna `PetDatabase` (`TelurFestival`, `TelurKuil`, `TelurNaga`), dan sprite asli `LenteraNatsumori` dari `HangoutSystem.UIAssets.Atlas`. |
| 2026-12-24 | SEC | `DailyRewardServer` | Ganti `SetAsync`/`GetAsync` dengan `UpdateAsync` + lock sesi (lease 180s, autosave 60s, release saat keluar/BindToClose). Gagal load/lock -> klaim dinonaktifkan agar data tidak tertimpa default. |
| 2026-12-04 | FIX | `HangoutClient`, `LenteraNatsumori` | Deteksi `'lentera'` pada `kind(tool)` agar memakai sprite lentera dari `UIAssets.Atlas` + atribut `DisplayName`. |
| 2026-12-04 | UI | `DailyRewardClient` | Mengalihkan UI ke modal `InventoryGui.HangoutUI.ModalHost.Reward`; hapus `DailyRewardGui` & ikon TopbarPlus duplikat. |
| 2026-12-03 | UI | `DailyRewardUI` | Mobile hardening: `layoutCard()` memusatkan kartu di area aman `TopbarInset` & hotbar, compact mode (`vp.Y < 460`), 2 kolom (`vp.X < 520`), cleanup koneksi. |
| 2026-12-03 | UI | `DailyRewardUI` | Responsive `ViewportSize` (`MinSize` 240x190). |
| 2026-12-03 | UI | `DailyRewardClient` | `DisplayOrder` 18 -> 30 agar tidak tertimpa sidebar `InventoryGui`. |
