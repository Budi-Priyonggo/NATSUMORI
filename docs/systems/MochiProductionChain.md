# SYSTEM: MochiProductionChain (Rantai Produksi Tepung, Selai, Red Bean & Mochi)

**Lead Programmer:** Onggo  
**Tim Terlibat:** Rafi (Minigame 1 - Tepung), Onggo (Minigame 2 - Selai Buah, Harga Item, Integrasi Core/DataStore/Recipe Book), Akmal (Minigame 3 - Red Bean), Lasah (Minigame 4 - Mochi), Dimas (Harvest Tanaman)  
**Status:** Core Kit Installed in Studio (`NatsumoriKit` + `NatsumoriServer` + DataStore aktif) · Minigame 3 Red Bean Installed (playtest lolos 2026-12-25)  
**Referensi UI Figma:** [Map-Hangout — Mini Game Mochi (`node-id=457-2`)](https://www.figma.com/design/tr79t8yoOuu0bi6Ns1fWEd/Map-Hangout?node-id=457-2)

---

## 1. Alur Besar Rantai Produksi (4 Minigame, 3 Gedung)

```text
[Bahan Baku]                 [Minigame & Gedung]                    [Hasil Olahan]              [Minigame Akhir (Gedung 3)]
Beras ketan       ──► 1. Penggilingan (Gedung 1)         ──► tepung_kasar / tepung_halus ──┐
Panen buah (B/R)  ──► 2. Pembuatan Selai (Gedung 2)      ──► selai_[rasa] (5 rasa)       ──┼──► 4. Pembuatan Mochi
Panen red bean    ──► 3. Pembuatan Red Bean (Gedung 2)   ──► anko (Toples Anko)          ──┤    (Adonan -> Kukus -> Tumbuk -> Isi)
Panen buah (Epic) ────────────────────────────────────── (langsung ke Mochi) ─────────────┘
```

- **Aturan Buah Epic:** Buah `Epic` **tidak bisa** dijadikan selai (hanya `Biasa` dan `Rare` yang bisa masuk Minigame 2). Buah `Epic` langsung dipakai di langkah akhir Minigame 4 untuk menghasilkan **Mochi Premium** (bingkai emas + kilau).
- **Efek Tepung Halus:** Memakai `tepung_halus` (hasil giling 2x) menambah tanda **"Lembut"** pada semua hasil Mochi.

---

## 2. Arsitektur Teknis Bersama (`NatsumoriKit` & `NatsumoriServer`)

Minigame 1, 2, dan 3 menggunakan arsitektur kit bersama agar konsisten dan hemat kode (Minigame 4 menyusul diintegrasikan ke pola yang sama):

```text
ReplicatedStorage
├── NatsumoriKit (ModuleScript)      -- [INSTALLED] HUD Figma (DisplayOrder 55), multi-platform (PC/Mobile/Gamepad), helper aset 3D (cariAset/pasangAset), suara, animasi, kamera
└── Natsumori (Folder, auto-created)
    └── [NamaGame] (Folder)          -- RemoteEvent per minigame (Mulai, MintaMulai, Selesai, LewatiBerhasil, Pesan)

ServerScriptService
├── NatsumoriServer (ModuleScript)   -- [INSTALLED] DataStore persisten ("Natsumori_ProductionInv_v1" + "_Studio", RTBF key "User_{UserId}"), sync Player.Inventaris, anti-exploit, router ProcessReceipt ("Lewati R$7")
├── Penggilingan (Folder)            -- [INSTALLED] Minigame 1 (OBJEK: Workspace.AlatPenggiling) [Rafi]
├── SelaiServer (Script)             -- [INSTALLED] Minigame 2 (OBJEK: Workspace.MejaSelai) [Onggo]
├── RedBeanServer (Script)           -- [INSTALLED] Minigame 3 (OBJEK: Workspace.Ga Tau.MejaRedBean) [Akmal]
└── MochiServer (Script)             -- [INSTALLED] Minigame 4 (OBJEK: Rumah Mochi.MochiStation) [Onggo Backup / Lasah]

StarterPlayer.StarterPlayerScripts
├── SelaiClient (LocalScript)        -- [INSTALLED] Minigame 2 [Onggo]
├── RedBeanClient (LocalScript)      -- [INSTALLED] Minigame 3 [Akmal]
└── MochiClient (LocalScript)        -- [INSTALLED] Minigame 4 (UI Kayu Hangat 4 Babak / 19 Tahap + Quality Indicator) [Onggo Backup / Lasah]
```

### Standar "Prompt Umum" Semua Minigame
- **Kamera & Stasiun:** Kamera melihat meja dari atas sedikit miring; objek utama besar di tengah layar. Stasiun dibuat di client per pemain; karakter dikunci selama bermain.
- **HUD Seragam:**
  - Tengah atas: judul langkah (`FredokaOne`, putih, garis tepi hitam), 1 kalimat instruksi di bawahnya, lalu progress bar kuning berlatar hitam.
  - Kanan atas: tombol merah `"Keluar"` dan tombol oranye `"Lewati R$7"` (`NatsumoriServer.CONFIG.PRODUK_LEWATI`).
  - Tengah bawah: tombol hijau `"Tahan untuk ..."` **HANYA** untuk langkah aduk/giling.
- **Interaksi & Animasi:**
  - Hanya **satu objek aktif per langkah** (sorotan kuning + panah kuning melengkung).
  - Tarik searah panah untuk alat lurus (pisau, rolling pin); putar di atas wadah atau tahan tombol hijau untuk aduk/giling.
  - Isi wadah selalu di dalam wadah (tidak melayang); menuang selalu dari atas wadah tujuan (naik, geser, miring).
  - Langkah tanpa keputusan pemain berjalan otomatis; getaran layar hanya sekali di akhir minigame.
- **Aset 3D:** Gunakan penamaan `aset_[nama]` (pivot tengah-bawah, bagian bergerak seperti tutup, kenop, batu atas, isi terpisah). Jika aset 3D belum siap, pakai placeholder `Part` lalu ganti `:Clone()` di fungsi `bangun()` pada client.

---

## 3. Detail 4 Minigame & Item ID

### Minigame 1 — Penggilingan Beras Ketan (Gedung 1)
- **PIC:** Rafi (Programmer)
- **Workspace Trigger:** `Workspace.AlatPenggiling` (`ProximityPrompt` `"Giling"`)
- **Bahan:** `1 beras_ketan`
- **Alur (6 Langkah):** Klik mangkuk beras → Tuang ke lubang penggiling → Karung muncul otomatis → Putar batu atas / tahan tombol hijau → Pilih `"Ambil tepung kasar"` (giling 1x) atau `"Giling lagi"` (tuang tepung kasar & putar lagi jadi halus) → Klik karung untuk simpan ke tas.
- **Hasil:** `tepung_kasar` atau `tepung_halus`
- **Kebutuhan Aset 3D:** Alat penggiling tepung tradisional (batu atas terpisah), mangkuk beras, karung kosong (bisa mengembung), mangkuk kosong.

### Minigame 2 — Pembuatan Selai (Gedung 2 / `House1`)
- **PIC:** Onggo (Programmer)
- **Workspace Trigger:** `Workspace.MejaSelai` di halaman depan barat `House1` (`300, 26, 21`, menghadap jalur desa; `House1` adalah mesh tertutup sehingga tidak bisa dimasuki). Prompt stasiun lama `Workspace.JamMakingStation.PromptAnchor.JamPrompt` sudah dinonaktifkan (`Enabled = false`).
- **Bahan:** `4 buah_[rasa]_Biasa` atau `_Rare` (`stroberi`, `mangga`, `kiwi`, `coklat`, `anggur`). Buah `Epic` tidak bisa dipilih; buah yang jumlahnya kurang tampil abu-abu & bergembok.
- **Alur (2 Fase, 14 Langkah):**
  - **Fase 2A (Persiapan Buah):** Pilih buah → Talenan muncul → Klik buah ke talenan → Tarik pisau atas ke bawah jadi 3 potong (ulang 4x) → Siapkan mangkuk → Tuang dari talenan ke mangkuk → Sajikan mangkuk buah potong.
  - **Fase 2B (Memasak Selai):** Nyalakan kompor → Tuang air dari teko → Masukkan buah potong → Tambah gula (2 sendok) → Aduk (putar / tahan tombol hijau) sampai kental → Matikan kompor saat `"Matang!"` → Tuang ke toples kosong & pindah ke rak.
- **Hasil:** `selai_[rasa]` (`selai_stroberi`, `selai_mangga`, `selai_kiwi`, `selai_coklat`, `selai_anggur`)
- **Kebutuhan Aset 3D:** Mangkuk buah (5 rasa), talenan, pisau lurus, mangkuk kosong, kompor & panci (kenop & api terpisah), teko air, sendok, toples gula, toples kosong, toples selai jadi (di rak).

### Minigame 3 — Pembuatan Red Bean / Anko (Gedung 2)
- **PIC:** Akmal (Programmer)
- **Status:** `[INSTALLED]` — `RedBeanServer` (`ServerScriptService`, `--!strict`) + `RedBeanClient` (`StarterPlayer.StarterPlayerScripts`, `--!strict`) memakai `NatsumoriKit` + `NatsumoriServer.daftar`. Playtest penuh lolos (2026-12-25): 4 `redbean` → 1 `anko`, tersimpan di DataStore (`_Studio`).
- **Workspace Trigger:** `Workspace.Ga Tau.MejaRedBean` (Model, pivot `366, 27.5, 43.75`, `PrimaryPart = Body`, papan `"Pembuatan Anko"`; `ProximityPrompt` `"Buat anko"` dibuat otomatis oleh `NatsumoriServer.daftar`). `RedBeanServer` mencari stasiun di `Workspace.Ga Tau` lebih dulu, lalu fallback ke `Workspace` root.
- **Bahan:** `4 redbean` (validasi `NS.siap` + `NS.jumlah(plr, "redbean") >= 4` di `cekMulai`; pesan kurang `"Butuh 4 red bean (kamu punya N)."`).
- **Alur (8 Langkah):** Tuang air (klik teko, animasi 1.4 dtk) → Masukkan red bean (klik mangkuk kacang) → Nyalakan kompor (klik kenop) → Aduk (putar / tahan tombol hijau `"Tahan untuk aduk"`, 4 putaran / 3.5 dtk) → Tunggu mendidih (otomatis 5 dtk, pindah ke mangkuk) → Pindahkan ke alat tumbuk (klik mangkuk rebus) → Tumbuk berirama 6x (`periode 0.95 dtk`, klik saat bola di zona kuning `p >= 0.68`; meleset = `"Ups"`, tidak gagal) → Tuang pasta anko ke toples (klik alat tumbuk, animasi 1.4 dtk).
- **Hasil:** `anko` (1 per sesi; `selesai` atomik: `NS.ambil(plr, "redbean", 4)` → `NS.tambah(plr, "anko", 1)` → `NS.simpan(plr)`, rollback 4 `redbean` jika gagal).
- **Placeholder 3D (client):** `bangun()` di `RedBeanClient` membangun ruangan + kompor/panci/teko/2 mangkuk/alat tumbuk/penumbuk/toples/sendok dari `NatsumoriKit` (belum ada `aset_*` khusus Red Bean di `NatsumoriAssets.Gedung2_Selai_RedBean`).
- **Kebutuhan Aset 3D (menyusul):** Kompor & panci, mangkuk red bean, teko air, sendok, alat tumbuk red bean (penumbuk terpisah), toples red bean kosong.

### Minigame 4 — Pembuatan Mochi (Gedung 3 — `Rumah Mochi`)
- **PIC:** Lasah *(Backup eksekusi UI & integrasi Core: Onggo)*
- **Workspace Trigger:** `Workspace.A. FULL Minigame.Minigame Mochi.Rumah Mochi.MochiStation.MochiPrompt` (`"Buat Mochi"` / `"Dapur Mochi"`). **Alur Revisi #5:** berinteraksi dengan stasiun selalu membuka **Buku Resep (`MochiRecipeBookGui`)** dalam *station mode* (`ReplicatedStorage.Natsumori.Mochi.BukaBukuResep`) agar pemain memilih resep Mochi beserta varian Tepung/Buah dan memeriksa daftar bahan **dimiliki vs dibutuhkan** (`have / qty`, warna hijau `Cukup` / merah `Kurang N`, badge `Siap Dibuat` / `Bahan Kurang`, titik hijau pada grid 4x3) sebelum menekan tombol **`Buat Mochi`** untuk memulai minigame 4 babak.
- **Bahan:** `1 tepung` (`tepung_kasar` / `tepung_sedang` / `tepung_halus`) + (`1 selai_[rasa]` + `1 buah_[rasa]_[Biasa|Rare|Epic]` ATAU `1 anko` untuk `Mochi Kacang Merah`). Validasi bahan bersifat **server-authoritative** di `MochiServer` (`cekMulai` + `sessionRecipe` lock saat `selesai`). Saat `MODE_TES = true` dan bahan resep yang dipilih kurang, tersedia tombol sekunder **`Latihan`** di Buku Resep (tanpa memberikan item gratis).
- **Alur (4 Babak, 19 Tahap — UI Kayu Hangat `#F3DFC1`/`#8C5832`):**
  - **A. Mixing (`Buat Adonan`):** Mangkuk utama → Tuang tepung → Tuang air teko kaca → Klik sendok kayu → Aduk sampai kalis (`0%..100%`) + Phase Banner `"Adonan Selesai!"`.
  - **B. Steaming (`Kukus Adonan`):** Masukkan adonan ke kukusan bambu (`Seiro`) → Tutup anyaman bambu → Kukus dengan uap naik + klik tungku api / tombol `"Besarkan Bara Api"` untuk boost + Phase Banner `"Kukusan Selesai!"`.
  - **C. Pounding (`Tumbuk Adonan`):** Masukkan adonan matang ke lesung → Tumbuk 8x pakai palu kayu (`Kine`) dengan efek elastic squash-and-stretch bounce + debu tepung + Phase Banner `"Adonan Kenyal Sempurna!"`.
  - **D. Filling & Finishing (`Filling Mochi`):** Taruh adonan di talenan bertabur tepung → Klik rolling pin → Ratakan maju-mundur (`0%..100%`) → Isi selai/anko & buah utuh (kilau emas untuk `Epic`) → Lipat & bulatkan mochi (`0%..100%`) → Rona warna kulit Daifuku + **Modal Selesai & `Quality Indicator` Server-Authoritative** (Grade S/A/B, 5 bintang vektor, skor total + 3 metrik *Kekenyalan*, *Ketebalan Pipihan*, *Kerapian Lipatan*, & 3D showcase).
- **Hasil (`NatsumoriServer`):** Buah Biasa = `mochi_[rasa]`, Rare = `mochi_[rasa]_spesial`, Epic = `mochi_[rasa]_premium`; `tepung_halus` menambah suffix `_lembut`. Terintegrasi penuh dengan `NatsumoriKit` (`setHudUtama(false/true)`, `notifikasiTier`, `Lewati R$7`, PC/Touch/Gamepad PS-Xbox).
- **Bonus Task (Opsional Lanjutan):** `Mochi` jadi bisa dipegang di tangan karakter / dimakan (animasi makan kecil + buff/emote), sedangkan bahan mentah tetap disimpan di `Backpack` (`Player.Inventaris`).

---

## 4. Referensi Recipe Book Mochi (Opsional / UI Referensi)

Dari paket `mochi_recipebook` (saat ini berformat NUI HTML/FiveM sebagai referensi desain):
- **Daftar 11 Resep:**
  - *Rarity 1 (Common — 6 resep playable):* Mochi Stroberi, Mochi Mangga, Mochi Kiwi, Mochi Cokelat, Mochi Anggur, Mochi Kacang Merah
  - *Rarity 2 (Rare):* Mochi Matcha, Mochi Talas, Mochi Blueberry
  - *Rarity 3 (Epic):* Mochi Emas, Mochi Sakura
- **Catatan:** Jika diimplementasikan ke Roblox, script `mochi_recipebook` perlu di-porting penuh ke **Luau `ScreenGui` / `ModuleScript`** (bukan `fxmanifest.lua`/HTML).

---

## 5. Catatan Integrasi & Status Studio
1. **Pondasi Core (`NatsumoriKit` & `NatsumoriServer`) — SUDAH TERPASANG DI STUDIO:**
   - **DataStore Persisten:** Memakai `Natsumori_ProductionInv_v1` (suffix `"_Studio"` di Studio), key RTBF `"User_" .. UserId` + `UserIds`, retry `UpdateAsync`, autosave 120 detik, `PlayerRemoving`, dan `BindToClose`. Fallback aman otomatis jika API Services Studio belum menyala.
   - **Sinkronisasi Tas & `InventoryGui.Backpack` Berkategori:** Semua perubahan via `NS.tambah` / `NS.ambil` / `NS.setJumlah` otomatis menyinkronkan folder `Player.Inventaris` (`IntValue`) dan **langsung tampil live di `InventoryGui.Backpack`** pada tab kategori **`Semua`**, **`Bahan`** (`beras_ketan`, `redbean`, `buah_*`), dan **`Olahan`** (`tepung_*`, `selai_*`, `anko`, `mochi_*`) — terpisah rapi dari tab **`Mancing`** (`Tool`). Seluruh tim (`Rafi`, `Akmal`, `Lasah`, `Dimas`, `Onggo`) cukup memanggil API `NatsumoriServer` tanpa membuat `Tool` atau DataStore sendiri.
   - **Router `ProcessReceipt` Tunggal:** Sudah aktif untuk `"Lewati R$7"` (dengan anti-duplikat `PurchaseId` & bypass `waktuMin` saat skip berbayar dipakai) plus `NS.daftarProduk(productId, handler)` untuk produk masa depan.
   - **Aset 3D vs Placeholder:** `NatsumoriKit` menyediakan `Kit.cariAset(nama)` dan `Kit.pasangAset(parent, nama, cf, fallbackFn)` (mencari `aset_[nama]` di `ReplicatedStorage.NatsumoriAssets` / `ReplicatedStorage`).
   - **Catatan Rilis:** Matikan `NatsumoriServer.CONFIG.MODE_TES = false` dan isi `PRODUK_LEWATI` dengan Developer Product ID 7 Robux sebelum publish publik.
2. **Sinkronisasi dengan Sistem Eksisting:** Di Studio saat ini masih ada `GilingTepung`, `MochiSystem` (Jam Making), dan `MochiMaking` (Garden & Alat Mochi). Akan dirapikan/dinonaktifkan setelah keempat minigame baru terpasang dan teruji.
3. **Minigame 3 (Red Bean/Anko) — TERPASANG & LOLOS PLAYTEST (2026-12-25):** `Workspace.Ga Tau.MejaRedBean` (Model, papan `"Pembuatan Anko"`, prompt otomatis `"Buat anko"`), `RedBeanServer`, dan `RedBeanClient` (8 langkah). Playtest game-realm: 4 `redbean` → 1 `anko`, tersimpan di DataStore (`_Studio`). Placeholder 3D dibangun di client; aset `aset_*` khusus Red Bean belum tersedia. **Update 2026-12-26:** `MochiShopServer`, `MochiJamAndShopServer`, dan `NatsumoriServer.daftar` sudah diperbaiki agar mencari objek di root `Workspace`, subfolder `Workspace.Ga Tau`, maupun rekursif (`FindFirstChild(name, true)`), sehingga toko bahan, `JamMakingStation`, dan `MejaSelai` kembali aktif tanpa *infinite yield* atau duplikat meja pengganti.

---

## 6. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-31 | UI/FIX | `ServerScriptService.MochiShopServer` | Pindahkan `ProximityPrompt` (`NatsumoriShopPrompt`) toko bahan & jual mochi dari `MochiIngredientShopStall.ShopPromptAnchor` ke `ShopkeeperNPC.Torso` (selaras dengan NPC `BERGAULMerchants` toko ikan: `HoldDuration = 0.15`, `MaxActivationDistance = 12`, `ObjectText = "Penjual Bahan & Mochi"`, `RequiresLineOfSight = false`). |
| 2026-12-31 | UI | `MochiPriceConfig` | Ganti icon 2D `selai_anggur` ke versi transparan (`rbxassetid://88572035730613`, menggantikan `109893206566254` yang masih ber-background hijau). |
| 2026-12-30 | FEAT/UI | `SelaiServer`, `SelaiClient`, `MochiServer`, `MochiClient`, `MochiRecipeConfig`, `MochiRecipeBookClient`, `MochiPriceConfig`, `NatsumoriServer` | Integrasikan bahan **Anggur** ke Pembuatan Selai (`selai_anggur`, 5 mangkuk + 5 toples rak simetris, model 3D dompolan & irisan anggur) dan Pembuatan Mochi (`Mochi Anggur` / `mochi_anggur[_spesial|_premium][_lembut]` di Buku Resep, `MochiServer`, & `MochiClient`), lengkap dengan harga beli `buah_anggur_Biasa` (`45` Yen) dan harga jual `selai_anggur` (`260` Yen) di Toko Bahan. |
| 2026-12-30 | FIX/UI | `Lighting`, `DayNightController`, `GraphicsQuality`, `NatsumoriKit`, `SelaiClient`, `MochiClient`, `Workspace` lights | Perbaiki object/mangkuk/item silau putih (*bloom blowout*) di seluruh game & minigame: turunkan `Bloom` global & preset `MEDIUM/HIGH/MAX` (`Threshold` naik ke `2.3–2.6`, `Intensity` `0.12–0.24`), sesuaikan `Lighting`/`DayNightController` (`Brightness 1.75`, `Exposure -0.12`, `MAX_LIGHT_BRIGHTNESS 2.2`), kurangi `PointLight` di `NatsumoriKit`/`MochiClient`, lembutkan warna mangkuk/dinding/pita toples `SelaiClient`, dan batasi 23 lampu ekstrem `Workspace` (`SpotLight 50 -> 2.0`, `Beach Bar 12.28 -> 1.6`, `Panggung 6.66 -> 2.0`). |
| 2026-12-30 | FEAT/UI | `NatsumoriServer`, `MochiRecipeConfig`, `MochiServer`, `MochiRecipeBookClient`, `MochiClient` | Revisi #5 Gameplay Mochi: interaksi `MochiStation` selalu membuka Buku Resep dalam mode stasiun (`BukaBukuResep`, `onPrompt` + `reqData` di `NatsumoriServer.daftar`), pilih item + varian Tepung (`Kasar/Sedang/Halus`) & Buah (`Common/Rare/Epic`), tampilkan daftar bahan exact + `dimiliki / dibutuhkan` hijau/merah + titik hijau di grid, tombol `Buat Mochi` (server-authoritative + `sessionRecipe` lock), tombol `Ganti Resep` di Stage 0 & `Buat Lagi` kembali ke Buku Resep, serta sync live `Player.Inventaris` dan anti-flicker `hudHiddenByBook`. |
| 2026-12-28 | FEAT | `ItemHoldServer`, `HangoutClient` | Aktifkan pegang item hasil produksi (Buah, Tepung, Selai, Anko, Mochi, Beras Ketan, Red Bean) langsung dari tombol `Pakai`/`Lepas` di `InventoryGui.Backpack` memakai aset 3D tim (`Workspace.Asset Minigame`, `PenggilinganTools`, `NatsumoriAssets.Gedung1_Tepung`, + placeholder auto-detect untuk Cokelat/Anggur/Red Bean). |
| 2026-12-27 | FIX | `Workspace.Asset Minigame.Asset Selai` | Ganti 4 `Decal.Texture` yang gagal load (`No asset content representation found`: `105931511955850`, `119350303207894`, `110051681538892`, `114908567195386`) ke icon resmi `MochiPriceConfig` (`redbean`, `buah_anggur`, `buah_stroberi`, `buah_mangga`). |
| 2026-12-27 | FIX | `StarterPlayerScripts.MochiClient_Backup_Sebelum_Buah` | Hapus script backup lama `MochiClient_Backup_Sebelum_Buah` (`Enabled = false`, 22.9 KB, tidak direferensikan). |
| 2026-12-27 | FEAT | `PenggilinganServer`, `SelaiServer`, `RedBeanServer`, `MochiServer`, `MochiShopServer`, `NatsumoriKit` | Integrasikan hook XP `LevelService.AwardActivity` di seluruh rantai produksi & penjualan Mochi, serta daftarkan `LevelGui` ke `NatsumoriKit.setHudUtama(false/true)`. |
| 2026-12-27 | UI | `StarterGui.InventoryGui.HangoutClient` | Seragamkan tampilan slot `Tool` (ikan, pancing, dll.) dengan slot bahan/olahan: icon center presisi (`0.5, 0.08`/`0.5, 0.5`), background tint + border + badge rarity (`Uncommon`/`Rare`/`Epic`/`Legendary`/`Mythic`/`Secret` selaras `RarityConfig`), bintang favorit `★` pindah ke kiri atas bebas tabrakan badge, dan `Weight` sejajar `xQty`. |
| 2026-12-27 | UI | `StarterGui.InventoryGui.HangoutClient` | Perbaiki simetri slot Backpack (`AnchorPoint 0.5,0` centered, hapus inner double-border), bedakan visual rarity (`Common` slate-navy krem, `Rare` biru `#2196F3` + tint + badge `RARE`, `Epic` ungu `#9C27B0` + tint + badge `EPIC`), urutkan `Common → Rare → Epic` per jenis item, dan tambah filter bar rarity (`Semua Rarity` / `Common` / `Rare` / `Epic`) responsif desktop & portrait. |
| 2026-12-27 | UI | `MochiPriceConfig` | Tambah 8 icon olahan (`AssetTypeId=1`) ke `ITEM_ICONS`: `tepung_kasar` (`129924153603053`), `tepung_sedang` (`72852927360275`), `tepung_halus` (`93821048254163`), `selai_stroberi` (`105340090115354`), `anko` (`75953997504071`), `selai_mangga` (`98825383434303`), `selai_kiwi` (`104796975688806`), `selai_coklat` (`95855485758502`). Otomatis aktif di Backpack, Toko Mochi, dan Recipe Book. |
| 2026-12-27 | UI | `MochiPriceConfig`, `HangoutClient`, `NatsumoriShopClient`, `MochiRecipeBookClient` | Pasang 7 icon item resmi (`AssetTypeId=1`) sebagai Single Source of Truth via `MochiPriceConfig.getItemIcon(itemId)`: Gandum (`beras_ketan` `136889157952784`), Red Bean (`redbean` `129742396275987`), Stroberi (`113816308911204`), Mangga (`102692710224618`), Kiwi (`95583500256210`), Cokelat (`135450605830650`), Anggur (`73963903172656`). Dipasang ke Backpack, detail item, Toko Mochi (Beli/Jual), dan kartu bahan Recipe Book. |
| 2026-12-26 | UI | `MochiPriceConfig`, `MochiRecipeConfig`, `SelaiClient`, `MochiClient`, `HangoutClient` | Seragamkan teks tampilan rarity dasar dari `Biasa` → `Common` (ID internal `buah_*_Biasa` & DataStore tetap aman tidak diubah) dan label sort `HangoutClient` dari `Langka ↓` → `Rarity ↓`. |
| 2026-12-26 | FIX | `ServerScriptService.NatsumoriServer`, `ServerScriptService.MochiShopServer` | Tambah pencarian rekursif (`Workspace` root -> `Workspace.Ga Tau` -> `FindFirstChild(name, true)`) agar `MochiIngredientShopStall`, `MejaSelai`, dan stasiun minigame lain tidak *infinite yield* atau spawn meja duplikat saat dipindah ke subfolder. |
| 2026-12-25 | FEAT | `Workspace.Ga Tau.MejaRedBean`, `ServerScriptService.RedBeanServer`, `StarterPlayer.StarterPlayerScripts.RedBeanClient` | Pasang Minigame 3 Red Bean/Anko: stasiun `MejaRedBean` (papan "Pembuatan Anko", prompt otomatis "Buat anko" di Gedung 2) + `RedBeanServer` (cek `siap` + 4 `redbean`, hasil 1 `anko` atomik + rollback + simpan) + `RedBeanClient` (8 langkah `NatsumoriKit`, placeholder 3D, PC/Mobile/Gamepad), playtest penuh lolos & data tersimpan di DataStore. |
| 2026-12-24 | FIX/UI | `StarterPlayerScripts.MochiClient` | Perbaikan hasil playtest visual 4 babak: orientasi `RollingPin` horizontal bebas tabrakan mangkuk, `Kukusan Bambu` (`Seiro`) & `Lesung` dibuat berongga (alas daun & adonan terlihat jelas), jarak 4 meja & sudut kamera bebas bocor antar-stasiun, jendela Shoji matte bebas bloom, `IgnoreGuiInset = false` + auto-hide TopbarPlus (`Emote`/`Pet`), proyeksi ring `WorldToScreenPoint` 1:1, dan fix `Top Stage Tracker` tanpa `GroupTransparency`. |
| 2026-12-24 | FIX | `StarterPlayerScripts.MochiClient` | Mixing: bibir mangkuk tepung & cerat teko kini dikunci tepat di atas tengah mangkuk utama (wadah berputar mengelilingi bibirnya), partikel keluar dari bibir; sendok kayu dibalik (kepala turun ke adonan, gagang miring ke atas) + transisi halus dari meja ke mangkuk. |
| 2026-12-24 | FEAT/UI | `ServerScriptService.MochiServer`, `StarterPlayerScripts.MochiClient`, `NatsumoriServer` | Porting penuh UI & gameplay 4 babak (19 tahap: Mixing, Steaming, Pounding, Filling + Modal `Quality Indicator` server-authoritative, 5 bintang vektor, nol emoji, tanpa tombol skip debug) sesuai prototipe HTML, terhubung ke `Rumah Mochi.MochiStation.MochiPrompt`, `NatsumoriServer` (konsumsi bahan atomik + rollback + `Lewati R$7`), `NatsumoriKit` (`setHudUtama`, `notifikasiTier`), dan kontrol multi-platform (PC/Touch/Gamepad). |
| 2026-12-24 | FEAT | `ReplicatedStorage.MochiPriceConfig` | Daftarkan `tepung_sedang` (`"Tepung Ketan Sedang"`, `80` Yen, kategori `"Olahan"`) untuk mendukung rantai 3 tahap Minigame 1 (`Penggilingan`). |
| 2026-12-24 | UI/FIX | `StarterPlayerScripts.MochiRecipeBookClient` | Perbaiki urutan & timing animasi buka/tutup buku 2-tahap (0°→90°→180°): sampul depan terangkat ke tulang tengah sambil menyingkap halaman kanan dulu (sisi kiri tetap kosong), baru setelah sampul melewati spine halaman kiri (`AnchorPoint = 1,0` @ `0.498`) mekar mulus ke kiri; animasi tutup dibuat simetris melipat balik ke spine. |
| 2026-12-24 | DOCS | `TEAM_AND_TASKS.md`, `MochiProductionChain.md` | Hapus Nessa & Rakhis dari daftar programmer dan PIC task programming. |
| 2026-12-21 | FEAT/UI | `NatsumoriKit`, `HangoutClient`, `NatsumoriShopClient`, `TEAM_AND_TASKS.md` | Tambah `NatsumoriKit.notifikasi(teks)` (`NatsumoriToastGui`, `DisplayOrder 60`) agar auto-toast `+Qty` tetap terlihat di atas modal/toko saat `InventoryGui` disembunyikan; kembalikan `NatsumoriShopClient` ke 2 tab (`Beli Bahan` & `Jual Hasil`) lengkap dengan stepper `[-] qty [+]`; catat task bonus Mochi pegang/makan untuk Lasah. |
| 2026-12-21 | UI/FEAT | `NatsumoriShopClient`, `HangoutClient` | Sederhanakan `NatsumoriShopClient` jadi **1 halaman gabungan** (tanpa 2 tab): bagian `BELI BAHAN DASAR (BIASA)` & `JUAL HASIL & MOCHI DI TAS` dengan stepper `[-] qty [+]`, `Beli xN`, `Jual`, dan `All` (konsisten `GothamBold` + `UITextSizeConstraint`). Tambah **auto-toast** di `HangoutClient` setiap item `Player.Inventaris` bertambah. |
| 2026-12-21 | UI/FIX | `HangoutClient`, `NatsumoriShopClient` | Perbaiki posisi `CategoryBar` vs `InventoryPanel.Items` (`620x403` @ `14,54`) agar tidak menabrak baris 1 slot Backpack; seragamkan seluruh font `NatsumoriShopClient` ke `GothamBold`/`GothamSemibold` + `UITextSizeConstraint` di header, Yen, tab, baris item, tombol, dan status footer. |
| 2026-12-21 | FEAT | `StarterGui.InventoryGui.HangoutClient`, `core-contracts.md` | Tambah 4 Tab Kategori di `Backpack` (`Semua`, `Mancing`, `Bahan`, `Olahan`) yang membaca `Tool` + `Player.Inventaris` secara live lengkap dengan panel detail & harga jual `MochiPriceConfig`. |
| 2026-12-21 | FEAT | `ReplicatedStorage.NatsumoriAssets` | Buat folder wadah aset 3D tim (`Gedung1_Tepung`, `Gedung2_Selai_RedBean`, `Gedung3_Mochi`, `Tanaman`) agar model `aset_[nama]` langsung terbaca otomatis oleh `NatsumoriKit.cariAset`. |
| 2026-12-21 | UI | `StarterPlayerScripts.MochiRecipeBookClient` | Perlambat durasi animasi buka buku (`0.35s` sampul tertutup → jeda `0.5s` → `0.65s` buka halaman `Quint.Out`) agar tidak terasa terburu-buru. |
| 2026-12-21 | UI | `StarterPlayerScripts.MochiRecipeBookClient` | Perhalus animasi buka/tutup buku dengan easing `Quint`/`Sine`, sembunyikan langsung halaman kiri & bingkai saat menutup agar tidak terlihat terbuka, dan nonaktifkan tutup saat klik backdrop luar (hanya tutup lewat tombol `X`, `Esc`, atau `ButtonB`). |
| 2026-12-21 | FIX | `MochiRecipeConfig`, `MochiRecipeBookClient` | Buka seluruh **10/10 resep** (`defaultUnlocked = true` pada Rare & Epic agar bisa langsung dilihat di tab masing-masing) & perbaiki animasi buku tertutup penuh (`setBookShellVisible(false)` menyembunyikan bingkai/tali/spine saat sampul masih tertutup). |
| 2026-12-21 | FIX | `StarterPlayerScripts.MochiRecipeBookClient` | Pindahkan deklarasi helper `make`/`addCorner`/`addStroke` ke atas `buildCornerRibbons` untuk memperbaiki error runtime `attempt to call a nil value` saat membuka buku resep. |
| 2026-12-21 | UI | `StarterPlayerScripts.MochiRecipeBookClient` | Tambah animasi buka/tutup sampul buku (`MOCHI HOUSE / Recipe Book`), bintang rarity persis (`☆ Biasa`, `★★ Rare`, `★★★ Epic`), pita sudut miring 2 lapis, & ilustrasi bahan vektor (mangkuk tepung, toples selai/anko, stroberi, mangga, kiwi, cokelat) dengan garis pemisah vertikal. |
| 2026-12-21 | UI | `StarterPlayerScripts.MochiRecipeBookClient` | Tambah `UITextSizeConstraint` (`MinTextSize`/`MaxTextSize`) + `UIPadding` di seluruh label & tombol buku resep agar ukuran font proporsional dan rapi di HP maupun PC. |
| 2026-12-21 | UI | `StarterPlayerScripts.MochiRecipeBookClient` | Porting 1:1 desain `mochi_recipebook` HTML/CSS ke Roblox Luau: bingkai buku `#1F2431`, tali kulit kiri & gesper emas kanan, 2 halaman krem `#F6ECDF`, 3 tab (`Biasa`/`Rare`/`Epic`), grid 4x3 (12 slot + ikon gembok), pager `< 1 / 2 >`, & 2 Mochi di nampan kayu + kartu bahan live. |
| 2026-12-21 | UI | `StarterPlayerScripts.MochiRecipeBookClient` | Ganti tampilan tombol `Resep` di `ExtraMenu` dengan ikon buku terbuka Biru-Navy (`40x40` di `24,15`) + label `Resep` (`Gotham`, `TextSize 16` di `2,57`) agar identik dengan `Reward` & `Quest`. |
| 2026-12-21 | FIX | `StarterPlayerScripts.MochiRecipeBookClient` | Dengarkan `InventoryGui.ChildAdded` (`HangoutUI`) agar tombol `RESEP` tetap terpasang setelah `HangoutClient` menghancurkan dan membangun ulang `HangoutUI` saat startup. |
| 2026-12-21 | FIX | `StarterPlayerScripts.MochiRecipeBookClient` | Gunakan `WaitForChild` berjenjang di `task.spawn(attachResepButton)` agar tombol `RESEP` di `ExtraMenu` selalu terpasang walau `InventoryGui` telat direplikasi di HP. |
| 2026-12-21 | UI | `MochiRecipeBookClient`, `NatsumoriShopClient`, `AGENTS.md` | Samakan tema seluruh UI menu/toko/buku resep/tombol HUD ke standar resmi `InventoryGui` (Putih-Krem `244,238,220` + Aksen Biru-Navy `38,52,71`, `GothamBold`), pindahkan tombol `Resep` sejajar ke `ExtraMenu` kanan atas agar aman di HP (tidak menimpa `YenGui`), & wajibkan standar ini ke seluruh tim. |
| 2026-12-21 | FEAT | `MochiRecipeConfig`, `MochiRecipeBookClient` | Porting Buku Resep Mochi (10 resep: 5 Biasa terhubung `Player.Inventaris` + 5 ekspansi Rare/Epic) ke Roblox Luau full-coding (palet Figma `457-2`, `DisplayOrder 46`, preview mochi 2D, tombol `Resep [K]`, nol emoji, Gamepad PS/Xbox, & auto-hide HUD `NatsumoriKit.setHudUtama`). |
| 2026-12-21 | UI/FEAT | `NatsumoriKit`, `NatsumoriShopClient`, `AGENTS.md` | Tambah `NatsumoriKit.setHudUtama(visible)` (auto-hide `InventoryGui` & `YenGui` di semua minigame & toko untuk seluruh tim) + rapikan `UIPadding` & `UITextSizeConstraint` tombol di `NatsumoriShopClient`. |
| 2026-12-21 | FEAT | `MochiPriceConfig`, `MochiShopServer`, `NatsumoriShopClient` | Upgrade `Workspace.MochiIngredientShopStall` ke `NatsumoriServer` + `YenService`: toko **hanya menjual bahan Biasa** (grinding-friendly: beras ketan, red bean, buah 4 rasa Biasa) & menerima **jual** semua hasil panen/olahan/Mochi; UI palet Figma `FredokaOne`, `DisplayOrder 45`, nol emoji, support Gamepad PS/Xbox. |
| 2026-12-21 | UI | `StarterPlayerScripts.SelaiClient` | Naikkan POV kamera lebih top-down (`dari = (0, 13.2, 7.8)`, `ke = (0, 0.4, -0.2)`, `fov = 52`, sudut ~58°) agar fokus ke permukaan meja sesuai referensi. |
| 2026-12-21 | FIX | `Workspace.Semua Asset.Asset.Building.House1` | Ubah `CollisionFidelity` MeshPart (`WoodenBeams`, `LowerWall`, `Foundation`, `Walls/*`) dari `Box` ke `PreciseConvexDecomposition` agar interior `House1` (`Foundation @ Y=28.27`) bisa dimasuki karakter player. |
| 2026-12-21 | FIX | `ReplicatedStorage.NatsumoriKit` | Perbaiki infinite yield `WaitForChild("PlayerModule")` yang membuat UI tidak terbuka saat menekan `E`; ganti ke `FindFirstChild` dengan fallback lock `Humanoid` (`WalkSpeed`/`JumpPower`/`AutoRotate`) yang di-restore saat cleanup. |
| 2026-12-21 | FIX | `Workspace.MejaSelai`, `SelaiServer` | Pindahkan `MejaSelai` ke halaman depan barat `House1` (`300, 26, 21`, `Y=26`, bebas halangan) karena shell mesh `House1` tertutup (`CanCollide = true`). |
| 2026-12-21 | UI/FEAT | `Workspace.MejaSelai`, `NatsumoriKit`, `SelaiServer`, `SelaiClient` | Pindahkan `Workspace.MejaSelai` ke dalam gedung `House1` (`339, 31.5, 21`), nonaktifkan `JamMakingStation.PromptAnchor.JamPrompt` lama, dan lengkapi HUD `NatsumoriKit` dengan badge `Tas` kiri atas + toggle `Musik` kiri bawah sesuai `Pembuatan Selai.html`. |
| 2026-12-21 | FEAT | `ServerScriptService.SelaiServer`, `StarterPlayerScripts.SelaiClient` | Pasang Minigame 2 (Pembuatan Selai Buah, 2 fase 14 langkah) ke Studio via MCP (`--!strict`, validasi server + rollback atomik, hapus emoji UI, fix leak `RenderStepped` step 6, guard `K.alive`, support Gamepad PS/Xbox, & hook `Kit.pasangAset`). |
| 2026-12-21 | FEAT | `ServerScriptService.NatsumoriServer`, `ReplicatedStorage.NatsumoriKit` | Pasang pondasi `NatsumoriServer` (`--!strict`, DataStore `Natsumori_ProductionInv_v1` RTBF, autosave, `BindToClose`, rate-limit, router `ProcessReceipt`) dan `NatsumoriKit` (`--!strict`, DisplayOrder 55, TopbarInset, Gamepad PS/Xbox, `Kit.cariAset`/`Kit.pasangAset`, fix cleanup `camBase`) langsung ke Studio via MCP. |
| 2026-12-21 | DOCS | `MochiProductionChain.md`, `TEAM_AND_TASKS.md` | Update PIC: Akmal pegang Minigame 3 (Red Bean), Dimas pegang Harvest Tanaman, dan Onggo pegang Selai Buah + Harga Item + sisa integrasi. |
| 2026-12-21 | FEAT | `MochiProductionChain.md` | Dokumentasi lengkap spesifikasi 4 minigame (3 gedung), arsitektur `NatsumoriKit`/`NatsumoriServer`, aset 3D, referensi Figma `457-2`, dan daftar integrasi Studio. |
