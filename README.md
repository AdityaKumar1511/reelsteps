# ReelSteps

ReelSteps is an open-source, self-hosted tool that turns a single screen recording into a narrated product demo video and a written step-by-step guide.

> **Project status:** Early development. This document describes the intended design. The features listed here are not yet implemented.

## Table of contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Scope of the first release](#scope-of-the-first-release)
- [Roadmap](#roadmap)
- [Privacy and data handling](#privacy-and-data-handling)
- [Contributing](#contributing)
- [License](#license)

## Overview

Producing a product demo usually involves recording, re-recording, editing, adding a voiceover and then writing documentation separately. When the product changes, much of that work has to be repeated.

ReelSteps aims to reduce this to one recording. The user performs a task while explaining it aloud. The system captures the screen, audio and interaction events, then uses them to produce both the video and the guide.

## Features

All features are planned.

| Feature | Description |
|---|---|
| Screen capture | Browser extension that records the screen, microphone and click events |
| Transcription | Converts spoken narration into timestamped text |
| Script refinement | Uses a language model to remove filler and improve clarity |
| AI voiceover | Generates new narration aligned with on-screen actions |
| Automatic zoom | Focuses the frame on each interaction |
| Captions | Generates captions from the final script |
| Written guide | Produces numbered steps with screenshots, exportable as Markdown |

## Architecture

```mermaid
flowchart TD
    A[Browser extension] -->|Video and audio| B[Transcription]
    A -->|Click events and screenshots| D[Step builder]
    B --> C[Script refinement]
    C --> E[Voice synthesis]
    C --> D
    E --> F[Video renderer]
    A -->|Video| F
    D -->|Zoom timings| F
    F --> G[Demo video - MP4]
    D --> H[Guide - Markdown]
```

### Processing pipeline

1. **Capture.** The extension records the session and logs each click with its timestamp, position and target element.
2. **Transcribe.** Narration is converted to text with timestamps.
3. **Refine.** The transcript is rewritten into concise sentences, each linked to a segment of the recording.
4. **Synthesize.** A voice model generates audio for each sentence.
5. **Align.** Video segments are extended or trimmed to match the length of the new audio.
6. **Render.** Zooms, captions and audio are composed into the final video.
7. **Document.** Click events and script segments are combined into a written guide.

## Technology stack

| Layer | Planned choice |
|---|---|
| Recorder | Chrome extension (Manifest V3) |
| Web application | Next.js and TypeScript |
| Database | PostgreSQL |
| Speech to text | Whisper, hosted on Groq or local through whisper.cpp |
| Language model | Hosted on Groq or local through Ollama |
| Text to speech | Kokoro or Piper |
| Video processing | FFmpeg |

Model providers are intended to be configurable, so that hosted and local options can be swapped without code changes.

## Scope of the first release

**Included:** recording, transcription, script refinement, AI voiceover, click-based zoom and MP4 export.

**Deferred:** written guide export, captions, translation, avatars and a timeline editor.

## Roadmap

| Phase | Goal |
|---|---|
| 1 | Capture screen, audio and click events |
| 2 | Transcribe and refine narration |
| 3 | Generate voiceover and align it with video |
| 4 | Apply zoom and export MP4 |
| 5 | Add captions and written guide export |

## Privacy and data handling

Screen recordings can contain sensitive information. The project intends to support a fully local mode in which recordings, transcripts and audio stay on the user's machine. When a hosted provider is configured, the relevant audio or text is sent to that provider.

Avoid recording passwords, access tokens or personal data.

## Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
