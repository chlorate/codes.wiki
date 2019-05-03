## Mega Man 9

### `80313FE4` - Lives (8 bits)

Max: `0x09`. Setting this above 9 replaces the ones digit with other menu graphics.

### `80313F4F` - Life energy (8 bits)

Max: `0x1C`. Setting to 0 partially does the death animation: music stops, gameplay freezes for a few frames, can't access menu, but you still have control. Touching an enemy kills you and then you respawn like normal.

### `80316217` - Stage ID (8 bits)

Current stage ID. Locking this to a specific value will change the map that is loaded, but not the enemy data. Setting this to an invalid value will crash the game when a level is loaded.

| Value | Stage          |
| ----- | -------------- |
| `01`  | Magma Man      |
| `02`  | Hornet Man     |
| `03`  | Galaxy Man     |
| `04`  | Tornado Man    |
| `05`  | Jewel Man      |
| `06`  | Splash Woman   |
| `07`  | Plug Man       |
| `08`  | Concrete Man   |
| `09`  | Wily Castle 1  |
| `0A`  | Wily Castle 2  |
| `0B`  | Wily Castle 3  |
| `0C`  | Wily Castle 4  |
| TODO  | Special Stage  |
| TODO  | Endless Attack |

### `803162BA` - Available weapons (16 bits)

Bit field which determines which weapons are able to be used.

| Bit    | Weapon          |
| ------ | --------------- |
| `0001` | Mega Buster     |
| `0002` | Magma Bazooka   |
| `0004` | Hornet Chaser   |
| `0008` | Black Home Bomb |
| `0010` | Jewel Satellite |
| `0020` | Tornado Blow    |
| `0040` | Laser Trident   |
| `0080` | Plug Ball       |
| `0100` | Concrete Shot   |
| `0200` | Rush Coil       |
| `0400` | Rush Jet        |

### `80319E0A` - Classic Controller inputs (16 bits)

Bit field which indicates which controller buttons are currently pressed.

Related: [Classic Controller on WiiBrew](https://wiibrew.org/wiki/Wiimote/Extension_Controllers/Classic_Controller)

| Bit    | Button            |
| ------ | ----------------- |
| `0001` | Up                |
| `0002` | Left              |
| `0004` | ZR                |
| `0008` | X                 |
| `0010` | A                 |
| `0020` | Y                 |
| `0040` | B                 |
| `0080` | ZL                |
| `0100` | Unused (always 0) |
| `0200` | R                 |
| `0400` | +                 |
| `0800` | Home              |
| `1000` | -                 |
| `2000` | L                 |
| `4000` | Down              |
| `8000` | Right             |

## Mega Man 10

### `805102EF` - Initial stage music ID (8 bits)

Specifies which music plays when a stage is loaded. Does not change when the music changes during the stage, so this can be used to detect which stage is being played. If you set a code to change this, sometimes it won't actually change the music for some reason.

| Value     | Music                       |
| --------- | --------------------------- |
| `01`      | Blade Man                   |
| `02`      | Pump Man                    |
| `03`      | Chill Man                   |
| `04`      | Commando Man                |
| `05`      | Sheep Man                   |
| `06`      | Strike Man                  |
| `07`      | Nitro Man                   |
| `08`      | Solar Man                   |
| `09`      | Wily Castle 1 (Silent Rain) |
| `0A`      | Wily Castle 2               |
| `0B`      | Wily Castle 3               |
| `0C`      | Wily Castle 4               |
| `0D`      | Wily Castle 5               |
| `0E`      | Special Stage 1             |
| `0F`      | Special Stage 2             |
| `10`      | Special Stage 3             |
| `11`      | Endless Attack              |
| `12`-`13` | Challenges                  |

All other values seem to play no music (but largely untested).

### Tanks

- `80510669` - Number of E-tanks (8 bits)
- `8051066A` - Number of M-tanks (8 bits)
- `8051066B` - Number of W-tanks (8 bits)

Setting any of these above 9 causes the menu to draw the background in the spot where the ones digit should be.

### `80535A7E` - Available weapons (16 bits)

Bit field which determines which weapons are able to be used.

| Bit    | Weapon          |
| ------ | --------------- |
| `0001` | Mega Buster     |
| `0002` | Triple Blade    |
| `0004` | Water Shield    |
| `0008` | Commando Bomb   |
| `0010` | Chill Spike     |
| `0020` | Thunder Wool    |
| `0040` | Rebound Striker |
| `0080` | Wheel Cutter    |
| `0100` | Solar Blaze     |
| `0200` | Rush Coil       |
| `0400` | Rush Jet        |
| `0800` | Mirror Buster   |
| `1000` | Screw Crusher   |
| `2000` | Ballade Cracker |

### `805C5728` - Time Attack time (32 bits)

In number of frames.