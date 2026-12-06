# SHAMS Stage | Lyric Flow

A lightweight, browser-based lyric and cue display tool for rehearsals, choirs, theatre and live events. This standalone module is part of the SHAMS Stage project, developed by Saleem Shams.

The interface is currently Arabic (RTL). No installation, account, external library or backend is required.

## Features

- Manage a local song list and edit lyrics.
- Import plain text and Markdown files.
- Preview lyrics and select individual line cues.
- Three display modes: current stanza, full song with scrolling, and fit the whole song on one screen.
- Separate projector window or full-screen presentation on the same screen.
- Manual navigation, blackout and timed automatic line advancement.
- Adjustable font size, theme and highlight colour.
- Local browser storage and JSON backup/restore.

## Quick start

1. Download the repository and open `index.html` in a modern desktop browser, or serve it locally with `python -m http.server 8000` and open `http://localhost:8000`.
2. Replace the demonstration text or add/import a song. Use blank lines between stanzas and optional section labels such as `[Chorus]`.
3. Choose a display mode. Use the second-screen button, allow pop-ups, and move the projector window to the external display. Alternatively use the inline presentation button.
4. Use Space or Right Arrow for the next line, Left Arrow for the previous line, B for blackout, and Esc to exit inline presentation. F11 can toggle browser full-screen mode.
5. Export a JSON backup before a show. Browser data can be cleared, and local-file storage varies by browser.

## GitHub Pages

Upload the repository files at its root. In Settings → Pages, select Deploy from a branch, main, / (root), then Save. The site does not require a build step.

## Privacy and scope

Lyrics are stored in the browser, not uploaded to a server by this app. The public edition starts with original demonstration text and a separate storage key. Restore only trusted backup files. This module is not the full SHAMS Stage presentation system and does not implement cross-device remote control or audience interaction. Test with your own display hardware before live use.

## Contributing

Bug reports, accessibility improvements, translations and display compatibility fixes are welcome. Please include the browser, operating system, steps to reproduce and expected behaviour. Do not include copyrighted lyrics or private show material in contributions.

## Author

Saleem Shams — https://saleemshams.com

## License

A proposed MIT license is included. The owner must approve it before public distribution. Use only lyrics and media you have permission to display or distribute.
