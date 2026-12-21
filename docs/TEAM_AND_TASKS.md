# NATSUMORI — TEAM ROSTER & ACTIVE TASKS

> **Untuk AI Agent & Programmer:** Cek file ini untuk mengetahui siapa memegang sistem apa dan task apa yang sedang dikerjakan agar tidak terjadi bentrok edit di Roblox Studio Team Create.

**Lead Programmer:** Onggo

---

## 1. Daftar Anggota Tim & Kepemilikan Sistem
| No | Nama / Handle | Role | Sistem yang Dipegang (Ownership) | Status |
|---|---|---|---|---|
| 1 | **Onggo** | Lead Programmer | Core Services (`YenSystem`, `PetService`, `HangoutInventory`, `InventoryGui`), `DailyRewardSystem`, Minigame 2 (`Selai Buah`), Harga Item & Shop Mochi, Integrasi DataStore & `ProcessReceipt`, Recipe Book, & Maintenance Sistem Eksisting | Active |
| 2 | **Lasah** | Programmer | Minigame 4: System Pembuatan Mochi (Gedung 3) | Active |
| 3 | **Rafi** | Programmer | Minigame 1: System Penggilingan Beras Ketan / Tepung (Gedung 1) | Active |
| 4 | **Akmal** | Programmer | Minigame 3: System Red Bean / Anko (Gedung 2) | Active |
| 5 | **Dimas** | Programmer | System Harvest Tanaman (beras ketan, buah stroberi/mangga/kiwi/coklat, red bean) | Active |
| 6 | **Nessa** | UI/UX Designer | UI/UX Minigame 1 (Tepung), 2 (Selai), 3 (Red Bean) | Active |
| 7 | **Rakhis** | UI/UX Designer | UI/UX Minigame 4 (Pembuatan Mochi) | Active |

---

## 2. Active Tasks Board
| Target Sistem | PIC | Task / Deskripsi Singkat | Prioritas | Status |
|---|---|---|---|---|
| Core & Integrasi (`NatsumoriKit` + `NatsumoriServer` + DataStore) | Onggo | Pasang `NatsumoriKit`, `NatsumoriServer`, DataStore `Natsumori_ProductionInv_v1`, & router `ProcessReceipt` | High | Done |
| Ekonomi (`MochiPriceConfig` + Shop) | Onggo | Pasang harga item grinding-friendly (beli bahan Biasa saja + jual hasil/Mochi via `YenService`) di `MochiIngredientShopStall` | High | Done (Ready Playtest) |
| Recipe Book Mochi | Onggo | Porting UI Recipe Book (10 resep) ke Roblox Luau (`MochiRecipeConfig` + `MochiRecipeBookClient`) | High | Done (Ready Playtest) |
| Minigame 1 (Tepung) | Rafi / Nessa | Integrasi `PenggilinganServer`/`Client` (`NatsumoriKit`) & aset `AlatPenggiling` di Gedung 1 | High | In Progress |
| Minigame 2 (Selai Buah) | Onggo / Nessa | Pasang `SelaiServer`/`SelaiClient` (`NatsumoriKit`, placeholder `MejaSelai` siap playtest) | High | Done (Ready Playtest) |
| Minigame 3 (Red Bean) | Akmal / Nessa | Integrasi `RedBeanServer`/`Client` (`NatsumoriKit`) & aset `MejaRedBean` di Gedung 2 | High | In Progress |
| Minigame 4 (Mochi) | Lasah / Rakhis | Porting prototipe 4 fase Mochi ke `NatsumoriKit`/`NatsumoriServer` di Gedung 3 + **fitur opsional/bonus:** `Mochi` jadi bisa dipegang di tangan karakter / dimakan (animasi makan kecil + buff/emote), sedangkan bahan mentah tetap di kategori `Backpack` | High | In Progress |
| Harvest Tanaman | Dimas | System panen tanaman (`beras_ketan`, buah 4 rasa Biasa/Rare/Epic, `redbean`) | High | In Progress |

---

## 3. Aturan Koordinasi Team Create
1. Sebelum mengedit script atau UI suatu sistem, pastikan sistem tersebut bukan milik programmer lain (kecuali sudah koordinasi).
2. Setelah selesai mengerjakan task, AI **WAJIB** otomatis meng-update status di file ini (dan `docs/systems/<Sistem>.md`) lalu menjalankan `git pull --rebase`, `git commit`, dan `git push`.
