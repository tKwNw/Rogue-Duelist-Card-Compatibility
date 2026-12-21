# Ultimate Mod Compatibility

Compare overlapping mods for Yu-Gi-Oh! Rogue Duelist, choose which version to use and let the helper handle exact duplicates.

[Download v3.0.0](https://github.com/tKwNw/Rogue-Duelist-Ultimate-Mod-Compatibility/releases/download/v3.0.0/Ultimate_Mod_Compatibility_3.0.0.zip) · [Release notes](https://github.com/tKwNw/Rogue-Duelist-Ultimate-Mod-Compatibility/releases/tag/v3.0.0) · [VirusTotal hash lookup](https://www.virustotal.com/gui/file/a9e1ecc09cf3f17e7194edc961b8537651cac22d782fdc6f7e9f45c39f5a7499/detection) · [Changelog](#changelog)

Tested with Rogue Duelist 0.2.65. The conflict review window is in English.

> [!WARNING]
> All-in-One includes Universal CPU Overhaul and enables it by default. Leave the standalone CPU mod disabled when using All-in-One.

**Updating from 2.2.6?** Update the existing helper, renew code trust if prompted, and restart in modded mode. Allow setup to finish and restart again if requested. Leave automatic priorities in place unless you want a particular version.

<details>
<summary>SHA-256 for Ultimate_Mod_Compatibility_3.0.0.zip</summary>

`a9e1ecc09cf3f17e7194edc961b8537651cac22d782fdc6f7e9f45c39f5a7499`

</details>

## Which mod should I use?

| Mod | When to use it |
| --- | --- |
| [All-in-One](https://github.com/tKwNw/Rogue-Duelist-All-In-One) | Add eras, campaign content, relics, shop settings and optional CPU improvements. |
| [Universal CPU Overhaul](https://github.com/tKwNw/Rogue-Duelist-CPU-Overhaul) | Improve opponent decisions when playing without All-in-One. |
| [Ultimate Mod Compatibility](https://github.com/tKwNw/Rogue-Duelist-Ultimate-Mod-Compatibility) | Review conflicts, choose priorities and manage mod load order. |

## How it works

1. Enable the helper alongside the original mods. Start modded and restart if prompted. The helper loads after All-in-One automatically.
2. Open **Mods → Mod conflicts** or press **F8** on the title screen. The count includes overlaps that Auto can already handle. Check **Needs attention** for problems that need manual review.
3. Use **Compare versions** to inspect differences. Choose a priority or leave it on Auto. To apply a preference to many items, filter by mod and choose **Prefer filtered mod**. Select **Save priorities** and restart in modded mode.
4. In the helper's settings, turn on **Keep recommended load order** to sort supported mods on startup. Enable **Review only** to preview without applying changes. Turn it off and restart to apply your choices.

Some mods use an **[Auto]** copy. Leave its original disabled. For supported scripted mods, the helper keeps the original ID and saves the original files locally before applying changes. Update the original mod when a new version is available. A code priority changes the load order of the whole mod. It cannot safely combine arbitrary scripts or supply missing dependencies.

**Before removing the helper**, enable **Restore original configuration** and restart in modded mode. Wait for confirmation, then disable the helper before turning off restoration.

## Install from GitHub

1. Back up your saves between runs.
2. Open **Mods** and paste the repository address below.
3. Choose **Install from link**. Review the mod details and choose **Trust and install** if you trust the code.
4. Enable the mod and restart the game. Choose **Start modded** again.

```text
https://github.com/tKwNw/Rogue-Duelist-Ultimate-Mod-Compatibility
```

For manual installation, download the mod ZIP attached to a release and open it through **Mods → Install a mod…**. Leave it zipped. GitHub's source code archives do not contain the mod.

## Updates

If you installed an older ZIP without GitHub updates, install the current release once using the steps above. In **Mods**, turn on **Update automatically** to opt in. The game may ask you to trust changed code again. Restart after updating.

For Tag Duels, both players should use the same game version, mod versions, load order, priorities and options. Live Tag Duel compatibility has not been verified for this release.

## Changelog

#### 3.0.0 · 2026-12-21

- Universal Card Compatibility is now **Ultimate Mod Compatibility**. Existing installations use the same mod ID and update link.
- Open **Mods → Mod conflicts** to search by mod, compare versions and save priorities for individual items or filtered groups. The window follows the game's UI scale.
- Verified exact duplicates are handled automatically in a separate tab. Supported conflicts include cards, card effects, relics, characters, booster packs and individual edits.
- Supported scripted mods can keep their original IDs while the helper manages overlapping content. The helper also handles the missing “This Life Is Mine” picture in Dark Side of Dimensions 1.0.11.
- **Review only** previews changes. **Keep recommended load order** optionally sorts known mods while respecting dependencies and saved priorities. Missing requirements and circular dependencies are reported for review.

#### 2.2.6 · 2026-12-21

- Fixed invalid zone queries when choosing Xyz Materials to detach.
- Added a fallback for unsupported Chain queries that could interrupt effect resolution, including Galaxy-Eyes Photon Dragon.

Use this helper when combining supported mods that add overlapping cards. Restart in modded mode after updating and allow managed copies to refresh.

#### 2.2.5 · 2026-12-20

- Fixed a Tag Duel mismatch that could occur when two original mods used different JSON formatting but produced identical [Auto] copies.
- The helper refreshes existing copies on startup and keeps their settings when only the source formatting changes.

Both players should install 2.2.5, restart in modded mode and let the helper finish refreshing the copies. Tag Duels still require matching mods, load order and gameplay settings.

#### 2.2.4 · 2026-12-18

- Compatibility now loads after All-in-One and waits for restart when module changes are pending.
- Fixed a false “Mod list changed” error when All-in-One saved verified duplicate-card exclusions during startup. The helper still stops on unexpected changes.
- This helps players reach the same configuration for Tag Duels after changing modules. Both players still need matching mods and gameplay settings.

#### 2.2.3 · 2026-12-17

- Install from the GitHub repository link once. You can then turn on automatic updates in Mods.

#### 2.2.2 · 2026-12-16

- Restore verified collection card data during automatic setup and explicit restoration. Restart before joining Tag rooms.

#### 2.2.1 · 2026-12-15

- Automatically verify and reverse older built-in duplicate suppression in supported collection profiles.
- Preserve base-game exclusions and selected eras. Stop if backups or installed files fail validation.

#### 2.2.0 · 2026-12-15

- Creates separate compatibility copies without rewriting original package files.
- Other mods can override individual fields, images and trusted Lua scripts on shared collection cards.
- Use Restore original configuration before disabling or removing the helper.
