[English](../camera-extension-setup.md) | **Tiếng Việt**

# chillboizzrdp Camera — build và kích hoạt CoreMediaIO system extension (Phase 3)

Đây là runbook vận hành cho **Phase 3** của tính năng chuyển hướng camera: đưa
webcam được chuyển hướng (đã giải mã ở Phase 1+2) thành một camera macOS chọn được
("chillboizzrdp Camera") thông qua một **CoreMediaIO Camera system extension**. Tài liệu
gồm phần thiết lập một lần trên Apple Developer portal, cách build và cách kích hoạt.

**Trạng thái: Phase 3 đã HOÀN TẤT và ĐÃ KIỂM CHỨNG THỰC TẾ (2026-07-20).** Một
`.systemextension` lắp ráp thủ công (không dùng Xcode) kích hoạt được trên phần cứng
thật, và webcam của client được chuyển hướng qua MS-RDPECAM hiện ra như một camera macOS
trực tiếp trong Photo Booth. Trước khi thay đổi bất cứ điều gì ở đây, hãy đọc **"Bốn kiểu
lỗi im lặng"** ở cuối trang — mỗi lỗi đều xảy ra mà không báo lỗi gì và đã tốn khá nhiều
thời gian debug.

## Thành phần nào kích hoạt thành phần nào

- **`chillboizzrdpController.app`** (ứng dụng trên thanh menu, `gui/`) nhúng extension tại
  `Contents/Library/SystemExtensions/com.chillboizz.chillboizzrdp.controller.camera.systemextension`
  (tên file BẮT BUỘC trùng với bundle id) và kích hoạt nó
  qua `OSSystemExtensionRequest` (menu → **Enable chillboizzrdp Camera…**). Ứng dụng này cần
  entitlement `com.apple.developer.system-extension.install` cùng provisioning profile
  riêng. Nó **không** chạy trong sandbox.
- **`chillboizzrdp.app`** (server viết bằng Rust) không thay đổi — ở Phase 3b nó trở thành một
  *client* CoreMediaIO, cấp dữ liệu cho sink stream của extension. Nó không cần extension
  cũng như không cần entitlement mới nào.
- **Extension** (`chillboizzrdpcamera`, một bundle `SYSX`) chạy trong app sandbox, thuộc App
  Group dùng chung, và cung cấp camera ảo. Ở 3a nó phát ra một test pattern tĩnh.

## Yêu cầu bắt buộc (bẫy lỗi im lặng — phải đặt chính xác)

| Mục | Giá trị |
|---|---|
| Bundle id của extension | `com.chillboizz.chillboizzrdp.controller.camera` — BẮT BUỘC là con của app id controller |
| App id của controller | `com.chillboizz.chillboizzrdp.controller` |
| App Group | `<TeamID>.com.chillboizz.chillboizzrdp` (ví dụ `<TEAMID>.com.chillboizz.chillboizzrdp`) — chỉ đặt trên **extension** |
| `CMIOExtensionMachServiceName` | **giống hệt từng byte với App Group id** |
| Entitlement của extension | `app-sandbox`, `application-groups` (KHÔNG phải `device.camera`) |
| Entitlement của controller | chỉ `com.apple.developer.system-extension.install` (không sandbox) |
| Vị trí cài đặt | Đúng **`/Applications`** — KHÔNG phải `~/Applications`, KHÔNG chạy từ DMG (nếu không sẽ gặp `OSSystemExtensionErrorUnsupportedParentBundleLocation`) |
| Phân phối | Developer ID Application + **notarized** (không cần MAS; nhưng BẮT BUỘC notarize khi bật SIP) |

## Thiết lập một lần trên Apple Developer portal (tự làm được — không cần Apple duyệt)

Khác với entitlement USB host-controller (cần được cấp qua Feedback Assistant), mọi thứ ở
đây bạn đều tự làm được trong *Certificates, Identifiers & Profiles*.

1. **App Group** → Identifiers → **App Groups** → đăng ký id không có tiền tố `group`
   `com.chillboizz.chillboizzrdp` (portal lưu nó thành `<TeamID>.com.chillboizz.chillboizzrdp`).
2. **App ID của extension** → Identifiers → App IDs → `com.chillboizz.chillboizzrdp.controller.camera`
   → bật **App Groups**, gán group ở trên.
3. **App ID của controller** → `com.chillboizz.chillboizzrdp.controller` → bật capability
   **System Extension** (đây là thứ cho phép
   `com.apple.developer.system-extension.install`).
4. **Provisioning profile** (loại: **Developer ID**, vì ứng dụng phát hành ngoài MAS):
   - một profile cho `com.chillboizz.chillboizzrdp.controller` → tải về, ví dụ
     `chillboizzrdp-controller.provisionprofile`
   - một profile cho `com.chillboizz.chillboizzrdp.controller.camera` → ví dụ `chillboizzrdp-camera.provisionprofile`
     (entitlement app-group của extension cần một profile; entitlement hạn chế
     `system-extension.install` của controller thì chắc chắn cần).

## Build

Từ thư mục gốc của repo, khi đã thiết lập sẵn identity Developer ID và notary profile
(giống build USB có entitlement — xem `reference_developer_id_signing`):

```bash
CODESIGN_IDENTITY="Developer ID Application: <Your Name> (<TEAMID>)" \
NOTARIZE=1 NOTARY_PROFILE=chillboizzrdp-notary \
CAMERA_EXTENSION=1 \
PROVISION_PROFILE=/path/to/chillboizzrdp-controller.provisionprofile \
CAMERA_PROVISION_PROFILE=/path/to/chillboizzrdp-camera.provisionprofile \
APP_DIR=/Applications \
gui/make-tray-app.sh
```

`TEAM_ID` và `APP_GROUP` được suy ra tự động (`<TEAMID>`,
`<TEAMID>.com.chillboizz.chillboizzrdp`); đặt `APP_GROUP=` nếu bạn đã đăng ký một group
khác. Script này build extension (`make-camera-extension.sh`), nhúng và ký nó, ký
controller kèm entitlement và profile, notarize toàn bộ ứng dụng, rồi cài vào
`/Applications/chillboizzrdpController.app`.

## Kích hoạt

1. Trong lúc phát triển, bật dev mode để hệ điều hành bỏ qua việc kiểm tra phiên bản giữa
   các lần build lại: `systemextensionsctl developer on` (khởi động lại máy nếu chưa có
   hiệu lực; mỗi người báo một kiểu).
2. Mở `/Applications/chillboizzrdpController.app` → menu → **Enable chillboizzrdp Camera…**.
3. macOS sẽ chặn lại để chờ bạn phê duyệt: **System Settings → Privacy & Security**,
   cuộn tới *"System software from <your developer name> was blocked"* → **Allow**
   (menu có nút "Open Privacy & Security"). Có thể bạn cần chạy lại
   **Enable chillboizzrdp Camera…** sau khi phê duyệt.
4. Kiểm tra trạng thái: `systemextensionsctl list` → `activated enabled` cho
   `com.chillboizz.chillboizzrdp.controller.camera`.

## Kiểm chứng (Phase 3a + 3b + 3c — TẤT CẢ ĐÃ KIỂM CHỨNG THỰC TẾ, ĐẠT 2026-07-20)

1. **3a** — Mở **Photo Booth** (hoặc QuickTime → New Movie → menu chọn camera, hoặc phần cài
   đặt video của Zoom) → chọn **chillboizzrdp Camera** → bạn sẽ thấy **test pattern có sọc trắng
   quét ngang**. Điều đó xác nhận chuỗi ký/kích hoạt/nối CMIO hoạt động.
2. **3b + 3c** — Khi extension đang hoạt động, kết nối một RDP client, chuyển hướng webcam
   (Video capture devices) với `--enable-camera-redirection` được bật, và **webcam trực tiếp
   sẽ thay thế test pattern** trong Photo Booth. Điều này xác nhận luồng sink, định dạng
   `420v` và phần xác thực producer đều chạy thông suốt từ đầu đến cuối.

**Xác thực producer KHÔNG được áp dụng** — extension chấp nhận bất kỳ client nào khởi động
sink. Đây là giới hạn có chủ đích và đã được ghi nhận: CMIO không cung cấp danh tính client
nào đáng tin (`signingID` đúng nghĩa đen là `"unknown"`, và `SecCode` không thể đánh giá
một tiến trình bên ngoài từ trong sandbox của extension), nên chính sample của Apple lẫn
SinkCam cũng để hook này `return true` vô điều kiện. Xem kiểu lỗi #2 bên dưới — thêm một
bước kiểm tra xác thực ở đây sẽ âm thầm làm hỏng luồng dữ liệu.

**Theo dõi extension cần `sudo`** (nó chạy dưới role account `_cmiodalassistants`; không có
`sudo` bạn sẽ không thấy gì cả, trông như thể "nó không ghi log"):

```
sudo log show --last 5m --info --debug --predicate 'subsystem == "com.chillboizz.chillboizzrdp.camera"' --style compact
```

Cách kiểm tra sức khỏe nhanh nhất thực ra nằm ở phía chillboizzrdp — nó ghi log luồng sink
mỗi ~90 frame: `dropped_full=0` với `enqueued` tăng dần nghĩa là extension đang lấy dữ liệu
ra (hoạt động tốt); `enqueued` đứng yên ở mức dung lượng hàng đợi nghĩa là **không**.

## Lặp phát triển và gỡ bỏ

- **Thay một extension đang chạy thường cần khởi động lại máy** (một camera extension đang
  chạy và đang được dùng không thể hot-swap trong cùng một phiên — theo hướng dẫn của chính
  Apple). Dev mode bỏ yêu cầu *tăng phiên bản* nhưng chưa chắc bỏ được việc khởi động lại.
  Hãy tính trước một lần khởi động lại cho mỗi lần cài lại đáng kể.
- **Gỡ cài đặt:** hủy kích hoạt từ ứng dụng (một `deactivationRequest` — thêm mục menu nếu
  cần) hoặc xóa `chillboizzrdpController.app` (extension tự gỡ khi ứng dụng chủ bị xóa).
  `systemextensionsctl reset` xóa SẠCH mọi extension và thường cần tắt SIP — chỉ dùng như
  biện pháp cuối cùng.
- **Log:** `log stream --predicate 'subsystem == "com.chillboizz.chillboizzrdp.camera"'` cho
  extension; `log show --predicate 'process == "sysextd"'` cho lỗi kích hoạt.

## Bốn kiểu lỗi im lặng (tất cả ĐÃ DEBUG THỰC TẾ 2026-07-20 — đọc trước khi động vào phần này)

Mỗi lỗi dưới đây đều xảy ra **im lặng** — không lỗi, không log, và cả `codesign` lẫn
`CMIODeviceStartStream` đều báo thành công. Gộp lại chúng tốn gần trọn một ngày; không lỗi
nào đoán được từ tài liệu.

1. **Tên file bundle `.systemextension` phải trùng với `CFBundleIdentifier` của nó.**
   Nếu không, `OSSystemExtensionRequest` thất bại với *"unable to find any matched
   extension"* — yêu cầu thậm chí không tới được `sysextd`. (Cũng cần
   `CFBundleSupportedPlatforms`; xem phần tiếp theo.)
2. **`CMIOExtensionClient.signingID` đúng nghĩa đen là chuỗi `"unknown"`** với mọi
   client — nó KHÔNG phải định danh code-signing. Mọi bước kiểm tra xác thực so sánh với nó
   đều từ chối chính producer *hợp lệ*. Tệ hơn, một `authorizedToStartStream` trả về từ chối
   sẽ hiện ra phía producer dưới dạng một **OSStatus `-4` giả của `CMIODeviceStartStream`**,
   trông như lỗi chọn nhầm stream và dẫn bạn đi sai hướng. (Một bước kiểm tra `SecCode` ghim
   theo Team ID cũng vô dụng ở đây — nó không thể đánh giá một tiến trình bên ngoài từ trong
   sandbox của extension.) Hiện **không có cách đáng tin nào để xác thực sink producer**;
   sample của Apple và SinkCam đều để hook này `return true` vô điều kiện, và chúng tôi cũng vậy.
3. **`kCMIOStreamPropertyDirection` BỊ ĐẢO NGƯỢC so với ý nghĩa trong tài liệu.**
   Đo trên chính extension của chúng tôi (đăng ký source trước, sink sau), **SOURCE báo
   `direction=1`** còn **SINK báo `direction=0`** — ngược với "0 = output / 1 = input" ghi
   trong header. Chọn sink theo direction sẽ khiến producer khởi động *source*, và
   **`CMIODeviceStartStream` trả về THÀNH CÔNG trên stream sai** trong khi các handler sink
   của extension không bao giờ chạy — nên không gì lấy dữ liệu ra khỏi hàng đợi và mọi frame
   bị bỏ với lý do "queue full". Hãy chọn sink theo **tên stream**
   (`kCMIOObjectPropertyName` → `*Sink*`).
4. **macOS không thay thế một system extension có cùng `CFBundleVersion`.** Kích hoạt lại sẽ
   âm thầm giữ bản cũ chạy tiếp. Tệ hơn, trạng thái thay nửa chừng **tách source và sink ra hai
   tiến trình extension khác nhau** (bản cũ vẫn phục vụ Photo Booth trong khi producer cấp dữ
   liệu cho bản mới) và không gì hoạt động cho tới khi khởi động lại máy.
   Vì vậy `make-camera-extension.sh` đóng dấu một **build number tăng đơn điệu**.

**Các công cụ debug giúp việc này khả thi:**
- `os_log` của một CMIO extension **vô hình với người dùng thường** — nó chạy dưới role
  account `_cmiodalassistants`. Bạn phải dùng
  `sudo log show --info --debug --predicate 'subsystem == "com.chillboizz.chillboizzrdp.camera"'`.
  Không có `sudo` bạn sẽ *không thấy gì*, trông như thể "extension không ghi log".
- Vì extension gần như không quan sát được, chillboizzrdp ghi log **`enqueued`/`dropped_full`**
  mỗi ~90 frame. `dropped_full` tăng trong khi `enqueued` đứng yên ở mức dung lượng hàng đợi
  = **extension không lấy dữ liệu ra khỏi sink**; `dropped_full=0` với `enqueued` tăng dần =
  hoạt động tốt.
- **Mỗi thay đổi code của extension tốn một lần khởi động lại để test sạch.** Hãy gom chúng lại.
- So sánh với một CMIO extension đã chạy tốt sẵn trên máy (OBS Virtual Camera) — một lần diff
  Info.plist bằng `plutil -p` đã tìm ra bẫy #1.

## Bẫy khi lắp ráp thủ công (rủi ro ĐÃ LOẠI BỎ — ĐÃ KIỂM CHỨNG THỰC TẾ 2026-07-20)

Một CMIO camera extension lắp ráp thủ công (không dùng `xcodebuild`) **có kích hoạt được** —
đã kiểm chứng từ đầu đến cuối trên phần cứng thật: ký → notarize → `OSSystemExtensionRequest` →
phê duyệt → test pattern hiện trong Photo Booth, kích hoạt song song ngay cạnh extension của
OBS. Phương án dự phòng dùng Xcode **không** cần đến. Nhưng có hai thứ Xcode âm thầm chèn vào
là thiết yếu và đã tốn công debug (cả hai đều không bị `codesign --verify` phát hiện, lệnh này
vẫn đạt khi thiếu chúng):

1. **TÊN FILE bundle phải trùng với `CFBundleIdentifier`** —
   `com.chillboizz.chillboizzrdp.controller.camera.systemextension`, không phải một tên tùy ý.
   Việc quét bundle của `OSSystemExtensionRequest` dựa vào điều này: tên không khớp sẽ thất bại
   với **"unable to find any matched extension"** (`extensionNotFound`) — yêu cầu thậm chí
   không tới được `sysextd`. (`make-camera-extension.sh` giờ đặt tên là `<id>.systemextension`.)
2. **`CFBundleSupportedPlatforms = ["MacOSX"]` là bắt buộc** trong `Info.plist` của
   extension — thiếu nó, hệ điều hành không coi bundle là một macOS system extension cài được.
   (Hiện đã có trong `camera-Info.plist`.)

Phương pháp chẩn đoán hiệu quả: so sánh bundle bị lỗi với một **CMIO extension đã chạy tốt sẵn
trên máy** (OBS Virtual Camera —
`/Applications/OBS.app/Contents/Library/SystemExtensions/*.systemextension`) — một lần diff
Info.plist bằng `plutil -p` cùng diff cây bundle đã làm lộ ra cả hai chỗ thiếu. Chuỗi lỗi lần
lượt chính là tấm bản đồ: `extensionNotFound` (tên file) → `code signature invalid`
(chưa notarize — sysextd kiểm tra khắt khe hơn nhiều so với `codesign`; một sysext Developer-ID
BẮT BUỘC phải được notarize để kích hoạt khi bật SIP) → `needs user approval` (thành công).
