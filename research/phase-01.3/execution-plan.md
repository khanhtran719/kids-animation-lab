# Phase 01.3.1 — execution plan và scope freeze

Ngày 02/12/2026. Baseline Kids Animation Lab `96f40e42764f4a06d4bdb8ab2b5626c16bd4de0c`, sạch khi bắt đầu. Papercraft HEAD kiểm trực tiếp `cf2b17a8b62283ef07d1683fef8a932f4c3b776b`, có changes ngoài task được ghi tại input-inventory; không sửa hoặc commit upstream. User master task mới cho phép adaptation/planning/handoff, thay giới hạn chưa mở Phase01.3 trong current-phase; không cho phép production.

## Deliverable và ownership

Coordinator sở hữu ba adaptations, performance/storyboard/continuity/safety, capability audit, integration và kiểm artifact. Logical creative-director, screenwriter, director, comedy/performance, sound, production-liaison và safety remits được tích hợp theo từng beat, không tạo một agent cho mỗi vai. Một reviewer execution riêng đọc actual frozen packages và phản biện cả creative fidelity/production readiness; reviewer chỉ trả findings, không sửa author artifacts. Coordinator biết nguồn/rationale và không blind. Không giả credentials.

Đã đọc skill expert-orchestration/roster và runtime-adaptation guidance. Dùng cinematic-adaptation và cinematic-continuity có sẵn trong Papercraft như hướng dẫn đọc-only; không đổi skills. Không có spawn API trong tool inventory; independent reviewer dùng fresh ephemeral CLI với generic remit, packet stdin, empty task workspace, read-only sandbox, không tools/files/web/delegation được chỉ dẫn. Requested gpt-6.1-sol/high theo demanding generic fallback; actual model chỉ ghi nếu runtime attest. Không tuyên bố named custom specialist được invoke.

## Phạm vi creative

- EXP-AV01 / C01: core P04–P12; thêm P03 cho audience knowledge và P13–P14 cho reaction/unloading, không dựng toàn truyện. Target 56 giây, estimate 50–65; không measured timing.
- EXP-AV02 / C06: continuous P17–P20, target 45 giây (40–55), neutral prior-context card ngoài clip. Kiểm lựa chọn lượt cuối và phản hồi Kit; không claim kiểm nguyên quyết định ở freezer P12 hay toàn emotional arc.
- EXP-AV03 / C05: core P07–P12, opening state từ P02–P06, target 54 giây (45–60). Giữ surface rule, discovery và ocean payoff. Không tự thay bằng C04.

Không có material creative change được coi là approved. Source canon nguyên byte; các connective details thuộc ADAPTATION INTERPRETATION được khai. Visual designs và duration đều provisional. G6 human approval PENDING.

## Resource cap trước independent execution

Tối đa **3 completed independent executions / 5 launch attempts**, một lượt initial review và tối đa hai material rechecks. Không quá hai attempts cho initial task; bảo lưu ít nhất hai launch slots trước khi bắt đầu recheck. Một execution mỗi lúc. Timeout900s mỗi attempt; mỗi packet ≤140.000 ký tự decoded exact bytes, aggregate ≤500.000 tính cả failures. Soft output request≤4.500 tokens; không gọi đó là hard enforcement. Mỗi recheck chỉ exact revised artifact/finding, không tìm consensus. Không retry vì verdict thấp.

Không mua credits/assets/services; không đổi model/config global. Resource log ghi attempts/completions/failures/context/elapsed/runtime usage/remaining reserve. Token fields không billing, final-prose tokens hoặc active labor. Không tính deterministic parse/hash/source tests thành reviewer executions. Nếu hết cap, thiếu access hoặc concrete integrity blocker: HOLD phần phụ thuộc, bàn giao phần độc lập và nói PARTIAL. Mọi unresolved material finding giữ nguyên.

## Checkpoints và kiểm chứng

1. Freeze source, preservation 362 baseline files, current Papercraft HEAD/status, source evidence và cap.
2. Author ba adaptations + classified intent, beats, acting, storyboard/continuity và demands.
3. Freeze research protocols, semantic handoff/schema/manifests, rubric/feedback và production brief. Budget Phase01.3.2 là proposal chưa duyệt.
4. Reviewer nhận bounded packet chứa full selected source stories, actual package artifacts và relevant upstream evidence; freeze input/output/receipts. Material sửa → exact revision binding + targeted recheck nếu cần.
5. Static checks: source preservation, source→beats→states/manifest refs, timing arithmetic, schema, safety/gates, no private paths, local links, packet receipts/caps. Self-verification khác independent content review, khác AV outcome.

Chỉ tạo research/phase-01.3 và cập nhật docs/current-phase.md; không đổi AGENTS/global configs/historical artifacts. Không render, voice generation, assets, engine, full pilot, new stories hoặc bắt đầu Phase01.3.2. Commit theo khối reviewable, không push. Human acceptance và actual production luôn PENDING/NOT_RUN ở vòng này.
