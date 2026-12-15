# How Prime Lyric Recorder works

[Start here for installation and recording](README.md) · Version 2.0.8

## Three signals, two network indicators

```mermaid
flowchart LR
    P["PRIME"] -->|"Aux 2 · local start"| R["Recorder"]
    M["ProPresenter"] -->|"Current slide via HTTP"| R
    R -->|"Save while PRIME is closed"| D[("PRIME library")]
    D -->|"Stored cues on reopen"| P
    P -->|"Network MIDI · item and slide"| M
```

**ProPresenter API IN** checks access to the current slide and playlist. Recorder polls ProPresenter. A reachable API with no active slide can still be healthy. A slide can stay on screen indefinitely without a timeout. The connection loop runs roughly every five seconds, independently of the faster recording loop.

**MIDI OUT** checks the CoreMIDI destination and participant about every two seconds. Green indicates route availability. The manual test sends two real messages and uses the API to confirm the resulting item and slide. If slide 1 is already showing, the result cannot prove a transition. There is no network MIDI input requirement.

The separate local destination **Prime Cue Recorder Start** receives note 119 on channel 1 from PRIME Aux 2. It establishes the recording clock. A healthy network does not verify this local route.

## Source map

Paths below are relative to the root of the source package.

| File | Responsibility |
| --- | --- |
| Sources/PrimeCueRecorder/App.swift | SwiftUI window, sidebar, recording and review screens, settings and setlist shift confirmation |
| Sources/PrimeCueRecorder/AppModel.swift | Main-actor observable state, song selection, connection polling, recording tasks, draft edits and PRIME restart |
| Sources/PrimeCueRecorder/CueList.swift | Row selection, keyboard shortcuts and single-cue controls |
| Sources/PrimeCueRecorder/PrimeStartMIDI.swift | Creates the local CoreMIDI destination and timestamps a note-on with positive velocity |
| Sources/PrimeCueRecorder/MIDIHealth.swift | Finds the outgoing session and peer, monitors availability and runs the slide 1 test |
| Sources/CueCore/ProPresenter.swift | HTTP requests, playlist items, current slide index and arrangement expansion |
| Sources/CueCore/WeekSetup.swift | Playlist matching, item selection and blank opener placement |
| Sources/CueCore/CueEngine.swift | Converts recorded clicks and explicit adjustments into section positions |
| Sources/CueCore/CueShift.swift | Maps stored cues back to seconds and applies timing shifts |
| Sources/CueCore/PrimeDB.swift | Library discovery, schema validation, effective tempo, cue serialization, backup and transactions |

DiskAccess.swift handles permission guidance. Demo.swift contains debug-only sample screens. Updates.swift and ReleaseNotes.swift handle update-related UI. The distributed build uses local signing.

## Follow a click from rehearsal to playback

1. **Arm.** AppModel.startRecording validates the selection and checks the Aux 2 start marker. Preparing a missing marker may require restarting PRIME. The ready, recording and review phases are independent of the waiting-for-PRIME save state.
2. **Establish zero.** PrimeStartMIDI captures the start using ContinuousClock. The existing blank slide is the initial observation. Advance events before the start signal are ignored. Start from the beginning and avoid pauses or jumps during the take.
3. **Observe.** The recording loop reads `/v1/presentation/slide_index`, then waits about 30 ms between iterations. The actual interval includes request and processing time. It detects changes in presentation ID and slide index. A sustained loss of API responses stops recording after more than 30 consecutive failures. Two changes between polls can be missed.
4. **Resolve slide numbers.** The API uses zero-based indices. Recorder uses one-based slides. The playlist arrangement supplies the ordered groups, including repetitions. A 31-slide Master can yield a 44-slide Full arrangement. Triggering the library presentation directly can switch arrangements. Advance the active playlist item during testing.
5. **Plan.** CueEngine.planExact subtracts the start time and adds only the operator’s requested nudge. Removed clicks are skipped. An invalid slide number or time clears the proposed plan to prevent a partial save.
6. **Write.** AppModel.writeRecording prepares the item selection and slide events. WeekSetup schedules the selector at the start and the blank opener normally 150 ms later, capped at halfway through the first playable section. PRIME reads the saved events when reopened.

### Why tempo matters

Recorder observes elapsed seconds. PRIME stores a section identifier and fractional progress within that section. PrimeDB reads the base tempo plus the selected version’s tempo shift.

```text
seconds  = observed time - start time + manual adjustment
beat     = seconds × effective BPM / 60
progress = (beat - section start beat) / section length in beats
```

At 64 BPM, a click 15 seconds after zero lands on beat 16. In a section starting at beat 8 and lasting 16 beats, the saved fraction is 0.5. With no playable sections, the engine uses elapsed seconds divided by song duration. Progress must be inside the song, and slide numbers must be 1–127.

Repeated labels and repeated section IDs are different. When a section ID is reused, its stored position may be ambiguous. CueShift can pin a moved cue at an edge. Review the preview and play through every occurrence after rearranging a song.

## Persistence and recovery

The app locates the newest matching PRIME library in the app container. It reads the editable song version from the setlist. The MIDI cue list lives in `multitrackVersion.midiCues`. Keep the right PRIME account and setlist selected.

- Presentation-only saves update the selector. Saving a take retains a matching selector and writes the slide cues. Saved cue edits use the selected version’s pending changes. The separate setlist shift can touch multiple versions.
- By default the Lyrics bus uses note 18 for the playlist item and note 19 for the slide. The channel is zero-based in code. Channel 0 corresponds to channel 1 in the UI. A local start marker alone does not count as recorded lyrics.
- PRIME may write its own database on quit. AppModel.saveWithPrimeRestart requests termination and waits up to 20 seconds. PrimeDB.modify refuses a live write while PRIME runs, checks the schema, creates a snapshot using `VACUUM INTO`, then wraps changes in `BEGIN IMMEDIATE` and `COMMIT`. An error rolls back the transaction.
- After a failed write Recorder attempts to reopen PRIME and offers **Retry Save**. Check the error first. Wait for the song duration to load before pressing Play.
- Backups are stored under `~/Library/Application Support/Prime Cue Recorder/PrimeBackups/`. Treat these files as private. Before any manual recovery, close both apps and preserve the current library and its SQLite sidecar files. Check the backup’s account and date.

## Verification

From the source root on macOS, run these focused checks with Python 3 and the Swift toolchain installed.

```sh
python3 Checks/assignments.py
python3 Checks/markers.py
python3 Checks/connections.py
python3 Checks/recovery.py
```

These scripts exercise extracted Swift routines and simulated failure paths. Checks/scope.py needs a compatible local test fixture and release build objects. It assumes the original rehearsal setlist and song names. No database ships with this project. Checks/checks.py generates a Swift probe that requires a configured Stage Tracks session.

For live acceptance, use a disposable song during rehearsal. Start with both apps closed, launch Recorder, verify both indicators, test slide 1 from another slide, record forward and backward transitions, save, reopen and play through the sequence. Move one lyric, save again, then verify all other timings. Test the setlist-wide write on a disposable library only.
