# D1 Alpha

This lets you play the December 2013 Destiny pre-alpha on a Windows PC. It uses
a patched version of the Xenia emulator plus a small local server that stands in
for the old Bungie servers, so it all runs offline.

It's a test build, so expect stuff to be broken.

## What you need

Windows 10 or 11 (64-bit), a graphics card that supports DirectX 12, and about
25 GB of free space. You also need your own copy of
`Destiny (Dec 3, 2013 prototype).rar`. I can't include the game, so you have to
bring that yourself. Everything else (Xenia, Python, Node and so on) comes in
the zip.

## Getting it running

1. Download the zip from the [releases page](https://github.com/Mikey970/d1-alpha-releases/releases).
2. Extract it somewhere with a short path, like `C:\Games\D1Alpha`. Don't put it
   in Program Files or OneDrive, setup won't run from there.
3. Double click `Setup.cmd`. If Windows pops up a blue "Windows protected your
   PC" box, click "More info" and then "Run anyway".
4. When it asks, pick the .rar file. It takes a few minutes. Your .rar isn't
   changed.
5. Double click `Play D1 Alpha.cmd`, pick a character and hit Play.

Setup makes a profile for you, so the game should go straight in. On the
character select screen, move the cursor onto a character before you confirm.
Hit Stop in the launcher when you're done playing.

A controller works best. On keyboard it's WASD to move, arrow keys to look,
E to shoot and Q to aim. The full list is in `README.txt` and you can change
the keys in the launcher settings.

## If it doesn't work

If the game says "Signed Out" the first time, press Stop and then Play again.

If setup says the path is too long, move the folder somewhere shorter like
`C:\Games\D1Alpha` and run it again.

If it complains about ports, restart your PC. If that keeps happening, open
Terminal as admin and run `net stop winnat` and then `net start winnat`.

For anything else, run Help > Check setup in the launcher and
[open an issue](https://github.com/Mikey970/d1-alpha-releases/issues) with
what it says and your PC specs.

## Updating

Extract the new version into a new folder and run its Setup again. Your saves
are stored inside the old folder, so don't delete it until you're sure you
don't need them.

## What works

Character select, Orbit, loading into destinations, running around, shooting
and reloading. Full missions, dialogue, PvP and multiplayer mostly haven't
been tested, and so far it's only been tried on my PC. If you try it on yours,
let me know how it goes.

The source code is in [d1-alpha-community](https://github.com/Mikey970/d1-alpha-community).

This is an unofficial fan preservation project. It isn't affiliated with
Bungie or Activision, and no game files are shared here.
