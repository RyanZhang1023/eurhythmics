# Eurhythmics Rhythm Studio

A desktop practice app written in **Python and PyQt5**.
<img src="docs/images/sight-reading.png" alt="Sight reading mode" width="800">
## Run

Python 3.10 or later is required. Run the commands below from the project folder. If PyQt5 is already installed in your Python environment, skip the installation command.

### Windows

```powershell
python -m pip install -r requirements.txt
python main.py
```

Alternatively, double-click **Start Rhythm Studio.bat**. The launcher uses Python 3.10 from its standard per-user installation location if available, otherwise the Windows Python launcher (`py`).

### macOS

Open Terminal in the project folder and run:

```bash
python3 -m pip install -r requirements.txt
python3 main.py
```

The `.bat` launcher is Windows-only; use the Terminal commands on macOS. The app uses cross-platform PyQt5 code, but has only been tested on Windows so far.

## Practice

- **Sight reading:** choose individual rhythms, a time signature, 1–32 bars, tempo, and optional ties. Start to see a randomized score. Use the metronome, change tempo, play the answer, randomize again, or exit to setup.
- **Melodic dictation:** choose rhythms, meter, bars, ties, and a tempo range. Each question picks a new melody, key, and tempo, and plays automatically. Write on paper, replay, reveal the score, or move to the next question. Replays preserve the original question exactly.
- Enable a one-bar count-in in setup. Sight reading can include metronome clicks mixed into the answer; the standalone metronome loops a complete bar with an accented downbeat.

## Rhythm vocabulary

Choose **Binary** or **Ternary** in Practice settings for either sight reading or dictation. An exercise uses only the selected family; binary and ternary patterns cannot be mixed. Your rhythm selections and meter are remembered separately for each family while the app is open.

All 45 units are individually selectable and previewed in notation:

| List | Units |
| --- | --- |
| Binary 1 — five patterns | Half; quarter; two eighths; three eighth-note triplets; four sixteenths |
| Binary 2 — eight patterns | Dotted quarter + eighth; dotted quarter + two sixteenths; eighth + dotted quarter; two sixteenths + dotted quarter; eighth + quarter + eighth; two sixteenths + quarter + eighth; eighth + quarter + two sixteenths; two sixteenths + quarter + two sixteenths |
| Binary 3 — five patterns | Eighth + two sixteenths; two sixteenths + eighth; sixteenth + eighth + sixteenth; dotted eighth + sixteenth; sixteenth + dotted eighth |
| Ternary 1 — fourteen patterns | Dotted half; dotted quarter; three ordinary eighths (not a triplet); quarter + eighth; eighth + quarter; two sixteenths + two eighths; eighth + two sixteenths + eighth; two eighths + two sixteenths; eighth + four sixteenths; four sixteenths + eighth; two sixteenths + eighth + two sixteenths; six sixteenths; quarter + two sixteenths; two sixteenths + quarter |
| Ternary 2 — thirteen patterns | Dotted eighth + sixteenth + eighth; dotted eighth + sixteenth + two sixteenths; eighth + dotted eighth + sixteenth; two sixteenths + dotted eighth + sixteenth; sixteenth + dotted eighth + eighth; sixteenth + dotted eighth + two sixteenths; eighth + sixteenth + dotted eighth; two sixteenths + sixteenth + dotted eighth; sixteenth + eighth + sixteenth + eighth; sixteenth + eighth + sixteenth + two sixteenths; eighth + sixteenth + eighth + sixteenth; two sixteenths + sixteenth + eighth + sixteenth; sixteenth + two eighths + sixteenth |

Both ternary lists require **3/8, 6/8, 9/8, or 12/8**. Selecting Ternary initially sets 6/8; the numerator advances in threes and the denominator stays at 8. Its three eighths are ordinary beamed eighth notes without a triplet marking. The dotted half lasts two dotted-quarter beats; every other ternary unit lasts one. In List 2 alternatives, a pair replacing an eighth shares a secondary beam, separated from an adjacent standalone sixteenth. Previews and generated scores preserve these groupings.

Each unit stays intact inside a bar. Generation uses exact integer arithmetic and checks that each bar can be filled before starting. Patterns too long for the chosen meter are skipped. For example, 3/8 works with ternary units but cannot be filled by the binary units, and dotted halves alone cannot fill 3/8 or 9/8. The app explains incompatible selections instead of adding rhythms outside the lists.

Ties join only the final note of one unit to the first note of the next, including across barlines and score systems. Tied notes share a pitch and play as one sustained sound. When enabled, ties appear at random boundaries, with at least one if a boundary exists.

The tempo number always measures **quarter notes per minute**. The metronome clicks the denominator unit in simple meters and dotted quarters in 3/8, 6/8, 9/8, and 12/8. Dictation chooses among all 15 conventional major and 15 natural-minor key signatures, with notes in C4–A5. The reveal includes the key signature, tempo, beams, dots, triplets, and ties.

Audio is synthesized locally as WAV and played through Qt Multimedia. No MIDI configuration, soundfont, or network connection is needed. Dictation is self-checking with paper transcription; it does not grade microphone input or typed answers.

## Checks

Core rhythm and audio tests need only Python:

```powershell
python -m unittest discover -v
```

An optional PyQt5 interface check is available with:

```powershell
python tests/gui_smoke.py
```

It exercises setup, score rendering, reveal, tempo changes, regeneration, and exit without audible playback, and saves previews under `test-output/`.

`python tests/playback_smoke.py` also checks real Qt audio loading, replay, metronome looping, and cancellation with the audio output muted.
