# 📱 Tổng quan Dự án: Flip

## 1. Giới thiệu Dự án
**Flip** là ứng dụng di động kết nối xã hội ẩn danh dựa trên vị trí, giúp mọi người kết nối với những người đang thực sự có mặt tại cùng một địa điểm và thời điểm. 

Thay vì khám phá những người xung quanh trong một bán kính địa lý rộng, Flip chỉ cho phép người dùng khám phá người khác sau khi họ đã xác thực sự hiện diện của mình tại cùng một địa điểm thông qua tính năng check-in dựa trên vị trí.

> **Concept cốt lõi: No check-in → No discovery**

Mục tiêu của Flip là giảm bớt rào cản tâm lý khi tiếp cận người lạ ngoài đời thực, đồng thời duy trì quyền riêng tư và tạo ra một cách tự nhiên hơn để bắt đầu một mối quan hệ.

## 2. Vấn đề (Problem)
Mọi người có thể muốn tạo những mối quan hệ mới ngoài đời thực nhưng lại ngần ngại tiếp cận trực tiếp với người lạ vì:
* Nỗi sợ bị từ chối.
* Thiếu một lý do tự nhiên để bắt đầu cuộc trò chuyện.
* Áp lực tâm lý liên quan đến việc chủ động làm quen (cold approach).
* Không chắc chắn liệu đối phương có sẵn sàng gặp gỡ người mới hay không.

Hậu quả là, mọi người thường chọn cách im lặng và bỏ lỡ cơ hội kết nối với một người mà họ thấy thú vị, ngay cả khi cả hai đang chia sẻ chung một không gian vật lý. 

Các ứng dụng hẹn hò hoặc mạng xã hội truyền thống có thể giúp người dùng khám phá những người khác, nhưng chúng thường tập trung vào việc lướt hồ sơ trong một khu vực địa lý tương đối rộng. Điều này không đảm bảo rằng đối phương hiện đang có mặt tại cùng một địa điểm.

Flip tập trung giải quyết cụ thể vào bối cảnh **"cùng lúc, cùng nơi"** này.

## 3. Người dùng Mục tiêu (Target Users)
**Flip chủ yếu hướng tới:**
* Sinh viên đại học
* Người trẻ
* Người đi làm trẻ tuổi

**Người dùng mục tiêu là những người:**
* Muốn mở rộng mạng lưới xã hội.
* Có hứng thú với việc kết bạn, networking hoặc hẹn hò.
* Tương đối cởi mở trong việc gặp gỡ người mới.
* Có thể cảm thấy e ngại khi trực tiếp tiến tới làm quen người lạ.

## 4. Bối cảnh (Context)
Vấn đề chủ yếu xảy ra khi người dùng đang dành thời gian hoặc lưu trú tạm thời tại các không gian công cộng cố định, nơi các tương tác xã hội có thể diễn ra một cách tự nhiên. Ví dụ bao gồm:
* Quán cà phê
* Thư viện
* Khuôn viên trường đại học
* Sự kiện, hội thảo (Workshop/Seminar)

Trong những tình huống này, một người dùng có thể chú ý đến một ai đó thú vị nhưng lại ngại trực tiếp bắt chuyện. Flip cung cấp một "lớp tương tác kỹ thuật số" cho phép người dùng khám phá những kết nối tiềm năng mà không đòi hỏi phải tiếp cận mặt đối mặt ngay lập tức.

## 5. Các giải pháp thay thế hiện tại (Current Alternatives)
Hiện tại, người dùng thường xử lý tình huống này theo một số cách:

* **Tiếp cận trực tiếp:** Người dùng có thể tiến tới thẳng và bắt chuyện với người lạ. Tuy nhiên, cách này đòi hỏi sự tự tin và đi kèm với rủi ro bị từ chối.
* **Không làm gì cả:** Người dùng có thể quyết định không tiếp cận và đành bỏ lỡ cơ hội.
* **Các ứng dụng hẹn hò/xã hội truyền thống:** Người dùng có thể dùng các ứng dụng như Tinder hoặc Bumble để tìm người quanh đây. Tuy nhiên, các ứng dụng này nhìn chung không đảm bảo rằng hai người đang thực sự ở cùng một địa điểm cụ thể.

*Flip tập trung vào bối cảnh vật lý của việc ở cùng một nơi, vào cùng một thời điểm.*

## 6. Tại sao phải là Ứng dụng Di động? (Why Mobile?)
Flip được thiết kế dưới dạng ứng dụng di động vì trải nghiệm cốt lõi của nó phụ thuộc vào vị trí vật lý và bối cảnh thời gian thực của người dùng.

* **Dịch vụ Định vị (Location Services):** GPS / Dịch vụ định vị là bắt buộc để xác minh người dùng thực sự có mặt trong khu vực cho phép trước khi cấp quyền check-in. Điều này hỗ trợ quy tắc cốt lõi: *Không check-in → Không khám phá*.
* **Tương tác khi đang di chuyển (On-the-go):** Người dùng luôn mang theo điện thoại thông minh khi ở quán cà phê, thư viện, trường học hoặc sự kiện. Do đó, họ có thể tương tác với Flip ngay tại hiện trường nơi cơ hội xã hội diễn ra.
* **Thông báo đẩy (Push Notifications):** Thông báo đẩy sẽ báo cho người dùng khi họ nhận được một lượt Thích (Like), có một lượt Ghép đôi (Mutual Match), hoặc có tin nhắn mới. Điều này cho phép sự tương tác tiếp diễn ngay cả khi người dùng kia đã tạm thời thoát ứng dụng.

## 7. Trải nghiệm Cốt lõi (Core Concept)
Flip kết nối những người đang chia sẻ cùng một không gian vật lý thông qua các bức ảnh check-in ẩn danh và tạm thời. Thay vì ngay lập tức hiển thị hồ sơ cá nhân, Flip cho phép người dùng chụp một bức ảnh đại diện cho khoảnh khắc hiện tại của họ tại địa điểm đó. Những người dùng khác tại cùng địa điểm có thể Lật (Flip) xem các bức ảnh ẩn danh này và khám phá người khác dựa trên sự đồng điệu về khoảnh khắc hoặc "vibe".

**Trải nghiệm xuyên suốt (end-to-end) bao gồm:**
`Xác thực vị trí` → `Check-in bằng ảnh ẩn danh` → `Lật thẻ (Flip)` → `Thích (Like)` → `Ghép đôi (Mutual Match)` → `Nhắn tin (Chat)`

* Một bức ảnh check-in chỉ mang tính tạm thời và chỉ tồn tại trong một khoảng thời gian giới hạn.
* Danh tính của người dùng được giữ ẩn danh hoàn toàn trong giai đoạn khám phá. 
* Kết nối chỉ được tiết lộ khi cả hai người dùng cùng Like nội dung của nhau và một Mutual Match được tạo ra.

## 8. Nguyên tắc Quyền riêng tư & An toàn (Privacy & Safety Principles)
Quyền riêng tư là một phần cốt lõi trong thiết kế của Flip. Ứng dụng hướng tới việc giảm thiểu sự phơi bày không cần thiết về vị trí và danh tính người dùng thông qua một số cơ chế:
* Người dùng bắt buộc phải check-in trước khi có thể khám phá người khác.
* Tọa độ GPS chính xác không bao giờ bị lộ cho người dùng khác.
* Thông tin người dùng ban đầu được giữ ẩn danh.
* Thông tin check-in chỉ mang tính tạm thời.
* Tính năng Chat chỉ mở ra sau khi có Mutual Match.
* Việc theo dõi vị trí ngầm hoàn toàn nằm ngoài phạm vi của MVP.

Những cơ chế này nhằm mục đích giảm thiểu việc lộ vị trí không cần thiết và tránh tạo ra một trải nghiệm theo dõi theo thời gian thực (real-time tracking).

## 9. Phạm vi MVP Học kỳ (Semester MVP)
**✅ IN-SCOPE:**
* Xác thực tài khoản (Auth)
* Nhận diện vị trí và xác thực Geofence
* Check-in dựa trên vị trí
* Khám phá ẩn danh / Trải nghiệm lướt thẻ
* Thích / Bỏ qua (Like/Pass)
* Ghép đôi (Mutual Match)
* Nhắn tin 1-1
* Tính năng Chặn / Báo cáo (Block/Report) cơ bản

**❌ OUT-OF-SCOPE:**
* Theo dõi vị trí ngầm (Background location tracking)
* Bản đồ theo dõi người dùng thời gian thực
* Thuật toán đề xuất AI phức tạp
* Bảng tin cộng đồng (Social feed)
* Chat nhóm (Group chat)

*Mục đích của việc giới hạn phạm vi này là để đảm bảo nhóm có thể hoàn thành và kiểm chứng concept cốt lõi trong khuôn khổ một học kỳ.*

## 10. Mục tiêu Dự án (Project Goal)
Mục tiêu chính của dự án Flip là xây dựng một nguyên mẫu hoạt động thực tế để chứng minh concept: 

**Xác thực vị trí thực tế → Khám phá ẩn danh → Ghép đôi → Giao tiếp**

Thay vì cố gắng xây dựng một mạng xã hội hoàn chỉnh, dự án chỉ tập trung vào việc kiểm chứng và triển khai thành công trải nghiệm cốt lõi này.