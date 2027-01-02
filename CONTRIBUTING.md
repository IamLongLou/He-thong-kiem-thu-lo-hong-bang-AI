# Hướng dẫn đóng góp

[Tiếng Việt](CONTRIBUTING.md) · [Deutsch](docs/i18n/CONTRIBUTING.de.md) · [日本語](docs/i18n/CONTRIBUTING.ja.md) · [Русский](docs/i18n/CONTRIBUTING.ru.md) · [简体中文](docs/i18n/CONTRIBUTING.zh-CN.md)

## Đóng góp lần đầu

- **Gửi phản hồi.** Kiểm tra [các issue đang mở](https://github.com/BaaRai/ARTEX/issues) để xem đã có người nêu vấn đề hoặc đề xuất tương tự chưa; nếu có, hãy bổ sung thông tin mới tại đó. Với ý tưởng mới, hãy giải thích bạn muốn thực hiện việc gì và điều gì sẽ giúp việc đó dễ dàng hơn.
- **Báo cáo vấn đề.** Cung cấp các bước tái hiện ngắn gọn và thông tin môi trường liên quan. Với vấn đề giao diện, ảnh chụp màn hình đã loại bỏ dữ liệu nhạy cảm cùng phiên bản trình duyệt có thể hữu ích. Xóa thông tin xác thực, URL riêng tư và dữ liệu tác vụ nhạy cảm trước khi đăng.
- **Báo cáo vấn đề bảo mật.** Không tạo issue công khai về lỗ hổng; hãy làm theo [SECURITY.md](SECURITY.md) để báo cáo riêng tư.
- **Gửi thay đổi nhỏ.** Sửa tài liệu hoặc cải tiến tập trung cho giao diện là điểm khởi đầu phù hợp. Kiểm tra [các yêu cầu kéo đang mở](https://github.com/BaaRai/ARTEX/pulls) để tránh trùng lặp, và dẫn issue liên quan trong PR để người đọc tìm được phần thảo luận.

## Yêu cầu kéo (PR)

- **Mỗi người đóng góp có tối đa 7 PR đang mở.** Kho mã nguồn áp dụng giới hạn tạo PR của GitHub, bao gồm cả bản nháp: khi đạt giới hạn, hãy đóng hoặc gộp một PR trước khi mở PR khác. Việc rà soát được thực hiện thủ công, từng thay đổi một; gửi quá nhiều thay đổi cùng lúc khiến hàng đợi khó quản lý và làm chậm mọi người, kể cả bạn. Nếu còn nhiều thay đổi đang chờ, hãy tạo một issue liệt kê chúng và chờ các PR hiện tại được rà soát.
- **Mỗi PR tập trung vào một thay đổi.** Nếu thay đổi có các phần độc lập, hãy tách thành một số PR nhỏ và nêu trong mô tả từng PR các phần phụ thuộc lẫn nhau.
- **Bảo đảm mỗi PR dễ rà soát.** Tách các phần độc lập và nêu trong mô tả từng PR những phần phụ thuộc lẫn nhau. Mỗi PR nên chứa một thay đổi nhất quán, không cần giới hạn số dòng tùy tiện. Thay đổi cơ học lớn (tệp bản địa hóa, tài liệu, mã được tạo tự động, dữ liệu kiểm thử) vẫn phù hợp nếu có kiểm tra tính tương ứng của khóa, kiểm tra lược đồ hoặc bài kiểm thử xác minh; hãy nêu cách bạn đã xác minh. Nếu PR quá lớn để rà soát hoặc kiểm toán đáng tin cậy, PR sẽ được tạm hoãn với nhãn `feature` và nhóm duy trì sẽ yêu cầu tách theo phân hệ. PR là đơn vị rà soát, không nhất thiết là đơn vị của toàn bộ tính năng.
- **Giữ các thay đổi về bảo mật, đồng thời và cơ sở dữ liệu ở quy mô nhỏ.** Các thay đổi này được rà soát từng dòng và kiểm toán tự động trước khi gộp; hãy tách sớm và cô lập phần có rủi ro.
- **Mọi PR đều nhận được phản hồi ban đầu.** PR bị tạm hoãn vẫn được giữ mở; hãy xử lý yêu cầu tách thay đổi rồi đề nghị rà soát lại. PR trùng lặp hoặc bị thay thế sẽ được đóng kèm lý do và số của PR thay thế.
- **Ưu tiên PR đến trước khi có công việc trùng lặp.** Khi từ hai PR trở lên xử lý cùng issue hoặc cùng lỗi, PR được gửi sớm nhất sẽ được ưu tiên. Đăng nhận xét rà soát trên PR đó và cho tác giả thời gian xử lý. Chỉ gộp PR trùng lặp gửi sau hoặc mở PR thay thế do người duy trì tạo nếu PR trước bị bỏ dở hoặc không thể sửa. Khi thay thế, hãy nêu rõ trong nhận xét đóng PR và ghi nhận tác giả ban đầu.
- **Mô tả thay đổi.** Nêu vấn đề, thay đổi hành vi và nội dung bạn đã kiểm thử. PR không có mô tả sẽ được yêu cầu bổ sung hoặc chỉnh sửa.
- **Bật “Allow edits by maintainers”.** Với PR từ fork cá nhân, hãy giữ chọn hộp cho phép người duy trì chỉnh sửa để họ có thể xử lý xung đột nhỏ hoặc chỉnh sửa nhẹ trực tiếp trên nhánh của bạn.
- **Không chỉnh sửa `CHANGELOG.md`.** Người duy trì cập nhật nhật ký thay đổi khi phát hành; để nguyên tệp này giúp tránh xung đột không cần thiết khi nhánh `main` thay đổi nhanh.
- **Hỗ trợ nhà cung cấp cần giữ tính tổng quát.** Mọi điểm cuối tương thích với OpenAI hoặc Anthropic đều hoạt động thông qua hồ sơ mô hình; tiện ích cho nhà cung cấp nên được bổ sung dưới dạng thiết lập sẵn trung lập (tên và URL cơ sở) hoặc hướng dẫn trong tài liệu, không thêm logo nhà cung cấp, mã khuyến mại, điểm cuối cố định của nhà cung cấp hay biến môi trường riêng cho từng nhà cung cấp. Định dạng giao tiếp mới cần có migration lược đồ, kiểm thử lưu/tải hồ sơ và kiểm thử kết nối trực tiếp.

## Kiểm tra ứng dụng web

Dùng Node 22 và chạy `bash scripts/verify.sh --web-only --keep-going` từ
thư mục gốc của kho mã nguồn. Lệnh này kiểm tra TypeScript và chạy các bài kiểm thử web. Phần tổng kết
cho biết cách chạy lại từng bước thất bại. Bỏ `--keep-going` để dừng ở
bước đầu tiên thất bại hoặc ở bước xác thực trước kiểm thử.

CI và `scripts/verify.sh` đều dùng `web/scripts/run-tests.mjs`; tập lệnh này
tự động tìm tất cả script `test:*` trong `web/package.json`. Từ thư mục
`web/`, chạy `node scripts/run-tests.mjs` để chỉ chạy song song các bài kiểm thử web,
hoặc, chẳng hạn, chạy `npm run test:i18n` để chạy lại một bộ kiểm thử riêng.

Thêm `--full` để chạy Biome và bản dựng tĩnh. Hãy dùng bản checkout có kiểu xuống dòng LF
cho Biome và shell POSIX cho bản dựng tĩnh. Để tái hiện môi trường cài đặt CI sạch,
trước tiên chạy `(cd web && npm ci)`. Công cụ xác minh sẽ dùng lại
`web/node_modules` hiện có, trừ khi tệp khóa được cập nhật mới hơn.

Trên máy có ít bộ nhớ (< 4 GiB RAM), giới hạn số tiến trình dựng bằng
`NEXT_BUILD_CPUS=1 npm run build:static` trong thư mục `web/`.

Từ thư mục gốc của kho mã nguồn, chạy `bash scripts/test-verify.sh` để kiểm tra
công cụ xác minh và CI có dùng cùng lệnh hay không. Lệnh này không cài gói phụ thuộc
và cũng không chạy các bài kiểm thử web.

## Kiểm tra gói phụ thuộc Go

Tác vụ CI chính và các bản dựng phát hành dùng phiên bản Go được khai báo trong `go.mod`. Trước khi dựng,
CI và `scripts/verify.sh --go-only` chạy `go mod tidy -diff` để phát hiện các tệp
module không còn đồng bộ, đồng thời chạy `go mod verify` để kiểm tra bộ nhớ đệm module đã tải có bị thay đổi hay không.
Nếu bước kiểm tra đầu tiên cho thấy có khác biệt, hãy chạy `go mod tidy` bằng phiên bản Go của dự án
và rà soát đồng thời các thay đổi trong `go.mod` và `go.sum`. Nếu Git báo mọi dòng trong
`go.sum` đều thay đổi trên bản checkout Windows hiện có, hãy lưu tệp với kiểu xuống dòng LF
rồi chạy lại bước kiểm tra.

Trong Git Bash hoặc WSL, `scripts/verify.sh` sẽ thử dùng `go.exe` nếu không tìm thấy `go`
trong `PATH`, và dùng `gofmt.exe` nếu không tìm thấy `gofmt`. Để ghi đè một trong hai lựa chọn,
đặt `GO_CMD` hoặc `GOFMT_CMD` thành tên hoặc đường dẫn tệp thực thi, không kèm đối số.
Ví dụ, để chỉ định rõ các công cụ Windows:

```bash
GO_CMD=go.exe GOFMT_CMD=gofmt.exe bash scripts/verify.sh --go-only
```

## Cập nhật tag và digest của ảnh Docker

`Dockerfile` và dịch vụ PostgreSQL trong `docker-compose.yml` dùng một tag dễ đọc
kèm theo digest. Thường xuyên rà soát các tag và digest này để cập nhật bản sửa lỗi bảo mật từ dự án nguồn. Khi cập nhật,
chạy `docker buildx imagetools inspect <image>:<tag>` và dùng digest của chỉ mục cấp cao nhất. Kiểm tra
chỉ mục có bao gồm `linux/amd64` và `linux/arm64` trước khi đề xuất cập nhật. Ghi lại digest
cũ và mới trong PR để người rà soát có thể xác minh thay đổi.

## Issue

- Mỗi issue chỉ nêu một vấn đề. Hãy cung cấp phiên bản hoặc commit, thao tác bạn đã thực hiện và kết quả mong đợi.

## Bảo mật

- Không tạo issue công khai về lỗ hổng trong chính ARTEX. Hãy làm theo [hướng dẫn báo cáo riêng tư](SECURITY.md#reporting-a-vulnerability).
