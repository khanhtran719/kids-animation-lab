# Creative Output Review — phạm vi và trình tự

Ngày 02/12/2026. Người dùng giao MASTER TASK Creative Output Review & Improvement sau vòng text trước. Đây là nhiệm vụ review mới, có ngân sách thực thi riêng, không tiếp tục dùng cap đã hết của authoring round. Không viết tám bản rewrite, chạy Round 02, chọn series, tạo agents/skills/runtime, thay production standards, sửa upstream hoặc sản xuất media.

Baseline là commit `15495a5aa9639deef702f7fc418a764c58c928aa`, working tree CLEAN khi bắt đầu. Hai human packets chứa đúng cùng tám văn bản v2, khác thứ tự; đối chiếu cả titles và từng paragraph với Git snapshot và stories-v2.md. [Manifest](baseline-manifest.json) và [bản đọc frozen](baseline-stories.md) giữ evidence. Original story v1/v2, protocols, mappings, receipts, freezes và các gói lịch sử không sửa.

## Integrity và che thông tin

Coordinator là tác giả, đã biết mapping và review cũ từ công việc trước; master task cũng đưa D01–D04 ngay trong yêu cầu. Không thể xóa exposure ấy hoặc gọi coordinator là blind reviewer. Current-phase bắt buộc đọc có status/summary review cũ. Phạm vi độc lập thật thuộc các executions mới, chỉ nhận raw v2, mục tiêu trung tính, evidence rules và rubric được chốt trước điểm. Không nhận inputs/mapping, reviewer cũ, D01–D04, author preference hoặc peer output. Một tìm kiếm tiêu chuẩn của coordinator có trả snippet calibration/review lịch sử; không đưa các snippets vào packets. Đây là giới hạn đã công khai, không phải independent review đã bị giả mạo.

Trước launch: freeze baseline và scoring anchors. Sau hai initial reviews: ghi output hashes và freeze record trước khi mở lại mapping/results hoặc đưa hypotheses cho review đối chiếu. Nếu chỉ một initial execution thành công, freeze đúng phần có thật và ghi phần thiếu. Independent Red Team nhận raw texts, frozen initial judgments và proposals sau đó; quyền bác bỏ findings và số điểm, không bị yêu cầu đồng thuận. Giữ raw reviews và điểm ban đầu; adjudication là addendum, không sửa scores đã freeze.

## Council gọn theo trách nhiệm

Áp dụng expert-orchestration đã đọc cùng roster; không có configured Animation Creative Director/Showrunner/Children's Screenwriter role phù hợp. Không gán nhầm game narrative role cho hoạt hình tuyến tính. Dùng generic specialist assignments, requested gpt-6.1-sol/high theo fallback cho judgment; ghi attestation thực tế riêng.

|Task ID / owner|Trách nhiệm logical|Input/output và acceptance|
|---|---|---|
|CR01-CREATIVE / fresh reviewer A|Creative Director, Showrunner, Senior Children's Screenwriter, Character Development|Đọc đủ tám raw texts; per-story architecture/entertainment/identity/emotion; swap/speaker exploratory; frozen supplemental scores và pair preferences; có locators, alternative và giới hạn.|
|CR01-CRAFT / fresh reviewer B|Visual Comedy, English Dialogue, Child Development & Safety, Papercraft liaison về demands|Đọc đủ tám raw texts; language issues, silent-text test, prop/spatial demands, safety flags; không certify runtime/age, không nghe/read aloud. Production capability do coordinator đối chiếu source riêng.|
|CR01-REDTEAM / fresh reviewer C|Independent Creative Red Team|Sau freeze, phản biện scores, proposed diagnoses, gentle-story bias, confounds, rubric overlap, Round 02; ít nhất alternative explanation, được bác findings.|
|Coordinator|Integration, source audit, methodology, final artifacts|Ghi mọi inference; xử lý bất đồng bằng evidence; không vote thành truth, không gọi self-review là độc lập.|

Không bắt buộc chín executions hoặc custom-role configs. CLI ephemeral trong thư mục tạm, inner sandbox read-only, packet qua stdin là fallback hiện có; reviewer không tools, files, web hoặc delegation. Đây là instruction scope cộng sandbox, không bảo đảm model độc lập về training/bias. User authorization cho review mới không cho billing không giới hạn.

## Cap và stop

Tối đa 4 completed executions (2 initial, 1 Red Team, 1 recheck khi finding trọng yếu thật sự cần), 8 launch attempts kể cả lỗi, 900 giây/execution; packet ≤65.000 ký tự mỗi lượt, tổng ≤320.000 ký tự tính failed attempts; requested output ≤9.000 tokens/run là soft request. Dừng retry khi lỗi lặp không còn khả năng tiến bộ, không cần tiêu hết cap. Không đổi model âm thầm hoặc cài công cụ. Active labor/billing không instrument thì UNKNOWN. Raw events, stderr, global/private paths chỉ lưu tạm; sanitized receipts, packet/output hashes và actual usage được lưu dossier.

Age 5–7 đã hiểu English sinh hoạt là USER_DECISION, không validated fit. Scope ORIGINAL_FICTIONAL_TEXT; không AV, human review hoặc child outcome. Child safety, serious factual error, rights integrity là gates riêng; UNKNOWN không PASS/FAIL giả. English creative examples, Vietnamese analysis. Không claim learning, retention, laughter, measured read-aloud, commercial viability hoặc production readiness từ text.

Stop khi giao review, root-cause hypotheses, bounded revisions examples và Round 02 proposal; human acceptance PENDING. Nếu một độc lập execution thất bại, báo rõ phần thiếu và làm tiếp những phần không phụ thuộc; không chế receipt.
