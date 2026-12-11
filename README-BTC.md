# Vận hành cuộc thi ITSC Solutions

## Trước khi bàn giao

1. **Tại repo sự kiện**, BTC duyệt [đề chính thức](docs/project-brief.md), tiêu chí nghiệm thu và yêu cầu bàn giao. Khi xuất bản, kiểm tra danh sách file được đưa lên GitHub. Master Sheet nội bộ ở workspace đã được liệt kê trong `.gitignore` và chỉ dành cho BTC.
2. **Tại repo template phát triển riêng**, mentor chuyển các file theo [bảng nguồn và vị trí đích](docs/repository-layout.md). Ghi link repo template vào trang chính khi sẵn sàng bàn giao.
3. **Khi đã chốt stack**, thêm khung mã, phiên bản công cụ, cấu hình mẫu nếu cần và CI chạy các lệnh kiểm tra của sản phẩm vào template. Nhờ một người clone mới trên Windows, cài, chạy và kiểm tra theo README. Nếu phát repo sớm để onboarding, ghi rõ phần đang chờ.
4. **Trên GitHub**, xác nhận owner và quyền truy cập, bật Template repository tại **repo template phát triển**, rồi dùng **Use this template** ba lần từ cùng một bản để tạo ba repo đội. Cập nhật đường dẫn đã công bố trên [trang sự kiện](README.md).

## Bàn giao từng repo đội

- [ ] Thêm đúng bốn thành viên với quyền ghi và mentor/backup với quyền phù hợp. Điền tên đội, liên hệ mentor và link đề trong README của đội.
- [ ] Bật Issues. Kiểm tra mẫu Issue/PR và cấu hình nhánh `main` yêu cầu PR với ít nhất một approval của đồng đội. Thử bằng quyền thành viên. Nếu gói GitHub có giới hạn, báo BTC để thống nhất cách review.
- [ ] Khi đã có CI sản phẩm, mở PR thử rồi mới đặt check tương ứng là bắt buộc.
- [ ] BTC mở Issue **Xác nhận môi trường của từng thành viên** với nội dung mẫu bên dưới, gửi link repo và link Issue cho cả đội. Kiểm tra bốn phản hồi và hỗ trợ bạn còn vướng.
- [ ] Thống nhất cách tính PR hợp lệ với mentor của ba đội và thông báo cho thành viên.

**Nội dung Issue để gửi cho cả đội**

> Mỗi bạn mở [hướng dẫn clone trên Windows](docs/windows-setup.md), clone repo đội và chạy `git status`. Bình luận vào Issue này để xác nhận đã mở được repo hoặc ghi bước đang vướng. Mentor đóng Issue khi đủ bốn xác nhận.

Khi dán nội dung vào repo đội, dùng URL của hướng dẫn trên repo sự kiện. BTC xác nhận cách tính PR onboarding theo thể lệ.

## Trong cuộc thi

| Khi có thay đổi | Người phụ trách thực hiện ở đâu? |
|---|---|
| BTC sửa đề hoặc tiêu chí | Merge vào repo sự kiện rồi thông báo cho cả ba đội cùng link đề chính thức. |
| Có bản sửa khung mã hoặc CI | Merge vào repo template phát triển. Với các đội đã nhận repo, mở PR tại từng repo bị ảnh hưởng, dẫn link bản sửa nguồn và theo dõi đến khi ghép xong. |
| Một đội phát triển tính năng hoặc báo lỗi | Thành viên mở Issue, tạo nhánh và review PR ngay trong repo đội. Mentor theo dõi tiến độ ở đó. |
| Trainer tổ chức WS1 | Chuẩn bị bản sao thực hành theo [hướng dẫn workshop](workshops/ws1/README.md), cấp quyền và gửi link riêng cho buổi học. |

## Khi nhận sản phẩm

Mở README từng đội, thử chạy từ bản clone mới, đối chiếu PR đã merge của từng thành viên và kiểm tra quyền xem slide, video. Ghi kết quả vào bảng theo dõi nội bộ của BTC. [Checklist bàn giao](docs/testing-and-demo.md)
