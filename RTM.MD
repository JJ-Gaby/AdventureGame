# Adventure Game — Requirements Traceability Matrix

Reference: Lesson 00 — Game Design Document (GDD) v1.7.0, revision 2026.11.30.8.

Scope: the complete published `lesson-10` implementation, including the GDD v1.7.0 dungeon additions. Gameplay evidence reviewed on 2026-12-02; fresh-clone verification completed on 2026-12-03. This matrix describes software verification, not completion of the capstone video deliverables.

## Status and verification evidence

- **VERIFIED:** implemented and supported by the observed automated tests and/or console scenarios identified below.
- **PARTIAL:** implementation exists, but a stated delivery or verification step remains outstanding.
- The final local build completed with **0 warnings and 0 errors** using `dotnet build -m:1 -p:NuGetAudit=false`. NuGet auditing was disabled for this command because the restricted environment could not reach the vulnerability service; this was not a source-code change.
- `dotnet test --no-build -m:1` completed with **99 passed, 0 failed, 0 skipped**. Tests ran with local test-host communication permitted.
- **19 additional fresh-game console scenarios passed.** Their observations are summarized below. Earlier lesson checkpoints were also built and tested before committing.
- Source paths below are relative to the repository root. Test class names refer to files in [tests/AdventureGame.Tests](tests/AdventureGame.Tests).

## GDD requirement matrix

| Requirement ID | Status | Evidence (Component, Artifact, Source File) | Notes |
|---|---|---|---|
| AGB-FR-001 | VERIFIED | [Room.cs](src/AdventureGame/Room.cs): `Connect`, `GetNeighbor`; [Program.cs](src/AdventureGame/Program.cs): dungeon setup. `RoomTests`, `RoomConnectionTests`. | Persistent rooms use reciprocal connections. The Lever enables the Storage–Workshop passage during play. |
| AGB-FR-002 | VERIFIED | [Program.cs](src/AdventureGame/Program.cs): `ShowRoom(Player)`; `GoCommand`, `LookCommand`. `LampTests`, `DoorTests`, `GoblinTests`, `TreasureChestTests`. | Visible descriptions, items, doors, mechanisms, creatures, and chest state are displayed after the illumination guard. |
| AGB-FR-003 | VERIFIED | [Player.cs](src/AdventureGame/Player.cs): `TryMove`; [GoCommand.cs](src/AdventureGame/GoCommand.cs). `PlayerTests`, `DoorTests`, `ItemUseTests`. | Movement follows available exits. Closed doors and registered Goblin guards prevent passage. |
| AGB-FR-004 | VERIFIED | `Player.TryMove`, `GoCommand.Execute`. `PlayerTests`, `DoorTests`, `GoblinTests`; console scenarios C01, C12, C16. | Unsupported directions, absent exits, and blockers preserve location and return direction. Darkness can interrupt before ordinary failure feedback. |
| AGB-FR-005 | VERIFIED | `Program.HasLight`, `Program.ShowRoom`. `DarknessStateTests`, `LampTests`, `TreasureChestTests`; C02–C04, C08. | Unlit Archive conceals descriptions and contents. Carried or locally placed active Lamps illuminate only their own room. |
| AGB-FR-006 | VERIFIED | `Program.Main`: recognition → syntax → illumination/Grue → execution; `Player.ReturnDirection`, `Defeat`. `GrueCommandTests`; C02–C09, C17–C19. | Actual retreat and untargeted reactivation of a carried off Lamp are safe. Unknown/malformed input is rejected safely. Other well-formed attempts are interrupted before normal effects. |
| AGB-FR-007 | VERIFIED | [Lamp.cs](src/AdventureGame/Lamp.cs): `Toggle`, `TryUse`; `Player.FindItem`, `Carries`; `Program.HasLight`. `LampTests`, `ItemUseTests`, `GrueCommandTests`; C05–C08. | Possession is required for normal USE; TAKE/DROP preserve switch state; an active dropped Lamp remains a light source; activation requires explicit LOOK for redisplay. |
| AGB-FR-008 | VERIFIED | `Room.Items`, `PlaceItem`, `FindItem`, `RemoveItem`; `Program.ShowRoom`. `ItemTests`, `TakeTests`, `LampTests`. | Empty and multi-item room collections retain original Item references. |
| AGB-FR-009 | VERIFIED | `Player.TryTake`, [TakeCommand.cs](src/AdventureGame/TakeCommand.cs). `TakeTests`, `TreasureChestTests`; C13, C16. | TAKE transfers a selected collectible from the current room; absent and noncollectible targets are rejected when normal processing is reached. |
| AGB-FR-010 | VERIFIED | `Player.Inventory`, `Program.ShowInventory`, `InventoryCommand`. `TakeTests`, `GrueCommandTests`; C10, C14, C16. | Multiple carried items are listed; empty inventory is handled; command-start darkness precedence remains in force. |
| AGB-FR-011 | VERIFIED | `Player.TryDrop`, [DropCommand.cs](src/AdventureGame/DropCommand.cs), `Room.PlaceItem`. `TakeTests`, `LampTests`; C08, C15–C16. | DROP transfers the original carried Item into the current room. Rejected transfers leave collections unchanged. |
| AGB-FR-012 | VERIFIED | [UseCommand.cs](src/AdventureGame/UseCommand.cs); [Item.cs](src/AdventureGame/Item.cs): virtual `TryUse`; specialized overrides. `ItemUseTests`, `GrueCommandTests`. | USE selects a carried Item and delegates behavior through virtual dispatch after syntax and hazard checks. |
| AGB-FR-013 | VERIFIED | `Lamp.TryUse`, [Potion.cs](src/AdventureGame/Potion.cs), [Weapon.cs](src/AdventureGame/Weapon.cs), `Player.TryRecoverWithPotion`, `Goblin.TryDefeat`. `ItemUseTests`; C09–C13. | Lamp toggles; Potion heals only a Wounded player and is consumed on success; Weapon removes the named local Goblin. Missing/unavailable weapon targets and explicit Lamp/Potion targets are rejected. |
| AGB-FR-014 | VERIFIED | [Door.cs](src/AdventureGame/Door.cs), [TreasureChest.cs](src/AdventureGame/TreasureChest.cs); `Program.Main` setup. `DoorTests`, `TreasureChestTests`; C01, C13. | Iron Door and Treasure Chest start locked. Wooden Door starts unlocked and closed, as required by GDD v1.7.0. Both closed doors block movement. |
| AGB-FR-015 | VERIFIED | `Door.TryOpen`, `TreasureChest.TryOpen`, `Player.Carries`. `DoorTests`, `TreasureChestTests`; C13–C14. | The exact compatible carried Key is required. Lookalike keys fail. Opening preserves the key in inventory. |
| AGB-FR-016 | VERIFIED | [IOpenable.cs](src/AdventureGame/IOpenable.cs), `Room.FindOpenable`, [OpenCommand.cs](src/AdventureGame/OpenCommand.cs). `DoorTests`, `TreasureChestTests`; C01, C13. | OPEN dispatches to Door or Chest. An unlocked closed Door opens without a key; repeated OPEN reports already open without another state change. |
| AGB-FR-017 | VERIFIED | [IInteractable.cs](src/AdventureGame/IInteractable.cs), [Lever.cs](src/AdventureGame/Lever.cs), `Room.Interactables`, [InteractCommand.cs](src/AdventureGame/InteractCommand.cs). `LeverTests`, `InteractableTests`, `GrueCommandTests`; C15. | Lever creates the previously missing reciprocal passage once. Repetition reports that the passage is already enabled. |
| AGB-FR-018 | VERIFIED | `Room.Goblins`, `PlaceGoblin`, `FindGoblin`, `FindGuard`, `RemoveGoblin`. `GoblinTests`, `ItemUseTests`. | Rooms hold zero or more noncollectible Goblins through controlled placement and removal. |
| AGB-FR-019 | VERIFIED | `Program.Main`: Grue hazard; [Goblin.cs](src/AdventureGame/Goblin.cs): `TryBlockPassage`. `GoblinTests`, `GrueCommandTests`; C03, C12–C13. | Grue interrupts unsafe attempted actions in darkness. Goblin reacts only to its registered guarded exit. LOOK and INVENTORY do not trigger Goblin attacks. |
| AGB-FR-020 | VERIFIED | `Goblin.TryBlockPassage`, `TryDefeat`; `Player.ReceiveGoblinAttack`, `TryMove`; `Weapon.TryUse`, `Room.RemoveGoblin`. `GoblinTests`, `ItemUseTests`; C12–C13, C15. | First guarded attempt wounds without moving; second defeats. Weapon removes the named Goblin, so its exit becomes traversable and remains so. |
| AGB-FR-021 | VERIFIED | `TreasureChest` constructor; `Room.PlaceChest`; `Program.Main` setup. `TreasureChestTests`. | Inner Hall contains a locked Chest holding the designated Treasure reference outside `Room.Items`. |
| AGB-FR-022 | VERIFIED | `TreasureChest.TryOpen`, `Room.PlaceItem`, `Player.TryTake`. `TreasureChestTests`, `GrueCommandTests`; C13. | Treasure cannot be taken before opening. Successful OPEN releases the same Item exactly once; TAKE then uses the ordinary transfer path. |
| AGB-FR-023 | VERIFIED | `Program.Main`: `player.Carries(treasure)` after execution and the defeat check. `TreasureChestTests`, `GrueCommandTests`; C13–C14. | Carrying the designated Treasure wins and terminates the loop. Opening alone or carrying a same-name substitute does not win. |
| AGB-FR-024 | VERIFIED | [PlayerHealth.cs](src/AdventureGame/PlayerHealth.cs), `Player.Health`, `IsDefeated`, `Defeat`, `ReceiveGoblinAttack`; `Program.Main` shared defeat termination. `GoblinTests`, `GrueCommandTests`; C03, C12. | Grue defeats directly; a second Goblin attack defeats a Wounded player. Interrupted actions do not execute, and later supplied input is not processed. |
| AGB-FR-025 | VERIFIED | `Program.QUIT`, `NormalizeInput`, `Main`. `InputTests`, `GrueCommandTests`; C17–C19. | QUIT ends voluntarily in light or darkness. EOF follows the QUIT path. |
| AGB-RULE-001 | VERIFIED | `Program.Main` unique initial placement; private Room/Player collections; Chest containment and release. `ItemTests`, `TakeTests`, `LampTests`, `TreasureChestTests`. | Physical objects are initially placed once by the dungeon designer. Transfers preserve identity; Potion consumption is controlled by Player. No global placement registry is claimed or required. |
| AGB-RULE-002 | VERIFIED | `Player.TryTake`, `TryDrop`, `Room.RemoveItem`, `PlaceItem`. `TakeTests`, `LampTests`, `TreasureChestTests`; C08, C15–C16. | Successful transfers remove the original reference from the source and add it to the destination; failed requests preserve both collections. |
| AGB-RULE-003 | VERIFIED | Persistent Room, Door, Lever, Goblin, Chest, and Item objects constructed once per session. `TakeTests`, `LeverTests`, `ItemUseTests`, `GrueCommandTests`; C01, C13, C15. | Dropped items, open doors, enabled passages, removed Goblins, and released Treasure retain their changed state across later commands. |
| AGB-RULE-004 | VERIFIED | Item fallback and overrides, `FindOpenable`, `FindInteractable`, command-local lookup. `ItemUseTests`, `LeverTests`, `TreasureChestTests`; C09–C10, C16. | Unsupported actions and uncarried targets are rejected normally in light; valid attempts in darkness remain subject to Grue precedence. |
| AGB-RULE-005 | VERIFIED | `Item.TryUse` overrides, `IOpenable` implementations, `IInteractable`. `ItemUseTests`, `InteractableTests`, `TreasureChestTests`. | Shared USE, OPEN, and INTERACT contracts dispatch to distinct concrete effects without duplicating the selected physical object. |
| AGB-NFR-001 | VERIFIED | `Program.Main`, command classes, console display helpers. `GrueCommandTests`; C01–C19. | Game is playable through a text console. |
| AGB-NFR-002 | VERIFIED | Command grammar messages, domain `out message` results, guarded room/inventory display, defeat and victory feedback. `GrueCommandTests`; C01–C19. | Success, ordinary rejection, intentional defeat, and voluntary termination produce explanatory feedback. |
| AGB-NFR-003 | VERIFIED | `NormalizeInput`, `ICommand.HasValidArguments`, `UseCommand.TryParseArguments`, domain validation. `InputTests`, `ItemUseTests`, `GrueCommandTests`; C09–C10, C16–C19. | Unknown verbs, malformed commands, unavailable targets, casing, and EOF do not cause unexpected crashes. Intentional Grue defeat is distinguished from an input error. |
| AGB-NFR-004 | VERIFIED | Deterministic `Program.Main` setup; [BUILD.txt](BUILD.txt) routes; `GrueCommandTests`; C01–C19. | Separate repeatable runs cover victory, defeat, light/retreat, interaction, persistence, and quitting. Recording the capstone demonstrations remains a separate delivery task. |
| AGB-NFR-005 | VERIFIED | [AdventureGame.slnx](AdventureGame.slnx), [.gitignore](.gitignore), application/test projects, [README.MD](README.MD), [BUILD.txt](BUILD.txt); observed local build and test results above. | README instructions cover clone, restore, build, test, run, and publish. Fresh GitHub clone of `lesson-10` revision `22b3725` verified on 2026-12-03: restore succeeded, build had 0 warnings/errors, 99 tests passed, and console startup/QUIT completed normally. |
| AGB-NFR-006 | VERIFIED | `ICommand.DescribeInterruptedAttempt` implementations, central Grue defeat message. `GrueCommandTests.InterruptedCommands_KeepTheirNarrationAndSkipNormalEffects`; C03, C06–C07, C09. | Narration depends on the attempted command, conceals hidden contents, and does not report the interrupted operation's normal success or failure. |

## Additional console evidence

These are the 19 observed passing scenarios run against the final local game on 2026-12-02. Each was a fresh process. Expected messages were checked for presence and prohibited normal-effect/terminal-followup messages for absence. Object identity and private-state invariants are evidenced separately by the automated tests above.

| Evidence | Scenario | Observed result |
|---|---|---|
| C01 | `GO WEST; OPEN WOODEN DOOR; GO WEST; GO EAST; OPEN WOODEN DOOR; QUIT` | Initially closed passage blocks; opening requires no key; passage works both ways; repeated OPEN reports already open. |
| C02 | `GO EAST; GO NORTH; GO SOUTH; QUIT` without Lamp | Archive is hidden; actual SOUTH retreat succeeds safely. |
| C03 | `GO EAST; GO NORTH; GO EAST; QUIT` without Lamp | Existing alternative Courtyard exit is not a safe retreat; Grue interrupts before movement; supplied QUIT is not processed. |
| C04 | Switch on Lamp in Gallery, DROP it, enter Archive, LOOK | Lamp left in Gallery does not light Archive; LOOK is interrupted by Grue. |
| C05 | Carry off Lamp into Archive, `USE LAMP; LOOK; QUIT` | Dark entry, safe activation, visible Archive after LOOK, normal quit. |
| C06 | Carry off Lamp into Archive, `DROP LAMP; TAKE LAMP` | Unsafe DROP is interrupted by Grue before transfer; subsequent TAKE is not processed. |
| C07 | Carry off Lamp into Archive, `DROP LAMP; USE LAMP` | Unsafe DROP is interrupted by Grue before transfer; subsequent USE is not processed. |
| C08 | Carry active Lamp into Archive, `DROP LAMP; USE LAMP; LOOK; TAKE LAMP; QUIT` | Room stays lit; uncarried USE fails normally; LOOK lists the Lamp; recovery succeeds. |
| C09 | Unknown verb, missing GO, `LOOK EXTRA`, missing/repeated USE ON names in dark Archive; then SOUTH | Syntax/recognition rejections are safe; actual retreat and QUIT remain available. |
| C10 | Carry Potion and Weapon in Workshop; use healthy Potion, targeted Potion/Lamp, targetless Weapon, unavailable Goblin; INVENTORY | Healthy Potion is retained; unsupported targets and missing/unavailable Weapon targets fail without combat effects. |
| C11 | Carry off Lamp into Archive, `USE LAMP ON GOBLIN` | Targeted use is not safe reactivation; Grue defeats before normal Lamp-target feedback. |
| C12 | Reach Workshop; `GO EAST; GO EAST; QUIT` | First attack wounds in place; second defeats; supplied QUIT is ignored. |
| C13 | Reach Workshop with Weapon; wound, take/use Potion, defeat Goblin; reach Hall; attempt TAKE/OPEN before Chest Key; take Key; open/reopen/look/take Treasure | Potion heals; Goblin is removed; inaccessible Treasure and missing Chest Key reject; one release occurs; TAKE wins and stops later input. |
| C14 | Reach Hall, take Chest Key, open Chest, INVENTORY, QUIT without taking Treasure | Iron Key and Chest Key remain carried; no premature Victory. |
| C15 | Drop Weapon in Workshop; visit Gallery and return; recover Weapon; defeat Goblin; traverse Hall and return; revisit Lever | Dropped Item persists; Iron Door stays open; defeated Goblin stays absent; Lever passage remains enabled. |
| C16 | Mixed-case item transfer, INVENTORY, noncollectible TAKE, unsupported INTERACT/OPEN, uncarried USE, unsupported GO, extra LOOK argument in light | Commands match without regard to case; transfers succeed; ordinary invalid requests return feedback without defeat or crash. |
| C17 | QUIT from unlit Archive | Normal voluntary termination without Grue. |
| C18 | QUIT from Entrance | Normal voluntary termination. |
| C19 | EOF after entering unlit Archive | Normal QUIT path without Grue. |

### Evidence limits and outstanding delivery items

- C06 and C07 verify unsafe DROP, not TAKE/USE of an already dropped off Lamp. Those later commands never execute. Code inspection of the central Grue branch confirms there is no exception for taking or using an uncarried off Lamp; a dedicated runtime check of that initial state is not claimed here.
- The matrix covers all **36 stable GDD identifiers**. VERIFIED means supported by the cited evidence, not that every possible state or optional exercise has been exhaustively tested.
- `RTM.MD` and `README.MD` provide the capstone-requested matrix and reproduction instructions. Publication and fresh-clone verification are complete. Two accessible captioned videos, including a recorded reproducibility demonstration, remain separate delivery tasks.
- `lesson-10` is published on GitHub. A clean clone of revision `22b3725` passed restore, build, all 99 tests, and console startup/QUIT on 2026-12-03. Later documentation-only commits record those results. The public `main` branch still contains the Lesson 01 checkpoint.
