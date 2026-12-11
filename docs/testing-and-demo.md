# Kiểm thử và chuẩn bị demo

## Khi có sản phẩm

Với mỗi Issue, xác định trường hợp thành công, dữ liệu sai và dữ liệu trống phù hợp. Kiểm tra lỗi nhập liệu, phản hồi cho người dùng và tránh crash ở luồng chính. Chỉ áp dụng các trường hợp có liên quan đến tính năng thật.

Ghi bằng chứng trong PR theo mẫu:

| Trường hợp | Bước kiểm tra / dữ liệu an toàn | Mong đợi | Kết quả thực tế |
|---|---|---|---|
| Đội bổ sung | Đội bổ sung | Đội bổ sung | Chưa kiểm tra |

Không tự đặt ngưỡng coverage thành điều kiện cuộc thi. Nếu deploy được yêu cầu, bổ sung cách cấu hình môi trường và kiểm tra trên bản đã deploy; không đưa secret vào repository.

## Checklist bàn giao sản phẩm

- [ ] `main` chạy ổn định, thay đổi sản phẩm đã merge và kiểm tra phù hợp.
- [ ] README có tên, mục tiêu, phạm vi hoàn thành, giới hạn và hướng dẫn clone/cài/chạy đã thử lại.
- [ ] README có phân công bốn thành viên, GitHub cá nhân và link slide/video.
- [ ] Từng thành viên đủ hai PR hợp lệ đã merge, có review chéo.
- [ ] Repo không chứa secret hoặc dữ liệu cá nhân không cần thiết.
- [ ] Link repo, slide và video được cập nhật lên Master Sheet theo hướng dẫn BTC.
- [ ] Người nhận có quyền truy cập; thử link bằng tài khoản khác được cấp quyền.

## Slide và trình bày

Slide tối đa 10 trang, tập trung vào vấn đề, giải pháp, kiến trúc thực tế, kết quả, phân công và bài học. Phân vai nói giữa thành viên, tập phần pitch và live demo trong khung 10 phút; chuẩn bị giải thích mã nguồn và trả lời Q&A.

## Video và dự phòng

Video demo bắt buộc, tối đa 2 phút, thể hiện luồng chính với hình rõ và thuyết minh hoặc phụ đề. Kiểm tra phát được cả hình và tiếng, link truy cập đúng; chuẩn bị bản tải local để dự phòng. Thử live demo với dữ liệu mẫu an toàn và thiết bị trình chiếu. Khi gặp sự cố, phối hợp BTC chuyển sang video theo quy chế.
