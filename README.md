# thespeon-godot
[![Latest release](https://img.shields.io/github/v/release/Lingotion/thespeon-godot?sort=semver&style=flat)](https://github.com/Lingotion/thespeon-godot/releases/latest)
<a target="_blank" href="https://discord.gg/9f2HFyu5gF"><img src="https://dcbadge.limes.pink/api/server/https://discord.gg/9f2HFyu5gF?style=flat" alt="Join our Discord server" /></a>

**Capture the Art of Acting!**

**Lingotion Thespeon** is an acting engine that puts real actors in your game, using licensed clones. It captures how a line is performed, not just the sound of a voice, and performs it in real time on the player's device.

This addon brings Thespeon to Godot 4.4+. Your characters deliver their lines with emotion while the game runs, fully offline, with no cloud costs or per-line fees.

Every character is a licensed clone of a real actor's performance. Our actors keep control of their performances and earn royalties when their characters are used. Thespeon is built on derivative machine learning, not generative AI: it does not invent a new voice, it derives each line from the actor's licensed performances.

This is a public beta, so nothing in this repository can be considered stable yet. Limitations are listed in [known-issues.md](./known-issues.md), and changes in [CHANGELOG.md](./CHANGELOG.md). Please report issues on the [Issues page](https://github.com/Lingotion/thespeon-godot/issues) or in the Support section of the [Lingotion Discord](https://discord.gg/9f2HFyu5gF).

## Features

* Runs on the player's device, fully offline: no servers, no cloud costs, no per-line fees
* Performances stream into any `AudioStreamPlayer` while they are being generated, or are written to a WAV file
* Emotions that can be blended and can change over a line, along with speed and loudness
* Syncing game events with the performance
* Custom pronunciation with IPA notation
* Number and ordinal pronunciation
* An editor dock for importing and managing characters and languages
* Windows x64, Linux x86_64 and Apple Silicon macOS; runs on the CPU

## Getting started

1. Sign up in the Lingotion developer portal and download the `.lingotion` files for your characters. The [portal guide](https://github.com/Lingotion/.github/blob/main/profile/portal-docs/get-started-webportal.md) walks you through it.
2. Download `lingotion-thespeon-godot-<version>-<platform>.zip` from the [latest release](https://github.com/Lingotion/thespeon-godot/releases/latest) and extract it at the root of your Godot project.
3. Restart the editor.
4. Enable **Lingotion Thespeon** under **Project > Project Settings > Plugins**.
5. Import your `.lingotion` files from the **Lingotion Thespeon** dock.

The demo scene and script in the `demo` directory show how to synthesize speech from GDScript, and every Thespeon class is documented in Godot's built-in help.

## Building from source

```
git submodule update --init --recursive
cmake -S . -B build [-DGODOT_PROJECT_DIR=path/to/project]
cmake --build build --config Debug --target thespeon_gdextension
```

On Linux and macOS, configure with `-DCMAKE_BUILD_TYPE=Debug` and leave out `--config Debug`.
With `GODOT_PROJECT_DIR` set, the build copies the addon into `addons/lingotion-thespeon/` in that project. 

## Documentation

The editor help comes from `doc_classes/*.xml`, which is compiled into the extension and will show up in the Godot local docs. After you change the bound API, regenerate the XML from a project that has the new build, then fill in the empty descriptions:

```
godot --headless --doctool path/to/this/repo --gdextension-docs
```

## Packaging

```
cmake --build build --config Debug --target package_addon
```

This writes `dist/lingotion-thespeon-godot-<platform>.zip`. Build each platform on that platform. To ship extra files, list them in `release-files.txt`.

## How this repository is made
This repository is published from Lingotion's internal development repository by our release pipeline. Each release lands here as one commit with its own tag, and documentation fixes can land between releases. Anything changed here directly is replaced by the next release, so we can't accept pull requests in this repository. Please report issues on the [Issues page](https://github.com/Lingotion/thespeon-godot/issues) or in the Support section of the [Lingotion Discord](https://discord.gg/9f2HFyu5gF) instead.
