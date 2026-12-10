# score-to-picture

The MusicXML layer of the film editor of Episode 120 (miadi-chronicle://120): a cue sheet that the music
seat and the film seat both read, measured from the render that is heard, so that a score and a timeline are
edited as one work. Asked by Guillaume on 2026-12-10, after the presentations film Jerry made that day with
JamAI's music and Nyro's film room.

## Desired outcome

A cut moved in Kdenlive appears in the score at its bar and beat. A bar changed in MuseScore or in the ABC
reaches the timeline as new cues under the same names. Every guide says which section, which bars and which
render it came from.

## Files

| file | what |
|---|---|
| `01-reverse-engineer.md` | how music and picture meet today: the film side (A), the music side (B), earlier MusicXML work (C) |
| `02-intent.md` | desired outcome, current reality, qualities, boundaries |
| `SPEC.md` | the entities, five invariants, three movements, the cue sheet schema `miadi.cue-sheet.v1`, MusicXML field by field, a scenario, held questions H1–H5 |
| `03-export.md` | parts X1–X7, where each is built and when it is done |
| `STATUS.md` | what exists |
| `score-to-picture.sysdf.json` | the system: `score-to-picture.erdf.json` (12 entities, 16 relations), `cue-sheet.smdf.json`, `a-breath-after-nyro.sqdf.json` |

## Acceptance

- `check_system` on `score-to-picture.sysdf.json`: 0 errors, 0 warnings, the scenario accepted.
- Each part of `03-export.md` passes its check on the Studio Berceuse material.

Related: Episode 120's `rispecs/film-toolchain/` (ScoreCue, phase P4),
rise://jgwill/miadi-orchestration-kit/rispecs/agents-in-the-programs/03-specify.md, jgwill/miadi-orchestration-kit#168,
jgwill/miadi-orchestration-kit#130, jamai-core `musescore/VISION.md`.
