# Scope V4

## 1. Mục đích của tài liệu

Tài liệu này xác định **phạm vi triển khai của Version 4** cho hệ thống Quản lý Sinh viên theo kiến trúc Microservices. Nếu Version 1 tập trung vào lõi học vụ, Version 2 mở rộng sang học vụ thực tế hơn và public information, Version 3 đi sâu vào tài chính và workflow hành chính, thì Version 4 tập trung vào việc làm cho hệ thống **trưởng thành hơn về quản trị, giám sát, báo cáo và năng lực vận hành**.

Version 4 là giai đoạn mà hệ thống bắt đầu chuyển từ “một hệ thống nghiệp vụ đã hoạt động” sang “một nền tảng có tư duy quản trị và production rõ ràng hơn”.

---

## 2. Mục tiêu của Version 4

Version 4 được xây dựng với các mục tiêu chính sau:

- bổ sung các capability phục vụ quản trị và theo dõi hệ thống
- tăng khả năng quan sát, truy vết và minh bạch vận hành
- cung cấp dashboard và reporting có giá trị cho các nhóm vai trò khác nhau
- hỗ trợ quản lý dữ liệu truyền thông hoặc file ở mức tốt hơn
- làm cho hệ thống gần hơn với tư duy production-ready
- chuẩn bị nền để có thể mở rộng thêm các kỹ thuật như monitoring, observability, automation hoặc governance sâu hơn

Nếu Version 3 làm tăng chiều sâu workflow, thì Version 4 làm tăng **năng lực quản trị và trưởng thành hệ thống**.

---

## 3. Điều kiện tiên quyết để bắt đầu Version 4

Version 4 chỉ nên bắt đầu khi các nền tảng trước đó đã đủ ổn định:

- Version 1 đã hoàn thiện lõi học vụ
- Version 2 đã có học vụ mở rộng và public-facing capability cơ bản
- Version 3 đã có các workflow tài chính và hành chính ở mức nền tảng
- domain boundary giữa các service đã tương đối rõ
- các business rules chính đã được xác định ổn định ở mức đủ dùng

Điều này đảm bảo rằng các capability quản trị và theo dõi được xây trên dữ liệu nghiệp vụ đã có ý nghĩa thực tế, thay vì xây quá sớm khi hệ thống chưa đủ độ dày.

---

## 4. Phạm vi trong Version 4

## 4.1. Audit log và truy vết hoạt động
Version 4 bổ sung khả năng ghi nhận và theo dõi các thao tác quan trọng trong hệ thống.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- ghi nhận hành động tạo, sửa, xóa dữ liệu quan trọng
- ghi nhận cập nhật điểm
- ghi nhận thay đổi trạng thái học phí, hóa đơn hoặc thanh toán
- ghi nhận thao tác phê duyệt hoặc từ chối workflow
- tra cứu lịch sử thao tác theo thời gian, actor hoặc loại hành động

Mục tiêu của phần này là tăng tính minh bạch, hỗ trợ kiểm tra và truy vết khi có thay đổi quan trọng trong nghiệp vụ.

---

## 4.2. Dashboard theo vai trò
Version 4 bổ sung khả năng hiển thị dữ liệu tổng quan dưới dạng dashboard phù hợp với từng nhóm người dùng.

Trong phạm vi này, hệ thống có thể hỗ trợ:

### Dashboard cho Admin
- tổng số sinh viên
- số môn học
- số học phần
- số đơn từ đang chờ xử lý
- số hóa đơn chưa thanh toán
- một số chỉ số tổng quan về hệ thống

### Dashboard cho Teacher
- số môn hoặc học phần đang phụ trách
- số sinh viên trong các học phần
- trạng thái nhập điểm
- lịch giảng dạy hoặc lịch liên quan

### Dashboard cho Student
- GPA hiện tại
- danh sách học phần đã đăng ký
- thời khóa biểu cơ bản
- học phí chưa thanh toán
- trạng thái đơn từ

Mục tiêu của phần này là giúp từng actor nhìn hệ thống theo góc nhìn phù hợp với vai trò của mình.

---

## 4.3. Báo cáo và thống kê nâng cao
Version 4 bổ sung khả năng tổng hợp dữ liệu thành các báo cáo có giá trị vận hành và quản lý.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- báo cáo số lượng sinh viên theo trạng thái
- báo cáo đăng ký học phần
- báo cáo kết quả học tập
- báo cáo học phí chưa thanh toán
- báo cáo hoạt động tài chính cơ bản
- báo cáo trạng thái đơn từ
- báo cáo nội dung hoặc hoạt động public nếu cần

Mục tiêu của phần này là biến dữ liệu vận hành thành thông tin có thể sử dụng cho quản lý và ra quyết định.

---

## 4.4. Quản lý media và file upload
Version 4 bổ sung khả năng quản lý file hoặc media phục vụ các nghiệp vụ nội dung và quy trình nội bộ.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- upload hình ảnh cho bài viết, sự kiện hoặc nội dung public
- lưu file đính kèm cho đơn từ hoặc nội dung nội bộ
- quản lý metadata của file
- liên kết file với thực thể nghiệp vụ phù hợp
- phân loại file public và file internal

Mục tiêu của phần này là làm cho content domain và administrative workflow thực tế hơn.

---

## 4.5. Thông báo theo đối tượng
Version 4 có thể mở rộng capability thông báo theo nhóm người nhận cụ thể.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- gửi thông báo đến toàn bộ sinh viên
- gửi thông báo theo khoa / ngành / lớp / học phần
- gửi thông báo theo vai trò
- phân biệt thông báo nội bộ và thông báo public

Mục tiêu của phần này là tăng tính cá nhân hóa và tính thực tế của communication workflow trong hệ thống.

---

## 4.6. Phân quyền chi tiết hơn
Version 4 bổ sung khả năng tổ chức quyền hạn sâu hơn so với role-based cơ bản.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tách thêm các role chuyên biệt như Finance Staff, Content Manager, Academic Staff
- phân quyền chi tiết hơn theo capability
- kiểm soát tốt hơn các nghiệp vụ nhạy cảm như tài chính, nội dung hoặc approval

Mục tiêu của phần này là giảm việc dồn quá nhiều quyền vào Admin và làm cho hệ thống gần hơn với mô hình vận hành thực tế.

---

## 4.7. Workflow quản trị nâng cao
Version 4 có thể mở rộng các quy trình phê duyệt hoặc vận hành từ Version 3 lên mức sâu hơn.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- nhiều trạng thái xử lý hơn
- lưu lịch sử xử lý chi tiết hơn
- hỗ trợ nhiều nhóm người duyệt
- phân tách rõ người tạo, người xử lý và người giám sát

Mục tiêu của phần này là làm cho hệ thống đủ khả năng phục vụ các quy trình nội bộ phức tạp hơn nếu cần.

---

## 5. Các service hoặc domain chính trong Version 4

Version 4 có thể mở rộng thêm các domain hoặc service sau:

### 5.1. Audit / Monitoring Support Domain
Phụ trách:
- audit log
- theo dõi hành động quan trọng
- tra cứu lịch sử thao tác

### 5.2. Reporting / Dashboard Domain
Phụ trách:
- dashboard
- thống kê
- báo cáo tổng hợp
- truy vấn read model phục vụ quản lý

### 5.3. Media / File Service
Phụ trách:
- upload file
- quản lý metadata file
- liên kết file với các domain nghiệp vụ

### 5.4. Advanced Authorization Support
Phụ trách:
- mở rộng phân quyền
- hỗ trợ role chuyên biệt hơn
- kiểm soát truy cập chi tiết hơn

Tùy mức độ cần thiết, một số phần có thể là service riêng hoặc module hỗ trợ trong cùng hệ thống.

---

## 6. Các business rules ưu tiên trong Version 4

Version 4 cần ưu tiên các rule liên quan đến quản trị, minh bạch và giám sát.

Các rule quan trọng bao gồm:

- các thao tác quan trọng phải có khả năng truy vết
- dashboard phải phản ánh đúng dữ liệu hợp lệ
- báo cáo chỉ được tính từ dữ liệu nghiệp vụ đã xác nhận hợp lệ
- file hoặc media phải được phân loại rõ giữa public và internal
- chỉ role phù hợp mới được xem dữ liệu audit hoặc báo cáo nhạy cảm
- thông báo theo đối tượng phải gửi đúng phạm vi người nhận
- các quyền quản trị nhạy cảm phải được phân bổ cẩn thận, không dồn hết vào một actor duy nhất nếu hệ thống đã mở rộng role

Những rule này giúp Version 4 đi vào chiều sâu quản trị thay vì chỉ bổ sung thêm chức năng đơn lẻ.

---

## 7. Những gì nằm ngoài phạm vi Version 4

Mặc dù Version 4 đã đi khá xa về mặt trưởng thành hệ thống, vẫn có một số phần chưa nhất thiết phải nằm trong phạm vi này:

### 7.1. Observability và monitoring ở mức production đầy đủ
- distributed tracing hoàn chỉnh
- alerting production-grade
- SLI / SLO / error budget
- incident automation

### 7.2. Hạ tầng triển khai nâng cao
- orchestration ở quy mô lớn
- auto-scaling production
- service mesh
- disaster recovery hoàn chỉnh

### 7.3. Workflow siêu phức tạp
- workflow động theo cấu hình
- rule engine tổng quát
- approval nhiều cấp theo ma trận phức tạp

### 7.4. AI / recommendation hoặc analytics nâng cao
- gợi ý môn học
- dự đoán cảnh báo học tập
- phân tích xu hướng bằng ML
- recommendation cho public portal

### 7.5. ERP mở rộng ngoài phạm vi sinh viên
- quản lý nhân sự
- bảng lương
- thư viện
- ký túc xá
- tài sản nội bộ
- thiết bị

Những phần này có thể là hướng rất dài hạn nếu dự án tiếp tục phát triển sâu hơn nữa.

---

## 8. Các giả định và đơn giản hóa trong Version 4

Để giữ Version 4 vẫn có tính khả thi, hệ thống chấp nhận một số đơn giản hóa:

- audit log ưu tiên các thao tác quan trọng nhất, không cần log mọi thứ ở mức quá chi tiết ngay từ đầu
- dashboard và báo cáo ưu tiên giá trị nghiệp vụ, chưa cần real-time hoàn toàn
- media/file upload chỉ cần đủ phục vụ nghiệp vụ nội dung và quy trình cơ bản
- phân quyền chi tiết hơn nhưng chưa cần đi vào chính sách quá phức tạp
- workflow quản trị nâng cao chỉ cần ở mức rõ ràng, chưa cần engine workflow tổng quát

Các giả định này giúp Version 4 giữ được trọng tâm mà không biến thành một dự án hạ tầng quá nặng.

---

## 9. Tiêu chí hoàn thành Version 4

Version 4 được xem là hoàn thành khi đáp ứng các tiêu chí sau:

### 9.1. Về chức năng
- có khả năng ghi nhận audit log cho các thao tác quan trọng
- có dashboard cơ bản theo vai trò
- có các báo cáo nghiệp vụ chính
- có khả năng upload và quản lý file / media cơ bản
- có thông báo theo đối tượng ở mức hợp lý
- có phân quyền chi tiết hơn so với Version 1

### 9.2. Về business rules
- các thao tác nhạy cảm có khả năng truy vết
- báo cáo và dashboard phản ánh dữ liệu hợp lệ
- nội dung public và internal tiếp tục được phân biệt rõ
- quyền truy cập dữ liệu quản trị nhạy cảm được kiểm soát tốt hơn

### 9.3. Về kỹ thuật
- hệ thống vẫn giữ được domain boundary rõ ràng
- các domain hỗ trợ quản trị không làm rối phần lõi nghiệp vụ
- khả năng mở rộng về sau vẫn được giữ
- codebase đủ rõ để tiến lên các hướng production hoặc advanced architecture nếu muốn

### 9.4. Về trưởng thành hệ thống
- hệ thống không chỉ xử lý nghiệp vụ mà còn có khả năng theo dõi chính mình
- dữ liệu có thể được khai thác cho quản lý
- hệ thống đã phản ánh được tư duy production ở mức nền tảng

---

## 10. Lý do lựa chọn phạm vi này

Phạm vi của Version 4 được lựa chọn theo nguyên tắc:
- chỉ bổ sung các capability quản trị khi dữ liệu nghiệp vụ đã đủ phong phú
- chỉ làm dashboard và báo cáo khi đã có đủ domain để tổng hợp dữ liệu có ý nghĩa
- chỉ làm audit khi hệ thống đã có những thao tác và workflow đủ quan trọng để truy vết
- chỉ làm phân quyền sâu hơn khi hệ thống bắt đầu có nhiều loại vai trò và dữ liệu nhạy cảm hơn

Version 4 vì vậy không phải là bước mở rộng tính năng kiểu ngẫu nhiên, mà là bước hoàn thiện hệ thống ở tầng quản trị và vận hành.

---

## 11. Kết luận

Version 4 của hệ thống Quản lý Sinh viên tập trung vào việc nâng cấp hệ thống theo hướng quản trị, giám sát và trưởng thành hơn về mặt vận hành. Các capability như audit log, dashboard, báo cáo, media management, phân quyền chi tiết hơn và workflow quản trị nâng cao sẽ giúp hệ thống tiến gần hơn tới một nền tảng thực tế và có tư duy production rõ ràng hơn.

Nếu Version 1 xây nền, Version 2 mở rộng bề rộng nghiệp vụ, Version 3 tăng chiều sâu workflow, thì Version 4 là giai đoạn giúp hệ thống có **năng lực tự theo dõi, tự giải thích và phục vụ quản lý tốt hơn**.