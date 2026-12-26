# SYSTEM: SambungKataSystem

**Owner / PIC:** TBD  
**Status:** Active

---

## 1. Struktur Workspace
```text
ServerScriptService
└── SambungKataSystem (Folder)
    ├── SambungKataServer (Script)
    └── KamusKata (ModuleScript)

ReplicatedStorage
└── SambungKataEvents (Folder)
    ├── SubmitWordEvent (RemoteEvent)
    ├── UpdateGameUIEvent (RemoteEvent)
    ├── FeedbackEvent (RemoteEvent)
    └── LobbyStatusEvent (RemoteEvent)

StarterGui
└── SambungKataGui (ScreenGui, DisplayOrder: 40)
    ├── SambungKataClient (LocalScript)
    ├── LobbyFrame (Frame)
    └── MainFrame (Frame)

Workspace
├── SambungKataGazebo
└── SambungKataSeats (Seat1, Seat2)
```

---

## 2. Dependencies & Integrasi
- **DataStore:** Tidak ada.
- **UI `DisplayOrder`:** `40` (`StarterGui.SambungKataGui`).
- **Mekanik:** Membutuhkan 2 pemain duduk di `Workspace.SambungKataSeats` (`Seat1` & `Seat2`), durasi giliran `15` detik (`TURN_SECONDS`), antrean `5` detik (`QUEUE_SECONDS`).

---

## 3. API Contracts (Remotes)
| Remote | Arah | Payload |
|---|---|---|
| `SubmitWordEvent` | Client -> Server | Kata yang diajukan pemain |
| `LobbyStatusEvent` | Server -> Client | `{ seatCount, seatedUserIds, countdown, countdownActive, roundActive }` |
| `UpdateGameUIEvent` | Server -> Client | State ronde, giliran aktif, kata terakhir |
| `FeedbackEvent` | Server -> Client | Validasi / pesan error kata |

---

## 4. Known Issues / TODO
- (Kosong)

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-27 | SEC | `SambungKataServer` | Hardening pre-release: rate-limit `SubmitWordEvent` (`0.25s` giliran aktif / `1.0s` feedback bukan giliran), batas panjang mentah `<= 64` karakter sebelum `string.match`/`string.lower` & kata `3..40` huruf, serta cleanup di `PlayerRemoving`. |
| 2026-12-26 | FIX | `SambungKataServer` | Ganti `Workspace:WaitForChild` langsung untuk `SambungKataSeats` dan `SambungKataGazebo` dengan helper pencarian `Workspace` root -> `Workspace.Ga Tau` -> rekursif agar tidak *infinite yield*. |
| 2026-12-21 | FEAT | `SambungKataSystem.md` | Pemetaan awal struktur, DisplayOrder, parameter ronde, dan remotes SambungKataSystem via MCP. |
