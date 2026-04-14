# Project Overview

## 1. Giới thiệu dự án

Dự án **Hệ thống Quản lý Sinh viên theo kiến trúc Microservices** được xây dựng nhằm mô phỏng một hệ thống quản lý học vụ và vận hành trong môi trường trường học, học viện hoặc cơ sở giáo dục. Hệ thống không chỉ tập trung vào các nghiệp vụ học vụ cốt lõi như quản lý sinh viên, môn học, đăng ký học phần và điểm số, mà còn hướng tới các bài toán thực tế hơn như thời khóa biểu, học phí, thanh toán, thông báo, sự kiện, nội dung công khai, đơn từ sinh viên và các chức năng quản trị phục vụ vận hành.

Mục tiêu của dự án không chỉ là xây dựng một ứng dụng có thể hoạt động, mà còn là cơ hội để áp dụng một cách có hệ thống các kiến thức về **C#**, **SQL**, **cấu trúc dữ liệu và giải thuật (DSA)**, **thiết kế hệ thống (System Design)** và **Microservices** trong một bài toán thực tế, có tính mở rộng và có thể phát triển theo nhiều giai đoạn.

---

## 2. Bài toán cần giải quyết

Trong môi trường quản lý sinh viên, dữ liệu và nghiệp vụ không chỉ dừng lại ở việc lưu hồ sơ sinh viên. Một hệ thống thực tế thường liên quan đến nhiều nhóm bài toán khác nhau như:

- quản lý tài khoản và quyền truy cập
- quản lý hồ sơ sinh viên
- quản lý môn học và đăng ký học phần
- quản lý điểm và kết quả học tập
- quản lý thời khóa biểu
- quản lý điều kiện tiên quyết của môn học
- quản lý học phí và trạng thái thanh toán
- quản lý học bổng và các loại phí liên quan
- xử lý đơn từ sinh viên
- đăng tải thông báo, tin tức và sự kiện
- cung cấp thông tin công khai cho học sinh hoặc phụ huynh đang tìm hiểu về trường
- theo dõi hoạt động hệ thống, audit log và báo cáo quản trị

Nếu toàn bộ các phần này bị dồn vào một khối duy nhất ngay từ đầu, hệ thống sẽ nhanh chóng trở nên khó bảo trì, khó mở rộng và khó kiểm soát ranh giới giữa các nhóm nghiệp vụ. Vì vậy, dự án này hướng đến việc thiết kế hệ thống theo tư duy phân tách domain và microservices, sao cho mỗi nhóm nghiệp vụ có trách nhiệm rõ ràng và có thể phát triển độc lập theo thời gian.

---

## 3. Mục tiêu của dự án

Các mục tiêu chính của dự án bao gồm:

- Xây dựng một hệ thống quản lý sinh viên có kiến trúc rõ ràng, dễ hiểu và dễ mở rộng.
- Áp dụng mô hình **Microservices** ở mức phù hợp với một dự án nhỏ nhưng vẫn giữ đúng tinh thần phân tách domain và trách nhiệm.
- Thực hành phát triển backend bằng **C# / ASP.NET Core** như nền tảng chính cho các service cốt lõi.
- Thực hành thiết kế và triển khai cơ sở dữ liệu bằng **SQL Server**, bao gồm thiết kế bảng, quan hệ, chỉ mục, stored procedure, trigger, subquery, CTE và các kỹ thuật tối ưu truy vấn.
- Áp dụng và rèn luyện tư duy **DSA (Data Structures and Algorithms)** thông qua các bài toán thực tế như tìm kiếm, lọc dữ liệu, kiểm tra trùng lặp, sắp xếp, xếp hạng, thống kê, quản lý điều kiện tiên quyết, xử lý waiting list và tối ưu thao tác trên dữ liệu.
- Thực hành **System Design** thông qua việc phân tích business drivers, phân chia service, thiết kế giao tiếp giữa các service, tổ chức dữ liệu theo từng domain và chuẩn bị cho khả năng mở rộng về sau.
- Tạo ra một nền tảng có thể tiếp tục nâng cấp thêm các thành phần như API Gateway, message broker, notification, audit log, dashboard, monitoring và deployment bằng Docker.
- Mở ra khả năng áp dụng thêm **Node.js** ở một số service phụ trợ, service tích hợp hoặc public-facing service trong các giai đoạn sau, nhằm thực hành tư duy **polyglot microservices** một cách có kiểm soát.

---

## 4. Định hướng giải pháp tổng quát

Hệ thống được định hướng phát triển theo kiến trúc **Microservices**, trong đó mỗi service sẽ chịu trách nhiệm cho một nhóm nghiệp vụ riêng và sở hữu dữ liệu của mình. Ở mức tổng quát, hệ thống không chỉ xoay quanh các nghiệp vụ học vụ cơ bản mà còn hướng tới các nhu cầu gần với vận hành thực tế của một trường học.

Các nhóm chức năng định hướng bao gồm:

- **Quản lý tài khoản và phân quyền người dùng**
- **Quản lý thông tin sinh viên**
- **Quản lý môn học**
- **Quản lý đăng ký học phần**
- **Quản lý điểm và kết quả học tập**
- **Quản lý thời khóa biểu**
- **Quản lý điều kiện tiên quyết**
- **Quản lý học phí, hóa đơn và thanh toán**
- **Quản lý học bổng và các khoản phí liên quan**
- **Quản lý thông báo, tin tức, bài đăng và sự kiện**
- **Quản lý đơn từ và quy trình phê duyệt**
- **Quản lý điểm danh**
- **Cung cấp thông tin công khai cho người dùng bên ngoài hệ thống**
- **Theo dõi hoạt động hệ thống, audit log và báo cáo quản trị**

Một số định hướng mở rộng thực tế của hệ thống:

### 4.1. Nghiệp vụ học vụ cốt lõi
Đây là phần nền móng của toàn hệ thống, bao gồm:
- hồ sơ sinh viên
- môn học
- đăng ký học phần
- điểm số
- kết quả học tập

### 4.2. Nghiệp vụ học vụ mở rộng
Đây là phần giúp hệ thống tiến gần hơn tới môi trường trường học thực tế:
- thời khóa biểu
- điều kiện tiên quyết của môn học
- điểm danh
- các quy tắc học vụ nâng cao

### 4.3. Nghiệp vụ tài chính và hành chính sinh viên
Đây là phần phục vụ vận hành và tạo chiều sâu workflow:
- học phí
- các khoản phí khác
- hóa đơn
- thanh toán
- học bổng
- đơn từ sinh viên
- approval workflow

### 4.4. Nghiệp vụ nội dung và public portal
Ngoài khu vực nội bộ, hệ thống còn có thể có phần công khai phục vụ:
- học sinh vừa thi xong muốn tìm hiểu về trường
- phụ huynh xem thông tin cơ bản
- người dùng bên ngoài theo dõi thông báo, sự kiện, tin tức

Phần này có thể bao gồm:
- bài viết giới thiệu trường
- thông báo
- sự kiện
- FAQ
- biểu mẫu / tài liệu
- nội dung tuyển sinh

### 4.5. Định hướng công nghệ backend
Ở giai đoạn đầu, hệ thống ưu tiên sử dụng **C# / ASP.NET Core** làm nền tảng backend chính cho các domain cốt lõi như identity, student, course, enrollment và các nghiệp vụ chính khác.

Trong các giai đoạn mở rộng về sau, một số service phụ trợ hoặc public-facing service có thể được cân nhắc triển khai bằng **Node.js** nếu phù hợp với mục tiêu học tập và đặc điểm nghiệp vụ, ví dụ:
- notification service
- content / news / event service
- public portal support service
- realtime hoặc integration-oriented service

Việc áp dụng Node.js, nếu có, sẽ được thực hiện có chủ đích nhằm thực hành tư duy polyglot microservices, không làm ảnh hưởng đến tính ổn định và nhất quán của phần lõi hệ thống.

---

## 5. Đối tượng sử dụng chính

Hệ thống hướng tới nhiều nhóm người dùng với nhu cầu khác nhau:

### 5.1. Quản trị viên (Admin)
Là nhóm người dùng chịu trách nhiệm quản lý tổng thể hệ thống. Các nhiệm vụ chính có thể bao gồm:
- quản lý tài khoản
- phân quyền
- quản lý sinh viên
- quản lý môn học
- quản lý học vụ
- quản lý học phí
- quản lý bài đăng, thông báo, sự kiện
- theo dõi báo cáo và hoạt động hệ thống

### 5.2. Giảng viên (Teacher)
Là nhóm người dùng phục vụ các nghiệp vụ giảng dạy và đánh giá học tập:
- xem các môn học hoặc lớp học phần được phụ trách
- theo dõi danh sách sinh viên
- nhập và cập nhật điểm
- theo dõi thời khóa biểu giảng dạy
- quản lý điểm danh nếu được phân quyền

### 5.3. Sinh viên (Student)
Là nhóm người dùng chính trong các nghiệp vụ học vụ:
- xem hồ sơ cá nhân
- xem môn học
- đăng ký học phần
- theo dõi thời khóa biểu
- xem điểm
- xem học phí và trạng thái thanh toán
- gửi đơn từ
- nhận thông báo và cập nhật thông tin từ nhà trường

### 5.4. Khách (Guest)
Là nhóm người dùng chưa đăng nhập hoặc chưa thuộc hệ thống nội bộ, ví dụ:
- học sinh vừa hoàn thành kỳ thi và muốn tìm hiểu về trường
- phụ huynh tìm hiểu chương trình đào tạo
- người dùng bên ngoài muốn xem thông báo, tin tức hoặc sự kiện

Nhóm này chủ yếu tương tác với phần thông tin công khai của hệ thống.

---

## 6. Phạm vi triển khai theo giai đoạn

Để giữ dự án có tính khả thi và tránh mở rộng quá sớm, hệ thống sẽ được phát triển theo nhiều giai đoạn.

### 6.1. Phiên bản 1 — Core Academic Management
Phiên bản đầu tiên tập trung vào các nghiệp vụ học vụ cốt lõi nhất để hình thành nền móng hệ thống:

- quản lý tài khoản và đăng nhập cơ bản
- phân quyền cơ bản
- quản lý thông tin sinh viên
- quản lý môn học
- đăng ký học phần
- nhập và xem điểm
- kết quả học tập cơ bản / GPA cơ bản

Mục tiêu của phiên bản này là:
- hoàn thiện khung kiến trúc ban đầu
- xác định rõ boundary giữa các domain cốt lõi
- thiết kế database cho các service chính
- xây dựng API cơ bản có thể chạy được đầu cuối
- tạo nền dữ liệu và logic đủ mạnh để mở rộng sang các domain khác ở các phiên bản sau

### 6.2. Phiên bản 2 — Academic Operations & Public Information
Sau khi phần lõi học vụ hoàn thành, hệ thống sẽ mở rộng sang các nghiệp vụ học vụ thực tế hơn và phần thông tin công khai:

- thời khóa biểu
- điều kiện tiên quyết của môn học
- thông báo
- tin tức
- sự kiện
- nội dung public cho Guest
- biểu mẫu / tài liệu cơ bản

Mục tiêu của phiên bản này là:
- tăng độ thực tế của hệ thống
- bổ sung public-facing features
- tạo cầu nối giữa hệ thống nội bộ và người dùng bên ngoài
- mở rộng nghiệp vụ học vụ vượt ra ngoài CRUD cơ bản

### 6.3. Phiên bản 3 — Finance & Student Administrative Workflows
Sau khi đã có nền học vụ và phần public, hệ thống sẽ mở rộng sang các workflow tài chính và hành chính sinh viên:

- học phí
- các loại phí khác
- hóa đơn
- thanh toán
- lịch sử giao dịch
- học bổng
- đơn từ sinh viên
- approval workflow cơ bản

Mục tiêu của phiên bản này là:
- tăng độ phức tạp nghiệp vụ theo hướng thực tế
- thực hành payment workflow
- xử lý transaction, trạng thái và lịch sử giao dịch
- mở rộng sang các nghiệp vụ có quy trình duyệt

### 6.4. Phiên bản 4 — Monitoring, Governance & Advanced Management
Sau khi các nghiệp vụ chính đã hình thành đầy đủ, hệ thống sẽ mở rộng sang các thành phần phục vụ quản trị và tối ưu vận hành:

- điểm danh
- audit log
- dashboard
- báo cáo nâng cao
- thông báo theo đối tượng
- media / file upload
- phân quyền sâu hơn
- workflow quản trị nâng cao

Mục tiêu của phiên bản này là:
- tăng khả năng giám sát và quản trị hệ thống
- bổ sung reporting phục vụ quản lý
- giúp hệ thống tiến gần hơn đến production thinking
- làm giàu dữ liệu để hỗ trợ các quyết định vận hành

### 6.5. Phiên bản mở rộng công nghệ
Ở các giai đoạn mở rộng hơn, dự án có thể thử nghiệm thêm:
- Node.js cho một số service phụ trợ hoặc service public-facing
- giao tiếp bất đồng bộ qua message broker
- realtime communication nếu phát sinh nhu cầu phù hợp
- tích hợp nhiều công nghệ khác nhau trong một kiến trúc có kiểm soát

Mục tiêu của giai đoạn này là:
- mở rộng trải nghiệm thực hành microservices
- tiếp cận mô hình polyglot architecture ở mức an toàn
- hiểu rõ hơn cách lựa chọn công nghệ theo đặc điểm domain thay vì dùng một công nghệ cho mọi bài toán

---

## 7. Giá trị học tập và định hướng phát triển dài hạn

Dự án này đóng vai trò như một bài thực hành tổng hợp, giúp kết nối nhiều mảng kiến thức thành một hệ thống thống nhất thay vì học rời rạc từng phần.

### 7.1. Giá trị học tập cốt lõi
Thông qua dự án, quá trình triển khai sẽ giúp củng cố:
- tư duy thiết kế domain
- tư duy chia service hợp lý
- khả năng thiết kế cơ sở dữ liệu
- kỹ năng xây dựng API bằng C#
- cách tổ chức code có cấu trúc
- khả năng chuyển từ yêu cầu nghiệp vụ sang giải pháp kỹ thuật
- tư duy DSA gắn với bài toán thực tế thay vì chỉ giải bài độc lập

### 7.2. Định hướng phát triển kỹ thuật
Về lâu dài, hệ thống có thể được mở rộng thêm các thành phần kỹ thuật như:
- API Gateway
- giao tiếp bất đồng bộ qua message broker
- cache
- logging
- monitoring
- audit log
- retry và idempotency
- container hóa bằng Docker
- tự động hóa kiểm thử
- CI/CD pipeline

### 7.3. Định hướng phát triển nghiệp vụ
Ở góc độ nghiệp vụ, hệ thống có thể mở rộng thêm:
- chương trình đào tạo
- quản lý khoa / ngành / lớp
- prerequisite nâng cao
- thời khóa biểu nâng cao
- điểm danh nâng cao
- học bổng
- dashboard theo vai trò
- báo cáo học tập nâng cao
- nội dung tuyển sinh và portal public phong phú hơn

### 7.4. Định hướng phát triển theo hướng production
Nếu tiếp tục nâng cấp sâu hơn, dự án có thể được đẩy theo hướng production-ready:
- tách service rõ hơn
- quản lý cấu hình theo môi trường
- bảo mật tốt hơn
- giám sát hệ thống
- triển khai trên hạ tầng container
- tối ưu database và hiệu năng
- xây dựng chiến lược backup, recovery và observability

---

## 8. Kết luận

Hệ thống Quản lý Sinh viên theo kiến trúc Microservices là một dự án có quy mô vừa đủ để bắt đầu, nhưng cũng đủ chiều sâu để phát triển thành một bài thực hành nghiêm túc về backend, database, kiến trúc hệ thống, DSA và tư duy sản phẩm. Bằng cách bắt đầu từ lõi học vụ, sau đó mở rộng dần sang học vụ thực tế, nội dung public, tài chính, hành chính và cuối cùng là quản trị nâng cao, dự án có thể phản ánh gần hơn với nhu cầu của một hệ thống giáo dục thực tế, đồng thời tạo nền tảng tốt cho việc học và phát triển dài hạn.