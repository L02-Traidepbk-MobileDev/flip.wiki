# 2.6. Existing Solutions and Alternatives

## 2.6.1. Research Scope & Approach
Nghiên cứu các giải pháp hiện có và phương án thay thế (Existing Solutions and Alternatives) nhằm tìm hiểu những cách người dùng đang giải quyết nhu cầu khám phá, tiếp cận và kết nối với người chưa quen trong không gian công cộng.

Dựa trên kết quả Market Research và User Research tại mục 2.5, nhóm xem xét hai nhóm giải pháp:
- **Existing Applications:** Tinder, Bumble, Happn, Litmatch và Locket Widget, đại diện cho các mô hình Profile-based Discovery, Mutual Matching, Location-based Connection, Online Social Interaction và Moment Sharing.
- **Current User Alternatives:** Bắt chuyện trực tiếp, Facebook, nhờ bạn bè hỗ trợ và Group/Confession — những cách kết nối được người tham gia khảo sát thuật lại.

Năm ứng dụng được lựa chọn dựa trên mức độ liên quan đến các cơ chế cốt lõi của Flip, không chỉ dựa trên mức độ phổ biến.

Thông tin giới thiệu, tính năng, điểm mạnh và điểm yếu của từng ứng dụng đã được trình bày tại mục 2.5.2 – Market Research. Vì vậy, phần này tập trung so sánh các giải pháp, xác định những nhu cầu đã được đáp ứng, những giới hạn trong bối cảnh sử dụng của Flip và các bài học có thể áp dụng vào sản phẩm.

---

## 2.6.2. Existing Applications Comparison

### Comparative Analysis
Bảng sau tổng hợp những đặc điểm chính của năm ứng dụng đã nghiên cứu và đối chiếu với mô hình Flip được đề xuất.

| Criteria | Tinder | Bumble | Happn | Litmatch | Locket | Flip (Proposed) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Purpose** | Dating | Dating / Connection | Location-based Dating | Online Social Connection | Moment Sharing | Location-based Social Matching |
| **Discovery Model** | Profile-based | Profile-based | Crossed Paths + Profile | Content / Interests / Avatar | Existing Friends | Geofenced Check-in + Moment |
| **First Interaction Context** | Ảnh và hồ sơ cá nhân | Hồ sơ cá nhân | Người từng ở gần nhau | Nội dung, sở thích và tương tác trực tuyến | Ảnh từ bạn bè | Ảnh check-in + Micro-caption |
| **Location Context** | Khám phá theo khu vực | Khám phá theo khu vực | Lịch sử những lần đi ngang qua | Không phải cơ chế khám phá chính | Không phải cơ chế chia sẻ chính | Check-in tại cùng địa điểm |
| **Anonymous / Avatar-based Interaction** | Không phải mô hình chính | Không phải mô hình chính | Không phải mô hình chính | Có yếu tố avatar và danh tính trực tuyến | Chia sẻ với người đã quen | Anonymous Moment-first |
| **Mutual Matching** | Có | Có | Có | Tùy hình thức tương tác | Không phải cơ chế chính | Có |
| **Moment Sharing** | Không phải mô hình chính | Không phải mô hình chính | Không phải mô hình chính | Có nội dung cộng đồng | Cơ chế cốt lõi | Nội dung chính của Discovery |
| **Connection Context** | Người mới trong phạm vi tìm kiếm | Người mới trong phạm vi tìm kiếm | Người từng đi ngang qua nhau | Người dùng trực tuyến | Bạn bè, người thân | Người có check-in hợp lệ tại cùng địa điểm |

*Bảng phản ánh cơ chế chủ đạo của từng sản phẩm, không phải danh sách đầy đủ tất cả chức năng. Các thông tin về Flip là thiết kế đề xuất và chưa được kiểm chứng về hiệu quả thực tế.*

### Strengths, Limitations & Lessons Learned

| Existing Solution | What Works Well | Limitations in Flip's Target Context | Lesson for Flip |
| :--- | :--- | :--- | :--- |
| **Tinder** | Luồng Discovery → Like/Pass → Match → Chat rõ ràng; cung cấp thông tin hồ sơ trước khi tương tác | Khám phá dựa trên profile và phạm vi tìm kiếm, không lấy cùng một phiên check-in tại địa điểm làm điều kiện chính | Giữ luồng kết nối đơn giản; tập trung tạo khác biệt ở bối cảnh Discovery |
| **Bumble** | Có cơ chế Mutual Matching và Opening Moves hỗ trợ bắt đầu cuộc trò chuyện | Chủ đề mở đầu chủ yếu gắn với hồ sơ hoặc tương tác sau Match, thay vì dùng khoảnh khắc tại địa điểm làm nội dung khám phá chính | Kết hợp sự quan tâm hai chiều với chủ đề trò chuyện tự nhiên từ Micro-caption |
| **Happn** | Kết nối hoạt động khám phá với những lần gặp gỡ hoặc đi ngang qua nhau ngoài đời thực | Dựa trên lịch sử giao nhau, không tập trung vào check-in chủ động tại một địa điểm cụ thể | Tận dụng Location Context nhưng hạn chế thu thập và tiết lộ dữ liệu vị trí không cần thiết |
| **Litmatch** | Hỗ trợ tương tác qua nội dung, sở thích, avatar và các hoạt động trực tuyến | Không lấy việc cùng check-in tại một địa điểm vật lý làm cơ chế kết nối cốt lõi | Khai thác nội dung và điểm chung để bắt đầu tương tác, thay vì hoàn toàn phụ thuộc ảnh chân dung |
| **Locket Widget** | Chia sẻ ảnh nhanh, lưu giữ lịch sử khoảnh khắc và duy trì tương tác giữa bạn bè | Tập trung vào quan hệ đã tồn tại, không hướng đến khám phá và Mutual Matching với người lạ tại cùng địa điểm | Học hỏi trải nghiệm tạo nội dung đơn giản và xem xét giá trị cá nhân của Check-in History |

### Needs Already Addressed
Các giải pháp hiện tại đã đáp ứng nhiều nhu cầu quan trọng:
- Khám phá và kết nối với người mới: Tinder, Bumble và Happn.
- Xác định sự quan tâm hai chiều: Các cơ chế Mutual Matching trên ứng dụng Dating.
- Hỗ trợ mở đầu cuộc trò chuyện: Opening Moves của Bumble và các hình thức tương tác dựa trên nội dung.
- Liên kết kết nối trực tuyến với bối cảnh ngoài đời thực: Happn.
- Giao tiếp dựa trên avatar, nội dung và sở thích: Litmatch.
- Chia sẻ và lưu giữ khoảnh khắc: Locket Widget.

Vì vậy, Flip không nên xem Like/Pass, Mutual Matching, Chat hoặc chia sẻ khoảnh khắc là những chức năng hoàn toàn mới. Cơ hội phát triển cần được xem xét nằm ở cách kết hợp những cơ chế này trong một tình huống sử dụng cụ thể, thay vì chỉ bổ sung những tính năng đã xuất hiện trên các sản phẩm khác.

---

## 2.6.3. Current User Alternatives

Bên cạnh các ứng dụng chuyên biệt, nghiên cứu người dùng tại mục 2.5.1 ghi nhận những phương án mà người tham gia từng sử dụng để tiếp cận hoặc tìm hiểu người đã gặp ngoài đời.

| Alternative | Số người từng sử dụng | What Works Well | Limitations in Flip's Context |
| :--- | :--- | :--- | :--- |
| **Direct Conversation** | 10/16 | Giao tiếp trực tiếp, tức thời, không cần ứng dụng | Có thể khó bắt đầu khi thiếu chủ đề hoặc không biết đối phương có muốn tương tác |
| **Facebook** | 8/16 | Tìm hiểu hồ sơ, kết bạn và nhắn tin trên nền tảng quen thuộc | Có thể khó xác định đúng người nếu chưa biết tên hoặc tài khoản |
| **Friends / Mutual Acquaintances** | 6/16 | Có người trung gian giúp giới thiệu và cung cấp bối cảnh tin cậy | Phụ thuộc vào việc hai người có mối quan hệ quen biết chung |
| **Groups / Confession** | 3/16 | Cho phép đăng nội dung hoặc tìm kiếm người khác trong cùng cộng đồng | Việc kết nối phụ thuộc vào khả năng bài đăng được nhìn thấy và người liên quan phản hồi |

*(Câu hỏi cho phép lựa chọn nhiều phương án. Đây là các cách đã từng được sử dụng theo phản hồi tự thuật, không phải số liệu sử dụng thường xuyên hay hiện tại).*

Một phương án khác cũng cần được xem xét là **không thực hiện hành động kết nối**. Người dùng có thể lựa chọn tiếp tục công việc cá nhân, đặc biệt khi mong muốn làm quen không đủ lớn để họ chủ động bắt chuyện hoặc sử dụng một ứng dụng.

### Lessons from Current Alternatives

1. **Đơn giản và thuận tiện là những lợi thế khó thay thế:** Bắt chuyện trực tiếp không yêu cầu cài đặt ứng dụng, tạo tài khoản hoặc thực hiện check-in. Do đó, Flip cần cung cấp lợi ích rõ ràng để bù đắp những thao tác bổ sung mà người dùng phải thực hiện.
2. **Thông tin cá nhân và mối quan hệ chung có thể hỗ trợ lòng tin:** Facebook và sự giới thiệu từ bạn bè cung cấp những cách để tìm hiểu danh tính hoặc bối cảnh của người muốn kết nối. Flip cần cân nhắc điều này khi thiết kế trải nghiệm ẩn danh, tránh khiến người dùng thiếu thông tin cần thiết để cảm thấy an toàn.
3. **Bối cảnh chung không đồng nghĩa với khả năng tìm đúng người:** Các Group/Confession có thể giúp kết nối những người cùng trường hoặc cộng đồng, nhưng không nhất thiết cung cấp thông tin về những người đã check-in tại một địa điểm cụ thể. Flip có thể tập trung vào bối cảnh địa điểm để thu hẹp phạm vi khám phá, đồng thời phải giải quyết rủi ro thiếu người dùng trong phạm vi đó.

Như vậy, những phương án hiện tại không chỉ là đối thủ thay thế mà còn cung cấp các nguyên tắc quan trọng về sự thuận tiện, cảm giác tin cậy và khả năng bắt đầu tương tác.

---

## 2.6.4. Market Gaps & Opportunities

Từ quá trình so sánh, nhóm xác định ba khoảng trống tiềm năng liên quan đến tình huống kết nối mà Flip hướng tới.

### Gap 1 – Discovery chưa tập trung vào cùng một địa điểm check-in

#### Existing Solutions
Tinder và Bumble hỗ trợ tìm kiếm người dùng theo khu vực, trong khi Happn sử dụng bối cảnh những lần người dùng từng đi ngang qua nhau. Các cơ chế này không lấy việc chủ động check-in tại cùng một địa điểm cụ thể làm điều kiện khám phá chính.

#### Opportunity for Flip
Flip sử dụng Location Verification & Geofence Check-in để xác nhận người dùng có mặt tại địa điểm khi tạo phiên check-in. Thay vì chỉ hỏi *"Ai đang ở gần tôi?"*, Flip tập trung vào: *"Ai đã check-in tại cùng địa điểm với tôi trong khoảng thời gian gần đây?"*. Cơ chế này có thể tạo một bối cảnh chung cụ thể để bắt đầu tương tác.

#### Potential Risk
Giới hạn khám phá trong cùng địa điểm và khoảng thời gian ngắn có thể khiến Card Deck thiếu nội dung. Đây là rủi ro liên quan trực tiếp đến **A2 – Critical Mass**, giả định đã được ưu tiên tại mục 2.3.

---

### Gap 2 – Profile-centric Discovery có thể tạo áp lực khi bắt đầu kết nối

#### Existing Solutions
Các ứng dụng như Tinder và Bumble chủ yếu sử dụng hồ sơ cá nhân và hình ảnh làm cơ sở để người dùng khám phá và tìm hiểu đối phương. Mô hình này cung cấp thông tin cần thiết, nhưng cũng yêu cầu người dùng thể hiện danh tính và hình ảnh bản thân ngay từ giai đoạn đầu.

#### Opportunity for Flip
Flip đề xuất trải nghiệm:
$$\text{Moment} \rightarrow \text{Anonymous Discovery} \rightarrow \text{Like} \rightarrow \text{Mutual Match}$$

Người dùng có thể khám phá hình ảnh khoảnh khắc và Micro-caption trước khi cần tiếp cận nhiều thông tin cá nhân hơn. Hướng tiếp cận này có thể tạo điểm chung cho cuộc trò chuyện và giảm sự phụ thuộc vào ảnh chân dung.

#### Potential Risk
Việc hạn chế thông tin cá nhân có thể khiến người dùng thiếu cơ sở đánh giá đối phương hoặc không đủ hứng thú để Like. Vì vậy, giả định **A3 – Moment-first Interaction** cần được kiểm chứng bằng hành vi sử dụng thực tế.

---

### Gap 3 – Kết nối trực tuyến chưa nhất thiết gắn với một bối cảnh vật lý cụ thể

#### Existing Solutions
Litmatch và các cộng đồng trực tuyến hỗ trợ người dùng bắt đầu tương tác thông qua nội dung, sở thích hoặc bối cảnh cộng đồng. Tuy nhiên, những cơ chế này không lấy việc xác nhận check-in tại cùng một địa điểm thực tế làm nền tảng khám phá.

#### Opportunity for Flip
Flip kết hợp:
$$\text{Anonymous Moment} + \text{Location Check-in} + \text{Mutual Matching}$$

Người dùng có thể khám phá khoảnh khắc của người khác tại cùng địa điểm đã được xác nhận mà không cần biết trước danh tính hoặc tài khoản mạng xã hội của họ. Địa điểm chung có thể trở thành một điểm khởi đầu cho cuộc trò chuyện.

#### Potential Risk
Việc hiển thị địa điểm check-in vẫn có thể làm phát sinh rủi ro suy đoán vị trí, ngay cả khi không công khai tọa độ chính xác. Ngoài ra, một check-in còn hiệu lực không đồng nghĩa người đăng vẫn đang có mặt tại đó. Flip cần truyền đạt đúng ý nghĩa của thông tin vị trí, thay vì ngụ ý hai người chắc chắn đang ở gần nhau tại thời điểm khám phá.

---

## 2.6.5. Strategic Insights & Product Implications

Các kết quả so sánh được tổng hợp thành những bài học có khả năng ảnh hưởng đến quyết định thiết kế và phạm vi sản phẩm Flip.

| Lesson Learned | Product Implication |
| :--- | :--- |
| **Quy trình Discovery → Like/Pass → Match → Chat đã được nhiều ứng dụng sử dụng** | Giữ luồng tương tác đơn giản, không coi cơ chế Swipe hoặc Match là điểm khác biệt duy nhất |
| **Chủ đề chung và sự quan tâm hai chiều có thể hỗ trợ việc bắt đầu trò chuyện** | Sử dụng ảnh check-in và Micro-caption làm nội dung khám phá, kết hợp Mutual Matching |
| **Bối cảnh địa điểm đã được sử dụng trong sản phẩm như Happn** | Tập trung nghiên cứu giá trị bổ sung của check-in chủ động tại một venue cụ thể |
| **Chia sẻ ảnh và lưu giữ lịch sử có thể tạo giá trị cá nhân** | Tiếp tục kiểm chứng A1 – Single-player Value của Check-in History |
| **Giới hạn khám phá theo địa điểm có thể làm giảm nội dung khả dụng** | Ưu tiên kiểm chứng A2 – Critical Mass trước khi mở rộng triển khai |
| **Hồ sơ và quan hệ chung có thể cung cấp tín hiệu tin cậy** | Cân bằng giữa ẩn danh, thông tin cần thiết và các cơ chế bảo vệ người dùng |
| **Các phương án không cần ứng dụng rất dễ tiếp cận** | Giảm thao tác và xác định lý do thực tế khiến người dùng muốn chủ động mở Flip |

### Proposed Differentiation
Từ kết quả nghiên cứu, nhóm xác định định hướng khác biệt của Flip qua ba thành phần:

1. **Location Context:** Người dùng được xác nhận có mặt tại địa điểm khi thực hiện check-in, từ đó tham gia khám phá những phiên check-in hợp lệ khác tại cùng địa điểm.
2. **Anonymous Moment-first Discovery:** Ảnh khoảnh khắc và Micro-caption là nội dung khám phá chính, thay vì ưu tiên hồ sơ cá nhân đầy đủ ngay từ đầu.
3. **Mutual Matching:** Chỉ khi hai người cùng thể hiện sự quan tâm, hệ thống mới mở khả năng trò chuyện trực tiếp.

Sự kết hợp này tạo nên định hướng:
$$\text{Same Place} + \text{Time-limited Check-in} + \text{Anonymous Moment} + \text{Mutual Match}$$

Flip không hướng tới việc thay thế toàn bộ các ứng dụng Dating hoặc Social Discovery hiện có. Sản phẩm tập trung vào tình huống cụ thể: hỗ trợ những người đã check-in tại cùng một địa điểm bắt đầu kết nối trực tuyến mà không cần tiếp cận trực tiếp ngay từ đầu.

*Tuy nhiên, đây mới là định hướng khác biệt được đề xuất, không phải lợi thế cạnh tranh đã được xác nhận. Nhóm vẫn cần kiểm chứng liệu người dùng có đủ động lực check-in, Card Deck có duy trì được nội dung và trải nghiệm Moment-first có tạo được sự quan tâm thực tế hay không.*

---

## 2.6.6. Research Limitations & Conclusion

### Research Limitations
Quá trình phân tích các giải pháp hiện có có những hạn chế sau:
- **Feature-based Analysis:** So sánh cơ chế và chức năng không tương đương với việc đo lường trực tiếp chất lượng trải nghiệm hoặc mức độ hài lòng.
- **Limited First-hand Evidence:** Nhóm chưa có kết quả thử nghiệm trực tiếp có hệ thống với cả năm ứng dụng được so sánh.
- **Survey Limitations:** Dữ liệu về phương án kết nối từng sử dụng được thu thập từ 16 sinh viên cùng lớp môn học, chưa đại diện cho toàn bộ người dùng mục tiêu.
- **Changing Product Features:** Đặc điểm sản phẩm có thể thay đổi theo phiên bản, thị trường và thời điểm nghiên cứu.
- **Unvalidated Opportunities:** Những khoảng trống được xác định là cơ hội tiềm năng trong bối cảnh sử dụng của Flip, chưa phải nhu cầu thị trường đã được xác nhận.

### Research Conclusion
Nghiên cứu cho thấy các giải pháp hiện tại đã đáp ứng nhiều nhu cầu quan trọng: khám phá người mới, xác định sự quan tâm hai chiều, mở đầu cuộc trò chuyện, chia sẻ khoảnh khắc và tìm hiểu người khác thông qua hồ sơ hoặc các mối quan hệ có sẵn.

Vì vậy, cơ hội của Flip không nằm ở việc tạo ra từng tính năng hoàn toàn mới, mà ở cách kết hợp Location Check-in, Anonymous Moment-first Discovery và Mutual Matching trong một trải nghiệm tập trung vào địa điểm.

Tuy nhiên, sự khác biệt về cơ chế chưa đủ để chứng minh sự phù hợp của sản phẩm. Kết quả nghiên cứu chủ yếu cung cấp định hướng thiết kế và xác định các rủi ro cần kiểm chứng, đặc biệt là **A2 – Critical Mass** và **A3 – Moment-first Interaction**.

### Reference Sources
Các nguồn đối chiếu đặc điểm ứng dụng:
- Tinder – Discovery Settings
- Bumble – Opening Moves
- Happn – Location and Crossed Paths
- Litmatch – App Store
- Locket Widget – App Store
- User Research và Market Research của nhóm.