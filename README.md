# Hệ thống kiểm thử lỗ hổng bằng AI

> Bản lưu này được lấy từ nguồn mã nguồn mở để phục vụ **nghiên cứu, học hỏi và phân tích kỹ thuật phi thương mại**. Nó không nhằm cung cấp sản phẩm/dịch vụ thương mại hay được dùng để vận hành, bảo vệ, kiểm thử hoặc bảo đảm an toàn/an ninh cho hệ thống thực tế. Tài liệu upstream được giữ để tham khảo; việc lưu trữ không tuyên bố quyền tác giả và không thay thế giấy phép hay thông báo bản quyền của từng thành phần.

## 1. Giới thiệu

Mã nguồn upstream mô tả một hệ thống hỗ trợ đánh giá an ninh và kiểm thử lỗ hổng với sự hỗ trợ của trí tuệ nhân tạo (AI) cùng các thành phần tự động hóa. Bản lưu trong DevForge được duy trì để đọc, tìm hiểu và phân tích cấu trúc, tài liệu và cách thiết kế của dự án.

Mã nguồn được lưu tại đây nhằm phục vụ nghiên cứu, học hỏi và phân tích phi thương mại. Việc đưa mã nguồn vào repository này không đồng nghĩa với việc tuyên bố là tác giả ban đầu, chủ sở hữu toàn bộ mã nguồn gốc hoặc đại diện cho tác giả/chủ sở hữu ban đầu.

Các nội dung trong README này xác định mục đích, nguyên tắc và giới hạn sử dụng của bản lưu trữ. Đây không phải tài liệu xác nhận rằng mọi thành phần của dự án đã được kiểm toán bảo mật, cũng không phải chứng nhận rằng dự án an toàn để triển khai trong môi trường thực tế.

## 2. Mục đích học tập, nghiên cứu và phân tích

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

### 2.3. Nghiên cứu và thử nghiệm trong môi trường tách biệt

- Đọc mã nguồn, tài liệu, kiến trúc và cách các thành phần được thiết kế.
- Thử nghiệm phục vụ học tập trong phòng thí nghiệm hoặc môi trường mô phỏng tách biệt, không kết nối tới hệ thống thực tế.
- Phân tích giới hạn, giả định và rủi ro kỹ thuật được mô tả trong dự án.

### 2.4. Không dùng cho hoạt động vận hành thực tế

Bản lưu trong DevForge không nhằm cung cấp dịch vụ hoặc thực hiện hoạt động kiểm thử, bảo vệ hay đánh giá an ninh/an toàn cho tổ chức, khách hàng hoặc hệ thống thực tế. Tài liệu upstream có hướng dẫn vận hành vẫn được giữ để nghiên cứu; việc có ủy quyền riêng không làm thay đổi mục đích lưu trữ của bản sao này.

### 2.5. Môi trường thực hành

Việc thực hành (nếu có) chỉ nên diễn ra trong phòng thí nghiệm, máy ảo hoặc môi trường mô phỏng tách biệt, không dùng dữ liệu thật và không gây ảnh hưởng tới hệ thống hay bên thứ ba.

## 3. Phạm vi lưu trữ và nghiên cứu

Mục đích của bản lưu DevForge là đọc, nghiên cứu, học tập và phân tích mã nguồn/tài liệu. Không sử dụng bản lưu này như sản phẩm, dịch vụ hoặc công cụ vận hành để kiểm thử, bảo vệ hay đưa ra quyết định an toàn/an ninh cho hệ thống thực tế. Các hướng dẫn upstream về cài đặt hoặc vận hành được giữ làm tài liệu tham khảo, không phải khuyến nghị triển khai từ DevForge.

### 3.1. Phạm vi nghiên cứu

Ưu tiên phân tích tĩnh mã nguồn và tài liệu. Nếu cần chạy thử để hiểu cách hoạt động, chỉ dùng lab/mô phỏng tách biệt và dữ liệu giả lập; không kết nối hay gửi yêu cầu tới hệ thống thực tế.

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

Khi nghiên cứu dự án:

- Giữ nguyên thông báo bản quyền, ghi công và giấy phép của nguồn gốc.
- Không coi tài liệu hoặc ví dụ upstream là sự cho phép hay khuyến nghị triển khai trong môi trường thực tế.
- Không dùng bản lưu này để cung cấp sản phẩm/dịch vụ thương mại hoặc để vận hành hoạt động an toàn/an ninh thực tế.
- Nếu chạy thử nhằm hiểu mã nguồn, chỉ dùng lab/mô phỏng tách biệt và dữ liệu giả lập.
- Không công bố dữ liệu nhạy cảm; dừng thử nghiệm nếu có nguy cơ ảnh hưởng hệ thống thật hoặc bên thứ ba.

## 5. Tuyên bố miễn trừ trách nhiệm (Disclaimer)

### 5.1. Mục đích và bản chất

Bản sao trong DevForge được lưu trữ từ các nguồn mã nguồn mở nhằm phục vụ nghiên cứu, học hỏi và phân tích kỹ thuật phi thương mại. Bản sao không nhằm mục đích thương mại, không phải sản phẩm/dịch vụ vận hành an toàn/an ninh và không dành cho việc kiểm thử, bảo vệ hoặc đưa ra quyết định đối với hệ thống thực tế. README và hướng dẫn upstream được giữ để tham khảo; chúng không phải lời mời gọi hay sự cho phép triển khai.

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

Người đọc cần tuân thủ giấy phép và thông báo bản quyền của từng nguồn, không coi tài liệu tham khảo là sự cho phép vận hành hoặc kiểm thử hệ thống thực tế, và chỉ chạy thử trong môi trường lab/mô phỏng tách biệt. Bản lưu này không nhằm cung cấp dịch vụ thương mại hay dùng làm giải pháp bảo đảm an toàn/an ninh.

### 5.9. Giới hạn bảo đảm và trách nhiệm

Trong phạm vi pháp luật cho phép, mã nguồn và tài liệu được cung cấp trên cơ sở hiện trạng (**AS IS**) và khả năng sẵn có (**AS AVAILABLE**), không kèm bảo đảm rõ ràng hay ngụ ý về tính chính xác, độ tin cậy, tính đầy đủ, hoạt động liên tục, mức độ an toàn, khả năng tương thích hoặc sự phù hợp với mục đích cụ thể.

Trong phạm vi pháp luật hiện hành cho phép, người duy trì bản sao repository và người đóng góp không chịu trách nhiệm đối với tổn thất hoặc thiệt hại phát sinh từ việc sử dụng, không thể sử dụng, triển khai, sửa đổi hoặc lạm dụng dự án.

Nội dung này không loại trừ hoặc hạn chế trách nhiệm mà pháp luật áp dụng không cho phép loại trừ hoặc hạn chế. Trách nhiệm trong từng trường hợp phụ thuộc vào pháp luật, thỏa thuận liên quan và tình tiết thực tế.

### 5.10. Không phải tư vấn pháp lý hoặc chứng nhận an ninh

README chỉ mô tả mục đích, nguyên tắc và giới hạn sử dụng dự án. Nội dung này không phải tư vấn pháp lý, không thay thế ý kiến của luật sư hoặc chuyên gia có thẩm quyền và không chứng nhận rằng một hệ thống đã an toàn hay đáp ứng tiêu chuẩn bảo mật cụ thể.

Người sử dụng cần tự tìm hiểu quy định pháp luật, hợp đồng, chính sách và điều kiện áp dụng đối với hoạt động của mình.

### 5.11. Xác nhận khi tải về và sử dụng

**Việc truy cập hoặc tải bản lưu không cấp quyền kiểm thử hay truy cập hệ thống thực tế, và bản lưu này không nhằm được dùng cho hoạt động vận hành an toàn/an ninh, kể cả khi có ủy quyền riêng.**

## 6. Nguồn gốc mã nguồn và ghi nhận

Repository này lưu trữ mã nguồn từ các nguồn mã nguồn mở để phục vụ học tập, nghiên cứu và phân tích phi thương mại. Việc lưu trữ hoặc điều chỉnh mã nguồn tại đây không đồng nghĩa với việc tuyên bố là tác giả ban đầu hoặc chủ sở hữu toàn bộ các thành phần.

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

Tuyên bố phi thương mại ở trên mô tả mục đích lưu trữ của bản DevForge; nó không sửa đổi hoặc thu hẹp quyền được cấp bởi giấy phép gốc.

## 9. Thông báo cuối cùng

Bản lưu DevForge chỉ phục vụ nghiên cứu, học hỏi và phân tích kỹ thuật phi thương mại. Không dùng bản lưu như công cụ/dịch vụ để vận hành, kiểm thử, bảo vệ hoặc bảo đảm an toàn/an ninh cho hệ thống thực tế. Hãy giữ nguyên ghi công và tuân thủ giấy phép của từng nguồn mã nguồn mở.
