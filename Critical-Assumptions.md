# 2.3. Critical Assumptions

## 2.3.1. Overview
Trong quá trình xây dựng định hướng sản phẩm, nhóm xác định rằng mô hình kết nối xã hội dựa trên địa điểm thực tế của Flip phụ thuộc vào một số giả định quan trọng liên quan đến hành vi, động lực sử dụng và mức độ chấp nhận của người dùng.

Mặc dù Flip hướng tới việc giảm rào cản giao tiếp thông qua cơ chế check-in, khám phá khoảnh khắc ẩn danh và Mutual Match, nhóm chưa có đủ bằng chứng để khẳng định người dùng sẽ sẵn sàng tham gia, duy trì tương tác và chấp nhận trải nghiệm kết nối theo mô hình này.

Dựa trên quá trình phân tích định hướng sản phẩm và thảo luận nhóm, ba giả định quan trọng được xác định bao gồm:
- **A1 – Single-player Value:** Người dùng có động lực tiếp tục check-in và lưu giữ khoảnh khắc cá nhân thông qua Check-in History ngay cả khi chưa có Match.
- **A2 – Critical Mass:** Số lượng phiên check-in tại cùng địa điểm trong khoảng thời gian giới hạn có thể đủ để duy trì trải nghiệm khám phá và tương tác.
- **A3 – Moment-first Interaction:** Người dùng sẵn sàng khám phá và thể hiện sự quan tâm thông qua hình ảnh khoảnh khắc và caption, thay vì cần hồ sơ cá nhân đầy đủ ngay từ đầu.

Các giả định được đánh giá dựa trên ba tiêu chí:
- **Impact:** Mức độ ảnh hưởng đến giá trị cốt lõi và tính khả thi của sản phẩm nếu giả định không đúng.
- **Uncertainty:** Mức độ chưa chắc chắn do thiếu bằng chứng thực tế.
- **Decision Relevance:** Khả năng kết quả kiểm chứng làm thay đổi quyết định quan trọng về thiết kế hoặc định hướng sản phẩm.

Việc xác định và ưu tiên các giả định giúp nhóm tập trung nghiên cứu những vấn đề có ảnh hưởng lớn đến Flip trước khi đưa ra các quyết định phát triển tiếp theo.

---

## 2.3.2. Identified Critical Assumptions

### A1 – Single-player Value: Giá trị sử dụng cá nhân của Check-in History

#### Giả định cốt lõi
Người dùng có thể tiếp tục thực hiện check-in và lưu giữ các khoảnh khắc thông qua Check-in History ngay cả khi chưa nhận được Match, vì hoạt động lưu giữ và xem lại những khoảnh khắc cá nhân mang lại giá trị sử dụng độc lập.

#### Tại sao giả định này quan trọng?
Giá trị kết nối xã hội của Flip phụ thuộc vào sự tham gia của những người dùng khác tại cùng địa điểm. Trong giai đoạn đầu triển khai, khi mật độ người tham gia còn hạn chế, người dùng có thể thực hiện nhiều lần check-in nhưng chưa tìm được đối tượng phù hợp để Match.

Nếu Check-in History mang lại giá trị độc lập, tính năng này có khả năng tạo thêm động lực để người dùng tiếp tục sử dụng Flip ngay cả khi chưa hình thành kết nối xã hội.

Ngược lại, nếu người dùng chỉ xem việc chụp ảnh là thao tác bắt buộc để mở khóa Discovery mà không có nhu cầu lưu giữ hoặc xem lại khoảnh khắc, History có thể không tạo ra giá trị giữ chân đáng kể.

#### Quyết định sản phẩm có thể thay đổi
Kết quả kiểm chứng A1 có thể ảnh hưởng đến việc duy trì và ưu tiên phát triển Check-in History.
- Nếu giả định được hỗ trợ, nhóm có thể tiếp tục đầu tư vào trải nghiệm lưu giữ và xem lại khoảnh khắc cá nhân.
- Nếu giả định không được hỗ trợ, nhóm có thể giảm mức độ ưu tiên của History và tập trung nguồn lực vào các tính năng kết nối xã hội.

Nhóm cũng có thể xem xét đơn giản hóa quy trình check-in, chẳng hạn sử dụng GPS một chạm. Tuy nhiên, đây là thay đổi ảnh hưởng đến nguyên tắc Photo-first và cần được đánh giá riêng, không thể quyết định chỉ từ kết quả kiểm chứng giá trị History.

---

### A2 – Critical Mass: Mật độ người dùng và khả năng khám phá

#### Giả định cốt lõi
Tại các địa điểm thử nghiệm của Flip, số lượng người dùng thực hiện check-in trong khoảng thời gian giới hạn có thể duy trì Card Deck với số lượng thẻ khả dụng phù hợp để người dùng tiếp tục khám phá và tương tác. Nhóm sử dụng mức trung bình từ 3 thẻ cho mỗi phiên khám phá làm ngưỡng tham chiếu ban đầu cần kiểm chứng.

#### Tại sao giả định này quan trọng?
Mô hình "Same Place, Same Time" là nền tảng của Flip, nhưng đồng thời giới hạn phạm vi khám phá vào những phiên check-in còn hiệu lực tại cùng một địa điểm.

Khác với các ứng dụng kết nối sử dụng phạm vi tìm kiếm rộng, Flip phụ thuộc vào mật độ người dùng và sự trùng lặp về thời gian check-in tại một địa điểm cụ thể.

Nếu người dùng thường xuyên mở ứng dụng nhưng không tìm thấy nội dung để khám phá, họ có thể không tiếp cận được giá trị kết nối mà Flip đề xuất. Điều này ảnh hưởng trực tiếp đến các hoạt động Like, Mutual Match và Chat.

Do đó, khả năng duy trì đủ nội dung trong Card Deck là một điều kiện quan trọng đối với tính khả thi của mô hình kết nối theo địa điểm.

#### Quyết định sản phẩm có thể thay đổi
Kết quả kiểm chứng A2 có thể ảnh hưởng đến chiến lược triển khai theo địa điểm, cơ chế giới hạn thời gian và không gian hoặc phạm vi khám phá.
- Nếu giả định được hỗ trợ, nhóm có thể tiếp tục triển khai mô hình khám phá theo địa điểm và thời gian hiện tại.
- Nếu giả định không được hỗ trợ, nhóm cần xem xét lại chiến lược thu hút người dùng, lựa chọn địa điểm thử nghiệm hoặc điều chỉnh giới hạn khám phá.

Các phương án từng được thảo luận như kéo dài thời gian hiệu lực của check-in (TTL) hoặc mở rộng khám phá sang địa điểm lân cận (Nearby) có thể được cân nhắc. Tuy nhiên, những thay đổi này cần được đánh giá về ảnh hưởng đến nguyên tắc "Same Place, Same Time" và quyền riêng tư trước khi triển khai.

---

### A3 – Moment-first Interaction: Trải nghiệm kết nối dựa trên khoảnh khắc

#### Giả định cốt lõi
Hình ảnh khoảnh khắc check-in kết hợp dòng trạng thái ngắn có thể cung cấp đủ thông tin và tạo sự hứng thú để người dùng sẵn sàng thể hiện sự quan tâm (Like), mà không cần xem hồ sơ cá nhân đầy đủ ngay từ đầu.

#### Tại sao giả định này quan trọng?
Photo-first & Anonymous là một trong những nguyên tắc thiết kế cốt lõi và là điểm khác biệt của Flip so với các cách tiếp cận tập trung vào hồ sơ cá nhân.

Thay vì ưu tiên ảnh chân dung hoặc thông tin profile, Flip sử dụng khoảnh khắc check-in và Micro-caption để tạo chủ đề mở đầu tương tác.

Tuy nhiên, nhóm chưa thể khẳng định rằng những thông tin này đủ để người dùng cảm thấy hứng thú và sẵn sàng thể hiện sự quan tâm.

Bên cạnh mức độ hấp dẫn của nội dung, việc hạn chế thông tin cá nhân cũng có thể ảnh hưởng đến cảm giác tin cậy và an toàn khi kết nối với người chưa quen.

Vì vậy, nhóm cần xem xét cả khả năng tạo sự quan tâm từ nội dung khoảnh khắc và những thông tin bổ sung mà người dùng có thể cần trước khi quyết định tương tác.

#### Quyết định sản phẩm có thể thay đổi
Kết quả kiểm chứng A3 có thể ảnh hưởng đến thiết kế Card Deck, mức độ ưu tiên của hình ảnh khoảnh khắc và cách hiển thị thông tin cá nhân.
- Nếu giả định được hỗ trợ, nhóm có thể tiếp tục ưu tiên giao diện Moment-first với hình ảnh check-in và Micro-caption làm nội dung chính.
- Nếu giả định không được hỗ trợ, nhóm cần xem xét điều chỉnh thiết kế Card Deck hoặc cung cấp thêm thông tin cá nhân phù hợp trước khi người dùng đưa ra quyết định Like/Pass.

Những phương án như thay đổi kích thước avatar, bổ sung tín hiệu xác thực (Verified Badge) hoặc hiển thị thêm thông tin profile cần được đánh giá trong mối quan hệ với nguyên tắc ẩn danh và bảo vệ quyền riêng tư của Flip.

---

## 2.3.3. Critical Assumption Prioritization

Sau khi xác định ba giả định, nhóm tiến hành đánh giá sơ bộ mức độ ưu tiên dựa trên mức độ ảnh hưởng đến giá trị sản phẩm (Impact), mức độ chưa chắc chắn (Uncertainty) và khả năng thay đổi quyết định sản phẩm (Decision Relevance).

| Critical Assumption | Impact | Uncertainty | Decision Relevance | Priority |
| :--- | :--- | :--- | :--- | :--- |
| **A1 – Single-player Value** | Medium | High | Điều chỉnh tính năng bổ sung | P3 |
| **A2 – Critical Mass** | High | High | Có thể thay đổi tính khả thi và phạm vi mô hình kết nối | P1 |
| **A3 – Moment-first Interaction** | High | High | Có thể thay đổi thiết kế trải nghiệm khám phá | P2 |

Bảng trên thể hiện đánh giá sơ bộ dựa trên phân tích rủi ro và các giả định chưa được kiểm chứng. Mức độ ưu tiên là nhận định phục vụ quyết định nghiên cứu, không phải kết quả đo lường thực nghiệm.

### A1 – Single-player Value
A1 ảnh hưởng đến động lực tiếp tục sử dụng Flip, đặc biệt trong giai đoạn người dùng chưa có Match.

Tuy nhiên, Check-in History được xem là giá trị bổ sung, không phải điều kiện bắt buộc để thực hiện các hoạt động Discovery, Match và Chat. Nếu giả định không được hỗ trợ, nhóm vẫn có thể duy trì giá trị kết nối xã hội bằng cách điều chỉnh mức độ ưu tiên của History.

Do đó, nhóm đề xuất xếp A1 ở mức ưu tiên P3.

### A2 – Critical Mass
A2 ảnh hưởng trực tiếp đến khả năng người dùng tiếp cận giá trị cốt lõi của Flip.

Nếu Card Deck không có nội dung để khám phá, những bước tương tác tiếp theo như Like, Mutual Match và Chat sẽ khó diễn ra, bất kể các chức năng này được triển khai tốt đến đâu.

Đồng thời, mật độ check-in phụ thuộc vào hành vi tham gia của nhiều người dùng tại cùng địa điểm và trong khoảng thời gian giới hạn. Đây là yếu tố không thể được bảo đảm chỉ thông qua thiết kế hoặc triển khai kỹ thuật.

Vì vậy, nhóm đề xuất xếp A2 ở mức ưu tiên P1.

### A3 – Moment-first Interaction
A3 ảnh hưởng trực tiếp đến mức độ chấp nhận trải nghiệm và điểm khác biệt của Flip.

Nếu người dùng không cảm thấy đủ hứng thú hoặc tin cậy khi khám phá thông qua khoảnh khắc, nhóm có thể phải điều chỉnh đáng kể cách thiết kế Card Deck và hiển thị thông tin cá nhân.

Tuy nhiên, khác với A2, giả định A3 có thể được kiểm chứng sớm thông qua prototype trước khi cần triển khai toàn bộ hệ thống kết nối theo địa điểm.

Do đó, nhóm đề xuất xếp A3 ở mức ưu tiên P2, đồng thời xem xét nghiên cứu song song nếu nguồn lực cho phép.

Thứ tự ưu tiên trên phản ánh đánh giá ban đầu về mức độ rủi ro và sự phụ thuộc giữa các chức năng, không đồng nghĩa những giả định còn lại ít quan trọng hoặc đã được xác nhận.

---

## 2.3.4. Selected Critical Assumption for Further Investigation

**Selected Assumption:** **A2 – Critical Mass & Discovery Availability**

Dựa trên kết quả đánh giá mức độ ảnh hưởng, tính chưa chắc chắn và khả năng thay đổi quyết định sản phẩm, nhóm lựa chọn **A2 – Critical Mass** làm giả định ưu tiên kiểm chứng.

A2 được lựa chọn vì khả năng duy trì đủ số lượng phiên check-in hợp lệ là điều kiện quan trọng để người dùng tiếp cận trải nghiệm Discovery, Like và Mutual Match. Nếu Card Deck thường xuyên trống, giá trị kết nối mà Flip đề xuất sẽ khó được hiện thực hóa, bất kể các chức năng kỹ thuật đã được triển khai đầy đủ.

Đồng thời, mật độ người dùng tại cùng địa điểm trong khoảng thời gian giới hạn phụ thuộc vào hành vi tham gia thực tế, chưa thể được bảo đảm chỉ bằng thiết kế hệ thống. Việc kiểm chứng giả định này có thể dẫn đến những quyết định quan trọng về địa điểm triển khai, giới hạn thời gian hoặc phạm vi khám phá.

Giả định A2 có thể được kiểm chứng thông qua việc quan sát số lượng phiên check-in hợp lệ, mức độ sẵn có của nội dung trong Card Deck và phản ứng của người dùng trong bối cảnh thử nghiệm thực tế.

Việc ưu tiên A2 không đồng nghĩa với việc A1 và A3 đã được xác nhận. Hai giả định còn lại vẫn cần được nghiên cứu để đánh giá động lực sử dụng và mức độ chấp nhận trải nghiệm kết nối của Flip.