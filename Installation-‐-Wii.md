To use these codes on console, your Wii needs to be homebrewed. USB Loader GX supports running WiiWare games with Gecko codes.

## USB Loader GX

### Step 1: Install the Homebrew Channel

[See wii.guide for instructions.](https://wii.guide/get-started)

### Step 2: Install USB Loader GX

[See wii.guide for instructions](https://wii.guide/usbloadergx), but note that wii.guide is written with the intention of loading games off a USB drive. A USB drive is not required in order to use these codes.

The remainder of these instructions will assume you are just using an SD card.

### Step 3: Copy the Gecko codes you want to use to your SD card

USB Loader GX expects codes to be in text files. Each text file contains Gecko codes for a particular game, named after the game's ID (a four-character code assigned by Nintendo). These text files are placed in a `txtcodes` folder on your SD card.

- Create a folder named `txtcodes` in the root of your SD card.

- The table below lists the code files that are available to download. These files are already in the required text format for USB Loader GX. Each regional release of a game has its own set of codes. You will need to download the ones that are compatible with the region of your game.

  - To download, right-click the Download link and "Save link as", then save the file to your `txtcodes` folder.

  - If you already have codes downloaded from elsewhere, you can click the Download link to view the code file directly. Then, you will need to manually copy and paste the codes into your existing code files. [See the section below on the code file format](#code-file-format) for more information on how the code files will need to be formatted.

| Game        | Region        | Path on SD card      | Download                                                                                   |
| ----------- | ------------- | -------------------- | ------------------------------------------------------------------------------------------ |
| Mega Man 9  | North America | `/txtcodes/WR9E.txt` | [Download](https://raw.githubusercontent.com/chlorate/codes/master/dist/txtcodes/WR9E.txt) |
| Mega Man 9  | Europe        | `/txtcodes/WR9P.txt` | [Download](https://raw.githubusercontent.com/chlorate/codes/master/dist/txtcodes/WR9P.txt) |
| Mega Man 10 | North America | `/txtcodes/WRXE.txt` | [Download](https://raw.githubusercontent.com/chlorate/codes/master/dist/txtcodes/WRXE.txt) |

### Step 4: Launch USB Loader GX

By default, it should display a list of Wii channels and WiiWare games currently installed on your Wii.

### Step 5 (optional): Copy your games to EmuNand

These practice codes do not prevent you from saving cheated times to your save file. For example, you can reload the checkpoint at a boss in Time Attack, beat the stage, and then an illegitimate time will be saved.

If you care about keeping your save file legitimate, then [see the next section below on how to set up EmuNand](#emunand). If you don't care about this, then skip this step.

### Step 6: Enable Ocarina

The cheat code feature in USB Loader GX is called "Ocarina". This is just another name for Gecko codes. You can either enable Ocarina globally (for all games launched with USB Loader GX) or only enable it for individual games.

- To enable Ocarina globally:

  - From the home menu, select Settings (the cog icon in the bottom-left corner).
  - Select Loader Settings.
  - Turn Ocarina ON.

- To enable Ocarina for individual games:

  - From the home menu, select a game.
  - Select Settings.
  - Select Game Load.
  - Turn Ocarina ON.

### Step 7: Enable the codes

Codes are enabled or disabled under Ocarina settings for a game:

- From the home menu, select a game.
- Select Settings.
- Select Ocarina.
- The practice codes you downloaded should be listed on this screen. You can select codes to toggle them ON or OFF.
- Select Create to save your current settings.

Avoid selecting Update. This will download cheat codes from a public cheat database, overwriting the code text file you previously downloaded.

Selecting Create will mention a GCT file was created. The GCT file is used when USB Loader GX launches a game. It contains the codes that are currently turned ON.

### Step 8: Launch the game

From the home menu, select a game, then select Start.

---

You are now set up to launch the game in two ways:

- When you want to play the game normally, launch it through the Wii System Menu.
- When you want to play the game with practice codes enabled, launch the game through USB Loader GX.

If you want to change which practice codes are enabled, use the Ocarina menu under game settings (refer to Step 7 above).

When this repository is updated with new or improved codes, you can obtain the updated codes by replacing the code text files on your SD card (refer to Step 3 above).

## EmuNand

The EmuNand (Emulated Nand) feature in USB Loader GX is useful if you want to keep your original save file legitimate. Using these practice codes can result in cheated times being saved to your Time Attack records. With EmuNand, you can have a separate save file for practice use.

EmuNand allows you to store WiiWare games and save files on your SD card instead of your Wii's internal storage. When you launch a game from EmuNand, it will use the save file stored on EmuNand. The save file stored on your Wii will not be modified.

Using EmuNand is optional.

### Step 1: Copy your games to EmuNand

The simplest way to set up EmuNand is to copy everything from your Wii's internal storage to EmuNand. Alternatively, if you have WADs for your games, you can install them individually to EmuNand.

- To copy everything to EmuNand:

  - On the home menu, select Settings (the cog icon in the bottom-left corner).
  - Select Features.
  - Select Dump NAND to EmuNand.
  - Select Everything. It will likely take a few minutes to copy everything over.

- To install WADs individually:

  - Copy the WADs to your SD card. The location does not matter.
  - On the home menu, select Settings.
  - Select Features.
  - Select EmuNAND Wad Manager.
  - Select either File to install a single WAD or Folder to install all WADs in a folder.

### Step 2: Change the loader mode to list the games you have installed on your EmuNand

On the home menu, select "Select loader mode" in the top toolbar:

![image](https://user-images.githubusercontent.com/13109677/200193811-6f51f3d4-e559-4b88-aeff-afc3d759b459.png)

Enable EmuNand Channels and disable everything else. Now, USB Loader GX will only list WiiWare games and channels installed on your EmuNand.

### Step 3: Try launching a game from EmuNand

If you get an error saying it will only work on d2x cIOS, then:

- On the home menu, select Settings.
- Select Loader Settings.
- Set Games IOS to the same number as Loaders IOS. For example, if Loaders IOS is 246 and Games IOS is 249, then set Games IOS to 246.

If the game launches fine, then you are good to go.

## Code file format

Code files for USB Loader GX are plain text files. You can simply edit these files in Notepad.

- A code file consists of a header block and one or more code blocks.
- All blocks must be separated by a blank line.
- Header block:
  - The first line is the game's ID (four-character code).
  - The second line is the game's name.
- Code block:
  - The first line is a description of the code. This is shown in the Ocarina menu in USB Loader GX.
  - The remainder of a code block is the Gecko code itself. It consists of one or more lines. Each line consists of two 8-character hexadecimal values separated by a space.

An annotated example:

```shell
WRXE                 # Game ID
Mega Man 10          # Game name

Code 1               # Code description
01234567 89ABCDEF    # \
01234567 89ABCDEF    # | Gecko code
01234567 89ABCDEF    # /

Code 2               # Code description
01234567 89ABCDEF    # \
01234567 89ABCDEF    # | Gecko code
01234567 89ABCDEF    # /
```