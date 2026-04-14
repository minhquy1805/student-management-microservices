# Business Context

## 1. Bối cảnh tổ chức

Hệ thống được xây dựng trong bối cảnh một trường học, học viện hoặc cơ sở giáo dục cần quản lý đồng thời nhiều hoạt động nghiệp vụ liên quan đến sinh viên, học vụ, tài chính và truyền thông thông tin. Trong môi trường này, dữ liệu không chỉ xoay quanh hồ sơ sinh viên mà còn trải rộng sang các mảng như môn học, đăng ký học phần, điểm số, học phí, thông báo, sự kiện và nội dung công khai phục vụ người dùng bên ngoài.

Một hệ thống quản lý sinh viên thực tế không chỉ phục vụ người dùng nội bộ mà còn cần đáp ứng nhu cầu của nhiều nhóm đối tượng khác nhau, từ quản trị viên, giảng viên, sinh viên cho đến phụ huynh hoặc học sinh đang tìm hiểu về trường. Vì vậy, hệ thống cần được nhìn nhận như một nền tảng quản lý nhiều nhóm nghiệp vụ liên quan, thay vì chỉ là một ứng dụng CRUD đơn giản.

---

## 2. Các bên liên quan chính

Hệ thống có sự tham gia hoặc chịu ảnh hưởng bởi nhiều nhóm liên quan khác nhau:

### 2.1. Quản trị viên / bộ phận vận hành hệ thống
Đây là nhóm chịu trách nhiệm quản lý tổng thể hệ thống, vận hành dữ liệu, theo dõi người dùng, phân quyền và đảm bảo các nghiệp vụ cốt lõi hoạt động ổn định.

### 2.2. Giảng viên
Giảng viên tham gia vào các nghiệp vụ liên quan đến giảng dạy và đánh giá học tập, như xem danh sách sinh viên, nhập điểm, theo dõi môn học phụ trách và quản lý một phần dữ liệu học vụ liên quan.

### 2.3. Sinh viên
Sinh viên là nhóm người dùng trung tâm của hệ thống. Họ tương tác trực tiếp với các nghiệp vụ như xem hồ sơ, đăng ký học phần, theo dõi điểm, xem học phí, nhận thông báo và thực hiện các yêu cầu học vụ cần thiết.

### 2.4. Bộ phận tài chính hoặc nghiệp vụ liên quan đến học phí
Nhóm này chịu trách nhiệm quản lý các khoản thu, trạng thái thanh toán, học phí, hóa đơn, giao dịch và có thể tham gia vào các quy trình liên quan đến học bổng hoặc các khoản phí khác.

### 2.5. Bộ phận nội dung / truyền thông
Nhóm này có thể chịu trách nhiệm đăng tải thông báo, tin tức, sự kiện hoặc các nội dung công khai liên quan đến trường học nhằm phục vụ sinh viên và người dùng bên ngoài.

### 2.6. Khách / người dùng bên ngoài hệ thống
Đây có thể là học sinh vừa thi xong, phụ huynh hoặc người dùng bên ngoài đang muốn tìm hiểu thông tin về trường, chương trình đào tạo, sự kiện hoặc các thông báo công khai.

---

## 3. Các nhóm nghiệp vụ chính

Trong bối cảnh của hệ thống này, các hoạt động nghiệp vụ chính có thể được chia thành các nhóm sau:

### 3.1. Nghiệp vụ học vụ cốt lõi
Bao gồm các hoạt động trực tiếp liên quan đến quá trình học tập của sinh viên:
- quản lý hồ sơ sinh viên
- quản lý môn học
- đăng ký học phần
- nhập điểm
- theo dõi kết quả học tập

### 3.2. Nghiệp vụ học vụ mở rộng
Bao gồm các hoạt động bổ trợ nhưng rất thực tế trong môi trường giáo dục:
- quản lý thời khóa biểu
- điều kiện tiên quyết của môn học
- điểm danh
- theo dõi tiến độ học tập hoặc các quy tắc học vụ nâng cao

### 3.3. Nghiệp vụ tài chính
Bao gồm các hoạt động liên quan đến học phí và các nghĩa vụ tài chính của sinh viên:
- quản lý học phí
- quản lý hóa đơn
- quản lý trạng thái thanh toán
- lưu lịch sử giao dịch
- quản lý học bổng hoặc các khoản hỗ trợ tài chính
- quản lý các loại phí khác ngoài học phí

### 3.4. Nghiệp vụ hành chính sinh viên
Bao gồm các quy trình và yêu cầu phát sinh trong quá trình học tập:
- gửi đơn từ
- yêu cầu xác nhận
- xin nghỉ, xin bảo lưu hoặc các yêu cầu hành chính khác
- xử lý approval workflow ở mức cơ bản

### 3.5. Nghiệp vụ nội dung và truyền thông
Bao gồm các hoạt động cung cấp thông tin cho người dùng nội bộ và bên ngoài:
- đăng thông báo
- đăng tin tức
- đăng sự kiện
- công bố thông tin tuyển sinh
- cung cấp biểu mẫu hoặc tài liệu liên quan

### 3.6. Nghiệp vụ quản trị và theo dõi hệ thống
Bao gồm các hoạt động phục vụ quản lý và giám sát:
- phân quyền
- theo dõi hoạt động người dùng
- audit log
- dashboard
- báo cáo thống kê
- giám sát trạng thái vận hành ở mức nghiệp vụ

---

## 4. Các vấn đề và thách thức hiện tại

Trong bối cảnh một hệ thống quản lý sinh viên, có nhiều thách thức thường gặp nếu dữ liệu và nghiệp vụ không được tổ chức tốt:

### 4.1. Dữ liệu phân tán và khó quản lý
Thông tin sinh viên, môn học, điểm, học phí và thông báo thường nằm ở nhiều nơi khác nhau hoặc được xử lý rời rạc, dẫn đến khó đồng bộ và khó kiểm soát.

### 4.2. Quy trình học vụ dễ bị rối khi hệ thống mở rộng
Khi số lượng sinh viên, môn học và nghiệp vụ tăng lên, các luồng xử lý như đăng ký học phần, nhập điểm, theo dõi học phí hoặc xử lý yêu cầu hành chính có thể trở nên phức tạp nếu không được thiết kế tách bạch ngay từ đầu.

### 4.3. Khó phân tách rõ trách nhiệm giữa các nhóm nghiệp vụ
Nếu toàn bộ nghiệp vụ được gom lại trong một khối duy nhất, việc bảo trì, mở rộng và thay đổi sau này sẽ trở nên khó khăn, đặc biệt khi các nhóm nghiệp vụ như học vụ, tài chính và nội dung có đặc điểm rất khác nhau.

### 4.4. Thiếu sự tách biệt giữa phần nội bộ và phần công khai
Một hệ thống thực tế thường cần phục vụ cả người dùng nội bộ lẫn người dùng bên ngoài. Nếu không xác định rõ ranh giới giữa hai khu vực này, việc quản lý truy cập, dữ liệu và trách nhiệm hiển thị nội dung sẽ dễ bị lẫn lộn.

### 4.5. Khó mở rộng theo hướng thực tế
Nhiều hệ thống khởi đầu chỉ xử lý CRUD cơ bản, nhưng khi cần thêm các phần như payment, approval workflow, audit log, reporting hoặc public portal thì kiến trúc ban đầu không còn phù hợp và phải sửa đổi lớn.

---

## 5. Giá trị kỳ vọng từ hệ thống

Việc xây dựng hệ thống này được kỳ vọng mang lại các giá trị sau:

### 5.1. Tập trung hóa và tổ chức lại dữ liệu theo domain
Thay vì để dữ liệu và logic nghiệp vụ phát triển một cách rời rạc, hệ thống giúp gom các phần liên quan vào những domain rõ ràng như học vụ, tài chính, nội dung và quản trị.

### 5.2. Hỗ trợ quản lý học vụ tốt hơn
Hệ thống giúp quản lý rõ hơn các nghiệp vụ liên quan đến sinh viên, môn học, đăng ký học phần và kết quả học tập, từ đó giảm sự phụ thuộc vào các thao tác thủ công hoặc quy trình khó kiểm soát.

### 5.3. Mở rộng dần sang các bài toán thực tế hơn
Hệ thống được xây dựng theo hướng có thể bổ sung dần các module như học phí, thanh toán, thông báo, sự kiện, public portal, audit log và dashboard mà không làm phá vỡ toàn bộ nền tảng đã có.

### 5.4. Hỗ trợ nhiều nhóm người dùng khác nhau
Hệ thống không chỉ phục vụ admin, teacher và student mà còn mở rộng sang bộ phận tài chính, bộ phận nội dung và cả người dùng bên ngoài thông qua khu vực public.

### 5.5. Tạo nền tảng phù hợp cho việc học và thực hành kiến trúc phần mềm
Ngoài giá trị nghiệp vụ, hệ thống còn đóng vai trò là môi trường thực hành để áp dụng các kiến thức về microservices, C#, SQL, DSA và system design trong một bối cảnh gần với thực tế.

---

## 6. Phạm vi ngữ cảnh của hệ thống

Hệ thống này tập trung vào các nghiệp vụ chính liên quan đến quản lý sinh viên và vận hành học vụ trong môi trường giáo dục, đồng thời mở rộng dần sang các phần tài chính, nội dung công khai và quản trị hệ thống.

Ở giai đoạn hiện tại, hệ thống được xem là một nền tảng quản lý học vụ và vận hành cơ bản, chưa nhằm mục tiêu bao phủ toàn bộ mọi nghiệp vụ có thể có trong một cơ sở giáo dục lớn. Một số mảng có thể nằm ngoài phạm vi hiện tại hoặc chỉ được xem xét ở giai đoạn sau, ví dụ:
- nhân sự nội bộ
- bảng lương
- thư viện
- ký túc xá
- quản lý tài sản
- quản lý thiết bị
- các quy trình hành chính nội bộ không liên quan trực tiếp đến sinh viên

Việc xác định rõ phạm vi ngữ cảnh này giúp hệ thống tập trung đúng vào các bài toán quan trọng nhất, tránh mở rộng quá sớm và giữ được tính khả thi trong quá trình thiết kế cũng như triển khai.