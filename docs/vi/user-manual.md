[English](../user-manual.md) | **Tiếng Việt**

# Hướng dẫn sử dụng chillboizzrdp

chillboizzrdp cho phép bạn dùng Mac từ một máy khác bằng Remote Desktop của Microsoft: ứng dụng
**Windows App** (Windows, macOS, iPhone, iPad, Android), **Remote Desktop Connection** của Windows
(`mstsc`), hoặc **FreeRDP** trên Linux. Bạn thấy màn hình Mac, gõ phím và click trên đó, nghe
âm thanh của nó, sao chép và dán qua lại giữa hai máy, và có thể mang ổ đĩa, microphone, webcam
và smart card của mình vào phiên.

Tài liệu này hướng dẫn cài đặt, kết nối và mọi thiết lập trong controller. Chi tiết kỹ thuật
của từng tính năng có trong [các tài liệu khác](../../README.vi.md#tài-liệu).

- [Bạn cần gì](#bạn-cần-gì)
- [Cài đặt](#cài-đặt)
- [Khởi động lần đầu](#khởi-động-lần-đầu)
- [Kết nối](#kết-nối)
- [Ứng dụng controller](#ứng-dụng-controller)
- [Các cấu hình thường dùng](#các-cấu-hình-thường-dùng)
- [Mang thiết bị của bạn vào phiên](#mang-thiết-bị-của-bạn-vào-phiên)
- [Bàn phím và phím tắt](#bàn-phím-và-phím-tắt)
- [Khắc phục sự cố](#khắc-phục-sự-cố)
- [Cập nhật và gỡ bỏ chillboizzrdp](#cập-nhật-và-gỡ-bỏ-chillboizzrdp)

## Bạn cần gì

- Một máy Mac chạy **macOS 14 Sonoma** trở lên, Apple Silicon hoặc Intel (đã thử trên Apple Silicon).
- **Mật khẩu tài khoản Mac** của bạn: client đăng nhập bằng tên người dùng và mật khẩu Mac.
- Một client trên máy kia: Windows App, Remote Desktop Connection (có sẵn trong Windows),
  hoặc FreeRDP.
- Để kết nối từ bên ngoài mạng nhà hoặc văn phòng, cần một **VPN** (ZeroTier, Tailscale,
  WireGuard hoặc tương tự). Đừng mở cổng RDP trực tiếp ra internet.

## Cài đặt

1. Tải `chillboizzrdp-<phiên bản>.dmg` ở [bản phát hành mới nhất](https://github.com/chillboizz/chillboizzRDPpublic/releases/latest).
2. Mở file, kéo **chillboizzrdp** vào **Applications**.
3. Mở **chillboizzrdp** từ Applications. Lần đầu macOS sẽ chặn vì app không được Apple ký: vào
   **System Settings › Privacy & Security** và bấm **Open Anyway**.

Đây là một ứng dụng gồm hai phần: **server**, chạy ngầm và là nơi client kết nối tới, và
**controller**, biểu tượng trên thanh menu để bật, tắt server và đổi thiết lập. Mở ứng dụng là mở
controller.

## Khởi động lần đầu

Mở **chillboizzrdp** từ Applications. Hướng dẫn cài đặt tự mở ở lần dùng đầu và khi thiếu
quyền. Khi đã đủ quyền, mở lại app sẽ mở phần cài đặt Kết nối. Chọn **Không tự mở hướng dẫn cài
đặt** để tắt lời nhắc mà vẫn giữ việc kiểm tra. **Hướng dẫn cài đặt…** luôn có trong menu trên
thanh menu.

![Hướng dẫn cài đặt: đã cho phép Ghi màn hình, còn thiếu Trợ năng](images/manual/setup-permissions.png)

1. Click **Khởi động server**. Controller lưu mật khẩu Mac của bạn trong login Keychain và đặt
   server tự khởi động mỗi khi bạn đăng nhập.
2. Click **Mở Cài đặt** cạnh **Ghi màn hình** (Screen Recording) để chia sẻ màn hình, rồi bật
   **chillboizzrdp**. Nếu không thấy nó trong danh sách, kéo **chillboizzrdp.app** từ cửa sổ
   hướng dẫn vào danh sách, hoặc bấm **+** để thêm. **Hiện trong Finder** chỉ ra app server.
   Bản thân controller không cần quyền nào trong hai quyền này.
3. Làm tương tự với **Trợ năng** (Accessibility) để dùng bàn phím và chuột từ xa.
4. Quay lại cửa sổ hướng dẫn hoặc bấm **Kiểm tra lại**. Thao tác này kiểm tra cả hai quyền mà
   không xin quyền và không làm gián đoạn kết nối. **Hỏi lại** xin lại một quyền còn thiếu và
   mở đúng mục cài đặt của nó, kể cả khi macOS không còn hiện hộp thoại hỏi.
5. **Đã cho phép, cần khởi động lại** nghĩa là macOS đã ghi nhận quyền nhưng server đang chạy
   có thể vẫn chưa có quyền đó. Cứ để controller chạy: khi đủ cả hai quyền, nó yêu cầu server
   khởi động lại (nếu cần) sau khi các kết nối và việc sắp xếp màn hình đang dở kết thúc.
   **Khởi động lại bằng tay sẽ ngắt các client đang kết nối.**
6. Để nhận kết nối từ máy khác, click **Cài đặt kết nối…**, bật **Allow connections from the
   network** (cho phép kết nối từ mạng), rồi click **Apply**. Nếu tắt, chỉ chính Mac này mới
   kết nối được.

**Chưa kiểm tra** nghĩa là controller chưa nhận được báo cáo nào từ server đang chạy. **Chưa xác
nhận** có thể là lần kiểm tra bị lỗi, hoặc phải đợi lần kết nối tới để xác minh việc chụp màn
hình. Làm theo gợi ý trong cửa sổ hướng dẫn. Kiểm tra thụ động không bao giờ bắt đầu chụp màn hình.

Trong lần thử khôi phục quyền Ghi màn hình (chỉ một lần), âm thanh tạm tắt cho tới khi server
nhận được khung hình mới. Nếu thấy màn hình mà không nghe tiếng, hãy kết nối lại một lần sau khi
hình đã hiện.

Ở chế độ mirror, server vẫn nghe kết nối khi chưa có quyền Ghi màn hình. Nếu đăng nhập thành
công mà client báo thiếu quyền (insufficient privileges), hãy kiểm tra quyền Ghi màn hình của
**chillboizzrdp.app**. Thông báo trong mstsc có thể trông giống lỗi hạn chế đăng nhập tài khoản.

> **Sau khi khởi động lại máy, phải có người đăng nhập thì mới kết nối được.** chillboizzrdp chạy
> trong phiên người dùng của bạn, và phiên này chỉ tồn tại khi bạn đã đăng nhập. Để vào từ xa sau
> khi khởi động lại, hãy đăng nhập một lần bằng Screen Sharing của macOS, rồi kết nối bằng
> Remote Desktop.

## Kết nối

Bạn cần địa chỉ của Mac (trong **System Settings › Network**, hoặc địa chỉ VPN của Mac) và
cổng **3390**. Kết nối tới **`<address>:3390`**, ví dụ `192.168.0.20:3390`.

- **Windows App** (mọi nền tảng): thêm một PC với địa chỉ `192.168.0.20:3390`, rồi kết nối.
  Đăng nhập bằng **tên người dùng Mac** (tên ngắn, giống tên thư mục home) và mật khẩu.
- **Remote Desktop Connection (mstsc)** trên Windows: gõ `192.168.0.20:3390` vào ô máy tính rồi
  click **Connect**; nó sẽ hỏi tên người dùng và mật khẩu.
- **FreeRDP** trên Linux hoặc macOS:
  `sdl-freerdp /v:192.168.0.20:3390 /u:<mac-user> /gfx:AVC420 /sound`
  Không có `/sound` thì FreeRDP không phát âm thanh. Thêm `/drive:<tên>,<thư mục>` để mang theo
  một thư mục và `/microphone` để dùng micro (trên macOS: `/microphone:sys:mac,channel:2`, xem
  [Mang thiết bị của bạn vào phiên](#mang-thiết-bị-của-bạn-vào-phiên)).

**Cảnh báo chứng chỉ.** Lần đầu, client cảnh báo rằng nó không xác minh được danh tính máy
từ xa: chillboizzrdp dùng chứng chỉ riêng, đặt theo tên Mac của bạn. Hãy chấp nhận (hầu hết
client cho phép ghi nhớ lựa chọn). Để chắc chắn bạn đang kết nối tới đúng Mac của mình, so sánh
fingerprint client hiển thị với fingerprint trong
`~/Library/Application Support/chillboizzrdp/cert.pem` (`openssl x509 -in cert.pem -noout -fingerprint -sha256`).

**Mỗi lúc một người.** macOS chỉ có một màn hình desktop tại một thời điểm, nên chillboizzrdp
phục vụ một phiên. Nếu bạn kết nối từ máy thứ hai, máy đó sẽ chiếm phiên và máy thứ nhất bị
ngắt kết nối.

**Client Retina.** Mac, iPad hay client độ phân giải cao khác sẽ sắc nét nhất khi bật tuỳ chọn
"Optimize for Retina displays" (hoặc tương tự) và bật thiết lập **HiDPI** của chillboizzrdp
([Display](#display)). Qua VPN chậm, để tắt tuỳ chọn đó sẽ nhẹ cho đường truyền hơn.

## Ứng dụng controller

Tất cả nằm trong một ứng dụng, **chillboizzrdp**. Nó chạy hai lần: một lần làm server, chạy ngầm
không có cửa sổ (khởi động khi đăng nhập, giữ các quyền Screen Recording, Accessibility và Input
Monitoring), và một lần làm controller, tức biểu tượng trên thanh menu mà bạn dùng, cũng mở khi
đăng nhập. Mở chillboizzrdp từ Launchpad hoặc Finder sẽ mở controller.

Click biểu tượng trên thanh menu để mở menu của controller:

| Mục | Chức năng |
|---|---|
| *chillboizzrdp — running (pid …)* | Trạng thái server; nếu server không khởi động được sẽ có cảnh báo bên dưới. |
| **Cài đặt…** (Settings…) | Mở phần cài đặt Kết nối, hoặc mở hướng dẫn cài đặt nếu còn thiếu quyền và lời nhắc đang bật. |
| **Hướng dẫn cài đặt…** | Mở lại [hướng dẫn](#khởi-động-lần-đầu) để quản lý quyền. |
| **Ngôn ngữ** | Đổi ngôn ngữ của controller ngay lập tức, kể cả khi đang có phiên từ xa; server vẫn chạy. |
| **Start** / **Stop** / **Restart** | Bật hoặc tắt server. Lần Start đầu tiên sẽ thiết lập mọi thứ. |
| **Re-enter Password…** | Hiện khi mật khẩu đã lưu không còn dùng được (ví dụ sau khi bạn đổi mật khẩu). Nếu dùng file mật khẩu (`PASSWORD_FILE`), menu sẽ báo về file đó: sửa file xong, server tự đọc lại. |
| **⬆︎ Đã có chillboizzRDP … — tải về…** | Hiện khi có bản phát hành chillboizzRDP mới hơn; mở trang tải về. Một mũi tên ↑ cũng hiện cạnh biểu tượng trên thanh menu. |
| **Kiểm tra cập nhật ngay** | Kiểm tra ngay thay vì đợi lần kiểm tra hằng ngày. |
| **Open Controller at Login** | Giữ biểu tượng trên thanh menu sau khi khởi động lại (bật mặc định). |
| **Quit Controller** | Đóng controller; server vẫn chạy. |

Mỗi ngày lúc 08:00 (hoặc lần tới controller khởi động, nếu lúc đó Mac đang tắt), controller
hỏi GitHub bản phát hành chillboizzRDP mới nhất và so với phiên bản của bạn. Nó chỉ gửi đúng một
yêu cầu: không tải hay cài gì, không có gì kết nối vào được, và không dùng tài khoản hay token nào.
Khi có bản mới, bạn nhận một tiếng báo, một thông báo và một hộp thoại, chỉ một lần; **Tải về** mở
trang phát hành để lấy file DMG mới. Khi không có bản mới thì không hiện gì cả. Muốn tắt kiểm tra hằng ngày, bỏ tích **Check for updates daily** trong Advanced.

Chọn **Ngôn ngữ** từ thanh menu hoặc dùng biểu tượng quả địa cầu ở thanh bên của cửa sổ cài đặt.
**Theo hệ thống** dùng ngôn ngữ ưu tiên của máy Mac, không khớp thì dùng tiếng Anh. Bạn cũng có
thể chọn **English**, **Tiếng Việt**, **简体中文**, **繁體中文** hoặc **日本語**. Controller nhớ lựa
chọn của bạn và cập nhật các cửa sổ đang mở, kể cả hướng dẫn cài đặt, mà không mất các thay đổi
chưa áp dụng và không đổi bố cục bàn phím của phiên từ xa. Ngôn ngữ của hộp thoại hệ thống do macOS
quyết định.

Cửa sổ thiết lập có năm mục. Đổi những gì bạn cần rồi click **Apply**: server khởi động lại với
thiết lập mới, nên client đang kết nối sẽ bị ngắt một lúc. **Revert** huỷ các thay đổi chưa áp dụng.

### Status

![Mục Status](images/manual/settings-status.png)

Cho biết server có đang chạy không, với nút **Start**, hoặc **Restart** và **Stop**. Khi có client
kết nối, mục này hiện ai đang kết nối, và nếu bật *Live statistics* (trong [Advanced](#advanced)),
hiện cả bitrate video, tốc độ khung hình và độ trễ mạng.

### Connection

![Mục Connection](images/manual/settings-connection.png)

- **Allow connections from the network**: bật để nhận kết nối từ máy khác; tắt thì chỉ Mac này.
- **Report connection quality to the client**: cho client Windows hiện đúng chất lượng kết nối
  thay vì cảnh báo "Your network might be slow". Cứ để bật.
- **Change Account Password…**: cập nhật mật khẩu đã lưu sau khi bạn đổi mật khẩu Mac.
  Khi có `PASSWORD_FILE` trong `config.env`, server đọc mật khẩu từ file đó và mục này hiện đường dẫn
  file thay cho nút bấm.
- **Set Up Remote Desktop Preset**: một click cho cấu hình không người trông điển hình (màn hình
  ảo, tắt màn hình thật của Mac khi đang kết nối, video H.264, bộ chuyển ứng dụng). Xem lại kết
  quả rồi Apply.

### Display

![Mục Display](images/manual/settings-display.png)

- **Headless virtual display**: phiên có màn hình riêng, theo kích thước cửa sổ client, thay vì
  hiển thị màn hình thật của Mac. Nên dùng: client có desktop vừa với nó, và người ngồi ở Mac
  không bị làm phiền. **Resolution** là kích thước của nó trước khi có client kết nối.
- **Move windows to the remote session while connected**: khi bạn kết nối, các cửa sổ đang mở
  chuyển sang màn hình từ xa; khi bạn rời đi, chúng quay về màn hình Mac.
- **Make the remote display the main one while connected**: Dock và thanh menu chuyển sang màn
  hình từ xa khi đang kết nối, và quay về khi bạn rời đi.
- **Use all of the client's monitors (experimental)**: với "Use all my monitors" trong mstsc,
  hoặc nhiều màn hình trong Windows App, mỗi màn hình của bạn có một màn hình từ xa riêng.
- **Physical panel**: điều gì xảy ra với màn hình thật của Mac khi bạn đang kết nối:
  - *Keep local screen on*: giữ nguyên (mặc định);
  - *Detach*: tắt màn hình và các ứng dụng chuyển sang màn hình từ xa;
  - *Blank (lockable)*: phủ đen, và Mac vẫn khoá được;
  - *Blank (can't lock)*: cách làm đen cũ hơn; khi đang kết nối, Mac **không khoá được**.

  Để che màn hình Mac, chọn *Blank (lockable)*: nó phủ đen ngay khi bạn kết nối. *Detach* nhờ macOS
  tắt màn hình, mất khoảng 10 giây lúc kết nối và lúc rời đi. Phiên của bạn hiện ra nhanh như nhau,
  nhưng những gì chờ kết nối (dời cửa sổ sang, mở khoá Mac) sẽ chậm hơn khoảng 10 giây.

  Các chế độ này chỉ che màn hình khi có người đang kết nối. Khi client cuối cùng rời đi, màn hình
  hiện lại và có thể thấy các cửa sổ của phiên: trên MacBook không có màn hình ngoài, màn hình từ xa
  *chính là* desktop của Mac, còn ở các máy khác, cửa sổ quay về nếu bật *Move windows to the remote
  session*. Nếu không muốn người ngồi ở máy Mac thấy chúng, hãy bật **Lock while away** bên dưới.
- **Privacy while connected**: **Turn On Privacy Mode** bật mọi công tắc riêng tư cùng lúc (xem lại
  rồi bấm Apply). *Block the Mac's own keyboard and mouse* bỏ qua phím gõ, click, cuộn và thao tác
  vuốt từ bàn phím và trackpad của chính Mac, liền máy hay cắm ngoài, khi bạn đang kết nối (con
  trỏ vẫn có thể di chuyển). *Keep the black screen up* và *Dock and menu bar on the remote
  screen* dành cho *Blank (lockable)*.
- **Lock while away (experimental)**: khoá Mac khi client cuối cùng rời đi (*Lock before the
  black screen comes down* khoá trước, nên desktop không bao giờ bị lộ), và tuỳ chọn tự mở
  khoá khi bạn kết nối lại. Cần một trong các chế độ Detach hoặc Blank, và đặt "Require password"
  thành *Immediately* trong thiết lập Lock Screen của macOS.

**HiDPI.** Trong config.env, `VD_HIDPI=auto` cho client Retina một desktop 2× sắc nét và cho các
client khác một desktop bình thường (xem [Cấu hình](configuration.md)).

### Media

![Mục Media](images/manual/settings-media.png)

- **H.264 video**: mượt hơn nhiều và nhẹ cho mạng hơn cách còn lại. Cứ để bật.
- **Bitrate**: lượng dữ liệu video tối đa mỗi giây. Khi bật **Adaptive bitrate**, chillboizzrdp
  giảm nó khi mạng nghẽn và tăng lại khi thông; hãy để bật, nhất là qua VPN.
- **Sharp text**: khi màn hình đứng yên, chillboizzrdp gửi lại chữ và các chi tiết giao diện ở dạng
  không nén nên chúng hiện rõ nét thay vì hơi nhòe. Cứ để bật; mục này chạy với H.264 và phiên một
  màn hình. (Khoá cấu hình `LOSSLESS_TEXT`.)
- **HiDPI capture**: chỉ cho màn hình *thật* của Mac (không dùng màn hình ảo): gửi độ phân giải
  Retina đầy đủ.
- **AAC audio**: nén âm thanh (ít dữ liệu hơn khoảng 11 lần), đổi lại trễ thêm ~40–50 ms.
- **Drive**, **Smart card**, **Camera**, **Microphone**: xem
  [Mang thiết bị của bạn vào phiên](#mang-thiết-bị-của-bạn-vào-phiên). Client cũng phải chia sẻ
  từng thiết bị.

### Advanced

![Mục Advanced](images/manual/settings-advanced.png)

- **Keyboard layout**: tự chọn theo bàn phím của client; chỉ chọn tay nếu nó đoán sai. Thiết lập
  bàn phím của chính Mac không bao giờ bị đổi.
- **Remap Ctrl → Cmd**: thói quen Windows (Ctrl+C, Ctrl+V, Ctrl+Z…) hoạt động như phím tương ứng
  trên Mac. Terminal được để nguyên, nên Ctrl+C ở đó vẫn dừng chương trình; hãy thêm các ứng dụng
  có terminal tích hợp (như VS Code) vào danh sách ngoại lệ.
- **Reverse scroll direction**: nếu cuộn bị ngược chiều.
- **Cursor pointer scale**: phóng to con trỏ gửi sang client (giữ đúng điểm click) khi client phóng
  to desktop có độ phân giải cố định nhưng vẫn vẽ con trỏ theo pixel thiết bị 1:1.
- **App switching**: Option+Tab để chuyển ứng dụng (cho client không chuyển phím Windows), Option+Q
  để thoát, bộ chuyển ứng dụng trên màn hình, và bỏ thu nhỏ khi dùng Cmd+Tab.
- **Check for updates daily** (bật sẵn): mỗi ngày app hỏi GitHub một lần xem đã có phiên bản mới
  chưa, và chỉ báo khi có. Bỏ tích để tắt; có hiệu lực ngay, không cần **Apply**.
- **UDP multitransport**: cho mstsc trong cùng mạng dùng kết nối UDP cho âm thanh, chịu tải tốt
  hơn khi đường truyền bận. *Move video onto UDP* còn thử nghiệm. Đường truyền chậm (VPN) tự động
  ở lại TCP, và các client khác bỏ qua tuỳ chọn này. Bật *Move video onto UDP*
  sẽ bật luôn H.264. Tắt H.264 thì cũng tắt phần chuyển video, còn UDP đang bật thì giữ nguyên.
- **Live statistics endpoint**: hiện số liệu video trực tiếp trong [Status](#status).
- **Accept connections from a local relay**: dành cho tunnel hoặc reverse proxy chạy trên Mac này.
  Nó chuyển kết nối qua một socket riêng và báo cho chillboizzrdp địa chỉ thật của từng client, nên
  giới hạn đăng nhập và nhật ký audit thấy đúng client thay vì chính Mac. Cứ để tắt, trừ khi hướng dẫn
  của relay yêu cầu. Cách thiết lập, kèm ví dụ HAProxy: Relay socket cục bộ
  (tiếng Anh).
- **Extra flags**, **Edit config.env Directly…**, **Open Logs**: cho các thiết lập không có trong
  cửa sổ, và để khắc phục sự cố (xem [Cấu hình](configuration.md) cho mọi tuỳ chọn).
- **Quyền** (Permissions): trạng thái quyền Ghi màn hình và Trợ năng do server báo. **Làm mới
  trạng thái** kiểm tra lại mà không hỏi quyền. **Hướng dẫn cài đặt…** mở
  [các bước hướng dẫn](#khởi-động-lần-đầu) và biểu tượng app để kéo vào Cài đặt hệ thống.

## Các cấu hình thường dùng

**Mac bạn vẫn dùng trực tiếp.** Display: bật *Headless virtual display*, chọn *Keep local screen
on*, bật *Move windows to the remote session* và *Make the remote display the main one*. Bạn có
cửa sổ, Dock và thanh menu khi dùng từ xa; khi rời đi, mọi thứ quay về màn hình Mac.

**Mac không người trông (ví dụ một chiếc Mac mini để trong tủ).** Dùng **Set Up Remote Desktop
Preset** trong Connection, hoặc: bật *Headless virtual display* và chọn *Blank (lockable)*. Bật
*Lock while away* nếu có người có thể tiếp cận Mac trực tiếp. Hãy cắm điện, và mở nắp nếu là
laptop: Mac đang ngủ sẽ không trả lời kết nối, và macOS không giữ máy thức khi chạy pin hoặc gập
nắp (xem [Khắc phục sự cố](#khắc-phục-sự-cố)).

**Privacy mode (không ai ngồi ở Mac thấy hay chạm được vào phiên).** Trong Display, bấm **Turn On
Privacy Mode** rồi **Apply**. Nút này chọn *Blank (lockable)* và bật mọi công tắc trong *Privacy
while connected* và *Lock while away*. Trong `config.env`, đó là các dòng:

```
BLOCK_LOCAL_INPUT=1      # the Mac's own keyboard and mouse do nothing while you're connected
LOCK_BEFORE_UNSHIELD=1   # on disconnect, lock first; the desktop is never shown
SHIELD_WATCHDOG=1        # keep the black screen up; lock the Mac if it can't
SHIELD_KEEP_PHYSICAL_MAIN=0  # Dock and menu bar on your screen while connected
```

(Lần lượt: bàn phím và chuột của chính Mac không làm gì khi bạn đang kết nối; khi ngắt kết nối
thì khoá trước, desktop không bao giờ bị lộ; giữ màn hình đen, và khoá Mac nếu không giữ được;
Dock và thanh menu ở trên màn hình của bạn khi đang kết nối.)

Khi bật *Move windows to the remote session*, các cửa sổ quá lớn so với màn hình của bạn (ví dụ
một chiếc điện thoại) sẽ được thu nhỏ cho vừa và lấy lại kích thước khi bạn rời đi, và ứng dụng
bạn chuyển sang khi đang kết nối (từ Dock, hoặc bằng bộ chuyển ứng dụng) sẽ mang cửa sổ của nó
lên màn hình của bạn, kể cả từ một Desktop khác. macOS không cho chillboizzrdp di chuyển cửa sổ
khỏi một Desktop khác cho đến khi bạn chuyển sang ứng dụng đó, nên những cửa sổ ấy chỉ sang khi
bạn chuyển.

Đặt "Require password after screen saver begins" của macOS thành **Immediately**, nếu không Mac sẽ
không khoá được và giữ màn hình đen, chặn input cho đến khi bạn kết nối lại. Dừng hoặc khởi động
lại chillboizzrdp khi đang kết nối sẽ khoá Mac trước. Còn nếu bị crash thì không: màn hình hiện
lại mà không khoá.

**Chỉ truy cập được qua Tailscale.** Đặt `ALLOW_FROM=100.64.0.0/10,fd7a:115c:a1e0::/48` trong
`config.env`: mọi địa chỉ khác bị ngắt trước khi tới màn hình đăng nhập. Để ẩn hẳn cổng (các máy
khác trong mạng không nhận được phản hồi nào), cài thêm luật packet-filter:

```
sudo packaging/pf/install-pf.sh
```

Chúng nằm trong pf anchor riêng (không sửa `/etc/pf.conf` của Apple) và một LaunchDaemon hệ thống
nhỏ áp dụng lại chúng khi khởi động. `sudo packaging/pf/install-pf.sh --uninstall` sẽ gỡ chúng.

**Kết nối qua VPN.** Giữ bật *Adaptive bitrate*. Nếu video giật, hãy hạ mức trần bitrate trong
Media, hoặc tắt tuỳ chọn Retina của client.

**Nhiều màn hình.** Bật *Use all of the client's monitors*, và trong client chọn
"Use all my monitors" (mstsc) hoặc nhiều màn hình (Windows App). Vẫn còn thử nghiệm: đổi độ phân
giải mất vài giây mới hiện. Trong mstsc, hãy tắt **Smart sizing** (trong menu hệ thống của cửa
sổ): nếu bật, phiên có thể bị bóp vào chiều rộng của một màn hình.

## Mang thiết bị của bạn vào phiên

Mỗi thiết bị cần bật công tắc của nó trong [Media](#media) **và** bật chia sẻ trong client, đặt
trước khi kết nối. Trong mstsc là **Show Options › Local Resources**; trong Windows App là
**Edit › Devices & Audio** của PC đó (tên gọi hơi khác nhau tuỳ nền tảng).

| Thiết bị | Trong chillboizzrdp | Trong client | Trên Mac |
|---|---|---|---|
| **Clipboard** | luôn bật | Clipboard | văn bản, hình ảnh, rich text và file, cả hai chiều |
| **Âm thanh** | luôn bật | Play on this computer | âm thanh của Mac phát trên client |
| **Ổ đĩa** | Drive redirection | Drives (chọn ổ nào) | một volume trong Finder, đọc-ghi |
| **Microphone** | Microphone redirection + **Install chillboizzrdp Microphone…** một lần | Record from this computer | "chillboizzrdp Microphone" trong FaceTime, Zoom… |
| **Webcam** | Camera redirection + **Enable chillboizzrdp Camera…** một lần | Video capture devices | "chillboizzrdp Camera" trong FaceTime, Photo Booth, Zoom… |
| **Smart card** | Smart-card redirection + **Install Smart-Card Handler…** một lần | Smart cards | các ứng dụng Mac hỗ trợ smart card dùng được |
| **Thiết bị USB** | trong config.env (thử nghiệm) | USB devices (mstsc cần một thiết lập Group Policy) | thiết bị xuất hiện trên Mac |

Ghi chú:
- **Microphone**: cài driver cần mật khẩu quản trị và khởi động lại hệ thống âm thanh của Mac
  trong chốc lát. Khi một phiên đang dùng nó, các tài khoản người dùng khác trên cùng Mac có thể
  nghe được. **FreeRDP trên macOS** cần `/microphone:sys:mac,channel:2`: micro Mac của nó chỉ
  ghi âm stereo, và với `/microphone` thường nó bỏ cuộc mà không báo lỗi (một lỗi của FreeRDP,
  [FreeRDP#14489](https://github.com/FreeRDP/FreeRDP/issues/14489), đã sửa trong các bản FreeRDP
  sau 3.34.1; với các bản đó `/microphone` thường là được). macOS cũng hỏi một lần xem ứng dụng
  khởi chạy FreeRDP (ví dụ Terminal) có được dùng micro không.
  Để "chillboizzrdp Microphone" không chiếm chỗ trong danh sách thiết bị khi không ai kết nối,
  bật **Chỉ hiện "chillboizzrdp Microphone" khi có phiên kết nối** (Cài đặt › Đa phương tiện ›
  Micrô). Có hiệu lực ngay: thiết bị hiện khi client chia sẻ micro, vẫn còn khi một app đang ghi
  âm từ nó, và biến mất vài giây sau khi cả hai kết thúc. App nào chỉ đọc danh sách thiết bị lúc
  mở có thể cần chọn lại thiết bị giữa cuộc gọi.
- **Webcam**: sau **Enable chillboizzrdp Camera…**, macOS yêu cầu bạn cho phép: **System Settings ›
  Privacy & Security**, "System software from … was blocked", **Allow**.
- **Smart card**: macOS chỉ nạp handler khi một thiết bị USB cụ thể được cắm vào, nên Mac không
  người trông cần để sẵn một thiết bị như vậy. Xem [Chuyển hướng smart card](smart-card-redirection.md).
- **USB**: thử nghiệm; thiết bị lưu trữ và tay cầm chơi game hoạt động. Với webcam, hãy dùng tuỳ
  chọn camera ở trên: với mstsc, webcam chuyển tiếp dưới dạng thiết bị USB (mục *Other supported
  RemoteFX USB devices*) chỉ hiện hình xám, vì mstsc từ chối các yêu cầu USB của camera. Hãy bỏ chọn
  ở đó và chọn webcam trong *Video capture devices*; nó sẽ hiện là "chillboizzrdp Camera". Chi tiết
  trong Features.

## Bàn phím và phím tắt

Trên bàn phím Windows, phím **Cmd** của Mac là **phím Windows**.

| Phím | Chức năng |
|---|---|
| **Win+Tab** (Cmd+Tab) | Chuyển ứng dụng; cũng có thể dùng **Option+Tab** khi bật tuỳ chọn App switching |
| **Win+\`** | Chuyển giữa các cửa sổ của ứng dụng hiện tại |
| **Win+Space** | Spotlight |
| **Win+Shift+3 / 4 / 5** | Chụp màn hình |
| **Ctrl+Alt+G** | Đưa các cửa sổ bị lạc ra ngoài màn hình từ xa vào lại |
| **Ctrl+Alt+Shift+R** | Làm mới hình ảnh và đồng bộ lại âm thanh mà không cần kết nối lại |

> **mstsc:** nếu Win+Tab không làm gì, hãy đặt **Local Resources › Keyboard › Apply Windows key
> combinations** thành **On the remote computer** (hoặc dùng toàn màn hình). Nếu không, Windows
> sẽ giữ Win+Tab cho chính nó.

## Khắc phục sự cố

**Client không kết nối được.**
- Server có đang chạy không? Biểu tượng trên thanh menu bị mờ khi server không chạy; chọn **Start**.
- **Allow connections from the network** đã bật chưa (Connection)?
- Mac có đang ngủ không? Mac đang ngủ sẽ không trả lời. chillboizzrdp giữ máy thức khi nó chạy,
  nhưng khi chạy pin, hoặc laptop gập nắp, macOS vẫn cho máy ngủ. Hãy cắm điện và mở nắp, hoặc
  gắn một màn hình ngoài.
- Sau khi khởi động lại máy, đã có ai đăng nhập chưa? (Xem [Khởi động lần đầu](#khởi-động-lần-đầu).)
- mstsc báo *"the user account is not authorized for remote login"*: hãy kiểm tra quyền Screen
  Recording trước (Advanced › Permissions).

**Màn hình vẫn đen sau khi kết nối.** Với mstsc, chillboizzrdp tự phát hiện và phục hồi trong vài
giây. Nếu không, nhấn **Ctrl+Alt+Shift+R**, hoặc đóng rồi mở lại client.

**Video giật hoặc chậm.** Qua VPN, hãy giảm bitrate (Media) hoặc tắt tuỳ chọn Retina của client.
Việc nặng trên chính Mac (ví dụ biên dịch lớn) cũng làm phiên chậm đi.

**Phiên giật dần qua nhiều ngày trên một Mac có màn hình đang tắt.** Một màn hình tắt nhưng vẫn
cắm có thể khiến dịch vụ màu của macOS bận suốt ngày đêm. Rút màn hình ra (hoặc để nó bật), rồi xem
ghi chú này để dọn một lần.

**mstsc hiện thanh cuộn, hoặc màn hình không đổi kích thước khi bạn phóng to cửa sổ hay kéo sang
màn hình khác.** Lần cuối mstsc được đóng ở chế độ cửa sổ, nó đã lưu một kích thước cố định. Trong
tab **Display** của mstsc, kéo thanh kích thước về lại **Full Screen**, rồi kết nối.

**Âm thanh bị mất, hoặc trễ so với hình.** Nhấn **Ctrl+Alt+Shift+R**.

**Với nhiều màn hình, toàn bộ desktop bị bóp vào giữa.** **Smart sizing** của mstsc đang bật và đã
co phiên vào cửa sổ cỡ một màn hình. Tắt Smart sizing (menu hệ thống của cửa sổ, rồi lưu kết nối),
hoặc tạm thời khôi phục cửa sổ rồi phóng to nó.

**Một số cửa sổ bị mất.** Nhấn **Ctrl+Alt+G** để đưa chúng lên màn hình từ xa.

**Gõ phím ra sai ký tự.** Chọn bố cục bàn phím trong Advanced, hoặc kiểm tra thiết lập bàn phím
của client.

**Vấn đề khác.** **Open Logs** (Advanced) cho thấy server đã làm gì; hãy kèm các dòng liên quan
khi bạn báo lỗi.

## Cập nhật và gỡ bỏ chillboizzrdp

**Cập nhật:** tải file DMG mới ở [bản phát hành mới nhất](https://github.com/chillboizz/chillboizzRDPpublic/releases/latest) (controller sẽ báo khi có), kéo
**chillboizzrdp** vào Applications đè lên bản cũ, rồi chọn **Restart** trong controller. Thiết lập,
mật khẩu và quyền của bạn được giữ nguyên. Nếu macOS chặn bản mới, bấm **Open Anyway** lần nữa.

**Gỡ bỏ:**
1. Chọn **Stop** trong controller, rồi **Quit Controller**.
2. Gỡ mục chạy nền:
   `launchctl bootout gui/$UID/com.chillboizz.chillboizzrdp; rm ~/Library/LaunchAgents/com.chillboizz.chillboizzrdp.plist`
3. Xoá **chillboizzrdp** khỏi Applications.
4. Tuỳ chọn: xoá thiết lập và chứng chỉ, `~/Library/Application Support/chillboizzrdp`, và
   mật khẩu đã lưu (Keychain Access, mục "chillboizzrdp").
5. Nếu bạn đã cài, trước khi xoá ứng dụng: gỡ driver microphone bằng **Remove…** trong Media,
   và smart-card handler bằng
   `/Applications/chillboizzrdp.app/Contents/Resources/install-ifd-handler.sh --uninstall`. macOS
   gỡ camera extension khi bạn kéo ứng dụng vào Thùng rác trong Finder.

---

*Ảnh chụp màn hình do chính controller vẽ. Cửa sổ thiết lập:
`chillboizzrdptray --render-screenshots docs/vi/images/manual --lang vi`; hướng dẫn cài đặt:
`chillboizzrdptray --render-setup <thư mục> --lang vi` rồi chép `setup-permissions.png` vào
`docs/vi/images/manual` (chạy từ `gui/.build/release/`).*
