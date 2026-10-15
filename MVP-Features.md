# MVP Features

MVP của Flip tập trung vào việc giúp những người đang hoặc vừa có mặt tại cùng một địa điểm khám phá và kết nối với nhau thông qua các khoảnh khắc check-in ẩn danh.

---

## 1. Vấn đề cốt lõi cần giải quyết

Người dùng có thể muốn làm quen với một người đang ở cùng không gian nhưng:

- Ngại chủ động bắt chuyện hoặc sợ bị từ chối
- Không biết đối phương có muốn kết nối hay không
- Thiếu chủ đề chung để bắt đầu trò chuyện
- Lo ngại về quyền riêng tư và an toàn khi tương tác với người lạ

Flip đề xuất giải pháp kết nối dựa trên địa điểm thực tế, sử dụng hình ảnh khoảnh khắc làm điểm bắt đầu tương tác và chỉ mở cuộc trò chuyện khi hai bên cùng quan tâm.

---

## 2. Các tính năng cốt lõi của MVP

| Tính năng | Mô tả |
|---|---|
| **Authentication** | Đăng ký, đăng nhập và quản lý phiên sử dụng. |
| **Location Verification & Geofence** | Xác minh vị trí thiết bị nằm trong phạm vi cho phép của địa điểm check-in. |
| **Check-in & Moment Posting** | Check-in tại địa điểm hợp lệ, đăng hình ảnh kèm Micro-caption tối đa 50 ký tự. |
| **Anonymous Discovery Deck** | Khám phá các Moment còn hiệu lực của người khác tại cùng địa điểm, không công khai danh tính. |
| **Like / Pass** | Thể hiện sự quan tâm hoặc bỏ qua một Moment. |
| **Mutual Matching** | Tạo Match khi hai người cùng Like Moment của nhau. |
| **1-to-1 Chat** | Cho phép hai người đã Match nhắn tin riêng. |
| **Basic Privacy & Safety** | Bảo vệ thông tin vị trí, hạn chế tiết lộ danh tính và hỗ trợ Report/Block để kiểm soát tương tác không mong muốn. |

---

## 3. Ưu tiên tính năng bằng Impact–Effort Matrix

Impact–Effort Matrix được sử dụng để xác định tính năng nào nên được ưu tiên trong MVP dựa trên hai tiêu chí:

- Impact: Mức độ đóng góp của tính năng vào giá trị cốt lõi của Flip.
- Effort: Công sức, thời gian và độ phức tạp cần thiết để triển khai.

### Impact–Effort Matrix

Nhóm sử dụng Impact–Effort Matrix để xem xét mức độ đóng góp vào giá trị sản phẩm và công sức triển khai, đồng thời phân loại phạm vi MVP như sau:

![Impact–Effort Matrix của Flip](<img width="3375" height="3294" alt="Impact-Effort Matrix" src="https://github.com/user-attachments/assets/dd86d540-e59f-4b40-a43a-0731df56196b" />)

Location Verification, Check-in và Anonymous Discovery có tác động lớn đến giá trị khác biệt của Flip. Matching và Chat cần thiết để hoàn thiện luồng kết nối, trong khi Push Notification có thể triển khai sau nếu nguồn lực hạn chế.

Check-in History chưa được xem là tính năng bắt buộc vì giả định A1 – Single-player Value vẫn cần tiếp tục kiểm chứng.

---

## 4. Thứ tự triển khai đề xuất

Thứ tự phát triển các tính năng được đề xuất như sau:

1. Authentication
2. Location Verification & Geofence
3. Check-in & Moment Posting
4. Anonymous Flip Deck
5. Like / Pass
6. Mutual Matching
7. 1-to-1 Chat
8. Push Notification *(nếu còn thời gian)*

Các yêu cầu Privacy & Safety cần được tích hợp xuyên suốt quá trình phát triển, không để đến giai đoạn cuối.

---

## 5. MVP Validation

MVP không chỉ nhằm kiểm tra chức năng hoạt động mà còn giúp nhóm kiểm chứng những giả định quan trọng về mô hình Flip.

| Giả định | Nội dung kiểm chứng |
|---|---|
| **A2 – Critical Mass (P1)** | Có đủ người check-in tại cùng địa điểm và thời gian để duy trì Discovery Deck hay không? |
| **A3 – Moment-first Interaction (P2)** | Người dùng có sẵn sàng đăng Moment và tương tác Like/Pass dựa trên nội dung khoảnh khắc không? |
| **A1 – Single-player Value (P3)** | Check-in History có mang lại giá trị khi người dùng chưa có Match không? |

Các chỉ số dự kiến theo dõi:
- Average Available Cards: Số Card khả dụng trung bình mỗi phiên Discovery
- Empty Deck Rate: Tỷ lệ phiên Discovery không có Card
- Moment Posting Rate: Mức độ người dùng tham gia đăng khoảnh khắc
- Like / Match / Chat Rate: Mức độ tương tác và hình thành kết nối

Nhóm sử dụng ngưỡng tham chiếu ban đầu là trung bình 3 Card khả dụng mỗi phiên Discovery để nghiên cứu Critical Mass. Đây là tiêu chí cần kiểm chứng, không phải điều kiện bắt buộc để người dùng được khám phá.

---

## 6. Tóm tắt chiến lược MVP

Phiên bản MVP đầu tiên của Flip sẽ thực hiện một luồng trải nghiệm hoàn chỉnh: **Authentication → Location Verification → Check-in → Post Moment → Anonymous Discovery → Like/Pass → Mutual Match → Chat.**

MVP của Flip ưu tiên xây dựng một trải nghiệm kết nối hoàn chỉnh, tập trung kiểm chứng giá trị của mô hình Same Place + Same Time + Anonymous Discovery.

Trong giai đoạn đầu, nhóm ưu tiên kiểm chứng A2 – Critical Mass và A3 – Moment-first Interaction, đồng thời bảo đảm các yêu cầu cơ bản về Privacy & Safety.

Mục tiêu là xác định liệu Flip có thực sự tạo ra cơ hội kết nối có giá trị trước khi mở rộng thành một nền tảng mạng xã hội với nhiều chức năng bổ sung.