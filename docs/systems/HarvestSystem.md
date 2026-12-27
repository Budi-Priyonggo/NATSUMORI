# SYSTEM: HarvestSystem (Panen Tanaman & Buah)

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Ready Playtest — Red Bean siap di config, aktif otomatis saat model masuk)

---

## 1. Struktur Workspace
```text
ReplicatedStorage
├── HarvestConfig (ModuleScript)             -- Konfigurasi 7 jenis tanaman (Opsi B: Grinding Keras), rarity, Golden Harvest, & DayNightCycle boost
└── HarvestEvents (Folder, auto-created)
    └── HarvestFeedback (RemoteEvent)        -- Server -> Client feedback panen, rebutan gagal, & pengumuman Epic 1 server

ServerScriptService
└── HarvestServer (Script)                   -- 1 script terpusat mengelola 774 titik panen aktif (Opsi A: 1× panen konsisten; termasuk 184 gandum di Workspace.Folder) secara server-wide

StarterPlayer.StarterPlayerScripts
└── HarvestClient (LocalScript)              -- Toast NatsumoriKit.notifikasiTier, partikel petik, audio terverifikasi, kilau Golden Harvest, & label "Sedang tumbuh..."

Workspace
└── Tanaman  (Folder)                        -- Root tanaman map (Tanaman Gandum, Strowberry, Pohon Mangga, Pohon Kiwi, Pohon Coklat, Pohon Anggur, + Red Bean menyusul)
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `NatsumoriServer` (`siap`, `tambah`), `NatsumoriKit` (`notifikasi`, `notifikasiTier`), `Lighting.ClockTime` (`DayNightCycle`), `MochiPriceConfig` (sinkronisasi ID item).
- **DataStore:** Mengikuti DataStore persisten `NatsumoriServer` (`Natsumori_ProductionInv_v1`), tidak membuat DataStore/Tool baru.
- **UI `DisplayOrder`:** Memakai `NatsumoriToastGui` (`DisplayOrder = 60` via `NatsumoriKit`); indikator cooldown memakai `BillboardGui` lokal dengan live countdown `"Tumbuh MM:SS"` (`MaxDistance = 16`, tema Putih-Krem + Biru-Navy).
- **Tags & Attributes (`CollectionService`):**
  - `Harvestable` (+ Attribute `CropType` string) — opsional untuk mendaftarkan model tanaman baru di luar `Workspace["Tanaman "]`.
  - `GoldenHarvestNode` — tag runtime pada `HarvestAnchor` untuk efek kilau emas (4% peluang spawn/respawn).
  - `HarvestCoolingDown` — tag runtime pada `HarvestAnchor` saat node habis/cooldown (memunculkan label live countdown `"Tumbuh MM:SS"`).
  - `RespawnAt` (Attribute number pada `HarvestAnchor`) — timestamp `workspace:GetServerTimeNow()` kapan tanaman tumbuh kembali (sinkron ke semua client & late-joiner tanpa spam RemoteEvent).

---

## 3. Daftar Tanaman & Balancing (Opsi B — Grinding Keras, Server-Wide)
| Crop ID | Folder di `Workspace["Tanaman "]` | Jumlah Aktif | Mode Hilang Buah | Drop / Panen | Respawn Server-Wide |
|---|---|---|---|---|---|
| `beras_ketan` | `Tanaman Gandum` + 2 `Workspace.Folder` | 332 rumpun (148 + 184) | `parts` (bulir hilang, batang tetap) | 1–2 `beras_ketan` | 240 dtk (4 mnt) |
| `buah_stroberi` | `Strowberry` (6 folder patch) | 207 aktif *(2 kosong dilewati)* | `model` + `cooldownVisual = "shrink"` (semak tetap ada, mengecil 72% & redup) | 1 `buah_stroberi_*` | 300 dtk (5 mnt) / semak |
| `buah_mangga` | `Pohon Mangga` | 52 pohon | `parts` (`Mango_Fruits.001` hilang sekaligus) | 2–3 `buah_mangga_*` | 210 dtk (3.5 mnt) |
| `buah_kiwi` | `Pohon Kiwi` | 67 pohon | `parts` (`KIWI - Fruits` hilang sekaligus) | 2–3 `buah_kiwi_*` | 240 dtk (4 mnt) |
| `buah_coklat` | `Pohon Coklat` | 51 pohon | `parts` (seluruh `Cacao` hilang sekaligus, konsisten Opsi A) | 2–3 `buah_coklat_*` | 210 dtk (3.5 mnt) |
| `buah_anggur` | `Pohon Anggur` | 65 pohon | `parts` (`TREE_FRUITS` hilang sekaligus) | 2–3 `buah_anggur_*` | 240 dtk (4 mnt) |
| `redbean` | `Red Bean` *(menyusul)* | 0 *(auto-detect)* | `model` | 1–2 `redbean` | 210 dtk (3.5 mnt) |

### Mekanik Khusus
- **Rarity Buah:** Dasar `75% Biasa / 20% Rare / 5% Epic`.
- **DayNightCycle Boost:** Pagi (`05:30–08:30`) & Senja (`16:30–19:00`) memberi `+5% Rare` (`70/25/5`).
- **Golden Harvest (4%):** Buah ber-rarity dijamin `75% Rare / 25% Epic`; non-rarity (`beras_ketan`, `redbean`) mendapat bonus `qty × 2`.
- **Anti-Exploit & Atomic Race Lock:** `HoldDuration = 0.8s`, validasi jarak server `<= 18 stud`, debounce `0.5s`, kunci atomik saat 2 pemain rebutan 1 buah bersamaan (pemain yang kalah mendapat toast `"Yah, keburu dipetik pemain lain!"`).
- **Pilih Buah Terdekat & Hide Bayangan:** Untuk pohon multi-buah (`Pohon Coklat`), server selalu memilih slot `Cacao` **terdekat dengan posisi pemain** (tetap memprioritaskan slot Golden terdekat jika ada) dan mematikan `CastShadow` (`CastShadow = false`) bersama `Transparency = 1` & `CanCollide = false` saat buah disembunyikan.
- **Pengumuman Epic 1 Server:** Setiap drop `Epic` mengirim `notifikasiTier(..., "Epic")` ke pemain lain di server.
- **Optimasi Performa Kebun (Mobile/Low-End PC):** Pada `3.781` `BasePart` di `Workspace["Tanaman "]` + 2 `Workspace.Folder`, `CanTouch`/`CanQuery` dimatikan (`3.775` part), `CastShadow = false` pada daun/buah/gandum (`2.724` part; `1.057` batang & `Tanah Gandum` tetap berbayangan), `CanCollide = false` pada gandum/daun/buah/stroberi (`2.566` part; batang & tanah tetap solid), `MeshPart.RenderFidelity = Performance` (`2.251`), dan `CollisionFidelity = Box` (`2.056`). `Workspace.StreamingTargetRadius` diturunkan dari `1024` → `640` stud (hemat ~61% luas area ter-load, aman dengan `PauseOutsideLoadedArea` & `CollectionService` sinyal di `HarvestClient`). `HarvestServer` otomatis menyimpan nilai teroptimasi tersebut saat startup.

---

## 4. API Contracts (Remotes / Module Functions)
| Remote / Fungsi | Arah | Payload / Parameter |
|---|---|---|
| `HarvestEvents.HarvestFeedback` (`kind = "harvest"`) | Server -> Client | `{ kind, itemId, itemName, qty, rarity, isGolden, boostLabel, pos }` |
| `HarvestEvents.HarvestFeedback` (`kind = "taken"`) | Server -> Client | `{ kind = "taken" }` |
| `HarvestEvents.HarvestFeedback` (`kind = "epic_announce"`) | Server -> Client | `{ kind, playerName, itemName, isGolden }` |
| `HarvestConfig.getCropIdByFolderName(name)` | Module (Shared) | Mengembalikan `cropId` dari nama folder |
| `HarvestConfig.getItemId(cropId, rarity?)` | Module (Shared) | Mengembalikan ID item sinkron `MochiPriceConfig` |

---

## 5. Known Issues / TODO
- Menunggu tim 3D memasukkan model tanaman `Red Bean` ke `Workspace["Tanaman "].Red Bean` (langsung aktif otomatis tanpa ubah kode).
- Opsional: jika tim 3D memisahkan mesh buah `Pohon Mangga` & `Pohon Kiwi` per biji, mode di `HarvestConfig` bisa diubah ke `multi_fruit`.

---

## 6. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-27 | FEAT | `ServerScriptService.HarvestServer` | Integrasikan hook XP `LevelService.AwardActivity(player, "panen", qty, { itemId, cropId, rarity })` pada setiap panen tanaman/buah berhasil. |
| 2026-12-26 | UI | `HarvestClient` | Seragamkan format toast `notifikasiTier` dengan menambahkan tag `[Rare]` / `[Epic]` (termasuk pada pengumuman `epic_announce`) agar warna `RichText` aktif selaras dengan `FishingSystem` & `MochiClient`. |
| 2026-12-26 | PERF | `Workspace.StreamingTargetRadius` | Turunkan `StreamingTargetRadius` dari `1024` → `640` stud (~61% pengurangan luas area ter-load di HP/PC kentang; aman karena `StreamingEnabled = true` sudah aktif & `HarvestClient` memakai sinyal `CollectionService`). |
| 2026-12-26 | PERF | `Workspace["Tanaman "]` + 2 `Workspace.Folder` | Optimasi `3.781` part kebun untuk HP/PC kentang: `CanTouch`/`CanQuery` off (`3.775`), `CastShadow` off (`2.724`, batang & tanah tetap), `CanCollide` off (`2.566`, batang & tanah tetap), `RenderFidelity = Performance` (`2.251` MeshPart), `CollisionFidelity = Box` (`2.056` MeshPart). |
| 2026-12-26 | FIX | `HarvestConfig` | Seragamkan `maxDistance = 13` untuk seluruh pohon (`Mangga`, `Kiwi`, `Anggur`, `Coklat`) dan samakan respawn `buah_coklat` ke `210 dtk` (seimbang dengan `buah_mangga`). |
| 2026-12-26 | FEAT | `HarvestServer`, `HarvestClient` | Tambahkan live countdown respawn (`"Tumbuh MM:SS"` / `"Tumbuh XXd"`) pada seluruh tanaman & pohon saat cooldown memakai Attribute `RespawnAt` berbasis `workspace:GetServerTimeNow()` (sinkron server + late-joiner, tanpa spam RemoteEvent). |
| 2026-12-26 | FIX | `HarvestServer` | Daftarkan juga 184 rumpun `Tanaman gandum` di 2 `Workspace.Folder` luar `Workspace["Tanaman "]` sehingga seluruh 332 rumpun beras ketan bisa dipanen (total **774 titik panen aktif**). |
| 2026-12-26 | FEAT | `HarvestConfig`, `HarvestServer` | Opsi A konsisten: `buah_coklat` diubah ke `mode = "parts"` (`targetParts = { "Cacao" }`, 2–3 buah/panen, respawn 240 dtk) agar seluruh pohon seragam 1× panen; `buah_stroberi` memakai `cooldownVisual = "shrink"` (semak tetap terlihat, mengecil 72% menempel tanah & redup saat cooldown). |
| 2026-12-26 | FIX | `HarvestServer` | Pilih slot `multi_fruit` (`Cacao`) terdekat ke pemain (prioritas Golden terdekat), sembunyikan `CastShadow = false` saat panen, dan tambahkan breakdown jumlah titik per tanaman di log startup (`590` aktif dari `592`; 2 model `stoberi` kosong dilewati). |
| 2026-12-26 | FEAT | `HarvestConfig`, `MochiPriceConfig` | Aktifkan panen `Pohon Anggur` (65 pohon, `TREE_FRUITS`, 2–3 `buah_anggur_*`, respawn 240s; total 592 titik / 1.204 slot buah) & daftarkan harga jual `buah_anggur_Biasa/Rare/Epic` (20 / 70 / 195 Yen). |
| 2026-12-26 | FEAT | `HarvestConfig`, `HarvestServer`, `HarvestClient` | Implementasi sistem Harvest server-wide (Opsi B: Grinding Keras) untuk 527 titik panen (1.139 slot buah): sisa buah di prompt, atomic race lock, broadcast Epic 1 server, anti-exploit jarak & debounce, label "Sedang tumbuh...", Golden Harvest 4%, DayNightCycle boost (Pagi/Senja), dan auto-detect Red Bean. |
