# 🔍 Market Research

Phân tích kỹ thuật về kiến trúc của các sản phẩm hiện tại nhằm xác định khoảng trống thị trường và định hình thiết kế hệ thống của dự án Flip.

## 1. Research on at least 5 similar products

1. **Tinder:** Ứng dụng hẹn hò phổ biến nhất hiện nay, cho phép lướt hồ sơ người dùng trong một bán kính địa lý rộng.
   * *Điểm mạnh:* Tập người dùng cực lớn, cơ chế vuốt (swipe) dễ gây nghiện.
   * *Điểm yếu:* Bán kính rộng khiến việc hẹn gặp thực tế tốn nhiều thời gian lên kế hoạch và dễ bị "ghost" (bơ tin nhắn).
2. **Bumble:** Ứng dụng hẹn hò tương tự Tinder nhưng có cơ chế bắt buộc phái nữ phải nhắn tin trước (Make the first move).
   * *Điểm mạnh:* Trao quyền chủ động và an toàn hơn cho phái nữ.
   * *Điểm yếu:* Vẫn duy trì mô hình lướt hồ sơ (Profile-centric), tạo áp lực phải có một bộ ảnh cá nhân đẹp (Lookism), gây e ngại cho người hướng nội.
3. **Happn:** Ứng dụng khám phá những người bạn đã từng đi ngang qua trên đường dựa trên lịch sử di chuyển.
   * *Điểm mạnh:* Tạo cảm giác lãng mạn, định mệnh ngoài đời thực.
   * *Điểm yếu:* Bắt buộc chạy ngầm (background tracking) để liên tục ghi lại tọa độ GPS, gây hao pin và tạo cảm giác bất an bị theo dõi lịch sử đi lại.
4. **Litmatch:** Mạng xã hội ẩn danh, kết nối ngẫu nhiên qua avatar hoạt hình và tính năng gọi điện thoại/nhắn tin.
   * *Điểm mạnh:* Ẩn danh hoàn toàn, không có áp lực phán xét ngoại hình, rất dễ mở lời.
   * *Điểm yếu:* Hoàn toàn là kết nối ảo (Online-only). Không có yếu tố không gian vật lý, nên tỷ lệ tiến tới một cuộc gặp mặt ngoài đời (IRL) gần như bằng 0.
5. **Locket Widget:** Ứng dụng chia sẻ ảnh khoảnh khắc trực tiếp lên màn hình chính (Widget) của bạn bè.
   * *Điểm mạnh:* Chân thực, tức thời (real-time), chia sẻ vibe hiện tại mà không cần quan tâm đến tính thẩm mỹ hoàn hảo.
   * *Điểm yếu:* Là mạng lưới đóng (Closed-network) chỉ dành cho nhóm bạn thân đã biết mặt từ trước, không có tính năng khám phá để mở rộng mối quan hệ với người lạ.

## 2. A table of comparison between existing products

| Tiêu chí | Tinder | Bumble | Happn | Litmatch | Locket | **FLIP (Our App)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Phạm vi khám phá** | Bán kính rộng (Km) | Bán kính rộng (Km) | Lịch sử đi ngang qua | Ngẫu nhiên (Online) | Chỉ bạn bè thân | **Cùng chung 1 địa điểm** |
| **Điểm chạm đầu tiên** | Khuôn mặt & Profile | Khuôn mặt & Profile | Khuôn mặt & Profile | Avatar hoạt hình ảo | Ảnh khoảnh khắc | **Ảnh khoảnh khắc (Vibe)** |
| **Áp lực ngoại hình** | Rất cao | Rất cao | Rất cao | Thấp | Không có | **Không có (Ẩn danh)** |
| **Tỷ lệ gặp mặt thực tế**| Thấp (Dễ bị ghost) | Thấp (Dễ bị ghost) | Trung bình | Rất thấp (Chỉ ảo) | Đã quen từ trước | **Rất cao (Cùng không gian)** |
| **Yêu cầu Check-in GPS**| ❌ Không | ❌ Không | ❌ Không (Chạy ngầm) | ❌ Không | ❌ Không | ✅ **Bắt buộc (1 lần)** |

## 3. Insights clearly highlight gaps/opportunities for your app

Từ bảng so sánh trên, nhóm rút ra 3 khoảng trống thị trường (Gaps) mà các đối thủ chưa giải quyết triệt để, mở ra cơ hội (Opportunities) trực tiếp cho Flip:

* 💡 **Gap 1: Bán kính rộng làm giảm động lực gặp mặt (Tinder, Bumble)**
  * *Insight:* Người dùng lướt thấy nhau trên app nhưng việc set-up một buổi hẹn ngoài đời thường mất nhiều thời gian, dễ sinh ra tâm lý lười biếng.
  * *Cơ hội cho Flip:* Tính năng **Geofence Check-in** ép buộc người dùng phải có mặt tại chung một không gian vật lý (VD: cùng một thư viện, quán cafe). Khi quá trình ghép đôi xảy ra, cả hai đã ở sẵn đó, loại bỏ rào cản di chuyển và thúc đẩy cuộc trò chuyện diễn ra "ngay tại trận".

* 💡 **Gap 2: Áp lực ngoại hình cản trở người hướng nội (Tinder, Bumble, Happn)**
  * *Insight:* Mức độ cạnh tranh ngoại hình trên các app truyền thống quá cao khiến những người ngại chụp ảnh không dám tham gia.
  * *Cơ hội cho Flip:* Kế thừa tính chân thực của Locket, Flip thiết kế mô hình **Anonymous Photo-first**. Người dùng mở lời bằng một bức ảnh không gian (ly nước, cuốn sách) để khoe "Vibe" thay vì khoe mặt. Áp lực ngoại hình được dỡ bỏ hoàn toàn cho đến khi cả hai có sự đồng thuận mở Chat.

* 💡 **Gap 3: Kết nối ẩn danh thiếu bối cảnh thực tế (Litmatch)**
  * *Insight:* Ẩn danh giúp người ta dễ bắt chuyện, nhưng ẩn danh ngẫu nhiên trên mạng thường chỉ tạo ra các mối quan hệ ảo, kém chất lượng và khó đi đến đời thực.
  * *Cơ hội cho Flip:* Đem sự ẩn danh an toàn đặt vào một **bối cảnh không gian thực**. Người dùng vẫn được bảo vệ danh tính, nhưng họ biết chắc chắn đối phương là một người thật đang ngồi cách mình vài mét. Điều này vừa giữ được sự an toàn, vừa tạo ra cảm giác tò mò, hồi hộp rất tự nhiên.