# Scope V1

## 1. Mục đích của tài liệu

Tài liệu này xác định **phạm vi triển khai của Version 1** cho hệ thống Quản lý Sinh viên theo kiến trúc Microservices. Mục tiêu của tài liệu là làm rõ những gì sẽ được thực hiện trong giai đoạn đầu, những gì chưa nằm trong phạm vi hiện tại, và tiêu chí nào được dùng để xem Version 1 là đã hoàn thành.

Version 1 đóng vai trò là **nền móng học vụ cốt lõi** của toàn hệ thống. Vì vậy, phạm vi của phiên bản này được lựa chọn theo hướng:
- đủ nhỏ để khả thi
- đủ sâu để có giá trị học tập
- đủ rõ để làm nền cho các phiên bản sau

---

## 2. Mục tiêu của Version 1

Version 1 tập trung vào việc xây dựng phần lõi của hệ thống học vụ, bao gồm các capability nền tảng nhất để hệ thống có thể hoạt động đầu cuối ở mức cơ bản.

Các mục tiêu chính của Version 1 bao gồm:

- xây dựng nền tảng backend chính bằng **C# / ASP.NET Core**
- thiết kế database cho các domain cốt lõi
- xây dựng API cơ bản cho các nghiệp vụ trọng tâm
- xác định rõ domain boundary giữa các service chính
- triển khai các business rules cốt lõi liên quan đến sinh viên, môn học, đăng ký học phần và điểm số
- tạo tiền đề để mở rộng sang các nghiệp vụ nâng cao hơn ở các version sau

Version 1 không nhằm mục tiêu bao phủ mọi bài toán thực tế của một trường học, mà tập trung vào việc hoàn thiện một lõi học vụ vững chắc.

---

## 3. Phạm vi trong Version 1

## 3.1. Quản lý tài khoản và xác thực cơ bản
Version 1 bao gồm phần nền tảng để người dùng có thể đăng nhập và hệ thống có thể phân biệt vai trò cơ bản giữa các nhóm người dùng.

Trong phạm vi này, hệ thống hỗ trợ:
- tạo tài khoản cơ bản
- đăng nhập
- phân biệt vai trò cơ bản như Admin, Teacher, Student
- kiểm soát truy cập ở mức role-based cơ bản

Mục tiêu của phần này là tạo nền tảng cho các capability còn lại, không đi quá sâu vào authorization nâng cao.

---

## 3.2. Quản lý sinh viên
Version 1 bao gồm các chức năng cốt lõi để quản lý hồ sơ sinh viên.

Trong phạm vi này, hệ thống hỗ trợ:
- tạo sinh viên
- cập nhật thông tin sinh viên
- xem danh sách sinh viên
- xem chi tiết sinh viên
- quản lý trạng thái học tập cơ bản của sinh viên

Mục tiêu là đảm bảo có thể quản lý tập trung hồ sơ sinh viên làm nền cho các nghiệp vụ học vụ khác.

---

## 3.3. Quản lý môn học
Version 1 bao gồm các chức năng cơ bản liên quan đến môn học.

Trong phạm vi này, hệ thống hỗ trợ:
- tạo môn học
- cập nhật môn học
- xem danh sách môn học
- xem chi tiết môn học
- quản lý các thông tin cơ bản như mã môn, tên môn, số tín chỉ, trạng thái

Mục tiêu là hình thành danh mục môn học đủ dùng cho nghiệp vụ đăng ký học phần và nhập điểm.

---

## 3.4. Quản lý đăng ký học phần
Version 1 bao gồm phần quan trọng nhất của lõi học vụ: sinh viên đăng ký môn học.

Trong phạm vi này, hệ thống hỗ trợ:
- đăng ký học phần
- hủy đăng ký học phần trong phạm vi rule cho phép
- xem danh sách học phần đã đăng ký của sinh viên
- xem danh sách sinh viên trong một học phần

Các business rules cốt lõi cần được áp dụng:
- không đăng ký trùng cùng một môn trong cùng một học kỳ
- chỉ sinh viên ở trạng thái hợp lệ mới được đăng ký
- có thể áp dụng giới hạn cơ bản về số tín chỉ nếu được chốt trong giai đoạn triển khai

---

## 3.5. Quản lý điểm và kết quả học tập cơ bản
Version 1 bao gồm phần nhập điểm và xem kết quả học tập ở mức nền tảng.

Trong phạm vi này, hệ thống hỗ trợ:
- nhập điểm
- cập nhật điểm
- xem điểm theo sinh viên hoặc theo học phần
- tính điểm trung bình môn
- tính GPA cơ bản
- hiển thị kết quả học tập cơ bản

Các business rules cốt lõi cần được áp dụng:
- chỉ sinh viên đã đăng ký học phần mới có điểm
- chỉ role phù hợp mới được nhập điểm
- điểm phải nằm trong khoảng hợp lệ
- GPA được tính theo quy tắc xác định trước

---

## 4. Các service hoặc domain chính trong Version 1

Để giữ Version 1 rõ ràng và khả thi, hệ thống tập trung vào các domain hoặc service chính sau:

### 4.1. Identity Service
Phụ trách:
- tài khoản
- đăng nhập
- vai trò cơ bản

### 4.2. Student Service
Phụ trách:
- hồ sơ sinh viên
- dữ liệu sinh viên
- trạng thái sinh viên

### 4.3. Course Service
Phụ trách:
- danh mục môn học
- dữ liệu môn học

### 4.4. Enrollment Service
Phụ trách:
- đăng ký học phần
- hủy đăng ký
- điểm
- GPA cơ bản
- kết quả học tập cơ bản

Version 1 ưu tiên phân tách rõ bốn phần này để làm nền cho kiến trúc microservices.

---

## 5. Các business rules ưu tiên trong Version 1

Version 1 không cần triển khai toàn bộ business rules của hệ thống, nhưng phải bao phủ các rule cốt lõi nhất.

Các rule ưu tiên gồm:

- mỗi sinh viên có mã sinh viên duy nhất
- mỗi môn học có mã môn duy nhất
- mỗi tài khoản có thông tin định danh hợp lệ
- sinh viên không được đăng ký trùng cùng một môn trong cùng một học kỳ
- chỉ sinh viên có trạng thái học tập hợp lệ mới được đăng ký học phần
- chỉ bản ghi đăng ký học phần hợp lệ mới được nhập điểm
- chỉ role phù hợp mới được nhập hoặc cập nhật điểm
- điểm phải thuộc khoảng giá trị hợp lệ
- GPA cơ bản phải được tính đúng theo công thức hoặc bảng quy đổi đã chốt

Nếu cần đơn giản hóa để giữ tiến độ, Version 1 có thể chỉ triển khai phần rule bắt buộc nhất và để các rule nâng cao sang version sau.

---

## 6. Những gì nằm ngoài phạm vi Version 1

Để tránh phình scope quá sớm, các phần sau **không nằm trong Version 1**:

### 6.1. Học vụ mở rộng
- thời khóa biểu
- điều kiện tiên quyết
- điểm danh
- chương trình đào tạo nâng cao
- quản lý khoa / ngành / lớp ở mức sâu

### 6.2. Tài chính và thanh toán
- học phí
- hóa đơn
- thanh toán
- lịch sử giao dịch
- học bổng
- các loại phí khác

### 6.3. Hành chính sinh viên
- đơn từ sinh viên
- approval workflow
- quy trình xử lý yêu cầu hành chính

### 6.4. Nội dung và public portal
- tin tức
- thông báo
- sự kiện
- phần public cho Guest
- biểu mẫu / tài liệu công khai

### 6.5. Quản trị và theo dõi nâng cao
- audit log
- dashboard
- báo cáo nâng cao
- media / file upload
- phân quyền chi tiết nâng cao

### 6.6. Kỹ thuật nâng cao
- Node.js service
- giao tiếp bất đồng bộ qua message broker
- realtime features
- cache
- monitoring nâng cao
- CI/CD đầy đủ
- kiến trúc production-ready hoàn chỉnh

Những phần này vẫn rất quan trọng, nhưng sẽ được để cho các version tiếp theo để tránh làm Version 1 quá tải.

---

## 7. Các giả định và đơn giản hóa trong Version 1

Để đảm bảo khả thi, Version 1 chấp nhận một số giả định và đơn giản hóa:

- phân quyền chỉ ở mức role-based cơ bản
- không cần approval workflow
- không cần payment workflow
- GPA chỉ tính ở mức cơ bản
- không xử lý toàn bộ các tình huống học vụ phức tạp
- chưa cần tích hợp public portal
- chưa cần mô hình hóa toàn bộ cơ cấu tổ chức của trường

Các đơn giản hóa này là có chủ đích để giữ cho Version 1 tập trung đúng vào phần lõi.

---

## 8. Tiêu chí hoàn thành Version 1

Version 1 được xem là hoàn thành khi đáp ứng các tiêu chí sau:

### 8.1. Về chức năng
- có thể đăng nhập bằng tài khoản hợp lệ
- có thể quản lý sinh viên
- có thể quản lý môn học
- có thể đăng ký học phần
- có thể nhập và xem điểm
- có thể tính và hiển thị GPA cơ bản

### 8.2. Về business rules
- các rule cốt lõi được áp dụng nhất quán
- không cho phép đăng ký trùng
- không cho phép nhập điểm cho bản ghi không hợp lệ
- dữ liệu chính được kiểm soát bằng các ràng buộc cần thiết

### 8.3. Về kỹ thuật
- các service chính được phân tách rõ
- database cho các domain cốt lõi được thiết kế rõ ràng
- API cơ bản hoạt động được đầu cuối
- code có cấu trúc đủ rõ để tiếp tục mở rộng

### 8.4. Về định hướng mở rộng
- kiến trúc không chặn khả năng phát triển sang Version 2, 3, 4
- domain boundary đủ rõ để không phải đập đi làm lại toàn bộ khi mở rộng

---

## 9. Lý do lựa chọn phạm vi này

Phạm vi của Version 1 được lựa chọn theo nguyên tắc:
- ưu tiên **lõi học vụ**
- ưu tiên **những capability có giá trị học tập cao**
- ưu tiên **những phần làm nền cho nhiều domain khác**
- tránh ôm quá nhiều nghiệp vụ thực tế ngay từ đầu

Việc tập trung vào Identity, Student, Course và Enrollment giúp:
- dự án sớm có một skeleton rõ ràng
- việc thiết kế database đơn giản hơn
- việc phân tích business rules dễ kiểm soát hơn
- kiến trúc microservices được hình thành từ những domain dễ nhìn thấy nhất

---

## 10. Kết luận

Version 1 của hệ thống Quản lý Sinh viên tập trung vào việc xây dựng một lõi học vụ rõ ràng, khả thi và đủ chiều sâu để làm nền cho các phiên bản sau. Phạm vi của phiên bản này bao gồm xác thực cơ bản, quản lý sinh viên, quản lý môn học, đăng ký học phần, nhập điểm và kết quả học tập cơ bản.

Việc giới hạn phạm vi một cách có chủ đích giúp dự án tránh bị phình quá sớm, đồng thời tạo nền tảng tốt để tiếp tục mở rộng sang các mảng học vụ nâng cao, tài chính, nội dung public, quản trị và các thành phần kỹ thuật phức tạp hơn trong các giai đoạn tiếp theo.