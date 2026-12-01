[English](../siem-forwarding.md) | **Tiếng Việt**

# Chuyển tiếp sang SIEM / SOC — luồng audit JSON

> **chillboizzRDP không có sẵn SIEM.** App không gửi gì tới SIEM hay bất kỳ máy chủ nào khác. Thứ
> app cung cấp là **audit log**: chính các sự kiện đó, ghi vào một file JSON trên Mac khi bạn bật
> (`AUDIT_FILE=…` hoặc `CHILLBOIZZRDP_AUDIT_JSON=1` trong `config.env`). Muốn đưa vào SIEM, hãy cài
> bộ thu log của chính SIEM đó lên Mac (Vector, Fluent Bit, rsyslog, Splunk forwarder, Wazuh
> agent…) và trỏ nó vào file này.

chillboizzrdp ghi các sự kiện liên quan đến bảo mật (kết nối **accept / reject / auth / fingerprint /
disconnect**, kèm IP+port nguồn, lý do và kết quả) vào một tracing target riêng là `chillboizzrdp::audit`. Trỏ
`--audit-file` tới một file thì các sự kiện đó được ghi thêm dưới dạng **mỗi dòng một đối tượng
JSON** — một hợp đồng ổn định, có đánh phiên bản, để log collector tail và chuyển tiếp sang SIEM.

> Ý **nghĩa** của từng sự kiện và trường, cùng cách đọc chúng (mẫu của một
> phiên bình thường, một lần sai mật khẩu, một lần khóa do brute-force, v.v.), xem
> tài liệu đi kèm [`audit-log.md`](audit-log.md). Trang này nói về việc đưa luồng
> log ra khỏi máy.
>
> Muốn một ví dụ end-to-end chạy được ngay? [`siem-tutorial.md`](siem-tutorial.md) dựng một
> SIEM mã nguồn mở thật (OpenSearch) trên máy Mac của bạn và phát hiện một cuộc brute-force RDP nhắm vào chillboizzrdp,
> chỉ cần copy-paste, khoảng 15 phút.

chillboizzrdp cố ý **không** tự nói giao thức syslog qua mạng. Đưa log ra khỏi máy một cách tin cậy
(TLS, buffer, kết nối lại, backpressure) là bài toán đã được các collector agent giải quyết; một
RDP server phần mềm không nên tự cài lại nó trên đường xử lý nóng. Hơn nữa macOS cũng không có
daemon syslog qua mạng chính thức — unified logging đã thay thế `syslogd` — nên cách
tích hợp được hỗ trợ là: **chillboizzrdp → file JSON → collector agent → SIEM.**

## Bật tính năng

Mặc định tắt. Bật bằng một trong hai cách (cả hai đều opt-in; khi tắt, đường chạy bình thường
giữ nguyên từng byte):

```bash
# Explicit path (CLI, config.env AUDIT_FILE=, or LaunchAgent EnvironmentVariables):
chillboizzrdp --audit-file ~/Library/Logs/chillboizzrdp-audit.log …

# Or flip the switch to use the default <log-dir>/chillboizzrdp-audit.log:
CHILLBOIZZRDP_AUDIT_JSON=1 chillboizzrdp …
```

Các tùy chỉnh:

| tùy chỉnh | mặc định | ý nghĩa |
|---|---|---|
| `--audit-file PATH` / `AUDIT_FILE` | (tắt) | ghi các dòng audit JSON vào PATH |
| `CHILLBOIZZRDP_AUDIT_JSON=1` | tắt | bật tại đường dẫn mặc định `<log-dir-or-~/Library/Logs>/chillboizzrdp-audit.log` |
| `CHILLBOIZZRDP_AUDIT_LOG` / `AUDIT_LOG` | bật | quyết định sự kiện audit có được phát ra **hay không** (cả hai nơi ghi) |
| `CHILLBOIZZRDP_AUDIT_LOG_MAX_BYTES` | 10 MiB | kích thước xoay vòng file audit |
| `CHILLBOIZZRDP_AUDIT_LOG_MAX_FILES` | 5 | số file lưu trữ của file audit |

Lưu ý:
- Các dòng audit dạng dễ đọc vẫn xuất hiện trong `chillboizzrdp.log` (logfmt) như cũ — file JSON
  là nơi ghi **bổ sung**, không phải chuyển chỗ.
- Luồng JSON được phát ra **độc lập với `RUST_LOG`** (một bộ lọc theo từng layer cố định target
  `chillboizzrdp::audit` ở mức `INFO`), nên nâng mức log vận hành lên `warn` không bao giờ
  làm mất sự kiện bảo mật.
- File tự xoay vòng (tên file đang ghi cố định là `chillboizzrdp-audit.log`, file lưu trữ `.1`, `.2`, …), nên
  collector luôn tail cùng một đường dẫn.
- **Loopback được miễn** khỏi auth guard, và sự kiện audit được ghi cho các peer thật (không phải loopback)
  — tức là luồng này chỉ có ý nghĩa khi `--bind` mở server ra ngoài loopback.

## Schema (v1)

Mỗi dòng một đối tượng JSON. `schema_version` cố định hợp đồng — nó chỉ tăng khi có thay đổi trường
**phá vỡ tương thích** (đổi tên/xóa/đổi ngữ nghĩa), không bao giờ tăng khi chỉ thêm trường, nên các quy tắc
phát hiện/phân tích có thể dựa vào nó một cách an toàn.

Các trường chung của các sự kiện (sự kiện nào cũng có, trừ chỗ dòng `src_port` ghi chú khác):

| trường | kiểu | ghi chú |
|---|---|---|
| `timestamp` | string | RFC3339 UTC |
| `level` | string | `INFO` (accept/disconnect, auth thành công) hoặc `WARN` (reject, auth thất bại) |
| `target` | string | luôn là `chillboizzrdp::audit` |
| `schema_version` | int | `1` |
| `chillboizzrdp_version` | string | ví dụ `0.8.32` |
| `host` | string | hostname của server (collector thường cũng tự thêm hostname của nó) |
| `event` | string | `accept` \| `reject` \| `auth` \| `fingerprint` \| `disconnect` |
| `src_ip` | string | IP của peer — khóa tương quan |
| `src_port` | int | port nguồn của peer — khóa tương quan (có trên `accept`/`auth`/`disconnect`; **không có trên `reject`**, vì đó là quyết định theo từng IP) |

Theo từng sự kiện:

| sự kiện | trường bổ sung |
|---|---|
| `accept` | — |
| `reject` | `reason` (`rate_limit` \| `lockout`), và `window_attempts` **hoặc** `retry_after_secs` |
| `auth` | `outcome` (`success` \| `did_not_complete`), và `reason` (chỉ có khi `did_not_complete`) |
| `fingerprint` | `client_name`, `rdp_version`, `client_build`, `platform` (RDP client nào đã kết nối — chỉ để tham khảo, không phải tín hiệu tin cậy) |
| `disconnect` | `duration_ms`, `outcome` (`success` \| `failure`) |

Sự kiện `auth` là kết luận đăng nhập CredSSP/NLA tường minh, phát ra một lần khi quá trình trao đổi
kết thúc: `success` = thông tin đăng nhập của client hợp lệ; `did_not_complete` = xác thực không
hoàn tất (phần lớn do sai mật khẩu, nhưng cũng có thể do client hủy hoặc hiếm khi là lỗi truyền tải
giữa chừng — `reason`, một mô tả lỗi sspi ngắn, giúp phân biệt và không bao giờ chứa
thông tin đăng nhập; nó đã được loại bỏ ký tự điều khiển và giới hạn độ dài, nên luôn là một token
an toàn trên một dòng — không có rủi ro log injection ở cả hai nơi ghi). Cách này tốt hơn hẳn việc suy ra kết luận từ heuristic thời lượng
của `disconnect`. **Lưu ý của v1:** sự kiện không mang username mà client *đã thử* (chillboizzrdp xác thực một
thông tin đăng nhập cố định — đưa username đã thử ra là một trường bổ sung có thể có trong tương lai).

**Tương quan:** một `accept`, `auth` của nó và `disconnect` tương ứng có chung bộ
`(src_ip, src_port)`. (Port tạm có thể bị dùng lại theo thời gian; một id tăng dần
cho mỗi kết nối là một trường bổ sung có thể có trong tương lai.)

### Các dòng ví dụ

```json
{"timestamp":"2026-07-10T18:22:04.117Z","level":"INFO","target":"chillboizzrdp::audit","schema_version":1,"chillboizzrdp_version":"0.8.32","host":"mac-studio","event":"accept","src_ip":"203.0.113.5","src_port":54132}
{"timestamp":"2026-07-10T18:22:04.402Z","level":"INFO","target":"chillboizzrdp::audit","schema_version":1,"chillboizzrdp_version":"0.8.32","host":"mac-studio","event":"auth","src_ip":"203.0.113.5","src_port":54132,"outcome":"success"}
{"timestamp":"2026-07-10T18:22:04.451Z","level":"INFO","target":"chillboizzrdp::audit","schema_version":1,"chillboizzrdp_version":"0.8.32","host":"mac-studio","event":"fingerprint","src_ip":"203.0.113.5","src_port":54132,"client_name":"GENMACWIN","rdp_version":"0x80011","client_build":26100,"platform":"WINDOWS/WINDOWS_NT"}
{"timestamp":"2026-07-10T18:22:09.882Z","level":"WARN","target":"chillboizzrdp::audit","schema_version":1,"chillboizzrdp_version":"0.8.32","host":"mac-studio","event":"reject","reason":"lockout","src_ip":"203.0.113.9","retry_after_secs":240}
{"timestamp":"2026-07-10T18:25:41.030Z","level":"INFO","target":"chillboizzrdp::audit","schema_version":1,"chillboizzrdp_version":"0.8.32","host":"mac-studio","event":"disconnect","src_ip":"203.0.113.5","src_port":54132,"duration_ms":216913,"outcome":"success"}
```

## Chuyển tiếp bằng collector

Agent nào tail được file cũng dùng được. Ví dụ (điền sink và TLS của SIEM của bạn):

### Vector

```toml
[sources.chillboizzrdp_audit]
type = "file"
include = ["/Users/<you>/Library/Logs/chillboizzrdp-audit.log"]
read_from = "beginning"

[transforms.chillboizzrdp_parse]
type = "remap"
inputs = ["chillboizzrdp_audit"]
source = '. = parse_json!(.message)'

# Example sink: Splunk HEC (swap for elasticsearch / datadog_logs / loki / syslog).
[sinks.siem]
type = "splunk_hec_logs"
inputs = ["chillboizzrdp_parse"]
endpoint = "https://splunk.example.com:8088"
default_token = "${SPLUNK_HEC_TOKEN}"
[sinks.siem.tls]
verify_certificate = true
```

### Fluent Bit

```ini
[INPUT]
    Name        tail
    Path        /Users/<you>/Library/Logs/chillboizzrdp-audit.log
    Tag         chillboizzrdp.audit
    Parser      json
    Refresh_Interval 5

[OUTPUT]
    Name        splunk
    Match       chillboizzrdp.audit
    Host        splunk.example.com
    Port        8088
    Splunk_Token ${SPLUNK_HEC_TOKEN}
    TLS         On
```
(`parsers.conf`: một mục `[PARSER] Name json / Format json / Time_Key timestamp`.)

### rsyslog (cho nơi cần đúng giao thức truyền syslog)

```
module(load="imfile")
input(type="imfile"
      File="/Users/<you>/Library/Logs/chillboizzrdp-audit.log"
      Tag="chillboizzrdp-audit"
      ruleset="chillboizzrdp_fwd")

ruleset(name="chillboizzrdp_fwd") {
    # $msg already IS the JSON object; forward as RFC5424 to the SIEM over TLS.
    action(type="omfwd" target="siem.example.com" port="6514" protocol="tcp"
           StreamDriver="gtls" StreamDriverMode="1" StreamDriverAuthMode="x509/name")
}
```

Lưu ý cho macOS: Apple không kèm rsyslog; nếu chọn cách này, cài qua Homebrew.
Trên Mac, Vector/Fluent Bit là lựa chọn ít rắc rối hơn.

## SOC nhận được gì hôm nay, và có thể thêm gì

Đang phát ra: kết nối accept, reject (rate-limit / lockout, kèm retry-after), kết luận **auth**
CredSSP/NLA tường minh (success / did-not-complete + reason), và disconnect (thời lượng +
kết quả success/failure). Đó là telemetry xác thực cốt lõi của một RDP server.

Các bước tiếp theo tự nhiên (mỗi cái chỉ là một dòng `tracing::info!(target: "chillboizzrdp::audit", …)` khi
schema và nơi ghi đã có, đều là bổ sung — không tăng `schema_version`): nạp chứng chỉ TLS / cảnh báo hết hạn,
lần khởi động lại của health-watchdog, những tính năng chuyển hướng đang bật lúc khởi động (ổ đĩa / smart card /
USB — chúng mở rộng bề mặt tin cậy), và một sự kiện bắt đầu phiên tường minh. Một bộ phát
RFC5424/CEF-over-TLS gốc bên trong chillboizzrdp là lựa chọn được cố ý hoãn lại, dành cho các triển khai
thực sự không thể chạy collector.
