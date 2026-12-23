# Nhiệm vụ 03 — Rà soát kỹ thuật và viết kịch bản chi tiết v1

Khi người dùng yêu cầu thực hiện file này, tiếp tục từ [Master Outline v2](master-outline-v2.md) và [Technical Research v1](technical-research-v1.md). Mốc tiếp theo là bàn giao bản nháp kịch bản đủ 4 chương để duyệt. Không làm lại outline từ đầu.

## 1. Phạm vi

- Đọc [CLAUDE.md](../../CLAUDE.md), [KICH_BAN.md](../../KICH_BAN.md) và [hướng dẫn hình ảnh](../../visual_ref/README.md). Giữ nguyên 4 chương, câu hỏi trọng tâm, thứ tự và 30 mã mục của v2. Giữ autorotation tại 03.08, liên kết với khớp một chiều ở 02.05.
- Tập trung vào cấu tạo và cách các bộ phận phối hợp. Áp dụng 6 nguyên tắc trong KICH_BAN.md ở cấp hệ thống. Viết thành lời kể tự nhiên, tránh đọc lần lượt tên các trường trong outline.
- Dùng Bell 407 với động cơ 250-C47B làm mẫu tham chiếu **tạm thời** để viết nhất quán. Chưa chốt biến thể sản xuất. Ghi rõ trong phần đầu bản nháp. Không lấy thông số riêng của 407GXi để lấp chỗ trống cho C47B.
- Viết bản review bằng tiếng Việt, kèm thuật ngữ tiếng Anh khi xuất hiện lần đầu. Ngôn ngữ thu âm, label, thời lượng mục tiêu, tỉ lệ khung hình và công cụ dựng vẫn đang mở. Nếu người dùng đã chốt thêm khi giao việc, áp dụng lựa chọn mới nhất.
- Dùng quy ước đánh số đoạn, voice, hình và thời lượng của YTMachine. Bỏ qua mặc định Shorts. Không sao chép lời dẫn, ảnh, model hay thương hiệu từ video tham chiếu.

## 2. Kiểm chứng trước khi viết

Rà lại bảng 79 nhận định và 13 điểm thiếu nguồn của v1. Tập trung vào các điểm ảnh hưởng trực tiếp đến câu thoại, cấu tạo, chiều chuyển động và hình cắt. Giữ mã tham chiếu để truy vết. Không mặc định một nhận định đã đúng chỉ vì bản trước đánh dấu đã xác minh.

| Mục | Việc cần xử lý |
|---|---|
| 02.01, 02.06 | Kiểm tra công suất, thời gian giới hạn, RPM và tỉ số truyền theo đúng cấu hình. Không dùng số liệu GXi cho C47B khi chưa có nguồn xác nhận độc lập. |
| 02.02 | Đối chiếu [CAA New Zealand, Rolls-Royce 250 Series III/IV, Rev. 1](https://www.aviation.govt.nz/assets/aircraft/type-acceptance-reports/Rolls-Royce-250-Series-III-IV-Rev1.pdf#page=7). Phân biệt nguyên lý buồng đốt reverse flow với hình học đường khí thực tế. Chỉ vẽ sơ đồ nguyên lý nếu thiếu bản cắt đúng biến thể. |
| 02.04 | Tra cùng báo cáo CAA và hồ sơ NTSB trong research v1. Kiểm tra FADEC một kênh và HMU của C47B so với FADEC hai kênh, FMU và FPPU của C47E/4. Ghi khác biệt vào tài liệu nghiên cứu. Trong lời dẫn chỉ kể cấu hình đang minh họa. |
| 03.07, 04.03 | Tách phase lag của blade khỏi góc bố trí linkage. Chưa có dữ liệu đúng hub thì không gán góc cố định cho lời dẫn hoặc chuyển động. |
| 03.08 | Tách autorotation thẳng đứng, bay tới và giai đoạn flare. Ba vùng đồng tâm chỉ minh họa trường hợp thẳng đứng. Diễn giải cơ chế trao đổi năng lượng, tránh biến đoạn này thành chỉ dẫn thao tác bay. |
| 04.02, 04.04 | Phân biệt chuyển động cần collective, swashplate và blade pitch. Nếu chưa biết chiều trượt cụ thể, thể hiện quan hệ thay đổi pitch bằng sơ đồ. |
| 04.05, 04.07 | Đọc lại mô tả vị trí servo đuôi trong NTSB và CIAIAC. Đối chiếu cấu hình máy bay và mốc vị trí. Nếu chưa giải quyết được, minh họa đường truyền lệnh bằng sơ đồ, không cố định vị trí lắp. Áp dụng nhất quán cả hai mục. |
| 04.08 | Bỏ cụm “nghiêng trong mặt phẳng ngang”. Nhìn từ sau, cho thấy đĩa rotor nghiêng sang bên quanh trục dọc máy bay và thành phần lực ngang bù lực đẩy ngang của rotor đuôi. Phân biệt độ nghiêng đĩa với góc lắp mast. Không gán góc 5° cho cảnh này. |

Tìm tài liệu công khai hợp pháp, ưu tiên tài liệu Bell, Rolls-Royce, FAA, EASA, CAA và báo cáo điều tra đúng cấu hình. Kiểm tra trang gốc nếu có thể. Ghi rõ nguồn chỉ đọc qua trích đoạn. Không mua tài liệu hoặc đăng nhập dịch vụ. Với chi tiết chưa đủ nguồn, bỏ con số hoặc dùng minh họa nguyên lý có nhãn. Tiếp tục viết các phần còn lại.

## 3. File bàn giao

Lưu trong cùng thư mục với file này. Không ghi đè bản cũ. Nếu tên đã tồn tại, đọc bản gần nhất và tăng số phiên bản.

### technical-research-v2.md

Cập nhật từ v1, giữ bảng kiểm chứng và danh mục nguồn. Đầu file tóm tắt thay đổi theo mã mục, bằng chứng mới và ảnh hưởng đến voice hoặc hình. Với mỗi nguồn mới, ghi tên tài liệu, cơ quan, phiên bản, URL và trang hoặc hình đã kiểm tra. Phân biệt nguyên lý chung, dữ liệu đúng biến thể và chi tiết chỉ quan sát trên một máy bay. Liệt kê riêng các cảnh phải dùng sơ đồ tạm.

### kich-ban-v1.md

Viết **lời dẫn hoàn chỉnh có thể đọc thành tiếng** cho cả 30 mục. Mỗi chương mở bằng câu hỏi trọng tâm. Mỗi mục có thể chia thành nhiều đoạn ngắn. Giữ mã mục cha và thêm số đoạn, ví dụ `02.05.01`, `02.05.02`. Dùng mẫu sau cho từng đoạn.

#### 02.05.01 — [Tên đoạn]

- **Voice** — Lời thuyết minh thực tế. Viết câu ngắn, rõ chủ thể và quan hệ nhân quả. Không đưa ghi chú nghiên cứu vào lời đọc.
- **Hình 3D** — Nêu bộ phận cần thấy, bộ phận đứng yên hoặc chuyển động, trình tự thay đổi và thời điểm đồng bộ với lời. Ghi rõ nếu dùng sơ đồ nguyên lý.
- **Label** — Chỉ ghi chữ cần hiện trên hình. Nếu không cần thì bỏ trường này.
- **Thời lượng dự kiến** — Số giây đọc và khoảng lặng bổ sung để quan sát chuyển động. Tránh cộng hai lần nếu lời và hình diễn ra đồng thời.
- **Nguồn và lưu ý dựng** — Ghi mã nguồn, trang hoặc mục tương ứng trong research v2. Đánh dấu chi tiết chưa được phép dựng như cấu tạo thực.

Kết ba chương đầu bằng câu nối dựa trên mối liên hệ vật lý với chương sau. Kết 04.09 bằng cảnh tổng hợp đường truyền công suất và đường điều khiển gặp nhau tại rotor. Không thêm chương thứ năm.

Đầu file có bảng thời lượng từng chương và tổng dự kiến. Ghi giả định tốc độ đọc và cách tính khoảng lặng. Không ép bản nháp theo thời lượng video gốc.

## 4. Tự kiểm và dừng duyệt

- Đối chiếu đủ 30 mã mục theo phân bố 5 / 8 / 8 / 9. Kiểm tra mã đoạn duy nhất, thời lượng cộng đúng và từng đoạn có cả lời lẫn hình.
- Rà để phát hiện chỗ lời và hình mâu thuẫn, thông số trộn biến thể hoặc chi tiết chưa xác minh nhưng được mô tả như đã chắc chắn.
- Đọc lại hai file đã lưu. Gửi đường dẫn, số đoạn, thời lượng từng chương, những điểm còn thiếu nguồn và các quyết định cần người dùng chốt trước khi thu âm hoặc dựng hình.
- Dừng tại bản nháp kịch bản. Giữ nguyên outline v2 và research v1. Chưa lập storyboard chi tiết, viết code, dựng model, thu âm hay render.
