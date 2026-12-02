# Khả năng chuyển thể — demands và evidence kỹ thuật

Ngày 02/12/2026; coordinator đọc source, không render/test/play media. Source IDs dưới đây được ghim trong [snapshot](production-source-snapshot.json). Papercraft HEAD tại lần đọc source đầu `4cd115796cfbb075d86cad35ed426eb1dcb27190`, khác historical `97a85b3…`; working tree có thay đổi voice ngoài phạm vi. Bốn retail modules đã đọc khớp HEAD và byte-identical với historical commit. Không tự chuyển kết luận từ các file voice mới hoặc từ historical adult render sang kids readiness. Không sửa upstream.

## Nền tảng được kiểm

Tất cả source locators tương đối với Papercraft Studio, prefix `films/validation-retail/pilot/`. **VERIFIED** chỉ là điều code thể hiện, **SUPPORTED (source inference)** là inference về khả năng tái dùng; không có scene capability nào được kiểm bằng render mới trong review này.

|Nguồn / locator|Điều trực tiếp thấy|Mức và giới hạn|
|---|---|---|
|PS1 `assets.js:101–125`|Hai mouth silhouettes, gaze/brow controls, head yaw/tilt, arm targets.|VERIFIED source presence; SUPPORTED (source inference) limited expression. Chưa phoneme/lip-sync hoặc English character performance.|
|PS2 `assets.js:104–119`|Hand là ellipse card, arm target solver hai đoạn.|VERIFIED implementation này không có finger articulation trong inspected rig. Hai fingertips giữ mũ/vỗ tay **LIKELY UNSUPPORTED BY THIS UNMODIFIED RIG**, không kết luận cả engine không thể làm.|
|PS3 `assets.js:63,84`|Folded side strips tạo hình torso/head.|Static folded geometry không evidence dynamic hat deformation; **REQUIRES TECHNICAL PROBE**.|
|PS4 `motion.mjs:21–29,43–64`|Frame mapping, object owner/transfer paths, hand targets bám prop.|SUPPORTED (source inference) authored transfer và synchronization mechanism; không collision/cloth/pen drawing proof.|
|PS5 `scene.js:6–7,36–37`; `motion.mjs:12–18`|Lights, camera configuration và authored camera path.|SUPPORTED (source inference) camera/light controls; chưa chứng minh tối–sáng của hộp nhỏ trong current lighting.|
|PS6 `sound.mjs:6–13,20–24`|Sound placement theo frame mapping, synth SFX/score và WAV writing.|SUPPORTED (source inference) audio plumbing. Không đo độ rõ clap, joke timing, multi-voice English hoặc mix.|

Historical [transfer note](../../../synthesis/production-transfer-note.md) là evidence kế thừa, không lần chạy mới. Không có verified current production capability cho tám scenes; actual labor/throughput/billing UNKNOWN. Ít assets chỉ giới hạn inventory, không bảo đảm ít công diễn.

## Demands từng câu chuyện

Mỗi row áp dụng hai bản được nêu, khác biệt phiên bản ghi rõ. Cast đều hai nhân vật, không mặc định cùng rig hoặc cùng design. Đây là phân tích text ORIGINAL_FICTIONAL_TEXT, locators từ [baseline](baseline-stories.md), class SUPPORTED về demand; predicted ease là HYPOTHESIS.

|Story / versions|Rig, acting, contact và spatial continuity|Props/environment/camera|Words, sound, timing và reuse|Probe cần trước quyết định sản xuất|
|---|---|---|---|---|
|Hat S01/S06|Head tilt/turn, gaze, mắt bị vành che, hat-on-head contact; S01 dịch cả mũ P06, S06 đổi cong vành P03/P06, giữ bằng hai fingertips, pose tay duy trì khi vẽ.|Một phòng, mũ, bút, giấy; giữ landmark corner. Camera phải phân biệt mắt bị che thực với chỉ mất do góc máy; portrait phải chứa cùng hand/hat pose. S01 dịch mũ nhẹ hơn deformation S06 nhưng vẫn cần rig.|S01 có body/camera joke P03/P05; S06 P09 cần phân biệt tay thật/tay trên tranh. Words có ý ẩn ở S06/P07, không phải motion đã rõ. Reuse hat/room có thể, mỗi pose/portrait state cần riêng. Chưa measured timing.|PS1/2 cho head/arm; finger/hat surface cần probe. Đề xuất sau này kiểm một mũ che mắt→tư thế nhìn rõ→portrait tương ứng, không dựng cả phim ngay.|
|After You S02/S05|Hai nhân vật mirror bước tránh, crouch cùng lỗ, mở/giữ/chuyển nắp rồi xách hộp; owner/contact rõ, tránh giao tay xuyên nắp.|Hộp có một lỗ nhìn, nắp, cảnh nhím/mũ, bàn thấp, doorway/sunlight. Phải định hình nguồn sáng khi đóng/mở, hướng mắt, lý do xem qua lỗ thay nhìn từ trên. POV reveal và two-shot movement khác chức năng; chưa cần camera itinerary.|Language giúp xác nhận đổi lượt; S02 callback nguyên văn mạnh hơn S05. SFX bước/nắp là option, không cần music để giải thích physics. Reuse cảnh trong hộp nhưng chuyển nguồn sáng/visibility phải kiểm. Không tính là một prop nên rẻ.|PS4/5 hỗ trợ cơ chế chung; box geometry/light behavior mới UNKNOWN. Probe theo sau chỉ khi được duyệt: visual sketch/light states và blocking, không phát minh rule như đã có trong baseline.|
|Cloud S04/S07|Hai người vẽ/thu bút, chỉ vào marks, nâng/quay trang, phối hợp giữ corners; gaze nhỏ mang emotion. Pencil tip/mark contact và orientation trước/sau phải giữ.|Một mặt giấy đã vẽ và mặt sạch, bút/hộp/shelf. Mark progression: S04 P07 bỏ bút rồi P08 thêm cánh cần retrieval; S07 giữ sky và back clear. Camera/readability phải cho thấy tiny dot/cloud là cùng vị trí.|Dialogue mang lý do muốn kéo dài; mặt buồn tự nó không xác nhận motive. Không cần forced score hoặc narrator giải thích thêm. Two-sided paper có reuse shape, texture states/contact vẫn mới. Time beats UNKNOWN.|PS4 là transfer analogue, không handwriting/surface deformation implementation. Probe sau: hai mặt giấy và mark increments đọc được, tránh false frame continuity.|
|Cheer S03/S08|Side steps, hand turn chưa specific, bow, interruption, chair stand/sit, two-fingertip clap rồi open hands. Phải thấy ai dừng và vì sao; clear floor có trong P01.|Một phòng và chairs; dance path, hand silhouettes và gaze. Wide đủ chân/bow, hand detail cho small clap nhưng không mất orientation. Không mặc định joint range phù hợp.|Clap onset trước bow là causal timing; tiny clap cần đồng bộ âm/hình, loudness được thỏa thuận. Dialogue xác nhận invitation/wait; S03 ngắn hơn nhưng không tự tốt hơn. Reuse room/rig không chứng minh fingertip joke đọc được.|PS2 ellipse hand chưa diễn được exact two fingers nếu không đổi representation. Chỉ đề xuất probe gesture/clap readable sau này; không tự sửa rig hoặc thay joke âm thầm.|

## Chọn mức rủi ro chứ chưa chọn production winner

Không có cơ sở cấp điểm Production Feasibility 3/5 cho cả batch. S01 là candidate **giới hạn demand** đáng xem trước nếu giữ rigid hat và pose reveal; đây không phải tuyên bố sản xuất dễ nhất. S06 giàu identity/ending nhưng hand/hat deformation làm demand cao hơn ở điểm quyết định. Box có gag movement rõ mà light/view geometry chưa chốt. Cloud nhìn “tĩnh” nhưng drawing continuity và subtle acting không miễn phí. Cheer ít đạo cụ nhưng phụ thuộc choreography, fingers và audio sync.

Bằng chứng hiện tại **không xác lập production readiness** cho các decisive actions; đây không phải finding toàn engine bị HOLD hoặc cấm những truyện này. Có thể tiếp tục research text/brief trong scope được người dùng duyệt. Handoff tương lai chỉ cần pose/prop state rõ, desired meaning, exact source version và unsupported demand — không cần dựng thêm architecture, agents hoặc production runtime để giải thích gap.

## Kiểm snapshot cuối lần làm việc

Ngày 02/12/2026, [closure source check](production-source-closure.json) thấy upstream đã chuyển HEAD sang `419ed814e7d0d328d86e79947b81e48374ee8ef7` và working tree voice/docs tiếp tục thay đổi ngoài công việc này. Bốn modules đã inspect vẫn cùng SHA256 với snapshot đầu và current HEAD lúc kiểm. Kết luận PS1–PS6 giữ scope đúng bốn file ấy; không nói toàn upstream giữ nguyên hoặc voice work mới đã đáp ứng children performance. Không sửa snapshot cũ để che thay đổi.
