# Project Plan

Kế hoạch phát triển Flip được xây dựng dựa trên kết quả Product Discovery, các giả định quan trọng và phạm vi MVP đã xác định. Nhóm tập trung hoàn thiện nền tảng dự án, thiết kế và phát triển luồng kết nối cốt lõi, đồng thời thu thập bằng chứng để đánh giá các quyết định sản phẩm.

**Mục tiêu chính:**

- Hoàn thiện tài liệu và thiết kế hệ thống
- Phát triển luồng kết nối cốt lõi từ Check-in đến Chat
- Kiểm chứng các giả định quan trọng, đặc biệt là A2 – Critical Mass
- Thu thập phản hồi và điều chỉnh phạm vi sản phẩm dựa trên bằng chứng và nguồn lực thực tế

## 1. Milestones & Deliverables

Nhóm chia quá trình thực hiện thành các mốc phát triển theo kết quả cần đạt, không cố định theo từng tuần. Thời hạn và tiến độ của từng mốc được quản lý trên GitHub Projects.

| Milestone | Key Activities | Expected Deliverables |
| --- | --- | --- |
| M1 – Product Foundation | Hoàn thiện Product Discovery, MVP Scope, User Stories, User Flows và lập Backlog | GitHub Wiki, danh sách GitHub Issues và Project Backlog |
| M2 – System Design & Early Validation | Thiết kế kiến trúc, cơ sở dữ liệu, API và giao diện cơ bản; tổ chức kiểm chứng A2 sơ bộ | Architecture Diagram, ERD, API Specification, UI Draft và kết quả thử nghiệm sơ bộ |
| M3 – Core MVP Development | Phát triển Authentication, Location Verification, Check-in, Moment Posing, Discovery, Like/Pass, Matching, Chat và các cơ chế an toàn cơ bản | Phiên bản MVP tích hợp có thể chạy thử theo Core User Flow |
| M4 – Testing & Product Validation | Kiểm thử tích hợp, sửa lỗi, chạy Pilot, đánh giá A2/A3 và cập nhật quyết định sản phẩm | Kết quả kiểm thử, Pilot Results, Assumption Evaluation và tài liệu được cập nhật |

Mỗi milestone được xem là hoàn thành khi các đầu ra tương ứng đã được nhóm kiểm tra và chấp nhận. 

## 3. Task Management

Nhóm sử dụng **GitHub Organization, GitHub Repository và GitHub Projects** để quản lý tài liệu, mã nguồn, công việc và tiến độ phát triển.

**Workflow:** `Backlog → To Do → In Progress → Review → Done`

Mỗi task cần thể hiện:

- **Title:** Công việc cần thực hiện.
- **Description:** Mô tả và kết quả mong đợi.
- **Assignee:** Thành viên phụ trách.
- **Priority:** Mức độ ưu tiên.
- **Status:** Trạng thái thực hiện.
- **Milestone:** Mốc phát triển tương ứng.

Tiến độ được theo dõi thông qua trạng thái Issues, công việc đã hoàn thành và mức độ hoàn thành các milestone. Nhóm cập nhật kế hoạch khi có thay đổi về phạm vi, nguồn lực hoặc bằng chứng nghiên cứu.

## 4. Risks & Dependencies

| Risk | Potential Impact | Mitigation |
| --- | --- | --- |
| Critical Mass không đủ | Card Deck thường xuyên trống, hạn chế khá năng khám phá | Kiểm chứng sớm tại địa điểm và khung giờ phù hợp; phân biệt Pilot có tuyển người tham gia với mức sử dụng tự nhiên |
| Location Verification không chính xác | Check-in thất bại hoặc sai địa điểm | Kiểm thử GPS/Geofence trong các điều kiện thực tế và xử lý trường hợp vị trí không đáng tin cậy |
| Moment-first chưa đủ hấp dẫn | Người dùng ít đăng Moment hoặc ít Like | Thử nghiệm prototype, ghi nhạn phản hồi và điều chỉnh nội dung Card |
| Privacy & Safety | Nguy cơ tiết lộ thông tin vị trí hoặc tương tác không mong muốn | Không công khai tọa độ/khoảng cách chính xác; tích hợp Report, Block và quy trình xử lý nội dung phù hợp |
| Development Time Constraints | Các chức năng cốt lõi không hoàn thành hoặc chưa được kiểm thử đầy đủ | Ưu tiên Core User Flow và cơ chế an toàn thiết yếu, hoãn các tính năng mở rộng |

Nhóm sẽ theo dõi các rủi ro trong quá trình thực hiện, điều chỉnh backlog và phạm vi phát triển dựa trên kết quả kiểm thử và nguồn lực thực tế.
