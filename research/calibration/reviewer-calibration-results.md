# Reviewer calibration results

Ngày02/12/2026. Hai fresh CLI executions: reviewer A theo research_assistant; reviewer B theo qa_engineer. Model requested/effort, thread IDs, input/output hashes, usage ở [receipts](../phase-01.1/reviews/execution-receipts.json). Không runtime attestation về model; không human reviewers. Cùng framework/fixtures, role instructions khác; không có peer output trong input. No-tools assignment giúp tránh đọc kết quả người kia.

V0.2.0: **12/12 evidence-class agreement,12/12 applicability agreement**,0 pairwise disagreements. Không có scope error, unsupported conclusion, UNKNOWN/N/A misclassification hoặc critical safety miss được coordinator phát hiện trong các fixture này. Safety chỉ có **một** seeded case, không general safety accuracy. 11/30 criterion IDs được đụng tới;19 chưa calibration riêng.

Coordinator phát hiện hạn chế thiết kế:8/12 claims là claim quá mạnh dẫn tới REJECTED; không có positive UNKNOWN outcome. Không coi agreement100% là ground truth. Đã làm rõ standard v0.2.1 và đổi target claims CAL10/CAL12; giữ CAL03/CAL11 làm controls. Hai fresh executions recheck: **4/4 class và applicability agreement**, trong đó hai claim nội dung không đủ evidence đều UNKNOWN; không có lỗi được phát hiện. Không cộng4 thành16 independent cases: hai controls được lặp.

Kết luận **PARTIAL_SCOPE_COMPLETE** cho bài calibration synthetic có giới hạn. Cho phép phân tích text có disclosure; chưa đủ chứng nhận full30 criteria hoặc real-AV inter-rater reliability. Không Cohen's kappa do mẫu purposive nhỏ, class imbalance và không random sampling. **EXP007 chưa hoàn tất**: cần AV, emotion/voice/safety judgments và reviewers phù hợp trước dùng làm production gate.

[Metrics](calibration-metrics.json), [v0.2.0 A](reviewer-A-v0.2.0.json), [B](reviewer-B-v0.2.0.json), [v0.2.1 A](reviewer-A-v0.2.1.json), [B](reviewer-B-v0.2.1.json), [freeze](framework-freeze-record.json).
