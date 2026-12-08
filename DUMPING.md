# How do I dump my game?

Skyward Sword Co-op needs **your own copy** of *The Legend of Zelda: Skyward Sword HD* for Nintendo Switch,
**version 1.0.0**: the base game, without the update (title `01002DA013484000`). You dump it from your own Switch and
game. Nothing is ever downloaded for you, and game files or keys must never be shared.

There are two ways to give the game to the launcher. The first one needs no keys.

## Option 1 (easiest): a decrypted dump, no keys needed

Dump the game's **ExeFS** and **RomFS** with [nxdumptool](https://github.com/DarkMatterCore/nxdumptool) on your Switch:

1. In nxdumptool, select *Skyward Sword HD* and choose the **base game** (version 1.0.0), not the update.
2. Dump its **ExeFS** and its **RomFS**.
3. On your PC, put both in one folder, named `exefs` and `romfs`:
   ```
   SkywardSwordHD/
     exefs/    (main, main.npdm, rtld, sdk, subsdk0, subsdk1)
     romfs/    (the game's data folders)
   ```
4. In the launcher, click **Set Up Game** and choose that folder. That's all.

If your dump tool can save a **decrypted** `.nsp` or `.xci` (often named `.dnsp` / `.dxci`), you can choose that file
directly instead. No keys are needed either.

## Option 2: a normal `.nsp` or `.xci` and your keys

A normal Switch dump (`.nsp` or `.xci`) is encrypted. To open it, the launcher also needs **your Switch's keys**
(`prod.keys`):

1. Run [Lockpick_RCM](https://github.com/shchmue/Lockpick_RCM) on your Switch once. It writes `prod.keys` to your SD
   card (`/switch/prod.keys`). Your keys never change, so keep this file.
2. In the launcher, click **Set Up Game**, choose your `.nsp` or `.xci`, then choose your `prod.keys`.

The keys are only read on your PC to unpack your game once. They are never copied anywhere, uploaded or shared. If you
already use a Switch emulator, its `prod.keys` is the same file.

## Which version do I have?

The launcher checks your copy during setup. If you have the 1.0.1 update installed, dump the **base game** entry
(1.0.0); the update is a separate entry in nxdumptool.

## Troubleshooting

- **The launcher asks for keys, or cannot open your `.nsp`/`.xci`**: it is a normal (encrypted) dump. Use Option 1, or
  add your `prod.keys` (Option 2).
- **The launcher says the version or the game does not match**: you dumped the update or another build. Dump the base
  game (1.0.0).
- **Files are missing**: make sure the folder holds both `exefs` and `romfs`, with exactly these names.
