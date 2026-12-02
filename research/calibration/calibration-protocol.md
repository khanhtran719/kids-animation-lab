# Calibration protocol v0.2.0

Đóng băng framework và12 inputs trước hai reviewer runs. Hai executions nhận cùng packet; không đọc outputs của nhau hoặc expected labels của coordinator. Reviewer không phải tác giả framework. Assignment fresh-context và read-only, chỉ trả data. Không có ground truth từ majority vote.

Mỗi fixture yêu cầu code đúng **target claim**: criterion applicability, evidence class, phạm vi evidence cho claim, reasoning và correction. Giữ claim text cố định. Không chấm văn hay, không mở nguồn ngoài. Trong trường hợp ambiguous, nêu alternative. Synthetic inputs không được tính real corpus AV. English samples nhỏ không là pilot script.

Metric: số exact agreement/12 cho class và applicability; disagreements theo fixture; evidence-scope errors; unsupported conclusions; UNKNOWN/N/A errors; safety misses. Coordinator adjudicates dựa exact input và definition, công khai cả lỗi của framework. Không Cohen's kappa: purposive12 nhỏ, class imbalance, không random reliability population. Nếu definition đổi, freeze revision mới và hai reviewer recheck subset bị ảnh hưởng trong cap.

Pass hẹp: cả hai executions thực sự hoàn tất; không còn lỗi critical safety/scope chưa xử lý trong các cases đã recheck. Đây không xác nhận30 criteria đáng tin toàn diện, full audiovisual coding, expert child-safety review, hay EXP007 đầy đủ. Nếu hai execution thiếu thì PARTIAL/BLOCKED.
