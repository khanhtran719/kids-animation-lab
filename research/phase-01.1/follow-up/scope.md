# Phase 01.1 — vòng bổ sung 1

Ngày kiểm: 02/12/2026 ICT. Baseline `632f5332a338cd8d17e037865568e27db7e9cbb5`, working tree sạch khi bắt đầu. Người dùng yêu cầu tiếp tục Phase 01.1 và ngày 02/12 xác nhận nhóm nghiên cứu **5–7 tuổi, đã hiểu tiếng Anh trong sinh hoạt**, đồng thời đề nghị cung cấp hình ảnh, âm thanh và đánh giá.

Đây là continuation nghiên cứu, không nghiệm thu package cũ hay cho phép Phase 01.2. Giữ nguyên toàn bộ package ở baseline, kể cả 82 historical files và 7 frozen inputs. Chỉ bổ sung thư mục này và cập nhật entrypoint `docs/current-phase.md`; manifest cũ là snapshot của package cũ, không tự áp cho entrypoint mới. Không sửa upstream, tạo pilot, production workflow hoặc child study.

## Phạm vi và cap mới

- Hai executions độc lập đọc cùng 19 synthetic fixtures bổ sung, bao phủ IDs chưa có trong calibration cũ. Không thay definitions đã freeze, không lấp corpus bằng fixtures.
- Một execution QA riêng kiểm chính xác hai bản proposal/acceptance sửa sau P011-FINAL; có thể kiểm thêm scope/intake và kết quả calibration đã hòa giải. Không gửi raw logs, private paths hoặc toàn repository.
- Tối đa **3 completed reviewer executions**, tối đa **5 attempts** (hai lần khởi động đã bị sandbox chặn trước khi có thread/event và ba lần chạy có quyền cần thiết); mỗi execution timeout 900 giây. Packet ≤60.000 ký tự/run, tổng packet ≤180.000 ký tự. Output yêu cầu ≤5.000 tokens/run. Các giới hạn packet/count/timeout có thể kiểm trực tiếp; output là yêu cầu, không phải hard API limit. Measured usage ghi sau execution, không suy chi phí từ số chữ.
- Hai sandbox attempts lúc khởi động đều exit 1, event stream rỗng, lỗi khởi tạo app-server bị từ chối quyền. Cap attempts được điều chỉnh công khai từ 4 lên 5 trước retry; successful-execution cap vẫn 3. Không coi đây là reviewers đã coding hoặc measured token usage bằng zero; không có usage receipt. Retry dùng cơ chế escalation của môi trường, không đổi sandbox để né phê duyệt.
- Không dùng lại cap 7 executions đã hết của vòng cũ. Không mua dịch vụ. Billing/model identity và active labor chưa đo vẫn UNKNOWN. Nếu không đủ reviewer/access hoặc có finding đáng kể, bàn giao phần đã làm với limitation, không lặp đến khi đạt verdict đẹp.
- Không mở lại market. Không lặp ba probe AV đã thất bại khi chưa có nguồn mới; người dùng sẽ hỗ trợ evidence. Chưa nhận tư liệu thì không tạo observation hoặc timestamp giả.

## Các quyết định và evidence

|Claim|Class|Source / locator / reasoning|Giới hạn|
|---|---|---|---|
|Người dùng chọn 5–7 tuổi, hiểu tiếng Anh sinh hoạt|VERIFIED như quyết định phạm vi|Trả lời trực tiếp câu hỏi audience trong chat 02/12/2026; nội dung nguyên ý lưu trên|Không đồng nghĩa native-English, không loại trừ trẻ đa ngữ; không là evidence suitability, vocabulary threshold hay efficacy.|
|Người dùng đề nghị cung cấp hình/âm và đánh giá|VERIFIED như đề nghị hỗ trợ|Trả lời trực tiếp câu hỏi AV cùng ngày|Chưa có mẫu mới; quyền và modality thực nhận phải ghi theo từng mẫu.|
|Full AV corpus đã hoàn tất|REJECTED|Baseline acceptance và access report: 0 deep AV|Nhận notes hoặc stills không tự thay đổi trạng thái này.|

Nhóm tuổi là lựa chọn thiết kế đã chốt; hiệu quả với nhóm đó vẫn HYPOTHESIS/UNKNOWN tùy claim. Nhận xét của người lớn là observer interpretation, không child response data. Người dùng có thể vừa quan sát vừa đánh giá, nhưng chưa có second observer thì không gọi là independently corroborated.

Owner: coordinator tích hợp; người dùng cung cấp observation tự nguyện; hai reviewers chỉ coding; QA kiểm nội dung packet. [Mẫu tiếp nhận](evidence-intake.md) là bước phụ thuộc kế tiếp. Full phase verdict vẫn **PARTIAL**, human acceptance chưa được suy ra từ lệnh tiếp tục.
