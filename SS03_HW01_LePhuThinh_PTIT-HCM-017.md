## BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

### Đáp án lựa chọn

**Phương án B**

---

### Phân tích lý do Phương án B là tối ưu nhất

Phương án B áp dụng đầy đủ và rõ ràng cả **5 thành phần cốt lõi** của một prompt chất lượng cao, đảm bảo AI sinh mã nguồn chuẩn xác ngay từ lần đầu tiên:

| Thành phần | Cách thể hiện trong Phương án B | Vai trò |
|-------------|----------------------------------|--------|
| **Role** | `Hãy đóng vai trò là một Java Developer chuyên nghiệp` | Định hình nhân cách và trình độ chuyên môn của AI. AI sẽ tư duy và phản hồi với góc nhìn của một lập trình viên Java giàu kinh nghiệm, tránh các câu trả lời chung chung của một AI thông thường. |
| **Goal** | `Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)` | Xác định rõ mục tiêu cụ thể cần đạt được. AI biết chính xác đầu ra mong đợi là một class Java hoàn chỉnh với phương thức `registerUser`. |
| **Context** | `Dự án sử dụng Spring Boot 3.x và Java 17` | Cung cấp bối cảnh kỹ thuật để AI chọn đúng phiên bản cú pháp, annotation và API phù hợp (ví dụ: Jakarta thay vì javax, records của Java 17, v.v.). |
| **Constraint** | `Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder` | Đặt ra các ràng buộc nghiệp vụ cụ thể. AI không được phép bỏ qua các bước kiểm tra này và phải sử dụng đúng tên class/exception đã chỉ định. |
| **Format** | `Trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước` | Quy định định dạng đầu ra. AI biết cần xuất code Java trong code block và thêm comment tiếng Việt giải thích logic. |

---

### Nhược điểm của các phương án còn lại

#### Phương án A: `Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa.`

| Thành phần bị thiếu | Hệ quả đối với chất lượng phản hồi của AI |
|---------------------|----------------------------------------------|
| **Thiếu Role** | AI không được định hướng chuyên môn, có thể trả lời như một trợ lý thông thường, thiếu chiều sâu kỹ thuật. |
| **Thiếu Context** | AI không biết phiên bản Spring Boot/Java, dễ sinh code dùng annotation cũ (`@Autowired` field injection thay vì constructor injection), cú pháp cũ, hoặc API không tương thích. |
| **Thiếu Constraint rõ ràng** | Không chỉ định tên class exception (`DuplicateEmailException`) → AI có thể tự bịa ra tên khác như `EmailAlreadyExistsException` gây sai lệch với yêu cầu. Không chỉ định phương thức `existsByEmail()` → AI có thể dùng cách kiểm tra thủ công, không theo chuẩn Spring Data JPA. |
| **Thiếu Format** | AI có thể trả về code không có chú thích, hoặc lẫn lộn giữa giải thích và code, gây khó đọc và mất thời gian chỉnh sửa. |

#### Phương án C: `Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java.`

| Thành phần bị thiếu | Hệ quả đối với chất lượng phản hồi của AI |
|---------------------|----------------------------------------------|
| **Thiếu Role** | Tương tự phương án A, AI không có định hướng chuyên môn cụ thể. |
| **Goal mơ hồ** | `tạo hàm đăng ký tài khoản` không đủ rõ: không chỉ định tên class (`UserService`), tên phương thức (`registerUser`). AI có thể đặt tên tùy tiện → phải sửa lại thủ công. |
| **Thiếu Context** | Không nêu phiên bản Spring Boot/Java → AI không có cơ sở chọn đúng API. |
| **Constraint thiếu** | Không đề cập đến mã hóa mật khẩu bằng `PasswordEncoder` → AI có thể bỏ qua bước bảo mật quan trọng này. |
| **Format sơ sài** | `Định dạng là code Java` quá chung chung, không yêu cầu chú thích tiếng Việt → code sinh ra khó hiểu với người đọc. |

---

### Kết luận

Phương án B là prompt duy nhất tích hợp đầy đủ cả 5 thành phần (Role - Goal - Context - Constraint - Format). Mỗi thành phần đóng một vai trò riêng biệt và không thể thay thế: Role định hướng tư duy, Goal xác định đầu ra, Context cung cấp môi trường kỹ thuật, Constraint đảm bảo tính chính xác nghiệp vụ, và Format kiểm soát cách trình bày. Thiếu bất kỳ thành phần nào cũng dẫn đến rủi ro AI phản hồi sai lệch, buộc lập trình viên phải chỉnh sửa thủ công — đi ngược lại mục tiêu của việc sử dụng AI.
