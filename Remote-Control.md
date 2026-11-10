# Remote control

> **OOS has no authentication.** Everything here is open to anyone who can reach the scope. Keep it on a trusted bench network and never connect it directly to the internet.

| Interface | Port | Purpose |
|---|---|---|
| Web remote | 8080 | live screen, keys and touch in the browser, saves screenshots and CSV |
| SCPI over TCP | 5555 | Rigol-style command subset |
| VXI-11 | 111, 9009 | VISA `TCPIP::<ip>::INSTR` |
| LXI identification | 8080 | `/lxi/identification` |
| MCP | 8080 | `POST /mcp`, tools `scpi` and `screenshot` |
| Telnet | 23 | root shell, no password |

## Web remote

Open `http://<scope>:8080/`. Click on the picture to touch the screen, drag to swipe. It works on a phone too.

## WLAN

Put an RTL8188EU stick into the front USB port, then **System > Network > Find WLAN networks**, tap a network and enter the password on the on-screen keyboard ([[First Steps]] has how to correct inside it). Everything open on Ethernet is then open on that network too. On the DHO924S of the author the scope has joined a home network with a password and worked over it for days.

## SCPI

The commands are listed in [ui/src/scpi.rs](https://github.com/deckerjulian/oos/blob/main/ui/src/scpi.rs).
