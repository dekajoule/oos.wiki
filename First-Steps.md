# First steps

## The first start

You see the Rigol logo from the stock loader, then the OOS start-up screen with a checklist, then the scope. Each failed step is named on the screen. A start takes about 8 seconds.

The IP address comes from DHCP and is shown at the top right. Without DHCP the scope uses `192.168.177.64/24`.

**OOS starts in one-shot mode:** the next power-on starts the stock system. When OOS works for you, set **System > Boot mode** to **Persist**. Switch the scope off at the mains and wait 30 seconds between two starts of OOS.

## The screen

![Main screen](https://raw.githubusercontent.com/deckerjulian/oos/main/docs/images/channels.png)

- **Top bar:** run state, sample rate and memory depth, the menus, network and USB.
- **Plot:** the waveforms. Drag offset, delay and trigger level, pinch to zoom.
- **Strip:** the measurements.
- **Cards:** Menu, channels, logic analyser, generator, time base and trigger. Tap a card for its settings.

Front-panel keys and knobs work as labelled. The Menu button reaches every function.

## Sample rate

Tap the sample rate at the top for **Acquire**. The rate itself follows the time base and the memory depth: slower time base or less memory, lower rate. The top rate is 1.25 GSa/s with one channel, 625 MSa/s with two, 312.5 MSa/s with three or four.

## Auto

The Auto key sets up the channels that are on: full bandwidth, levels, time base and trigger, and it sets the memory depth back to Auto. With no signal it restores your set-up.

## Saving

Setups stay on the scope. Screenshots and CSV files go to a USB stick in the front port, into the folder `OOS`.

## Self-calibration

**System > Self-cal.** Warm the scope up for 30 minutes and disconnect all inputs. It takes about 5 minutes per channel and pass, with 4 passes. The factory files are never changed.
