# Installation and Configuration

## Installation

There are three ways to download the rom.

### Romstation

You can download it directly from [Romstation](https://www.romstation.fr/).

### Pre-patched version

- You can download the pre-patched rom directly from [Daft Hunk's Discord](https://discord.gg/ZatqJRXzCm).
- In **#general-info**, react with the relevant badge to reveal the Pokémon Version Violette channels.
- The latest version is always available in **#updates**.

### Patch it yourself

- You need a US Pokémon Blue rom.

File/rom SHA-1: `D7037C83E1AE5B39BDE3C30787637BA1D4C48CE2`

- Download the latest patch from the [GitHub releases page](https://github.com/CroakingCrow/pokemon_version_violette_gbc_en/releases/).
- Apply the patch to your rom using [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
- Download the patched rom and rename it from `Pokemon Blue (patched).gb` to `Pokemon_Version_Violette.gbc`.

## Emulation

### Recommended emulators

- **PC:** [BGB (64-bit)](https://bgb.bircd.org/) is the best option. mGBA also works well.
- **Android:** [GBC.emu](https://github.com/Rakashazi/emu-ex-plus-alpha) is excellent and free.
- **iOS:** [Delta Emulator](https://apps.apple.com/app/delta-game-emulator/id1048524688).
- **PSP:** [MasterBoy](https://www.gamebrew.org/wiki/MasterBoy_PSP) works, but has some issues. Alternatively, use [RetroArch 1.10.0](https://buildbot.libretro.com/stable/1.10.0/) specifically, with the Gambatte core. This version does not support fast-forward.
- **R36S:** change the GBA core in RetroArch's settings to be able to save.

### Not recommended

- Goomba
- Visual Boy Advance
- VBA-M

### BGB configuration

To add fast-forward:

1. Right-click and select **Options**.
2. Open **Joypad**.
3. Check **Configure extra buttons**.
4. Select **Configure keyboard/game controller**, depending on whether you play with a keyboard or controller.
5. Assign a key/button to **Fast forward**.

### GBC.emu configuration

- Under **Options → Video**, disable **Image Interpolation** and enable **Saturated GBC Colors**.
- In-game, enable **Gamma** in the additional options.

## Error messages in the main menu

The game runs checks at startup to see whether your emulator supports all the features required for optimal performance. If you see one of these messages, the game may still work, but minor issues can occur. Unfortunately, there's nothing I can do to fix them.

## Link Cable

All link battle and trading features have been retained. You can trade and battle over a LAN, just as you could back in the day!

### LAN software

To set up a LAN over the internet, you need software that simulates one. You may know Hamachi, but it is no longer recommended. Alternatives include:

- [ZeroTier](https://www.zerotier.com/): free for up to 10 users and very stable.
- [Radmin VPN](https://www.radmin-vpn.com/): also free, but Windows-only.

### BGB configuration

- In BGB, while in-game, right-click and select **Link → Listen → OK**
- The other player should right-click and select **Link → Connect → OK**
- You should now be connected and able to use the Link Club
