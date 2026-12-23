# Trực thăng: Master Outline v2

**Thể loại:** Technical Documentary, animation 3D
**Trạng thái:** bản đề xuất sau kiểm chứng, chờ duyệt. Chưa có lời thoại, storyboard, model hay code.
**Chuẩn nội dung:** `KICH_BAN.md` (4 chương, giữ nguyên thứ tự và câu hỏi trọng tâm)

## Thay đổi quan trọng so với v1

Bằng chứng đầy đủ nằm trong `technical-research-v1.md`.

| Mã mục | v1 | v2 |
|---|---|---|
| 02.01, 02.06 | 674 hp ghi chung cho động cơ | 674 SHP là mức cất cánh 5 phút, bị chặn bởi giới hạn cơ khí; 862 SHP là khả năng nhiệt động khi chưa lắp |
| 02.05, 02.08 | Chưa rõ điểm trích công suất ra đuôi | Khớp một chiều chia công suất ra hai hướng |
| 02.07 | Rotor brake đi cùng cảnh mast | Rotor brake nằm trên trục vào hộp số |
| 01.04, 02.08 | Thấy trục truyền động bên trong đuôi | Trục ở trên lưng tail boom; bên trong là ống đẩy điều khiển |
| 03.03 | Gọi hub 407 là không bản lề | Mô tả theo bộ phận, không khoá tên phân loại |
| 03.07, 04.03 | Trễ khoảng một phần tư vòng | Trễ một phần vòng quay, tuỳ hub; tách phase lag khỏi góc bố trí linkage |
| 03.08 | Một cảnh ba vòng màu, gộp cả flare | Tách duy trì rpm và hạ cánh; ba vòng đồng tâm chỉ dùng cho rơi thẳng |
| 04.02, 04.04 | "Nâng cả swashplate", "nâng cả cụm" | "Dịch dọc trục"; collective làm cả ba servo phối hợp |
| 04.05 | Hai hệ thuỷ lực riêng | Một mạch chung cho bốn servo trên máy bay CIAIAC mô tả |
| 04.07 | Cơ cấu pitch trong trục cần kiểm chứng | Đã xác minh |
| 04.08 | Mast nghiêng 5 độ gắn với bù trôi ngang | Bỏ số; chỉ minh họa nghiêng trong mặt phẳng ngang |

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
- **Nguyên lý chung** viết ở phần cấu tạo và cơ chế. **[407]** là dữ liệu chung dòng 407. **[407 C47B]** là 407 dùng động cơ 250-C47B, kể cả máy bay trong hồ sơ NTSB. **[407GXi]** là dữ liệu trong tài liệu GXi. Chưa nhãn nào là cấu hình sản xuất được chọn.
- **Keyframe** nằm trong `visual_ref/keyframes/`, ghi bằng hai số đầu tên file (KF 21 là `21_t12m40s_sprag_front.jpg`). Chỉ để tham khảo cách trình bày; hình trong sản phẩm tự thiết kế.
- **Mã nguồn** như [FAA-4] tra ở phần Nguồn cuối file. Video Animagraffs [ANI] chỉ là tham khảo hình ảnh, không dùng để xác nhận kỹ thuật.
- **Chưa đủ nguồn** nghĩa là chưa có nguồn chính thống xác nhận. Không đưa vào lời thoại trước khi xử lý.
- **Nhãn hình "sơ đồ nguyên lý", "mô hình minh họa", "ví dụ"** bắt buộc khi hình không khẳng định cấu tạo thật của máy bay.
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
| **Cấu tạo và cơ chế** | Kết cấu tĩnh. Khi bay, lực nâng đi từ blade qua hub, mast, transmission và giá đỡ xuống nóc thân, rồi tới sàn và khoang chở. Khi đậu, tải dồn xuống càng đáp. **[407 C47B]** transmission gắn vào thân qua các pylon có elastomeric mount; roof beam nhôm đỡ transmission; bulkhead và center post nối nóc với sàn; sàn và nóc là honeycomb panel. |
| **Liên kết và vai trò tổng thể** | Nhận lực kéo lên từ cụm rotor và trọng lượng của mọi thành phần. Là mốc đứng yên để đặt động cơ, hộp số và hệ điều khiển. |
| **Hình minh họa 3D** | Vỏ mờ dần để lộ khung. Đường tải sáng chạy từ hub, qua vỏ transmission, pylon mount, roof beam, bulkhead xuống sàn. Không chỉ vào một ổ đỡ cụ thể. Sau đó đổi sang trạng thái đậu. KF 09, 10. |
| **Kiểm chứng** | Kết cấu và mối nối: [NTSB] tr. 4, 12. Vật liệu [407GXi]: [BELL] tr. 23. **Chưa đủ nguồn:** ổ đỡ nào nhận lực kéo dọc của mast. |

## 01.03 Cabin và vỏ

**Người xem sẽ hiểu:** Vỏ ngoài và khoang người ngồi được gắn vào khung thế nào.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Cabin, sàn, cửa, side panel |
| **Vị trí và chức năng** | Nửa trước thân. Chứa phi công, hành khách và các cần điều khiển. |
| **Cấu tạo và cơ chế** | Sàn, khung cửa và nóc tạo thành khoang có nhiều khoảng mở. Cửa và kính gắn vào khung. **[407]** một phi công, tối đa 6 hành khách. **[407 C47B]** một cột rỗng giữa thân (broom closet) chứa các thanh điều khiển. |
| **Liên kết và vai trò tổng thể** | Các thanh điều khiển đi dưới ghế, về giữa thân, rồi lên nóc trong broom closet, chuẩn bị cho chương 04. |
| **Hình minh họa 3D** | Tách lớp nhẹ: vỏ, cửa, ghế rời ra vừa đủ thấy khung rồi ghép lại. Có hình người để thấy tỉ lệ. KF 09, 11, 52. |
| **Kiểm chứng** | Số người: [EASA] tr. 53. Đường thanh điều khiển: [NTSB] tr. 15. |

## 01.04 Đuôi

**Người xem sẽ hiểu:** Vì sao trực thăng cần một thanh đuôi dài.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Tail boom, cánh ổn định ngang (horizontal stabilizer), cánh đứng (vertical fin) |
| **Vị trí và chức năng** | Kéo dài về sau từ thân. Đưa rotor đuôi ra xa mast và đỡ trục truyền động đuôi. |
| **Cấu tạo và cơ chế** | Kết cấu dạng ống tĩnh. Khoảng cách tới mast là cánh tay đòn: đòn càng dài, lực cần để tạo cùng một moment càng nhỏ. Phần đuôi còn mang cánh ổn định ngang và cánh đứng. **[407]** tail boom là vỏ monocoque, chủ yếu bằng nhôm. |
| **Liên kết và vai trò tổng thể** | Nhận lực ngang của rotor đuôi và truyền về thân thành moment xoay. Cơ chế chống moment để dành cho mục 04.06. |
| **Hình minh họa 3D** | Nhìn từ trên: cánh tay đòn hiện thành đoạn thẳng từ mast tới rotor đuôi. Mở nắp che trên lưng để thấy trục truyền động; cho vỏ trong suốt để thấy ống đẩy điều khiển bên trong. Hai chi tiết này dùng hai màu khác nhau. KF 10, 19. |
| **Kiểm chứng** | Tail boom: [NTSB] tr. 4, [BELL] tr. 23. Ống đẩy trong tail boom: [NTSB] tr. 18. Trục trên lưng: [FG]. **Chưa đủ nguồn:** chiều lực của cánh ổn định ngang và cánh đứng khi bay tới; chỉ nêu tên và vị trí. |

## 01.05 Càng đáp

**Người xem sẽ hiểu:** Càng trượt đỡ máy bay khi đậu và nhận tải khi chạm đất.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Càng trượt (skid landing gear) |
| **Vị trí và chức năng** | Dưới bụng. Đỡ máy bay khi đậu và nhận tải khi hạ cánh. |
| **Cấu tạo và cơ chế** | Hai ống trượt dọc nối với thân qua hai thanh ngang (cross tube). Trong mô hình minh họa, thanh ngang uốn nhẹ khi nhận tải. **[407GXi]** càng dạng ống, skid shoe thay được. |
| **Liên kết và vai trò tổng thể** | Nối thân với mặt đất. Lúc cất cánh, tải chuyển dần từ càng sang rotor. |
| **Hình minh họa 3D** | Góc thấp ngang mặt đất. Độ uốn nhỏ, có nhãn "mô hình minh họa". Không nêu mức năng lượng hấp thụ. KF 07. |
| **Kiểm chứng** | Dạng càng: [BELL] tr. 23. Cross tube trước và sau: [BELL] tr. 50, [NTSB] tr. 7. **Chưa đủ nguồn:** cách cross tube của 407 hấp thụ năng lượng. |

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
| **Cấu tạo và cơ chế** | Bốn khối nối tiếp: nén, đốt, turbine, xả. Vỏ và stator đứng yên; compressor và các turbine quay. **[407GXi]** động cơ 250-C47E/4: 674 SHP khi cất cánh, tối đa 5 phút, và 630 SHP liên tục. Hai mức này trùng giới hạn cơ khí. Khả năng nhiệt động khi chưa lắp lên máy bay là 862 SHP, không phải công suất dùng để bay. |
| **Liên kết và vai trò tổng thể** | Nhận không khí, nhiên liệu và lệnh từ FADEC. Trả công suất cho truyền động và khí thải ra ngoài. |
| **Hình minh họa 3D** | Động cơ đặc trong thân trong suốt, sau đó tách khỏi thân và cắt dọc. Đi qua cả bốn khối một lượt. KF 04, 05, 11. |
| **Kiểm chứng** | Vị trí: [NTSB] tr. 3. Các khối: [FAA-4] tr. 4-8 đến 4-10. Công suất: [BELL] tr. 2, [EASA] tr. 51. **Phụ thuộc biến thể:** TCDS động cơ [EASA-E] tr. 8 dùng bộ số khác (485 và 447 kW), không trộn hai bộ. |

## 02.02 Nén và đốt

**Người xem sẽ hiểu:** Không khí được nén trước khi đốt, và lửa cháy liên tục.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Máy nén (compressor) và buồng đốt (combustion chamber) |
| **Vị trí và chức năng** | Hai khối đầu của đường khí. Tạo dòng khí nóng có năng lượng cao. |
| **Cấu tạo và cơ chế** | Compressor quay hút và nén không khí. Khí nén đi qua ống dẫn tới buồng đốt, gặp nhiên liệu phun vào. Igniter chỉ cần khi khởi động; sau đó lửa tự duy trì. Phần lớn không khí dùng để làm mát. **[407]** một tầng compressor ly tâm, một buồng đốt đơn dạng can. |
| **Liên kết và vai trò tổng thể** | Compressor nhận công quay từ gas producer turbine ở mục 02.03. Buồng đốt cấp khí nóng cho cả hai cụm turbine. |
| **Hình minh họa 3D** | Theo một nhóm hạt không khí từ cửa hút tới buồng đốt, đổi màu khi nóng lên. Nếu vẽ dòng khí quay ngược về trước, gắn nhãn "sơ đồ nguyên lý". KF 12, 13, 17. |
| **Kiểm chứng** | Compressor, buồng đốt: [EASA-E] tr. 7, [NTSB] tr. 18. Igniter, làm mát: [FAA-4] tr. 4-8, 4-10. **Chưa đủ nguồn:** hình học dòng reverse flow của 250-C47. |

## 02.03 Hai cụm turbine độc lập

**Người xem sẽ hiểu:** Một cụm turbine nuôi động cơ, cụm kia kéo rotor, và hai cụm không nối cơ khí với nhau.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Gas producer turbine (N1) và power turbine (N2), còn gọi là free turbine |
| **Vị trí và chức năng** | Sau buồng đốt theo đường khí. Lấy năng lượng của khí nóng đổi thành chuyển động quay. |
| **Cấu tạo và cơ chế** | Khí nóng qua N1 trước: N1 quay compressor. Khí đi tiếp qua N2: N2 quay trục công suất. Hai cụm không nối cơ khí, chỉ liên hệ qua dòng khí. **[407]** mỗi cụm hai tầng; N2 đưa công suất ra qua accessory gearbox. |
| **Liên kết và vai trò tổng thể** | N1 khép kín vòng tự nuôi của động cơ. N2 đưa công suất tới bộ bánh răng. Vì không nối cơ khí, động cơ khởi động được mà không phải kéo ngay cả rotor. |
| **Hình minh họa 3D** | Hai cụm hai màu, vạch đánh dấu trên từng trục để thấy tốc độ khác nhau. Cho N1 quay trước, N2 theo sau; không gắn mốc thời gian hay rpm. KF 14, 15, 16. |
| **Kiểm chứng** | Hai cụm độc lập, số tầng: [NTSB] tr. 18, [EASA-E] tr. 7. Khởi động nhờ air coupling: [FAA-4] tr. 4-12. |

## 02.04 Nhiên liệu và FADEC

**Người xem sẽ hiểu:** Lượng nhiên liệu được tính liên tục để giữ tốc độ rotor gần như không đổi.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Hệ thống nhiên liệu và FADEC (Full Authority Digital Electronic Control) |
| **Vị trí và chức năng** | Bình chứa trong thân, gần trọng tâm. Cấp và định lượng nhiên liệu. |
| **Cấu tạo và cơ chế** | Bơm trong bình đẩy nhiên liệu qua shut-off valve và lọc tới bơm do động cơ dẫn động, rồi tới vòi phun. Khối điện tử (ECU) tính lượng cần, khối thuỷ cơ (HMU) định lượng nhiên liệu. Khi tải rotor tăng, nhiên liệu tăng để giữ tốc độ. **[407]** 483,7 L dùng được; giới hạn tốc độ rotor khi có công suất là 99 đến 100%, tức 409 đến 413 rpm. |
| **Liên kết và vai trò tổng thể** | Nhận tín hiệu tốc độ và tải. Nối trước với mục 04.02: kéo collective làm tải tăng, động cơ phải đáp ứng. |
| **Hình minh họa 3D** | Đường nhiên liệu sáng chạy từ bình lên động cơ. Đồ thị nguyên lý: tải tăng, nhiên liệu tăng, rpm gần như phẳng. Không vẽ số kênh FADEC. KF 29. |
| **Kiểm chứng** | Hệ nhiên liệu: [FAA-4] tr. 4-13; [407GXi] [BELL] tr. 24. ECU, HMU: [NTSB] tr. 18. Governor: [FAA-3] tr. 3-2. Số liệu: [EASA] tr. 51, 52. **Phụ thuộc biến thể:** C47B một kênh, C47E/4 hai kênh, [EASA-E] tr. 7, 8. |

## 02.05 Khớp một chiều

**Người xem sẽ hiểu:** Khi động cơ dừng, rotor vẫn quay tự do.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Freewheeling unit, thường dùng sprag clutch |
| **Vị trí và chức năng** | Giữa động cơ và phần còn lại của hệ truyền động. Truyền công suất một chiều, và tự ngắt khi động cơ chậm hơn rotor. |
| **Cấu tạo và cơ chế** | Các phần tử dạng cam (sprag) nằm giữa hai vòng, một vòng ở phía động cơ, một vòng ở phía rotor. Khi phía động cơ có xu hướng quay nhanh hơn, sprag chèn cứng và hai vòng quay cùng nhau. Khi phía động cơ chậm lại, sprag nhả ra và hai vòng trượt tự do. |
| **Liên kết và vai trò tổng thể** | Phía rotor chia công suất ra hai hướng: tới transmission chính và tới rotor đuôi. Là điều kiện cơ khí cho autorotation ở mục 03.08. |
| **Hình minh họa 3D** | Mặt cắt nhìn thẳng, rồi cận cảnh 3 đến 4 sprag. Chạy chậm hai trạng thái: khoá và trượt. Nhãn chỉ ghi "phía động cơ" và "phía rotor", không ghi vòng trong hay vòng ngoài. Dành thời gian quan sát. KF 21, 22. |
| **Kiểm chứng** | Vị trí, hai nhánh công suất: [NTSB] tr. 12, 13; [BELL] tr. 24. Chức năng: [FAA-4] tr. 4-7. **Chưa đủ nguồn:** vòng nào nối động cơ trên 407. |

## 02.06 Transmission chính

**Người xem sẽ hiểu:** Hộp số đổi quay nhanh, moment nhỏ thành quay chậm, moment lớn, và đổi hướng trục từ ngang sang đứng.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Main rotor transmission |
| **Vị trí và chức năng** | Dưới rotor chính, trên nóc cabin. Giảm tốc và đổi hướng. |
| **Cấu tạo và cơ chế** | Cặp bevel gear đổi hướng trục. Tiếp theo là bộ planetary: sun gear quay, các planet gear lăn trong ring gear, carrier quay chậm và kéo mast. **[407]** ở 100%, trục vào 6.317 rpm, rotor 413 rpm, tỉ số tổng 15,3:1. Hệ truyền động chặn công suất ở mức thấp hơn khả năng nhiệt động của động cơ (mục 02.01). |
| **Liên kết và vai trò tổng thể** | Nhận công suất từ khớp một chiều, trả cho mast. Vỏ hộp số cũng nằm trên đường tải ở mục 01.02. |
| **Hình minh họa 3D** | Vỏ hộp trong suốt, vạch đánh dấu trên từng bánh răng. Trục vào quay khoảng 15,3 vòng thì mast quay một vòng. Không ghi tỉ số riêng của từng cấp. KF 24, 25, 26. |
| **Kiểm chứng** | Chức năng: [FAA-4] tr. 4-11, 4-12. Tốc độ: [EASA] tr. 51, 52; 6.317 / 413 = 15,30. Trục vào nối với động cơ qua khớp một chiều: [NTSB] tr. 12. Một tầng planetary: [NTSB] tr. 12. Bevel, 5 planet, ring cố định: [FG], 407 đời đầu. |

## 02.07 Mast và rotor brake

**Người xem sẽ hiểu:** Mast truyền moment xoắn lên hub, đồng thời là đường nối cơ khí giữa rotor và thân.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Trục rotor (mast) và phanh rotor (rotor brake) |
| **Vị trí và chức năng** | Mast đứng từ transmission lên hub. Rotor brake nằm trên trục vào của transmission, không nằm trên mast. |
| **Cấu tạo và cơ chế** | Mast quay cùng đầu ra của planetary, hub lắp trên mast bằng spline. Mast chịu xoắn, kéo dọc và uốn. Rotor brake dùng đĩa và má kẹp để dừng rotor sau khi tắt máy. **[407 C47B]** rotor brake nằm giữa accessory gearbox và khớp KAflex phía sau; là trang bị tuỳ chọn. |
| **Liên kết và vai trò tổng thể** | Nối đầu ra transmission với hub. Là điểm chuyển từ dòng công suất sang phần tạo lực nâng. |
| **Hình minh họa 3D** | Mast tách khỏi hộp số, thấy spline ở đầu trên. Các loại tải hiện lần lượt ở mức định tính. Rotor brake là một cảnh ngắn ở trục vào, không đặt cạnh mast. KF 23, 26. |
| **Kiểm chứng** | Spline, vị trí rotor brake: [NTSB] tr. 12. Tuỳ chọn: [BELL] tr. 24. **Chưa đủ nguồn:** ổ đỡ nhận lực kéo dọc. |

## 02.08 Truyền động rotor đuôi

**Người xem sẽ hiểu:** Rotor đuôi được dẫn động cơ khí cùng hệ rotor chính, nên hai rotor quay theo tỉ lệ cố định.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Tail rotor drive shaft và tail rotor gearbox |
| **Vị trí và chức năng** | Chạy dọc tail boom tới đuôi. Đưa một phần công suất tới rotor đuôi. |
| **Cấu tạo và cơ chế** | Các đoạn trục quay nối bằng khớp mềm, được ổ đỡ giữ thẳng hàng. Khớp mềm bù độ lệch giữa các đoạn. Gearbox cuối đuôi đổi hướng quay 90 độ và giảm tốc. **[407 C47B]** sáu đoạn trục: đoạn đầu bằng thép tới quạt làm mát dầu, các đoạn sau bằng nhôm. |
| **Liên kết và vai trò tổng thể** | Lấy công suất ở phía rotor của khớp một chiều, nên khi mất động cơ, rotor chính vẫn kéo được rotor đuôi. Quạt làm mát dầu quay cùng trục này. |
| **Hình minh họa 3D** | Bắt đầu ở khớp một chiều, camera bay dọc trên lưng tail boom, dừng ở quạt dầu, một khớp mềm, rồi gearbox. KF 19, 27, 28. |
| **Kiểm chứng** | Thứ tự trục, quạt, khớp mềm, gearbox: [NTSB] tr. 13, 14. Gearbox 90 độ: [BELL] tr. 24. Rotor đuôi khi autorotation: [FAA-11] tr. 11-2. Trục trên lưng: [FG]. |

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
| **Cấu tạo và cơ chế** | Blade gặp không khí ở một góc tấn, đẩy dòng khí xuống và nhận lực theo hướng ngược lại. Lực phụ thuộc hình dạng airfoil, tốc độ dòng khí, mật độ, diện tích và góc tấn. **Pitch angle** là góc đặt cơ khí; **angle of attack** là góc so với dòng khí thật. Hai góc này khác nhau. |
| **Liên kết và vai trò tổng thể** | Nhận chuyển động quay từ mast. Trong bay bình thường tốc độ quay được giữ gần cố định, nên pitch angle là đại lượng điều khiển chính. Đây là chìa khoá của chương 04. |
| **Hình minh họa 3D** | Cắt một lát blade, đặt trong dòng khí. Xoay chậm lát cắt, mũi tên lực đổi theo. Vẽ hai góc bằng hai màu. KF 39 cho kiểu mặt cắt. |
| **Kiểm chứng** | [FAA-2] tr. 2-3, 2-12, 2-13. Vai trò của governor và throttle: [FAA-3] tr. 3-2. |

## 03.02 Cấu tạo blade

**Người xem sẽ hiểu:** Blade nhẹ, dài và được vặn dọc chiều dài.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Main rotor blade: spar, lõi honeycomb, skin, blade twist |
| **Vị trí và chức năng** | Gắn quanh hub. Tạo lực nâng và truyền lực về hub. |
| **Cấu tạo và cơ chế** | Đầu blade đi nhanh hơn gốc nhiều. Blade vặn để góc đặt lớn ở gốc, nhỏ ở đầu, giúp lực nâng phân bố đều hơn. Spar chịu tải chính, lõi giữ hình, skin tạo mặt khí động. **[407]** 4 blade, đường kính rotor 10,66 m; spar và skin sợi thuỷ tinh, lõi Nomex honeycomb. |
| **Liên kết và vai trò tổng thể** | Nhận lực ly tâm và lực nâng, truyền vào blade grip và hub. |
| **Hình minh họa 3D** | Vectơ tốc độ dài dần từ gốc ra đầu. Tách lớp skin, lõi, spar. Nhìn dọc blade để thấy độ vặn. KF 38, 39. |
| **Kiểm chứng** | Tốc độ theo bán kính và blade twist: [FAA-2] tr. 2-9, 2-10. Số blade, đường kính: [EASA] tr. 51. Vật liệu: [NTSB] tr. 12, [BELL] tr. 24. |

## 03.03 Hub và ba chuyển động của blade

**Người xem sẽ hiểu:** Blade không cố định cứng: nó vẫy lên xuống, dao động trước sau và xoay quanh trục dọc.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Rotor hub; flapping, lead/lag, feathering |
| **Vị trí và chức năng** | Đỉnh mast. Giữ blade chống lực ly tâm nhưng vẫn cho blade cử động. |
| **Cấu tạo và cơ chế** | Ba nhóm phổ biến: teetering (semirigid), fully articulated có bản lề, và loại dùng vật liệu đàn hồi hoặc kết cấu uốn. Elastomeric bearing là các lớp cao su và kim loại xen kẽ, biến dạng mà không cần bôi trơn. **[407]** yoke composite kẹp giữa hai hub plate và uốn cho blade vẫy; elastomeric thrust bearing cho blade đổi pitch; lead-lag damper cho dao động trước sau. |
| **Liên kết và vai trò tổng thể** | Nối mast với blade, đỡ pitch horn nhận lệnh từ pitch link ở mục 04.01. |
| **Hình minh họa 3D** | Giữ một blade, cho từng chuyển động chạy riêng rồi chạy cùng nhau, có ghi biên độ phóng đại. Sau đó thay hub trừu tượng bằng hub thật và chỉ đúng phần tử tạo ra từng chuyển động. Không ghi tên phân loại hub. KF 30, 36, 37, 38. |
| **Kiểm chứng** | Ba chuyển động, các loại hub: [FAA-4] tr. 4-2 đến 4-6. Cấu tạo: [NTSB] tr. 12. Yoke uốn: [FG]; flex beam hub: [BELL] tr. 24. Các nguồn gọi loại hub khác nhau, xem research mục 03.03. |

## 03.04 Lực ly tâm và coning

**Người xem sẽ hiểu:** Lực ly tâm giữ blade căng; lực nâng nâng blade thành hình nón thoải.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Centrifugal force và coning |
| **Vị trí và chức năng** | Toàn đĩa rotor. Giải thích vì sao blade mảnh vẫn mang được cả máy bay. |
| **Cấu tạo và cơ chế** | Khi đứng yên, blade võng xuống. Quay nhanh, blade bị kéo căng ra ngoài. Khi có lực nâng, blade nghiêng lên tới vị trí cân bằng. Rpm thấp làm coning tăng. Lực ly tâm ở đây được vẽ trong hệ quy chiếu quay cùng blade. |
| **Liên kết và vai trò tổng thể** | Giải thích vì sao phải giữ rpm rotor ổn định, nối ngược về mục 02.04. |
| **Hình minh họa 3D** | Nhìn ngang: đứng yên, quay chưa tải, quay có tải. Ba tư thế đặt cạnh nhau. KF 31. |
| **Kiểm chứng** | [FAA-2] tr. 2-16. |

## 03.05 Hover

**Người xem sẽ hiểu:** Khi tổng lực nâng bằng trọng lượng, máy bay đứng yên trong không khí.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Hover, induced flow, total rotor thrust |
| **Vị trí và chức năng** | Toàn máy bay và cột khí bên dưới. Trả lời trực tiếp câu hỏi của chương. |
| **Cấu tạo và cơ chế** | Rotor hút khí từ trên và đẩy xuống. Dòng đi xuống qua đĩa (induced flow) làm góc tấn thật nhỏ hơn pitch angle. Lực lớn hơn trọng lượng thì máy bay tăng tốc lên; bằng nhau thì đứng yên hoặc lên đều. |
| **Liên kết và vai trò tổng thể** | Mọi thứ của chương 02 được đổi thành một lực hướng lên. Giữ hover cần chỉnh liên tục, dẫn sang chương 04. |
| **Hình minh họa 3D** | Cột khí bằng các mũi tên lớn, hai mũi tên lực và trọng lượng cân nhau. Cho lực lớn dần để máy bay rời đất. KF 32 cho kiểu mũi tên lực. |
| **Kiểm chứng** | Induced flow: [FAA-2] tr. 2-10, 2-11. Hover: [FAA-2] tr. 2-14, 2-17. Quan hệ lực và gia tốc là định luật Newton. |

## 03.06 Bay tới: nghiêng đĩa rotor

**Người xem sẽ hiểu:** Trực thăng bay tới bằng cách nghiêng hướng lực của rotor chính.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Rotor disk tilt, tip-path plane |
| **Vị trí và chức năng** | Đĩa rotor. Tạo thành phần lực ngang. |
| **Cấu tạo và cơ chế** | Lực tổng của rotor vuông góc với tip-path plane. Đĩa nghiêng về trước thì lực tách thành phần nâng và phần kéo tới. Khi bắt đầu có tốc độ, rotor gặp nhiều không khí chưa bị khuấy hơn nên hiệu quả tăng (translational lift). |
| **Liên kết và vai trò tổng thể** | Cho thấy cần đổi được hướng của đĩa. Cơ cấu làm việc đó nằm ở mục 04.03. |
| **Hình minh họa 3D** | Nhìn ngang, tách vectơ lực thành hai thành phần. Đổi góc nghiêng về bốn hướng để thấy cùng một nguyên lý. KF 32. |
| **Kiểm chứng** | Hướng lực: [FAA-3] tr. 3-3, [FAA-2] tr. 2-17. Translational lift: [FAA-2] tr. 2-21, 2-22. |

## 03.07 Lệch lực nâng, flapping và phase lag

**Người xem sẽ hiểu:** Khi bay tới, hai bên đĩa rotor gặp gió khác nhau, và blade vẫy để cân bằng lại.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Dissymmetry of lift, blade flapping, phase lag |
| **Vị trí và chức năng** | Toàn đĩa rotor khi bay tới. Giải thích vì sao blade phải được phép vẫy. |
| **Cấu tạo và cơ chế** | Blade đi về phía trước cộng thêm tốc độ bay, blade đi về phía sau bị trừ. Blade tiến vẫy lên làm góc tấn giảm; blade lùi vẫy xuống làm góc tấn tăng. Blade không đạt độ vẫy lớn nhất ngay tại nơi pitch lớn nhất, mà trễ một phần vòng quay. Mức trễ phụ thuộc hub: 90 độ với mô hình bản lề ở tâm và không độ cứng, nhỏ hơn khi bản lề lệch tâm hoặc hub có độ cứng. |
| **Liên kết và vai trò tổng thể** | Giải thích vai trò của hub ở mục 03.03, và vì sao cơ cấu điều khiển ở mục 04.03 phải tính đến độ trễ. |
| **Hình minh họa 3D** | Nhìn từ trên với trường gió đều, vectơ cộng trừ trên từng blade. Theo một blade trọn một vòng. Phase lag là cung màu giữa hai mốc "pitch lớn nhất" và "vẫy lớn nhất". Không ghi số độ trên hub 407; chỉ ghi 90 độ nếu vẽ mô hình lý tưởng có nhãn. KF 33, 34, 35. |
| **Kiểm chứng** | Dissymmetry, flapping: [FAA-2] tr. 2-19 đến 2-21. Phase lag: [NASA] mục 4.1, tr. 5; [FAA-2] tr. 2-17 nêu khoảng 90 độ theo mô hình con quay. **Chưa đủ nguồn:** giá trị của hub 407. |

## 03.08 Autorotation

**Người xem sẽ hiểu:** Mất động cơ, luồng khí đi lên giữ rotor tiếp tục quay; gần mặt đất, phi công dùng năng lượng đó để hạ nhẹ.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Autorotation: driven, driving và stall region |
| **Vị trí và chức năng** | Toàn đĩa rotor khi hạ xuống không có công suất. |
| **Cấu tạo và cơ chế** | **A. Duy trì rpm:** khớp một chiều đã tách động cơ. Máy bay hạ xuống, không khí đi lên qua đĩa. Driving region kéo rotor quay, driven region và stall region cản lại; collective chỉnh cân bằng giữa chúng. **B. Hạ cánh:** flare bằng cyclic kéo về sau làm giảm tốc độ tới và tốc độ rơi; sau đó đưa máy bay về ngang và nâng collective để dùng động năng rotor đỡ cú chạm. |
| **Liên kết và vai trò tổng thể** | Ghép mục 02.05 với chương 03. Rotor chính vẫn kéo rotor đuôi, nên vẫn điều khiển được hướng. |
| **Hình minh họa 3D** | Ba cảnh riêng. Một, rơi thẳng trong không khí lặng: ba vòng màu đồng tâm. Hai, bay tới: ba vùng dời ra ngoài ở phía blade lùi, phía blade tiến nằm nhiều trong driven region, gần gốc phía lùi có reversed flow. Ba, flare rồi cushion, không vẽ đồ thị rpm. Trình bày như một chế độ làm việc của cơ khí. KF 20. |
| **Kiểm chứng** | Ba vùng, vertical và forward: [FAA-2] tr. 2-26, hình 2-47, 2-49. Duy trì rpm: [FAA-11] tr. 11-2. Flare và cushion: [FAA-11] tr. 11-4, 11-5. Tỉ lệ 30, 45, 25% chỉ áp cho trường hợp rơi thẳng. |

**Nối sang chương sau:** Lực nâng phụ thuộc góc của từng blade, và muốn đổi hướng bay thì góc đó phải thay đổi khi blade đang quay. Phi công ngồi yên trong cabin, vậy lệnh của họ đi vào một rotor đang quay bằng cách nào?

---

# Chương 04: Swashplate, điều khiển, rotor đuôi

**Câu hỏi trọng tâm: Làm sao nó bay theo ý muốn?**

**Đích đến:** Người xem lần theo được từng lệnh từ tay chân phi công tới góc của blade, và tới chuyển động của máy bay.

## 04.01 Swashplate

**Người xem sẽ hiểu:** Một phần đứng yên và một phần quay, nối nhau bằng bearing, đưa lệnh từ thân sang rotor.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Swashplate: stationary swashplate, rotating swashplate, collective sleeve, pitch link, pitch horn |
| **Vị trí và chức năng** | Bao quanh mast, dưới hub. Là ranh giới giữa hệ điều khiển đứng yên và rotor quay. |
| **Cấu tạo và cơ chế** | Phần đứng yên nối với thanh điều khiển và được giữ bằng anti-drive link. Phần quay đi cùng mast nhờ drive link, nối với từng blade qua pitch link và pitch horn. Hai phần nối nhau bằng bearing, đặt trên khớp cầu gắn với một ống trượt (sleeve), nên cùng dịch theo phương trục mast và cùng nghiêng. |
| **Liên kết và vai trò tổng thể** | Nhận vị trí từ các servo ở mục 04.05. Trả góc pitch cho từng blade ở mục 03.01. |
| **Hình minh họa 3D** | Bắt đầu với hub mờ. Tô phần đứng yên và phần quay hai màu, giữ hai màu này đến hết chương. Tách hai phần rồi ghép lại khi đang quay. Sleeve trượt trên giá đỡ cố định bao quanh mast, không cọ trực tiếp lên mast. KF 40, 41, 42. |
| **Kiểm chứng** | [FAA-4] tr. 4-6, 4-7. Drive link, anti-drive link, collective sleeve [407 C47B]: [NTSB] tr. 17. Pitch link thẳng đứng: [FG]. **Chưa đủ nguồn:** chi tiết giá đỡ của sleeve, mới thấy qua trích đoạn BHT-407-MM. |

## 04.02 Collective: lên và xuống

**Người xem sẽ hiểu:** Dịch cả swashplate dọc trục thì mọi blade đổi góc cùng một lượng.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Cần collective |
| **Vị trí và chức năng** | Bên trái ghế phi công. Đổi độ lớn tổng lực rotor. |
| **Cấu tạo và cơ chế** | Kéo cần lên, chuyển động qua các thanh đẩy làm swashplate dịch dọc trục mast mà không đổi độ nghiêng. Mọi pitch link đi cùng một đoạn, mọi blade tăng pitch như nhau. Lực nâng tăng, lực cản cũng tăng nên động cơ phải thêm công suất. Chiều dịch của swashplate tuỳ cách bố trí pitch horn. |
| **Liên kết và vai trò tổng thể** | Tác động lên mục 03.05. Kéo theo phản ứng của FADEC ở mục 02.04 và nhu cầu chống moment ở mục 04.06. |
| **Hình minh họa 3D** | Chia khung: tay kéo cần, swashplate dịch dọc trục, blade tăng góc, máy bay lên. Swashplate vẽ như sơ đồ nguyên lý có nhãn; không khẳng định 407 dịch lên hay xuống. KF 43, 46. |
| **Kiểm chứng** | Cần lên thì pitch tăng đều: [FAA-3] tr. 3-2. Collective lever và sleeve [407 C47B]: [NTSB] tr. 17. **Chưa đủ nguồn:** chiều dịch của sleeve trên 407. |

## 04.03 Cyclic: nghiêng theo hướng bay

**Người xem sẽ hiểu:** Nghiêng swashplate thì mỗi blade đổi góc liên tục theo vị trí trong vòng quay.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Cần cyclic |
| **Vị trí và chức năng** | Trước ghế phi công. Đổi hướng lực rotor. |
| **Cấu tạo và cơ chế** | Đẩy cần, swashplate nghiêng. Khi quay một vòng, pitch link của mỗi blade đi lên rồi xuống một lần, nên pitch tăng rồi giảm theo chu kỳ. Có hai góc cần phân biệt: **phase lag** là độ trễ của blade; **góc bố trí linkage** là độ lệch mà nhà thiết kế chọn giữa điểm nối điều khiển và blade nhận lệnh, để đĩa nghiêng đúng hướng cần đẩy. |
| **Liên kết và vai trò tổng thể** | Dùng kết quả của mục 03.07 để tạo độ nghiêng ở mục 03.06. |
| **Hình minh họa 3D** | Cảnh trung tâm của chương. Theo một blade tô màu trong trọn một vòng, kèm đồ thị pitch và đồ thị flapping theo góc quay để thấy độ trễ. Hai góc vẽ bằng hai màu, không ghi số. Sau đó hiện đủ mọi blade và cho đĩa nghiêng. KF 40, 43, 46. |
| **Kiểm chứng** | Đĩa nghiêng theo cyclic: [FAA-3] tr. 3-3. Rig lệch khoảng 90 độ trong mô hình của FAA: [FAA-3] tr. 3-3, 3-4. Phase bù được bằng điều khiển: [NASA] tr. 6. **Phụ thuộc biến thể:** swashplate 407 được rephase so với OH-58D ([FG]), chưa có số. |

## 04.04 Đường điều khiển và mixing

**Người xem sẽ hiểu:** Ba lệnh đi song song từ sàn lên nóc và gặp nhau ở swashplate.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Control tube, bellcrank, mixer lever |
| **Vị trí và chức năng** | Đi dưới ghế, về giữa thân, lên nóc trong broom closet. Chuyển cử động của cần thành lệnh cho servo. |
| **Cấu tạo và cơ chế** | Thanh đẩy truyền chuyển động thẳng, bellcrank đổi hướng. Mixer bellcrank kết hợp lệnh collective và cyclic. Khi kéo collective, servo giữa dịch chuyển và hai servo cyclic cũng đáp ứng, để độ nghiêng của rotor không đổi. **[407 C47B]** bốn thanh đẩy trong broom closet: ba cho rotor chính, một cho rotor đuôi. |
| **Liên kết và vai trò tổng thể** | Nối cần lái với servo. Hai lệnh collective và cyclic cộng vào nhau tại đây. |
| **Hình minh họa 3D** | Thân trong suốt, chỉ giữ cần, thanh và swashplate. Chạy cyclic riêng, rồi collective: cả ba servo cùng cử động. Phần mixing vẽ như sơ đồ cộng hai lệnh, có nhãn "sơ đồ nguyên lý". KF 43, 45, 46. |
| **Kiểm chứng** | Đường đi, mixer bellcrank, bốn thanh: [NTSB] tr. 15, 16. Ba servo phối hợp: [CIAIAC] mục 1.6.2, tr. 6. **Chưa đủ nguồn:** hình học và tỉ lệ đòn của mixing. |

## 04.05 Servo thuỷ lực

**Người xem sẽ hiểu:** Áp suất dầu khuếch đại lực tay để thắng lực từ rotor.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Hydraulic servo actuator, bơm, bình dầu |
| **Vị trí và chức năng** | Ba servo của rotor chính nằm trên nóc, trước transmission. Một servo cho rotor đuôi nằm phía sau. Giảm lực phi công phải dùng. |
| **Cấu tạo và cơ chế** | Thanh điều khiển dịch một van nhỏ. Van đưa dầu áp suất cao vào một phía piston, piston đẩy cơ cấu điều khiển. Trong nguyên lý servo cơ khí, vị trí piston phản hồi về van để dừng đúng chỗ. **[407 C47B]** bơm gắn vào main gearbox. **[407]** trên máy bay CIAIAC mô tả, một bình và một bơm cấp cho cả bốn servo ở 1.000 psi. |
| **Liên kết và vai trò tổng thể** | Lấy năng lượng từ mục 02.06, nhận lệnh từ mục 04.04, đẩy mục 04.01. |
| **Hình minh họa 3D** | Toàn cảnh ba servo: lateral cyclic bên trái, collective ở giữa, longitudinal cyclic bên phải. Cắt dọc một servo: van, hai buồng dầu, piston; phần phản hồi có nhãn "nguyên lý chung". Một mạch dầu chung. Servo đuôi để ở góc rộng. KF 44. |
| **Kiểm chứng** | Số lượng, vị trí, thứ tự: [NTSB] tr. 15. Mạch dầu, áp suất, van: [CIAIAC] mục 1.6.3, tr. 6 đến 8. Bơm: [NTSB] tr. 18. **Chưa đủ nguồn:** phản hồi vị trí của servo 407, cấu hình thuỷ lực GXi; [NTSB] và [CIAIAC] khác nhau về vị trí servo đuôi. |

## 04.06 Moment phản lực và rotor đuôi

**Người xem sẽ hiểu:** Quay rotor theo một chiều thì thân bị đẩy quay theo chiều ngược lại.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Torque reaction, tail rotor (antitorque) |
| **Vị trí và chức năng** | Cuối tail boom. Giữ thân không tự xoay và điều khiển hướng mũi. |
| **Cấu tạo và cơ chế** | Động cơ tác dụng moment lên rotor, rotor tác dụng moment ngược lên thân. Rotor đuôi tạo lực ngang; lực nhân tay đòn cho moment cân bằng. **[407]** 2 blade, đường kính 1,65 m. |
| **Liên kết và vai trò tổng thể** | Dùng tay đòn ở mục 01.04 và công suất ở mục 02.08. Khi collective tăng, moment tăng, rotor đuôi phải tạo thêm lực. |
| **Hình minh họa 3D** | Nhìn từ trên: bỏ rotor đuôi thì thân xoay chậm, thêm lực đuôi thì đứng lại. Chiều quay theo ví dụ của FAA (ngược chiều kim đồng hồ), có nhãn "ví dụ". KF 48, 49 cho cụm đuôi. |
| **Kiểm chứng** | [FAA-2] tr. 2-15; [FAA-4] tr. 4-7. Kích thước [407]: [EASA] tr. 51. Teetering: [NTSB] tr. 13. **Chưa đủ nguồn:** chiều quay rotor chính của 407. |

## 04.07 Pedal: điều khiển hướng mũi

**Người xem sẽ hiểu:** Pedal đổi góc blade đuôi; rotor đuôi không cần quay nhanh hay chậm hơn.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Antitorque pedal, tail rotor pitch control |
| **Vị trí và chức năng** | Pedal ở sàn trước ghế, cơ cấu đổi pitch nằm trong trục rotor đuôi. Điều khiển yaw. |
| **Cấu tạo và cơ chế** | Lệnh từ pedal đi lên nóc, ra servo phía sau, rồi qua một ống đẩy dài trong tail boom tới bellcrank ở gearbox đuôi. Cơ cấu trong lòng trục rotor đuôi kéo hai pitch link, làm hai blade cùng đổi góc. Lực đuôi lớn hơn hoặc nhỏ hơn mức cân bằng thì mũi quay sang một bên. |
| **Liên kết và vai trò tổng thể** | Cùng ý tưởng với collective ở mục 04.02: đổi pitch đồng thời, nhưng trên rotor đuôi. |
| **Hình minh họa 3D** | Theo lệnh từ pedal ra tới đuôi. Cắt trục rotor đuôi để thấy cơ cấu đổi pitch bên trong trục đang quay. Đặt cạnh cảnh collective để người xem nhận ra điểm giống nhau. KF 47, 48. |
| **Kiểm chứng** | Pedal và pitch: [FAA-3] tr. 3-4. Đường điều khiển, cơ cấu trong trục [407 C47B]: [NTSB] tr. 15, 17, 18. |

## 04.08 Trôi ngang và phối hợp điều khiển

**Người xem sẽ hiểu:** Mỗi lệnh kéo theo lệnh khác, nên phi công điều khiển cả ba cùng lúc.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Translating tendency, control coordination |
| **Vị trí và chức năng** | Toàn máy bay. Cho thấy các hệ thống ràng buộc nhau. |
| **Cấu tạo và cơ chế** | Lực rotor đuôi chống được moment nhưng cũng đẩy cả máy bay sang ngang. Cách bù là nghiêng nhẹ lực rotor chính sang phía ngược lại, trong mặt phẳng ngang của máy bay: bằng cách lắp transmission hơi nghiêng ngang, rig đĩa, hoặc bằng cyclic. Kéo collective cần thêm công suất, thêm lực đuôi, rồi chỉnh lại cyclic. |
| **Liên kết và vai trò tổng thể** | Nối mục 02.04, 04.02, 04.03 và 04.07 thành một vòng. |
| **Hình minh họa 3D** | Nhìn từ phía sau: lực đuôi đẩy ngang, đĩa rotor nghiêng nhẹ về phía ngược lại. Không dùng góc nghiêng ra trước của mast trong cảnh này và không ghi số độ. Sau đó là một lần cất cánh với cả ba lệnh cùng hiện. KF 32 chỉ tham khảo kiểu mũi tên. |
| **Kiểm chứng** | Translating tendency, cách bù và hướng nghiêng ngang: [FAA-2] tr. 2-15. Phối hợp trong hover: [FAA-2] tr. 2-14. **Chưa đủ nguồn:** góc lắp mast của 407. Con số 5 độ đã bỏ. |

## 04.09 Tổng hợp: một chuyến bay

**Người xem sẽ hiểu:** Bay theo ý muốn là đổi góc blade đúng lúc, bằng công suất và cơ khí đã thấy ở cả bốn chương.

| Trường | Nội dung |
|---|---|
| **Hệ thống** | Toàn bộ hệ thống |
| **Vị trí và chức năng** | Toàn máy bay, từ khởi động tới hạ cánh. |
| **Cấu tạo và cơ chế** | Trình tự: động cơ khởi động, rotor đạt tốc độ, collective nâng máy bay, pedal giữ hướng, cyclic đưa máy bay tới trước, rồi trở về hover và hạ xuống. Tốc độ rotor được giữ gần cố định suốt chuyến bay. Mỗi bước chỉ nhắc lại cơ cấu đang làm việc. |
| **Liên kết và vai trò tổng thể** | Trả lời câu hỏi điều khiển: **collective đổi độ lớn lực, cyclic đổi hướng lực, pedal đổi hướng mũi. Cả ba đều làm một việc là đổi góc blade.** |
| **Hình minh họa 3D** | Máy bay trong suốt bay trọn một chu trình, hệ thống đang làm việc sáng lên. Dòng công suất và dòng điều khiển cùng hiện. Kết bằng vỏ đặc trở lại, lặp góc máy của mục 01.01. KF 02, 53. |
| **Kiểm chứng** | Vai trò ba lệnh: [FAA-3] tr. 3-2 đến 3-4. Phần còn lại tổng hợp từ các mục trên. |

---

# Phụ lục

## Nguồn

Danh mục đầy đủ, mức đọc và ghi chú nằm trong `technical-research-v1.md`.

| Mã | Tài liệu | URL |
|---|---|---|
| [FAA-2] | FAA, Helicopter Flying Handbook, FAA-H-8083-21B, 2019, chương 2 | https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch02.pdf |
| [FAA-3] | Như trên, chương 3 | https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch03.pdf |
| [FAA-4] | Như trên, chương 4 | https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch04.pdf |
| [FAA-11] | Như trên, chương 11 | https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch11.pdf |
| [BELL] | Bell Textron, Bell 407GXi Product Specifications, February 2026 | https://cdn.prod.website-files.com/69962e7c529fad1593d62066/69fb30a60c9120b092852edf_bell-407gxi-product-specifications.pdf |
| [EASA] | EASA, TCDS EASA.IM.R.512, Bell 206/407 Series, Issue 4, 16/12/2019, mục 9 | https://www.easa.europa.eu/en/downloads/7909/en |
| [EASA-E] | EASA, TCDS IM.E.109, Rolls-Royce 250-C28 series, Issue 04, 12/10/2017 | https://www.easa.europa.eu/en/downloads/20485/en |
| [NTSB] | NTSB, Airworthiness Group Chair's Factual Report, CEN23FA071, 25/10/2023. Máy bay: Bell 407 S/N 53595, sản xuất 2004, động cơ 250-C47B | https://ntsb.app.box.com/s/ggbdd16ezo992vpuzgfk6ujy41ta4nc1 |
| [CIAIAC] | CIAIAC (Tây Ban Nha), Report A-008/2011, Bell 407 EC-KTA | https://www.mivau.gob.es/recursos_mfom/pdf/03C2AF1C-5F5C-48D2-88DE-F43C9D24B986/125084/2011_008_A_ENG.pdf |
| [NASA] | Grip, Johnson và cộng sự, Flight Dynamics of a Mars Helicopter, ERF 2017, mục 4.1 và 4.2 | https://rotorcraft.arc.nasa.gov/Publications/files/ERF2017_final.pdf |
| [FG] | FlightGlobal, Winning number, 29/01/1997 | https://flightglobal.com/winning-number/903.article |
| [SKY] | SKYbrary, B407 | https://skybrary.aero/index.php/B407 |
| [SLIDE] | Jordan Sisco, Bell 407 Rotor and Transmission Systems, SlideShare | https://www.slideshare.net/slideshow/bell-407-rotor-and-transmission-systems/82015764 |
| [ANI] | Animagraffs, How a Helicopter Works (Bell 407). Chỉ tham khảo hình ảnh | https://www.youtube.com/watch?v=u1lU64CG8p8 |

## Cảnh còn chờ xác minh

Số thứ tự giữ theo phụ lục v1. Các điểm 2, 6, 8, 12 đã giải quyết.

| # | Mục | Còn thiếu | Cách dựng tạm |
|---|---|---|---|
| 1 | 01.02, 02.07 | Đường tải từ mast tới nóc | Mũi tên tải đi qua vỏ hộp số, không chỉ vào bearing |
| 3 | 01.05 | Cross tube hấp thụ năng lượng | Độ uốn nhỏ, nhãn mô hình minh họa |
| 4 | 02.02 | Chiều dòng khí 250-C47 | Sơ đồ nguyên lý reverse flow |
| 5 | 02.05 | Vòng nào của sprag nối động cơ | Nhãn phía động cơ, phía rotor |
| 7 | 03.07, 04.03 | Phase lag và góc bù | Cung góc không ghi số |
| 9 | 04.02, 04.04 | Chiều swashplate, mixing | Sơ đồ nguyên lý, không ghi lên hay xuống |
| 10 | 04.05 | Van servo, số servo, biến thể | Vẽ servo như nguyên lý chung |
| 11 | 04.06 | Chiều quay rotor chính | Dùng chiều ví dụ của FAA, có nhãn |
| 13 | 04.08 | Mast nghiêng 5 độ | Không dùng số; minh họa bù trôi ngang bằng nghiêng ngang có nhãn nguyên lý |

## Quyết định cần người dùng chốt

| # | Câu hỏi | Ảnh hưởng | Ghi chú sau kiểm chứng |
|---|---|---|---|
| Q1 | Mẫu máy bay: Bell 407, mẫu khác, hay thiết kế chung? | Model, mọi nhãn [407] | Nguồn cấu tạo tốt nhất hiện có là cho 407 dùng động cơ C47B |
| Q2 | Nếu là 407: đời C47B hay GXi? | FADEC, bơm nhiên liệu, cockpit, thuỷ lực | GXi có số liệu công bố rõ, nhưng thiếu nguồn cấu tạo bên trong |
| Q3 | Thời lượng? | Độ sâu của 30 mục | Còn mở |
| Q4 | Ngôn ngữ voice-over và label? | Thuật ngữ, bố cục chữ | Còn mở |
| Q5 | Tỉ lệ khung hình và công cụ dựng? | Bố cục, pipeline | Còn mở |
| Q6 | Phase lag giải thích sâu tới đâu? | 03.07, 04.03 | Đề xuất: nêu có độ trễ và cơ cấu có bù, không nêu số |
| Q7 | Autorotation ở 03.08? | Chương 02, 03 | v2 giữ ở 03.08 theo yêu cầu, liên kết với 02.05 |
| Q8 | Thêm phần điện và avionics? | Phạm vi | Đề xuất: không, vì nằm ngoài bốn câu hỏi trọng tâm |
| Q9 | Có mua hoặc mượn maintenance manual không? | Các điểm 1, 5, 7, 9, 10, 13 | Nếu không, dựng các cảnh đó dưới dạng sơ đồ nguyên lý |
