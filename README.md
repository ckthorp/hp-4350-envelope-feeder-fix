# hp-4350-envelope-feeder-fix
A fix for HP4350 (and related) envelope feeder to allow use of custom size envelopes.

An unofficial, modified PPD that lets macOS print custom-size envelopes from the
optional envelope feeder. Not made or endorsed by HP.

## The problem

The printer's envelope feeder only accepts five sizes: COM10, Monarch, C5, DL and
B5. Setting it to "Any Size" doesn't help, because custom sizes are not in the
feeder's list of supported sizes. Custom jobs go to another tray or prompt for paper.

## What this PPD does

When you choose a custom size **and** the Envelope Feeder, it:

1. tells the printer the page is a B5 envelope (499 x 709 pt), which it accepts
2. shifts the page so it lands on the real envelope: centered across the width and
   aligned to the edge that feeds first
3. clips anything outside the custom size

Other trays and standard sizes request the same pages as HP's original PPD.

## Supported printers

| Printer | PPD | Status |
|---|---|---|
| LaserJet 4350 | `hp-laserjet_4350-ps.ppd` | **Tested:** custom envelopes print correctly from macOS |
| LaserJet 4240 | `hp-laserjet_4240-ps.ppd` | Not tested on a printer; uses the same firmware file as the 4350 |
| LaserJet 4250 | `hp-laserjet_4250-ps.ppd` | Not tested on a printer; uses the same firmware file as the 4350 |
| LaserJet 4200 | `hp-laserjet_4200-ps.ppd` | Not tested on a printer; different firmware, assumed to behave the same |
| LaserJet 4300 | `hp-laserjet_4300-ps.ppd` | Not tested on a printer; different firmware, assumed to behave the same |

The change is the same in every file, and all of them produce the same page setup as
the tested 4350 version. If you try one of the untested models, please open an issue
to say whether it worked.

## Install (macOS)

Use the PPD for your model and replace the address with your printer's:

```bash
lpadmin -p LaserJet_Envelope -E -v socket://PRINTER_ADDRESS/ -P hp-laserjet_4350-ps.ppd -o HPOption_Envelope_Feeder=True
```

For the **4200 and 4300**, the feeder option has a different name. Use
`-o HPOption_EnvFeeder=True` instead of `-o HPOption_Envelope_Feeder=True`.

Then set any other installed options (extra trays, duplexer, stapler) in
System Settings > Printers & Scanners. macOS warns that printer drivers are
deprecated; that is expected.

## Use

1. Set the envelope feeder size to B5 on the printer.
2. Create a custom paper size, **short side first**, from 216 x 360 pt (3 x 5 in)
   to 499 x 709 pt (about 6.9 x 9.8 in). Use Landscape for the artwork if needed.
3. Print with source **Envelope Feeder** and media type **Envelope**.

If the print is shifted or cut off lengthwise, change **Custom Envelope Position**
to Bottom.

## Limitations

- The printer is told the wrong envelope length, so it may report error 41.3
  (unexpected paper size) or a jam. If so, set the feeder to Any Size and change the
  `LJFrames` value in the PPD so that the shortest standard envelope that fits is used:
  `[ [279 540] [312 624] [459 649] [297 684] [499 709] ]`
- Sizes that don't fit within B5 are sent as ordinary custom sizes.
- Don't mix trays in a custom-size job that takes its first page from the feeder.

## Source and license

Based on the `prnt/ps/hp-laserjet_*-ps.ppd` files from
[HPLIP](https://developers.hp.com/hp-linux-imaging-and-printing) 3.26.10.
[PROVENANCE.md](PROVENANCE.md) records where the originals came from. Each was
committed unmodified first, so `git log -p hp-laserjet_4350-ps.ppd`, for example,
shows every change to that file.

MIT license; see [LICENSE](LICENSE).
