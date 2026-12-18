# Skyward Sword Co-op

An unofficial native Windows port of *The Legend of Zelda: Skyward Sword HD* (Switch, version 1.0.0) with online
co-op for up to four players. The game's code is recompiled to run natively on PC rather than inside an emulator.

**Download:** the newest `SkywardSwordCoop-<version>-windows.zip` on the
[Releases page](https://github.com/synvdev/SkywardSwordCOOP-Releases/releases), and `SHA256SUMS` beside it.
The source of each release is `SkywardSwordCoop-<version>-source.zip` on the same page.

## What you will need

- Your own copy of *The Legend of Zelda: Skyward Sword HD* for Nintendo Switch, **version 1.0.0** (title
  `01002DA013484000`, the base game with no update), dumped from your own console: see [DUMPING.md](DUMPING.md).
  The game is **not included** and never will be: the program builds it on your PC from your own dump. Your files are
  only read, never changed, uploaded or shared.
- Windows 10 or 11, 64-bit, with a Vulkan 1.3 graphics driver, and a processor with AVX2.
- A controller, or keyboard and mouse.

### System requirements (an ESTIMATE, not a promise)

Measured on one PC (Ryzen 7 7735HS, RTX 4060 Laptop, two to six games at once, 60 frames per second) and scaled by benchmark
scores to other parts. Nothing below was tested on those parts, and AMD and Intel graphics were not tested at all.

| | Minimum (estimate) | Recommended (estimate) |
|---|---|---|
| Intel processor | Core i5-4590 | Core i5-10400 |
| AMD processor | Ryzen 5 1600 | Ryzen 5 3600 |
| NVIDIA graphics | GTX 1050 Ti or GTX 960 | GTX 1060 6 GB |
| AMD graphics | RX 570 4 GB (Vulkan 1.3 on Windows to be confirmed), else RX 5500 XT | RX 5500 XT or better |
| RAM / graphics memory | 8 GB / 2 GB | 16 GB / 4 GB |
| Storage | 15 GB free | 20 GB free on an SSD |

Hard needs: Windows 10/11 64-bit, AVX2 + FMA + BMI2 (the program says so and stops), a Vulkan 1.3 driver.

## Install, step by step

1. Download the zip and `SHA256SUMS`. In PowerShell, `Get-FileHash <zip> -Algorithm SHA256` must show the same value as
   the line in `SHA256SUMS`.
2. Unzip to a folder you can write to (not Program Files, not OneDrive). Start `skywardswordcoop.exe`. Windows warns that
   the program is unsigned: "More info", then "Run anyway".
3. Press **Set Up Game**, choose your dump. Several minutes, once.
4. Co-op: one friend presses **Host co-op** and tells the others the address (a Radmin VPN address and port 7777); the others
   press **Join co-op** and type it. Everybody runs the same release.
5. Updates: the **Update** button on the start screen shows what is new and installs it; your saves and the old
   program files are copied to `backups` first.

## Status

Version 1.0.1 shares the bosses: when one player beats a boss, he is beaten for everyone (Tentalus and Demise stay each
player's own fight). You also see your friends' items in their hands, the beetle and bombs they throw, and their Skyward
Strike's beam; that is only a look and never hits anything in your game. The game is tested by people up to the first boss;
the later bosses and the items were played by test programs. See the release notes on the Releases page.

## Credits

Skyward Sword Co-op is built on the work of others, used under their licences:

- [SkywardRecomp](https://github.com/Ramasanjaya22/SkywardRecomp) by Ramasanjaya22 and contributors (MIT): the native
  port this project starts from.
- [LAS Recomp](https://github.com/peiikai/LASRecomp) by Peiikai (MIT): the recompilation framework SkywardRecomp is
  derived from.
- Longshot (GPL-3.0): parts ported with its owner's permission.
- The co-op network core is shared with the Wind Waker co-op project (MPL-2.0).
- Mods in the Mods tab come from [GameBanana](https://gamebanana.com/) and belong to their authors.

## Licence

The program as a whole is under the GNU GPL version 3; its parts keep their own licences (MIT, MPL-2.0, and others). Each
release holds the full licence texts and notices, and the complete source as a second zip.

## Legal

This is an unofficial fan project. It is not affiliated with, endorsed by or sponsored by Nintendo. *The Legend of
Zelda* and *Skyward Sword* are trademarks of Nintendo. You must own the game to use this project.
