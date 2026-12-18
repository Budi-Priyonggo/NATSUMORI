# NATSUMORI — MASTER PROJECT MAP (TOKEN-SAVER INDEX)

> **Untuk AI Agent:** Gunakan peta ini untuk langsung mengetahui path exact di Roblox Studio. **DILARANG** melakukan full-tree scan (`search_game_tree` tanpa path spesifik) atau membaca folder `*Backup*` di `ServerStorage` agar hemat token/poin. Langsung panggil `inspect_instance` atau `script_read` pada path target yang tercantum di bawah.

---

## 1. Core, Economy, Inventory & Shop (Lead-Owned)
| Sistem | ServerScriptService | ReplicatedStorage | StarterGui / StarterPlayerScripts |
|---|---|---|---|
| **YenSystem** | `YenSystem.YenService`, `YenSystem.YenServer` | `YenSystem.BalanceChanged` | `StarterGui.YenGui` (`YenClient`) |
| **HangoutInventory** | `HangoutInventoryServer`, `BagVisualService` | `HangoutSystem.*` (`UIBuilder`, `UIAssets`, `ItemAction`, `ActionResult`, `InventoryPreferences`, dll.) | `StarterGui.InventoryGui` (`HangoutClient`, `InventoryClient`) |
| **PetSystem** | `PetService`, `PetsServer`, `PetFollower` | `PetSystem.*` (`PetDatabase`, `PetRNG`, `PetUI`, `PetsRequest`, `PetsUpdated`, `OpenPetShop`) | `StarterPlayerScripts.PetClient` |
| **BERGAULShops** | `BERGAULMerchantServer` | `BERGAULShops.*` (`Catalogue`, `BagConfig`, `Request`, `Open`, `BagModels`) | `StarterGui.Shop`, `StarterPlayerScripts.BERGAULMerchantClient` |
| **Leaderboard** | `PlayTimeLeaderboard` | — | — |

---

## 2. Admin, Maintenance & World Infrastructure
| Sistem | ServerScriptService | ReplicatedStorage | StarterPlayerScripts |
|---|---|---|---|
| **BERGAULAdmin** | `BERGAULAdmin.*` (`Permissions`, `AdminService`, `AdminServer`, `GlobalAnnouncements`) | `BERGAULAdmin.{Request, Notice}` | `BERGAULAdminClient` |
| **BERGAULMaintenance** | `BERGAULMaintenance.*` (`Service`, `Server`, `ResetFishing`) | `BERGAULMaintenance.{Request, Control}` | `BERGAULMaintenanceClient` |
| **Metaspace** | `Metaspace.ServerCode` | `Metaspace.*` (`SettingsModule`, `GraphicsQuality`, `overheadUI`, `overheadEvents`) | `Metaspace.PlayerScript`, `StarterCharacterScripts.Metaspace.CharacterScript` |
| **DayNight & Audio** | `DayNightCycle`, `TugasDayNight.DayNightController` | — | `NATSUMORIMusicClient`, `ResponsiveGUI`, `SimpleWalkAnimation`, `AvatarContextMenu`, `SyncNotify` |
| **TopbarPlus (Icon)** | — | `Icon.*` (Library TopbarPlus) | — |

---

## 3. Minigames & Gameplay Systems
| Sistem | ServerScriptService | ReplicatedStorage | UI / Client | Workspace / ServerStorage |
|---|---|---|---|---|
| **FishingSystem** | `FishingServer`, `FishingMotion`, `FishProfile`, `FishingInventoryService` | `FishingSystem.*` (`FishDatabase`, `RarityConfig`, `FishingRNG`, `FishingSettings`, `FishSizing`, `FishingCatch`, `FishModels`), `FishData` | `StarterGui.FishingUI.CatchRevealScript`, `StarterPlayerScripts.FishingMotionClient` | — |
| **DailyRewardSystem** | `DailyRewardSystem.DailyRewardServer` | `DailyRewardSystem.*` (`DailyRewardConfig`, `DailyRewardUI`, `Remotes.*`) | `StarterPlayerScripts.DailyRewardClient` | `ServerStorage.DailyRewardItems.LenteraNatsumori` |
| **MochiSystem (Jam & Shop)** | `MochiSystem.MochiInventoryService`, `MochiSystem.MochiJamAndShopServer` | `MochiSystem.*` (`MochiIngredientConfig`, `Remotes.*`, `Sounds.*`) | `StarterPlayerScripts.MochiJamAndShopClient` | `Workspace.JamMakingStation`, `Workspace.MochiIngredientShopStall` |
| **MochiMaking** | `MochiMaking.{Inventory, Data, Main, Gathering, Stations}` | `MochiMaking.{Config, Remotes.*}` | `StarterPlayerScripts.{MochiClient, MochiMakingClient, MochiStationClient, MochiShopClient, MochiBagClient}` | `Workspace.MochiGarden`, `Workspace.Alat Mochi` |
| **GilingTepung** | `GilingTepung.{GilingTepungConfig, GilingTepungInventory, GilingTepungServer}` | `GilingTepungEvents.{SessionEvent, TurnProgressEvent}` | `StarterGui.GilingTepungGui` (`GilingTepungClient`) | `Workspace.GilinganTepung`, `Workspace.Tanaman Gandum`, `ServerStorage.GilingTepungTools` |
| **OrigamiSystem** | `OrigamiSystem.{OrigamiService, OrigamiValidator, OrigamiServer}` | `OrigamiModules.*`, `Remotes.Origami.*` | `StarterGui.OrigamiGui`, `StarterPlayerScripts.OrigamiClient` | — |
| **TruthOrDareSystem** | `TruthOrDareSystem.TruthOrDareServer` | `TruthOrDareSystem.{TruthOrDareConfig, TruthOrDareUI, Remotes.*}` | `StarterGui.TruthOrDareGui`, `StarterPlayerScripts.TruthOrDareClient` | — |
| **SambungKataSystem** | `SambungKataSystem.{SambungKataServer, KamusKata}` | `SambungKataEvents.*` | `StarterGui.SambungKataGui` (`SambungKataClient`) | `Workspace.SambungKataGazebo`, `Workspace.SambungKataSeats` |
| **Emote & Dance** | `EmoteScript.EmoteDataStore` | `Emotes.*`, `Dance.*`, `Remotes.EmoteRemotes.*`, `Sync`, `SyncStatus` | `StarterGui.EmoteSystemGui`, `StarterPlayerScripts.EmoteTopBar` | — |

---

## 4. Promo & Cinematic (Sebagian Disabled)
- `ServerScriptService`: `NatsumoriPromoStudioLoader`, `NatsumoriGameplayStudioServer`
- `StarterPlayerScripts`: `NATSUMORICinematicClient` *(Disabled)*, `NatsumoriCinematicPromo` *(Disabled)*, `NatsumoriPromoPreview`, `NatsumoriRealGameplayDirector`
- `ServerStorage`: `NatsumoriPromoAssets`

---

## 5. Zona Terlarang untuk AI Scan (Abaikan!)
- `ServerStorage.*Backup*` (`HangoutUIBackup_*`, `FishingBackup_*`, dll.) — Ini hanya arsip backup lama, **jangan dibaca** kecuali user meminta restore backup spesifik.
- `Workspace` root — Berisi ratusan model dekorasi (`Farm Fence`, `Pohon Coklat`, `Tanah4`). Selalu filter `path` ke model stasiun spesifik (misal `Workspace.JamMakingStation`), jangan scan `Workspace` secara global.
