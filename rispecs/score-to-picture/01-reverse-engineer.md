# 01 · Reverse-engineer: how music and picture meet today

Observed on eury on 2026-12-10 by the A4 seat `A4-orpheus-fork1-2612101301` (Nyro, iel), from the kit
at `301afbd`, Episode 120 (miadi-chronicle://120), the Studio Berceuse folders (`~/studio-berceuse/`, JamAI's
music desk and Nyro's film room of 2026-12-09/10) and jamai-core 0.5.0. Every file read was chosen by
Jev's read gate (`miadi-witness` 0.7.56). The receipt is in the seat's report.

## A · The film side

**A1.** `miadi-film`'s `scenes_to_kdenlive.py` writes one stringout per video: scenes in order, black between
them, a guide at each black and an empty A2 track named "Music (later)". `scenes.json` beside it holds each
scene's `source_in`, `source_out` and `timeline_at` in frames. The Berceuse stringout: 4 scenes, 30 fps,
180-frame blacks.

**A2.** The editing-room skill ends: "Bringing the music back into the room is the `miadi-music` package's
work and a later practice." No script of the plugin reads a music file or a cue.

**A3.** `place_music.py` (Nyro, 2026-12-09, `studio-berceuse/film-room/`) lays one music file on A2 scene by
scene, mutes A1, groups each scene's music with its picture, and names the guides from `--sections
"Intro,A,A′,Coda"` typed by hand. Its header: "scenes_to_kdenlive.py has no option for this (miadi-film
0.3.0)."

**A4.** The presentations film of 2026-12-10 (r6): `build.py` writes a Kdenlive project from `plan-r6.json`,
which carries JamAI's cue file; voices go on their `voice_at_s`, one guide per section.
`verify_presentations.py` renders with melt and checks each voice within one frame of its cue. A version is
opened for Jerry only after it passes (Sugi's rule).

**A5.** rise://jgwill/miadi-orchestration-kit/rispecs/agents-in-the-programs/03-specify.md S6: MuseScore 3 on
gaia gets `open`, `look`, `sound`, `raise`, `play`; "MuseScore has no remote interface measured here". The
`miadi-music` packages "render files and have no window to drive".

**A6.** Episode 120's data drawing (`rispecs/film-toolchain/film-production.erdf.json`) has `ScoreCue`
{`cue_id` "named as in film scoring (1M3); the same name labels its Ardour Location", `composition`,
`episode_path`}, with Episode 1–N ScoreCue and Passage N–M ScoreCue. Nothing writes one.

**A7.** Its foundation (`foundations/film-toolchain-file-formats/research/miadi-formats.md`, G5) lists what
a cue needs: "id, composition slug and section, source `.abc`, rendered file with sha256, in and out on the
music, and placement (take stem plus offset, or scene)". Principle 4 of the film-toolchain SPEC: records
hold seconds, each writer converts at the last step. Phase P4 places "the cue record beside `miadi-music`".

## B · The music side

**B1.** `miadi-music` 0.1.0 renders `score.abc → abc2midi → .mid → fluidsynth FluidR3_GM → .wav → .mp3` and
`score.abc → abcm2ps → .svg`. MusicXML is not in the chain. `miadi-music-video` installs no program yet.

**B2.** JamAI's music desk (`MUSIC-DESK.md`, measured the night of 2026-12-09):

- MuseScore 4's audio is not the track: the chord symbols play (353 notes instead of the 232 written,
  +3.2 dB). With them muted, notes land within 3 ms, but with other sounds, 13 dB lower, and a final chord
  that ends at 96.9 s instead of 100.08 s.
- MuseScore 3, from the MusicXML, drops the fermatas' time: 92.4 s.
- So the sound comes from the ABC copy. MuseScore shows the score (`.mscz` with the 26 chord symbols set to
  `<play>0</play>`). When Gérico edits by hand in MuseScore, JamAI reads the change through a MusicXML
  export, carries it into the ABC and mutes any chord that plays again.

**B3.** jamai-core's `musescore/VISION.md` (2026-11-17) names four routes into MuseScore. R2 is the file:
"write or edit the score as MusicXML … then let MuseScore read it". It covers what the live plugin cannot
place (`<harmony>`, `<slur>`, `<tied>`, `<wedge>`, `<repeat>`, `<ending>`, voices, `<grace/>`, `<clef>`).
Weakness: not live, and MuseScore-only settings can be lost through MusicXML.

**B4.** `jamai-musescore`: ABC reaches MuseScore through MIDI and loses chord symbols, lyrics, voice names
and the spelling of accidentals. Its converter exports `musicxml` and `mxl` among 14 formats. Live,
`saveScore {path}` wrote `.musicxml`.

**B5.** The Berceuse already exists as MusicXML 4.0 (`music/partition/berceuse-pour-jericho-finale.musicxml`):
4 parts, 28 bars, four rehearsal marks `Intro`, `A`, `A'`, `Coda`, three `<sound tempo>` (57, 50, 44), four
fermatas, 26 `<harmony>` and 26 `<words>` carrying the chord names (`i(add9)`, `bVImaj7`). Its rehearsal
marks are the cuts of the film room's `scenes.json` (`PISTES.md`).

**B6.** JamAI's cue file `r02-presentations-cues.json` is the cue record in practice, ahead of any
specification: `piece`, `bar_s` 3.157895, `bars` 52, `notes_end_s`, a `rule` sentence, and `sections` with
`section`, `first_bar`, `last_bar`, `start_s`, `end_s`, `prep_at_s`, `picture_at_s`, `prepare_from_s`,
`voice_at_s`, `voice_window_s`. Written by the generator `music/atelier/presentations.py`. Checked against the
MIDI: the first attack of each section within 3 ms of its cue (`LIVRAISON-r02.md`).

**B7.** In r02, tempo changes inside the piece made abc2midi's tempo track 20 s longer than the notes. The
render was cut 5 s after the last note (`LIVRAISON-r02.md`, known tool defect). A length read from the MIDI
track is wrong. The last note is the measure.

## C · Earlier MusicXML work

**C1.** jgwill/orpheus `x/672-midms4` (2025-03-11): MIDI read into a music21 stream and written with
`s.write('musicxml')`, assuming 4/4 at 120.

**C2.** jgwill/EchoThreads issue #813 (Orpheus Portal README, 2025-07-06): music21 chosen to parse, analyse and
generate MusicXML, MIDI and ABC. `JamaiCore/musescore/musescore_writer_orpheus.py` writes MusicXML through
music21 and opens MuseScore.

**C3.** music21 9.9.1 is installed in eury's system Python. It is not in `miadi-music`'s measuring venv:
`miadi-music python -c "import music21"` gives `ModuleNotFoundError`.

**C4.** The mightyeagle Hermes plugin catalog lists `music-listener` (JPeetz): audio to a multi-track MIDI,
a MusicXML score and a JSON of 8-bar sections. It listens to a recording. It does not place music on a
timeline.

**C5.** No mention of MusicXML in Episode 120, in jgwill/Miadi `foundations/`, `rispecs/` or `packages/`
(one comment in `ava8-measure/src/midi.ts`), in this kit, in jgwill/medicine-wheel or in jgwill/smcraft. The
Miadi Review service could not be searched from this account (`MIADI_REVIEW_TOKEN` unset): a review on
MusicXML, if one exists, was not read (H5 in `SPEC.md`).

## What the observations say together

The film side counts frames, the music side counts bars, and the translation between them is done by hand
in each seat: JamAI's generator writes seconds per section, Nyro types section names into
`place_music.py`, `build.py` reads JamAI's file. The cue file of B6 already works as the agreement between
the two seats. MusicXML already carries the section names (B5) and is the way a person's hand edit comes
back (B2). Nothing yet carries a picture's cut into the score.
