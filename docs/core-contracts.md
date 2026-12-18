# CORE CONTRACTS & SHARED SERVICES (LEAD-OWNED)

> **PERHATIAN:** File ini mendokumentasikan service inti yang dipakai lintas sistem. Anggota tim **hanya boleh memanggil API** yang ada di sini. Perubahan internal pada service inti harus melalui **Lead Programmer**.

---

## 1. Struktur Core Services di Roblox Studio
```text
ServerScriptService
├── YenSystem (Folder)
│   ├── YenService (ModuleScript)      -- Manajemen mata uang Yen (server-authoritative)
│   └── YenServer (Script)
├── PetService (ModuleScript)          -- Sistem Pet
└── HangoutInventoryServer (Script)    -- Server inventory hangout

ReplicatedStorage
└── HangoutInventory (Folder)
    └── Client (ModuleScript)

StarterGui
└── InventoryGui (ScreenGui)           -- DisplayOrder: 20, memuat HangoutUI.ModalHost & HangoutClient

StarterPlayer.StarterPlayerScripts
├── NATSUMORICinematicClient           -- (Disabled sementara: Enabled = false)
└── NatsumoriCinematicPromo            -- (Disabled sementara: Enabled = false)
```

---

## 2. Catatan Integrasi Penting
- **YenService:** Seluruh penambahan/pengurangan Yen dari fitur baru (shop, minigame, reward) wajib memanggil `YenService` di server. Jangan membuat sistem currency terpisah.
- **InventoryGui (`HangoutUI.ModalHost`):** Modal/menu baru dianjurkan menempel pada host modal utama (`InventoryGui.HangoutUI.ModalHost`) agar tidak bentrok dengan sidebar HUD (`Fishdex/Backpack/Friends/Shop/Settings`).
- **HangoutClient (`StarterGui.InventoryGui.HangoutClient`):** Menggunakan fungsi `kind(tool)` untuk menentukan ikon sprite dari `UIAssets.Atlas`. Jika menambah `Tool` baru yang butuh ikon khusus di inventory, koordinasikan dengan Lead.
- **Cinematic Promo UI:** `NATSUMORICinematicClient` & `NatsumoriCinematicPromo` sengaja di-disable (`Enabled = false`) agar tidak menghalangi UI lain. Jangan diaktifkan tanpa arahan Lead.
