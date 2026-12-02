# Independent research review index

Ngày02/12/2026. Đây là index của coordinator; nguyên văn reviewer ở thư mục reviews. Independence nghĩa là **fresh AI execution/context**, không human expert, không tổ chức/model độc lập được attest. Model requested khác model runtime-attested (hiện null). Không tạo sidebar chats.

|Task|Actual scope|Evidence / exclusions|
|---|---|---|
|P011-MATERIAL|QA đọc6 corrected material artifacts trong packet có hashes; sensitive paths redacted và original hashes ghi rõ.|[Report](reviews/material-recheck-independent.md), [coordinator material record](phase-00.1-material-recheck.md). Không re-open web/source code/AV, không toàn45files.|
|P011-CAL-A/B|12synthetic fixtures cùng inputs; không đọc output của nhau.|[Results](../calibration/reviewer-calibration-results.md), [freeze](../calibration/framework-freeze-record.json). Agreement không ground truth.|
|P011-CAL-A/B-TARGETED|4fixtures sau v0.2.1 clarification, fresh contexts.|Inputs/reviewer outputs giữ nguyên; chỉ11/30IDs toàn sample. Không corpus viewing.|
|P011-CREATIVE|K01/04/05/07/09 exact excerpts, counterexamples full,12source-note records;19.090chars.|[Raw report](reviews/creative-red-team-independent.md), [reconciliation](creative-red-team-report.md). Không K02/03/06/08/10 toàn văn, không full dossiers/framework/directions.|

**P011-FINAL đã hoàn tất**: [original report](reviews/current-final-qa-independent.md), packet59.829characters; exact full-file/excerpt scopes trong [receipts](reviews/execution-receipts.json). Reviewer kết luận PARTIAL, nêu QA01–03 và giữ CR05/CR06 partial. Đọc toàn current knowledge, directions, final report, acceptance/proposal và các material records được liệt kê; source notes chỉ do coordinator cung cấp. Không đọc toàn corpus/framework, không source/AV recheck hoặc tự tính hashes.

Sau QA, coordinator sửa proposal/acceptance theo QA01–03; **hai tệp sửa chưa independent recheck**. [Reconciliation](qa-reconciliation.md) và [version binding](reviews/post-qa-version-binding.json) phân biệt exact reviewed bytes, current bytes và packaging bổ sung. Không nói reviewer đã đồng ý future edits. Verdict PARTIAL không đổi; human acceptance vẫn pending.

Không có full independent scene-level corpus coding. Việc kiểm candidate knowledge từ supplied notes không là independently verified source correctness. Cần reviewer đọc/quan sát primary media trước khi nâng AV findings. Không tạo finding hoặc approval để đạt quota.
