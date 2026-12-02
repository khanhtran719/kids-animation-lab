**Verdict: QA01–QA03 đã được giải quyết trong văn bản sửa được cung cấp. Scope/intake mới đủ rõ để tiếp nhận mẫu đầu tiên trong Phase01.1. Toàn phase vẫn PARTIAL; chưa có căn cứ xác nhận execution readiness, nghiệm thu hoặc quyền chạy Phase01.2.**

### Phạm vi độc lập

Tôi chỉ đánh giá nội dung packet trong yêu cầu, đối chiếu trực tiếp proposal/acceptance đã sửa và scope/intake bổ sung. Prior QA và reconciliation là bối cảnh, không phải thẩm quyền quyết định kết quả này.

Không dùng công cụ, mở liên kết, đọc tệp ngoài packet hoặc thực hiện kiểm tra. Hash, ngày, baseline, số executions và receipts là metadata được cung cấp; tôi không xác nhận chúng, preservation, corpus, calibration, nguồn ngoài hoặc actual execution. Hai handover cũ có thể tiếp tục được lưu nguyên như hồ sơ lịch sử; kết quả này nên được ghi bổ sung.

### QA01–QA03

| Finding | Kết quả | Section và nhận định độc lập |
|---|---|---|
| **QA01 — Staffing conflict** | **RESOLVED_IN_TEXT** | Proposal, **“Protocol contract phải khóa trước execution”** và **“Resource và ownership đề xuất”** cùng yêu cầu **một author, hai adult readers độc lập cho001–004**, ít nhất một reader có năng lực English khi kiểm language. Rule “readable” vẫn cần cả hai xác định cùng agent/action/consequence; disagreement dẫn tới INCONCLUSIVE/revise. Không còn phương án một reviewer được trình bày là đủ cho protocol này. Availability, expertise và re-estimate vẫn thiếu, nhưng được ghi rõ; đó là điều kiện execution còn mở, không còn mâu thuẫn staffing. |
| **QA02 — Attribution vượt evidence QA** | **RESOLVED_IN_TEXT** | Acceptance, **“Attribution sau QA02”** quy định bảng gates/inventory là coordinator checked/reported nếu không nêu review độc lập. Đồng thời giới hạn P011-FINAL ở nội dung packet và loại hash, full framework/dossiers, execution history khỏi phạm vi xác nhận. Vì vậy G1 PASS và **“Completed scope”** được hiểu là assessment/report của coordinator, không phải kết quả tôi xác minh độc lập. Các claim thực chất ấy vẫn chưa được kiểm ở đây; sửa attribution không làm chúng thành verified. |
| **QA03 — Text-only và prerequisites AV** | **RESOLVED_IN_TEXT** | Proposal, **“Nhánh text-only005/004/002”** yêu cầu mapping criterion IDs và calibration bổ sung bằng fixtures text với đúng readers trước chạy. **“Nhánh phụ thuộc AV gồm006 và modality claims trong001”** yêu cầu đúng modality, version, locators và AV coding calibration. Văn bản nói rõ AV closure không chặn câu hỏi thuần văn bản, nhưng text-only không đóng full cohort/19criteria hoặc Phase01.1. Bước0 trong bảng thứ tự cần được đọc cùng các điều kiện nhánh cụ thể này. Không còn miễn prerequisite ngầm hoặc bắt mọi text comparison phải chờ toàn bộ AV closure. |

Kết quả trên chỉ đóng **sửa đổi nội dung QA01–QA03**. **CR05 vẫn PARTIAL** về execution readiness: stimuli, readers thực tế, cap được duyệt và việc chạy chưa được cung cấp. Tôi không tái đánh giá CR01–CR04/CR06 ngoài các phần xuất hiện trong packet này.

### Scope/intake mới

| Câu hỏi | Kết quả | Section, lý do và giới hạn |
|---|---|---|
| **Observer provenance** | **RESOLVED_IN_TEXT** | Intake, **“Cách lab tiếp nhận và phân loại”** yêu cầu ID, alias, source/version, coverage, locator, modality và access/rights; tách rõ người dùng quan sát, coordinator tiếp cận và reviewer tiếp cận. FULL_AV_OBSERVED chỉ thuộc observer/version/coverage tương ứng. Scope, **“Các quyết định và evidence”** cũng không gọi một observer là independent corroboration. Chưa có submission để kiểm việc áp dụng. |
| **SUPPORTED so với VERIFIED** | **RESOLVED_IN_TEXT** | Intake, hàng **“Notes của người dùng”** giữ `HUMAN_OBSERVATION_NOTES`, reported modality và giới hạn claim SUPPORTED theo notes đủ rõ; không biến notes thành transcript hoặc model observation. Đoạn sau bảng phân biệt xác nhận nội dung file với xác nhận sự kiện ngoài file, và gắn evidence class theo từng claim. Khi nhận notes, cần giữ cách diễn đạt “theo observer…” để giới hạn này không mất khi trích riêng. |
| **Usability của mẫu đầu tiên** | **RESOLVED_IN_TEXT** | Intake, **đoạn mở đầu**, **“Mẫu tối giản để gửi trong chat”** và **“Bắt đầu và mở rộng có điều kiện”** cho phép bắt đầu bằng một đoạn ngắn, không đòi đủ30criteria hoặc bốn tập. UNKNOWN và locator chưa kiểm được phép để trống. Các tác phẩm chỉ là backlog gợi ý, có nguồn thay thế và khuyến khích trường hợp không hiệu quả/đa nghĩa. Đây là đánh giá tính dễ dùng của văn bản; chưa có bằng chứng người dùng đã sử dụng thành công mẫu này. |
| **Audience decision so với empirical suitability** | **RESOLVED_IN_TEXT** | Scope, **“Các quyết định và evidence”** ghi5–7 tuổi, hiểu English sinh hoạt là quyết định phạm vi từ người dùng; không suy native-English, vocabulary threshold hoặc efficacy. Đoạn **“Nhóm tuổi là lựa chọn thiết kế đã chốt…”** giữ suitability là HYPOTHESIS/UNKNOWN. Proposal cũ ghi audience “đề xuất/HYPOTHESIS” là trạng thái lịch sử; khi tích hợp tiếp phải dùng quyết định mới trong scope. Không cần sửa lại hồ sơ lưu trữ. |
| **Cap và attribution của execution** | **PARTIAL** | Scope, **“Phạm vi và cap mới”** phân biệt3completed executions,5attempts, timeout, packet limit và output request; tách sandbox failures khỏi reviewer coding/usage bằng0, đồng thời không tái dùng cap cũ. Cấu trúc giới hạn rõ. Tuy nhiên, việc điều chỉnh cap trước retry, số lần thực hiện, quyền cần thiết và compliance chỉ được thuật lại trong packet; không được tôi xác nhận. |
| **Phase và authorization boundaries** | **RESOLVED_IN_TEXT** | Scope, **đoạn mở đầu** và **Owner** xác định đây là continuation Phase01.1, không acceptance hoặc Phase01.2. Proposal giữ **NOT STARTED / NOT AUTHORIZED BY THIS DOCUMENT**; intake kết thúc bằng ranh giới research intake. Lời người dùng “tiếp tục” và đề nghị cung cấp mẫu không bị diễn giải thành quyền production, child study hoặc chạy experiments. |
| **Modality và corpus updates** | **RESOLVED_IN_TEXT** | Intake, **bảng phân loại evidence** không suy motion từ stills, prosody từ transcript hoặc AV alignment từ ảnh/audio rời; cũng chưa hứa xử lý được media trước khi thử. Quy trình addendum chỉ cập nhật câu hỏi mà mẫu hỗ trợ, giữ synopsis gốc và corpus counts khi chưa có mẫu. Không có căn cứ trong packet để nâng corpus/AV status hiện tại. |

### Findings mới và kết luận bàn giao

**Không phát hiện finding nội dung mới cần mở trong phạm vi packet.** Những thiếu hụt về mẫu thực, readers, calibration, cap thực thi và empirical suitability đã được công khai; chúng tiếp tục giới hạn kết luận, không nên được chuyển thành “đã giải quyết” chỉ vì biểu mẫu tiếp nhận đã rõ.

Bước tiếp theo phù hợp là nhận một submission tự nguyện rồi xác định **ai thực sự tiếp cận modality nào, đúng version/coverage nào**, trước khi cập nhật claim. Chưa có mẫu thì chưa có kết quả observation mới.

**Review này hoàn tất toàn bộ câu hỏi được giao.** Coordinator có thể tích hợp đánh giá theo hình thức addendum; không cần viết lại historical receipts. Đây là kết luận về nội dung và ranh giới bằng chứng, không phải chứng nhận package, execution readiness hay phê duyệt chuyển phase.