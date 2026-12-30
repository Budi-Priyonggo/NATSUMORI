# SYSTEM: LevelSystem (Level Karakter Lv 1..999, Overhead Tier & Top Level Leaderboard)

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Ready Playtest — Siap untuk syarat unlock resep Mochi revisi & fitur masa depan)

---

## 1. Struktur Workspace
```text
ReplicatedStorage
└── LevelSystem (Folder)
    ├── LevelConfig (ModuleScript)       -- Kurva XP 3-fase (Lv 1..999), 8 tier gelar & warna, tabel bobot XP semua aktivitas, encoding OrderedDataStore
    └── Remotes (Folder)
        ├── GetState (RemoteFunction)    -- Snapshot state level & XP awal
        ├── StateUpdated (RemoteEvent)   -- Push live XP gain, level-up, & bonus Yen ke client
        └── ServerAnnounce (RemoteEvent) -- Broadcast milestone 1 server (Lv 50, 100, 200, ..., 999)

ServerScriptService
└── LevelSystem (Folder)
    ├── LevelService (ModuleScript)      -- DataStore ("Natsumori_Level_v1"), OrderedDataStore ("GlobalLevel_v1"), API unlock MeetsLevel, sync Attributes & leaderstats
    ├── LevelServer (Script)             -- Entry point server (LevelService.Start)
    └── LevelLeaderboard (Script)        -- Render papan fisik "TOP LEVEL" (10 besar) di sebelah TOP PLAYTIME

StarterPlayer.StarterPlayerScripts
└── LevelClient (LocalScript)            -- HUD LevelGui (DisplayOrder 22, Putih-Krem + Biru-Navy, auto-hide via NatsumoriKit.setHudUtama), chip "+XX XP", & toast Level Up

Workspace
└── Semua Asset.Asset.Asset Kecil.Leaderboard.leaderboard321 -> Meshes/untitled_Cube.056 (SurfaceGui "LevelBoard")
```

---

## 2. Dependencies & Integrasi
- **Core Services:**
  - `YenService.AddYen` — memberikan bonus Yen saat naik level & milestone besar (`Lv 10..999`).
  - `NatsumoriKit.setHudUtama` & `NatsumoriKit.notifikasiTier` — menyembunyikan `LevelGui` otomatis saat minigame/modal aktif dan menampilkan toast `LEVEL UP!` berbasis tier.
  - `Metaspace.ServerCode` — membaca `player:GetAttribute("Level")` + `LevelConfig.getTierInfo(lv)` untuk merender `Lv. XX - <Gelar>` berwarna tier pada `Head.OverheadUI.TeamLabel`.
- **DataStore:**
  - Utama: `"Natsumori_Level_v1"` (suffix `"_Studio"` di Studio, RTBF key `"User_" .. UserId` + `UserIds`).
  - Leaderboard: `OrderedDataStore` `"GlobalLevel_v1"` (suffix `"_Studio"` di Studio, dapat di-override lewat attribute `LevelStoreOverride` pada folder `Leaderboard`). Skor di-encode `level * 1_000_000 + xp` agar seri level dipecah berdasarkan progres XP saat ini.
- **UI `DisplayOrder`:** `LevelGui` memakai `DisplayOrder = 22` (`IgnoreGuiInset = true`, `ScreenInsets = DeviceSafeInsets`; Mobile: pojok kanan atas sejajar baris topbar di atas `ExtraMenu` agar bebas tombol `ADMIN` & `YenGui`, PC/Console: kiri bawah tepat di atas `YenGui`).
- **Attributes & Leaderstats pada `Player`:**
  - Attributes: `Level` (`number`), `XP` (`number`), `XPNext` (`number`), `LevelTitle` (`string`), `LevelLoaded` (`boolean`).
  - `leaderstats.Level` (`IntValue`).

---

## 3. Desain Kurva XP 3-Fase & Tier Gelar

### Kurva XP (`LevelConfig.getXPForNextLevel`)
- **Fase 1 — Lv 1..50 (Fast & Rewarding, ~1–2 Jam Aktif):** `floor(40 + 4.2 * (L - 1)^1.22)` (`Lv 1→2 = 40 XP`, `Lv 49→50 = 512 XP`, total kumulatif menuju Lv 50 = **`12.391 XP`**). Dirancang sebagai rentang utama untuk membuka resep Mochi revisi & fitur gameplay baru.
- **Fase 2 — Lv 51..200 (Mid Grinding):** `floor(535 + 14 * (L - 49)^1.32)` (`Lv 100→101 = 3.047 XP`, total kumulatif menuju Lv 200 = **`772.589 XP`**). Cocok untuk resep spesial/premium & gelar menengah.
- **Fase 3 — Lv 201..999 (Prestige & Flexing):** `floor(11050 + 32 * (L - 199)^1.38)` (`Lv 500→501 = 95.300 XP`, `Lv 998→999 = 335.139 XP`). Khusus prestise, warna OverheadUI tingkat tinggi, milestone Yen, dan persaingan `TOP LEVEL`.

### Evolusi 8 Tier Gelar & Warna
| Rentang Level | Gelar | Tier Toast | Hex Warna |
|---|---|---|---|
| `Lv 1 – 24` | `Pendatang Desa` | `common` | `#F4EEDC` |
| `Lv 25 – 49` | `Perajin Muda` | `uncommon` | `#8CE0A8` |
| `Lv 50 – 99` | `Ahli Natsumori` | `rare` | `#4DA3FF` |
| `Lv 100 – 199` | `Master Kuliner` | `rare` | `#48D4FF` |
| `Lv 200 – 499` | `Tetua Desa` | `epic` | `#C490FF` |
| `Lv 500 – 899` | `Legenda Natsumori` | `legendary` | `#FFD700` |
| `Lv 900 – 998` | `Penjaga Agung` | `mythic` | `#FF735A` |
| `Lv 999` | `Dewa Natsumori` | `secret` | `#FFCD46` |

---

## 4. Sumber XP & API Contracts

### Hook Aktivitas Server-Authoritative (`LevelService.AwardActivity`)
| Aktivitas (`activity`) | Script Pemanggil | Perolehan XP (`LevelConfig.XP_REWARDS`) |
|---|---|---|
| `panen` | `HarvestServer` | `Common/Biasa = 10`, `Rare = 24`, `Epic = 55` per item |
| `buat_tepung` | `PenggilinganServer` | `tepung_kasar = 20`, `tepung_sedang = 28`, `tepung_halus = 40` |
| `buat_selai` | `SelaiServer` | `45` XP |
| `buat_anko` | `RedBeanServer` | `50` XP |
| `buat_mochi` | `MochiServer` | Base `95` (`Biasa`) / `135` (`Rare`) / `210` (`Epic`) + `30` (`lembut`) + `45` (`GRADE S`) / `15` (`GRADE A`) |
| `jual_mochi` | `MochiShopServer` | `20` XP per Mochi terjual |
| `tangkap_ikan` | `FishingServer` | `Common 18`, `Uncommon 25`, `Rare 55`, `Epic 130`, `Legendary 320`, `Mythic 750`, `Secret 1800` |
| `klaim_quest` | `QuestService` | `Harian 90`, `Main Quest (alur) 140`, `Side/Flex 180..1600` sesuai rarity |

### Module Functions (`ServerScriptService.LevelSystem.LevelService`)
| Fungsi | Return | Keterangan |
|---|---|---|
| `LevelService.IsReady(player)` | `boolean` | `true` jika DataStore level pemain sudah siap |
| `LevelService.GetLevel(player)` | `number` | Level pemain saat ini (`1..999`) |
| `LevelService.GetXP(player)` | `(number, number)` | `(xpSekarang, xpButuhKeLevelBerikutnya)` |
| `LevelService.MeetsLevel(player, reqLevel)` | `boolean` | Helper validasi syarat level untuk fitur/resep baru |
| `LevelService.AddXP(player, amount, source?)` | `(boolean, number, boolean)` | `(ok, newLevel, leveledUp)` |
| `LevelService.AwardActivity(player, activity, qty?, meta?)` | `(boolean, number, boolean)` | Hitung & tambah XP otomatis sesuai `LevelConfig` |
| `LevelService.SetLevelAdmin(player, targetLevel)` | `boolean` | Helper khusus testing/admin oleh Lead |

---

## 5. Known Issues / TODO
- Saat revisi konsep Mochi dimulai, tambahkan field `requiredLevel` pada `MochiRecipeConfig` dan panggil `LevelService.MeetsLevel(plr, recipe.requiredLevel)` di `MochiServer` serta tampilkan badge gembok `Lv. XX` di `MochiRecipeBookClient`.

---

## 6. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-30 | UI/FEAT | `Metaspace.ServerCode`, `StarterPlayerScripts.LevelClient` | Hapus angka `Lv. XX - ` dari `Head.OverheadUI.TeamLabel` (hanya tampilkan gelar/rank berwarna tier), serta jadikan panel HUD `Lv.` bisa diklik untuk membuka modal **Daftar Title** (`LevelTitleModalGui`, tema Putih-Krem + Biru-Navy, `setHudUtama(false/true)`, support Console `ButtonB`). |
| 2026-12-27 | UI/FIX | `StarterPlayerScripts.LevelClient` | Pindahkan posisi `LevelPanel` khusus **Mobile (`TouchEnabled`)** ke **pojok kanan atas** (baris topbar di atas `ExtraMenu` dengan `IgnoreGuiInset = true` + `DeviceSafeInsets` + `GuiService.TopbarInset`) agar tidak menabrak tombol `ADMIN` (`BERGAULAdminClient` @ `0,14,0,105`), serta arahkan pop chip `+XX XP` ke kiri panel agar tidak terpotong di tepi kanan layar. |
| 2026-12-27 | FEAT | `LevelSystem`, `LevelClient`, `Metaspace.ServerCode`, `LevelBoard`, 8 Server Hooks | Implementasi penuh sistem Level Karakter (`Lv 1..999`, kurva 3-fase Lv 1–50 ~1–2 jam), DataStore `Natsumori_Level_v1` RTBF, papan fisik `TOP LEVEL` (`GlobalLevel_v1`), integrasi `Head.OverheadUI`, HUD `LevelGui` (`DisplayOrder 22` + `setHudUtama`), dan hook XP di Mancing, Harvest, Tepung, Selai, Anko, Mochi, Jual Mochi, serta Klaim Quest. |
