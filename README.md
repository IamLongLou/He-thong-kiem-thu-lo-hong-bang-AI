<div align="center">

<img src="web/public/logo.svg" width="84" alt="ARTEX logo" />

# ARTEX - Hệ thống kiểm thử lỗ hổng tự động bằng AI

[Tiếng Việt](README.md) · [English](README.en.md) · [Bahasa Indonesia](README.id.md) · [Deutsch](README.de.md) · [简体中文](README.zh-CN.md)

**Hệ thống kiểm thử xâm nhập tự động đa đại lý (Multi-agent Offensive Security).**

A planner explores, workers run real tools, and every finding stays bound to the assets and HTTP traffic that prove it.

[![Release](https://badgen.net/github/release/BaaRai/ARTEX?label=release&color=6b34db)](https://github.com/BaaRai/ARTEX/releases)
[![License](https://img.shields.io/github/license/BaaRai/ARTEX?color=6b34db)](LICENSE)
[![Go](https://img.shields.io/github/go-mod/go-version/BaaRai/ARTEX?color=6b34db)](go.mod)

[Bắt đầu nhanh](#bắt-đầu-nhanh-quick-start) · [Hướng dẫn cài đặt](INSTALL.md) · [Hình ảnh giao diện](#hình-ảnh-giao-diện-screenshots) · [Nguyên lý hoạt động](#nguyên-lý-hoạt-động-how-it-works) · [Cài đặt](#cài-đặt-installation) · [Cấu hình](#cấu-hình-configuration) · [Bảo mật](SECURITY.md)

</div>

---

ARTEX là một nền tảng kiểm thử xâm nhập (Penetration Testing) tự lưu trữ (Self-hosted) được điều khiển bởi các mô hình ngôn ngữ lớn (LLM). Đây không phải là một công cụ bọc giao diện xung quanh máy quét thông thường: một **Planner** sẽ chia nhỏ mục tiêu thành các ý định (intents), các **Worker** sẽ thực thi chúng bằng các công cụ thực tế (real tools), và kết quả được ghi lại vào **hai đồ thị liên kết**: một đồ thị cho các tài sản đã biết về mục tiêu và một đồ thị cho tiến trình kiểm thử. Mọi lỗ hổng phát hiện được đều đi kèm với request/response thực tế làm bằng chứng.

---

> ⚠️ **TUYÊN BỐ MIỄN TRỪ TRÁCH NHIỆM & CẢNH BÁO SỬ DỤNG (DISCLAIMER)**
>
> - **Mục đích duy nhất**: Công cụ này được phát triển phục vụ riêng cho mục đích nghiên cứu học thuật, giáo dục và **kiểm thử an ninh hệ thống (Penetration Testing / Security Auditing)** trên các hạ tầng mà bạn **sở hữu hoặc đã có văn bản ủy quyền hợp pháp**.
> - **Nghiêm cấm**: **TUYỆT ĐỐI KHÔNG** sử dụng công cụ này cho các hành vi dò quét trái phép, tấn công mạng, đánh cắp dữ liệu, hoặc bất kỳ mục đích xấu / vi phạm pháp luật nào khác.
> - **Trách nhiệm pháp lý & hậu quả**: Tác giả và cộng đồng phát triển **MIỄN TRỪ TOÀN BỘ TRÁCH NHIỆM** đối với bất kỳ thiệt hại, rủi ro hay hậu quả pháp lý nào phát sinh từ việc sử dụng (hoặc lạm dụng) công cụ này. Người dùng tự chịu 100% trách nhiệm trước pháp luật về mọi hành vi của mình.

---

### 🌟 Tính năng nổi bật

- **Tự động khám phá, không chỉ trò chuyện (Explores, doesn't chat):** Chia nhỏ mục tiêu, điều phối ý định (intent dispatch), Worker thực thi và ghi lại kết quả tạo thành một vòng lặp khép kín cho đến khi mục tiêu được chứng minh.
- **Kiến trúc Đồ thị kép (Two graphs, one audit trail):** Đồ thị tài sản dùng chung thể hiện *những gì đang tồn tại*; Đồ thị khám phá theo từng nhiệm vụ thể hiện *những gì đã được thử, kết quả ra sao và tại sao*. Các Anchor giúp liên kết hai đồ thị này.
- **Phát hiện lỗ hổng kèm bằng chứng (Findings with evidence):** Recording MITM Proxy và tiện ích mở rộng trình duyệt ghi lại lưu lượng thực tế; các phát hiện, trích dẫn bằng chứng và kiểm thử lại được gắn với chính xác request/response.
- **Tự động hóa có kiểm soát (Autonomy with brakes):** Phê duyệt có sự tham gia của con người (Human-in-the-loop), quy tắc tiền tố lệnh, cổng kiểm soát phạm vi (Scope/Deny gates), ngân sách token/lượt, bộ quản lý độ nhiễu (Noise governor) và bảo vệ chống Prompt Injection.
- **Self-hosted & Không phụ thuộc mô hình:** Một file thực thi duy nhất viết bằng Go tích hợp sẵn giao diện Next.js, cơ sở dữ liệu PostgreSQL, kết nối với Anthropic, OpenAI hoặc Ollama chạy cục bộ.

---

## Bắt đầu nhanh (Quick start)

```bash
git clone https://github.com/IamLongLou/He-thong-kiem-thu-lo-hong-bang-AI.git
cd He-thong-kiem-thu-lo-hong-bang-AI
cp .env.example .env            # Thiết lập POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN (và API key nếu cần)
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d            # Khởi chạy PostgreSQL, bảng điều khiển và runner
```

Mở trình duyệt truy cập **http://localhost:8787**. Trong lần đầu truy cập, trang `/setup` sẽ yêu cầu Setup Token được in ra khi khởi chạy:

```bash
docker compose logs artex | grep "Setup token"
```

> **Dành cho người dùng Docker Desktop trên Windows hoặc macOS**: Hãy thêm file cấu hình overlay desktop để đảm bảo tính đóng đóng môi trường của agent:
> `docker compose -f docker-compose.yml -f docker-compose.desktop.yml up -d`.

---

## Hình ảnh giao diện (Screenshots)

| Nhiệm vụ (Tasks) | Kết quả lỗ hổng (Findings) |
| :---: | :---: |
| ![Tasks](screenshots/tasks.png) | ![Findings](screenshots/findings.png) |

| Tiến trình thực thi & Công cụ gọi | Đồ thị khám phá (Exploration Graph) |
| :---: | :---: |
| ![Execution](screenshots/sessions.png) | ![Exploration graph](screenshots/graph.png) |

| Đồ thị bao phủ tài sản | Ghi vết lưu lượng (Traffic) |
| :---: | :---: |
| ![Asset coverage graph](screenshots/assets_test.png) | ![Traffic](screenshots/traffic.png) |

---

## Nguyên lý hoạt động (How it works)

### Kiến trúc Đồ thị kép: Đồ thị khám phá + Đồ thị tài sản

ARTEX tách biệt *mục tiêu là gì* và *tiến trình kiểm thử đã đi đến đâu* thành 2 đồ thị độc lập được liên kết với nhau bằng các Anchor:

- **Đồ thị tài sản (Asset graph - Dùng chung giữa các nhiệm vụ):** Nguồn sự thật duy nhất cho `root_domain / subdomain / ip / service / app / endpoint`, thuộc sở hữu của các công ty/tổ chức.
- **Đồ thị khám phá (Exploration graph - Theo từng nhiệm vụ):** Luồng lập luận và tiến trình của nhiệm vụ: các nút `goal / intent / fact / finding / hint` liên kết với nhau.
- **Liên kết Anchor (Anchors link them):** `exploration_anchors(node_id, asset_id)` gắn các intent, thực tế (facts) và lỗ hổng vào các tài sản cụ thể.

```mermaid
flowchart LR
  subgraph EG["Exploration graph (Đồ thị khám phá)"]
    direction TB
    G["Mục tiêu (goal)"]
    I1["Ý định A (intent)"]
    F1["Thực tế (fact)"]
    I2["Ý định B (intent)"]
    FD["Phát hiện lỗ hổng (finding)"]
    G -->|Tạo ra| I1
    I1 -->|Thu được| F1
    F1 -->|Dẫn đến| I2
    I2 -->|Chứng minh| FD
  end
  subgraph AG["Đồ thị tài sản (Asset graph)"]
    direction TB
    RD["Tên miền gốc (root_domain)"]
    SD["Tên miền phụ (subdomain)"]
    SV["Dịch vụ (service)"]
    EP["Điểm cuối (endpoint)"]
    RD --> SD --> SV --> EP
  end
  I1 -. Liên kết .- SD
  F1 -. Liên kết .- SV
  I2 -. Liên kết .- EP
  FD -. Liên kết .- EP
```

- **Planner** đọc đồ thị khám phá, đánh giá mục tiêu và phát ra các ý định (intents) khi có hướng chưa được kiểm tra.
- **Worker** nhận một intent, thực thi lệnh bằng công cụ thực tế, ghi tài sản/thực tế/lỗ hổng trở lại hai đồ thị rồi kết thúc.

---

## Các tính năng chi tiết

### Bằng chứng thực tế, không phải nhật ký trò chuyện
- **Recording MITM Proxy (`:8788`)**: Ghi lại toàn bộ lưu lượng HTTP/Bash tool call và gắn bằng chứng request/response trực tiếp vào lỗ hổng.
- **Tiện ích mở rộng trình duyệt (Browser Extension)**: Cho phép ghi lại lưu lượng truy cập thực tế của người dùng sau khi đăng nhập.
- **Trình duyệt dùng chung (Shared Browser)**: Hỗ trợ xem trực tiếp và can thiệp thủ công (Take over) khi gặp CAPTCHA, 2FA, OTP.
- **Xác minh lỗ hổng (Verified Findings)**: Lỗ hổng chỉ được đánh giá là `verified` khi có trích dẫn bằng chứng request/response chính xác.
- **Vòng lặp kiểm thử lại (Vulnerability Retest Loop)**: Đại lý `retester` chuyên biệt tự động chạy lại lỗ hổng để xác nhận đã sửa hay chưa.

### Kiểm soát an toàn & Giới hạn
- **Cổng phê duyệt (Interception Gate)**: Mọi tool call đều có thể yêu cầu con người phê duyệt thủ công hoặc duyệt tự động theo quy tắc.
- **Giới hạn ngân sách (Budgets)**: Thiết lập giới hạn tối đa số lượng Token và số lượt gọi (Turns) cho cả nhiệm vụ hoặc từng Worker.
- **Quản lý độ nhiễu (Noise Governor)**: Điều chỉnh tần suất gửi request (`quiet`, `balanced`, `aggressive`) tránh làm ảnh hưởng đến hạ tầng mục tiêu.

---

## Cài đặt (Installation)

Yêu cầu hệ thống: **PostgreSQL** và **LLM API Key** (Anthropic, OpenAI, hoặc Ollama chạy cục bộ).

### Cách 1: Script cài đặt tự động (Khuyên dùng)

```bash
./install.sh
```

### Cách 2: Cài đặt bằng Docker Compose

```bash
cp .env.example .env            # Cấu hình POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
docker compose up -d
```

### Cách 3: Tải bản biên dịch sẵn (Releases)
Tải file Zip tương ứng với hệ điều hành của bạn từ mục Releases trên GitHub.

---

## Cấu hình (Configuration)

**Cấu hình Cơ sở dữ liệu** trong file `config.json` hoặc qua các biến môi trường:

```json
{
  "database": {
    "host": "127.0.0.1",
    "port": 5432,
    "user": "artex",
    "password": "yourpass",
    "dbname": "artex",
    "sslmode": "disable"
  }
}
```

**Cấu hình LLM**: Bạn có thể cấu hình trực tiếp trong giao diện web tại mục **System → LLM** hoặc đặt biến môi trường `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`.

---

## Bản quyền & Miễn trừ trách nhiệm (License & Disclaimer)

### Giấy phép mã nguồn mở
Dự án được phát hành theo giấy phép **GNU Affero General Public License v3.0 (AGPL-3.0)**; xem file [LICENSE](LICENSE) để biết điều khoản đầy đủ. Bất kỳ sản phẩm phái sinh hoặc dịch vụ nào sử dụng mã nguồn này đều phải mở mã nguồn tương ứng theo giấy phép AGPL-3.0.

### Tuyên bố Miễn trừ Trách nhiệm
1. **Quyền hạn sử dụng**: Chỉ sử dụng công cụ này trên các hệ thống thuộc sở hữu của bạn hoặc đã có sự cho phép bằng văn bản từ chủ sở hữu.
2. **Các hành vi bị cấm**: Nghiêm cấm mọi hành vi tấn công, dò quét trái phép, xâm nhập bất hợp pháp hoặc vi phạm pháp luật.
3. **Trách nhiệm pháp lý**: Người dùng tự chịu hoàn toàn trách nhiệm pháp lý trước pháp luật về mọi hành vi và hậu quả phát sinh từ việc sử dụng công cụ này. Tác giả và cộng đồng phát triển không chịu bất kỳ trách nhiệm nào.
