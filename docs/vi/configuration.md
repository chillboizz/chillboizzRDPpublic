[English](../configuration.md) | **Tiếng Việt**

# Cấu hình & tham chiếu CLI

Mọi flag mà chillboizzrdp chấp nhận, các biến môi trường để siết chặt xác thực, chế độ
headless và một loạt ví dụ chạy được ngay. Về phần đóng gói LaunchAgent / `config.env`,
xem ../../packaging/README.md.

## Tham chiếu đầy đủ các flag

```
--bind 0.0.0.0:3390       Listen address (CLI default 127.0.0.1:3390).
                          Port 3389 works without root on macOS.
--username NAME           Defaults to $USER
--password PASS           Skip the interactive prompt (visible in `ps`)
--password-file PATH      Read the password from a file (mode 600, owned by
                          you, no ACL; otherwise refused). Not visible in `ps`.
                          One trailing newline is stripped. Config key
                          PASSWORD_FILE (set USE_KEYCHAIN=0 with it; a
                          config.env made by the menu-bar app has
                          USE_KEYCHAIN=1, so change it to 0)
--skip-auth               Bypass PAM (testing only)
--keychain                Read password from macOS Keychain (service=chillboizzrdp)
-v, --verbose             Show all the noisy logs the default filter hides
--allow-sleep             Let the Mac sleep / auto-lock normally (default
                          is to spawn `caffeinate` so an idle Mac doesn't
                          drop the connection mid-session)
--width / --height        Override autodetected display size
--hidpi                   Capture the primary display at backing (Retina) pixel
                          resolution instead of logical points (e.g. 3024×1964
                          vs 1512×982) for crisp native pixels. ~4× the pixels;
                          best with H.264. Ignored with --width/--height
                          or --virtual-display. See [video.md](video.md). macOS-only.
--no-client-resolution    Serve the Mac's native size instead of adopting the
                          resolution the client requests at connect. By default,
                          when mirroring without --width/--height/--hidpi/
                          --virtual-display, chillboizzrdp serves exactly what the client
                          asks for (so mstsc presents 1:1, no client-side rescale).
                          Pass this to serve native and let the client scale.
--stretch                 On the auto-size path, stretch the Mac screen to fill
                          the client frame. By default, when the client's
                          resolution has a different aspect ratio than the Mac,
                          chillboizzrdp preserves the Mac's aspect ratio with black bars
                          (letterbox/pillarbox) and maps mouse input into the
                          centered picture. Pass this for the old fill-and-distort
                          behavior. No effect with --width/--height or at a
                          matching aspect ratio. See [video.md](video.md).
--max-client-size WxH     Cap the resolution a client can request on the
                          auto-adopt path (e.g. 2560x1440). A request above the
                          cap is clamped per-dimension and the session is served
                          at the clamped size. Default 4096x2304: a larger
                          H.264 frame is above level 5.2, or wider/taller than
                          mstsc shows (4096).
                          Each dimension must be in [200, 8192]. No
                          effect with --no-client-resolution or an explicit
                          --width/--height/--hidpi/--virtual-display (those pin
                          the size). Config key: MAX_CLIENT_SIZE.
--unminimize-on-switch    On Cmd+Tab, un-minimize the target app's window (bring
                          it back from the Dock) instead of just activating the
                          app. Off by default (matches native macOS, which leaves
                          a minimized window minimized). macOS-only.
--alt-tab-switch          Also accept Option+Tab (Alt+Tab from the client) as an
                          app-switch trigger, in addition to Cmd+Tab. Off by
                          default. For clients/configs that forward Alt+Tab but
                          gate Win+Tab (e.g. mstsc's "Apply Windows key
                          combinations" when windowed). Option+Shift+Tab cycles
                          backward. macOS-only.
--alt-backtick-switch     Also accept Option+` (Alt+` from the client) as a
                          window-cycle trigger for the current app, in addition
                          to Cmd+`. Off by default. The Option+Tab analogue of
                          --alt-tab-switch, for clients that forward Alt+` but
                          gate Win-key combos. Option+Shift+` cycles backward.
                          macOS-only.
--alt-q-quit              Deliver Option+Q (Alt+Q from the client) as Cmd+Q, so
                          a Windows client can quit the focused app without the
                          Windows key. Off by default (Option+Q then reaches
                          apps as a normal key). Plain Option only —
                          Option+Shift+Q is NOT sent as Cmd+Shift+Q (log out).
                          macOS-only.
--alt-space-spotlight     Also accept Option+Space (Alt+Space from the client)
                          as the Spotlight trigger, in addition to Cmd+Space.
                          Off by default. For macOS clients, whose own Spotlight
                          takes Cmd+Space first. macOS-only.
--app-switcher-hud        Show a visual app-switcher overlay (icon row, like
                          macOS's native Cmd+Tab) on the remote during Cmd+Tab /
                          Option+Tab. Off by default. chillboizzrdp spawns a small helper
                          that draws a real on-screen panel, which ScreenCaptureKit
                          captures — so the client sees it. The switch behaves the
                          same with or without it. macOS-only.
--map-ctrl-to-cmd         Remap Windows editing shortcuts from Ctrl to Cmd so
                          Windows muscle memory works on macOS: Ctrl+C/V/X/A/Z/S/
                          F/N/T/W/O/P/R/G (and Shift variants, e.g. Ctrl+Shift+Z =
                          redo) fire as the Cmd equivalent. Off by default (then
                          Ctrl reaches remote apps unchanged, so macOS shortcuts
                          need the client's Win/Super key). Cmd+Q is never produced
                          (Q excluded); nav keys untouched. Always suppressed when a
                          terminal is frontmost so Ctrl+C stays SIGINT. macOS-only.
--no-remap-apps LIST      Comma-separated bundle ids where --map-ctrl-to-cmd is
                          suppressed, on top of the built-in terminal list. For
                          apps with an embedded terminal that can't be auto-detected
                          (front app is the IDE, not a TTY), e.g.
                          --no-remap-apps com.microsoft.VSCode. macOS-only.
--reverse-scroll          Reverse the mouse-wheel direction (vertical and
                          horizontal) for the remote session. For a Mac with
                          natural scrolling on: macOS applies it to chillboizzrdp's
                          scroll events too, and a local tool that un-reverses
                          the physical wheel (LinearMouse etc.) doesn't see
                          them. Off by default. macOS-only.
--enable-mac-pointer-moves  Send the Mac pointer position to the client when the
                          pointer moves on the Mac (a local mouse or trackpad,
                          an app that warps it), not by the client's input.
                          Off by default: tested with mstsc only. macOS-only.
--keyboard-layout SPEC    Force a keyboard layout for non-US clients instead of
                          auto-detecting it from the client. By default the
                          layout is auto-detected from the client's announced
                          KLID (US/unknown keep the positional keycode path);
                          pass a name (`french`, `de`, `azerty`), a Windows KLID
                          (`0x040C`), or a macOS input-source id to force one, or
                          `none` to disable translation. Keys are translated via
                          UCKeyTranslate and posted as Unicode; the Mac's own
                          input source is untouched. macOS-only.
--fps N                   Frame rate cap (default 60, or 15 with --no-h264
                          — see [video.md](video.md) for why H.264 wants the higher rate)
--no-h264                 Send legacy bitmaps only. By default the display is
                          H.264 over EGFX (AVC420), hardware-encoded via
                          VideoToolbox, and clients that don't negotiate H.264
                          get legacy bitmaps. Config key: ENABLE_H264=0.
                          --enable-h264 is still accepted and does nothing.
                          See [video.md](video.md).
--bitrate N               Target H.264 bitrate in Mbps (default 6; only with
                          H.264). Raise it (8–12) for sharper detail if
                          you have bandwidth headroom. With --adaptive-bitrate it
                          is the ceiling, not a fixed target. Config key: BITRATE
                          (the menu-bar controller's Media section sets it).
--keyframe-interval SECS  H.264 periodic keyframe (IDR) interval in seconds
                          (default 2; only with H.264). Safety net for
                          transient decode glitches; fractional values OK.
--keyframe-on-change      Force on-change H.264 keyframes (OFF by default; only
                          with H.264): an IDR on large changes (window-
                          to-front, scroll, app launch) and briefly after a click.
                          The periodic interval + flush-burst already cover this,
                          so enable it only if big updates lag. See [video.md](video.md).
--flush-frames N          Trailing frames re-sent after each change to drain
                          mstsc's presentation buffer (default 4; only with
                          H.264). Stops the last keystroke before a pause
                          lagging until the next keyframe. 0 disables. See [video.md](video.md).
--no-lossless-text        Do not send text losslessly (default ON; only with
                          H.264). Each H.264 frame updates only the
                          32-pixel tiles that changed, and 200 ms after the screen
                          stops changing the changed tiles with few colors (text,
                          UI) are sent again with ClearCodec, which is lossless:
                          H.264 4:2:0 blurs colored text. Costs a burst of data and
                          some CPU after each change. Single-monitor sessions only;
                          off with --capture-nv12. Config: LOSSLESS_TEXT=0.
                          See [video.md](video.md).
--enable-aac              Compress system audio as AAC-LC over RDPSND
                          (WAVE_FORMAT_AAC_MS) instead of raw PCM — ~11x less
                          audio bandwidth. Clients that don't decode AAC fall
                          back to PCM automatically. Off by default (adds
                          ~40–50 ms latency). macOS-only. See [audio.md](audio.md).
--aac-bitrate BPS         AAC target bitrate in bits/sec (default 128000; only
                          with --enable-aac). 96000 saves the most bandwidth,
                          192000 is near-transparent.
--no-lazy-paste           Opt out of lazy Windows→Mac file paste (default ON).
                          With lazy, temp files are pre-sized but empty when the
                          copy lands and stream bytes only on Cmd-V, with macOS's
                          native "Preparing to paste" progress dialog. Pass this
                          to fall back to the eager path (downloads everything
                          on copy, auto-fires Cmd-V into Finder when done).
                          See [file-copy.md](file-copy.md).
--no-rich-clipboard       Copy plain text and images only. By default formatted
                          text also crosses the clipboard in both directions
                          (Word, Outlook or a browser <-> Mail, Notes, Pages),
                          at the cost of fetching the formatted version as well
                          on every Windows copy. Config key: RICH_CLIPBOARD=0.
--enable-drive-redirection  Let the connecting client redirect its local
                          drive(s) (mstsc: Local Resources → Drives; FreeRDP:
                          /drive:NAME,PATH); the Mac mounts each as a real
                          read-write volume in Finder (in-process NFS + built-in
                          mount_nfs, no root/kext/FUSE). Off by default. See
                          [drive-redirection.md](drive-redirection.md). macOS-only.
--enable-smartcard-redirection  Let the connecting client redirect its
                          smart-card reader (mstsc: Local Resources → More →
                          Smart cards; FreeRDP: /smartcard) so macOS apps can use
                          the card through it (MS-RDPESC). Off by default.
                          Requires installing the PC/SC IFD handler once + a USB
                          trigger device — see [smart-card-redirection.md](smart-card-redirection.md).
                          macOS-only.
--enable-usb-redirection  EXPERIMENTAL. Let the connecting client redirect a
                          physical USB device; chillboizzrdp presents it as a REAL local
                          device — e.g. a redirected flash drive mounts in Finder.
                          Off by default. The client must opt in too. mstsc gates
                          this behind Group Policy: enable "Allow RDP redirection of
                          other supported RemoteFX USB devices from this computer"
                          (Computer Config → Admin Templates → Windows Components →
                          Remote Desktop Services → Remote Desktop Connection Client →
                          RemoteFX USB Device Redirection) and reboot — only then does
                          the device show under Local Resources → More → USB. FreeRDP:
                          /usb:... (no policy needed). Generic USB redirection
                          (MS-RDPEUSB) via a user-space virtual USB host controller,
                          so it needs the entitled signed+provisioned build (a plain
                          build no-ops). Mass storage is verified; other device
                          classes are untested. macOS-only. See
                          [usb-redirection-feasibility.md](usb-redirection-feasibility.md).
--enable-camera-redirection  Let the connecting client redirect its WEBCAM; chillboizzrdp
                          presents it as a REAL macOS camera — "chillboizzrdp Camera"
                          appears in Photo Booth / Zoom / FaceTime / Teams showing
                          the client's live video. Off by default (and the default
                          runtime path is byte-identical when off). **For a webcam,
                          use this rather than --enable-usb-redirection** — mstsc
                          routes webcams over this channel (MS-RDPECAM) and refuses
                          the raw-USB reads the USB path would need.
                          The client must opt in too: mstsc = Local Resources → More
                          → "Video capturing devices", ticked BEFORE connecting.
                          REQUIRES the "chillboizzrdp Camera" system extension to be
                          installed + activated ONCE — it ships inside
                          chillboizzrdpController.app; open the controller and choose
                          "Enable chillboizzrdp Camera…", then approve it in System Settings
                          → General → Login Items & Extensions → Camera Extensions.
                          That needs the signed + notarized build (the entitlement is
                          self-serviceable — no Apple approval). Without the
                          extension chillboizzrdp still negotiates and decodes; it just has
                          no camera to feed. Pipeline: H.264 over the RDCamera DVC →
                          VideoToolbox decode → CoreMediaIO sink (zero-copy).
                          For debugging, `CAMERA_DUMP=1` in config.env (env
                          `CHILLBOIZZRDP_CAMERA_DUMP=1`) additionally writes the raw H.264
                          stream (~10 MiB cap) + the first few decoded frames as PNG
                          to $TMPDIR and logs average luma; off by default.
                          macOS-only. See
                          [camera-extension-setup.md](camera-extension-setup.md).
--enable-microphone-redirection  EXPERIMENTAL. Let the connecting client redirect
                          its MICROPHONE; chillboizzrdp presents it as a real macOS input
                          device — "chillboizzrdp Microphone" appears in System Settings →
                          Sound → Input and in Zoom / FaceTime / QuickTime / Teams,
                          carrying the client's live audio. Off by default (and the
                          default runtime path is byte-identical when off).
                          The client must opt in too: mstsc = Local Resources →
                          Remote audio → Settings → "Record from this computer";
                          FreeRDP = /microphone.
                          REQUIRES the "chillboizzrdp Microphone" driver to be installed
                          ONCE — chillboizzrdp.app bundles it; open the controller →
                          Settings → Media → Microphone → "Install chillboizzrdp
                          Microphone…" (one admin prompt; Core Audio restarts,
                          briefly interrupting sound). The same place updates or
                          removes it. Without the driver chillboizzrdp still receives the
                          audio; it just has no device to feed.
                          Privacy: other user accounts on this Mac can listen to the
                          mic while a session is streaming (they cannot inject
                          audio, and nothing is kept after the session ends).
                          44.1 kHz only for now (16-bit PCM) — mstsc offers it; a
                          client that can't gets no mic (chillboizzrdp logs why).
                          For debugging, `MIC_DUMP=1` in config.env (env
                          `CHILLBOIZZRDP_MIC_DUMP=1`) writes the received audio to a WAV
                          file under $TMPDIR instead of feeding the device.
                          macOS-only.
--no-mute-on-minimize     Opt out of muting audio while the client window is
                          minimized (default ON). When the client sends the
                          standard `SuppressOutput` PDU on minimize, the server
                          stops emitting Wave PDUs so the client's audio queue
                          drains naturally; on refocus, audio resumes in sync
                          with the freshly IDR'd video. Pass this to keep audio
                          flowing through a minimize (preserves "minimized
                          YouTube keeps playing on the Mac speakers") at the
                          cost of accepting that drift on refocus. See [audio.md](audio.md).
--cert-dir PATH           Persisted self-signed TLS cert (default ~/Library/Application Support/chillboizzrdp)
--cert PATH / --key PATH  Operator-supplied TLS cert + key (PEM) — serve a real CA / ACME /
                          Let's Encrypt cert instead of self-signed. Both required; no
                          silent self-sign fallback. Config: TLS_CERT / TLS_KEY.
--log-dir PATH            Directory for the rotating log file (chillboizzrdp.log + N
                          logrotate-style archives). Defaults to ~/Library/Logs when
                          headless (e.g. under the LaunchAgent), or stdout when
                          interactive. Size-bounded; see CHILLBOIZZRDP_LOG_MAX_BYTES /
                          CHILLBOIZZRDP_LOG_MAX_FILES below. Config: LOG_DIR.
--audit-file PATH         Additionally write the security audit events (connection
                          accept/reject/auth/disconnect) to PATH as JSON lines for a
                          SIEM/SOC log collector. OFF by default; audit lines still
                          appear in chillboizzrdp.log. Self-rotating. CHILLBOIZZRDP_AUDIT_JSON=1
                          enables it at the default <log-dir>/chillboizzrdp-audit.log.
                          Config: AUDIT_FILE. See docs/siem-forwarding.md.
--virtual-display         Serve a headless virtual display at --width × --height
                          instead of mirroring the primary panel — local screen
                          stays untouched. Requires --width and --height.
--make-primary            Promote the virtual display to system primary (the one
                          with the menu bar). Only valid with --virtual-display.
--detach-primary          While a client is connected, disable every physical
                          display (backlights off, no menu bar). Restored on
                          disconnect / exit. Only with --virtual-display.
--capture-primary         Alternative to --detach-primary: exclusive
                          CGDisplayCapture of every physical display, then
                          gamma-clamp to black. Panels stay backlit but render
                          solid black. Use when --detach-primary doesn't
                          actually blank the panel on your hardware. Mutually
                          exclusive with --detach-primary. Only with
                          --virtual-display.
                          ⚠ SECURITY: while this is engaged the Mac CANNOT BE
                          LOCKED — Apple menu > Lock Screen silently does nothing
                          (loginwindow can't draw onto a CGDisplayCaptured
                          display). The black panel is gamma trickery, not a lock,
                          and reverts to a live unlocked desktop if chillboizzrdp exits.
                          Treat the machine as physically unsecured while a
                          session is engaged. Experimentally confirmed; see
                          known-quirks.md.
--shield-primary          Third headless mode: cover every physical display with
                          a black window (a helper process) instead of capturing
                          it. Unlike --capture-primary the Mac CAN be locked.
                          Config PRIMARY_MODE=shield. Only with --virtual-display.
--block-local-input       Privacy mode. While a client is connected, discard the
                          Mac's own keyboard, clicks, scroll and gestures (an
                          event tap); remote input is unaffected. The pointer
                          sprite can still move. Config BLOCK_LOCAL_INPUT.
--lock-before-unshield    Privacy mode (needs --lock-on-disconnect, pair with
                          --auto-unlock). On disconnect, lock and wait for the
                          lock to be confirmed BEFORE the shield comes down, so
                          the desktop is never shown. Config LOCK_BEFORE_UNSHIELD.
--shield-watchdog         Privacy mode (needs --shield-primary). Re-assert the
                          shield every second; lock the Mac if it can't be kept
                          up. Config SHIELD_WATCHDOG.
--park-virtual-display    Move the idle virtual display to a corner of the
                          leftmost panel so it doesn't sit between monitors.
                          Config PARK_VIRTUAL_DISPLAY.
                          Full details of these five: cli.md.
--enable-udp-multitransport  Opt-in. Offer RDP UDP multitransport
                          (MS-RDPEMT over reliable RDPEUDP) and bind a UDP
                          listener on the same address/port as TCP. On its own,
                          EGFX still rides TCP (a proven safe spike) — add
                          --udp-migrate-egfx to move the video. Input/audio/
                          clipboard always ride TCP. As far as is known, the
                          first OSS RDP *server* with a working UDP data path.
                          Off by default.
--udp-migrate-egfx        EXPERIMENTAL, opt-in (needs --enable-udp-multitransport).
                          Migrate the H.264/EGFX video channel onto the reliable
                          UDP tunnel via MS-RDPEDYC Soft-Sync (verified on mstsc).
                          Clean-link optimal: the reliable tunnel is an ordered
                          stream, so under packet loss it head-of-line-blocks
                          like TCP — but an auto-recovery watchdog de-migrates
                          EGFX back to TCP on a wedge (no more freeze-until-
                          reconnect; audio always rode TCP). Off by default.
                          With --enable-lossy-audio too, a second (reliable)
                          tunnel carries the video next to the lossy one for
                          audio (CHILLBOIZZRDP_UDP_SECOND_TUNNEL=0 turns it off).
--adaptive-bitrate        On by default from config.env since 1.2.2
                          (ADAPTIVE_BITRATE=0 turns it off). Congestion-responsive H.264 rate control on
                          both the UDP tunnel and the TCP path (only with
                          H.264): an AIMD controller reads the client's
                          frame-ack lag (EWMA-smoothed) + retransmits and live-
                          adjusts the encoder bitrate within [floor, --bitrate
                          ceiling] — backs off under congestion, climbs back when
                          clear. So --bitrate becomes a ceiling, not a fixed
                          target: set it high (e.g. 8) and let it adapt. Off by
                          default.
--enable-lossy-audio      Opt-in (implies --enable-udp-multitransport;
                          needs --enable-aac + H.264). Stream RDPSND audio
                          over a LOSSY UDP/DTLS tunnel instead of TCP — the loss-
                          resilient audio path. AAC Wave2 data rides a lossy
                          RDPEUDP flow (deliver-on-arrival, no retransmit) and each
                          datagram is sent TWICE (the client's DTLS anti-replay
                          dedups), so an independent-loss link of rate p drops a
                          payload only at p^2. Verified smooth on mstsc at
                          5/10/15% loss where single-send glitches. Off by default.
--stats-endpoint          Expose a READ-ONLY live-telemetry
                          endpoint the menu-bar controller's Status pane reads:
                          current H.264 bitrate + ceiling, link RTT, standing
                          queue, fps, frames sent, session size. One JSON line per
                          connect, then closes — NO disk writes (the snapshot is
                          in-memory, updated in the encode path). Default OFF; the
                          runtime path is a byte-identical no-op when off. Carries
                          no client IP/hostname. A Unix socket next to config.env
                          (stats.sock, mode 0600, this user only).
                          Config key: STATS_ENDPOINT.
--relay-socket            Also accept connections from a relay on this Mac (a
                          tunnel or reverse proxy) through a private Unix socket
                          next to config.env (relay.sock, mode 0600, this user
                          only). Each connection must start with a PROXY protocol
                          v2 header naming the client; that address is used for
                          the login lockout, the rate limit and the audit log.
                          TLS and NLA still run end to end with the client; the
                          TCP listener never reads a PROXY header. Refused logons
                          through the relay are also capped across all addresses
                          (RELAY_MAX_FAILURES, default 20, 0 = no cap, within
                          RELAY_FAILURE_WINDOW_SECS, default 3600). Default OFF.
                          Config key: RELAY_SOCKET. See ../relay-socket.md.
```

Dùng `RUST_LOG=debug` để có log chi tiết. Khi dùng `RUST_LOG`, `rustls=error` được thêm vào trừ khi
giá trị đó có nhắc tới `rustls` (mstsc gửi IP của server làm SNI, và rustls cảnh báo về điều đó ở mỗi
lần kết nối). Một giá trị `RUST_LOG` không hợp lệ sẽ không được dùng: chillboizzrdp ghi một cảnh báo
khi khởi động và dùng bộ lọc mặc định.

### Siết chặt xác thực (biến môi trường, bật mặc định)

Đứng trước cổng NLA/CredSSP, chillboizzrdp giới hạn tần suất và khóa tạm thời (ngắn, tăng dần) các IP
nguồn dội liên tục vào cổng, đồng thời ghi một dòng audit cho mỗi kết nối. **Loopback
(`127.0.0.1`/`::1`) được miễn khi server chỉ lắng nghe trên loopback**, nên bạn không thể tự khóa
mình khi dùng cục bộ; khi `--bind` mở server ra các máy khác, kết nối loopback cũng bị tính
(`GUARD_EXEMPT_LOOPBACK=1` để vẫn miễn cho chúng). Giá trị mặc định khá thận trọng; các
biến này chỉ có dạng biến môi trường (không có flag CLI) và có thể đặt qua `config.env` (key tương
ứng được ghi kèm) hoặc trong `EnvironmentVariables` của plist LaunchAgent:

```
CHILLBOIZZRDP_CONN_GUARD=1               # master switch (0/off = disable rate-limit + lockout)   [config.env: CONN_GUARD]
CHILLBOIZZRDP_AUDIT_LOG=1                # connection audit log (independent of the guard)          [AUDIT_LOG]
CHILLBOIZZRDP_GUARD_RL_MAX=10            # max attempts per window per IP (0 = no rate-limit)        [GUARD_RL_MAX]
CHILLBOIZZRDP_GUARD_RL_WINDOW_SECS=60    # rate-limit sliding window                                 [GUARD_RL_WINDOW_SECS]
CHILLBOIZZRDP_GUARD_FAIL_THRESHOLD=5     # consecutive refused logons before lockout (0 = no lockout) [GUARD_FAIL_THRESHOLD]
CHILLBOIZZRDP_GUARD_FAILFAST_SECS=3      # audit label only: unauthenticated errors this fast log as failures  [GUARD_FAILFAST_SECS]
CHILLBOIZZRDP_ALLOW_FROM=100.64.0.0/10   # only these source networks (+ loopback) may connect          [ALLOW_FROM]
CHILLBOIZZRDP_GUARD_COOLDOWN_BASE_SECS=30  # first lockout length, doubles per extra failure          [GUARD_COOLDOWN_BASE_SECS]
CHILLBOIZZRDP_GUARD_COOLDOWN_MAX_SECS=900  # lockout escalation cap (15 min)                          [GUARD_COOLDOWN_MAX_SECS]
CHILLBOIZZRDP_GUARD_MAX_PENDING=3        # connections per address awaiting a login verdict (0 = no cap)  [GUARD_MAX_PENDING]
CHILLBOIZZRDP_GUARD_EXEMPT_LOOPBACK=     # loopback bypasses the guard; default: only when BIND is loopback  [GUARD_EXEMPT_LOOPBACK]
```

Việc khóa **tăng dần và tự hết hạn** (không cần mở khóa thủ công): với giá trị mặc định, nó kích hoạt
ở lần thất bại liên tiếp thứ 5, rồi 30s → 60 → 120 → 240 → 480 → 900s (mức trần) khi IP đó tiếp tục
thất bại sau mỗi lần hết thời gian chờ. Một lần thất bại là một **lần đăng nhập NLA bị từ chối** (kể cả
khi cố chiếm phiên trong lúc một phiên khác đang chạy), và **chỉ một lần đăng nhập được chấp nhận mới
đưa IP đó về 0**; cách một kết nối chưa xác thực kết thúc thì không tính và cũng không xoá bộ đếm. Một
client đã xác thực rồi mới gặp lỗi (mstsc reconnect-blank, đường truyền chập chờn) không bao giờ bị tính. Các dòng audit
được gắn tag `chillboizzrdp::audit`: `grep 'chillboizzrdp::audit' ~/Library/Logs/chillboizzrdp.log` hiển thị
`event="accept|reject|auth|disconnect"` kèm `src_ip`/`src_port`, và (với reject) lý do cùng
thời điểm được thử lại. Event `auth` là kết quả đăng nhập CredSSP/NLA tường minh
(`outcome="success"` hoặc `"did_not_complete"` kèm `reason`), được ghi một lần cho mỗi kết nối khi
quá trình xác thực có kết quả (đường single-process). **Lưu ý khi nâng cấp:** các trường audit dạng
dễ đọc này đã được đổi tên để có schema ổn định — `ip`→`src_ip`, `port`→`src_port`, cùng các trường
mới `schema_version`/`chillboizzrdp_version`/`host` — nên hãy trỏ lại mọi parser bạn đang chạy trên
các dòng audit trong `chillboizzrdp.log` (luồng JSON có cấu trúc bên dưới mới là đích parse được khuyến
nghị từ nay về sau).

**Với SIEM/SOC**, trỏ `--audit-file` (hoặc `CHILLBOIZZRDP_AUDIT_JSON=1`) tới một file riêng để
nhận chính các event audit đó dưới dạng **JSON lines** có cấu trúc (với `schema_version` có phiên bản,
`src_ip`/`src_port`, `event`, `reason`, `outcome`, …) trên một luồng riêng tự xoay vòng — đúng
định dạng mà một log collector (Vector / Fluent Bit / rsyslog / Splunk UF / Elastic Agent) theo dõi và
chuyển tiếp. Luồng JSON được ghi độc lập với `RUST_LOG`, nên một bộ lọc vận hành ít log sẽ không bao
giờ chặn mất các event bảo mật. macOS không có sẵn daemon syslog qua mạng đúng nghĩa (unified
logging đã thay thế nó), nên dùng một collector agent là cách được hỗ trợ để đưa log ra ngoài máy. Schema
đầy đủ + cấu hình collector để copy-paste: **`docs/siem-forwarding.md`**.

(Xoay vòng log cũng chỉnh được qua biến môi trường: `CHILLBOIZZRDP_LOG_MAX_BYTES` (mặc định 10 MiB) và
`CHILLBOIZZRDP_LOG_MAX_FILES` (mặc định 5); xem `--log-dir`. File audit có cặp biến riêng
`CHILLBOIZZRDP_AUDIT_LOG_MAX_BYTES` / `CHILLBOIZZRDP_AUDIT_LOG_MAX_FILES`.)

### Blank recovery + tự kết nối lại (bật mặc định khi dùng H.264)

Cơ chế tự chữa lỗi mstsc reconnect-blank (màn hình đen khi kết nối lại): khi phát hiện màn hình đen,
server gửi một Deactivation–Reactivation lõi thuần túy, khiến mstsc map lại surface nó đang giữ và
hiển thị lại **ngay tại chỗ** (~1-2 s, không ngắt kết nối); việc cắt kết nối — được chữa nhờ
auto-reconnect cookie của client — chỉ là phương án dự phòng. Việc phát hiện **có tính đến đường
truyền**: server đo TCP RTT của từng kết nối và, trên đường truyền chậm (≥ 80 ms) nơi tín hiệu phát
hiện không đáng tin, sẽ đứng ngoài thay vì cắt một phiên đang chạy tốt. Giá trị mặc định phù hợp với
hầu hết mọi người; chỉnh qua `config.env` (key được ghi kèm) hoặc các biến môi trường `CHILLBOIZZRDP_*`
tương ứng:

```
BLANK_RECOVERY=1              # master switch (0 = disable the detector entirely)   [env: CHILLBOIZZRDP_BLANK_RECOVERY]
BLANK_RECOVERY_REACTIVATE=1   # 1 = reactivate-in-place (heals mstsc); 0 = drop-only  [CHILLBOIZZRDP_BLANK_RECOVERY_REACTIVATE]
BLANK_RECOVERY_MAX_RTT_MS=80  # stand down at/above this link RTT (0 = always armed)  [CHILLBOIZZRDP_BLANK_RECOVERY_MAX_RTT_MS]
AUTO_RECONNECT=1              # 0 = don't provision the auto-reconnect cookie         [CHILLBOIZZRDP_AUTO_RECONNECT]
```

Các tham số chuyên sâu về cửa sổ/thời gian — cùng các key `config.env`, hiếm khi cần đến (giá trị
mặc định phù hợp với hầu hết mọi người):

```
BLANK_RECOVERY_ARM_MS=3000              # skip the connect-time churn before the detector evaluates     [CHILLBOIZZRDP_BLANK_RECOVERY_ARM_MS]
BLANK_RECOVERY_MIN_QOE=24               # all-zero QoE reports (~3 s) to declare an ACTIVE blank         [CHILLBOIZZRDP_BLANK_RECOVERY_MIN_QOE]
BLANK_RECOVERY_MAX_WAIT_MS=4000         # wall-clock fast-path: declare a STATIC blank after this many ms  [CHILLBOIZZRDP_BLANK_RECOVERY_MAX_WAIT_MS]
BLANK_RECOVERY_MIN_WALL_REPORTS=1       # min all-zero reports the fast-path needs (skips QoE-less clients)  [CHILLBOIZZRDP_BLANK_RECOVERY_MIN_WALL_REPORTS]
BLANK_RECOVERY_HEAL_CONFIRM_MS=8000     # after a reactivation, wait this long for a sustained heal before the fallback drop  [CHILLBOIZZRDP_BLANK_RECOVERY_HEAL_CONFIRM_MS]
BLANK_RECOVERY_POST_ATTEMPT_ZEROS=3     # after a reactivation, drop on this many zero-render reports...  [CHILLBOIZZRDP_BLANK_RECOVERY_POST_ATTEMPT_ZEROS]
BLANK_RECOVERY_POST_ATTEMPT_WINDOW_MS=10000  # ...within this window (0 disables)              [CHILLBOIZZRDP_BLANK_RECOVERY_POST_ATTEMPT_WINDOW_MS]
BLANK_RECOVERY_RETRY_MS=4000            # spacing between recovery attempts                              [CHILLBOIZZRDP_BLANK_RECOVERY_RETRY_MS]
BLANK_RECOVERY_MAX_ATTEMPTS=1           # forced to >=2 when REACTIVATE=1 so the drop can be attempt 2   [CHILLBOIZZRDP_BLANK_RECOVERY_MAX_ATTEMPTS]
BLANK_RECOVERY_MAX_CONSECUTIVE_DROPS=3  # storm guard: stop dropping after N blank-drops with no heal between  [CHILLBOIZZRDP_BLANK_RECOVERY_MAX_CONSECUTIVE_DROPS]
```

Client không có QoE (FreeRDP) và đường truyền RTT cao không bao giờ bị can thiệp. Một tầng
"established-session" sâu hơn — `BLANK_RECOVERY_{MIN_RENDER_REPORTS, ESTABLISHED_REPORTS,
ESTABLISHED_MIN_QOE, ESTABLISHED_MAX_WAIT_MS, ESTABLISHED_WALL_REPORTS}` — chấp nhận các khoảng
zero-EDR ngắn mà một client khỏe mạnh tạo ra giữa phiên; xem các ghi chú về blank recovery
trong `docs/known-quirks.md` để biết toàn bộ câu chuyện và lịch sử tinh chỉnh.

## Chế độ headless

`--virtual-display --width W --height H` tạo một màn hình headless thông qua API riêng không được công bố `CGVirtualDisplay*` và phục vụ nó qua RDP thay vì mirror màn hình của Mac. Nó hoạt động như khi cắm thêm một màn hình ngoài — phiên remote có desktop riêng ở độ phân giải được yêu cầu, còn bạn vẫn dùng Mac tại chỗ như bình thường. Thêm `--make-primary` để màn hình ảo có menu bar, nhờ đó cửa sổ ứng dụng mới sẽ mở ở đó.

Để headless *hoàn toàn* khi có client kết nối, hãy chọn một. Trong `config.env`, key tương ứng là
`PRIMARY_MODE` (`none`, `detach`, `capture` hoặc `shield`); key cũ `CAPTURE_PRIMARY=1` vẫn được đọc như
`capture` khi `PRIMARY_MODE` chưa đặt hoặc là `none`.

- **`--detach-primary`** — tắt đèn nền trên mọi màn hình tích hợp / màn hình ngoài qua `CGSConfigureDisplayEnabled`. Gọn gàng nhất về mặt hình ảnh. Trên một số phiên bản macOS / màn hình, transaction tắt màn hình báo thành công nhưng panel vẫn hiển thị desktop; nếu gặp trường hợp đó, chuyển sang:
- **`--capture-primary`** — chiếm `CGDisplayCapture` độc quyền trên mọi màn hình vật lý và ép gamma LUT ánh xạ mọi giá trị đầu vào thành màu đen. Đèn nền vẫn sáng nhưng panel hiển thị màu đen hoàn toàn. Hoạt động ở mọi nơi cho phép capture; chỉ dùng các symbol CG công khai.

Cả hai đều khôi phục bố cục ban đầu khi client cuối cùng ngắt kết nối, và cả hai đều tự hoàn nguyên khi gặp `SIGKILL` / panic (không cần đăng xuất). Hãy thử `--detach-primary` trước; chuyển sang `--capture-primary` nếu phần cứng của bạn không tuân theo lệnh tắt.

> **⚠ Lưu ý bảo mật cho `--capture-primary`: không thể khóa Mac khi chế độ này đang hoạt động.**
> Chọn Apple menu → Lock Screen (hoặc ⌃⌘Q) có vẻ hoạt động nhưng thực ra không làm gì cả — Mac
> vẫn mở khóa hoàn toàn, nên bất kỳ ai tiếp cận được máy đều có thể di chuột và vào thẳng phiên của
> bạn. `CGDisplayCapture` chiếm quyền độc quyền các panel và `loginwindow` không thể vẽ màn hình khóa
> lên một màn hình đã bị capture. Màn hình đen là một phép kẹp gamma, **không phải** một ranh giới bảo
> mật — nó trở lại thành desktop đang chạy, chưa khóa nếu chillboizzrdp thoát hoặc bị kill.
> Đã được cô lập bằng thực nghiệm (tắt capture → khóa bình thường; kill `caffeinate` của chúng tôi không
> thay đổi gì), nên vấn đề này chỉ riêng chế độ capture — **một phiên `--virtual-display` thông thường vẫn
> khóa được bình thường**. Để bảo vệ Mac, hãy ngắt kết nối (capture được nhả khi client cuối cùng ngắt
> kết nối) hoặc đừng dùng chế độ capture. Mở khóa từ xa đằng nào cũng không thể: macOS chặn input tổng
> hợp vào cửa sổ đăng nhập. Xem known-quirks.md.

## Ví dụ

```bash
# Default — loopback only, mirror primary panel, prompt for password.
./chillboizzrdp

# Accept LAN connections, force a non-$USER account.
# NETWORK EXPOSURE: --bind 0.0.0.0 opens the port to your LAN. Keep it on a
# network you control. Do NOT port-forward / expose it to the public internet —
# even with TLS + NLA/CredSSP + rate-limit/lockout, the production answer for any
# RDP server is to reach it over a VPN or an RD Gateway, never a raw public IP.
./chillboizzrdp --bind 0.0.0.0:3390 --username yourname

# Higher frame rate, custom cert dir.
./chillboizzrdp --fps 30 --cert-dir ~/.chillboizzrdp-certs

# Legacy bitmaps only, not H.264 (the default). H.264 has much lower bandwidth
# and looks crisper on mstsc / Microsoft Remote Desktop / FreeRDP / Thincast;
# use this only for a client that has trouble with it.
./chillboizzrdp --no-h264

# Make Windows shortcuts (Ctrl+C/V/X/…) drive macOS copy/paste; keep VSCode's
# integrated terminal on real Ctrl.
./chillboizzrdp --map-ctrl-to-cmd --no-remap-apps com.microsoft.VSCode

# Verbose logs (DEBUG level).
./chillboizzrdp -v

# Headless virtual display at 1440p — local Mac screen stays available.
./chillboizzrdp --virtual-display --width 2560 --height 1440

# Same, but the virtual display owns the menu bar (drive it as your main desktop).
./chillboizzrdp --virtual-display --width 2560 --height 1440 --make-primary

# Fully headless on connect: physical panels go dark, revived on disconnect.
./chillboizzrdp --virtual-display --width 2560 --height 1440 --detach-primary

# Same idea, for hardware where --detach-primary doesn't actually blank the panel.
./chillboizzrdp --virtual-display --width 2560 --height 1440 --capture-primary

# Non-interactive launch: password from Keychain.
./chillboizzrdp --keychain

# Quick dev test on loopback — skips PAM, accepts --password verbatim.
./chillboizzrdp --skip-auth --password test

# Use the eager Windows→Mac file paste path (default is lazy / on-demand).
./chillboizzrdp --no-lazy-paste
```
