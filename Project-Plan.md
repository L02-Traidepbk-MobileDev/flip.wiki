# Project Plan – Flip

Kế hoạch phát triển Flip được xây dựng dựa trên kết quả Product Discovery, các giả định quan trọng và phạm vi MVP đã xác định.

Trong giai đoạn đầu, nhóm tập trung nghiên cứu vấn đề, khảo sát người dùng, phân tích các giải pháp hiện có và xác định hướng phát triển sản phẩm.

Giai đoạn tiếp theo dự kiến kéo dài 6 tuần, tập trung vào thiết kế, hiện thực và kiểm thử những chức năng cốt lõi của Flip.

**Mục tiêu chính:**

- Hoàn thiện tài liệu và thiết kế hệ thống.
- Phát triển luồng kết nối cốt lõi từ Check-in đến Chat.
- Kiểm chứng các giả định quan trọng, đặc biệt là A2 – Critical Mass.
- Đánh giá kết quả thử nghiệm để xác định hướng phát triển tiếp theo.

## 1. Development Roadmap

| Week | Focus | Key Activities | Expected Deliverables |
| --- | --- | --- | --- |
| Week 1 | Product Foundation | Hoàn thiện tài liệu nghiên cứu, MVP Scope, User Stories, User Flows và lập backlog | GitHub Wiki và Project Backlog |
| Week 2 | System Design & Validation | Thiết kế kiến trúc, Database, API, UI cơ bản; thử nghiệm Critical Mass sơ bộ | Architecture, ERD, API Design, UI Draft, Initial Validation |
| Week 3 | Authentication & Check-in | Phát triển Authentication, Location Verification, Check-in và Moment Posting | Check-in Flow Prototype |
| Week 4 | Discovery & Interaction | Phát triển Anonymous Discovery Deck, quản lý TTL, Like/Pass | Discovery Flow Prototype |
| Week 5 | Matching & Communication | Phát triển Mutual Matching, Private Chat và Privacy & Safety cơ bản | Core MVP Integration |
| Week 6 | Testing & Pilot | Kiểm thử, sửa lỗi, chạy thử tại địa điểm Pilot và đánh giá dữ liệu | Tested MVP, Pilot Results, Updated Documentation |

Kế hoạch có thể được điều chỉnh dựa trên nguồn lực nhóm, tiến độ thực tế và kết quả kiểm chứng các giả định.

Check-in History và các tính năng mở rộng không thuộc phạm vi triển khai ưu tiên. Push Notification được xem xét nếu nhóm còn đủ thời gian.

## 2. Milestones & Deliverables

Nhóm xác định bốn mốc phát triển chính:

| Milestone | Target | Deliverables |
| --- | --- | --- |
| M1 – Product Foundation | End of Week 1 | Hoàn thiện Product Discovery, MVP Scope, User Stories, User Flows và Backlog |
| M2 – System Design | End of Week 2 | Architecture, Database Design, API Specification, UI Draft và kết quả thử nghiệm sơ bộ |
| M3 – Core MVP | End of Week 5 | Luồng Check-in → Discovery → Like/Pass → Match → Chat có thể chạy thử |
| M4 – MVP Validation | End of Week 6 | Kết quả kiểm thử, Pilot, đánh giá giả định và tài liệu cập nhật |

Mỗi milestone được xem là hoàn thành khi các deliverables tương ứng đã được nhóm kiểm tra và chấp nhận.

## 3. Task Management

Nhóm sử dụng GitHub Projects để quản lý tiến độ, phân công và theo dõi công việc trong suốt quá trình phát triển.

**Workflow:**

`Backlog → To Do → In Progress → Review → Done`

Mỗi task cần thể hiện:

- **Title:** Công việc cần thực hiện.
- **Description:** Mô tả và kết quả mong đợi.
- **Assignee:** Thành viên phụ trách.
- **Priority:** Mức độ ưu tiên.
- **Status:** Trạng thái thực hiện.
- **Milestone:** Mốc phát triển tương ứng.

Các task được xây dựng dựa trên MVP Features, User Stories và User Flows, nhằm đảm bảo công việc phát triển có liên hệ với nhu cầu người dùng và định hướng sản phẩm.

## 4. Risks & Dependencies

| Risk | Potential Impact | Mitigation |
| --- | --- | --- |
| Critical Mass không đủ | Card Deck thường xuyên trống | Pilot tập trung tại địa điểm và khung giờ phù hợp |
| Location Verification không chính xác | Check-in thất bại hoặc sai địa điểm | Kiểm thử GPS/Geofence trong các điều kiện thực tế |
| Moment-first chưa đủ hấp dẫn | Người dùng ít đăng Moment hoặc Like | Thử nghiệm prototype và điều chỉnh nội dung Card |
| Privacy & Safety | Người dùng lo ngại bị nhận diện hoặc quấy rối | Giới hạn thông tin vị trí, hỗ trợ Report/Block |
| Development Time Constraints | Không hoàn thành MVP đúng kế hoạch | Ưu tiên Core User Flow, trì hoãn tính năng mở rộng |

Nhóm sẽ theo dõi các rủi ro trong quá trình thực hiện, điều chỉnh backlog và phạm vi phát triển dựa trên kết quả kiểm thử và nguồn lực thực tế.
