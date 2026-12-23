# Trực thăng: Master Outline v1

**Thể loại:** Technical Documentary, animation 3D
**Trạng thái:** bản đầu, chờ duyệt. Chưa có lời thoại, storyboard, model hay code.
**Chuẩn nội dung:** `KICH_BAN.md` (4 chương, giữ nguyên thứ tự và câu hỏi trọng tâm)

## Mạch của toàn video

| Chương | Nội dung | Câu hỏi trọng tâm | Trả lời ngắn |
|---|---|---|---|
| 01 | Tổng quan, thân máy bay | Trực thăng được cấu tạo như thế nào? | Một khung nhẹ treo dưới rotor, mang mọi hệ thống còn lại |
| 02 | Động cơ, hộp số, truyền động | Năng lượng đến từ đâu? | Nhiên liệu thành chuyển động quay, rồi đổi tốc độ và hướng để tới hai rotor |
| 03 | Khí động học, cánh quạt | Làm sao nó bay lên được? | Các blade quay đẩy không khí xuống và nhận lực nâng |
| 04 | Swashplate, điều khiển, rotor đuôi | Làm sao nó bay theo ý muốn? | Phi công đổi góc blade, qua đó đổi độ lớn và hướng của lực |

Hai dòng chảy nối các chương: **dòng công suất** (chương 02, từ nhiên liệu tới blade) và **dòng điều khiển** (chương 04, từ tay chân phi công tới blade). Chúng gặp nhau ở rotor head.

## Quy ước

- **Mã mục** (`01.01`) giữ cố định qua các phiên bản. Mục bị bỏ thì bỏ trống mã, không đánh số lại.
- **Nguyên lý chung** viết ở phần cấu tạo và cơ chế. Chi tiết riêng của Bell 407 ghi sau nhãn **[407]**, để đổi mẫu máy bay mà không phải viết lại cả mục.
- **Keyframe** nằm trong `visual_ref/keyframes/`, ghi bằng hai số đầu tên file (KF 21 là `21_t12m40s_sprag_front.jpg`). Chỉ để tham khảo cách trình bày; hình trong sản phẩm tự thiết kế.
- **Mã nguồn** như [FAA-4] tra ở phần Nguồn cuối file. Video Animagraffs [ANI] chỉ là tham khảo hình ảnh, không dùng để xác nhận kỹ thuật.
- **Cần kiểm chứng** nghĩa là chưa có nguồn chính thống xác nhận. Không đưa vào lời thoại trước khi xử lý.
- **Màu đề xuất xuyên suốt:** mỗi loại dòng chảy một màu cố định (công suất, không khí, khí nóng, lệnh điều khiển, lực). Mã màu chốt ở storyboard.

---

# Chương 01: Tổng quan, thân máy bay

**Câu hỏi trọng tâm: Trực thăng được cấu tạo như thế nào?**

**Đích đến:** Người xem có bản đồ các hệ thống trong đầu và biết thân máy bay chịu lực ra sao.

## 01.01 Bản đồ hệ thống

**Người xem sẽ hiểu:** Trực thăng gồm những cụm chính nào và mỗi cụm nằm ở đâu.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Trực thăng một rotor chính (single main rotor helicopter) |
| **Vị trí và chức năng** | Toàn máy bay. Mở đầu bằng cái nhìn tổng thể để các mục sau có chỗ gắn vào. |
| **Cấu tạo và cơ chế** | Các cụm chính: khung thân, càng đáp, động cơ, transmission, rotor chính, rotor đuôi, hệ điều khiển. Phần quay gồm rotor, trục và bánh răng; phần còn lại đứng yên so với thân. |
| **Liên kết và vai trò tổng thể** | Thân mang các hệ thống. Động cơ cấp công suất, transmission chia công suất, rotor tạo lực, hệ điều khiển đổi lực đó. |
| **Hình minh họa 3D** | Máy bay hoàn chỉnh quay chậm. Vỏ chuyển trong suốt, từng cụm sáng lên lần lượt rồi trở về mờ. KF 03, 07, 53. |
| **Kiểm chứng** | Danh sách cụm chính: [FAA-4] tr. 4-1, 4-2, hình 4-1. |

## 01.02 Khung thân và đường truyền tải

**Người xem sẽ hiểu:** Khi bay, thân máy bay treo dưới rotor, nên phần nóc là nơi nhận tải lớn.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Khung thân (airframe) và thân chính (fuselage) |
| **Vị trí và chức năng** | Phần giữa máy bay, bao quanh cabin và đỡ khoang máy phía trên. Giữ hình dạng và truyền tải giữa các cụm. |
| **Cấu tạo và cơ chế** | Kết cấu tĩnh. Khi bay, lực nâng đi từ blade qua hub, mast, transmission và giá đỡ xuống nóc thân, rồi tới sàn và khoang chở. Khi đậu, tải đi ngược lại: trọng lượng dồn xuống càng đáp. **[407]** cabin dùng aluminum honeycomb liên kết dán và semimonocoque, side panel composite. |
| **Liên kết và vai trò tổng thể** | Nhận lực kéo lên từ cụm rotor và trọng lượng của mọi thành phần. Là mốc đứng yên để đặt động cơ, hộp số và hệ điều khiển. |
| **Hình minh họa 3D** | Vỏ mờ dần để lộ khung. Đường tải sáng chạy từ hub xuống sàn; sau đó đổi sang trạng thái đậu để so sánh. KF 09, 10. |
| **Kiểm chứng** | Vật liệu và vai trò fuselage: [FAA-4] tr. 4-1, 4-2. Kết cấu [407]: [BELL] tr. 23. **Cần kiểm chứng:** đường tải chi tiết qua giá đỡ transmission của mẫu được chọn. |

## 01.03 Cabin và vỏ

**Người xem sẽ hiểu:** Vỏ ngoài và khoang người ngồi được gắn vào khung thế nào.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Cabin, sàn, cửa, side panel |
| **Vị trí và chức năng** | Nửa trước thân. Chứa phi công, hành khách và các cần điều khiển. |
| **Cấu tạo và cơ chế** | Sàn, khung cửa và nóc tạo thành khoang có nhiều khoảng mở. Cửa và kính gắn vào khung. **[407]** một phi công và tối đa 6 hành khách. |
| **Liên kết và vai trò tổng thể** | Sàn và khoảng dọc sau ghế trước dành chỗ cho các thanh điều khiển đi lên nóc, chuẩn bị cho chương 04. |
| **Hình minh họa 3D** | Tách lớp nhẹ: vỏ, cửa, ghế rời ra vừa đủ thấy khung rồi ghép lại. Có hình người để thấy tỉ lệ. KF 09, 11, 52. |
| **Kiểm chứng** | Số người [407]: [EASA] tr. 53. Thanh điều khiển đi trong một vertical control tunnel: [FG]. |

## 01.04 Đuôi

**Người xem sẽ hiểu:** Vì sao trực thăng cần một thanh đuôi dài.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Tail boom, cánh ổn định ngang (horizontal stabilizer), cánh đứng (vertical fin) |
| **Vị trí và chức năng** | Kéo dài về sau từ thân. Đưa rotor đuôi ra xa mast và đỡ trục truyền động đuôi. |
| **Cấu tạo và cơ chế** | Kết cấu dạng ống tĩnh. Khoảng cách tới mast là cánh tay đòn: đòn càng dài, lực cần để tạo cùng một moment càng nhỏ. Hai mặt ổn định tạo lực khí động khi bay tới. **[407]** tail boom monocoque. |
| **Liên kết và vai trò tổng thể** | Nhận lực ngang của rotor đuôi và truyền về thân thành moment xoay. Cơ chế chống moment để dành cho mục 04.06. |
| **Hình minh họa 3D** | Nhìn từ trên: cánh tay đòn hiện thành một đoạn thẳng từ mast tới rotor đuôi. Sau đó cắt vỏ để thấy khung và trục bên trong. KF 10, 19. |
| **Kiểm chứng** | Tail boom và stabilizer [407]: [BELL] tr. 23. Quan hệ lực và tay đòn là cơ học cơ bản. **Cần kiểm chứng:** trục đuôi của mẫu được chọn đi trong hay trên lưng tail boom ([FG] ghi chạy trên lưng). |

## 01.05 Càng đáp

**Người xem sẽ hiểu:** Càng trượt đỡ máy bay và hấp thụ một phần va chạm khi chạm đất.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Càng trượt (skid landing gear) |
| **Vị trí và chức năng** | Dưới bụng. Đỡ máy bay khi đậu và nhận tải khi hạ cánh. |
| **Cấu tạo và cơ chế** | Hai ống trượt dọc nối với thân qua các thanh ngang (cross tube). Thanh ngang uốn khi chạm đất. **[407]** càng dạng ống, có skid shoe thay được. |
| **Liên kết và vai trò tổng thể** | Nối thân với mặt đất. Lúc cất cánh, tải chuyển dần từ càng sang rotor. |
| **Hình minh họa 3D** | Góc thấp ngang mặt đất. Phóng đại nhẹ độ uốn, ghi rõ đã phóng đại. KF 07. |
| **Kiểm chứng** | Dạng càng [407]: [BELL] tr. 23. **Cần kiểm chứng:** cách thanh ngang hấp thụ năng lượng, và cấu tạo cross tube. |

**Nối sang chương sau:** Khung thân đã giữ mọi thứ đúng chỗ, và ngay trên nóc cabin là cụm máy nối với mast. Muốn rotor quay, công suất phải bắt đầu từ đó.

---

# Chương 02: Động cơ, hộp số, truyền động

**Câu hỏi trọng tâm: Năng lượng đến từ đâu?**

**Đích đến:** Người xem lần theo được một đường liền mạch: nhiên liệu, khí nóng, turbine, bánh răng, rotor.

## 02.01 Động cơ turboshaft

**Người xem sẽ hiểu:** Động cơ này tạo công suất quay trên trục, không dùng luồng phụt để đẩy máy bay.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Động cơ turboshaft |
| **Vị trí và chức năng** | Trên nóc thân, sau transmission. Biến năng lượng nhiên liệu thành công suất trục. |
| **Cấu tạo và cơ chế** | Bốn khối nối tiếp: nén, đốt, turbine, xả. Vỏ và stator đứng yên; compressor và các turbine quay. **[407]** họ Rolls-Royce 250-C47, công suất cất cánh 674 hp. |
| **Liên kết và vai trò tổng thể** | Nhận không khí, nhiên liệu và lệnh từ FADEC. Trả công suất cho truyền động và khí thải ra ngoài. |
| **Hình minh họa 3D** | Động cơ đặc trong thân trong suốt, sau đó tách khỏi thân và cắt dọc. Đi qua cả bốn khối một lượt. KF 04, 05, 11. |
| **Kiểm chứng** | Các khối động cơ: [FAA-4] tr. 4-8 đến 4-10. Mẫu động cơ, công suất: [EASA] tr. 51. Vị trí trên cabin: [SKY]. |

## 02.02 Nén và đốt

**Người xem sẽ hiểu:** Không khí được nén trước khi đốt, và lửa cháy liên tục.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Máy nén (compressor) và buồng đốt (combustion chamber) |
| **Vị trí và chức năng** | Hai khối đầu của đường khí. Tạo dòng khí nóng có năng lượng cao. |
| **Cấu tạo và cơ chế** | Compressor quay hút và nén không khí. Khí nén đi qua ống dẫn tới buồng đốt, gặp nhiên liệu phun vào. Igniter chỉ cần khi khởi động; sau đó lửa tự duy trì. Phần lớn không khí dùng để làm mát, chỉ một phần tham gia cháy. **[407]** một tầng compressor ly tâm. |
| **Liên kết và vai trò tổng thể** | Compressor nhận công quay từ gas producer turbine ở mục 02.03. Buồng đốt cấp khí nóng cho cả hai cụm turbine. |
| **Hình minh họa 3D** | Theo một nhóm hạt không khí từ cửa hút tới buồng đốt, đổi màu khi nóng lên. Giữ cảnh đủ lâu để thấy dòng chảy liên tục. KF 12, 13, 17. |
| **Kiểm chứng** | Đường khí, igniter, làm mát khoảng 75%: [FAA-4] tr. 4-8 đến 4-10. Compressor [407]: [FG]. **Cần kiểm chứng:** chiều dòng khí thật trong 250-C47 (buồng đốt phía sau, khí đi ngược về trước như [ANI]). |

## 02.03 Hai cụm turbine độc lập

**Người xem sẽ hiểu:** Một cụm turbine nuôi động cơ, cụm kia kéo rotor, và hai cụm không nối cơ khí với nhau.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Gas producer turbine (N1) và power turbine (N2), còn gọi là free turbine |
| **Vị trí và chức năng** | Sau buồng đốt theo đường khí. Lấy năng lượng của khí nóng đổi thành chuyển động quay. |
| **Cấu tạo và cơ chế** | Khí nóng qua N1 trước: N1 quay compressor. Khí đi tiếp qua N2: N2 quay trục công suất. Hai trục độc lập, chỉ liên hệ qua dòng khí. **[407]** mỗi cụm hai tầng. |
| **Liên kết và vai trò tổng thể** | N1 khép kín vòng tự nuôi của động cơ. N2 đưa công suất tới bộ bánh răng. Vì không nối cơ khí, động cơ khởi động được mà không phải kéo ngay cả rotor. |
| **Hình minh họa 3D** | Hai cụm hai màu, vạch đánh dấu trên từng trục để thấy tốc độ khác nhau. Cho N1 quay trước, N2 bắt đầu sau. KF 14, 15, 16. |
| **Kiểm chứng** | Hai trục độc lập: [FAA-4] tr. 4-10. Khởi động nhờ air coupling: [FAA-4] tr. 4-12. Số tầng [407]: [FG]. |

## 02.04 Nhiên liệu và FADEC

**Người xem sẽ hiểu:** Lượng nhiên liệu được tính liên tục để giữ tốc độ rotor gần như không đổi.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Hệ thống nhiên liệu và FADEC (Full Authority Digital Electronic Control) |
| **Vị trí và chức năng** | Bình chứa trong thân, gần trọng tâm. Cấp và định lượng nhiên liệu. |
| **Cấu tạo và cơ chế** | Bơm trong bình đẩy nhiên liệu qua shut-off valve và lọc tới bơm do động cơ dẫn động, rồi tới vòi phun. Khi tải rotor tăng, bộ điều khiển tăng nhiên liệu để giữ tốc độ. **[407]** 483,7 L dùng được; tốc độ rotor khi có công suất nằm trong 99 đến 100%. |
| **Liên kết và vai trò tổng thể** | Nhận tín hiệu tốc độ và tải. Nối trước với mục 04.02: kéo collective làm tải tăng, động cơ phải đáp ứng. |
| **Hình minh họa 3D** | Đường nhiên liệu sáng chạy từ bình lên động cơ. Đồ thị nhỏ: tải tăng, nhiên liệu tăng, rpm gần như phẳng. KF 29. |
| **Kiểm chứng** | Thành phần hệ nhiên liệu: [FAA-4] tr. 4-13. Governor giữ rpm: [FAA-3] tr. 3-2. Dung tích, giới hạn rpm [407]: [EASA] tr. 51, 52. Bơm [407GXi]: [BELL] tr. 24. |

## 02.05 Khớp một chiều

**Người xem sẽ hiểu:** Khi động cơ dừng, rotor vẫn quay tự do.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Freewheeling unit, thường dùng sprag clutch |
| **Vị trí và chức năng** | Giữa động cơ và transmission. Truyền công suất một chiều, và tự ngắt khi động cơ chậm hơn rotor. |
| **Cấu tạo và cơ chế** | Các con lăn dạng cam (sprag) nằm giữa vòng trong và vòng ngoài. Khi phía động cơ có xu hướng quay nhanh hơn, sprag dựng lên, chèn cứng và hai vòng quay cùng nhau. Khi phía động cơ chậm lại, sprag ngả ra và hai vòng trượt tự do. |
| **Liên kết và vai trò tổng thể** | Đứng giữa nguồn công suất và hệ rotor. Là điều kiện cơ khí cho autorotation ở mục 03.08. |
| **Hình minh họa 3D** | Mặt cắt nhìn thẳng, rồi cận cảnh 3 đến 4 sprag. Chạy chậm hai trạng thái: khoá và trượt. Đây là một trong các cảnh cần để người xem quan sát lâu. KF 21, 22. |
| **Kiểm chứng** | Vị trí và chức năng: [FAA-4] tr. 4-7, 4-10; [BELL] tr. 24. **Cần kiểm chứng:** vòng nào nối động cơ, vòng nào nối rotor ở mẫu được chọn. |

## 02.06 Transmission chính

**Người xem sẽ hiểu:** Hộp số đổi quay nhanh, moment nhỏ thành quay chậm, moment lớn, và đổi hướng trục từ ngang sang đứng.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Main rotor transmission |
| **Vị trí và chức năng** | Dưới rotor chính, trên nóc cabin. Giảm tốc và đổi hướng. |
| **Cấu tạo và cơ chế** | Cặp bevel gear đổi hướng trục. Tiếp theo là bộ planetary: sun gear quay, các planet gear lăn trong ring gear cố định, carrier quay chậm và kéo mast. **[407]** hai cấp giảm tốc, 6.317 rpm xuống 413 rpm, tỉ số khoảng 15,3:1. |
| **Liên kết và vai trò tổng thể** | Nhận công suất từ khớp một chiều, trả cho mast. Vỏ hộp số cũng nằm trên đường tải ở mục 01.02. |
| **Hình minh họa 3D** | Vỏ hộp trong suốt, vạch đánh dấu trên từng bánh răng. Đếm vòng: đầu vào quay khoảng 15 vòng thì mast quay một vòng. KF 24, 25, 26. |
| **Kiểm chứng** | Chức năng: [FAA-4] tr. 4-11, 4-12. Hai mốc rpm [407]: [EASA] tr. 51, 52; tỉ số tự tính 6.317 / 413. Cấu hình bevel, sun, 5 planet, ring cố định: [FG]. |

## 02.07 Mast và rotor brake

**Người xem sẽ hiểu:** Mast vừa truyền moment xoắn, vừa mang cả trọng lượng máy bay khi bay.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Trục rotor (mast) và phanh rotor (rotor brake) |
| **Vị trí và chức năng** | Mast đứng thẳng từ transmission lên hub. Rotor brake nằm trên đường truyền động. |
| **Cấu tạo và cơ chế** | Mast quay cùng carrier của planetary. Nó chịu xoắn từ hộp số và kéo dọc từ lực nâng. Rotor brake dùng đĩa và má kẹp để dừng rotor sau khi tắt máy. |
| **Liên kết và vai trò tổng thể** | Nối đầu ra transmission với hub. Là điểm chuyển từ dòng công suất sang phần tạo lực nâng. |
| **Hình minh họa 3D** | Mast tách khỏi hộp số. Hai loại tải hiện lần lượt: xoắn, rồi kéo dọc. Rotor brake chỉ cần một cảnh ngắn. KF 23, 26. |
| **Kiểm chứng** | Rotor brake là kit tuỳ chọn trên [407GXi]: [BELL] tr. 25. **Cần kiểm chứng:** ổ đỡ nào nhận lực kéo dọc, và vị trí rotor brake của mẫu được chọn. |

## 02.08 Truyền động rotor đuôi

**Người xem sẽ hiểu:** Rotor đuôi được dẫn động cơ khí cùng hệ rotor chính, nên hai rotor quay theo tỉ lệ cố định.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Tail rotor drive shaft và tail rotor gearbox |
| **Vị trí và chức năng** | Chạy dọc tail boom tới đuôi. Đưa một phần công suất tới rotor đuôi. |
| **Cấu tạo và cơ chế** | Các đoạn trục quay nối bằng khớp mềm, được ổ đỡ giữ thẳng hàng. Khớp mềm bù độ lệch khi tail boom uốn. Gearbox cuối đuôi đổi hướng quay 90 độ. |
| **Liên kết và vai trò tổng thể** | Lấy công suất ở phía rotor của khớp một chiều, nên khi mất động cơ, rotor chính vẫn kéo được rotor đuôi. **[407]** quạt làm mát dầu nằm trên trục này. |
| **Hình minh họa 3D** | Camera bay dọc trục từ trước ra sau, dừng ở một khớp mềm rồi ở gearbox. KF 19, 27, 28. |
| **Kiểm chứng** | Trục, khớp mềm, gearbox, lý do dẫn động từ transmission: [FAA-4] tr. 4-7, 4-8. Gearbox 90 độ [407]: [BELL] tr. 24. Quạt dầu: [FG]. **Cần kiểm chứng:** điểm trích công suất chính xác. |

**Nối sang chương sau:** Công suất đã tới đỉnh mast dưới dạng chuyển động quay chậm và mạnh. Nhưng quay thôi chưa đủ để rời mặt đất; việc còn lại thuộc về hình dạng và góc đặt của các blade.

---

# Chương 03: Khí động học, cánh quạt

**Câu hỏi trọng tâm: Làm sao nó bay lên được?**

**Đích đến:** Người xem hiểu blade tạo lực nâng thế nào và vì sao rotor phải cho blade cử động.

## 03.01 Lực nâng trên một blade

**Người xem sẽ hiểu:** Mỗi blade là một cánh máy bay chuyển động bằng cách quay.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Airfoil, pitch angle và angle of attack |
| **Vị trí và chức năng** | Mặt cắt ngang của blade. Tạo lực nâng khi không khí chảy qua. |
| **Cấu tạo và cơ chế** | Blade gặp không khí ở một góc tấn, đẩy dòng khí xuống và nhận lực theo hướng ngược lại. Lực phụ thuộc tốc độ dòng khí, mật độ, diện tích và góc tấn. **Pitch angle** là góc đặt cơ khí; **angle of attack** là góc so với dòng khí thật. Hai góc này khác nhau. |
| **Liên kết và vai trò tổng thể** | Nhận chuyển động quay từ mast. Pitch angle là đại lượng duy nhất phi công đổi trực tiếp; đây là chìa khoá của chương 04. |
| **Hình minh họa 3D** | Cắt một lát blade, đặt trong dòng khí. Xoay chậm lát cắt, mũi tên lực đổi theo. Vẽ hai góc bằng hai màu. KF 39 cho kiểu mặt cắt. |
| **Kiểm chứng** | Các yếu tố của lift, phân biệt pitch và AOA: [FAA-2] tr. 2-3, 2-12, 2-13. |

## 03.02 Cấu tạo blade

**Người xem sẽ hiểu:** Blade nhẹ, dài và được vặn dọc chiều dài.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Main rotor blade: spar, lõi honeycomb, skin, blade twist |
| **Vị trí và chức năng** | Gắn quanh hub. Tạo lực nâng và truyền lực về hub. |
| **Cấu tạo và cơ chế** | Đầu blade đi nhanh hơn gốc nhiều. Blade vặn để góc đặt lớn ở gốc, nhỏ ở đầu, giúp lực nâng phân bố đều hơn. Spar chịu tải chính, lõi giữ hình, skin tạo mặt khí động. **[407]** 4 blade, đường kính rotor 10,66 m; spar và skin sợi thuỷ tinh, lõi Nomex honeycomb. |
| **Liên kết và vai trò tổng thể** | Nhận lực ly tâm và lực nâng, truyền vào blade grip và hub. |
| **Hình minh họa 3D** | Vectơ tốc độ dài dần từ gốc ra đầu. Tách lớp skin, lõi, spar. Nhìn dọc blade để thấy độ vặn. KF 38, 39. |
| **Kiểm chứng** | Tốc độ theo bán kính và blade twist: [FAA-2] tr. 2-9, 2-10. Số blade, đường kính: [EASA] tr. 51. Vật liệu: [FG]. |

## 03.03 Hub và ba chuyển động của blade

**Người xem sẽ hiểu:** Blade không cố định cứng: nó vẫy lên xuống, dao động trước sau và xoay quanh trục dọc.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Rotor hub; flapping, lead/lag, feathering |
| **Vị trí và chức năng** | Đỉnh mast. Giữ blade chống lực ly tâm nhưng vẫn cho blade cử động. |
| **Cấu tạo và cơ chế** | Ba nhóm phổ biến: teetering (semirigid), fully articulated có bản lề, và loại dùng vật liệu đàn hồi thay bản lề. Elastomeric bearing là các lớp cao su và kim loại xen kẽ, biến dạng mà không cần bôi trơn. **[407]** hub soft-in-plane không bản lề: yoke composite uốn để blade vẫy, bearing và damper đàn hồi lo lead/lag và đổi pitch. |
| **Liên kết và vai trò tổng thể** | Nối mast với blade, đỡ pitch horn nhận lệnh từ pitch link ở mục 04.01. |
| **Hình minh họa 3D** | Giữ một blade, cho từng chuyển động chạy riêng rồi chạy cùng nhau, có ghi biên độ phóng đại. Sau đó thay hub trừu tượng bằng hub thật. KF 30, 36, 37, 38. |
| **Kiểm chứng** | Các loại hub, ba chuyển động, elastomeric bearing: [FAA-4] tr. 4-2 đến 4-6. Hub [407]: [FG], [BELL] tr. 24. |

## 03.04 Lực ly tâm và coning

**Người xem sẽ hiểu:** Lực ly tâm giữ blade căng; lực nâng nâng blade thành hình nón thoải.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Centrifugal force và coning |
| **Vị trí và chức năng** | Toàn đĩa rotor. Giải thích vì sao blade mảnh vẫn mang được cả máy bay. |
| **Cấu tạo và cơ chế** | Khi đứng yên, blade võng xuống. Quay nhanh, lực ly tâm kéo căng blade ra ngoài. Khi có lực nâng, blade nghiêng lên tới vị trí cân bằng giữa hai lực. Rpm thấp làm coning tăng. |
| **Liên kết và vai trò tổng thể** | Giải thích vì sao phải giữ rpm rotor ổn định, nối ngược về mục 02.04. |
| **Hình minh họa 3D** | Nhìn ngang: đứng yên, quay chưa tải, quay có tải. Ba tư thế đặt cạnh nhau. KF 31. |
| **Kiểm chứng** | [FAA-2] tr. 2-16. Hệ quy chiếu dùng để vẽ lực ly tâm cần ghi rõ ở storyboard. |

## 03.05 Hover

**Người xem sẽ hiểu:** Khi tổng lực nâng bằng trọng lượng, máy bay đứng yên trong không khí.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Hover, induced flow, total rotor thrust |
| **Vị trí và chức năng** | Toàn máy bay và cột khí bên dưới. Trả lời trực tiếp câu hỏi của chương. |
| **Cấu tạo và cơ chế** | Rotor hút khí từ trên và đẩy xuống. Dòng đi xuống qua đĩa (induced flow) làm góc tấn thật nhỏ hơn pitch angle. Lực lớn hơn trọng lượng thì máy bay tăng tốc lên; bằng nhau thì đứng yên hoặc lên đều. |
| **Liên kết và vai trò tổng thể** | Mọi thứ của chương 02 được đổi thành một lực hướng lên. Giữ hover cần chỉnh liên tục, dẫn sang chương 04. |
| **Hình minh họa 3D** | Cột khí bằng các mũi tên lớn, hai mũi tên lực và trọng lượng cân nhau. Cho lực lớn dần để máy bay rời đất. KF 32 cho kiểu mũi tên lực. |
| **Kiểm chứng** | Induced flow: [FAA-2] tr. 2-10, 2-11. Hover: [FAA-2] tr. 2-14. Quan hệ lực và gia tốc là định luật Newton. |

## 03.06 Bay tới: nghiêng đĩa rotor

**Người xem sẽ hiểu:** Trực thăng bay tới bằng cách nghiêng hướng lực của rotor chính.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Rotor disk tilt, tip-path plane |
| **Vị trí và chức năng** | Đĩa rotor. Tạo thành phần lực ngang. |
| **Cấu tạo và cơ chế** | Lực tổng vuông góc gần đúng với đĩa rotor. Đĩa nghiêng về trước thì lực tách thành phần nâng và phần kéo tới. Khi có tốc độ, rotor gặp nhiều không khí mới hơn nên hiệu quả tăng (translational lift). |
| **Liên kết và vai trò tổng thể** | Cho thấy cần đổi được hướng của đĩa. Cơ cấu làm việc đó nằm ở mục 04.03. |
| **Hình minh họa 3D** | Nhìn ngang, tách vectơ lực thành hai thành phần. Đổi góc nghiêng về bốn hướng để thấy cùng một nguyên lý. KF 32. |
| **Kiểm chứng** | Hướng lực theo tip-path plane: [FAA-2] tr. 2-6, 2-14, 2-17. Translational lift: [FAA-2] tr. 2-21, 2-22. |

## 03.07 Lệch lực nâng, flapping và phase lag

**Người xem sẽ hiểu:** Khi bay tới, hai bên đĩa rotor gặp gió khác nhau, và blade vẫy để cân bằng lại.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Dissymmetry of lift, blade flapping, phase lag |
| **Vị trí và chức năng** | Toàn đĩa rotor khi bay tới. Giải thích vì sao blade phải được phép vẫy. |
| **Cấu tạo và cơ chế** | Blade đi về phía trước cộng thêm tốc độ bay, blade đi về phía sau bị trừ. Blade tiến vẫy lên làm góc tấn giảm; blade lùi vẫy xuống làm góc tấn tăng. Phản ứng của blade đến trễ khoảng một phần tư vòng so với chỗ góc đặt thay đổi. |
| **Liên kết và vai trò tổng thể** | Giải thích vai trò của hub ở mục 03.03, và vì sao cơ cấu điều khiển phải ra lệnh sớm hơn vị trí mong muốn ở mục 04.03. |
| **Hình minh họa 3D** | Nhìn từ trên với trường gió đều, vectơ cộng trừ trên từng blade. Theo một blade trọn một vòng. Phase lag là một cung màu giữa hai mốc. KF 33, 34, 35. |
| **Kiểm chứng** | Dissymmetry và flapping: [FAA-2] tr. 2-19 đến 2-21. Độ trễ khoảng 90 độ: [FAA-2] tr. 2-17, 2-20; [FAA-3] tr. 3-3, 3-4. **Cần kiểm chứng:** góc trễ thật của hub không bản lề, thường được nêu là nhỏ hơn 90 độ. FAA giải thích bằng gyroscopic precession; một số nguồn thứ cấp coi đó là cách nói đơn giản hoá. Xem quyết định Q6. |

## 03.08 Autorotation

**Người xem sẽ hiểu:** Mất động cơ, luồng khí đi lên giữ rotor tiếp tục quay.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Autorotation: driven, driving và stall region |
| **Vị trí và chức năng** | Toàn đĩa rotor khi hạ xuống không có công suất. |
| **Cấu tạo và cơ chế** | Khớp một chiều đã tách động cơ. Máy bay hạ xuống, không khí đi lên qua đĩa. Vùng giữa blade tạo lực kéo rotor quay, vùng ngoài và vùng gốc cản lại. Cân bằng ba vùng giữ rpm. Gần mặt đất, năng lượng quay được đổi thành lực nâng để giảm tốc độ rơi. |
| **Liên kết và vai trò tổng thể** | Ghép mục 02.05 với chương 03. Rotor chính vẫn kéo rotor đuôi, nên vẫn điều khiển được hướng. |
| **Hình minh họa 3D** | Đảo chiều mũi tên khí so với cảnh hover. Ba vòng màu trên đĩa. Trình bày như một chế độ làm việc bình thường của cơ khí, không kịch tính. KF 20. |
| **Kiểm chứng** | Ba vùng blade: [FAA-2] tr. 2-26, 2-27. Khớp một chiều: [FAA-2] tr. 2-25. **Cần kiểm chứng:** mô tả pha flare theo [FAA] chương 11, chưa đọc. |

**Nối sang chương sau:** Lực nâng phụ thuộc góc của từng blade, và muốn đổi hướng bay thì góc đó phải thay đổi khi blade đang quay. Phi công ngồi yên trong cabin, vậy lệnh của họ đi vào một rotor đang quay bằng cách nào?

---

# Chương 04: Swashplate, điều khiển, rotor đuôi

**Câu hỏi trọng tâm: Làm sao nó bay theo ý muốn?**

**Đích đến:** Người xem lần theo được từng lệnh từ tay chân phi công tới góc của blade, và tới chuyển động của máy bay.

## 04.01 Swashplate

**Người xem sẽ hiểu:** Hai đĩa áp vào nhau đưa lệnh từ phần đứng yên sang phần quay.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Swashplate: stationary plate, rotating plate, pitch link, pitch horn |
| **Vị trí và chức năng** | Bao quanh mast, dưới hub. Là ranh giới giữa hệ điều khiển đứng yên và rotor quay. |
| **Cấu tạo và cơ chế** | Đĩa dưới không quay, nối với thanh điều khiển và được giữ bằng anti-drive link. Đĩa trên quay cùng mast nhờ drive link, nối với từng blade qua pitch link và pitch horn. Hai đĩa nối nhau bằng bearing, đặt trên khớp cầu, nên cùng trượt dọc mast và cùng nghiêng. |
| **Liên kết và vai trò tổng thể** | Nhận vị trí từ các servo ở mục 04.05. Trả góc pitch cho từng blade ở mục 03.01. |
| **Hình minh họa 3D** | Bắt đầu với hub mờ. Tô phần đứng yên và phần quay hai màu, giữ hai màu này đến hết chương. Tách hai đĩa rồi ghép lại khi đang quay. KF 40, 41, 42. |
| **Kiểm chứng** | [FAA-4] tr. 4-6, 4-7. Pitch link thẳng đứng [407]: [FG]. |

## 04.02 Collective: lên và xuống

**Người xem sẽ hiểu:** Nâng cả swashplate thì mọi blade đổi góc cùng một lượng.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Cần collective |
| **Vị trí và chức năng** | Bên trái ghế phi công. Đổi độ lớn tổng lực rotor. |
| **Cấu tạo và cơ chế** | Kéo cần lên, chuyển động qua các thanh đẩy làm swashplate trượt dọc mast mà không nghiêng. Mọi pitch link đi cùng một đoạn, mọi blade tăng pitch như nhau. Lực nâng tăng, lực cản cũng tăng nên động cơ phải thêm công suất. |
| **Liên kết và vai trò tổng thể** | Tác động lên mục 03.05. Kéo theo phản ứng của FADEC ở mục 02.04 và nhu cầu chống moment ở mục 04.06. |
| **Hình minh họa 3D** | Chia khung: tay kéo cần, swashplate trượt, blade đổi góc, máy bay lên. Lặp lại một lần chậm. KF 43, 46. |
| **Kiểm chứng** | [FAA-3] tr. 3-2. **Cần kiểm chứng:** swashplate đi lên hay xuống khi tăng pitch ở mẫu được chọn (phụ thuộc vị trí pitch horn). |

## 04.03 Cyclic: nghiêng theo hướng bay

**Người xem sẽ hiểu:** Nghiêng swashplate thì mỗi blade đổi góc liên tục theo vị trí trong vòng quay.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Cần cyclic |
| **Vị trí và chức năng** | Trước ghế phi công. Đổi hướng lực rotor. |
| **Cấu tạo và cơ chế** | Đẩy cần, swashplate nghiêng. Khi quay một vòng, pitch link của mỗi blade đi lên rồi xuống một lần, nên pitch tăng rồi giảm theo chu kỳ. Lệnh được đặt sớm trước vị trí cần tác dụng để bù phase lag. |
| **Liên kết và vai trò tổng thể** | Dùng kết quả của mục 03.07 để tạo độ nghiêng ở mục 03.06. |
| **Hình minh họa 3D** | Cảnh trung tâm của chương. Theo một blade tô màu trong trọn một vòng, kèm đồ thị pitch theo góc quay. Sau đó hiện đủ mọi blade và cho đĩa nghiêng. KF 40, 43, 46. |
| **Kiểm chứng** | Hướng nghiêng theo cyclic, đặt pitch lệch khoảng 90 độ: [FAA-3] tr. 3-3, 3-4. Góc bù của mẫu được chọn: **Cần kiểm chứng.** |

## 04.04 Đường điều khiển và mixing

**Người xem sẽ hiểu:** Ba lệnh đi song song từ sàn lên nóc và gặp nhau ở swashplate.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Control tube, bellcrank, mixer lever |
| **Vị trí và chức năng** | Dưới sàn, đi lên sau ghế trước, tới nóc. Chuyển cử động của cần thành cử động của swashplate. |
| **Cấu tạo và cơ chế** | Thanh đẩy truyền chuyển động thẳng, bellcrank đổi hướng. Hệ mixing cho collective nâng cả cụm trong khi vẫn giữ độ nghiêng do cyclic tạo ra. **[407]** liên kết cơ khí xuyên suốt. |
| **Liên kết và vai trò tổng thể** | Nối cần lái với servo. Hai lệnh collective và cyclic cộng vào nhau tại đây. |
| **Hình minh họa 3D** | Thân trong suốt, chỉ giữ cần, thanh và swashplate. Chạy từng lệnh riêng, rồi hai lệnh cùng lúc. KF 43, 45, 46. |
| **Kiểm chứng** | Liên kết cơ khí [407]: [BELL] tr. 24. Đường đi trong control tunnel: [FG]. **Cần kiểm chứng:** hình học mixing, hiện mới thấy trong [ANI]. |

## 04.05 Servo thuỷ lực

**Người xem sẽ hiểu:** Áp suất dầu khuếch đại lực tay để thắng lực từ rotor.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Hydraulic servo actuator, bơm, bình dầu |
| **Vị trí và chức năng** | Trên nóc, giữa thanh điều khiển và swashplate. Giảm lực phi công phải dùng. |
| **Cấu tạo và cơ chế** | Thanh điều khiển dịch một van nhỏ. Van đưa dầu áp suất cao vào một phía piston, piston đẩy swashplate tới vị trí mới. Khi tới nơi, van tự đóng nên piston dừng. Bơm thường do transmission dẫn động. |
| **Liên kết và vai trò tổng thể** | Lấy năng lượng từ mục 02.06, nhận lệnh từ mục 04.04, đẩy mục 04.01. |
| **Hình minh họa 3D** | Cắt dọc một servo: van, hai buồng dầu, piston. Chạy một hành trình ngắn, dừng, rồi đảo chiều. KF 44. |
| **Kiểm chứng** | Vai trò servo, bơm, bình dầu: [FAA-4] tr. 4-16, 4-17. Hệ riêng cho rotor chính và đuôi trên [407GXi]: [BELL] tr. 24. **Cần kiểm chứng:** cơ chế van bám của servo, số servo, khác biệt giữa các biến thể 407. |

## 04.06 Moment phản lực và rotor đuôi

**Người xem sẽ hiểu:** Quay rotor theo một chiều thì thân bị đẩy quay theo chiều ngược lại.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Torque reaction, tail rotor (antitorque) |
| **Vị trí và chức năng** | Cuối tail boom. Giữ thân không tự xoay và điều khiển hướng mũi. |
| **Cấu tạo và cơ chế** | Động cơ tác dụng moment lên rotor, rotor tác dụng moment ngược lên thân. Rotor đuôi tạo lực ngang; lực nhân tay đòn cho moment cân bằng. **[407]** 2 blade, đường kính 1,65 m. |
| **Liên kết và vai trò tổng thể** | Dùng tay đòn ở mục 01.04 và công suất ở mục 02.08. Khi collective tăng, moment tăng, rotor đuôi phải tạo thêm lực. |
| **Hình minh họa 3D** | Nhìn từ trên: bỏ rotor đuôi thì thân xoay chậm, thêm lực đuôi thì đứng lại. KF 48, 49 cho cụm đuôi. |
| **Kiểm chứng** | [FAA-2] tr. 2-15; [FAA-4] tr. 4-7. Kích thước [407]: [EASA] tr. 51. Chiều quay rotor của mẫu được chọn: **Cần kiểm chứng.** |

## 04.07 Pedal: điều khiển hướng mũi

**Người xem sẽ hiểu:** Pedal đổi góc blade đuôi; rotor đuôi không cần quay nhanh hay chậm hơn.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Antitorque pedal, tail rotor pitch control |
| **Vị trí và chức năng** | Pedal ở sàn trước ghế, cơ cấu đổi pitch ở đuôi. Điều khiển yaw. |
| **Cấu tạo và cơ chế** | Pedal đẩy chuỗi thanh dọc thân ra đuôi. Tại đó một thanh trượt dọc trục rotor đuôi, kéo pitch link làm hai blade cùng đổi góc. Lực đuôi lớn hơn hoặc nhỏ hơn mức cân bằng thì mũi quay sang một bên. |
| **Liên kết và vai trò tổng thể** | Cùng ý tưởng với collective ở mục 04.02: đổi pitch đồng thời, nhưng trên rotor đuôi. |
| **Hình minh họa 3D** | Theo lệnh từ pedal ra tới đuôi, rồi cận cảnh thanh trượt và pitch link. Đặt cạnh cảnh collective để người xem nhận ra điểm giống nhau. KF 47, 48. |
| **Kiểm chứng** | Pedal đổi pitch và lực đuôi: [FAA-3] tr. 3-4. Lái boost thuỷ lực cho rotor đuôi [407GXi]: [BELL] tr. 24. **Cần kiểm chứng:** thanh pitch control đi trong lòng trục, hiện mới thấy trong [ANI]. |

## 04.08 Trôi ngang và phối hợp điều khiển

**Người xem sẽ hiểu:** Mỗi lệnh kéo theo lệnh khác, nên phi công điều khiển cả ba cùng lúc.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Translating tendency, control coordination |
| **Vị trí và chức năng** | Toàn máy bay. Cho thấy các hệ thống ràng buộc nhau. |
| **Cấu tạo và cơ chế** | Lực rotor đuôi chống được moment nhưng cũng đẩy cả máy bay sang ngang. Cách bù là nghiêng nhẹ lực rotor chính, bằng thiết kế đặt mast nghiêng hoặc bằng cyclic. Kéo collective cần thêm công suất, thêm lực đuôi, rồi chỉnh lại cyclic. |
| **Liên kết và vai trò tổng thể** | Nối mục 02.04, 04.02, 04.03 và 04.07 thành một vòng. |
| **Hình minh họa 3D** | Nhìn từ trước: lực đuôi đẩy ngang, đĩa rotor nghiêng nhẹ để cân bằng. Sau đó là một lần cất cánh với cả ba lệnh cùng hiện. KF 32. |
| **Kiểm chứng** | Translating tendency và cách bù: [FAA-2] tr. 2-15. Phối hợp trong hover: [FAA-2] tr. 2-14. **Cần kiểm chứng:** góc nghiêng mast 5 độ của 407, hiện chỉ có trong [ANI]. |

## 04.09 Tổng hợp: một chuyến bay

**Người xem sẽ hiểu:** Bay theo ý muốn là đổi góc blade đúng lúc, bằng công suất và cơ khí đã thấy ở cả bốn chương.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Toàn bộ hệ thống |
| **Vị trí và chức năng** | Toàn máy bay, từ khởi động tới hạ cánh. |
| **Cấu tạo và cơ chế** | Trình tự: động cơ khởi động, rotor đạt tốc độ, collective nâng máy bay, pedal giữ hướng, cyclic đưa máy bay tới trước, rồi trở về hover và hạ xuống. Mỗi bước chỉ nhắc lại cơ cấu đang làm việc. |
| **Liên kết và vai trò tổng thể** | Trả lời câu hỏi điều khiển: **collective đổi độ lớn lực, cyclic đổi hướng lực, pedal đổi hướng mũi. Cả ba đều làm một việc là đổi góc blade.** |
| **Hình minh họa 3D** | Máy bay trong suốt bay trọn một chu trình, hệ thống đang làm việc sáng lên. Dòng công suất và dòng điều khiển cùng hiện. Kết bằng vỏ đặc trở lại, lặp góc máy của mục 01.01. KF 02, 53. |
| **Kiểm chứng** | Tổng hợp từ các mục trên, không thêm dữ kiện mới. |

---

# Phụ lục

## Nguồn

| Mã | Tài liệu | Dùng cho |
|---|---|---|
| [FAA-2] | FAA, *Helicopter Flying Handbook* (FAA-H-8083-21B, 2019), chương 2. [PDF](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch02.pdf) | Khí động học |
| [FAA-3] | Như trên, chương 3. [PDF](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch03.pdf) | Điều khiển |
| [FAA-4] | Như trên, chương 4. [PDF](https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch04.pdf) | Cấu tạo và hệ thống |
| [EASA] | EASA, TCDS IM.R.512, Bell 206/407 Series, Issue 4, 16/12/2019, mục 9. [PDF](https://www.easa.europa.eu/en/downloads/7909/en) | Số liệu 407 |
| [BELL] | Bell, *407GXi Product Specifications* (2025). [PDF](https://www.bellflight.com/-/media/site-specific/bell-flight/documents/products/407-gxi/bell-407gxi-product-specifications.pdf) | Hệ thống 407GXi |
| [FG] | FlightGlobal, "Winning number", 29/01/1997. [Bài](https://flightglobal.com/winning-number/903.article) | Cấu tạo 407 đời đầu. Báo chuyên ngành, không phải tài liệu nhà sản xuất |
| [SKY] | SKYbrary, B407. [Trang](https://skybrary.aero/index.php/B407) | Vị trí động cơ |
| [ANI] | Animagraffs, *How a Helicopter Works (Bell 407)* | Chỉ tham khảo hình ảnh |

Nội dung và số trang được đọc qua công cụ trích văn bản từ PDF. Số trang [EASA] được suy ra từ vị trí header. Cần mở lại đúng trang gốc trước khi khoá lời thoại.

## Điểm còn thiếu nguồn

| # | Mục | Cần xác minh | Nguồn nên tìm |
|---|---|---|---|
| 1 | 01.02, 02.07 | Đường tải từ mast qua ổ đỡ, giá đỡ transmission tới nóc | Maintenance manual của mẫu được chọn |
| 2 | 01.04, 02.08 | Vị trí trục đuôi, điểm trích công suất | Maintenance manual |
| 3 | 01.05 | Cách cross tube hấp thụ năng lượng | FAA AMT Handbook Airframe, maintenance manual |
| 4 | 02.02 | Chiều dòng khí trong Rolls-Royce 250-C47 | Tài liệu Rolls-Royce M250 |
| 5 | 02.05 | Vòng nào của sprag clutch nối động cơ | Maintenance manual |
| 6 | 02.07 | Vị trí rotor brake | Tài liệu kit của Bell |
| 7 | 03.07, 04.03 | Phase lag của hub không bản lề, góc bù ở swashplate | Giáo trình rotorcraft (Leishman, Padfield) |
| 8 | 03.08 | Pha flare của autorotation | FAA HFH chương 11 |
| 9 | 04.02, 04.04 | Chiều dịch của swashplate, hình học mixing | Maintenance manual |
| 10 | 04.05 | Cơ chế van servo, số servo, khác biệt biến thể | Maintenance manual |
| 11 | 04.06 | Chiều quay rotor chính | Flight manual |
| 12 | 04.07 | Thanh pitch control trong lòng trục đuôi | Maintenance manual |
| 13 | 04.08 | Mast nghiêng 5 độ | Maintenance manual |

## Quyết định cần chốt

| # | Câu hỏi | Ảnh hưởng | Đề xuất |
|---|---|---|---|
| Q1 | Mẫu máy bay là Bell 407, mẫu khác, hay thiết kế chung không theo mẫu? | Model, mọi dòng [407], danh sách kiểm chứng | Lấy cấu hình kiểu 407 làm cơ sở vì đã có nguồn số liệu; tự dựng hình, không dùng logo |
| Q2 | Nếu là 407, đời nào? | Động cơ, cockpit, hệ thuỷ lực khác nhau | Chọn một đời và dùng thống nhất. Nguồn hiện có đang trộn đời đầu [FG] và GXi [BELL] |
| Q3 | Thời lượng? | Độ sâu của 30 mục | Chưa ước lượng. Nếu cần rút gọn, giữ trước: 02.03, 02.05, 02.06, 03.01, 03.07, 04.01, 04.03, 04.06 |
| Q4 | Ngôn ngữ voice-over và label? | Thuật ngữ, bố cục chữ | Chưa chốt |
| Q5 | Tỉ lệ khung hình và công cụ dựng? | Bố cục, pipeline | Chưa chốt |
| Q6 | Giải thích phase lag ở mức nào? | Mục 03.07, 04.03 | Nói "phản ứng đến trễ khoảng một phần tư vòng", tránh khẳng định nguyên nhân là hiệu ứng con quay |
| Q7 | Autorotation đặt ở chương 03 như hiện tại, hay gộp vào 02.05? | Độ dài chương 02 và 03 | Giữ ở 03.08, vì cần kiến thức về luồng khí |
| Q8 | Có thêm phần điện và avionics không? | Phạm vi | Không. Ngoài bốn câu hỏi trọng tâm |
