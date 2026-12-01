[English](../drive-redirection.md) | **Tiếng Việt**

# Chuyển hướng ổ đĩa

Gắn các ổ đĩa cục bộ của client đang kết nối thành volume đọc-ghi thật trong
Finder (`--enable-drive-redirection`).

Bật bằng **`--enable-drive-redirection`** (tắt mặc định). Client đang kết nối
chuyển hướng (các) ổ đĩa **cục bộ** của nó và Mac gắn mỗi ổ thành một **volume
đọc-ghi** thật trong Finder — ngược với sao chép file: thay vì chuyển dữ liệu
qua clipboard, bạn duyệt trực tiếp hệ thống file của client. Bạn cũng cần bật
nó trên client (mstsc: *Local Resources → More → Drives*; FreeRDP:
`/drive:NAME,PATH`).

Bên dưới, mỗi ổ được chuyển hướng do một **NFSv3 server chạy ngay trong tiến trình**
phục vụ, dịch các thao tác NFS thành yêu cầu RDPDR (MS-RDPEFS), và được gắn bằng
`mount_nfs` có sẵn — **không cần root, không kext, không FUSE**. Kernel tra cứu
dần khi bạn duyệt, nên đi vào thư mục con hoạt động đầy đủ, và đọc/ghi dùng lại
một handle được giữ mở nên các lần truyền tuần tự lớn không phải mở lại cho mỗi chunk.
Đọc, sửa, tạo mới, `mkdir`, đổi tên và xoá đều hoạt động ở những nơi mà
**người dùng Windows được chuyển hướng có quyền** — ví dụ ghi vào `Users\<you>\Documents`,
không phải thư mục gốc `C:\` (phiên mstsc không chạy quyền quản trị không ghi được ở đó;
lỗi hiện ra là "permission denied" bình thường, không phải lỗi hệ thống). Các volume được
gỡ khi client ngắt kết nối.

> Chỉ có trên macOS. Mỗi thiết bị hệ thống file được chuyển hướng có volume riêng.
> Trên Mac mặc định, `/Volumes` không ghi được nếu không có root, nên điểm gắn
> sẽ chuyển sang một thư mục riêng cho mỗi phiên trong `$TMPDIR` (vẫn hiện như một
> volume trong Finder).
