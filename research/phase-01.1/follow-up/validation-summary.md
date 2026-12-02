# Phase 01.1 — bàn giao vòng bổ sung 1

Ngày: 02/12/2026 ICT. Baseline `632f533`. **Verdict toàn phase: PARTIAL; human acceptance: PENDING.** Hoàn tất phần bổ sung có thể làm với evidence hiện tại; phần AV chờ mẫu đầu tiên người dùng đề nghị cung cấp. Phase 01.2 chưa chạy.

## Kết quả và thay đổi đối với bàn giao cũ

|Kết luận|Class / evidence / phạm vi|
|---|---|
|Nhóm nghiên cứu đầu tiên là 5–7 tuổi, đã hiểu tiếng Anh trong sinh hoạt|VERIFIED như quyết định trực tiếp của người dùng 02/12; [scope](scope.md). Không mặc định native speaker hoặc chứng minh suitability.|
|19 IDs còn thiếu đã có coding độc lập thực|VERIFIED theo [receipts](reviews/execution-receipts.json) và [inputs](calibration-input-binding.json), coordinator kiểm files/events. Hai executions coding cùng 19 synthetic fixtures; requested roles research_assistant và qa_engineer, không human experts.|
|Hai reviewers khớp 19/19 class, applicability, supplied scope|VERIFIED theo coordinator JSON comparison; [metrics](calibration-metrics.json). 30/30 IDs có fixture qua hai vòng, không phải 30 tiêu chí đã được validate.|
|Framework đủ tin cậy cho real AV/production|UNKNOWN; [method findings](calibration-results.md) vẫn còn, chưa real AV calibration, child outcomes hoặc full EXP007. Không thay frozen v0.2.1.|
|QA01–QA03 đã được kiểm lại trên đúng hai bản sửa|SUPPORTED bởi execution P011-F1-QA: cả ba **RESOLVED_IN_TEXT**, [báo cáo nguyên bản](reviews/current-final-recheck.md), [version binding](qa-input-binding.json). Những claim preservation/calibration/readiness không được reviewer kiểm.|
|Mẫu nhập evidence đủ rõ để bắt đầu|SUPPORTED bởi cùng QA, chỉ review văn bản. [Mẫu](evidence-intake.md) tách observer, modality, source/version, thời gian, observation và interpretation; chưa có submission để kiểm usability thực.|
|Corpus đã có thêm deep AV|REJECTED; không nhận mẫu mới trong vòng này, corpus giữ 12 SYNOPSIS_ONLY, 0 deep AV, 52/360 partial support, 308 UNKNOWN. Human notes tương lai phải giữ reported provenance.|

## Disposition và giới hạn còn lại

- **QA01–QA03:** đóng sửa đổi văn bản trên exact hashes được QA đọc; không đóng staffing availability, budget, actual experiments hoặc independent verification của các checks khác. Hai tệp gốc giữ nguyên để bảo toàn historical receipts; câu “chưa independent recheck” trong snapshot cũ được cập nhật bằng addendum này.
- **F04:** tiến thêm về coverage criterion IDs, vẫn PARTIALLY RESOLVED. Sáu method observations được [adjudicate](calibration-results.md); C25 target compound và boundary textual-verification/synopsis cần giữ thận trọng. Không thay definitions hay claim general reliability chỉ vì agreement.
- **F01/F02/F03:** chưa thêm AV, independent small-creator cases hoặc real negative cases; không thay counts hoặc kết luận kỹ thuật sáng tác từ fixtures. Originality, child safety, English comprehension và production throughput vẫn chưa được chứng minh.
- **F06:** exact proposal/acceptance corrections đã được independent content recheck. Không gọi toàn bộ package independently verified. **CR05/CR06** vẫn PARTIAL trong scope lịch sử; reviewer lần này không mở rộng sang toàn corpus/maps.
- **F09:** ba executions mới có usage; accounting vòng cũ và coordinator không được khôi phục bằng suy đoán. Không tạo thêm vòng để đạt verdict đẹp.

## Resource thực ghi nhận

[Resource record](resource-usage.json): 3 completed reviewer executions, 2 sandbox startup failures, tổng 5 attempts. Các lần completed đều exit 0, có turn.completed; hai lần blocked không có thread/usage nên không được đếm thành reviewers đã chạy. Escalation dùng cơ chế quyền của môi trường; không giả đây là lỗi evidence.

Usage từ ba CLI receipts: **95.757 input tokens**, trong đó **27.008 cached**, **68.749 non-cached**; **10.040 output tokens**. Main-session tokens, active labor, actual billing và usage của startup failures UNKNOWN. Không chi tiền mua nguồn/tool, không web request mới, không AV probe lặp.

Ba unique packets tổng **119.993 ký tự**, mỗi packet dưới60.000; nếu tính lại packet cho cả hai failed starts, tổng **200.470**, vượt cap tổng180.000 đã nêu **20.470 ký tự** theo cách tính mọi launch. Không có receipt cho lượng thực truyền lúc startup fail nên **không tuyên bố tuân thủ tuyệt đối aggregate cap**. Execution count, per-packet size, timeout và recorded output-token request nằm trong giới hạn đã công khai. Không đổi cap hồi tố để gọi PASS.

## Bước tiếp theo

Người dùng gửi **một mẫu** theo [hướng dẫn ngắn](evidence-intake.md): tên tập/nguồn/phiên bản, đoạn đã xem, mốc thật, hình và âm thanh có quyền chia sẻ, quan sát và diễn giải riêng. Bắt đầu với câu hỏi material action nếu thuận tiện, không bắt buộc một tác phẩm hoặc toàn tập.

Coordinator kiểm modality thực tiếp cận và quyền/phạm vi nguồn trước; lập observation addendum có provenance; reviewer chỉ code evidence họ thực nhận; cập nhật đúng claim có hỗ trợ. Tiếp đó mới mở rộng sang visual gag, emotional exchange và educational contrast. Không tự coi người dùng đánh giá là objective ground truth hoặc child-response data.

Nếu chưa có mẫu, phần phụ thuộc AV giữ WAITING_FOR_EVIDENCE; framework/synthesis cũ vẫn dùng để đặt câu hỏi có giới hạn. Không chạy Phase 01.2, viết pilot, chọn series chính thức, production agents/skills, child study hoặc sửa Papercraft/Narrative Lab trong vòng này.

## Preservation và phạm vi kiểm cuối

[Validation record](package-validation.json) và [manifest bổ sung](evidence-manifest.json) là kiểm của coordinator. Giữ nguyên 82 historical files, 7 frozen inputs và các artifacts Phase01.1 gốc; `docs/current-phase.md` là ngoại lệ entrypoint được cập nhật, có before/after hash. Manifest cũ giữ nguyên như snapshot tại632f533, không khẳng định checksum entrypoint mới vẫn bằng cũ. Không lưu raw CLI logs, private paths, global config hoặc copyrighted media vào gói mới. Local commit không đồng nghĩa user acceptance hoặc publication.
