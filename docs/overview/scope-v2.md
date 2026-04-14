# Scope V2

## 1. Mục đích của tài liệu

Tài liệu này xác định **phạm vi triển khai của Version 2** cho hệ thống Quản lý Sinh viên theo kiến trúc Microservices. Nếu Version 1 tập trung vào phần lõi học vụ cốt lõi, thì Version 2 đóng vai trò mở rộng hệ thống theo hướng gần hơn với môi trường vận hành thực tế của một trường học.

Version 2 tập trung vào hai nhóm mục tiêu chính:

- mở rộng nghiệp vụ học vụ vượt ra ngoài CRUD cơ bản
- bổ sung phần thông tin công khai và nội dung phục vụ người dùng bên ngoài

Mục tiêu của tài liệu là làm rõ những gì sẽ nằm trong Version 2, những gì vẫn chưa được triển khai ở giai đoạn này, và cách Version 2 kế thừa từ nền tảng đã được xây ở Version 1.

---

## 2. Mục tiêu của Version 2

Version 2 được xây dựng với các mục tiêu chính sau:

- mở rộng hệ thống từ lõi học vụ sang các nghiệp vụ học vụ thực tế hơn
- bổ sung các rule và workflow làm cho hệ thống gần với bài toán vận hành trường học hơn
- tạo ra khu vực nội dung và thông tin công khai dành cho Guest
- tách biệt rõ hơn giữa khu vực nội bộ và khu vực public
- tiếp tục củng cố tư duy domain separation và service boundaries
- chuẩn bị nền dữ liệu và capability cho các nghiệp vụ tài chính, hành chính và quản trị nâng cao ở các version sau

Nếu Version 1 là giai đoạn tạo nền, thì Version 2 là giai đoạn làm cho hệ thống “giống hệ thống thật hơn”.

---

## 3. Điều kiện tiên quyết để bắt đầu Version 2

Version 2 chỉ nên bắt đầu khi Version 1 đã hoàn thành ở mức cơ bản và ổn định, bao gồm:

- có cơ chế xác thực và role cơ bản
- có dữ liệu sinh viên
- có dữ liệu môn học
- có nghiệp vụ đăng ký học phần
- có nghiệp vụ điểm và kết quả học tập cơ bản
- có domain boundary rõ ràng giữa Identity, Student, Course và Enrollment

Điều này đảm bảo Version 2 không phải vá lỗi nền móng, mà là mở rộng có kiểm soát dựa trên phần lõi đã có.

---

## 4. Phạm vi trong Version 2

## 4.1. Quản lý thời khóa biểu
Version 2 bổ sung khả năng theo dõi và hiển thị lịch học, giúp hệ thống tiến gần hơn tới nhu cầu học tập thực tế.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tạo và quản lý thời khóa biểu cho môn học hoặc học phần
- xem thời khóa biểu theo sinh viên
- xem thời khóa biểu theo giảng viên
- xem thời khóa biểu theo học phần
- lưu các thông tin như ngày học, ca học, phòng học hoặc khung giờ học

Mục tiêu của phần này là kết nối dữ liệu học phần với yếu tố thời gian và tổ chức học tập.

---

## 4.2. Quản lý điều kiện tiên quyết của môn học
Version 2 bổ sung khả năng mô hình hóa rule prerequisite giữa các môn học.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- thiết lập môn tiên quyết cho một môn học
- kiểm tra điều kiện tiên quyết khi sinh viên đăng ký môn
- từ chối đăng ký nếu sinh viên chưa đạt điều kiện học trước

Mục tiêu của phần này là làm cho quy trình đăng ký học phần có chiều sâu nghiệp vụ hơn, đồng thời tạo cơ hội thực hành rule-based validation và tư duy DSA trong một bài toán thực tế.

---

## 4.3. Mở rộng rule học vụ
Version 2 có thể bổ sung một số rule học vụ thực tế hơn, gắn với dữ liệu đã có từ Version 1.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- giới hạn tín chỉ đăng ký theo học kỳ
- giới hạn tín chỉ đối với sinh viên bị cảnh báo học tập
- áp dụng trạng thái học vụ rõ hơn
- theo dõi điều kiện học vụ liên quan đến kết quả học tập

Mục tiêu của phần này là làm cho hệ thống không chỉ xử lý CRUD mà còn bắt đầu phản ánh logic học vụ thực tế.

---

## 4.4. Quản lý thông báo
Version 2 bổ sung khả năng tạo và hiển thị thông báo.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tạo thông báo
- cập nhật thông báo
- xuất bản hoặc ẩn thông báo
- hiển thị thông báo cho người dùng phù hợp
- phân biệt thông báo công khai và thông báo nội bộ ở mức cơ bản

Mục tiêu của phần này là tạo một dòng thông tin chính thức từ nhà trường đến người dùng.

---

## 4.5. Quản lý tin tức và bài viết
Version 2 bổ sung khả năng quản lý các nội dung dạng bài viết.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tạo bài viết
- cập nhật bài viết
- quản lý trạng thái bài viết như draft, published, archived
- hiển thị danh sách bài viết ở phần public hoặc nội bộ tùy cấu hình

Mục tiêu của phần này là xây dựng nền tảng content management cơ bản cho hệ thống.

---

## 4.6. Quản lý sự kiện
Version 2 bổ sung khả năng tạo và công bố sự kiện.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tạo sự kiện
- chỉnh sửa sự kiện
- công bố sự kiện
- hiển thị sự kiện ở khu vực public
- quản lý các thông tin cơ bản của sự kiện như tiêu đề, mô tả, thời gian, địa điểm

Mục tiêu của phần này là giúp hệ thống có thêm một capability rất gần với nhu cầu thực tế của trường học.

---

## 4.7. Public portal cho Guest
Version 2 bổ sung phần thông tin công khai dành cho người dùng chưa đăng nhập.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- hiển thị thông tin giới thiệu trường
- hiển thị tin tức
- hiển thị thông báo công khai
- hiển thị sự kiện
- hiển thị FAQ hoặc nội dung tuyển sinh ở mức cơ bản
- hiển thị biểu mẫu hoặc tài liệu công khai nếu có

Mục tiêu của phần này là tách biệt rõ giữa:
- khu vực nội bộ cho người dùng đã xác thực
- khu vực public cho Guest

Đây là bước quan trọng để hệ thống có thể phục vụ không chỉ người dùng nội bộ mà còn người dùng bên ngoài.

---

## 4.8. Quản lý tài liệu và biểu mẫu cơ bản
Version 2 có thể bổ sung khả năng quản lý biểu mẫu và tài liệu công khai hoặc nội bộ ở mức cơ bản.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tạo và lưu metadata của tài liệu
- phân loại tài liệu công khai và tài liệu nội bộ
- hiển thị hoặc tải xuống tài liệu phù hợp
- liên kết tài liệu với các bài viết, thông báo hoặc mục thông tin

Mục tiêu của phần này là tăng tính thực tế của public portal và content module.

---

## 5. Các service hoặc domain chính trong Version 2

Version 2 kế thừa các service từ Version 1 và có thể mở rộng thêm các domain hoặc service sau:

### 5.1. Schedule hoặc Academic Operations Service
Phụ trách:
- thời khóa biểu
- prerequisite
- rule học vụ mở rộng

### 5.2. Notification / Content Service
Phụ trách:
- thông báo
- tin tức
- bài viết
- sự kiện
- metadata nội dung

### 5.3. Public Portal Support Domain
Phụ trách:
- hiển thị dữ liệu public
- tách biệt nội dung public / internal
- phục vụ actor Guest

Tùy kiến trúc thực tế, các capability này có thể được tách thành service riêng hoặc nhóm lại một cách hợp lý để tránh chia service quá vụn.

---

## 6. Các business rules ưu tiên trong Version 2

Version 2 cần ưu tiên các rule liên quan đến phần học vụ mở rộng và nội dung public.

Các rule quan trọng bao gồm:

- sinh viên không được đăng ký môn nếu chưa thỏa prerequisite
- sinh viên có thể bị giới hạn số tín chỉ theo tình trạng học vụ
- chỉ nội dung ở trạng thái published mới được hiển thị công khai
- Guest chỉ được xem nội dung public
- nội dung internal không được xuất hiện trên public portal
- thời khóa biểu phải gắn với thực thể học phần hoặc lịch học hợp lệ
- sự kiện và thông báo phải có trạng thái rõ ràng trước khi công bố

Những rule này giúp Version 2 bước đầu có chiều sâu hơn cả về học vụ lẫn truyền thông thông tin.

---

## 7. Những gì nằm ngoài phạm vi Version 2

Mặc dù Version 2 mở rộng đáng kể so với Version 1, nhưng vẫn **chưa bao gồm** các phần sau:

### 7.1. Tài chính và thanh toán
- học phí
- hóa đơn
- thanh toán
- lịch sử giao dịch
- refund
- các loại phí khác

### 7.2. Hành chính sinh viên nâng cao
- đơn từ sinh viên
- approval workflow đầy đủ
- xử lý quy trình hành chính nhiều bước

### 7.3. Quản trị và theo dõi nâng cao
- audit log đầy đủ
- dashboard nâng cao
- báo cáo phân tích sâu
- monitoring nghiệp vụ nâng cao

### 7.4. Học vụ nâng cao hơn nữa
- học bổng
- cảnh báo học tập nâng cao
- tính toán điều kiện tốt nghiệp
- chương trình đào tạo đầy đủ
- xếp lớp hoặc xếp lịch phức tạp

### 7.5. Kỹ thuật nâng cao
- message broker
- event-driven processing phức tạp
- Node.js service thực tế
- realtime notification
- CI/CD hoàn chỉnh
- production-grade observability

Những phần này vẫn rất quan trọng, nhưng sẽ được dành cho Version 3 và Version 4.

---

## 8. Các giả định và đơn giản hóa trong Version 2

Để giữ Version 2 vẫn khả thi và không phình quá nhanh, hệ thống chấp nhận một số đơn giản hóa:

- thời khóa biểu chỉ cần ở mức quản lý lịch học cơ bản, chưa cần giải bài toán scheduling phức tạp
- prerequisite ở mức rule đơn giản giữa các môn học, chưa xử lý toàn bộ cây điều kiện phức tạp
- public portal chỉ cần phục vụ hiển thị thông tin, chưa cần CMS quá sâu
- chưa cần workflow duyệt nội dung nhiều bước
- chưa cần notification realtime
- chưa cần dashboard public hoặc analytics phức tạp

Các đơn giản hóa này giúp Version 2 tập trung đúng vào giá trị học tập và khả năng triển khai.

---

## 9. Tiêu chí hoàn thành Version 2

Version 2 được xem là hoàn thành khi đáp ứng các tiêu chí sau:

### 9.1. Về chức năng
- có thể quản lý và hiển thị thời khóa biểu cơ bản
- có thể áp dụng prerequisite khi đăng ký học phần
- có thể tạo và hiển thị thông báo
- có thể tạo và hiển thị tin tức / bài viết
- có thể tạo và hiển thị sự kiện
- có thể cung cấp khu vực public cho Guest

### 9.2. Về business rules
- prerequisite được kiểm tra đúng
- nội dung public và nội dung nội bộ được phân biệt rõ
- chỉ nội dung published mới được hiển thị công khai
- role phù hợp mới được tạo, sửa, xuất bản nội dung

### 9.3. Về kỹ thuật
- không phá vỡ kiến trúc của Version 1
- domain boundary vẫn rõ khi bổ sung capability mới
- dữ liệu public được tách rõ khỏi dữ liệu nội bộ
- codebase đủ sạch để tiếp tục mở rộng sang Version 3

### 9.4. Về định hướng mở rộng
- đã tạo được nền tảng để bước sang các domain tài chính và workflow hành chính
- public-facing model đủ rõ để sau này mở rộng thêm nội dung tuyển sinh, FAQ, tài liệu, media

---

## 10. Lý do lựa chọn phạm vi này

Phạm vi của Version 2 được lựa chọn theo nguyên tắc:
- mở rộng tự nhiên từ lõi học vụ đã có ở Version 1
- tăng độ thực tế nhưng chưa đi quá sâu vào transaction tài chính
- bổ sung public-facing capability để hệ thống phục vụ được cả người dùng bên ngoài
- tạo môi trường học tập tốt hơn cho domain modeling, validation rule, content management và separation between internal/public systems

Việc ưu tiên thời khóa biểu, prerequisite, thông báo, tin tức, sự kiện và public portal giúp hệ thống:
- giống môi trường trường học thật hơn
- mở rộng business breadth trước khi đi vào financial depth
- chuẩn bị một nền công khai phục vụ actor Guest

---

## 11. Kết luận

Version 2 của hệ thống Quản lý Sinh viên tập trung vào việc mở rộng phần lõi học vụ sang các capability thực tế hơn như thời khóa biểu và prerequisite, đồng thời bổ sung khu vực nội dung và public information cho người dùng bên ngoài.

Nếu Version 1 là phần xây nền, thì Version 2 là giai đoạn biến hệ thống từ một lõi học vụ cơ bản thành một hệ thống giáo dục có bề rộng nghiệp vụ rõ ràng hơn, có phân biệt nội bộ và public, và sẵn sàng tiến lên các domain phức tạp hơn như tài chính, workflow hành chính và quản trị nâng cao ở những giai đoạn tiếp theo.