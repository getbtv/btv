<p align="center">
  <img src="assets/btv.svg" width="184" height="66" alt="btv">
</p>

<p align="center">
  <strong>IPTV for macOS, Windows and Linux.</strong><br>
  See what’s live, browse up to three days ahead and play a channel in one click.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#downloads">Downloads</a> ·
  <a href="https://github.com/getbtv/btv/releases">Release notes</a>
</p>

[![btv on macOS showing a fictional playlist with channel groups, starred favourites and the evening programme guide](assets/guide.png)](assets/guide.png)

## Features

- **Multiple playlists.** Open an M3U or M3U8 file, paste a URL or sign in with Xtream Codes. Switch playlists while another one refreshes.
- **72-hour programme guide.** Scroll ahead with channel names pinned in place. Open a show to read its description or see how much time is left on a live broadcast.
- **Quick switcher.** Press <kbd>⌘K</kbd> on macOS or <kbd>Ctrl+K</kbd> on Windows and Linux to search playlists, groups, channels and programme titles.
- **Personal favourites.** Scroll through thousands of channels without turning pages. Star the ones you watch most in each playlist.
- **Recently watched.** Jump back to the previous channel with <kbd>⌘P</kbd> or <kbd>Ctrl+P</kbd>. Each playlist remembers up to 20 channels. Remove one or clear the whole history.
- **Scheduled refresh.** Update each playlist and guide manually, every 6 or 12 hours, or daily at a time you choose. If btv was closed, it catches up when you reopen it.
- **One-click playback.** Click a channel name or logo to watch live. Every download includes mpv.
- **Keyboard navigation.** Move through the guide with the arrow keys. Hold Command or Ctrl for two seconds to reveal toolbar shortcuts.
- **Offline browsing.** Reopen your last playlist, favourites, saved listings and cached logos on all three platforms. Live streams still need a connection.

> **Try the quick switcher**<br>
> Search for a playlist with `@home`, a group with `/sport` or a channel with `#rally`. Use `?planet earth` to search titles or `??antarctica` to include programme descriptions. Press Enter on a channel to play it without losing your place in the guide.

## Downloads

[**btv 0.2.0 · Public preview**](https://github.com/getbtv/btv/releases/tag/v0.2.0) includes mpv on every platform. Choose one download for your computer.

| Platform | Download | Install |
| --- | --- | --- |
| macOS 15+ on Apple silicon | [Disk image](https://github.com/getbtv/btv/releases/download/v0.2.0/btv-0.2.0-macOS-arm64.dmg) | Drag btv to Applications. |
| Windows x64 | [Installer](https://github.com/getbtv/btv/releases/download/v0.2.0/btv-0.2.0-Windows-x86_64.exe) | Run the installer and open btv from Start. |
| Linux x86-64 | [AppImage](https://github.com/getbtv/btv/releases/download/v0.2.0/btv-0.2.0-Linux-x86_64.AppImage) | Make the file executable and open it. |
| Linux ARM64 | [AppImage](https://github.com/getbtv/btv/releases/download/v0.2.0/btv-0.2.0-Linux-arm64.AppImage) | Make the file executable and open it. |

**Before installing** · The Mac app is ad hoc signed and hasn’t been notarized. The Windows installer is unsigned. Your system may warn you or block installation.

Windows and Linux are experimental. Linux requires a compatible Vulkan driver and desktop environment. If **Browse** is unavailable, paste the playlist path instead.

[Release notes and checksums](https://github.com/getbtv/btv/releases/tag/v0.2.0) · Select **Watch → Custom → Releases** to get notified about updates.

## Add your first playlist

1. Choose **Add playlist** and enter your playlist URL, file path or Xtream Codes credentials.
2. Leave the guide field blank to use your provider’s programme guide (EPG), or enter a custom XMLTV URL. Listings and descriptions depend on your provider.
3. Select **Add playlist**, then click a channel to watch live. You can start watching while the guide loads.

btv doesn’t supply channels or subscriptions. The screenshot uses fictional channels and programmes.

## Privacy

btv connects directly to your providers for playlists, listings, artwork and live streams. On all three platforms, btv stores playlist URLs and credentials in plain text under your user account. Keep these details out of public issues and screenshots.
