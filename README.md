# Wings of Mengsk 1.4.6.2 (English)

StarCraft II: play the Wings of Liberty campaign with Emperor Mengsk's Royal Guard. Nightmare difficulty base.

**The mod is by Misuki & Zishen.** This repo only holds an unmodified copy of their 1.4.6.2 English download, a save file and
install steps.

| File | Where |
|---|---|
| The mod, `WoM-1.4.6.2-EN.zip` (634 MB) | [Release v1.4.6.2](https://github.com/gsheng0/wings-of-mengsk/releases/tag/v1.4.6.2). It is too big for the repo's file list |
| The save file | [`saves/`](saves) |

sha256 of the zip: `fc63188691386fbdc1d0d036c930a2ef3cd8b7a1e2372d4cf2ceb60a95b46c04`

## Install by hand

The StarCraft II folder is normally:

- Windows: `C:\Program Files (x86)\StarCraft II`
- Mac: `/Applications/StarCraft II`

1. Close StarCraft II. Download `WoM-1.4.6.2-EN.zip` and unzip it. You get a folder called `WoM 1.4.6.2 EN`.
2. In the StarCraft II folder, make these folders if they don't exist: `Mods`, `Maps`, and `Campaign` inside `Maps`.
3. If `Maps/Campaign` already has loose `.SC2Map` files in it, another Wings of Liberty mod is installed. Move those files and
   `metadata.txt` to a backup folder. Leave the subfolders (`swarm`, `void`, `voidprologue`, `nova`) alone.
4. From `WoM 1.4.6.2 EN`, copy everything whose name ends in **`.SC2Mod`** (16 items, some are folders) into **`Mods`**.
   Copy each folder whole. Say yes to replacing older copies.
5. Copy everything whose name ends in **`.SC2Map`** (31 files) and `metadata.txt` into **`Maps/Campaign`**. They must sit directly in
   `Campaign`, not in a folder inside it.
6. Start StarCraft II: Campaign > Wings of Liberty.

It should look like this:

```
StarCraft II/
  Mods/
    WingsOfMengsk.SC2Mod/
    WoMRoyalGuards.SC2Mod/
    WoMRoyalGuards_Assets.SC2Mod/
    ... 13 more
  Maps/
    Campaign/
      traynor01.SC2Map
      tstory01.SC2Map
      ... 29 more
      metadata.txt
```

**To uninstall:** delete those `.SC2Map` files and `metadata.txt` from `Maps/Campaign`, and put your backup back. The game then uses
its own campaign again. The files in `Mods` do nothing on their own, and other mods may share them.

## The save file

`saves/WoM after Redstone, Agria, Smash and Grab.SC2Save`: on the Hyperion, Nightmare difficulty, 360,000 credits. Finished:

- Mar Sara: Liberation Day, The Outlaws, Zero Hour
- Smash and Grab (Marauder)
- The Evacuation, on Agria (Firebat)
- The Devil's Playground, on Redstone (Reaper)

To use it:

1. Install the mod first.
2. Download the save and copy it to this folder (make `Campaign` if it isn't there):
   - Windows: `Documents\StarCraft II\Accounts\<number>\<1-S2-1-number>\Saves\Campaign\`
   - Mac: `~/Library/Application Support/Blizzard/StarCraft II/Accounts/<number>/<1-S2-1-number>/Saves/Campaign/`
     (in Finder: Go > Go to Folder)
3. In the game: Campaign > Wings of Liberty > Load.

This save was edited, not played: it started as a save from another Wings of Liberty mod at the same point in the story, and was given
the credits and upgrades from a real Wings of Mengsk run. Its checksums are valid, but **it hasn't been loaded in the game yet**.
Loading it replaces your current Wings of Liberty progress, so make a normal save first if you want to keep that.
