# Nhiệm vụ 02 — Kiểm chứng kỹ thuật video Trực Thăng

Khi người dùng yêu cầu thực hiện file này, bắt đầu bước Technical Research từ [Master Outline v1](master-outline-v1.md). Mốc dừng sau outline trong [CLAUDE.md](../../CLAUDE.md) đã hoàn thành. Giữ nguyên bản v1 và tuân thủ [KICH_BAN.md](../../KICH_BAN.md).

## Kết quả cần bàn giao

Tạo hai file trong cùng thư mục với tài liệu này.

- `technical-research-v1.md` — bảng kiểm chứng 30 mục, danh mục nguồn và kết quả xử lý 13 điểm thiếu nguồn.
- `master-outline-v2.md` — bản đề xuất đã hiệu chỉnh theo bằng chứng, giữ 4 chương, câu hỏi trọng tâm, 30 mã mục và các trường của v1. Đầu file ghi ngắn gọn những thay đổi quan trọng, kèm mã mục. Nếu có bản mới hơn, đọc trước và tăng số phiên bản để tránh ghi đè.

Viết tiếng Việt, giữ thuật ngữ kỹ thuật tiếng Anh. Chưa viết voice-over, storyboard hay code. Chưa dựng model hoặc render.

## Phạm vi đã rõ và phần còn mở

- Mục tiêu là giải thích cấu tạo và cơ chế bằng animation 3D. Giữ autorotation ở 03.08 trong bản đề xuất và liên kết với khớp một chiều ở 02.05.
- Người dùng chưa chốt biến thể. Kiểm chứng nguyên lý chung trước. Dùng Bell 407GXi làm ứng viên đối chiếu, tách dữ liệu 407 đời đầu, 407GXi và dữ liệu chung cho dòng 407. Không tự chọn cấu hình sản xuất.
- Chưa cần chốt thời lượng, ngôn ngữ voice-over, label, tỉ lệ khung hình hay công cụ dựng để làm research. Giữ các quyết định còn mở ở cuối v2.

## Cách kiểm chứng

1. Đọc toàn bộ v1, gồm quy ước, nguồn và phụ lục. Rà từng mục từ 01.01 đến 04.09, bao gồm cả câu tóm tắt, mục tiêu người xem và chỉ dẫn hình ảnh. Tách các khẳng định có thể kiểm tra độc lập, nhất là số liệu, chiều quay, chiều dịch chuyển, đường truyền lực và quan hệ nhân quả.
2. Ưu tiên tài liệu đúng biến thể của Bell, Rolls-Royce và hồ sơ chứng nhận EASA hoặc FAA. Dùng FAA Helicopter Flying Handbook cho nguyên lý chung. Báo chuyên ngành là nguồn bổ trợ. Video và keyframe chỉ hướng dẫn cách trình bày hình ảnh.
3. Mở tài liệu gốc, đối chiếu đúng bảng, hình, mục và điều kiện áp dụng. Kiểm tra lại số trang suy ra từ văn bản trích xuất ở v1. Với số tự tính, ghi công thức, đơn vị và nguồn của từng đầu vào. Không suy ra cấu tạo bên trong chỉ từ việc hai thông số khớp nhau.
4. Gán trạng thái cho từng nhận định. Dùng **Đã xác minh**, **Cần sửa**, **Chưa đủ nguồn** hoặc **Phụ thuộc biến thể**. Ghi rõ nếu nguồn không truy cập được. Không tự điền số trang hay thông số. Khi hai nguồn mâu thuẫn, nêu khác biệt về đời máy, cấu hình hoặc điều kiện đo nếu xác định được.
5. Đối chiếu 13 dòng trong phụ lục v1 với bảng kiểm chứng, giữ nguyên mã 1–13 để truy vết. Bổ sung phát hiện mới nếu có. Với điểm chưa giải quyết, ghi tài liệu cần tìm và cách minh họa an toàn về mặt nội dung, chẳng hạn chuyển sang sơ đồ nguyên lý hoặc tạm bỏ con số.
6. Áp dụng sửa đổi nhất quán trong v2. Nếu chưa rõ chiều chuyển động, không để chỉ dẫn animation hoặc mục tiêu người xem khẳng định chiều đó. Phân biệt rõ mô hình minh họa với cấu tạo thực tế của máy bay.

## Những điểm cần ưu tiên

| Mục | Việc cần làm |
|---|---|
| 02.01, 02.06 | Đối chiếu 862 SHP và 674 SHP trong bảng Engine Rating và Transmission Rating của GXi. Ghi rõ ý nghĩa, điều kiện và giới hạn thời gian của từng mức. Kiểm tra riêng tốc độ trục vào, tốc độ rotor và tỉ số truyền. |
| 03.07, 04.03 | Phân biệt độ lệch pha giữa cyclic pitch và flapping với góc bố trí liên kết điều khiển. Nêu rõ hai đại lượng được so sánh. Không khóa 90° hoặc “một phần tư vòng” cho hub cụ thể nếu thiếu nguồn đúng cấu hình. |
| 03.08 | Đối chiếu vertical và forward autorotation. Mô tả khi nào có thể vẽ ba vùng đồng tâm và cách chúng thay đổi khi bay tới. Tách cơ chế duy trì rotor RPM khỏi quá trình flare. |
| 04.02, 04.04 | Phân biệt chiều kéo cần collective, chiều trượt swashplate và chiều đổi blade pitch. Rà cả câu “Nâng cả swashplate” và “collective nâng cả cụm” trong v1. |
| 04.08 | Kiểm tra hướng nghiêng mast, mặt phẳng đo và vai trò của góc đó. Không dùng góc nghiêng dọc để minh họa bù trôi ngang nếu không có bằng chứng phù hợp. |

Hai tài liệu bắt đầu tra cứu là [Bell 407GXi Product Specifications](https://www.bellflight.com/-/media/site-specific/bell-flight/documents/products/407-gxi/bell-407gxi-product-specifications.pdf?hash=D51F2D33A9C42618354EE89506B5BB89&la=en) và [FAA Helicopter Flying Handbook](https://www.faa.gov/sites/faa.gov/files/helicopter_flying_handbook.pdf). Kiểm tra phiên bản và phạm vi áp dụng trước khi trích dẫn.

## Mẫu bảng trong technical-research-v1.md

| Mã mục | Nhận định v1 | Biến thể và điều kiện | Trạng thái | Bằng chứng | Sửa nội dung và hình 3D |
|---|---|---|---|---|---|

Mỗi nhận định một dòng. Cột bằng chứng ghi mã nguồn cùng trang in, mục, bảng hoặc hình cụ thể. Danh mục nguồn ghi cơ quan phát hành, tên tài liệu, phiên bản hoặc ngày nếu có và URL trực tiếp. Với điểm chưa có bằng chứng, ghi rõ khoảng trống.

## Tự kiểm và bàn giao

- Kiểm tra đủ 30 mã mục theo phân bố 5 / 8 / 8 / 9 và đủ 13 điểm trong phụ lục. Mỗi điểm phải có kết quả hoặc lý do còn mở.
- Đọc lại cả hai file, kiểm tra mã nguồn tham chiếu và đối chiếu v2 với bốn câu hỏi trong KICH_BAN.md.
- Gửi đường dẫn hai file, tóm tắt các sửa đổi quan trọng và liệt kê những cảnh còn phải chờ xác minh. Tách câu hỏi cần người dùng quyết định khỏi việc còn thiếu tài liệu.
- Dừng để người dùng duyệt bản nghiên cứu và outline mới.
