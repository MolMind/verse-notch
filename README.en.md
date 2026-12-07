# VerseNotch

[简体中文](README.md)

VerseNotch is a native macOS menu bar music player that shows synced lyrics at the top of your screen.

In an age of AI, VerseNotch may be copied quickly. The care that went into making it cannot.

[Website](https://versenotch.com/en/) · [Mac App Store](https://apps.apple.com/app/versenotch/id0000000000) · [Quick start](#quick-start) · [Features](#features) · [Demos](#demos) · [Creating plugins](#creating-plugins)

![The VerseNotch lyric overlay showing album artwork, playback progress, and synced lyrics](assets/verse-notch-cover.png)

## Overview

Put on a song you love while you do something you enjoy. Glance up to catch the line being sung, and hum along if you feel like it. It’s a small pleasure that can make an ordinary day a little brighter.

VerseNotch keeps the lyrics at the top of the screen. With word-level timing, the lyrics light up as they’re sung. With line-level timing, they advance one line at a time. Some themes also offer holographic lyrics on the desktop. On displays without a notch, lyrics can appear just below the menu bar.

## Quick start

1. On a Mac running **macOS 14 or later**, visit the [VerseNotch website](https://versenotch.com/en/) or open the [Mac App Store](https://apps.apple.com/app/versenotch/id0000000000).
2. Install and open VerseNotch. In the player and playlists view, import local music or connect to Navidrome, then play a track.
3. Open Appearance to choose a lyric theme and adjust the overlay size and material. The menu bar waveform still gives you playback controls after you close the main window.

## Features

| Feature | What you can do |
| --- | --- |
| Synced lyrics | Follow lyrics line by line or word by word at the top of your screen. Highlights stay at the current position when you pause. |
| Notch overlay and holographic lyrics | Adjust the overlay width, height, material, and resonance. Switch supported themes to holographic mode. |
| Local library and Navidrome | Import local music or browse and play music from a self-hosted Navidrome library. |
| Local lyric files | Attach a UTF-8 LRC file or VerseNotch v1 JSON to the current track from the menu bar and adjust lyric timing. |
| Lyric-style plugins | Import a `.vnplugin` lyric style in the plugin library, preview it, and apply it. |
| App language | Version 0.2.5 defaults to Simplified Chinese. Enable English under Plugin Library → Built-in Plugins or import another language. |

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
| ![Cover Wall arranges playlists in a draggable mosaic](assets/examples/cover-wall.jpg) | ![The default library displays playlists in a horizontal cover carousel](assets/examples/default-library.jpg) |

## Creating plugins

Use the [lyric-style authoring skill](https://github.com/MolMind/verse-notch-skills/tree/lyric-style-v1.0.0/skills/versenotch-lyric-style) to create, validate, and package a `.vnplugin` file. The [lyric-style documentation](https://versenotch.com/en/docs/plugins/lyric-style) covers package rules, compatibility, and where to upload plugins. The [VerseNotch plugin skills repository](https://github.com/MolMind/verse-notch-skills) also provides design guides for music service login, lyrics and artwork retrieval, overlay styles, playback order, and audio presets.

To translate the app interface, use the language plugin authoring skill to create a `.vnplugin` package, then install and enable it in the Plugin Library. [Language plugin authoring skill](https://github.com/MolMind/verse-notch-skills/tree/main/skills/versenotch-language) · [Language plugin documentation](https://versenotch.com/en/docs/plugins/language)

## Releases

VerseNotch is made by [MolMind](https://github.com/MolMind). Product information and documentation are available on the [VerseNotch website](https://versenotch.com/en/). Install and update the App Store edition through the Mac App Store.
