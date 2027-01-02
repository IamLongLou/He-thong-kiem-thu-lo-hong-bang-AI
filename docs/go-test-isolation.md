# Chạy lặp lại các bài kiểm thử truyền tải và thời gian chờ Go

Chạy các gói này từ thư mục gốc của kho mã nguồn bằng phiên bản Go được khai báo
trong `go.mod`. Các bài kiểm thử dùng fixture cục bộ, không cần dịch vụ đang chạy
hoặc tài khoản.

```sh
go test -count=20 -shuffle=101 -cpu=1,4 -timeout=90s ./chatbridge ./mcphttp ./llmpool
go test -race -count=3 -shuffle=101 ./chatbridge ./mcphttp ./llmpool
```

Trong PowerShell, đặt `'-cpu=1,4'` trong dấu nháy. Bộ phát hiện race cần nền tảng
được hỗ trợ, có cgo và trình biên dịch C. Dùng `-shuffle=on` để thử thứ tự khác
và chạy lại với seed được in ra bằng `-shuffle=<seed>`. Nếu lỗi phụ thuộc vào bài
kiểm thử chạy trước đó, hãy chạy lại toàn bộ gói trước.

## Ranh giới của fixture

- `newLocalMCPServer` sở hữu listener loopback và giới hạn thay đổi môi trường
  bằng `t.Setenv`. Giữ các bài kiểm thử dùng fixture này chạy tuần tự. Bộ kiểm thử
  cũng cần chạy thành công khi môi trường tiến trình cha đặt `ARTEX_MCP_ALLOW_LOCAL=0`.
- Bài kiểm thử thời hạn MCP thực hiện bước khám phá qua loopback. Sau đó, phản hồi
  bị trì hoãn trong bộ nhớ kiểm tra thời hạn của client bằng đồng hồ
  `testing/synctest`. Không thực hiện I/O mạng thật trong phạm vi đồng hồ đó.
- Kiểm thử hủy Telegram bắt đầu khi fixture nhận được yêu cầu thăm dò. Bộ định thời
  năm giây giới hạn thời gian chờ khi có lỗi. Fixture tương tự có thể hủy phản hồi
  của chính nó để tạo lỗi truyền tải mà không cần dựa vào một cổng không sử dụng.
- Các bài kiểm thử pool mô hình kiểm tra bộ ngắt mạch (circuit breaker) một nano giây
  trước thời điểm hết hạn và đúng thời điểm hết hạn bằng thời gian ảo. Bài kiểm thử
  callback thăm dò trực tiếp khóa registry để kết quả không phụ thuộc lịch chạy goroutine.
