# Photo Crop and Year-End Health Check (29-Dec-2026)

For the next developer, at the direction of MegaBird. This says what looks wrong on screen. The fix is yours to choose. Follows [the July notes](22-Jul-2026-hatches-and-flock-visual-qa-notes.md).

## The main problem: heads are still being cut off

Nearly every bird photo is tall. The site puts them in short, wide boxes and cuts off whatever does not fit, using one blanket rule per page. Flock and Field Notes keep the middle of the photo. In July, Hatches was switched to keep the top. That saved some heads and lost others, because the bird is not in the same place in every photo.

One blanket rule cannot work, whichever edge it favours. Swapping it for another is not a fix. Every photo has to show the bird's whole head, either because the whole photo is shown or because its framing was set for that photo. New photos arrive all the time, so they must come out right too.

Checked at desktop width by reproducing the live crop on the real photos.

### /flock, bird cards

1. Scissor Beak: no head at all, only body feathers.
2. Chonkers: no face, only wattles and chest.
3. Henridot: no head.
4. Henriello: head cut off above the wattles.
5. Horstabird: head cut off at the top edge.
6. White Rooster: top of the head missing.
7. Henriessa: top of the head missing.
8. Ravenello: top of the head missing.
9. Malt Liquor: head half out of frame.
10. Bobirda: top of the head missing.
11. Loud Dumb Bird: comb cut off.
12. Birdadonna, in the smaller lineage card: no head. The same photo is fine in her larger card.

### /hatches

1. Adelbird: fingers and a tuft of down, no face.
2. Horstabird: fingers and a tuft of down, no face.
3. Birdsilla: only a shadow on a wall, no chick.
4. Birdadotta: only the top of the head, at the bottom edge.
5. Birdimir: mostly eggs, with a bit of fluff at the bottom edge.
6. Henriello: cut off through the face.

### /field-notes, cover photos

This is the harshest crop on the site: about three quarters of each tall cover is thrown away. These covers lose the head, or most of it:

1. 02-Oct, 01-Oct, 20-Sep, 18-Sep and 07-Sep camera covers.
2. 28-Aug, 16-Aug, 14-Aug, 10-Aug and 09-Aug camera covers.
3. The white turkeys cover from 12-Jun.
4. The three-week-old Birdadette cover from April.

Dates are those in the photo filenames.

### /ornitharch

The large portraits use the same middle crop in almost the same shape of box, so expect the same birds to lose their heads. Measured, not looked at one by one.

### Fine as they are

The homepage film strip and /yard.

## Smaller things found on the way

1. Grown birds still say "TBD (too young)" for eggs. Birdthazar and Birdimir are recorded as cockerels and should be marked as roosters. Birdadotta, Birdsilla, Ingebird, Henriessa and Adelbird are hens six to eight months old, so "too young" is out of date. Do not guess egg colours; ask.
2. The version shown in the site header is 1.45.1, but the changelog is at 1.46.0. The new homepage is live; only the number was missed.
3. The newest field note is dated 09-Nov-2026.

## Missed from the July notes

1. The complaint about padding covered all the padding around and inside the cards, not only the side margins.
2. The sideways scrollbars inside the bird cards were meant to go. They were kept, with a faded edge added.
3. July item 6 said the double scrollbar was at the top of the page. That was a mistake in the notes; it is the one inside the cards.

## Working normally

Every main page, the health check and the camera feed service responded. The daily markets pick is current. Lint has no errors.
