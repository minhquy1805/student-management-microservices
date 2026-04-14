# Actors and Roles

## 1. Mục đích của tài liệu

Tài liệu này mô tả các **actor** và **role** chính trong hệ thống Quản lý Sinh viên. Mục tiêu của tài liệu là xác định rõ những nhóm người dùng nào tương tác với hệ thống, họ tham gia vào những nghiệp vụ nào và phạm vi trách nhiệm của từng nhóm ra sao.

Tài liệu này tập trung vào góc nhìn nghiệp vụ và quyền hạn ở mức chức năng. Chi tiết hơn về cơ chế xác thực, phân quyền kỹ thuật hoặc policy sẽ được phân tích ở các tài liệu kiến trúc và bảo mật sau.

---

## 2. Phân biệt actor và role

Trong phạm vi tài liệu này:

- **Actor** là nhóm người dùng hoặc đối tượng tương tác với hệ thống ở góc độ nghiệp vụ.
- **Role** là vai trò được gán trong hệ thống để xác định phạm vi truy cập và chức năng được phép thực hiện.

Trong một số trường hợp, actor và role có thể gần như trùng nhau. Ví dụ, actor **Student** thường tương ứng với role **Student** trong hệ thống. Tuy nhiên, việc tách hai khái niệm này giúp tài liệu rõ ràng hơn khi hệ thống mở rộng trong tương lai.

---

## 3. Danh sách actor chính

Hệ thống hiện tại xác định các actor chính sau:

- Admin
- Teacher
- Student
- Guest

Ngoài ra, khi hệ thống mở rộng, có thể xuất hiện thêm các actor hoặc role chuyên biệt hơn như:
- Finance Staff
- Content Manager
- Academic Staff
- Department Manager

Ở giai đoạn hiện tại, hệ thống tập trung vào bốn actor chính nêu trên.

---

## 4. Mô tả chi tiết từng actor và role

## 4.1. Admin

### Mô tả
Admin là nhóm người dùng chịu trách nhiệm quản lý tổng thể hệ thống. Đây là actor có phạm vi truy cập rộng nhất, thường tham gia vào các nghiệp vụ quản trị, cấu hình dữ liệu nền, theo dõi vận hành và kiểm soát các phần quan trọng của hệ thống.

### Trách nhiệm chính
- quản lý tài khoản người dùng
- phân quyền
- quản lý sinh viên
- quản lý môn học
- quản lý dữ liệu học vụ cốt lõi
- quản lý học phí hoặc các thông tin vận hành liên quan
- quản lý thông báo, tin tức, sự kiện
- theo dõi báo cáo tổng quan
- giám sát hoạt động hệ thống ở mức nghiệp vụ

### Khả năng truy cập điển hình
- truy cập vào khu vực quản trị
- thực hiện CRUD trên các thực thể quan trọng
- xem dữ liệu tổng hợp
- duyệt hoặc xử lý một số workflow nghiệp vụ

### Vai trò tương ứng trong hệ thống
- `Admin`

---

## 4.2. Teacher

### Mô tả
Teacher là nhóm người dùng phục vụ các nghiệp vụ giảng dạy và đánh giá học tập. Teacher thường không quản lý toàn hệ thống nhưng có quyền truy cập vào các dữ liệu và chức năng liên quan đến lớp học, môn học hoặc học phần mà mình phụ trách.

### Trách nhiệm chính
- xem các môn học hoặc học phần được phụ trách
- theo dõi danh sách sinh viên trong môn
- nhập điểm
- cập nhật điểm
- xem thông tin học tập liên quan
- theo dõi lịch dạy hoặc thời khóa biểu giảng dạy
- quản lý điểm danh nếu hệ thống hỗ trợ và được cấp quyền

### Khả năng truy cập điển hình
- truy cập dữ liệu học vụ thuộc phạm vi phụ trách
- cập nhật điểm cho sinh viên trong các môn được giao
- xem danh sách lớp học phần liên quan

### Vai trò tương ứng trong hệ thống
- `Teacher`

---

## 4.3. Student

### Mô tả
Student là actor trung tâm của hệ thống học vụ. Đây là nhóm người dùng trực tiếp tham gia vào các hoạt động như đăng ký học phần, xem điểm, theo dõi lịch học và thực hiện các yêu cầu học vụ liên quan đến bản thân.

### Trách nhiệm và nhu cầu chính
- xem hồ sơ cá nhân
- cập nhật một phần thông tin cá nhân nếu được cho phép
- xem danh sách môn học
- đăng ký học phần
- hủy đăng ký học phần trong phạm vi cho phép
- xem thời khóa biểu
- xem điểm
- theo dõi kết quả học tập
- xem học phí và trạng thái thanh toán
- gửi đơn từ hoặc yêu cầu học vụ
- nhận thông báo từ nhà trường

### Khả năng truy cập điển hình
- truy cập dữ liệu của chính mình
- thực hiện các thao tác học vụ liên quan đến bản thân
- xem thông tin công khai và thông tin nội bộ được phân quyền

### Vai trò tương ứng trong hệ thống
- `Student`

---

## 4.4. Guest

### Mô tả
Guest là nhóm người dùng chưa đăng nhập hoặc chưa thuộc hệ thống nội bộ. Đây có thể là học sinh vừa hoàn thành kỳ thi, phụ huynh hoặc người dùng bên ngoài đang muốn tìm hiểu về trường.

### Nhu cầu chính
- xem thông tin giới thiệu về trường
- xem tin tức, thông báo, sự kiện
- xem thông tin tuyển sinh hoặc nội dung công khai
- xem tài liệu, biểu mẫu hoặc FAQ công khai nếu có

### Khả năng truy cập điển hình
- chỉ truy cập phần public của hệ thống
- không có quyền truy cập dữ liệu nội bộ
- không có quyền thao tác trên dữ liệu học vụ hoặc tài chính

### Vai trò tương ứng trong hệ thống
- `Guest` hoặc người dùng chưa xác thực

---

## 5. Các role mở rộng trong tương lai

Khi hệ thống phát triển sâu hơn, có thể cần tách thêm các role chuyên biệt hơn để phản ánh đúng thực tế vận hành.

### 5.1. Finance Staff
Phụ trách các nghiệp vụ tài chính:
- theo dõi học phí
- quản lý hóa đơn
- cập nhật trạng thái thanh toán
- theo dõi giao dịch
- xử lý các vấn đề liên quan đến khoản thu

### 5.2. Content Manager
Phụ trách các nghiệp vụ nội dung:
- đăng thông báo
- đăng tin tức
- đăng sự kiện
- quản lý bài viết công khai
- kiểm duyệt hoặc xuất bản nội dung

### 5.3. Academic Staff
Phụ trách vận hành học vụ:
- quản lý đợt đăng ký
- xử lý yêu cầu học vụ
- theo dõi dữ liệu học tập
- hỗ trợ các tác vụ vận hành liên quan đến sinh viên

### 5.4. Department Manager hoặc Academic Manager
Phụ trách giám sát theo đơn vị:
- xem báo cáo theo khoa/ngành
- theo dõi tình hình học tập
- giám sát hoạt động học vụ trong phạm vi phụ trách

Các role này chưa bắt buộc trong giai đoạn đầu nhưng là hướng mở rộng hợp lý nếu hệ thống phát triển theo hướng thực tế hơn.

---

## 6. Ma trận quyền hạn ở mức khái quát

| Chức năng / Nhóm nghiệp vụ | Admin | Teacher | Student | Guest |
|---|---|---|---|---|
| Đăng nhập hệ thống | Có | Có | Có | Không bắt buộc |
| Quản lý tài khoản và phân quyền | Có | Không | Không | Không |
| Quản lý sinh viên | Có | Hạn chế / chỉ xem liên quan | Chỉ xem bản thân | Không |
| Quản lý môn học | Có | Hạn chế / chỉ xem liên quan | Chỉ xem | Chỉ xem công khai nếu có |
| Đăng ký học phần | Có thể hỗ trợ | Không | Có | Không |
| Nhập / cập nhật điểm | Có | Có | Không | Không |
| Xem kết quả học tập | Có | Có trong phạm vi liên quan | Có | Không |
| Xem học phí / thanh toán | Có | Không | Có với dữ liệu bản thân | Không |
| Gửi đơn từ | Có thể xử lý | Có thể xem / xử lý tùy quyền | Có | Không |
| Duyệt workflow | Có | Có thể có giới hạn | Không | Không |
| Quản lý thông báo / tin tức / sự kiện | Có | Hạn chế tùy quyền | Không | Không |
| Xem thông tin public | Có | Có | Có | Có |
| Xem báo cáo / dashboard | Có | Hạn chế tùy phạm vi | Hạn chế / dashboard cá nhân | Không hoặc rất hạn chế |
| Xem audit log | Có | Không | Không | Không |

Bảng này chỉ mang tính chất định hướng ở mức business. Phân quyền chi tiết hơn sẽ được xác định ở giai đoạn thiết kế hệ thống và security architecture.

---

## 7. Nguyên tắc phân quyền ở mức nghiệp vụ

Hệ thống định hướng áp dụng một số nguyên tắc phân quyền cơ bản sau:

- Người dùng chỉ được truy cập các chức năng phục vụ đúng vai trò của mình.
- Student chỉ được thao tác trên dữ liệu cá nhân hoặc dữ liệu liên quan trực tiếp đến bản thân.
- Teacher chỉ được truy cập và chỉnh sửa dữ liệu nằm trong phạm vi môn học hoặc học phần mình phụ trách.
- Guest chỉ được truy cập thông tin công khai, không truy cập khu vực nội bộ.
- Admin có quyền rộng nhất nhưng vẫn cần được kiểm soát trong các nghiệp vụ nhạy cảm nếu hệ thống mở rộng thêm nhiều nhóm quản trị chuyên biệt.
- Khi hệ thống phát triển lớn hơn, role có thể được tách nhỏ hơn để tránh dồn quá nhiều quyền vào một nhóm duy nhất.

---

## 8. Vai trò của actors và roles trong việc thiết kế hệ thống

Việc xác định rõ actor và role có vai trò quan trọng trong các bước tiếp theo của dự án:

- hỗ trợ thiết kế API theo đúng đối tượng sử dụng
- hỗ trợ thiết kế phân quyền và authentication/authorization
- hỗ trợ phân tích business workflow
- hỗ trợ tách domain và capability rõ ràng hơn
- hỗ trợ thiết kế dashboard, báo cáo và trải nghiệm người dùng phù hợp với từng nhóm

Do đó, tài liệu này là một nền tảng quan trọng trước khi đi sâu vào các phần như business drivers, service boundaries hoặc security design.

---

## 9. Kết luận

Hệ thống Quản lý Sinh viên hiện tại tập trung vào bốn actor chính là **Admin**, **Teacher**, **Student** và **Guest**. Mỗi nhóm có nhu cầu và phạm vi trách nhiệm khác nhau, từ quản trị tổng thể, giảng dạy, học tập cho đến tiếp cận thông tin công khai.

Việc xác định rõ actor và role giúp hệ thống có nền tảng tốt hơn cho việc thiết kế chức năng, phân quyền và tổ chức kiến trúc ở các bước tiếp theo, đồng thời tạo điều kiện để mở rộng thêm các role chuyên biệt hơn khi hệ thống phát triển sâu hơn.