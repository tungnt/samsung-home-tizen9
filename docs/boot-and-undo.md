# Restart, undo and dangers

## What is dangerous

If you work on a rooted Samsung TV anyway, these are the points that matter most:

- **`com.samsung.tv.csfs` must stay enabled.** While it is off, the TV may not finish the next start.
- **Never write into a DLL that a running Home uses.** Home crashes.
- **Never use a patched file from another TV or another version.**
- **Copy the originals before the first change:** both databases and every file you touch, once on the TV and once on a computer.
- **Do not force a restart from a root shell.** Hold Power on the remote for about five seconds instead.
- **A rooted TV is an open door in your home network.** Vetro can run any command as root. Turn its pairing on, or let only your own computer reach it.
- You will probably lose your warranty.

## After a restart

What stays by itself: the databases with their triggers, the patched `csfs.dll` and our own files. What is lost: the eight overlays.

Vetro starts with the TV. A small addition to it waits until Vetro has root, about one minute after power-on, and then runs our script. The script mounts what
is missing, checks the triggers, and restarts Home only if it changed something. It covers a DLL only if the original below is exactly the one the patch was made for.

- Power off and on with the remote is only standby. After a real restart, `/proc/uptime` is small.
- A Vetro update removes our addition.

## Back to the original Home

We did this on 2026-12-30 for the "before" pictures. The order matters:

1. **Remove the triggers, then restore the original values.** The other way round, the triggers put our values back at once.
2. **Remove the eight overlays**, in the namespace of process 1.
3. **Restart HomeMedia, then Home.** HomeMedia builds all rows again from its cache, also while the domain filter is on.

`csfs.dll` stayed patched. With a colour name as background, which is the original value, the patched code does the same as the original. We have not
tested a complete removal.

## Forward again

One trap: the root shell can keep its own old copy of an overlay that is already gone. A check of the "original" file then reads the patched one. The file must be
read as process 1 sees it.
