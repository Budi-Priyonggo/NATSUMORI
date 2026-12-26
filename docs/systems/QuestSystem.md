# SYSTEM: QuestSystem (1 UI Terpadu, Beda Halaman / Tab)

**Owner / PIC:** Onggo (Lead Programmer)  
**Status:** Active (Ready Playtest — Tab `Mochi` aktif 13 quest; Tab `Sushi & Ikan` *Segera Hadir*)

---

## 1. Struktur Workspace
```text
ReplicatedStorage
└── QuestSystem (Folder)
    ├── QuestConfig (ModuleScript)      -- Registry tab (mochi enabled=true, sushi enabled=false), WIB dayKey & reset countdown
    ├── Quests_Mochi (ModuleScript)     -- 13 quest rantai produksi Mochi (5 Panduan, 4 Harian, 4 Tantangan)
    ├── Quests_Sushi (ModuleScript)     -- Placeholder kosong untuk update Mancing & Sushi
    └── Remotes (Folder)
        ├── GetState (RemoteFunction)   -- Ambil snapshot state quest pemain
        ├── Claim (RemoteFunction)      -- Klaim hadiah quest (tabId, questId)
        └── StateUpdated (RemoteEvent)  -- Push progres & notif "quest_ready" ke client

ServerScriptService
└── QuestSystem (Folder)
    ├── QuestService (ModuleScript)     -- DataStore persisten ("Natsumori_Quest_v1" + "_Studio"), API lapor/getState/claim, atomic anti-dupe
    └── QuestServer (Script)            -- Entry point server (PlayerAdded, PlayerRemoving, BindToClose, autosave 120 dtk)

StarterPlayer.StarterPlayerScripts
└── QuestClient (LocalScript)           -- Mount UI ke StarterGui.InventoryGui.HangoutUI.ModalHost.Quest + red dot badge di ExtraMenu.Quest
```

---

## 2. Dependencies & Integrasi
- **Core Services:** `YenService.AddYen`, `NatsumoriServer.tambah`, `NatsumoriKit.notifikasiTier`, `HangoutUI.HUD.ExtraMenu.Quest`, `HangoutUI.ModalHost.Quest`.
- **DataStore:** `Natsumori_Quest_v1` (suffix `_Studio` di Studio), RTBF key `User_{UserId}` + `UserIds` (via `UpdateAsync` multiple return). Namespace per tab (`data.tabs.mochi`, siap untuk `data.tabs.sushi`).
- **UI & Multi-Platform:** Tema resmi `InventoryGui` (Putih-Krem `244,238,220` / `255,251,242` + Biru-Navy `38,52,71`), `GothamBold`/`GothamSemibold`, `UICorner`, `UIStroke`, `UITextSizeConstraint`, auto-sort (`Siap Klaim` → `Berjalan` → `Selesai`), badge titik merah di `ExtraMenu.Quest`, `Selectable = true`, dan `ButtonB` untuk tutup modal.

---

## 3. Daftar Quest Tab `Mochi` (13 Quest)
- **Panduan (1× seumur hidup):**
  1. `mochi_guide_panen` — Panen 3 bahan → `150` Yen + `2 beras_ketan`
  2. `mochi_guide_tepung` — Giling 1 tepung → `150` Yen
  3. `mochi_guide_selai` — Masak 1 selai → `200` Yen
  4. `mochi_guide_anko` — Tumbuk 1 anko → `200` Yen
  5. `mochi_guide_mochi` — Buat 1 mochi → `400` Yen + `1 buah_stroberi_Rare`
- **Harian (Reset 00:00 WIB):**
  1. `mochi_daily_panen` — Panen 8 buah/beras → `250` Yen
  2. `mochi_daily_tepung` — Giling 2 tepung → `250` Yen
  3. `mochi_daily_olahan` — Buat 2 selai atau anko (`buat_olahan`) → `300` Yen
  4. `mochi_daily_mochi` — Buat 2 mochi → `450` Yen
- **Tantangan (1× seumur hidup):**
  1. `mochi_chal_lembut` — Buat 1 mochi lembut (`tepung_halus`) → `500` Yen
  2. `mochi_chal_premium` — Buat 1 mochi premium (buah `Epic`) → `800` Yen
  3. `mochi_chal_grade_s` — Raih `Grade S` di Rumah Mochi → `700` Yen
  4. `mochi_chal_jual` — Jual 5 mochi ke Toko Bahan → `600` Yen

---

## 4. API Contracts & Hooks
| Event / Fungsi | Pemanggil | Keterangan |
|---|---|---|
| `QuestService.lapor(plr, "panen", qty, { itemId, rarity })` | `HarvestServer` | Setelah `NatsumoriServer.tambah` sukses |
| `QuestService.lapor(plr, "buat_tepung", 1, { itemId })` | `PenggilinganServer` | Tahap selesai & *Giling lagi* |
| `QuestService.lapor(plr, "buat_selai", 1, { itemId })` | `SelaiServer` | Otomatis ikut memicu `buat_olahan` |
| `QuestService.lapor(plr, "buat_anko", 1, { itemId })` | `RedBeanServer` | Otomatis ikut memicu `buat_olahan` |
| `QuestService.lapor(plr, "buat_mochi", 1, { itemId, rasa, buahTier, lembut, gradeBadge })` | `MochiServer` | Hanya saat mode non-latihan |
| `QuestService.lapor(plr, "jual_mochi", count, { itemId })` | `MochiShopServer` | Hanya untuk item berawalan `mochi_` |

---

## 5. Cara Mengaktifkan Tab `Sushi & Ikan` Nanti
1. Isi daftar quest di `ReplicatedStorage.QuestSystem.Quests_Sushi`.
2. Ubah `enabled = true` (dan hapus `badge = "Segera"`) pada entri `sushi` di `QuestConfig.TABS`.
3. Panggil `QuestService.lapor(player, "<event_sushi>", qty, meta)` dari script memancing/sushi.

---

## 6. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-26 | FEAT | `QuestSystem`, `QuestClient`, 6 Server Hooks | Buat `QuestSystem` terpadu (1 modal `ModalHost.Quest` beda tab: `Mochi` aktif 13 quest + `Sushi & Ikan` *Segera Hadir*), DataStore `Natsumori_Quest_v1` RTBF, badge titik merah `ExtraMenu.Quest`, reset harian WIB, auto-sort, dan hook ke `HarvestServer`, `PenggilinganServer`, `SelaiServer`, `RedBeanServer`, `MochiServer`, `MochiShopServer`. |
