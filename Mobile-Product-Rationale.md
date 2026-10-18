## 1. Lý do lựa chọn nền tảng di động

Flip được đề xuất phát triển dưới dạng ứng dụng di động vì trải nghiệm cốt lõi gắn liền với vị trí thực tế, thời điểm sử dụng và nhu cầu tương tác nhanh của người dùng. Khi đang ở các không gian công cộng như thư viện, quán cà phê hoặc khuôn viên trường, người dùng có thể chủ động check-in, chia sẻ khoảnh khắc và khám phá cơ hội kết nối với những người đang hoặc vừa có mặt tại cùng địa điểm.

Nền tảng di động phù hợp với bối cảnh này nhờ khả năng kết hợp dịch vụ định vị, Camera, tương tác cảm ứng và thông báo trong một trải nghiệm thống nhất. Thay vì chỉ tận dụng từng tính năng riêng lẻ, Flip sử dụng các khả năng của thiết bị di động để hỗ trợ quy trình kết nối dựa trên địa điểm thực tế, đồng thời hạn chế việc theo dõi vị trí liên tục.

## 2. Mối quan hệ giữa nhu cầu người dùng và khả năng di động

Các khả năng của thiết bị di động được lựa chọn dựa trên nhu cầu và quy trình tương tác cốt lõi của Flip.

| Nhu cầu người dùng                            | Khả năng di động        | Giá trị đối với Flip                                                                                   |
| --------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------ |
| Sử dụng ứng dụng ngay tại địa điểm thực tế    | Tính di động            | Cho phép người dùng check-in và khám phá khoảnh khắc tại thư viện, quán cà phê hoặc khuôn viên trường |
| Xác minh địa điểm trước khi check-in          | GPS & Location Services | Hỗ trợ kiểm tra vị trí thiết bị có nằm trong phạm vi cho phép của địa điểm hay không |
| Chia sẻ khoảnh khắc cá nhân                   | Camera                  | Hỗ trợ chụp và đăng hình ảnh kèm Micro-caption để tạo nội dung khám phá | Khám phá và thể hiện sự quan tâm nhanh chóng  | Touch Interaction       | Phù hợp với giao diện Card Deck và các thao tác Like/Pass |
| Duy trì kết nối sau khi có Match              | Personal Device         | Hỗ trợ quản lý tài khoản và tiếp tục cuộc trò chuyện riêng tư trên thiết bị cá nhân |
| Nhận biết tương tác mới khi không mở ứng dụng | Push Notification       | Có thể thông báo Match hoặc tin nhắn mới trong các phiên bản hỗ trợ tính năng này |

Trong quy trình của Flip, người dùng chủ động thực hiện Location Verification khi cần check-in, thay vì yêu cầu ứng dụng liên tục theo dõi vị trí trong nền. Sau khi check-in thành công, người dùng có thể khám phá các Moment còn hiệu lực tại cùng địa điểm và thực hiện Like/Pass thông qua những thao tác ngắn.

Việc sử dụng vị trí thiết bị chỉ hỗ trợ xác minh địa điểm tại thời điểm check-in, không bảo đảm người dùng vẫn đang hiện diện tại đó trong toàn bộ thời hạn của Moment.

## 3. Hạn chế của nền tảng di động và phương án xử lý

Bên cạnh những lợi ích, việc phát triển Flip trên nền tảng di động cũng đặt ra các hạn chế cần được cân nhắc.

| Hạn chế                             | Ảnh hưởng đối với Flip                                                                                          | Phương án xử lý                                                                                                                          |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Quyền truy cập vị trí** | Người dùng có thể từ chối cấp quyền định vị | Giải thích mục đích sử dụng, chỉ yêu cầu quyền khi cần check-in và không theo dõi GPS liên tục |
| **Độ chính xác của vị trí** | GPS có thể sai lệch, đặc biệt tại các không gian trong nhà | Thiết lập phạm vi check-in phù hợp, xử lý trường hợp vị trí không đáng tin cậy và không xem GPS là bằng chứng tuyệt đối về sự hiện diện |
| **Kết nối mạng không ổn định** | Check-in, Discovery, Matching và Chat có thể bị gián đoạn | Hiển thị trạng thái tải, thông báo lỗi, hỗ trợ thử lại thao tác phù hợp và hạn chế dữ liệu trùng lặp |
| **Privacy & Safety** | Thông tin địa điểm và nội dung chia sẻ có thể làm phát sinh rủi ro bị nhận diện hoặc tương tác không mong muốn. | Không công khai tọa độ, khoảng cách chính xác hoặc lịch sử di chuyển; hỗ trợ Report, Block/Unmatch và kiểm soát nội dung |
| **Cài đặt và tương thích thiết bị** | Người dùng phải cài đặt ứng dụng; quá trình phát triển và kiểm thử phụ thuộc vào hệ điều hành | Xác định rõ nền tảng và phạm vi thiết bị được hỗ trợ trong MVP |

Đặc biệt, Flip cần cân bằng giữa khả năng xác minh địa điểm và quyền riêng tư của người dùng. Hệ thống chỉ nên sử dụng thông tin vị trí cần thiết cho nghiệp vụ check-in, đồng thời tránh tiết lộ dữ liệu có thể giúp người khác xác định vị trí chi tiết của người đăng Moment.

## 4. So sánh với các nền tảng thay thế

Website responsive và Progressive Web App (PWA) cũng có thể đáp ứng nhiều chức năng của Flip. Vì vậy, nhóm xem xét các nền tảng này trước khi lựa chọn hướng phát triển mobile app.

| Tiêu chí                         | Ứng dụng di động                                                                        | Website Responsive / PWA                                                                               |
| -------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Sử dụng tại địa điểm thực tế** | Phù hợp với việc truy cập nhanh và tương tác trực tiếp trên thiết bị cá nhân | Có thể đáp ứng tương tự thông qua trình duyệt di động hoặc PWA |
| **Location & Camera**            | Có khả năng tích hợp với dịch vụ vị trí và Camera của thiết bị | Có thể truy cập các khả năng tương ứng trên trình duyệt và thiết bị được hỗ trợ, tùy quyền truy cập |
| **Tương tác Like/Pass**          | Hỗ trợ trải nghiệm cảm ứng và giao diện Card Deck trong ứng dụng | Có thể triển khai giao diện và thao tác tương tự | 
| **Thông báo**                    | Hỗ trợ Push Notification thông qua hệ điều hành và quyền người dùng | Web Push có thể hoạt động trên các môi trường tương thích nhưng phụ thuộc trình duyệt và hệ điều hành |
| **Tiếp cận người dùng mới**      | Thường cần cài đặt ứng dụng trước khi sử dụng | Có thể truy cập ngay bằng đường dẫn, giảm rào cản tiếp cận ban đầu |
| **Phát triển và bảo trì**        | Cần xem xét khả năng tương thích thiết bị, hệ điều hành và quy trình phát hành | Có thể cập nhật trực tiếp qua web và giảm chi phí phân phối ban đầu |
| **Mức độ phù hợp với Flip**      | Phù hợp với định hướng trải nghiệm di động gắn với vị trí, Camera và tương tác cá nhân | Phù hợp để kiểm chứng ý tưởng ban đầu hoặc triển khai một số chức năng cốt lõi |

Website hoặc PWA vẫn là phương án khả thi, đặc biệt khi mục tiêu là thử nghiệm ý tưởng với chi phí triển khai và rào cản tiếp cận thấp. Các chức năng như đăng nhập, đăng Moment, Like/Pass và Chat đều có thể được triển khai trên nền tảng web phù hợp.

Tuy nhiên, nhóm lựa chọn ứng dụng di động làm nền tảng phát triển chính vì Flip hướng đến trải nghiệm sử dụng thường xuyên trên thiết bị cá nhân, gắn với hoạt động check-in tại địa điểm thực tế, chụp ảnh khoảnh khắc và duy trì tương tác sau khi hình thành Match. Việc kết hợp các khả năng này trong một ứng dụng thống nhất được kỳ vọng mang lại trải nghiệm phù hợp hơn với bối cảnh sử dụng của người dùng mục tiêu.
