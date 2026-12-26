# SYSTEM: TruthOrDareSystem

**Owner / PIC:** TBD  
**Status:** Active

---

## 1. Struktur Workspace
```text
ServerScriptService
└── TruthOrDareSystem (Folder)
    └── TruthOrDareServer (Script)

ReplicatedStorage
└── TruthOrDareSystem (Folder)
    ├── TruthOrDareConfig (ModuleScript)
    ├── TruthOrDareUI (ModuleScript)
    └── Remotes (Folder)
        ├── RequestSpin, BottleSpinning, PlayerChosen
        ├── SelectChoice, ShowPrompt, TurnEnded, FinishTurn
        ├── ToggleCategory, CategoryStateChanged, RequestCategoryState
        ├── RerollQuestion, SubmitCustomQuestion, CustomQuestionQueued
        └── SeatStateChanged, Notice

StarterGui / StarterPlayerScripts
├── StarterGui.TruthOrDareGui (DisplayOrder: 15, IgnoreGuiInset: true)
└── StarterPlayerScripts.TruthOrDareClient (LocalScript)

Workspace
└── TruthOrDare_Circle (Model: SpinBottle.Body, Seats/)
```

---

## 2. Dependencies & Integrasi
- **DataStore:** Tidak ada (state sesi real-time di server).
- **Filter Teks:** Menggunakan `TextService` untuk moderasi `SubmitCustomQuestion`.
- **UI `DisplayOrder`:** `15` (`StarterGui.TruthOrDareGui`).

---

## 3. API Contracts (Remotes)
- **State Machine Server:** `WAITING -> SPINNING -> CHOOSE_TOD -> SHOW_QUESTION -> NEXT_TURN`.
- **Client -> Server:** `RequestSpin`, `SelectChoice`, `ToggleCategory`, `FinishTurn`, `RequestCategoryState`, `RerollQuestion`, `SubmitCustomQuestion`.
- **Server -> Client:** `BottleSpinning`, `PlayerChosen`, `ShowPrompt`, `TurnEnded`, `CategoryStateChanged`, `SeatStateChanged`, `CustomQuestionQueued`, `Notice`.

---

## 4. Known Issues / TODO
- Target botol di-lock hanya ke kursi bantal yang terisi di `TruthOrDare_Circle.Seats`.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-27 | SEC | `TruthOrDareServer` | Hardening pre-release: rate-limit per-player semua remote (`SelectChoice`, `SubmitCustomQuestion` + batas `FilterStringAsync` 1.5s/2s, `RerollQuestion`, `ToggleCategory`, `FinishTurn`, `RequestCategoryState`), validasi `typeof(enabled) == "boolean"` di `ToggleCategory`, batas panjang mentah `rawText <= 500` sebelum `gsub`, dan cleanup di `PlayerRemoving`. |
| 2026-12-21 | FEAT | `TruthOrDareSystem.md` | Pemetaan awal struktur, state machine, workspace model, dan daftar remotes via MCP. |
