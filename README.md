# Ultimate Mod Compatibility

Compare overlapping mods for Yu-Gi-Oh! Rogue Duelist, choose which version to use and let the helper handle exact duplicates.

[Download v3.1.4](https://github.com/tKwNw/Rogue-Duelist-Ultimate-Mod-Compatibility/releases/download/v3.1.4/Ultimate_Mod_Compatibility_3.1.4.zip) · [Release notes](https://github.com/tKwNw/Rogue-Duelist-Ultimate-Mod-Compatibility/releases/tag/v3.1.4) · [VirusTotal hash lookup](https://www.virustotal.com/gui/file/1c3914d840ecfaa9d335ce437de2d0ff2c3db3274262804bb5ed5ae5ca20b66e/detection) · [Changelog](#changelog)

The conflict review window, health checks, guide and Tag Duel prompts are in English.

> [!WARNING]
> All-in-One includes Universal CPU Overhaul and enables it by default. Leave the standalone CPU mod disabled when using All-in-One.

**Both players should update to 3.1.4.** Install over the existing helper, renew code trust when prompted and restart in modded mode. Back up your saves between runs.

## If startup keeps returning you to vanilla

1. Select **Continue**. Leave **Remove all mods** alone.
2. Update UMC and trust its code. Enable only Rogue Duelist – Complete Collection and UMC. Disable the other mods and their **[Auto]** copies.
3. Restart in modded mode once. Let UMC finish cleanup.
4. Enable the original expansion mods. Restart in modded mode and follow any restart prompts. UMC regenerates the copies it needs automatically.

Before uninstalling UMC, use **Restore original configuration** and let it finish.

<details>
<summary>SHA-256 for Ultimate_Mod_Compatibility_3.1.4.zip</summary>

`1c3914d840ecfaa9d335ce437de2d0ff2c3db3274262804bb5ed5ae5ca20b66e`

</details>

## Which mod should I use?

| Mod | When to use it |
| --- | --- |
| [All-in-One](https://github.com/tKwNw/Rogue-Duelist-All-In-One) | Add eras, campaign content, relics, shop settings and optional CPU improvements. |
| [Universal CPU Overhaul](https://github.com/tKwNw/Rogue-Duelist-CPU-Overhaul) | Improve opponent decisions when playing without All-in-One. |
| [Ultimate Mod Compatibility](https://github.com/tKwNw/Rogue-Duelist-Ultimate-Mod-Compatibility) | Review conflicts, choose priorities and manage mod load order. |

## How it works

1. Enable the helper alongside the original mods. Start modded and restart if prompted. The helper loads after All-in-One automatically.
2. Open **Mods → Mod conflicts** or press **F8** on the title screen. The Mod Manager shows the number needing attention. The **Conflicts** tab also includes automatic merges and your saved choices.
3. Use **Compare versions** to inspect differences. Choose a priority or leave it on Auto. To apply a preference to many items, filter by mod and choose **Prefer filtered mod**. Select **Save priorities** and restart in modded mode.
4. In the helper's settings, turn on **Keep recommended load order** to sort supported mods on startup. Enable **Review only** to preview without applying changes. Turn it off and restart to apply your choices.

Some mods use an **[Auto]** copy. Leave its original disabled. For supported scripted mods, the helper keeps the original ID and saves the original files locally before applying changes. Update the original mod when a new version is available. A code priority changes the load order of the whole mod. It cannot safely combine arbitrary scripts or supply missing dependencies.

**Before removing the helper**, enable **Restore original configuration** and restart in modded mode. Wait for confirmation, then disable the helper before turning off restoration.

## Check and repair

Start at the title screen and open **F8 → Health**. Check the blockers before changing priorities. If you need help, open **F8 → Help**.

- Turn off **Review only** and **Restore original configuration** before repairing. Restart modded after changing either option. Resolve any guest backup first.
- **Repair all** keeps saved priorities. Review any required originals it offers to enable. If UMC cannot verify a backup, reinstall the affected original ZIP and restart modded. Leave managed copies alone.
- **Reset and rebuild** clears F8 priorities and rebuilds in recommended order. Back up saves separately. Neither action downloads missing mods or grants code trust.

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

## Tag Duels

Use the same game version and original mod ZIPs. Compare **Loaded setup** codes in **F8 → Health**. The host can send an **Export setup** JSON file to the guest, who can preview it with **Compare host setup**. A setup file contains mod identifiers, names, versions, hashes, order, options and priorities. A diagnostic report contains additional details such as loader errors and the last comparison. Review either file before sharing.

After a rejected connection, UMC can exchange relative mod file paths, hashes and the All-in-One module selection to identify differences. File contents stay local. When you join a room, the helper exchanges mod IDs, names, versions, file hashes, active options, load order and applicable conflict choices with your partner to explain mismatches.

1. **Guest** — Review the proposed changes and select **Match host** or **Cancel**. Install missing mods and resolve version differences separately. Matching leaves installed files, code trust and saves under your control.
2. **Host** — Keep the room open while your partner restarts. Several automatic restarts may be needed to rebuild compatibility copies.
3. **Guest** — After leaving, select **Restore settings** to return to the original setup, **Later** to keep the backup or **Keep host settings** to delete it after confirmation. Deleting the backup is permanent. Your next match will back up the settings you then have.

If the game closes unexpectedly, the reminder returns the next time the helper runs. You can also restore from **F8 → Tag Duel**. The backup covers mod options, load order and F8 priorities. Keep a separate backup of your saves.

For Rogue Duelist 0.2.67. Live online play between two PCs remains unverified.

## Changelog

#### 3.1.4 · 2026-12-25

- UMC now verifies the current Complete Collection files and clears outdated card text records after module changes. This prevents unnecessary reinstall prompts and lets dependent mods load again.

#### 3.1.3 · 2026-12-24

untested, might be scuffed

Fixes a startup error that prevented Ultimate Mod Compatibility from loading on Android in Rogue Duelist 0.2.67.

#### 3.1.2 · 2026-12-24

untested, might be scuffed

Restores startup, conflict checks and Tag Duel settings matching on desktop and itch.io in Rogue Duelist 0.2.67. Guests can back up their settings, match the host, rejoin and restore their settings after leaving.

#### 3.1.1 · 2026-12-23

- UMC dialogs stay inside the game window when you resize it or change the UI scale. The Help guide keeps Close visible while you scroll. UMC leaves the game’s scale setting unchanged.
- On small screens, scroll the entire Conflicts or Exact duplicates panel to move the filters out of the way and see more entries.

#### 3.1.0 · 2026-12-23

- Open **F8 → Health** to check installed files, load order, dependencies and Tag Duel readiness. **F8 → Help** opens the repair guide even if the check fails.
- UMC can rebuild damaged managed copies and recover missing collection backup records when it can verify the original data. If verification fails, the scan can still show conflicts for other mods. **Repair all** preserves priorities. **Reset and rebuild** clears them and applies recommended order.
- Filter automatic merges, your own choices and items needing attention separately. The scan also flags missing signature card names and missing or repeated character keys.
- Compare loaded setup codes or use **Export setup** and **Compare host setup** before joining. Guests can preview settings and rebuild compatible copies from matching local originals. Recommended order now sorts other mods by ID after known mods, subject to dependencies and priorities.
- Restore settings from a successful Tag Duel connection when available. Restart safeguards limit repeated attempts. For troubleshooting, use **Export report** and review the JSON before sharing it.

#### 3.0.5 · 2026-12-23

- Tag Duel reports show each affected mod’s saved position and actual load position on both devices. They flag matching saved orders that load differently and can identify local dependencies that moved a mod.
- If one mod’s file list cannot be verified, the report identifies the affected side and keeps the other results. UMC can retry from the installed copy when its files match the loaded hash. Extra whitespace in the All-in-One module selection no longer breaks the comparison.
- Guests can see why **Match host** is unavailable. If saved orders match but loaded orders differ, UMC can offer the host’s actual order when local dependencies allow it. During automatic rejoin, the accepted order takes priority over **Keep recommended load order**. Required dependencies still apply.
- If joining still fails, open **F8 → Tag Duel** on both devices before restarting and capture both reports. Matching settings cannot replace different mod files.

#### 3.0.4 · 2026-12-23

- When Tag Duel rejects a connection, both players can see the paths of changed files and which files only one player loaded. Open **F8 → Tag Duel** to revisit the last file report in the same session.
- The report identifies differing All-in-One module switches, compatibility records and matching backups when available. For selected JSON files it checks whether the parsed data matches. If the cause is unknown, the report says so.
- After a mismatch, UMC exchanges mod-relative file paths, hashes and the All-in-One module selection for affected shared mods. File contents stay on each device. The game still blocks mismatched connections.

#### 3.0.3 · 2026-12-22

- Deleting an [Auto] copy now leaves it off while its original is disabled. Enable the original again when you want UMC to recreate the copy.
- When switching back to the same unchanged original, UMC keeps the copy’s options, load position and save choice. Restoring the configuration leaves disabled mods off.
- Before matching another Tag Duel host, UMC checks that your first backup still fits your enabled mods and versions. If they differ, return to the backed-up mod set before matching again.
- Repeat starts skip redundant work when the verified collection and prepared card text are unchanged.

#### 3.0.2 · 2026-12-22

- UMC prepares compatible card descriptions and text strings during setup so the next startup spends less time applying individual edits. Other edits still use the game’s normal card loader. F8 priorities still apply.
- The original collection is backed up in local mod storage. UMC restores it when you undo the compatibility changes or disable the collection and run UMC again. No game files need to be changed.

#### 3.0.1 · 2026-12-22

- Tag Duels now identify differences in loaded mods, versions, files, options, load order and F8 priorities. Open **F8 → Tag Duel** to inspect your setup.
- Guests can preview and apply the host’s settings, order and supported priorities. The helper backs up the guest’s setup, notifies the host, restarts the game and tries to rejoin the same room.
- If rejoining fails, retry, join another room or restore your settings. Matching another host preserves the first backup.
- After leaving or on the next modded launch, restore your original setup, decide later or keep the current settings and delete the backup. Restoration restarts the game automatically.
- Automatic copies now choose the same artwork when a ZIP contains multiple images for one card, regardless of file order.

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
