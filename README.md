# Open Book e-reader: case, firmware and fonts

Everything for an [Open Book](https://github.com/joeycastillo/The-Open-Book) e-reader with the
OSO-BOOK-C1 main board and a Raspberry Pi Pico:

- **[The case](#the-case):** a two-part 3D-printed case, held together with four M3 screws.
- **[The firmware](#the-firmware):** a version of Libros that opens EPUB files directly, for the
  current screen (GDEY042T81) and the original one (GDEW042T2).
- **[The font](#the-font):** a font made for reading books, and the original one.

Then there's [using the reader](#using-the-reader), [fixing problems](#if-something-goes-wrong)
and [making changes](#making-changes).

**Status:** all of this has only been checked on a computer. The firmware and font have run in
tests and in an emulator, but not on a real reader. Print one set of the case and try it on a real
board before making more, and have someone qualified look over the design before you rely on it.

## Where to start

1. [Install the firmware](#installing-the-firmware) that matches your screen.
2. Copy the [font](#installing-a-font) and some [books](#adding-books) to a MicroSD card, put it
   in the reader, and switch it on.
3. Check that the screen and all the buttons work. It's easier to fix things before the case is
   closed.
4. [Print the case](#printing) and [put it together](#assembly).

## Files

**Case**

| File | What it is |
|---|---|
| `open_book_case.3mf` | All three printed parts laid out, with wall and infill settings. Start here. |
| `open_book_tray.stl` | Back half, which holds the board |
| `open_book_lid.stl` | Front half, which holds the inserts |
| `open_book_lock_button.stl` | Small loose button for the lock switch |
| `open_book_assembly.step` | Case, board and hardware together, for viewing or editing in CAD. Not for printing. |
| `open_book_tray_blank_back.step` | The tray without the words on its back, for [adding your own](#changing-the-words-on-the-back) in CAD |

**Firmware**, in the `firmware` folder

| File | What it is |
|---|---|
| `libros-epub-GDEY042T81.uf2` | Reads EPUB files, for the current screen. Start here. |
| `libros-original-GDEY042T81.uf2` | The original Libros, changed only to work with the current screen |
| `old display (GDEW042T2)/libros-epub.uf2` | Reads EPUB files, for the original screen |
| `old display (GDEW042T2)/libros-original.uf2` | The original Libros, for the original screen |

**Fonts**, also in the `firmware` folder

| File | What it is |
|---|---|
| `new font/babel.bin` | Font made for reading books. Start here. |
| `new font/before and after.png` | The same page in both fonts |
| `new font/LICENSE_DEJAVU` | License for the new font's letters. Keep it with the font if you share it. |
| `old font/babel.bin` | The original font |

## The case

The screws go in from the back and thread into heat-set inserts in the lid's corners, so there
are no clips. Finished size: about 99 x 129 x 16 mm.

Editable design, with animated assembly steps in its "Build it" tab:
https://claude.ai/artifact/9HNnQUw4FASATVtNxzf3mZ (private to the owner's account)

### What you need for each case

- 1 assembled and tested Open Book board, with its display
- 4 M3 heat-set inserts, about 4.6 mm outer diameter and 4 to 5.7 mm long
- 4 M3 x 10 mm socket head cap screws
- 1 strip of soft cloth or fleece tape, 3 x 84 mm and about 0.3 mm thick
- 2 AAA batteries
- About 53 g of PLA
- Soldering iron (an insert tip helps), 2.5 mm hex key, scissors

### Before you print

**Measure your inserts.** The holes are 4.0 mm wide and 6.5 mm deep, which assumes inserts about
4.6 mm across. If yours are different, change "Hole for M3 insert" on the tray in the editable
design, then download the files again.

### Printing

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

### Assembly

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

### Good to know

- **Openings:** seen from the front, USB and the lock button are at the top, the MicroSD card and
  power switch are on the right, and a pinhole for the reset button is on the left. The small
  hole in the back, about 2 cm below the USB port, is for the Pico's BOOTSEL button.
- **Screen:** the case was designed around the original screen. The GDEY042T81's published size
  and visible area match the design, so it should fit too.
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

## The firmware

### Choosing a file

Two screens fit the Open Book. They look alike and have the same connector, so go by the model
number.

| Screen | EPUB version | Original version |
|---|---|---|
| Good Display **GDEY042T81** (current) | `libros-epub-GDEY042T81.uf2` | `libros-original-GDEY042T81.uf2` |
| Good Display **GDEW042T2** (discontinued) | `old display (GDEW042T2)/libros-epub.uf2` | `old display (GDEW042T2)/libros-original.uf2` |

The **EPUB version** is the one to use. Compared with the original Libros, it:

- opens `.epub` files as they are, as well as `.txt` files, and looks for books in folders too
- lets you start reading a new book while it's still working out where the pages are
- goes back to your page when you switch it on, and lists the books you read last first
- adds a table of contents, two text sizes, line spacing, faster page turns and automatic locking
- installs a new font whenever you put one on the card

The **original version** is there to fall back on. It only reads `.txt` files that aren't in
folders, and has to paginate each one before you can read it, which takes a while.

### Installing the firmware

You need a micro-USB cable that carries data, not one that's only for charging.

1. Switch the reader off.
2. Hold down the **BOOTSEL** button on the Pico while you plug it in to your computer. If the
   reader is already in its case, press the button with a straightened paper clip through the
   small hole in the back.
3. A drive called `RPI-RP2` shows up. Copy the `.uf2` file to it.
4. The drive disappears and the reader restarts by itself.

To change versions, do the same with another file. Your books stay on the card.

## The font

The reader keeps its font on a separate chip, called the language chip. A new board needs a font
before it can show any books. Both fonts here cover the same characters, including Chinese and
other scripts.

| | New font | Old font |
|---|---|---|
| Letters | DejaVu Serif, with real italic and bold | GNU Unifont, every letter equally wide |
| Other characters | GNU Unifont | GNU Unifont |
| Pages in *Middlemarch* | 2,515 | 3,020 |

The new font fits about 20% more on a page, and pages turn just as quickly. Its small letters are
about one pixel shorter.

![The same page of Middlemarch in the old font, left, and the new font, right](firmware/new%20font/before%20and%20after.png)

### Installing a font

1. Copy the `babel.bin` you want to the MicroSD card. Don't put it in a folder, and don't change
   its name.
2. Put the card in the reader and switch it on. "Installing babel.bin" shows for about a minute.
   Leave the card in until it's done. If it gets interrupted, it starts over the next time.

You can leave the file on the card or delete it afterwards. To go back, do the same with the other
font.

Changing the font moves the page breaks, so each book has to be prepared again the next time you
open it. You won't lose your place.

**With the original firmware,** a font is only installed if the language chip is empty. To change
it, install the EPUB version first, let it install the font, then go back. The original firmware
can use the new font, but not its italic and bold.

**To tell the two files apart,** since they have the same name and size, run
`Get-FileHash babel.bin` in PowerShell. The new font's hash starts with `A64FA50B`, and the old
one's with `1EF2AEE4`.

## Using the reader

This is about the EPUB version of the firmware.

### Adding books

Copy your books to the MicroSD card, either straight onto it or in folders up to three deep. The
card has to be formatted as FAT32. Cards over 32 GB usually come as exFAT, which won't work.

- **EPUB files** need no preparation. Only the text is shown, not pictures.
- **Text files** (`.txt`) work too. To choose the title and author that the library shows, put
  this at the top of the file:

  ```
  ---
  TITL: Middlemarch
  AUTH: George Eliot
  ---
  ```

- **Copy-protected books** (DRM) can't be opened, and neither can books made up only of pictures.

The reader makes a folder called `LIBROS` on the card for your places, settings and prepared
books. It's safe to delete, but you'll lose your places and settings.

### Buttons

| | In the library | In a book |
|---|---|---|
| **Page buttons, left and right** | Previous or next screen of books | Turn the page |
| **Up and down** | Choose a book | Up for the menu, down for the table of contents |
| **Select** | Open the book | Back to the library |
| **Lock** | Lock the reader | Lock the reader |

To wake it up again, slide the power switch off and on.

### Menu

| Setting | Choices |
|---|---|
| Contents | Jump to a chapter |
| Go to page | Jump to a page |
| Text size | Normal or Large |
| Spacing | Compact, Normal or Relaxed |
| Page turns | **Clean** flashes the whole screen. **Fast** doesn't, but leaves a little of the last page behind. |
| Lock after | 10 minutes, 30 minutes or Never. It only locks by itself on batteries. |

## If something goes wrong

| What you see | What to do |
|---|---|
| No picture at all | You may have the firmware for the other screen. Check the model number and install the other file. |
| Still no picture, a faint or patchy one, or the reader keeps restarting | See the note about R1 below. |
| "Please insert a MicroSD card." | Check that the card is all the way in, and that it's formatted as FAT32. |
| "Language chip not initialized." | Copy `babel.bin` to the card and restart. |
| "babel.bin is damaged." | Copy it to the card again. |
| "There aren't any books here yet." | Check that the books are `.epub` or `.txt` files, no more than three folders deep. |
| "Can't write to SD card. Full?" | Make some space on the card. |
| `RPI-RP2` doesn't show up | Switch the reader off, try another cable, and hold BOOTSEL before you plug it in. |

**R1 on the display board:** the small board that the screen plugs in to (OSO-BOOK-C2-01) was
designed for the original screen. Its resistor R1 is 0.47 ohm, while reference circuits for the
GDEY042T81's controller use 2.2 to 3 ohm. It may work fine as it is, but if the right firmware
doesn't give a good picture, look at this first.

## Making changes

- **Case:** use the editable design linked under [The case](#the-case), or the STEP file.
- **Firmware:** the source code isn't in this folder. It's in `Documents\code\libros`, and the
  README there explains how to build and test it.
- **Font:** `tools/babel/make_babel.py` in the same place makes the new font from the old one and
  DejaVu Serif.

### Changing the words on the back

Open `open_book_tray_blank_back.step` in SolidWorks, Onshape or another CAD program. It comes in as
one solid with no feature history, but the text you add is a normal sketch and cut that you can
edit later.

1. Start a sketch on the flat back face and add your text. The original was bold capitals, 7 mm
   high, centered from side to side, with the bottom of the letters 26 mm from the middle of the
   tray, toward the USB end.
2. Keep it in the clear area between the battery opening and the small BOOTSEL hole, which is about
   38 mm high.
3. Cut it 0.5 mm deep. The back is only 2 mm thick, so don't go much deeper.
4. Export the tray as an STL in millimeters, and print it in place of `open_book_tray.stl` with the
   same [settings](#printing). In the 3MF, replace the tray too.

**Which way up:** the original words are the right way up if you flip the reader over top to
bottom. If you turn it over sideways, like a page, they're upside down. Turn your text by 180
degrees if you'd rather have it the other way.

## Credits and licenses

- The board is from [The Open Book](https://github.com/joeycastillo/The-Open-Book) by Joey
  Castillo. See that project's LICENSE.md for its terms.
- The firmware is based on [Libros](https://github.com/joeycastillo/libros), also by Joey Castillo.
- The old font is the
  [original babel.bin](https://www.oddlyspecificobjects.com/projects/openbook/babel.bin) from Oddly
  Specific Objects. It uses GNU Unifont, which has
  [its own license](https://unifoundry.com/LICENSE.txt).
- The new font adds letters from [DejaVu Serif](https://dejavu-fonts.github.io). If you share it,
  include `LICENSE_DEJAVU`.
