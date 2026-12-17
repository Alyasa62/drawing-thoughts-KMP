# Drawing Thoughts

A whiteboard app with an infinite canvas, for Android and desktop. Both run from the same Kotlin Multiplatform code, UI included.

It is on [Google Play](https://play.google.com/store/apps/details?id=com.yasadevs.drawingthoughts).

<img src="https://alyasa62.github.io/assets/images/project-drawing-thoughts-ui.png" width="260" alt="Drawing Thoughts on Android">

## What I built

- Pen, highlighter, laser pen, eraser, text, images, and shapes from plain lines to stars and hexagons
- Pan and zoom, with a minimap so you don't get lost on a big canvas
- Select, move and resize anything after drawing it
- Undo and redo, up to 50 steps
- Folders, each with its own background (dots, grid, lines or blank)
- Export to PNG, either the whole canvas or only what is on screen

Drawings are saved in a local Room database. The app does not need internet.

## Stack

Kotlin 2.1, Compose Multiplatform, Room (KMP), Coroutines and StateFlow, FileKit. GitHub Actions for builds.

## How to run

You need JDK 17 and Android Studio. On Windows use `gradlew.bat` instead of `./gradlew`.

```bash
# Android
./gradlew :composeApp:assembleDebug

# Desktop
./gradlew :composeApp:run
```

The desktop build is broken on main right now, since the text wrapping change. Android is fine. To run it on desktop, check out `ac36610`, the last commit where it builds.

Most of the code is in `composeApp/src/commonMain`. `androidMain` and `jvmMain` only have the platform parts, like the database path and saving images.
