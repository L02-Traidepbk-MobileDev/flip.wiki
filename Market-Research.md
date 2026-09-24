# 🔍 Market Research: Phân tích Thị trường & Đối thủ

Để định vị chính xác ứng dụng Flip, nhóm đã tiến hành nghiên cứu 5 sản phẩm hiện có trên thị trường có các tính năng liên quan đến định vị (Location-based), ẩn danh (Anonymous) hoặc chia sẻ hình ảnh (Photo-sharing).

## 1. Nghiên cứu 5 sản phẩm tương tự (Existing Products)

1. **Tinder:** Ứng dụng hẹn hò phổ biến nhất hiện nay. Sử dụng định vị GPS để quét người dùng trong một bán kính rộng (từ 2km - 100km). 
   * *Điểm yếu:* Đặt nặng ngoại hình (Face-first), bán kính quá rộng không giải quyết được nhu cầu gặp gỡ "ngay lúc này, ngay tại đây".
2. **Happn:** Ứng dụng hẹn hò dựa trên việc "lướt qua nhau". Ứng dụng theo dõi vị trí ngầm (background tracking) để ghi nhận những người bạn đã từng đi ngang qua trên phố.
   * *Điểm yếu:* Xâm phạm quyền riêng tư nghiêm trọng vì liên tục theo dõi vị trí. Gây cảm giác rùng rợn (creepy/stalking) cho người dùng nữ.
3. **Litmatch:** Ứng dụng mạng xã hội ẩn danh cho phép người dùng gọi điện hoặc chat với người lạ qua các avatar hoạt hình.
   * *Điểm yếu:* Hoàn toàn online và ngẫu nhiên. Không có yếu tố định vị vật lý (Offline location), dẫn đến kết nối ảo, khó tiến tới gặp mặt thực tế.
4. **Bumble:** Tương tự Tinder nhưng trao quyền bắt chuyện cho phái nữ. 
   * *Điểm yếu:* Vẫn duy trì mô hình lướt hồ sơ cá nhân (profile swipe) trong bán kính rộng, tạo áp lực phải có một profile thật đẹp và hoàn hảo.
5. **Locket Widget:** Ứng dụng chia sẻ ảnh khoảnh khắc trực tiếp lên màn hình chính (Widget) của bạn bè. Rất được Gen Z yêu thích vì tính "Real-time" và "Photo-first".
   * *Điểm yếu:* Là mạng lưới đóng (Closed-network), chỉ dùng cho bạn bè thân thiết đã biết mặt, không có tính năng khám phá người lạ (Stranger discovery).

## 2. Bảng so sánh các đối thủ (Comparison Table)

| Tiêu chí / Sản phẩm | Tinder / Bumble | Happn | Litmatch | Locket | **FLIP (Our App)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Tính chất vị trí (Location)** | Bán kính rộng (Vài km) | Lịch sử di chuyển | Random (Toàn quốc) | Không có | **Cùng chung 1 địa điểm** |
| **Bảo vệ quyền riêng tư** | Trung bình | Rất thấp (Tracking ngầm) | Cao (Ẩn danh) | Cao | **Rất cao (Ẩn danh & Geofence)** |
| **Hình thức bắt đầu** | Xem Profile (Mặt/Thông tin) | Xem Profile | Chat ngẫu nhiên | Ảnh chụp khoảnh khắc | **Ảnh chụp khoảnh khắc (Vibe)** |
| **Áp lực ngoại hình** | Rất cao | Rất cao | Thấp | Không có | **Không có (Đến khi Match)** |
| **Yêu cầu Check-in thực tế** | ❌ Không | ❌ Không | ❌ Không | ❌ Không | ✅ **Bắt buộc (No check-in ➔ No discovery)** |

## 3. Insights & Cơ hội thị trường (Gaps / Opportunities)

Từ bảng phân tích trên, nhóm rút ra 3 khoảng trống thị trường (Market Gaps) lớn mà các app hiện tại chưa giải quyết được, và đó chính là "đại dương xanh" (Opportunities) cho Flip:

* 💡 **Gap 1: Bán kính quá rộng vs. Nhu cầu "Tại đây & Bây giờ"**
  * *Insight:* Người dùng Tinder có thể match với một người cách 5km, nhưng việc hẹn gặp tốn rất nhiều thời gian và dễ bị "ghost" (bơ tin nhắn). 
  * *Cơ hội cho Flip:* Thu hẹp hoàn toàn bán kính lại bằng **Geofence Check-in**. Nếu bạn match được ai đó trên Flip, chắc chắn 100% người đó đang ngồi chung một quán cafe hoặc sự kiện với bạn. Khả năng tiến tới một cuộc trò chuyện thực tế là cực kỳ cao.
* 💡 **Gap 2: Cảm giác bất an khi bị theo dõi vị trí (Stalking Anxiety)**
  * *Insight:* Các app như Happn bắt người dùng bật GPS 24/7 để ghi lại đường đi, khiến họ cảm thấy bị theo dõi rùng rợn.
  * *Cơ hội cho Flip:* Cơ chế **Bảo mật giới hạn**. Flip tuyệt đối không theo dõi ngầm. Hệ thống chỉ lấy tọa độ 1 lần duy nhất khi người dùng chủ động bấm nút "Check-in", và dữ liệu này tự động xóa sau 2 tiếng. 
* 💡 **Gap 3: Áp lực ngoại hình (Lookism) ngăn cản người hướng nội**
  * *Insight:* Ứng dụng dating truyền thống giống như một "sàn diễn" ngoại hình, khiến những người hướng nội hoặc không "ăn ảnh" ngại tham gia.
  * *Cơ hội cho Flip:* Mô hình **Photo-first & Anonymous**. Kết hợp tính chân thực của Locket và sự ẩn danh của Litmatch, Flip cho phép người dùng mở lời bằng một góc ảnh check-in (ly nước, cuốn sách). Kết nối bắt đầu từ sự đồng điệu (vibe) thay vì ngoại hình, dỡ bỏ hoàn toàn áp lực phán xét.