# ghost-dancing

The dancing ghost from the [Ghostty](https://ghostty.org/) logo, as a terminal
animation — fitted to your window, in shades of white or your theme's accent.

A single bash script with no dependencies beyond `bash`, `base64`, `gzip` and
`awk`. The 235 frames are embedded in the file.

## Demo

Ghost beside a music player — the band sweeping down over the ghost while the
player scrolls:

![ghost-dancing next to a music player](docs/demo-music.gif)

Several schemes at once — each pane running a different `-c` colour:

![several colour schemes side by side](docs/demo-colours.gif)

Two colour schemes side by side, `-c white` and `-c blue`:

![white and blue colour schemes](docs/demo-schemes.gif)

All three clips are real screen recordings of the script, not mockups.

## What it does

- **Fits the terminal.** Height comes from the window's row count, width from
  the art's aspect ratio. On resize it re-fits from the untouched source, so
  repeated resizes never blur.
- **Shading.** A single darker band, about 45% of the ghost's height, sweeps
  down and wraps. It advances in whole rows rather than sliding, so it holds
  for a frame or two and then steps.
- **`-g` glitch.** Adds a deterministic jitter: the band shakes, stalls, slips
  backwards, and occasionally tears away from its line, dimming and flashing in
  step with each jump.
- **`-c blue`.** Reads the accent colour from your live terminal theme.

## Usage

```sh
ghost-dancing          # fill the window and dance forever (Ctrl-C to stop)
ghost-dancing -n 3     # three loops, then exit
ghost-dancing -c blue  # theme accent instead of white
ghost-dancing -h       # all options
```

| flag | meaning | default |
|------|---------|---------|
| `-f N` | frame rate | 30 |
| `-n N` | loops before exit, `0` = forever | 0 |
| `-m N` | rows to leave free at the bottom | 1 |
| `-c S` | `white`, `blue`, `red`, `orange`, `green`, `teal`, `purple`, `yellow`, `pink`, or `#rrggbb` | white |
| `-B F` | band height as a fraction of the ghost | 0.45 |
| `-T N` | brightness at the band's upper edge | 215 |
| `-d N` | brightness at the band's darkest edge | 160 |
| `-v N` | band travel, rows per second | 12 |
| `-o N` | feather the band edges over N rows | 0 |
| `-g N` | glitch amount, 0–5 | 1 |
| `-S` | freeze the band | off |
| `-s` | print one frame and exit | — |
| `-p` | plain text, no colour | — |

`NO_COLOR=1` forces plain text, and a pipe or redirect gets plain text
automatically.

### Colours

```
-c white     default, neutral grey ramp
-c blue      the accent from your live terminal theme (DMS / kitty), not a fixed blue
-c red       #ff6b6b      crimson, so the dark end stays red rather than clipping
-c orange    #ff9f43      amber
-c green     #6fcf7f
-c teal      #4ec9b0
-c purple    #c792ea
-c yellow    #f5d76e
-c pink      #f78fb3
-c '#3fa9f5' any hex, quoted
```

Each named scheme is the bright end of the ramp. The shading keeps that hue and
saturation and only scales lightness, so the band darkens toward the same colour
rather than drifting to grey.

## Install

```sh
install -m 755 ghost-dancing ~/.local/bin/
```

## Credits

This is a rework, not original artwork. Please read this before reusing:

- **Artwork**: the 235-frame animation is taken from
  [BarutSRB/GhosttyFetch](https://github.com/BarutSRB/GhosttyFetch) (MIT), which
  in turn frames the Ghostty logo from [ghostty.org](https://ghostty.org/).
  Only the animation is used here — no system-info panel, no command prompt.
- **The Ghostty terminal itself** ([ghostty-org/ghostty](https://github.com/ghostty-org/ghostty))
  is a separate project, MIT-licensed, by Mitchell Hashimoto and contributors.
  This script is not part of it and is not endorsed by it.
- **Resampling approach** follows GhosttyFetch's scaler (area-average
  downscale, nearest-neighbour upscale, re-fit from source on resize), with the
  banded shading and glitch motion added here.

## Licence

GPL-3.0-only. See [LICENSE](LICENSE).

Note that this is a *stricter* licence than the MIT terms of the upstream
artwork and code. MIT permits relicensing under GPL-3.0, so this is
permissible; it simply grants downstream users fewer permissions than the
sources did.
