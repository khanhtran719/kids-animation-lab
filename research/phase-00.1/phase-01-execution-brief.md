# Phase 01 execution brief — Creative R&D, chưa triển khai

Prepared **02/12/2026 ICT**. Trạng thái **PROPOSED / chờ người dùng nghiệm thu Phase00.1 và chọn scope**. Đây không phải lệnh chạy, ngân sách đã duyệt hoặc approval cho pilot/publication. Không tạo agent, skill, repository, workflow, Papercraft modification hoặc pilot script trong Phase00.1.

## Quyết định Phase 01 cần cung cấp

Chọn **tiếp tục một concept, đổi hướng hoặc dừng**, dựa trên khác biệt kể chuyện, khả năng thể hiện hành động, độ rõ cho audience giả định và chi phí đo thực. Không dùng mục tiêu subscriber, retention hoặc revenue chưa có dữ liệu làm tiêu chí thành công R&D. Căn cứ: [concept reassessment](concept-reassessment.md), [Papercraft](papercraft-validation.md), [red team](independent-red-team-report.md).

Giả định đề nghị cho vòng đầu: tuổi **5–7** trong band5–8; entertainment-first; English đơn giản, tự nhiên; caregiver chọn nội dung; trẻ đủ khả năng theo hội thoại đơn giản. Không đưa efficacy EFL vào promise. **3–5 phút** là phạm vi narrative/animatic để thử; **60–90 giây** là test production; **4–6 phút** chỉ xem xét sau. Không tự đặt WPM hoặc learning objective bắt buộc. Các giả định này là **HYPOTHESIS**, không được công nhận là preferences người dùng đã chốt.

## Preflight trước experiments

1. Người dùng chọn scope/cap và audience use case; giữ hai working candidates S01/S02, chưa title/design clearance. Xác định một author và reviewer khác tác giả, cùng người review age/English/safety phù hợp. Tên role là trách nhiệm, không cần tạo production agents/config.
2. Khóa phiên bản [bộ18 đã nhận từ người dùng](animation-corpus-analysis.md) và calibrate cách coding; không còn chờ tìm danh sách định nghĩa. Phần mở rộng19–30 trong ảnh chỉ là đề xuất, chưa áp dụng. Đóng scope full-AV đối thủ sát nhất trước dùng patterns để chốt series; mapping synopsis từng phần không thay việc tiếp cận tác phẩm thật.
3. Calibration từ EXP007 trở thành prerequisite sử dụng review như gate: đánh giá blind vài fixture rõ sai và ca ranh giới, ghi disagreements; serious safety/rights issue luôn HOLD. Hai reviewer đồng ý không chứng minh child safety. Nếu không có reviewer phù hợp, giữ PENDING, không fake receipt.
4. Freeze brief, rubric, input hashes, labels/order, control quality, output budget, cap và stopping condition. Dùng đối chứng tốt nhất có thể làm trong cùng effort, không cố tình viết control dở để variant thắng. Không claim “blind” với format mà reviewer vẫn nhìn ra; chỉ che tác giả/tên variant khi làm được.

## Sáu experiments: thứ tự mới và quyết định

Tất cả **NOT RUN**. Giữ ID để đối chiếu [plan gốc](../phase-00/research-experiment-plan.md). Sáu experiments không nhất thiết hoàn tất nếu một early kill criterion đã bác bỏ hướng; báo NOT_RUN cùng lý do, không tự coi pass.

|Thứ tự / ID|Thiết kế đề nghị và output cụ thể|Quan sát làm đổi quyết định / stop|Cap gốc đề nghị cash / active hours|
|---|---|---|---|
|1 — EXP005A/B|Dùng 10 loglines hiện có mỗi ứng viên để rà engine/diversity; tách phép đo detector với phép sinh. Detector: khóa bộ duplicate/near-duplicate/distinct pairs và labels độc lập. Generation: hai briefs, cùng effort, so sánh diversity có evidence.|Báo TP/FP/FN/TN và mẫu số; cần phát hiện toàn bộ seeded obvious duplicates, không flag mọi cặp khác. Nếu chỉ đổi prop nhưng choice/payoff lặp, sửa/loại engine trước xây world. Đây không phải YPP predictor.|$15 /4h, gồm cả hai phần|
|2 — EXP006A|Probe ngắn khoảng10–15s về **hành động vật liệu trung tâm**, intention/pose, contact và một camera transition; dùng asset proxy tối thiểu nếu scope sau này cho phép. Chưa cần series bible hoặc kịch bản pilot.|Reviewer phải mô tả được action–consequence và ai làm gì; ghi actual labor/retry/unsupported capability. Không diễn rõ hoặc vượt phần cap → đổi engine/chọn comparator/dừng, không tự xây renderer mới.|Trong tổng006 $70/12h; đề nghị dành tối đa4h đầu, không cộng ngân sách mới|
|3 — EXP004|Hai matched briefs; motive/character-led so với một lesson-led control được biên tập tốt. Hai short treatments/frozen drafts trong scope R&D đã duyệt, chưa public pilot scripts.|Adult reviewers nêu goal, choice, consequence và voice evidence. Không có lợi thế nhất quán hoặc chỉ đổi lời kể → inconclusive; không suy retention. Chọn một engine để học tiếp.|$15 /4h|
|4 — EXP002|Cùng tình tiết và thông tin, so current best dialogue với age-profile-specific revision. Table read bởi người có năng lực English; giữ author effort và order cân bằng.|Meaning, speakability, concrete vocabulary và speakers rõ; không được mất thông tin hoặc sai tuổi. Kết quả adult editorial proxy, child comprehension vẫn UNKNOWN.|$15 /4h|
|5 — EXP001|Narrator-led tốt nhất so visual-first hybrid; hai matched briefs, dùng biểu diễn/treatment nhất quán để reviewer đọc được cả hai.|Retell tách goal/choice/consequence; evidence scene locator; narrative score không giảm >1/5 theo rule đề xuất, exposition giảm mà không mất nghĩa. Chọn tradeoff hoặc inconclusive, không mặc định hybrid thắng.|$15 /4h|
|6 — EXP003|Một discovery thật sự cần cho choice so explicit explanation control cùng nội dung đúng. Nếu premise không cần factual claim, không ép giáo dục; ghi defer/inapplicable có lý do.|Factual check + causal cohesion; sai fact hoặc weaker causal path → fail. Không đo learning của trẻ qua review script.|$20 /5h|
|7 — EXP006B (hoàn tất cùng ID006)|Sau lựa chọn editorial tạm, cùng scene60–90s so narration/dialogue/nonverbal/hybrid theo scope thực tế; asset/audio đều có quyền dùng. Full AV với reviewer; đo thời gian active/render, revision, contact, English clarity.|Báo từng variant và chi phí, không extrapolate tuyến tính ra series. Nếu bốn variant vượt cap thì giảm scope trước chạy hoặc ghi incomplete; không giấu missing variant. Unsupported acting hoặc safety issue → HOLD. Pilot dài chưa được tự mở.|Phần còn lại của $70/12h; đề nghị8h, trừ chi phí006A đã dùng|

EXP006A là technical probe sớm, không là production rollout. Nếu cần sửa Papercraft để chạy, phải quay lại xác định phạm vi thay đổi được cho phép sau nghiệm thu; brief này không tự cấp quyền sửa upstream. Không tạo nhiều thế giới/cast chỉ để so concept.

## Budget map và cách ghi evidence

|Phạm vi|Cash cap đề nghị|Active-hour cap đề nghị|Bao gồm / loại trừ|
|---|---:|---:|---|
|EXP001–005|$80|21h|Giữ cap gốc, chưa spending authorization.|
|EXP006A+B|$70|12h|Một cap chung, không đếm probe và format test thành hai budgets.|
|Calibration EXP007|$15|4h|Preflight; sample/availability reviewer còn cần chốt.|
|Tổng experiments + calibration|**$165**|**37h**|Tổng số học VERIFIED; khả thi trong cap HYPOTHESIS.|
|Market/corpus closure, rights research và reviewer ngoài scope trên|**Chưa xác định**|**Chưa xác định**|Cần scope/availability thực, không giấu trong $165/37h.|
|Pilot production dài|Không thuộc Phase01 brief này|Không thuộc|Không tự cộng hoặc dùng cap $150/45h gốc để chi; xét lại sau đo006.|

Actual cost ghi labor category, active time, provider usage/invoice nếu có, missing usage, retry reason, review/revision count, render wall time, final length. Chưa có số thì UNKNOWN. One-time asset setup và recurring reuse tách riêng; tránh tính cùng hóa đơn/giờ vào hai phần. Có thể dừng ở cửa kiểm sớm mà không dùng hết cap. Không khẳng định 37h bao toàn bộ research closure.

## Evidence bổ sung song hành và exit

Market: panel có mục tiêu theo [market protocol](market-data-validation.md), bao cả low/inactive creators khi tìm được ownership; không chase đủ10–15 bằng nguồn yếu. Corpus: official/licensed full AV đối thủ gần và contrasts, rubric phiên bản rõ, timecodes, scope và reviewer disagreements. Mục tiêu30 full works của Phase00 vẫn mở cho tới thực sự xem đủ; không cần đạt quota trước một probe nhỏ nhưng không được công bố corpus complete khi thiếu.

Phase01 bàn giao: frozen protocols/inputs, mọi variant và failed result, raw independent reviews, measurements, scope đã xem, rights/safety blockers, updated hypothesis decisions, một đề xuất continue/pivot/stop. Không chốt series chỉ nhờ tổng điểm hoặc một mẫu may mắn. Nếu bằng chứng không phân biệt hai ứng viên thì kết quả **INCONCLUSIVE**, không chọn thắng bằng authority.

Trước bất kỳ child study cần một protocol và approval riêng đúng phạm vi; vòng đầu adult-only. Trước full pilot/implementation cần quyết định người dùng về đúng artifact/scope. **Phase01 chưa bắt đầu; owner tiếp theo là người dùng nghiệm thu Phase00.1.**
