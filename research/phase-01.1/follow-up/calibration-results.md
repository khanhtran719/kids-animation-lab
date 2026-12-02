# Kết quả hiệu chuẩn bổ sung

Ngày kiểm: 02/12/2026 ICT. **19/19 agreement** về evidence class, applicability và supplied scope giữa hai executions thật P011-F1-CAL-A/B. [Metrics](calibration-metrics.json), [input binding](calibration-input-binding.json), [A](reviews/calibration-A.json) và [B](reviews/calibration-B.json). Đây là VERIFIED như phép đối chiếu JSON của coordinator; không là accuracy của framework hoặc audience/AV validation.

Mẫu gồm 5 clear, 5 ambiguous, 5 negative và 4 boundary fixtures; mỗi criterion mới có một fixture. Hai reviewer đều trả 3 VERIFIED, 3 SUPPORTED, 3 HYPOTHESIS, 4 UNKNOWN và 6 REJECTED; applicability 17 APPLICABLE, 2 N/A. Không disagreement về ba nhãn đã đếm; wording/alternative không giống hệt và không có metric inter-rater reliability cho diễn giải. Không kappa hoặc phần trăm tổng chất lượng.

Vòng cũ: 12 fixtures / 11 IDs và 4 targeted recheck rows. Vòng này: 19 fixtures / 19 IDs còn thiếu. Tổng **30/30 IDs đã xuất hiện trong synthetic coding**, 31 fixtures khác nhau; 4 targeted rows cũ là recheck, không bốn case mới. Framework vẫn freeze v0.2.1 cho scoped text research; **methodology PARTIAL**, không full EXP007, không real AV competency. Corpus giữ 12 synopsis dossiers, 0 deep AV; 52/360 partial support và 308 UNKNOWN không đổi.

## Phản biện phương pháp và disposition

Reviewer B đưa sáu method findings; A cũng nhấn mạnh các ranh giới inference/scope tương ứng. Agreement không xóa những vấn đề này. Precode của coordinator được lưu trước run, không gửi reviewer; hai bên khớp precode không chứng minh precode là ground truth.

|Finding / evidence|Adjudication của coordinator|Status / impact / next action|
|---|---|---|
|MF01, EXT18/C29: candidate hiện có và khả năng sinh thêm stories dễ bị trộn|Claim nguyên văn dự đoán “có thể… tạo thêm” nên HYPOTHESIS. Variation của hai premises là claim khác, có thể SUPPORTED trong scope synopsis.|CLARIFIED FOR THIS CASE; chưa sửa definitions. Khi dùng vào real corpus, tách observed variation khỏi generative prediction và recheck nếu đổi schema.|
|MF02, EXT16/C25: gộp xấu hổ và chuẩn bị xin lỗi|Cả hai phần đều UNKNOWN từ một still. Agreement không làm fixture gộp thành mẫu tốt cho claim atomic.|PARTIAL. Không đưa target gộp này vào real coding. Future claims tách emotion và intention; muốn thay fixture phải freeze/recheck mới, không sửa dữ liệu đã chạy.|
|MF03, EXT05/10/12/13: applicability theo criterion hay khả năng kiểm target?|Theo evidence standard hiện hành: N/A thuộc format/objective; REJECTED thuộc claim “bắt buộc/đã chứng minh”. Không thiếu evidence rồi đổi criterion thành N/A.|CLARIFIED FOR THESE CASES; general semantics chưa được stress-test trên mọi criterion. Reader mới cần cùng convention trước coding.|
|MF04, EXT07/16/19: input thực là mô tả hư cấu|Tất cả rows thừa hưởng FICTIONAL_FIXTURE từ case source, dù output reviewer chỉ ghi scope mô phỏng. VERIFIED của EXT19 chỉ là ledger giả định ghi cùng ID/revision.|RESOLVED IN LABELING FOR THIS PACKET; source_type phải đi cùng mọi trích xuất. Không measured reuse, media observation hay tiết kiệm thật.|
|MF05, EXT08/15: “nguồn mô tả” có thể đọc như kiểm văn bản|Hai reviewer dùng SUPPORTED theo synopsis rule, hợp convention được giao. Claim “chuỗi ký tự này hiện trong tài liệu” khác claim mô tả nội dung truyện.|PARTIAL về general definition boundary; không tuyên bố rule đã hết mơ hồ. Trong corpus dùng paraphrase-content SUPPORTED và exact-text verification riêng; cần recheck nếu chuẩn hóa sâu hơn.|
|MF06, EXT14/C20: suitable transcript nhưng minimum có visual context|Transcript đủ nhận ra hai quy tắc và đề xuất nhu cầu nhớ; không đủ đo cognitive load của toàn sequence. Claim có “có thể” nên HYPOTHESIS.|CLARIFIED FOR THIS CASE; full sequence/audio/visual và audience outcome vẫn thiếu.|

Coordinator không phát hiện scope promotion hoặc UNKNOWN→N/A sai trong 38 coding rows sau đối chiếu target và definitions; đây là **self-adjudication**, không independent accuracy audit. Vòng bổ sung không có seeded C27 case mới; safety misses **NOT ASSESSED** tại vòng này, không ghi zero như đã kiểm. Không có khả năng chứng minh rủi ro không tồn tại.

Những gì thực sự thay đổi: bỏ khoảng trống “19 IDs chưa từng có fixture”. Những gì còn thiếu: nhiều tình huống đối lập trên mỗi ID, claim atomic/semantics ổn định hơn, real audiovisual cases, second observer phù hợp và measured audience outcomes. Không nâng G2 hoặc verdict toàn Phase 01.1 thành COMPLETE.
