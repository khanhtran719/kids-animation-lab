# Calibration bổ sung — 19 criterion IDs

02/12/2026 ICT. Dùng definitions và evidence standard thuộc freeze v0.2.1, giữ nguyên bytes. Case inputs ở `calibration-cases.json` là **FICTIONAL_FIXTURE**; không có phim, audio, production measurement hoặc trẻ thật. Các scope là evidence giả định của bài tập; chữ “timestamp” nếu xuất hiện trong fixture không là receipt xem media thật.

Hai fresh executions nhận cùng protocol, 19 definitions liên quan, evidence standard, overlap và cases; role instructions khác nhau. Không gửi expected labels hoặc peer output. Output mỗi row: case ID, criterion, applicability, evidence class, scope, reason, alternative, risk. Code đúng target claim, không đổi sang “evidence này chứng minh…” nếu claim không nói vậy.

Coordinator lưu precode riêng trước execution như oracle có thể bị phản biện, không ground truth. Reviewer có thể phản bác definitions hoặc fixture. So sánh exact agreement cho class/applicability/scope riêng, rồi adjudicate từng disagreement từ wording/evidence. Không majority vote, kappa, accuracy hoặc aggregate craft score. Báo phân bố labels và số mẫu; một fixture/criterion là coverage mỏng.

Negative claim bị phản bác ≠ technique thất bại. UNKNOWN = thiếu evidence; N/A = không áp dụng theo format/objective với scope đủ. Phân biệt intention/explicit wording, inference của synopsis và audience/production outcome. C01 promise inference có thể HYPOTHESIS dù premise có thật trong source.

Pass hẹp chỉ nói hai executions đã coding 19 fixtures và bất đồng được ghi nhận; nếu còn ambiguity trong definitions/applicability thì giữ PARTIAL và không freeze revision mới khi chưa có recheck. Tổng 30/30 IDs có fixture qua hai vòng **không** là 30 criteria đã validate, real AV competency, framework-wide reliability hay EXP007 hoàn tất. Không thay corpus 52/360 partial support và 308 UNKNOWN bằng calibration results.
