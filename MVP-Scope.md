## 1. Vấn đề cốt lõi cần giải quyết

Người dùng có thể muốn làm quen với một người đang ở cùng không gian nhưng:

- Ngại chủ động bắt chuyện hoặc sợ bị từ chối
- Không biết đối phương có muốn kết nối hay không
- Thiếu chủ đề chung để bắt đầu trò chuyện
- Lo ngại về quyền riêng tư và an toàn khi tương tác với người lạ

Core Value Path: Authentication → Location Verification → Check-in & Post Moment → Anonymous Discovery → Like/Pass → Mutual Match → Private Chat

MVP hướng đến việc cung cấp một luồng kết nối hoàn chỉnh với số lượng tính năng tối thiểu, đồng thời kiểm chứng khả năng duy trì nội dung Discovery và mức độ chấp nhận trải nghiệm Moment-first.

---

## 2. Các tính năng cốt lõi của MVP

| Tính năng | Mô tả |
|---|---|
| **Authentication** | Đăng ký, đăng nhập và quản lý phiên sử dụng |
| **Location Verification & Geofence** | Xác minh vị trí thiết bị nằm trong phạm vi cho phép của địa điểm check-in |
| **Check-in & Moment Posting** | Check-in tại địa điểm hợp lệ, đăng hình ảnh kèm Micro-caption tối đa 50 ký tự |
| **Anonymous Discovery Deck** | Khám phá các Moment còn hiệu lực của người khác tại cùng địa điểm, không công khai danh tính |
| **Like / Pass** | Thể hiện sự quan tâm hoặc bỏ qua một Moment |
| **Mutual Matching** | Tạo Match khi hai người cùng Like Moment của nhau |
| **1-to-1 Chat** | Cho phép hai người đã Match nhắn tin riêng |
| **Basic Privacy & Safety** | Bảo vệ thông tin vị trí, hạn chế tiết lộ danh tính và hỗ trợ Report/Block để kiểm soát tương tác không mong muốn |

---

## 3. Ưu tiên tính năng bằng Impact–Effort Matrix

Nhóm sử dụng Impact–Effort Matrix để xem xét mức độ đóng góp vào giá trị sản phẩm và công sức triển khai, đồng thời phân loại phạm vi MVP như sau:

![Impact–Effort Matrix của Flip](<img width="3375" height="3294" alt="Impact-Effort Matrix" src="https://github.com/user-attachments/assets/dd86d540-e59f-4b40-a43a-0731df56196b" />)

Location Verification, Check-in và Anonymous Discovery có tác động lớn đến giá trị khác biệt của Flip. Matching và Chat cần thiết để hoàn thiện luồng kết nối, trong khi Push Notification có thể triển khai sau nếu nguồn lực hạn chế.

Basic Privacy & Safety được xem là yêu cầu bắt buộc xuyên suốt MVP, không phải một tính năng có thể loại bỏ chỉ vì Effort cao.

Check-in History chưa được xem là tính năng bắt buộc vì giả định A1 – Single-player Value vẫn cần tiếp tục kiểm chứng.

---

## 4. Thứ tự triển khai đề xuất

Thứ tự phát triển các tính năng được đề xuất như sau:

1. Authentication
2. Location Verification & Geofence
3. Check-in & Moment Posting
4. Anonymous Discovery Deck
5. Like / Pass
6. Mutual Matching
7. 1-to-1 Chat
8. Integration & Testing

Các yêu cầu Privacy & Safety được tích hợp và kiểm thử trong suốt quá trình triển khai, không để đến giai đoạn cuối.

---

## 5. MVP Validation

MVP không chỉ nhằm kiểm tra khả năng hoạt động của các chức năng mà còn hỗ trợ kiểm chứng những giả định quan trọng đã xác định trong Product Discovery.

| Giả định | Nội dung kiểm chứng | Key Metrics |
|---|---|---|
| **A2 – Critical Mass (P1)** | Có đủ người check-in tại cùng địa điểm và thời gian để duy trì Discovery Deck hay không? | Average Available Cards per Session, Empty Deck Rate, Check-in Density |
| **A3 – Moment-first Interaction (P2)** | Người dùng có sẵn sàng đăng Moment và tương tác Like/Pass dựa trên nội dung khoảnh khắc không? | Moment Posting Rate, Like Rate, phản hồi từ người dùng |
| **A1 – Single-player Value (P3)** | Check-in History có mang lại giá trị khi người dùng chưa có Match không? | Mutual Match Rate, Chat Initiation Rate |

Các chỉ số dự kiến theo dõi:
- Average Available Cards: Số Card khả dụng trung bình mỗi phiên Discovery
- Empty Deck Rate: Tỷ lệ phiên Discovery không có Card
- Moment Posting Rate: Mức độ người dùng tham gia đăng khoảnh khắc
- Like / Match / Chat Rate: Mức độ tương tác và hình thành kết nối

Các tiêu chí đánh giá cụ thể và phương pháp thu thập bằng chứng được trình bày trong Evidence Plan.

---

## 6. Key Risks & Unresolved Assumptions

| Risk | Potential Impact | Proposed Response |
|---|---|---|
| **Critical Mass** | Card Deck thường xuyên trống do thiếu người check-in tại cùng địa điểm | Ưu tiên Pilot tập trung vào kiểm chứng A2 trước khi mở rộng |
| **User Adoption** | Người dùng chưa sẵn sàng check-in hoặc đăng Moment để tham gia Discovery | Thử nghiệm quy trình đăng Moment và thu thập phản hồi |
| **Moment-first Interaction** | Hình ảnh và Micro-caption có thể chưa đủ để người dùng quyết định Like | Kiểm chứng A3 thông qua prototype và hành vi tương tác |
| **Location Accuracy** | Sai lệch vị trí có thể ảnh hưởng đến tính hợp lệ của check-in | Kiểm thử GPS/Geofence tại địa điểm Pilot và xử lý trường hợp vị trí không đáng tín cậy |
| **Privacy & Safety** | Người dùng có thể lo ngại bị nhận diện hoặc gặp tương tác không mong muốn | Han chế thông tin vị trí, hỗ trợ Report/Block/Unmatch và kiểm soát quyến truy cập |
| **Development Complexity** | Khối lượng công việc có thể vượt quá nguồn lực nhóm | Giới hạn địa điểm, số Moment, chức năng Chat và trì hoãn các tính năng mở rộng |