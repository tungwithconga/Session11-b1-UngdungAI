# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## 1. Đáp án lựa chọn

* **Phương án tối ưu nhất: Phương án B**

> “Đóng vai Senior Java Developer. Nhiệm vụ: Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng. Ngữ cảnh: Hệ thống E-commerce, cần validate trước khi gửi API thanh toán. Ràng buộc: Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái. Định dạng: Chỉ trả về mã nguồn Java trong một code block, không giải thích.”

---

## 2. Lý do chọn phương án B

Phương án B là lựa chọn tốt nhất vì prompt có cấu trúc rõ ràng, đầy đủ yêu cầu kỹ thuật và bám sát bối cảnh dự án. Prompt này phát huy hiệu quả dựa trên 5 thành phần quan trọng của một prompt chuẩn:

### 2.1. Vai trò

* Prompt yêu cầu AI **đóng vai Senior Java Developer**.
* Điều này giúp AI định hướng phong cách trả lời theo tư duy của một lập trình viên có kinh nghiệm.
* Khi có vai trò cụ thể, AI có xu hướng tạo mã nguồn chuẩn hơn, chú ý đến tính đúng đắn, xử lý lỗi và khả năng áp dụng trong dự án thực tế.

### 2.2. Nhiệm vụ

* Nhiệm vụ được nêu rõ: **viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng**.
* AI không bị mơ hồ về mục tiêu cần thực hiện.
* Việc xác định rõ class cần viết giúp kết quả tập trung vào đúng yêu cầu, tránh sinh thêm các phần không cần thiết.

### 2.3. Ngữ cảnh

* Prompt cung cấp ngữ cảnh: **hệ thống E-commerce, cần validate trước khi gửi API thanh toán**.
* Ngữ cảnh này giúp AI hiểu rằng class cần phục vụ cho luồng thanh toán thực tế.
* Nhờ đó, AI có thể ưu tiên tính an toàn, kiểm tra dữ liệu đầu vào và hạn chế lỗi trước khi gọi API thanh toán bên ngoài.

### 2.4. Ràng buộc kỹ thuật

* Prompt quy định rõ:

    * Sử dụng **Java 17**.
    * Triển khai **thuật toán Luhn**.
    * Ném `IllegalArgumentException` nếu thẻ rỗng hoặc chứa chữ cái.
* Các ràng buộc này giúp giảm nguy cơ AI sinh code sai phiên bản, sai thuật toán hoặc thiếu xử lý lỗi.
* Đây là yếu tố quan trọng trong môi trường dự án vì mã nguồn cần tuân thủ tiêu chuẩn kỹ thuật đã thống nhất.

### 2.5. Định dạng đầu ra

* Prompt yêu cầu: **chỉ trả về mã nguồn Java trong một code block, không giải thích**.
* Điều này giúp kết quả đầu ra gọn, đúng mục đích sử dụng và dễ copy vào dự án.
* Việc giới hạn định dạng cũng giúp tránh tình trạng AI trả lời lan man, sinh thêm mô tả hoặc hướng dẫn không cần thiết.

---

## 3. Phân tích phương án A bị loại

### 3.1. Nội dung phương án A

> “Viết cho tôi một class Java tên là PaymentValidator để kiểm tra số thẻ tín dụng bằng thuật toán Luhn. Code ngắn gọn thôi nhé.”

### 3.2. Lỗ hổng của phương án A

* Prompt có nêu được nhiệm vụ chính là viết class Java kiểm tra thẻ bằng thuật toán Luhn.
* Tuy nhiên, prompt này còn thiếu nhiều thành phần quan trọng:

    * Không chỉ định vai trò của AI.
    * Không nêu rõ bối cảnh sử dụng trong hệ thống E-commerce.
    * Không chỉ định phiên bản Java.
    * Không nêu yêu cầu xử lý lỗi.
    * Không quy định định dạng đầu ra.
* Cụm từ **“code ngắn gọn thôi nhé”** có thể khiến AI ưu tiên viết code ngắn hơn là code đầy đủ, rõ ràng và an toàn.

### 3.3. Rủi ro hallucination hoặc sai lệch

* AI có thể tự suy đoán cách xử lý đầu vào, ví dụ:

    * Trả về `false` khi chuỗi rỗng thay vì ném exception.
    * Bỏ qua ký tự không hợp lệ.
    * Không kiểm tra trường hợp `null`.
    * Cho phép khoảng trắng hoặc dấu gạch ngang mà không có yêu cầu rõ ràng.
* AI cũng có thể sinh code quá đơn giản, thiếu kiểm thử biên hoặc thiếu chuẩn dự án.
* Vì thiếu ràng buộc, kết quả có thể khác nhau giữa các lần sinh code, làm giảm tính ổn định và khó kiểm soát chất lượng.

---

## 4. Phân tích phương án C bị loại

### 4.1. Nội dung phương án C

> “Tôi cần một đoạn code kiểm tra thẻ tín dụng. Hãy viết bằng Java và sinh thêm cả database SQL để lưu thông tin thẻ. Nhớ hướng dẫn tôi cách cài đặt database và kết nối JDBC luôn nhé.”

### 4.2. Lỗ hổng của phương án C

* Phương án C bị sai lệch nghiêm trọng so với yêu cầu ban đầu.
* Nhiệm vụ chính chỉ là viết class `PaymentValidator` để kiểm tra số thẻ tín dụng bằng thuật toán Luhn.
* Tuy nhiên, prompt lại yêu cầu thêm:

    * Database SQL.
    * Lưu thông tin thẻ.
    * Hướng dẫn cài đặt database.
    * Kết nối JDBC.
* Những nội dung này nằm ngoài phạm vi yêu cầu và làm prompt bị loãng.

### 4.3. Rủi ro hallucination hoặc sai lệch ngữ cảnh

* AI có thể sinh thêm bảng SQL lưu thông tin thẻ tín dụng, dẫn đến rủi ro bảo mật nghiêm trọng.
* Trong thực tế, thông tin thẻ tín dụng là dữ liệu nhạy cảm, không nên tự ý lưu trữ nếu không có yêu cầu tuân thủ bảo mật rõ ràng.
* AI có thể tự tạo cấu trúc database, tên bảng, tên cột, JDBC connection string hoặc hướng dẫn triển khai không liên quan đến dự án.
* Kết quả đầu ra có thể trở nên dài dòng, sai trọng tâm và khó sử dụng trong môi trường dự án.
* Phương án này làm tăng nguy cơ AI tạo ra nội dung không cần thiết, thậm chí không phù hợp với chuẩn bảo mật của hệ thống thanh toán.

---

## 5. Kết luận

* **Phương án B là phương án tối ưu nhất** vì có cấu trúc prompt rõ ràng, đầy đủ 5 thành phần:

    * Vai trò.
    * Nhiệm vụ.
    * Ngữ cảnh.
    * Ràng buộc kỹ thuật.
    * Định dạng đầu ra.
* Phương án B giúp AI sinh mã nguồn đúng trọng tâm, giảm rủi ro suy đoán và phù hợp với môi trường dự án Java 17.
* Phương án A tuy đúng hướng nhưng thiếu ràng buộc, dễ sinh code không ổn định hoặc thiếu xử lý lỗi.
* Phương án C sai lệch ngữ cảnh, mở rộng phạm vi không cần thiết và tiềm ẩn rủi ro bảo mật khi đề xuất lưu thông tin thẻ tín dụng vào database.

**Kết luận cuối cùng: Chọn phương án B.**
