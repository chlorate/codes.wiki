### `80313FE4` - Lives (8 bits)

Max: `0x09`. Setting this above 9 replaces the ones digit with other menu graphics.

### `80313F4F` - Life energy (8 bits)

Max: `0x1C`. Setting to 0 partially does the death animation: music stops, gameplay freezes for a few frames, can't access menu, but you still have control. Touching an enemy kills you and then you respawn like normal.

### `80313FFE` - Unlocked weapons (16 bits)

Bit field which determines which weapons are able to be used. Note the pause menu reads [803162BA](#803162ba---initial-unlocked-weapons-16-bits) instead of this byte.

The quick weapon swap codes read this byte for determining which weapons are unlocked.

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

### `803140C2` - Time Attack menu selected stage (8 bits)

Contains the selected stage ID after selecting a stage from the Time Attack menu.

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

### `803162A0` - Initial lives (8 bits)

Amount of lives given when starting a stage.

See also: [`80313FE4`](#80313fe4---lives-8-bits)

### `803162A1` - Character ID (8 bits)

Determines which character is used when loading a stage.

| Value | Stage     |
| ----- | --------- |
| `00`  | Mega Man  |
| `02`  | Proto Man |

### `803162A2` - Initial Mega Buster energy (16 bits)

### `803162A4` - Initial Magma Bazooka energy (16 bits)

### `803162A6` - Initial Hornet Chaser energy (16 bits)

### `803162A8` - Initial Black Hole Bomb energy (16 bits)

### `803162AA` - Initial Jewel Satellite energy (16 bits)

### `803162AC` - Initial Tornado Blow energy (16 bits)

### `803162AE` - Initial Laser Trident energy (16 bits)

### `803162B0` - Initial Plug Ball energy (16 bits)

### `803162B2` - Initial Concrete Shot energy (16 bits)

### `803162B4` - Initial Rush Coil energy (16 bits)

### `803162B6` - Initial Rush Jet energy (16 bits)

Max: `0x1c00`. Amount of weapon energy given when starting a stage.

### `803162BA` - Initial unlocked weapons (16 bits)

Determines which weapons are unlocked when starting a stage. Gets copied to [80313FFE](#80313ffe---unlocked-weapons-16-bits) when a stage is started. The pause menu reads this byte instead of `80313FFE`.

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