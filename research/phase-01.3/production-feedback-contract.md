# Production feedback contract v0.1

Ngày 03/12/2026. Dùng khi Papercraft được giao Phase 01.3.2; hiện chưa có production findings. Không tự đổ lỗi cho script hoặc renderer.

Mỗi finding gửi một record gồm: finding_id; probe_id; package/adaptation revision và hash; production commit/render hash/settings; scene/beat ID; source paragraph; observed_issue; evidence (file/hash/time range, frame hoặc audio locator, observation scope); impact/severity; root_cause_hypothesis và alternatives; responsible_domain; proposed_action; owner; disposition; recheck requirement/status. Nếu không có observation, ghi UNKNOWN và điều kiện cần kiểm, không gọi giả thuyết là lỗi đã xác nhận. Synthetic examples không được tính là real findings.

Responsible domain: STORY, ADAPTATION, STORYBOARD, CHARACTER DESIGN, ANIMATION, RENDERING, AUDIO, TOOLING, SAFETY, UNKNOWN. Có thể primary + contributing domains; không ép một nguyên nhân khi chưa cô lập được. Narrative cause khác implementation cause.

Disposition: Fix in production; Request creative clarification; Propose adaptation revision; Propose source revision; Accept limitation; Requires technical research; Defer; Block. Mọi disposition có owner, rationale, affected artifacts và evidence để đóng. Source revision là đề xuất cho KAL/người dùng, không ghi đè canon hiện tại.

Severity: CRITICAL = vi phạm safety/rights/integrity hoặc làm mất essential creative promise; MAJOR = causal/action/state/choice không đọc được, cần sửa trước acceptance; MINOR = vấn đề cục bộ không phá nghĩa; NOTE = uncertainty/option. Hard gate không phụ thuộc tên severity: render unsafe hoặc thiếu sequence vẫn BLOCK.

Quy trình: preserve original output → log issue → xác định scope/unknown → thử thay đổi nhỏ có thể phân biệt nguyên nhân → trả evidence trước/sau cùng settings → KAL xử lý creative ambiguity → reviewer kiểm exact revision liên quan → người dùng nghiệm thu khi cần. Nếu sửa motivation, world rule, resolution hoặc emotional payoff, dừng production phụ thuộc cho tới quyết định người dùng. Không sửa receipt cũ, không retry chỉ để đạt đồng thuận.

Ví dụ giả định (HYPOTHESIS, chưa quan sát): nếu A8 không thấy bite, kiểm camera occlusion và leaf contact trước khi kết luận source thiếu logic. Nếu E2 không đọc ra hesitation, kiểm target gaze/hold/gesture rồi mới đề nghị thêm lời. Nếu W7 tạo hai whale, kiểm instance ownership/transition trước khi đề nghị thay world rule. Đây là hướng chẩn đoán, không evidence runtime.
