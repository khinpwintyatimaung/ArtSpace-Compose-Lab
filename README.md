# Art Space — Jetpack Compose Lab Demo

A teaching demo I prepared as **Teaching Assistant for Mobile Application Development** at Albukhary International University. It is the reference solution I used in Android Studio lab sessions to show students how to build an interactive Jetpack Compose app step by step.

The app is a simple art gallery: it shows one artwork at a time with its title, artist and year, and lets the user move through the collection with **Previous** and **Next** buttons.

## What This Demo Teaches
| Concept | Where it appears |
|---|---|
| **Data modelling** with a Kotlin `data class` | `Artwork(imageResId, title, artist, year)` |
| **State in Compose** with `remember { mutableStateOf() }` | `currentIndex` in `ArtSpaceApp()` |
| **State hoisting**: stateful parent, stateless child | `ArtSpaceApp()` passes data and callbacks to `ArtSpaceScreen()` |
| **Event handling** with button callbacks | Previous / Next buttons |
| **Wrap-around navigation** with modulo arithmetic | `(currentIndex + 1) % artworks.size` |
| **Layouts** with `Column`, `Row`, `Spacer` and modifiers | `ArtSpaceScreen()` |
| **Image resources** | `res/drawable/artwork_1–4.jpg` |
| **Previews** in Android Studio | `ArtSpacePreview()` |

## Features
- Gallery of 4 sample artworks (fictional titles and artists for teaching)
- Artwork image, title, artist and year
- Position indicator ("2 of 4")
- Previous / Next buttons that wrap around at both ends
- Material 3 design

## Tech Used
Kotlin · Jetpack Compose · Material 3 · Android Studio · Gradle (Kotlin DSL)

## How to Run
1. Clone the repository and open it in **Android Studio**.
2. Let Gradle sync.
3. Run on an emulator or device with **Android 8.0 (API 26)** or later.

## Lab Exercises (Extensions for Students)
1. Add two more artworks to the list.
2. Disable the Previous button on the first artwork instead of wrapping around.
3. Move the artwork text into `strings.xml` so the app can be translated.
4. Add a swipe gesture to change artworks.

## Author
**Khin Pwint Yati Maung** — Teaching Assistant, Mobile Application Development, School of Computing and Informatics, Albukhary International University
