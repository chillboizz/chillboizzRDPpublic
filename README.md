**English** | [Tiếng Việt](#tiếng-việt)

# chillboizzRDP

An RDP server for macOS: connect to your Mac from the Windows App (iPhone, iPad, Mac, Windows),
`mstsc` or FreeRDP and use it as if you were sitting at it. This repository only holds the
downloads.

## Install

1. Download `chillboizzrdp-<version>.dmg` from the latest release under
   [Releases](../../releases/latest).
2. Open it and drag `chillboizzrdp.app` to Applications.
3. Open the app. The first time, macOS blocks it because it isn't signed by Apple: go to
   **System Settings → Privacy & Security** and click **Open Anyway**.
4. Click the display icon in the menu bar and choose **Start (first run sets up)**. It asks for
   your Mac password, and then for the Screen Recording and Accessibility permissions.

Needs macOS 14 or later, on Apple Silicon or Intel.

## Update

The app checks for a new release every Friday and shows an ↑ next to its menu-bar icon. Install
the new DMG over the old app: your settings, password and permissions stay. Each release says
what changed, so you can decide whether to update.

To check a download, compare its SHA-256 with the `.sha256` file next to it:
`shasum -a 256 chillboizzrdp-<version>.dmg`.

---

## Tiếng Việt

Server RDP cho macOS: kết nối vào Mac từ Windows App (iPhone, iPad, Mac, Windows), `mstsc` hoặc
FreeRDP và dùng như đang ngồi trước máy. Repo này chỉ chứa file tải về.

### Cài đặt

1. Tải `chillboizzrdp-<phiên bản>.dmg` ở bản phát hành mới nhất trong
   [Releases](../../releases/latest).
2. Mở file, kéo `chillboizzrdp.app` vào Applications.
3. Mở app. Lần đầu macOS sẽ chặn vì app không được Apple ký: vào **System Settings → Privacy &
   Security** và bấm **Open Anyway**.
4. Bấm biểu tượng màn hình trên thanh menu, chọn **Start (first run sets up)**. App sẽ hỏi mật khẩu
   Mac, rồi xin quyền Screen Recording và Accessibility.

Cần macOS 14 trở lên, chạy trên cả Apple Silicon và Intel.

### Cập nhật

Mỗi thứ Sáu app kiểm tra bản phát hành mới và hiện dấu ↑ cạnh biểu tượng trên thanh menu. Cài file
DMG mới đè lên app cũ: thiết lập, mật khẩu và quyền được giữ nguyên. Mỗi bản phát hành ghi rõ thay
đổi gì, để bạn quyết định có cập nhật hay không.

Để kiểm tra file tải về, so mã SHA-256 với file `.sha256` đi kèm:
`shasum -a 256 chillboizzrdp-<phiên bản>.dmg`.
