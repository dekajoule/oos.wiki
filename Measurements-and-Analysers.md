# Measurements and analysers

## Measurements

A default set-up shows six measurements in the strip. The **Measure** menu adds others and turns on statistics.

**Labels on trace** in the Measure menu draws what each measurement means, with level lines and arrows:

![Labels](https://raw.githubusercontent.com/deckerjulian/oos/main/docs/images/labels.png)

## Panes

**Display > Pane** puts a second view under the waveform. The x closes it.

**Spectrum:** the spectrum with numbered peaks and a peak list. The span follows the signal. Tap the title for its settings, the button above the list to sort by frequency or level.

![Spectrum pane](https://raw.githubusercontent.com/deckerjulian/oos/main/docs/images/pane-spectrum.png)

**Results:** every measurement with mean, min, max, sigma and count, with cursors and peaks beside it.

![Results pane](https://raw.githubusercontent.com/deckerjulian/oos/main/docs/images/pane-results.png)

**Trend:** two measurements over time. Tap a chart to change its measurement.

![Trend pane](https://raw.githubusercontent.com/deckerjulian/oos/main/docs/images/pane-trend.png)

**Events:** the packets of the decoder.

## Analysers

**Menu > Analysers** holds Spectrum, Eye / jitter, Power analysis, Bode and the bandwidth test. They replace the waveform. The three dots at the top right lead to **Exit**, **Settings** and what fits the view, for example **Clear eye**.

If the source of an analyser is switched off, choose another one in its Settings. Builds after 0.1.0 take the first channel that is on by themselves.

### Spectrum

![Spectrum](https://raw.githubusercontent.com/deckerjulian/oos/main/docs/images/spectrum.png)

Harmonics in the Spectrum menu sets how far the view follows the signal, All shows the whole band. For exact amplitudes choose the Flattop window. The default Blackman window resolves more.

### Eye and jitter

![Eye](https://raw.githubusercontent.com/deckerjulian/oos/main/docs/images/eye.png)

White figures are measured, amber ones come from a model. Where data is missing the page says what it needs.

## High resolution

**Acquire > High res** averages the samples behind each screen point. It lowers the noise only where the record holds more samples than the screen has points, so use a deeper memory.

## Overclocking

**System > Overclock** sets the sample clock from the next power-on. It is an experiment: above 1.25 GHz the noise rises, 2 GHz gives wrong samples. Measured values are in [docs/models.md](https://github.com/deckerjulian/oos/blob/main/docs/models.md).
