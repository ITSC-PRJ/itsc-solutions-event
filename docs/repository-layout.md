# Bàn giao giữa mentor phụ trách template và mentor phụ trách đội

## Chuẩn bị repo template phát triển

Mentor dựng template trong repo GitHub riêng. Bảng dưới là danh sách file cần chuyển từ repo sự kiện và cách đặt chúng ở repo đích.

| Nguồn trong repo sự kiện | Vị trí trong template | Nội dung cần hoàn thiện |
|---|---|---|
| [README đội](team-resources/team-readme.md) | `README.md` | Gắn URL chính thức của đề và hướng dẫn ở repo sự kiện. Đặt link bảng tiến độ về `docs/team-progress.md`. Ghi cách cài, chạy và kiểm tra từ thư mục gốc khi đã có mã. |
| [Quy ước đóng góp](team-resources/contributing.md) | `CONTRIBUTING.md` | Dùng URL của hướng dẫn GitHub ở repo sự kiện. Giữ cách nhận Issue và review thống nhất cho ba đội. |
| [Bảng tiến độ](team-resources/team-progress.md) | `docs/team-progress.md` | Để trống bốn hàng cho thành viên điền tại từng repo đội. |
| [Mẫu GitHub](team-resources/github/) | `.github/ISSUE_TEMPLATE/` và `.github/PULL_REQUEST_TEMPLATE.md` | Giữ nguyên cấu trúc bên trong thư mục nguồn. Mở thử một Issue và một PR để kiểm tra biểu mẫu. |

Sau khi duyệt stack, đặt mã khởi đầu và test theo cấu trúc mặc định của framework. Ghi chính xác file khởi chạy, thư mục mã và lệnh kiểm tra trong README. Đặt workflow kiểm tra sản phẩm ở `.github/workflows/`, chạy cùng lệnh đã hướng dẫn cho thành viên. Workshop, giáo án và Master Sheet nằm ngoài danh sách file phát cho đội.

**Điểm bàn giao:** mentor thứ hai clone template vào thư mục mới, mở các link trong README, cài và chạy theo hướng dẫn rồi tự kiểm tra kết quả. Nếu mới bàn giao để onboarding, đánh dấu phần chưa có mã và thử luồng clone → Issue → PR. BTC dùng bản đã kiểm tra để tạo ba repo. [Checklist cấp quyền và bàn giao](../README-BTC.md)

## Tiếp nhận từng repo đội

Repo đội kế thừa cấu trúc của template. Mentor điền tên đội và liên hệ trong README, mở Issue môi trường rồi gửi link cho bốn thành viên. Khi bắt đầu phát triển, đội duy trì ba phần sau:

| Vị trí | Nội dung thuộc về đội |
|---|---|
| `README.md` | Tên sản phẩm, phạm vi đã làm, cách chạy bản hiện tại, link slide và video khi bàn giao. |
| Mã và test ở vị trí đã ghi trong README | Tính năng, dữ liệu mẫu cần thiết và cách kiểm tra luồng chính. |
| Issues, PR và `docs/team-progress.md` | Việc đã giao, bằng chứng review và link các PR đã merge của từng người. |

Khi template có bản sửa sau ngày bàn giao, mentor phụ trách template dẫn link PR nguồn và phối hợp với mentor từng đội mở PR áp dụng tại repo bị ảnh hưởng. Mentor đội thử lại với mã hiện tại trước khi merge.
