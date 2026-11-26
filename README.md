# PobooMacro

**A simple, FPS-independent macro tool for Geometry Dash 2.2091.**

PobooMacro lets you record, import, organize, and replay gameplay macros
through an easy-to-use in-game interface. Macros use the custom `.pm`
file format, keeping them easy to name, store, and share.

> **Compatibility:** This project targets Geometry Dash **2.2091**.
> Actual platform support depends on the mod build and the Geode/runtime
> environment. Check the release notes for the platforms supported by
> each build.

## Features

### 🎥 Record macros

-   Record gameplay inputs into a reusable macro.
-   Give each recording a custom name.
-   Save recordings as `.pm` files.
-   Keep your macros organized for later use.

### 📂 Import and manage macros

-   Import existing `.pm` macro files.
-   Load a saved macro when you want to replay it.
-   Use clear names to identify different attempts, routes, or sections.
-   Keep macro files separate from the mod's other data.

### ▶️ Replay macros

-   Play back a recorded macro in-game.
-   Use a straightforward interface to select and run a macro.
-   Designed to support consistent playback across different frame
    rates.

### ⚙️ FPS-independent timing

-   Built around timing that is not tied to one fixed FPS.
-   Intended to work across different FPS settings instead of requiring
    a recording and playback session to use the same frame rate.
-   Playback should account for timing changes introduced by supported
    speed-changing mods where possible.

### 🧪 Practice-mode support

-   Designed with Geometry Dash Practice Mode workflows in mind.
-   Useful for recording and replaying sections while practicing.
-   Behavior may depend on the game state and the specific macro.

### 🖥️ Easy in-game controls

-   Access macro controls from an in-game menu.
-   Record, import, select, and play macros without manually editing
    macro data.
-   Keep the workflow simple and accessible.

## Macro files

PobooMacro uses its own `.pm` extension.

Example filenames:

``` text
MyFirstMacro.pm
WavePractice.pm
DemonRun.pm
```

The `.pm` format is intended for PobooMacro recordings. Use the mod's
import option to load compatible files.

## Getting started

1.  Install a PobooMacro build that matches your Geometry Dash and Geode
    versions.
2.  Launch Geometry Dash.
3.  Open the PobooMacro interface in-game.
4.  Record a macro, or import an existing `.pm` file.
5.  Name and save your recording.
6.  Select a macro and use the playback control to run it.

## Project status

PobooMacro is intended to provide recording, importing, file management,
and macro playback in one simple mod. Compatibility and individual
playback behaviors should be confirmed against the specific release
build.

## Support and bug reports

When reporting an issue, include:

-   Geometry Dash version (target: `2.2091`)
-   Geode version
-   Platform and device
-   FPS setting
-   Whether Practice Mode was enabled
-   Whether another mod changes game speed
-   Steps to reproduce the issue
-   The relevant `.pm` file, if the issue is specific to one macro

## Disclaimer

PobooMacro is a community mod project and is not affiliated with or
endorsed by RobTop Games. Always follow the rules of the game, platform,
and communities where you use it.
