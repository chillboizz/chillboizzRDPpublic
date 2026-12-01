[English](../siem-tutorial.md) | **Tiếng Việt**

# Hướng dẫn: chuyển tiếp luồng audit của chillboizzrdp sang SIEM (OpenSearch, hoặc Grafana + Loki nhẹ hơn)

> **chillboizzRDP không có sẵn SIEM.** App không gửi gì tới SIEM hay bất kỳ máy chủ nào khác. Thứ
> app cung cấp là **audit log**: chính các sự kiện đó, ghi vào một file JSON trên Mac khi bạn bật
> (`AUDIT_FILE=…` hoặc `CHILLBOIZZRDP_AUDIT_JSON=1` trong `config.env`). Muốn đưa vào SIEM, hãy cài
> bộ thu log của chính SIEM đó lên Mac (Vector, Fluent Bit, rsyslog, Splunk forwarder, Wazuh
> agent…) và trỏ nó vào file này.

Một hướng dẫn đầy đủ, chỉ cần copy-paste, dựng một SIEM mã nguồn mở thật trên máy Mac của bạn và
phát hiện một cuộc brute-force RDP nhắm vào chillboizzrdp — từ đầu đến cuối, trong khoảng 15 phút.

Đường chính dùng **[OpenSearch]** + **OpenSearch Dashboards** (bản fork Apache-2.0 của
Elasticsearch / Kibana). OpenSearch có sẵn plugin **Security Analytics** — một
SIEM thực thụ với detection rule dựa trên Sigma, finding và alert — nên đây là "chuyển tiếp sang SIEM",
không chỉ là "đẩy log vào một ô tìm kiếm". Mọi thứ ở đây đều miễn phí, tự host và chạy trên một
chiếc laptop.

> **Muốn máy nhẹ hơn?** Một **[biến thể Grafana + Loki](#phương-án-nhẹ-hơn-grafana--loki)** đầy đủ
> (RAM chỉ ≈⅓–½, LogQL + Grafana Alerting) nằm ở cuối — nó dùng lại Bước 1 và chỉ thay
> backend. Cả hai biến thể đều đã được kiểm chứng end-to-end trên stack thật.

```
 chillboizzrdp  ──(--audit-file)──▶  ~/Library/Logs/chillboizzrdp-audit.log
                                          │
                                     Fluent Bit (tail)          ← the collector
                                          │  HTTPS
                                          ▼
                                   OpenSearch  :9200            ← store + Security Analytics (the SIEM)
                                          │
                                          ▼
                           OpenSearch Dashboards  :5601         ← search, detectors, findings
```

Đây là pipeline trong [`siem-forwarding.md`](siem-forwarding.md) được làm cụ thể. Để hiểu
mỗi sự kiện và trường **có nghĩa gì**, hãy mở sẵn [`audit-log.md`](audit-log.md) bên cạnh.

> **Cấu hình demo, không phải production.** Hướng dẫn này dùng một node OpenSearch duy nhất, TLS tự ký
> và mật khẩu admin dùng một lần, để chạy được trên một máy mà không cần thiết lập gì bên ngoài. Phần
> [Gia cố cho môi trường production](#gia-cố-cho-môi-trường-production) ở cuối nói rõ cần
> thay đổi gì trước khi pipeline này chạm vào lưu lượng thật. **Đừng chạy nguyên cấu hình demo trên bất cứ máy nào ngoài
> máy lab.**

## Yêu cầu trước

- **Docker Desktop** (cho OpenSearch + Dashboards). Khoảng 2 GB RAM trống cho stack.
- **Fluent Bit** — log collector: `brew install fluent-bit`.
- **chillboizzrdp** — bản build có `--audit-file` (v0.8.33+): `cargo build --release`.
- **sdl-freerdp** (để tạo kết nối thử): `brew install freerdp`.
- macOS. Thay `YOU` bằng username của bạn (`whoami`) ở mọi chỗ nó xuất hiện bên dưới.

---

## Bước 1 — bật luồng audit JSON của chillboizzrdp

Chạy chillboizzrdp trên **loopback** với luồng audit trỏ tới một đường dẫn cố định. Loopback được miễn
khỏi auth *guard* (nên vòng lặp sai mật khẩu không khóa bạn giữa chừng), nhưng vẫn
phát ra các sự kiện audit `accept` / `auth` / `disconnect` — đúng thứ ta muốn
chuyển tiếp. `--skip-auth` vẫn khiến CredSSP xác thực với `--username` /
`--password` dùng một lần, nên sai mật khẩu sẽ tạo ra một lần `auth` thất bại thật.

```bash
mkdir -p ~/Library/Logs
./target/release/chillboizzrdp \
  --bind 127.0.0.1:3390 --skip-auth --allow-sleep \
  --username audittest --password 's3cret-good' \
  --audit-file ~/Library/Logs/chillboizzrdp-audit.log
```

Để nó chạy trong terminal này. Ở terminal thứ hai, kiểm tra rằng file đã được ghi:

```bash
sdl-freerdp /v:127.0.0.1:3390 /u:audittest /p:'s3cret-good' /cert:ignore +auth-only /log-level:ERROR
tail -n 3 ~/Library/Logs/chillboizzrdp-audit.log
```

Bạn sẽ thấy các dòng JSON như:

```json
{"timestamp":"2026-07-10T18:22:04.117Z","level":"INFO","target":"chillboizzrdp::audit","schema_version":1,"chillboizzrdp_version":"0.8.33","host":"your-mac","event":"accept","src_ip":"127.0.0.1","src_port":54132}
{"timestamp":"2026-07-10T18:22:04.402Z","level":"INFO","target":"chillboizzrdp::audit","schema_version":1,"chillboizzrdp_version":"0.8.33","host":"your-mac","event":"auth","src_ip":"127.0.0.1","src_port":54132,"outcome":"success"}
```

> `+auth-only` chỉ chạy phần trao đổi CredSSP rồi thoát — không mở cửa sổ. Mỗi lần gọi nó tạo hai kết nối
> TCP (một lần thăm dò trước NLA + kết nối NLA), nên bạn sẽ thấy thêm một cặp
> `accept`/`disconnect` không có sự kiện `auth`. Điều đó bình thường; bỏ qua.

---

## Bước 2 — dựng OpenSearch + Dashboards

Tạo thư mục làm việc và đặt vào một file compose:

```bash
mkdir -p ~/chillboizzrdp-siem && cd ~/chillboizzrdp-siem
```

`~/chillboizzrdp-siem/docker-compose.yml`:

```yaml
services:
  opensearch:
    image: opensearchproject/opensearch:2.17.1
    container_name: chillboizzrdp-opensearch
    environment:
      - discovery.type=single-node
      - bootstrap.memory_lock=true
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m"
      # Demo-only credential. Must satisfy OpenSearch's strong-password policy.
      - OPENSEARCH_INITIAL_ADMIN_PASSWORD=ChillboizzrdpSiem!2026
    ulimits:
      memlock: { soft: -1, hard: -1 }
      nofile:  { soft: 65536, hard: 65536 }
    ports:
      - "9200:9200"
    networks: [siem]

  dashboards:
    image: opensearchproject/opensearch-dashboards:2.17.1
    container_name: chillboizzrdp-dashboards
    environment:
      - 'OPENSEARCH_HOSTS=["https://opensearch:9200"]'
    ports:
      - "5601:5601"
    depends_on: [opensearch]
    networks: [siem]

networks:
  siem:
```

Khởi động:

```bash
docker compose up -d
```

Lần chạy đầu OpenSearch mất khoảng 60–90 giây để lên trạng thái green. Kiểm tra (TLS tự ký, nên dùng `-k`):

```bash
curl -sk -u admin:'ChillboizzrdpSiem!2026' https://localhost:9200/_cluster/health | python3 -m json.tool
```

Chờ đến khi thấy `"status": "green"` hoặc `"yellow"` (yellow là ổn với một node). Dashboards sẽ
có tại **http://localhost:5601** ngay sau đó — đăng nhập bằng `admin` / `ChillboizzrdpSiem!2026`.

---

## Bước 3 — gửi sự kiện bằng Fluent Bit

Fluent Bit tail file log gốc và ghi mỗi dòng JSON thành một document OpenSearch. Hãy chạy
nó **trực tiếp trên máy** (qua brew) thay vì trong container — tail một file trên máy từ tiến trình trên máy
nhận thông báo thay đổi file ổn định, còn tail một file macOS được bind-mount từ bên trong
container thì chập chờn.

`~/chillboizzrdp-siem/parsers.conf`:

```ini
[PARSER]
    Name        chillboizzrdp_json
    Format      json
    Time_Key    timestamp
    Time_Format %Y-%m-%dT%H:%M:%S.%L%z
```

`~/chillboizzrdp-siem/fluent-bit.conf` (thay `YOU`):

```ini
[SERVICE]
    Flush        1
    Log_Level    info
    Parsers_File parsers.conf

[INPUT]
    Name             tail
    Path             /Users/YOU/Library/Logs/chillboizzrdp-audit.log
    Tag              chillboizzrdp.audit
    Parser           chillboizzrdp_json
    Read_from_Head   true
    Refresh_Interval 5

[OUTPUT]
    Name               opensearch
    Match              chillboizzrdp.audit
    Host               localhost
    Port               9200
    HTTP_User          admin
    HTTP_Passwd        ChillboizzrdpSiem!2026
    TLS                On
    TLS.Verify         Off
    Index              chillboizzrdp-audit
    Suppress_Type_Name On
```

Chạy nó (để trong một terminal riêng):

```bash
cd ~/chillboizzrdp-siem && fluent-bit -c fluent-bit.conf
```

Xác nhận các document đã vào:

```bash
curl -sk -u admin:'ChillboizzrdpSiem!2026' 'https://localhost:9200/chillboizzrdp-audit/_count?pretty'
```

`count` phải khác 0 và tăng lên mỗi lần bạn chạy thêm một kết nối `sdl-freerdp`.

> **`Suppress_Type_Name On`** là bắt buộc — OpenSearch (giống ES 7+) đã bỏ mapping type và
> từ chối kiểu `_doc` cũ nếu không có dòng này. Nếu dòng `Time_Format` có lúc ghi cảnh báo parse,
> nó không gây lỗi: document vẫn được ingest, chỉ là gắn thời điểm thu thập thay vì thời điểm sự kiện.

---

## Bước 4 — xem sự kiện trong Dashboards

1. Mở **http://localhost:5601** → đăng nhập (`admin` / `ChillboizzrdpSiem!2026`).
2. Menu trái → **Dashboards Management → Index patterns → Create index pattern**.
3. Pattern: `chillboizzrdp-audit*` → **Next** → Time field: **`@timestamp`** → **Create**.
   (Output OpenSearch của Fluent Bit ghi thời điểm sự kiện vào `@timestamp`; chuỗi
   `timestamp` gốc cũng vẫn nằm trên document.)
4. Menu trái → **Discover**, chọn pattern `chillboizzrdp-audit*`. Mọi kết nối bạn tạo bằng
   `sdl-freerdp` giờ hiện ở đây. Thử lọc trên thanh tìm kiếm: `event:auth and outcome:did_not_complete`.

Giờ bạn đã có telemetry xác thực RDP tìm kiếm được. Bước tiếp theo biến nó thành một **detection**.

---

## Bước 5 — một detection SIEM thật (Security Analytics)

Ta sẽ cảnh báo khi có **nhiều lần xác thực CredSSP thất bại từ cùng một IP nguồn** — dấu hiệu
brute-force RDP. Cách này dùng plugin Security Analytics có sẵn: một **custom log type** (để nó biết
về sự kiện của chillboizzrdp), một **Sigma rule**, và một **detector** chạy rule theo lịch.

### 5a. Tạo custom log type

Menu trái → **Security Analytics → Log types → Create log type** (ở các bản cũ hơn mục này nằm trong khu vực
**Detectors**).
- Name: `chillboizzrdp`
- Category: **Other** (hoặc Access Management) → **Create**.

### 5b. Tạo detection rule

**Security Analytics → Rules → Create detection rule**, chuyển sang **YAML editor**, và
dán vào (tự tạo UUID của bạn bằng `uuidgen`):

```yaml
title: chillboizzrdp repeated CredSSP auth failures (possible RDP brute force)
id: 8f9e2c14-6b3a-4d5e-9f1a-2c7b8e0d4a11
status: experimental
description: More than 5 CredSSP auth failures from one source IP within the detector window.
author: you
date: 2026/07/10
logsource:
  product: chillboizzrdp
detection:
  sel:
    event: auth
    outcome: did_not_complete
  condition: sel | count(*) by src_ip > 5
level: high
```

Đặt **log type** của rule là `chillboizzrdp` rồi lưu. Đây là một **aggregation rule** — nó kích hoạt
khi một `src_ip` tạo ra **hơn 5** sự kiện `auth did_not_complete` trong cửa sổ đánh giá của
detector (do lịch chạy detector ở bước sau quyết định).

Hai điều sẽ làm bạn vấp nếu bỏ qua (cả hai đều đã xác nhận qua trải nghiệm đau thương):
- **`id:` phải là một UUID hợp lệ.** Security Analytics từ chối rule không có nó
  (`Sigma rule identifier must be an UUID`). Chạy `uuidgen` và dán kết quả — đừng tự gõ
  một chuỗi trông giống UUID.
- **Dùng `count(*)`, không dùng `count()`.** Backend aggregation của OpenSearch cần dấu `*`; một
  `count()` Sigma thuần sẽ lỗi khi import.

> Muốn có finding cho *mỗi* lần thất bại trong lúc học (không aggregation)? Dùng `condition: sel` (bỏ
> phần pipe `| count(*) …`). Chuyển lại bản aggregation để có detection brute-force sát thực tế.

Sau khi lưu, rule tùy chỉnh của bạn nằm ở đầu thư viện Detection rules cùng với các
Sigma rule có sẵn:

### 5c. Tạo detector

**Security Analytics → Detectors → Create detector**.
- **Data source**: index `chillboizzrdp-audit`.
- **Log type**: `chillboizzrdp`.
- **Detection rules**: bật rule `chillboizzrdp repeated CredSSP auth failures` vừa tạo
  (tắt bớt các built-in rule không liên quan để đỡ nhiễu).
- **Field mapping**: map các trường của rule (`event`, `outcome`, `src_ip`) tới các trường cùng tên trong index.
  Vì tên trùng nhau, mapping tự gợi ý thường đúng — chấp nhận nó (hoặc
  map mỗi trường vào chính nó nếu được hỏi).
- **Detector schedule**: mỗi **1 phút** (để tutorial kích hoạt nhanh).
- **Alert trigger**: thêm một trigger — đặt tên `chillboizzrdp brute force`, và đặt điều kiện khớp theo
  **rule severity `high`** (không theo rule cụ thể), alert severity `1 (Highest)`. Việc dựa vào
  *severity* là quan trọng: finding của một aggregation rule được gán cho một rule "chained"
  tự sinh, nên trigger dựa trên tên/id của rule bạn sẽ không khớp — còn severity thì khớp. Một
  notification channel (email/Slack/webhook) là tùy chọn; **alert vẫn được ghi lại trong
  Dashboards** bất kể thế nào.
- **Create**.

Detector đã tạo hiển thị đầy đủ cấu hình — data source, lịch chạy, log type, và
rule liên kết cùng severity của nó:

---

## Bước 6 — kích hoạt detection

> **Thứ tự quan trọng:** tạo detector (Bước 5c) *trước*, rồi mới tạo lưu lượng này. Giống một
> alerting monitor, detector chỉ đánh giá các sự kiện đến **sau** khi nó bắt đầu — một loạt
> kết nối bạn chạy trước khi có detector sẽ không tạo ra finding.

Với chillboizzrdp (Bước 1) và Fluent Bit (Bước 3) vẫn đang chạy, bắn một loạt kết nối **sai mật khẩu**
từ terminal thứ ba:

```bash
for i in $(seq 1 8); do
  sdl-freerdp /v:127.0.0.1:3390 /u:audittest /p:'WRONG-PASSWORD' \
    /cert:ignore +auth-only /log-level:ERROR
done
```

Mỗi lần là một lần CredSSP thất bại thật → một sự kiện `auth`/`did_not_complete` → Fluent Bit gửi đi →
detector khớp ở lần chạy 1 phút kế tiếp.

Theo dõi kết quả (thường trong khoảng 1 phút sau lần chạy kế tiếp của detector):
- **Security Analytics → Alerts** — tín hiệu đáng tin nhất: alert `brute-force` ở trạng thái
  **Active**, severity **1 (Highest)**, detector `chillboizzrdp-brute-force`. Đây là bằng chứng
  detection đã kích hoạt.
- **Discover**: `event:auth and outcome:did_not_complete` hiện các lần thất bại gốc.
- **Security Analytics → Findings** — lưu ý: với một *aggregation* rule, tab Findings
  thường hiện **trống dù finding có tồn tại và alert đã kích hoạt** (finding ở mức bucket
  không mang detector id để tab nhóm theo — alert mới là tín hiệu UI đáng tin).
  Biến thể không aggregation (`condition: sel` ở Bước 5b) *có* hiện trong tab Findings
  nếu bạn muốn xem finding ở đó.

Đó là trọn vòng: một cuộc tấn công RDP vào chillboizzrdp hiện lên thành alert trong SIEM. Tương quan
kẻ tấn công theo `src_ip` (Discover → lọc theo IP của finding) để thấy các lần `accept` của nó và
rằng **chưa từng có `auth` `success` nào** — dấu hiệu của một cuộc brute-force thất bại.

### Khắc phục sự cố

- **`_count` vẫn là 0 ở Bước 3** — kiểm tra `Path` của Fluent Bit (bạn đã thay `YOU` chưa?), xem
  chillboizzrdp có thực sự ghi file không (`tail -f ~/Library/Logs/chillboizzrdp-audit.log`), và xem terminal
  Fluent Bit có lỗi kết nối `[output:opensearch]` không (thường do mật khẩu admin
  hoặc thiếu `TLS.Verify Off`).
- **Không có finding** — detector chỉ thấy các sự kiện đến **sau** khi nó được tạo (tạo
  loạt kết nối *sau* Bước 5c), và aggregation cần **hơn 5** lần thất bại từ một IP
  trong cửa sổ; chạy loạt 8 kết nối trong một lần.
- **Có finding nhưng không có alert** — trigger phải khớp theo **rule severity `high`**, không theo tên/id
  rule (finding aggregation được gán cho một chained rule). Kiểm tra lại trigger ở Bước 5c.
- **Aggregation không bao giờ đếm** — nhóm `by src_ip` cần một trường aggregate được. Dynamic
  mapping mặc định cho bạn `src_ip` (text) *và* `src_ip.keyword`; đảm bảo field mapping của
  detector trỏ `src_ip` tới trường keyword (auto-mapping thường làm vậy).
  Bạn có thể xác nhận logic bên dưới một cách độc lập bằng một truy vấn trực tiếp:
  ```bash
  curl -sk -u admin:'ChillboizzrdpSiem!2026' 'https://localhost:9200/chillboizzrdp-audit/_search' \
    -H 'Content-Type: application/json' -d '{"size":0,
      "query":{"bool":{"filter":[{"term":{"event.keyword":"auth"}},{"term":{"outcome.keyword":"did_not_complete"}}]}},
      "aggs":{"by_ip":{"terms":{"field":"src_ip.keyword","min_doc_count":6}}}}'
  ```
  Một bucket `by_ip` không rỗng là một IP mà rule sẽ kích hoạt.

---

## Dọn dẹp

```bash
# Stop Fluent Bit (Ctrl-C in its terminal) and chillboizzrdp (Ctrl-C in its terminal), then:
cd ~/chillboizzrdp-siem && docker compose down -v      # -v also drops the OpenSearch data volume
```

---

## Gia cố cho môi trường production

Bản demo cắt mọi góc mà lab chấp nhận được còn production thì không. Trước khi pipeline này
chạm vào lưu lượng thật:

- **TLS thật, có xác minh.** Thay các chứng chỉ demo tự ký và đặt Fluent Bit `TLS.Verify On`
  với CA bundle. Không bao giờ dùng `TLS.Verify Off` ngoài máy lab.
- **Thông tin đăng nhập thật.** Đổi mật khẩu admin của OpenSearch, tạo một **ingest user
  quyền tối thiểu** cho Fluent Bit (chỉ ghi vào `chillboizzrdp-audit*`), và để bí mật ngoài
  file cấu hình (biến môi trường của Fluent Bit / một kho bí mật).
- **Bind chillboizzrdp ra ngoài loopback để có telemetry thật.** Loopback được miễn guard, nên bạn chỉ nhận
  sự kiện `reject` / `lockout` (và lưu lượng đe dọa thật) khi `--bind` mở server ra
  mạng. Xem các tùy chỉnh guard trong [`configuration.md`](configuration.md). Và đừng bao giờ đặt RDP
  server trên IP public trần — truy cập qua VPN / RD Gateway.
- **Định cỡ kho lưu trữ hợp lý.** Một node OpenSearch với heap 512 MB chỉ là demo. Triển khai
  thật cần cluster nhiều node (hoặc OpenSearch managed), index lifecycle management để
  loại bỏ các index audit cũ, và snapshot.
- **Chạy collector như một service.** Biến Fluent Bit thành một `launchd` agent để nó sống sót qua
  khởi động lại và chạy trước chillboizzrdp. Việc tail file của nó tiếp tục từ offset đã lưu, và file audit
  của chillboizzrdp tự xoay vòng dưới một **đường dẫn cố định**, nên collector không bao giờ cần cấu hình lại.
- **Gắn schema version cho rule.** Cho detection dựa vào `schema_version` — nó chỉ tăng khi có
  thay đổi trường phá vỡ tương thích, nên một rule cố định ở `schema_version: 1` sẽ không âm thầm parse sai
  một định dạng tương lai.
- **(Biến thể Grafana + Loki)** **Tắt** `GF_AUTH_ANONYMOUS_ENABLED` và đặt mật khẩu admin thật
  / OAuth cho Grafana, đặt TLS + xác thực trước các endpoint push và query của Loki (chúng
  không có xác thực trong demo), và chuyển output Loki của collector sang `https` kèm
  thông tin đăng nhập. Các điểm về bind ra ngoài loopback và chạy collector như service ở trên áp dụng y hệt.

## Phương án nhẹ hơn: Grafana + Loki

Muốn tốn ít tài nguyên nhất có thể? **Grafana + Loki** chạy cùng pipeline end-to-end với
khoảng **một phần ba đến một nửa RAM** — cả hai viết bằng Go (không JVM), và Loki chỉ index các *label*
của stream, không index nội dung log (không có full-text index). Đổi lại: nó là **nền tảng log có
alerting**, không phải SIEM dùng Sigma rule — bạn truy vấn bằng **LogQL** và phát hiện bằng **Grafana
Alerting** thay cho detector/finding của Security Analytics. Với luồng audit chillboizzrdp có cấu trúc,
lưu lượng thấp, nó rất phù hợp. (Đây là phiên bản cụ thể, đã kiểm chứng của
[Áp dụng cho SIEM khác](#áp-dụng-cho-siem-khác) bên dưới.)

**Dùng lại nguyên Bước 1** — chillboizzrdp ghi file audit JSON. Mọi thứ ở đây thay thế
Bước 2–6.

### L1 — Dựng Loki + Grafana

```bash
mkdir -p ~/chillboizzrdp-loki && cd ~/chillboizzrdp-loki
```

`~/chillboizzrdp-loki/docker-compose.yml`:

```yaml
services:
  loki:
    image: grafana/loki:3.2.1
    container_name: chillboizzrdp-loki
    command: -config.file=/etc/loki/local-config.yaml   # the image's built-in single-node config
    ports: ["3100:3100"]
    networks: [obs]
  grafana:
    image: grafana/grafana:11.3.0
    container_name: chillboizzrdp-grafana
    environment:
      # Demo-only: anonymous Admin, no login. See hardening before real use.
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
    ports: ["3000:3000"]
    volumes:
      - ./grafana-datasource.yaml:/etc/grafana/provisioning/datasources/loki.yaml:ro
    depends_on: [loki]
    networks: [obs]
networks:
  obs:
```

`~/chillboizzrdp-loki/grafana-datasource.yaml` (tự thêm datasource Loki, nên bạn khỏi phải click):

```yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
    isDefault: true
```

Khởi động — nó sẵn sàng trong vài **giây**, không phải hơn một phút như OpenSearch:

```bash
docker compose up -d
until [ "$(curl -s http://localhost:3100/ready)" = "ready" ]; do sleep 2; done; echo "loki ready"
```

Grafana có tại **http://localhost:3000** với **anonymous Admin** — không cần đăng nhập (chỉ cho demo). Loki
không có UI riêng; bạn truy vấn nó qua Grafana.

### L2 — Gửi sự kiện bằng Fluent Bit → Loki

Dùng lại **cùng Fluent Bit chạy trên máy** ở [Bước 3](#bước-3--gửi-sự-kiện-bằng-fluent-bit) — chỉ
output thay đổi. Sao chép `fluent-bit.conf` đó (các phần `[SERVICE]`/`[INPUT]`/parser giữ nguyên)
và thay khối `[OUTPUT]` bằng Loki:

```ini
[OUTPUT]
    Name        loki
    Match       chillboizzrdp.audit
    Host        localhost
    Port        3100
    Labels      job=chillboizzrdp-audit
    Line_format json
```

Giữ các trường JSON (`src_ip`, `outcome`, …) **bên trong dòng log** và chỉ dùng một
stream label **ít giá trị** (`job`) — label của Loki phải có ít giá trị khác nhau, nên đặt
`src_ip` làm label sẽ làm số stream bùng nổ. Bạn sẽ lấy `src_ip` ra khỏi dòng log lúc truy vấn
bằng LogQL `| json`. Chạy nó và xác nhận ingest:

```bash
cd ~/chillboizzrdp-loki && fluent-bit -c fluent-bit.conf   # in its own terminal
curl -sG http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={job="chillboizzrdp-audit"}' --data-urlencode 'limit=3' | python3 -m json.tool | head -30
```

### L3 — Khám phá trong Grafana

Mở Grafana → **Explore** → datasource **Loki**, và truy vấn bằng **LogQL**:

- Mọi sự kiện audit: `{job="chillboizzrdp-audit"} | json`
- Chỉ các lần xác thực thất bại: `{job="chillboizzrdp-audit"} | json | event="auth" | outcome="did_not_complete"`

(`| json` parse dòng JSON để bạn lọc theo `event`, `outcome`, `src_ip`, v.v. Loki 3.x
còn tự gắn các label `detected_level` / `service_name` — vô hại.)

### L4 — Cảnh báo brute-force (Grafana Alerting)

**Alerting → Alert rules → New alert rule**. Dùng một truy vấn **Loki** với metric LogQL này —
tương đương LogQL của Sigma aggregation rule:

```logql
sum by (src_ip) (count_over_time({job="chillboizzrdp-audit"} | json | event="auth" | outcome="did_not_complete" [5m]))
```

- **Condition**: `IS ABOVE 5` — kích hoạt theo từng `src_ip` có hơn 5 lần thất bại trong 5 phút.
- **Evaluation**: mỗi `1m`, `for: 0s` (kích hoạt ngay lần vượt ngưỡng đầu tiên). Chọn một folder + evaluation
  group, đặt tên `chillboizzrdp brute force`. Contact point (email/Slack/webhook) là tùy chọn;
  rule vẫn hiện trong **Alerting → Alert rules** bất kể thế nào.

Chạy cùng truy vấn metric đó trong Explore sẽ thấy số lần thất bại theo từng `src_ip` vọt qua
ngưỡng trong lúc bắn loạt kết nối — đúng giá trị mà điều kiện alert kiểm tra:

### L5 — Kích hoạt nó

Tạo alert rule **trước** (Grafana, giống mọi alerting engine, chỉ đánh giá dữ liệu
đến sau khi rule tồn tại), rồi bắn cùng loạt kết nối như Bước 6:

```bash
for i in $(seq 1 8); do
  sdl-freerdp /v:127.0.0.1:3390 /u:audittest /p:'WRONG-PASSWORD' \
    /cert:ignore +auth-only /log-level:ERROR
done
```

Theo dõi **Alerting → Alert rules** chuyển `chillboizzrdp brute force` sang **Pending → Firing** (mỗi
`src_ip` vi phạm một series), trong khi **Explore** hiện các lần thất bại gốc. Cùng detection như
đường OpenSearch, chỉ với một phần nhỏ tài nguyên.

Bạn có thể xác nhận logic detection thẳng từ API của Loki, không cần UI (cùng truy vấn mà
alert chạy):

```bash
curl -sG http://localhost:3100/loki/api/v1/query --data-urlencode \
  'query=sum by (src_ip) (count_over_time({job="chillboizzrdp-audit"} | json | event="auth" | outcome="did_not_complete" [5m]))'
```

`src_ip` nào có giá trị lớn hơn 5 là IP mà alert sẽ kích hoạt.

### Dọn dẹp

```bash
# Ctrl-C Fluent Bit + chillboizzrdp, then:
cd ~/chillboizzrdp-loki && docker compose down -v
```

### OpenSearch hay Loki — chọn cái nào?

- **OpenSearch + Security Analytics** — một SIEM thực thụ: Sigma detection rule, thư viện rule,
  finding, tương quan. Nặng hơn (~2 GB+). Chọn nó khi bạn muốn quy trình SIEM thật.
- **Grafana + Loki** — nhẹ nhất (~400 MB–1 GB), LogQL + Grafana Alerting, và kiêm luôn
  stack observability của bạn. Chọn nó khi cần tốn ít tài nguyên hoặc bạn đã chạy Grafana sẵn.

Cả hai ingest cùng một luồng audit chillboizzrdp — phía chillboizzrdp không bao giờ thay đổi.

## Áp dụng cho SIEM khác

Phía chillboizzrdp không bao giờ thay đổi — nó chỉ là một file JSON. Thay **output Fluent Bit ở Bước 3** (hoặc
dùng Vector / rsyslog) bằng sink của SIEM của bạn; [`siem-forwarding.md`](siem-forwarding.md)
có ví dụ Splunk-HEC / Elasticsearch / syslog. Mọi thứ phía trước collector đều
giữ nguyên. [Phần Grafana + Loki](#phương-án-nhẹ-hơn-grafana--loki) ở trên là một ví dụ đầy đủ,
đã kiểm chứng, của đúng việc thay thế này.

## Xem thêm

- [`audit-log.md`](audit-log.md) — ý nghĩa của từng sự kiện và trường, kèm ví dụ diễn giải cụ thể.
- [`siem-forwarding.md`](siem-forwarding.md) — schema JSON (v1) + cấu hình collector Vector / Fluent Bit / rsyslog.
- [`configuration.md`](configuration.md) — flag `--audit-file` và các tùy chỉnh auth-guard (rate-limit / lockout).

[OpenSearch]: https://opensearch.org/
