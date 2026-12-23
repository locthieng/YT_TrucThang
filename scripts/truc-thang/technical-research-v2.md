# Trực thăng — Technical Research v2

Bản đối chiếu cho [kịch bản v1](kich-ban-v1.md), dựa trên [outline v2](master-outline-v2.md). Mẫu tạm là Bell 407 với Rolls-Royce 250-C47B. Mã N595RL chỉ chiếc máy bay được khảo sát, không đại diện cho mọi cấu hình.

## Quyết định biên tập sau khi rà soát

| Mục | Bằng chứng và giới hạn | Áp dụng trong kịch bản |
|---|---|---|
| 01.02, 02.07 | [NTSB] tr. 4, 12 mô tả dầm nóc, giá đỡ và liên kết then hoa | Theo đường tải ở cấp cụm. Không xác định ổ chặn dọc trục. Phanh ở đường vào trên chiếc có trang bị. |
| 02.01, 02.06 | [EASA] mục 9, tr. 51, 5.1 và 5.3.1 có cả C47B. Giới hạn động cơ đã lắp TOP 674 HP trong 5 phút, MCP 630 HP. Mục 5.3.2 dẫn sang RFM về giới hạn mô-men truyền động. | Chỉ dùng tốc độ danh định 6.317 và 413 vòng/phút khi khớp đóng, tương ứng khoảng 15,3 vòng đầu vào cho mỗi vòng rotor. Không đưa công suất nhiệt động GXi vào lời. |
| 02.02–04 | [CAA] tr. 3 và [NTSB] tr. 18–19 xác nhận loại buồng đốt, hai cụm turbine và điều khiển nhiên liệu | Phân biệt đường khí với đường truyền cơ. C47B dùng ECU và HMU. C47E/4 dùng FMU và FPPU thay HMU. |
| 03.07, 04.03 | [NASA] mục 4.1 và 4.2 cung cấp nguyên lý, thiếu số của 407 | Hai dấu phương vị riêng cho pitch và flapping. Không dùng cung đo góc làm thông số lắp đặt. |
| 03.08 | [FAA-2] hình 2-47 và 2-49, [FAA-11] tr. 11-2 đến 11-5 | Tách hạ thẳng, hạ có vận tốc tới, flare và đỡ khi chạm đất. |
| 04.02, 04.04 | [FAA-3] tr. 3-2, [NTSB] tr. 15–17 | Đổi pitch đồng đều, giữ phần biến thiên do cyclic. Tránh suy ra chiều trượt từ chiều kéo cần. |
| 04.05, 04.07 | [NTSB] tr. 15 và 18 xác nhận servo đuôi giữa thân chính và dầm đuôi trên N595RL. Chưa mở lại được [CIAIAC] của EC-KTA. | Chỉ mô tả thứ tự nối các bộ phận. Không khóa vị trí servo, số mạch hay áp suất. |
| 04.08 | [FAA-2] tr. 2-15 mô tả lực ngang | Nhìn từ sau, đĩa nghiêng sang bên quanh trục dọc. Không gán góc lắp mast. |

**Phạm vi kiểm tra.** Bảng dưới lưu 79 nhận định về outline v1 và phân loại gốc (50 đã xác minh, 13 cần sửa, 11 chưa đủ nguồn, 5 phụ thuộc biến thể). Đây là lịch sử đối chiếu, không phải số lỗi còn trong lời dẫn. Đã rà nội dung cả bảng và 13 điểm, cập nhật bằng chứng ở 02.02, 02.04, 04.05 và diễn giải ở 04.08. Lần này đọc lại văn bản PDF [NTSB] và [CAA], đối chiếu trích đoạn [EASA] tr. 51–52, [EASA-E] tr. 12 và các phần FAA. Các mức đọc khác kế thừa từ v1. Chưa kiểm tra độc lập mọi trang, đặc biệt [CIAIAC]. Nếu chỉ dẫn cũ khác quyết định trên, dùng quyết định trên.

**Cảnh dùng sơ đồ tạm.** 01.02 và 01.05 (đường tải), 01.04 và 02.08 (tuyến trục), 02.02 (đường khí), 02.05–06 (sprag và cơ cấu bánh răng), 03.03–04 (biến dạng), 03.07–08 (đáp ứng và phân vùng), 04.01–05 (liên kết và servo), 04.06–08 (chiều quay ví dụ và bù lực). Không suy ra kích thước hay góc lắp từ hình minh họa. Điểm 2 trong phụ lục đã rõ nơi trích công suất, vị trí chính xác của trục dưới nắp vẫn cần tài liệu Bell.

## Cách đọc bảng

**Trạng thái**

- **Đã xác minh:** có nguồn đã mở, đúng phạm vi ghi ở cột biến thể.
- **Cần sửa:** v1 sai, thiếu điều kiện, hoặc dễ gây hiểu sai.
- **Chưa đủ nguồn:** chỉ có trích đoạn tìm kiếm, nguồn không chính thức, hoặc các nguồn mâu thuẫn.
- **Phụ thuộc biến thể:** đúng hay sai tuỳ đời máy, cấu hình hoặc điều kiện bay.

**Mức đọc nguồn** (ghi trong danh mục nguồn)

- **Gốc:** đã xem đúng trang tài liệu trên trình duyệt.
- **Văn bản:** đọc qua công cụ trích văn bản từ PDF. Nội dung dùng được, nhưng cần nhìn lại trang và hình gốc trước khi khoá lời thoại.
- **Trích đoạn tìm kiếm:** chỉ thấy đoạn ngắn trong kết quả tìm kiếm. Không dùng để xác minh một mình.

**Biến thể:** "407 C47B" là 407 với động cơ 250-C47B, gồm máy bay trong hồ sơ [NTSB]. "Chung dòng 407" là dữ liệu TCDS áp cho Model 407. "407GXi" là dữ liệu trong tài liệu GXi.

## Bảng kiểm chứng

| Mã mục | Nhận định v1 | Biến thể và điều kiện | Trạng thái | Bằng chứng | Sửa nội dung và hình 3D |
|---|---|---|---|---|---|
| 01.01 | Các cụm chính: thân, càng đáp, động cơ, transmission, rotor chính, rotor đuôi | Trực thăng một rotor chính | **Đã xác minh** | [FAA-4] tr. 4-1, 4-2, hình 4-1 | Giữ nguyên |
| 01.02 | Thân treo dưới rotor khi bay, nóc nhận tải lớn từ transmission | 407 C47B | **Đã xác minh** | [NTSB] tr. 4: roof beam nhôm đỡ transmission và phần trước động cơ; bulkhead và center post nối nóc với sàn. Tr. 12: hộp số gắn vào thân qua pylon có elastomeric mount | Bổ sung roof beam, pylon mount, bulkhead, center post vào đường tải |
| 01.02 | Lực nâng đi từ hub qua mast, transmission rồi xuống thân | Nguyên lý chung; 407 | **Chưa đủ nguồn** | [NTSB] tr. 12 xác nhận các mối nối. Chưa có nguồn nói ổ đỡ nào nhận lực kéo dọc của mast | Vẽ mũi tên tải đi qua vỏ hộp số, không chỉ vào một bearing cụ thể |
| 01.02 | Cabin aluminum honeycomb và semimonocoque, side panel composite | 407GXi | **Đã xác minh** | [BELL] tr. 23. [NTSB] tr. 4 mô tả 407 C47B: sàn và nóc honeycomb, thân giữa semi-monocoque nhôm và composite | Chia thân thành ba phần: trước, giữa, tail boom |
| 01.03 | Một phi công, tối đa 6 hành khách | Chung dòng 407 | **Đã xác minh** | [EASA] mục 9, tr. 53 | Giữ nguyên |
| 01.03 | Thanh điều khiển đi lên nóc phía sau ghế trước | 407 C47B | **Đã xác minh** | [NTSB] tr. 15: đi dưới ghế, về giữa thân, rồi lên theo khoang gọi là broom closet | Dùng tên control column (broom closet) |
| 01.04 | Tail boom monocoque | Chung dòng 407 | **Đã xác minh** | [BELL] tr. 23; [NTSB] tr. 4: vỏ monocoque chủ yếu bằng nhôm | Giữ nguyên |
| 01.04 | Chỉ dẫn hình: cắt vỏ để thấy khung và trục bên trong đuôi | 407 | **Cần sửa** | [FG]: trục chạy dọc trên lưng tail boom. [NTSB] tr. 18: ống đẩy điều khiển rotor đuôi mới nằm trong tail boom | Trục truyền động ở trên lưng, dưới nắp che. Ống đẩy chạy bên trong. Vị trí trên lưng mới có nguồn báo chuyên ngành |
| 01.04 | Cánh ổn định ngang và cánh đứng tạo lực khí động khi bay tới | Nguyên lý chung | **Chưa đủ nguồn** | [BELL] tr. 23 chỉ xác nhận có hai bộ phận này | Nêu tên và vị trí; chưa vẽ chiều lực |
| 01.05 | Càng ống, skid shoe thay được | 407GXi | **Đã xác minh** | [BELL] tr. 23. Cross tube trước và sau có trong danh mục linh kiện, tr. 50 | Giữ nguyên |
| 01.05 | Cross tube uốn để hấp thụ năng lượng khi chạm đất | Nguyên lý chung; 407 chưa rõ | **Chưa đủ nguồn** | Chỉ thấy trong trích đoạn tìm kiếm của bằng sáng chế US 11198504: càng trượt truyền thống dựa vào biến dạng dẻo của cross tube. Chưa mở bản gốc | Minh họa độ uốn đàn hồi nhỏ, ghi "mô hình minh họa". Không nêu mức năng lượng |
| 02.01 | Động cơ turboshaft nằm sau transmission, trên nóc thân | 407 C47B | **Đã xác minh** | [NTSB] tr. 3; [SKY] | Giữ nguyên |
| 02.01 | Công suất cất cánh 674 hp | 407GXi, giới hạn 5 phút | **Cần sửa** | [BELL] tr. 2: Takeoff Power (5 minutes) 674 SHP, Mechanical Limit 674 SHP, Uninstalled Thermodynamic Capability 862 SHP. [EASA] tr. 51: TOP 5 phút, torque 100%, 674 hp | Nêu ba điều kiện: mức lắp trên máy bay, 5 phút, bị chặn bởi giới hạn cơ khí. Không gọi 862 SHP là công suất bay |
| 02.01 | Công suất liên tục (v1 chưa nêu) | 407GXi | **Đã xác minh** | [BELL] tr. 2: Maximum Continuous 630 SHP, Mechanical Limit 630 SHP, Uninstalled Thermodynamic 761 SHP. [EASA] tr. 51: MCP 630 hp, torque 93,5% | Thêm vào bảng biến thể, không cần đọc trong video |
| 02.01 | Công suất chứng nhận của riêng động cơ | C47B, C47B/8, C47E/4 | **Phụ thuộc biến thể** | [EASA-E] mục III.6, tr. 8: cất cánh 485 kW (5 phút), liên tục 447 kW; điều kiện sea level ISA, không trích khí hay công suất ngoài. Đổi đơn vị: 485 / 0,7457 = 650 shp; 447 / 0,7457 = 599 shp | Khác 674/630 hp của TCDS máy bay. Chưa có nguồn giải thích chênh lệch. Không trộn hai bộ số trong một cảnh |
| 02.02 | Một tầng compressor ly tâm, một buồng đốt | C47B, C47B/8, C47E/4 | **Đã xác minh** | [EASA-E] mục III.2, tr. 7; [NTSB] tr. 18: single can-type combustor | Bổ sung: buồng đốt đơn dạng can |
| 02.02 | Igniter chỉ cần khi khởi động; khoảng 75% khí nạp dùng để làm mát | Nguyên lý chung | **Đã xác minh** | [FAA-4] tr. 4-8, 4-10 | Giữ định tính, không gán 75% cho 250-C47 |
| 02.02 | Khí nén đi ra sau tới buồng đốt rồi ngược về trước qua turbine | Rolls-Royce 250 Series III/IV | **Chưa đủ nguồn** | [CAA] tr. 3 xác nhận buồng đốt dạng ống đơn dòng đảo chiều cho họ Series III/IV. [NTSB] tr. 18 xác nhận một buồng đốt C47B. Chưa có mặt cắt đường ống đúng cấu hình. | Chỉ vẽ sự đổi hướng trong buồng đốt dạng sơ đồ. Không khóa hướng trước sau so với thân. |
| 02.03 | Gas producer hai tầng, power turbine hai tầng | C47B, C47B/8, C47E/4 | **Đã xác minh** | [EASA-E] mục III.2, tr. 7; [NTSB] tr. 18 | Giữ nguyên |
| 02.03 | Hai cụm turbine không nối cơ khí; N1 kéo compressor, N2 kéo rotor | Free turbine; 407 C47B | **Đã xác minh** | [NTSB] tr. 18; [FAA-4] tr. 4-10 | Bổ sung: N2 truyền công suất qua accessory gearbox |
| 02.03 | Chỉ dẫn hình: N1 quay trước, N2 bắt đầu sau | Nguyên lý chung | **Đã xác minh** | [FAA-4] tr. 4-12: air coupling thay cho clutch | Không gắn mốc thời gian hay rpm cho lúc rotor bắt đầu quay |
| 02.04 | 483,7 L nhiên liệu dùng được | Chung dòng 407 | **Đã xác minh** | [EASA] tr. 51: 483,7 L (127,8 US gal); [BELL] tr. 2: 127,8 US gal | Giữ nguyên |
| 02.04 | Rotor khi có công suất nằm trong 99 đến 100% | Chung dòng 407, giới hạn chứng nhận | **Đã xác minh** | [EASA] tr. 52: 409 đến 413 rpm. Khi không có công suất: 85 đến 107%, 351 đến 442 rpm | Ghi rõ đây là giới hạn, không phải độ chính xác của bộ điều khiển |
| 02.04 | FADEC điều khiển nhiên liệu | Khác nhau theo đời động cơ | **Phụ thuộc biến thể** | [CAA] tr. 3 và [NTSB] tr. 18–19. C47B có FADEC một kênh, ECU điều khiển HMU. C47E/4 có hai kênh, thay HMU bằng FMU và FPPU. | Chỉ minh họa ECU và HMU trên C47B. |
| 02.04 | Bơm trong bình và bơm do động cơ dẫn động | 407GXi | **Đã xác minh** | [BELL] tr. 24: 2 boost pump ở bình chính, 2 transfer pump ở bình trước, bơm engine-driven | Ghi nhãn 407GXi |
| 02.05 | Khớp một chiều nằm giữa động cơ và transmission | Chung dòng 407 | **Đã xác minh** | [BELL] tr. 24; [NTSB] tr. 12 | Bổ sung: đầu ra chia hai hướng, tới hộp số chính và ra rotor đuôi ([NTSB] tr. 13) |
| 02.05 | Sprag là "con lăn dạng cam" | Nguyên lý chung | **Cần sửa** | Lỗi diễn đạt: sprag là phần tử cam nghiêng và chèn, không lăn. [FAA-4] tr. 4-7 dùng tên sprag clutch | Đổi thành "phần tử dạng cam" |
| 02.05 | Vòng nào nối động cơ | 407 | **Chưa đủ nguồn** | [SLIDE] slide 4: động cơ kéo vòng ngoài, qua sprag tới trục trong. Đây là slide đào tạo do cá nhân đăng, không phải tài liệu Bell | Dùng nhãn "phía động cơ" và "phía rotor", chưa gọi vòng trong hay vòng ngoài |
| 02.06 | 6.317 rpm vào, 413 rpm ra, tỉ số khoảng 15,3:1 | Chung dòng 407, ở 100% | **Đã xác minh** | [EASA] tr. 51: trục ra động cơ 6.317 rpm; tr. 52: rotor 413 rpm; [EASA-E] mục IV.2, tr. 12: 100% = 6.317 rpm. Tính: 6.317 rpm / 413 rpm ≈ 15,30. Trục vào hộp số nối qua khớp một chiều và KAflex ([NTSB] tr. 12), nên cùng tốc độ khi khớp khoá | Đây là tỉ số tổng tính từ tốc độ. [SLIDE] slide 2 ghi 15,29:1 |
| 02.06 | Bevel gear, rồi planetary với ring gear cố định, 5 planet | 407 đời đầu | **Đã xác minh** | [FG]: hai cấp giảm tốc, spiral bevel, sun, 5 pinion, ring cố định. [NTSB] tr. 12: một tầng sun và planetary kéo mast. Số planet và ring cố định chỉ có [FG] | Hai cấp gồm một cấp bevel và một tầng planetary. Không tự chia tỉ số cho từng cấp |
| 02.06 | Giới hạn công suất hộp số | 407GXi | **Phụ thuộc biến thể** | [BELL] tr. 2 ghi Mechanical Limit 674 SHP (cất cánh) và 630 SHP (liên tục). [EASA] tr. 51 dẫn về RFM cho giới hạn torque | Giải thích: động cơ có khả năng nhiệt động cao hơn mức mà hệ truyền động được phép nhận |
| 02.07 | Mast quay cùng planetary, hub gắn trên mast | 407 C47B | **Đã xác minh** | [NTSB] tr. 12: hub nối mast bằng spline | Thêm spline vào hình |
| 02.07 | Mast mang cả trọng lượng máy bay khi bay | Nguyên lý chung; 407 | **Chưa đủ nguồn** | [SLIDE] slide 9: mast chịu xoắn, kéo và uốn. Không phải tài liệu Bell | Giữ ý định tính. Thêm tải uốn. Không vẽ ổ đỡ nhận lực dọc |
| 02.07 | Rotor brake nằm trên đường truyền động (v1 đặt cùng cảnh mast) | 407 C47B; kit tuỳ chọn | **Cần sửa** | [NTSB] tr. 12: giữa mặt bích ra của accessory gearbox và khớp KAflex phía sau của trục vào. [BELL] tr. 24: kit tuỳ chọn | Chuyển rotor brake về trục vào hộp số, không gắn vào mast |
| 02.08 | Lấy công suất ở phía rotor của khớp một chiều | 407 C47B | **Đã xác minh** | [NTSB] tr. 13: công suất từ freewheeling unit ra rotor đuôi. [FAA-11] tr. 11-2: rotor đuôi vẫn được dẫn động khi autorotation | Trên 407 nhánh đuôi bắt đầu ở freewheeling unit, không phải ở vỏ hộp số chính |
| 02.08 | Nhiều đoạn trục, khớp mềm, ổ đỡ; quạt làm mát dầu nằm trên trục | 407 C47B | **Đã xác minh** | [NTSB] tr. 13: 6 đoạn trục; đoạn đầu bằng thép tới oil cooler blower, các đoạn sau bằng nhôm; mỗi mối nối có flexible disc pack; tr. 14: hangar bearing | Vẽ đúng thứ tự: đoạn thép, quạt, các đoạn nhôm |
| 02.08 | Gearbox đuôi đổi hướng 90 độ | Chung dòng 407 | **Đã xác minh** | [BELL] tr. 24. [NTSB] tr. 13: gearbox còn giảm tốc | Bổ sung chức năng giảm tốc |
| 03.01 | Lift phụ thuộc tốc độ, mật độ, diện tích, góc tấn; pitch angle khác AOA | Nguyên lý chung | **Đã xác minh** | [FAA-2] tr. 2-3, 2-12, 2-13 | Bổ sung hình dạng airfoil |
| 03.01 | Pitch angle là đại lượng duy nhất phi công đổi trực tiếp | Nguyên lý chung | **Cần sửa** | [FAA-3] tr. 3-2: phi công còn có throttle; governor giữ rpm | Sửa: "Trong bay bình thường rpm được giữ gần cố định, nên pitch angle là đại lượng điều khiển chính" |
| 03.02 | Blade twist: góc đặt lớn ở gốc, nhỏ ở đầu | Nguyên lý chung | **Đã xác minh** | [FAA-2] tr. 2-9 | Giữ nguyên, không ghi số độ |
| 03.02 | 4 blade, đường kính 10,66 m; spar, skin sợi thuỷ tinh, lõi Nomex | 407 C47B; kích thước chung dòng 407 | **Đã xác minh** | [EASA] tr. 51; [NTSB] tr. 12; [BELL] tr. 24: four fiberglass blades | Giữ nguyên |
| 03.03 | Ba chuyển động flapping, lead/lag, feathering | Nguyên lý chung | **Đã xác minh** | [FAA-4] tr. 4-2 đến 4-6 | Giữ nguyên |
| 03.03 | Hub 407 là loại không bản lề | Chung dòng 407 | **Cần sửa** | Các nguồn phân loại khác nhau. [BELL] tr. 24: soft in plane flex beam hub. [FG]: hingeless. [NTSB] tr. 3: fully-articulated | Không khoá tên phân loại. Mô tả bằng bộ phận và chuyển động |
| 03.03 | Yoke uốn cho flapping; phần tử đàn hồi lo lead/lag và pitch | 407 C47B | **Đã xác minh** | [NTSB] tr. 12: yoke giữa hai hub plate; elastomeric thrust bearing cho đổi pitch; lead-lag damper bearing; shear (pivot) bearing. [FG]: yoke linh hoạt cho flapping | Gọi đúng tên từng phần tử. Biên độ trong hình là phóng đại |
| 03.04 | Coning do cân bằng lực ly tâm và lift; rpm thấp làm coning tăng | Nguyên lý chung | **Đã xác minh** | [FAA-2] tr. 2-16 | Ghi rõ lực ly tâm thuộc hệ quy chiếu quay |
| 03.05 | Induced flow làm AOA nhỏ hơn pitch angle | Nguyên lý chung | **Đã xác minh** | [FAA-2] tr. 2-10, 2-11 | Giữ nguyên |
| 03.05 | Lực lớn hơn trọng lượng thì tăng tốc lên, bằng nhau thì đứng yên hoặc lên đều | Không gió, bỏ qua lực cản thân | **Đã xác minh** | Định luật Newton. [FAA-2] tr. 2-17 nói đơn giản hơn: lớn hơn thì đi lên | Giữ cách nói của v1 |
| 03.06 | Lực tổng vuông góc với tip-path plane, nghiêng đĩa sinh thành phần ngang | Nguyên lý chung | **Đã xác minh** | [FAA-3] tr. 3-3; [FAA-2] tr. 2-17 | Giữ nguyên |
| 03.06 | Có tốc độ thì hiệu quả rotor tăng | Nguyên lý chung | **Đã xác minh** | [FAA-2] tr. 2-21, 2-22: translational lift | Không vẽ hiệu quả tăng mãi theo tốc độ |
| 03.07 | Blade tiến vẫy lên, blade lùi vẫy xuống, flapping cân bằng lift | Nguyên lý chung | **Đã xác minh** | [FAA-2] tr. 2-19 đến 2-21 | Giữ nguyên |
| 03.07 | Phản ứng của blade đến trễ khoảng một phần tư vòng | So sánh: góc phương vị nơi cyclic pitch cực đại với góc phương vị nơi flapping cực đại | **Cần sửa** | [FAA-2] tr. 2-17: khoảng 90 độ, theo mô hình con quay, ví dụ rotor hai blade. [NASA] mục 4.1, tr. 5: đúng 90 độ khi bản lề ở tâm và không có độ cứng; bản lề lệch tâm hoặc có độ cứng thì độ trễ giảm | Nói "trễ một phần vòng quay". Chỉ ghi 90 độ trên mô hình lý tưởng có nhãn |
| 03.07 | Giá trị phase lag của hub 407 | 407 | **Chưa đủ nguồn** | Không tìm được nguồn đúng cấu hình | Cung phase lag không ghi số độ |
| 03.08 | Ba vùng đồng tâm driven, driving, stall | Vertical autorotation, không gió | **Phụ thuộc biến thể** | [FAA-2] tr. 2-26, hình 2-47: khoảng 30%, 45%, 25% bán kính. Forward autorotation, cùng trang và hình 2-49: ba vùng dời ra ngoài ở phía retreating; phía advancing có nhiều driven hơn; gần gốc có reversed flow | Vẽ hai trạng thái: ba vòng đồng tâm khi rơi thẳng, rồi ba vùng lệch khi bay tới |
| 03.08 | Cân bằng ba vùng giữ rpm | Autorotation ổn định | **Đã xác minh** | [FAA-2] tr. 2-26: driving cân với driven và stall; collective chỉnh kích thước các vùng. [FAA-11] tr. 11-2: dòng khí đi lên giữ rpm | Giữ, đặt thành phần A của mục |
| 03.08 | Gần mặt đất, năng lượng quay đổi thành lift để giảm tốc độ rơi | Flare và touchdown | **Cần sửa** | [FAA-11] tr. 11-4, 11-5: aft cyclic giảm tốc độ tới và tốc độ rơi; sau đó đưa máy bay về ngang và nâng collective để dùng động năng rotor. [FAA-2] tr. 2-26: rpm có xu hướng tăng khi flare | Tách thành hai bước: flare bằng cyclic, rồi cushion bằng collective. Phần B của mục |
| 04.01 | Hai đĩa, một đứng yên, một quay; anti-drive link và drive link | Nguyên lý chung; 407 C47B | **Đã xác minh** | [FAA-4] tr. 4-6, 4-7; [NTSB] tr. 17: stationary, rotating swashplate, 2 drive link, anti-drive link, collective sleeve | Bổ sung collective sleeve |
| 04.01 | "Hai đĩa áp vào nhau", "trượt dọc mast" | 407 | **Cần sửa** | [FAA-4] tr. 4-7: nối qua uniball sleeve. Trích đoạn BHT-407-MM-8 trong hồ sơ NTSB: pivot sleeve chạy dọc swashplate support. Bản gốc chưa mở lại được | Hai phần nối bằng bearing. Trượt theo phương trục mast, trên giá đỡ cố định bao quanh mast |
| 04.01 | Pitch link thẳng đứng, nối pitch horn | 407 | **Đã xác minh** | [FG]: link thẳng đứng thay link nghiêng của OH-58D; [NTSB] tr. 12 | Giữ nguyên |
| 04.02 | Kéo cần collective lên thì mọi blade tăng pitch cùng lượng | Nguyên lý chung | **Đã xác minh** | [FAA-3] tr. 3-2 | Giữ nguyên |
| 04.02 | "Nâng cả swashplate" để tăng pitch | 407 | **Cần sửa** | Ba chiều khác nhau: cần đi lên ([FAA-3] tr. 3-2), pitch tăng (cùng trang), sleeve trượt dọc trục. Chiều của sleeve chưa có nguồn; trích đoạn flight manual 407 chỉ nói raises and lowers | Đổi thành "dịch cả swashplate dọc trục". Hình dùng sơ đồ nguyên lý, không ghi lên hay xuống cho 407 |
| 04.03 | Nghiêng swashplate thì pitch của mỗi blade tăng rồi giảm một lần mỗi vòng | Nguyên lý chung | **Đã xác minh** | [FAA-4] tr. 4-6, 4-7; [NASA] mục 4.1, tr. 5 | Giữ nguyên |
| 04.03 | Lệnh được đặt sớm để bù phase lag | So sánh: góc lệch giữa điểm nối điều khiển và phương vị blade nhận lệnh | **Phụ thuộc biến thể** | [FAA-3] tr. 3-3, 3-4: linkage được rig để giảm pitch khoảng 90 độ trước và tăng khoảng 90 độ sau vị trí cần. [NASA] tr. 6: phase bù được bằng cách chỉnh điều khiển. [FG]: swashplate 407 được rephase so với OH-58D, không nêu góc | Tách hai góc: phase lag của blade và góc bố trí linkage. Không ghi số cho 407, không khẳng định hai góc bằng nhau |
| 04.04 | Đường điều khiển dưới sàn, lên sau ghế, tới nóc | 407 C47B | **Đã xác minh** | [NTSB] tr. 15, 16: 4 push-pull tube trong broom closet; mixer bellcrank ở đường này | Đặt mixer bellcrank ở phần dưới của đường điều khiển |
| 04.04 | "Collective nâng cả cụm" mà vẫn giữ độ nghiêng | 407 | **Cần sửa** | [CIAIAC] mục 1.6.2, tr. 6: khi kéo collective, servo giữa dịch chuyển và hai servo cyclic cũng phải đáp ứng để không đổi lateral và longitudinal attitude của rotor | Sửa: collective làm cả ba servo phối hợp. Bỏ chữ "nâng" |
| 04.04 | Hình học mixing chi tiết | 407 | **Chưa đủ nguồn** | [NTSB] xác nhận có mixer bellcrank; không có kích thước hay tỉ lệ đòn | Dùng sơ đồ cộng hai lệnh, ghi "sơ đồ nguyên lý" |
| 04.05 | Số servo | 407 C47B | **Đã xác minh** | [NTSB] tr. 15: 3 servo rotor chính trước hộp số (lateral cyclic trái, collective giữa, longitudinal cyclic phải) và 1 servo rotor đuôi. [CIAIAC] tr. 5: 4 servo | Vẽ 3 + 1. Thứ tự trái, giữa, phải theo [NTSB] |
| 04.05 | Vị trí servo rotor đuôi | 407 | **Chưa đủ nguồn** | [NTSB] tr. 15, 18 xác nhận khoang thân trung gian trên N595RL. [CIAIAC] tr. 5 theo v1 mô tả khác, chưa mở lại được bản EC-KTA. Chưa kết luận nguyên nhân khác biệt. | 04.05 và 04.07 đều đặt servo trên sơ đồ đường lệnh tách khỏi hình thân máy bay. |
| 04.05 | Hệ thuỷ lực riêng cho rotor chính và rotor đuôi | 407 | **Cần sửa** | v1 đọc sai dòng của Bell: "(separate pump and reservoir)", tr. 24. [CIAIAC] mục 1.6.3, tr. 6, hình 5 tr. 7: một bình, một bơm cấp cho cả 4 servo, 1.000 ± 25 psi. Dòng chữ tương tự đã có trong bản thông số 407 năm 2010 và 2013 | Vẽ một mạch chung cho 407 được CIAIAC mô tả. Cấu hình GXi: cần hỏi lại Bell |
| 04.05 | Bơm do transmission dẫn động | 407 C47B | **Đã xác minh** | [NTSB] tr. 18: bơm gắn vào vỏ main gearbox; [FAA-4] tr. 4-16 | Giữ nguyên |
| 04.05 | Phi công chỉ dịch van, dầu đẩy piston | 407 | **Đã xác minh** | [CIAIAC] mục 1.6.3.1, tr. 7; hình 6, tr. 8: input linkage nối vào van | Giữ nguyên |
| 04.05 | Khi tới nơi, van tự đóng nên piston dừng | Nguyên lý servo cơ khí | **Chưa đủ nguồn** | Hình 6 của [CIAIAC] cho thấy input linkage gắn với cả van và đầu servo, nhưng văn bản không mô tả phản hồi vị trí | Vẽ như nguyên lý chung, có nhãn. Không gán cho servo của 407 |
| 04.06 | Rotor quay một chiều, thân bị đẩy theo chiều ngược; rotor đuôi chống lại | Nguyên lý chung | **Đã xác minh** | [FAA-2] tr. 2-15 | Giữ nguyên |
| 04.06 | Rotor đuôi 2 blade, đường kính 1,65 m | Chung dòng 407 | **Đã xác minh** | [EASA] tr. 51; [NTSB] tr. 13: teetering | Giữ nguyên |
| 04.06 | Chiều quay rotor chính | 407 | **Chưa đủ nguồn** | Chưa có nguồn chính thức. [FAA-2] tr. 2-15 chỉ lấy ngược chiều kim đồng hồ làm ví dụ | Sơ đồ dùng chiều ví dụ của FAA, có nhãn. Model 407 chờ xác nhận |
| 04.07 | Pedal đổi pitch hai blade đuôi, qua đó đổi lực đuôi | Nguyên lý chung | **Đã xác minh** | [FAA-3] tr. 3-4 | Giữ nguyên |
| 04.07 | Cơ cấu đổi pitch nằm trong lòng trục rotor đuôi | 407 C47B | **Đã xác minh** | [NTSB] tr. 18: pitch change mechanism nằm trong tail rotor output shaft | Bỏ nhãn cần kiểm chứng. Vẽ đường: servo, ống đẩy trong tail boom, bellcrank ở gearbox, cơ cấu trong trục, pitch link |
| 04.08 | Rotor đuôi đẩy máy bay trôi ngang; bù bằng nghiêng lực rotor chính | Rotor quay ngược chiều kim đồng hồ nhìn từ trên | **Đã xác minh** | [FAA-2] tr. 2-15: mast nghiêng nhẹ sang trái khi nhìn từ phía sau, hoặc rig đĩa nghiêng trái khi cyclic ở giữa | Góc nhìn đổi thành từ phía sau. Đĩa nghiêng sang bên quanh trục dọc |
| 04.08 | Mast 407 nghiêng 5 độ, nêu trong ngữ cảnh bù trôi ngang | 407 | **Cần sửa** | [SLIDE] slide 6 ghi 5 độ, không nói hướng. Diễn đàn phi công và flashcard (trích đoạn tìm kiếm) ghi 5 độ ra trước và khoảng 1 độ sang trái. Không có nguồn chính thức | Không dùng 5 độ để minh họa bù trôi ngang. Bỏ con số khỏi video cho tới khi có maintenance manual |
| 04.09 | Collective đổi độ lớn lực, cyclic đổi hướng lực, pedal đổi hướng mũi; cả ba đều đổi pitch | Nguyên lý chung | **Đã xác minh** | [FAA-3] tr. 3-2 đến 3-4 | Giữ. Thêm rằng rpm được FADEC giữ gần cố định |

## Các điểm ưu tiên

### 862 SHP và 674 SHP (02.01, 02.06)

| Mức trong tài liệu GXi | Cất cánh | Liên tục | Ý nghĩa |
|---|---|---|---|
| Rated power | 674 SHP, 5 phút | 630 SHP | Mức được dùng trên máy bay |
| Uninstalled Thermodynamic Capability | 862 SHP | 761 SHP | Khả năng nhiệt động của động cơ khi chưa lắp lên máy bay |
| Mechanical Limit | 674 SHP | 630 SHP | Giới hạn cơ khí, trùng với rated power |

Nguồn: [BELL] tr. 2. Tài liệu chỉ ghi giới hạn 5 phút cho công suất cất cánh. Tốc độ trục và tỉ số truyền không có trong tài liệu này; chúng lấy từ [EASA] và [EASA-E].

### Hai góc khác nhau của cyclic (03.07, 04.03)

| Đại lượng | So sánh cái gì với cái gì | Biết gì |
|---|---|---|
| Phase lag của blade | Phương vị nơi cyclic pitch cực đại, và phương vị nơi flapping cực đại | 90 độ với bản lề ở tâm, không độ cứng. Nhỏ hơn khi bản lề lệch tâm hoặc hub có độ cứng. [NASA] tr. 5 |
| Góc bố trí linkage | Phương vị điểm nối trên swashplate, và phương vị blade mà nó điều khiển | Do thiết kế chọn, có tính đến phase lag. 407 được rephase so với OH-58D, chưa có số. [FG] |

### Vertical và forward autorotation (03.08)

Ba vòng đồng tâm chỉ vẽ cho vertical autorotation trong không khí lặng. Khi bay tới, ba vùng dời ra ngoài ở phía retreating, phía advancing nằm nhiều trong driven region, và gần gốc phía retreating có reversed flow. Nguồn: [FAA-2] tr. 2-26, hình 2-47 và 2-49.

### Ba chiều chuyển động của collective (04.02, 04.04)

| Chuyển động | Chiều | Trạng thái |
|---|---|---|
| Cần collective | Kéo lên để tăng pitch | Đã xác minh, [FAA-3] tr. 3-2 |
| Blade pitch | Tăng đều ở mọi blade | Đã xác minh, [FAA-3] tr. 3-2 |
| Collective sleeve và swashplate | Trượt theo phương trục mast; lên hay xuống chưa rõ | Chưa đủ nguồn |

### Góc nghiêng mast (04.08)

Trong ví dụ FAA, đĩa rotor nghiêng quanh trục dọc, sang trái khi nhìn từ phía sau với rotor quay ngược chiều kim đồng hồ ([FAA-2] tr. 2-15). Góc 5 độ của 407 không có nguồn chính thức, và các nguồn không chính thức nói đó là nghiêng ra trước. Vì vậy không dùng 5 độ trong cảnh này.

## 13 điểm thiếu nguồn của v1

| # | Mục | Vấn đề | Kết quả | Bằng chứng hoặc khoảng trống | Tài liệu cần tìm | Cách minh họa an toàn |
|---|---|---|---|---|---|---|
| 1 | 01.02, 02.07 | Đường tải từ mast tới nóc | Giải quyết một phần | Có roof beam, pylon mount, bulkhead, center post ([NTSB] tr. 4, 12). Còn thiếu ổ đỡ nhận lực dọc của mast | BHT-407-MM, chương transmission và mast | Mũi tên tải đi qua vỏ hộp số, không chỉ vào bearing |
| 2 | 01.04, 02.08 | Vị trí trục đuôi, điểm trích công suất | Giải quyết | Trích từ freewheeling unit ([NTSB] tr. 13). Trục trên lưng tail boom theo [FG] | BHT-407-MM, chương tail rotor drive, để xác nhận vị trí trên lưng | Tạm vẽ hai đường truyền song song trên sơ đồ, không khóa vị trí dưới nắp |
| 3 | 01.05 | Cross tube hấp thụ năng lượng | Còn mở | Chỉ có trích đoạn bằng sáng chế, chưa đọc bản gốc | Bằng sáng chế US 11198504; BHT-407-MM chương 32 | Độ uốn nhỏ, nhãn mô hình minh họa |
| 4 | 02.02 | Chiều dòng khí 250-C47 | Giải quyết một phần | [CAA] tr. 3 xác nhận reverse flow. Thiếu hình học ống dẫn | Rolls-Royce M250-C47 O&M Manual, phần mô tả | Sơ đồ nguyên lý buồng đốt đảo dòng |
| 5 | 02.05 | Vòng nào của sprag nối động cơ | Còn mở | [SLIDE] ghi vòng ngoài; không chính thức | BHT-407-MM hoặc CR&O, freewheeling unit | Nhãn phía động cơ, phía rotor |
| 6 | 02.07 | Vị trí rotor brake | Giải quyết | Trên trục vào, giữa accessory gearbox và KAflex sau ([NTSB] tr. 12) | Không cần thêm | Vẽ theo mô tả, ghi tuỳ chọn |
| 7 | 03.07, 04.03 | Phase lag và góc bù | Nguyên lý đã giải quyết, số của 407 còn mở | [NASA] tr. 5 nêu khi nào là 90 độ và khi nào nhỏ hơn. [FG]: swashplate 407 được rephase, không nêu góc | Giáo trình Padfield hoặc Leishman; tài liệu rigging BHT-407-MM | Cung góc không ghi số |
| 8 | 03.08 | Pha flare | Giải quyết | [FAA-11] tr. 11-4, 11-5, 11-7 | Không cần thêm | Hai bước tách riêng |
| 9 | 04.02, 04.04 | Chiều swashplate, mixing | Giải quyết một phần | Có mixer bellcrank ([NTSB] tr. 15) và phối hợp ba servo ([CIAIAC] tr. 6). Chiều sleeve và hình học còn mở | BHT-407-MM chương 67; Bell 407 Rotorcraft Flight Manual phần mô tả hệ thống | Sơ đồ nguyên lý, không ghi lên hay xuống |
| 10 | 04.05 | Van servo, số servo, biến thể | Giải quyết một phần | 4 servo, một bình và một bơm trên máy bay CIAIAC mô tả. Phản hồi vị trí và cấu hình GXi còn mở | BHT-407-MM chương hydraulic; xác nhận của Bell cho GXi | Vẽ servo như nguyên lý chung |
| 11 | 04.06 | Chiều quay rotor chính | Còn mở | Chưa có nguồn chính thức cho 407 | Bell 407 Rotorcraft Flight Manual; ảnh chụp blade của máy bay thật | Dùng chiều ví dụ của FAA, có nhãn |
| 12 | 04.07 | Cơ cấu pitch trong trục đuôi | Giải quyết | [NTSB] tr. 18 | Không cần thêm | Vẽ cắt trục |
| 13 | 04.08 | Mast nghiêng 5 độ | Đã sửa cách dùng, số còn mở | 5 độ nhiều khả năng là nghiêng dọc, chỉ có nguồn không chính thức | BHT-407-MM, transmission installation | Không dùng số; minh họa bù trôi ngang bằng nghiêng ngang có nhãn nguyên lý |

## Phát hiện mới

| Mã | Mục | Nội dung |
|---|---|---|
| N1 | Nguồn | Link tài liệu Bell trong v1 trả lỗi 404 khi mở bằng trình duyệt ngày 23/12/2026. v2 dùng bản February 2026 |
| N2 | 04.05 | v1 đọc sai ghi chú separate pump and reservoir thành hai hệ thuỷ lực riêng |
| N3 | 04.05 | Hai cơ quan điều tra mô tả khác nhau về vị trí servo rotor đuôi |
| N4 | 03.03 | Bell, FlightGlobal và NTSB gọi loại hub 407 bằng ba cách khác nhau |
| N5 | 02.01 | TCDS động cơ (485/447 kW) và TCDS máy bay (674/630 hp) cho hai bộ công suất khác nhau |
| N6 | 03.08 | FAA chương 2 nói rpm tăng khi flare; chương 11 tr. 11-7 nói rpm giảm khi blade trả năng lượng. Hai mô tả có thể ứng với hai thời điểm, nên hình không vẽ đồ thị rpm liên tục |
| N7 | 02.04 | FADEC một kênh hay hai kênh phụ thuộc đời động cơ |

## Danh mục nguồn

| Mã | Tài liệu | Mức đọc theo v1, bổ sung của v2 ghi riêng | URL |
|---|---|---|---|
| [CAA] | CAA New Zealand, Type Acceptance Report Rolls Royce 250 Series III/IV, Rev. 1, 05/02/2018 | v2 đọc văn bản PDF, tr. in 3, phần mô tả Series III/IV và Revision 1 | https://www.aviation.govt.nz/assets/aircraft/type-acceptance-reports/Rolls-Royce-250-Series-III-IV-Rev1.pdf#page=7 |
| [FAA-2] | FAA, Helicopter Flying Handbook, FAA-H-8083-21B, 2019, chương 2 | Gốc: tr. 2-15, 2-17, 2-26. Văn bản: các trang còn lại | https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch02.pdf |
| [FAA-3] | Như trên, chương 3 | Gốc: tr. 3-3. Văn bản: các trang còn lại | https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch03.pdf |
| [FAA-4] | Như trên, chương 4 | Văn bản | https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch04.pdf |
| [FAA-11] | Như trên, chương 11 | Văn bản | https://www.faa.gov/sites/faa.gov/files/regulations_policies/handbooks_manuals/aviation/helicopter_flying_handbook/hfh_ch11.pdf |
| [BELL] | Bell Textron, Bell 407GXi Product Specifications, February 2026 | Văn bản. Bản January 2025 có cùng các dòng được trích | https://cdn.prod.website-files.com/69962e7c529fad1593d62066/69fb30a60c9120b092852edf_bell-407gxi-product-specifications.pdf |
| [EASA] | EASA, TCDS EASA.IM.R.512, Bell 206/407 Series, Issue 4, 16/12/2019, mục 9 | Văn bản; số trang suy ra từ header, cần đối chiếu | https://www.easa.europa.eu/sites/default/files/dfu/TCDS_EASA_IM_R512_Bell206_407_Issue_04.pdf |
| [EASA-E] | EASA, TCDS IM.E.109, Rolls-Royce 250-C28 series, Issue 04, 12/10/2017 | Văn bản | https://www.easa.europa.eu/en/downloads/20485/en |
| [NTSB] | NTSB, Airworthiness Group Chair's Factual Report, CEN23FA071, 25/10/2023. Máy bay: Bell 407 S/N 53595, sản xuất 2004, động cơ 250-C47B | Gốc: tr. 2 đến 19 | https://data.ntsb.gov/Docket/Document/docBLOB?FileExtension=pdf&FileName=Airworthiness+Group+Factual+Report+%28CEN23FA071%29-Rel.pdf&ID=16273420 |
| [CIAIAC] | CIAIAC (Tây Ban Nha), Report A-008/2011, Bell 407 EC-KTA | Gốc: tr. in 4 đến 8 (PDF 16 đến 20) | https://www.mivau.gob.es/recursos_mfom/pdf/03C2AF1C-5F5C-48D2-88DE-F43C9D24B986/125084/2011_008_A_ENG.pdf |
| [NASA] | Grip, Johnson và cộng sự, Flight Dynamics of a Mars Helicopter, ERF 2017, mục 4.1 và 4.2 | Gốc: tr. 5, 6. Phần được dùng là lý thuyết flapping tổng quát | https://rotorcraft.arc.nasa.gov/Publications/files/ERF2017_final.pdf |
| [FG] | FlightGlobal, Winning number, 29/01/1997 | Văn bản. Nguồn bổ trợ, 407 đời đầu | https://flightglobal.com/winning-number/903.article |
| [SKY] | SKYbrary, B407 | Trích đoạn tìm kiếm. Bổ trợ | https://skybrary.aero/index.php/B407 |
| [SLIDE] | Jordan Sisco, Bell 407 Rotor and Transmission Systems, SlideShare | Văn bản. Không chính thức, không dùng để xác minh một mình | https://www.slideshare.net/slideshow/bell-407-rotor-and-transmission-systems/82015764 |

## Nguồn còn thiếu từ lần rà v1

- **BHT-407-MM**, trích đoạn trong hồ sơ NTSB: link cũ chuyển về trang tìm kiếm docket. Chỉ thấy đoạn trong kết quả tìm kiếm. Đây là tài liệu nên lấy đầu tiên, vì xử lý được các điểm 1, 5, 7, 9, 10 và 13.
- **Bell 407 Flight Manual** trên idoc.pub: không mở được.

- **Luận văn bay thử Bell 407**, University of Tennessee, trên core.ac.uk: cần xác minh người dùng, đã bỏ qua theo yêu cầu.
- **Hohenemser, Hingeless Rotorcraft Flight Dynamics**, AD-A007 953: trang lỗi khi tải.
