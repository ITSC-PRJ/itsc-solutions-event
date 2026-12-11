# ITSC Solutions · Cuộc thi Mini-Project

Ba đội, mỗi đội bốn thành viên, cùng xây dựng một sản phẩm giải quyết vấn đề của CLB học thuật. Đây là repo sự kiện của BTC. Người dự thi đọc đề và học workshop ở đây, sau đó nhận việc và làm sản phẩm trong repo riêng của đội.

**Hiện trạng:** BTC đang chốt đề chi tiết, tiêu chí nghiệm thu và stack. WS1 đã có bài thực hành. WS2 và WS3 đã có chỗ để mentor soạn nội dung. [Xem các quyết định đang chờ trong đề chính thức](docs/project-brief.md)

## Hệ thống repo và cách làm việc

| Nơi làm việc | Người cập nhật | Thay đổi được gửi vào đây |
|---|---|---|
| **Repo sự kiện** · trang bạn đang đọc | BTC và mentor | Đề, hướng dẫn chung và bài workshop. Khi sửa đề, BTC công bố một lần tại đây và gửi link cho ba đội. |
| **Repo template phát triển** · chờ link | Mentor chuẩn bị khung sản phẩm | README cho đội, mẫu Issue/PR, mã khởi đầu và lệnh kiểm thử khi chốt stack. BTC dùng cùng một bản để tạo ba repo đội. |
| **Repo đội 1, đội 2, đội 3** · BTC gửi link riêng | Bốn thành viên của từng đội | Issue tính năng, nhánh làm việc, PR vào `main`, bản chạy và hồ sơ demo. Mentor theo dõi trên repo của đội mình. |

**Trước khi thi**, BTC chốt đề, mentor thử template từ bản clone mới, rồi BTC tạo repo và cấp quyền cho từng đội. **Khi nhận repo**, mỗi bạn clone đúng repo đội và phản hồi vào Issue kiểm tra môi trường do BTC mở sẵn. **Trong cuộc thi**, đội chọn một luồng, chia Issue, review và merge từng thay đổi. **Khi bàn giao**, đội ghi cách chạy, kết quả kiểm thử và link demo trong README sản phẩm.

## Workshop

| Buổi | Mục tiêu | Tài liệu và trạng thái |
|---|---|---|
| WS1 · Git và GitHub | Đi từ Issue qua nhánh riêng đến một PR được đồng đội review | [Bài thực hành và trang mẫu](workshops/ws1/README.md) |
| WS2 · Core Build và review PR | Ghép một luồng tính năng và kiểm tra kết quả sau khi merge | [Khung bài để mentor hoàn thiện](workshops/ws2/README.md) |
| WS3 · Kiểm thử và demo | Chạy thử sản phẩm từ README và chuẩn bị minh chứng bàn giao | [Khung bài để mentor hoàn thiện](workshops/ws3/README.md) |

Mỗi mentor sửa README trong thư mục buổi mình nhận, đặt mã ví dụ hoặc dữ liệu thực hành cạnh bài và mở PR về repo sự kiện. Một mentor khác làm thử theo hướng dẫn trước khi công bố. Nếu bài học dẫn đến thay đổi khung sản phẩm dùng chung, mở PR riêng tại repo template.

## Bản đồ tài liệu

| Bạn cần làm gì? | Mở ở đâu? |
|---|---|
| Xem phạm vi đề và nội dung chờ BTC chốt | [Đề chính thức](docs/project-brief.md) |
| Vận hành ba đội, cấp quyền, tiếp nhận sản phẩm | [README dành cho BTC](README-BTC.md) |
| Chuẩn bị template hoặc tiếp nhận repo đội với vai trò mentor | [Cấu trúc repo, vị trí file và cách nghiệm thu](docs/repository-layout.md) · [Bộ mẫu nguồn](docs/team-resources/) |
| Clone repo lần đầu, tạo nhánh và gửi PR | [Chuẩn bị trên Windows](docs/windows-setup.md) · [Quy trình GitHub](docs/github-workflow.md) |
| Chia việc, thống nhất dữ liệu và ghép luồng đầu tiên | [Playbook cho bốn thành viên](docs/team-playbook.md) |
| Theo dõi đóng góp hoặc chuẩn bị demo | [Mẫu bảng tiến độ của đội](docs/team-resources/team-progress.md) · [Checklist kiểm thử và bàn giao](docs/testing-and-demo.md) |
| Góp ý hoặc cập nhật tài liệu sự kiện | [Quy trình đóng góp](CONTRIBUTING.md) |

Các trang hướng dẫn và mẫu dùng chung nằm trong `docs/`. Giáo án, mã ví dụ và dữ liệu riêng từng buổi nằm trong `workshops/ws1/`, `ws2/`, `ws3/`. Workflow của repo này kiểm tra ví dụ JavaScript trong WS1. [Cấu hình CI của WS1](.github/workflows/ws1.yml)
