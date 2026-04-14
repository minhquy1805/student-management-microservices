# Scope V3

## 1. Mục đích của tài liệu

Tài liệu này xác định **phạm vi triển khai của Version 3** cho hệ thống Quản lý Sinh viên theo kiến trúc Microservices. Nếu Version 1 tập trung vào lõi học vụ và Version 2 mở rộng sang học vụ thực tế hơn cùng với public information, thì Version 3 tập trung vào các nghiệp vụ có tính vận hành và giao dịch cao hơn, đặc biệt là:

- tài chính sinh viên
- học phí và thanh toán
- học bổng
- đơn từ sinh viên
- quy trình phê duyệt

Version 3 đánh dấu bước chuyển quan trọng của hệ thống từ một nền tảng học vụ mở rộng sang một hệ thống có khả năng xử lý **workflow thực tế**, **quản lý trạng thái nghiệp vụ**, và **giao dịch nhiều bước**.

---

## 2. Mục tiêu của Version 3

Version 3 được xây dựng với các mục tiêu chính sau:

- bổ sung các nghiệp vụ tài chính gắn với sinh viên
- thực hành payment workflow trong môi trường hệ thống quản lý giáo dục
- quản lý trạng thái học phí, hóa đơn và lịch sử giao dịch
- hỗ trợ các nghiệp vụ học bổng cơ bản
- bổ sung khả năng tạo và xử lý đơn từ sinh viên
- bắt đầu áp dụng approval workflow cho các nghiệp vụ có bước duyệt
- làm cho hệ thống gần hơn với môi trường vận hành thực tế của một trường học

Nếu Version 2 làm tăng bề rộng nghiệp vụ, thì Version 3 làm tăng **độ sâu của workflow**.

---

## 3. Điều kiện tiên quyết để bắt đầu Version 3

Version 3 chỉ nên được triển khai khi các nền tảng sau đã đủ ổn định:

- Version 1 đã hoàn thiện phần lõi học vụ
- Version 2 đã bổ sung public information và học vụ mở rộng ở mức cơ bản
- hệ thống đã có mô hình actor / role rõ ràng
- domain boundary giữa các phần cốt lõi đã đủ ổn định
- các business rules cơ bản về sinh viên, môn học, đăng ký và điểm đã được xác định rõ

Điều này đảm bảo rằng các workflow tài chính và hành chính không bị xây trên nền chưa chắc chắn.

---

## 4. Phạm vi trong Version 3

## 4.1. Quản lý học phí
Version 3 bổ sung khả năng quản lý học phí của sinh viên theo học kỳ hoặc theo nghiệp vụ học tập.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tạo học phí cho sinh viên
- xem danh sách học phí
- xem chi tiết học phí
- theo dõi học phí theo học kỳ
- theo dõi trạng thái thanh toán

Mục tiêu của phần này là tạo nền cho các capability tài chính khác như invoice, payment và scholarship.

---

## 4.2. Quản lý hóa đơn
Version 3 bổ sung khả năng tạo và quản lý hóa đơn liên quan đến học phí hoặc các khoản phí khác.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tạo hóa đơn
- xem hóa đơn
- quản lý tổng tiền phải trả
- liên kết hóa đơn với sinh viên và kỳ học hoặc loại phí
- theo dõi trạng thái hóa đơn

Mục tiêu của phần này là giúp hệ thống có cấu trúc tài chính rõ ràng hơn, thay vì chỉ lưu một trạng thái học phí đơn giản.

---

## 4.3. Quản lý thanh toán
Version 3 bổ sung payment workflow ở mức cơ bản đến trung bình.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- ghi nhận thanh toán
- cập nhật trạng thái thanh toán
- lưu lịch sử giao dịch
- liên kết giao dịch với hóa đơn
- quản lý trạng thái như unpaid, partially paid, paid, cancelled hoặc refunded

Ở giai đoạn đầu của Version 3, hệ thống có thể:
- bắt đầu bằng mock payment workflow nội bộ
- hoặc thiết kế domain đủ mở để sau này tích hợp payment gateway thật

Mục tiêu của phần này là giúp bạn va chạm với các bài toán:
- transaction flow
- state transition
- idempotency thinking
- history tracking

---

## 4.4. Quản lý các khoản phí khác ngoài học phí
Ngoài học phí chính, hệ thống có thể hỗ trợ các khoản phí liên quan khác.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- định nghĩa loại phí
- tạo khoản phí phát sinh
- theo dõi khoản phí theo sinh viên
- gộp hoặc tách khoản phí trong hóa đơn nếu cần

Ví dụ:
- phí thi lại
- phí học lại
- phí hành chính
- một số khoản thu khác trong phạm vi quản lý sinh viên

Mục tiêu là làm cho domain tài chính linh hoạt hơn và thực tế hơn.

---

## 4.5. Quản lý học bổng
Version 3 bổ sung khả năng theo dõi học bổng như một domain vận hành có liên hệ trực tiếp với kết quả học tập và tài chính.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- xác định điều kiện học bổng
- theo dõi sinh viên đủ điều kiện
- lưu kết quả xét học bổng
- liên kết học bổng với học kỳ hoặc đợt xét
- quản lý trạng thái xét duyệt cơ bản

Mục tiêu của phần này là gắn các business rules học tập với một workflow nghiệp vụ có ý nghĩa thực tế.

---

## 4.6. Quản lý đơn từ sinh viên
Version 3 bổ sung khả năng để sinh viên tạo các yêu cầu hành chính hoặc học vụ.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- tạo đơn từ
- xem danh sách đơn từ
- xem chi tiết đơn từ
- hủy đơn trong một số trường hợp
- theo dõi trạng thái xử lý

Ví dụ các loại đơn có thể hỗ trợ:
- xin xác nhận sinh viên
- xin nghỉ học
- xin bảo lưu
- yêu cầu học vụ cơ bản

Mục tiêu là đưa hệ thống vượt khỏi mô hình CRUD dữ liệu đơn thuần để đi vào workflow.

---

## 4.7. Approval workflow cơ bản
Version 3 bổ sung quy trình duyệt cho một số nghiệp vụ cụ thể.

Trong phạm vi này, hệ thống có thể hỗ trợ:
- chuyển trạng thái đơn từ
- phê duyệt hoặc từ chối đơn
- ghi nhận người xử lý
- ghi nhận thời điểm xử lý
- lưu lý do từ chối hoặc ghi chú xử lý nếu cần

Approval workflow trong Version 3 nên ở mức vừa đủ:
- rõ trạng thái
- rõ hành vi
- rõ quyền
- chưa cần nhiều cấp duyệt phức tạp

Mục tiêu là tạo nền cho các workflow có trạng thái và lịch sử xử lý.

---

## 5. Các service hoặc domain chính trong Version 3

Version 3 có thể mở rộng thêm các domain hoặc service sau:

### 5.1. Finance Service
Phụ trách:
- học phí
- hóa đơn
- giao dịch thanh toán
- các khoản phí khác

### 5.2. Scholarship Domain hoặc Academic Finance Support Domain
Phụ trách:
- điều kiện xét học bổng
- kết quả học bổng
- liên kết với kết quả học tập nếu cần

### 5.3. Student Request Service
Phụ trách:
- đơn từ sinh viên
- trạng thái đơn
- workflow phê duyệt cơ bản

Tùy cách tổ chức kiến trúc, một số domain có thể gộp hợp lý thay vì tách service quá sớm.

---

## 6. Các business rules ưu tiên trong Version 3

Version 3 cần ưu tiên các rule nghiệp vụ liên quan đến tài chính và workflow.

Các rule quan trọng bao gồm:

- mỗi học phí hoặc khoản phí phải có trạng thái rõ ràng
- mỗi hóa đơn phải gắn với sinh viên hợp lệ
- mỗi giao dịch thanh toán phải có lịch sử
- một hóa đơn chỉ được xem là hoàn tất khi số tiền thanh toán hợp lệ đạt ngưỡng yêu cầu
- sinh viên còn nợ học phí có thể bị hạn chế một số nghiệp vụ học vụ
- sinh viên chỉ được xét học bổng khi đạt ngưỡng GPA tối thiểu và không vi phạm các điều kiện loại trừ
- sinh viên chỉ được tạo đơn từ cho chính mình
- chỉ role phù hợp mới được phê duyệt hoặc từ chối đơn
- mọi approval quan trọng cần có trạng thái và lịch sử cơ bản

Những rule này làm cho Version 3 trở thành giai đoạn đầu tiên mà hệ thống có nhiều **stateful workflow** rõ rệt.

---

## 7. Những gì nằm ngoài phạm vi Version 3

Mặc dù Version 3 đã mở rộng đáng kể về độ sâu nghiệp vụ, nhưng vẫn **chưa bao gồm** một số phần sau:

### 7.1. Monitoring và governance nâng cao
- audit log đầy đủ
- dashboard nâng cao
- báo cáo phân tích sâu
- observability ở mức production

### 7.2. Học vụ nâng cao hơn nữa
- đánh giá đủ điều kiện tốt nghiệp
- học lại / cải thiện điểm ở mức phức tạp
- chương trình đào tạo đầy đủ
- các rule học vụ nhiều tầng

### 7.3. Approval workflow nâng cao
- nhiều cấp duyệt
- workflow động theo cấu hình
- escalation
- SLA xử lý

### 7.4. Payment integration nâng cao
- tích hợp gateway thật
- webhook processing
- reconciliation nâng cao
- xử lý dispute hoặc failure scenario phức tạp

### 7.5. Quản trị và báo cáo nâng cao
- dashboard đa vai trò phong phú
- báo cáo học vụ / tài chính chuyên sâu
- phân tích xu hướng và KPI vận hành

Những phần này nên được dành cho Version 4 hoặc các giai đoạn mở rộng sâu hơn.

---

## 8. Các giả định và đơn giản hóa trong Version 3

Để giữ Version 3 khả thi, hệ thống chấp nhận một số giả định:

- payment workflow có thể là mock hoặc internal workflow trước khi tích hợp cổng thanh toán thật
- approval workflow chỉ cần một cấp duyệt cơ bản
- học bổng chỉ cần xét theo một số điều kiện chính, chưa cần mô hình toàn bộ chính sách học bổng phức tạp
- chưa cần xử lý đầy đủ các trường hợp tranh chấp tài chính
- chưa cần dashboard tài chính nâng cao
- chưa cần automation phức tạp giữa nhiều workflow

Các đơn giản hóa này giúp Version 3 giữ được trọng tâm học tập mà không vượt quá khả năng triển khai.

---

## 9. Tiêu chí hoàn thành Version 3

Version 3 được xem là hoàn thành khi đáp ứng các tiêu chí sau:

### 9.1. Về chức năng
- có thể tạo và quản lý học phí
- có thể tạo và quản lý hóa đơn
- có thể ghi nhận thanh toán
- có thể lưu lịch sử giao dịch
- có thể quản lý học bổng cơ bản
- có thể tạo đơn từ sinh viên
- có thể xử lý approval workflow cơ bản

### 9.2. Về business rules
- trạng thái học phí, hóa đơn và thanh toán được quản lý nhất quán
- rule học bổng được áp dụng đúng ở mức đã xác định
- đơn từ có trạng thái rõ ràng
- chỉ người có quyền mới được duyệt workflow
- các thay đổi quan trọng trong workflow có lịch sử hoặc khả năng truy vết cơ bản

### 9.3. Về kỹ thuật
- domain tài chính được tách rõ khỏi lõi học vụ
- workflow hành chính không làm rối cấu trúc của các service cũ
- hệ thống vẫn giữ được khả năng mở rộng tiếp sang Version 4
- codebase và database đủ rõ để nâng cấp về sau

### 9.4. Về định hướng mở rộng
- đã tạo nền tảng để tiến tới audit log, dashboard, reporting và monitoring nâng cao
- đã tạo nền cho khả năng tích hợp payment gateway thật trong tương lai nếu muốn

---

## 10. Lý do lựa chọn phạm vi này

Phạm vi của Version 3 được lựa chọn theo nguyên tắc:
- sau khi đã có nền học vụ và public-facing capability, hệ thống nên đi vào các bài toán có chiều sâu workflow cao hơn
- tài chính và đơn từ là những domain rất thực tế trong môi trường trường học
- đây là giai đoạn phù hợp để học về state management, transaction logic, approval flow và payment thinking
- nếu làm các phần này quá sớm, hệ thống sẽ rất dễ bị quá tải ngay từ đầu
- nếu để quá muộn, hệ thống sẽ thiếu những bài toán thực tế có giá trị học tập cao

Version 3 vì vậy đóng vai trò là cầu nối giữa:
- hệ thống học vụ mở rộng
- và hệ thống vận hành thực tế có workflow nghiệp vụ sâu hơn

---

## 11. Kết luận

Version 3 của hệ thống Quản lý Sinh viên tập trung vào việc mở rộng hệ thống sang các domain tài chính và hành chính sinh viên, bao gồm học phí, hóa đơn, thanh toán, học bổng, đơn từ và approval workflow cơ bản.

Nếu Version 1 là phần xây nền và Version 2 là phần mở rộng bề rộng nghiệp vụ, thì Version 3 là giai đoạn tăng mạnh độ sâu workflow của hệ thống. Đây là bước quan trọng để dự án tiến gần hơn tới một môi trường vận hành thực tế, đồng thời tạo cơ hội rất tốt để thực hành các bài toán transaction, state transition, business rules và domain separation trong microservices.