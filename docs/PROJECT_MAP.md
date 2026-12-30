# NATSUMORI — MASTER PROJECT MAP (TOKEN-SAVER INDEX)

> **Untuk AI Agent:** Gunakan peta ini untuk langsung mengetahui path exact di Roblox Studio. **DILARANG** melakukan full-tree scan (`search_game_tree` tanpa path spesifik) atau membaca folder `*Backup*` di `ServerStorage` agar hemat token/poin. Langsung panggil `inspect_instance` atau `script_read` pada path target yang tercantum di bawah.

---

## 1. Core, Economy, Inventory & Shop (Lead-Owned)
| Sistem | PIC | Status | ServerScriptService | ReplicatedStorage | StarterGui / StarterPlayerScripts |
|---|---|---|---|---|---|
| **YenSystem** | Onggo (Lead) | Lead-Only | `YenSystem.YenService`, `YenSystem.YenServer` | `YenSystem.BalanceChanged` | `StarterGui.YenGui` (`YenClient`) |
| **HangoutInventory** | Onggo (Lead) | Lead-Only | `HangoutInventoryServer`, `BagVisualService` | `HangoutSystem.*` (`UIBuilder`, `UIAssets`, `ItemAction`, `ActionResult`, `InventoryPreferences`, dll.) | `StarterGui.InventoryGui` (`HangoutClient`, `InventoryClient`) |
| **PetSystem** | Onggo (Lead) | Lead-Only | `PetService`, `PetsServer`, `PetFollower` | `PetSystem.*` (`PetDatabase`, `PetRNG`, `PetUI`, `PetsRequest`, `PetsUpdated`, `OpenPetShop`) | `StarterPlayerScripts.PetClient` |
| **BERGAULShops** | Onggo (Lead) | Active | `BERGAULMerchantServer` | `BERGAULShops.*` (`Catalogue`, `BagConfig`, `Request`, `Open`, `BagModels`) | `StarterGui.Shop`, `StarterPlayerScripts.BERGAULMerchantClient` |
| **Leaderboard** | Onggo (Lead) | Active | `PlayTimeLeaderboard`, `LevelSystem.LevelLeaderboard` | — | — |
| **LevelSystem** *(Lv 1..999)* | Onggo (Lead) | Lead-Only | `LevelSystem.{LevelService, LevelServer, LevelLeaderboard}` | `LevelSystem.{LevelConfig, Remotes.*}` | `StarterPlayerScripts.LevelClient` (`LevelGui`) |

---

## 2. Admin, Maintenance & World Infrastructure
| Sistem | PIC | Status | ServerScriptService | ReplicatedStorage | StarterPlayerScripts |
|---|---|---|---|---|---|
| **BERGAULAdmin** | Onggo (Lead) | Lead-Only | `BERGAULAdmin.*` (`Permissions`, `AdminService`, `AdminServer`, `GlobalAnnouncements`) | `BERGAULAdmin.{Request, Notice}` | `BERGAULAdminClient` |
| **BERGAULMaintenance** | Onggo (Lead) | Lead-Only | `BERGAULMaintenance.*` (`Service`, `Server`, `ResetFishing`) | `BERGAULMaintenance.{Request, Control}` | `BERGAULMaintenanceClient` |
| **Metaspace** | TBD | Active | `Metaspace.ServerCode` | `Metaspace.*` (`SettingsModule`, `GraphicsQuality`, `overheadUI`, `overheadEvents`) | `Metaspace.PlayerScript`, `StarterCharacterScripts.Metaspace.CharacterScript` |
| **DayNight & Audio** | TBD | Active | `TugasDayNight.DayNightController` | — | `NATSUMORIMusicClient`, `ResponsiveGUI`, `SimpleWalkAnimation`, `AvatarContextMenu`, `SyncNotify` |
| **AntiAFKSystem** | Onggo (Lead) | Active | `AntiAFKSystem.AntiAFKServer` | `AntiAFKSystem.{AntiAFKConfig, Remotes.*}` | `AntiAFKClient` |
| **TopbarPlus (Icon)** | Library | Active | — | `Icon.*` (Library TopbarPlus) | — |

---

## 3. Minigames & Gameplay Systems
| Sistem | PIC | Status | ServerScriptService | ReplicatedStorage | UI / Client | Workspace / ServerStorage |
|---|---|---|---|---|---|---|
| **FishingSystem** | TBD | Active | `FishingServer`, `FishingMotion`, `FishProfile`, `FishingInventoryService` | `FishingSystem.*` (`FishDatabase`, `RarityConfig`, `FishingRNG`, `FishingSettings`, `FishSizing`, `FishingCatch`, `FishModels`), `FishData` | `StarterGui.FishingUI.CatchRevealScript`, `StarterPlayerScripts.FishingMotionClient` | — |
| **DailyRewardSystem** | Onggo (Lead) | Active | `DailyRewardSystem.DailyRewardServer` | `DailyRewardSystem.*` (`DailyRewardConfig`, `Remotes.*`) | `StarterPlayerScripts.DailyRewardClient` | `ServerStorage.DailyRewardItems.LenteraNatsumori` |
| **QuestSystem** *(1 UI 3 Tab + Waypoint)* | Onggo (Lead) | Active (Ready Playtest) | `QuestSystem.{QuestService, QuestServer}` | `QuestSystem.{QuestConfig, Quests_Mochi, Quests_Mancing, Quests_Sushi, QuestWaypoints, Remotes.*}` | `StarterPlayerScripts.QuestClient` *(mount ke `ModalHost.Quest`)* | — |
| **MochiSystem** *(Jam & Shop — Eksisting)* | Onggo (Lead) | Active (Transisi ke `MochiProductionChain`) | `MochiSystem.MochiInventoryService`, `MochiSystem.MochiJamAndShopServer` | `MochiSystem.*` (`MochiIngredientConfig`, `Remotes.*`, `Sounds.*`) | `StarterPlayerScripts.MochiJamAndShopClient` | `Workspace.JamMakingStation`, `Workspace.MochiIngredientShopStall` |
| **MochiMaking** *(Garden & Alat — Eksisting)* | Lasah | Disabled (`MochiGarden` dihapus) | `MochiMaking.{Inventory, Data, Main*, Gathering*, Stations*}` *(Script `Disabled = true`)* | `MochiMaking.{Config, Remotes.*}` | `StarterPlayerScripts.{MochiClient, MochiMakingClient, MochiStationClient, MochiShopClient, MochiBagClient}` | `Workspace.Alat Mochi` |
| **GilingTepung (`Penggilingan`)** *(Gandum — Eksisting)* | Rafi | Active (Transisi ke Minigame 1) | `Penggilingan.{PenggilinganConfig, PenggilinganInventory, PenggilinganServer}` | `PenggilinganEvents.{SessionEvent, TurnProgressEvent}` | `StarterGui.PenggilinganGui` (`PenggilinganClient`) | `Workspace.AlatPenggiling`, `Workspace.Tanaman Gandum`, `ServerStorage.PenggilinganTools` |
| **MochiProductionChain** *(Rantai 4 Minigame Kit Baru)* | Onggo, Rafi, Akmal, Lasah, Dimas | Core + Tepung + Selai + Mochi + Shop + Recipe Book Live | `NatsumoriServer` *(Live)*, `Penggilingan.*` *(Live)*, `SelaiServer` *(Live)*, `MochiServer` *(Live)*, `MochiShopServer` *(Live)*, `RedBeanServer` | `NatsumoriKit` *(Live)*, `MochiPriceConfig` *(Live)*, `MochiRecipeConfig` *(Live)*, `Natsumori.{Selai, Mochi}.*` | `PenggilinganClient` *(Live)*, `SelaiClient` *(Live)*, `MochiClient` *(Live)*, `NatsumoriShopClient` *(Live)*, `MochiRecipeBookClient` *(Live)*, `RedBeanClient` | `Workspace.{AlatPenggiling, MejaSelai, MejaRedBean, MochiIngredientShopStall}`, `Rumah Mochi.MochiStation` |
| **HarvestSystem** *(Panen Server-Wide)* | Onggo (Lead) | Active (Ready Playtest) | `HarvestServer` | `HarvestConfig`, `HarvestEvents.HarvestFeedback` | `StarterPlayerScripts.HarvestClient` | `Workspace["Tanaman "]` *(592 titik / 1.204 slot buah)* |
| **OrigamiSystem** | TBD | Active | `OrigamiSystem.{OrigamiService, OrigamiValidator, OrigamiServer}` | `OrigamiModules.*`, `Remotes.Origami.*` | `StarterGui.OrigamiGui`, `StarterPlayerScripts.OrigamiClient` | — |
| **TruthOrDareSystem** | TBD | Active | `TruthOrDareSystem.TruthOrDareServer` | `TruthOrDareSystem.{TruthOrDareConfig, TruthOrDareUI, Remotes.*}` | `StarterGui.TruthOrDareGui`, `StarterPlayerScripts.TruthOrDareClient` | `Workspace.TruthOrDare_Circle` |
| **SambungKataSystem** | TBD | Active | `SambungKataSystem.{SambungKataServer, KamusKata}` | `SambungKataEvents.*` | `StarterGui.SambungKataGui` (`SambungKataClient`) | `Workspace.SambungKataGazebo`, `Workspace.SambungKataSeats` |
| **Emote & Dance** | TBD | Active | `EmoteScript.EmoteDataStore` | `Emotes.*`, `Dance.*`, `Remotes.EmoteRemotes.*`, `Sync`, `SyncStatus` | `StarterGui.EmoteSystemGui`, `StarterPlayerScripts.EmoteTopBar` | — |

---

## 4. Promo & Cinematic (Sebagian Disabled)
- `ServerScriptService`: `NatsumoriPromoStudioLoader`, `NatsumoriGameplayStudioServer`
- `StarterPlayerScripts`: `NATSUMORICinematicClient` *(Disabled)*, `NatsumoriCinematicPromo` *(Disabled)*, `NatsumoriPromoPreview`, `NatsumoriRealGameplayDirector`
- `ServerStorage`: `NatsumoriPromoAssets`

---

## 5. Zona Terlarang untuk AI Scan (Abaikan!)
- `ServerStorage.*Backup*` (`HangoutUIBackup_*`, `FishingBackup_*`, dll.) — Ini hanya arsip backup lama, **jangan dibaca** kecuali user meminta restore backup spesifik.
- `Workspace` root — Berisi ratusan model dekorasi (`Farm Fence`, `Pohon Coklat`, `Tanah4`). Selalu filter `path` ke model stasiun spesifik (misal `Workspace.JamMakingStation`), jangan scan `Workspace` secara global.
