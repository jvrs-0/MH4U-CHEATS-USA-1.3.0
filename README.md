# MH4U Cheats (USA v1.3.0)

[Bahasa Indonesia](README.id.md)

A single cheat file for **Monster Hunter 4 Ultimate (USA, v1.3.0, title ID `0004000000126300`)**, in the Gateway /
Azahar-Citra text format. It is made to be imported into the
[4u-native](https://github.com/khorne-hub/4u-native) port (Android and PC), and it should also work in Azahar/Citra.

**File:** [`mh4u_cheats_v1.3.0.txt`](mh4u_cheats_v1.3.0.txt) (13 cheats, about 3,200 code lines)

> **Single-player only.** Do not use these cheats in online rooms or with other hunters. **Back up your save first.**
> Codes are provided as is, with no warranty.

## Cheats

**Status:** *tested* = confirmed working in the game. *matches source* = checked against the port's source, not confirmed
in the game. *experimental* = may misbehave. *untested* = not tried yet.

| Cheat | What it does | Status |
|---|---|---|
| Monster HP 1 | Every monster in the quest gets 1 HP: one hit kills it, and the quest clears as usual. | tested |
| Monster HP 0 | Monsters die without being hit. It does not finish delivery quests (for example Paw Pass) and was not tried in hunting quests. Use HP 1 if the game misbehaves. Do not enable both. | experimental |
| Infinite Health | Keeps the hunter's HP full (through `sPlayer`, hunter 1). The HP and stamina bars on screen also get longer. | tested |
| Infinite Stamina | Stamina does not go down. Same chain as Infinite Health. | tested |
| Instant quest complete (SELECT+R) | While in a quest, press SELECT+R to set the quest status to complete; rewards come out normally and the countdown back to the village starts. On a gamepad it has a short delay, because the port holds SELECT for about 60 ms to detect its START+SELECT combo: use the next one instead. | tested |
| Instant quest complete (hold L + D-pad Down) | Same, for gamepads, with no delay. | experimental |
| No 20-second wait after a quest | The wait before returning to the village becomes about 1 second. Do not use it if you still want to carve. | experimental, untested |
| Unlimited gathering | Herb, mining, bug and bone points never run out. | matches source |
| Unlimited carving | Carve points on corpses and tails never run out. | matches source |
| Item pouch never runs out (x99) | Every item in the pouch with a count above 0 is held at 99 during the quest. The count is saved after the quest. You can change `00000063` to another value. | matches source |
| Quest rewards x99 | Every reward item on the rewards screen becomes 99. If the item box is full, the rest stays in the list. | matches source |
| Full purple sharpness, all weapons | Changes the game's sharpness table so every colour becomes purple up to the weapon's limit. Enable it in the village, then re-equip and enter a quest. Turn it off and restart the game to go back to normal. | matches source, experimental, untested |
| Monsters always on the map | Every monster shows on the map from the start of the quest. The port also has this built in (**Hunting aids**), so use one or the other. | |

The notes inside each cheat in the file describe it in more detail (in Indonesian).

## How these were made

The port's developer already mapped part of the game's memory in the port's source. The addresses and pointer chains
here were taken from that source (for example, a monster's HP: `sEnemy`, then the monster's slot, then `+0xE28`, then
HP at `+0x3E8`), not from scanning the game's memory. Each cheat only acts while a quest is running, and the ones that
write a value first check that the value in memory looks sane, so a wrong address does nothing instead of damaging
data. The Infinite Health / Stamina codes come from older v1.1 codes, converted to a pointer chain that works on 1.3.0.

## Not included yet

Cheats that change the game's own code (attack x10, defense and the like) and zenny / item box cheats: their addresses
still have to be converted first.

## How to use

**4u-native (Android / PC):** open **Mods & Cheats**, then **Cheats**, then **Add cheats**, pick
`mh4u_cheats_v1.3.0.txt`, and turn on the cheats you want. A cheat that patches the game's own code does not take effect
directly in the port; see the port's README (**Make a code mod**).

**Azahar / Citra:** rename the file to `0004000000126300.txt`, put it in the emulator's `cheats` folder for the game, and
enable the cheats from the emulator's cheat menu.

If a cheat does nothing, check that you are on the **USA v1.3.0** version of the game: the addresses are for that
version only.

## Credits

- **FORT42**: the original Infinite Health / Infinite Stamina codes (v1.1), adapted here.
- **[4u-native](https://github.com/khorne-hub/4u-native) by khorne-hub** (GPL-3.0): most of the other cheats were worked
  out by reading the port's source from its GitHub repository (`gather.cpp`, `hooks.cpp`, `weapon_tree.cpp`,
  `hunt_aids.cpp`) to find the game's memory layout and addresses, then written out as Gateway codes. The research is
  theirs; this repository only packages it in the cheat format.
- Collected and adapted by [@your-github-username](https://github.com/your-github-username).

If you wrote a code used here and want it credited differently, or removed, please open an issue.

## Disclaimer

This project is not affiliated with, endorsed by or sponsored by Capcom or Nintendo. Monster Hunter is a trademark of
Capcom Co., Ltd.; Nintendo 3DS is a trademark of Nintendo. This repository contains no game files, ROMs, saves or keys,
and none should ever be added. You need your own copy of the game.

## License

Released under the **GNU General Public License v3.0 or later** (see [LICENSE](LICENSE)), like the port whose source the
cheats were derived from (4u-native, GPL-3.0). The third-party codes keep the rights of their authors.
