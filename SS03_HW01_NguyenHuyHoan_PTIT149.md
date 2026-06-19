1. Đáp án lựa chọn
   Đáp án chính xác: Phương án B

2. Phân tích chi tiết tại sao Phương án B tối ưu nhất
   Phương án B là prompt xuất sắc nhất vì nó đã áp dụng trọn vẹn và tường minh 5 thành phần cốt lõi của một prompt chuẩn, giúp AI hiểu sâu và sinh mã nguồn chính xác ngay từ lần đầu tiên:

Role (Vai trò): "Hãy đóng vai trò là một Java Developer chuyên nghiệp."

Vai trò: Định hình tư duy của AI, giúp nó kích hoạt vùng tri thức chuyên sâu về lập trình Java, tư duy thiết kế hệ thống và áp dụng các best practices của một lập trình viên có kinh nghiệm.

Goal (Mục tiêu): "Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."

Vai trò: Xác định rõ ràng sản phẩm đầu ra cần đạt được (tên class, tên hàm cụ thể) để AI không đi lạc hướng sang các nghiệp vụ khác.

Context (Bối cảnh): "Dự án sử dụng Spring Boot 3.x và Java 17."

Vai trò: Cung cấp thông tin nền tảng về công nghệ. Điều này cực kỳ quan trọng vì cú pháp, thư viện của Java 17 (như var, Record) và Spring Boot 3.x (Jakarta EE thay cho javax) có sự khác biệt lớn so với các phiên bản cũ.

Constraint (Ràng buộc): "Ràng buộc nghiệp vụ: Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder."

Vai trò: Giới hạn chặt chẽ các quy tắc logic bắt buộc phải tuân theo. AI buộc phải gọi đúng tên hàm, ném đúng tên Custom Exception và dùng đúng thư viện mã hóa mà không tự ý sáng tạo theo cách khác.

Format (Định dạng đầu ra): "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."

Vai trò: Đảm bảo cấu trúc hiển thị trực quan (khối code markdown), có kèm giải thích bằng ngôn ngữ mong muốn (tiếng Việt) để người dùng dễ dàng đọc hiểu và tái sử dụng.

3. Phân tích tại sao các phương án còn lại chưa đạt chuẩn
   Phương án A
   "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Các thành phần bị thiếu: Thiếu hoàn toàn Role (Vai trò), Context (Bối cảnh phiên bản) và Format (Định dạng chi tiết). Thành phần Constraint và Goal thì rất mơ hồ.

Hệ quả đối với phản hồi của AI:

AI có thể viết code bằng phiên bản cũ (Java 8 hoặc Spring Boot 2.x).

AI sẽ tự biên tự diễn đặt tên hàm kiểm tra email (ví dụ: findByEmail thay vì existsByEmail), tự chọn cách xử lý lỗi (ví dụ: trả về null, trả về chuỗi báo lỗi hoặc ném một ngoại lệ chung chung như RuntimeException chứ không phải DuplicateEmailException).

Phần code sinh ra có thể không có chú thích hoặc chú thích bằng tiếng Anh, gây mất thời gian chỉnh sửa thủ công.

Phương án C
"Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Các thành phần bị thiếu: Thiếu Role (Vai trò), Context bị thiếu sót nghiêm trọng (không có phiên bản Java 17 và Spring Boot 3.x). Thành phần Constraint và Format còn sơ sài.

Hệ quả đối với phản hồi của AI:

Mặc dù có cải tiến hơn phương án A khi nhắc đến DuplicateEmailException, nhưng việc thiếu bối cảnh công nghệ (Java 17, Spring Boot 3.x) dễ dẫn đến việc AI sử dụng các gói thư viện cũ (như javax.persistence thay vì jakarta.persistence).

Thiếu yêu cầu về việc giải thích bằng tiếng Việt và cấu trúc OOP chuẩn, khiến AI có thể chỉ sinh ra một đoạn code hàm rời rạc thay vì một cấu trúc lớp dịch vụ (Service) hoàn chỉnh và sạch đẹp.
