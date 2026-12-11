# ITSC Solutions · Hướng dẫn cho đội thi

Bốn thành viên cùng clone repo đội do BTC gửi, nhận Issue và gửi PR về `main` của đội mình.

## Khi nhận link repo

1. Mở link repo BTC gửi. Nếu không truy cập được, báo người gửi link để được cấp quyền.
2. Clone repo về máy, mở thư mục bằng VS Code rồi chạy `git status` trong terminal. [Hướng dẫn từng bước trên Windows](../windows-setup.md)
3. Mở Issue **Xác nhận môi trường của từng thành viên** do BTC tạo sẵn. Mỗi bạn bình luận vào cùng Issue, ghi mình đã clone thành công hoặc đang vướng ở bước nào.
4. Thống nhất một bạn cập nhật bảng thành viên bên dưới qua PR.

## Khi có đề

Đọc [đề chính thức](../project-brief.md), chọn một việc người dùng cần làm từ đầu đến cuối và chốt tiêu chí nghiệm thu. Dùng [playbook bốn thành viên](../team-playbook.md) để chia Issue và ghép bản đầu tiên.

## Làm việc cùng đội

Nhận Issue, sửa trên branch riêng, chạy thử rồi gửi PR để một đồng đội khác review và approve. Nhánh tính năng dùng `feature/<ten-tinh-nang>`, nhánh sửa lỗi dùng `fix/<ten-loi>`. Mọi thay đổi vào `main` đều qua PR. Mỗi người cần **ít nhất hai PR hợp lệ đã merge**. [Hướng dẫn GitHub](../github-workflow.md) · [Bảng theo dõi đóng góp](team-progress.md)

Có thể dùng AI để hỗ trợ từng Issue. Trước khi gửi thay đổi, tự đọc code, chạy thử và giải thích được kết quả. [Dùng AI khi làm Issue](../team-playbook.md#khi-dùng-ai-cho-một-issue)

## Phần đội cập nhật để bàn giao

### Cách chạy

Chờ đề và stack chính thức. Trong PR khởi tạo sản phẩm, người dựng khung thay đoạn này bằng thư mục mã, công cụ cần cài, cấu hình, lệnh cài và chạy, cùng một thao tác kiểm tra và kết quả mong đợi. Một đồng đội làm lại từ bản clone mới.

### Thông tin sản phẩm và đội

| Nội dung | Đội điền khi có thông tin |
|---|---|
| Sản phẩm | Tên, người dùng, vấn đề, mục tiêu và các chức năng đã hoàn thành |
| Hồ sơ | Link repo, slide tối đa 10 trang và video demo dự phòng tối đa 2 phút. Thêm link chạy online nếu có |

| Thành viên | Link GitHub cá nhân | Phần việc phụ trách |
|---|---|---|
| Thành viên 1 | Cập nhật | Cập nhật |
| Thành viên 2 | Cập nhật | Cập nhật |
| Thành viên 3 | Cập nhật | Cập nhật |
| Thành viên 4 | Cập nhật | Cập nhật |

### Tài liệu hỗ trợ

[Cách chia việc và đặt thư mục mã](../team-playbook.md) · [Checklist kiểm thử và bàn giao](../testing-and-demo.md)
