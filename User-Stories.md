### US-01 - Check-in & Moment Posing

User story: **Là một** người đang ở tại một địa điểm, **tôi muốn** chụp lại khoảnh khắc, **để có thể** chia sẻ với những người xung quanh.


| Nhóm | Tiêu chí | Kết quả chấp nhận |
| --- | --- | --- |
| Chưa đăng | Đã chụp ảnh check-in nhưng chưa bấm Đăng | Chưa lấy vị trí. Ảnh chưa được chia sẻ và chưa được lưu |
| Lấy vị trí | Đã có ảnh và bấm Đăng | Lúc đó mới lấy vị trí hiện tại, rồi gắn ảnh với vị trí vừa lấy |
| Chia sẻ | Đăng thành công | Những người có khoảnh khắc gắn cùng vị trí đó xem được ảnh |
| Không lấy được vị trí | Bấm Đăng nhưng không lấy được vị trí hiện tại | Ảnh không được đăng. Không ai thấy, và ảnh không được lưu |
| Thiếu ảnh | Không có ảnh | Không lấy vị trí và không đăng được |
| Hủy | Người dừng trước khi đăng | Không lấy vị trí. Không ai thấy ảnh, và ảnh không được lưu |


### US-02 – Authentication

User story: **Là một** người dùng quay lại ứng dụng, **tôi muốn** truy cập tài khoản nhanh chóng, **để có thể** tiếp tục hoạt động trước đó.


| Nhóm         | Tiêu chí                                                       | Kết quả chấp nhận                                                 |
| ------------ | -------------------------------------------------------------- | ----------------------------------------------------------------- |
| Lần đầu      | Người chưa có tài khoản hoàn tất đăng ký                       | Vào được Flip bằng tài khoản vừa đăng ký                          |
| Mở lại       | Người đã đăng ký và đã dùng ứng dụng, đóng ứng dụng rồi mở lại | Vào thẳng tài khoản của mình, không phải đăng nhập lại            |
| Chưa đăng ký | Người chưa từng đăng ký mở ứng dụng                            | Không vào được hoạt động của tài khoản nào, và phải đăng ký trước |
| Tải lại      | Người đã xóa ứng dụng rồi cài lại, và muốn vào tài khoản cũ    | Phải đăng nhập lại mới vào được tài khoản đó                      |


### US-02 – Authentication

User story: **Là một** người đang chia sẻ khoảnh khắc, **tôi muốn** gắn một caption về mood của mình, **để có thể** chia sẽ với người khác.


| Nhóm             | Tiêu chí                         | Kết quả chấp nhận                           |
| ---------------- | -------------------------------- | ------------------------------------------- |
| Có caption       | Câu dài từ 1 đến 50 ký tự        | Câu nằm trên ảnh và người cùng chỗ đọc được |
| Không có caption | Người đăng ảnh mà không viết câu | Ảnh vẫn được đăng                           |
| Quá dài          | Câu dài hơn 50 ký tự             | Chặn người dùng nhập kí tự số 51            |


### US-04 – Anonymous Discovery

User story: **Là một** người đã chụp ảnh check-in xong, **tôi muốn** xem lần lượt khoảnh khắc của những người xung quanh, **để có thể** khám phá và chọn người mình muốn làm quen.


| Nhóm                  | Tiêu chí                                                   | Kết quả chấp nhận                                                  |
| --------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------ |
| Đúng nơi, còn hạn     | Có khoảnh khắc của người khác, cùng địa điểm, chưa hết hạn | Người xem thấy ảnh và câu mood nếu có                              |
| Của mình              | Khoảnh khắc do chính người xem đăng                        | Không nằm trong danh sách đang xem                                 |
| Hết hạn hoặc khác chỗ | Khoảnh khắc hết hạn, hoặc thuộc địa điểm khác              | Không xuất hiện                                                    |
| Chưa có ai            | Không còn khoảnh khắc nào thỏa điều kiện                   | Người xem thấy là chưa có ai để khám phá, không thấy thông báo lỗi |
| Chưa check-in         | Người xem chưa có check-in hợp lệ                          | Không mở được khoảnh khắc của người xung quanh                     |
| Check-in hết hiệu lực | Check-in của người xem đã hết hiệu lực                     | Không mở được khoảnh khắc của người xung quanh                     |


### US-05 – Location Privacy

User story: **Là một** người muốn đăng ảnh khoảnh khắc, **tôi muốn** người xem chỉ biết tôi đang ở cùng địa điểm, **để có thể** đăng mà không bị lộ chỗ đang ngồi quá chính xác, phòng khi có người muốn làm phiền hoặc tìm đến mình.


| Nhóm            | Tiêu chí                           | Kết quả chấp nhận                                                                    |
| --------------- | ---------------------------------- | ------------------------------------------------------------------------------------ |
| Sau khi đăng    | Người khác mở khoảnh khắc vừa đăng | Chỉ biết là đang cùng địa điểm                                                       |
| Vị trí chi tiết | Cùng màn hình đó                   | Không thấy tọa độ, số mét, bản đồ vị trí người đăng, hay đường đi tới chỗ người đăng |


### US-06 – Like Moment

User story: **Là một** người thấy một khoảnh khắc mình thích, **tôi muốn** bày tỏ là mình quan tâm rồi xem tiếp, **để có thể** khám phá nhiều khoảnh khắc hơn.


| Nhóm              | Tiêu chí                | Kết quả chấp nhận                                  |
| ----------------- | ----------------------- | -------------------------------------------------- |
| Quan tâm một phía | Người xem chọn Like     | Lượt Like được ghi nhận và cuộc trò chuyện chưa mở |
| Xem tiếp          | Sau khi Like            | Người xem sang được khoảnh khắc khác               |
| Chưa được đáp lại | Người kia chưa Like lại | Vẫn chưa có cuộc trò chuyện                        |


### US-07 – Pass Moment

User story: **Là một** người không quan tâm đến một khoảnh khắc, **tôi muốn** bỏ qua và xem người tiếp theo, **để có thể** chỉ giữ lại người mình muốn làm quen.


| Nhóm             | Tiêu chí                        | Kết quả chấp nhận                                                                                                      |
| ---------------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Bỏ qua           | Người xem chọn Pass             | sang khoảnh khắc tiếp theo, và khoảnh khắc đã Pass không hiển thị lại trong list card khám phá của bản thân người xem. |
| Không công khai  | Sau khi Pass                    | Người kia không nhận được tin “bạn đã bị từ chối”                                                                      |
| Không nói chuyện | Chỉ có Pass, không có Like chéo | Hai người không có cuộc trò chuyện từ lượt này                                                                         |


### US-08 – Mutual Matching

User story: **Là một** người đã bày tỏ quan tâm tới một khoảnh khắc, **tôi muốn** được kết nối với người đó khi họ cũng quan tâm tới khoảnh khắc của tôi, **để có thể** chắc cuộc trò chuyện bắt đầu từ cả hai phía.


| Nhóm        | Tiêu chí                                    | Kết quả chấp nhận                          |
| ----------- | ------------------------------------------- | ------------------------------------------ |
| Một phía    | Chỉ một người đã Like                       | Chưa có Match                              |
| Cả hai      | Mỗi người đã Like khoảnh khắc của người kia | Có Match                                   |
| Đáp lại sau | Người thứ hai Like sau người thứ nhất       | Match xuất hiện tại thời điểm Like thứ hai |


### US-09 – Private Chat

User story: **Là một** người vừa được kết nối vì cả hai cùng quan tâm, **tôi muốn** nhắn tin riêng với người đó, **để có thể** làm quen trước khi quyết định có gặp trực tiếp hay không.


| Nhóm       | Tiêu chí                     | Kết quả chấp nhận                                                    |
| ---------- | ---------------------------- | -------------------------------------------------------------------- |
| Đã Match   | Một người gửi một tin nhắn   | Người kia thấy đúng tin đó trong cuộc trò chuyện của hai người       |
| Danh tính  | Hai người vừa có Match       | Có thể thấy profile cá nhân                                          |
| Chưa Match | Hai người chưa Like lẫn nhau | Không gửi được tin nhắn, và không thấy tên hay ảnh đại diện của nhau |


### US-10 – Report Moment

User story: **Là một** người đang xem khoảnh khắc, **tôi muốn** report một ảnh spam hoặc phản cảm, **để có thể** giúp ảnh đó rời khỏi nơi mọi người cùng chỗ đang xem.


| Nhóm       | Tiêu chí                                                 | Kết quả chấp nhận                    |
| ---------- | -------------------------------------------------------- | ------------------------------------ |
| Một report | 1 người đang ở cùng địa điểm report                      | Ảnh vẫn còn để người khác xem        |
| Đủ ngưỡng  | 2 người khác nhau, cùng địa điểm, mỗi người report 1 lần | Ảnh biến khỏi nơi mọi người đang xem |
|            |                                                          |                                      |


### US-11 – Account Restriction

User story: **Là một** người đang khám phá tại một địa điểm, **tôi muốn** người nhiều lần bị gỡ ảnh phải rời khỏi không gian chung, **để có thể** không gặp lại nội dung xấu từ cùng một người.


| Nhóm    | Tiêu chí                               | Kết quả chấp nhận                                                                                           |
| ------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Một lần | 1 ảnh của tài khoản bị ẩn vì đủ report | Tài khoản còn dùng được, và được tính 1 lần vi phạm                                                         |
| Hai lần | Tài khoản đã có 2 ảnh bị ẩn            | Tài khoản còn check-in và còn được xem                                                                      |
| Ba lần  | Tài khoản đủ 3 ảnh bị ẩn               | Tài khoản không còn check-in và không còn khoảnh khắc để người khác xem, cho đến hết pilot, không tự mở lại |


### US-12 – Push Notification (Out of MVP)

User story: **Là một** người đã rời ứng dụng sau khi chụp ảnh check-in, **tôi muốn** được báo khi có người quan tâm tới mình, khi cả hai cùng muốn nói chuyện, hoặc khi có tin nhắn mới, **để có thể** phản hồi kịp lúc mình không đang mở ứng dụng.


| Nhóm                  | Tiêu chí                                                        | Kết quả chấp nhận                                           |
| --------------------- | --------------------------------------------------------------- | ----------------------------------------------------------- |
| Có Like mới           | Người khác Like khoảnh khắc của mình khi mình không mở ứng dụng | Mình nhận được một lời báo về lượt quan tâm đó              |
| Có Match              | Match vừa xảy ra khi mình không mở ứng dụng                     | Mình nhận được một lời báo về Match                         |
| Có tin nhắn           | Người đã Match gửi tin khi mình không mở ứng dụng               | Mình nhận được một lời báo về tin nhắn                      |
| Bị bỏ qua             | Người khác chỉ Pass khoảnh khắc của mình                        | Mình không nhận được lời báo từ chối                        |
| Chưa làm hạng mục này | Phiên bản chưa có thông báo đẩy                                 | Like, Match và tin nhắn vẫn còn khi mình tự mở lại ứng dụng |

### Future US – Check-in History (Out of MVP)

User Story: **Là một** người đã từng check-in, **tôi muốn** xem lại những khoảnh khắc của chính mình, **để có thể** nhớ lại nơi mình đã ở và mood của mình lúc đó.


| Nhóm                      | Tiêu chí                          | Kết quả chấp nhận                                            |
| ------------------------- | --------------------------------- | ------------------------------------------------------------ |
| Có khoảnh khắc            | Người mở danh sách của mình       | Thấy ảnh, câu mood nếu có, tên địa điểm và thời điểm đã đăng |
| Đã hết hạn với người khác | Khoảnh khắc đã quá 2 giờ          | Vẫn còn trong danh sách của người đã đăng                    |
| Người khác                | Một người khác đang xem           | Không mở được danh sách khoảnh khắc của người này            |
| Chưa check-in             | Tài khoản chưa có khoảnh khắc nào | Thấy là chưa có khoảnh khắc để xem lại                       |

