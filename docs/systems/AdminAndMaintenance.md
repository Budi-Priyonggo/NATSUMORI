# SYSTEM: AdminAndMaintenance (BERGAULAdmin & BERGAULMaintenance)

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Lead-Only)

---

## 1. Struktur Workspace
```text
ServerScriptService
├── BERGAULAdmin (Folder)
│   ├── Permissions (ModuleScript)
│   ├── AdminService (ModuleScript)
│   ├── AdminServer (Script)
│   └── GlobalAnnouncements (ModuleScript)
└── BERGAULMaintenance (Folder)
    ├── Service (ModuleScript)
    ├── Server (Script)
    └── ResetFishing (BindableFunction)

ReplicatedStorage
├── BERGAULAdmin (Folder)
│   ├── Request (RemoteFunction)
│   └── Notice (RemoteEvent)
└── BERGAULMaintenance (Folder) -- Attributes: FishingEnabled, InventoryActionsEnabled, ShopEnabled
    ├── Request (RemoteFunction)
    └── Control (RemoteEvent)

StarterPlayer.StarterPlayerScripts
├── BERGAULAdminClient (LocalScript)
└── BERGAULMaintenanceClient (LocalScript)
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `AdminService` menyetel attribute `AdminRole` pada `Player` (dibaca oleh `Metaspace.ServerCode` untuk `RankLabel` di `OverheadUI`) dan attribute `AdminFlying` (`boolean`) saat mode terbang admin aktif.
- **DataStore:** `"BERGAUL_Admin_v1"` (suffix `"_Studio"` di Studio).
- **Maintenance Flags (`ReplicatedStorage.BERGAULMaintenance` Attributes):**
  - `FishingEnabled` (`boolean`) — dicek oleh `FishingServer`.
  - `InventoryActionsEnabled` (`boolean`) — dicek oleh `HangoutInventoryServer`.
  - `ShopEnabled` (`boolean`) — dicek oleh `BERGAULMerchantServer`.
- **`ResetFishing` (`BindableFunction`):** Dipanggil oleh `BERGAULMerchantServer` saat membuka toko untuk membatalkan state memancing player.

---

## 3. API Contracts (Remotes / Module Functions)
| Remote / Bindable | Arah | Keterangan |
|---|---|---|
| `BERGAULAdmin.Request` | Client -> Server | Eksekusi perintah admin (divalidasi `Permissions`), termasuk action `Fly` (`enabled?: boolean`) untuk level >= 1 (`Admin`, `Developer`, `Owner`) |
| `BERGAULAdmin.Notice` | Server -> Client | Pengumuman global / notifikasi admin |
| `BERGAULMaintenance.Request` | Client -> Server | Query/ubah status maintenance |
| `BERGAULMaintenance.Control` | Server -> Client | Broadcast perubahan status maintenance |
| `ResetFishing` | Server -> Server (`BindableFunction`) | `(player: Player) -> boolean` |

### Admin Fly (Multi-Platform)
- **Akses:** Role `Admin`, `Developer`, atau `Owner` (`Permissions.required.Fly = 1`). Otomatis mati saat respawn atau role diturunkan ke `Player`.
- **Toggle:** Tombol `Terbang` di panel `BERGAULAdmin`, chat command `/fly`, atau hotkey `V` (PC).
- **Kontrol:** PC (`WASD` relatif kamera, `Space` naik, `LeftControl`/`C` turun, `LeftShift` boost `1.8x`, `+`/`-` ubah kecepatan), HP/Tablet (joystick + overlay `FlyHud`: `Turun`, `Naik`, `-`, `45..450 st/s` tap preset, `+`, `Matiin`), Console (`Analog kiri`, `ButtonA` naik, `ButtonB` turun, `ButtonR2` boost).
- **Fisika & HUD:** `LinearVelocity` + `AlignOrientation` + `Humanoid.PlatformStand = true` (range `25..450 st/s`, step `25`, boost `1.8x` cap `650`). Otomatis memanggil `NatsumoriKit.setHudUtama(false/true)` untuk menyembunyikan `InventoryGui` & `YenGui` selama terbang agar tidak bertabrakan dengan `FlyHud`. Notifikasi memakai `NatsumoriKit.notifikasi(...)`.

---

## 4. Known Issues / TODO
- Lead-only system; jangan ubah permission atau maintenance flags tanpa izin Lead.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-27 | FIX | `FlyClient`, `BERGAULAdminClient` | Disable script duplikat `StarterPlayerScripts.FlyClient` (`Alt` fly tanpa cek role yang bentrok fisika dengan Admin Fly), perkeras `stopFly()` (hapus sisa `AdminFly*`, reset velocity, `AutoRotate = true`, `ChangeState(GettingUp)`), dan pastikan keluar mode terbang (`requestToggleFly(false)`) langsung memanggil `stopFly()` lokal tanpa bisa nyangkut di `flyBusy`/error server. |
| 2026-12-26 | FIX | `BERGAULAdminClient` | Mute suara langkah kaki & gerakan (`Running`, `Climbing`, `Landing`, `FreeFalling`, `Jumping`) selama mode terbang aktif lalu restore `Volume` aslinya saat keluar. |
| 2026-12-26 | UI | `BERGAULAdminClient` | Upgrade `FlyHud` dengan tombol `-`/`+` (25–450 st/s, step 25, boost 1.8x cap 650, hotkey `+`/`-`) & auto-hide `InventoryGui`/`YenGui` via `NatsumoriKit.setHudUtama(false/true)` saat mode terbang aktif. |
| 2026-12-26 | FIX | `BERGAULAdmin` | Tambah UserId `5446714454` (`LOUXIE16`) ke `Permissions.owners` & perbaiki fallback role Studio di `AdminService` (`roles[userId] = 'Developer'` saat DataStore gagal diakses). |
| 2026-12-26 | FEAT | `BERGAULAdmin` | Tambah fitur Admin Fly server-authoritative (`Fly` action, attribute `AdminFlying`, `/fly`, `V`, tombol panel, & overlay multi-platform `FlyHud` dengan `LinearVelocity` + `AlignOrientation`). |
| 2026-12-21 | FEAT | `AdminAndMaintenance.md` | Pemetaan awal struktur `BERGAULAdmin` & `BERGAULMaintenance` dari Roblox Studio via MCP. |
