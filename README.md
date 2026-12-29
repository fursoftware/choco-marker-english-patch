# Musapey's Choco Marker – English fan translation (Dreamcast)

An unofficial Japanese-to-English translation patch for *Musapey's Choco Marker* (Japan, T23203M).

**This is only a patch. It contains no game disc: you need your own dump of the original.**

## Screenshots
*The last three are from the final ending.*

<table>
<tr><td align="center"><img src="screenshots/01-title.png" width="260" alt="Title screen"><br>Title screen</td><td align="center"><img src="screenshots/02-mode-select.png" width="260" alt="Mode select"><br>Mode select</td><td align="center"><img src="screenshots/03-level-select.png" width="260" alt="Level select"><br>Level select</td></tr>
<tr><td align="center"><img src="screenshots/04-hint.png" width="260" alt="In-game hints"><br>In-game hints</td><td align="center"><img src="screenshots/05-lock-on.png" width="260" alt="LOCK ON label"><br>LOCK ON label</td><td align="center"><img src="screenshots/06-controls.png" width="260" alt="Controls page"><br>Controls page</td></tr>
<tr><td align="center"><img src="screenshots/07-jam-attack.png" width="260" alt="Jam Attack page"><br>Jam Attack page</td><td align="center"><img src="screenshots/08-story-wrestler.png" width="260" alt="Story: the wrestler"><br>Story: the wrestler</td><td align="center"><img src="screenshots/09-episode-3.png" width="260" alt="Episode title"><br>Episode title</td></tr>
<tr><td align="center"><img src="screenshots/10-story-woody.png" width="260" alt="Story: Woody"><br>Story: Woody</td><td align="center"><img src="screenshots/11-story-god.png" width="260" alt="Story: God"><br>Story: God</td><td align="center"><img src="screenshots/12-ending.png" width="260" alt="Ending"><br>Ending</td></tr>
</table>

## What is translated
- Menus, level descriptions, hints and memory card messages
- Story scenes, endings, tutorial and credits
- Graphics that contained Japanese text (speech bubbles, episode titles, how-to-play pages, labels)
- English text uses proportional letter spacing

Text and graphics that were already in English are unchanged. Voices are still in Japanese.

## How to apply
You need the CUE/BIN dump (3 tracks). Only **Track 3** is patched; keep the `.cue`, Track 1 and Track 2 as they are.

1. Back up your original Track 3.
2. Apply `choco-marker-english.xdelta` with [xdelta3](https://github.com/jmacd/xdelta) or a graphical front end such as Delta Patcher:

   ```
   xdelta3 -d -s "Musapey's Choco Marker (Japan) (Track 3).bin" choco-marker-english.xdelta "Track 3 English.bin"
   ```
3. Put the result in a copy of the game folder, under the original Track 3 file name, and open the `.cue`.

### Checksums for Track 3 (SHA-1)
| File | SHA-1 |
|---|---|
| Original | `5abcc03a081c61eaf6821fbe1e47d122bce0cc55` |
| Patched | `f0eac3473634b3dfc457586ce631c0c313ecd70b` |

## Status
Tested in the Flycast emulator. Not tested on a real Dreamcast. Not yet seen in-game:
- the alternate version of the final episode
- the last few tutorial messages

## Credits
Translation and patching were done with the help of AI (Claude). Redrawn graphics use the fonts Lilita One (SIL Open Font License) and Open Sans (Apache License 2.0).

*Musapey's Choco Marker* is © 2002 Ecole Software. This project is not affiliated with or endorsed by Ecole Software or Sega.
