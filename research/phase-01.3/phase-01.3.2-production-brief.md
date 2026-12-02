# Standalone task specification — Phase 01.3.2 (chưa được phép chạy)

Ngày 03/12/2026. Owner thực thi dự kiến: Papercraft Studio. **Đây là brief để người dùng duyệt, không phải lệnh bắt đầu production.** Source/adaptation authoring đã được giao; adaptation acceptance G6 và production authorization vẫn PENDING. External editorial Round02 ACCEPTED WITH CONDITIONS là thông tin người dùng cung cấp, không phải receipt mới. Audience brief: 5–7 tuổi, hiểu English sinh hoạt; chưa audience validation. Phase01.1 vẫn PARTIAL.

## Repositories và package input

Creative source of truth: https://github.com/khanhtran719/kids-animation-lab tại source commit `96f40e42764f4a06d4bdb8ab2b5626c16bd4de0c`. Sources: `research/phase-01.2/ai-text-round-02/edited-stories/C01.md`, `C06.md`, `C05.md`. Exact source/adaptation/file hashes nằm trong từng `research/phase-01.3/probes/EXP-AV0N/handoff-manifest.json`; lấy cùng một committed package snapshot và kiểm toàn bộ hashes trước dùng. Không lấy first draft hoặc tự lấy edition mới nhất.

Production: https://github.com/khanhtran719/papercraft-studio. Source audit ở commit `cf2b17a8b62283ef07d1683fef8a932f4c3b776b`; HEAD đọc lại ngày03/12 là `ac52167cb780cc5d13bfd8fe1cbb274bd558656a`, 38 inspected file hashes không đổi. Có changes ngoài task: không reset/commit chúng. Production phải kiểm HEAD và relevant files một lần nữa khi được giao, pin commit thực dùng và giải thích drift. Không suy historical adult renders thành kids-scene verification.

Entrypoints: [AV01](probes/EXP-AV01/README.md), [AV02](probes/EXP-AV02/README.md), [AV03](probes/EXP-AV03/README.md). Mỗi package chứa adapted-sequence, beat-map, creative-intent, performance-and-storyboard, production-requirements, continuity-and-safety, experiment-protocol, requirements-index và handoff-manifest; AV03 thêm world state specification/diagram. [Contract](handoff-contract-v0.1.md), [audit](papercraft-capability-audit.md), [rubric](audiovisual-review-rubric.md) và [feedback](production-feedback-contract.md) áp dụng chung.

## Required sequences và mục tiêu

|Probe|Scope / duration estimate|Invariants và research objective|
|---|---|---|
|AV01 / C01|P04–P12 core; P03 opening, P13–P14 unloading exit; 10 beats, 56s (50–65)|Audience thấy head trước Clover; lettuce dẫn rùa; Clover tự gây escalation; sandwich chase, visible bite, reveal và unloading. Thử visual comedy, animal acting/contact; không narration. Không dựng cả picnic ending.|
|AV02 / C06|P17–P20 liên tục; 7 beats, 45s (40–55)|Em tự chọn last slide; Kit chờ rồi mời; remnant giảm không hồi sinh; giữ “One more slide” và “Your go”. Thử attachment/hesitation/choice và gesture; không claim đã kiểm freezer P12 hoặc whole melt arc.|
|AV03 / C05|P07–P12 core; visual opening P02–P06; 8 beats, 54s (45–60)|Red attempt fails; Etta thấy boundary rồi thử blue; contact cho transfer; one whale qua wool/paint; ocean waves/ship/circle là payoff. Không bỏ mechanics vì khó dựng.|

AV02 cần neutral English card đọc trước clip, ngoài 45s: “Em made a snow dragon for Kit and kept it cold while he was away. They have been playing with it outside.” Ghi card exposure, không dùng việc lặp thông tin card làm bằng chứng acting. AV01/03 không context card. Timing chưa measured; tăng/giảm trong ranges theo animatic, giữ action/information order và log actual duration. Ngoài range phải trình impact/budget, không speed-up để ép số.

## Prerequisites và production approach

Profile kids-animation / kids-story là candidates. Resolver reject brief5–7 vì các age bands hiện là2–3/4–6/7–10 và interval phải nằm trong một band. **Known launch blocker:** production owner/user phải duyệt cách xử lý rõ; không clamp thành5–6, tự đổi audience hoặc sửa global profile. Nếu cần code/schema change, giao scope riêng; không đề nghị engine mới.

Art/character designs chưa approved; cast Clover loài unspecified, tortoise, Em/Kit, Etta/whale. Chỉ tạo film-local assets cần cho probe và có provenance/rights disposition. Không promote thành library/series hoặc mua assets/TTS/credits. Giữ source colors red/blue/white ở AV03 dù palette profile khác. Production chọn rig/camera/light/representation dưới invariants, không bắt một shot list cứng.

AV01: thử rig rùa/Clover và grouped props/contact/cloth occlusion ở pose card và motion ngắn; không mặc định humanoid rig là animal rig. Authored support/paths là option, không physics proof. Lá rau tip/bite A8 là connective interpretation; render phải thấy được và không teleport. Cartoony loading không đau/restraint; unloading bắt buộc.

AV02: thử held pose, gaze targets, wait/release/offer và monotonic snow/ice remnant states. State replacement là option chưa proven; không instant refreeze/regrowth, không cut che disappearance. Không thêm narrator/moral/tears hoặc sad music để bù acting. Không thêm freezer footage hoặc hướng dẫn bảo quản; selected sequence ở garden.

AV03: microtrial boundary/contact/identity trên sock→scarf→painted wave; 2.5D masks/cards hoặc mesh states là options. Không mandate fluid simulation; layered waves/ship motion có thể đáp ứng nếu đọc ra ocean sống. Scale/eye/fins/body nhất quán; huge circle là path, không whale growth. Texture/boundary/motion là accessibility cues bổ trợ, không invented magic rule.

Audio: AV01 nonverbal với tone/SFX; AV02 hai source lines; AV03 bốn utterances trong package. Không narration. Voice/SFX rights và English delivery phải review, helper audio không chứng minh diễn xuất. Existing finish không nhận mix toàn zero; mute diagnostic là bản riêng với path được review, không thêm thoại để qua pipeline. Current pilot script chỉ nhận hai migration slugs; adapter cho film mới là production work khi có quyền, không one-command readiness.

## Deliverables và evidence

Cho mỗi probe: candidate design/pose/contact card; storyboard/animatic; tối đa hai technical microtrials ≤8s khi cần; full sequence render với sound intent, suggested1080p30 (settings thực ghi rõ); source/timeline/asset/audio provenance; decode/frame/PTS/audio sync reports; exact render/adaptation hashes; failed attempts/active effort log; observations và findings disposition. Không full pilot/series/publication. Diagnostic mute/grayscale không thay final AV delivery.

Hai adult readers hiểu English được xác nhận trước observation; tự ghi first-view free retell trước câu hỏi, replay có timestamps sau đó. Không cho họ desired verdict trước first pass. AI-only review ghi scope riêng, không giả adult/child data. Acceptance: essential cause/choice/rule links rõ cho cả hai, không unresolved major misunderstanding/critical violation; preserve dissent. Rubric1–5/weights20–15–15–15–10–10–10–5 chỉ là editorial assessment sau hard gates, không scientific effectiveness.

## Gates, resource và stop

KAL G1 source integrity; G2 fidelity; G3 clarity; G4 research handoff readiness; G5 independent handoff review; G6 human approval. Không nhầm với Papercraft G1–G4. Production còn phải pass actual artifact safety/rights/continuity/required sequence/integrity gates, technical checks và human acceptance. Chưa có AV output để chấm.

Budget proposal **30 active-hours**: AV01=8, AV02=8, AV03=10, shared integration/review=4; chưa được duyệt và không là cost estimate đã đo. Board/animatic preparation nằm trong hours, animatic là board/timing preview, không production-render launch. Tối đa2 microtrial launches (≤8s mỗi clip) +3 full-render launches (initial+2 sửa) mỗi probe, tổng5, tính failures; mọi capture/export dùng production renderer, kể cả animatic nếu dùng renderer, đều chiếm một slot phù hợp. Technical retry không ngoài cap. Effort và wall-clock/render time/agent usage ghi riêng. Không paid services hoặc mở thêm resources tự động.

C05 checkpoint≤3 active-hours trong10: chỉ tiếp tục full sequence khi có evidence route/identity/ocean approach khả thi trong số giờ còn lại. Nếu fail hoặc forecast vượt cap, dừng C05 và trả finding/options; không tự dùng shared reserve để vượt10. Chỉ người dùng mới kích hoạt C04 fallback P07–P10 bằng scope/budget quyết định riêng; không cộng một probe thứ tư. Khi thay, fantasy/material/wonder objective chưa kiểm chứng phải giữ UNKNOWN.

Stop phần phụ thuộc khi user chưa giao production, profile chưa resolve, input hash drift chưa xử lý, safety/rights restriction, essential creative contradiction, cap hết, unsupported capability cần work ngoài quyền hoặc material creative change chưa được duyệt. Preserve partial evidence và gửi feedback; không đổi source, retry để đạt consensus hoặc tự tăng budget. Người dùng quyết định bước tiếp theo sau khi đọc adaptations và báo cáo Phase01.3.1.
