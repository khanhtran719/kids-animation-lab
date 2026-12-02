# Chuyển thể: yêu cầu của truyện và giới hạn đã kiểm

Ngày 02/12/2026. Nguồn tác phẩm: sáu [first drafts](../first-drafts/), locators Cxx/Pxx; đây là ORIGINAL_FICTIONAL_TEXT. Yêu cầu chuyển thể dưới đây là **SUPPORTED bằng văn bản**; giải pháp dựng là **HYPOTHESIS**, chưa chọn camera, diễn xuất hoặc sound design chính thức. Không đã xem/nghe/render các truyện.

[Snapshot source](../evidence/production-source-snapshot.json) ghim Papercraft HEAD `c82922d2422b0af91d1c1a58ff801089ddf59bd9` tại lần kiểm. Bốn file được đọc vẫn cùng hash với Round01; không suy toàn upstream không đổi. Không sửa/test/render/commit upstream.

## Năng lực nền có source

Prefix source: `films/validation-retail/pilot/` trong Papercraft Studio. **SOURCE-SUPPORTED** nghĩa là implementation hiện diện ở đúng file, không chứng minh scene mới chạy được.

|Locator|Quan sát / interpretation|Giới hạn|
|---|---|---|
|`assets.js:101–125`|Hai mouth silhouettes; gaze, head yaw/tilt, brow, arm targets: SOURCE-SUPPORTED cho pose controls.|Không có finger articulation trong ellipse-hand rig được đọc. Exact fingers LIKELY UNSUPPORTED ở rig này; không claim toàn engine. Animal/child rigs UNKNOWN.|
|`motion.mjs:21–29,43–64`|Clock mapping, authored object paths, ownership/contact targets: SOURCE-SUPPORTED cho phối hợp prop/pose được lập trước.|Không chứng minh physics, cloth, water hoặc dynamic deformation.|
|`scene.js:6–7,34–37`; `motion.mjs:12–18`|Camera/light và authored framing: SOURCE-SUPPORTED.|Clue visibility, gag timing, subtle emotion chưa được kiểm.|
|`sound.mjs:6–20`|Đặt cue theo clock, synth và xuất WAV: SOURCE-SUPPORTED.|Không đánh giá multi-voice English, lip sync, intelligibility hoặc hiệu quả nhạc/tiếng.|

## Sáu tác phẩm

|Truyện / locator|Nhân vật, môi trường, assets có thể dùng lại|Tương tác, acting, camera readability|Dialogue / sound / VFX / cơ chế thế giới|Đánh giá sơ bộ|
|---|---|---|---|---|
|C01 P01–P17|Clover và rùa; đường vườn, bộ picnic, khăn, giỏ, rau, ghế. Reuse cùng set/props giữa các vòng đi.|Bàn/rùa theo giỏ, xoay dưới chén; contact chân, giấu rồi lộ đầu; tai/mặt Clover tạo reaction. Framing phải cho khán giả thấy nguyên nhân mà Clover chưa thấy.|Không thoại; bước, chén và nhai là sound options, chưa cần chốt. Khăn che/reveal và rau đổi hình là demands mới.|POTENTIALLY FEASIBLE qua authored paths; **REQUIRES TECHNICAL PROBE** cho animal rig, balance/occlusion và gag. Không có proof một khăn trên rùa diễn được tự nhiên.|
|C02 P03–P18|Bess, Gil, Rufus; bếp/cửa/lối đi; nhiều lớp gói, chuông, xe kéo, chậu, buns. Reuse package states có thể, không mặc định tiết kiệm.|Gói tăng kích thước, chen cửa, bốc lên xe, Bess xuất hiện; body contact và khuôn mặt khi che khuất. Framing cần hiểu vị trí người/đạo cụ và giữ gag surprise.|Lời thoại tạo contrast logic Bess/Gil; DING đúng lúc là causal cue. Cloth/cushion occlusion, unwrap nhiều lớp; không cần simulation nếu states đủ rõ.|**REQUIRES TECHNICAL PROBE**; cloth/hidden-character staging và multi-voice chưa được chứng minh. Safety review riêng cho việc che người trong gói; không dùng câu “need to breathe” làm clearance.|
|C03 P01–P14|Orla, Dad; nhà, stream, hill/whistling rock, leaf road, basket/flask. Reuse leaf/home states nhưng geometry thay mạnh.|Leaf mở/cuộn, nhân vật bước bên trong, crossing stream và giữ contact. Cần thấy đường cuộn về stem chứ không teleports hoặc nghiền nhân vật.|Sparse dialogue; wind/leaf/water cues có thể giúp nhưng chưa chọn audio. Dynamic curling là narrative engine, không chỉ paper look.|**REQUIRES TECHNICAL PROBE**; leaf deformation/contact UNKNOWN. LIKELY UNSUPPORTED bởi *unmodified retail scene*, không kết luận Papercraft platform bất khả thi.|
|C04 P01–P15|Ada, Grandad; một bàn, castle, marbles, umbrella, pencil, cardboard slide, cup. Nhiều prop nhưng cùng set.|Pencil/marble roll, occlusion sau tower, umbrella catch; eye-line và reveal giữ clue fairness. Tiny object manipulation và glue/slide states.|Lời đùa bổ sung identity; tick là clue, cần nhìn/âm thanh không mâu thuẫn. Authored paths là phương án, không cần giả physics simulation đã có.|**POTENTIALLY FEASIBLE** như bounded clue-path probe; **REQUIRES TECHNICAL PROBE** cho visibility/contact và timing. Không đồng nghĩa đây là truyện tốt nhất hoặc đã production-ready.|
|C05 P01–P14|Etta và whale; phòng, sock, ribbon, scarf, book/painted ocean, cushion. Reuse room, nhiều representation của whale/water.|Whale đi trên wool, dừng ở red/white, nối scarf vào wave; scale/2D→3D/texture transitions. Framing phải truyền continuity cùng một whale.|Ít thoại nhưng whale có dry voice. Splash, dark spots, ship/waves/water dọc scarf; sound là option. Colour accessibility và reading of blue rule chưa kiểm.|**REQUIRES TECHNICAL PROBE**; material/surface transfer UNKNOWN, fluid/morph không được bốn source modules chứng minh. Bỏ transformation sẽ đổi creative promise.|
|C06 P01–P20|Em, Kit, Mum; snowy garden→kitchen/freezer→garden; hai dragons, hộp, bowl, tray/towel, cave/bridge. Snow dragon có nhiều trạng thái tan.|Giữ/đóng hộp, do dự, đưa dragon chơi, catch và chia lượt; pose/gaze phải cho thấy attachment. Camera đọc được horn/mouth/tail giảm, không lẫn với lỗi continuity.|Dialogue ngắn; silence và pauses là nhu cầu diễn xuất chưa có timing proof. Melting có thể authored replacement states, không cần giả water sim.|**REQUIRES TECHNICAL PROBE** cho emotion qua action và melt-state continuity. Exact hand grips LIKELY UNSUPPORTED trong ellipse-hand rig; representation khác chỉ là đề xuất.|

Không chấm điểm P từ bảng này: cả sáu vẫn UNKNOWN về actual production feasibility, labor, retries, cost và child comprehension. Ít assets không có nghĩa ít công. Text safety không thay render safety; commercial rights chưa clearance.

## Tối đa ba probe đề xuất cho Phase 01.3

1. **Clue và reveal (C04 P07–P10):** một đường pencil/marble→occlusion→umbrella, có before/after state rõ. Adult reader độc lập chỉ ra clue và nguyên nhân từ bản trình diễn; giữ riêng visibility và suy luận. Đo công thực, số sửa, thiếu capability. Stop nếu không giữ được clue fairness trong scope/cap được người dùng duyệt.
2. **Hài không thoại (C01 P04–P12):** giỏ dẫn chuyển động, một vòng chuyển vị trí rồi lộ rùa. Kiểm tracking, contact, reveal và khả năng hiểu cause; không gọi adult interpretation là trẻ cười. Nếu cần đổi toàn gag để medium diễn được, báo trade-off, không âm thầm sửa premise.
3. **Emotion và object state (C06 P12–P20):** do dự→chơi→vật biến đổi→nhận lượt chơi mới. Kiểm đọc được lựa chọn và continuity, không chấm cảm xúc chỉ bằng số keyframes. Không cần dựng trọn phim.

Đây là proposals, **NOT_RUN**, không quyền tự bắt đầu Phase01.3. Leaf road và blue-surface transitions có giá trị sáng tạo nhưng demands mới cao; có thể thay một probe sau quyết định của người dùng, không mở thêm probes ngoài cap.
