# Hệ thống kiểm thử lỗ hổng bằng AI

## Mục đích sử dụng

Dự án này được đưa về nhằm phục vụ mục đích **học tập, nghiên cứu, tìm hiểu kỹ thuật, thử nghiệm và phát triển** các phương pháp, công cụ và quy trình kiểm thử an ninh hệ thống có sự hỗ trợ của trí tuệ nhân tạo (AI).

Việc nghiên cứu và sử dụng dự án hướng đến các mục đích hợp pháp, bao gồm:

- Tự kiểm thử, đánh giá và xác định các điểm yếu bảo mật trên hệ thống, ứng dụng, máy chủ, mạng và hạ tầng thuộc quyền sở hữu hoặc quyền quản lý hợp pháp của người sử dụng.
- Kiểm thử, đánh giá an ninh đối với hệ thống của tổ chức, cá nhân hoặc bên thứ ba khi đã được chủ sở hữu hoặc người có thẩm quyền **ủy quyền, cho phép rõ ràng**.
- Nghiên cứu cách thức hoạt động của các kỹ thuật kiểm thử bảo mật, phân tích lỗ hổng, xác minh phát hiện và đánh giá mức độ ảnh hưởng.
- Thử nghiệm trong môi trường phòng lab, môi trường mô phỏng, máy ảo hoặc môi trường kiểm thử được thiết lập riêng.
- Nghiên cứu, điều chỉnh và phát triển mã nguồn nhằm phục vụ việc học tập, nâng cao năng lực kỹ thuật và cải thiện khả năng bảo vệ hệ thống.

**Nguyên tắc sử dụng:** Mọi hoạt động kiểm thử phải nằm trong phạm vi được phép. Người sử dụng cần xác định rõ mục tiêu, phạm vi, thời gian, phương pháp và giới hạn kiểm thử trước khi thực hiện. Việc một hệ thống có thể truy cập công khai trên Internet không đồng nghĩa với việc người sử dụng được quyền kiểm thử hệ thống đó.

---

## Tuyên bố miễn trừ trách nhiệm (Disclaimer)

### 1. Phạm vi và mục đích

Dự án được cung cấp cho mục đích học tập, nghiên cứu, thử nghiệm và phát triển công nghệ bảo mật. Các nội dung, mã nguồn và công cụ trong dự án không nhằm khuyến khích hoặc hỗ trợ hành vi truy cập, kiểm thử, can thiệp hay khai thác trái phép hệ thống của tổ chức hoặc cá nhân khác.

### 2. Yêu cầu về quyền sử dụng và ủy quyền

Người sử dụng chỉ được tiến hành kiểm thử trên:

- Hệ thống, thiết bị, ứng dụng, máy chủ hoặc hạ tầng thuộc quyền sở hữu hoặc quản lý hợp pháp của mình.
- Hệ thống mà người sử dụng đã được chủ sở hữu hoặc người có thẩm quyền cho phép, ủy quyền hợp pháp để thực hiện hoạt động kiểm thử.
- Môi trường thực hành, phòng lab, mô phỏng hoặc môi trường kiểm thử được thiết lập để phục vụ nghiên cứu.

Đối với hoạt động kiểm thử theo ủy quyền, người sử dụng có trách nhiệm tuân thủ đúng phạm vi và điều kiện đã được thống nhất. Không được tự ý mở rộng mục tiêu, phương pháp hoặc mức độ tác động vượt quá quyền hạn được cấp.

### 3. Những hành vi không được phép

Không sử dụng dự án để:

- Truy cập, dò quét, kiểm thử hoặc khai thác lỗ hổng trên hệ thống khi chưa có quyền hợp pháp.
- Xâm nhập trái phép, chiếm quyền điều khiển hoặc can thiệp vào hoạt động bình thường của hệ thống.
- Thu thập, truy xuất, tiết lộ, sửa đổi hoặc phá hủy dữ liệu khi không được phép.
- Phát tán mã độc, thực hiện hành vi gây gián đoạn dịch vụ hoặc gây thiệt hại cho cá nhân, tổ chức khác.
- Thực hiện bất kỳ hoạt động nào vi phạm pháp luật hoặc vượt quá phạm vi ủy quyền.

### 4. Rủi ro trong quá trình sử dụng

Các công cụ kiểm thử an ninh, kể cả khi được sử dụng với mục đích hợp pháp, vẫn có thể tạo ra rủi ro như:

- Làm tăng tải hoặc ảnh hưởng đến tính ổn định, khả năng sẵn sàng của hệ thống mục tiêu.
- Gây thay đổi dữ liệu, trạng thái dịch vụ hoặc cấu hình hệ thống.
- Tạo ra kết quả sai lệch, phát hiện nhầm hoặc đánh giá không chính xác.
- Làm lộ thông tin nhạy cảm nếu cấu hình, dữ liệu kiểm thử hoặc môi trường vận hành không được bảo vệ phù hợp.

Người sử dụng cần đánh giá rủi ro, thiết lập biện pháp bảo vệ, sao lưu dữ liệu cần thiết và ưu tiên thực hiện kiểm thử trong môi trường an toàn. Không nên mặc định rằng kết quả do công cụ hoặc AI tạo ra luôn chính xác.

### 5. Trách nhiệm của người sử dụng

Người sử dụng tự chịu trách nhiệm đối với:

- Việc xác định tính hợp pháp của mục tiêu và hoạt động kiểm thử.
- Việc có được sự chấp thuận hoặc ủy quyền cần thiết trước khi tiến hành.
- Việc cấu hình, triển khai và vận hành công cụ đúng phạm vi được phép.
- Việc bảo vệ dữ liệu, thông tin xác thực và bằng chứng thu thập trong quá trình kiểm thử.
- Mọi hành vi và hậu quả phát sinh từ cách thức sử dụng dự án của mình.

### 6. Giới hạn trách nhiệm

Mã nguồn và tài liệu được cung cấp trên cơ sở hiện trạng (**AS IS**), không kèm theo bất kỳ cam kết hay bảo đảm nào, dù rõ ràng hay ngụ ý, về tính chính xác, độ tin cậy, khả năng hoạt động liên tục, mức độ an toàn hoặc sự phù hợp với một mục đích cụ thể.

Trong phạm vi pháp luật hiện hành cho phép, tác giả, người duy trì bản sao này và những người đóng góp không chịu trách nhiệm đối với thiệt hại, tổn thất, tranh chấp hoặc hậu quả phát sinh từ việc sử dụng, triển khai, sửa đổi hoặc lạm dụng dự án. Nội dung miễn trừ này không loại trừ những trách nhiệm mà pháp luật không cho phép miễn trừ.

**Việc tải xuống, sao chép, cài đặt hoặc sử dụng dự án không đồng nghĩa với việc được cấp quyền truy cập hay kiểm thử bất kỳ hệ thống nào của bên thứ ba.**

---

## Nguồn mã và ghi nhận

Dự án được đưa về từ một mã nguồn có sẵn để phục vụ học tập, nghiên cứu và phát triển. Việc đưa mã nguồn về, lưu trữ hoặc điều chỉnh trong repository này không đồng nghĩa với việc tuyên bố sở hữu toàn bộ mã nguồn gốc.

Quyền tác giả, quyền sở hữu trí tuệ và các điều khoản cấp phép đối với mã nguồn gốc vẫn thuộc về các chủ thể có quyền tương ứng. Người sử dụng cần tham khảo thông tin bản quyền, giấy phép và các thông báo ghi nhận có trong repository trước khi sao chép, sửa đổi, phân phối hoặc sử dụng lại mã nguồn.

## Giấy phép

Mã nguồn trong repository này được cung cấp theo giấy phép **GNU Affero General Public License v3.0 (AGPL-3.0)**, theo nội dung giấy phép và các thông báo bản quyền đi kèm.

Xem tệp [LICENSE](LICENSE) để biết đầy đủ các điều khoản. Việc sử dụng, sửa đổi và phân phối mã nguồn phải tuân thủ giấy phép áp dụng.
