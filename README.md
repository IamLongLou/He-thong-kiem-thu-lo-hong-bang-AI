# Hệ thống kiểm thử lỗ hổng bằng AI

> **Mục đích:** Học tập, nghiên cứu, thử nghiệm và phát triển năng lực kiểm thử an ninh hệ thống; ưu tiên việc tự đánh giá các hệ thống thuộc quyền sở hữu hoặc quản lý hợp pháp và các hệ thống đã được chủ sở hữu ủy quyền rõ ràng.

---

## 1. Giới thiệu dự án

Repository này lưu trữ mã nguồn của một hệ thống hỗ trợ kiểm thử và đánh giá lỗ hổng bảo mật có ứng dụng trí tuệ nhân tạo (AI).

Dự án được đưa về nhằm phục vụ việc học tập, nghiên cứu, tìm hiểu kỹ thuật, thử nghiệm và phát triển. Việc lưu trữ mã nguồn tại repository này không nhằm tuyên bố quyền sở hữu đối với mã nguồn gốc, cũng không mặc nhiên trao cho bất kỳ ai quyền kiểm thử các hệ thống được kết nối, đề cập hoặc có thể truy cập thông qua dự án.

Các hoạt động nghiên cứu có thể bao gồm tìm hiểu quy trình kiểm thử bảo mật, phương pháp phát hiện và xác minh lỗ hổng, cách tổ chức kết quả đánh giá, khả năng ứng dụng AI/Agent trong công việc an ninh thông tin và những biện pháp kiểm soát cần thiết khi tự động hóa.

**Mục đích nghiên cứu không làm thay đổi yêu cầu về quyền truy cập và sự cho phép.** Mọi hoạt động tác động đến hệ thống thực tế phải có căn cứ cho phép hợp pháp và nằm trong phạm vi được chấp thuận.

## 2. Mục đích học tập, nghiên cứu và phát triển

Việc đưa dự án về và nghiên cứu mã nguồn hướng đến các mục tiêu sau:

### 2.1. Học tập và nghiên cứu chuyên môn

- Tìm hiểu kiến trúc, thành phần, cách tổ chức và nguyên lý hoạt động của một hệ thống kiểm thử bảo mật có hỗ trợ AI.
- Nghiên cứu các khái niệm và quy trình liên quan đến Security Testing, Penetration Testing, Vulnerability Assessment và Security Auditing.
- Tìm hiểu phương pháp nhận diện, phân loại, xác minh và đánh giá mức độ ảnh hưởng của các vấn đề bảo mật.
- Nghiên cứu cách xây dựng báo cáo kỹ thuật, lưu trữ bằng chứng và trình bày kết quả kiểm thử có thể kiểm chứng.
- Tìm hiểu những giới hạn, sai số và rủi ro có thể phát sinh khi sử dụng công cụ tự động.

### 2.2. Nghiên cứu AI và tự động hóa

- Tìm hiểu khả năng ứng dụng mô hình ngôn ngữ lớn (LLM), AI và Agent trong quy trình đánh giá an ninh.
- Nghiên cứu cách phân chia nhiệm vụ, điều phối tác vụ và kiểm soát hoạt động của các thành phần tự động.
- Đánh giá độ chính xác, tính nhất quán, khả năng giải thích và khả năng kiểm chứng của kết quả do AI hỗ trợ tạo ra.
- Nghiên cứu cơ chế giới hạn phạm vi, phê duyệt hành động, ghi nhật ký và giám sát hoạt động tự động.
- Đánh giá nguy cơ AI hiểu sai yêu cầu, suy diễn không có căn cứ hoặc thực hiện hành động ngoài dự kiến.

### 2.3. Tự kiểm thử và nâng cao năng lực phòng vệ

- Tự kiểm thử các ứng dụng, dịch vụ, máy chủ, thiết bị, mạng và hạ tầng thuộc quyền sở hữu hoặc quyền quản lý hợp pháp.
- Đánh giá cấu hình bảo mật, xác định điểm yếu và kiểm tra hiệu quả của các biện pháp phòng vệ.
- Thử nghiệm quy trình khắc phục, kiểm thử lại và xác nhận vấn đề đã được xử lý.
- Sử dụng kết quả kiểm thử để cải thiện thiết kế, cấu hình, vận hành và khả năng bảo vệ hệ thống.

### 2.4. Kiểm thử theo ủy quyền

Dự án có thể được sử dụng trong hoạt động đánh giá an ninh cho tổ chức, doanh nghiệp, khách hàng hoặc bên thứ ba **khi người thực hiện đã được chủ sở hữu hệ thống hoặc người có thẩm quyền cho phép hợp pháp**.

Việc cho phép cần xác định được phạm vi và điều kiện thực hiện. Tùy trường hợp, nội dung chấp thuận nên thể hiện tối thiểu:

- Chủ thể cấp phép và người/đơn vị được phép thực hiện.
- Tài sản, tên miền, địa chỉ IP, ứng dụng hoặc môi trường nằm trong phạm vi kiểm thử.
- Thời hạn và khung thời gian được phép thực hiện.
- Loại hoạt động, phương pháp và mức độ kiểm thử được chấp thuận.
- Những hoạt động bị loại trừ hoặc giới hạn.
- Điều kiện dừng kiểm thử, đầu mối liên hệ và quy trình thông báo sự cố.
- Quy định về dữ liệu, bằng chứng, lưu trữ và công bố kết quả.

Người thực hiện phải tuân thủ phạm vi được cấp. Sự cho phép đối với một tài sản không mặc nhiên mở rộng sang tài sản khác, kể cả khi các tài sản đó có liên quan về kỹ thuật hoặc cùng nằm trong một hạ tầng.

### 2.5. Môi trường thực hành và mô phỏng

Dự án cũng có thể được nghiên cứu trong môi trường phòng lab, máy ảo, hệ thống mô phỏng, ứng dụng cố ý có lỗ hổng hoặc môi trường kiểm thử được thiết lập riêng. Người vận hành cần bảo đảm môi trường đó thuộc quyền kiểm soát hợp pháp của mình và không gây ảnh hưởng ngoài phạm vi dự kiến.

## 3. Phạm vi sử dụng và nguyên tắc cấp phép

### 3.1. Các trường hợp có thể thực hiện kiểm thử

| Môi trường hoặc đối tượng | Điều kiện |
|---|---|
| Hệ thống cá nhân | Thuộc quyền sở hữu hoặc quyền quản lý hợp pháp của người thực hiện. |
| Hệ thống nội bộ của tổ chức | Có thẩm quyền hoặc được tổ chức/người có thẩm quyền giao nhiệm vụ. |
| Hệ thống của khách hàng hoặc bên thứ ba | Có sự chấp thuận hoặc ủy quyền hợp pháp, với phạm vi xác định. |
| Chương trình Bug Bounty / Vulnerability Disclosure | Tuân thủ chính sách, phạm vi tài sản, quy tắc và giới hạn của chương trình. |
| Phòng lab, máy ảo, môi trường mô phỏng | Được thiết lập hoặc được phép sử dụng hợp pháp cho mục đích kiểm thử. |
| Hạ tầng đám mây hoặc dịch vụ thuê ngoài | Tuân thủ quyền hạn của chủ tài khoản, hợp đồng và chính sách của nhà cung cấp; có chấp thuận cần thiết khi hoạt động có thể ảnh hưởng đến hạ tầng dùng chung. |
| Hệ thống công khai trên Internet | Chỉ thực hiện khi có quyền hợp pháp và sự cho phép phù hợp; khả năng truy cập công khai không phải là sự cho phép kiểm thử. |

### 3.2. Nguyên tắc giới hạn phạm vi (Scope)

Trước khi kiểm thử hệ thống thực tế, người thực hiện cần xác định rõ:

1. **Mục tiêu:** Tài sản nào được phép kiểm thử.
2. **Phạm vi:** Tên miền, địa chỉ IP, ứng dụng, API, tài khoản, môi trường và thành phần được bao gồm hoặc loại trừ.
3. **Thẩm quyền:** Căn cứ sở hữu, quản lý hoặc văn bản/chấp thuận ủy quyền.
4. **Thời gian:** Khoảng thời gian được phép thực hiện.
5. **Phương pháp:** Những loại kiểm thử được chấp thuận và những hành động bị hạn chế.
6. **Mức độ tác động:** Giới hạn tải, tần suất, dữ liệu và mức độ can thiệp cho phép.
7. **Điều kiện dừng:** Cách dừng hoạt động khi có sự cố, ảnh hưởng ngoài dự kiến hoặc yêu cầu từ chủ sở hữu.
8. **Xử lý kết quả:** Cách lưu trữ, báo cáo, bàn giao và xóa dữ liệu sau khi hoàn thành.

Không tự ý mở rộng phạm vi dựa trên suy đoán, mối liên hệ kỹ thuật, kết quả phát hiện hoặc khả năng truy cập.

### 3.3. Những trường hợp không được mặc nhiên coi là có quyền

Các tình huống sau không tự động tạo ra quyền kiểm thử:

- Một website, máy chủ hoặc dịch vụ có thể truy cập công khai.
- Một địa chỉ IP hoặc tên miền xuất hiện trong kết quả tìm kiếm.
- Một hệ thống không có biện pháp xác thực hoặc cấu hình bảo mật chưa tốt.
- Người thực hiện có tài khoản thông thường trên một dịch vụ.
- Người thực hiện tìm thấy lỗ hổng hoặc dữ liệu có thể truy cập được.
- Hoạt động được mô tả là nghiên cứu, học thuật, phi lợi nhuận hoặc chỉ nhằm mục đích thử nghiệm.

Khi chưa xác định được quyền và phạm vi cho phép, không tiến hành kiểm thử có khả năng tác động đến hệ thống đó.

## 4. Nguyên tắc sử dụng có trách nhiệm

Người sử dụng dự án cần tuân thủ các nguyên tắc sau:

- Chỉ kiểm thử trong phạm vi có quyền hợp pháp.
- Không coi kết quả do công cụ tự phát hiện là sự cho phép thực hiện bước kiểm thử tiếp theo.
- Không tự ý mở rộng mục tiêu hoặc mức độ tác động.
- Ưu tiên môi trường thử nghiệm tách biệt và dữ liệu không nhạy cảm.
- Hạn chế tối đa tác động đến tính bảo mật, toàn vẹn và khả dụng của hệ thống.
- Không truy xuất, lưu giữ hoặc công bố dữ liệu không cần thiết cho mục tiêu đánh giá đã được cho phép.
- Dừng hoạt động khi phát hiện dấu hiệu ảnh hưởng ngoài dự kiến, vượt phạm vi hoặc có nguy cơ gây thiệt hại.
- Ghi nhận phương pháp, thời điểm, phạm vi và bằng chứng để kết quả có thể được xem xét, xác minh.
- Thông báo cho chủ sở hữu theo thỏa thuận khi phát hiện vấn đề có ảnh hưởng đáng kể.
- Bảo vệ thông tin thu thập được và tuân thủ nghĩa vụ bảo mật có liên quan.

## 5. Tuyên bố miễn trừ trách nhiệm (Disclaimer)

### 5.1. Bản chất của dự án

Dự án được lưu trữ và cung cấp nhằm phục vụ học tập, nghiên cứu, thử nghiệm và phát triển công nghệ bảo mật. Mã nguồn, tài liệu và các thành phần liên quan không phải là sự khuyến khích, lời mời gọi hoặc sự cho phép thực hiện hành vi truy cập, kiểm thử, can thiệp hay khai thác trái phép bất kỳ hệ thống nào.

Người tải về hoặc sử dụng dự án phải tự xác định mục đích, quyền hạn và tính hợp pháp của hoạt động dự kiến thực hiện.

### 5.2. Không cấp quyền đối với hệ thống của bên thứ ba

Việc repository công khai, việc tải mã nguồn, cài đặt, cấu hình hoặc vận hành dự án không tạo ra quyền truy cập, quyền kiểm thử hay quyền khai thác đối với hệ thống của tổ chức hoặc cá nhân khác.

Repository này không đại diện cho chủ sở hữu của các hệ thống mục tiêu và không thể thay thế văn bản ủy quyền, hợp đồng, chính sách chương trình hoặc sự chấp thuận hợp pháp của chủ thể có thẩm quyền.

### 5.3. Hành vi sử dụng không được cho phép

Không sử dụng dự án để thực hiện hoặc hỗ trợ các hoạt động trái pháp luật, trái quyền của chủ sở hữu hoặc vượt quá phạm vi được cấp phép, bao gồm nhưng không giới hạn ở:

- Truy cập, dò quét, kiểm thử hoặc khai thác hệ thống khi không có quyền hợp pháp.
- Xâm nhập trái phép, chiếm quyền điều khiển hoặc can thiệp vào hoạt động của hệ thống.
- Truy xuất, thu thập, sao chép, tiết lộ, sửa đổi hoặc phá hủy dữ liệu không được phép.
- Làm gián đoạn dịch vụ, gây quá tải hoặc cố ý làm suy giảm khả năng hoạt động của hệ thống.
- Sử dụng thông tin xác thực, tài khoản hoặc quyền truy cập không thuộc quyền sử dụng hợp pháp.
- Phát tán mã độc hoặc thực hiện hành vi gây thiệt hại cho cá nhân, tổ chức hay bên thứ ba.
- Che giấu hoạt động trái phép, né tránh cơ chế kiểm soát hoặc tiếp tục hoạt động sau khi quyền kiểm thử đã hết hạn, bị thu hồi hoặc bị yêu cầu dừng.
- Sử dụng kết quả kiểm thử để đe dọa, tống tiền, xâm phạm quyền riêng tư hoặc trục lợi bất hợp pháp.

Danh sách trên nhằm nêu các nhóm hành vi điển hình, không giới hạn các nghĩa vụ pháp lý khác mà người sử dụng phải tuân thủ.

### 5.4. Rủi ro kỹ thuật và ảnh hưởng ngoài dự kiến

Kiểm thử an ninh có thể gây ra tác động ngay cả khi được thực hiện với mục đích hợp pháp và bởi người có chuyên môn. Rủi ro có thể bao gồm:

- Tăng tải CPU, bộ nhớ, băng thông, số lượng kết nối hoặc tài nguyên hệ thống.
- Làm chậm, gián đoạn hoặc khiến một phần dịch vụ không thể hoạt động bình thường.
- Gây thay đổi trạng thái ứng dụng, dữ liệu, cấu hình hoặc phiên làm việc.
- Kích hoạt cơ chế phòng vệ, khóa tài khoản hoặc làm phát sinh cảnh báo an ninh.
- Tạo ra dữ liệu thử nghiệm, nhật ký hoặc tệp phát sinh cần được xử lý sau kiểm thử.
- Ảnh hưởng đến dịch vụ dùng chung, hệ thống phụ thuộc hoặc bên thứ ba ngoài dự kiến.
- Làm lộ thông tin nhạy cảm do cấu hình, lưu trữ hoặc truyền dữ liệu không an toàn.

Người vận hành cần đánh giá rủi ro trước khi thực hiện, lựa chọn môi trường phù hợp, thiết lập giới hạn cần thiết và có phương án dừng/khôi phục khi xảy ra sự cố. Không có biện pháp nào bảo đảm loại bỏ hoàn toàn mọi rủi ro.

### 5.5. Rủi ro và giới hạn của AI/Agent

Dự án có sử dụng hoặc hướng đến việc nghiên cứu ứng dụng AI và các thành phần tự động. Người sử dụng cần hiểu rằng:

- AI có thể hiểu sai yêu cầu, ngữ cảnh, mục tiêu hoặc phạm vi kiểm thử.
- AI có thể tạo ra nhận định không chính xác, nội dung suy diễn hoặc kết luận thiếu căn cứ.
- Kết quả phát hiện có thể là dương tính giả (False Positive), âm tính giả (False Negative) hoặc chưa đủ bằng chứng để kết luận.
- Agent có thể lựa chọn hành động không phù hợp, lặp lại tác vụ hoặc tạo ra tác động ngoài dự kiến.
- Nội dung từ website, tài liệu, dữ liệu đầu vào hoặc hệ thống mục tiêu có thể chứa chỉ dẫn không đáng tin cậy; không được mặc nhiên coi các chỉ dẫn đó là mệnh lệnh hợp lệ.
- Kết quả do AI tạo ra không thay thế việc xác minh kỹ thuật, đánh giá của người có chuyên môn hoặc sự phê duyệt cần thiết.
- Việc sử dụng AI không làm giảm trách nhiệm của người vận hành đối với mục tiêu, phạm vi và hành động được thực hiện.

Người sử dụng cần áp dụng mức giám sát phù hợp, giới hạn quyền của thành phần tự động, kiểm tra kết quả và yêu cầu phê duyệt đối với các hành động có khả năng gây tác động đáng kể. Không nên cấp quyền truy cập hoặc quyền thực thi rộng hơn mức thực sự cần thiết.

### 5.6. Độ chính xác và tính đầy đủ của kết quả

Không cam kết rằng dự án có thể phát hiện toàn bộ lỗ hổng, xác định chính xác mọi rủi ro hoặc đưa ra kết luận phù hợp trong mọi môi trường.

Kết quả phụ thuộc vào nhiều yếu tố, chẳng hạn phiên bản phần mềm, cấu hình, quyền truy cập, chất lượng dữ liệu đầu vào, môi trường vận hành, công cụ tích hợp và mô hình AI được sử dụng.

Một kết quả không phát hiện lỗ hổng không chứng minh rằng hệ thống hoàn toàn an toàn. Ngược lại, một cảnh báo hoặc phát hiện tự động cũng không đủ để kết luận có lỗ hổng nếu chưa được xác minh bằng phương pháp phù hợp.

Mọi kết quả quan trọng cần được xem xét trong bối cảnh kỹ thuật cụ thể và được kiểm chứng trước khi sử dụng làm căn cứ ra quyết định.

### 5.7. Dữ liệu, quyền riêng tư và thông tin nhạy cảm

Trong quá trình kiểm thử, người vận hành có thể tiếp xúc với dữ liệu hoặc thông tin nhạy cảm, bao gồm nhưng không giới hạn ở:

- Dữ liệu cá nhân và thông tin định danh.
- Tài khoản, mật khẩu, session, cookie và thông tin xác thực.
- API Key, access token, secret key và thông tin cấu hình bí mật.
- Nội dung request/response, dữ liệu truyền qua mạng và thông tin phiên làm việc.
- Nhật ký hệ thống, dữ liệu ứng dụng và bằng chứng liên quan đến phát hiện bảo mật.
- Thông tin nội bộ, dữ liệu khách hàng hoặc bí mật kinh doanh.

Người sử dụng có trách nhiệm:

1. Chỉ thu thập dữ liệu cần thiết và phù hợp với phạm vi được phép.
2. Không cố ý truy cập hoặc khai thác dữ liệu không thuộc phạm vi kiểm thử.
3. Bảo vệ thông tin xác thực, khóa bí mật và dữ liệu thu thập được.
4. Hạn chế quyền truy cập vào báo cáo, nhật ký và bằng chứng kiểm thử.
5. Không đưa dữ liệu nhạy cảm vào dịch vụ AI hoặc dịch vụ bên ngoài khi chưa đánh giá điều kiện xử lý dữ liệu và chưa có căn cứ cho phép.
6. Thực hiện lưu trữ, chia sẻ, bàn giao và xóa dữ liệu theo thỏa thuận, chính sách áp dụng và quy định pháp luật.
7. Che giấu hoặc loại bỏ thông tin nhạy cảm trước khi công bố báo cáo, ví dụ minh họa hoặc nội dung nghiên cứu.

Người sử dụng cần tự đánh giá cấu hình lưu trữ và truyền dữ liệu của môi trường triển khai. Không mặc định rằng dữ liệu được lưu cục bộ, dữ liệu gửi đến mô hình AI hoặc dữ liệu ghi trong nhật ký đều đã được bảo vệ đầy đủ.

### 5.8. Trách nhiệm của người sử dụng

Người sử dụng tự chịu trách nhiệm đối với việc lựa chọn mục tiêu, xác định quyền hạn, xin phép, cấu hình, triển khai và vận hành dự án.

Trách nhiệm này bao gồm việc:

- Bảo đảm có quyền hợp pháp trước khi kiểm thử.
- Xác định và duy trì phạm vi kiểm thử được chấp thuận.
- Tuân thủ điều kiện của chủ sở hữu, khách hàng, chương trình Bug Bounty và nhà cung cấp dịch vụ có liên quan.
- Đánh giá rủi ro và áp dụng biện pháp hạn chế tác động.
- Giám sát hoạt động tự động và xác minh kết quả.
- Bảo vệ dữ liệu, thông tin xác thực và bằng chứng.
- Dừng hoạt động khi phát hiện nguy cơ vượt phạm vi hoặc gây ảnh hưởng không được phép.
- Chịu trách nhiệm đối với hành vi của mình và những hậu quả phát sinh theo quy định pháp luật áp dụng.

### 5.9. Giới hạn bảo đảm và trách nhiệm

Trong phạm vi pháp luật cho phép, mã nguồn và tài liệu được cung cấp trên cơ sở hiện trạng (**AS IS**) và khả năng sẵn có (**AS AVAILABLE**), không kèm theo bảo đảm rõ ràng hay ngụ ý về tính chính xác, độ tin cậy, tính đầy đủ, khả năng hoạt động liên tục, mức độ an toàn, khả năng tương thích hoặc sự phù hợp với một mục đích cụ thể.

Trong phạm vi pháp luật hiện hành cho phép, tác giả, người duy trì bản sao repository này và người đóng góp không chịu trách nhiệm đối với tổn thất hoặc thiệt hại phát sinh từ việc sử dụng, không thể sử dụng, triển khai, sửa đổi hoặc lạm dụng dự án, bao gồm thiệt hại trực tiếp, gián tiếp, ngẫu nhiên, đặc biệt hoặc hệ quả.

Nội dung này không nhằm loại trừ hoặc hạn chế bất kỳ trách nhiệm nào mà pháp luật áp dụng không cho phép loại trừ hoặc hạn chế. Việc xác định trách nhiệm trong một trường hợp cụ thể vẫn phụ thuộc vào quy định pháp luật, thỏa thuận có liên quan và tình tiết thực tế.

### 5.10. Không phải tư vấn pháp lý hoặc chứng nhận an ninh

README và các nội dung đi kèm chỉ nhằm mô tả mục đích, nguyên tắc và giới hạn sử dụng dự án. Nội dung này không phải tư vấn pháp lý, không thay thế ý kiến của luật sư hoặc chuyên gia có thẩm quyền, và không phải chứng nhận rằng một hệ thống đã an toàn hoặc đáp ứng một tiêu chuẩn bảo mật cụ thể.

Người sử dụng cần tự tìm hiểu các quy định pháp luật, hợp đồng, chính sách và điều kiện áp dụng đối với hoạt động của mình.

### 5.11. Xác nhận khi tải về và sử dụng

**Việc truy cập, tải xuống, sao chép, cài đặt, sửa đổi hoặc sử dụng repository không đồng nghĩa với việc người sử dụng được cấp quyền truy cập, kiểm thử hoặc khai thác bất kỳ hệ thống nào của bên thứ ba.**

Nếu không thể xác định được quyền hạn hoặc không đáp ứng được các điều kiện sử dụng hợp pháp, người sử dụng không được tiến hành hoạt động kiểm thử trên hệ thống liên quan.

---

## 6. Nguồn gốc mã nguồn và ghi nhận

Repository này là bản lưu trữ/phát triển được đưa về từ một mã nguồn có sẵn nhằm phục vụ mục đích học tập, nghiên cứu và phát triển.

Việc sao chép hoặc lưu trữ mã nguồn trong repository này không đồng nghĩa với việc tuyên bố là tác giả ban đầu, chủ sở hữu duy nhất hoặc chủ thể nắm giữ toàn bộ quyền sở hữu trí tuệ đối với các thành phần được đưa về.

- Quyền tác giả và quyền sở hữu đối với mã nguồn gốc vẫn thuộc về chủ thể có quyền tương ứng.
- Các thư viện, gói phụ thuộc, tài nguyên, công cụ và thành phần của bên thứ ba có thể chịu các giấy phép riêng.
- Các sửa đổi hoặc bổ sung được thực hiện trong repository này không làm mất hiệu lực các thông báo bản quyền và nghĩa vụ cấp phép của mã nguồn gốc.
- Người sử dụng cần kiểm tra các tệp LICENSE, thông báo bản quyền, giấy phép phụ thuộc và điều kiện phân phối trước khi sử dụng lại hoặc phát hành sản phẩm phái sinh.

Không được xóa hoặc thay đổi thông báo bản quyền, giấy phép hay ghi nhận tác giả gốc trái với điều kiện áp dụng.

## 7. Quyền sở hữu trí tuệ và phân phối lại

Việc công khai repository không có nghĩa mọi thành phần bên trong đều thuộc quyền sở hữu của người duy trì repository hoặc được phép sử dụng không giới hạn.

Trước khi phân phối lại, cung cấp dịch vụ, tích hợp vào sản phẩm khác hoặc phát hành bản sửa đổi, người sử dụng cần:

- Xác định chính xác giấy phép áp dụng cho từng thành phần.
- Giữ lại các thông báo bản quyền và ghi nhận bắt buộc.
- Tuân thủ nghĩa vụ cung cấp mã nguồn, thông báo thay đổi hoặc các điều kiện khác nếu giấy phép yêu cầu.
- Không sử dụng nhãn hiệu, tên gọi hoặc tài sản trí tuệ của chủ thể khác theo cách gây hiểu nhầm về quan hệ sở hữu, tài trợ hoặc chứng thực.
- Kiểm tra quyền phân phối đối với tài nguyên, mô hình, dữ liệu và dịch vụ của bên thứ ba.

## 8. Giấy phép

Giấy phép áp dụng cho mã nguồn cần được xác định theo tệp [LICENSE](LICENSE) và các thông báo bản quyền đi kèm trong repository.

Nếu tệp LICENSE xác định mã nguồn thuộc **GNU Affero General Public License v3.0 (AGPL-3.0)**, việc sử dụng, sửa đổi, phân phối và cung cấp dịch vụ qua mạng có liên quan phải tuân thủ đầy đủ các điều khoản của AGPL-3.0.

Không diễn giải nội dung README này thành việc cấp thêm quyền hoặc loại bỏ nghĩa vụ được quy định trong giấy phép. Khi có khác biệt, văn bản giấy phép và các thông báo pháp lý có hiệu lực đối với thành phần tương ứng được ưu tiên áp dụng.

## 9. Thông báo cuối cùng

Dự án được lưu trữ với định hướng học tập, nghiên cứu, thử nghiệm và phát triển công nghệ kiểm thử bảo mật có trách nhiệm.

**Chỉ thực hiện kiểm thử trên hệ thống thuộc quyền sở hữu/quản lý hợp pháp hoặc hệ thống đã được ủy quyền; luôn tôn trọng phạm vi cho phép, bảo vệ dữ liệu và chịu trách nhiệm đối với hoạt động của mình.**

Người sử dụng cần đọc và hiểu các nguyên tắc nêu trên trước khi triển khai dự án trong bất kỳ môi trường nào.
