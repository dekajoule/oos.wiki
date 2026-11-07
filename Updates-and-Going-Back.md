# Updates and going back

## Installing an update

Open `http://<scope>:8080/update` and choose a `.oosupd` file from the [releases](https://github.com/deckerjulian/oos/releases), or:

```sh
curl --data-binary @oos-0.1.0.oosupd http://<scope>:8080/update
```

Then switch the scope off at the mains, wait 30 seconds and switch it on. The new build runs on trial. If it crashes in a loop, the previous image comes back. **System > Update** shows the state, **System > Roll back update** returns to the previous image.

Signatures protect against damaged files, not against an attacker: the community key is public. Details: [docs/update.md](https://github.com/deckerjulian/oos/blob/main/docs/update.md).

## Going back to stock

- **One-shot mode:** switch off and on.
- **Persist mode:** **System > Boot mode > One-shot**, then switch off and on.
- **For good:** put your original card back.

OOS never writes the FPGA flash, `/rigol/data` or the `uboot`, `trust` and `parameter` partitions.
