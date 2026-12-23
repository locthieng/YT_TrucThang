# Trực Thăng — Hướng dẫn cho Claude

## Nhiệm vụ đầu tiên

Khi người dùng yêu cầu bắt đầu, hãy **viết Master Outline bằng tiếng Việt cho cả 4 chương** và lưu tại `scripts/truc-thang/master-outline-v1.md`. Tạo thư mục nếu thiếu. Nếu đã có bản trước, đọc bản mới nhất và lưu lần sửa tiếp theo với số phiên bản tăng dần. Giữ nguyên các bản cũ.

Mục tiêu của video là giúp người xem hình dung cấu tạo bên trong trực thăng và hiểu cách các cơ cấu phối hợp để tạo ra chuyến bay. Dùng animation 3D để giải thích chuyển động. Giữ trọng tâm ở kiến thức cơ khí, tránh thêm tình huống giật gân.

## Tài liệu cần đọc trước khi viết

1. [KICH_BAN.md](KICH_BAN.md) là chuẩn nội dung đã chốt. Giữ nguyên tên, thứ tự và câu hỏi trọng tâm của 4 chương. Áp dụng 6 nguyên tắc triển khai cho từng hệ thống.
2. [visual_ref/README.md](visual_ref/README.md) là hướng dẫn hình ảnh. Tra [manifest.json](visual_ref/manifest.json) theo `section` hoặc `tags`, rồi mở keyframe liên quan. Dùng `sheets/` trong `visual_ref/` để xem nhịp cảnh. Chỉ dùng tư liệu Animagraffs để tham khảo. Viết lời mới và tự thiết kế hình, không đưa ảnh, model hoặc thương hiệu của video gốc vào sản phẩm.
3. [ytmachine.skill](ytmachine.skill) là gói ZIP. Đọc `ytmachine/SKILL.md` trong gói nếu chưa có skill tương ứng. Có thể đọc trực tiếp mà không cần cài đặt. Tham khảo cách chia đoạn, ghi nguồn, quản lý phiên bản và duyệt preview. Khi đến bước dựng hình, đọc thêm `ytmachine/anatomy/GUIDE.md` và `ytmachine/remotion/GUIDE.md`.

Ưu tiên yêu cầu mới nhất của người dùng và nội dung đã chốt trong `KICH_BAN.md`. Các mặc định Shorts 9:16, nền tối và hạn chế label của YTMachine không tự động áp dụng cho video này.

## Cách viết Master Outline

Mở mỗi chương bằng câu hỏi trọng tâm. Chia chương thành các mục có mã ổn định như `01.01`, `01.02`, `02.01`. Với mỗi mục, ghi rõ người xem sẽ hiểu điều gì và hình ảnh nào giúp họ hiểu.

| Trường | Nội dung cần viết |
|---|---|
| Hệ thống | Tên tiếng Việt và thuật ngữ tiếng Anh khi xuất hiện lần đầu |
| Vị trí và chức năng | Hệ thống nằm ở đâu, đảm nhiệm việc gì? |
| Cấu tạo và cơ chế | Bộ phận nào đứng yên, bộ phận nào chuyển động, lực hoặc chuyển động truyền qua đâu? Với kết cấu tĩnh, mô tả liên kết và đường truyền tải. |
| Liên kết và vai trò tổng thể | Hệ thống nhận gì, tác động lên bộ phận nào và đóng góp gì cho chuyến bay? |
| Hình minh họa 3D | Mô tả góc nhìn, chi tiết cần làm nổi bật và chuyển động cần quan sát. Ghi tên keyframe tham khảo nếu đã xem. |
| Kiểm chứng | Ghi nguồn đã đọc kèm trang hoặc mục nếu có. Đánh dấu “Cần kiểm chứng” cho chi tiết chưa xác minh. |

Kết mỗi chương bằng một câu nối sang chương sau dựa trên quan hệ vật lý giữa các hệ thống. Kết chương 4 bằng phần tổng hợp trả lời câu hỏi điều khiển. Không thêm chương thứ 5. Cuối file, liệt kê các điểm còn thiếu nguồn và quyết định cần người dùng chốt.

## Giới hạn của bản đầu

- Bell 407 là mẫu trong video tham khảo. Mẫu trực thăng sản xuất, thời lượng, ngôn ngữ voice-over, tỉ lệ khung hình và công cụ dựng vẫn đang mở. Có thể viết outline theo nguyên lý chung ngay. Tách riêng chi tiết phụ thuộc biến thể máy bay.
- Phân biệt tài liệu tham khảo hình ảnh với nguồn kỹ thuật. Ưu tiên tài liệu của nhà sản xuất và tài liệu hàng không chính thống. Không tự điền số liệu, nguồn hay timestamp.
- Chưa viết lời thoại hoàn chỉnh, code, cài dependency, dựng model hoặc render ở bước này.

## Bàn giao và các bước tiếp theo

Sau khi lưu, đọc lại file và đối chiếu từng chương với `KICH_BAN.md`. Gửi đường dẫn, tóm tắt phạm vi 4 chương và nêu các quyết định còn mở để người dùng duyệt. **Dừng tại Master Outline** cho đến khi người dùng chốt bước tiếp theo.

Sau khi duyệt, lần lượt kiểm chứng kỹ thuật, viết kịch bản đánh số đoạn gồm lời thoại, hình và thời lượng, lập storyboard và danh sách asset. Thống nhất công cụ dựng trước khi triển khai code. Duyệt hình tĩnh và chuyển động cơ khí mẫu trước khi dựng toàn bộ video.
