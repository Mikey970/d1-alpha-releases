# D1 Alpha

The December 2013 Destiny pre-alpha, playable on PC. It runs on a patched
build of Xenia Canary with a local stand-in for the old game servers, so
everything stays offline on your own machine.

This is a test build. Plenty of things don't work yet.

## You'll need

- Windows 10 or 11, 64-bit
- A DirectX 12 graphics card and a CPU with AVX (anything from the last decade)
- About 25 GB of free space
- Your own copy of `Destiny (Dec 3, 2013 prototype).rar`. The game is not included here.

Python, Node, Xenia and the rest are bundled. There's nothing else to install.

## Setup

1. Download the latest ZIP from [Releases](https://github.com/Mikey970/d1-alpha-releases/releases).
2. Extract it to a short path like `C:\Games\D1Alpha`. Not Program Files, and
   not a OneDrive folder.
3. Run `Setup.cmd`. If Windows says it protected your PC, click **More info**,
   then **Run anyway**.
4. Pick your `.rar` when it asks. Setup takes a few minutes and doesn't touch
   your original file.

## Playing

1. Run `Play D1 Alpha.cmd`.
2. Choose a Guardian and press **Play**. Setup already made a profile that
   signs in for you, so the game goes straight in.
3. On character select, move the cursor onto a character before confirming.
4. Press **Stop** in the launcher when you're done.

A controller is best. Keyboard works too: WASD to move, arrow keys to look,
E to fire, Q to aim. The full list is in `README.txt`, and you can rebind
everything in the launcher's Settings.

## If something goes wrong

- **"Signed Out" on the first load:** press Stop, then Play again.
- **Setup says the path is too long:** move the folder somewhere shorter, like `C:\Games\D1Alpha`.
- **Ports in use or reserved:** restart your PC. If it keeps happening, run
  `net stop winnat` and then `net start winnat` in an admin terminal.
- **Anything else:** run Help > Check setup in the launcher, then
  [open an issue](https://github.com/Mikey970/d1-alpha-releases/issues) with what it says.

## Updating

Extract each new version into a new folder and run its `Setup.cmd`. Your saves
live inside the install folder, so keep the old one until you're happy with the
new one.

## What's been tested

Character select, Orbit, launching into destinations, moving, shooting and
reloading. Full missions, dialogue, PvP and multiplayer haven't been verified,
and it's only been run on one PC so far. Reports from other hardware help a lot.

Source code: [d1-alpha-community](https://github.com/Mikey970/d1-alpha-community)

---

Unofficial fan preservation project, not affiliated with Bungie or Activision.
No game files are distributed here.
