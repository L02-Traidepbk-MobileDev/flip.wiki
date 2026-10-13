# Evidence Plan – Flip
## Kế hoạch thu thập bằng chứng cho việc lựa chọn nền tảng di động

### 1. Giả định cần kiểm chứng (Assumption)

**Giả định A1:** Đối với nhóm người dùng mục tiêu của Flip, nhu cầu khám phá cơ hội kết nối với những người có thể đang cùng xuất hiện tại một địa điểm phát sinh trong bối cảnh thực tế, khi người dùng đang ở quán cà phê, thư viện hoặc khuôn viên trường đại học. Ứng dụng di động có thể hỗ trợ nhu cầu này thuận tiện hơn website nhờ khả năng truy cập vị trí thiết bị, thực hiện check-in và tương tác nhanh ngay tại địa điểm. Đồng thời, người dùng sẵn sàng cung cấp quyền truy cập vị trí khi cần thiết nếu hệ thống giải thích rõ mục đích và giới hạn việc chia sẻ thông tin.

Giả định này cần được kiểm chứng trên ba khía cạnh: nhu cầu kết nối ngoài đời thực có thực sự tồn tại hay không, người dùng có chấp nhận quy trình check-in dựa trên vị trí hay không, và trải nghiệm di động có cải thiện đáng kể việc thực hiện các tác vụ cốt lõi so với website hay không.

### 2. Tại sao giả định này quan trọng? (Why It Matters)

Giả định trên có ảnh hưởng trực tiếp đến định hướng phát triển sản phẩm và quyết định lựa chọn nền tảng của Flip.

Thứ nhất, nếu người dùng không thực sự có nhu cầu khám phá những người có chung địa điểm trong cùng khoảng thời gian, giá trị cốt lõi của Flip sẽ không đủ rõ ràng, bất kể ứng dụng được xây dựng bằng công nghệ nào.

Thứ hai, nếu người dùng không sẵn sàng cấp quyền truy cập vị trí hoặc thực hiện check-in, quy trình cốt lõi của sản phẩm sẽ bị gián đoạn. Việc mở card deck sau khi xác minh vị trí sẽ không đạt được mục tiêu nếu rào cản về quyền riêng tư lớn hơn lợi ích mà người dùng nhận được.

Thứ ba, nếu website có thể cung cấp trải nghiệm tương đương với ít trở ngại hơn, việc đầu tư vào ứng dụng di động ngay từ đầu có thể làm tăng chi phí phát triển và kiểm thử mà không đem lại giá trị tương xứng.

Vì vậy, nhóm cần thu thập bằng chứng trước khi kết luận rằng nền tảng di động là lựa chọn phù hợp nhất cho Flip.

### 3. Bằng chứng hiện có (Existing Evidence)

Ở thời điểm lập kế hoạch, nhóm đã có những cơ sở ban đầu sau:

- **Cơ sở từ ý tưởng sản phẩm:** Flip được thiết kế để kết nối những người có thể đang cùng xuất hiện tại một địa điểm, thay vì chỉ tìm kiếm hồ sơ trực tuyến.
- **Cơ sở về khả năng công nghệ:** Điện thoại thông minh có thể cung cấp dịch vụ định vị, giao diện cảm ứng và thông báo hệ thống. Đây là những khả năng có thể hỗ trợ quy trình check-in, khám phá hồ sơ và tiếp tục trò chuyện.
- **Cơ sở từ thiết kế luồng người dùng:** Quy trình từ mở ứng dụng, check-in, khám phá card deck đến Like, Match và Chat đã được xác định sơ bộ.
- **Cơ sở về quyền riêng tư:** Thiết kế hiện tại dự kiến không hiển thị GPS chính xác và yêu cầu check-in trước khi khám phá hồ sơ. Đây là các biện pháp thiết kế dự kiến, chưa phải bằng chứng rằng người dùng sẽ cảm thấy an toàn.

Tuy nhiên, những nội dung trên mới là lập luận thiết kế và cơ sở kỹ thuật. Nhóm chưa có dữ liệu thực nghiệm để chứng minh nhu cầu thực tế, mức độ chấp nhận check-in, hoặc ưu thế của ứng dụng di động so với website.

Do đó, không nên xem những bằng chứng này là sự xác nhận cho giả định A1.

### 4. Những vấn đề còn chưa chắc chắn (Uncertainties)

Nhóm cần làm rõ các vấn đề sau trước khi quyết định hướng triển khai:

1. Người dùng mục tiêu có thường gặp khó khăn khi bắt chuyện hoặc muốn mở rộng mối quan hệ với người lạ tại địa điểm công cộng hay không?
2. Tình huống này có đủ phổ biến và quan trọng để người dùng chủ động mở một ứng dụng chuyên biệt không?
3. Người dùng có sẵn sàng check-in để khám phá hồ sơ không? Họ cần biết những gì về vị trí được thu thập, thời gian lưu trữ và những người có thể xem hồ sơ?
4. Việc không cho phép khám phá trước khi check-in được người dùng nhìn nhận là một biện pháp bảo vệ quyền riêng tư hay một rào cản sử dụng?
5. Ứng dụng di động có giúp người dùng hoàn thành quy trình check-in và khám phá hồ sơ dễ dàng hơn website responsive không?
6. Những trở ngại nào có thể khiến người dùng dừng lại, chẳng hạn như quyền định vị, độ chính xác của GPS, kết nối mạng hoặc lo ngại về việc bị người khác nhận diện?

Những câu hỏi này cần được giải quyết trước khi nhóm mở rộng sang các tính năng như gợi ý bằng AI, cộng đồng theo địa điểm hoặc kết nối theo sự kiện.

### 5. Câu hỏi nghiên cứu (Research Questions)

Nhóm xác định các câu hỏi nghiên cứu chính như sau:

**RQ1 – Nhu cầu người dùng:** Trong những tình huống nào người dùng muốn làm quen hoặc mở rộng quan hệ với người mới tại địa điểm thực tế? Họ đang sử dụng giải pháp nào và gặp trở ngại gì?

**RQ2 – Mức độ chấp nhận check-in:** Người dùng có sẵn sàng chủ động xác nhận sự hiện diện tại một địa điểm trước khi khám phá các hồ sơ ẩn danh không? Những điều kiện nào khiến họ cảm thấy đủ an tâm để sử dụng chức năng này?

**RQ3 – Sự phù hợp của nền tảng:** Khi thực hiện cùng một tác vụ trên prototype di động và website responsive, người dùng có thể hoàn thành tác vụ nhanh hơn, ít lỗi hơn hoặc cảm thấy quy trình tự nhiên hơn trên nền tảng nào?

**RQ4 – Rào cản sử dụng:** Những vấn đề nào có thể làm người dùng từ bỏ quy trình check-in và khám phá hồ sơ? Các rào cản này đến từ giao diện, công nghệ định vị, quyền riêng tư hay bản thân nhu cầu sản phẩm?

RQ1 và RQ2 xác minh liệu giá trị cốt lõi của Flip có phù hợp với người dùng hay không. RQ3 đánh giá trực tiếp lập luận lựa chọn nền tảng di động. RQ4 giúp nhóm xác định những thay đổi cần thực hiện trước khi phát triển MVP.

### 6. Phương pháp nghiên cứu được lựa chọn (Research Methods)

Nhóm sử dụng phương pháp nghiên cứu kết hợp gồm phỏng vấn bán cấu trúc và thử nghiệm khả dụng trên prototype. Hai phương pháp bổ sung cho nhau: phỏng vấn giúp tìm hiểu trải nghiệm và động cơ của người dùng, trong khi thử nghiệm cho phép quan sát cách họ thực hiện các tác vụ cụ thể.

#### 6.1. Phỏng vấn bán cấu trúc (Semi-structured Interviews)

**Mục tiêu:** Tìm hiểu nhu cầu kết nối ngoài đời thực, hành vi hiện tại, mức độ chấp nhận check-in và các mối lo ngại về quyền riêng tư.

**Cách thực hiện:** Phỏng vấn trực tiếp hoặc trực tuyến từng người trong khoảng 20–30 phút. Nhóm ưu tiên hỏi về trải nghiệm đã xảy ra thay vì chỉ hỏi người tham gia có thích ý tưởng Flip hay không.

Các câu hỏi dự kiến:

- Hãy kể về lần gần nhất bạn muốn bắt chuyện hoặc làm quen với một người mới khi ở quán cà phê, thư viện hoặc trường học.
- Trong tình huống đó, điều gì khiến bạn chủ động bắt chuyện hoặc quyết định không bắt chuyện?
- Bạn thường làm gì khi muốn mở rộng mối quan hệ với người mới ngoài đời thực?
- Bạn sẽ cảm thấy thế nào nếu một ứng dụng yêu cầu check-in tại địa điểm trước khi cho phép khám phá hồ sơ ẩn danh?
- Bạn cần biết những thông tin gì về quyền riêng tư trước khi cho phép ứng dụng sử dụng vị trí?
- Trong tình huống đang có mặt tại một địa điểm, điều gì sẽ khiến bạn mở một ứng dụng để khám phá và kết nối với người mới thay vì tiếp tục sử dụng các cách hiện tại?

Nhóm cần đặt câu hỏi trung lập, khuyến khích người tham gia đưa ra ví dụ cụ thể và tránh diễn đạt theo hướng khiến họ cảm thấy phải đồng ý với ý tưởng.

**Lý do lựa chọn:** Phỏng vấn phù hợp để khám phá những động cơ, rào cản và lo ngại mà nhóm chưa thể xác định đầy đủ trước khi phát triển. Khảo sát định lượng đơn thuần khó cung cấp đủ chiều sâu cho các vấn đề này.

#### 6.2. Thử nghiệm khả dụng trên prototype (Comparative Usability Testing)

**Mục tiêu:** Kiểm tra liệu ứng dụng di động có thực sự giúp người dùng thực hiện quy trình cốt lõi của Flip thuận tiện hơn website hay không.

**Cách thực hiện:** Nhóm xây dựng hai prototype có nội dung và chức năng tương đương:

- Prototype A: Giao diện ứng dụng di động.
- Prototype B: Website responsive sử dụng trên điện thoại.

Người tham gia thực hiện cùng một tình huống giả định trên cả hai phiên bản. Thứ tự thử nghiệm được thay đổi giữa những người tham gia để giảm ảnh hưởng của việc đã quen với tác vụ.

**Tác vụ cần thực hiện:**

1. Tìm một địa điểm hỗ trợ Flip.
2. Kiểm tra điều kiện check-in và xác nhận sự hiện diện bằng dữ liệu vị trí mô phỏng.
3.