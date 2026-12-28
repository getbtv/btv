<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/btv-dark.svg">
    <img src="assets/btv-light.svg" width="180" alt="btv">
  </picture>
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
- **Quick switcher.** Press <kbd>⌘K</kbd> on macOS or <kbd>Ctrl+K</kbd> on Windows and Linux to search playlists, groups and channels from one place.
- **Personal favourites.** Scroll through thousands of channels without turning pages. Star the ones you watch most in each playlist.
- **One-click playback.** Click a channel name or logo to watch live. Every download includes mpv.
- **Keyboard navigation.** Move through the guide with the arrow keys. Hold Command or Ctrl for two seconds to reveal toolbar shortcuts.
- **Offline browsing on macOS.** Reopen your last playlist and saved guide without waiting for a download. Choose **Refresh** when you want new listings.

> **Try the quick switcher**<br>
> Search for a playlist with `@home`, a group with `/sport` or a channel with `#rally`. Press Enter on a channel to play it without losing your place in the guide.

## Downloads

We’re preparing the first public preview. Select **Watch → Custom → Releases** at the top of this repository to get notified.

Once the preview is available, open [Releases](https://github.com/getbtv/btv/releases) and choose the file for your system under **Assets**.

| Platform | File ending |
| --- | --- |
| macOS 15+ on Apple silicon | `macOS-arm64.dmg` |
| Windows x64 | `Windows-x86_64.exe` |
| Linux x86-64 | `Linux-x86_64.AppImage` |
| Linux ARM64 | `Linux-arm64.AppImage` |

On macOS, drag btv to Applications. On Windows, run the installer. On Linux, make the AppImage executable and open it. Linux requires a compatible Vulkan driver.

**Windows and Linux are experimental.** Playlists and favourites last for the current session on these platforms. Offline storage, logos and the file picker are currently available on macOS only.

The matching `.sha256` file lets you verify your download. GitHub’s source archives contain only this README and its images.

## Add your first playlist

1. Choose **Add playlist** and enter your playlist URL, file path or Xtream Codes credentials.
2. Leave the guide field blank to use your provider’s programme guide (EPG), or enter a custom XMLTV URL. Listings and descriptions depend on your provider.
3. Select **Add playlist**, then click a channel to watch live. You can start watching while the guide loads.

btv doesn’t supply channels or subscriptions. The screenshot uses fictional channels and programmes.

## Privacy

btv connects directly to your providers for playlists, listings, artwork and live streams. On macOS, btv stores playlist URLs and credentials in plain text under your user account. Keep these details out of public issues and screenshots.
