# Score to picture: the MusicXML layer of the film editor

What lets a composer's score and an editor's timeline be edited as one work in the editor of Episode 120
(miadi-chronicle://120): a cue sheet both seats share, MusicXML as the score's side of it, Kdenlive guides
as the picture's side. Reverse-engineered in `01-reverse-engineer.md`, intent in `02-intent.md`, build order
in `03-export.md`. Drawings: `score-to-picture.sysdf.json` and its members. Proposed 2026-12-10, not decided.

Capability: none yet. It becomes `miadi-capability://jgwill/miadi-orchestration-kit/score-to-picture` when the
first part of `03-export.md` is built.

## The entities

| entity | what it is | where it lives |
|---|---|---|
| Piece | one work of music, by its composition slug | `berceuse-pour-jericho`, `presentations` |
| ScoreSource | the ABC copy, the only source of the sound | `music/versions/rNN-<name>/rNN-<name>.abc` |
| Render | one version's MIDI, WAV and MP3, each with its sha256 | beside the ABC |
| BarOnset | the second at which one bar starts in one render, read from its MIDI | in the cue sheet |
| Section | a named range of bars | rehearsal mark in MusicXML, cue sheet, guide |
| ScoreCue | one section's cue, the `ScoreCue` of Episode 120's drawing | in the cue sheet |
| CueSheet | the file both seats read: sections, bars, seconds, the render's digest | `rNN-<name>.cues.json` beside the render |
| ScoreExchange | a MusicXML file of the piece: a person's export after a hand edit, or a display copy written for them | `music/partition/`, `*.hits.musicxml` |
| HitPoint | a picture time the music meets: a scene cut, a black, a guide | from `scenes.json` or the project's guides |
| EditProject | a Kdenlive project | the film room |
| Placement | one cue sheet placed on one project: the render on A2, guides per cue | inside the project, as its notes and guide comments |
| Guide | a Kdenlive guide written from a cue or read as a hit point | in the project |

## Invariants

**I1 · One source of sound.** The ABC copy and the render chain make the track. A MusicXML file never feeds
the audio of a film. Measured reason: `01` B2.

**I2 · Seconds come from the heard render.** Every second in a cue sheet is read from the render's MIDI:
tempo events and note onsets, fermatas and ritardandi included. Notation gives bars, never seconds. The piece
ends at its last note, not at its MIDI track's length (B7).

**I3 · A cue sheet belongs to one render.** It names the render's sha256. A new render makes a new cue sheet.
A placement names the cue sheet it used, so a project built on an older render can be found.

**I4 · Names travel unchanged.** A section's name is the rehearsal mark in the MusicXML, the `section` of the
cue sheet, the first words of its guide's comment, the name of its Ardour Location and the cue a passage
points to.

**I5 · A proposal is a new file.** A display copy, a placed project or a carried ABC is written as a new file
while its program is closed. A person's own MusicXML export is read and never written over.

## Three movements

### M1 · Score to picture

1. The music seat renders version rNN from its ABC (`miadi-music-render`, `jamai-render`).
2. It reads each bar's onset from the render's MIDI and the sections from the ABC or the MusicXML rehearsal
   marks, and writes `rNN-<name>.cues.json` (schema below).
3. It checks the cue sheet against the MIDI: the first attack of each section within 3 ms of its cue, as
   JamAI's `outils/attaques.py` does today.
4. The film seat places the cue sheet on a new project: the render on A2 from 0, one guide per cue named by
   its section, a marker per voice cue. The project's notes name the cue sheet and its render digest.
5. The film seat verifies the render of the project: each guide within one frame of its cue, the A2 clip's
   sha256 equal to the cue sheet's. Opened for the person only after that (Sugi's rule, `01` A4).

### M2 · Picture to score

1. The film seat reads the hit points: scene cuts from `scenes.json`, or guides from the project the person
   saved.
2. Each hit point becomes seconds (frame ÷ fps), then bar and beat through the current cue sheet's onsets.
3. The film seat writes a display copy of the score, `<name>.hits.musicxml`, with each hit point as a
   `<direction>` in its bar: `<words>` reading `hit · scene 3 · 44.233 s`, placed by `<offset>` in divisions.
4. The composer opens the display copy in MuseScore and sees the picture's cuts at their bars. The hit
   points also go to the composer's generator as JSON, the way `presentations.py` takes `--nyro 10`.

### M3 · A hand edit back to the sound

1. The person edits in MuseScore and saves. The music seat exports MusicXML from what they saved
   (`jamai-musescore --export musicxml`, or live `saveScore`).
2. It compares the export with the previous exchange bar by bar and part by part, and lists the bars that
   changed.
3. It carries those bars into the ABC copy, mutes any chord symbol that would play (guard G1 of
   `MUSIC-DESK.md`), and renders rNN+1. M1 follows.

## The cue sheet, `miadi.cue-sheet.v1`

The fields of JamAI's r02 file keep their names, so `build.py` and `verify_presentations.py` keep reading
it. Four blocks are added: `schema`, `render`, `onsets`, `made_by`, and a `cue_id` per section.

```json
{
  "schema": "miadi.cue-sheet.v1",
  "piece": "presentations",
  "version": "r02",
  "render": {"mp3": "r02-presentations.mp3", "mp3_sha256": "546d79fc…", "midi": "r02-presentations.mid", "midi_sha256": "…"},
  "source": {"abc": "r02-presentations.abc", "abc_sha256": "…", "musicxml": null},
  "bars": 52,
  "notes_end_s": 167.733,
  "bar_s": 3.157895,
  "onsets": [{"bar": 1, "s": 0.0}, {"bar": 2, "s": 3.158}],
  "rule": "picture_at_s: the arrival chord, cut there; voice_at_s: one bar later; …",
  "sections": [
    {"cue_id": "1M2", "section": "Nyro", "first_bar": 6, "last_bar": 19, "start_s": 16.093, "end_s": 60.607,
     "picture_at_s": 16.093, "prepare_from_s": 6.316, "voice_at_s": 19.251, "voice_window_s": 31.579, "prep_at_s": 50.83}
  ],
  "made_by": {"seat": "A1-…", "tool": "presentations.py", "at": "2026-12-10T…"}
}
```

- `onsets` has one entry per bar and is the time truth (I2). `bar_s` stays for readers that need it and
  holds only while the tempo is constant.
- `start_s` of a section is the onset of its `first_bar`. `end_s` is the onset of the next section's first
  bar, or `notes_end_s` for the last.
- Mark fields (`picture_at_s`, `voice_at_s`, `prepare_from_s`, `prep_at_s`) are optional. A piece with no
  voices has none.

## MusicXML 4.0, field by field

| cue sheet | MusicXML 4.0 | ABC |
|---|---|---|
| `section` at `first_bar` | `<direction><direction-type><rehearsal>` in that `<measure>` | the generator's section table, or a `"^Nyro"` annotation |
| bar | `<measure number>` | bar count |
| tempo | `<sound tempo>` with `<metronome>` | `Q:` and `[Q:]` |
| fermata | `<fermata>`: its length comes from the MIDI only (I2) | `H` |
| hit point | `<direction><direction-type><words>` with `<offset>`, in the display copy only | none |
| chord name shown | `<harmony>` and, in the Berceuse, `<words>` | `"Am"` with `%%MIDI gchordoff` |

Writing a `<direction>` into a measure is plain XML: stdlib `ElementTree`, as `place_music.py` writes
Kdenlive's XML. Comparing two exports bar by bar (M3) reads pitches, durations and voices: music21, the
library Guillaume's Orpheus work chose (`01` C1, C2), installed in eury's system Python and not yet in
`miadi-music`'s venv (C3).

## Creative Advancement Scenario: a breath after Nyro

In r6, Nyro's voice ends 1.9 s before the guitar cadence that announces JamAI, the shortest breath of the
film (`LIVRAISON-r02.md`). Jerry watches it and asks for more room there. Nyro, in the film seat, moves the
JamAI guide one bar later in a new variant of the project and writes the hit point into
`presentations.hits.musicxml`: bar 21, beat 1. JamAI opens the display copy in MuseScore, sees the hit one
bar after the arrival chord, adds one bar before the guitar cadence in the ABC and renders r03. Its cue sheet
`r03-presentations.cues.json` measures every bar from the r03 MIDI, keeps the section names, and passes the
3 ms check. Nyro places r03 on `presentations-r7.kdenlive`: guides named Intro, Nyro, JamAI, Sugi, Gratitude,
Coda, each within a frame of its cue, the A2 clip's digest equal to the cue sheet's. The project opens on
Jerry's screen with one more bar of breath after Nyro, and the score in MuseScore shows the same bar.

## Held questions

| | question | who settles it |
|---|---|---|
| H1 | The cue id: film scoring's `1M1` (reel, music number), the section name, or both as proposed here | Jerry and Guillaume |
| H2 | Where the cue sheet writer lives: jamai-core (`gmusic1007/jamai-core`, the music seat's tools) or `miadi-music` in this kit. Proposed: the schema and its validator here, the writer in jamai-core, the reader in `miadi-film` | Jerry for jamai-core, Guillaume for the kit |
| H3 | Whether MuseScore 4 plays `<harmony>` read from a MusicXML file, as it did from the `.mscz` (B2). Measured on the `.mscz` only | the music seat, on eury with `xvfb-run`, the way B2 was measured |
| H4 | When the cue sheet also writes Ardour Locations (Episode 120's `editor-handoff.spec.md`) | Guillaume, with phase P3 |
| H5 | Settled 2026-12-10: no Miadi review holds MusicXML research. Searched with a review token for `musicxml`, `music xml`, `musescore`, `music21`, `score cue`, `sheet music`, `film score`; the one hit ("sheet music", review 23317c2d-f317-4865-90de-ad62eaaa76a1) is JamAI's ABC and PNG pipeline. Guillaume's earlier work is C1 and C2 | settled |
