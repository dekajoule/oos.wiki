# Installation

This guide is the short way through. The exact commands and every option are in the [README](https://github.com/deckerjulian/oos#installation).

There are two ways, both with the files of the [latest release](https://github.com/deckerjulian/oos/releases/latest), so you do not have to build anything:

- **[From a USB stick](#from-a-usb-stick)**, with `DHO800_DHO900_OOS_Install.GEL`: the scope stays closed, OOS goes on the card that is inside, beside stock.
- **[On a second card](#on-a-second-card)**, with `oos-<version>.img`: you open the scope, your original card stays untouched in a drawer.

A scope that already runs OOS is updated with `oos-<version>.oosupd`: see [[Updates and Going Back]].

## From a USB stick

You need a FAT32 USB stick with at least 200 MiB free.

1. Download `DHO800_DHO900_OOS_Install.GEL` and `SHA256SUMS` from the [latest release](https://github.com/deckerjulian/oos/releases/latest). Compare the checksum: `shasum -a 256 DHO800_DHO900_OOS_Install.GEL` on macOS, `sha256sum` on Linux, `certutil -hashfile DHO800_DHO900_OOS_Install.GEL SHA256` on Windows. It has to match the file's line in `SHA256SUMS`.
2. Copy the file to the top folder of the stick and keep its name, the scope looks for it. Next to it, create an empty file `oos-dry-run.txt`: the first run then only checks and saves a rescue set.
3. Start the stock system and put the stick into the front port. If **Storage** does not show the stick, switch off and on and look again.
4. **Storage > Upgrade**, choose the file (about 16 MB; a small file starting with `._` comes from macOS, leave it) and start. It takes about a minute, and the screen says at the end whether it worked.
5. Read `oos-install.log` on the stick on a computer. It ends with `exit code 0`.
6. Delete `oos-dry-run.txt` and run the update again. The log now ends with `OOS selected for the next power-on` and `exit code 0`.
7. Copy the folder `OOS-rescue` from the stick to a computer and keep it: it holds your calibration and the stock `recovery`.
8. Switch off at the mains, wait 30 seconds and switch on. OOS starts. Go on with [[First Steps]].

OOS starts once: the power-on after it starts stock again. To stay on OOS, set **System > Boot mode** to **Persist**.

This ran on a DHO924S whose stock system is a modified one; an unmodified stock system has not run it yet, and only the DHO924S is accepted. A kernel that hangs before the first script would need the card taken out: read [docs/install-usb.md](https://github.com/deckerjulian/oos/blob/main/docs/install-usb.md) first.

## On a second card

**You will open the scope, which voids the warranty.** The boot SD card is inside. Your original card stays untouched in a drawer: OOS only ever goes on a second card.

### What you need

- A DHO800/DHO900. Only the DHO924S has been tested.
- A second SD card, best of the same size or larger, and a card reader. A smaller card works too, see step 2.
- A computer with macOS. Linux works with `dd` but is untested.
- This repository: `git clone https://github.com/deckerjulian/oos.git`

### Steps

1. **Back up the original card.** Take it out and make an image with `tools/sdcard-clone.sh`. Keep the image in two places, then put the card away.
2. **Write the clone to the second card.** From here on you only use this card. Cards of the same nominal size differ by a few MB; if `write` says the image is larger than the card, make a copy that fits and write that one. Only the stock `/data` partition at the end gets smaller, the original image is only read:

   ```sh
   tools/sdcard-clone.sh fit ~/oos-backup/sd-original.img diskM ~/oos-backup/sd-fit.img
   tools/sdcard-clone.sh write ~/oos-backup/sd-fit.img diskM
   ```

   On Linux, give the card's size in bytes instead of `diskM` (`lsblk -bdno SIZE /dev/sdX`) and write with `dd`.
3. **Get the image.** Either download `oos-0.1.5.img` from the [release](https://github.com/deckerjulian/oos/releases/latest) and check it against `SHA256SUMS`, or build it yourself: [[Building]], on macOS or Linux, also on an x86-64 PC.
4. **Install OOS on the second card.** Do the dry run first, it only prints the plan:

   ```sh
   diskutil unmountDisk /dev/diskM
   sudo python3 boot/card-install.py install /dev/rdiskM --image oos-0.1.5.img --fallback-stock
   ```

   If the plan looks right, add `--execute`. The tool refuses cards without the stock layout.
5. **Select OOS for the next start:**

   ```sh
   sudo python3 boot/switch.py oos /dev/rdiskM --execute
   sudo python3 boot/switch.py show /dev/rdiskM
   ```

6. Put the card into the scope, close it, connect Ethernet and switch on. Go on with [[First Steps]].

The stock software has to stay on the card: OOS reads the scope's identity with its help.

## Over ADB

The README also describes an install over ADB, which needs a modified stock system and a build of your own.
