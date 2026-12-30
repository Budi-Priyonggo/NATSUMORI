# SYSTEM: QuestSystem (1 UI Terpadu, 3 Halaman: Mochi, Mancing & Sushi)

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Ready Playtest — Tab `Mochi` aktif 21 quest, Tab `Mancing` aktif 13 quest, Tab `Sushi` *Segera Hadir*)

---

## 1. Struktur Workspace
```text
ReplicatedStorage
└── QuestSystem (Folder)
    ├── QuestConfig (ModuleScript)      -- Registry 3 tab (mochi, mancing, sushi), RARITY_RANK, WIB dayKey & reset countdown
    ├── Quests_Mochi (ModuleScript)     -- 21 quest Mochi (9 Alur Berantai, 8 Berburu Langka/Flex, 4 Harian)
    ├── Quests_Mancing (ModuleScript)   -- 13 quest Mancing (4 Alur Berantai, 6 Berburu Ikan Langka/Flex, 3 Harian)
    ├── Quests_Sushi (ModuleScript)     -- Placeholder kosong untuk update Sushi berikutnya
    ├── QuestWaypoints (ModuleScript)   -- Pemandu jalan Beam cahaya tipis client-side + Billboard jarak + Mini HUD pill [Matikan] untuk 13 Main Quest
    └── Remotes (Folder)
        ├── GetState (RemoteFunction)   -- Ambil snapshot state quest pemain
        ├── Claim (RemoteFunction)      -- Klaim hadiah quest (tabId, questId)
        ├── StateUpdated (RemoteEvent)  -- Push progres & notif "quest_ready" ke client
        └── ServerAnnounce (RemoteEvent)-- Broadcast pengumuman 1 server saat klaim quest FLEX

ServerScriptService
└── QuestSystem (Folder)
    ├── QuestService (ModuleScript)     -- DataStore ("Natsumori_Quest_v1" + "_Studio"), sequential lock, distinctSet, rarityMin, flex broadcast
    └── QuestServer (Script)            -- Entry point server (PlayerAdded, PlayerRemoving, BindToClose, autosave 120 dtk)

StarterPlayer.StarterPlayerScripts
└── QuestClient (LocalScript)           -- Mount UI ke StarterGui.InventoryGui.HangoutUI.ModalHost.Quest + red dot badge di ExtraMenu.Quest
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `YenService.AddYen`, `NatsumoriServer.tambah`, `NatsumoriKit.notifikasiTier`, `HangoutUI.HUD.ExtraMenu.Quest`, `HangoutUI.ModalHost.Quest`.
- **DataStore:** `Natsumori_Quest_v1` (suffix `_Studio` di Studio), RTBF key `User_{UserId}` + `UserIds` (`UpdateAsync`). Menyimpan `{ p, c, s }` (`s` = tabel himpunan unik untuk `distinctField`).
- **Mekanik Quest:**
  - **Alur Berantai (`requires`):** Tahap berikutnya tampil `Terkunci` (disertai syarat tahap sebelumnya) hingga tahap sebelumnya mencapai target.
  - **Berburu Langka (`langka`) & Harian (`harian`):** Aktif sejak awal (tidak dikunci urutan) agar drop langka (`Epic`/`Legendary`/`Mythic`/`Secret`) langsung tercatat kapan pun didapat.
  - **Distinct Set (`distinctField` + `distinctSet`):** Menghitung item/tanaman/ikan unik (contoh: ke-6 tanaman kebun berbeda, ke-5 buah Epic, ke-6 rasa Mochi, 4 spesies Koi, 5 Ikan Agung).
  - **Broadcast Flex 1 Server (`announceServer = true`):** Saat diklaim, menampilkan pengumuman `NatsumoriKit.notifikasiTier` disertai badge `FLEX` ke seluruh pemain di server.

---

## 3. Ringkasan Daftar Quest (Total 34 Quest Aktif)

### Halaman `Mochi` (21 Quest)
- **Alur Workflow Urut (Tahap 1 → 9):**
  1. `Tahap 1: Panen Semua Tanaman` (ke-6 tanaman: Beras Ketan, Stroberi, Mangga, Kiwi, Coklat, Anggur) → `300 Yen` + `2x beras_ketan`
  2. `Tahap 2: Giling Tepung Kasar` (Gedung 1) → `150 Yen`
  3. `Tahap 3: Giling Tepung Halus` (Gedung 1) → `250 Yen`
  4. `Tahap 4: Masak Selai Buah` (Gedung 2) → `250 Yen` + `4x redbean`
  5. `Tahap 5: Tumbuk Pasta Anko` (Gedung 2) → `250 Yen`
  6. `Tahap 6: Buat Mochi Pertama` (Gedung 3) → `400 Yen` + `1x buah_stroberi_Rare`
  7. `Tahap 7: Racikan Mochi Lembut` (`tepung_halus`) → `450 Yen`
  8. `Tahap 8: Jual Mochi ke Toko` (`2x`) → `400 Yen`
  9. `Tahap 9: Koki Enam Rasa` (6 varian rasa Mochi termasuk Anggur, **FLEX**) → `1500 Yen`
- **Berburu Langka & Flexing (8 Quest, aktif sejak awal):**
  - Cari masing-masing 5 Buah `Epic` (`Stroberi`, `Mangga`, `Kiwi`, `Coklat`, `Anggur`) → `@500 Yen`
  - `Sultan Kebun (5/5 Buah Epic)` (**FLEX**) → `2000 Yen`
  - `Daifuku Emas (Mochi Premium)` (buah `Epic`) → `800 Yen`
  - `Masterpiece Daifuku (Grade S)` (`tepung_halus` + buah `Epic` + `GRADE S - MASTERPIECE`, **FLEX**) → `2500 Yen`
- **Harian (4 Quest, reset 00:00 WIB):** Panen Harian (`8`), Tepung Segar (`2`), Olahan Manis (`2`), Koki Mochi Harian (`2`).

### Halaman `Mancing` (13 Quest)
- **Alur Pemancing Urut (Tahap 1 → 4):** Lemparan Pertama (`3` ikan) → Tangkapan Rare (`2` Rare+) → Pemancing Epic (`1` Epic+) → Kolektor Koi Desa (`4` spesies Koi unik).
- **Berburu Ikan Langka & Flexing (6 Quest, aktif sejak awal, semua FLEX):**
  - `Samurai Fish` (`Legendary`) → `1500 Yen`
  - `Yokai Gindara` (`Legendary`) → `1500 Yen`
  - `Flying Fish Creature` (`Mythic`) → `3000 Yen`
  - `Takara Fish` (`Mythic`) → `3000 Yen`
  - `Fox Character` (`Secret`) → `7500 Yen`
  - `Raja Pemancing (5/5 Ikan Agung)` (`Secret`) → `10000 Yen`
- **Harian (3 Quest, reset 00:00 WIB):** Mancing Santai (`8`), Hoki Pemancing (`2` Rare+), Tangkapan Spesial (`1` Epic+).

---

## 4. API Contracts & Hooks
| Event | Pemanggil | Metadata |
|---|---|---|
| `panen` | `HarvestServer` | `{ itemId, cropId, rarity }` |
| `buat_tepung` | `PenggilinganServer` | `{ itemId }` |
| `buat_selai` | `SelaiServer` | `{ itemId }` *(ikut memicu `buat_olahan`)* |
| `buat_anko` | `RedBeanServer` | `{ itemId }` *(ikut memicu `buat_olahan`)* |
| `buat_mochi` | `MochiServer` | `{ itemId, rasa, buahTier, lembut, gradeBadge }` |
| `jual_mochi` | `MochiShopServer` | `{ itemId }` |
| `tangkap_ikan` | `FishingServer` | `{ fishId, fishName, rarity }` |

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-30 | FEAT | `ReplicatedStorage.QuestSystem.Quests_Mochi` | Update `Tahap 9: Koki Lima Rasa` → **`Tahap 9: Koki Enam Rasa`** (tambah `anggur`, target `5 → 6`, reward `1200 → 1500 Yen`; `id` internal `mochi_flow_09_lima_rasa` dipertahankan agar progres DataStore & waypoint tetap aman). |
| 2026-12-27 | FEAT | `ServerScriptService.QuestSystem.QuestService` | Integrasikan hook XP `LevelService.AwardActivity(plr, "klaim_quest", 1, { questId, category, rarity })` saat hadiah quest berhasil diklaim (`90..1600 XP`). |
| 2026-12-27 | UI | `QuestClient` | Tampilkan icon item hadiah quest (chip icon + `xQty`) memakai `MochiPriceConfig.getItemIcon(itemId)` (`beras_ketan`, `redbean`, `buah_stroberi_Rare`) di baris `RewardRow` kartu quest (dengan fallback teks jika icon belum ada). |
| 2026-12-26 | FEAT | `QuestWaypoints`, `QuestClient`, `QuestService` | Tambah fitur **Lacak Lokasi** (checkbox ON/OFF di seluruh 13 `Main Quest` Mochi & Mancing): `Beam` cahaya tipis melayang client-side + `BillboardGui` jarak + smart-target kebun (otomatis pindah ke tanaman yang belum dipanen di Tahap 1) + Mini HUD Pill `NatsumoriQuestTrackerGui` (`DisplayOrder 48`) dengan tombol cepat `Matikan` & auto-off saat sampai. |
| 2026-12-26 | UI | `QuestConfig`, `QuestClient` | Ubah tampilan filter & badge kategori dari `Alur` / `Langka` / `Harian` menjadi **`Main Quest`** dan **`Side Quest`** (dilengkapi sub-badge `FLEX` / `DAILY` pada Side Quest). |
| 2026-12-26 | FEAT | `QuestSystem`, `QuestClient`, `FishingServer`, `HarvestServer` | Aktifkan tab `Mancing` (13 quest flexing Legendary/Mythic/Secret), ubah `Mochi` jadi 21 quest (9 tahap urut workflow Kebun→Giling→Selai→Anko→Mochi→Jual + 8 quest berburu Buah Epic & Masterpiece Grade S + 4 harian), tambah mekanik `requires`, `distinctField`, `rarityMin`, badge `FLEX`, & broadcast 1 server `ServerAnnounce`. |
| 2026-12-26 | FEAT | `QuestSystem`, `QuestClient`, 6 Server Hooks | Buat pondasi `QuestSystem` terpadu di `ModalHost.Quest` + DataStore `Natsumori_Quest_v1` RTBF & badge titik merah `ExtraMenu.Quest`. |
