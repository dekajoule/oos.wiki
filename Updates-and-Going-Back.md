# Updates and going back

## Installing an update

Open `http://<scope>:8080/update` and choose a `.oosupd` file from the [releases](https://github.com/deckerjulian/oos/releases), or:

```sh
curl --data-binary @oos-0.1.4.oosupd http://<scope>:8080/update
```

From 0.1.1 on, the scope first restarts into the new build by itself (kexec), and the new build installs itself from there; nothing is written before that. Then switch off at the mains, wait 30 seconds and switch on: that start is the trial. If the screen stays dark after the restart, do the same: the previous OOS build starts (stock in one-shot mode). Coming from 0.1.0, which installs directly: switch off at the mains, wait 30 seconds and switch on after the install.

The new build runs on trial. If it crashes in a loop, the previous image comes back. **System > Update** shows the state, **System > Roll back update** returns to the previous image.

Signatures protect against damaged files, not against an attacker: the community key is public. Details: [docs/update.md](https://github.com/deckerjulian/oos/blob/main/docs/update.md).

## Going back to stock

- **One-shot mode:** switch off and on.
- **Persist mode:** **System > Boot mode > One-shot**, then switch off and on.
- **For good:** put your original card back.

OOS never writes the FPGA flash, `/rigol/data` or the `uboot`, `trust` and `parameter` partitions.
