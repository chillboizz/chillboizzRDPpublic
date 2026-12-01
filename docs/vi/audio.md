[English](../audio.md) | **Tiếng Việt**

# Âm thanh: RDPSND, AAC, tắt tiếng khi thu nhỏ, và microphone

Cách âm thanh hệ thống đến được client, đường nén AAC (tuỳ chọn bật), và
cách xử lý khi thu nhỏ / quay lại cửa sổ.

Âm thanh hệ thống đi qua kênh ảo RDPSND dưới dạng PCM stereo 16-bit ở **44.1 kHz**. ScreenCaptureKit chỉ hỗ trợ 8 / 16 / 24 / 48 kHz, nên vòng lặp thu âm thu ở 48 kHz rồi resample xuống 44.1 bằng [`rubato`](https://github.com/HEnquist/rubato) trước khi gửi. Đầu ra 44.1 kHz là yếu tố quan trọng theo thực nghiệm — trước đây gửi 48 kHz làm mstsc bị dồn tồn đọng nhiều giây, và chuyển sang 44.1 đã khắc phục (cơ chế chính xác là hiệu ứng nhịp gửi / tính toán tốc độ; dù sao Windows cũng resample luồng shared-mode về định dạng mix của thiết bị). Một bộ đếm thế hệ (generation counter) trên audio factory đảm bảo khi client kết nối lại sẽ không còn vòng lặp thu âm thứ hai cùng đổ dữ liệu vào kênh. Bản `ironrdp-server` đi kèm có một bản vá giúp `dispatch_server_events` giữ lại các wave *mới nhất* trong hàng đợi khi tràn ở mỗi lô, thay vì giữ các wave cũ nhất — nếu không, chỉ một lần khựng mã hoá video cũng sẽ để lại độ trễ âm thanh vĩnh viễn cho cả phiên.

Vòng lặp thu âm cũng **tự phục hồi khi luồng âm thanh SCK chết**: trong một phiên dài, ScreenCaptureKit có thể ngừng gửi mẫu hoặc tạm thời không khởi động được, trước đây khiến kết nối im lặng suốt phần còn lại của phiên (video là luồng riêng nên vẫn chạy). Giờ vòng lặp sẽ dựng lại `SCStream` âm thanh với backoff theo cấp số nhân có giới hạn (250 ms → 5 s), cả khi khởi động lỗi lẫn khi luồng kết thúc giữa chừng, và đặt lại backoff khi có mẫu đến; cơ chế generation vẫn loại bỏ nó khi kết nối lại, nên không có chuyện thu âm hai lần.

**Nén AAC** (tuỳ chọn bật, `--enable-aac`). Mặc định âm thanh là PCM không nén (~1.4 Mbit/s). Thêm `--enable-aac` để mã hoá thành **AAC-LC** qua RDPSND (`WAVE_FORMAT_AAC_MS`, mặc định ~128 kbps — nhỏ hơn khoảng 11 lần), rất có ích qua WAN hoặc đường truyền hạn chế. Bộ mã hoá là AudioToolbox (AAC-LC phần mềm); payload trên đường truyền là các access unit AAC thô. Server quảng bá AAC trước PCM, nên client giải mã được (mstsc, Microsoft Remote Desktop / Windows App, FreeRDP được build có AAC) sẽ tự động chọn AAC, còn client không hỗ trợ thì chuyển về PCM một cách trong suốt. Tính năng này tắt mặc định vì AAC thêm ~40–50 ms độ trễ khởi động bộ mã hoá — trên LAN, PCM không thêm độ trễ nên là lựa chọn mặc định tốt hơn. Chỉnh bitrate bằng `--aac-bitrate` (mặc định `128000`; `96000` tiết kiệm băng thông nhất, `192000` gần như không nghe ra khác biệt với nhạc).

**Tắt tiếng khi thu nhỏ** (bật mặc định, tắt bằng `--no-mute-on-minimize`). Khi client thu nhỏ cửa sổ, nó gửi PDU chuẩn `SuppressOutput { None }`; server ngừng gửi cả khung hình video EGFX lẫn wave RDPSND cho đến khi client quay lại (`RefreshRectangle` / `SuppressOutput { Some(rect) }`). Nếu không có cơ chế này, trong lúc thu nhỏ lâu mstsc sẽ tích tụ một lượng tồn đọng khung hình video + wave âm thanh mà nó phải xử lý hết khi quay lại, gây vài giây không nhận input, âm thanh lệch và video tua nhanh để đuổi kịp. Khi bật, bạn chỉ bị ngắt tiếng một chút khi quay lại và âm thanh + video tiếp tục đồng bộ. Cả hai cổng đều có debounce (1 s) để những lần `SuppressOutput` chập chờn mà mstsc phát ra khi đường truyền chịu tải (ví dụ khi đang chạy `cargo build` nặng trên máy) không làm bật/tắt tiếng liên tục gây giật. Thêm `--no-mute-on-minimize` nếu bạn thực sự muốn âm thanh vẫn phát khi cửa sổ client bị thu nhỏ — chấp nhận rằng âm thanh sẽ bị lệch đúng bằng khoảng thời gian đã thu nhỏ.

## Chuyển hướng microphone (thử nghiệm)

Chiều ngược lại: **microphone của client trở thành một thiết bị đầu vào thật trên
Mac**, tên là "chillboizzrdp Microphone", mà Zoom, FaceTime, QuickTime và Teams có thể
thu âm từ đó. Tắt mặc định; bật bằng `--enable-microphone-redirection`
(config `ENABLE_MICROPHONE_REDIRECTION=1`, hoặc công tắc Settings →
Media → Microphone trong controller).

**Cài đặt một lần:** cài driver "chillboizzrdp Microphone" từ controller trên thanh
menu — Settings → Media → Microphone → **Install chillboizzrdp
Microphone…**. Nó hỏi mật khẩu quản trị và khởi động lại Core Audio,
làm âm thanh bị ngắt trong chốc lát. Cũng tại đó sẽ hiện khi bản chillboizzrdp mới hơn đi kèm
driver mới hơn (**Update…**) và nút gỡ bỏ (**Remove…**). Nếu không dùng controller,
chạy `/Applications/chillboizzrdp.app/Contents/Resources/install-audio-plugin.sh`.

**Trên client:** mstsc → Local Resources → Remote audio → Settings →
**Record from this computer** (thu âm từ máy này), đặt trước khi kết nối. FreeRDP: `/microphone`.

**Kết quả mong đợi:** thiết bị mang âm thanh của client với độ trễ khoảng 100 ms,
và trả về im lặng khi không có phiên nào đang truyền. Sau khi mạng bị khựng,
nó nhảy tới để bắt kịp thay vì phát âm thanh trễ, nên có thể nghe một tiếng tách ngắn.

**Giới hạn:**
- **Các tài khoản người dùng khác trên Mac này có thể nghe lén** khi một phiên đang
  truyền. Họ không thể chèn âm thanh vào, và không có gì được giữ lại sau khi phiên kết thúc.
  Trên Mac có nhiều tài khoản người dùng, hãy coi một mic đang được chuyển hướng là họ có thể
  nghe được. (Lý do: `docs/macos-gotchas.md`, mục 5.)
- **Hiện chỉ hỗ trợ 44.1 kHz** (PCM 16-bit). mstsc có hỗ trợ. Client không hỗ trợ
  sẽ không có mic, và chillboizzrdp ghi log lý do.

**Gỡ lỗi:** `MIC_DUMP=1` trong `config.env` (env `CHILLBOIZZRDP_MIC_DUMP=1`) ghi
âm thanh nhận được ra một file WAV trong `$TMPDIR` thay vì đưa vào thiết bị —
phát lại file đó để kiểm tra client thực sự đã gửi gì.
