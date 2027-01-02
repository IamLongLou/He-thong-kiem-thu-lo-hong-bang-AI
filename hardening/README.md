# hardening — yêu cầu người vận hành phê duyệt mã bên thứ ba

Các quy tắc chặn tùy chọn sẽ tạm dừng tác tử và yêu cầu người vận hành phê duyệt
trước khi tác tử **tiếp nhận** mã bên thứ ba — tải xuống từ máy chủ lưu trữ mã/lỗ hổng,
dùng `git clone`, cài gói hoặc chuyển nội dung từ xa trực tiếp vào shell. Ngoài ra còn có
Skill `third-party-code-review`, hướng dẫn tác tử tính mã băm, kiểm tra danh sách chặn,
đọc và tóm tắt mã trước khi chạy.

Ứng dụng **không** nạp sẵn các quy tắc này; hệ thống chỉ thay đổi sau khi bạn
áp dụng chúng. Mã do chính tác tử viết không bị chặn — quy tắc chỉ áp dụng tại
thời điểm mã không đáng tin cậy đi vào hệ thống.

Áp dụng (có thể chạy lặp lại an toàn; lệnh sẽ khởi động lại dịch vụ `artex` để
bộ chặn nạp lại bộ nhớ đệm quy tắc):

    ./hardening/apply-intercept-rules.sh

Yêu cầu xuất hiện trong mục Intercept → pending ở giao diện quản trị. Nếu không có
quyết định trong 30 phút, yêu cầu sẽ bị từ chối (tác tử nhận thông báo từ chối và
chuyển sang cách khác). Thay đổi thời hạn chờ hoặc hành động trong giao diện quản trị
hoặc trong `intercept-rules.sql`.

## Phạm vi và giới hạn

- **Độ ưu tiên.** Các quy tắc có độ ưu tiên 70–72, **thấp hơn** các quy tắc tích hợp
  chặn lệnh phá hoại (80/90/100). `intercept.Match` trả về quy tắc đầu tiên theo thứ tự
  ưu tiên giảm dần, vì vậy một lệnh vừa có hành vi phá hoại (ví dụ `pip install x && curl -X
  DELETE ...`) vẫn bị quy tắc tích hợp chặn DELETE từ chối trước, không bị hạ thành yêu cầu chờ phê duyệt.
- **Chốt cảnh báo, không phải ranh giới bảo mật.** Biểu thức chính quy cố gắng khớp
  JSON `tool_input` thô. Chúng có thể bị vượt qua và có thể khớp nhầm — các trường hợp
  được liệt kê trong `skills/third-party-code-review/SKILL.md`. Kiểm soát thực sự là
  quyết định của con người đối với những trường hợp quy tắc phát hiện được; Skill giúp
  tác tử ứng xử phù hợp cả khi quy tắc không phát hiện.
- **Một quy tắc được thực thi.** Truy cập `/app/keys/*`, `/proc/<pid>/environ` hoặc DSN
  sẽ bị `deny` (không phải yêu cầu phê duyệt). Danh sách chặn SHA-256 và các biện pháp
  còn lại dựa vào kỷ luật của tác tử.
- **Chế độ chỉ dành cho mục tiêu.** Khi lần chạy dùng chế độ công cụ chỉ dành cho mục tiêu,
  hệ thống chỉ xét các quy tắc tích hợp sẵn, không xét các quy tắc này; Skill vẫn ràng buộc tác tử.

## Kiểm thử

`hardening/rulecheck_test.go` phân tích trực tiếp các quy tắc `[hardening]` từ
`intercept-rules.sql`, chạy chúng qua `intercept.Match` (Go RE2), rồi xác nhận
các trường hợp khớp, trường hợp vượt qua đã được chặn, các trường hợp vượt qua/dương tính
giả còn được ghi nhận và thứ tự ưu tiên thấp hơn các quy tắc tích hợp chặn lệnh phá hoại:

    go test -v ./hardening
