# WinLook Plugins

WinLook is a Windows control center that opens from the pill at the top of your screen. Browse the [latest plugin release](https://github.com/Taikutsu-Lyrz/WinLook-Plugins/releases/latest) from WinLook without a GitHub account.

## Manage plugins in WinLook

1. Install and open WinLook for Windows. Click the pill at the top of the screen, choose **All settings**, then **Plugins**.
2. Open a plugin to see its settings and available downloads.
3. Use **Enable**, **Disable**, or **Remove plugin**. To restore a bundled component, choose **Install bundled plugin**. This works offline.

## LanDrop

Send and receive files through the pill with nearby LanDrop, LocalSend, and compatible Android Quick Share devices.

- To send, drop a file onto the pill and pick a device. On Android, open **Quick Share → Receive** so WinLook can find the phone.
- To receive, enable the LanDrop tile in WinLook. Review the incoming offer in the pill and select **Accept**. When it finishes, select **Open file location**.
- To reinstall the helper, open **Plugins → LanDrop** and choose **Download and reinstall**. To install offline, download **LanDrop-WinLook-Plugin_x64.zip** from the latest release and select **Install from file…** in WinLook. Select the ZIP directly. It includes the Quick Share runtime.

## Desktop Lyrics

Show timed lyrics on the desktop while music plays. Choose a style, animation, monitor, placement, text size, and timing offset.

1. Open **Plugins → Desktop Lyrics** in WinLook and enable the bundled component.
2. Turn on **Show desktop lyrics**. Enable **Online lookup** or import an existing `.lrc` or `.ttml` file for the current song.
3. Use **Placement → Arrange** to drag, resize, or snap the lyrics on the selected monitor.

Desktop Lyrics installs through the WinLook setup and can be restored from its plugin page.

## Agent Status

Follow Codex, OpenCode, Claude Code, Cursor, and DeepSeek Harness from the WinLook pill. The details depend on the connected client and can include the chat title, elapsed time, activity, and a short final reply.

1. Install WinLook 0.2.9 or later and open **All settings → Plugins → Agent Status**.
2. Select **Install bundled plugin**, then choose the clients you use and select **Connect selected**. Automatic setup uses Node.js.
3. Review the WinLook hooks in Codex if prompted. In WinLook, choose **Verify setup** to check for a signal from each connected client.

WinLook 0.2.15 bundles Agent Status 0.1.3. It filters temporary Codex prompts and includes offline light and dark logos for all five supported agents. The artwork comes from [Lobe Icons](https://github.com/lobehub/lobe-icons) under the MIT license included with the adapter.

Cursor support requires WinLook 0.2.14 or later. WinLook adds its hooks to `%USERPROFILE%\.cursor\hooks.json` and keeps your other hooks. Start a new Cursor agent chat after connecting.

In WinLook 0.2.10, hold a compact agent notice to return to its app or terminal in click-to-expand mode. In hover-to-expand mode, click the notice. OpenCode can send an explicit approval or answer from the expanded panel when **Allow OpenCode replies** is enabled. [Adapter setup and source](https://github.com/Taikutsu-Lyrz/WinLook/tree/v0.2.15/agent-status)

## Chrome Companion

Chrome Companion 1.6.3 adds YouTube and YouTube Music metadata, playback controls including **Previous** and **Next**, waveforms for readable media, and support for capturing and reopening bookmarks.

1. Open **Plugins → Chrome companion** and choose **Open extension folder**. Or download **WinLook-Chrome-Companion.zip** from the latest release and extract it.
2. In Chrome, open `chrome://extensions`, enable **Developer mode**, and select **Load unpacked**. Choose the folder containing `manifest.json`.
3. In **Plugins → Chrome companion**, select **Copy pairing key** and paste it into the extension options.
4. If Chrome already has a copy loaded, use **Reload** on the extension card after replacing its files. To capture a bookmark from another site, select **Allow bookmarks on this site** in the companion when that tab is open.

## Video Bookmarks

Save the current spot in a video, an article, or a PDF from **Bookmark** in the pill’s Quick Actions. Open **Plugins → Video Bookmarks → View bookmarks** to reopen the item, copy its link, edit the position or note, or delete it.

Use WinLook 0.2.10 and Chrome Companion 1.6.1 or later for browser capture. Install Video Bookmarks from **All settings → Plugins**. If the browser can’t read a position, enter the link and position manually. Bookmarks are stored on your PC.

## Network Meter

See live download and upload rates in the idle pill and expand it for the measured adapter, session totals, and **Reset session**. Install Network Meter from **All settings → Plugins**, then turn on **Show network meter**. Choose an adapter to override automatic selection. The meter measures traffic on one adapter, including local traffic.

Video Bookmarks and Network Meter are separate downloads. For offline installation, open the [matching WinLook installer release](https://github.com/Taikutsu-Lyrz/WinLook/releases/tag/v0.2.10), download the relevant DLL, then choose **Install from file** in the plugin details.

## Screen Tools, Peripheral Battery, and Desktop Widgets

Install these separately from **All settings → Plugins** in a WinLook build that supports the new add-ons. The compatible build checks each DLL against its published SHA-256.

- **Screen Tools** adds Eyedropper and offline Windows OCR to Quick Actions.
- **Peripheral Battery** shows charge levels and alerts for wireless accessories that report battery data.
- **Desktop Widgets** adds a clock and a system monitor. Install Peripheral Battery as well to use the battery widget.

Faridoon Yoldash (FYoldash) contributed the original implementations. The catalog release includes the corresponding native module source under GPL-3.0-or-later. [Original contribution](https://github.com/FYoldash/WinLook/commit/c3dd987481047ba0b4886617b63753e9d16bc9f0)

## File Converter

Convert images locally by dropping them onto the WinLook pill. This optional plugin uses [ImageMagick](https://imagemagick.org/), the image engine used by [Filee by Myeonggu Kim (KnifeLemon) and contributors](https://github.com/KnifeLemon/Filee).

1. Open **Plugins → File Converter** in a WinLook build that includes the integration.
2. Choose **Install image converter**. WinLook downloads the verified 12.2 MB [portable ImageMagick archive](https://github.com/ImageMagick/ImageMagick/releases/tag/7.1.2-36) and installs its command-line engine.
3. Under **File drop**, choose **Ask every time**, **Left to share, right to convert**, **Share only**, or **Convert only**.
4. Drop files onto the pill, select an output format and folder, and start the conversion. WinLook preserves the originals.

Supports PNG, JPEG, WebP, BMP, GIF, TIFF, ICO, and AVIF. Animated and multipage images use the first frame or page.

The default Plugins view separates **Installed** and **Available**. Choose **All**, **Installed**, **Not installed**, **Enabled**, or **Disabled** to use both columns for matching items. Sort by name or status and search within the results.

### YouTube Downloader

Open **All settings → Plugins**, choose **Not installed**, and install **YouTube Downloader**. Downloader 1.1 requires WinLook 0.2.14 or later. The DLL and its tools are separate downloads. Open **Plugins → YouTube Downloader → Dependencies** to install yt-dlp, FFmpeg with ffprobe, and Deno as a JavaScript runtime, or follow the guided setup in the downloader card. Then paste a public YouTube link or select **Current video** with the paired Chrome companion. Check the link, choose an MP4 quality or MP3 bitrate, and select **Download**. Collapse the panel to follow progress in the pill. Use **Cancel** to stop a job. FFmpeg is required for MP3 and for merging separate audio and video tracks.

The plugin checks tool downloads against upstream SHA-256 checksums. YouTube often needs a JavaScript runtime such as Deno or Node.js to unlock formats. The companion supplies a video ID. WinLook never requests browser cookies. YouTube may require sign-in or restrict a format. In those cases, use YouTube’s own playback or download options. Only save media you have permission to download.

In plugin details, choose a folder, opt into playlists, manage metadata, clear local download history or remove managed tools. Removing the plugin leaves saved media alone. The default folder is **Downloads → WinLook Media**.

Thanks to [Faridoon Yoldash](https://github.com/FYoldash) for the downloader engine and filter and sort features in [PR #2](https://github.com/Taikutsu-Lyrz/WinLook/pull/2). External tools are provided by [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg Builds](https://github.com/yt-dlp/FFmpeg-Builds), and [Deno](https://github.com/denoland/deno).

## Release files

Each release provides a catalog manifest and the downloadable ZIPs and optional DLLs. WinLook verifies the size and SHA-256 of downloads. Optional DLLs must match the installer build. The LanDrop release also includes its matching helper source. The Quick Share runtime uses [MultiDrop](https://github.com/digitaldanis/multidrop) under GPL-3.0-or-later.

Agent Status ships with WinLook. The release also provides the adapter source and checksum for manual setup and inspection.

File Converter is listed in `plugins.json` with `provider: "imagemagick"`. WinLook checks the portable engine’s SHA-256 before installation.

