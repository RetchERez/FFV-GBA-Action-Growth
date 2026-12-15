# Final Fantasy V Advance: Action Growth

By RetchERezzed. Inspired by demgelphoenix.

[Download v1.5](https://github.com/RetchERez/FFV-GBA-Action-Growth/raw/refs/heads/main/FFV_GBA_Action_Growth_v15.zip)

The ZIP contains `FFV_GBA_Action_Growth_v15.ips` and `README.txt`. No ROM or save is included. Apply the IPS to a clean Final Fantasy V Advance USA ROM (CRC32 `7A24AB0C`), not an already patched game.

Action Growth replaces traditional character EXP leveling with permanent growth from actions in battle while keeping FFV's Job system. A Combat Rank stands in for the level.

## Version 1.5

- Combat Rank can no longer go down; Faris joined at Rank 3 and fell to Rank 1 on her first job change or first stat gain, and lost max HP and MP with it ([issue #2](https://github.com/RetchERez/FFV-GBA-Action-Growth/issues/2))
- A job change no longer changes Rank or earned growth for anyone
- The separate HP and MP growth events are switched off; since 1.1 they cut max HP or MP to a very small number until the next core stat gain or job change instead of raising it
- Max HP and MP now come only from Combat Rank, Stamina and Magic
- A Rank 1 character keeps their starting 5 max MP after a job change
- Growth odds, Job AP, enemies, maps and the save format are the same as 1.4; 53 bytes changed

## Tested

Everything was run by script in a headless emulator (mGBA 0.10.5), not played by hand.

- The reported bug reproduced on 1.4 at the first job unlock of a new game: Faris to Knight, Rank 3 to Rank 1
- 1.5 from the same point: all four characters through seven jobs three times each (84 job changes) with no change to Rank or earned growth
- 13 random battles on 1.5 with 26 job changes between them; Rank never went down
- A 1.4 save loads in 1.5 with identical character data; a 1.5 save reloads identically

## Not tested

- Nothing past the Wind Shrine and the Tule area was run on 1.5
- Krile taking over from Galuf was not run
- Galuf versus Exdeath is still unverified, as in 1.4
- Saves from 1.0 to 1.3 were not loaded on 1.5

The README in the ZIP has the full test list and the notes for existing saves. Back up your save before updating.

## Hashes

Public ZIP SHA-256: `0986f443853ea254e44aefec0453f78a87fa29057bf9fd2a3c59d1829e1de399`

IPS SHA-256: `bf4ec68c1e86576c6610318c3f78801a99c7eadc982b0df3b4b43eb944410c35`

Patched ROM CRC32: `824E85BF`

## Older versions

The v1.0 to v1.4 ZIPs stay in this repository for reference. Version 1.0 worked out Rank from stats that still included the current job's bonuses, so a first job could push a character past Rank 12 with very high HP ([issue #1](https://github.com/RetchERez/FFV-GBA-Action-Growth/issues/1)); 1.1 and later do not.
