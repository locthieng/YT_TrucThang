# Visual reference: How a Helicopter Works (Bell 407)

Ảnh chụp từ video của Animagraffs (Jacob O'Neal, dựng bằng Blender). Dùng để so sánh chất lượng và cách trình bày hình, không dùng lại ảnh, model hay thương hiệu trong sản phẩm.

## Cách dùng cho agent

1. Đọc `manifest.json`, lọc `keyframes` theo `tags` hoặc `section`.
2. Mở ảnh trong `keyframes/` (1280x720) gần nhất với cảnh cần so sánh.
3. Cần xem nhịp trước và sau: mở `sheets/`. Mỗi sheet 12 ô, cách nhau 10 giây, đọc trái sang phải, trên xuống dưới. `sheet_cell` là [hàng, cột].
4. Cần frame khác: giải nén `all_frames.zip` (333 ảnh, tên theo thời gian).
5. Chấm từng mục ở phần Tiêu chí, ghi tên ảnh tham chiếu và điểm khác cụ thể.

## Tiêu chí so sánh

| Mục | Video gốc làm thế nào | Ảnh nên mở |
|---|---|---|
| Tập trung | Phần đang giải thích đặc, phần còn lại mờ thành glass hoặc nét viền | 16, 36, 41 |
| Nền | Xám trơn, chuyển sáng nhẹ ở chân trời; núi tuyết chủ yếu cho cảnh bay | 07, 08 |
| Vật liệu | Kim loại có phản xạ ấm và lạnh, cạnh bo rõ | 14, 27, 30 |
| Màu theo vai trò | Xem bảng màu; một màu giữ một ý nghĩa trong cùng cảnh | 21, 33, 43 |
| Label | Chữ trắng sans-serif đậm, đường chỉ đỏ mảnh, thường 1-3 label | 12, 22, 45 |
| Mũi tên | Khối phẳng lớn, đọc được ngay chiều lực hoặc chiều quay | 21, 32, 33 |
| Chi tiết cơ khí | Có bu lông, bearing, răng bánh răng, khớp nối | 24, 30, 40 |
| Bố cục | Vật chính tách khỏi nền, nhiều khoảng trống quanh vật | 37, 38, 47 |
| Tỉ lệ người | Bóng đen viền trắng, hoặc chỉ còn nét viền khi cần nhìn xuyên | 11, 46 |

## Bảng màu đo từ frame

Giá trị gần đúng: đã qua ánh sáng, độ trong và nén video.

| Vai trò | Hex | Đo tại |
|---|---|---|
| Nền xám phòng studio | `#52575a` | 29:40 |
| Khung, thanh điều khiển (vàng chanh) | `#aeb968` | 40:00 |
| Mũi tên khí, gió | `#94c5f0` | 45:50 |
| Vòng ngoài sprag | `#49b6b0` | 13:20 |
| Mũi tên vòng ngoài sprag | `#70ffff` | 13:20 |
| Mũi tên vòng trong sprag | `#f27107` | 13:20 |
| Mũi tên lực | `#d51630` | 47:00 |
| Mũi tên lift cân bằng | `#74fe50` | 27:00 |
| Cung phase lag | `#413eae` | 28:10 |
| Vỏ sơn đỏ | `#d2294f` | 2:20 |

## Giới hạn

- Ảnh tĩnh không cho biết easing, tốc độ camera hay nhịp fade. Đừng chấm chuyển động từ bộ này.
- Chữ nhỏ và nét mảnh có thể mềm do nén; đừng coi đó là chủ ý thiết kế.
- Label có thể đang fade ở một số frame.

## Keyframes

| # | Thời gian | Section | Nội dung | File |
|---|---|---|---|---|
| 01 | 0:00 | intro | Nhìn chính diện, nền núi tuyết, title trắng | [t00m00s.jpg](keyframes/01_t00m00s_title_front.jpg) |
| 02 | 0:10 | intro | Máy bay đang bay, vỏ trong suốt lộ khung vàng chanh | [t00m10s.jpg](keyframes/02_t00m10s_xray_flight.jpg) |
| 03 | 0:50 | intro | Toàn máy bay X-ray nhìn từ trên, blade sọc đỏ trắng | [t00m50s.jpg](keyframes/03_t00m50s_xray_top_34.jpg) |
| 04 | 1:20 | intro | Động cơ vật liệu đặc trong khoang X-ray, label turboshaft engine | [t01m20s.jpg](keyframes/04_t01m20s_engine_solid.jpg) |
| 05 | 1:30 | intro | Động cơ X-ray, khí xanh và lửa đỏ cam | [t01m30s.jpg](keyframes/05_t01m30s_engine_xray_fire.jpg) |
| 06 | 2:10 | exterior | Vỏ sơn đỏ đặc, label có hai đường chỉ đỏ | [t02m10s.jpg](keyframes/06_t02m10s_exterior_side.jpg) |
| 07 | 2:20 | exterior | Ngoại thất 3/4 trên nền xám có bóng đổ | [t02m20s.jpg](keyframes/07_t02m20s_exterior_34.jpg) |
| 08 | 3:00 | exterior | Bay ngang nền núi, motion blur rotor | [t03m00s.jpg](keyframes/08_t03m00s_flight_mountain.jpg) |
| 09 | 3:30 | airframe | Khung cabin vàng chanh, vỏ kim loại | [t03m30s.jpg](keyframes/09_t03m30s_cabin_frame.jpg) |
| 10 | 3:50 | airframe | Khung vòng trong tail boom, vỏ glass | [t03m50s.jpg](keyframes/10_t03m50s_tailboom_frame.jpg) |
| 11 | 4:50 | engine | Người bóng đen viền trắng đứng cạnh động cơ để so kích thước | [t04m50s.jpg](keyframes/11_t04m50s_human_scale.jpg) |
| 12 | 5:20 | engine | Mặt cắt buồng đốt, lửa vàng đỏ, label combustion chamber | [t05m20s.jpg](keyframes/12_t05m20s_combustion.jpg) |
| 13 | 5:40 | engine | Khí nén dạng khói xanh và mũi tên xanh | [t05m40s.jpg](keyframes/13_t05m40s_air_arrows.jpg) |
| 14 | 7:10 | engine | Các tầng turbine tách riêng, lửa phía sau | [t07m10s.jpg](keyframes/14_t07m10s_turbine_stages.jpg) |
| 15 | 7:20 | engine | Cận cảnh stator, label | [t07m20s.jpg](keyframes/15_t07m20s_stator_closeup.jpg) |
| 16 | 8:10 | engine | Power turbine và bánh răng đặc, phần còn lại mờ | [t08m10s.jpg](keyframes/16_t08m10s_power_turbine.jpg) |
| 17 | 8:50 | engine | Compressor vỏ glass với khí xanh | [t08m50s.jpg](keyframes/17_t08m50s_compressor_air.jpg) |
| 18 | 10:00 | gear_freewheel | Bộ bánh răng giảm tốc màu nâu thép | [t10m00s.jpg](keyframes/18_t10m00s_reduction_gears.jpg) |
| 19 | 10:30 | gear_freewheel | Cả hệ truyền động nối main rotor và tail rotor, thân mờ | [t10m30s.jpg](keyframes/19_t10m30s_drivetrain.jpg) |
| 20 | 11:20 | gear_freewheel | Đường bay autorotation nét đứt chuyển màu xanh lá, đỏ, cam | [t11m20s.jpg](keyframes/20_t11m20s_autorotation_path.jpg) |
| 21 | 12:40 | gear_freewheel | Sprag clutch nhìn thẳng, vòng ngoài cyan, vòng trong cam | [t12m40s.jpg](keyframes/21_t12m40s_sprag_front.jpg) |
| 22 | 13:00 | gear_freewheel | Cận cảnh sprag, label ramped surface | [t13m00s.jpg](keyframes/22_t13m00s_sprag_closeup.jpg) |
| 23 | 14:00 | transmission | Đĩa phanh rotor với kẹp đỏ | [t14m00s.jpg](keyframes/23_t14m00s_rotor_brake.jpg) |
| 24 | 14:50 | transmission | Bevel gear trong vỏ transmission X-ray, vạch đỏ đánh dấu chuyển động | [t14m50s.jpg](keyframes/24_t14m50s_bevel_gear.jpg) |
| 25 | 15:00 | transmission | Planetary gearset, label | [t15m00s.jpg](keyframes/25_t15m00s_planetary.jpg) |
| 26 | 16:10 | transmission | Mast và số liệu 6,300+ rpm > 400 rpm | [t16m10s.jpg](keyframes/26_t16m10s_mast_rpm.jpg) |
| 27 | 17:40 | tail_drive | Flexible connector, kim loại bóng | [t17m40s.jpg](keyframes/27_t17m40s_flex_connector.jpg) |
| 28 | 19:30 | tail_drive | Gearbox đuôi X-ray, bevel gear | [t19m30s.jpg](keyframes/28_t19m30s_tail_gearbox.jpg) |
| 29 | 20:20 | fuel | Bình nhiên liệu vàng trong thân mờ | [t20m20s.jpg](keyframes/29_t20m20s_fuel_tanks.jpg) |
| 30 | 20:50 | rotor_aero | Rotor head đầy đủ nhìn từ trên | [t20m50s.jpg](keyframes/30_t20m50s_rotor_head.jpg) |
| 31 | 24:10 | rotor_aero | Blade flapping với mũi tên đỏ và vòng ngắm | [t24m10s.jpg](keyframes/31_t24m10s_flapping.jpg) |
| 32 | 25:20 | rotor_aero | Đĩa rotor nghiêng với mũi tên lực lớn | [t25m20s.jpg](keyframes/32_t25m20s_thrust_vector.jpg) |
| 33 | 26:00 | rotor_aero | Trường mũi tên gió xanh, mũi tên quay hồng tím | [t26m00s.jpg](keyframes/33_t26m00s_dissymmetry.jpg) |
| 34 | 27:10 | rotor_aero | Lift cân bằng, mũi tên xanh lá | [t27m10s.jpg](keyframes/34_t27m10s_lift_balanced.jpg) |
| 35 | 27:50 | rotor_aero | Cung quạt xanh đậm, hai label max pitch và max flapping | [t27m50s.jpg](keyframes/35_t27m50s_phase_lag.jpg) |
| 36 | 29:10 | rotor_hub | Upper plate và lower plate đặc, phần còn lại mờ | [t29m10s.jpg](keyframes/36_t29m10s_hub_plates.jpg) |
| 37 | 30:30 | rotor_hub | Pitch horn tách riêng, label | [t30m30s.jpg](keyframes/37_t30m30s_pitch_horn.jpg) |
| 38 | 31:10 | rotor_hub | Yoke chữ thập vàng nâu với một blade grip | [t31m10s.jpg](keyframes/38_t31m10s_yoke.jpg) |
| 39 | 32:00 | rotor_hub | Mặt cắt blade, lõi tổ ong và spar rỗng | [t32m00s.jpg](keyframes/39_t32m00s_blade_section.jpg) |
| 40 | 33:10 | swashplate | Swashplate, pitch link, hub | [t33m10s.jpg](keyframes/40_t33m10s_swashplate_full.jpg) |
| 41 | 33:30 | swashplate | Swashplate assembly, pitch link mờ | [t33m30s.jpg](keyframes/41_t33m30s_swashplate_label.jpg) |
| 42 | 34:20 | swashplate | Bearing và khớp cầu bên trong swashplate | [t34m20s.jpg](keyframes/42_t34m20s_swashplate_xray.jpg) |
| 43 | 36:50 | flight_controls | Thanh điều khiển vàng nối vào swashplate, label | [t36m50s.jpg](keyframes/43_t36m50s_control_tubes.jpg) |
| 44 | 38:00 | flight_controls | Ba servo thuỷ lực, label | [t38m00s.jpg](keyframes/44_t38m00s_servos.jpg) |
| 45 | 39:50 | flight_controls | Mixer lever với ba label cùng lúc | [t39m50s.jpg](keyframes/45_t39m50s_mixer_labels.jpg) |
| 46 | 40:30 | flight_controls | Phi công dạng nét trắng, cần lái đặc | [t40m30s.jpg](keyframes/46_t40m30s_pilot_outline.jpg) |
| 47 | 43:00 | tail_rotor | Cụm pedal và thanh đẩy | [t43m00s.jpg](keyframes/47_t43m00s_pedals.jpg) |
| 48 | 44:40 | tail_rotor | Pitch control tube trong trục tail rotor | [t44m40s.jpg](keyframes/48_t44m40s_tail_pitch_tube.jpg) |
| 49 | 45:50 | tail_rotor | Tail rotor trong trường gió xanh | [t45m50s.jpg](keyframes/49_t45m50s_tail_airflow.jpg) |
| 50 | 48:50 | cockpit | Bảng điều khiển, cảnh núi ngoài kính | [t48m50s.jpg](keyframes/50_t48m50s_cockpit.jpg) |
| 51 | 49:40 | cockpit | Cận cảnh màn hình bay | [t49m40s.jpg](keyframes/51_t49m40s_pfd_closeup.jpg) |
| 52 | 53:10 | cockpit | Cockpit đối xứng nhìn thẳng | [t53m10s.jpg](keyframes/52_t53m10s_cockpit_front.jpg) |
| 53 | 55:00 | recap | Toàn máy bay X-ray, đủ mọi hệ thống | [t55m00s.jpg](keyframes/53_t55m00s_recap_xray.jpg) |
