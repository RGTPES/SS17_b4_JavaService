# Phần 1: Phân tích logic chiến lược xác thực

## 1. Session-based Authentication

Với Session-based Authentication, sau khi người dùng đăng nhập thành công, máy chủ sẽ tạo một phiên làm việc và lưu thông tin phiên ở phía server. Trình duyệt thường chỉ giữ một session ID trong cookie và gửi lại ID này ở các lần gọi sau.

### Ưu điểm

- Cách triển khai khá quen thuộc, dễ hiểu và phù hợp với các ứng dụng web truyền thống.
- Máy chủ có toàn quyền kiểm soát phiên đăng nhập. Khi người dùng đăng xuất, đổi mật khẩu hoặc tài khoản có dấu hiệu bất thường, hệ thống có thể hủy session ngay lập tức.
- Dữ liệu người dùng và quyền truy cập được lưu ở server, nên cookie gửi từ client thường nhỏ và không chứa nhiều thông tin nhạy cảm.

### Nhược điểm

- Nếu lưu session trong bộ nhớ của từng server, người dùng có thể bị mất phiên khi request được chuyển sang server khác. Muốn mở rộng ngang, hệ thống phải dùng sticky session hoặc một kho lưu trữ chung như Redis.
- Kho session dùng chung có thể trở thành điểm nghẽn khi hàng triệu người dùng truy cập đồng thời. Mỗi request được bảo vệ thường cần thêm một lần đọc session từ Redis hoặc cơ sở dữ liệu.
- Cookie-based session thuận tiện cho web nhưng kém linh hoạt hơn với ứng dụng mobile và API. Hệ thống cũng phải xử lý cẩn thận các vấn đề như CORS và CSRF.
- Trong kiến trúc microservices, nhiều dịch vụ phải cùng truy cập kho session hoặc gọi về dịch vụ xác thực, làm tăng sự phụ thuộc và độ trễ.

## 2. JSON Web Token (JWT)

JWT là token có chữ ký số, bên trong có thể chứa các claim như ID người dùng, vai trò và thời gian hết hạn. Client gửi token trong header `Authorization: Bearer <token>` khi gọi API.

### Ưu điểm

- Access token có thể được kiểm tra bằng chữ ký mà không cần đọc session ở server, vì vậy các API dễ mở rộng ngang hơn khi lượng truy cập tăng cao.
- JWT hoạt động thống nhất trên web, mobile và các client gọi API khác nhau.
- Trong hệ thống microservices, mỗi service có thể tự xác minh token bằng public key, giảm việc phải gọi dịch vụ xác thực ở mọi request.
- Token có thời gian hết hạn rõ ràng và có thể mang các claim cần thiết để phục vụ việc phân quyền.

### Nhược điểm

- JWT đã phát hành khó bị thu hồi ngay trước khi hết hạn. Nếu token bị đánh cắp, kẻ xấu có thể tiếp tục sử dụng trong khoảng thời gian token còn hiệu lực.
- Token thường lớn hơn session ID, làm tăng dữ liệu truyền qua mạng, đặc biệt khi client gọi API thường xuyên.
- Việc thiết kế sai có thể gây rủi ro bảo mật, ví dụ lưu token không an toàn, dùng thời gian hết hạn quá dài, đưa dữ liệu nhạy cảm vào payload hoặc quản lý khóa ký không tốt.
- Khi quyền của người dùng thay đổi, claim trong token cũ có thể chưa được cập nhật cho đến khi token hết hạn hoặc được cấp lại.

## 3. Đề xuất

Đối với Blockchain Explorer, em đề xuất sử dụng JWT làm phương thức xác thực chính cho API. Hệ thống cần phục vụ nhiều người dùng trên web, mobile và nhiều microservices, nên khả năng xác minh token độc lập sẽ phù hợp hơn Session-based Authentication.

Tuy nhiên, hệ thống không nên dùng access token có thời hạn dài. Một giải pháp hợp lý là dùng access token ngắn hạn, refresh token có thể thu hồi, HTTPS, cơ chế xoay vòng refresh token và danh sách thu hồi khi cần thiết. Trên web, token nên được lưu bằng cookie có thuộc tính `HttpOnly`, `Secure` và `SameSite` phù hợp. Các microservices chỉ nên tin tưởng token do dịch vụ xác thực phát hành và xác minh chữ ký bằng public key. Cách làm này giữ được lợi ích mở rộng của JWT nhưng vẫn giảm rủi ro khi token bị lộ.
