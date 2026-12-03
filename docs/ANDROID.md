# Playing on an Android phone

The release page has an **APK that contains no game content**. Prepare a game pack on a computer from your own game files, place it beside the resources on internal storage or an SD card, then choose that folder in the app. Its location is remembered and the files are read in place. No adb, Android Studio, or local APK build is required.

中文：[ANDROID.zh-CN.md](ANDROID.zh-CN.md)

**Where it stands:**

| Step | Status |
|---|---|
| Making the import pack on a computer | Works on a Mac: about 5 minutes from scratch (on an Apple silicon Mac; translating the shaders is more than half of it), an import pack of about 670 MB. Not yet tried on Windows / Linux; please open an Issue and tell us how it goes |
| Shaders in the import pack | The 6,927 game shader bundles are byte-for-byte identical to the set the port's authors tested on their phones |
| Installing the APK, importing, playing | Works on a vivo X200 Ultra (Android 16): permission, import, character creation, playing, panels, NPC dialogs |
| Frame rate | Measured by the port's authors: median 60 fps in the camp and in fights on a Redmi K50 Ultra (Snapdragon 8+ Gen 1); playable on a OnePlus 13 |

## Phone requirements

- ARM64, Android 12 (API 31) or later, a GPU with Vulkan 1.1
- About 7 GB free: about 5.6 GB of game resources plus about 0.7 GB of imported content (after the import you can delete the import pack on the phone and get 0.7 GB back)

## What you need

- The files of the game you bought: `ExeFS` and `RomFS` of the Switch version 1.0.35.0 or 1.0.34.0 (enhanced touch profile), or 1.0.33.0 (Android original UI, physical controller required); see [GAME_FILES.md](GAME_FILES.md) and [1.0.33 limits](VERSION_1_0_33.md)
- The source of this repository **from the same release as the APK** (the App checks and tells you if they differ)
- Python 3.9 or later with these packages: `python3 -m pip install pillow numpy lz4 capstone` (`unicorn` from DEPENDENCIES.md is only for developers' checks of rewritten code; making the pack doesn't use it)
- The .NET SDK (to build the shader translation tool): <https://dotnet.microsoft.com/download>. **Not needed on Windows or an Apple silicon Mac** if you also download `D2RMobile-shell-build-input.zip` from the **same** release and pass it with `--shell` (see step 1): the tool then uses the prebuilt translator inside it.
- `clang`, to build a small texture library the art scripts need (on Windows: LLVM plus Visual Studio's C++ tools). **Also not needed with `--shell`** on Windows or an Apple silicon Mac: the tool uses the prebuilt library in the zip.
- `spirv-opt`, `spirv-val` and `glslc` from the Vulkan SDK: the [LunarG Vulkan SDK](https://vulkan.lunarg.com/) on Windows / Linux, `brew install spirv-tools shaderc` on macOS. `spirv-opt` must be new enough to support `--trim-capabilities` (the tool checks); the copy that ships with the Android NDK is too old, so do not let it come first on `PATH`. `glslc` from the Android NDK works too
- About 2 GB of disk space: about 0.9 GB of caches and intermediate products (in `DM_ROOT`, default `~/dm-work`) and about 0.7 GB for the import pack

The tool lists anything missing at the start and says where to get it.

## Step 1: make the import pack on a computer

From the repository root:

```
python3 dm/tools/d2rm_android.py <game files directory> <output directory>
```

Without the .NET SDK (Windows or an Apple silicon Mac), add the release's shell zip:

```
python3 dm/tools/d2rm_android.py --shell <path to D2RMobile-shell-build-input.zip> <game files directory> <output directory>
```

The tool only takes the prebuilt shader translator and texture library from that zip's `Tools/` folder, so neither the .NET SDK nor clang is needed; the zip must come from the same release as the source (the tool stops if their product codes differ).

`<game files directory>` is the recognized game's `Update` directory with `ExeFS` and `RomFS`. The tool selects the matching profile, rewrites the program and translates its shaders. Version 1.0.34 also generates the touch overlay and data tables. Version 1.0.33 uses the original controller UI and has no overlay. Both write `<output directory>/android/`:

```
android/out/          the rewritten game program and its tables
android/shaders/      Vulkan shader bundles (6,931)
android/overlay/      touch overlay and UI art
android/overlay_variants/  the overlay used while "item notes and old names" is on (Custom page, after a restart)
android/derived.tsv   a few data tables generated from the game files
android/pack_info.txt which release this import pack is for
```

Steps already done are skipped on the next run. This folder contains game content; keep it to yourself and do not distribute it.

**Optional: a warm-up seed.** The first time the game reaches a place, the phone builds the GPU pipelines that place needs, and the first fight stutters while it does. A seed (`vk-pipeline-list.seed`, a list of the pipelines other phones have already seen) lets the App build them during start-up instead. If you have one, add it when making the pack:

```
python3 dm/tools/d2rm_android.py --warm-seed <seed file> <game files directory> <output directory>
```

Keep the seed file outside the repository. It is only read on the App's first launch, so it helps a fresh install; a phone that has already played keeps the list it records itself, even after a new import.

## Step 2: choose where to store the game

On internal shared storage or an SD card, create a game folder containing:

```
My D2R Game/android/   complete generated pack from step 1
My D2R Game/data/      your resource archives and .build.config
```

The folder name and location are up to you. Keep the French audio archives printed
by the pack generator as well as the base resources. Copying the whole RomFS/data
directory includes all available voice languages. The old 18-archive minimal set
does not contain the French voices.

## Step 3: install and choose the folder

Install `D2RMobile-android.apk` from this fork's GitHub Releases and grant all-files
access as requested. Tap **Choose game folder**, then select the local folder in
Android's directory picker. Selecting its `data` child works too. The app remembers
the folder and reads `data` and `android` in place, without importing another copy.
Keep both directories. Cloud/virtual providers cannot be used by the native host.

An existing internal imported runtime is retained as a migration fallback if no
prepared external runtime exists. Saves, logs and Vulkan caches remain internal.
If a folder becomes unavailable, choose it again. The Android Menu key also opens
the folder picker. A folder change after the native host has loaded takes effect
after fully closing and reopening the app.

French UI selects French voices only when every archive recorded for French in
the prepared pack is readable; otherwise it uses English voices. Regenerate older
packs to include the voice metadata. Switch 1.0.33.0 uses the `original133` profile;
its generator was tested under WSL/Ubuntu and its runtime on Odin 2 Portal.
See [the compatibility tests and limits](VERSION_1_0_33.md).
Current CI APKs include FFmpeg VP8 decoding, including the animated
title background. Movie audio, subtitles and timing remain controlled by the game.

## Moving to a new release

Each new release needs both: **download the new APK**, and **redo step 1 with the source of the same release**, copying the new `android` folder over the old one. The new APK installs over the old one and keeps your saves; when opened, the App reads the updated prepared pack from the saved folder. The `data` folder stays as it is.

If the APK and the import pack are from different releases, the App says "This import pack does not match this version of the app"; redo the import pack as it says.

## Saves and uninstalling

Saves live in the App's internal storage. **Uninstalling the App deletes the saves with it.** In these cases you have to uninstall before you can install our APK, so find a way to back up your saves first:

- the phone has an earlier build signed by the port's authors (same package name, different signature)
- you built the APK yourself from source (signed with the key on your computer)

The other way round holds too: as long as you upgrade with our released APK, your saves stay.

### Backing up and moving saves

Both work through the game folder `Download/S2X/D2R Mobile/` and take effect when the App starts, so close it fully first (swipe it away from recent apps):

- **Back up:** put an empty file named `export` in the game folder and open the App. Your saves are copied to `save-export/<date-time>/` there, and the `export` file is deleted. Copy that folder somewhere safe.
- **Restore or move from another phone:** put the saves in a folder named `save-import` in the game folder and open the App. The folder can be one of your `save-export/<date-time>/` folders, renamed, or the saves inside it: one folder per character holding `<name>.d2s` and its companion files. The characters in it are **added**; nothing on the phone is replaced. A character with the same name as one already on the phone is not imported, and the game settings are only imported when the phone has none yet. The shared stash is copied in if the phone has none; if it has one, the two are **merged** in game: the next time you open the stash, the backup's items that the phone's stash does not have are put into your inventory (drag them into the stash; if the inventory fills up, open the stash again later for the rest), and the backup's gold is added to the shared stash. The softcore and hardcore shared stashes are merged separately, each the next time a character of that kind opens the stash. The same backup stash is only merged once, and a backup made on this same phone is not merged back into its stash at all: that would add its gold again and duplicate the items you have taken out of the stash since. Only a stash from another phone is merged. The items stored in the Chronicle live in a file next to the character folders, `<stash name>.swvault`, and it goes along with the shared stash: it is copied in if the phone has none; otherwise it is merged the same way, so the backup's Chronicle items that the phone doesn't have come back to your inventory. If an earlier import lost your Chronicle items, put just that file from your old export (`ModernSharedStashSoftCoreV2.swvault`, or `ModernSharedStashHardCoreV2.swvault` for hardcore) into an empty `save-import` folder and open the App; it is copied in if the phone doesn't have one. Elysium characters stay Elysium: the list of Elysium characters (`sw_elysium.txt`, next to the character folders) is carried over for the characters that are imported, and no other character on the phone changes. Afterwards `save-import` is renamed to `save-import.done-<date-time>` so it is not imported again.

A short message on the screen says what was imported and what was skipped. If no saves are found in `save-import`, nothing changes and the folder is renamed to `save-import.rejected-<date-time>`; a folder with only `Settings/` in it does count (the settings are imported if the phone has none yet). If an import stops halfway, for example because the phone runs out of space, the characters it had already added are removed again, so the saves are exactly as before, and `save-import` keeps its name so the next start tries again. To replace a character you already have with another copy, delete the one on the phone in the game first, then import.

## When something goes wrong

| Message | What to do |
|---|---|
| Needs "All files access" | Tap the screen, turn it on in Settings, come back to the App |
| Game resources were not found | Choose a readable local folder containing the game archives |
| The .build.config file is missing | Copy `.build.config` from your game files' `RomFS/data` into `data` too |
| Game content has not been imported yet | Keep the complete prepared `android` folder next to `data`, then select their parent |
| This import pack does not match this version of the app | Redo step 1 with the source of the same release as the APK |
| The import did not finish | Usually not enough free space; free about 1 GB and open the App again |

To report a problem from in game, open the pause menu and tap **Share Diagnostics**: the App writes one text file with the phone model, Android version, App version and the game's log of this run and the previous one, and opens Android's share sheet so you can send it or save it. The file holds no saves, account or location. Look it over before you post it.

To build the APK yourself from source, or for the layout of the Android source, see [dm/android/README.md](../dm/android/README.md).
