# Creative Output Review & Improvement — dossier

Ngày 02/12/2026. Review snapshot `15495a5aa9639deef702f7fc418a764c58c928aa`, tám v2 / bốn premises. Bắt đầu ở [executive summary và next action](executive-summary.md), rồi [20 câu trả lời và ranking](final-review-report.md). Không có bản rewrite hoàn chỉnh, production hoặc Round02 execution trong gói này. Người dùng chưa nghiệm thu.

## Coverage 26 yêu cầu

Các mục trùng phạm vi được gộp để giữ một nơi cho mỗi kết luận. Raw independent reviews và historical artifacts giữ nguyên; các bảng integration không sửa lời reviewer.

|Yêu cầu|Artifact / phần đáp ứng|
|---|---|
|1 review-scope|[Scope, logical council, cap và exposure](review-scope.md)|
|2 baseline-manifest|[Manifest nguồn, equality và hashes](baseline-manifest.json), [raw v2](baseline-stories.md)|
|3 creative-review-rubric|[Anchors trước scoring](creative-review-rubric.md), [score extraction](score-record.json)|
|4 individual-story-reviews|[Tám hồ sơ riêng](individual-story-reviews.md); raw [A](review-executions/CR01-CREATIVE.md) và [B](review-executions/CR01-CRAFT.md) bổ sung per-story architecture/English/production demands|
|5 pairwise-comparison|[Bốn cặp, D01–D04 và experimental validity](pairwise-comparison.md)|
|6 english-language-review|[Craft analysis — English issues](craft-and-entertainment-analysis.md)|
|7 character-identity-analysis|[Craft analysis — identity/swap/speaker](craft-and-entertainment-analysis.md)|
|8 visual-storytelling-analysis|[Craft analysis — silent story](craft-and-entertainment-analysis.md), [scene demands](production-feasibility-review.md)|
|9 entertainment-quality-analysis|[Entertainment promises và moments](craft-and-entertainment-analysis.md), [individual profiles](individual-story-reviews.md)|
|10 narrative-diversity-audit|[Diversity audit](narrative-diversity-and-root-causes.md)|
|11 narrative-fingerprints|[8 versions × 14 fields, 4 family summaries](narrative-fingerprints.json)|
|12 production-feasibility-review|[Source vs demands](production-feasibility-review.md), [initial source snapshot](production-source-snapshot.json), [closure snapshot](production-source-closure.json)|
|13 creative-weakness-register|[W01–W09](improvement-plan.md)|
|14 root-cause-analysis|[RC01–RC08, levels 1–4](narrative-diversity-and-root-causes.md)|
|15 story-specific-improvement-plan|[Preserve/change từng version](improvement-plan.md)|
|16 creative-methodology-improvement-plan|[M01–M08 với example/counterexample/test](improvement-plan.md)|
|17 lab-improvement-proposal|[Immediate dossier practices vs proposals vs no-change](improvement-plan.md)|
|18 targeted-revision-examples|[8 short before/after alternatives](targeted-revision-examples.md)|
|19 round-02-creative-briefs|[Sáu nhóm A–F](round-02-experiment-proposal.md)|
|20 round-02-experiment-proposal|[Range design, optional matched pairs, cap](round-02-experiment-proposal.md)|
|21 evaluation-protocol|[Freeze, independent reading, decisions](evaluation-protocol.md)|
|22 independent-red-team-review|[Report và execution binding](independent-red-team-review.md)|
|23 findings-reconciliation|[Evidence-based dispositions](findings-reconciliation.md)|
|24 executive-summary|[Summary](executive-summary.md)|
|25 final-review-report|[20 câu hỏi, 8-version ranking, 3 verdicts](final-review-report.md)|
|26 next-action-recommendation|[Next action và stop](executive-summary.md)|

## Số điểm frozen — hai cách đọc, không consensus score

A/B đều coverage 90/100 trọng số; Audience/Production null. Không chia 90 rồi gọi tỷ lệ quality validated, không average để tạo winner. Arithmetic đã kiểm trong [record](score-record.json); nhận định reviewer không trở thành fact vì tính đúng số.

|Version|A subtotal /90|B subtotal /90|Điểm cần đọc cùng số|
|---|---:|---:|---|
|S01|65.4|65.0|Dry voice/geometry được B ghi rõ; agency chủ yếu Bram.|
|S02|67.4|65.4|A H5, B H4; mechanism rõ nhưng chưa staging/AV.|
|S03|72.0|62.6|A đánh giá E/V/O/H cao hơn; tender rhythm không có audience proof.|
|S04|72.0|62.6|Dot-bird integration vs degree of imagery/entertainment.|
|S05|67.4|61.0|A giữ Mixed với S02; B thấy callback/voice yếu hơn.|
|S06|79.4|72.0|A A5/I5/H5, B mọi dimension text4; không exceptional đã được kiểm.|
|S07|60.4|67.0|B thấy cloud/boat voice và agency tốt hơn A; dissent trọng yếu.|
|S08|70.0|62.6|Warmth và general correctness checks có tradeoff.|

## Evidence trail

[Pre-review freeze](pre-review-freeze.json) → [initial outputs freeze](initial-review-freeze.json) → mở mapping cho integration → [Red Team input freeze](red-team-input-freeze.json) → [receipts](review-executions/execution-receipts.json) → [closure checks](closure-validation.json). Coordinator authored originals và biết mapping từ trước, không blind; initial reviewers mới không nhận mapping/hypotheses/peers. Red Team nhận findings để challenge, không một initial blind vote nữa.

Private CLI logs giữ ngoài repo; sanitized packet/output hashes, execution IDs và usage có thật. Requested model khác attested. Text review không thay human, full AV corpus, child safety render review hoặc rights clearance. Repository này chỉ lưu research; không upstream modifications/push.
