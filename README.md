# Hệ thống kiểm thử lỗ hổng bằng AI

> Repository này được đưa về để phục vụ **học tập, nghiên cứu, tìm hiểu kỹ thuật, thử nghiệm và phát triển** các phương pháp kiểm thử an ninh hệ thống có sự hỗ trợ của AI. Trọng tâm sử dụng là tự kiểm thử hệ thống thuộc quyền sở hữu hoặc quản lý hợp pháp, môi trường lab và hệ thống đã được chủ sở hữu ủy quyền rõ ràng.

## 1. Giới thiệu

Repository lưu trữ mã nguồn của một hệ thống hỗ trợ nghiên cứu và thực hiện các hoạt động đánh giá an ninh, kiểm thử lỗ hổng với sự hỗ trợ của trí tuệ nhân tạo (AI) và các thành phần tự động hóa.

Mã nguồn được đưa về nhằm giúp người sử dụng có thể đọc, tìm hiểu, thử nghiệm, đánh giá kỹ thuật và phát triển kiến thức chuyên môn. Việc đưa mã nguồn vào repository này không đồng nghĩa với việc tuyên bố là tác giả ban đầu, chủ sở hữu toàn bộ mã nguồn gốc hoặc đại diện cho tác giả/chủ sở hữu ban đầu.

Các nội dung trong README này xác định mục đích, nguyên tắc và giới hạn sử dụng của bản lưu trữ. Đây không phải tài liệu xác nhận rằng mọi thành phần của dự án đã được kiểm toán bảo mật, cũng không phải chứng nhận rằng dự án an toàn để triển khai trong môi trường thực tế.

## 2. Mục đích học tập, nghiên cứu và phát triển

### 2.1. Nghiên cứu an ninh thông tin

- Tìm hiểu kiến trúc và nguyên lý hoạt động của hệ thống kiểm thử bảo mật có ứng dụng AI.
- Nghiên cứu quy trình Security Testing, Vulnerability Assessment, Penetration Testing và Security Auditing.
- Tìm hiểu cách nhận diện, phân loại, xác minh và đánh giá mức độ ảnh hưởng của vấn đề bảo mật.
- Nghiên cứu cách ghi nhận bằng chứng, xây dựng báo cáo kỹ thuật và kiểm thử lại sau khi khắc phục.
- Đánh giá giới hạn của công cụ tự động, các trường hợp phát hiện sai và những rủi ro khi vận hành.

### 2.2. Nghiên cứu AI và Agent

- Tìm hiểu khả năng ứng dụng LLM, AI và Agent trong quy trình đánh giá an ninh.
- Nghiên cứu cách phân chia nhiệm vụ, điều phối tác vụ và trao đổi thông tin giữa các thành phần tự động.
- Đánh giá độ chính xác, tính nhất quán, khả năng giải thích và khả năng kiểm chứng của kết quả do AI hỗ trợ tạo ra.
- Nghiên cứu cơ chế giới hạn phạm vi, phê duyệt hành động, ghi nhật ký và giám sát hoạt động tự động.
- Đánh giá nguy cơ AI hiểu sai yêu cầu, suy diễn thiếu căn cứ hoặc thực hiện hành động ngoài dự kiến.

### 2.3. Tự kiểm thử và nâng cao khả năng phòng vệ

- Kiểm thử ứng dụng, dịch vụ, máy chủ, thiết bị, mạng và hạ tầng thuộc quyền sở hữu hoặc quản lý hợp pháp.
- Đánh giá cấu hình bảo mật và xác định những điểm cần cải thiện.
- Thử nghiệm biện pháp khắc phục, kiểm thử lại và xác nhận kết quả.
- Sử dụng kết quả nghiên cứu để cải thiện thiết kế, cấu hình, vận hành và khả năng bảo vệ hệ thống.

### 2.4. Kiểm thử theo ủy quyền

Có thể sử dụng dự án trong hoạt động đánh giá an ninh cho tổ chức, doanh nghiệp, khách hàng hoặc bên thứ ba khi đã có sự cho phép hợp pháp của chủ sở hữu hệ thống hoặc người có thẩm quyền.

Sự cho phép cần đủ rõ để xác định người thực hiện, tài sản được kiểm thử, thời hạn, phương pháp, giới hạn tác động, điều kiện dừng và cách xử lý dữ liệu. Người thực hiện phải tuân thủ đúng phạm vi đã được chấp thuận; không tự ý mở rộng sang tài sản hoặc hoạt động khác.

### 2.5. Môi trường thực hành

Dự án có thể được nghiên cứu trong phòng lab, máy ảo, hệ thống mô phỏng, ứng dụng thực hành hoặc môi trường kiểm thử riêng. Người vận hành cần bảo đảm mình có quyền kiểm soát hợp pháp đối với môi trường đó và việc thử nghiệm không gây ảnh hưởng ngoài dự kiến.

## 3. Phạm vi được phép sử dụng

| Đối tượng/môi trường | Điều kiện |
|---|---|
| Hệ thống cá nhân | Thuộc quyền sở hữu hoặc quyền quản lý hợp pháp của người thực hiện. |
| Hệ thống nội bộ | Có thẩm quyền hoặc được tổ chức/người có thẩm quyền giao nhiệm vụ. |
| Hệ thống khách hàng/bên thứ ba | Có chấp thuận hoặc ủy quyền hợp pháp, phạm vi được xác định. |
| Bug Bounty / Vulnerability Disclosure | Tuân thủ chính sách, phạm vi tài sản và quy tắc của chương trình. |
| Phòng lab / máy ảo / mô phỏng | Được thiết lập hoặc được phép sử dụng hợp pháp. |
| Hạ tầng Cloud / dịch vụ thuê ngoài | Tuân thủ quyền hạn của chủ tài khoản, hợp đồng và chính sách nhà cung cấp; có chấp thuận cần thiết đối với hoạt động ảnh hưởng hạ tầng dùng chung. |
| Hệ thống công khai trên Internet | Chỉ kiểm thử khi có quyền hợp pháp và sự cho phép phù hợp. Khả năng truy cập công khai không phải là sự cho phép kiểm thử. |

### 3.1. Xác định phạm vi (Scope)

Trước khi kiểm thử hệ thống thực tế, cần xác định:

1. **Mục tiêu:** tài sản nào được phép kiểm thử.
2. **Phạm vi:** tên miền, địa chỉ IP, ứng dụng, API, tài khoản, môi trường và thành phần được bao gồm hoặc loại trừ.
3. **Thẩm quyền:** căn cứ sở hữu, quản lý hoặc ủy quyền.
4. **Thời gian:** thời điểm bắt đầu, kết thúc và khung giờ được phép.
5. **Phương pháp:** loại kiểm thử được chấp thuận và hành động bị hạn chế.
6. **Mức độ tác động:** giới hạn tải, tần suất, dữ liệu và mức can thiệp.
7. **Điều kiện dừng:** đầu mối liên hệ và cách dừng khi có sự cố hoặc yêu cầu từ chủ sở hữu.
8. **Xử lý kết quả:** cách lưu trữ, báo cáo, bàn giao và xóa dữ liệu.

Không mở rộng phạm vi dựa trên suy đoán, mối liên hệ kỹ thuật, kết quả phát hiện hoặc khả năng truy cập.

### 3.2. Những điều không tạo ra quyền kiểm thử

Các tình huống sau không tự động đồng nghĩa với việc được phép kiểm thử:

- Website, máy chủ hoặc dịch vụ có thể truy cập công khai.
- Địa chỉ IP hoặc tên miền xuất hiện trong kết quả tìm kiếm.
- Hệ thống không có xác thực hoặc có cấu hình bảo mật yếu.
- Người thực hiện có tài khoản thông thường trên một dịch vụ.
- Người thực hiện phát hiện được dữ liệu hoặc dấu hiệu của lỗ hổng.
- Hoạt động được mô tả là nghiên cứu, học thuật, phi lợi nhuận hoặc thử nghiệm.

Khi chưa xác định được quyền và phạm vi cho phép, không thực hiện hoạt động có khả năng tác động đến hệ thống đó.

## 4. Nguyên tắc sử dụng có trách nhiệm

Người sử dụng cần tuân thủ các nguyên tắc sau:

- Chỉ kiểm thử trong phạm vi có quyền hợp pháp.
- Không coi kết quả tự phát hiện là sự cho phép thực hiện bước kiểm thử tiếp theo.
- Không tự ý mở rộng mục tiêu, phương pháp hoặc mức độ tác động.
- Ưu tiên môi trường thử nghiệm tách biệt và dữ liệu không nhạy cảm.
- Hạn chế tối đa tác động đến tính bảo mật, toàn vẹn và khả dụng của hệ thống.
- Không thu thập, lưu giữ hoặc công bố dữ liệu không cần thiết.
- Dừng hoạt động khi phát hiện nguy cơ vượt phạm vi hoặc ảnh hưởng ngoài dự kiến.
- Ghi nhận phương pháp, thời điểm, phạm vi và bằng chứng để kết quả có thể được xác minh.
- Thông báo cho chủ sở hữu theo thỏa thuận khi phát hiện vấn đề cần xử lý.
- Bảo vệ thông tin thu thập được và tuân thủ nghĩa vụ bảo mật liên quan.

## 5. Tuyên bố miễn trừ trách nhiệm (Disclaimer)

### 5.1. Mục đích và bản chất

Dự án được lưu trữ nhằm phục vụ học tập, nghiên cứu, thử nghiệm và phát triển công nghệ bảo mật. Mã nguồn, tài liệu và công cụ không phải lời khuyến khích, lời mời gọi hoặc sự cho phép thực hiện hành vi truy cập, kiểm thử, can thiệp hay khai thác trái phép.

Người sử dụng tự xác định mục đích, quyền hạn và tính hợp pháp của hoạt động dự kiến thực hiện.

### 5.2. Không cấp quyền đối với hệ thống bên thứ ba

Việc repository công khai, tải mã nguồn, cài đặt, cấu hình hoặc vận hành dự án không tạo ra quyền truy cập, quyền kiểm thử hay quyền khai thác đối với hệ thống của tổ chức hoặc cá nhân khác.

Repository này không đại diện cho chủ sở hữu của hệ thống mục tiêu và không thay thế văn bản ủy quyền, hợp đồng, chính sách chương trình hoặc sự chấp thuận hợp pháp của chủ thể có thẩm quyền.

### 5.3. Hành vi không được phép

Không sử dụng dự án để thực hiện hoặc hỗ trợ hoạt động trái pháp luật, trái quyền của chủ sở hữu hoặc vượt quá phạm vi được cấp phép, bao gồm:

- Truy cập, dò quét, kiểm thử hoặc khai thác hệ thống khi không có quyền hợp pháp.
- Xâm nhập trái phép, chiếm quyền điều khiển hoặc can thiệp vào hoạt động hệ thống.
- Truy xuất, thu thập, sao chép, tiết lộ, sửa đổi hoặc phá hủy dữ liệu không được phép.
- Làm gián đoạn dịch vụ, gây quá tải hoặc cố ý làm suy giảm khả năng hoạt động của hệ thống.
- Sử dụng tài khoản, thông tin xác thực hoặc quyền truy cập không thuộc quyền sử dụng hợp pháp.
- Phát tán mã độc hoặc gây thiệt hại cho cá nhân, tổ chức hay bên thứ ba.
- Che giấu hoạt động trái phép, né tránh cơ chế kiểm soát hoặc tiếp tục hoạt động sau khi quyền kiểm thử hết hạn, bị thu hồi hoặc có yêu cầu dừng.
- Dùng kết quả kiểm thử để đe dọa, tống tiền, xâm phạm quyền riêng tư hoặc trục lợi bất hợp pháp.

Danh sách này nêu các nhóm hành vi điển hình, không giới hạn những nghĩa vụ pháp lý khác.

### 5.4. Rủi ro kỹ thuật

Công cụ kiểm thử có thể tạo ra tác động ngay cả khi được sử dụng với mục đích hợp pháp. Rủi ro có thể bao gồm:

- Tăng tải CPU, bộ nhớ, băng thông, số lượng kết nối hoặc tài nguyên hệ thống.
- Làm chậm, gián đoạn hoặc khiến một phần dịch vụ không thể hoạt động bình thường.
- Thay đổi trạng thái ứng dụng, dữ liệu, cấu hình hoặc phiên làm việc.
- Kích hoạt cơ chế phòng vệ, khóa tài khoản hoặc phát sinh cảnh báo an ninh.
- Tạo dữ liệu thử nghiệm, nhật ký hoặc tệp phát sinh cần xử lý sau kiểm thử.
- Ảnh hưởng đến dịch vụ dùng chung, hệ thống phụ thuộc hoặc bên thứ ba.
- Làm lộ thông tin nhạy cảm do cấu hình, lưu trữ hoặc truyền dữ liệu không an toàn.

Người vận hành cần đánh giá rủi ro, chọn môi trường phù hợp, thiết lập giới hạn và có phương án dừng/khôi phục. Không có biện pháp nào bảo đảm loại bỏ hoàn toàn mọi rủi ro.

### 5.5. Rủi ro và giới hạn của AI/Agent

AI và Agent không phải thành phần luôn chính xác hoặc luôn hành động đúng dự kiến:

- AI có thể hiểu sai yêu cầu, ngữ cảnh, mục tiêu hoặc phạm vi kiểm thử.
- AI có thể tạo nhận định không chính xác, suy diễn thiếu căn cứ hoặc kết luận không đầy đủ.
- Kết quả có thể có dương tính giả (False Positive), âm tính giả (False Negative) hoặc chưa đủ bằng chứng.
- Agent có thể chọn hành động không phù hợp, lặp tác vụ hoặc gây tác động ngoài dự kiến.
- Nội dung từ website, tài liệu và dữ liệu đầu vào có thể chứa chỉ dẫn không đáng tin cậy; không mặc nhiên coi chúng là mệnh lệnh hợp lệ.
- Kết quả do AI tạo ra không thay thế xác minh kỹ thuật, đánh giá chuyên môn hoặc phê duyệt cần thiết.

Người sử dụng cần giám sát hoạt động tự động, giới hạn quyền của Agent, kiểm tra kết quả và áp dụng phê duyệt phù hợp đối với hành động có khả năng gây tác động đáng kể. Không cấp quyền rộng hơn mức cần thiết.

### 5.6. Độ chính xác và tính đầy đủ

Không bảo đảm dự án phát hiện được toàn bộ lỗ hổng, xác định chính xác mọi rủi ro hoặc đưa ra kết luận phù hợp trong mọi môi trường.

Kết quả phụ thuộc vào phiên bản phần mềm, cấu hình, quyền truy cập, dữ liệu đầu vào, môi trường vận hành, công cụ tích hợp và mô hình AI được sử dụng.

Không phát hiện lỗ hổng không chứng minh hệ thống hoàn toàn an toàn. Một cảnh báo tự động cũng không đủ để kết luận có lỗ hổng nếu chưa được xác minh bằng phương pháp phù hợp.

Mọi kết quả quan trọng cần được xem xét trong bối cảnh kỹ thuật cụ thể và kiểm chứng trước khi dùng làm căn cứ ra quyết định.

### 5.7. Dữ liệu, quyền riêng tư và thông tin nhạy cảm

Quá trình kiểm thử có thể tiếp xúc với:

- Dữ liệu cá nhân và thông tin định danh.
- Tài khoản, mật khẩu, session, cookie và thông tin xác thực.
- API Key, access token, secret key và cấu hình bí mật.
- Nội dung request/response, dữ liệu truyền qua mạng và thông tin phiên.
- Nhật ký hệ thống, dữ liệu ứng dụng và bằng chứng kiểm thử.
- Thông tin nội bộ, dữ liệu khách hàng hoặc bí mật kinh doanh.

Người sử dụng có trách nhiệm:

1. Chỉ thu thập dữ liệu cần thiết và phù hợp với phạm vi được phép.
2. Không cố ý truy cập hoặc khai thác dữ liệu ngoài phạm vi.
3. Bảo vệ thông tin xác thực, khóa bí mật và dữ liệu thu thập.
4. Hạn chế quyền truy cập vào báo cáo, nhật ký và bằng chứng.
5. Không đưa dữ liệu nhạy cảm vào dịch vụ AI hoặc dịch vụ bên ngoài khi chưa đánh giá điều kiện xử lý và chưa có căn cứ cho phép.
6. Lưu trữ, chia sẻ, bàn giao và xóa dữ liệu theo thỏa thuận, chính sách áp dụng và quy định pháp luật.
7. Che giấu hoặc loại bỏ thông tin nhạy cảm trước khi công bố báo cáo hay ví dụ nghiên cứu.

Không mặc định rằng dữ liệu lưu cục bộ, dữ liệu gửi đến mô hình AI hoặc dữ liệu ghi trong nhật ký đều đã được bảo vệ đầy đủ.

### 5.8. Trách nhiệm của người sử dụng

Người sử dụng chịu trách nhiệm đối với việc lựa chọn mục tiêu, xác định quyền hạn, xin phép, cấu hình, triển khai và vận hành dự án, bao gồm:

- Bảo đảm có quyền hợp pháp trước khi kiểm thử.
- Xác định và duy trì phạm vi được chấp thuận.
- Tuân thủ điều kiện của chủ sở hữu, khách hàng, chương trình Bug Bounty và nhà cung cấp dịch vụ.
- Đánh giá rủi ro và áp dụng biện pháp hạn chế tác động.
- Giám sát hoạt động tự động và xác minh kết quả.
- Bảo vệ dữ liệu, thông tin xác thực và bằng chứng.
- Dừng hoạt động khi có nguy cơ vượt phạm vi hoặc gây ảnh hưởng không được phép.
- Chịu trách nhiệm đối với hành vi của mình theo quy định pháp luật áp dụng.

### 5.9. Giới hạn bảo đảm và trách nhiệm

Trong phạm vi pháp luật cho phép, mã nguồn và tài liệu được cung cấp trên cơ sở hiện trạng (**AS IS**) và khả năng sẵn có (**AS AVAILABLE**), không kèm bảo đảm rõ ràng hay ngụ ý về tính chính xác, độ tin cậy, tính đầy đủ, hoạt động liên tục, mức độ an toàn, khả năng tương thích hoặc sự phù hợp với mục đích cụ thể.

Trong phạm vi pháp luật hiện hành cho phép, người duy trì bản sao repository và người đóng góp không chịu trách nhiệm đối với tổn thất hoặc thiệt hại phát sinh từ việc sử dụng, không thể sử dụng, triển khai, sửa đổi hoặc lạm dụng dự án.

Nội dung này không loại trừ hoặc hạn chế trách nhiệm mà pháp luật áp dụng không cho phép loại trừ hoặc hạn chế. Trách nhiệm trong từng trường hợp phụ thuộc vào pháp luật, thỏa thuận liên quan và tình tiết thực tế.

### 5.10. Không phải tư vấn pháp lý hoặc chứng nhận an ninh

README chỉ mô tả mục đích, nguyên tắc và giới hạn sử dụng dự án. Nội dung này không phải tư vấn pháp lý, không thay thế ý kiến của luật sư hoặc chuyên gia có thẩm quyền và không chứng nhận rằng một hệ thống đã an toàn hay đáp ứng tiêu chuẩn bảo mật cụ thể.

Người sử dụng cần tự tìm hiểu quy định pháp luật, hợp đồng, chính sách và điều kiện áp dụng đối với hoạt động của mình.

### 5.11. Xác nhận khi tải về và sử dụng

**Việc truy cập, tải xuống, sao chép, cài đặt, sửa đổi hoặc sử dụng repository không đồng nghĩa với việc người sử dụng được cấp quyền truy cập, kiểm thử hoặc khai thác bất kỳ hệ thống nào của bên thứ ba.**

Nếu không xác định được quyền hạn hoặc không đáp ứng điều kiện sử dụng hợp pháp, không tiến hành kiểm thử trên hệ thống liên quan.

## 6. Nguồn gốc mã nguồn và ghi nhận

Repository này là bản mã nguồn được đưa về để phục vụ học tập, nghiên cứu và phát triển. Việc lưu trữ hoặc điều chỉnh mã nguồn tại đây không đồng nghĩa với việc tuyên bố là tác giả ban đầu hoặc chủ sở hữu toàn bộ các thành phần.

- Quyền tác giả và quyền sở hữu trí tuệ đối với mã nguồn gốc thuộc về các chủ thể có quyền tương ứng.
- Thư viện, gói phụ thuộc, tài nguyên, mô hình và công cụ của bên thứ ba có thể có giấy phép riêng.
- Việc sửa đổi hoặc bổ sung trong repository này không làm mất hiệu lực thông báo bản quyền và nghĩa vụ cấp phép của mã nguồn gốc.
- Người sử dụng cần kiểm tra LICENSE, thông báo bản quyền và giấy phép của các thành phần phụ thuộc trước khi sử dụng lại hoặc phân phối.

Không xóa hoặc thay đổi thông báo bản quyền, giấy phép hay ghi nhận tác giả gốc trái với điều kiện áp dụng.

## 7. Quyền sở hữu trí tuệ và phân phối lại

Việc công khai repository không có nghĩa mọi thành phần bên trong đều thuộc quyền sở hữu của người duy trì repository hoặc được phép sử dụng không giới hạn.

Trước khi phân phối lại, tích hợp vào sản phẩm khác hoặc phát hành bản sửa đổi, cần:

- Xác định giấy phép áp dụng cho từng thành phần.
- Giữ lại thông báo bản quyền và ghi nhận bắt buộc.
- Tuân thủ nghĩa vụ cung cấp mã nguồn, thông báo thay đổi hoặc điều kiện khác nếu giấy phép yêu cầu.
- Không sử dụng nhãn hiệu, tên gọi hoặc tài sản trí tuệ của chủ thể khác theo cách gây hiểu nhầm về quan hệ sở hữu, tài trợ hoặc chứng thực.
- Kiểm tra quyền phân phối đối với tài nguyên, mô hình, dữ liệu và dịch vụ bên thứ ba.

## 8. Giấy phép

Tệp [LICENSE](LICENSE) trong repository chứa văn bản **GNU Affero General Public License v3.0 (AGPL-3.0)**. Người sử dụng cần đọc toàn bộ giấy phép và xác định các điều khoản áp dụng đối với mã nguồn được phân phối trong repository.

Các thư viện, gói phụ thuộc, tài nguyên và thành phần của bên thứ ba có thể chịu giấy phép riêng. README này không cấp thêm quyền, không thay thế giấy phép và không loại bỏ nghĩa vụ được quy định trong các giấy phép tương ứng.

## 9. Thông báo cuối cùng

Dự án được lưu trữ với định hướng học tập, nghiên cứu, thử nghiệm và phát triển công nghệ kiểm thử bảo mật có trách nhiệm.

**Chỉ kiểm thử hệ thống thuộc quyền sở hữu/quản lý hợp pháp hoặc hệ thống đã được ủy quyền; luôn tôn trọng phạm vi cho phép, bảo vệ dữ liệu và chịu trách nhiệm đối với hoạt động của mình.**

Người sử dụng cần đọc và hiểu các nguyên tắc trên trước khi triển khai dự án trong bất kỳ môi trường nào.
