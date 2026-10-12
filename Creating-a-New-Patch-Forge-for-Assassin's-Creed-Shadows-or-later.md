This tutorial shows you how to create a **brand-new patch forge** (e.g. `DataPC_boot_patch_03.forge`) for Assassin's Creed Shadows or Black Flag Resynced (BFR) that the game will load and boot **without crashing**. A new patch forge lets you mod boot data by *adding* a thin forge on top of the chain instead of repacking the existing multi-gigabyte patch forges.

**The easy way (AnvilToolkit 1.3.7+):** You no longer have to do any of this by hand. AnvilToolkit 1.3.7 adds a **Game Explorer → right-click → New → Patch Forge** command for Shadows and BFR that builds a correct, boot-safe patch forge for you in one step. See **[The automatic way (recommended)](#the-automatic-way-recommended)** below. The manual steps further down are kept for reference and for anyone on an older toolkit version.

> **Game compatibility:** Written for and tested on **Assassin's Creed Shadows** and **Black Flag Resynced (BFR)** after the Ubisoft update that expanded the `PrefetchInfoOverrides` and `DeletedFilesManifest` formats. Automatic creation requires **AnvilToolkit 1.3.7**, the manual process was documented against **1.3.6**. Not tested on other Anvil titles.

> **Why the manual process is so involved:** After that update, simply dropping in a new patch forge, even an empty one, crashes the game during boot, *before the main menu*, with no error message. The fix is one specific, non-obvious step (Step 3 of the manual method). The 1.3.7 automatic command performs that step for you.

---

## Table of Contents

- [The automatic way (recommended)](#the-automatic-way-recommended)
- [Background: the boot patch chain](#background-the-boot-patch-chain)
- [The one rule that matters](#the-one-rule-that-matters)
- [The manual way (obsolete in 1.3.7+)](#the-manual-way-obsolete-in-137)
  - [Overview: what you edit](#overview-what-you-edit)
  - [What you need before starting](#what-you-need-before-starting)
  - [Step 1: Create the new forge and copy the meta files](#step-1-create-the-new-forge-and-copy-the-meta-files)
  - [Step 2: Edit the DeletedFilesManifest](#step-2-edit-the-deletedfilesmanifest)
  - [Step 3: Edit the PrefetchInfoOverrides](#step-3-edit-the-prefetchinfooverrides)
  - [Step 4: Repack and test the empty shell](#step-4-repack-and-test-the-empty-shell)
- [Adding your actual mod content on top](#adding-your-actual-mod-content-on-top)
- [How it works (why Step 3 is required)](#how-it-works-why-step-3-is-required)
- [Common mistakes and the crashes they cause](#common-mistakes-and-the-crashes-they-cause)
---

## The automatic way (recommended)

**AnvilToolkit 1.3.7 and newer can create a boot-safe patch forge for you.** This is the recommended method for both Assassin's Creed Shadows and Black Flag Resynced, it performs every edit described in the manual section below (including the critical prefetch carry-forward in Step 3) automatically and correctly.

1. In the **Game Explorer**, right-click to open the context menu.
2. Open the **New** submenu and choose **Patch Forge**. (This entry only appears for games that support it, currently **Shadows** and **BFR**.)
3. When prompted, **choose the forge that will be used as the base**, i.e. the current head of the chain you want to patch (for the boot chain, the highest-numbered existing patch, such as `DataPC_boot_patch_02.forge`).
4. AnvilToolkit creates the new patch forge for you, with the next number in the chain, the copied meta files, and the carried-forward prefetch graph already in place.

The result is the same valid, empty patch forge shell the manual method produces, one that loads cleanly and changes nothing, ready for you to [add your mod content on top](#adding-your-actual-mod-content-on-top). You can skip straight from here to that section.

> **Tip:** If the **Patch Forge** entry is missing from the **New** submenu, confirm you are on AnvilToolkit **1.3.7 or newer** and that the selected game is Shadows or BFR.

---

## Background: the boot patch chain

The boot data loads as a **layered chain of forges**, each patching the one below it:

```
DataPC_boot.forge            (base)
  └─ DataPC_boot_patch_01.forge
       └─ DataPC_boot_patch_02.forge   ← current "head" of the chain
            └─ DataPC_boot_patch_03.forge   ← the new forge you are creating
```

The **head** forge (the highest-numbered patch present) is special: the engine treats it as the authority for the *cumulative* view of the chain. When you add `patch_03`, **it becomes the new head**, and it inherits responsibility for describing the merged state below it. That responsibility is what Step 3 satisfies.

Throughout this tutorial:
- **Current head** = the highest existing patch forge (here, `DataPC_boot_patch_02.forge`).
- **New patch** = the forge you are creating (here, `DataPC_boot_patch_03.forge`).

Adjust the numbers to your situation (if the highest existing patch is `patch_05`, your new one is `patch_06` and its parent is `patch_05`).

---

## The one rule that matters

> **When a new forge becomes the head of the boot patch chain, its `PrefetchInfoOverrides` must carry the prefetch graph forward.** Concretely: copy the entire `PrefetchingFileInfos` object list into a new `PrefetchInfoOverrides` set that targets the previous head as its parent.

If you skip this, the boot prefetch graph is starved and the game crashes during early boot (see [Common mistakes](#common-mistakes-and-the-crashes-they-cause)). Everything else in this tutorial is just making a valid, correctly-named empty shell.

---

## The manual way (obsolete in 1.3.7+)

> **⚠️ This section is obsolete as of AnvilToolkit 1.3.7.** The [automatic command](#the-automatic-way-recommended) does all of this for you. These steps are kept for reference — to understand what the toolkit does under the hood, to troubleshoot, or for anyone working with an older toolkit version. If you are on 1.3.7+, use the automatic method instead.

### Overview: what you edit

Copy **5 meta files** from the current head patch, then edit **only 2** of them.

| Meta file | Action |
|-----------|--------|
| `DeletedFilesManifest` | **Edit** — add one new set (empty deletions) |
| `PrefetchInfoOverrides` | **Edit** — add one new set (carry the prefetch graph) |
| `PrefetchingFileInfos` | Copy as-is |
| `GlobalMetaFile` (MetaFile) | Copy as-is |
| `PrefetchingManifest` | Copy as-is (it is empty in every forge) |

---

### What you need before starting

- **AnvilToolkit 1.3.6** (or newer) that can unpack/repack AC Shadows `.forge` files and round-trip the meta files to/from XML.
- The **current head patch forge** unpacked (e.g. `DataPC_boot_patch_02.forge`), so you can copy its meta files.
- A text/XML editor. The `PrefetchInfoOverrides.xml` is large (tens of MB); use an editor that handles big files.

The meta files inside a boot patch forge, as AnvilToolkit exposes them:

```
PrefetchingManifest.PrefetchingManifest   (43 bytes, empty in all forges)
DeletedFilesManifest.DeletedFilesManifest
PrefetchInfoOverrides.PrefetchInfoOverrides
PrefetchingFileInfos.PrefetchInfo
GlobalMetaFile.MetaFile
```

---

### Step 1: Create the new forge and copy the meta files

1. Create your new forge folder in the extracted folder named for the next number in the chain — e.g. `DataPC_boot_patch_03.forge`.
2. Copy these five meta files from the **current head** (`DataPC_boot_patch_02`) into your new forge, unchanged:
   - `PrefetchingManifest`
   - `DeletedFilesManifest`
   - `PrefetchInfoOverrides`
   - `PrefetchingFileInfos`
   - `GlobalMetaFile`

At this point your new patch is a byte-for-byte clone of the current head's metadata. You will make exactly two edits below.

---

### Step 2: Edit the DeletedFilesManifest

Export the `DeletedFilesManifest` to XML by double clicking on it in the toolkit and open it. It contains a `Version` and a list of `Sets`, one per ancestor forge. Copied from `patch_02`, it currently has sets targeting `patch_01` and `boot`:

```xml
<DeletedFilesManifest>
    <Value Name="Version" Type="Int16">1</Value>
    <List Name="Sets">
        <DeletedFilesManifestSet>
            <Value Name="ParentForgeName" Type="String">DataPC_boot_patch_01.forge</Value>
            ...
            <List Name="DeletedFiles"> ... </List>
        </DeletedFilesManifestSet>
        <DeletedFilesManifestSet>
            <Value Name="ParentForgeName" Type="String">DataPC_boot.forge</Value>
            ...
            <List Name="DeletedFiles"> ... </List>
        </DeletedFilesManifestSet>
    </List>
</DeletedFilesManifest>
```

**Add one new set at the top of the `Sets` list**, making sure to edit the ParentForgeName value to target the current head (`patch_02`) as its parent, with an **empty** `DeletedFiles` list (your new patch deletes nothing):

```xml
    <List Name="Sets">
        <DeletedFilesManifestSet>
            <Value Name="ParentForgeName" Type="String">DataPC_boot_patch_02.forge</Value>
            <List Name="DeletedFiles" />
        </DeletedFilesManifestSet>
        <!-- the existing patch_01 and boot sets stay below, unchanged -->
```

Compile the XML, your new patch's `DeletedFilesManifest` now has **three** sets — the new empty `patch_02` set you added, plus the inherited `patch_01` and `boot` sets.
---

### Step 3: Edit the PrefetchInfoOverrides

**This is the step that makes the game boot.** Export the `PrefetchInfoOverrides` to XML by double clicking on it in the toolkit and open it. Like the deleted-files manifest, it has a `Version` and a list of `OverrideSets` targeting ancestor forges.

Then, export and open the `PrefetchingFileInfos` file in another window. It looks like this:

```xml
<PrefetchingFileInfos>
    <List Name="Objects">
        <PrefetchFileInfoObject ID="..." Path="...">
            <List Name="FilterTables" />
            <List Name="PrefetchFileInfos"> ... </List>
        </PrefetchFileInfoObject>
        <!-- ... thousands of these ... -->
    </List>
</PrefetchingFileInfos>
```

**In the PrefetchInfoOverrides, add one new `PrefetchInfoOverrideSet` at the top**, targeting the current head (`patch_02`), and set its `Objects` list to a **copy of the entire `Objects` list from `PrefetchingFileInfos`**:

```xml
    <List Name="OverrideSets">
        <PrefetchInfoOverrideSet>
            <Value Name="ParentForgeName" Type="String">DataPC_boot_patch_02.forge</Value>
            <List Name="Objects">
                <!-- PASTE the full contents of PrefetchingFileInfos > List Name="Objects" here -->
                <PrefetchFileInfoObject ID="..." Path="...">
                    <List Name="FilterTables" />
                    <List Name="PrefetchFileInfos"> ... </List>
                </PrefetchFileInfoObject>
                <!-- ... all of them ... -->
            </List>
        </PrefetchInfoOverrideSet>
        <!-- the existing patch_01 and boot override sets stay below, unchanged -->
```

Compile the XML, your new `PrefetchInfoOverrides` has **three** sets — the new `patch_02` set whose `Objects` **equals** the `PrefetchingFileInfos` objects, plus the inherited `patch_01` and `boot` sets.

> **Sanity check:** the number of `<PrefetchFileInfoObject` entries in your new override set must equal the number in `PrefetchingFileInfos`. If they differ, you pasted the wrong list or truncated it.

---

### Step 4: Repack and test the empty shell

1. Repack the `DataPC_boot_patch_03.forge` file with AnvilToolkit.
2. Launch the game.

**Expected result:** the game boots to the main menu normally. You now have a valid, empty patch forge — a shell that changes nothing but loads cleanly. This is your foundation.

If it crashes before the menu, jump to [Common mistakes](#common-mistakes-and-the-crashes-they-cause).

---

## Adding your actual mod content on top

Once you have an empty shell that boots cleanly — whether created by the [automatic command](#the-automatic-way-recommended) or by hand — add your real content. (The automatic command produces the same head `patch_02` sets the manual Steps 2 and 3 describe below.)

1. **Add your `.data` resource(s)** to the forge (your new/modified objects).
2. **Copy each `.data`'s prefetch entry into your forge's `PrefetchingFileInfos`** (its `PrefetchFileInfoObject` from the `PrefetchingFileInfos` of the forge you took the `.data` from). `.data` files that hold only a TextureMap never have an entry. See [Texture Modding in Custom Forges](https://github.com/Kamzik123/AnvilToolkit-Resources/wiki/Texture-Modding-in-Custom-Forges#part-2-copy-the-prefetch-data-into-your-custom-forge) for a step-by-step walkthrough.
3. If your patch **removes** a file that exists lower in the chain, list it in the `patch_02` `DeletedFilesManifest` set (the one you left empty in Step 2). If you delete nothing, leave it empty.

**Don't edit `PrefetchInfoOverrides` when adding content.** It only describes the forges below yours and stays exactly as it was when the shell was created. Your own entries go in `PrefetchingFileInfos` only.

---

## How it works (why Step 3 is required)

`PrefetchingFileInfos` describes the prefetch dependency graph for objects the forge is responsible for. `PrefetchInfoOverrides` re-expresses that graph *relative to a parent forge*, and the engine reads the **head** forge's overrides as the authoritative prefetch plan for boot.

When `patch_02` was the head, its own `PrefetchInfoOverrides` (against `patch_01` and `boot`) drove boot prefetch, and the game booted. The moment you add `patch_03`, **it** becomes the head — and if its overrides don't re-assert the graph relative to `patch_02`, the engine's boot prefetch comes up empty. Boot-time subsystems then fail to load in the right order and slightly later a graphics resource handle resolves to null. Both are just symptoms of the same starved prefetch. Copying `PrefetchingFileInfos` into the new head-relative override set restores the graph.

A single-parent DLC patch (e.g. a `..._dlc_sound_patch_01.forge`) has an **empty** `PrefetchInfoOverrides` and does fine — which is misleading. That works because a shallow patch overrides nothing and doesn't sit at the head of a deep boot chain. **Deep boot-chain patches have the opposite requirement.** Don't copy the DLC pattern here.

---

## Common mistakes and the crashes they cause

| Mistake | Symptom |
|--------|---------|
| **Empty `PrefetchInfoOverrides` set** (didn't do Step 3) | Crash during boot, before menu. |
| **No set for the parent forge** (didn't add the `patch_02` set at all) | Crash before game window even appears. |
| **Mismatched counts** (`PrefetchInfoOverrides` head set ≠ `PrefetchingFileInfos`) | Missing objects don't prefetch → null handles at various boot stages. Crash at any point in the game. |
