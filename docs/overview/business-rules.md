# Business Rules

## 1. Mục đích của tài liệu

Tài liệu này mô tả các **quy tắc nghiệp vụ chính** của hệ thống Quản lý Sinh viên. Mục tiêu của tài liệu là xác định rõ các điều kiện, giới hạn, ràng buộc và hành vi mà hệ thống cần tuân theo khi xử lý các nghiệp vụ học vụ, tài chính, hành chính và nội dung.

Các rule trong tài liệu này đóng vai trò là cầu nối giữa:
- yêu cầu nghiệp vụ
- thiết kế database
- validation logic
- xử lý service
- hành vi của API

Tài liệu này tập trung vào các quy tắc nghiệp vụ ở mức business, không đi sâu vào implementation kỹ thuật chi tiết.

---

## 2. Nguyên tắc chung

- Mỗi rule nên rõ ràng, có điều kiện và có hệ quả cụ thể.
- Các rule được ưu tiên thiết kế theo hướng đủ thực tế để triển khai và kiểm thử.
- Rule có thể thay đổi theo từng giai đoạn phát triển của hệ thống.
- Ở giai đoạn đầu, hệ thống ưu tiên các rule cốt lõi phục vụ Version 1; các rule nâng cao có thể được bổ sung ở các phiên bản sau.
- Trong trường hợp có xung đột giữa rule kỹ thuật và rule nghiệp vụ, rule nghiệp vụ phải được xác định rõ trước khi quyết định cách triển khai kỹ thuật.

---

## 3. Quy tắc về tài khoản và vai trò

### 3.1. Mỗi tài khoản phải thuộc ít nhất một vai trò
Mỗi người dùng đăng nhập vào hệ thống phải được gán ít nhất một role hợp lệ như:
- Admin
- Teacher
- Student

Guest là người dùng chưa xác thực hoặc không có tài khoản nội bộ.

### 3.2. Người dùng chỉ được truy cập chức năng phù hợp với vai trò
- Admin có quyền truy cập rộng nhất.
- Teacher chỉ được thao tác trong phạm vi giảng dạy và đánh giá học tập.
- Student chỉ được thao tác trên dữ liệu liên quan đến bản thân.
- Guest chỉ được truy cập phần public của hệ thống.

### 3.3. Một số hành động chỉ được thực hiện bởi role đặc thù
Ví dụ:
- chỉ Admin hoặc role được phân quyền mới được quản lý tài khoản
- chỉ Teacher hoặc Admin mới được nhập điểm
- chỉ Admin hoặc bộ phận phù hợp mới được duyệt một số workflow

---

## 4. Quy tắc về sinh viên

### 4.1. Mỗi sinh viên phải có mã sinh viên duy nhất
Không được tồn tại hai sinh viên có cùng mã sinh viên trong hệ thống.

### 4.2. Mỗi sinh viên gắn với một trạng thái học tập
Mỗi sinh viên phải có trạng thái học tập hợp lệ, ví dụ:
- Active
- Suspended
- Graduated
- DroppedOut
- OnLeave

### 4.3. Sinh viên không ở trạng thái hợp lệ thì bị hạn chế nghiệp vụ
Ví dụ:
- sinh viên đã tốt nghiệp không được đăng ký học phần mới
- sinh viên bị đình chỉ không được đăng ký học phần
- sinh viên đang bảo lưu có thể bị chặn một số thao tác học vụ

### 4.4. Sinh viên chỉ được xem và thao tác trên dữ liệu của chính mình
Sinh viên không được phép truy cập hồ sơ, điểm số, học phí hoặc đơn từ của sinh viên khác.

---

## 5. Quy tắc về môn học và đăng ký học phần

### 5.1. Mỗi môn học phải có mã môn duy nhất
Không được tồn tại hai môn học có cùng mã môn trong hệ thống.

### 5.2. Mỗi học phần phải có giới hạn sức chứa nếu hệ thống quản lý capacity
Nếu môn học hoặc học phần có giới hạn số lượng sinh viên, hệ thống không được cho phép số lượng đăng ký vượt quá mức tối đa.

### 5.3. Sinh viên không được đăng ký trùng cùng một môn trong cùng một học kỳ
Một sinh viên không được có hai bản ghi đăng ký hợp lệ cho cùng một môn học trong cùng một học kỳ.

### 5.4. Sinh viên chỉ được đăng ký môn khi ở trạng thái học tập hợp lệ
Sinh viên đang bị đình chỉ, thôi học hoặc không đủ điều kiện học vụ thì không được đăng ký môn.

### 5.5. Sinh viên chỉ được đăng ký môn khi thỏa điều kiện tiên quyết nếu môn học có prerequisite
Nếu môn học có khai báo điều kiện tiên quyết, sinh viên phải đạt điều kiện đó trước khi đăng ký.

### 5.6. Sinh viên có thể bị giới hạn đăng ký nếu vi phạm rule học vụ
Ví dụ:
- GPA quá thấp
- đang trong diện cảnh báo học tập nghiêm trọng
- còn nợ học phí vượt ngưỡng cho phép

### 5.7. Hủy đăng ký học phần chỉ hợp lệ trong khoảng thời gian cho phép
Nếu hệ thống có quản lý kỳ hạn đăng ký, sinh viên chỉ được hủy đăng ký trước thời điểm đóng đăng ký.

### 5.8. Hệ thống có thể áp dụng giới hạn số tín chỉ đăng ký
Ở mức cơ bản, hệ thống có thể áp dụng rule:
- tổng số tín chỉ đăng ký trong một học kỳ không vượt quá giới hạn tối đa
- giới hạn tối đa này có thể thay đổi theo chính sách học vụ

---

## 6. Quy tắc về điểm và kết quả học tập

### 6.1. Chỉ sinh viên đã đăng ký học phần mới có điểm
Điểm chỉ được tạo hoặc cập nhật khi đã tồn tại bản ghi đăng ký học phần hợp lệ.

### 6.2. Chỉ người có quyền mới được nhập hoặc cập nhật điểm
Thông thường:
- Teacher nhập điểm cho học phần mình phụ trách
- Admin có thể can thiệp nếu cần
- Student không được tự sửa điểm

### 6.3. Điểm thành phần phải nằm trong khoảng hợp lệ
Ví dụ nếu dùng thang điểm 10:
- MidtermScore từ 0 đến 10
- FinalScore từ 0 đến 10
- AverageScore từ 0 đến 10

### 6.4. Điểm trung bình môn được tính từ các thành phần theo công thức xác định
Ở giai đoạn đầu, hệ thống có thể áp dụng công thức đơn giản, ví dụ:
- `AverageScore = MidtermScore * 0.4 + FinalScore * 0.6`

Công thức này có thể thay đổi trong tương lai nếu chính sách học vụ thay đổi.

### 6.5. Quy tắc đậu / rớt môn
Ở mức cơ bản, hệ thống có thể áp dụng:
- `AverageScore >= 4.0/10` thì đậu
- `AverageScore < 4.0/10` thì rớt

Ngưỡng này có thể điều chỉnh sau nếu cần.

### 6.6. GPA được tính trên thang điểm 4
Hệ thống có thể quy đổi điểm trung bình môn sang GPA theo một bảng quy đổi xác định trước.

Ví dụ tham chiếu:
- 8.5 - 10.0 → 4.0
- 8.0 - 8.4 → 3.5
- 7.0 - 7.9 → 3.0
- 6.0 - 6.9 → 2.5
- 5.0 - 5.9 → 2.0
- 4.0 - 4.9 → 1.0
- dưới 4.0 → 0.0

### 6.7. GPA học kỳ được tính dựa trên các môn có điểm hợp lệ trong học kỳ đó
Hệ thống chỉ tính GPA khi các bản ghi điểm của sinh viên trong học kỳ đã có dữ liệu hợp lệ.

### 6.8. GPA tích lũy được tính từ toàn bộ kết quả học tập hợp lệ
Trong các giai đoạn sau, hệ thống có thể tách:
- GPA học kỳ
- GPA tích lũy

---

## 7. Quy tắc về học bổng

### 7.1. Sinh viên chỉ được xét học bổng khi đạt ngưỡng GPA tối thiểu
Ở mức cơ bản, hệ thống có thể áp dụng:
- GPA học kỳ từ `3.6/4.0` trở lên thì đủ điều kiện xét học bổng

### 7.2. Sinh viên có môn rớt không đủ điều kiện học bổng
Nếu trong học kỳ có bất kỳ môn rớt nào, sinh viên không được xét học bổng trong học kỳ đó.

### 7.3. Sinh viên còn nợ học phí không đủ điều kiện học bổng
Nếu sinh viên đang còn học phí chưa thanh toán ở học kỳ xét học bổng, hệ thống có thể đánh dấu là không đủ điều kiện.

### 7.4. Học bổng là trạng thái xét duyệt, không tự động xem là đã cấp
Dù sinh viên đủ điều kiện học bổng theo rule học tập, việc cấp học bổng vẫn có thể cần bước xét duyệt cuối cùng.

---

## 8. Quy tắc về cảnh báo học tập

### 8.1. Sinh viên có GPA học kỳ dưới ngưỡng sẽ bị cảnh báo học tập
Ở mức cơ bản, hệ thống có thể áp dụng:
- GPA học kỳ dưới `2.0/4.0` → Academic Warning

### 8.2. Sinh viên có GPA quá thấp trong nhiều kỳ liên tiếp có thể bị xử lý nghiêm hơn
Ví dụ:
- GPA dưới `1.5/4.0` trong 2 kỳ liên tiếp → đưa vào diện xem xét hạn chế đăng ký hoặc xử lý theo quy định học vụ

### 8.3. Sinh viên bị cảnh báo học tập có thể bị giới hạn số tín chỉ đăng ký
Ví dụ:
- sinh viên trong diện cảnh báo chỉ được đăng ký tối đa một số tín chỉ thấp hơn mức bình thường

### 8.4. Trạng thái cảnh báo học tập phải được hệ thống theo dõi rõ
Hệ thống có thể lưu trạng thái học vụ như:
- Normal
- Warning
- Restricted

---

## 9. Quy tắc về học phí và thanh toán

### 9.1. Học phí có thể được tạo theo học kỳ hoặc theo đăng ký học phần
Tùy thiết kế nghiệp vụ, học phí có thể gắn với:
- một học kỳ
- hoặc tập hợp các học phần mà sinh viên đã đăng ký

### 9.2. Mỗi khoản học phí phải có trạng thái rõ ràng
Ví dụ:
- Unpaid
- PartiallyPaid
- Paid
- Cancelled
- Refunded

### 9.3. Thanh toán phải được ghi nhận thành lịch sử giao dịch
Mỗi lần thanh toán hợp lệ phải tạo bản ghi lịch sử giao dịch để phục vụ đối soát và theo dõi.

### 9.4. Học phí đã thanh toán xong mới được chuyển sang trạng thái hoàn tất
Một hóa đơn học phí chỉ được xem là hoàn tất khi tổng số tiền thanh toán hợp lệ đạt đủ số tiền phải trả.

### 9.5. Sinh viên còn nợ học phí có thể bị hạn chế một số nghiệp vụ
Ở mức cơ bản, hệ thống có thể áp dụng:
- sinh viên còn học phí chưa thanh toán sẽ không được đăng ký môn mới
- hoặc không được xét học bổng

### 9.6. Hoàn tiền hoặc hủy thanh toán phải để lại lịch sử
Nếu có nghiệp vụ refund hoặc hủy thanh toán, hệ thống phải giữ lại lịch sử thay đổi trạng thái để đảm bảo truy vết.

---

## 10. Quy tắc về đơn từ và phê duyệt

### 10.1. Sinh viên chỉ được gửi đơn từ cho chính bản thân mình
Student không được tạo đơn dưới danh nghĩa sinh viên khác.

### 10.2. Mỗi đơn từ phải có trạng thái xử lý rõ ràng
Ví dụ:
- Submitted
- UnderReview
- Approved
- Rejected
- Cancelled

### 10.3. Chỉ người có quyền mới được phê duyệt hoặc từ chối đơn
Thông thường:
- Admin hoặc role vận hành phù hợp mới được xử lý đơn
- Student chỉ được gửi, xem trạng thái và có thể hủy trong một số trường hợp

### 10.4. Hệ thống phải lưu lịch sử thay đổi trạng thái đơn từ nếu có approval workflow
Điều này giúp đảm bảo truy vết và minh bạch khi xử lý nghiệp vụ.

---

## 11. Quy tắc về thông báo, tin tức và sự kiện

### 11.1. Nội dung public phải được phân biệt với nội dung nội bộ
Không phải mọi nội dung đều hiển thị công khai. Hệ thống cần phân biệt:
- public content
- internal content

### 11.2. Nội dung có thể cần trạng thái xuất bản
Ví dụ:
- Draft
- Published
- Archived

### 11.3. Chỉ người có quyền mới được tạo, sửa, xuất bản nội dung
Thông thường:
- Admin có quyền đầy đủ
- các role nội dung chuyên biệt có thể được thêm ở giai đoạn sau

### 11.4. Guest chỉ được xem nội dung public
Guest không được truy cập nội dung nội bộ hoặc nội dung chưa xuất bản.

---

## 12. Quy tắc về audit log và báo cáo

### 12.1. Các thao tác quan trọng phải có khả năng truy vết
Các nghiệp vụ như:
- tạo / sửa / xóa dữ liệu quan trọng
- cập nhật điểm
- thay đổi trạng thái học phí
- phê duyệt đơn từ
- xuất bản nội dung

nên có khả năng ghi nhận audit log trong các giai đoạn sau.

### 12.2. Báo cáo và dashboard chỉ dựa trên dữ liệu hợp lệ
Dữ liệu dùng để thống kê phải là dữ liệu đã được xác định hợp lệ, tránh thống kê từ dữ liệu nháp hoặc trạng thái không hoàn chỉnh.

---

## 13. Các rule có thể thay đổi trong tương lai

Một số rule hiện tại được xác định ở mức đủ dùng cho giai đoạn đầu và có thể thay đổi khi hệ thống phát triển, ví dụ:
- ngưỡng GPA xét học bổng
- ngưỡng GPA cảnh báo học tập
- giới hạn số tín chỉ đăng ký
- công thức tính điểm trung bình
- bảng quy đổi điểm sang GPA
- điều kiện chặn đăng ký học phần khi nợ học phí
- quy trình approval chi tiết
- chính sách public / internal content

Những rule này nên được thiết kế theo hướng có thể cấu hình hoặc dễ thay đổi trong tương lai, thay vì gắn cứng vào logic quá sớm.

---

## 14. Kết luận

Các business rules của hệ thống Quản lý Sinh viên đóng vai trò trung tâm trong việc định hình hành vi của hệ thống. Đây là phần chuyển đổi từ yêu cầu nghiệp vụ sang logic cụ thể mà hệ thống phải tuân theo.

Việc xác định rõ các rule như đăng ký học phần, tính điểm, GPA, học bổng, cảnh báo học tập, học phí, approval và nội dung công khai sẽ giúp các bước thiết kế tiếp theo như database, service logic, validation và API được nhất quán hơn, đồng thời làm cho hệ thống tiến gần hơn với một bài toán thực tế thay vì chỉ dừng ở CRUD cơ bản.