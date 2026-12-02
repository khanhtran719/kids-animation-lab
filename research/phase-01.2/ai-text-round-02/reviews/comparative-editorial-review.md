# First draft và edited — comparative disposition

Ngày 02/12/2026. [Raw review](raw/R02-COMPARE.json), [exact mapping](../evidence/comparative-mapping.json), [input freeze](../evidence/comparative-input-freeze.json), [scorecard](comparative-scorecard.csv), [derived summary](comparative-summary.json). Một execution riêng đọc đủ 12 sides; không edition mapping, prior scores/findings hoặc editorial rationale. Coordinator biết mapping. Che nhãn không ngăn suy bản sửa, không double-blind.

|Truyện / pair|Preference và confidence|Điều reviewer thấy / quyết định coordinator|
|---|---|---|
|C01 / T51|IDENTICAL, cao|P01–P17 byte-equivalent prose. T51-F01 MINOR: lettuce ngoài tầm ở P10, trong miệng ở P12, chưa kể lần ngoạm. Giữ nguyên: có thể xảy ra giữa beats; ghi yêu cầu nối action khi phân cảnh. Không gọi identical là improvement.|
|C02 / T62|EDITED X PREFERRED, vừa|P09 rõ lever chạm tin; P11 mặt để thoáng rõ hơn. T62-F01 MINOR mới ở X: “Just my back” không có action/lời phủ chăn ngay trước; Y có yêu cầu tự đủ hơn. **Giữ edited với trade-off**, câu này có thể đọc là chỉ dẫn chủ động ngắn của Bess. Không thêm cử chỉ hậu review, không báo mọi câu đều tốt hơn. T62-F02 về lever ở first là finding cũ được sửa trong X.|
|C03 / T26|IDENTICAL, cao|Setup curled/curling, basket trial và green wheel giữ nguyên; stream/leaf geometry cần staging. Không thêm physics hoặc Dad subplot để lấy điểm voice.|
|C04 / T17|IDENTICAL, cao|Clue/test/reuse và umbrella reveal giữ nguyên. Cup có thể chưa có tea; không có contradiction bắt buộc. Không biến preference về puzzle fair-play thành yêu cầu spoil reveal.|
|C05 / T38|EDITED Y PREFERRED, thấp|P07 “I’ll make you a river” thêm playful intent. Mất chỉ dẫn khoảng cách trực tiếp, nhưng P05/P10 vẫn cho vị trí; core experience không đổi. Giữ transition P11–P12 và scarf P13.|
|C06 / T94|EDITED Y PREFERRED, thấp|Chỉ P01 “One snowy afternoon” tự nhiên hơn khi mở cảnh. First không sai ngữ pháp nghiêm trọng; không nâng thành cải thiện cảm xúc/ending. Giữ toàn bộ action P02–P20.|

Tổng: **3 prefer edited / 3 identical / 0 prefer first / 0 mixed / 0 inconclusive**. Không major regression hoặc unresolved serious coherence được reviewer xác định; đây là SUPPORTED scoped judgment, không proof không còn lỗi. C02 còn minor regression/trade-off về ellipsis, không che bằng preferred verdict. Quyền, child suitability, render safety, timing, production cost vẫn UNKNOWN.

## Điểm riêng của comparative reader

Mọi profile A=100, K=90, coverage=90%; U/P UNKNOWN. First và edited có **cùng numeric profile trong từng cặp**: C01 S=76,6/90→85,11; C02 80/90→88,89; C03 83,4/90→92,67; C04 76,4/90→84,89; C05 83,4/90→92,67; C06 82,6/90→91,78. Điểm ordinal integer chưa phân giải những preference nhỏ; delta=0 không chứng minh equivalence.

Không so những điểm này với hai initial reviewers để tính hiệu quả biên tập. Đặc biệt C04 không trở thành “đã cải thiện qua biên tập” khi comparative reader chấm cao hơn, vì C04 **giữ nguyên**. Target first drafts chỉ dùng hai initial profiles đã freeze.

Schema deviation: reviewer dùng `status: SUPPORTED` cho các score integer thay `SCORED`. Raw giữ nguyên; derived calculator chỉ map tám integer statuses ấy sang SCORED, giữ U/P UNKNOWN và mọi số điểm. Không tự tạo missing scores. Hai agent-message chunks được nối exact theo events, giống quy trình hai initial reviews. Runtime usage được báo nguyên trạng, không suy số token toàn prose từ con số cuối của runtime.

Không sửa tác phẩm sau comparative; hash [edited candidates](../evidence/edited-candidates.json) vẫn khớp. Không sử dụng lượt recheck mới: ba lần service failure trước đã hết headroom trong tổng cap 13 attempts. Việc giữ text dựa trên minor trade-off có cách đọc hợp lệ, không dùng resource shortage để bỏ qua major finding. Nếu Red Team phát hiện material blocker cần sửa/recheck, phần phụ thuộc phải HOLD/PARTIAL.
