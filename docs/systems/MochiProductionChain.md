# SYSTEM: MochiProductionChain (Rantai Produksi Tepung, Selai, Red Bean & Mochi)

**Lead Programmer:** Onggo  
**Tim Terlibat:** Rafi (Minigame 1 - Tepung), Onggo (Minigame 2 - Selai Buah, Harga Item, Integrasi Core/DataStore/Recipe Book), Akmal (Minigame 3 - Red Bean), Lasah (Minigame 4 - Mochi), Dimas (Harvest Tanaman), Nessa (UI/UX 1–3), Rakhis (UI/UX 4)  
**Status:** Specification & Prototype Ready (Integrasi ke Studio)  
**Referensi UI Figma:** [Map-Hangout — Mini Game Mochi (`node-id=457-2`)](https://www.figma.com/design/tr79t8yoOuu0bi6Ns1fWEd/Map-Hangout?node-id=457-2)

---

## 1. Alur Besar Rantai Produksi (4 Minigame, 3 Gedung)

```text
[Bahan Baku]                 [Minigame & Gedung]                    [Hasil Olahan]              [Minigame Akhir (Gedung 3)]
Beras ketan       ──► 1. Penggilingan (Gedung 1)         ──► tepung_kasar / tepung_halus ──┐
Panen buah (B/R)  ──► 2. Pembuatan Selai (Gedung 2)      ──► selai_[rasa] (4 rasa)       ──┼──► 4. Pembuatan Mochi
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
├── NatsumoriKit (ModuleScript)      -- Helper UI, suara (Kit.SUARA), animasi, kamera top-down miring, panah kuning
└── Natsumori (Folder, auto-created)
    └── [NamaGame] (Folder)          -- RemoteEvent per minigame (termasuk LewatiBerhasil)

ServerScriptService
├── NatsumoriServer (ModuleScript)   -- Tas/Inventaris (IntValue sementara atau bridge ke DataStore), sesi, anti-curang (JARAK_MAKS = 25), ProcessReceipt ("Lewati R$7")
├── PenggilinganServer (Script)      -- Minigame 1 (OBJEK: Workspace.AlatPenggiling)
├── SelaiServer (Script)             -- Minigame 2 (OBJEK: Workspace.MejaSelai)
└── RedBeanServer (Script)           -- Minigame 3 (OBJEK: Workspace.MejaRedBean)

StarterPlayer.StarterPlayerScripts
├── PenggilinganClient (LocalScript) -- Minigame 1
├── SelaiClient (LocalScript)        -- Minigame 2
└── RedBeanClient (LocalScript)      -- Minigame 3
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
- **PIC:** Rafi (Programmer), Nessa (UI/UX)
- **Workspace Trigger:** `Workspace.AlatPenggiling` (`ProximityPrompt` `"Giling"`)
- **Bahan:** `1 beras_ketan`
- **Alur (6 Langkah):** Klik mangkuk beras → Tuang ke lubang penggiling → Karung muncul otomatis → Putar batu atas / tahan tombol hijau → Pilih `"Ambil tepung kasar"` (giling 1x) atau `"Giling lagi"` (tuang tepung kasar & putar lagi jadi halus) → Klik karung untuk simpan ke tas.
- **Hasil:** `tepung_kasar` atau `tepung_halus`
- **Kebutuhan Aset 3D:** Alat penggiling tepung tradisional (batu atas terpisah), mangkuk beras, karung kosong (bisa mengembung), mangkuk kosong.

### Minigame 2 — Pembuatan Selai (Gedung 2)
- **PIC:** Onggo (Programmer), Nessa (UI/UX)
- **Workspace Trigger:** `Workspace.MejaSelai` (`ProximityPrompt` `"Buat selai"`)
- **Bahan:** `4 buah_[rasa]_Biasa` atau `_Rare` (`stroberi`, `mangga`, `kiwi`, `coklat`). Buah `Epic` tidak bisa dipilih; buah yang jumlahnya kurang tampil abu-abu & bergembok.
- **Alur (2 Fase, 14 Langkah):**
  - **Fase 2A (Persiapan Buah):** Pilih buah → Talenan muncul → Klik buah ke talenan → Tarik pisau atas ke bawah jadi 3 potong (ulang 4x) → Siapkan mangkuk → Tuang dari talenan ke mangkuk → Sajikan mangkuk buah potong.
  - **Fase 2B (Memasak Selai):** Nyalakan kompor → Tuang air dari teko → Masukkan buah potong → Tambah gula (2 sendok) → Aduk (putar / tahan tombol hijau) sampai kental → Matikan kompor saat `"Matang!"` → Tuang ke toples kosong & pindah ke rak.
- **Hasil:** `selai_[rasa]` (`selai_stroberi`, `selai_mangga`, `selai_kiwi`, `selai_coklat`)
- **Kebutuhan Aset 3D:** Mangkuk buah (4 rasa), talenan, pisau lurus, mangkuk kosong, kompor & panci (kenop & api terpisah), teko air, sendok, toples gula, toples kosong, toples selai jadi (di rak).

### Minigame 3 — Pembuatan Red Bean / Anko (Gedung 2)
- **PIC:** Akmal (Programmer), Nessa (UI/UX)
- **Workspace Trigger:** `Workspace.MejaRedBean` (`ProximityPrompt` `"Buat anko"`)
- **Bahan:** `4 redbean`
- **Alur (8 Langkah):** Tuang air (teko) → Masukkan red bean → Nyalakan kompor (kenop) → Aduk → Tunggu mendidih (otomatis 5 detik, pindah ke mangkuk) → Pindahkan ke alat tumbuk → Tumbuk berirama 6x (meleset = `"Ups"`, tidak gagal) → Tuang pasta anko ke toples.
- **Hasil:** `anko`
- **Kebutuhan Aset 3D:** Kompor & panci, mangkuk red bean, teko air, sendok, alat tumbuk red bean (penumbuk terpisah), toples red bean kosong.

### Minigame 4 — Pembuatan Mochi (Gedung 3)
- **PIC:** Lasah (Programmer), Rakhis (UI/UX)
- **Workspace Trigger:** `ProximityPrompt` `"Buat mochi"`
- **Bahan:** `1 tepung` (`tepung_kasar` / `tepung_halus`) + `1 toples selai atau anko` + `1 buah` (`Biasa`, `Rare`, atau `Epic`)
- **Alur (4 Fase, 14 Langkah):**
  - **A. Adonan:** Mangkuk muncul → Tuang tepung → Tambah air → Aduk sampai licin.
  - **B. Kukus:** Pindah ke kukusan → Klik tutup & nyalakan tungku → Kukus otomatis 5 detik (uap, tutup terbuka otomatis).
  - **C. Tumbuk:** Pindah ke lesung → Tumbuk berirama 8x (meleset tidak gagal).
  - **D. Isi:** Adonan di talenan → Gilas rolling pin kiri-kanan 3x → Isi selai/anko → Taruh buah (Epic berkilau emas) → Bentuk mochi bulat.
- **Hasil:** Buah Biasa = **Mochi**, Rare = **Mochi Spesial**, Epic = **Mochi Premium** (bingkai emas). Tepung halus menambah label **"Lembut"**.
- **Kebutuhan Aset 3D:** Mangkuk adonan, mangkuk tepung, air teko bening, sendok, alat kukusan & kompor tungku (tutup terpisah), alat tumbuk (lesung & palu kayu), talenan & roll pin mochi.
- **Status Teknis:** Saat ini baru tersedia prototipe standalone (`mochiminigame_lua.md`); perlu diadaptasi ke pola `NatsumoriKit` + `NatsumoriServer` (atau diintegrasikan dengan `MochiMaking`).

---

## 4. Referensi Recipe Book Mochi (Opsional / UI Referensi)

Dari paket `mochi_recipebook` (saat ini berformat NUI HTML/FiveM sebagai referensi desain):
- **Daftar 10 Resep:**
  - *Rarity 1 (Biasa):* Mochi Stroberi, Mochi Mangga, Mochi Kiwi, Mochi Coklat, Mochi Kacang Merah
  - *Rarity 2 (Rare):* Mochi Matcha, Mochi Talas, Mochi Blueberry
  - *Rarity 3 (Epic):* Mochi Emas, Mochi Sakura
- **Catatan:** Jika diimplementasikan ke Roblox, script `mochi_recipebook` perlu di-porting penuh ke **Luau `ScreenGui` / `ModuleScript`** (bukan `fxmanifest.lua`/HTML).

---

## 5. Catatan Integrasi & Hal yang Perlu Diselaraskan di Studio
1. **Sinkronisasi dengan Sistem Eksisting:** Di Studio saat ini sudah ada `GilingTepung`, `MochiSystem` (Jam Making), dan `MochiMaking` (Garden & Alat Mochi). Perlu konfirmasi Lead apakah 4 minigame `NatsumoriKit` ini **menggantikan** sistem lama tersebut atau **berjalan berdampingan** sambil migrasi.
2. **Inventory & DataStore:** `NatsumoriServer` saat ini menyimpan item sementara di folder `Player.Inventaris` (`IntValue`) dengan `MODE_TES = true`. Sebelum rilis, wajib dihubungkan ke DataStore persisten (misal `MochiInventoryService` / `MochiMaking.Inventory`) dan `MODE_TES` dimatikan (`false`).
3. **`MarketplaceService.ProcessReceipt`:** `NatsumoriServer` memakai `ProcessReceipt` untuk `"Lewati R$7"`. Roblox hanya mengizinkan **satu** handler `ProcessReceipt` aktif per server — jika game sudah punya handler lain, wajib digabungkan ke satu router `ProcessReceipt`.

---

## 6. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| 2026-12-21 | DOCS | `MochiProductionChain.md`, `TEAM_AND_TASKS.md` | Update PIC: Akmal pegang Minigame 3 (Red Bean), Dimas pegang Harvest Tanaman, dan Onggo pegang Selai Buah + Harga Item + sisa integrasi. |
| 2026-12-21 | FEAT | `MochiProductionChain.md` | Dokumentasi lengkap spesifikasi 4 minigame (3 gedung), arsitektur `NatsumoriKit`/`NatsumoriServer`, aset 3D, referensi Figma `457-2`, dan daftar integrasi Studio. |
