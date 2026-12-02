[English](../audit-log.md) | **Tiếng Việt**

# Đọc audit log của chillboizzrdp

> **chillboizzRDP không có sẵn SIEM.** App không gửi gì tới SIEM hay bất kỳ máy chủ nào khác. Thứ
> app cung cấp là **audit log**: chính các sự kiện đó, ghi vào một file JSON trên Mac khi bạn bật
> (`AUDIT_FILE=…` hoặc `CHILLBOIZZRDP_AUDIT_JSON=1` trong `config.env`). Muốn đưa vào SIEM, hãy cài
> bộ thu log của chính SIEM đó lên Mac (Vector, Fluent Bit, rsyslog, Splunk forwarder, Wazuh
> agent…) và trỏ nó vào file này.

chillboizzrdp ghi một **audit event** bảo mật cho mỗi bước trong vòng đời kết nối: ai
kết nối, guard có cho vào không, client có xác thực được không, và phiên kết thúc
ra sao. Trang này giải thích **ý nghĩa của từng event và từng trường, và cách đọc
chúng**. Để chuyển các event này ra khỏi máy vào SIEM/SOC (cấu hình collector,
luồng JSON), xem [`siem-forwarding.md`](siem-forwarding.md); các tùy chỉnh liên
quan nằm trong [`configuration.md`](configuration.md).

## Event nằm ở đâu, theo định dạng nào

Mỗi audit event là một bản ghi `tracing` trên target riêng **`chillboizzrdp::audit`**,
được ghi tới tối đa hai nơi:

- **Dạng người đọc** — luôn có trong log chính, `~/Library/Logs/chillboizzrdp.log`
  (logfmt: các cặp `key=value`). Lọc ra bằng:
  ```bash
  grep 'chillboizzrdp::audit' ~/Library/Logs/chillboizzrdp.log
  ```
- **JSON có cấu trúc** — mỗi dòng một object JSON, trong một file riêng tự
  xoay vòng, **chỉ khi bạn bật** bằng `--audit-file PATH` / `AUDIT_FILE` /
  `CHILLBOIZZRDP_AUDIT_JSON=1`. Đây là nguồn dành cho máy parse.

> **Hãy parse luồng JSON, không parse dòng logfmt.** Thứ tự trường và khoảng trắng
> của dòng dạng người đọc do formatter của `tracing` quyết định và không phải là
> cam kết ổn định; luồng JSON có phiên bản (`schema_version`) và là thứ công cụ
> nên dùng.

Cùng một event được ghi vào cả hai nơi, ví dụ một kết nối được chấp nhận:

```text
# logfmt (chillboizzrdp.log)
2026-07-10T18:22:04.117Z  INFO chillboizzrdp::audit: schema_version=1 chillboizzrdp_version="0.8.32" host="mac-studio" event="accept" src_ip=203.0.113.5 src_port=54132
```
```json
// JSON (--audit-file)
{"timestamp":"2026-07-10T18:22:04.117Z","level":"INFO","target":"chillboizzrdp::audit","schema_version":1,"chillboizzrdp_version":"0.8.32","host":"mac-studio","event":"accept","src_ip":"203.0.113.5","src_port":54132}
```

## Năm loại event

Thông thường mỗi kết nối TCP tương ứng với bốn event theo thứ tự —
**`accept` → `auth` → `fingerprint` → `disconnect`** — cộng thêm **`reject`** cho
những kết nối bị guard chặn *trước* khi bắt tay.

### `accept` — guard cho kết nối đi qua *(INFO)*
Phát ra ngay khi kết nối vượt qua auth guard trước bắt tay (kiểm tra rate limit
và lockout theo IP) và được chuyển cho tầng TLS/CredSSP. **Nó không có nghĩa là
client đã xác thực** — chỉ là client được phép thử. Mỗi kết nối được accept phải
có tiếp theo một `auth` và một `disconnect` cùng `(src_ip, src_port)`.

### `reject` — guard chặn trước mọi bắt tay *(WARN)*
Phát ra khi guard theo IP từ chối thẳng kết nối; kết nối bị bỏ mà không có TLS,
không có CredSSP, không có `accept`. `reason` cho biết lý do:

- **`reason="rate_limit"`** — quá nhiều lần thử kết nối từ IP này trong cửa sổ
  trượt (mặc định 10 / 60 s). `window_attempts` là số lần đã đếm.
- **`reason="source_not_allowed"`** — địa chỉ nguồn nằm ngoài `ALLOW_FROM`.
- **`reason="lockout"`** — IP này đang trong thời gian chờ tăng dần sau nhiều lần
  thất bại liên tiếp (mặc định: sau 5 lần liên tiếp, 30 s, nhân đôi tới tối đa
  15 phút). `retry_after_secs` là thời gian còn lại tới khi hết lockout.

Một `reject` mang **`src_ip` nhưng không có `src_port`** (quyết định theo IP, đưa
ra trước khi cổng có ý nghĩa) và **không có `accept` tương ứng** — hãy ghép các
reject theo `src_ip` + thời gian, không theo bộ định danh kết nối.

### `auth` — kết quả đăng nhập CredSSP/NLA *(INFO khi thành công, WARN khi thất bại)*
Phát ra **một lần mỗi kết nối**, ngay sau khi nâng cấp TLS, khi trao đổi thông tin
đăng nhập kết thúc. Đây là kết quả đăng nhập có giá trị quyết định:

- **`outcome="success"`** — thông tin đăng nhập của client khớp với tài khoản
  chillboizzrdp. *(INFO)*
- **`outcome="did_not_complete"`** — xác thực không hoàn tất. Phần lớn là do **sai
  username/password**, nhưng cũng bao gồm client hủy hộp thoại đăng nhập hoặc,
  hiếm hơn, lỗi truyền tải giữa chừng. `reason` là mô tả ngắn lỗi sspi (đã làm
  sạch, ≤200 ký tự, không bao giờ chứa thông tin đăng nhập) giúp phân biệt các
  trường hợp. *(WARN)*

Vì event này phát ra *sau* khi nâng cấp TLS, một trục trặc vô hại trước TLS (ví dụ
hộp thoại tin cậy chứng chỉ ở lần kết nối đầu của mstsc mở lại socket) xảy ra
**trước** thời điểm này và không bao giờ sinh ra một `auth` thất bại giả — kết nối
đó chỉ có `accept` và `disconnect`, **không có event `auth` ở giữa**, và chính
điều đó cho thấy nó chưa từng tới bước xác thực.

> **Phạm vi:** event `auth` được phát trên đường server một tiến trình. Xem
> `configuration.md`.

### `fingerprint` — RDP client nào đã kết nối *(INFO)*
Phát ra **một lần mỗi kết nối** khi trao đổi capability hoàn tất (sau `auth`;
không phát lại khi tái kích hoạt trong phiên, như đổi kích thước trực tiếp hay
blank recovery). Mang thông tin nhận dạng mà client khai báo trong lúc bắt tay:

- **`client_name`** — hostname của máy client (do client kiểm soát; đã làm sạch:
  loại bỏ ký tự điều khiển, giới hạn độ dài).
- **`rdp_version`** — phiên bản giao thức RDP được khai báo, dạng hex (ví dụ
  `0x80011` = RDP 10.12).
- **`client_build`** — số build mà client khai báo.
- **`platform`** — nền tảng hệ điều hành lấy từ General capability set của client.

**Đây là fingerprinting, không phải xác thực** — client có thể khai báo bất cứ gì.
Các dấu hiệu đã kiểm chứng thực tế để phân biệt client:

| Client | `client_build` | `platform` |
|---|---|---|
| **mstsc** (Windows thật) | build Windows thật (ví dụ `26100` = Win11 24H2, `22621` = 22H2) | `WINDOWS/WINDOWS_NT` |
| **Thincast** | `18363` (giá trị cố định tự khai — không phải build thật của máy) | `UNSPECIFIED/UNSPECIFIED` |
| Họ **FreeRDP** | `2600` (build XP viết cứng) | `UNIX/...` |
| **Windows App** (macOS/iOS/Android) | thay đổi | nền tảng của máy chạy nó |

Cách đọc: mstsc báo build *thật của máy* và nền tảng Windows; các client khác báo
build cố định/tự khai và (với họ FreeRDP, mà Thincast dựa trên) một nền tảng
không phải Windows hoặc không xác định. Dùng nó để phân loại "đây là client
nào?" — đừng bao giờ coi nó là tín hiệu tin cậy.

> **Phạm vi:** event `fingerprint` được phát trên đường server một tiến trình
> (giống `auth`).

### `disconnect` — kết nối đã kết thúc *(INFO)*
Phát ra khi kết nối đóng, kèm `duration_ms` (thời gian sống thực tế) và một
`outcome` mang tính heuristic:

- **`outcome="success"`** — client đã đăng nhập và phiên kết thúc sạch sẽ (đặt
  lại bộ đếm thất bại của IP).
- **`outcome="server_error"`** — client đã đăng nhập rồi phiên kết thúc với lỗi
  (đặt lại bộ đếm; không bao giờ tính là một lần vi phạm).
- **`outcome="client_closed"`** *(từ 1.2.2)* — client đã đăng nhập rồi phiên kết thúc vì
  phía client rời đi (đóng cửa sổ hoặc mất mạng: kết nối bị reset). Tính giống hệt
  `server_error`.
- **`outcome="failure"`** — kết nối gặp lỗi khi chưa đăng nhập, bất kể kéo dài bao
  lâu. Tính một lần vi phạm cho lockout.
- **`outcome="closed"`** — chưa đăng nhập và đóng sạch (một lượt quét cổng, một
  client bỏ cuộc). Không tính vi phạm, cũng không đặt lại bộ đếm.

> **`disconnect.outcome` là heuristic cho logic lockout, không phải kết quả đăng
> nhập.** Để biết "lần đăng nhập này có thành công không?", hãy đọc event
> **`auth`**. `disconnect.outcome="failure"` nghĩa là "lỗi khi chưa đăng nhập";
> `auth.outcome="did_not_complete"` nghĩa là "xác thực thực sự thất bại." Một lần
> đăng nhập thất bại của client đang cố chiếm một phiên đang chạy sẽ có `auth`
> thất bại (tính là lần vi phạm) và hoàn toàn không có `disconnect`.

## Tham chiếu các trường

| trường | kiểu | trên event | ý nghĩa |
|---|---|---|---|
| `timestamp` | string | tất cả | thời điểm ghi event theo RFC3339 UTC (chỉ JSON; logfmt hiện nó ở đầu dòng) |
| `level` | string | tất cả | `INFO`, hoặc `WARN` cho `reject` và `auth` thất bại |
| `target` | string | tất cả | luôn là `chillboizzrdp::audit` (khóa để grep) |
| `schema_version` | int | tất cả | phiên bản hợp đồng audit (`1`); chỉ tăng khi có thay đổi trường phá vỡ tương thích |
| `chillboizzrdp_version` | string | tất cả | bản build của server, ví dụ `0.8.32` |
| `host` | string | tất cả | hostname của server (collector thường cũng tự thêm) |
| `event` | string | tất cả | `accept` \| `reject` \| `auth` \| `fingerprint` \| `disconnect` |
| `src_ip` | string | tất cả | IP nguồn của client — khóa chính để ghép nối |
| `src_port` | int | accept, auth, fingerprint, disconnect | cổng nguồn của client — hoàn thiện bộ định danh mỗi kết nối. **Không có trên `reject`.** |
| `reason` | string | reject, auth (chỉ khi thất bại) | reject: `rate_limit` \| `lockout` \| `source_not_allowed` (ngoài `ALLOW_FROM`). auth: thông báo lỗi sspi đã làm sạch |
| `window_attempts` | int | reject (`rate_limit`) | số lần thử đếm được trong cửa sổ hiện tại |
| `retry_after_secs` | int | reject (`lockout`) | số giây tới khi hết lockout |
| `outcome` | string | auth, disconnect | auth: `success` \| `did_not_complete`. disconnect: `success` \| `failure` |
| `client_name` | string | fingerprint | hostname client khai báo (do client kiểm soát; đã làm sạch) |
| `rdp_version` | string | fingerprint | phiên bản giao thức RDP được khai báo, dạng hex |
| `client_build` | int | fingerprint | số build client khai báo |
| `platform` | string | fingerprint | nền tảng hệ điều hành từ General capset (do server định dạng) |
| `duration_ms` | int | disconnect | thời gian sống thực tế của kết nối, tính bằng mili giây |

**Ghép nối:** một `accept`, `auth` và `disconnect` của nó có chung
`(src_ip, src_port)`. Reject không có cổng và không có accept tương ứng — hãy gom
theo `src_ip`. Cổng nguồn tạm thời sẽ được tái sử dụng theo thời gian, nên hãy
giới hạn việc ghép nối trong một cửa sổ thời gian; một id tăng dần cho mỗi kết nối
có thể được thêm vào sau như một trường bổ sung.

## Đọc các mẫu thường gặp

**Phiên thành công bình thường**
```text
event="accept"      src_ip=203.0.113.5 src_port=54132
event="auth"        src_ip=203.0.113.5 src_port=54132 outcome="success"
event="fingerprint" src_ip=203.0.113.5 src_port=54132 client_name="GENMACWIN" client_build=26100 platform="WINDOWS/WINDOWS_NT"
event="disconnect"  src_ip=203.0.113.5 src_port=54132 duration_ms=216913 outcome="success"
```
Được cho vào → xác thực → nhận dạng là mstsc thật → phiên sạch kéo dài vài phút.
Đây là mốc chuẩn.

**Một lần sai mật khẩu**
```text
event="accept"     src_ip=203.0.113.9 src_port=51020
event="auth"       src_ip=203.0.113.9 src_port=51020 outcome="did_not_complete" reason="logon denied"  (WARN)
event="disconnect" src_ip=203.0.113.9 src_port=51020 duration_ms=850 outcome="failure"
```
Một lần đăng nhập sai: WARN của `auth` là tín hiệu quyết định; `disconnect`
`failure` nhanh là thứ bộ đếm lockout theo dõi.

**Brute force / password spray → lockout**
```text
… five (or more) accept → auth did_not_complete → disconnect failure cycles from 203.0.113.9 …
event="reject" reason="lockout" src_ip=203.0.113.9 retry_after_secs=30   (WARN)
event="reject" reason="lockout" src_ip=203.0.113.9 retry_after_secs=60   (WARN)   ← escalating
```
Sau khi vượt ngưỡng, guard ngừng chuyển IP đó cho tầng xử lý; mỗi lần thử tiếp
theo là một `reject` với `retry_after_secs` nhân đôi. Một loạt thử nhanh hơn cửa
sổ sẽ hiện `reason="rate_limit"` kèm `window_attempts`.

**Trục trặc vô hại của client (ví dụ hộp thoại chứng chỉ của mstsc)**
```text
event="accept"     src_ip=203.0.113.5 src_port=54120
event="disconnect" src_ip=203.0.113.5 src_port=54120 duration_ms=140 outcome="failure"
event="accept"     src_ip=203.0.113.5 src_port=54121
event="auth"       src_ip=203.0.113.5 src_port=54121 outcome="success"
event="disconnect" src_ip=203.0.113.5 src_port=54121 outcome="success"
```
Kết nối đầu kết thúc **trước** `auth` (không có event `auth`) — nó chưa từng tới
bước xác thực, nên không phải là đăng nhập thất bại. Một lần thất bại nhanh như
vậy không bao giờ khóa ai (ngưỡng tính theo số lần thất bại liên tiếp, và phiên
sạch kế tiếp sẽ đặt lại bộ đếm).

**Loopback** — `127.0.0.1` / `::1` được miễn các biện pháp chặn của guard nhưng
**vẫn được audit**, nên bạn sẽ thấy `accept`/`auth`/`disconnect` cho các kết nối
cục bộ (dev, `--skip-auth`). Đây là kết nối cục bộ, không phải đăng nhập từ xa;
hãy lọc bỏ hoặc coi chúng là tín hiệu thấp trong SOC.

## Những điểm dễ đọc sai

- **Không thấy audit event nào?** Audit handler chỉ tồn tại khi connection guard
  được bật. `CHILLBOIZZRDP_CONN_GUARD=0` tắt toàn bộ hệ thống con — kể cả audit —
  ngay cả khi có `CHILLBOIZZRDP_AUDIT_LOG=1`. Để giữ audit mà tắt *cơ chế chặn*,
  hãy để `CHILLBOIZZRDP_CONN_GUARD` bật và đặt các ngưỡng về 0
  (`CHILLBOIZZRDP_GUARD_RL_MAX=0`, `CHILLBOIZZRDP_GUARD_FAIL_THRESHOLD=0`).
- **`did_not_complete` ≠ lúc nào cũng là "sai mật khẩu."** Phần lớn là do sai
  thông tin đăng nhập, nhưng chuỗi `reason` mới cho biết đó là logon-denied, client
  hủy hay reset kết nối. Đừng cảnh báo chỉ dựa trên số lượng mà không đọc nó.
- **Khối lượng có giới hạn.** Kết nối bị reject không bao giờ tới tầng xử lý, nên
  số lần thử được accept của kẻ brute force bị lockout chặn trần, và file audit tự
  xoay vòng — luồng không thể phình to mất kiểm soát khi bị tấn công.
- **`chillboizzrdp_version` / `schema_version`** giúp bạn cố định quy tắc phát hiện
  qua các lần nâng cấp; hãy dựa cảnh báo vào `schema_version` để một trường bổ
  sung không bao giờ làm hỏng parser.

## Kiểm tra cục bộ

`scripts/test-audit-log.sh` chạy thử toàn bộ
luồng từ đầu tới cuối mà không cần mật khẩu thật hay GUI: nó khởi động một
chillboizzrdp trên loopback (`--skip-auth` với một thông tin đăng nhập dùng một
lần), thực hiện một kết nối `sdl-freerdp +auth-only` đúng mật khẩu và một kết nối
sai mật khẩu, rồi kiểm tra luồng audit JSON đã ghi `auth` `success` /
`did_not_complete` (với `reason` sạch) cùng việc ghép nối `accept`/`disconnect`.
Cần `sdl-freerdp` (`brew install
freerdp`); exit 0 = đạt.

## Xem thêm
- [`siem-forwarding.md`](siem-forwarding.md) — chuyển luồng JSON tới SIEM (Vector / Fluent Bit / rsyslog).
- [`siem-tutorial.md`](siem-tutorial.md) — hướng dẫn chạy được từ đầu tới cuối: SIEM OpenSearch trên máy Mac của bạn phát hiện brute force RDP.
- [`configuration.md`](configuration.md) — `--audit-file`, `CHILLBOIZZRDP_AUDIT_*` và các ngưỡng của connection guard.
