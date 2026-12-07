[English](../video.md) | **Tiếng Việt**

# Video: H.264/EGFX, độ phân giải màn hình và xử lý tỷ lệ khung hình

Cách chillboizzrdp vẽ màn hình của bạn: pipeline H.264 (mặc định; `--no-h264` để tắt), capture Retina
(`--hidpi`), tự động dùng độ phân giải của client và letterbox, quirk reconnect của mstsc
cùng các cách khắc phục, và ghi chú triển khai về chuyển đổi màu.

## Độ phân giải màn hình (`--hidpi`)

Mặc định chillboizzrdp capture và quảng bá độ phân giải **logic** của Mac — số point hiển thị trong System Settings (ví dụ 1512×982 trên MacBook 14" ở mức scale mặc định). Trên màn hình Retina, con số này chỉ bằng một nửa số pixel vật lý, nên client nào có cửa sổ lớn hơn sẽ phải upscale và chữ trông mờ.

Dùng **`--hidpi`** để capture ở độ phân giải **backing (Retina)** của màn hình (ví dụ 3024×1964) — client sẽ hiển thị pixel gốc sắc nét. Tùy chọn này **phải bật thủ công** vì số pixel gấp khoảng 4 lần:

- **Nên dùng kèm H.264 (mặc định).** H.264 nén độ phân giải cao gọn gàng và client thu nhỏ ảnh sắc nét — đó mới là trải nghiệm "remote desktop Retina" thực sự. Trên đường bitmap cũ, nó chỉ đơn giản là tốn bandwidth gấp 4.
- **mstsc bị giật ở HiDPI.** mstsc phải decode gấp 4 lần pixel mỗi frame, và bộ đệm hiển thị ~2 frame của nó giờ chứa frame lớn gấp 4, nên độ phản hồi giảm. **Thincast / FreeRDP vẫn mượt** — decoder H.264 của chúng theo kịp. Bản thân server không phải nút thắt (nó encode một frame 3024×1964 trong ~10 ms, nằm gọn trong ngân sách 60fps); chi phí nằm ở phía client khi decode. Nếu muốn HiDPI, hãy chọn client đủ mạnh.
- Bị bỏ qua khi bạn truyền `--width`/`--height` cụ thể (bạn đã tự chọn kích thước) hoặc khi dùng `--virtual-display` (vốn đã là độ phân giải cụ thể).

Input và con trỏ luôn đúng theo độ phân giải ở mọi thiết lập — click trúng chính xác và con trỏ giữ kích thước bình thường.

### Tỷ lệ khung hình (đường tự động chọn kích thước)

Mặc định chillboizzrdp phục vụ đúng độ phân giải mà client yêu cầu khi kết nối (ví dụ mstsc toàn màn hình trên màn 1920×1080 sẽ nhận phiên 1920×1080). Khi tỷ lệ khung hình của độ phân giải đó khác với màn hình Mac (ví dụ client 16:9 với MacBook 16:10), chillboizzrdp **giữ nguyên tỷ lệ của Mac và thêm viền đen** (letterbox trên/dưới hoặc pillarbox trái/phải) để hình không bị méo, đồng thời ánh xạ input chuột vào vùng hình ở giữa để click vẫn chính xác. Đã kiểm chứng: một Mac 1512×982 phục vụ client 1920×1080 cho ra ảnh 1663×1080 ở giữa, mỗi bên có viền 128 px.

Dùng **`--stretch`** để thay vào đó lấp đầy toàn bộ khung hình (hành vi cũ) — không có viền, nhưng ảnh bị scale không đều khi lệch tỷ lệ (ví dụ nén dọc ~13.5% khi 16:10→16:9). `--stretch` không có tác dụng khi tỷ lệ đã khớp, hoặc khi có `--width`/`--height` cụ thể (những trường hợp đó luôn kéo giãn). Dù cách nào, phục vụ độ phân giải không phải gốc sẽ buộc gửi cập nhật toàn frame (tốn bandwidth hơn) và, trên **mstsc với `--enable-h264`**, việc scale làm trễ hiển thị frame cuối càng rõ hơn — Mac có độ phân giải gốc khớp sẵn với client (không cần scale) sẽ phản hồi nhanh hơn. Xem mục [Video (H.264)](#video-h264).

## Video (H.264)

Mặc định desktop được stream dưới dạng **H.264 qua virtual channel EGFX** (MS-RDPEGFX, AVC420), encode bằng phần cứng qua VideoToolbox. Tiết kiệm bandwidth hơn nhiều so với bitmap cũ, nhất là với video/cuộn trang/ảnh. Client không hỗ trợ AVC420 tự nhận bitmap cũ (RemoteFx/QOI cho mstsc, NSCodec/raw cho các client khác). **`--no-h264`** (config `ENABLE_H264=0`) chỉ gửi bitmap cũ; `--enable-h264` vẫn được chấp nhận và không làm gì.

Cách hoạt động:

- **Tự động fallback.** Client không quảng bá khả năng decode H.264 (AVC420) — ví dụ bản FreeRDP không có decoder H.264 — sẽ tự động quay về bitmap cũ. Bạn không cần chỉnh cờ cho khớp với client. mstsc, FreeRDP có H.264, và client **Windows App** / Microsoft Remote Desktop trên macOS đều decode được stream H.264.
- **Định dạng trên đường truyền.** Payload AVC420 được đóng khung theo Annex-B (định dạng decoder của Microsoft cần). Bitstream đã được kiểm chứng hiển thị đúng trên `mstsc` và trên FreeRDP build kèm H.264 (ví dụ [Thincast client]).
- **Bitrate.** `--bitrate N` đặt bitrate mục tiêu của encoder theo megabit/giây (mặc định `6`, chỉ có nghĩa khi dùng H.264). Tăng lên sẽ sắc nét hơn nhưng mỗi frame to hơn, nên các lần ghi lớn mỗi frame dễ làm đầy bộ đệm socket và làm trễ âm thanh trên đường truyền hạn chế — `6` là mức cân bằng tốt; thử `8`–`12` nếu bạn còn dư băng thông.
- **Màu.** Stream được encode ở BT.709 full-range. Điều này quan trọng với `mstsc`, vốn đọc luma AVC420 là full-range bất kể cờ trong bitstream — nếu xuất video-range thì hình trên mstsc sẽ nhạt / sáng hơn. FreeRDP tuân theo cờ nên đúng trong cả hai trường hợp. Để có full range, chúng tôi tự chuyển mỗi frame BGRA capture được sang NV12 full-range (nếu không, VideoToolbox sẽ xuất video-range từ nguồn BGRA); việc chuyển đổi này được tăng tốc bằng **vImage** — xem [Chuyển đổi màu: scalar so với vImage](#chuyển-đổi-màu-scalar-so-với-vimage).
- **Tốc độ khung hình.** H.264 mặc định **60fps** (so với 15 cho đường cũ). mstsc giữ một bộ đệm hiển thị cố định ~2 frame cho stream H.264, nên ở 30fps việc gõ phím trễ ~2 phím (~66ms), còn ở 60fps bộ đệm đó chỉ ~33ms và cảm giác tức thì. Các client dựa trên FreeRDP không đệm kiểu này nên mượt ở mọi tốc độ. Đặt `--fps` cụ thể để ghi đè (giảm xuống để tiết kiệm CPU/bandwidth nếu client/đường truyền không cần 60).
- **Chữ không mất nét (bật mặc định; `--no-lossless-text` / `LOSSLESS_TEXT=0` để tắt).** AVC420 chỉ giữ một phần tư thông tin màu, nên chữ có màu bị nhoè. Vì vậy mỗi frame H.264 chỉ cập nhật các ô 32 pixel đã thay đổi, và 200 ms sau khi màn hình đứng yên (khi mọi frame H.264 đã được client xác nhận), các ô trông như chữ hoặc giao diện (ít màu) được gửi lại bằng ClearCodec (MS-RDPEGFX 2.2.4.1, không mất dữ liệu), nên chữ, icon và viền giao diện hiện đúng từng pixel. Frame H.264 sau đó không động vào các ô này cho tới khi chúng đổi. ClearCodec chỉ được gửi khi mọi frame H.264 đã được xác nhận, nên không làm dồn hàng đợi trên đường truyền chậm. Cái giá là một đợt dữ liệu sau mỗi lần thay đổi (khoảng 220 KB thêm khi toàn bộ dòng chữ của một trang 1280x720 đổi) và việc so sánh frame. Không dùng với `--capture-nv12`, nhiều màn hình, hoặc khi EGFX chạy trên đường UDP lossy.
- **Keyframe.** Một keyframe (IDR) được ép ở frame đầu tiên, sau đó định kỳ mỗi `--keyframe-interval` giây (mặc định `2`) như một lưới an toàn — một số client (mstsc) chỉ phục hồi hoàn toàn lỗi decode tạm thời ở IDR kế tiếp, nên khoảng cách dài sẽ để lại vùng hình bị vỡ (nhất là chữ) lâu hơn. Giảm xuống để phục hồi nhanh hơn, đổi lại tốn bandwidth/chất lượng; tăng lên để gõ phím mượt hơn. Tùy chọn thêm, dùng **`--keyframe-on-change`** (mặc định tắt) để ép thêm IDR mỗi khi một vùng lớn thay đổi cùng lúc (cửa sổ được đưa lên trước, cuộn trang, mở ứng dụng) và trong thoáng chốc sau một cú click chuột, để các cập nhật lớn hiện ngay thay vì đợi chu kỳ định kỳ (phát hiện theo cạnh lên giúp thay đổi liên tục như video không ép IDR mỗi frame). Nó mặc định tắt vì keyframe định kỳ cộng với loạt flush frame phía sau (`--flush-frames`) đã đẩy hết bộ đệm hiển thị của mstsc, nên các IDR ép thêm phần lớn chỉ tiêu tốn bitrate/chất lượng ở bitrate cố định mà không giúp gì cho việc gõ phím — chỉ bật nếu các cập nhật lớn bị trễ rõ rệt trên client/đường truyền của bạn. Khi bật, có thể chỉnh ngưỡng kích hoạt: `--keyframe-change-pct` (mặc định 20, % vùng thay đổi để kích hoạt IDR), `--keyframe-click-pct` (mặc định 5, ngưỡng hạ thấp sau một cú click), và `--keyframe-click-window-ms` (mặc định 400, thời gian ngưỡng hạ thấp đó có hiệu lực).
- **Flush frame (`--flush-frames`, mặc định `4`).** ScreenCaptureKit chỉ gửi frame khi màn hình thay đổi, nên sau phím cuối cùng trước khi bạn dừng tay sẽ không còn frame nào để đẩy nó qua bộ đệm hiển thị AVC420 ~2 frame của mstsc — nó sẽ kẹt lại cho tới lần thay đổi tiếp theo hoặc keyframe định kỳ (lỗi trễ kinh điển "gõ phím chỉ hiện theo keyframe"). Sau mỗi thay đổi, server gửi lại frame cuối số lần này dưới dạng skip-P-frame rẻ, đẩy hết bộ đệm để thay đổi hiện ra trong vài khoảng frame (~33 ms ở 60fps), rồi im lặng. mstsc cần ≥2; tăng lên nếu vẫn còn chút trễ, hoặc đặt `0` để tắt.

### Hạn chế đã biết

- **Reconnect `mstsc` vào một chillboizzrdp đang chạy có thể hiện màn hình đen** (con trỏ vẫn hoạt động). Đây là quirk riêng của mstsc: nó giữ lại các surface EGFX suốt vòng đời tiến trình và compose sai khi reconnect. Đây *không* phải lỗi server — FreeRDP reconnect bình thường với cùng stream. **Server giờ tự sửa tại chỗ** (mặc định, khi dùng `--enable-h264`): khi phát hiện màn hình đen, nó gửi một Deactivation–Reactivation RDP lõi thuần, giữ nguyên channel/surface EGFX, và mstsc map lại surface đã giữ rồi hiển thị trở lại trong ~1–2 giây mà không ngắt kết nối (xem ghi chú blank-recovery trong known-quirks.md). Nếu việc phục hồi tự động không thành công, hãy **đóng rồi mở lại cửa sổ mstsc** — thoát client sẽ xóa cache surface của nó, nên desktop luôn hiển thị (không cần khởi động lại Windows). (Một cách làm phía server dùng surface id mới, và một mô hình trước đó fork một worker process mới cho mỗi kết nối, đều đã được thử trước khi cách reactivation tại chỗ thay thế chúng.)
- H.264 **chỉ có trên macOS** (VideoToolbox) và vẫn đang hoàn thiện — bitrate và hành vi keyframe có thể chỉnh (ở trên), nhưng chưa có *encode* theo vùng thay đổi: mỗi frame là một lần encode toàn bộ (dirty rect chỉ dùng để canh thời điểm keyframe theo yêu cầu, không dùng để encode vùng con). Inter-prediction của chính H.264 vẫn giữ chi phí thấp cho các vùng không đổi.

### Chuyển đổi màu: scalar so với vImage

*(Chi tiết triển khai — bỏ qua trừ khi bạn đang đo CPU hoặc port encoder.)*

VideoToolbox, khi nhận nguồn BGRA, sẽ xuất YUV **video-range** (luma 16–235). `mstsc` đọc luma AVC420 là **full-range**, nên hình trông nhạt (xem mục **Màu** ở trên). Cách khắc phục là đưa cho VideoToolbox một buffer YUV vốn đã full-range, nghĩa là tự chuyển đổi màu BGRA → NV12 BT.709 full-range (`420f`), một lần cho mỗi frame capture, trên thread capture.

Việc chuyển đổi này tốn chi phí thật mỗi frame, nên nó được làm bằng **vImage** (framework Accelerate của Apple), chạy phép toán RGB→Y'CbCr trên các đơn vị vector của CPU (NEON trên Apple Silicon). Một bản triển khai scalar tham chiếu (vòng lặp Rust thông thường) cũng được giữ lại: nó là fallback cho frame nào vImage từ chối (ví dụ kích thước lẻ), là chuẩn đối chiếu để unit-test đường vImage, và là mốc so sánh bên dưới. Cả hai cho kết quả giống nhau (sai khác làm tròn trong ±1).

Chi phí đơn luồng mỗi frame, Apple M3 (`cargo test --release bench_nv12_full_range -- --ignored --nocapture`):

| Độ phân giải | scalar | vImage | nhanh hơn |
|---|---:|---:|---:|
| 1470×956 | 3.36 ms | 0.12 ms | ~29× |
| 1920×1080 | 4.98 ms | 0.16 ms | ~32× |
| 2560×1440 | 8.88 ms | 0.33 ms | ~27× |
| 3840×2160 (4K) | 20.0 ms | 0.84 ms | ~24× |

Ở 60fps, ngân sách mỗi frame là 16.67 ms. Đường scalar ổn ở 1080p (~30% một nhân) nhưng **vượt ngân sách ở 4K**, khi đó nó sẽ giới hạn tốc độ khung hình đạt được trước cả khi encoder chạy; vImage giữ việc chuyển đổi ở ~1% ngân sách trong mọi trường hợp, nên không bao giờ là nút thắt. Phần triển khai nằm trong `src/videotoolbox.rs` (`bgra_to_nv12_full_range_vimage`, với `bgra_to_nv12_full_range` là bản scalar tham chiếu).

[Thincast client]: https://thincast.com/en/products/client
