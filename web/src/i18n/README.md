# Bản địa hóa giao diện

[Deutsch](README.de.md)

Văn bản nguồn tiếng Anh là khóa dịch. `t(key, vars)` được dùng chung bởi các
thành phần React, hằng số cấp mô-đun, thông báo bật lên và hàm trợ giúp không dùng
React; nếu thiếu khóa, hệ thống sẽ dùng tiếng Anh. Khi thêm bản dịch, hãy giữ
nguyên khóa, chỗ giữ chỗ `{name}`, thẻ định dạng HTML, hành động mẫu Go và các ví
dụ lệnh/API nguyên văn.

Các ngôn ngữ đã đăng ký gồm tiếng Anh (`en`), tiếng Thổ Nhĩ Kỳ (`tr`), tiếng Tây
Ban Nha (`es`), tiếng Pháp (`fr`), tiếng Indonesia (`id`), tiếng Bồ Đào Nha
Brazil (`pt-BR`), tiếng Trung giản thể (`zh-CN`), tiếng Trung phồn thể (Đài Loan,
`zh-TW`), tiếng Việt (`vi`) và tiếng Đức (`de`). Bộ chọn ngôn ngữ trong mục Tùy
chọn (Preferences) hiển thị trực tiếp `LOCALES`. Tùy chọn trình duyệt đã lưu
`artex.locale` được ưu tiên hơn tính năng nhận diện ngôn ngữ trình duyệt; nếu
không có, hệ thống khớp thẻ ngôn ngữ đầy đủ trước, rồi mới khớp ngôn ngữ cơ sở.
Thẻ tiếng Trung dùng `zh-TW` nếu chỉ định chữ phồn thể hoặc vùng Đài Loan, Hồng
Kông hay Ma Cao; các thẻ tiếng Trung khác dùng `zh-CN`. Bản xuất tĩnh và ngôn ngữ
không được hỗ trợ giữ thiết lập mặc định là tiếng Anh. Khi đổi ngôn ngữ, hệ thống
lưu tùy chọn rồi tải lại trang theo thiết kế cấp mô-đun hiện có.

Mỗi từ điển nằm trong một tệp riêng; trình duyệt chỉ tải tệp của ngôn ngữ đang
được chọn. `index.ts` chờ tải tệp này trước khi chạy mô-đun gọi `t()`, vì vậy các
hằng số cấp mô-đun cũng được dịch. Tiếng Anh không cần từ điển. Các thuộc tính
HTML `lang` và `dir` phản ánh ngôn ngữ đang dùng và hướng chữ tương ứng. Nếu tải
từ điển thất bại, giao diện chuyển về tiếng Anh (`lang="en"`, `dir="ltr"`) cho
đến lần tải trang tiếp theo.

Để thêm ngôn ngữ, tạo `locales/<code>.json` và đăng ký ngôn ngữ đó trong `Locale`,
`LOCALES`, `DICTIONARIES` và `INTL_LOCALES` tại `index.ts`. Đặt hướng chữ trong
`DIRECTIONS` thành `ltr` (từ trái sang phải) hoặc `rtl` (từ phải sang trái). Việc
định dạng ngày tháng và số liệu dùng `intlLocale`.

Chạy `npm run test:i18n` và `npm run build:static` từ `web/`. Trình kiểm tra từ
điển rà soát mọi ngôn ngữ, kiểm tra các vị trí gọi `t()` trực tiếp, yêu cầu khóa
phải khớp (kể cả mục được tạo động) và xác thực chỗ giữ chỗ. Kiểm thử thời gian
chạy bao phủ nhận diện ngôn ngữ, lưu tùy chọn, chuyển về tiếng Anh và tra cứu an
toàn với prototype.

Từ điển tiếng Trung giản thể ban đầu kế thừa cách diễn đạt tiếng Trung từ phiên
bản ngay trước commit `e233c02` của kho mã nguồn này (đợt chuyển đổi bản dịch
sang tiếng Anh), đồng thời bổ sung bản dịch cho chức năng hiện tại và thống nhất
thuật ngữ giao diện. Nội dung này chỉ bản địa hóa văn bản giao diện; dữ liệu phía
máy chủ, nội dung người dùng, câu trả lời của mô hình, định danh giao thức và đầu
ra công cụ không bị viết lại.

Từ điển tiếng Việt được người bản ngữ dịch từ các khóa nguồn tiếng Anh, với thuật
ngữ được thống nhất theo cách dùng của người làm bảo mật tại Việt Nam. Phạm vi vẫn
chỉ giới hạn ở văn bản giao diện.

Từ điển tiếng Tây Ban Nha được dịch từ các khóa nguồn tiếng Anh, sử dụng cách diễn
đạt trung tính, phổ biến quốc tế trong công cụ bảo mật và công nghệ thông tin.
Phạm vi vẫn chỉ giới hạn ở văn bản giao diện.

Từ điển tiếng Đức được dịch từ các khóa nguồn tiếng Anh và tuân theo thuật ngữ
trong tài liệu tiếng Đức (`docs/i18n/README.de.md`, `docs/i18n/INSTALL.de.md`,
`docs/i18n/CONTRIBUTING.de.md`), bao gồm cách xưng hô thân mật `du`. Phạm vi vẫn
chỉ giới hạn ở văn bản giao diện.
