# Bài tập MIT App Inventor: Ứng dụng Giải Toán Nhanh

## Thông tin sinh viên và sản phẩm

| Nội dung | Thông tin |
|---|---|
| Họ và tên | Trần Nhất Nam |
| Mã sinh viên | K235480106001 |
| Lớp | K59KMT |
| Trường | Trường Đại học Kỹ thuật Công nghiệp |
| Công cụ sử dụng | MIT App Inventor |
| Tên ứng dụng | Giải Toán Nhanh |
| Số màn hình | 3 màn hình |
| File mã nguồn | `app/GiaiToan_TranNhatNam.aia` |
| Thiết bị kiểm thử | Điện thoại Android màn hình 2800 × 1260 |

## 1. Yêu cầu đề bài

Bài tập gồm các yêu cầu sau:

1. Trình bày hiểu biết về công cụ MIT App Inventor.
2. Sử dụng MIT App Inventor tạo một ứng dụng có 3 màn hình:
   - Màn hình 1: màn hình thông báo bài toán, có 2 nút bấm dẫn tới phần giải toán và phần xem thông tin tác giả.
   - Màn hình 2: màn hình thông báo thông tin tác giả.
   - Màn hình 3: màn hình nhập dữ liệu đầu vào của bài toán, có nút giải và khu vực hiển thị kết quả đầu ra.
3. Bài toán lựa chọn cần đơn giản, dễ hiểu, thể hiện được cách sử dụng công cụ như một bản hướng dẫn để người khác nhìn vào thấy công cụ dễ dùng.
4. Giải thích file APK tạo ra dùng để làm gì, mã QR dùng để làm gì.
5. Cài đặt và chạy ứng dụng trên máy ảo Android và trên điện thoại Android thật.
6. Sử dụng ứng dụng đã cài: tương tác với giao diện, nhận kết quả, đánh giá kết quả.
7. Đưa toàn bộ sản phẩm lên GitHub bằng công cụ Git, thực hiện commit và push.

## 2. Ý tưởng ứng dụng

Ứng dụng được xây dựng có tên **Giải Toán Nhanh**. Ý tưởng xuất phát từ nhu cầu tính toán nhanh các bài toán cơ bản thường gặp trong học tập. Thay vì một bài toán duy nhất, ứng dụng cho phép người dùng tự chọn dạng toán cần giải trong các dạng sau:

- Cộng, trừ, nhân, chia hai số.
- Căn bậc hai của một số.
- Phương trình bậc hai dạng ax² + bx + c = 0.
- Hệ phương trình bậc nhất hai ẩn dạng a1x + b1y = c1 và a2x + b2y = c2.

Bài toán giải toán được lựa chọn vì đầu vào và đầu ra rõ ràng, kết quả kiểm chứng được ngay bằng tính tay, đồng thời thể hiện được nhiều kỹ thuật của MIT App Inventor trong cùng một ứng dụng: chuyển màn hình, biến toàn cục, điều kiện rẽ nhánh, ẩn hiện thành phần giao diện, ghép chuỗi hiển thị kết quả và lưu trữ dữ liệu bền vững.

Phần thông tin tác giả không chỉ hiển thị cố định mà cho phép điền trực tiếp bốn mục họ tên, mã sinh viên, lớp, trường. Sau khi nhấn nút lưu, thông tin được ghi vào bộ nhớ của ứng dụng, đóng ứng dụng mở lại thông tin vẫn còn. Cách làm này biến màn hình thông tin thành một chức năng có tương tác thật thay vì một màn hình chữ tĩnh.

## 3. Tìm hiểu MIT App Inventor

MIT App Inventor là môi trường phát triển ứng dụng Android trực tuyến do MIT phát triển, hoạt động hoàn toàn trên trình duyệt. Thay vì viết mã nguồn bằng ngôn ngữ lập trình truyền thống và cài đặt bộ công cụ nặng như Android Studio, ứng dụng được xây dựng bằng phương pháp kéo thả trực quan.

Giao diện làm việc gồm hai phần chính:

- **Designer:** nơi kéo thả các thành phần giao diện như Label, Button, TextBox, HorizontalArrangement, VerticalArrangement vào màn hình điện thoại mô phỏng và chỉnh thuộc tính như nội dung, màu sắc, kích thước, căn lề.
- **Blocks:** nơi ghép các khối lệnh để mô tả hành vi của ứng dụng. Mỗi khối sự kiện đọc gần như một câu mô tả, ví dụ khối "when ButtonGiai.Click" nghĩa là khi nút Giải được nhấn thì thực hiện các khối nằm bên trong.

Nhờ hình dạng khớp nối của khối lệnh, lỗi cú pháp kiểu thiếu dấu ngoặc hay sai tên hàm gần như không xuất hiện. Việc kiểm tra tập trung vào logic bài toán, chẳng hạn điều kiện chia cho 0 hay hệ phương trình vô nghiệm. Đây là điểm khiến công cụ dễ tiếp cận đối với người mới làm quen lập trình di động.

Ba khái niệm cần phân biệt trong quá trình sử dụng:

- **File .aia:** file mã nguồn của dự án, chứa toàn bộ màn hình, thành phần giao diện và khối lệnh. File .aia dùng để lưu trữ, chia sẻ và import lại vào MIT App Inventor khi cần chỉnh sửa tiếp.
- **Mã QR của AI Companion:** dùng để kết nối điện thoại với trình duyệt trong lúc phát triển. Quét mã QR bằng ứng dụng MIT AI2 Companion trên điện thoại thì ứng dụng đang thiết kế chạy trực tiếp trên máy, mọi thay đổi trong Designer và Blocks được cập nhật gần như ngay lập tức. Mã QR chỉ phục vụ chạy thử, ứng dụng chưa được cài cố định lên điện thoại.
- **File APK:** gói cài đặt hoàn chỉnh của Android, được tạo qua menu Build. File APK dùng để cài ứng dụng lên điện thoại thật hoặc máy ảo và sử dụng độc lập, không còn phụ thuộc vào trình duyệt hay phiên kết nối AI Companion.

Bên cạnh các thành phần hiển thị, MIT App Inventor còn có các thành phần không hiển thị như TinyDB và Notifier. TinyDB lưu dữ liệu bền vững ngay trên thiết bị, dữ liệu vẫn còn sau khi ứng dụng bị đóng. Notifier dùng để hiện thông báo ngắn. Cả hai thành phần này đều được sử dụng trong ứng dụng Giải Toán Nhanh.

Hạn chế của công cụ cũng rõ ràng: MIT App Inventor phù hợp với ứng dụng học tập và tiện ích quy mô nhỏ. Với hệ thống lớn, giao diện phức tạp hoặc yêu cầu hiệu năng cao, Android Studio với Kotlin vẫn phù hợp hơn. Trong phạm vi bài tập này, công cụ đáp ứng tốt yêu cầu.

## 4. Xây dựng ứng dụng

### 4.1. Thiết kế 3 màn hình

| Màn hình | Tên trong dự án | Chức năng |
|---|---|---|
| Màn hình chính | `Screen1` | Thông báo bài toán, nút VÀO GIẢI TOÁN, nút XEM INFO TÁC GIẢ |
| Thông tin tác giả | `ScreenThongTin` | Điền và lưu họ tên, mã sinh viên, lớp, trường |
| Giải toán | `ScreenGiaiToan` | Chọn dạng toán, nhập số liệu, nhấn nút GIẢI, xem kết quả |

Màn hình chính gồm khối biểu tượng √x, tên ứng dụng, một dòng mô tả ngắn, khung thông báo các dạng toán được hỗ trợ và hai nút điều hướng lớn. Hai nút sử dụng khối lệnh mở màn hình khác, tên màn hình đích được truyền bằng khối văn bản.

![Giao diện trang tổng quan trong Designer](images/H1-giao-dien-trang-tong-quan.png)

*Hình 1: Giao diện trang tổng quan (Screen1) trong phần Designer của MIT App Inventor.*

Màn hình giải toán gồm ba khu vực: nhóm nút chọn dạng toán, khu vực nhập số liệu thay đổi theo dạng toán đang chọn, nút GIẢI và khung kết quả. Chọn phép tính thường thì hiện hai ô nhập số a và số b; chọn căn bậc hai thì chỉ hiện ô số a; chọn phương trình bậc hai thì hiện đủ ba ô a, b, c; chọn hệ phương trình thì hiện sáu ô hệ số a1, b1, c1, a2, b2, c2. Các ô nhập số đặt thuộc tính NumbersOnly để bàn phím trên điện thoại chuyển sang dạng số. Nút XÓA DỮ LIỆU xóa toàn bộ ô nhập và kết quả, nút QUAY LẠI trở về màn hình chính.

![Giao diện màn hình giải toán trong Designer](images/H2-giao-dien-man-hinh-giai-toan.png)

*Hình 2: Giao diện màn hình giải toán (ScreenGiaiToan) trong phần Designer, đang chọn phép cộng với hai ô nhập số a và số b.*

Màn hình thông tin tác giả gồm bốn cặp nhãn và ô nhập tương ứng với họ tên, mã sinh viên, lớp, trường, kèm nút LƯU THÔNG TIN và nút QUAY LẠI. Giá trị mặc định được điền sẵn theo thông tin sinh viên thực hiện, có thể sửa và lưu lại giá trị mới. Màn hình này không chứa phần giải thích kỹ thuật, chỉ giữ đúng nội dung cần thao tác.

![Giao diện trang điền thông tin trong Designer](images/H3-giao-dien-trang-dien-thong-tin.png)

*Hình 3: Giao diện trang điền thông tin tác giả (ScreenThongTin) trong phần Designer, cùng hai thành phần không hiển thị TinyDB và Notifier.*

### 4.2. Tối ưu hiển thị cho màn hình 2800 × 1260

Giao diện được tối ưu để toàn bộ nội dung mỗi màn hình nằm gọn trong đúng một màn hình điện thoại 2800 × 1260, không cần kéo xuống để xem tiếp. Chiều cao của từng thành phần được đặt theo phần trăm chiều cao màn hình, tổng chiều cao mỗi màn hình đạt khoảng 97–98%, chế độ cuộn được tắt. Nội dung chiếm 92% chiều ngang để chừa lề hai bên, nút bấm và ô nhập có chiều cao lớn dễ thao tác, chữ tiêu đề và khung kết quả được phóng lớn cho màn hình độ phân giải cao. Màn hình được khóa hướng dọc.

Khu vực nhập liệu trên màn hình giải toán giữ cố định 24% chiều cao màn hình, vì vậy nút GIẢI và khung kết quả luôn ở nguyên một vị trí dù chọn dạng toán nào, giao diện không bị nhảy khi các ô nhập ẩn hiện.

### 4.3. Quy trình thực hiện

1. Tạo dự án `GiaiToan_TranNhatNam` trên MIT App Inventor.
2. Dựng giao diện 3 màn hình trong Designer bằng Label, Button, TextBox, HorizontalArrangement, VerticalArrangement, TinyDB và Notifier. Tên thành phần được đặt theo chức năng như `ButtonGiai`, `TxtSoA`, `LabelKetQua`, `TxtHoTen` để khối lệnh dễ đọc.
3. Ghép khối lệnh trong Blocks: chuyển màn hình, chọn dạng toán, ẩn hiện khu vực nhập, tính toán, lưu và đọc thông tin bằng TinyDB.
4. Chạy thử trên điện thoại bằng AI Companion: menu Connect → AI Companion, dùng ứng dụng MIT AI2 Companion quét mã QR, thao tác trực tiếp trên máy để kiểm tra giao diện và kết quả.
5. Đóng gói APK: menu Build → Android App (.apk), tải file APK về điện thoại và cài đặt, kiểm tra ứng dụng chạy độc lập. File APK cũng cài được vào máy ảo Android bằng cách kéo thả vào cửa sổ máy ảo.
6. Xuất file mã nguồn .aia qua menu Projects để lưu trữ cùng sản phẩm.
7. Tổ chức thư mục dự án gồm README.md, thư mục `app` chứa file .aia, thư mục `images` chứa ảnh minh chứng, sau đó đưa lên GitHub bằng Git.

![Các khối lệnh màn hình hiển thị thông tin](images/H4-khoi-lenh-hien-thi-thong-tin.png)

*Hình 4: Khối lệnh sự kiện Initialize của màn hình thông tin: đọc họ tên, mã sinh viên, lớp, trường từ TinyDB bằng khối GetValue và điền vào các ô nhập.*

![Khối lệnh xử lý chính](images/H5-khoi-lenh-xu-ly-chinh.png)

*Hình 5: Khối lệnh xử lý chính của nút LƯU THÔNG TIN: kiểm tra ô nhập bỏ trống, ghi bốn mục thông tin bằng khối StoreValue và hiện thông báo xác nhận.*

## 5. Giải thích logic

### 5.1. Chọn dạng toán và ẩn hiện khu vực nhập

Biến toàn cục `phepToan` ghi nhớ dạng toán đang chọn, nhận các giá trị `Cong`, `Tru`, `Nhan`, `Chia`, `Can`, `PTBac2`, `HePT`. Khi một nút dạng toán được nhấn, bốn việc được thực hiện đồng thời: cập nhật biến `phepToan`, đổi dòng thông báo dạng toán đang chọn, ẩn hiện đúng khu vực nhập liệu bằng thuộc tính Visible của các thành phần sắp xếp, và xóa kết quả cũ. Nhờ vậy dữ liệu nhập và kết quả hiển thị luôn khớp với dạng toán hiện tại.

### 5.2. Kiểm tra dữ liệu đầu vào

Trước khi tính toán, toàn bộ ô nhập cần thiết được kiểm tra tình trạng bỏ trống. Nếu còn ô trống, khung kết quả hiển thị thông báo yêu cầu nhập đầy đủ thay vì tính với dữ liệu thiếu. Hai trường hợp biên được xử lý riêng: phép chia kiểm tra số chia bằng 0 và báo "Không thể chia cho 0.", căn bậc hai kiểm tra số âm và báo "Số âm không có căn bậc hai thực." Việc kiểm tra trước giúp ứng dụng không rơi vào trạng thái lỗi và thông báo đủ rõ để điều chỉnh dữ liệu nhập.

### 5.3. Bốn phép tính cơ bản và căn bậc hai

Kết quả được ghép chuỗi theo dạng biểu thức hoàn chỉnh, chẳng hạn "12 + 8 = 20", thay vì chỉ hiện một con số đơn lẻ, giúp đối chiếu nhanh dữ liệu đã nhập với kết quả. Căn bậc hai sử dụng khối sqrt trong nhóm khối Math và hiển thị theo dạng "√81 = 9".

### 5.4. Phương trình bậc hai

Phương trình ax² + bx + c = 0 được giải bằng biệt thức Δ = b² − 4ac, lưu trong biến toàn cục `delta`:

- Thiếu một trong ba hệ số a, b, c: yêu cầu nhập đầy đủ.
- a = 0: phương trình suy biến thành phương trình bậc nhất bx + c = 0, xét tiếp b = 0 để kết luận vô nghiệm, vô số nghiệm hoặc nghiệm duy nhất x = −c/b.
- Δ < 0: phương trình vô nghiệm thực, đồng thời hiển thị giá trị Δ.
- Δ = 0: nghiệm kép x = −b/(2a).
- Δ > 0: hai nghiệm phân biệt x1 = (−b + √Δ)/(2a) và x2 = (−b − √Δ)/(2a).

### 5.5. Hệ phương trình bậc nhất hai ẩn

Hệ phương trình được giải bằng quy tắc Cramer với ba biến toàn cục `D`, `Dx`, `Dy`:

```text
D  = a1 × b2 − a2 × b1
Dx = c1 × b2 − c2 × b1
Dy = a1 × c2 − a2 × c1
```

Khi D khác 0, nghiệm duy nhất là x = Dx/D và y = Dy/D. Khi D bằng 0, hệ được xét tiếp bằng Dx và Dy: nếu cả ba định thức cùng bằng 0 và không tồn tại phương trình dạng 0x + 0y = c với c khác 0 thì hệ có vô số nghiệm, ngược lại hệ vô nghiệm. Cách xét bổ sung này xử lý đúng cả trường hợp biên khi toàn bộ hệ số của ẩn đều bằng 0.

### 5.6. Lưu thông tin tác giả bằng TinyDB

Mỗi mục thông tin được lưu dưới một thẻ riêng: `HoTen`, `MaSinhVien`, `Lop`, `Truong`. Khi nút LƯU THÔNG TIN được nhấn, bốn ô nhập được kiểm tra bỏ trống, nếu hợp lệ thì từng giá trị được ghi bằng khối StoreValue và thông báo xác nhận được hiện bằng Notifier. Khi màn hình thông tin được khởi tạo, sự kiện Initialize gọi khối GetValue theo từng thẻ để đọc lại và điền vào ô nhập tương ứng. Tham số giá trị mặc định của GetValue được dùng khi thẻ chưa từng được lưu, vì vậy lần mở đầu tiên vẫn có sẵn thông tin, các lần mở sau hiển thị đúng giá trị đã lưu gần nhất.

Dữ liệu TinyDB nằm trong bộ nhớ riêng của ứng dụng trên thiết bị. Dữ liệu vẫn còn khi đóng và mở lại ứng dụng, chỉ mất khi ứng dụng bị gỡ cài đặt hoặc dữ liệu ứng dụng bị xóa trong phần cài đặt của Android.

## 6. Kiểm thử

Kiểm thử được thực hiện trên điện thoại thật qua AI Companion và bản APK đã cài, với dữ liệu mẫu có kết quả tính trước bằng tay, kèm các trường hợp biên:

| STT | Trường hợp | Dữ liệu nhập | Kết quả nhận được | Đánh giá |
|---|---|---|---|---|
| 1 | Cộng | a = 12, b = 8 | 12 + 8 = 20 | Đạt |
| 2 | Trừ | a = 15, b = 6 | 15 − 6 = 9 | Đạt |
| 3 | Nhân | a = 7, b = 8 | 7 × 8 = 56 | Đạt |
| 4 | Chia | a = 20, b = 4 | 20 ÷ 4 = 5 | Đạt |
| 5 | Chia cho 0 | a = 20, b = 0 | Không thể chia cho 0 | Đạt |
| 6 | Căn bậc hai | a = 81 | √81 = 9 | Đạt |
| 7 | Căn bậc hai số âm | a = −9 | Số âm không có căn bậc hai thực | Đạt |
| 8 | Phương trình bậc hai | a = 1, b = −5, c = 6 | Δ = 1, x1 = 3, x2 = 2 | Đạt |
| 9 | Phương trình nghiệm kép | a = 1, b = 2, c = 1 | Δ = 0, nghiệm kép x = −1 | Đạt |
| 10 | Phương trình vô nghiệm thực | a = 1, b = 0, c = 1 | Δ = −4, vô nghiệm thực | Đạt |
| 11 | Hệ phương trình | 2x + 3y = 13, x − y = −1 | x = 2, y = 3 | Đạt |
| 12 | Hệ vô nghiệm | x + y = 1, 2x + 2y = 3 | Hệ phương trình vô nghiệm | Đạt |
| 13 | Hệ vô số nghiệm | x + y = 2, 2x + 2y = 4 | Hệ có vô số nghiệm | Đạt |
| 14 | Bỏ trống dữ liệu | Chưa nhập đủ các ô | Thông báo yêu cầu nhập đầy đủ | Đạt |
| 15 | Lưu thông tin tác giả | Điền đủ 4 mục, nhấn lưu, đóng và mở lại ứng dụng | Thông tin hiển thị lại đúng như đã lưu | Đạt |
| 16 | Hiển thị toàn màn hình | Mở cả 3 màn hình trên máy 2800 × 1260 | Nội dung nằm gọn một màn hình, không cần kéo xuống | Đạt |

Trong quá trình kiểm thử có phát sinh một lỗi hiển thị: phép tính cần từ hai giá trị chỉ nhập được một giá trị, ô nhập thứ hai không xuất hiện. Nguyên nhân là kích thước phần trăm trong MIT App Inventor được tính theo phần trăm của màn hình, không phải phần trăm của khung chứa. Dòng nhập liệu đặt cao 30% đã chiếm 30% chiều cao màn hình, vượt quá khu vực nhập liệu được dành 24%, khiến dòng nhập thứ hai bị đẩy ra ngoài. Lỗi được khắc phục bằng cách đặt mỗi dòng nhập cao 7% chiều cao màn hình, tổng các dòng vừa trong khu vực nhập 24%. Sau khi sửa, cả hai ô nhập a và b đều hiển thị và nhập liệu bình thường, phương trình bậc hai hiện đủ ba ô, hệ phương trình hiện đủ sáu ô hệ số.

Kết quả chạy thật trên điện thoại được minh chứng qua các hình dưới đây. Màn hình thông tin tác giả hiển thị đủ bốn mục đã điền, sau khi nhấn nút lưu xuất hiện thông báo "Đã lưu thông tin." Màn hình giải toán thực hiện phép chia 125 ÷ 5 = 25 với đủ hai ô nhập số a và số b. Màn hình chính hiển thị biểu tượng √x, tên ứng dụng, khung dạng toán hỗ trợ và hai nút điều hướng.

<p align="center">
  <img src="images/H6-info-tac-gia.jpg" alt="Info tác giả trên điện thoại" width="180">
</p>

<p align="center"><em>Hình 6: Màn hình thông tin tác giả trên điện thoại sau khi lưu, kèm thông báo "Đã lưu thông tin."</em></p>

<p align="center">
  <img src="images/H7-demo-giai-toan.jpg" alt="Demo giải toán trên điện thoại" width="180">
</p>

<p align="center"><em>Hình 7: Demo giải toán trên điện thoại với phép chia 125 ÷ 5 = 25.</em></p>

<p align="center">
  <img src="images/H8-giao-dien-tong-quan.jpg" alt="Giao diện tổng quan trên điện thoại" width="180">
</p>

<p align="center"><em>Hình 8: Giao diện tổng quan của màn hình chính khi chạy trên điện thoại.</em></p>

## 7. Đánh giá

Ứng dụng đáp ứng đầy đủ yêu cầu đề bài: đúng 3 màn hình, màn hình chính thông báo bài toán với hai nút điều hướng, màn hình thông tin tác giả có tương tác lưu trữ thật, màn hình giải toán có nhập liệu, nút giải và khu vực kết quả. Bảy dạng toán được hỗ trợ, các trường hợp biên cơ bản đều có thông báo rõ ràng. Giao diện nằm gọn trong một màn hình điện thoại 2800 × 1260, thao tác thuận tiện, kết quả hiển thị dạng biểu thức hoàn chỉnh dễ đối chiếu.

Quá trình thực hiện giúp nắm được toàn bộ vòng đời của một ứng dụng di động quy mô nhỏ: thiết kế giao diện trong Designer, ghép logic trong Blocks, chạy thử trực tiếp bằng mã QR AI Companion, đóng gói APK, cài đặt lên điện thoại thật và máy ảo, xuất file .aia lưu mã nguồn, quản lý phiên bản và đưa sản phẩm lên GitHub bằng Git.

Hạn chế còn lại gồm: kết quả số thập phân chưa được làm tròn nên phép tính cho ra nhiều chữ số thập phân sẽ hiển thị dài; số thập phân phải nhập bằng dấu chấm theo định dạng của hệ thống, chưa hỗ trợ dấu phẩy; ứng dụng chưa lưu lịch sử các phép tính đã thực hiện. Hướng phát triển tiếp theo có thể gồm làm tròn kết quả, thêm màn hình lịch sử tính toán lưu bằng TinyDB, bổ sung thêm dạng toán như lũy thừa, logarit và hiển thị từng bước giải.

## 8. Kết luận

Bài tập đã hoàn thành với sản phẩm là ứng dụng Giải Toán Nhanh gồm 3 màn hình đúng yêu cầu, xây dựng hoàn toàn bằng MIT App Inventor. Ứng dụng giải được bảy dạng toán từ phép tính cơ bản đến phương trình bậc hai và hệ phương trình, xử lý được các trường hợp biên, lưu bền vững thông tin tác giả bằng TinyDB và hiển thị vừa đúng một màn hình điện thoại 2800 × 1260. File mã nguồn .aia, ảnh minh chứng và báo cáo README.md được tổ chức trong thư mục dự án để đưa lên GitHub.

Qua bài tập, cách sử dụng MIT App Inventor được nắm rõ ở cả hai phần Designer và Blocks, phân biệt được vai trò của file .aia, mã QR AI Companion và file APK, đồng thời thực hiện được đầy đủ quy trình từ ý tưởng, xây dựng, kiểm thử trên thiết bị thật đến đóng gói và chia sẻ sản phẩm. Đây là nền tảng phù hợp để tiếp tục phát triển các ứng dụng di động lớn hơn trong các bài tập tiếp theo.

## 9. Hướng dẫn chạy lại và đưa lên GitHub

Import dự án: vào MIT App Inventor, chọn Projects → Import project (.aia) from my computer, chọn file `app/GiaiToan_TranNhatNam.aia`. Chạy thử bằng Connect → AI Companion rồi quét mã QR bằng ứng dụng MIT AI2 Companion. Tạo file cài đặt bằng Build → Android App (.apk).

Cấu trúc thư mục dự án:

```text
MITAppInventor_GiaiToan_TranNhatNam_K235480106001/
├── README.md
├── app/
│   └── GiaiToan_TranNhatNam.aia
└── images/
    ├── H1-giao-dien-trang-tong-quan.png
    ├── H2-giao-dien-man-hinh-giai-toan.png
    ├── H3-giao-dien-trang-dien-thong-tin.png
    ├── H4-khoi-lenh-hien-thi-thong-tin.png
    ├── H5-khoi-lenh-xu-ly-chinh.png
    ├── H6-info-tac-gia.jpg
    ├── H7-demo-giai-toan.jpg
    └── H8-giao-dien-tong-quan.jpg
```

Đưa lên GitHub, thực hiện trong thư mục dự án:

```bash
git init
git add .
git commit -m "Hoan thanh ung dung Giai Toan Nhanh bang MIT App Inventor"
git branch -M main
git remote add origin <duong-dan-kho-luu-tru-github>
git push -u origin main
```

## Tài liệu tham khảo

- MIT App Inventor: https://appinventor.mit.edu/
- Môi trường phát triển trực tuyến: https://ai2.appinventor.mit.edu/
- Tài liệu khối lệnh toán học: https://ai2a.appinventor.mit.edu/reference/blocks/math.html
