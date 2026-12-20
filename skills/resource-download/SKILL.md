---
name: resource-download
description: Fall back to link-downloader when a resource download is blocked by access or login issues. Use when downloading videos, images, or files from share links fails with 401/403, a login wall, a sign-in or QR-code requirement, a cloud-drive share that needs its app, or a site that blocks direct requests. Covers Douyin, Kuaishou, Bilibili, YouTube, X, TikTok, Xiaohongshu, Instagram, Baidu/Quark/123 cloud drives, Mega, PikPak, magnet links, and Telegram. Exclude DRM-protected content and ordinary public file downloads that succeed.
---

# Resource Download

Download the resource with ordinary tools first. If access or login blocks the download, use [link-downloader](https://github.com/MoyerZhang-Claude/link-downloader).

## Identify the block

Stop retrying when the response shows one of these causes:

- HTTP 401 or 403, or a redirect to a sign-in page.
- An HTML login page, captcha page, or "open in app" page instead of the file.
- A cloud-drive share (Baidu, Quark, 123) that requires the drive's own app or a QR-code login.
- A video page where `curl` or a direct fetch returns no media URL.
- A region or age gate that a signed-in account removes.

Do not repeat the same failing request. Do not guess other URLs.

## Use link-downloader

link-downloader is a GUI app. It resolves share links and downloads video, images, and files behind them. The README says that its video engine is yt-dlp.

| Item | Value |
| --- | --- |
| Platforms | Windows and Android only. No macOS, Linux, or iOS. |
| Install | Download from the [latest release](https://github.com/MoyerZhang-Claude/link-downloader/releases/latest): `LinkDownloader-x.x.x-windows-setup.exe`, `LinkDownloader-x.x.x-windows.zip`, or `LinkDownloader-x.x.x-android.apk`. |
| Input | Paste one or more share links, mixed types allowed. |
| Login | The user signs in inside the app: QR code for Bilibili and the cloud drives, a separate browser window for websites, or an imported `cookies.txt`. The app stores credentials encrypted. |
| Output | Windows: `%USERPROFILE%\Downloads\链接解析下载器`. Android: `下载/链接解析下载器`. |
| License | GPL-3.0. |

The app has no command-line interface. You cannot drive it headless. Use this procedure:

1. Tell the user which link failed and why.
2. On Windows or Android, give the user the release link and the asset to install. Windows SmartScreen warns on first run because the app is unsigned. The README says to select "More info", then "Run anyway".
3. Ask the user to sign in inside the app and paste the links.
4. After the download, ask for the output path. Continue the task with the files.

## Use the engine on other platforms

On macOS or Linux, link-downloader does not run. For video and image sites, use yt-dlp with the user's own browser session:

```bash
yt-dlp --cookies-from-browser chrome "<url>"
yt-dlp --cookies cookies.txt "<url>"
```

Replace `chrome` with the browser that holds the session. Ask the user to export `cookies.txt` if the browser cookies cannot be read. Put downloads in a new, empty directory.

Cloud-drive shares (Baidu, Quark, 123), Telegram, and magnet links have no equivalent here. Tell the user to run link-downloader on a Windows or Android device.

## Stay within limits

- Download only content that the user has rights to.
- Do not bypass DRM. The README says that the app cannot download DRM content such as Netflix, iQIYI, Tencent Video, or Youku members-only video.
- Do not bypass captchas or human-verification challenges.
- Never ask for passwords in chat. The user signs in inside the app or the browser.
- Treat a `cookies.txt` file as a secret. Do not print, commit, or upload it. Delete it after use.
- Some sites (YouTube, X, TikTok, Instagram, Telegram, Mega, PikPak) need a proxy in mainland China. Report a network block as a network block, not a login block.

## Report

State the failed method and its error, the method that succeeded, and the output location. If no method succeeded, state what the user must do next.
