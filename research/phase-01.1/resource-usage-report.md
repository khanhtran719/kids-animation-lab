# Resource usage — measured versus unknown

02/12/2026. Self-imposed cap trong execution plan, không monetary authorization. Không suy USD từ subscription, model name hoặc tokens. **Actual billing/cost và active hours: UNKNOWN.** Không mua dịch vụ/assets mới.

## Measured snapshot trước current-final QA

Sáu reviewer executions thành công: material1, original calibration2, targeted calibration2, creative1. Receipts cho tổng **178.160 input tokens**, gồm **14.336 cached** và **163.824 non-cached**; **9.537 output tokens**. Không cộng reasoning output lần nữa vì có thể là thành phần output. Không có execution nào trong sáu lượt vượt100k input tokens. Requested model identities không được runtime attest.

Current-final QA là lượt thứ7 tối đa trong plan, chỉ tính khi có completed event/process result. Số liệu sau execution được ghi riêng tại [final resource snapshot](resource-usage-final.json) và [receipts](reviews/execution-receipts.json); bảng sáu lượt ở đây là snapshot lịch sử, không tổng cuối. Main-session tokens, coordinator labor, failed/hidden request billing và cache pricing không có accounting đầy đủ.

## Operations và lỗi

Trong continuation sau handoff có **22 web operations** (open/find; không market restart):7 calls có output bị bỏ khỏi tool response,7 đọc lại,6 additional opens và2finds để đọc phần abstract. Chỉ nguồn thực có output được dùng làm evidence. Tổng successful/attempted operations trước handoff **UNKNOWN**; tool-reference counters không phải accounting. Vì vậy **không chứng nhận tổng research operations nằm trong60cap**. Dừng mở rộng nguồn; chỉ hoàn thiện synthesis/review từ evidence sẵn có. Đây là limitation/governance miss, không zero-cost hoặc tuân thủ cap đã được chứng minh.

AV:3probes thật từ phần trước,0full observation, không tải full works. Có nguồn metadata5:56 nhưng không đo playback. Không nhân count khi mở lại trang text. CLI cap:7successful invocations,≤15min/run,2environment failures tối đa; actual raw logs ngoài Git. Một sandbox initialization failure ở material đã ghi, retry thành công. Trong continuation có Python3.9 import error, oversized-packet assertion và thiếu input trước spawn; **không có reviewer process được gọi trong các lỗi chuẩn bị ấy**, nên không fake thread/usage receipts. Corpus generator cũng có parse-time error được sửa trước thành công.

Context: creative packet19.090characters; original calibration/full-role context và current-final input lengths nằm ở receipts khi available. Packet cap là quản lý input có chủ đích, không đảm bảo token billing cố định. Không so “rẻ hơn1,1million” thành saving USD; scope/provider/cache có thể khác.

## Đánh giá nguồn lực

Cap$165/37h lịch sử dành proposed experiments/calibration, không corpus approval; chưa sử dụng như cash budget. Tỷ lệ70/20/10 là định hướng, không timesheet đo. Phần còn thiếu AV/human expertise không có reliable estimate; chưa đủ forecast scale. Nếu tiếp tục cần đóng scope, access và reviewer availability trước budget mới. Không tự mở thêm agent/web loops để đạt quota.
