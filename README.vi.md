[English](README.md) | **Tiếng Việt**

# chillboizzRDP

Server RDP cho macOS. Kết nối từ Windows App (iPhone, iPad, Mac, Windows), `mstsc` hoặc FreeRDP và
dùng Mac như đang ngồi trước máy. Client đăng nhập bằng tài khoản Mac của bạn (NLA qua TLS).

Repo này chứa file tải về và tài liệu hướng dẫn. **Tải phiên bản mới nhất.**

## Tính năng

- **Màn hình:** video H.264 bằng phần cứng, bitrate tự điều chỉnh; tự nhận bố cục bàn phím không
  phải US; chuột dùng con trỏ thật; phiên tự theo kích thước màn hình của client, kể cả điện thoại.
- **Privacy Mode:** dùng Mac từ xa mà người ngồi ở máy không nhìn thấy, cũng không tác động được vào
  phiên (xem bên dưới).
- **Clipboard và file:** chữ, ảnh, văn bản định dạng theo cả hai chiều; copy file và thư mục giữa Mac
  và client.
- **Âm thanh:** âm thanh của Mac phát ở client; micro của client thành thiết bị thu âm trên Mac
  *(thử nghiệm)*.
- **Thiết bị từ client:** ổ đĩa hiện trong Finder, thẻ thông minh (smart card), webcam thành camera
  của Mac, thiết bị USB *(thử nghiệm)*.
- **Không cần màn hình:** màn hình ảo, nên Mac không cần màn hình thật và phiên có màn hình, Dock,
  thanh menu riêng.
- **Tiếng Anh hoặc tiếng Việt:** biểu tượng trên thanh menu → **Language / Ngôn ngữ**.

## Bạn cần gì

- **Một máy Mac** chạy macOS 14 trở lên (Apple Silicon hoặc Intel), tài khoản đăng nhập có **mật khẩu**.
  Đây là máy bạn muốn điều khiển từ xa.
- **Một thiết bị để điều khiển**: máy tính Windows, iPhone, iPad, hoặc một máy Mac khác.
- **Một tài khoản để đăng nhập Tailscale** (Google, Microsoft, Apple hoặc GitHub). **Cả hai máy phải
  đăng nhập cùng một tài khoản này.**

Tailscale là một ứng dụng miễn phí cho cá nhân. Nó nối các máy của bạn thành một mạng riêng, an
toàn, để bạn kết nối vào Mac từ bất cứ đâu mà không cần mở cổng trên router.

## Hướng dẫn từng bước

### Bước 1: Cài chillboizzRDP trên máy Mac

1. Tải file `chillboizzrdp-<phiên bản>.dmg` ở bản phát hành mới nhất
   (mục **Assets**, bấm vào tên file `.dmg`).
2. Mở file vừa tải, kéo biểu tượng **chillboizzrdp** vào thư mục **Applications**.
3. Mở **Applications**, nhấp đúp **chillboizzrdp**. Lần đầu macOS sẽ báo không mở được vì app không
   được Apple ký. Khi đó:
   - mở **System Settings (Cài đặt hệ thống) → Privacy & Security (Quyền riêng tư & Bảo mật)**;
   - kéo xuống dưới, bấm **Open Anyway (Vẫn mở)**, rồi nhập mật khẩu Mac nếu được hỏi.
4. Cửa sổ **hướng dẫn cài đặt** hiện ra (sau này mở lại được từ biểu tượng màn hình nhỏ trên thanh
   menu, gần đồng hồ: **Hướng dẫn cài đặt…**). Bấm **Khởi động server** (*Start Server*).
5. Nhập **mật khẩu đăng nhập Mac** của bạn khi được hỏi. Mật khẩu được lưu an toàn trong Keychain
   của Mac, không gửi đi đâu.
6. Trong cửa sổ hướng dẫn, bấm **Mở Cài đặt** (*Open Settings*) cạnh từng quyền và bật
   **chillboizzrdp**:
   - **Ghi màn hình** (*Screen Recording*): để gửi hình ảnh màn hình;
   - **Trợ năng** (*Accessibility*): để nhận bàn phím và chuột từ xa.

   Nếu không thấy **chillboizzrdp** trong danh sách, kéo biểu tượng app từ cửa sổ hướng dẫn vào.
   Server tự khởi động lại để dùng quyền mới khi không còn ai kết nối.

### Bước 2: Cho phép kết nối từ máy khác

Mặc định app chỉ nhận kết nối từ chính máy Mac đó, nên cần bật một lần:

1. Bấm biểu tượng trên thanh menu → **Cài đặt…** (*Settings…*) → mục **Kết nối** (*Connection*).
2. Bật **Cho phép kết nối từ mạng** (*Allow connections from the network*), bấm **Cho phép**
   (*Allow*) trong hộp thoại hiện ra.
3. Bấm **Áp dụng** (*Apply*) ở góc dưới bên phải.
4. Ghi lại **số cổng**: là số sau dấu `:` ở dòng **Đang lắng nghe trên** (*Listening on*), thường
   là **3390**.

### Bước 3: Cài Tailscale trên máy Mac

1. Tải Tailscale cho Mac ở [tailscale.com/download](https://tailscale.com/download) (hoặc tìm
   "Tailscale" trong App Store), rồi mở app.
2. Bấm **Log in** và đăng nhập bằng tài khoản bạn chọn (ví dụ tài khoản Google).
3. Khi macOS hỏi **"Tailscale" would like to add VPN configurations**, bấm **Allow** (Cho phép).
4. Biểu tượng Tailscale xuất hiện trên thanh menu. Bấm vào nó: dòng **This Device** (Thiết bị này)
   có tên máy Mac và một địa chỉ dạng **100.x.y.z**. Bấm vào dòng đó để sao chép, và ghi lại địa chỉ
   này. Đây là địa chỉ để kết nối vào Mac.

### Bước 4: Cài Tailscale trên máy dùng để điều khiển

Đăng nhập **đúng tài khoản đã dùng ở Bước 3**, nếu không hai máy sẽ không thấy nhau.

- **Windows:** tải ở [tailscale.com/download/windows](https://tailscale.com/download/windows), cài
  đặt, rồi bấm biểu tượng Tailscale ở góc dưới bên phải màn hình (cạnh đồng hồ; có thể nằm trong mũi
  tên **^**) → **Log in**.
- **iPhone / iPad:** cài **Tailscale** từ App Store, mở app, **Log in**, rồi bấm **Allow** khi được
  hỏi thêm cấu hình VPN.

Khi xong, trong danh sách thiết bị của Tailscale (trên cả hai máy) sẽ thấy cả máy Mac và máy này.

### Bước 5: Kết nối vào Mac

Bạn cần: **địa chỉ 100.x.y.z** (Bước 3), **số cổng** (Bước 2), **tên tài khoản** và **mật khẩu**
máy Mac.

> **Tên tài khoản Mac** là tên ngắn, viết liền, không dấu. Cách xem: trên Mac mở **Finder → Go (Đi)
> → Home (Thư mục nhà)**; tên thư mục có biểu tượng ngôi nhà chính là tên tài khoản.

**Từ Windows**, dùng ứng dụng **Remote Desktop Connection** (Kết nối Máy tính Từ xa) có sẵn trong
Windows:

1. Bấm nút **Start**, gõ **Remote Desktop Connection** (hoặc **mstsc**), rồi mở ứng dụng hiện ra.
2. Ô **Computer**: nhập `100.x.y.z:3390` (thay bằng địa chỉ và số cổng của bạn), bấm **Connect**.
3. Khi được hỏi tài khoản: chọn **More choices → Use a different account**, nhập tên tài khoản Mac
   và mật khẩu Mac, bấm **OK**.
4. Nếu Windows báo *The identity of the remote computer cannot be verified*, tích **Don't ask me
   again for connections to this computer** rồi bấm **Yes**. Cảnh báo này là bình thường.
5. Màn hình Mac hiện ra trong cửa sổ. Bấm **Show Options → Display** để chọn toàn màn hình nếu muốn.

Bạn **không cần** bật mục "Remote Desktop" trong Settings của Windows: mục đó là để người khác điều
khiển máy Windows, không liên quan ở đây.

**Từ iPhone, iPad hoặc máy Mac khác**, dùng **Windows App** của Microsoft (tải trong App Store):

1. Mở Windows App, bấm **+** → **Add PC**.
2. **PC Name**: nhập `100.x.y.z:3390`.
3. **Credentials** → **Add Credentials**: nhập tên tài khoản Mac và mật khẩu Mac, bấm **Save**.
4. Bấm vào ô máy vừa thêm để kết nối. Nếu có cảnh báo chứng chỉ, chọn **Continue** (Tiếp tục).

### Bước 6 (khuyên dùng): Giữ máy Mac luôn sẵn sàng

- Máy Mac đang **ngủ** thì không nhận kết nối. Hãy cắm sạc, và với MacBook thì để mở nắp.
- Sau khi khởi động lại Mac, phải có người **đăng nhập vào Mac một lần** thì mới kết nối từ xa được.
- Để **chỉ máy trong Tailscale** được kết nối: biểu tượng trên thanh menu → **Cài đặt… → Nâng cao →
  Sửa trực tiếp config.env…**, thêm dòng dưới đây vào cuối file, lưu lại, rồi chọn **Khởi động lại**
  trong menu:

  ```
  ALLOW_FROM=100.64.0.0/10,fd7a:115c:a1e0::/48
  ```

### Không kết nối được?

Kiểm tra lần lượt:

1. **Tailscale** trên cả hai máy đang bật (**Connected**) và đăng nhập **cùng một tài khoản**.
2. Máy Mac đang **thức** và **đã đăng nhập**.
3. Biểu tượng chillboizzrdp trên thanh menu **không bị mờ** (mờ là server đang dừng: chọn **Bắt
   đầu**).
4. **Cho phép kết nối từ mạng** đã bật (Bước 2), và bạn nhập đúng **địa chỉ:cổng**.
5. Gõ đúng **tên tài khoản Mac** (tên ngắn) và **mật khẩu Mac**.

Hướng dẫn đầy đủ hơn, kèm ảnh chụp từng mục cài đặt, có trong [hướng dẫn sử dụng](docs/vi/user-manual.md).

## Privacy Mode

Dành cho Mac bạn dùng từ xa trong khi máy đặt ở nơi người khác nhìn thấy: trong **Cài đặt… → Màn
hình** của biểu tượng trên thanh menu, bấm **Bật Privacy Mode** rồi **Áp dụng**. Khi bạn đang kết
nối, màn hình của chính Mac giữ màu đen, bàn phím, trackpad và chuột của nó không tác động được vào
phiên. Khi bạn rời đi, Mac khoá trước khi gỡ màn đen, và tự mở khoá khi bạn kết nối lại. Cửa sổ đi
theo bạn sang màn hình của bạn rồi trở về chỗ cũ.

Đặt **Require password after screen saver begins** thành **Immediately** (trong Lock Screen
settings), nếu không Mac không khoá được. Nếu server bị dừng hoặc sập khi bạn đang kết nối, Mac được
khoá trước khi màn đen biến mất.

## Bảo mật mạng

- **Chỉ VPN của bạn:** thêm `ALLOW_FROM=100.64.0.0/10,fd7a:115c:a1e0::/48` vào
  `~/Library/Application Support/chillboizzrdp/config.env` để chỉ cho Tailscale (và chính Mac) kết
  nối; mọi nơi khác bị cắt trước màn hình đăng nhập.
- **Bảo vệ đăng nhập:** chỉ dùng NLA, qua TLS 1.2+. Mỗi địa chỉ được thử 10 lần mỗi phút, đăng nhập
  sai nhiều lần sẽ bị khoá với thời gian tăng dần. Mọi lần thử đều được ghi vào
  [nhật ký audit](docs/vi/audit-log.md).
- Bật thêm tường lửa của macOS (System Settings → Network → Firewall).

## Phím tắt

Trên client Windows, phím Windows là phím Cmd của Mac.

| Phím (trên client) | Tác dụng |
|---|---|
| **Cmd+Tab** / **Cmd+Shift+Tab** | Chuyển ứng dụng (tới / lui) |
| **Cmd+\`** / **Cmd+Shift+\`** | Chuyển cửa sổ của ứng dụng hiện tại |
| **Cmd+Space** | Spotlight |
| **Cmd+Shift+3 / 4 / 5** | Chụp màn hình |
| **Ctrl+Alt+G** | Kéo các cửa sổ bị lạc về màn hình của phiên |
| **Ctrl+Alt+Shift+R** | Vẽ lại màn hình và đồng bộ lại âm thanh mà không cần kết nối lại |

Trong `mstsc`, nếu Cmd+Tab có vẻ không ăn, đặt **Local Resources → Keyboard → Apply Windows key
combinations** thành **On the remote computer**.

## Sau khi khởi động lại Mac

chillboizzrdp chạy trong phiên người dùng của bạn, nên sau khi Mac khởi động lại phải có người đăng
nhập một lần thì mới kết nối được. Khi bật FileVault, `sudo fdesetup authrestart` mở khoá ổ đĩa cho
một lần khởi động lại có kế hoạch. Mac đang ngủ cũng không nhận kết nối: hãy cắm điện và mở nắp máy.

## Cập nhật

8 giờ sáng mỗi ngày, app kiểm tra bản phát hành mới và chỉ báo khi có: tiếng chuông, thông báo và dấu
↑ cạnh biểu tượng trên thanh menu. Mục menu đó mở trang tải về. Cài file DMG mới đè lên app cũ: thiết
lập, mật khẩu và quyền được giữ nguyên. Mỗi phiên bản bên dưới ghi rõ thay đổi gì, để bạn quyết định
có cập nhật hay không.

Để kiểm tra file tải về, so mã SHA-256 với file `.sha256` đi kèm:
`shasum -a 256 chillboizzrdp-<phiên bản>.dmg`.

## Lịch sử phiên bản

Phiên bản bạn đang dùng nằm ở dòng thứ hai của menu trên thanh menu ("Phiên bản 1.7.6"). Để cập
nhật, cài app mới đè lên app cũ: thiết lập và mật khẩu được giữ nguyên, và quyền macOS cũng vậy nếu
hai bản được ký bằng cùng một chứng chỉ.

### 1.7.6 (2026-12-31)

Mọi người nên cập nhật, nhất là nếu bạn dùng tự mở khóa khi kết nối lại, smart card hoặc UDP. Dựa trên
upstream v1.0.1.

- **Bảo mật:** tự mở khóa giờ kiểm tra Mac còn khóa hay không trước từng phím. Trước đây, nếu đúng lúc đó
  có người mở khóa ngay tại máy, mật khẩu của bạn có thể bị gõ vào ứng dụng đang mở.
- **Bảo mật:** khi bật UDP, thiết bị chưa đăng nhập không còn làm giảm được chất lượng hình của phiên
  đang chạy hay chặn client mới dùng UDP.
- **Bảo mật:** khi macOS reset smart card được chuyển hướng, thẻ được reset thật nên sẽ hỏi lại mã PIN.
  Cần driver smart card mới: **Settings › Media › Update Smart-Card Handler…**. Bản cập nhật giữ nguyên
  thiết bị USB kích hoạt bạn đã chọn.
- **Thay đổi:** khi bật khóa lúc ngắt kết nối, client bị mất mạng sẽ được ngắt sau khoảng 10 giây, nên
  Mac khóa sớm thay vì sau nhiều phút. Mất mạng lâu hơn mức đó thì phiên sẽ kết thúc; đặt
  `TCP_DROP_SECS` trong `config.env` để chờ lâu hơn, hoặc `0` để giữ như cũ.
- **Mới:** nút back và forward của chuột đã hoạt động, và Print Screen được gửi thành F13.
- **Sửa lỗi:** đã di chuyển và đổi kích thước được vùng chọn của công cụ chụp màn hình (Cmd+Shift+5).
- **Sửa lỗi:** tắt được H.264 trong Settings khi đang bật video qua UDP.

### 1.7.5 (2026-12-28)

Nên cập nhật nếu server của bạn chạy liên tục nhiều ngày, hoặc nếu bạn dùng microphone từ `mstsc` trên
Windows 11; còn lại thì tuỳ chọn. Dựa trên upstream v0.19.6.

- **Sửa lỗi:** server giữ lại một ít bộ nhớ sau mỗi lần gõ phím, bấm và di chuột mà không trả lại. Dùng
  nhiều ngày thì lên tới hàng trăm MB.
- **Sửa lỗi:** tiếng microphone từ `mstsc` trên Windows 11 bị nhanh và ngắt quãng. Nay server dùng
  stereo khi client hỗ trợ, tốn băng thông khoảng gấp đôi (khoảng 1,4 Mbit/s).
- **Sửa lỗi:** trên Mac đã bật lâu ngày, khi kết nối có thể thấy màn hình đen tới 17 giây.
- Hình đầu tiên hiện sớm hơn sau khi đăng nhập, rõ nhất trên đường truyền chậm.
- Camera được chuyển hướng ghi log mỗi phút một lần thay vì mỗi giây.

### 1.7.4 (2026-12-23)

Bản vá bảo mật. Nên cập nhật nếu Mac của bạn có tài khoản của người khác, hoặc nếu bạn hay dán file
lớn từ client; còn lại thì tuỳ chọn. Dựa trên upstream v0.19.4.

- **Bảo mật:** khi bạn lưu mật khẩu Mac trong ứng dụng điều khiển, tài khoản khác trên cùng máy có thể
  đọc được mật khẩu trong khoảnh khắc đó. Nay không còn đọc được, và ứng dụng kiểm tra lại là mật khẩu
  đã được lưu. Nếu Mac có tài khoản của người khác và bạn từng lưu mật khẩu bằng bản cũ, hãy cân nhắc
  đổi mật khẩu Mac.
- **Bảo mật:** khi bật chuyển hướng ổ đĩa (mặc định tắt), tài khoản khác trên cùng máy có thể mở ổ đĩa
  của client trong vài giây đầu của kết nối. Cả hai lỗi đều không khai thác được qua mạng.
- **Sửa lỗi:** đang dán file từ client sang Mac mà copy thứ khác trên client thì việc dán bị hỏng. Nay
  file vẫn được dán xong.
- *Đa phương tiện → Chữ sắc nét* trong cửa sổ cài đặt bật hoặc tắt phần làm nét chữ (`LOSSLESS_TEXT`; mặc định bật).

### 1.7.3 (2026-12-22)

Nên cập nhật nếu bạn kết nối bằng `mstsc` hoặc đặt `PARK_VIRTUAL_DISPLAY=1`; không bắt buộc với người
khác. Dựa trên upstream v0.19.3.

- **Sửa:** khi đặt `PARK_VIRTUAL_DISPLAY=1` trong config.env, bật hoặc tắt một màn hình lúc không có ai
  kết nối làm màn hình ảo nằm lại chỗ cũ, có khi sát ngay cạnh một màn hình khác, cho tới khi khởi động
  lại server. Giờ nó tự về góc sau vài giây.
- **Sửa (nhiều khả năng):** `mstsc` bị ngắt phiên ("protocol error") một lúc sau khi kéo cửa sổ sang màn
  hình khác hoặc đổi kích thước.
- **Sửa:** một thiết lập có cả trong config.env lẫn *Cờ bổ sung* làm server không khởi động được. Giờ giá
  trị cuối cùng được dùng.
- Server và controller đọc config.env giống nhau: ghi chú sau giá trị (`KEY=1  # ghi chú`) và kiểu xuống
  dòng của Windows đều đọc được, còn tên hoặc giá trị gõ sai được báo trong `chillboizzrdp.log` lúc khởi động.
- Controller theo đúng `PASSWORD_FILE` và `USERNAME`: báo khi mật khẩu trong file đó sai, thay vì hỏi mật
  khẩu trong Keychain.
- Sau khi phiên đổi kích thước, bitrate tự điều chỉnh bắt đầu lại từ mức bạn đã đặt, không giữ mức thấp
  còn lại từ trước.

### 1.7.2 (2026-12-18)

Nên cập nhật nếu bạn đặt `PARK_VIRTUAL_DISPLAY=1` trong config.env.

- **Sửa:** khi đặt `PARK_VIRTUAL_DISPLAY=1` trong config.env, con trỏ có thể lọt qua góc trên trái
  của màn hình ngoài cùng bên trái sang màn hình ảo đang cất, nơi không ai nhìn thấy: mất con trỏ
  trên màn hình, bấm lúc được lúc không. Giờ khi không có ai kết nối, con trỏ được đưa về ngay.

### 1.7.1 (2026-12-18)

Nên cập nhật nếu bạn dùng Privacy Mode và bật *Chuyển cửa sổ sang phiên từ xa khi đang kết nối*
(preset Privacy Mode bật sẵn mục này).

- **Sửa:** sau một phiên, cửa sổ bị dồn về góc trên trái màn hình chính với kích thước của client
  thay vì về chỗ cũ. Khi Mac đang khoá lúc kết nối, vị trí cửa sổ được đọc sau khi mở khoá, lúc
  đó phiên đã dời các màn hình đi rồi. Giờ vị trí được đọc từ danh sách cửa sổ của window server
  ngay khi Mac còn khoá.
- **Sửa:** sau một phiên bắt đầu ở kích thước mới (thiết bị khác, hoặc xoay điện thoại), các màn
  hình của Mac có thể bị xếp lại khác đi. Màn hình ảo được đặt làm màn hình chính trước khi lớp
  che được dựng, nên lớp che ghi nhớ sai bố trí cần khôi phục.

### 1.7.0 (2026-12-18)

Nên cập nhật: vá bảo mật cho relay socket cục bộ, server tự khởi động lại nếu bị treo, và
controller có thêm ngôn ngữ.

- **Mới:** controller có thêm tiếng Trung giản thể, tiếng Trung phồn thể và tiếng Nhật, bên cạnh
  tiếng Anh và tiếng Việt. Chọn trong menu → **Ngôn ngữ** hoặc biểu tượng quả địa cầu trong cửa sổ
  cài đặt; đổi ngay, không cần khởi động lại controller. Ngôn ngữ bạn đã chọn trước đây được giữ.
- **Mới:** *Cursor pointer scale* trong Cài đặt → Advanced, để phóng to con trỏ cho client phóng to
  desktop nhưng vẽ con trỏ nhỏ.
- **Mới:** trong danh sách chuyển app trên màn hình, rê chuột lên biểu tượng để chọn, click để
  chuyển.
- **Nhanh hơn:** khi bật danh sách chuyển app trên màn hình, nhấn Tab chỉ dời vùng chọn, app chỉ
  chuyển khi bạn nhả phím, giống trên Mac. App chạy chậm hoặc bị treo không còn làm đứng bàn phím
  và chuột khi chuyển app, khi dùng Cmd+\` hay khi mở Spotlight.
- **Sửa lỗi:** nếu server bị treo, giờ nó tự khởi động lại trong khoảng một phút và lưu một file
  chẩn đoán trong `~/Library/Logs`. Nếu bật Lock while away, Mac được khoá trước.
- **Bảo mật:** khi bật relay socket cục bộ, kết nối qua relay khai client là 127.0.0.1 không còn
  được bỏ qua giới hạn số lần đăng nhập và cơ chế khoá.
- **Sửa lỗi:** một số client không đăng nhập được ("Read NTLM signature is invalid"); token đăng
  nhập cũng được kiểm tra chặt hơn.
- **Sửa lỗi:** đỡ tốn tài nguyên khi đang phát âm thanh (luồng thu âm không còn thu kèm video kích
  thước đầy đủ).
- **Sửa lỗi:** phần giải thích dài trong cửa sổ cài đặt hiện đầy đủ, không còn bị cắt sau một dòng.

### 1.6.0 (2026-12-15)

Nên cập nhật: sửa lỗi mất tiếng và lỗi hình bị vỡ khối rất lâu, thêm cửa sổ hướng dẫn cấp quyền
macOS.

- **Mới:** cửa sổ hướng dẫn cấp quyền Ghi màn hình và Trợ năng. Cửa sổ tự mở ở lần dùng đầu và
  mỗi khi thiếu quyền, cho biết quyền nào đã có, mở đúng mục trong Cài đặt hệ thống, và cho phép
  kéo app vào danh sách. Khi đủ cả hai quyền, server tự khởi động lại ngay khi không còn ai kết
  nối. Mở lại từ menu → **Hướng dẫn cài đặt…**. Server giờ cũng nghe kết nối ngay cả khi chưa có
  quyền Ghi màn hình: client đăng nhập được nhưng sau đó bị từ chối với lỗi "insufficient
  privileges" cho tới khi bật quyền.
- **Mới:** *Chỉ hiện “chillboizzrdp Microphone” khi có phiên kết nối* (Cài đặt → Đa phương tiện →
  Micrô, mặc định tắt). Thiết bị chỉ hiện khi client chia sẻ micro, hoặc khi còn app đang ghi âm
  từ nó. Cần cập nhật driver micro ở cùng chỗ đó để có tuỳ chọn này.
- **Sửa lỗi:** mất tiếng ở một số kết nối. Sau khi màn hình ảo đổi kích thước, luồng thu âm có thể
  chỉ trả về im lặng suốt phiên dù Mac vẫn đang phát tiếng; giờ app tự dựng lại luồng khi gặp
  trường hợp này.
- **Sửa lỗi:** khi bật bitrate thích ứng, hình có thể bị vỡ khối rất lâu sau một lần nghẽn mạng
  (bitrate tăng lại quá chậm). Giờ hình hồi phục trong vài giây.
- **Sửa lỗi:** hình nét hơn trên iPhone và các client nhỏ không dùng H.264.
- **Sửa lỗi:** Alt+Tab hoặc Cmd+Tab sang Finder khi không mở cửa sổ nào giờ đưa Finder lên trước;
  Cmd+` không còn dừng ở màn hình desktop của Finder.
- **Log:** có cảnh báo khi client RDP ngừng trả lời yêu cầu clipboard (gặp với Windows App cho
  macOS). Clipboard vẫn hoạt động như cũ.
- **Bảo mật:** cập nhật thư viện (`p521` 0.14.1) theo RUSTSEC-2026-0662; chillboizzRDP không ký gì
  bằng khoá P-521 nên không bị ảnh hưởng.

### 1.5.0 (2026-12-09)

Không bắt buộc: chỉ có ích khi bạn đặt một tunnel hoặc reverse proxy phía trước chillboizzRDP trên
cùng máy Mac. Kết nối trực tiếp thì không có gì thay đổi.

- **Mới:** *Accept connections from a local relay* (Settings → Advanced, cấu hình `RELAY_SOCKET=1`,
  tắt sẵn). Tunnel hoặc reverse proxy trên Mac này có thể chuyển kết nối qua một socket riêng chỉ
  tài khoản của bạn dùng được, kèm địa chỉ thật của từng client. Cơ chế khoá khi sai mật khẩu và
  nhật ký audit khi đó tính đúng client thay vì chính Mac. Cách thiết lập, kèm ví dụ HAProxy:
  docs/relay-socket.md (tiếng Anh).
- **Bảo mật:** đăng nhập sai qua relay còn bị giới hạn chung cho mọi địa chỉ: quá 20 lần trong một
  giờ (`RELAY_MAX_FAILURES`, `RELAY_FAILURE_WINDOW_SECS`) thì các kết nối mới qua relay bị từ chối
  cho tới khi lần sai cũ nhất đã qua một giờ. Kết nối trực tiếp không bị ảnh hưởng.
- **Sửa lỗi:** chú thích của *Live statistics endpoint* trong Settings không còn ghi là dùng cổng
  loopback (từ 1.4.0 nó đã là một socket riêng).
- **Bên trong:** thư viện RDP (IronRDP) được cập nhật.

### 1.4.0 (2026-12-08)

Nên cập nhật, nhất là khi Mac có nhiều tài khoản người dùng hoặc bạn đã bật UDP. Đây là bản cập
nhật bảo mật. **Nếu bạn dùng thẻ thông minh, hãy cài lại trình xử lý thẻ thông minh sau khi cập nhật**
(controller trên thanh menu sẽ đề nghị).

- **Bảo mật:** cơ chế khoá khi sai mật khẩu đếm mọi lần đăng nhập bị từ chối, kể cả khi đang có một
  phiên khác, và chỉ một lần đăng nhập thành công mới xoá bộ đếm. Mỗi địa chỉ chỉ được có tối đa 3
  kết nối đang chờ đăng nhập cùng lúc. Kết nối loopback không còn được miễn, trừ khi server chỉ
  lắng nghe trên loopback.
- **Bảo mật:** các tài khoản khác trên Mac không còn với tới các thành phần phụ của chillboizzRDP.
  Màn đen, trình chuyển ứng dụng, cầu nối thẻ thông minh và endpoint thống kê không còn dùng cổng
  mạng (bỏ các cổng 40242–40245); ổ đĩa chuyển hướng chỉ phục vụ đúng mount của nó; micro chuyển
  hướng chỉ nhận âm thanh từ người dùng đang ngồi ở Mac.
- **Bảo mật:** UDP (tắt sẵn) không còn bị lợi dụng để gửi dồn dữ liệu tới máy khác hoặc làm đầy bộ
  nhớ server.
- **Bảo mật:** file dán vào Mac được đánh dấu là tải về, nên macOS kiểm tra ứng dụng hay script được
  dán trước khi chạy. Tài liệu vẫn mở như bình thường.
- **Sửa lỗi:** macOS không còn thêm một màn hình mới vào danh sách mỗi lần server khởi động. Để xoá
  những cái đã tích lại, chạy `sudo rm /Library/ColorSync/Profiles/Displays/chillboizzrdp-*.icc`.
- **Bên trong:** thư viện RDP (IronRDP) và `serde_json` được cập nhật.
- **Mới:** sau khi cài bản mới, controller trên thanh menu tự khởi động lại thành bản mới (trong
  khoảng 10 giây, hoặc khi bạn đóng Settings). Trước đây nó vẫn báo bản cũ cho tới khi bạn thoát
  và mở lại. Sau đó nó hỏi có khởi động lại server không, vì server vẫn chạy bản cũ cho tới khi
  được khởi động lại, và báo trước nếu đang có client kết nối. Nếu cập nhật từ 1.3.0, hãy thoát và
  mở lại controller thêm một lần nữa; từ đó trở đi sẽ tự động.

### 1.3.0 (2026-12-07)

Nên cập nhật: chữ nét hơn, âm thanh đến sớm hơn, ít bị kết nối lại thừa hơn.

- **Thay đổi:** *H.264 video* giờ bật sẵn, cho cả máy cài mới lẫn máy đang dùng (tự bật một lần
  khi cập nhật). Khi màn hình có chuyển động, nó tốn ít băng thông hơn nhiều so với kiểu hình cũ, và
  adaptive bitrate chỉ hoạt động khi H.264 bật. Máy không hỗ trợ H.264 (Windows App trên Android)
  vẫn tự nhận kiểu hình cũ. Vẫn tắt được trong **Cài đặt… → Đa phương tiện**.
- **Mới:** chữ nét qua H.264. Khi màn hình đứng yên, những phần vừa đổi trông như chữ hoặc giao
  diện được gửi lại không mất nét, nên chữ, icon và viền cửa sổ hiện đúng từng điểm ảnh. Bật sẵn khi
  dùng một màn hình; thêm `LOSSLESS_TEXT=0` vào config.env để tắt.
- **Cải thiện:** âm thanh đến máy điều khiển sớm hơn khoảng 25 ms.
- **Sửa lỗi:** nhả phím lúc cửa sổ điều khiển từ xa không được chọn không còn làm phím bị kẹt.
- **Sửa lỗi:** tính năng tự phục hồi màn hình đen không còn kết nối lại thừa một phiên Remote
  Desktop Connection trên Windows 10 đang chạy bình thường, và không còn bỏ lỡ lần thử cuối khi phiên
  bị đen thật.
- **Sửa lỗi:** con lăn chuột từ FreeRDP cuộn đúng tốc độ và đúng chiều.
- **Bên trong:** thư viện RDP (IronRDP) được cập nhật lên bản mới hơn.

### 1.2.2 (2026-12-02)

Nên cập nhật nếu bạn dùng màn hình ảo (kể cả chế độ màn hình đen).

- **Sửa lỗi:** khi phiên kết nối đổi kích thước màn hình ảo, app chuyển các cửa sổ sang màn hình ảo
  và để nguyên ở đó sau khi bạn ngắt kết nối: màn hình Mac trống trơn, mở app nào thì cửa sổ hiện ở
  màn hình không nhìn thấy được. Giờ cửa sổ quay về màn hình Mac khi bạn rời đi.
- **Thay đổi:** *Adaptive bitrate* giờ bật sẵn, cho cả máy cài mới lẫn máy đang dùng (tự bật một
  lần khi cập nhật). Mạng chậm hoặc ở xa thì hình mờ đi thay vì bị đứng; mạng tốt thì không có gì
  thay đổi. Vẫn tắt được trong **Cài đặt… → Đa phương tiện**.
- **Sửa lỗi:** trên một số máy Mac Intel, màn hình của chính Mac bị đổi độ phân giải (chữ to ra)
  khi có màn hình ảo, và chỉ trở lại khi tắt app. Giờ app tự đặt lại như cũ.
- **Log:** khi có người kết nối, cứ 30 giây log ghi một dòng tóm tắt (độ phân giải, bitrate, số
  hình/giây, độ trễ mạng, CPU của app), nên báo lag chỉ cần gửi file log. Phiên kết thúc vì phía
  máy điều khiển đóng hoặc mất kết nối giờ được ghi vào audit log là `client_closed` thay vì
  `server_error`, và cảnh báo thiếu quyền Screen Recording không còn hiện khi chụp màn hình vẫn
  chạy bình thường.

### 1.2.1 (2026-12-02)

Nên cập nhật nếu bạn dùng Privacy Mode có tự mở khoá.

- **Sửa lỗi:** khi kết nối vào một máy Mac đang khoá, app chỉ nhớ được một số cửa sổ (macOS giấu
  các cửa sổ còn lại sau màn hình khoá), nên khi bạn rời đi, các cửa sổ kia không được trả về chỗ cũ
  và desktop bị xáo trộn. Giờ app ghi nhớ lại bố cục cửa sổ sau khi Mac đã mở khoá.

### 1.2.0 (2026-12-02)

Không bắt buộc.

- **Cài đặt… → Nâng cao → Kiểm tra cập nhật hằng ngày**: bật sẵn; bỏ tích để tắt việc kiểm tra mỗi
  ngày (một yêu cầu tới GitHub, không kèm dữ liệu cá nhân). Có hiệu lực ngay.
- Tài liệu giờ ghi rõ code không có sẵn SIEM: SIEM đọc file JSON của audit log qua bộ thu log của
  chính nó.

### 1.1.1 (2026-12-02)

Không bắt buộc: cách server hoạt động không thay đổi gì.

- Kiểm tra cập nhật chạy mỗi ngày thay vì mỗi thứ Sáu, và chỉ hiện thông báo khi có phiên bản mới.
- Hướng dẫn sử dụng giờ hướng dẫn cài và cập nhật bằng file DMG, và các tài liệu có ngay trên trang
  tải về.
- File giấy phép và thông báo bản quyền nằm bên trong app (`Contents/Resources`).

### 1.1.0 (2026-12-01)

Nên cập nhật nếu bạn dùng Privacy Mode, nhất là trên MacBook.

- **Sửa lỗi:** Mac thiết lập bằng app điều khiển không bao giờ chặn bàn phím và trackpad của chính
  nó, vì công tắc đó chỉ có trong `config.env`. Mục Màn hình giờ có **Riêng tư khi đang kết nối**,
  với nút **Bật Privacy Mode** bật mọi thứ cùng lúc, và công tắc riêng cho từng phần.
- Tiếng Việt: app điều khiển, thông báo của server, hộp thoại xin quyền của macOS và tài liệu
  hướng dẫn. Chọn trong **Language / Ngôn ngữ**.
- Mục menu mở cửa sổ cài đặt giờ là **Cài đặt…**, và menu hiển thị phiên bản.
- Một file tải về cho cả Mac Apple Silicon và Mac Intel (chưa thử trên Mac Intel thật).
- Kiểm tra cập nhật hằng tuần giờ tìm bản phát hành mới của chillboizzRDP và mở trang tải về.

### 1.0.0 (2026-11-30)

Bản phát hành đầu tiên.

- Một app duy nhất: server và app điều khiển trên thanh menu đều nằm trong `chillboizzrdp.app`.
- Privacy Mode: màn hình đen, chặn bàn phím, chuột và phím media của chính Mac (kể cả ô mật khẩu),
  khoá trước khi gỡ màn đen, tự mở khoá, cơ chế giám sát khoá Mac nếu không giữ được màn đen, và
  cửa sổ đi theo bạn rồi trở về chỗ cũ, kể cả sau khi server bị sập.
- Nếu server bị dừng hoặc sập khi bạn đang kết nối, Mac được khoá trước khi màn đen biến mất.
- Bảo vệ mạng: `ALLOW_FROM` (chỉ VPN của bạn được kết nối), giới hạn đăng nhập và nhật ký audit.
- Kiểm tra cập nhật hằng tuần.


## Tài liệu

| Hướng dẫn | Nội dung |
|-------|--------------|
| **[Hướng dẫn sử dụng](docs/vi/user-manual.md)** | Cài đặt, kết nối từ từng client, mọi mục cài đặt kèm ảnh, thiết bị, xử lý sự cố, gỡ cài đặt. |
| [Cấu hình](docs/vi/configuration.md) | Mọi thiết lập và khoá trong `config.env`, bảo vệ đăng nhập, các chế độ không màn hình, ví dụ. |
| [Video](docs/vi/video.md) | H.264, chụp độ phân giải Retina, xử lý độ phân giải, chỉnh bitrate. |
| [Âm thanh](docs/vi/audio.md) | Âm thanh tới client, AAC, chuyển hướng micro. |
| [Copy file](docs/vi/file-copy.md) | Copy file và thư mục qua clipboard. |
| [Chuyển hướng ổ đĩa](docs/vi/drive-redirection.md) | Ổ đĩa của client hiện trong Finder. |
| [Chuyển hướng camera](docs/vi/camera-extension-setup.md) | Webcam của client thành camera của Mac. |
| [Chuyển hướng smart card](docs/vi/smart-card-redirection.md) | Thẻ thông minh của client dùng trong app macOS. |
| [Nhật ký audit & SIEM](docs/vi/audit-log.md) | Sự kiện đăng nhập, kết nối. Không có sẵn SIEM: SIEM đọc các sự kiện này từ file JSON của audit log. |

## Giấy phép

MIT hoặc Apache-2.0. File giấy phép và thông báo nằm bên trong app:
`chillboizzrdp.app/Contents/Resources/`.
