# Phase 01.2 — kiểm điều kiện trước thực thi

Ngày: 02/12/2026 ICT. Baseline: d05d76822d3d4f745da106e8286338b4d043040b. Chỉ có công việc readiness trong thư mục này; **stimulus generation NOT_RUN, EXP004 NOT_RUN, EXP002 NOT_RUN**.

## Quyết định và điều kiện còn thiếu

|Mục|Trạng thái / evidence|Hệ quả|
|---|---|---|
|Tiếp tục theo vòng văn bản trong [proposal v2](../../phase-01.1/phase-01.2-execution-proposal-v2.md)|VERIFIED như chỉ dẫn: người dùng trả lời “Oke triển khai đi” sau phần bàn giao/status ngày 02/12/2026.|Cho phép xử lý readiness. Giữ trần đề xuất 12 giờ công làm giới hạn tối đa của phạm vi, không mua dịch vụ/phát sinh phí mới; không bỏ các prerequisite của v2.|
|Hai human readers|Người dùng chọn “Tôi sẽ bố trí hai người đọc theo protocol v2”, sau đó hỏi có phải cung cấp hai voice tiếng Anh người lớn. **STAFFING UNCONFIRMED**.|Đã giải thích đây là người phản biện văn bản, không voice assets hoặc file thu âm. Chưa suy rằng hai người đã được bố trí hoặc có English competence.|
|AI-only alternative|Chỉ được giải thích như lựa chọn khác; **NOT SELECTED**.|Không thay người thật bằng agents rồi gọi là đã đáp ứng v2. Nếu người dùng đổi lựa chọn, cần protocol riêng có giới hạn phù hợp.|
|Eight variants, four briefs, two shared drafts|**NOT CREATED**.|Chưa tạo nội dung thử khi staffing prerequisite chưa đáp ứng. Các fixtures tái sử dụng ở đây không phải tám variants.|
|Phase 01.1 và research acceptance|Phase 01.1 vẫn PARTIAL; không có full AV hoặc acceptance mới từ lệnh thực thi.|Không đóng các research gaps cũ hoặc gọi readiness là kết quả thực nghiệm.|

Các claims về trao đổi trên là source_type USER_DECISION/USER_CLARIFICATION, locator lời nhắn trong chat cùng ngày; đây là verified wording/intent trong phạm vi diễn đạt, không verified staffing hay measured outcomes.

## Gói đã chuẩn bị

- [Hướng dẫn người đọc và biểu mẫu trống](reader-guide.md): giải thích vai trò, nhận xét bằng chữ và cách làm việc độc lập. Không có dữ liệu hoặc review giả.
- [Inputs hiệu chuẩn](calibration-inputs.json): tám fixtures cũ, giữ nguyên evidence/target_claim và ghi nguồn/hash. Bao phủ sáu criteria chính C03/C07/C09/C22/C23/C27, thêm C26 và C13 để phân biệt thiếu modality và UNKNOWN/N/A. Đây chỉ là subset đề xuất; chưa thực hiện coding hoặc hiệu chuẩn readers mới.

Khi staffing được xác nhận, coordinator gửi riêng guide và calibration inputs cho từng người; không gửi report cũ chứa đáp án hoặc ý đồ hypotheses. Chưa gửi gì ra ngoài trong task này. Người dùng có thể chuyển gói sau khi xác định người đọc. Raw notes của hai người phải tách trước khi đối chiếu.

Theo v2, trước generation cần xác nhận: hai người đều là người lớn, ít nhất một người có năng lực biên tập spoken English, cả hai có thể dành tối đa khoảng hai giờ active effort và đọc độc lập; quyền nguồn và cap của công cụ thực dùng cũng phải đáp ứng. Không cần tên thật, CV, mẫu giọng hoặc file thu âm. Tự khai năng lực chỉ là self-report, không chứng chỉ được xác minh.

**Giới hạn:** readiness do coordinator chuẩn bị và tự kiểm; chưa có independent reviewer execution, calibration mới, adult feedback, original stimuli, pilot hoặc production. Không có model/human efficacy claim. Khi có thêm quyết định, ghi addendum hoặc trạng thái mới; không sửa proposal v2 và các receipts cũ.
