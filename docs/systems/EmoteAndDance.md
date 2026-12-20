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
- Terdapat remote `LoadFavorites` / `SaveFavorites` di `ReplicatedStorage.Remotes` root (duplikat lama) selain di `ReplicatedStorage.Remotes.EmoteRemotes`. `EmoteDataStore` memakai `Remotes.EmoteRemotes`.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-21 | FEAT | `EmoteAndDance.md` | Pemetaan awal struktur, DataStore, remotes, dan catatan duplikat remote via MCP. |
