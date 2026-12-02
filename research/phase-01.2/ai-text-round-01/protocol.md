# Vòng văn bản 01 — AI review trước, người thật sau

Ngày 02/12/2026 ICT. Baseline da0f8362a60256ca3a9774bbc2120cae1c768d56. **AUTHORIZED SCOPED EXECUTION** theo lời người dùng: “bạn viết truyện đi rồi bạn review bằng session độc lập trước rồi tôi sẽ nhờ người review lại”. Đây là USER_DECISION, VERIFIED về chỉ dẫn trong chat cùng ngày; không phải acceptance toàn research.

## Thay đổi so với v2

[Proposal v2](../../phase-01.1/phase-01.2-execution-proposal-v2.md) và [readiness cũ](../readiness/README.md) giữ nguyên. Chỉ dẫn mới chuyển human review ra sau authoring và independent AI editorial review; không còn chặn viết mẫu vì chưa có R1/R2. Không giả AI là người lớn/native speaker, không gọi kết quả này là v2 human experiment đã pass. Phase 01.1 full AV vẫn PARTIAL.

Một author là coordinator viết tám micro-stories tiếng Anh trên bốn briefs đã ghi trước trong inputs; mỗi truyện dự kiến 200–350 từ. B1/D1 nối câu hỏi EXP004 về choice/relationship. B2/D2 nối EXP002 về wording; action paragraphs giống nhau trong từng pair, chỉ dialogue đổi từ common seed. Các IDs EXP002/004 ở đây chỉ traceability; đây là **AI editorial comparison**, không controlled human study hoặc bằng chứng nhân quả về phương pháp viết.

Không pilot/series selection, child study, voice generation, video, upstream changes, production profiles hoặc công cụ mới. Tuổi 5–7, hiểu English sinh hoạt là quyết định người dùng; suitability vẫn chưa xác minh. Tình huống mới không dùng nông trại, pizza, bãi phế liệu, dây chuyền máy, animal/whistle motif hoặc chuỗi gag đặc trưng của clip tham khảo.

## Công bằng và giới hạn

Hai versions cùng cast, premise, thông tin, độ dài mục tiêu và constraints. Control phải được viết tốt, không cố tạo nhân vật ngu ngốc hoặc English vụng. B1/D1 cho phép đổi choices/consequences; B2/D2 giữ exact action paragraphs và semantic inventory. Thời gian theo variant không được instrument riêng: không claim equal measured effort. Một author cùng context có carryover và preference bias; cân bằng format không loại bỏ bias ấy.

Inputs freeze trước variants; stories v1 freeze trước reviewer launch. Labels S01–S08 không lộ điều kiện; mapping nằm trong inputs, không đưa reviewers. Cả hai reviewer nhận toàn bộ raw stories và câu hỏi trung tính, không nhận author preference, điều kiện, inventories, output reviewer khác hoặc lịch sử chat. Trình bày hai thứ tự khác nhau. Họ vẫn thấy văn phong/cặp premise nên che nhãn là hạn chế, không double-blind.

Hai nhiệm vụ generic chuyên biệt: P012-AI-STORY (causality, character, originality/safety flags) và P012-AI-ENGLISH (written English, meaning, ambiguity). Không có configured animation/English role phù hợp trong roster; không nhận danh xưng custom role đã cài hoặc human credentials. Mỗi reviewer cũng kiểm phạm vi còn lại ở mức text, dẫn Sxx/Pxx. Nếu có sửa trọng yếu, thêm một session mới P012-AI-RECHECK kiểm đúng revised outputs; review cũ chỉ áp cho hashes v1.

Runtime ưu tiên session mới thực sự; không tự review rồi gọi độc lập. Có thể dùng Codex CLI ephemeral read-only với packet qua stdin nếu không có subagent API tương ứng. Đây là hai executions độc lập có cùng họ model, không độc lập về training/bias. Requested model gpt-6.1-sol, reasoning high theo generic specialist fallback của expert-orchestration; attested model chỉ ghi khi runtime có evidence. Không tiếp tục giả review nếu launch không thành công.

## Output và stop

Reviewer trả nhận định từng truyện, lỗi có locator/severity, alternative interpretation và pair comparison khi có evidence; không có tổng điểm, winner bắt buộc hoặc lời khẳng định trẻ sẽ hiểu/cười. English reviewer chỉ đọc văn bản, không claim đã nghe/read aloud hay verified pronunciation.

Coordinator giữ nguyên v1, đối chiếu findings, sửa tối đa một lượt có lý do; lưu version khác và all attempted variants. Ưu tiên clarity, reciprocal agency và safety; không sửa chỉ để reviewers thích. Critical issue chưa giải quyết → HOLD artifact, không đưa như bản sẵn sàng gửi người đọc. Không dùng majority vote làm truth.

Sau review, tạo gói sạch cho người thật: raw stories có nhãn trung tính và câu hỏi ngắn, không kèm AI ratings/conditions. Người dùng tự nhờ người đọc; không gửi tin nhắn ra ngoài. Human phản hồi vẫn PENDING, không đóng audience/AV/safety-render/rights questions. Việc human review sau khi tác giả đã sửa theo AI tạo selection/adaptation bias; phải công khai, không pretend preregistered v2 run.

## Resource mới

Không dùng lại budget/receipts của Phase 01.1. Giữ tổng trần công việc đề xuất 12 giờ như giới hạn tối đa, không đoán billing hoặc coi chi phí bằng zero. Không mua dịch vụ/thuê người/cài tool.

- Tối đa 3 completed AI executions (2 initial, 1 targeted final), tối đa 5 launch attempts tính cả lỗi khởi động; timeout 900 giây/execution.
- Packet ≤45.000 ký tự/execution, tổng packet ≤150.000 ký tự tính cả failed attempts; output request ≤3.500 tokens/run là yêu cầu, không hard API limit.
- Ghi start/end, exit, completion event, input/output hashes và usage có thật. Raw logs, private paths và account details chỉ ở temporary workspace, không commit.
- Hết cap/thiếu access hoặc finding trọng yếu chưa xử lý: dừng phần phụ thuộc, bàn giao incomplete; không lặp đến khi được khen. Coordinator active labor/chi phí không instrument phải ghi UNKNOWN; elapsed window không đổi thành labor.

Author sở hữu stories/integration; reviewer chỉ trả review, không sửa file hoặc mở sources/tools ngoài packet. Acceptance: eight traceable text artifacts, actual separate reviews nếu runtime thực hiện được, rõ dispositions và clean human packet. Không chốt commercial viability, production feasibility hoặc tuổi phù hợp từ lượt này.
