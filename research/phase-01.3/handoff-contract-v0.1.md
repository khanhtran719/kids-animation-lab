# Hợp đồng bàn giao v0.1

Ngày 03/12/2026. Đây là semantic contract dùng cho ba research probes; không API, runtime, scheduler hoặc quyền khởi chạy. [Schema](handoff-contract.schema.json) định dạng manifest; mỗi README dẫn tới nội dung tương ứng.

Kids Animation Lab (KAL) giữ source canon và ý đồ sáng tạo. Papercraft sở hữu cách dựng, rig, blocking, camera, animation, audio và capture trong phạm vi được giao ở phase sau. Reviewer chỉ ghi findings. Người dùng quyết định material creative changes, budget và nghiệm thu. Production không được sửa canon hoặc coi khả năng kỹ thuật là lý do tự bỏ payoff.

## Cách nhận package

1. Checkout commit artifact được ghi trong báo cáo cuối. Kiểm source hash ở source commit riêng, rồi adaptation hash và từng package artifact. Hash mismatch hoặc reference thiếu → HOLD; không lấy file cùng tên mới nhất để thay.
2. Đọc source-reference, creative-intent và adapted-sequence trước demands/technical options. Beat map là diễn biến sáng tạo, không timeline kỹ thuật. Manifest gom refs; Markdown là giải thích semantics. Nếu hai bên mâu thuẫn, tạo finding và HOLD phần phụ thuộc.
3. Kiểm target profile: kids-animation / kids-story đều là CANDIDATE, user brief 5–7 tuổi và hiểu English sinh hoạt. Resolver hiện reject interval này. effective profile chưa có; không tự clamp thành 5–6, split audience hoặc dùng profile người lớn.
4. Đánh dấu quyền riêng biệt: adaptation được phép soạn; G6 human acceptance PENDING; production NOT_AUTHORIZED; audience validation NOT_RUN. Approved/pending không được suy ra từ điểm review hay git commit.
5. Khi được giao Phase 01.3.2, ghi exact production commit, resolved profile hash, runtime/adapter/settings, asset/audio provenance và các quyết định staging. Trả candidate boards/technical evidence trước đầu tư full sequence.

## Fields và version binding

Manifest có package ID, schema version, experiment ID, source repository/commit/path/story/revision/hash, adaptation revision/path/hash, target profile, sequence scope/timing, invariants, flexible decisions, assets, performance/continuity/safety refs, technical uncertainties, acceptance refs và approval status. Paths trong manifest là tương đối với repo KAL; SHA-256 là bytes của file. File list bao gồm tất cả artifacts trong probe trừ chính manifest; shared_artifacts ghim mọi common contract dùng để thực thi. Không tự-hash hoặc vòng hash; final package manifest ghim manifests và final docs ở lớp ngoài.

Version 1.0.0 là adaptation candidate đầu tiên, chưa approved. Mọi sửa action/meaning/source mapping sau review tăng adaptation revision và tạo impact record; sửa docs thuần wording có diff/disposition. Material findings sau sửa cần exact-version recheck trong cap. Không sửa raw reviewer output hoặc cập nhật receipt lịch sử để trỏ bản mới.

## Phân loại creative decisions

- SOURCE CANON: frozen story, immutable trong task này.
- DIRECT ADAPTATION: action/dialogue từ paragraph được chỉ rõ.
- ADAPTATION INTERPRETATION: connective action, gaze, staging; phải ghi rationale và không đổi motivation/rule/resolution.
- NECESSARY PRODUCTION CHANGE: điều chỉnh medium có evidence cần thiết; ghi trade-off, không tự biến thành canon.
- PROPOSED CREATIVE CHANGE: đề xuất thay nghĩa; material change cần người dùng xem trước production.
- UNRESOLVED AMBIGUITY: chưa có disposition; không dùng UNKNOWN làm quyền tự quyết.

Hiện A8 leaf tip/bite, E2 hand pause và E7 contact handover là interpretations được khai. Không material source change nào đã được duyệt. Art/rig/lighting và cách biểu diễn chất liệu là flexible dưới invariant, không mặc định visual design đã approved.

## Responsibility và escalation

|Loại quyết định|Owner|Điều kiện|
|---|---|---|
|Canon, motivation, rule, resolution, payoff|KAL + người dùng khi material|Production gửi evidence/alternatives; không sửa ngầm|
|Framing, pose, layout, representation|Papercraft director|Giữ thông tin, causal order, safety và budget|
|Ambiguity ảnh hưởng meaning|KAL coordinator|Ghi lựa chọn, nguồn, impact và review cần thiết|
|Technical limitation/feature request|Papercraft|Thử bounded probe trước; không tự mở engine project|
|Safety/rights blocker|Owner liên quan + reviewer|Dừng phần phụ thuộc; điểm creative không bù blocker|
|Human acceptance/production authorization|Người dùng|Chỉ ghi khi có chỉ dẫn thật|

Finding dùng [feedback contract](production-feedback-contract.md). Chấp nhận limitation không được làm mất essential invariant/hard gate; khi đó chỉ được ghi deferred/blocked hoặc đề xuất scope khác để người dùng quyết định.

## KAL quality gates — định nghĩa từ master task

Các gates này thuộc Kids Animation Lab, không phải Papercraft G1–G4 và không phải sáu AV hard gates. Bổ sung tường minh sau initial review vì packet đầu thiếu định nghĩa, không coi các UNKNOWN của reviewer là PASS.

- **G1 Source Integrity:** source revisions/hashes freeze và kiểm; historical artifacts không sửa; adaptation lineage rõ.
- **G2 Creative Fidelity:** bảo toàn creative promise, motivation, world rules và essential setup/payoff; material deviations được ghi.
- **G3 Adaptation Clarity:** action logic, performance requirements, information distribution, continuity dependencies và storyboard brief đủ hiểu.
- **G4 Production Readiness:** demands có; capability evidence classified; unsupported capabilities, ambiguities và safety có disposition; scope/budget rõ. Đây là readiness để tiếp nhận research probe, không commercial hoặc launch readiness. Một launch blocker có disposition HOLD không bị đổi thành capability PASS.
- **G5 Independent Handoff Review:** execution riêng đọc actual frozen contents; material findings reconcile; không unresolved critical creative-integrity issue hoặc unsupported production-ready claim; blockers có disposition; manifest đúng revision. Reviewer không tự attested hash checks nếu chỉ được cung cấp receipt. Coverage thiếu phải bổ sung hoặc giữ PARTIAL.
- **G6 Human Approval:** trình adaptations, creative decisions, risks, budget và next-stage recommendation; giữ PENDING cho tới khi người dùng thực sự duyệt.

R13-F03 là production prerequisite đang mở: đúng brief5–7 cần disposition/evidence/effective-profile hash khi có quyền production. Vòng text recheck này chỉ kiểm việc giữ blocker và ranh giới quyền; không resolve nó. AV01/AV02 giữ adaptation1.0.0; AV03 lên1.0.2 sau R13-F01/F02 và clarification R13-F04, source canon không đổi.
