# 🔍 Market Research

Phân tích kỹ thuật về kiến trúc của các sản phẩm hiện tại nhằm xác định khoảng trống thị trường và định hình thiết kế hệ thống của dự án Flip.

## 1. Research on at least 5 similar products

1. **Tinder / Bumble**
   * **Cơ chế:** Sử dụng truy vấn không gian (Spatial query) diện rộng (2km - 100km).
   * **Hạn chế kỹ thuật:** Mô hình dữ liệu lấy Identity-first (User Profile/Khuôn mặt) làm trung tâm. Bán kính truy vấn quá rộng dẫn đến độ trễ chuyển đổi (conversion latency) từ online sang gặp mặt offline cao, không đáp ứng được Use-case "Real-time & Hyper-local".
2. **Happn** 
   * **Cơ chế:** Xây dựng đồ thị tương tác dựa trên lịch sử giao cắt tọa độ (Cross-path logic).
   * **Hạn chế kỹ thuật:** Yêu cầu chạy daemon ngầm (Background Location Tracking) để ping vị trí liên tục. Cấu trúc này gây hao pin, đối mặt rào cản cấp quyền khắt khe từ OS (iOS/Android) và sinh ra lỗ hổng bảo mật rùng rợn (Stalking vectors) cho phái nữ.
3. **Litmatch** 
   * **Cơ chế:** Định tuyến kết nối (Matchmaking routing) ngẫu nhiên qua WebSocket/RTC, ẩn danh qua Virtual Avatar.
   * **Hạn chế kỹ thuật:** Mạng lưới hoàn toàn ảo (Virtual graph). Bỏ qua việc xác thực tọa độ vật lý (Offline location verification), dẫn đến kết nối ảo, tỷ lệ chuyển đổi gặp mặt thực tế (IRL) gần như bằng không.
4. **Bumble**
   * **Cơ chế:** Trao quyền initiate message cho phái nữ dựa trên mô hình quét bán kính rộng tương tự Tinder.
   * **Hạn chế kỹ thuật:** Vẫn kế thừa kiến trúc Profile-swipe truyền thống, duy trì áp lực phải có một bộ hồ sơ hình ảnh hoàn hảo (Lookism), tạo rào cản lớn cho tệp người dùng hướng nội.
5. **Locket Widget** 
   * **Cơ chế:** Đồng bộ hóa luồng dữ liệu hình ảnh thời gian thực (Real-time image pipeline) trực tiếp lên Widget.
   * **Hạn chế kỹ thuật:** Bị giới hạn trong mạng lưới đóng (Closed-graph) của danh sách bạn bè đã xác thực. Thiếu hoàn toàn module khám phá thuật toán (Stranger discovery graph) để mở rộng mối quan hệ.

## 2. A table of comparison between existing products

| Architecture / Mechanism | Tinder / Bumble | Happn | Litmatch | Locket | **FLIP (Target System)** |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Location Query** | Bán kính rộng (Km) | Background tracking | Không áp dụng | Không áp dụng | **Hyper-local Geofence** |
| **Data Privacy Vector** | Trung bình | Thấp (Lưu log lịch sử) | Cao | Cao | **Rất cao (No background log)** |
| **Data Entity Focus** | Identity-first | Identity-first | Virtual Avatar | Content-first | **Content-first (Vibe/Image)** |
| **Discovery Graph** | Open (Khoảng cách) | Open (Giao cắt) | Open (Random) | Closed | **Contextual Open (Cùng không gian)** |
| **Location Validation**| ❌ Bỏ qua | ❌ Dựa trên GPS logs | ❌ Bỏ qua | ❌ Bỏ qua | ✅ **Strict Check-in** |

## 3. Insights clearly highlight gaps/opportunities for your app

Từ các điểm nghẽn kỹ thuật của hệ thống hiện tại, Flip xác định 3 cơ hội thiết kế kiến trúc (Architectural Opportunities) đóng vai trò là "đại dương xanh" cho sản phẩm:

* 💡 **Gap 1: Khoảng cách không gian vs. Tỷ lệ chuyển đổi Offline**
  * *Insight:* Các hệ thống spatial index diện rộng trả về tập kết quả không đảm bảo tính khả dụng về mặt không gian, dẫn đến người dùng dễ bị "ghost" khi lên kế hoạch hẹn gặp.
  * *Cơ hội cho Flip:* Áp dụng **Strict Geofence Validation**. Flip không truy vấn người dùng lân cận, mà ràng buộc người dùng vào một không gian vật lý cụ thể (ví dụ: Quán cafe, Thư viện). Tỷ lệ hiện diện vật lý lúc này được đảm bảo 100%, thúc đẩy khả năng trò chuyện thực tế ngay tại trận.

* 💡 **Gap 2: Rủi ro quyền riêng tư trong OS Tracking (Stalking Anxiety)**
  * *Insight:* Việc liên tục poll tọa độ nền của các app như Happn vi phạm nguyên tắc Data Minimization và tạo tâm lý bất an bị theo dõi.
  * *Cơ hội cho Flip:* Triển khai mô hình **Foreground-only Location Fetching** kết hợp **Ephemeral State**. Flip chỉ gọi request tọa độ 1 lần duy nhất khi trigger nút "Check-in". Payload check-in được lưu dưới dạng dữ liệu tạm thời (Time-To-Live), tự động làm sạch khỏi Database sau 2 giờ, loại bỏ hoàn toàn dấu vết lịch sử di chuyển.

* 💡 **Gap 3: Rào cản định danh (Lookism & Identity-based Indexing)**
  * *Insight:* Hệ thống đánh chỉ mục dựa trên User Profile sinh ra áp lực ngoại hình, làm giảm User Activation Rate ở tệp người dùng hướng nội.
  * *Cơ hội cho Flip:* Thiết kế hệ thống **Anonymous Content-first**. Thay vì show mặt, người dùng check-in bằng một bức ảnh không gian (ly nước, cuốn sách). Logic Matchmaking ẩn hoàn toàn định danh cho đến khi có Mutual Match. Điều này dỡ bỏ áp lực phán xét ngoại hình, cho phép kết nối bắt đầu thuần túy từ sự đồng điệu (Vibe).