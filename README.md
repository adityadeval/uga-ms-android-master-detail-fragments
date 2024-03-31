# Country Explorer: Master/Detail Flow with Fragments (Android)

***Country Explorer*** is an Android app in Java that shows a list of six countries and the details of the selected one, built with fragments as a master/detail flow. In portrait the list and the details are separate screens; in landscape they sit side by side on one screen.

- **Course:** CSCI 6060 Mobile Software Development, University of Georgia (UGA), Spring 2024 (Project 3), part of my M.S. in Computer Science
- **Stack:** Java, Android SDK 34 (minSdk 24), Fragments, ListFragment
- **Team:** individual project

## Features

- **Splash screen:** a short introduction with a button that opens the list.
- **Country list:** Australia, Greece, India, Japan, the Netherlands and Sweden.
- **Details:** pictures and a text for the selected country; the text is read from a raw resource file.
- **Rotation:** landscape shows the list on the left and the details on the right, and the selected country is kept when the device is rotated.

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-splash.png" width="220" alt="Splash screen"><br><sub>Splash screen</sub></td>
    <td align="center"><img src="docs/screenshots/02-country-list.png" width="220" alt="Country list"><br><sub>Country list</sub></td>
    <td align="center"><img src="docs/screenshots/03-details.png" width="220" alt="Details: pictures"><br><sub>Details: pictures</sub></td>
    <td align="center"><img src="docs/screenshots/04-details-text.png" width="220" alt="Details: text"><br><sub>Details: text</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="4"><img src="docs/screenshots/05-landscape.png" width="560" alt="Landscape: list and details side by side"><br><sub>Landscape: list and details side by side</sub></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart TB
    S["SplashActivity"] --> M["MainActivity"]
    M --> L["CountriesListFragment<br/>(ListFragment)"]
    L -->|"portrait: start a second activity"| A["CountryInfoActivity"]
    A --> I["CountryInfoFragment"]
    L -->|"landscape: replace the fragment<br/>in the right-hand frame"| I
```

- **Two layouts for one activity:** `layout/activity_main.xml` holds only the list; `layout-land/activity_main.xml` adds a frame for the details. Android selects the file by orientation.
- **One fragment decides:** `CountriesListFragment` checks whether the details frame exists. If it does, it replaces the `CountryInfoFragment` in it with a fragment transaction; otherwise it starts `CountryInfoActivity`, which hosts the same fragment on its own screen.
- **State across rotation:** the index of the selected country is saved in `onSaveInstanceState` and restored when the fragment is recreated.

## Run it

1. Open the project in Android Studio (built with Hedgehog, Android Gradle Plugin 8.2.1).
2. Run it on an emulator or a phone with API 24 or newer, and rotate the device to see both layouts.

## Key takeaways

- A fragment is a reusable piece of a screen with its own lifecycle: the details are written once and shown in two different places.
- Android destroys and recreates the activity on rotation, so anything worth keeping has to be saved and restored explicitly.
- Resource qualifiers such as `layout-land` let the system choose the layout; the code only checks which views exist.

This app is a rebuild of [Country Info](https://github.com/adityadeval/uga-ms-android-country-info), the multi-activity version from the project before.
