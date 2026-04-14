# Business Capabilities

## 1. Mục đích của tài liệu

Tài liệu này mô tả các **năng lực nghiệp vụ chính** mà hệ thống Quản lý Sinh viên cần hỗ trợ. Mục tiêu của tài liệu là xác định rõ hệ thống phải làm được những gì ở góc độ business, từ đó tạo nền tảng cho việc phân tích domain, phân chia service, thiết kế database và xây dựng API ở các bước tiếp theo.

Tài liệu này tập trung vào góc nhìn nghiệp vụ, không đi sâu vào chi tiết kỹ thuật, implementation hay các quyết định kiến trúc.

---

## 2. Tổng quan các nhóm năng lực nghiệp vụ

Ở mức tổng quát, hệ thống được định hướng hỗ trợ các nhóm năng lực nghiệp vụ sau:

- Quản lý tài khoản và phân quyền
- Quản lý sinh viên
- Quản lý môn học
- Quản lý đăng ký học phần
- Quản lý điểm và kết quả học tập
- Quản lý học vụ mở rộng
- Quản lý học phí và tài chính liên quan
- Quản lý đơn từ và quy trình phê duyệt
- Quản lý nội dung, thông báo và sự kiện
- Cung cấp thông tin công khai cho người dùng bên ngoài
- Quản lý vận hành, theo dõi và báo cáo

Các nhóm capability này tạo thành bức tranh chức năng tổng thể của hệ thống, trong đó có những capability cốt lõi, có những capability mở rộng và có những capability hỗ trợ vận hành hoặc public-facing.

---

## 3. Các năng lực nghiệp vụ cốt lõi

### 3.1. Quản lý tài khoản và phân quyền
Hệ thống cần có khả năng quản lý tài khoản người dùng và kiểm soát quyền truy cập theo từng nhóm vai trò khác nhau. Đây là capability nền tảng để đảm bảo mỗi nhóm người dùng chỉ được thực hiện các chức năng phù hợp với trách nhiệm của mình.

Các chức năng điển hình:
- tạo và quản lý tài khoản
- đăng nhập
- phân quyền cơ bản
- kiểm soát quyền truy cập theo vai trò

---

### 3.2. Quản lý sinh viên
Hệ thống cần có khả năng quản lý đầy đủ thông tin sinh viên trong suốt quá trình học tập.

Các chức năng điển hình:
- tạo hồ sơ sinh viên
- cập nhật thông tin sinh viên
- tra cứu danh sách sinh viên
- theo dõi trạng thái học tập của sinh viên
- quản lý thông tin học vụ cơ bản của sinh viên

---

### 3.3. Quản lý môn học
Hệ thống cần hỗ trợ quản lý danh mục môn học và các thông tin liên quan đến môn học trong môi trường đào tạo.

Các chức năng điển hình:
- tạo và cập nhật môn học
- quản lý mã môn, tên môn, số tín chỉ
- theo dõi trạng thái môn học
- xác định thông tin học kỳ hoặc đợt mở môn ở mức cơ bản

---

### 3.4. Quản lý đăng ký học phần
Hệ thống cần có khả năng hỗ trợ sinh viên đăng ký môn học và quản lý các bản ghi đăng ký theo từng kỳ hoặc từng đợt học.

Các chức năng điển hình:
- đăng ký học phần
- hủy đăng ký học phần
- kiểm tra trùng đăng ký
- theo dõi danh sách môn đã đăng ký
- theo dõi danh sách sinh viên trong từng học phần

---

### 3.5. Quản lý điểm và kết quả học tập
Hệ thống cần hỗ trợ ghi nhận, cập nhật và theo dõi kết quả học tập của sinh viên.

Các chức năng điển hình:
- nhập điểm
- cập nhật điểm
- theo dõi điểm theo môn học
- tính kết quả học tập cơ bản
- tính GPA ở mức cơ bản
- xem bảng điểm hoặc kết quả tổng quan

---

## 4. Các năng lực nghiệp vụ mở rộng

### 4.1. Quản lý thời khóa biểu
Hệ thống có thể mở rộng để quản lý lịch học, ca học, thời gian học và các thông tin liên quan đến việc tổ chức học tập theo thời gian.

Các chức năng điển hình:
- xem thời khóa biểu
- quản lý lịch học theo môn hoặc theo lớp
- theo dõi thông tin thời gian học

---

### 4.2. Quản lý điều kiện tiên quyết
Hệ thống có thể hỗ trợ thiết lập các ràng buộc học vụ giữa các môn học.

Các chức năng điển hình:
- xác định môn học tiên quyết
- kiểm tra điều kiện học trước khi đăng ký
- hỗ trợ các rule học vụ liên quan đến prerequisite

---

### 4.3. Quản lý điểm danh
Hệ thống có thể hỗ trợ theo dõi việc tham gia học tập của sinh viên.

Các chức năng điển hình:
- ghi nhận điểm danh
- theo dõi số buổi có mặt / vắng mặt
- hỗ trợ quản lý quy tắc nghỉ học ở mức cơ bản

---

### 4.4. Quản lý chương trình đào tạo và cấu trúc học tập
Trong giai đoạn mở rộng hơn, hệ thống có thể hỗ trợ mô hình hóa sâu hơn về tổ chức đào tạo.

Các chức năng điển hình:
- quản lý khoa / ngành / lớp
- quản lý chương trình đào tạo
- phân nhóm môn bắt buộc / tự chọn
- theo dõi tín chỉ tích lũy

---

## 5. Các năng lực nghiệp vụ hỗ trợ vận hành

### 5.1. Quản lý học phí và tài chính liên quan
Hệ thống cần có khả năng hỗ trợ các nghiệp vụ tài chính cơ bản gắn với sinh viên.

Các chức năng điển hình:
- tạo và quản lý học phí
- quản lý hóa đơn
- theo dõi trạng thái thanh toán
- lưu lịch sử giao dịch
- quản lý các khoản phí khác ngoài học phí

---

### 5.2. Quản lý học bổng
Hệ thống có thể hỗ trợ theo dõi các hình thức hỗ trợ tài chính dành cho sinh viên.

Các chức năng điển hình:
- quản lý loại học bổng
- theo dõi sinh viên được nhận học bổng
- quản lý thông tin hỗ trợ tài chính ở mức cơ bản

---

### 5.3. Quản lý đơn từ sinh viên
Hệ thống có thể hỗ trợ các yêu cầu hành chính phát sinh trong quá trình học tập.

Các chức năng điển hình:
- gửi đơn từ
- theo dõi trạng thái xử lý
- lưu nội dung yêu cầu
- hỗ trợ các yêu cầu học vụ hoặc hành chính cơ bản

---

### 5.4. Quản lý quy trình phê duyệt
Hệ thống có thể hỗ trợ các capability liên quan đến approval workflow.

Các chức năng điển hình:
- duyệt đơn từ
- duyệt nội dung
- duyệt một số yêu cầu nghiệp vụ theo trạng thái
- theo dõi lịch sử phê duyệt cơ bản

---

## 6. Các năng lực nghiệp vụ public-facing

### 6.1. Quản lý thông báo, tin tức và sự kiện
Hệ thống cần có khả năng hỗ trợ việc tạo, quản lý và hiển thị các nội dung thông tin phục vụ người dùng nội bộ và bên ngoài.

Các chức năng điển hình:
- đăng thông báo
- đăng tin tức
- đăng sự kiện
- quản lý nội dung hiển thị

---

### 6.2. Cung cấp cổng thông tin công khai
Hệ thống có thể có một phần public portal dành cho người dùng chưa đăng nhập.

Các chức năng điển hình:
- hiển thị thông tin giới thiệu trường
- hiển thị thông báo và sự kiện
- hiển thị nội dung tuyển sinh
- hiển thị FAQ hoặc biểu mẫu / tài liệu công khai

---

### 6.3. Quản lý tài liệu và biểu mẫu
Hệ thống có thể hỗ trợ lưu trữ và cung cấp các tài liệu hoặc biểu mẫu cần thiết cho sinh viên và người dùng bên ngoài.

Các chức năng điển hình:
- quản lý biểu mẫu
- quản lý tài liệu
- hiển thị hoặc tải xuống tài liệu theo quyền phù hợp

---

## 7. Các năng lực nghiệp vụ quản trị và theo dõi

### 7.1. Audit log và theo dõi hoạt động
Hệ thống có thể hỗ trợ khả năng ghi nhận và theo dõi các hành động quan trọng của người dùng hoặc các thay đổi quan trọng trong nghiệp vụ.

Các chức năng điển hình:
- ghi nhận hành động quan trọng
- tra cứu lịch sử thao tác
- hỗ trợ theo dõi thay đổi ở mức quản trị

---

### 7.2. Dashboard và báo cáo
Hệ thống có thể hỗ trợ cung cấp góc nhìn tổng quan cho người quản lý và các nhóm người dùng phù hợp.

Các chức năng điển hình:
- thống kê số lượng sinh viên
- thống kê môn học và đăng ký học phần
- theo dõi trạng thái học phí
- xem báo cáo học tập
- hiển thị dashboard theo vai trò

---

### 7.3. Quản lý media và file upload
Trong các giai đoạn mở rộng, hệ thống có thể hỗ trợ lưu trữ hoặc liên kết các loại tệp phục vụ nội dung và vận hành.

Các chức năng điển hình:
- upload hình ảnh cho bài viết hoặc sự kiện
- lưu file đính kèm
- quản lý media phục vụ public portal hoặc quy trình nội bộ

---

## 8. Mối quan hệ giữa các nhóm capability

Các capability trong hệ thống không tồn tại độc lập hoàn toàn mà có quan hệ chặt chẽ với nhau.

- **Quản lý tài khoản và phân quyền** là capability nền tảng, ảnh hưởng đến hầu hết các capability khác.
- **Quản lý sinh viên**, **quản lý môn học**, **đăng ký học phần** và **quản lý điểm** tạo thành lõi học vụ của hệ thống.
- **Quản lý thời khóa biểu**, **điều kiện tiên quyết** và **điểm danh** là các capability mở rộng gắn trực tiếp với lõi học vụ.
- **Quản lý học phí**, **học bổng**, **đơn từ** và **approval workflow** là các capability hỗ trợ vận hành có liên hệ chặt với hồ sơ sinh viên.
- **Thông báo**, **tin tức**, **sự kiện** và **public portal** phục vụ cả nhu cầu nội bộ lẫn người dùng bên ngoài.
- **Audit log**, **dashboard** và **báo cáo** là các capability quản trị, giúp theo dõi và khai thác dữ liệu từ nhiều capability khác.

Việc nhận diện rõ mối quan hệ này là cơ sở quan trọng để phân tích domain và tách service hợp lý ở các bước kiến trúc tiếp theo.

---

## 9. Kết luận

Hệ thống Quản lý Sinh viên không chỉ là tập hợp của các chức năng CRUD rời rạc mà là một tập hợp các năng lực nghiệp vụ có liên kết với nhau, trải từ học vụ cốt lõi, học vụ mở rộng, tài chính, hành chính, nội dung công khai cho đến quản trị và theo dõi hệ thống.

Việc xác định rõ các business capabilities giúp dự án có nền tảng tốt hơn cho việc phân chia domain, xác định phạm vi từng service và thiết kế kiến trúc phù hợp trong các bước tiếp theo.