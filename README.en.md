# VerseNotch

[简体中文](README.md)

VerseNotch is a native macOS menu bar music player. It plays music in the app and keeps synced lyrics at the top of your screen.

In an age of AI, VerseNotch may be copied quickly. The care that went into making it cannot.

[Website](https://versenotch.com/en/) · [Download trial](https://versenotch.com/en/download) · [Quick start](#quick-start) · [Features](#features) · [Demos](#demos) · [Creating plugins](#creating-plugins)

![The VerseNotch lyric overlay showing album artwork, playback progress, and synced lyrics](assets/verse-notch-cover.png)

## Overview

Put on a song you love while you do something you enjoy. Glance up to catch the line being sung, and hum along if you feel like it. It’s a small pleasure that can make an ordinary day a little brighter.

VerseNotch keeps synced lyrics at the top of your screen and lets clicks pass through the overlay by default, so it never gets in the way. With word-level timing, the lyrics light up as they’re sung. With line-level timing, they advance one line at a time. Supported themes can switch to holographic lyrics on the desktop, and on displays without a notch, lyrics can appear just below the menu bar.

Play music from local folders or your own Navidrome server, or connect NetEase Cloud Music, QQ Music, and Kugou Music through plugins. Lyric styles, overlay materials, preludes, music resonance, library layouts, and the app language can all be installed and changed as you like.

## Quick start

1. On a Mac running **macOS 14 or later**, [download the trial from the VerseNotch website](https://versenotch.com/en/download). The free 7-day trial starts when you first launch online, with no account required. If prompted to verify, complete the check in your browser and return to VerseNotch.
2. Open VerseNotch (the first launch prepares the default plugins). In the player and playlists view, import local music, connect to Navidrome, or sign in to an enabled music platform, then play a track.
3. Open Appearance to choose a lyric style and adjust the overlay size and material. The menu bar waveform still gives you playback controls after you close the main window.

## Features

### Lyrics and overlay

| Feature | What you can do |
| --- | --- |
| Synced lyrics | Word-level lyrics light up as they’re sung; plain LRC advances line by line. Pausing or seeking keeps the highlight in the right place. |
| Notch overlay | Lyrics float above all windows and pass clicks through by default, so your current app keeps focus. Move the pointer into the overlay for playback controls. |
| Holographic lyrics | Supported themes can move lyrics onto the desktop. Displays without a notch can show them below the menu bar, and external displays can be enabled separately. |
| Appearance | Three widths (520 / 640 / 740 pt), plus adjustable height, material, prelude, and music resonance. Lyrics keep updating with Reduce Motion on. |
| Local lyrics and calibration | Attach UTF-8 LRC or VerseNotch v1 JSON to the current track, fine-tune timing per track, and switch between notch and holographic lyrics with a global shortcut. |

### Music and library

| Feature | What you can do |
| --- | --- |
| Local music | Drag in folders to import them recursively. Playlists are generated from directories, embedded artwork and lyrics are read, and moved files can be relocated without losing playlists or lyric bindings. |
| Navidrome | Connect your own Navidrome server, sync the library, and stream the original audio without copying whole tracks into the app. |
| Online platforms | Connect NetEase Cloud Music, QQ Music, and Kugou Music through plugins, then browse playlists, search, and play after signing in. |
| Playback and queue | Sequential, shuffle, repeat queue, and repeat track; previous/next, seeking, system media keys, and menu bar controls. |
| Search and library layouts | Search the current source by song, artist, or album. Besides the default library, you can install layouts such as Cover Wall. |
| Online metadata | With the metadata plugins installed, fill in missing lyrics and artwork for local and Navidrome libraries while keeping manual bindings and embedded data. |
| Cache management | Clear network artwork and online metadata separately while keeping accounts, libraries, and manually imported lyrics. |

### Plugins and personalization

| Feature | What you can do |
| --- | --- |
| Plugin library | Install from the Plugin Market, a `.vnplugin` file, or a share key; preview, update, and uninstall plugins. |
| Lyric and overlay plugins | Change lyric styles, overlay materials, preludes, and music resonance, or apply a whole set of overlay settings with a window-style plugin. |
| Library and language plugins | Install library layouts such as Cover Wall. The app includes Simplified Chinese and English, and you can import third-party language packs. |

## Demos

### Lyric styles

| Fish in a Sea of Stars | Phantom Thief's Corridor |
| :---: | :---: |
| ![Fish swimming past synced lyrics in the Mac notch overlay](assets/examples/star-sea.gif) | ![A thief silhouette swinging past red and black lyric cards in the Mac notch overlay](assets/examples/heist.gif) |

| Leaping Letters | Lyric Drift |
| :---: | :---: |
| ![Leaping Letters animates individual characters in time with playback](assets/examples/leaping.gif) | ![Lyric Drift pans between scattered lines of synced lyrics](assets/examples/lyric-drift.gif) |

### Library styles

| Cover Wall | Default Library |
| :---: | :---: |
| ![Cover Wall artwork from the official Plugin Market](assets/examples/cover-wall.webp) | ![The default library displays playlists in a horizontal cover carousel](assets/examples/default-library.jpg) |

## Creating plugins

Use the [lyric-style authoring skill](https://github.com/MolMind/verse-notch-skills/tree/lyric-style-v1.0.0/skills/versenotch-lyric-style) to create, validate, and package a `.vnplugin` file. The [lyric-style documentation](https://versenotch.com/en/docs/plugins/lyric-style) covers package rules, compatibility, and where to upload plugins. The [VerseNotch plugin skills repository](https://github.com/MolMind/verse-notch-skills) also provides design guides for music service login, lyrics and artwork retrieval, overlay styles, playback order, and audio presets.

To translate the app interface, use the language plugin authoring skill to create a `.vnplugin` package, then install and enable it in the Plugin Library. [Language plugin authoring skill](https://github.com/MolMind/verse-notch-skills/tree/main/skills/versenotch-language) · [Language plugin documentation](https://versenotch.com/en/docs/plugins/language)

## Releases

VerseNotch is made by [MolMind](https://github.com/MolMind). Product information and documentation are available on the [VerseNotch website](https://versenotch.com/en/). Download the trial from the [official download page](https://versenotch.com/en/download); when a new version is available, return to the same page to download the update.
