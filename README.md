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

## What you need

- **A Mac** on macOS 14 or later (Apple Silicon or Intel), with a sign-in **password**. This is
  the Mac you'll control remotely.
- **A device to control it from**: a Windows PC, an iPhone, an iPad, or another Mac.
- **An account to sign in to Tailscale with** (Google, Microsoft, Apple or GitHub). **Both
  devices must sign in with the same account.**

Tailscale is a free app for personal use. It joins your devices into a private, secure network,
so you can reach your Mac from anywhere without opening ports on your router.

## Step by step

### Step 1: Install chillboizzRDP on the Mac

1. Download `chillboizzrdp-<version>.dmg` from the latest release
   (under **Assets**, click the `.dmg` file).
2. Open it and drag **chillboizzrdp** to the **Applications** folder.
3. Open **Applications** and double-click **chillboizzrdp**. The first time, macOS says it can't
   be opened because it isn't signed by Apple. Then:
   - open **System Settings → Privacy & Security**;
   - scroll down, click **Open Anyway**, and enter your Mac password if asked.
4. The **setup guide** opens (later you can reopen it from the small display icon in the menu bar,
   near the clock: **Setup Guide…**). Click **Start Server**.
5. Enter your **Mac sign-in password** when asked. It's kept safely in the Mac's Keychain and
   never sent anywhere.
6. In the guide, click **Open Settings** next to each permission and turn on **chillboizzrdp**:
   - **Screen Recording**: to send the screen;
   - **Accessibility**: to receive the remote keyboard and mouse.

   If **chillboizzrdp** isn't in the list, drag the app icon from the guide into it. The server
   restarts by itself to use the new permissions once nobody is connected.

### Step 2: Allow connections from other devices

By default the app only accepts connections from the Mac itself, so turn this on once:

1. Menu-bar icon → **Settings…** → **Connection**.
2. Turn on **Allow connections from the network**, and click **Allow** in the dialog.
3. Click **Apply** at the bottom right.
4. Note the **port**: the number after `:` in **Listening on**, usually **3390**.

### Step 3: Install Tailscale on the Mac

1. Download Tailscale for Mac from [tailscale.com/download](https://tailscale.com/download) (or
   search "Tailscale" in the App Store) and open it.
2. Click **Log in** and sign in with the account you chose (a Google account, for example).
3. When macOS asks **"Tailscale" would like to add VPN configurations**, click **Allow**.
4. The Tailscale icon appears in the menu bar. Click it: the **This Device** line shows the Mac's
   name and an address like **100.x.y.z**. Click it to copy, and note it down. That's the
   address you connect to.

### Step 4: Install Tailscale on the device you'll control it from

Sign in with **the same account as in Step 3**, or the two devices won't see each other.

- **Windows:** download from [tailscale.com/download/windows](https://tailscale.com/download/windows),
  install it, then click the Tailscale icon at the bottom right of the screen (next to the clock;
  it may be under the **^** arrow) → **Log in**.
- **iPhone / iPad:** install **Tailscale** from the App Store, open it, **Log in**, and tap
  **Allow** when asked to add a VPN configuration.

When it's done, Tailscale's device list (on either device) shows both the Mac and this device.

### Step 5: Connect to the Mac

You need: the **100.x.y.z address** (Step 3), the **port** (Step 2), and the Mac's **account
name** and **password**.

> **The Mac account name** is the short name, one word, no spaces. To find it on the Mac, open
> **Finder → Go → Home**: the name of the folder with the house icon is your account name.

**From Windows**, use **Remote Desktop Connection**, which comes with Windows:

1. Click **Start**, type **Remote Desktop Connection** (or **mstsc**), and open it.
2. In **Computer**, type `100.x.y.z:3390` (your address and port), and click **Connect**.
3. When it asks for an account: choose **More choices → Use a different account**, type the Mac
   account name and the Mac password, and click **OK**.
4. If Windows says *The identity of the remote computer cannot be verified*, tick **Don't ask me
   again for connections to this computer** and click **Yes**. That warning is normal.
5. The Mac's screen appears in the window. **Show Options → Display** lets you choose full
   screen.

You **don't** need to turn on "Remote Desktop" in Windows Settings: that's for letting others
control the Windows PC, which isn't involved here.

**From an iPhone, iPad or another Mac**, use Microsoft's **Windows App** (from the App Store):

1. Open Windows App, tap **+** → **Add PC**.
2. **PC Name**: type `100.x.y.z:3390`.
3. **Credentials** → **Add Credentials**: type the Mac account name and password, tap **Save**.
4. Tap the new PC to connect. If a certificate warning appears, choose **Continue**.

### Step 6 (recommended): Keep the Mac ready

- A **sleeping** Mac doesn't accept connections. Keep it plugged in, and keep a MacBook's lid open.
- After the Mac restarts, someone has to **sign in to it once** before you can connect remotely.
- To let **only your Tailscale devices** connect: menu-bar icon → **Settings… → Advanced → Edit
  config.env Directly…**, add the line below at the end, save, then choose **Restart** in the menu:

  ```
  ALLOW_FROM=100.64.0.0/10,fd7a:115c:a1e0::/48
  ```

### Can't connect?

Check, in order:

1. **Tailscale** is on (**Connected**) on both devices, signed in with **the same account**.
2. The Mac is **awake** and **signed in**.
3. The chillboizzrdp menu-bar icon **isn't dimmed** (dimmed means the server is stopped: choose
   **Start**).
4. **Allow connections from the network** is on (Step 2), and you typed the right
   **address:port**.
5. You typed the Mac **account name** (the short one) and **Mac password** correctly.

The full guide, with screenshots of every setting, is in the [user manual](docs/user-manual.md).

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

Your version is on the second line of the menu-bar menu ("Version 1.7.6"). To update, install the
new app over the old one: your settings and password stay, and so do the macOS permissions if
both were signed with the same certificate.

### 1.7.6 (2026-12-31)

Recommended for everyone, above all if you use automatic unlock, smart cards or UDP. Based on
upstream v1.0.1.

- **Security:** automatic unlock now checks that the Mac is still locked before every key. Before, if
  someone unlocked the Mac at the keyboard at that moment, your password could be typed into the app
  in front.
- **Security:** with UDP on, a device that hasn't signed in can no longer lower the picture quality of
  your session or keep new clients off UDP.
- **Security:** when macOS resets a redirected smart card, the card is now really reset, so it asks for
  its PIN again. This needs the new smart-card driver: **Settings › Media › Update Smart-Card
  Handler…**. The update keeps the USB trigger you chose.
- **Change:** with lock on disconnect, a client whose network is gone is dropped after about 10 seconds,
  so the Mac locks soon after instead of minutes later. A network outage longer than that now ends the
  session; set `TCP_DROP_SECS` in `config.env` for a longer time, or `0` for the old behaviour.
- **New:** the mouse's back and forward buttons work, and Print Screen arrives as F13.
- **Fixed:** the selection of the Mac's screenshot tool (Cmd+Shift+5) can be moved and resized.
- **Fixed:** H.264 can be turned off in Settings while video over UDP is on.

### 1.7.5 (2026-12-28)

Recommended if your server runs for days at a time, or if you use the microphone from `mstsc` on
Windows 11; optional otherwise. Based on upstream v0.19.6.

- **Fixed:** the server kept a little memory for every key press, click and mouse move, and never gave
  it back. Over days of use that grew to hundreds of MB.
- **Fixed:** the microphone from `mstsc` on Windows 11 sounded fast and choppy. It now uses stereo when
  the client offers it, which takes about twice the bandwidth (about 1.4 Mbit/s).
- **Fixed:** on a Mac that had been up for a long time, connecting could show a black screen for up to
  17 seconds.
- The first picture comes sooner after you log in, most noticeably on a slow link.
- A redirected camera writes to the log once a minute instead of every second.

### 1.7.4 (2026-12-23)

A security update. Recommended if other people have accounts on your Mac, or if you paste large files
from the client; optional otherwise. Based on upstream v0.19.4.

- **Security:** when you stored your Mac password in the controller, it was briefly readable by other
  accounts on the same Mac. It no longer is, and the controller checks that the password was saved. If
  other people have accounts on your Mac and you saved the password with an earlier version, consider
  changing your Mac password.
- **Security:** with drive redirection on (it's off by default), another account on the same Mac could
  open the client's drive in the first seconds of a connection. Neither problem could be reached over
  the network.
- **Fixed:** copying something on the client while a file was being pasted onto the Mac made the paste
  fail. The paste now finishes.
- *Settings → Media → Sharp text* turns the extra-crisp text on or off (`LOSSLESS_TEXT`; on by default).

### 1.7.3 (2026-12-22)

Recommended if you connect with `mstsc` or set `PARK_VIRTUAL_DISPLAY=1`; optional otherwise. Based on
upstream v0.19.3.

- **Fixed:** with `PARK_VIRTUAL_DISPLAY=1` in config.env, turning a monitor on or off while nobody
  was connected left the virtual display where it had been, sometimes right along another screen's
  edge, until the server was restarted. It now goes back to its corner by itself a few seconds later.
- **Fixed (likely):** `mstsc` dropping the session some time after its window moved between monitors
  or was resized (a "protocol error").
- **Fixed:** a setting given both in config.env and in *Extra flags* stopped the server from
  starting. The last value now wins.
- config.env is read the same way by the server and the controller: a note after a value
  (`KEY=1  # note`) and Windows line endings work, and misspelled settings or values are reported in
  `chillboizzrdp.log` at startup.
- The controller follows `PASSWORD_FILE` and `USERNAME`: it says when the password in that file is
  wrong instead of asking for the Keychain one.
- After the session changes size, adaptive bitrate starts again at your configured rate instead of
  a low one left over from before.

### 1.7.2 (2026-12-18)

Recommended if you set `PARK_VIRTUAL_DISPLAY=1` in config.env.

- **Fixed:** with `PARK_VIRTUAL_DISPLAY=1` in config.env, the pointer could slip through the
  top-left corner of the leftmost screen onto the parked display, where nobody sees it: no pointer
  on screen, and clicks that only worked now and then. While nobody is connected, it is now moved
  straight back.

### 1.7.1 (2026-12-18)

Recommended if you use Privacy Mode with *Move windows to the remote session while connected*
on (the Privacy Mode preset turns it on).

- **Fixed:** after a session, windows went back to the top-left of the main display at the
  client's size instead of where they were. When the Mac was locked at connect, the layout was
  read after the unlock, by which time the session had already moved the displays. It is now
  read from the window server's list while the Mac is still locked.
- **Fixed:** the Mac's displays could come back in a different arrangement after a session that
  started at a new size (another device, or the phone turned). The virtual display was made the
  main display before the shield went up, so the shield remembered the moved arrangement as the
  one to restore.

### 1.7.0 (2026-12-18)

Recommended: a security fix for the local relay socket, a server that restarts itself if it ever
gets stuck, and the controller in more languages.

- **New:** the controller in Simplified Chinese, Traditional Chinese and Japanese besides English
  and Vietnamese. Pick it from the menu → **Language** or the globe in Settings; it switches at
  once, without restarting the controller. A language you chose before is kept.
- **New:** *Cursor pointer scale* in Settings → Advanced, to enlarge the pointer for a client
  that upscales the desktop but draws the pointer small.
- **New:** in the app switcher's on-screen list, hover an icon to select it and click it to
  switch.
- **Faster:** with the on-screen app switcher, Tab only moves the highlight and the app switches
  when you let go, as on a Mac. A slow or hung app no longer freezes the keyboard and mouse while
  switching, using Cmd+\` or opening Spotlight.
- **Fix:** if the server ever gets stuck, it now restarts by itself within about a minute and
  saves a diagnostic file in `~/Library/Logs`. With Lock while away on, it locks the Mac first.
- **Security:** with the local relay socket on, a relayed connection that names 127.0.0.1 as its
  client no longer skips the sign-in rate limit and lockout.
- **Fix:** some clients couldn't sign in ("Read NTLM signature is invalid"); the sign-in token is
  also parsed more strictly.
- **Fix:** less wasted work while sound is playing (the audio capture no longer captures full-size
  video).
- **Fix:** long explanations in Settings are shown in full instead of cut off after one line.

### 1.6.0 (2026-12-15)

Recommended: fixes silent sessions and a picture that stayed blocky for a long time, and adds a
setup guide for the macOS permissions.

- **New:** a setup guide for Screen Recording and Accessibility. It opens on first use and
  whenever a permission goes missing, shows whether each one is granted, opens the right System
  Settings pane, and lets you drag the app into the list. Once both are granted, the server
  restarts by itself as soon as nobody is connected. Reopen it from the menu → **Setup Guide…**.
  The server now also starts listening before Screen Recording is granted: a client can sign in
  and is then refused with "insufficient privileges" until the permission is on.
- **New:** *Show “chillboizzrdp Microphone” only during a session* (Settings → Media →
  Microphone, off by default). The device is listed only while a client shares its microphone or
  an app still records from it. Update the microphone driver in the same place to get it.
- **Fix:** no sound on some connections. After the virtual display was resized, the audio capture
  could deliver only silence for the whole session while the Mac was playing sound; it is now
  rebuilt when that happens.
- **Fix:** with adaptive bitrate, the picture could stay blocky for a long time after a congestion
  episode (the climb back crawled all the way to the ceiling). It now recovers in seconds.
- **Fix:** sharp picture on iPhone and other small clients that don't use H.264.
- **Fix:** Alt+Tab or Cmd+Tab to Finder with no window open brings Finder forward; Cmd+` no longer
  stops on Finder's desktop.
- **Log:** a warning when the RDP client stops answering clipboard requests (seen with Windows App
  for macOS). Clipboard behaviour is unchanged.
- **Security:** dependency update (`p521` 0.14.1) for RUSTSEC-2026-0662; chillboizzRDP signs nothing
  with P-521 keys, so it isn't expected to be affected.

### 1.5.0 (2026-12-09)

Optional: only useful if you put a tunnel or reverse proxy in front of chillboizzRDP on the same
Mac. Nothing changes if you connect directly.

- **New:** *Accept connections from a local relay* (Settings → Advanced, config `RELAY_SOCKET=1`,
  off by default). A tunnel or reverse proxy on this Mac can forward connections through a private
  socket that only your account can use, telling chillboizzRDP each client's real address. The
  wrong-password lockout and the audit log then count the actual client instead of the Mac itself.
  Setup, with an HAProxy example: docs/relay-socket.md.
- **Security:** wrong passwords through the relay are also capped across all addresses: after 20
  within an hour (`RELAY_MAX_FAILURES`, `RELAY_FAILURE_WINDOW_SECS`), new relayed connections are
  refused until the oldest failure is an hour old. Direct connections aren't affected.
- **Fix:** the Settings caption for *Live statistics endpoint* no longer says it uses a loopback
  port (it has been a private socket since 1.4.0).
- **Inside:** the RDP library (IronRDP) is updated.

### 1.4.0 (2026-12-08)

Recommended, especially if your Mac has more than one user account or you turned on UDP. A security
update. **If you use smart cards, reinstall the smart-card handler after updating** (the menu-bar
controller offers it).

- **Security:** the wrong-password lockout counts every refused login, including attempts made
  while another session is live, and only a successful login clears it. An address may have at most
  3 connections waiting to log in at once. Loopback connections are no longer exempt unless the
  server listens only on loopback.
- **Security:** other accounts on the Mac can't reach chillboizzRDP's helpers any more. The black
  screen, the app switcher, the smart-card bridge and the statistics endpoint no longer use network
  ports (40242–40245 are gone); a redirected drive serves only its own mount; the redirected
  microphone accepts audio only from the user at the Mac.
- **Security:** UDP (off by default) can no longer be used to flood a third party or to fill the
  server's memory.
- **Security:** a file pasted onto the Mac is marked as downloaded, so macOS checks a pasted app or
  script before it runs. Documents open as usual.
- **Fix:** macOS no longer adds a new display to its list every time the server starts. To remove
  the ones that piled up, run `sudo rm /Library/ColorSync/Profiles/Displays/chillboizzrdp-*.icc`.
- **Inside:** the RDP library (IronRDP) and `serde_json` are updated.
- **New:** after you install a new version, the menu-bar controller restarts into it by itself
  (within about 10 seconds, or once you close Settings). Before, it kept showing the old version
  until you quit and reopened it. It then asks whether to restart the server, which still runs the
  old version until it restarts, and warns first if a client is connected. Updating from 1.3.0,
  quit and reopen the controller once more; from then on it's automatic.

### 1.3.0 (2026-12-07)

Recommended: sharper text, sound sooner, and fewer needless reconnects.

- **Change:** *H.264 video* is now on by default, for new installs and existing ones (it's switched
  on once when you update). It needs far less bandwidth than the old picture format once the screen
  moves, and adaptive bitrate only works with it. Clients without H.264 (Windows App for Android)
  still get the old format automatically. You can turn it off in **Settings… → Media**.
- **New:** sharp text over H.264. When the screen goes quiet, the parts that changed and look like
  text or UI are sent again without loss, so text, icons and window edges come out exact. On by
  default for a single monitor; `LOSSLESS_TEXT=0` in config.env turns it off.
- **Improvement:** sound reaches the client about 25 ms sooner.
- **Fix:** a key released while the remote window didn't have the focus no longer stays held down.
- **Fix:** the automatic black-screen recovery no longer reconnects a healthy Windows 10 Remote
  Desktop Connection session, and no longer misses its last attempt on a session that really is
  black.
- **Fix:** the mouse wheel from FreeRDP scrolls at the right speed and in the right direction.
- **Inside:** the RDP library (IronRDP) is updated to a newer version.

### 1.2.2 (2026-12-02)

Recommended if you use a virtual display (including the black-screen mode).

- **Fix:** when the session changed the virtual display's size at connect, the app moved your
  windows onto it, and left them there after you disconnected: the Mac's own screen showed an empty
  desktop and apps opened their windows on the screen you couldn't see. They now come back to the
  Mac's screen when you leave.
- **Change:** *Adaptive bitrate* is now on by default, for new installs and existing ones (it's
  switched on once when you update). On a slow or distant connection the picture gets softer
  instead of freezing; on a good connection nothing changes. You can still turn it off in
  **Settings… → Media**.
- **Fix:** on some Intel Macs the Mac's own screen changed resolution (text got bigger) while the
  virtual display was attached, and only came back when the app quit. The app now puts it back.
- **Log:** while someone is connected, the log gets a one-line summary every 30 seconds (resolution,
  bitrate, frames per second, network delay, the app's CPU), so a report of lag can be read from the
  log alone. A session that ends because the client closed or lost its connection is now audited as
  `client_closed` instead of `server_error`, and the Screen Recording warning no longer appears
  when capture actually works.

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
