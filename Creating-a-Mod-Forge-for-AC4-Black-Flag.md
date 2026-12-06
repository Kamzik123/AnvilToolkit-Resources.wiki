This tutorial shows how to pack a mod as its own forge in the `Mods` folder, loaded the same way as the game's DLC. Instead of editing `DataPC.forge` or another shared file, the mod adds files in its own folder. Any number of these mods can be installed together, and removing one is as simple as deleting its folder. Installed mods are listed by name in the **Mods** panel of the [CommunityPatches](https://www.nexusmods.com/games/assassinscreedivblackflag/mods/1049) window.

> **Game compatibility:** This tutorial was written for and tested on **Assassin's Creed IV: Black Flag** only. It relies on patches specific to the PC executable.

> **A note on `Path` vs ID:** The `Path` attributes on References and Handles in the XML examples are **not used by the game**. The engine finds files only by their numeric **ID**. When modding, the ID is what matters.

> **WARNING: Back up your save file before testing.**

## Table of Contents

- [What You Need](#what-you-need)
- [Creating the Forge](#creating-the-forge)
  - [1. Pick a mod name and IDs](#1-pick-a-mod-name-and-ids)
  - [2. Create the folders](#2-create-the-folders)
  - [3. Create the MetaFile](#3-create-the-metafile)
  - [4. Create the ModPackage](#4-create-the-modpackage)
  - [5. Add an addon](#5-add-an-addon)
  - [6. Repack](#6-repack)
  - [7. Check that it loaded](#7-check-that-it-loaded)
- [Adding Text](#adding-text)
- [Using Files Outside an Addon's .data](#using-files-outside-an-addons-data)
- [Splitting a Mod Into Several Forges](#splitting-a-mod-into-several-forges)
- [Overriding Game Files](#overriding-game-files)
- [Troubleshooting](#troubleshooting)
- [Reference](#reference)

---

## What You Need

- **[CommunityPatches](https://www.nexusmods.com/games/assassinscreedivblackflag/mods/1049) with the `ModPackages` module enabled.** It loads the `Mods` folder and registers the `ModPackage` class. Without it, the game doesn't load the mod at all.
- **AnvilToolkit 1.3.8+**

Every XML example uses placeholder IDs and the name `MyMod`, replace them with your own.

The finished mod looks like this:

```
Assassin's Creed IV Black Flag\
  Mods\
    MyMod\
      DataPC_MyMod.forge                          ← the only file players need
      Extracted\
        DataPC_MyMod.forge\
          0_-_GlobalMetaFile.xml
          0_-_GlobalMetaFile.MetaFile
          1_-_MyMod_Package.data
          2_-_MyMod_Economic.data
          Extracted\
            1_-_MyMod_Package.data\
              0_-_MyMod_Package.xml
            2_-_MyMod_Economic.data\
              0_-_MyMod_Economic.xml
```

---

## Creating the Forge

### 1. Pick a mod name and IDs

| What | Rule | Example |
|---|---|---|
| **Mod name** | Unique across all mods. It's the `ModName` of the ModPackage, the folder name, and the start of the forge and sound bank names. Use letters, digits and underscores. | `MyMod` |
| **Folder** | `Mods\<ModName>\`, in the game's root folder. | `Mods\MyMod\` |
| **Forge file** | `DataPC_<ModName>.forge`, or `DataPC_<ModName>_<anything>.forge` for [more forges](#splitting-a-mod-into-several-forges). Any other forge in the folder is skipped. | `DataPC_MyMod.forge` |
| **Object IDs** | Every object, including inline sub-objects, needs a unique 64-bit ID. Use a range far from the game's IDs and from other mods. | `777000000081` and up |

There's no package ID to pick, the game uses the CRC32 of the mod name. Nothing assigns object IDs for you, so pick an unusual range to avoid other mods.

### 2. Create the folders

Create the folders shown above, leaving out the files for now:

```
Mods\MyMod\Extracted\DataPC_MyMod.forge\Extracted\
```

### 3. Create the MetaFile

The game doesn't search a forge for its package. It reads the package's object ID from the forge's MetaFile.

Save this as `0_-_GlobalMetaFile.xml` in `DataPC_MyMod.forge\`, then import it with AnvilToolkit to get `0_-_GlobalMetaFile.MetaFile`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<?info tool="AnvilToolkit" toolVersion="1.3.8" type="5"?>
<MetaFile Version="1">
    <List Name="Attributes">
        <STRING Name="m_DataBranchPath"></STRING>
        <STRING Name="m_SndBranchPath"></STRING>
        <STRING Name="m_ClientName"></STRING>
        <STRING Name="m_GUID"></STRING>
        <U32 Name="m_DataChangeList">371223</U32>
        <STRING Name="m_PreviousGUID"></STRING>
        <STRING Name="m_DatabaseIndexingGUID"></STRING>
        <U32 Name="m_DataControlVersion">0</U32>
        <STRING Name="m_DataServer"></STRING>
        <U32 Name="m_CodeChangeList">812898</U32>
        <U32 Name="m_SoundChangeList">21778</U32>
        <U32 Name="m_CodeVersion">0</U32>
        <U32 Name="m_DLCVersion">0</U32>
        <U32 Name="m_BigFileDataType">1</U32>
        <U64_ARRAY Name="m_ContentPackagesList">
            <Value>777000000081</Value>
        </U64_ARRAY>
        <U32 Name="m_MPFileTag">0</U32>
        <U32 Name="m_EmbeddedPackageIDs">0</U32>
        <STRING Name="m_FileGUID">a3c1f4e2-7d20-4b6a-9e11-00c0d7a4b200</STRING>
        <U32 Name="m_ImportFlag">0</U32>
        <U32 Name="m_IntegrationModeActive">0</U32>
    </List>
</MetaFile>
```

- `m_ContentPackagesList` is the object ID of your ModPackage (step 4). The game uses the first entry.
- `m_DLCVersion` and `m_MPFileTag` must stay 0, or the forge isn't treated as a package.

AnvilToolkit doesn't warn you if the MetaFile is missing, it writes an empty one and the game then won't find your package.

### 4. Create the ModPackage

The package is the root of the mod. It names the mod and lists its addons, and each addon adds one kind of data to the game. `ModPackage` is the game's `ContentPackage` with the package ID replaced by the mod's name and info.

Create the folder `Extracted\1_-_MyMod_Package.data\` and save this in it as `0_-_MyMod_Package.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<?info tool="AnvilToolkit" toolVersion="1.3.8" type="1"?>
<Object ID="777000000081" Type="ModPackage" IsManaged="true">
    <String Name="ModName">MyMod</String>
    <Unsigned16 Name="Priority">0</Unsigned16>
    <String Name="Author">Your name</String>
    <String Name="Version">1.0.0</String>
    <String Name="Description">What the mod adds.</String>
    <String Name="Changelog">1.0.0: First release.</String>
    <Enum Name="InstallMode" Type="ContentInstallMode" Value="ContentInstallMode_Automatic">0</Enum>
    <DynamicSmallArray Name="AddonHolders" Type="ObjectPtr">
        <ObjectPtr ID="777000000091" Type="ContentAddonHolder" PointerType="Inlined" IsManaged="true">
            <Unsigned32 Name="AddonClassID">3640958197</Unsigned32>
            <Handle Name="Addon" Type="ContentAddon" PointerType="Inlined" Path="777000000082">777000000082</Handle>
            <Enum Name="Mode" Type="ContentAddonMode" Value="ContentAddonMode_Additive">1</Enum>
            <Handle Name="Package" Type="ContentPackage" PointerType="Inlined" Path="777000000081">777000000081</Handle>
        </ObjectPtr>
    </DynamicSmallArray>
    <Handle Name="World" Type="World" PointerType="Inlined" Path="0">0</Handle>
    <Bool Name="CompleteWorld">False</Bool>
    <Bool Name="AffectsSaveGames">False</Bool>
</Object>
```

- `ModName` is the name from step 1, it must match the folder name.
- `Priority` sets the load order. Mods load after the game's DLC, from low to high priority, then by name, so a higher priority loads later and its Complete holders win. Leave it at 0 unless your mod has to load after another one.
- `Author`, `Version`, `Description` and `Changelog` are shown in the Mods panel. They can be left empty.
- `InstallMode` must be Automatic, so the package installs on every launch.
- Add one `ContentAddonHolder` per addon, each with its own ID. `Package` points back to this ModPackage, its type stays `ContentPackage`.
- `AddonClassID` is the CRC32 of the addon's class name, written as a decimal number (see [Addon classes](#addon-classes)).
- `Mode` must be **Additive**. A Complete holder replaces the same addon class of every package loaded before it, including the game's own and other mods'.

### 5. Add an addon

Each addon goes in its own `.data` folder as the first file, with a `Holder` handle back to its holder from step 4. This one adds items to the game's item list. Save it as `Extracted\2_-_MyMod_Economic.data\0_-_MyMod_Economic.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<?info tool="AnvilToolkit" toolVersion="1.3.8" type="1"?>
<Object ID="777000000082" Type="EconomicSystemSettingsDLCAddon" IsManaged="true">
    <Handle Name="Holder" Type="ContentAddonHolder" PointerType="Inlined" Path="777000000091">777000000091</Handle>
    <DynamicSmallArray Name="InventoryItemList" Type="Reference">
        <Reference Type="InventoryItemSettings" PointerType="External" ReferenceType="0" Path="777000000001">777000000001</Reference>
    </DynamicSmallArray>
    <DynamicSmallArray Name="InventoryItemSettingsEntitiesIndexToRemove" Type="Unsigned32" />
    <DynamicSmallArray Name="InventoryItemSettingsEntities" Type="BaseObjectPtr" />
    <DynamicSmallArray Name="PlayerWeaponsInventoryItemSettingsEntities" Type="BaseObjectPtr" />
    <DynamicSmallArray Name="InventoryItemContainerList" Type="ObjectPtr" />
    <Bool Name="xBEF1ADA">False</Bool>
    <DynamicSmallArray Name="ItemRewardSettings" Type="BaseObject" />
    <DynamicSmallArray Name="WeaponStatsInfo" Type="ObjectPtr" />
</Object>
```

**Put each file an addon references in the same `.data` as that addon**, as the second file onward. So the `InventoryItemSettings` with ID `777000000001` goes in this folder as `1_-_MyMod_Item.xml`. An `External` reference doesn't load anything on its own, so the game skips an item stored anywhere else, without an error. To use another `.data`, see [Using Files Outside an Addon's .data](#using-files-outside-an-addons-data).

To see how the other addons are laid out, export one of Freedom Cry's addons to XML, and copy its structure with your own data.

### 6. Repack

1. Repack each `.data` folder in `DataPC_MyMod.forge\Extracted\`. Each `.data` file is written to `DataPC_MyMod.forge\`.
2. Repack the `DataPC_MyMod.forge` **folder**, there's no forge file to select the first time. The forge is written to `Mods\MyMod\`.

AnvilToolkit only packs what's in `DataPC_MyMod.forge\`: the `.data` files and the compiled `.MetaFile`, not your XML.

### 7. Check that it loaded

Launch the game and open the CommunityPatches window. The **Mods** panel lists every loaded mod with its version, author and priority. Click a mod to see its description and changelog, or why it was refused. `CommunityPatches\CommunityPatches.log` has a line for each mod, such as `Mod "MyMod" 1.0.0 loaded, package ID 1234567890, priority 0`.

Then load a save and check that what your addon adds is there.

To release the mod, ship the `Mods\MyMod\` folder with only the forges inside (and its sound banks, if any).

---

## Adding Text

A `LocalizationDLCAddon` adds text in a separate table next to the game's. This takes three pieces: a holder in the ModPackage, the addon, and a text package.

**Holder:** add to `AddonHolders` in the ModPackage, with `AddonClassID` `2958692472`.

**Addon**, saved as `Extracted\3_-_MyMod_Localization.data\0_-_MyMod_Localization.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<?info tool="AnvilToolkit" toolVersion="1.3.8" type="1"?>
<Object ID="777000000085" Type="LocalizationDLCAddon" IsManaged="true">
    <Handle Name="Holder" Type="ContentAddonHolder" PointerType="Inlined" Path="777000000094">777000000094</Handle>
    <BaseObjectPtr ID="0" Name="Collection" Type="LocalizationCollection" PointerType="Inlined">
        <DynamicSmallArray Name="LanguageToPackage" Type="Handle">
            <Handle Type="LocalizationPackage" PointerType="Inlined" Path="0">0</Handle>
            <Handle Type="LocalizationPackage" PointerType="Inlined" Path="777000000086">777000000086</Handle>
            <!-- Repeat the line above until the array has 23 entries -->
        </DynamicSmallArray>
        <DynamicSmallArray Name="LanguageToSubtitlesPackage" Type="Handle">
            <!-- The same 23 entries -->
        </DynamicSmallArray>
        <DynamicSmallArray Name="LanguageToEManualPackage" Type="Handle">
            <!-- The same 23 entries -->
        </DynamicSmallArray>
        <DynamicSmallArray Name="LanguageToSoundLengthPackage" Type="Handle" />
        <Reference Name="EManualInfoPackage" Type="EManualInfoPackage" PointerType="External" ReferenceType="0" Path="DataPC\Game Bootstrap Settings\00000000E4B0CA10.EManualInfoPackage">3836791312</Reference>
        <Unsigned32 Name="CollectionPriority">512</Unsigned32>
    </BaseObjectPtr>
</Object>
```

Replace the comments with the actual entries.

- **All three arrays need all 23 entries.** They're indexed by language without a bounds check, and an ID of 0 crashes, so the first entry is the only one that can be 0. Entries can all point to the same package, as here.
- `LanguageToSoundLengthPackage` can stay empty.
- `CollectionPriority` must be above 0, which is the base game's. Collections are searched from the highest priority down until one has the line.

**Text package**, saved as `Extracted\4_-_MyMod_Text.data\0_-_MyMod_Text.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<?info tool="AnvilToolkit" toolVersion="1.3.8" type="0"?>
<LocalizationPackage ID="777000000086" Language="1" Type="0">
    <String ID="1900000001">My Outfit</String>
    <String ID="1900000002">Added by a mod package.</String>
</LocalizationPackage>
```

- Line IDs are positive 32-bit numbers and **must be in ascending order**.
- Use a range no other mod uses, and avoid `444580`, which is reserved.
- Use a line by setting `OasisLineID` to its ID in a `UIString`, as with vanilla lines.

---

## Using Files Outside an Addon's .data

To reference a file in another `.data`, such as a large EntityBuilder with its meshes and textures, add prefetch info. Save this as `<anything>.PrefetchingInfo` inside the `.data` folder of the addon that references the file:

```xml
<?xml version="1.0" encoding="utf-8"?>
<?info tool="AnvilToolkit" toolVersion="1.3.8" type="0"?>
<PrefetchingInfo>
    <Objects>
        <PrefetchInfo ID="4262147364056" Path="4262147364056" Policy="1">
            <List Name="FilterTables" />
        </PrefetchInfo>
    </Objects>
</PrefetchingInfo>
```

- `ID` is the first file in the other `.data`, which is the ID that `.data` is registered under.
- The other `.data` still has to be in a forge the game loads, usually your own: put it in `DataPC_MyMod.forge\` and it's packed with the rest, or in a second forge of your mod (see below).
- `Policy` `1` finds files in your mod's own forges. For a file in one of the game's forges, such as a mesh in `DataPC_Havana.forge`, set it to `3`.

---

## Splitting a Mod Into Several Forges

A mod can have more forges next to its main one, for example to keep large models and textures apart from the small addon files you change often. Only the main forge has the ModPackage, the others only hold files.

1. Name the extra forge `DataPC_<ModName>_<anything>.forge`, such as `DataPC_MyMod_Assets.forge`, and create its folders like the main forge's: `Mods\MyMod\Extracted\DataPC_MyMod_Assets.forge\Extracted\`.
2. Give it its own MetaFile, the same as in [step 3](#3-create-the-metafile) but with a different `m_FileGUID` and an **empty package list**:

   ```xml
           <U64_ARRAY Name="m_ContentPackagesList" />
   ```

   Don't list the main forge's ModPackage again, the package would be loaded twice.
3. Move the `.data` files (and their `Extracted` folders) into it, and reference them from the main forge with [prefetch info](#using-files-outside-an-addons-data) as usual.
4. Repack it like the main forge. It's written to `Mods\MyMod\` next to the main forge.

---

## Overriding Game Files

A mod can also replace one of the game's files without editing its forge. A `.data` in your mod with the same ID as one of the game's replaces it everywhere the game uses it: loaded on its own, as another file's dependency, or embedded inside another `.data`. Textures, whole EntityBuilders and world datablocks have been tested.

1. Find the `.data` that holds the file on its own, with the file as its first file. Its ID is the file's ID. For example, Edward's leather texture `16223198215` has its own `.data` in `DataPC_extra_chr.forge`. A file that only exists embedded in other `.data` files should work the same way, with a new `.data` whose first file is that file, but this hasn't been tested yet.
2. Copy that `.data` and its `Extracted` folder into your forge, edit the file, and repack as usual. Keep the first file's ID, the game finds the replacement only by it.
3. The mod needs a ModPackage even if it adds nothing else. It can have no addon holders at all:

   ```xml
       <DynamicSmallArray Name="AddonHolders" Type="ObjectPtr" />
   ```

4. If the `.data` has a `.PrefetchingInfo`, for example a datablock that uses meshes and textures from the rest of its world forge, set the `Policy` of every entry that's still in the game's forges to `3`. Otherwise the game looks for them only in your forge and the files they belong to are missing or crash.

When several mods replace the same file, the one with the highest `Priority` wins. The log shows `Mods\MyMod overrides file <ID>`, or `overrides embedded file <ID>`, the first time a file is replaced.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Mod missing from the Mods panel | `ModPackages` isn't enabled, the forge isn't named `DataPC_<folder>.forge`, or the forge has no MetaFile package ID. Check that `m_ContentPackagesList` matches the ModPackage's ID, and the Warnings in the panel. |
| Mod shown in red in the panel | It was refused, click it for the reason. Two mods with the same name or the same CRC32 can't load together, rename one. |
| Mod has no effect, no crash | `InstallMode` isn't Automatic, or a holder isn't Additive. |
| Item or UI entry missing, no crash | The file isn't in the same `.data` as its addon, and has no prefetch info. |
| All of the game's text is gone | `ModPackages` isn't enabled, or is out of date. |
| Crash while the game is starting | An addon references ID 0 or an ID that doesn't exist. Check the `Holder`, `Addon` and `Package` handles, and that all 23 language entries are filled in. |
| Text shows empty or wrong | The line IDs aren't in ascending order, or another mod uses the same line ID. |
| Game crashes after adding prefetch info | The prefetch info lists a file in the same `.data`. |
| Crash or default model with a file in an extra forge | The extra forge's MetaFile is missing, or `ModPackages` is out of date. |
| Replaced file still shows the game's version | The first file of your `.data` doesn't have the game file's ID, or the mod was refused. The log has an `overrides file` line when the replacement is used. |
| Crash after replacing a world `.data` | Its prefetch entries for files in the game's forges are at `Policy` 1, set them to `3`. |
| The player's model changed | `OverridePlayerEntityBuilder` is set in a `PlayerProgressionManagerDLCAddon`. Leave it at 0. |

---

## Reference

### Addon classes

`AddonClassID` is the CRC32 of the class name. These have been tested in a mod:

| Class | AddonClassID | Adds |
|---|---|---|
| `EconomicSystemSettingsDLCAddon` | `3640958197` | Items to the master item list |
| `PlayerProgressionManagerDLCAddon` | `2672463698` | Upgrade rules, PlayerAttributesBuilders |
| `LocalizationDLCAddon` | `2958692472` | Text |
| `OutfitDLCAddon` | `252398714` | Outfit-to-model mappings and items on the outfit page. Added by `ModPackages`, not a game class. |

Freedom Cry also uses these, which **haven't been tested in a mod**. Addons that it installs as Complete (marked below) may replace game data instead of adding to it, and some may expect Freedom Cry's own systems:

| Group | Classes |
|---|---|
| UI | `UIInventoryContextDLCAddon`, `UIFactionContextDLCAddon`, `UIMemoryContextDLCAddon`, `UIPOIContextDLCAddon`, `UITreasureMapContextDLCAddon`, `UITutorialContextAddon`, `UIManagerDLCAddon` (Complete), `MenuManagerAddon`, `Menu3DManagerDLCAddon`, `MapContextDLCAddon`, `MapIconManagerDLCAddon` |
| Gameplay | `GamePlaySettingsDLCAddon`, `AccomplishmentManagerDLCAddon`, `CheatManagerDLCAddon`, `CrewManagerDLCAddon`, `FastTravelManagerDLCAddon`, `NotorietyManagerDLCAddon`, `ShipUpgradeManagerDLCAddon`, `HuntingContextDLCAddon`, `HuntingManagerDLCAddon`, `HarpooningZoneManagerDLCAddon` |
| AI and animation | `ReactionManagerDLCAddon`, `ReactionPacksDLCAddon`, `HumanActionMapBankDLCAddon`, `AFSContextDLCAddon`, `AnimSetLayerDLCAddon` (Complete), `FacialCustomActionDLCAddon` (Complete), `BoardingCinematicRetaggerAddon`, `TagDLCAddon`, `TagRulesRegionHolderDLCAddon` |
| World and data | `GameBootstrapDLCAddon` (Complete), `MissionRootDLCAddon` (Complete), `DataLayerManagerDLCAddon` (Complete), `GraphManagerDLCAddon`, `LoadOnDemandManagerDLCAddon`, `AnimusDatabaseDLCAddon` |
| Audio and other | `SoundPackagesDLCAddon`, `SubtitlesManagerDLCAddon`, `CreditsDLCAddon`, `DebugMenuDLCAddon` (Complete) |

### Sound banks

A mod's `.pck` sound banks go in its folder next to the forge, named `sounds_<ModName>.pck` or `sounds_<ModName>_<anything>.pck`. The game reads the three letters after the last underscore as a language code, so `sounds_MyMod_eng.pck` is only used with English audio. This hasn't been tested in a mod.