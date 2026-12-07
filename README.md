# AI Short Video Auto-Editor (working title)

Drop your raw footage into a folder and get an edited vertical short (9:16) with captions. The tool exports both a finished MP4 and an editable project for Premiere Pro or DaVinci Resolve, from one shared edit file.

> This repository is a showcase. It contains no source code.

[日本語](README.ja.md)

## The problem

- Turning a talking-head recording into a short means cutting, captioning, zooming, and adding sound effects and music by hand. It takes time.
- Most auto-editing tools stop at an MP4. Editors and clients can't easily make changes afterwards.
- This tool does both "finish it for me" and "hand it over in a form I can still edit" with a single engine, not two separate systems.

Who it's for: solo creators who publish shorts regularly, and video editors who deliver Premiere projects to clients (the author is one of them).

## What it does

- Prep: converts variable-frame-rate phone footage into constant-frame-rate working files. Originals are never overwritten.
- Transcription: splits speech at silences and transcribes on the device.
- Retakes: detects restarted sentences and drops them automatically. Dropped parts stay in the data, so they can be restored without re-analysis.
- Captions: page breaks tuned for Japanese, emphasized words, and chapter cards.
- Framing: zooms, horizontal reframing that follows the speaker's face, and captions that move out of the way of faces.
- Sound: places sound effects and background music, and normalizes loudness for streaming platforms.
- B-roll: takes stock clips and photos you downloaded, assigns them to lines, and times the peak of motion to the emphasized word.
- Export targets
  - Finished MP4 (1080x1920, 30 fps)
  - Premiere Pro: timeline (FCP7 XML), captions (SRT) and transparent overlay clips. Captions and titles are delivered as editable elements, not burned in.
  - DaVinci Resolve: FCPXML and captions
  - CapCut: MP4 and SRT (only what CapCut officially imports)
- Self-check: compares duration, cut count, caption count, loudness and referenced files automatically. Effects that can't be carried into an editor are listed as "unsupported" in a report and as timeline markers.

## How it works

- Everything revolves around one shared edit file with two layers. The "meaning layer" says which sentence appears in which section and which word is emphasized. The "time layer" holds tracks, clips and frame-accurate timing. Every exporter reads only the time layer.
- How AI is used: an AI coding agent in the conversation writes the meaning layer (caption text, emphasized words, structure). Code then builds the time layer deterministically. With no AI at all, rules alone still produce a plain edit.
- Stack: TypeScript (Node.js), Remotion (rendering), FFmpeg, whisper.cpp (on-device transcription), zod (schema and validation for the edit file)
- Self-tests: 106 (as of December 4, 2026)
- Import confirmed in: Premiere Pro 2026 and 2027, DaVinci Resolve 21

## Design decisions

- One engine, switchable outputs. The MP4 and the editor project are never separate systems.
- All timing is stored as whole frames, to remove drift at the source.
- Anything an editor can change is not burned in. Effects that can't be carried over (such as color grading) are flagged, not hidden.
- AI writes the words; code never invents text. Cutting whole sentences is only suggested; a person decides.
- Licenses for footage and fonts are recorded per project. Caption fonts use an open license (Noto) that allows commercial use.

## Status (December 2026)

- Fully automatic vertical MP4 and exports for Premiere, Resolve and CapCut are implemented.
- Tested on the author's own footage, including export and import into editors.
- Remaining: checking real stock footage visually, color correction (not started), and verifying two background-music tracks inside the editors.

## Demo

The finished short (27.8 seconds, sound on). Click the image to open the MP4.

[![The finished short](images/02-finished-short-poster.jpg)](images/02-finished-short.mp4)

Self-check results after export

![Self-check results](images/03-self-check.png)

Frames before and after each cut point

![Cut points](images/04-cut-points.png)

## Plans with Grok (planned, not built yet)

1. Make the meaning-layer writer swappable, have Grok (via the xAI API) propose caption text and emphasized words, and compare them with the current writer. The tool currently calls no external API, so whether to add one is still open.
2. Show frames of the exported MP4 to Grok's image understanding, and have it point out captions that overflow, captions covering faces, and differences from a reference style. This is a second pair of eyes after the automatic checks; a person makes the final call.
3. Suggest opening lines (hooks) based on what people are talking about on X. [Unverified: I have not checked how far Grok can do this.]
