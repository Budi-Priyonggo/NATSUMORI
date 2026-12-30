# NATSUMORI — TEAM ROSTER & ACTIVE TASKS

> **Untuk AI Agent & Programmer:** Cek file ini untuk mengetahui siapa memegang sistem apa dan task apa yang sedang dikerjakan agar tidak terjadi bentrok edit di Roblox Studio Team Create.

**Lead Programmer:** Onggo

---

## 1. Daftar Anggota Tim & Kepemilikan Sistem
| No | Nama / Handle | Role | Sistem yang Dipegang (Ownership) | Status |
|---|---|---|---|---|
| 1 | **Onggo** | Lead Programmer | Core Services (`YenSystem`, `LevelSystem`, `PetService`, `HangoutInventory`, `InventoryGui`), `DailyRewardSystem`, `QuestSystem`, Minigame 2 (`Selai Buah`), Harga Item & Shop Mochi, Integrasi DataStore & `ProcessReceipt`, Recipe Book, & Maintenance Sistem Eksisting | Active |
| 2 | **Lasah** | Programmer | Minigame 4: System Pembuatan Mochi (Gedung 3) | Active |
| 3 | **Rafi** | Programmer | Minigame 1: System Penggilingan Beras Ketan / Tepung (Gedung 1) | Active |
| 4 | **Akmal** | Programmer | Minigame 3: System Red Bean / Anko (Gedung 2) | Active |
| 5 | **Dimas** | Programmer | System Harvest Tanaman (beras ketan, buah stroberi/mangga/kiwi/coklat, red bean) | Active |

---

## 2. Active Tasks Board
| Target Sistem | PIC | Task / Deskripsi Singkat | Prioritas | Status |
|---|---|---|---|---|
| Core & Integrasi (`NatsumoriKit` + `NatsumoriServer` + DataStore) | Onggo | Pasang `NatsumoriKit`, `NatsumoriServer`, DataStore `Natsumori_ProductionInv_v1`, & router `ProcessReceipt` | High | Done |
| Ekonomi (`MochiPriceConfig` + Shop) | Onggo | Pasang harga item grinding-friendly (beli bahan Biasa saja + jual hasil/Mochi via `YenService`) di `MochiIngredientShopStall` | High | Done (Ready Playtest) |
| Recipe Book Mochi | Onggo | Porting UI Recipe Book (11 resep, termasuk Mochi Anggur) ke Roblox Luau (`MochiRecipeConfig` + `MochiRecipeBookClient`) | High | Done (Ready Playtest) |
| Minigame 1 (Tepung) | Rafi | Integrasi `PenggilinganServer`/`Client` ke `NatsumoriServer` & `NatsumoriKit` + restyle HUD `PenggilinganGui` (tema kayu hangat HTML) di `Workspace.AlatPenggiling` | High | Done (Ready Playtest) |
| Minigame 2 (Selai Buah) | Onggo | Pasang `SelaiServer`/`SelaiClient` (`NatsumoriKit`, placeholder `MejaSelai` siap playtest) | High | Done (Ready Playtest) |
| Minigame 3 (Red Bean) | Akmal | Integrasi `RedBeanServer`/`Client` (`NatsumoriKit`) & stasiun `MejaRedBean` 8 langkah di Gedung 2 (placeholder 3D siap, playtest lolos) | High | Done (Ready Playtest) |
| Minigame 4 (Mochi) | Lasah *(Backup: Onggo)* | Porting UI & gameplay 4 babak (Mixing, Steaming, Pounding, Filling + `Quality Indicator`) ke `MochiServer`/`MochiClient` (`NatsumoriServer` + `NatsumoriKit`) di `Rumah Mochi` *(sisa opsional/bonus: Mochi jadi bisa dipegang/dimakan)* | High | Done (Ready Playtest) |
| Harvest Tanaman | Onggo *(ambil alih dari Dimas)* | System panen tanaman server-wide (`HarvestConfig`, `HarvestServer`, `HarvestClient` — Gandum, Stroberi, Mangga, Kiwi, Coklat aktif; Red Bean siap auto-detect) | High | Done (Ready Playtest) |
| Level Karakter (`LevelSystem` Lv 1..999) | Onggo | Sistem Level & XP 3-fase (`LevelConfig`, `LevelService`, `LevelClient`), badge tier `OverheadUI`, papan fisik `TOP LEVEL` (`LevelLeaderboard`), & hook XP 8 aktivitas (siap untuk syarat unlock resep Mochi revisi) | High | Done (Ready Playtest) |

---

## 3. Aturan Koordinasi Team Create
1. Sebelum mengedit script atau UI suatu sistem, pastikan sistem tersebut bukan milik programmer lain (kecuali sudah koordinasi).
2. Setelah selesai mengerjakan task, AI **WAJIB** otomatis meng-update status di file ini (dan `docs/systems/<Sistem>.md`) lalu menjalankan `git pull --rebase`, `git commit`, dan `git push`.
