[English](../smart-card-redirection.md) | **Tiếng Việt**

# Chuyển hướng smart card

Dùng smart card cắm vào client đang kết nối từ các ứng dụng macOS
(`--enable-smartcard-redirection`) — cách thiết lập, lưu ý về thiết bị USB kích hoạt, và
lý do thiết kế.

Bật bằng **`--enable-smartcard-redirection`** (mặc định tắt). Client đang kết nối chuyển
hướng **đầu đọc smart card** của nó và các ứng dụng PC/SC trên macOS dùng được thẻ qua đó —
đúng chiều RDP tiêu chuẩn (MS-RDPESC), nên thẻ vẫn nằm ở client trong khi chiếc Mac trong
phiên đọc nó. Bạn cũng cần bật tính năng này trên client
(mstsc: *Local Resources → More → Smart cards*; FreeRDP: `/smartcard`).

Ở phía macOS, chillboizzrdp đi kèm **IFD handler PC/SC riêng** — một driver đầu đọc nhỏ được
`com.apple.ifdreader` nạp vào, trình bày thẻ được chuyển hướng như một đầu đọc Finder/PC/SC
thật và chuyển mọi lệnh gọi PC/SC tới client qua MS-RDPESC. Nó được viết từ đầu
(MIT/Apache), nên **không phụ thuộc `vpcd` theo GPL**. Toàn bộ chuỗi đã được kiểm chứng từ
đầu đến cuối trên `mstsc` với một thẻ thật, kể cả một lượt trao đổi APDU đầy đủ.

> **Vì sao là handler chạy ở user space chứ không phải kernel driver?** Việc chuyển hướng
> diễn ra ở lớp PC/SC (APDU), không phải USB thô, và hệ thống smart card của macOS vốn được
> thiết kế chạy ở user space — IFD handler là điểm cắm plug-in được Apple hỗ trợ, không cần
> entitlement, không phải xoay xở chuyện ký, cũng không cần khởi động lại như một kext đòi
> hỏi. Xem lý do chi tiết trong docs/known-quirks.md.

<details>
<summary><b>Nói đơn giản: vì sao dùng "móc vào đầu đọc" thay vì USB passthrough (kiểu VirtualHere)?</b></summary>

Có hai cách để các ứng dụng trên Mac dùng được một thẻ cắm vào client:

- **Giả lập phần cứng (cách của VirtualHere).** Giả vờ như cả đầu đọc thẻ USB đang được cắm
  vật lý vào Mac. Để macOS tin rằng một thiết bị USB thật sự đang kết nối, bạn phải viết một
  driver cấp thấp (một DriverKit *system extension*) — cần quyền do Apple cấp, người dùng phê
  duyệt khi cài, và rất nhiều công sức để mô phỏng thiết bị USB. Giống như **gửi cả đầu đọc
  vật lý qua mạng rồi gắn một cái giả vào cổng USB của Mac.** Mạnh và tổng quát (dùng được với
  *mọi* thiết bị USB), nhưng nặng nề.

- **Dùng khe cắm có sẵn (cách chillboizzrdp làm).** macOS vốn đã có hệ thống smart card (PC/SC)
  với một khe plug-in chính thức cho "trình trợ giúp đầu đọc". chillboizzrdp thả vào đó một
  trình trợ giúp nhỏ tự xưng *"Tôi là một đầu đọc thẻ,"* và mỗi khi một ứng dụng hỏi thẻ điều
  gì, trình trợ giúp **chuyển câu hỏi qua mạng tới thẻ thật trên client rồi gửi câu trả lời
  về.** Không có thiết bị USB giả, không driver, không quyền đặc biệt — chỉ cần cài một file nhỏ
  vào một thư mục. Hãy hình dung đó là **một lễ tân macOS đã bố trí sẵn**, chúng ta chỉ việc
  đưa cho họ một người chuyển lời.

Smart card giao tiếp bằng một **giao thức hỏi–đáp đơn giản**, nên ta không cần giả lập phần
cứng nào — chỉ cần chuyển tiếp tin nhắn, và macOS cho ta đúng chỗ để cắm việc đó vào. Cách USB
passthrough là công cụ phù hợp để chia sẻ các thiết bị USB *bất kỳ* không có khe như vậy,
nhưng với smart card thì quá thừa — tất cả rắc rối về driver/quyền chỉ để đến **cùng một chỗ**
mà trình trợ giúp nhỏ kia tới thẳng. Kết quả như nhau, ít máy móc hơn nhiều.

</details>

**Thiết lập một lần** — IFD handler được cài vào một thư mục hệ thống do root sở hữu, nên
không thể cài bằng cách kéo vào Applications; hãy chạy trình cài đặt đi kèm một lần (một hộp
thoại admin, không cần gõ `sudo` thủ công):

```bash
# From a checkout, or from an installed app's Resources:
packaging/install-ifd-handler.sh
/Applications/chillboizzrdp.app/Contents/Resources/install-ifd-handler.sh   # DMG install

packaging/install-ifd-handler.sh --uninstall                          # remove
```

Khi chạy tương tác, trình cài đặt **liệt kê các thiết bị USB đang cắm và để bạn chọn thiết bị
dùng làm trigger nạp driver** (xem lưu ý bên dưới để biết vì sao cần trigger). Để gán một
thiết bị mà không cần tương tác — hoặc chỉ để tra ID của thiết bị — hãy dùng trực tiếp công
cụ chọn hoặc tự truyền ID vào:

```bash
packaging/select-usb-trigger.sh                       # list devices, print VID/PID
IFD_VID=0x2174 IFD_PID=0x2100 packaging/install-ifd-handler.sh   # bind explicitly
```

Sau đó kiểm tra đầu đọc đã đăng ký bằng `system_profiler SPSmartCardsDataType`.

> Chỉ dành cho macOS. **macOS chỉ nạp một IFD driver bên thứ ba khi có *hotplug* USB**
> khớp VID/PID của bundle, nên một server không màn hình cần một thiết bị USB cắm cố định
> (USB nào cũng làm trigger được — chọn nó khi cài hoặc gán bằng `IFD_VID`/`IFD_PID`); sau khi
> cài, rút ra cắm lại thiết bị để `slotd` nạp driver. Handler giao tiếp với chillboizzrdp qua
> một Unix socket riêng, `~/Library/Application Support/chillboizzrdp/scard.sock` (chỉ root và
> người dùng của bạn). **Sau khi nâng cấp từ một bản còn dùng cổng 40242, hãy cài lại handler**
> (controller sẽ đề nghị): handler cũ không tìm thấy cầu nối và báo không có đầu đọc. Không cần
> thẻ vật lý để thử: hãy tạo một
> **TPM virtual smart card** trên Windows (`tpmvscmgr create …`) rồi chuyển hướng nó.

> **Nạp lại sau khi nâng cấp.** `slotd` giữ handler đã nạp trong bộ nhớ suốt vòng đời của nó
> và bỏ qua `SIGTERM`, nên chỉ thay bundle trên đĩa sẽ không có tác dụng gì — một handler build
> lại hoặc nâng cấp sẽ không được dùng cho tới khi `slotd` bị kill bằng `SIGKILL` và thiết bị
> trigger được cắm lại. Bạn chỉ cần **chạy lại trình cài đặt**: nó khởi động lại `slotd` đúng
> cách (`sudo pkill -9 -f com.apple.ifdreader`) và kiểm tra bundle mới đã vào đúng chỗ. Sau đó
> rút ra cắm lại trigger để `slotd` mới nạp driver mới. (Nếu bạn làm thủ công, lưu ý
> `killall com.apple.ifdreader` sẽ không khớp — tên tiến trình bị cắt sau 15 ký tự; hãy dùng
> `pkill -9 -f`.)
