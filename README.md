# Open Book case with corner inserts

A two-part 3D-printed case for the [Open Book](https://github.com/joeycastillo/The-Open-Book)
e-reader (main board OSO-BOOK-C1). Four M3 screws go in from the back and thread into
heat-set inserts in the lid's corners, so there are no clips.

Finished size: about 99 x 129 x 16 mm.

**Status:** this has only been checked on the computer. Print one set and try it on a real
board before making more, and have someone qualified look over the design before you rely on it.

## Files

| File | What it is |
|---|---|
| `open_book_case.3mf` | All three printed parts laid out, with wall and infill settings. Start here. |
| `open_book_tray.stl` | Back half, which holds the board |
| `open_book_lid.stl` | Front half, which holds the inserts |
| `open_book_lock_button.stl` | Small loose button for the lock switch |
| `open_book_assembly.step` | Case, board and hardware together, for viewing or editing in CAD. Not for printing. |

Editable design, with animated assembly steps in its "Build it" tab:
https://claude.ai/artifact/9HNnQUw4FASATVtNxzf3mZ (private to the owner's account)

## What you need for each case

- 1 assembled and tested Open Book board, with its display
- 4 M3 heat-set inserts, about 4.6 mm outer diameter and 4 to 5.7 mm long
- 4 M3 x 10 mm socket head cap screws
- 1 strip of soft cloth or fleece tape, 3 x 84 mm and about 0.3 mm thick
- 2 AAA batteries
- About 53 g of PLA
- Soldering iron (an insert tip helps), 2.5 mm hex key, scissors

## Before you print

**Measure your inserts.** The holes are 4.0 mm wide and 6.5 mm deep, which assumes inserts about
4.6 mm across. If yours are different, change "Hole for M3 insert" on the tray in the editable
design, then download the files again.

## Printing

| Setting | Value |
|---|---|
| Filament | PLA (choose it in the slicer, since the file doesn't set it) |
| Walls | 4 |
| Infill | 25% for the tray and lid, 100% for the lock button |
| Supports | None expected |
| Tray | Flat back on the bed |
| Lid | Front face on the bed |
| Lock button | Wide, flat side on the bed |

The 3MF already has the walls, infill and layout. The STLs don't include any settings.

In the slicer preview, check that the thin wall outside the lock button is there. It's only
about 0.6 mm thick.

## Assembly

1. **Melt in the inserts.** Lay the lid face down. Set the iron to about 225 C for PLA, and let
   each insert sink in straight until it's flush. It stays hot for a minute.
2. **Add the tape.** Stick the strip inside the lid, along the long edge of the window that has
   no rail. It should just touch the glass and stops a firm press from bending the lid onto it.
3. **Drop in the board.** Take the batteries out first. The tray's keys fit the notches in the
   board's edge, and it should go in without force.
4. **Slide in the lock button,** wide side toward the board. It's loose until the lid is on.
5. **Close the lid.** If it rocks, check the tape and the display's cable.
6. **Screw it together from the back.** Start all four screws by hand, then tighten them a
   little at a time. Stop when they're snug.
7. **Put in the batteries,** facing opposite ways as the holder shows.

Check the screws again after a week or two, because PLA slowly gives under pressure.

## Good to know

- **Heat:** PLA softens at around 55-60 C. Keep the reader out of hot cars and off sunny
  windowsills.
- **Strength:** 2 kg thumb presses beside the screen and by the buttons are estimated passes in
  PLA, with the tape in place.
- **Drops:** a rough hand estimate says a corner may crack in a fall from above about 27 cm onto
  a hard floor. It doesn't cover the glass or the batteries.
- **Approximate parts:** the visible screen area, the inside of the battery holder and some small
  part heights weren't measured from a real board.
- **Not modeled:** the optional plug-in connectors on the back (STEMMA). Check the clearance if
  you fitted them.
- **Other filaments:** PETG should suit the same files. ASA handles heat better, but needs an
  enclosed printer and about 100.6% scale in X and Y to make up for shrinkage.

## Credits

The board is from [The Open Book](https://github.com/joeycastillo/The-Open-Book) by Joey Castillo.
See that project's LICENSE.md for its terms.
