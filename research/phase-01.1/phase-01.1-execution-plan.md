# Phase 01.1 — execution plan

Ngày lập: 02/12/2026 ICT. Baseline `0f9a8009b77eb89d0700cd1b5ec7ee4df75610ad`. Giữ nguyên 82 files lịch sử (37 Phase00 + 45 Phase00.1, gồm manifests); đối chiếu bằng [baseline record](baseline-verification.json). Mục tiêu là knowledge có trace, không quota hoặc production framework.

## Trình tự và checkpoint

|Subphase|Việc làm / output|Prerequisite / exit|
|---|---|---|
|01.1.0|Preservation, F01–F10, privacy triage, budget, root docs, ≥3 access probes|Phạm vi observation thật được ghi; không cam kết full AV khi không có audio.|
|01.1.1|30 operational criteria, overlaps, mapping, 12 fictional fixtures; hai executions độc lập; adjudication và freeze|Coding chỉ bắt đầu sau calibration có evidence, hoặc ghi rõ calibration bị chặn và analysis là provisional.|
|01.1.2|Cohort đa dạng, admission records, dossiers và fingerprints theo scope thực|Target12–18/≥6series/4directions không phải tiêu chí được phép lấp bằng synopsis. Không full AV thì cohort sâu vẫn thiếu.|
|01.1.3|Cross-case mechanisms, counterexamples, knowledge/patterns/failures, bốn directions|Mỗi insight quay về observations; efficacy chưa đo giữ HYPOTHESIS.|
|01.1.4|Material Phase00.1 recheck; integrity/corpus/red team; sửa findings; recheck current-final; delivery mapping, manifest, verdict|Hashes và scope review khớp; không COMPLETE nếu mục tiêu AV hoặc independent execution thiếu.|

## Resource budget tự giới hạn cho lượt này

Đây là cap điều phối đề xuất áp dụng trong phạm vi research đã được giao, **không phải budget $165/37h đã duyệt, báo giá hoặc cam kết đủ nguồn lực**. Không chi tiền mới. Có thể bàn giao PARTIAL khi cap đạt; không tự mở rộng vòng nghiên cứu.

|Hạng mục|Cap / stop|Ghi actual|
|---|---|---|
|Research operations|Tối đa 60 URL search/open/click operations có kết quả từ lúc lập plan; không market restart|Ghi nguồn sử dụng, lỗi truy cập và lost-output probes riêng.|
|AV access|Ba tác phẩm khác direction + một fallback hợp pháp mỗi nguồn; không tải full work|Browser/text khác playback; screenshot khác continuous motion/audio.|
|Agent executions|Tối đa 7 fresh CLI invocations thành công; tối đa 2 lỗi môi trường; ≤15 phút/execution, không child delegation|Packet giới hạn theo task; process/turn status và usage thực, không suy USD.|
|Calibration|12 fixtures ×2 reviewers; một targeted recheck nếu definition đổi|Không chi paid reviewer. Không claim EXP007 đầy đủ.|
|Knowledge synthesis|Ưu tiên 8–12 entries tốt; thêm chỉ khi có evidence khác biệt|Creative evidence/main work ưu tiên; governance vừa đủ.|
|Independent acceptance|Một bounded material recheck, một creative/integrity review, một current-final recheck|Không coi reviewer là human acceptance.|

Context packet mục tiêu ≤50k ký tự cho calibration; ≤20k cho case review, ≤60k cho material/final recheck; chỉ mở inputs cần thiết. Token usage cap không thể cưỡng chế từ CLI: theo dõi sau từng run; nếu một run vượt100k input tokens thì dừng mở rộng agent work và bàn giao limitation. Không suy chi phí từ subscription hoặc token count. Phân bổ 70/20/10 là định hướng, không timesheet đo thực.

## Hội đồng trách nhiệm tối giản

|Nhóm logical responsibilities|Owner thực / phạm vi|
|---|---|
|Creative Research Director; methodology|Coordinator: sampling, framework, synthesis; không tự nhận independent acceptance.|
|Screenwriter, showrunner, character/world, visual comedy|Coordinator synthesis và creative reviewer bounded; không người giữ chức danh thực.|
|Development literature, early media, English, education, safety|Source-based constraints của coordinator; reviewer chỉ kiểm claim/evidence; không clinical/developmental certification.|
|Visual/performance/sound; Papercraft liaison|Coordinator mô tả evidence/capability, giữ UNKNOWN nơi không nghe/xem; không sửa upstream.|
|Independent corpus/integrity; creative red team|Fresh research_assistant / qa_engineer executions nếu runtime thực hiện được; receipts xác định phạm vi. Không tạo custom roles.|

Không có native subagent tool khả dụng trong inventory được kiểm; dùng `codex exec --ephemeral --sandbox read-only` với context mới, packet hẹp nếu hoạt động. Không tạo sidebar chats. Lưu raw runtime logs ngoài Git; commit report và receipt đã tối giản/kiểm riêng tư.
