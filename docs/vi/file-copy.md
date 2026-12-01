[English](../file-copy.md) | **Tiếng Việt**

# Sao chép file (clipboard)

Sao chép file hai chiều Mac↔Windows qua MS-RDPECLIP — cách mỗi chiều
hoạt động và hai giới hạn phía Windows bạn nên biết.

Hai chiều qua MS-RDPECLIP. Cả hai chiều đều hỗ trợ file đơn lẻ và cả cây thư mục.

**Mac → Windows.** `Cmd-C` một file hoặc thư mục trong Finder, `Ctrl-V` trong Windows Explorer. Việc duyệt pasteboard sẽ đi sâu vào các thư mục con (bỏ qua symlink, tối đa 10 000 descriptor mỗi lần sao chép) và tạo `relative_path` đúng để Explorer dựng lại cây thư mục. Dữ liệu được truyền theo yêu cầu qua các chunk `FileContentsRequest` (4 MiB mỗi chunk). Windows hiện hộp thoại tiến trình "Copying…" quen thuộc của nó.

**Windows → Mac (lazy, mặc định).** `Ctrl-C` trong Explorer, `Cmd-V` trong Finder. Server tạo sẵn một file tạm rỗng cho mỗi file với đúng kích thước khai báo và đăng ký từng file với `NSFileCoordinator` qua `NSFilePresenter`. Dữ liệu chỉ bắt đầu truyền khi Finder yêu cầu lúc bạn nhấn `Cmd-V`, và macOS hiện **hộp thoại tiến trình "Preparing to paste"** của nó trong lúc chờ. Cây thư mục và chọn nhiều file đều hoạt động. Đường này dùng ít chunk song song hơn đường eager để phiên RDP vẫn mượt (chuột / bàn phím / video) trong khi đang dán vài trăm MB. Nếu bạn muốn file được tải về ngay khi Windows báo có bản sao (và `Cmd-V` tự động thực hiện trong Finder khi sẵn sàng, kèm tiếng chuông Glass báo hiệu), thêm `--no-lazy-paste`.

### Giới hạn đã biết

- **`Ctrl-C` trên một *thư mục* trong Windows Explorer không đến được Mac.** Explorer chỉ đặt định dạng Shell IDList lên clipboard và trì hoãn tạo `FileGroupDescriptorW`, mà `mstsc` lại không yêu cầu định dạng này — nên không có gì được chuyển qua kênh clipboard RDP và bạn sẽ nghe tiếng bíp khi `Cmd-V`. Đây là hành vi của Windows + mstsc, không sửa được từ phía server. **Cách khắc phục:** mở thư mục trong Explorer, `Ctrl-A` để chọn toàn bộ nội dung, rồi `Ctrl-C` — cách này dùng trực tiếp `FileGroupDescriptorW` và giữ nguyên cấu trúc thư mục.
- **Một số shell extension của Windows âm thầm chặn một số file khỏi clipboard.** Các công cụ nén (7-Zip, WinRAR, Compressed Folders có sẵn) thường chiếm các đuôi như `.zip`, `.gz`, `.7z`, `.bz`, `.bz2`, `.rar`, `.tar` và can thiệp vào clipboard của Explorer, nên `Ctrl-C` hoặc không gửi `FileGroupDescriptorW` cho mstsc, hoặc không gửi gì cả. Phía Mac phát hiện thay đổi clipboard và xoá pasteboard, nên `Cmd-V` trong Finder sẽ bíp rõ ràng thay vì âm thầm dán lại file trước đó. **Cách khắc phục:** đổi tên file sang một đuôi trung tính (ví dụ `.bin`) và Windows sẽ đưa nó lên clipboard bình thường.
