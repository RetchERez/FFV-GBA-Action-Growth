# Final Fantasy V Advance: Action Growth

By RetchERezzed. Inspired by demgelphoenix.

[Download v1.7](https://github.com/RetchERez/FFV-GBA-Action-Growth/raw/refs/heads/main/FFV_GBA_Action_Growth_v17.zip)

The ZIP contains `FFV_GBA_Action_Growth_v17.ips` and `README.txt`. No ROM or save is included. Apply the IPS to a clean Final Fantasy V Advance USA ROM (CRC32 `7A24AB0C`), not an already patched game.

Action Growth replaces traditional character EXP leveling with permanent growth from actions in battle while keeping FFV's Job system. A Combat Rank stands in for the level.

## Version 1.7

- The chance of a stat growing now falls as that stat's earned growth rises: full chance for the first 8 points, half from 8 points, a quarter from 16 and an eighth from 32
- This applies to each of the eight stats on its own, for growth from acting and from being hit
- Reason: with own-action growth working again in 1.6, Combat Rank ran well ahead of the level an unpatched game reaches from the same fights
- Growth already earned is kept; the save format is unchanged; 51 bytes changed from 1.6

| Battles near Tule | Unpatched level | 1.6 Ranks | 1.7 Ranks |
|---|---|---|---|
| 50 | 7 | 5, 9, 5, 9 | 5, 7, 5, 8 |
| 100 | 8 | 7, 13, 7, 16 | 8, 9, 8, 11 |
| 150 | 9 | 10, 19, 13, 21 | 10, 13, 10, 16 |

| Battles in the Wind Shrine | Unpatched level | 1.6 Ranks | 1.7 Ranks |
|---|---|---|---|
| 50 | 8 | 7, 4, 4, 4 | 7, 6, 3, 4 |
| 100 | 9 | 13, 4, 5, 7 | 10, 8, 4, 7 |
| 150 | 10 | 21, 4, 5, 13 | 11, 9, 4, 10 |

Party order in both tables: Knight, White Mage, Monk, Thief, all using Attack. The Wind Shrine runs were made after 1.7 was released, so they are not in the README inside the ZIP.

A character who rarely gets a turn barely grows: in the Wind Shrine run the Monk stayed at Rank 4 because the others ended most fights first.

## Version 1.6

- Growth from a character's own actions works again; since 1.1 each kind of own-action roll (Strength, Agility, Magic, Attack) happened once per character and then never again
- Growth messages no longer take the place of eleven boss lines in the Ifrit, Byblos, Golem and Magissa fights and the undead Siren line
- Status and Equip screens no longer count earned Defense, Evasion and Magic Defense twice after a battle, and now include earned Attack growth

## Tested

Everything was run by script in a headless emulator (mGBA 0.10.5), not played by hand.

- The pace tables above: 150 random battles near Tule and 150 on floor 4 of the Wind Shrine, each with the same inputs on the unpatched game, 1.6 and 1.7, then 150 more near Tule on 1.7 (Ranks 12, 17, 15, 19 after 300)
- HP and MP were refilled by a memory write between battles in the pace runs so the party could not wear down
- The new chances read out of the running game for every roll in five battles
- Magic growth from casting with real spell inputs: every cast rolls on 1.6 and 1.7, only the first did on 1.5
- 24 more random battles on 1.7 with 48 job changes between them; Rank never went down
- Stress run on a test-only build in which every growth roll succeeds: 20 battles, Ranks up to 21, nothing out of line and no hang
- Wing Raptor, the crystal scene and the first job unlock with real inputs, then 84 job changes with no change to Rank or earned growth
- Saves made on 1.4, 1.5 and 1.6 load on 1.7; a 1.7 save reloads identically

## Not tested

- Nothing was played by hand or on real hardware
- Nothing past the Wind Shrine and the Tule area was run from a real Action Growth save
- The pace was measured only near Tule and in the Wind Shrine, where fights end in two or three actions and nobody takes real damage; how Rank compares in areas with long fights and over a whole game is an estimate
- The boss fights whose lines 1.6 fixed were not played
- Krile taking over from Galuf was not run
- Galuf versus Exdeath is still unverified, as in 1.4

The README in the ZIP has the full test list and the notes for existing saves. Back up your save before updating.

## Hashes

Public ZIP SHA-256: `a4e5fa5c2e52d9a8f556d390293685c5b4e5a21200b7b52c1cb2f6bae07dda54`

IPS SHA-256: `ef140679a927fd21872b3f8b54d016bb14d4c1f749e363c541b123b67b08c307`

Patched ROM CRC32: `200214ED`

## Older versions

The v1.0 to v1.6 ZIPs stay in this repository for reference. Version 1.5 stopped Combat Rank from dropping on a job change ([issue #2](https://github.com/RetchERez/FFV-GBA-Action-Growth/issues/2)). Version 1.0 worked out Rank from stats that still included the current job's bonuses, so a first job could push a character past Rank 12 with very high HP ([issue #1](https://github.com/RetchERez/FFV-GBA-Action-Growth/issues/1)); 1.1 and later do not.

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
