# Smart Skip

![Smart Skip](logo.png)

Smart Skip is a Jellyfin plugin that detects TV intros and end credits and lets you skip them in the web client with a configurable key or an on-screen button. It works on its own and does not depend on Intro Skipper.

- Detects intros and credits by comparing audio fingerprints across the episodes of a season (chromaprint via jellyfin-ffmpeg), using chapter markers when available and black-frame detection for credits
- Optional Preview and Recap segments from chapter markers
- Configurable skip key (default `S`; Space, Enter and the arrow keys also work), on-screen skip button, and optional auto-skip for intros and credits
- Separate switches to enable or disable intro skip and credits/outro skip
- Skip button and messages follow the Jellyfin display language, with built-in strings for 23 locales (English as fallback)
- Optionally publishes its segments to Jellyfin Media Segments for other clients and apps
- Analyzes new content automatically and on a scheduled task

## Installation

In the Jellyfin Dashboard go to **Plugins** > **Catalog** > **Repositories** (or **Dashboard** > **Plugins** > **Repositories**) and add a new repository:

- **Repository name:** Smart Skip
- **Repository URL:** `https://raw.githubusercontent.com/SoyJuanFran/Smart-Skip/main/manifest.json`

Then install **Smart Skip** from the Catalog and restart Jellyfin.

## Configuration

Open **Dashboard** > **Plugins** > **Smart Skip**:

- **Skip controls:** skip key, enable intro skip, enable credits/outro skip, show on-screen skip button during segments, auto-skip intros and auto-skip credits.
- **Detection:** detect intros, detect credits, use chapter markers, detect credits in movies, analyze new content automatically, and maximum parallel analyses.
- **Publish Smart Skip segments to Jellyfin Media Segments (for other clients):** lets other clients and apps use the detected segments.
- **Libraries:** limit analysis to selected libraries (empty = all).

## How skipping works

- The web client uses Smart Skip's own segments. The key and the on-screen button only act while playback is inside a detected intro or outro.
- **Intro:** jumps to the end of the intro.
- **Outro:** if the credits reach the end of the episode, plays the next episode; otherwise jumps to the end of the credits.
- The configurable key works in the Jellyfin web client. Native apps can use the segments published to Jellyfin Media Segments when that option is enabled and the app supports media segments.

## Credits

Detection logic is adapted from [Intro Skipper](https://github.com/intro-skipper/intro-skipper) (GPL-3.0-only). See `NOTICE`.

## License

GPL-3.0