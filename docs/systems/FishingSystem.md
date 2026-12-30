# SYSTEM: FishingSystem

**Owner / PIC:** TBD  
**Status:** Active

---

## 1. Struktur Workspace
```text
ServerScriptService
├── FishingServer (Script)
├── FishingMotion (ModuleScript)
├── FishProfile (ModuleScript)
└── FishingInventoryService (ModuleScript)

ReplicatedStorage
├── FishData (ModuleScript)
└── FishingSystem (Folder)
    ├── FishDatabase (ModuleScript)
    ├── RarityConfig (ModuleScript)
    ├── FishingRNG (ModuleScript)
    ├── FishingSettings (ModuleScript)
    ├── FishSizing (ModuleScript)
    ├── FishingCatch (RemoteEvent)
    └── FishModels (Folder)

StarterGui / StarterPlayerScripts
├── StarterGui.FishingUI (Folder) -> CatchRevealScript
└── StarterPlayerScripts.FishingMotionClient (LocalScript)
```

---

## 2. Dependencies & Integrasi
- **Core Services:**
  - `FishingInventoryService` terhubung dengan `HangoutInventoryServer` (Preferensi, Favorite, Hotbar, Discard) dan `BERGAULMerchantServer` (`TradeState` jual ikan).
  - `FishingServer` mengecek `ReplicatedStorage.BERGAULMaintenance:GetAttribute("FishingEnabled")`.
  - `BERGAULMaintenance.ResetFishing` (`BindableFunction`) memanggil cleanup state memancing di `FishingServer`.
- **DataStore:** `"BERGAUL_FishingInventory_v1"` (suffix `"_Studio"` di Studio).
- **Attributes:** `FishInventoryBusy` (pada `Player`), `FishingWaiting` (pada `Character`), `FishId` (pada `Tool`).

---

## 3. API Contracts (Remotes / Module Functions)
| Remote / Fungsi | Arah | Payload / Parameter |
|---|---|---|
| `FishingSystem.FishingCatch` | Client <-> Server | `action: "Cast" \| "Cancel" \| ...`, `target: Vector3?` |
| `FishingInventoryService.Count(player)` | Module | Mengembalikan jumlah ikan di inventory |
| `FishingInventoryService.Capacity(player)` | Module | Mengembalikan kapasitas tas ikan saat ini |
| `FishingInventoryService.Ready(player)` | Module | `boolean` kesiapan DataStore |

---

## 4. Known Issues / TODO
- Pastikan seluruh transaksi jual ikan tetap melalui `BERGAULMerchantServer` agar sinkron dengan `YenService`.

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-30 | FEAT | `StarterPack.FishingRod.LocalScript` | Integrasikan hook `AntiAFKSystem` (`FishingAutoEnabled`, `FishingAutoTarget`, `UpdateAutoFish`, `PendingAutoFishResume`) agar status & titik target Auto Fish tetap lanjut otomatis setelah respawn/rejoin Anti-AFK. |
| 2026-12-30 | UI | `ReplicatedStorage.HangoutSystem.NewFishIcons` | Tambah 3 Asset ID icon ikan yang sebelumnya kosong di `FishDatabase`: `UmiBotan` (`101699854958245`), `KoiFish` / Nishiki Koi (`125699794123256`), dan `WagassRedtail` (`74226626902381`). |
| 2026-12-28 | UI | `StarterGui.FishingUI.CatchRevealScript`, `StarterPack.FishingRod.LocalScript` | Hapus teks hasil tangkapan di tombol `Action` bawah (kembali ke status default / `Auto Fish aktif | NICE`) dan hapus keterangan harga (`Yen`) dari toast `CatchRevealScript` sehingga hanya tampil `Dapat <Nama> [<Rarity>] | <Berat> kg` di toast atas. |
| 2026-12-28 | FIX | `StarterPack.FishingRod.LocalScript` | Hapus ketergantungan `HangoutSystem.FishingUIAssets` yang memicu infinite yield (mekanik mancing manual & otomatis mati total); ganti `CastMeter`, `BiteIndicator`, dan `CastGrade` dengan UI prosedural Luau tema Putih-Krem + Biru-Navy (`--!strict`, `ButtonX`/`ButtonR2` console support, `loadstring` + playtest verified tanpa error). |
| 2026-12-27 | FEAT | `ServerScriptService.FishingServer` | Integrasikan hook XP `LevelService.AwardActivity(p, "tangkap_ikan", 1, { fishId, fishName, rarity })` saat ikan berhasil ditangkap (`18..1800 XP` sesuai tier rarity). |
| 2026-12-27 | FIX | `ServerStorage.FishReplacementBackup_20261020` | Hapus sound `Angry` (`rbxassetid://3969849183`) di backup `IkanHiu_Model` yang memicu error permission di console Studio (0 instance tersisa di live `FishModels`). |
| 2026-12-26 | FEAT | `ServerScriptService.FishingServer` | Integrasikan hook `QuestService.lapor(p, "tangkap_ikan", 1, { fishId, fishName, rarity })` saat tangkapan ikan berhasil disimpan untuk progres & flexing tab `Mancing` di `QuestSystem`. |
| 2026-12-21 | FEAT | `NatsumoriKit`, `FishingServer`, `CatchRevealScript` | Terapkan Opsi B + upgrade visual: `NatsumoriKit.notifikasiTier(teks, rarity)` dengan tinted background gelap, border/ketebalan/lebar/durasi/pop sesuai tier, dan tag `[Rarity]` berwarna via `RichText` (escaped aman; teks isi tetap Putih-Krem) + pengumuman server `"ServerCatchAnnounce"` untuk `Mythic` & `Secret`. |
| 2026-12-21 | UI | `StarterGui.FishingUI.CatchRevealScript` | Ganti popup gelap `FishingCatchReveal` dengan toast global `NatsumoriKit.notifikasi` (warna teks standar Putih-Krem agar konsisten). |
| 2026-12-21 | FIX | `ReplicatedStorage.FishData` | Perbaiki syntax error L47 akibat duplikasi concat (`return FishDatalocal FishData = {}`); tabel versi baru (93 baris) dipertahankan dan terverifikasi `compile=true`. |
| 2026-12-21 | FEAT | `FishingSystem.md` | Pemetaan awal struktur, DataStore, dependencies, dan kontrak FishingSystem dari Studio via MCP. |
