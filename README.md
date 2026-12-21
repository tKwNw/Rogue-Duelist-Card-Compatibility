# Universal Card Compatibility

> [!WARNING]
> **All-in-One includes Universal CPU Overhaul and enables it by default. Do not load both mods together.** If you use All-in-One, disable the standalone CPU mod in Mods and restart the game.

Compatibility helper for Yu-Gi-Oh! Rogue Duelist. Use it when combining supported card mods that overlap. Use **Restore original configuration** before removing it.

[Download v2.2.6](https://github.com/tKwNw/Rogue-Duelist-Card-Compatibility/releases/download/v2.2.6/Universal_Card_Compatibility_Automatic_2.2.6.zip) · [Release notes](https://github.com/tKwNw/Rogue-Duelist-Card-Compatibility/releases/tag/v2.2.6) · [VirusTotal hash lookup](https://www.virustotal.com/gui/file/299ad85a340a106897260e16ce8c55de1e315d03d90083f5355497d2a942eaca/detection) · [Changelog](#changelog)

Tested with Rogue Duelist 0.2.65.

<details>
<summary>SHA-256 for Universal_Card_Compatibility_Automatic_2.2.6.zip</summary>

`299ad85a340a106897260e16ce8c55de1e315d03d90083f5355497d2a942eaca`

</details>

## Which mod should I use?

| Mod | When to use it |
| --- | --- |
| [All-in-One](https://github.com/tKwNw/Rogue-Duelist-All-In-One) | Add eras, campaign content, relics, shop settings and optional CPU improvements. |
| [Universal CPU Overhaul](https://github.com/tKwNw/Rogue-Duelist-CPU-Overhaul) | Improve opponent decisions when playing without All-in-One. |
| [Automatic Card Compatibility](https://github.com/tKwNw/Rogue-Duelist-Card-Compatibility) | Resolve overlapping cards when running multiple supported mods. |

## How it works

Use this helper when combining supported card mods that overlap. It checks for duplicate card data, restores verified built-in exclusions and creates separate managed **[Auto]** copies. The original third-party packages stay intact.

1. Enable the helper and restart in modded mode. When All-in-One is enabled, the game loads Compatibility 2.2.6 after it automatically, even if the Mods list shows a different order.
2. Let setup finish before playing. Restart in modded mode after changing All-in-One modules. For updates, update the original package and restart.
3. Before removing the helper, turn on **Restore original configuration** and restart in modded mode. This removes verified managed copies and re-enables their sources. Keep the setting on until you disable the helper.

Skip this helper if you only need the All-in-One collection.

## Install from GitHub

1. Back up your saves between runs.
2. Open **Mods** and paste the repository address below.
3. Choose **Install from link**. Review the mod details and choose **Trust and install** if you trust the code.
4. Enable the mod and restart the game. Choose **Start modded** again.

```text
https://github.com/tKwNw/Rogue-Duelist-Card-Compatibility
```

For manual installation, download the mod ZIP attached to a release and open it through **Mods → Install a mod…**. Leave it zipped. GitHub's source code archives do not contain the mod.

## Updates

If you installed an older ZIP without GitHub updates, install the current release once using the steps above. In **Mods**, turn on **Update automatically** to opt in. The game may ask you to trust changed code again. Restart after updating.

For Tag Duels, both players should use the same game version, mod versions, load order and options.

## Changelog

Release history from the bundled mod manifests, newest first within each mod.

### Automatic Card Compatibility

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
