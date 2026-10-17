## 2.3. Critical Assumptions

### 2.3.1. Overview
Mô hình kết nối xã hội dựa trên địa điểm của Flip phụ thuộc vào một số giả định về nhu cầu, hành vi và mức độ chấp nhận của người dùng. Những giả định này cần được kiểm chứng trước khi nhóm quyết định phạm vi và định hướng phát triển sản phẩm.

Nhóm xác định ba giả định quan trọng:
- **A1 – Single-player Value:** Check-in History có thể mang lại giá trị cá nhân ngay cả khi người dùng chưa có Match.
- **A2 – Critical Mass:** Số lượng check-in hợp lệ tại cùng địa điểm có thể duy trì đủ nội dung cho trải nghiệm Discovery.
- **A3 – Moment-first Interaction:** Nội dung khoảnh khắc và Micro-caption có thể tạo đủ sự quan tâm để người dùng quyết định Like mà không cần hồ sơ cá nhân đầy đủ.

Các giả định được đánh giá theo **Impact**, **Uncertainty** và **Decision Relevance** để xác định vấn đề cần nghiên cứu trước.

---

### 2.3.2. Identified Critical Assumptions

#### A1 – Single-player Value: Giá trị cá nhân của Check-in History
- **Assumption:** Người dùng có thể nhận được giá trị từ việc lưu giữ và xem lại những khoảnh khắc cá nhân thông qua Check-in History, ngay cả khi không hình thành kết nối với người khác.
- **Why It Matters:** Check-in History được xem là tính năng bổ sung, có thể tạo thêm giá trị sử dụng ngoài hoạt động kết nối xã hội. Tuy nhiên, chưa có bằng chứng cho thấy người dùng thực sự cần một không gian lưu giữ khoảnh khắc trong Flip khi đã có những nền tảng chia sẻ ảnh khác.
- **Potential Product Decision:** Kết quả nghiên cứu sẽ quyết định có nên phát triển và ưu tiên Check-in History trong các giai đoạn tiếp theo hay không. Tính năng này không phải điều kiện bắt buộc của Core MVP.

#### A2 – Critical Mass: Mật độ check-in và khả năng khám phá
- **Assumption:** Tại các địa điểm thử nghiệm, số lượng check-in hợp lệ trong khoảng thời gian giới hạn có thể duy trì trung bình ít nhất **3 Available Cards** mỗi Discovery Session. Đây là ngưỡng tham chiếu ban đầu do nhóm đề xuất, chưa phải tiêu chuẩn đã được kiểm chứng.

> **Definition – Available Cards:**  
> Available Card là thẻ đủ điều kiện xuất hiện trong Card Deck tại thời điểm người dùng mở Discovery, với các điều kiện:
> - Thuộc check-in của người dùng khác tại cùng địa điểm.
> - Check-in còn hiệu lực trong thời hạn TTL 2 giờ.
> - Không thuộc nội dung đã bị ẩn, bị chặn, đã xử lý Like/Pass hoặc không đủ điều kiện hiển thị.

> **Measurement Rules:**  
> - **Available Cards per Session:** Số thẻ đủ điều kiện hiển thị khi mở Card Deck, không phải số thẻ người dùng thực sự đã xem.
> - **Empty Deck:** Discovery Session không có Card hợp lệ được tính là 0 Card và vẫn được đưa vào phép tính trung bình.
> - **Technical Errors:** Những phiên không tải được Card Deck do lỗi kỹ thuật được thống kê riêng, không xem là Empty Deck.

- **Why It Matters:** Flip giới hạn Discovery trong những check-in còn hiệu lực tại cùng địa điểm. Nếu số lượng người tham gia không đủ, Card Deck có thể thường xuyên trống, khiến người dùng không thể tiếp tục Like, Match hoặc Chat.Một check-in hợp lệ chỉ xác nhận người đăng đã có mặt tại địa điểm khi check-in, không bảo đảm họ vẫn đang ở đó khi người khác khám phá.
- **Potential Product Decision:** Nếu Critical Mass không đủ, nhóm cần xem xét lại địa điểm triển khai, chiến lược thu hút người dùng hoặc giới hạn Discovery. Những thay đổi về TTL hay phạm vi địa điểm phải được đánh giá thận trọng vì có thể ảnh hưởng đến định hướng sản phẩm và quyền riêng tư.

#### A3 – Moment-first Interaction: Kết nối dựa trên khoảnh khắc
- **Assumption:** Hình ảnh khoảnh khắc và Micro-caption có thể cung cấp đủ bối cảnh, tạo sự hứng thú để người dùng quyết định Like mà không cần xem hồ sơ cá nhân đầy đủ ngay từ đầu.
- **Why It Matters:** Moment-first & Anonymous là một trong những nguyên tắc trải nghiệm cốt lõi của Flip. Tuy nhiên, nội dung khoảnh khắc có thể chưa đủ để người dùng đánh giá sự phù hợp hoặc cảm thấy tin tưởng khi kết nối với người chưa quen.
- **Potential Product Decision:** Nếu giả định không được hỗ trợ, nhóm cần điều chỉnh cách trình bày Card Deck hoặc bổ sung thông tin phù hợp để hỗ trợ quyết định Like/Pass, đồng thời duy trì nguyên tắc bảo vệ quyền riêng tư.

#### Additional Consideration – Privacy & Safety
Privacy & Safety là yêu cầu xuyên suốt quá trình thiết kế và kiểm chứng Flip. Hệ thống cần hạn chế tiết lộ vị trí chính xác, không theo dõi GPS liên tục và hỗ trợ các cơ chế Report, Block/Unmatch.

Bên cạnh khả năng tạo kết nối, nhóm cần xem xét liệu trải nghiệm ẩn danh và thông tin địa điểm có khiến người dùng cảm thấy thiếu an toàn hoặc lo ngại bị nhận diện hay không.

---

### 2.3.3. Critical Assumption Prioritization

Nhóm đánh giá ba giả định theo mức độ ảnh hưởng đến giá trị sản phẩm, tính chưa chắc chắn và khả năng thay đổi quyết định phát triển.

| Critical Assumption | Impact | Uncertainty | Decision Relevance | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **A1 – Single-player Value** | Medium | High | Quyết định ưu tiên phát triển tính năng bổ sung | **P3** |
| **A2 – Critical Mass** | High | High | Có thể thay đổi tính khả thi và phạm vi mô hình Discovery | **P1** |
| **A3 – Moment-first Interaction** | High | High | Có thể thay đổi thiết kế Card Deck và trải nghiệm kết nối | **P2** |

#### Prioritization Rationale
- **A1 – P3:** Check-in History có thể mang lại giá trị bổ sung nhưng không quyết định khả năng hoạt động của Core MVP.
- **A2 – P1:** Nếu thiếu Card khả dụng, người dùng không thể tiếp cận giá trị kết nối cốt lõi, bất kể các tính năng Matching và Chat được triển khai tốt.
- **A3 – P2:** Moment-first ảnh hưởng trực tiếp đến trải nghiệm và định hướng khác biệt, nhưng có thể được điều chỉnh ở cấp độ giao diện và nội dung khám phá.

---

### 2.3.4. Selected Critical Assumption for Further Investigation

#### Selected Assumption: A2 – Critical Mass & Discovery Availability
Nhóm lựa chọn **A2 – Critical Mass** để kiểm chứng trước vì đây là điều kiện quan trọng để mô hình Discovery của Flip có thể tạo ra giá trị thực tế.

Nếu Card Deck thường xuyên không có nội dung, nhóm có thể phải thay đổi chiến lược triển khai, cách thu hút người dùng hoặc phạm vi khám phá. Vì vậy, kết quả kiểm chứng A2 có khả năng làm thay đổi quyết định sản phẩm, thay vì chỉ dẫn đến những điều chỉnh giao diện nhỏ.

#### Evidence to Collect

| Metric | Purpose |
| :--- | :--- |
| **Available Cards per Session** | Đánh giá số lượng nội dung hợp lệ trung bình, bao gồm phiên có 0 Card |
| **Empty Deck Rate** | Xác định tần suất người dùng không tìm thấy Card |
| **Check-in Density** | Đánh giá sự phân bố check-in theo địa điểm và thời điểm |
| **Like/Pass Behavior** | Ghi nhận người dùng có tiếp tục tương tác khi có Card khả dụng hay không |

*Việc đánh giá cần xem xét đồng thời số Card trung bình và tỷ lệ Empty Deck, vì mức trung bình đạt ngưỡng chưa chắc phản ánh trải nghiệm ổn định tại mọi thời điểm.*

*Ngưỡng 3 Cards/Session chỉ là giả thuyết đo lường ban đầu và có thể được điều chỉnh theo dữ liệu thực nghiệm. Các thử nghiệm có người tham gia được bố trí sẵn cũng cần được phân biệt với mật độ người dùng tự nhiên.*

#### Expected Outcome
Kết quả kiểm chứng A2 sẽ giúp quyết định liệu mô hình Discovery giới hạn theo địa điểm và thời gian có phù hợp để tiếp tục phát triển, hay cần điều chỉnh chiến lược triển khai trước khi mở rộng sản phẩm.