# MVP Features

> MVP của **Flip – Anonymous Location-based Social Matching** tập trung vào một mục tiêu cốt lõi:
>
> **Giúp những người đang ở cùng một địa điểm có thể khám phá và kết nối với nhau một cách tự nhiên, ít áp lực và vẫn bảo vệ quyền riêng tư.**
>
> Thay vì hiển thị hồ sơ cá nhân ngay từ đầu như các ứng dụng dating truyền thống, Flip cho phép người dùng **check-in tại một địa điểm, đăng khoảnh khắc ẩn danh và khám phá những người đang hoặc vừa có mặt tại cùng nơi**.
>
> MVP hướng tới việc kiểm chứng core flow:
>
> **Location Verification → Check-in → Anonymous Discovery → Mutual Matching → Chat**

---

## 1. Vấn đề cốt lõi cần giải quyết

Người dùng có thể muốn làm quen với một người đang ở cùng không gian nhưng:

- Ngại trực tiếp bắt chuyện.
- Sợ bị từ chối.
- Không biết người kia có muốn tương tác hay không.
- Không muốn tiết lộ danh tính hoặc vị trí chính xác ngay từ đầu.
- Các dating app hiện tại thường tìm người trong phạm vi quá rộng, thiếu cảm giác **“người đang ở ngay đây”**.

MVP của Flip tập trung vào:

- Xác nhận người dùng thực sự đang ở địa điểm.
- Cho phép đăng và xem các khoảnh khắc ẩn danh.
- Cho phép thể hiện sự quan tâm thông qua **Like / Pass**.
- Chỉ tạo kết nối khi hai bên cùng quan tâm.
- Cho phép trò chuyện sau khi hai người **Match**.

---

## 2. Các tính năng cốt lõi của MVP

| Tính năng | Mô tả | Vì sao cần có trong MVP |
| --- | --- | --- |
| **Authentication – Xác thực người dùng** | Cho phép người dùng đăng ký, đăng nhập và duy trì phiên sử dụng. | Cần thiết để quản lý check-in, lượt thích, match, chat và dữ liệu của từng người dùng. |
| **Location Verification & Geofence – Xác thực vị trí** | Sử dụng GPS để kiểm tra người dùng có thực sự nằm trong khu vực cho phép của một địa điểm hay không. | Là chức năng cốt lõi giúp Flip khác với các ứng dụng tìm kiếm người dùng trong bán kính rộng. |
| **Check-in & Moment Posting – Check-in và đăng khoảnh khắc** | Sau khi vị trí được xác nhận, người dùng có thể check-in và đăng một hình ảnh hoặc khoảnh khắc tại địa điểm đó. | Tạo nội dung để những người khác tại cùng địa điểm có thể khám phá và tương tác. |
| **Anonymous Flip Deck – Khám phá khoảnh khắc ẩn danh** | Hiển thị các khoảnh khắc của những người đang hoặc vừa check-in tại cùng địa điểm nhưng chưa tiết lộ danh tính. | Đây là cơ chế khám phá chính của Flip, dựa trên khoảnh khắc thay vì hồ sơ cá nhân. |
| **Like / Pass & Mutual Matching – Like, Pass và ghép đôi** | Người dùng có thể Like hoặc Pass một khoảnh khắc. Khi hai người cùng Like nhau, hệ thống tạo Match. | Đảm bảo hai bên đều có sự quan tâm trước khi cho phép giao tiếp trực tiếp. |
| **1-to-1 Chat – Trò chuyện 1-1** | Cho phép hai người đã Match nhắn tin trực tiếp với nhau. | Hoàn thiện quá trình từ khám phá ẩn danh đến kết nối và giao tiếp thực tế. |

---

## 3. Ưu tiên tính năng bằng Impact–Effort Matrix

Impact–Effort Matrix được sử dụng để xác định tính năng nào nên được ưu tiên trong MVP dựa trên hai tiêu chí:

- Impact: Mức độ đóng góp của tính năng vào giá trị cốt lõi của Flip.
- Effort: Công sức, thời gian và độ phức tạp cần thiết để triển khai.

### Impact–Effort Matrix

![Impact–Effort Matrix của Flip](https://github.com/user-attachments/assets/a767c5df-a1f3-4cd2-82da-0d6cfeb4eb79)

### Quick Wins – Authentication + Like / Pass

Các tính năng này có mức độ triển khai tương đối thấp nhưng cần thiết cho trải nghiệm cơ bản của ứng dụng. 

**Ưu tiên triển khai sớm.**

### Strategic Core – Location Verification + Anonymous Flip Deck

Đây là hai tính năng tạo nên sự khác biệt lớn nhất của Flip.

Nếu không có Location Verification và Anonymous Flip Deck, Flip sẽ mất đi ý tưởng Same place + Same time + Anonymous discovery và trở nên gần giống các ứng dụng social/dating thông thường.

Đây là cốt lõi của MVP, có Impact rất cao nhưng cũng yêu cầu Effort cao hơn.

### Must Have – Check-in + Mutual Matching + Chat

Đây là các tính năng cần thiết để hoàn thiện core flow của Flip.

- Check-in xác nhận sự hiện diện của người dùng tại địa điểm.
- Mutual Matching xác nhận sự quan tâm từ cả hai phía.
- Chat cho phép hai người bắt đầu kết nối trực tiếp sau khi Match.

**Bắt buộc phải có trong phiên bản MVP.**

### Growth Feature – Push Notification

Push Notification giúp thông báo cho người dùng khi có:

- Like mới.
- Match mới.
- Tin nhắn mới.

Tính năng này giúp cải thiện khả năng người dùng quay lại ứng dụng nhưng không quyết định giá trị cốt lõi của MVP.

**Triển khai nếu nguồn lực và thời gian cho phép.**

---

## 4. Thứ tự triển khai đề xuất

Thứ tự phát triển các tính năng được đề xuất như sau:

1. **Authentication**
2. **Location Verification & Geofence**
3. **Check-in & Moment Posting**
4. **Anonymous Flip Deck**
5. **Like / Pass**
6. **Mutual Matching**
7. **1-to-1 Chat**
8. **Push Notification** *(nếu còn thời gian)*

Thứ tự này giúp nhóm xây dựng ứng dụng theo đúng dependency của core flow thay vì phát triển các module rời rạc.

Luồng phát triển chính: **Authentication → Location → Check-in → Discovery → Interaction → Match → Chat**

---

## 5. Những tính năng không đưa vào MVP

Các tính năng sau chưa được đưa vào phiên bản MVP vì không cần thiết để kiểm chứng giá trị cốt lõi ban đầu hoặc yêu cầu Effort tương đối cao:

- Background GPS Tracking
- Real-time User Map
- Social Feed
- Follower / Following
- Group Chat
- Voice Call
- Video Call
- Venue Booking
- Navigation
- Complex AI Recommendation
- Advanced Profile Customization

Việc giới hạn phạm vi giúp nhóm tập trung nguồn lực vào những chức năng quan trọng nhất.

Mục tiêu của Flip trong giai đoạn MVP không phải xây dựng một mạng xã hội hoàn chỉnh mà là kiểm chứng: **Location Verification → Anonymous Discovery → Mutual Matching**

---

## 6. Tóm tắt chiến lược MVP

Phiên bản MVP đầu tiên của Flip sẽ thực hiện một luồng trải nghiệm hoàn chỉnh: **Đăng nhập → Xác thực vị trí → Check-in → Đăng khoảnh khắc → Xem khoảnh khắc ẩn danh → Like / Pass → Match → Chat**

Mục tiêu của MVP là:

- Kiểm chứng liệu người dùng có hứng thú khám phá những người đang ở cùng địa điểm hay không.
- Kiểm chứng mô hình **Photo-first & Anonymous**.
- Kiểm chứng giá trị của mô hình **Same place + Same time**.
- Đo lường mức chuyển đổi từ **Check-in → Like → Match → Chat**.
- Thu thập phản hồi của người dùng để xác định các tính năng cần phát triển trong những phiên bản tiếp theo.

---

## MVP Core Flow

```text
Đăng nhập
    ↓
Xác thực vị trí
    ↓
Check-in
    ↓
Đăng khoảnh khắc
    ↓
Anonymous Flip Deck
    ↓
Like / Pass
    ↓
Mutual Like
    ↓
Match
    ↓
1-to-1 Chat