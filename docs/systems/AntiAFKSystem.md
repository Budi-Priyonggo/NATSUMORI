# SYSTEM: AntiAFKSystem (Anti-AFK Rejoin/Respawn + Posisi Terakhir + Resume Auto Fish)

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Ready Playtest)

---

## 1. Struktur Workspace
```text
ReplicatedStorage
└── AntiAFKSystem (Folder)
    ├── AntiAFKConfig (ModuleScript)       -- Durasi idle (default 17 menit), warning 30s, toggle respawn posisi terakhir & auto-fish, mode Studio soft respawn
    └── Remotes (Folder)
        ├── RequestAntiAFK (RemoteEvent)   -- Client -> Server: memicu rejoin/respawn Anti-AFK
        ├── ResumeState (RemoteEvent)      -- Server -> Client: instruksi re-equip FishingRod & lanjut Auto Fish
        └── UpdateAutoFish (RemoteEvent)   -- Client -> Server: sinkron status aktif & target air Auto Fish

ServerScriptService
└── AntiAFKSystem (Folder)
    └── AntiAFKServer (Script)             -- Tracking CFrame berdiri terakhir, DataStore + TeleportData snapshot, rejoin server sama / soft respawn Studio

StarterPlayer.StarterPlayerScripts
└── AntiAFKClient (LocalScript)            -- Monitor input (PC/HP/Console) + Player.Idled, notifikasi NatsumoriKit, auto re-equip FishingRod
```

---

## 2. Dependencies & Integrasi
- **FishingSystem (`StarterPack.FishingRod.LocalScript`):** Menyetel attribute `FishingAutoEnabled` & `FishingAutoTarget`, mengirim `UpdateAutoFish`, dan membaca `PendingAutoFishResume` saat `FishingRod` di-equip ulang.
- **NatsumoriKit:** Memanggil `NatsumoriKit.notifikasi(...)` untuk peringatan countdown 30 detik sebelum trigger & status resume.
- **DataStore:** `"Natsumori_AntiAFK_v1"` (suffix `"_Studio"` di Studio, RTBF `{ userId }`, dihapus otomatis via `RemoveAsync` setelah dibaca; TTL maksimal `300` detik).

---

## 3. API Contracts (Remotes)
| Remote | Arah | Payload |
|---|---|---|
| `AntiAFKSystem.Remotes.RequestAntiAFK` | Client -> Server | `{ autoFish: boolean, autoTarget: Vector3? }` |
| `AntiAFKSystem.Remotes.UpdateAutoFish` | Client -> Server | `{ active: boolean, target: Vector3? }` |
| `AntiAFKSystem.Remotes.ResumeState` | Server -> Client | `{ autoFish: boolean, autoTarget: Vector3?, fromAntiAFK: boolean }` |

---

## 4. Known Issues / TODO
- Di Roblox Studio (`RunService:IsStudio() == true`), `TeleportService` diblokir oleh engine Roblox sehingga `AntiAFKServer` otomatis menjalankan **soft respawn** (`player:LoadCharacter()`) agar respawn di posisi terakhir + resume Auto Fish tetap mudah dites. Untuk tes cepat, ubah sementara `IDLE_TRIGGER_SECONDS` di `AntiAFKConfig` (misal ke `15`).

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-30 | FEAT | `AntiAFKSystem`, `FishingRod.LocalScript` | Implementasi penuh sistem Anti-AFK (`AntiAFKConfig`, `AntiAFKServer`, `AntiAFKClient`): rejoin server sama sebelum kick 20 menit Roblox (soft respawn di Studio), respawn di posisi berdiri terakhir, dan auto-resume Auto Fish + re-equip `FishingRod`. |
