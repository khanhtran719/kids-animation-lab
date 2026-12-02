# Execution notes — Round 02

Ngày 02/12/2026. Ba attempts C01/C02/C03 đầu đã kết thúc vì 429/connection interrupted; C01/C03 có thêm 502. Không có output hoặc usage. Runtime tự reconnect năm lần mỗi process; ba attempts protocol không có nghĩa chỉ ba HTTP requests. Quota có thể đã dùng; không biết billing. Wall-clock timestamps và monotonic elapsed khác nhau trong các attempts bị gián đoạn, không suy active labor.

Resume: retry C01 cùng exact frozen packet/model, một process mỗi lúc để kiểm khả năng dịch vụ; không thay creative conditions hoặc tăng cap. Nếu tiếp tục sáu author thành công và bốn reviews, tổng sẽ là 13 attempts, hết headroom cho targeted recheck. Không coi review thiếu là complete.

C02 trả paragraph strings có xuống dòng để tách lượt thoại. Parser nhập liệu ban đầu chỉ chấp nhận một dòng nên dừng trước khi tạo artifact; đã cho phép newline trong cùng Pxx và lưu nguyên văn. Không retry tác giả hoặc sửa một chữ để giải quyết vấn đề parser. Runtime output_tokens khác số token final-message không được cung cấp riêng; báo số runtime và soft request, không tự suy số token prose/reasoning.

Checkpoint first drafts: `git diff --cached --check` báo duy nhất một blank line cuối mỗi file trong ba reviewer-instructions đã freeze. Giữ nguyên bytes vì đang bind với review packets; không sửa instructions đang chạy để làm sạch whitespace. Kiểm scoped `core.whitespace=-blank-at-eof` PASS trước commit, không bỏ qua loại whitespace khác.
