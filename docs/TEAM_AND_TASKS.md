# NATSUMORI — TEAM ROSTER & ACTIVE TASKS

> **Untuk AI Agent & Programmer:** Cek file ini untuk mengetahui siapa memegang sistem apa dan task apa yang sedang dikerjakan agar tidak terjadi bentrok edit di Roblox Studio Team Create.

**Lead Programmer:** Onggo

---

## 1. Daftar Anggota Tim & Kepemilikan Sistem
| No | Nama / Handle | Role | Sistem yang Dipegang (Ownership) | Status |
|---|---|---|---|---|
| 1 | **Onggo** | Lead Programmer | Core Services (`YenSystem`, `PetService`, `HangoutInventory`, `InventoryGui`), `DailyRewardSystem`, Minigame 2 (`Selai`) & Minigame 3 (`RedBean`), Arsitektur & Review | Active |
| 2 | **Rafi** | Programmer | Minigame 1: Penggilingan Beras Ketan (Gedung 1) | Active |
| 3 | **Lasah** | Programmer | Minigame 4: Pembuatan Mochi (Gedung 3) | Active |
| 4 | **Nessa** | UI/UX Designer | UI/UX Minigame 1 (Penggilingan), 2 (Selai), 3 (Red Bean) | Active |
| 5 | **Rakhis** | UI/UX Designer | UI/UX Minigame 4 (Pembuatan Mochi) | Active |
| 6 | *(Dev 6 - TBD)* | Programmer | *(Belum ditentukan)* | Standby |
| 7 | *(Dev 7 - TBD)* | Programmer | *(Belum ditentukan)* | Standby |

---

## 2. Active Tasks Board
| Target Sistem | PIC | Task / Deskripsi Singkat | Prioritas | Status |
|---|---|---|---|---|
| Core & Docs | Onggo | Finalisasi pembagian task tim & sinkronisasi inventory/ProcessReceipt | High | In Progress |
| Minigame 1 (Penggilingan) | Rafi / Nessa | Integrasi `PenggilinganServer`/`Client` (`NatsumoriKit`) & aset `AlatPenggiling` di Gedung 1 | High | In Progress |
| Minigame 2 (Selai) | Onggo / Nessa | Integrasi `SelaiServer`/`Client` (`NatsumoriKit`) & aset `MejaSelai` di Gedung 2 | High | In Progress |
| Minigame 3 (Red Bean) | Onggo / Nessa | Integrasi `RedBeanServer`/`Client` (`NatsumoriKit`) & aset `MejaRedBean` di Gedung 2 | High | In Progress |
| Minigame 4 (Mochi) | Lasah / Rakhis | Porting prototipe 4 fase Mochi ke `NatsumoriKit`/`NatsumoriServer` di Gedung 3 | High | In Progress |

---

## 3. Aturan Koordinasi Team Create
1. Sebelum mengedit script atau UI suatu sistem, pastikan sistem tersebut bukan milik programmer lain (kecuali sudah koordinasi).
2. Setelah selesai mengerjakan task, AI **WAJIB** otomatis meng-update status di file ini (dan `docs/systems/<Sistem>.md`) lalu menjalankan `git pull --rebase`, `git commit`, dan `git push`.
