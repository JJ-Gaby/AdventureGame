# Adventure Game

Text-based C# dungeon adventure developed incrementally through COMP2400 Lessons 01–10, following Game Design Document v1.7.0. Explore rooms, collect and use items, unlock doors, activate a Lever, overcome a Goblin, and recover the Treasure.

## Requirements

- .NET 10 SDK, not only the runtime.
- Git for cloning the repository.
- A terminal with access to NuGet during the initial package restore.

Run `dotnet --version` to check the installed SDK.

## Version and publication status

The complete game, README, and requirements matrix are published on **`lesson-10`**. Use that branch for the capstone. `main` retains the Lesson 01 checkpoint.

The fresh-clone instructions below explicitly select `lesson-10`; the default `main` branch is not the finished game.

## Build, test, and run an existing local checkout

From the repository root, select the complete local branch and run:

```sh
git switch lesson-10
dotnet restore AdventureGame.slnx
dotnet build AdventureGame.slnx --no-restore
dotnet test AdventureGame.slnx --no-build
dotnet run --project src/AdventureGame/AdventureGame.csproj --no-build
```

The game starts in the lit Entrance. Enter one command per prompt. `QUIT` ends the session; run the last command again to start a fresh game. World state persists during the current session, not across separate runs.

## Reproduce from a fresh clone

Use a new destination directory:

```sh
git clone --branch lesson-10 https://github.com/JJ-Gaby/AdventureGame.git AdventureGame-capstone
cd AdventureGame-capstone
dotnet restore AdventureGame.slnx
dotnet build AdventureGame.slnx --no-restore
dotnet test AdventureGame.slnx --no-build
dotnet run --project src/AdventureGame/AdventureGame.csproj --no-build
```

Verified on 2026-12-03 from a fresh GitHub clone of revision `22b3725`: restore succeeded, build completed with 0 warnings and 0 errors, all 99 tests passed, and the game started and exited normally with QUIT. Subsequent changes recording this verification affect documentation only.

## Publish a runnable build

From the repository root, publish the game outside the checkout:

```sh
dotnet publish src/AdventureGame/AdventureGame.csproj --configuration Release --output ../AdventureGame-publish
dotnet ../AdventureGame-publish/AdventureGame.dll
```

This produces a framework-dependent console application. Its destination computer needs the .NET 10 runtime. The SDK is required for building and running the tests. Publishing does not upload source or deploy a web service.

## Commands

Command matching is case-insensitive. Names can contain multiple words.

| Command | Purpose / example |
|---|---|
| `GO <direction>` | Move through NORTH, SOUTH, EAST, or WEST. Example: `GO EAST`. |
| `LOOK` | Display the current room when illuminated. |
| `TAKE <object>` | Collect an Item. Example: `TAKE IRON KEY`. |
| `DROP <object>` | Place a carried Item in the current room. |
| `INVENTORY` | Display carried items. |
| `USE <object> [ON <target>]` | Use a carried Item: `USE LAMP`, `USE POTION`, or `USE WEAPON ON GOBLIN`. Brackets indicate an optional clause and are not typed. |
| `OPEN <object>` | Open a Door or Chest. Example: `OPEN TREASURE CHEST`. Compatible keys must be carried and are retained. |
| `INTERACT <object>` | Operate a local mechanism. Example: `INTERACT LEVER`. |
| `QUIT` | End the game voluntarily. |

`ON` is reserved as a standalone separator in USE arguments. Lamp and Potion reject explicit targets; Weapon requires a named local Goblin. Unknown verbs, missing arguments, and unexpected arguments receive feedback.

## Gameplay rules

- Archive is normally dark. Without light, its normal description and contents are hidden.
- An active Lamp lights its own room while carried or dropped. It must be carried to switch it on or off. Turning it on does not automatically redisplay the room: use LOOK.
- In unlit darkness, a recognized, well-formed gameplay attempt triggers the Grue before its normal effect, even if that attempt would ordinarily fail. The safe gameplay exceptions are returning through the actual entry exit and reactivating a carried, switched-off Lamp without an ON target. QUIT is also safe. Unknown or malformed input is rejected before the hazard check.
- Iron Door begins locked; Wooden Door begins unlocked but closed. Both block movement until opened.
- Lever enables the initially missing Storage–Workshop passage. The passage remains available afterward.
- Goblin guards Workshop EAST. The first guarded attempt wounds the player; the second, without recovery, defeats the player. Potion heals a Wounded player and is consumed; using it while Healthy preserves it. Weapon defeats and removes the named local Goblin.
- Treasure starts inside the locked Treasure Chest. Opening releases it into Inner Hall; taking that exact Treasure wins. Opening alone does not win.

## Winning walkthrough

Start a fresh game and enter the following commands. This route demonstrates a Goblin wound, Potion recovery, Weapon use, a rejected Chest opening without its key, and Victory:

```text
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
TAKE WEAPON
INTERACT LEVER
GO NORTH
GO EAST
TAKE POTION
USE POTION
USE WEAPON ON GOBLIN
GO EAST
OPEN TREASURE CHEST
TAKE CHEST KEY
OPEN TREASURE CHEST
LOOK
TAKE TREASURE
```

The final output includes `You recovered the Treasure. Victory!` and the session ends.

## Additional demonstration paths

Use a fresh run for each terminal or contrasting scenario:

| Scenario | Commands / setup | Expected outcome |
|---|---|---|
| Unlocked closed Door | `GO WEST`, `OPEN WOODEN DOOR`, `GO WEST`, `GO EAST`, `QUIT` | First move is blocked; opening needs no key; the open passage works both ways. |
| Safe retreat without Lamp | `GO EAST`, `GO NORTH`, `GO SOUTH`, `QUIT` | Archive is hidden; the actual entry route is safe. |
| Alternative exit in darkness | `GO EAST`, `GO NORTH`, `GO EAST` without Lamp | Grue defeats before movement to Courtyard. |
| Safe Lamp activation | `GO EAST`, `TAKE LAMP`, `GO NORTH`, `USE LAMP`, `LOOK`, `QUIT` | Carried off Lamp can be activated safely; LOOK reveals Archive. |
| Active dropped Lamp | `GO EAST`, `TAKE LAMP`, `USE LAMP`, `GO NORTH`, `DROP LAMP`, `USE LAMP`, `LOOK`, `TAKE LAMP`, `QUIT` | DROP preserves light; uncarried USE fails normally; LOOK and TAKE work. |
| Fatal Goblin | Follow the winning path into Workshop, then `GO EAST` twice without Potion or Weapon use. | First attempt wounds; second defeats. |
| No premature Victory | Follow the winning path through successful Chest opening, then QUIT before taking Treasure. | Opening does not win; QUIT ends normally. |

These examples complement the full GDD baseline checklist; they do not replace the required capstone recordings.

## Project structure and verification

- `AdventureGame.slnx`: application and test solution.
- `src/AdventureGame`: game source and console project.
- `tests/AdventureGame.Tests`: xUnit model and console regression tests.
- [RTM.MD](RTM.MD): all 36 stable GDD requirements, implementation references, observed evidence, and remaining delivery checks.
- `.gitignore`: excludes build output and local IDE files from version control.

The final gameplay implementation was verified on 2026-12-02: **99 tests passed**, with **0 failures** and **0 skips**, and **19 additional console scenarios passed**. The local build completed with **0 warnings and 0 errors**. See RTM.MD for the exact commands, environment caveat, and evidence limits. A fresh GitHub clone was additionally verified on 2026-12-03 using the restore/build/test/run commands above, with the same 99 passing tests and no build warnings or errors.

The game uses private state and controlled operations, concrete Item inheritance with virtual use overrides, and the `ICommand`, `IOpenable`, and `IInteractable` interfaces. Each lesson has an incremental commit checkpoint. The optional bonus MAP command is not implemented.

## Capstone submission status

The complete source branch is published and its fresh-clone restore/build/test/run verification is complete. The capstone still requires a 5–7 minute demonstration video and a 10–15 minute code-walkthrough video, with accessible links and reviewed captions. The walkthrough must show the student's face, explain OOP concepts, and trace two non-QUIT command lifecycles without reading a script. No video links have been supplied yet.
