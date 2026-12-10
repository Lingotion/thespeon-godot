# CHANGELOG
All notable changes to this package will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

# [0.1.0] - 2026-10-13
First public beta of Lingotion Thespeon for Godot 4.4+, on Windows x64, Linux x86_64 and Apple Silicon macOS. Synthesis runs on the CPU. Current limitations are listed in [known-issues.md](https://github.com/Lingotion/thespeon-godot/blob/v0.1.0/known-issues.md).

## Added
* The `Thespeon` node, which synthesizes speech either as a `ThespeonAudioStream` that plays in any `AudioStreamPlayer` while it is being generated and can be cancelled, or as a complete WAV.
* `ThespeonInput` describes what to say, split into segments that can each have their own language, emotion, speed and loudness, and can be converted to and from JSON.
* Emotion, speed and loudness can change from the start to the end of a segment, and emotions can be blended with weights.
* Segments can be marked as IPA to control the pronunciation exactly.
* Sample-request markers (◎) in the text report where they fall in the audio through `samples_requested`, to sync game events with the speech.
* Characters and languages can be preloaded ahead of time so that the first line starts quickly.
* A Lingotion Thespeon dock in the editor that imports `.lingotion` packs and lists and deletes the installed characters and languages, with `ThespeonImporter` for doing the same from scripts.
* Class reference for every Thespeon class in Godot's built-in help.
* A demo scene to get started with.
