# SYSTEM: OrigamiSystem

**Owner / PIC:** TBD  
**Status:** Active

---

## 1. Struktur Workspace
```text
ServerScriptService
└── OrigamiSystem (Folder)
    ├── OrigamiService (ModuleScript)
    ├── OrigamiValidator (ModuleScript)
    └── OrigamiServer (Script)

ReplicatedStorage
├── OrigamiModules (Folder) -- OrigamiConfig, dll.
└── Remotes.Origami (Folder)
    ├── OpenWorkshop (RemoteEvent)
    ├── ProgressUpdated (RemoteEvent)
    ├── LevelUp (RemoteEvent)
    ├── StepAccepted (RemoteEvent)
    ├── StepRejected (RemoteEvent)
    ├── CancelSession (RemoteEvent)
    ├── RequestStart (RemoteFunction)
    ├── SubmitStep (RemoteFunction)
    ├── FinishOrigami (RemoteFunction)
    ├── GetProfile (RemoteFunction)
    └── SelectPaperColor (RemoteFunction)

StarterGui / StarterPlayerScripts
├── StarterGui.OrigamiGui (DisplayOrder: 50, IgnoreGuiInset: true; Frames: Workshop, Folding, Result, LevelUp)
└── StarterPlayerScripts.OrigamiClient (LocalScript)
```

---

## 2. Dependencies & Integrasi
- **DataStore:** `"Natsumori_OrigamiProfile_v1"` (di `OrigamiService`).
- **UI `DisplayOrder`:** `50` (`StarterGui.OrigamiGui`).

---

## 3. API Contracts (Remotes)
| Remote | Tipe | Parameter / Return |
|---|---|---|
| `RequestStart` | `RemoteFunction` | `(origamiId: string) -> { ok, sessionId, origamiId, totalSteps, steps }` |
| `SubmitStep` | `RemoteFunction` | `(sessionId: string, stepIndex: number, success: boolean) -> { ok, newIdx / err }` |
| `FinishOrigami` | `RemoteFunction` | `(sessionId: string, clientTime: number, clientErrors: number) -> { ok, stars, expGained, isFirst, ... }` |
| `GetProfile` / `SelectPaperColor` | `RemoteFunction` | Ambil profil / pilih warna kertas |
| `StepAccepted` / `StepRejected` | `RemoteEvent` | Feedback langkah lipatan (`Server -> Client`) |

---

## 4. Known Issues / TODO
- (Kosong)

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-27 | SEC | `Origami{Validator,Service,Server}` | Hardening pre-release: anti-`NaN`/`inf` pada `FinishOrigami` & `AddEXP`, interval minimal `0.35s` & cap `totalSteps` pada `SubmitStep`, validasi `RewardConfig.PaperColors` di `SelectPaperColor`, `GetProfile` mengembalikan `OrigamiUtil.GetProfileForClient`, rate-limit per-remote + cleanup `PlayerRemoving`, serta `UserIds` RTBF pada `Store:UpdateAsync`. |
| 2026-12-21 | FEAT | `OrigamiSystem.md` | Pemetaan awal struktur, DataStore, UI DisplayOrder, dan kontrak API OrigamiSystem via MCP. |
