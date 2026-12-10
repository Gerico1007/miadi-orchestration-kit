# 03 · Export: what to build, in order

Each part is done when its check passes on the Studio Berceuse material of 2026-12-10 (r02 and the
presentations project), on eury. Parts X1 to X3 make M1 of `SPEC.md`, X4 makes M2, X5 makes M3.

| part | what | where (proposed, H2) | done when |
|---|---|---|---|
| X1 | The `miadi.cue-sheet.v1` schema and a validator that refuses a cue sheet whose `onsets` disagree with its MIDI by more than 3 ms | this kit, `miadi-music` (`miadi-music cues check`) | r02's file, extended with `schema`, `render`, `onsets`, `made_by`, passes. The r01 file, shown with r02's MIDI, is refused |
| X2 | The cue sheet writer: bar onsets read from a render's MIDI (tempo events, last note, not track length), sections from the ABC or from MusicXML rehearsal marks | jamai-core, beside `jamai-render`, or `miadi-music` | for r02, its output equals JamAI's r02 cues within 3 ms, with `notes_end_s` 167.733. For the Berceuse finale, its four sections from the MusicXML rehearsal marks |
| X3 | `place_music.py` moved into `miadi-film` and taught to read a cue sheet: guides named by `section`, a marker per `voice_at_s`, the cue sheet and its render digest in the project notes. It refuses when the music file's sha256 differs from the cue sheet's | `claude/miadi-film/scripts/`, with the `scenes-to-timeline` skill | the Berceuse stringout placed from the finale's cue sheet equals today's hand-placed project, with no `--sections` typed. `verify_timeline.py` checks each guide within one frame of its cue |
| X4 | Hit points to the score: `scenes.json` or a saved project's guides into a display copy `<name>.hits.musicxml`, one `<direction>` per hit at its bar and beat | `miadi-film` (stdlib `ElementTree`) | the Berceuse's three scene cuts appear at bars 3, 15 and 27 of the display copy opened in MuseScore 4 on eury, and the source MusicXML is unchanged |
| X5 | A hand edit back to the ABC: two MusicXML exports compared bar by bar and part by part, the changed bars listed for the music seat to carry | jamai-core, with music21 added to the measuring venv | one note changed by hand in MuseScore is reported as one bar of one part, and nothing else |
| X6 | Ardour Locations from a cue sheet, named by `cue_id` | Episode 120's `editor-handoff.spec.md` writer | held, H4 |
| X7 | A passage or a take record that points to a cue by its id | Episode 120, phase P4 | held, with P4 |

## Order

X1 and X2 first: they turn the agreement JamAI and Nyro already practise into a file both can check. X3
next, so the film seat stops typing section names. X4 and X5 after, each on a person's request: X4 when
the composer wants to see the cuts, X5 the first time Gérico edits in MuseScore.

## Checks every part keeps

- Nothing it writes overwrites a file a person opened or saved (I5).
- Every second it writes is read from a MIDI, never from notation (I2).
- Its output names the render digest it was made from (I3).
