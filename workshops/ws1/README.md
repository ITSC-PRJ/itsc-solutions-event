# WS1 · Bài thực hành PR đầu tiên

Trainer chuẩn bị bản sao thực hành có thư mục workshop và cấp quyền cho người học. Thực hiện các lệnh Git từ thư mục gốc của bản sao.


Bài này dành cho WS1. Trainer có thể demo trên repo thực hành riêng. Sau khi clone repo thực hành, mở thư mục `workshops/ws1/starter/` trong File Explorer và nhấp đúp `index.html`. Bấm **Kiểm tra JavaScript** để thấy trang hoạt động trước khi sửa. Mục tiêu là thấy một thay đổi cụ thể khi đi qua các bước GitHub.

1. Trên bản sao dùng cho WS1, vào **Issues → New issue**. Tạo Issue **Đổi lời giới thiệu trên trang mẫu** và tự nhận việc. Tiêu chí hoàn thành là thấy lời giới thiệu mới khi tải lại trang và nút kiểm tra vẫn hoạt động.
2. Mở terminal PowerShell trong thư mục repo. Đồng bộ `main` và tạo nhánh riêng.

   ```powershell
   git switch main
   git pull --ff-only origin main
   git switch -c feature/doi-loi-gioi-thieu
   ```

3. Trong VS Code, mở `workshops/ws1/starter/index.html`. Tìm dòng **Nhóm chúng mình đã sẵn sàng bắt đầu.** và thay bằng một câu giới thiệu ngắn do đội thống nhất. Lưu, tải lại trang, kiểm tra chữ đã đổi và bấm lại nút.
4. Đọc phần thay đổi rồi lưu commit và đẩy nhánh lên GitHub.

   ```powershell
   git diff
   git add workshops/ws1/starter/index.html
   git commit -m "chore: doi loi gioi thieu tren trang mau"
   git push -u origin feature/doi-loi-gioi-thieu
   ```

5. Trên GitHub, mở PR vào `main`. Ghi `Closes #12` với số Issue thật, mô tả kết quả chạy thử và nhờ một đồng đội **Approve**. Khi đủ review và kiểm tra đạt, merge theo quy trình ở trên.

**Hoàn thành** khi PR hiện **Merged** và trang trên `main` có lời giới thiệu mới. Đây là một bài thực hành chung của đội. Các bạn khác có thể nhận Issue khác từ [danh sách khởi động](#issue-thực-hành) thay vì cùng sửa một dòng. BTC xác nhận cách tính PR thực hành vào chỉ tiêu thi.

## Issue thực hành


Hai Issue dưới đây dành cho buổi thực hành. Trainer có thể tạo chúng trong repo demo.

### Task: Đổi lời giới thiệu trên trang mẫu

- Mục tiêu: thực hiện một vòng Issue → sửa mã → review → merge.
- Hướng tiếp cận: giao một bạn làm theo [bài PR đầu tiên](README.md). Một bạn khác kiểm tra trong trình duyệt và review.
- Nghiệm thu: lời giới thiệu mới hiện trên trang, nút JavaScript còn hoạt động, PR liên kết Issue và có approval của đồng đội.
- Kiểm tra: mở `workshops/ws1/starter/index.html`, tải lại và thử nút. Ghi kết quả trong PR.

### Task: Kiểm tra trang mẫu trên máy khác

- Mục tiêu: xác nhận bạn chưa tham gia viết mã có thể mở và chạy trang mẫu.
- Hướng tiếp cận: làm theo README trên Windows, thử ở cửa sổ hẹp và dùng phím Tab/Enter.
- Nghiệm thu: ghi hệ điều hành, trình duyệt và kết quả. Nếu có lỗi, tạo Bug Report với các bước tái hiện.


## Kiểm tra trang mẫu


Mở `workshops/ws1/starter/index.html` trực tiếp trong trình duyệt. Dùng các bước sau khi sửa trang hoặc review PR.

| Thao tác | Kết quả mong đợi |
|---|---|
| Mở trang khi không có mạng | Hiện tiêu đề, lời giới thiệu và giao diện |
| Bấm **Kiểm tra JavaScript** | Hiện **JavaScript đang hoạt động.** |
| Tải lại, dùng Tab đến nút rồi nhấn Enter | Nút có viền focus và thông báo hiện lại sau Enter |
| Thu cửa sổ về chiều rộng điện thoại | Chữ đọc được, trang không phải cuộn ngang |

Workflow [WS1](../../.github/workflows/ws1.yml) chạy `node --check workshops/ws1/starter/app.js` trên PR vào `main` và khi push lên `main` có thay đổi ở WS1 hoặc chính workflow. Nếu máy đã có Node, có thể chạy lại lệnh từ thư mục repo. Lệnh kiểm tra cú pháp, còn hiển thị và tương tác được kiểm tra theo bảng trên.
