# CredBox

CredBox là kho tài khoản cá nhân của Nhóm 5 · VKU. Trang **Tổng quan** hiển thị số liệu của kho và có mục **Giới thiệu CredBox**. Kho mới bắt đầu trống.

## Sử dụng

1. Chọn **Thêm tài khoản** rồi tạo mật khẩu chính có ít nhất 8 ký tự để mở kho. Hãy giữ mật khẩu chính ở nơi an toàn vì ứng dụng không có chức năng khôi phục.
2. Nhập thông tin đăng nhập của dịch vụ và lưu. Vào **Kho tài khoản** để tìm, xem hoặc chỉnh sửa thông tin đã lưu.
3. Vào **Kiểm tra bảo mật** để xem mật khẩu dưới 8 ký tự, mật khẩu trùng giữa các tài khoản, mật khẩu đã bị lộ và trạng thái xác thực hai yếu tố. Trạng thái 2FA hiện luôn là "Chưa xác minh" vì chưa có nguồn dữ liệu thật; với Google, Facebook, Instagram, Microsoft, GitHub và X, phần chi tiết tài khoản có liên kết tới trang cài đặt 2FA chính thức.
4. Chọn một tài khoản rồi mở **Lịch sử đăng nhập** để xem các phiên đã lưu của tài khoản đó.
5. Trong **Cảnh báo**, xem tin rò rỉ của các dịch vụ đã lưu và chọn tài khoản cần xử lý để xem chi tiết.
6. Chọn **Khóa kho** khi dùng xong. Khi tải lại trang, nhập mật khẩu chính để mở kho.

Dữ liệu được mã hóa và lưu riêng trong trình duyệt tại địa chỉ web bạn đang sử dụng. Xóa dữ liệu của trang sẽ xóa cả kho. Trình duyệt khác, thiết bị khác hoặc địa chỉ web khác có kho riêng.

### Kiểm tra trực tuyến

Sau khi mở khóa kho, CredBox gửi hai loại yêu cầu ra ngoài:

- Tới [Pwned Passwords](https://haveibeenpwned.com/API/v3#PwnedPasswords): chỉ 5 ký tự đầu của mã băm SHA-1 của từng mật khẩu, không gửi mật khẩu.
- Tới [Have I Been Pwned](https://haveibeenpwned.com/API/v3#BreachesForDomain): tên miền của các dịch vụ đã lưu, để lấy danh sách sự cố rò rỉ đã công bố.

Kết quả chỉ nằm trong bộ nhớ và bị xóa khi khóa kho. Nếu không có mạng, phần chi tiết tài khoản ghi “Chưa kiểm tra được”.

## Mở trên máy bằng Arch Linux

Mở Terminal (cửa sổ nhập lệnh) trong thư mục dự án có chứa thư mục `website`. Nếu máy đã có Python 3, chạy lệnh sau bằng tài khoản bình thường.

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory website
```

- `python3` chạy Python. Tùy chọn `-m` yêu cầu Python chạy mô-đun có tên `http.server`, chương trình phục vụ các tệp web có sẵn.
- `8000` là cổng để trình duyệt kết nối. `--bind 127.0.0.1` chỉ cho phép truy cập từ chính máy đang chạy lệnh.
- `--directory website` chọn thư mục chứa các tệp web, tính từ thư mục hiện tại.

Khi Terminal hiện `Serving HTTP`, mở [CredBox trên máy](http://127.0.0.1:8000) trong trình duyệt. Bạn sẽ thấy trang Tổng quan. Để kiểm tra việc lưu, thêm một tài khoản, tải lại trang rồi mở khóa và tìm lại tài khoản vừa thêm. Nhấn **Ctrl+C** trong Terminal để dừng máy chủ. Lần sau hãy dùng cùng trình duyệt và địa chỉ này để mở lại kho.

Nếu đưa lên máy chủ, hãy phục vụ toàn bộ nội dung thư mục `website` qua HTTPS để trình duyệt cho phép mã hóa kho.

## Thành phần và giấy phép

Phông chữ Geist và giấy phép SIL OFL nằm trong `assets/fonts/`. Biểu tượng giao diện Lucide (ISC) nằm trong `index.html`. Nguồn các logo dịch vụ ghi ở `assets/icons/icons-credits.json`. Tên và logo dịch vụ thuộc về chủ sở hữu.
