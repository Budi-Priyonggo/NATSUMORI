# SYSTEM: <NamaSistem>

**Owner / PIC:** <Nama Anggota>  
**Status:** In Development / Active / Freeze

---

## 1. Struktur Workspace
```text
ServerScriptService
└── <NamaSistem> (Folder)
    └── ...

ReplicatedStorage
└── <NamaSistem> (Folder)
    └── ...

StarterPlayer.StarterPlayerScripts / StarterGui
└── ...
```

---

## 2. Dependencies & Integrasi
- **Core Services:** *(misal: `YenService`, `PetService`, `InventoryGui.HangoutUI.ModalHost`)*
- **DataStore:** *(nama DataStore & key pattern — daftarkan juga di `docs/core-contracts.md`)*
- **UI `DisplayOrder`:** *(nilai `DisplayOrder` jika punya `ScreenGui` sendiri)*
- **Attributes / Tags:** *(atribut penting pada Player/Tool/Instance)*

---

## 3. API Contracts (Remotes / Module Functions)
| Remote / Fungsi | Arah | Payload / Parameter |
|---|---|---|
| `<NamaRemote>` | Client -> Server | `{ ... }` |

---

## 4. Known Issues / TODO
- *(Kosongkan atau tulis PR yang belum selesai)*

---

## 5. Changelog
| Tanggal | Tipe | Target | Deskripsi Singkat |
|---|---|---|---|
| YYYY-MM-DD | FEAT | `<Target>` | Deskripsi perubahan pertama. |
