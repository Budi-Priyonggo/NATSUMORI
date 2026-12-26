# SYSTEM: EmoteAndDance

**Owner / PIC:** TBD  
**Status:** Active

---

## 1. Struktur Workspace
```text
ServerScriptService
└── EmoteScript (Folder)
    └── EmoteDataStore (Script)

ReplicatedStorage
├── Emotes (Folder)
├── Dance (Folder)
└── Remotes (Folder)
    ├── LoadFavorites (RemoteEvent)
    ├── SaveFavorites (RemoteEvent)
    └── EmoteRemotes (Folder)
        ├── SaveFavorite (RemoteEvent)
        └── LoadFavorites (RemoteFunction)

StarterGui / StarterPlayerScripts
├── StarterGui.EmoteSystemGui (DisplayOrder: 0; EmoteSystemClient, AutoResize, EmoteButton, MainFrame)
└── StarterPlayerScripts.EmoteTopBar (LocalScript)
```

---

## 2. Dependencies & Integrasi
- **DataStore:** `"PlayerFavoriteEmotes_v1"` (di `EmoteDataStore`).
- **UI `DisplayOrder`:** `0` (`StarterGui.EmoteSystemGui`).

---

## 3. API Contracts (Remotes)
- `ReplicatedStorage.Remotes.EmoteRemotes.LoadFavorites` (`RemoteFunction`, `Client -> Server`)
- `ReplicatedStorage.Remotes.EmoteRemotes.SaveFavorite` (`RemoteEvent`, `Client -> Server`)

---

## 4. Known Issues / TODO
- Terdapat remote `LoadFavorites` / `SaveFavorites` di `ReplicatedStorage.Remotes` root (duplikat lama, tidak dipakai). `EmoteDataStore` & `EmoteSystemClient` memakai `ReplicatedStorage.Remotes.EmoteRemotes`.
- Audit 2026-12-27: `ReplicatedStorage.Dance.Remotes.{LoadFavorites, SaveFavorites, EmoteRemotes.*}` dan `ReplicatedStorage.Dance.{Sync, SyncStatus}` tidak direferensikan script mana pun; `MaterialService["Ungroup di ServerScriptService"].Click/Sync Command` adalah sisa script non-aktif di luar `ServerScriptService`; `StarterPlayerScripts.AvatarContextMenu` baris 29 memanggil `SyncStatus:FireClient` dari LocalScript (perlu dibersihkan terpisah).

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-27 | SEC | `EmoteAndDance.md` | Audit pre-release: `EmoteDataStore` terkonfirmasi sudah hardened (rate-limit, cache, debounce, validasi tipe/panjang, RTBF); catat duplikat remote unused di `RS.Dance.Remotes`, `RS.Remotes` root, dan sisa script di `MaterialService`. |
| 2026-12-27 | FIX | `ReplicatedStorage.Dance.Icon` | Hapus duplikat identik TopbarPlus `ReplicatedStorage.Dance.Icon` (0 diff vs `ReplicatedStorage.Icon`; `EmoteTopBar` sudah memakai `RS.Icon`). |
| 2026-12-24 | FIX | `ReplicatedStorage.{Emotes,Dance.Emotes}` | Hapus 3 animasi emote tanpa permission (`Shake Dance` `138694026614242`, `Tuff` `99195149999804`, `Kawaii Dance` `127118661424463`) — aman, tidak direferensikan script mana pun. |
| 2026-12-21 | SEC | `EmoteDataStore` | Hardening `--!strict`: in-memory cache, debounce save 10s, rate-limit (toggle 0.25s / load 0.5s), validasi tipe/panjang/batas 100 favorit, `task.wait`, `PlayerRemoving` flush & cleanup, `BindToClose`, dan RTBF metadata `{ userId }` (key tetap `Player_<UserId>`). |
| 2026-12-21 | FEAT | `EmoteAndDance.md` | Pemetaan awal struktur, DataStore, remotes, dan catatan duplikat remote via MCP. |
