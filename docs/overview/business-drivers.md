# Business Drivers

## 1. Mục đích của tài liệu

Tài liệu này mô tả các **business drivers** chính của hệ thống Quản lý Sinh viên. Mục tiêu của tài liệu là xác định rõ những yếu tố nghiệp vụ, mục tiêu vận hành và định hướng phát triển nào đang thúc đẩy việc xây dựng hệ thống, từ đó làm cơ sở cho các quyết định về kiến trúc, phân chia domain, lựa chọn công nghệ và lộ trình triển khai.

Business drivers không mô tả chi tiết hệ thống làm gì, mà tập trung trả lời câu hỏi: **vì sao hệ thống này cần được xây dựng theo cách này, và điều gì là quan trọng nhất đối với thành công của hệ thống**.

---

## 2. Tổng quan về business drivers trong bối cảnh dự án

Trong một hệ thống quản lý sinh viên, business thường không diễn đạt nhu cầu bằng ngôn ngữ kỹ thuật. Thay vào đó, các nhu cầu thường xuất hiện dưới dạng các mục tiêu hoặc áp lực nghiệp vụ như:

- hệ thống phải dễ mở rộng
- quản lý phải rõ ràng hơn
- dữ liệu phải đáng tin cậy hơn
- người dùng phải thao tác thuận tiện hơn
- cần bổ sung thêm các nghiệp vụ thực tế như học phí, thanh toán, thông báo hoặc public portal
- hệ thống không nên bị rối khi mở rộng

Các nhu cầu này chính là những business drivers định hình toàn bộ hướng đi của dự án. Vì vậy, trước khi bàn về database, API hay microservices, cần xác định rõ các driver quan trọng nhất mà hệ thống phải phục vụ.

---

## 3. Các business drivers chính của dự án

## 3.1. Xây dựng một hệ thống quản lý sinh viên có cấu trúc rõ ràng và dễ mở rộng

Đây là driver quan trọng nhất của dự án. Hệ thống không được xây theo kiểu dồn toàn bộ logic vào một khối khó kiểm soát, mà phải có cấu trúc rõ ràng để khi số lượng nghiệp vụ tăng lên, hệ thống vẫn có thể mở rộng mà không cần phá bỏ nền tảng đã có.

Driver này xuất phát từ thực tế rằng bài toán quản lý sinh viên không chỉ có hồ sơ sinh viên, mà còn kéo theo các mảng như:
- môn học
- đăng ký học phần
- điểm số
- thời khóa biểu
- học phí
- đơn từ
- nội dung public
- báo cáo và quản trị

Ý nghĩa của driver này là hệ thống cần được thiết kế sao cho:
- dễ tách domain
- dễ mở rộng theo module
- dễ bảo trì theo thời gian

---

## 3.2. Tạo nền tảng học tập thực tế cho backend, database, DSA và system design

Dự án không chỉ có giá trị ở mặt sản phẩm mô phỏng, mà còn đóng vai trò là môi trường thực hành tổng hợp. Vì vậy, một business driver quan trọng của dự án là phải tạo ra đủ chiều sâu để người triển khai có thể rèn luyện một cách nghiêm túc các mảng sau:

- backend development với C# / ASP.NET Core
- thiết kế database bằng SQL Server
- stored procedure, trigger, CTE, subquery, indexing
- tư duy DSA gắn với bài toán thực tế
- phân tích và thiết kế hệ thống theo hướng microservices

Điều này có nghĩa là hệ thống không nên chỉ là tập hợp các CRUD đơn giản, mà cần có các bài toán nghiệp vụ đủ thực tế để tạo điều kiện học sâu hơn.

---

## 3.3. Phân tách rõ các nhóm nghiệp vụ có bản chất khác nhau

Một trong những driver quan trọng là nhận ra rằng trong hệ thống này tồn tại nhiều nhóm nghiệp vụ khác nhau:

- học vụ cốt lõi
- học vụ mở rộng
- tài chính
- hành chính sinh viên
- nội dung và public portal
- quản trị và báo cáo

Mỗi nhóm nghiệp vụ có đặc điểm vận hành khác nhau. Ví dụ:
- học vụ tập trung vào sinh viên, môn học, điểm
- tài chính tập trung vào hóa đơn, thanh toán, trạng thái giao dịch
- nội dung tập trung vào bài viết, thông báo, sự kiện
- public portal tập trung vào hiển thị thông tin cho guest

Driver này thúc đẩy hệ thống đi theo hướng:
- phân tách domain rõ
- không trộn lẫn tất cả mọi thứ vào một service
- chuẩn bị sẵn đường để phát triển thành microservices hợp lý

---

## 3.4. Bổ sung các nghiệp vụ thực tế để hệ thống không dừng ở CRUD cơ bản

Nếu hệ thống chỉ dừng lại ở quản lý sinh viên, môn học và điểm số ở mức cơ bản, giá trị học tập và độ thực tế sẽ bị giới hạn. Vì vậy, một business driver rõ ràng của dự án là mở rộng dần hệ thống sang các nghiệp vụ gần với đời sống vận hành thực tế hơn, như:

- học phí và thanh toán
- học bổng
- đơn từ sinh viên
- approval workflow
- thông báo, sự kiện, bài viết
- public information portal

Driver này làm cho dự án mang tính thực tế hơn, đồng thời tạo điều kiện để học thêm các bài toán như:
- transaction workflow
- state management
- approval flow
- public/private separation
- event-driven thinking

---

## 3.5. Hỗ trợ nhiều nhóm người dùng khác nhau với nhu cầu khác nhau

Hệ thống không chỉ phục vụ một nhóm người dùng duy nhất. Nó cần đáp ứng nhu cầu của nhiều actor khác nhau như:

- Admin
- Teacher
- Student
- Guest

Về lâu dài có thể còn có:
- Finance Staff
- Content Manager
- Academic Staff

Driver này tạo ra yêu cầu rằng hệ thống phải:
- có tư duy phân quyền rõ ràng
- tách các capability theo vai trò
- phân biệt rõ khu vực nội bộ và khu vực công khai
- hỗ trợ giao diện chức năng khác nhau theo từng nhóm người dùng

---

## 3.6. Chuẩn bị cho khả năng phát triển theo nhiều giai đoạn

Dự án này không được xây với giả định rằng mọi thứ phải hoàn thiện trong một lần. Ngược lại, một business driver quan trọng là hệ thống phải cho phép phát triển theo từng giai đoạn:

- Version 1: lõi học vụ
- Version 2: học vụ mở rộng và public information
- Version 3: tài chính và workflow hành chính
- Version 4: monitoring, governance và advanced management

Driver này buộc kiến trúc và cách thiết kế phải:
- ưu tiên phần lõi trước
- tránh làm quá nhiều thứ trong cùng một giai đoạn
- giữ được khả năng thêm mới capability mà không phá cấu trúc hiện có

---

## 3.7. Tạo điều kiện để thực hành polyglot microservices một cách có kiểm soát

Mặc dù C# là backend chính của hệ thống, dự án cũng có định hướng mở ra khả năng áp dụng thêm Node.js ở một số service phụ trợ hoặc public-facing service trong giai đoạn sau.

Điều này xuất phát từ driver học tập và thử nghiệm kỹ thuật:
- muốn giữ phần lõi ổn định bằng C#
- nhưng vẫn muốn có cơ hội va chạm với tư duy polyglot microservices
- muốn chọn công nghệ theo đặc điểm domain, thay vì dùng một công nghệ cho tất cả mọi thứ

Driver này không có nghĩa là phải dùng nhiều công nghệ ngay từ đầu, mà có nghĩa là kiến trúc nên đủ mở để cho phép điều đó trong tương lai.

---

## 4. Các ràng buộc và giới hạn ở góc độ business

Ngoài các driver tích cực, hệ thống cũng có một số ràng buộc cần được nhìn nhận rõ:

### 4.1. Dự án có quy mô nhỏ và được triển khai theo hướng học tập
Hệ thống phải đủ thực tế để học sâu, nhưng không được quá lớn đến mức mất kiểm soát. Điều này có nghĩa là:
- phải chọn scope hợp lý
- phải ưu tiên những capability có giá trị học tập cao
- không nên ôm toàn bộ hệ sinh thái của một trường lớn ngay từ đầu

### 4.2. Nguồn lực phát triển có giới hạn
Vì dự án được triển khai theo hướng cá nhân hoặc quy mô nhỏ, hệ thống phải được thiết kế theo cách:
- có thể làm theo từng phase
- có thể hoàn thành từng mảng độc lập
- tránh phụ thuộc quá nhiều giữa các phần ngay từ đầu

### 4.3. Cần cân bằng giữa độ thực tế và độ khả thi
Dự án cần đủ thực tế để đáng làm, nhưng vẫn phải khả thi trong thời gian và năng lực hiện có. Điều này ảnh hưởng trực tiếp đến:
- thứ tự ưu tiên version
- mức độ chi tiết của từng capability
- cách chọn công nghệ và cách chia service

---

## 5. Ảnh hưởng của business drivers đến định hướng kiến trúc

Các business drivers nêu trên dẫn đến một số định hướng kiến trúc tổng quát:

- Hệ thống nên được thiết kế theo hướng **phân tách domain rõ ràng**.
- Kiến trúc nên hỗ trợ **phát triển theo từng giai đoạn**, không yêu cầu hoàn thiện toàn bộ ngay từ đầu.
- Cần ưu tiên xây dựng **lõi học vụ** trước khi mở rộng sang các domain như tài chính, nội dung hoặc quản trị nâng cao.
- Hệ thống cần đủ linh hoạt để hỗ trợ nhiều nhóm actor và nhiều luồng nghiệp vụ khác nhau.
- Các domain có bản chất khác nhau như học vụ, tài chính, nội dung và public information cần được nhìn nhận tách biệt.
- C# / ASP.NET Core nên được dùng làm backend chính cho phần lõi, trong khi các service phụ trợ hoặc public-facing có thể mở ra khả năng áp dụng Node.js trong giai đoạn sau.
- Dự án cần tạo điều kiện để gắn kết giữa business problem và technical learning, đặc biệt là ở các mảng database, DSA và system design.

Phần chi tiết hơn về các đặc tính kiến trúc như maintainability, modularity, scalability hay security sẽ được phân tích ở các tài liệu kiến trúc sau, không đi sâu trong tài liệu này.

---

## 6. Mối liên hệ giữa business drivers và lộ trình phát triển

Các business drivers cũng giải thích vì sao hệ thống được chia thành nhiều phiên bản thay vì làm tất cả cùng lúc:

- **Version 1** tập trung vào nền móng học vụ vì đây là phần có giá trị lõi cao nhất.
- **Version 2** mở rộng sang học vụ thực tế hơn và public information vì đây là lớp mở rộng tự nhiên sau phần lõi.
- **Version 3** đi vào tài chính và workflow hành chính vì đây là những nghiệp vụ thực tế hơn nhưng cũng phức tạp hơn.
- **Version 4** bổ sung monitoring, audit, dashboard và governance vì đây là lớp trưởng thành hệ thống, chỉ thật sự có ý nghĩa khi dữ liệu và nghiệp vụ đã tương đối đầy đủ.

Cách chia này giúp hệ thống phát triển theo logic business, thay vì phát triển theo kiểu bổ sung ngẫu nhiên từng tính năng.

---

## 7. Kết luận

Các business drivers của dự án Quản lý Sinh viên không chỉ xoay quanh việc “xây cho chạy được”, mà còn xoay quanh việc xây một hệ thống:
- có cấu trúc rõ ràng
- đủ thực tế để có giá trị học tập cao
- có khả năng mở rộng theo nhiều giai đoạn
- phản ánh được nhiều nhóm nghiệp vụ khác nhau
- hỗ trợ nhiều nhóm người dùng khác nhau
- tạo nền tảng tốt cho các quyết định kiến trúc sau này

Việc xác định rõ các business drivers giúp toàn bộ dự án giữ được định hướng nhất quán từ business sang architecture, từ scope sang roadmap, và từ learning goals sang technical decisions.