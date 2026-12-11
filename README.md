[Russian](README.ru.md)

# Equipment Plugin for The Lord of the Rings Online

Equipment Plugin helps you choose equipment and essences for your selected stats, compare a proposed build with your confirmed worn gear, and save several builds for your character.

**You can use the plugin on characters below level 160, but the accuracy of its data and build results at those levels is not guaranteed. Testing and support focus on level 160.**

**[Download Equipment Plugin 0.2.80](https://github.com/AlerodNN/Equipment_Plugin_Downloads/releases)**

**Updated for Update 50.4: The Wolves of Mordor.** If you already have a confirmed initial setup or saved builds, click **Change Initial** after upgrading/reforging your Legendary Items to update character stats and saved-build comparisons.

All nine Storvâgûn bracers are included for level 160. T1 is estimated at Item Level 567. T2 uses 569 with one Basic Essence slot. Use **Edit Equipped Gear** on an armour or jewellery slot to correct a single worn item and its essences. Known active scrolls now show their bonuses and require one confirmation.

## Features

Known quest rewards include acquisition **Info**. One-time reward choices are respected. Class-item upgrades preserve verified special bonuses; Mariner drums require Drum Use, which a Minstrel can teach. Survival Instinct sockets may remain empty for your own choice.


- Equipment, compatible essence and virtue selection with class, level, selected stats and restrictions taken into account.
- Equipped versus planned totals, with gains and losses for individual stats.
- Minimum and Maximum targets, Importance weights, mandatory-bound locks and equipment-slot locks.
- Armour and jewellery set requirements, exact piece counts, a common maximum Item Level and individual Part Levels caps.
- Effects selection for supported buffs, food, scrolls and other bonuses, with available choices adapted to character level.
- Manual item and essence replacement, detailed comparison tooltips and exclusion of unavailable item levels.
- Up to five independent character profiles and ten saved builds per profile.
- Generation History comparing original equipment with the current proposal, including manual edits.
- Resizable windows and settings retained between sessions.

The plugin proposes a build; you obtain and equip items in the game yourself. The interface uses English labels. Detailed Russian and English manuals are included.

## Installation

1. Download **EquipmentPlugin-0.2.80.zip** using the link above or the **Assets** section of the latest version. Choose the archive named after the plugin.
2. Find `The Lord of the Rings Online` in your **Documents** folder. Create its `Plugins` folder if necessary.
3. Extract the archive's `EquipmentPlugin` folder into `Plugins`.
4. Check this path: `Documents\The Lord of the Rings Online\Plugins\EquipmentPlugin\EquipmentPlugin.plugin`. Avoid an extra nested `EquipmentPlugin` folder.
5. Load **Equipment Plugin** through LOTRO's plugin manager, then click its icon to open it and begin setup.

If Documents has been moved to OneDrive or another location, use the Documents folder where LOTRO actually stores its settings. No additional plugins or libraries need to be installed.

## First-time setup

1. **Equip your starting gear**, including the legendary items you intend to use. Wait for an expiring temporary effect to end before confirming the starting data.
2. **Complete initial confirmation.** Confirm Glory Rank, actual virtue ranks and the active set. Confirm zero ranks too; rank-zero virtues cannot be active.
3. **Read each item's in-game tooltip.** Item Level describes the item; Minimum Level is its required character level. Confirm supported item levels, base variants and installed essences. Choose the empty option for an empty socket on worn gear. If an active food or scroll needs confirmation, select the one actually used.
4. **Name the profile** and check the starting stats. Use `+` for a separate specialisation or starting build.
5. Open **Generation Settings**, check your important stats and set targets, weights and any required sets, virtues or exclusions.
6. Open **Effects** and select supported bonuses you want included in the calculation.
7. Press **Generate** and inspect **Equipped**, **Planned**, **Change**, **Generation History** and the explanation beneath the main window.
8. Press **Save** for a build you want to keep. You can try other settings and return to saved builds later.

## Main settings

| Setting | Purpose |
| --- | --- |
| Checked stat | Includes that stat in the common objective. Unchecked stats may change with an item but have no independent priority. |
| Minimum | Desired floor. Closing its lock makes it mandatory. |
| Maximum | Useful-growth target. Closing its lock enforces an upper bound, with narrow item/essence level-upgrade exceptions explained in the manuals. Without an entered Maximum, the appropriate game references apply; uncapped stats have no automatic ceiling. |
| Importance | A checked stat's contribution to the overall score. Higher weight does not promise that every stat increases together. |
| Equipment-slot lock | Keeps that slot's item and essences during generation. |
| Armor Sets / Jewellery Sets | Require the selected set and piece count. Its Item Level is a common maximum; Part Levels adds a maximum per member. Eligible unblocked levels below both caps remain available. |
| Generation Blacklist | Exclude checked items and levels from subsequent searches. |

Right-click any slot for **Blacklist Item Levels**, **Blacklist Gear** or **Blacklist Essence**. Essence groups show family names, Item Levels and Minimum Levels, with separate Essences, Necklace and Cloak tabs. Individual and group buttons add exclusions; added entries disappear from these lists. Restore them in **Generation Settings → Generation Blacklist** to make them available again. Set exclusions are allowed while enough distinct compatible parts remain to meet the required count; further conflicting exclusions are blocked with an explanation. PvP Necklace Essence of War is excluded from automatic selection.

Start with the stats that really matter to your build. If no suitable improvement is found, review mandatory bounds, slot locks, set requirements and exclusions. The current proposal remains; the nearest checked values in the explanation are not applied automatically. The search does not guarantee that every possible combination has been checked.

After a failed search, one last closest recipe is remembered only during this plugin session in the same profile. On the next Generate it is recalculated and checked against current rules, so relaxing a target can recover the previously reported combination. It is never applied automatically after failure; changes to availability or other constraints can make it invalid. The manuals explain Preparing, Main Gear, Refining and Additional Gear phases.

At level 160, **Choose food** lists food names, Item Levels and modeled bonuses, including older meals. Splendid Mûrai Feast is the default. Choose the updated Vibrant Khemozêl Banquet manually if you want to use it. The plugin prompts once when it can link an active meal’s stat buff and Resistance buff. Your explicit choice remains selected until you change it.

Selected **Effects** participate in final totals, targets and limits. An effect actually active on your character and an effect selected for the proposed calculation can require separate confirmation; follow the plugin's prompts.

## Manual edits, virtues and saved builds

- **Left-click an item** for a manual replacement; **right-click** for item and essence actions. Manual item/essence edits update only the selected saved build.
- **Generation History** shows the net difference from confirmed original equipment. Manual edits add to it; returning an original item removes its difference.
- In **Generation Settings → Virtues**, choose **Initial** for the original set or **Generation** for the proposal. Five icons appear above the two mode buttons. Initial keeps actual earned ranks; Generation can simulate different ranks for that proposal or saved build without changing Initial.
- **Initial Update** on the left confirms the common original set for saved builds in this profile, keeping the selected saved proposal open and recalculating its comparison.
- **Update Generation** on the right confirms only this proposal's virtues. With no proposal, select up to five virtues in the empty Generation set and confirm to create a manual proposal.
- Confirm changed ranks with OK, then confirm the edited ranks/set with the matching mode button. Close and mode switching stay blocked until confirmation or reverting the checkmarks.
- Virtue locks work in **both modes**. Locked virtues must stay in the next generated result; locking alone does not change the current saved proposal. **All ranks: 104** is Generation-only simulation; **Restore actual ranks** returns earned ranks.
- **Generate** can run directly from a saved build. An applied new result shows **Saved Builds** and leaves the saved copy available. **Save** creates a new copy, numbered1–10 by current list position; deleting a copy compacts automatic numbers.
- Targets, weights, sets, maximum essence level and the blacklist affect future searches; saved gear stays intact.
- The lower **Restore Initial** button restores original gear, virtues and Initial checkmarks while keeping settings and saved copies. The dropdown lists saved builds only.
- **Change Initial** works from saved builds: confirm changed worn gear to recalculate differences while retaining the proposed recipe. Original virtue/rank and character-level changes are reflected in comparisons. A same-name item upgraded to another Item Level must be corrected manually with **Edit equipped Item Level**, without relying on Change Initial; confirm its installed essences separately if it has sockets. Completing those equipped-item edits updates the original totals and comparison automatically. For legendary-item/tracery changes that only alter total stats, use Change Initial.

From level 45, designated legendary slots are excluded from selection even if an ordinary item is temporarily worn there. Equip Main Hand before Generate and use Change Initial when needed. See the manuals for class-specific weapon and item rules.

## Complete Russian and English manuals

Every download includes:

- **English:** `EquipmentPlugin/ReadmeEN.html`.
- **Russian:** `EquipmentPlugin/ReadmeRU.html`.

Open either file in a web browser after extracting the archive. No internet connection is required. The manuals cover a first-build walkthrough, bounds, caps and weights, essences and weapons, Effects, virtues, profiles, saved builds and updating the equipped baseline. They describe the version included in that archive.

## Updating and getting help

Unload the plugin or close the game before replacing files. Extract the new version's `EquipmentPlugin` folder into the same `Plugins` directory, replace existing files and load the plugin again. **Keep `PluginData`**, which contains saved settings. The manuals also explain reloading and recovery from loading problems.

When asking for help, include the plugin version, character class and level, expected result and reproduction steps. Check screenshots and diagnostics for personal information before posting them. An item's **Unknown** source means its acquisition method is unconfirmed; it does not guarantee current server availability.


If Change Initial offers **Confirmed All Gear**, confirm the actually worn Item Levels, installed essences and active virtues it asks about. Use **Confirmed Gear** only when those values did not change, for example after changing legendary traceries or buffs. Saved proposed items remain intact; comparisons use the newly confirmed original.

## Current version

**0.2.80** · [Downloads and release notes](https://github.com/AlerodNN/Equipment_Plugin_Downloads/releases)

Archive SHA-256:

```text
9149071ee649fef302e7d7285c63f03f50eefcf9122feac9567a08d201f991d2
```


## Discord community

[Join Equipment Plugin on Discord](https://discord.gg/dwEYvA3FWp) for an introduction, downloads and release notes, FAQ, complete English/Russian manuals and discussions. The same address is available in Generation Settings → Info.

## LOTROInterface

[Equipment Plugin on LOTROInterface](https://www.lotrointerface.com/downloads/fileinfo.php?id=1332). The plugin page includes screenshots, a description and the player download. New uploads may await site moderation; GitHub provides the latest player build while approval is pending.

**Reviewing changed equipment:** **Confirmed Gear** keeps the previous confirmations listed in the warning; **Confirmed All Gear** rechecks those entries too. Both choices still request confirmation for new or unconfirmed items. Completing Change Initial preserves your Saved Builds and updates their comparison with the new original.


Generation Blacklist has separate **Gear** and **Essences** tabs. Groups are ordered by their highest excluded Item Level; expand a group to restore one entry or use Remove All. Up to ten compact rows fit before scrolling. Hover only a Gear icon for its item-stat tooltip. Maximum Essence Item Level has its own block.

A completed **Change Initial** clears optional Effects in this profile. Select the food, scrolls and buffs you want calculated again; active bonuses are still normalized once. **Change Initial** is the middle-left button; **Restore Initial** is below it. When the profile matches the worn equipment, **Initial Update** reads actual character totals without adding an already present virtue gain again. For a known equipped item, clicking a level in **Edit equipped Item Level** applies it immediately and keeps compatible confirmed sockets. If the installed essences changed, confirm them separately. The final equipped-essence confirmation captures and saves original totals automatically.

**Owned Items** lists observed gear from worn equipment, bags and server storage. In **All Items**, combine source, category and item-type filters. Choices persist across tabs and reloads. An exclusion affects new searches. The item remains visible in Owned Items.
