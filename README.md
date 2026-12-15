# Prime Lyric Recorder

**macOS · Version 2.0.8 · Build 20261214.9**

Advance the lyrics in ProPresenter as the singer sings. Prime Lyric Recorder remembers when each slide appeared and saves those changes as MIDI cues in the selected PRIME song. During the service, PRIME can run the slides with Recorder closed.

| Download | Contents |
| --- | --- |
| [Recorder-2.0.8.zip](Recorder-2.0.8.zip) | The tested macOS app, named **Prime Cue Recorder** in Finder |
| [Prime-Lyric-Recorder-2.0.8-source.zip](Prime-Lyric-Recorder-2.0.8-source.zip) | Swift package, complete sources, build template, checks and documentation |
| [How the code works](ARCHITECTURE.md) | Code map, signal flow, timing math, database writes and troubleshooting |
| [SHA256SUMS](SHA256SUMS) | SHA-256 checksums for both downloads |

## Before you start

This is a locally signed Apple silicon build. It is not notarized. macOS may block it or request access again after an update. Review the source before granting access. Full Disk Access covers protected files across your Mac.

**Recorder writes directly to PRIME’s local SQLite library.** Keep a separate verified backup and test with a non-production song first. An update to PRIME could change the database format. Never save, shift or erase during a service because Recorder quits PRIME to write changes.

1. Install PRIME and download the song. Put the intended presentation in the active ProPresenter playlist, with a blank first slide. Check the arrangement and the order of repeated sections.
2. Unzip the app and place **Prime Cue Recorder.app** in Applications. Open it on the PRIME Mac. In Settings, enter the ProPresenter computer and its configured network API port.
3. Set up the network MIDI route to the ProPresenter Mac. This build looks for a session named **Stage Tracks** with the participant **Cross Church Media (ProPresenter)**. Other installations must match these names or adapt the checks in MIDIHealth.swift. Set PRIME’s Lyrics output to that session on channel 1.
4. Configure ProPresenter to select a playlist item with note 18 and a slide with note 19. Velocity carries the number. Keep PRIME’s Aux 2 available for the local start signal.
5. During rehearsal, use **Check Connections** to test the selected item and slide 1. This changes the live presentation. Start on another slide so you can see the change.

## Record a song

1. Select the song in the sidebar. Verify **Presentation Item Number** against the current ProPresenter playlist. Item 4 means the fourth playlist position, even if the song appears second in PRIME.
2. Put ProPresenter on blank slide 1. Press **Record**, then play the song in PRIME from zero. Wait for the start signal before advancing lyrics.
3. Advance slides with the singer. Press **Stop** in Recorder and review the take.
4. Choose **Save Recorded Lyrics**. Recorder includes the item selection and blank opener automatically. A matching item cue is kept. **Save Presentation Number** is useful when you only want to save the assignment.
5. After PRIME reopens, play from the beginning. Verify the opening slide, first lyric, repeated sections and final slide.

To adjust one lyric, select it under **Saved Cues**, use the left or right arrow to move it by 0.25 seconds, then click **Save Cue Changes**. Use the song’s Move control for a group. The toolbar’s **Shift Lyric Cues** affects the entire setlist.

**Discard ALL and Record Again** drops the unsaved take. **Erase Cues** removes the selected song version’s saved MIDI cues, including its presentation assignment and any other MIDI cues. Review the confirmation carefully.

## Build from source

Unpack the source ZIP and open Terminal in the folder containing Package.swift. The tested environment is an Apple silicon Mac with macOS 15 or later and Swift 6.1 or compatible command line tools.

```sh
bash build.sh
codesign --verify --deep --strict ".build/Prime Cue Recorder.app"
```

The script verifies and extracts the archived app template, builds the Swift executable, updates the bundle metadata and signs the result locally. It leaves the installed app alone. The template supplies the icon and bundled Sparkle framework. Its older version number is expected. Use the completed app in .build, never the template itself.

To check the downloads, put both ZIP files and SHA256SUMS together and run `shasum -a 256 -c SHA256SUMS`. A fresh local build can have a different checksum.

This project is an independent integration. PRIME and ProPresenter are separate products and must be supplied by the operator.
