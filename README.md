<h1 align="center">Soundtrap For Education - Classroom Music Studio for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2ea44f?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Soundtrap For Education - browser music studio, classroom collaboration, student recording, music education</i></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtrap For Education on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Install Now</h2>

<p align="center">
  <a href="https://pandeyyong85.github.io/soundtrap-for-education/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a shared project inbox so teachers can review and approve student submissions directly from the dashboard.
* Fixed an audio drift issue that appeared when looping a mixdown longer than six minutes in the Class Mixer view.
* Improved stem export speed by about 30 percent for projects with eight or more tracks.
* Removed the legacy MIDI import dialog and routed MIDI files through the standard Import Audio and MIDI menu.
* Updated the bundled audio engine dependency to version 4.12.0 for lower latency on older Windows audio drivers.
​
## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2026.3 | 2026-08-19 | Shared project inbox, faster stem export, audio drift fix |
| 2026.2 | 2026-05-27 | Class Mixer redesign, tempo-synced loops, WAV export presets |
| 2026.1 | 2026-02-11 | Real-time collaboration cursors, student roster sync, offline cache |
| 2025.4 | 2025-11-08 | MIDI controller mapping, autosave intervals, login persistence fix |
| 2025.3 | 2025-08-21 | Multitrack recording for groups, teacher permissions, playback buffer tuning |

## Core features

* Records vocals, instruments, and MIDI tracks directly in the browser studio.
* Collaborates on shared projects in real time with role-based permissions for teachers and students.
* Organizes students into classes, groups, and assignments from a single teacher dashboard.
* Imports and exports WAV, MP3, and MIDI files through the Import Audio and MIDI menu.
* Provides a loop library and built-in effects for mixing and mastering classroom projects.
* Syncs project state across devices when students move between lab and home computers.
* Manages accounts and rostering through Google Classroom, Microsoft School Data Sync, or manual CSV import.
* Keeps revision history for each project so teachers can review earlier versions.

## Migration from previous versions

Version 2026.x drops the standalone MIDI import dialog, and MIDI files now load through the Import Audio and MIDI menu. Project files saved in 2025.x open without conversion, but old loop presets stored in the local cache need to be re-imported once. Any custom keyboard shortcuts created in 2025.x were reset during the version migration.

Before upgrading, export active classroom projects to WAV or MP3 from the File menu as a backup, then run the installer over the existing installation. On first launch, use the Restore Settings option in the Help menu to import the settings backup written to `%APPDATA%\Soundtrap\settings-backup.json`, then sign in again to relink class rosters.
​
## FAQ

### Do student projects stay available after my subscription renewal date?
Projects stay accessible during a grace window after the plan lapses. Export anything you need to keep locally before the grace period ends.

### Can I add students who do not have school email accounts?
Yes. Manual CSV import accepts any unique username, and those accounts can sign in with a class join code.

### Why did my mixdown sound different after upgrading?
The updated audio engine renders some effect chains slightly louder. Reopen the project and check the master volume before exporting again.

### Can a co-teacher change my project folder structure?
Co-teachers have edit access to projects but cannot rename or delete folders created by the class owner.

## Notes

Soundtrap is a trademark of Spotify AB. This Windows distribution page references the Soundtrap For Education service, which is operated by its owner. Version numbers and release dates shown here are provided for reference and may differ slightly from the live service.

<!-- m:17ab73c879 -->

