**English** | [Tiếng Việt](README.vi.md)

# chillboizzRDP

An RDP server for macOS. Connect from the Windows App (iPhone, iPad, Mac, Windows), `mstsc` or
FreeRDP and use your Mac as if you were sitting at it. Clients sign in with your Mac account
(NLA over TLS).

This repository holds the downloads and the guides. **Download the latest version.**

## Features

- **Desktop:** hardware H.264 video with adaptive bitrate, keyboard with non-US layouts detected
  automatically, mouse with the real cursor, and a session that follows the client's screen
  size, phones included.
- **Privacy Mode:** use the Mac remotely while nobody at it can see or touch the session (below).
- **Clipboard and files:** text, images and rich text both ways; copy files and folders between
  the Mac and the client.
- **Audio:** Mac audio to the client; the client's microphone as a Mac input device
  *(experimental)*.
- **Devices from the client:** drives in Finder, smart cards, the webcam as a Mac camera, USB
  devices *(experimental)*.
- **Headless:** a virtual display, so the Mac needs no monitor and the session gets its own
  screen, Dock and menu bar.
- **English or Vietnamese:** menu-bar icon → **Language / Ngôn ngữ**.

## Requirements

- A Mac on **macOS 14** or later, Apple Silicon or Intel (tested on Apple Silicon), with an
  account that has a password.
- An RDP client: Windows App, `mstsc` (Remote Desktop Connection, built into Windows) or FreeRDP.
- A network path to the Mac: the same LAN, or a VPN such as Tailscale. **Never expose an RDP
  server on a public IP.**

## Install

1. Download `chillboizzrdp-<version>.dmg` from the latest release.
2. Open it and drag **chillboizzrdp** to **Applications**.
3. Open **chillboizzrdp**. The first time, macOS blocks it because it isn't signed by Apple: go
   to **System Settings → Privacy & Security** and click **Open Anyway**.
4. A display icon appears in the menu bar. Choose **Start (first run sets up)**: it asks for your
   Mac password, keeps it in the Keychain and starts the server at every login.
5. Give `chillboizzrdp` these permissions in **System Settings → Privacy & Security**:

| Permission | Why |
|---|---|
| Screen Recording | to send the screen |
| Accessibility | to pass on keyboard and mouse |
| Input Monitoring | Privacy Mode only: to lock out the Mac's own keyboard, even in password fields |

Connect to your Mac's address on port **3390** with your Mac user name and password. The full
walk-through, every setting with screenshots, and troubleshooting are in the
[user manual](docs/user-manual.md).

## Privacy Mode

For a Mac you use remotely while it sits somewhere people can see it: in the menu-bar icon's
**Settings… → Display**, click **Turn On Privacy Mode**, then **Apply**. While you're connected
the Mac's own screen stays black and its keyboard, trackpad and mouse do nothing to the session.
When you leave, the Mac locks before the black screen comes down, and unlocks again when you
reconnect. Your windows come to your screen and go back where they were.

Set **Require password after screen saver begins** to **Immediately** (Lock Screen settings), or
the Mac can't lock. If the server is stopped or crashes while you're connected, the Mac is locked
before the black screen goes away.

## Network security

- **Only your VPN:** add `ALLOW_FROM=100.64.0.0/10,fd7a:115c:a1e0::/48` to
  `~/Library/Application Support/chillboizzrdp/config.env` to let in only Tailscale (and the Mac
  itself); anything else is cut off before the login screen.
- **Login protection:** only NLA is offered, over TLS 1.2+. Each address gets 10 attempts a
  minute, and repeated failed logins lock it out for a growing time. Every attempt is written to
  an [audit log](docs/audit-log.md).
- Turn on the macOS firewall as well (System Settings → Network → Firewall).

## Hotkeys

On a Windows client, the Windows key is the Mac's Cmd key.

| Keys (on the client) | Action |
|---|---|
| **Cmd+Tab** / **Cmd+Shift+Tab** | Switch apps (forward / back) |
| **Cmd+\`** / **Cmd+Shift+\`** | Switch windows of the current app |
| **Cmd+Space** | Spotlight |
| **Cmd+Shift+3 / 4 / 5** | Screenshots |
| **Ctrl+Alt+G** | Bring stranded windows onto the session's screen |
| **Ctrl+Alt+Shift+R** | Repaint the screen and resync audio without reconnecting |

In `mstsc`, if Cmd+Tab seems ignored, set **Local Resources → Keyboard → Apply Windows key
combinations** to **On the remote computer**.

## After a reboot

chillboizzrdp runs in your user session, so someone has to log in once after the Mac restarts
before you can connect. With FileVault on, `sudo fdesetup authrestart` unlocks the disk for one
planned restart. A sleeping Mac doesn't answer either: keep it on power, with the lid open.

## Updates

Every day at 08:00 the app checks for a new release and, only when there is one, tells you (a
sound, a notification and an ↑ next to the menu-bar icon). Its menu item opens the download page.
Install the new DMG over the old app: your settings, password and permissions stay. Each version
below says what changed, so you can decide whether to update.

To check a download, compare its SHA-256 with the `.sha256` file next to it:
`shasum -a 256 chillboizzrdp-<version>.dmg`.

## Version history

Your version is on the second line of the menu-bar menu ("Version 1.2.1"). To update, install the
new app over the old one: your settings and password stay, and so do the macOS permissions if
both were signed with the same certificate.

### 1.2.1 (2026-12-02)

Update if you use Privacy Mode with automatic unlock.

- **Fix:** connecting to a locked Mac remembered only some of your windows (macOS hides the rest
  behind the lock screen), so when you left, the others weren't put back and the desktop came back
  rearranged. The window layout is now remembered again once the Mac is unlocked.

### 1.2.0 (2026-12-02)

Optional.

- **Settings… → Advanced → Check for updates daily**: on by default; untick it to stop the
  daily check (one request to GitHub with no personal data). It applies at once.
- The guides now say plainly that there's no SIEM built in: a SIEM reads the audit log's JSON
  file through its own collector.

### 1.1.1 (2026-12-02)

Optional: nothing changes in how the server works.

- The update check runs every day instead of every Friday, and only shows something when a new
  version is out.
- The user manual now covers installing and updating from the DMG, and the guides are on the
  download page.
- The license and notice files are inside the app (`Contents/Resources`).

### 1.1.0 (2026-12-01)

Update if you use Privacy Mode, especially on a MacBook.

- **Fix:** a Mac set up from the controller never blocked its own keyboard and trackpad, because
  that switch only existed in `config.env`. Display now has **Privacy while connected**, with a
  **Turn On Privacy Mode** button that sets everything at once, and a switch for each part.
- Vietnamese: the controller, the server's notifications, the macOS permission prompts and the
  user guides. Pick it in **Language / Ngôn ngữ**.
- The menu item that opens the settings is now **Settings…**, and the menu shows your version.
- One download for Apple Silicon and Intel Macs (not yet tested on an Intel Mac).
- The weekly update check now looks for new chillboizzRDP releases and opens the download page.

### 1.0.0 (2026-11-30)

First release.

- One app: the server and its menu-bar controller are both in `chillboizzrdp.app`.
- Privacy Mode: black screen, the Mac's own keyboard, mouse and media keys blocked (password
  fields included), lock before the black screen comes down, automatic unlock, a watchdog that
  locks the Mac if the black screen can't be kept, and windows that follow you and go back where
  they were, even after a crash.
- If the server is stopped or crashes while you're connected, the Mac is locked before the black
  screen goes away.
- Network protection: `ALLOW_FROM` (only your VPN may connect), login limits and an audit log.
- A weekly update check.


## Documentation

| Guide | What's in it |
|-------|--------------|
| **[User manual](docs/user-manual.md)** | Install, connect from each client, every setting with screenshots, devices, troubleshooting, removal. |
| [Configuration](docs/configuration.md) | Every setting and `config.env` key, login protection, headless modes, examples. |
| [Video](docs/video.md) | H.264, Retina capture, resolution handling, bitrate tuning. |
| [Audio](docs/audio.md) | Audio to the client, AAC, microphone redirection. |
| [File copy](docs/file-copy.md) | Copying files and folders through the clipboard. |
| [Drive redirection](docs/drive-redirection.md) | The client's drives in Finder. |
| [Camera redirection](docs/camera-extension-setup.md) | The client's webcam as a Mac camera. |
| [Smart-card redirection](docs/smart-card-redirection.md) | The client's smart card in macOS apps. |
| [Audit log & SIEM](docs/audit-log.md) | Login and connection events. There's no SIEM built in: a SIEM reads them from the audit log's JSON file. |

## License

MIT OR Apache-2.0. The license and notice files are inside the app:
`chillboizzrdp.app/Contents/Resources/`.
