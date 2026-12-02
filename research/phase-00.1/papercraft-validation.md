# Papercraft & architecture validation

Ngày kiểm tra: **02/12/2026 ICT**. Audit chỉ đọc hai repository; không sửa, commit, render mới, cài dependency hay tạo production workflow. Nguồn pinned/working-tree và hashes trong [snapshot](evidence/repository-snapshots.json); kiểm tra đóng gói cuối trong [preservation check](evidence/final-preservation-check.json).

## Snapshot và thay đổi ngoài phiên audit

|Repository|Snapshot Phase 00|Snapshot được kiểm tại 03:18:26 UTC (10:18:26 ICT)|Thay đổi committed từ baseline|
|---|---|---|---|
|Narrative Lab|`bc4943c2c70ec3ccf2a137afb2ed0cebed300de3`|`7d08f37ee6c4121f1d829f4236dcea9bf447b2dc`|103 paths thêm thuộc FLAGSHIP-011–014; core contract không thay đổi trong diff đã kiểm.|
|Papercraft Studio|`96fd716549a73a6997bf3a227e3d9be0c879cd59`|`97a85b3e0c28130b7054ed923765ed6cc5e88c26`|411 changed paths; thêm pilot/report hiện hành. Working tree có untracked FLAGSHIP-014 docs.|

Lần quan sát đầu Papercraft còn ở `138fc579afdad11eb807a032a4262d85a76fbc16`; sau đó HEAD tiến lên trong lúc audit, do công việc bên ngoài phiên này. Vì vậy không tuyên bố toàn repo bất biến. [Snapshot JSON](evidence/repository-snapshots.json) lưu 923 Narrative/868 Papercraft file hashes tại mốc đã nêu, không bao gồm mọi ignored media. Báo cáo tập trung reference và retail r5 có đủ trace; các artifact mới không tự làm kết luận child readiness tăng lên.

Kiểm tra cuối giữ nguyên hai HEAD nói trên, nhưng phát hiện thay đổi working-tree ngoài phiên audit trong source, ảnh mẫu và evidence của FLAGSHIP-014 (`nguoi-viet-phan-tiep-theo`). Không có thay đổi ở các file retail-r5/Phase01.8 đã ghim trong inventory; hash MP4 retail cũng khớp. Chi tiết path/hash và thời điểm nằm trong final preservation JSON. Các thay đổi FLAGSHIP-014 mới không được tuyên bố đã nghiệm thu hoặc đã kiểm lại toàn diện trong báo cáo này.

## Implementation, test và readiness

|Năng lực|Implemented/source|Đã kiểm trong Phase 00.1|Kết luận|
|---|---|---|---|
|Paper/card assets, rig, camera, IK, gaze và pose|[assets.js](/Users/trankhanh/MyFolder/Tools/papercraft-studio/films/validation-retail/pilot/assets.js:101), [scene.js](/Users/trankhanh/MyFolder/Tools/papercraft-studio/films/validation-retail/pilot/scene.js)|Đọc source; đã xem contact sheet tĩnh|VERIFIED tồn tại implementation; không chứng minh child acting.|
|World/action clock, contact, orientation, reverse seek, retiming|Các module/test của retail pilot|Chạy mới **13 Node tests, 13 PASS**, [output](evidence/papercraft-node-tests.json)|VERIFIED trong phạm vi assertions/fixture; không full collision/performance proof.|
|Encoded delivery adult|Retail r5 MP4 hiện có|ffprobe đọc **1.422 frames, 47,4s, 1920×1080, 30fps, H264, AAC48k stereo**, 17 subtitle packets, 63.947.355 bytes; [output](evidence/papercraft-ffprobe.json)|VERIFIED metadata/encoded structure; không nghe/xem liên tục.|
|Mouth/expression|Hai replacement mouth silhouettes, gaze, concern/smile controls|Đọc source; không kiểm full audiovisual|SUPPORTED khả năng biểu cảm hạn chế; phoneme lip-sync và nhiều giọng English UNKNOWN.|
|Folding/deformation và diễn material-based choice|Có folded geometry; không có evidence demo đúng hành động Fold & Found|Không render child probe|UNKNOWN; folded mesh tĩnh không chứng minh dynamic folding hoặc readability.|
|Production state, QA, review binding|Có contract và receipts lịch sử|Đọc reports/current-input references|SUPPORTED khả năng dùng lại ý tưởng; không certified runtime cho kids.|
|Throughput và unit economics kids|Chưa đo|Không đo mới labor|UNKNOWN; wall time từng job không phải giờ authoring.|
|Child-safety/English/age fit|Chưa có kids pilot được nghiệm thu|Không child/AV test|UNKNOWN; chưa production-ready cho mục tiêu trẻ em.|

Hash MP4 đã tính độc lập và khớp report: `c39683e870306bbaa6326838c7356b8b6ad3ab0c5d44d06ccd916e780a6d8070`. Không chỉnh media. Các kiểm 57 Python/4 voice-cache và các render/browser checks được [Phase01.8 README](/Users/trankhanh/MyFolder/Tools/papercraft-studio/docs/phase-01.8/README.md) báo cáo là **historical/source-reported**, không phải tất cả được chạy lại ở đây.

[Handoff r5](/Users/trankhanh/MyFolder/Tools/papercraft-studio/docs/phase-01.8/handoff.json) còn `DELIVERED_PENDING_FULL_AV_REVIEW_AND_HUMAN_ACCEPTANCE`, G2 HOLD/G3 NOT_PROMOTED/G4 PENDING. Đây là trạng thái upstream đọc được, không phải gate của Kids Lab. Không dùng art feedback của r4 làm acceptance r5. Bộ test số học pass không xác nhận narration, timing, appeal hoặc safety.

## Có đáp ứng pilot không?

**SUPPORTED:** đủ nền để đề xuất một feasibility experiment nhỏ có giám sát, ưu tiên ít cast, ít scene, hành động thấy rõ và narration/hybrid. **UNKNOWN:** đủ cho pilot trẻ em 3–5 phút với cơ chế giấy, diễn xuất, tiếng Anh nhiều giọng và cost cap. **REJECTED:** gọi hệ thống production-ready cho kids chỉ vì adult render tồn tại.

EXP006 nên kiểm sớm hành động vật liệu then chốt, intention qua pose/gaze, continuity, English/audio và actual labor. Nếu thiếu lip sync nhưng format vẫn rõ thì có thể chọn hybrid hợp lệ; không mặc định phải xây lip-sync engine. Nếu hành động trung tâm không diễn rõ trong cap, quay lại concept/engine trước khi yêu cầu sửa Papercraft. Phần này là brief, chưa thực hiện.

## Handoff contract và tái sử dụng Narrative

[Handoff v0.1 gốc](../phase-00/papercraft-handoff-contract.md) tách logical story khỏi renderer, giữ exact script/canon hash và quyền chỉnh sửa: **SUPPORTED về thiết kế**. Chưa có schema/consumer integration test: **UNKNOWN về tương thích thực tế**. Intake Papercraft hiện dựa Narrative adult, còn assumptions về adult/financial review. Không đổi tag thành kids rồi coi adapter đã xong.

Trước export tương lai cần đặc tả rõ: pilot-only hay full episode; target language/use case; artifact scope của approval; dependency hashes của review; logical asset/action requirements; safety/claim/rights refs; ai xử lý unsupported action; trạng thái source approval khác film acceptance. `pending approval permits pre-production` không đồng nghĩa quyền release hoặc quyền tạo child-facing pilot. Missing/hash mismatch/path traversal/duplicate IDs/stale review là những negative cases cho một validator tương lai, không có validator mới ở đây.

Tái dùng **provenance, revision/hash, một author, separate reviewer, budget/retry và freeze draft**. Không mang adult second-person career arcs, open-ending defaults, financial ledger hay full orchestration runtime sang kids. Nguồn: [reuse matrix](../phase-00/reuse-matrix.md) và core contracts hai repo tại hashes đã ghim.

## Kiến trúc cần nhỏ hơn, không cần engine mới

**SUPPORTED như khuyến nghị:** giữ ranh giới Kids Lab story/canon → versioned file package → Papercraft production. Chưa cần API, shared DB, daemon, common library hay bộ agents/skills đầy đủ. Năm execution profiles/bốn skill bundles là proposals; phối hợp thủ công một author và reviewer riêng đủ cho vòng học đầu. Không tạo 20 thư mục trống, validator framework hoặc automation trước khi một failure mode thật đòi hỏi.

Chi phí lớn nhất chưa biết nằm ở diễn xuất/iteration/review, không phải thiếu orchestrator. Chỉ promote thành component khi có ít nhất nhu cầu lặp lại được quan sát, contract cụ thể và checks phù hợp. Giữ toàn bộ kiến trúc hiện ở mức tài liệu; không triển khai Phase 01 trong audit.
