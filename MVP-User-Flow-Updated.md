# MVP Scopes and User Flow (Updated)

## 1. Phạm vi MVP

Phạm vi MVP **giữ nguyên** như trong [MVP Scope BTL 1](https://github.com/L02-Traidepbk-MobileDev/flip/wiki/MVP-Scope). Bản cập nhật chỉ làm rõ bối cảnh sử dụng và cách hệ thống phản hồi trong các luồng đã có.

## 2. Các điểm làm rõ trong User Flow

Luồng hoạt động chính **vẫn theo [User Flows BTL 1](https://github.com/L02-Traidepbk-MobileDev/flip/wiki/User-Flows)**: Check-in, đăng Moment, Khám phá, Like, Mutual Match và Chat. Các điểm sau mô tả cụ thể hơn tương tác giữa người dùng và hệ thống:

- **Thời điểm xác minh vị trí:** Hệ thống lấy GPS khi người dùng chọn **Check-in ngay** hoặc **Đăng thêm Moment**, không tự lấy khi mở lại ứng dụng hay chuyển tab. Trước khi đăng, hệ thống chỉ xác minh lại nếu kết quả đã quá **5 phút** hoặc không đủ độ chính xác.
- **Quan hệ Check-in và Moment:** Một Check-in có thể chứa nhiều Moment tại cùng địa điểm. Check-in được tạo khi Moment đầu tiên đăng thành công; mỗi Moment có thời hạn hiển thị **2 giờ** tính riêng từ lúc đăng thành công. Khi chuyển địa điểm, Check-in mới chỉ thay thế Check-in hiện tại sau khi Moment đầu tiên tại địa điểm mới đăng thành công.
- **Phản hồi khi đăng Moment:** Trạng thái đang đăng và đăng thất bại được thể hiện trên màn Xem lại. Khi lỗi, **Thử lại** khởi động lại quá trình đăng; **Xóa** đưa người dùng về Camera. Đăng thành công dẫn về màn Check-in.
- **Tương tác trong Khám phá:** Người dùng xem Moment của người khác; Moment của bản thân được quản lý tại Hồ sơ. Like cập nhật trạng thái nút nhưng không tự chuyển thẻ. Giao diện phân biệt trường hợp chưa có Moment của người khác với trường hợp đã xem hết thẻ.
- **Mutual Match và thông báo:** Match được tạo khi hai người Like nhau, đồng thời mở khóa Chat. Người đang dùng ứng dụng thấy hộp thoại Match; người quay lại mở Match từ thông báo trong ứng dụng. Thông báo Like dẫn đến Moment còn hiệu lực của người gửi Like; nếu không còn Moment nào còn hiệu lực thông báo nội dung không khả dụng.
