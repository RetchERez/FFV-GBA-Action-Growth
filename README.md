# Final Fantasy V Advance: Action Growth

By RetchERezzed. Inspired by demgelphoenix.

[Download v1.6](https://github.com/RetchERez/FFV-GBA-Action-Growth/raw/refs/heads/main/FFV_GBA_Action_Growth_v16.zip)

The ZIP contains `FFV_GBA_Action_Growth_v16.ips` and `README.txt`. No ROM or save is included. Apply the IPS to a clean Final Fantasy V Advance USA ROM (CRC32 `7A24AB0C`), not an already patched game.

Action Growth replaces traditional character EXP leveling with permanent growth from actions in battle while keeping FFV's Job system. A Combat Rank stands in for the level.

## Version 1.6

- Growth from a character's own actions works again; since 1.1 each kind of own-action roll (Strength, Agility, Magic, Attack) happened once per character and then never again, so only growth from being hit kept working
- Characters therefore grow clearly faster than in 1.1 to 1.5; this is the pace 1.0 was built for
- Growth messages no longer take the place of eleven boss lines in the Ifrit, Byblos, Golem and Magissa fights and the undead Siren line
- Status and Equip screens no longer count earned Defense, Evasion and Magic Defense twice after a battle
- Status and Equip screens now include earned Attack growth, which battles already used
- Rank rules, HP and MP, growth odds, Job AP, enemies, maps and the save format are the same as 1.5; 207 bytes changed

## Tested

Everything was run by script in a headless emulator (mGBA 0.10.5), not played by hand.

- The growth bug measured in one Wind Shrine battle: five Attack commands gave the attackers no growth rolls on 1.5 and twenty on 1.6
- 24 random battles on 1.6 with 48 job changes between them; near Tule the party went from Ranks 2, 1, 1, 1 to Ranks 4, 3, 3, 5 in 14 battles and Rank never went down
- Stress run on a test-only build in which every growth roll succeeds: 20 battles, Ranks up to 21, nothing out of line and no hang
- Wing Raptor, the crystal scene and the first job unlock with real inputs, then 84 job changes with no change to Rank or earned growth
- Boss line fix checked with a simulated request for the first Ifrit line: growth text on 1.5, the Ifrit line on 1.6
- Status screen read off the screen: Defense with 2 points of growth showed 5 on 1.5 after a battle and 3 on 1.6; Attack with 6 points of growth showed 3 on 1.5 and 9 on 1.6
- Saves made on 1.0, 1.1, 1.4 and 1.5 load on 1.6; a 1.6 save reloads identically

## Not tested

- Nothing was played by hand or on real hardware
- Nothing past the Wind Shrine and the Tule area was run from a real Action Growth save
- How the faster growth plays out over a whole game is untested; only about 40 early battles were measured
- The boss fights whose lines were fixed were not played
- Magic growth from casting spells was not seen in a normal battle on 1.6
- Krile taking over from Galuf was not run
- Galuf versus Exdeath is still unverified, as in 1.4

The README in the ZIP has the full test list and the notes for existing saves. Back up your save before updating.

## Hashes

Public ZIP SHA-256: `886bb2317723a39b2f4a62e9ff8f1c5069f6962471e69ae380c74fb1e4ed9a58`

IPS SHA-256: `18d38fa75292026a74e2d643788c656e7cf08f305206eee351ac6e30e15e6cdf`

Patched ROM CRC32: `E143FBA9`

## Older versions

The v1.0 to v1.5 ZIPs stay in this repository for reference. Version 1.5 stopped Combat Rank from dropping on a job change ([issue #2](https://github.com/RetchERez/FFV-GBA-Action-Growth/issues/2)). Version 1.0 worked out Rank from stats that still included the current job's bonuses, so a first job could push a character past Rank 12 with very high HP ([issue #1](https://github.com/RetchERez/FFV-GBA-Action-Growth/issues/1)); 1.1 and later do not.
