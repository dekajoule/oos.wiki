# Installation

This guide is the short way through. The exact commands and every option are in the [README](https://github.com/deckerjulian/oos#installation).

**You will open the scope, which voids the warranty.** The boot SD card is inside. Your original card stays untouched in a drawer: OOS only ever goes on a second card.

## What you need

- A DHO800/DHO900. Only the DHO924S has been tested.
- A second SD card of the same size or larger, and a card reader
- A computer with macOS. Linux works with `dd` but is untested.
- This repository: `git clone https://github.com/deckerjulian/oos.git`

## Steps

1. **Back up the original card.** Take it out and make an image with `tools/sdcard-clone.sh`. Keep the image in two places, then put the card away.
2. **Write the clone to the second card.** From here on you only use this card.
3. **Get the image.** Either download `oos-0.1.1.img` from the [release](https://github.com/deckerjulian/oos/releases/latest) and check it against `SHA256SUMS`, or build it yourself (README steps 3 to 5).
4. **Install OOS on the second card.** Do the dry run first, it only prints the plan:

   ```sh
   diskutil unmountDisk /dev/diskM
   sudo python3 boot/card-install.py install /dev/rdiskM --image oos-0.1.1.img --fallback-stock
   ```

   If the plan looks right, add `--execute`. The tool refuses cards without the stock layout.
5. **Select OOS for the next start:**

   ```sh
   sudo python3 boot/switch.py oos /dev/rdiskM --execute
   sudo python3 boot/switch.py show /dev/rdiskM
   ```

6. Put the card into the scope, close it, connect Ethernet and switch on. Go on with [[First Steps]].

The stock software has to stay on the card: OOS reads the scope's identity with its help.

## Without opening the scope

From a USB stick, through the stock system's **Storage > Upgrade**:

1. Download `DHO800_DHO900_OOS_Install.GEL` from the [release](https://github.com/deckerjulian/oos/releases/latest) and check it against `SHA256SUMS`.
2. Copy it to the top folder of a FAT32 stick, keep its name. Next to it, an empty file `oos-dry-run.txt` for a first run that only checks.
3. Start the stock system, put the stick into the front port. If **Storage** does not show the stick, switch off and on and look again.
4. **Storage > Upgrade**, choose the file, start. Read `oos-install.log` on the stick: it ends with `exit code 0`.
5. Delete `oos-dry-run.txt`, run the update again, then switch off at the mains, wait 30 seconds and switch on. OOS starts.
6. Keep the folder `OOS-rescue` from the stick: it holds your calibration and the stock `recovery`.

This ran on a DHO924S whose stock system is a modified one; an unmodified stock system has not run it yet. A kernel that hangs before the first script would need the card taken out: read [docs/install-usb.md](https://github.com/deckerjulian/oos/blob/main/docs/install-usb.md) first.

The README also describes an install over ADB, which needs a modified stock system.
