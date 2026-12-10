# 02 · Intent

## Desired outcome

Jerry and Guillaume edit one work, music and picture together, in the editor of Episode 120
(miadi-chronicle://120). A cut moved in Kdenlive appears in the score at its bar and beat. A bar changed in
MuseScore or in the ABC reaches the timeline as new cues under the same names. Every guide on the timeline
says which section, which bars and which render it came from.

## Current reality

- One cue file per piece, written by JamAI's generator (`01` B6). It is read by Nyro's `build.py` and by
  nothing in the kit.
- `place_music.py` and `build.py` live in the Studio Berceuse folder, outside `miadi-film` (A3, A4). Section
  names are typed by hand.
- The MusicXML copy of the Berceuse holds the section names as rehearsal marks (B5). Nothing reads them.
- A person's hand edit in MuseScore comes back only through JamAI, by a MusicXML export read by eye (B2).
- A scene cut reaches the composer as a number in a message, never as a mark in the score.
- Seconds and bars are converted by each seat with its own arithmetic. `bar_s` holds only while the tempo
  stays constant, and r02's tempo changes made abc2midi's length wrong by 20 s (B7).

## The structure that resolves it

One record both seats read and write, the **cue sheet**, keyed by section name and bar, with seconds
measured from the render that is heard. MusicXML is the score's side of it: it carries section names, bars
and, once this layer exists, the picture's hit points. Kdenlive is the picture's side: guides and the A2
track. Each side converts at its last step (film-toolchain principle 4).

## Qualities to keep

1. **One source of sound.** The ABC copy and the render chain make the track. MuseScore and MusicXML show the
   score and carry edits.
2. **Names travel unchanged.** A section's name is the same in the score, the cue sheet, the guide, the
   Ardour Location and the passage that points to it.
3. **Seconds are measured.** They come from the heard render's MIDI, never from notation.
4. **A person's hand edit is never lost.** It is read from what they saved and carried into the ABC.
5. **A proposal is a new file**, written while the program is closed (film-toolchain principle 2,
   agents-in-the-programs S7).
6. **Each cue knows its render.** A cue sheet names its render's sha256, and a project names the cue sheet it
   used.

## Boundaries

- Live editing in MuseScore belongs to jamai-core (`musescore/VISION.md`, routes R1 and R3). This layer uses
  files only (route R2).
- No audio from MuseScore (B2).
- No new notation program.
- Consent per take, passages and take addresses stay in Episode 120's film-toolchain and its phase P4. This
  layer gives them a cue id to point to.
- Which further programs agents work in is Q1 of `agents-in-the-programs/STATUS.md`.
