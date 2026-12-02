# Animation corpus validation — Phase 00.1

Ngày kiểm tra chung: **02/12/2026 ICT**. Nguồn: [corpus gốc](../phase-00/corpus-index.csv), [analysis gốc](../phase-00/animation-corpus-analysis.md), [patterns](../phase-00/narrative-pattern-catalog.md), [source register](../phase-00/source-register.md). [Bảng đối chiếu 30 dòng](corpus-validation.csv) ghi phạm vi truy cập từng hồ sơ.

## Phạm vi thực sự được kiểm tra

**VERIFIED:** 30 records = 12 Bluey, 14 Sarah & Duck, 4 Daniel Tiger; baseline là 26 synopsis + 4 metadata. Không có full audiovisual viewing trong baseline hoặc lượt validation này. Bốn Daniel Tiger là trang chương trình ghép hai truyện, nên đơn vị quan sát không đồng nhất với một truyện Bluey/Sarah & Duck. Không đổi số 30 thành 34 “tập đã phân tích”.

**SUPPORTED:** bốn trang PBS hiện cung cấp synopsis; có thể nâng phạm vi bốn dòng từ metadata lên synopsis trong bảng bổ sung. Không nâng thành video observation. Các official Bluey/Sarah & Duck summaries đã được đọc lại; một số tập nằm trên index chung. Trang có nút video/transcript không có nghĩa reviewer đã xem hoặc đọc toàn transcript. Không có timecode quan sát thật để báo cáo.

## Vấn đề 18 tiêu chí và đề xuất 30

**VERIFIED ở phạm vi gói được bàn giao:** `animation-corpus-analysis.md` chỉ có ba đoạn, đoạn cuối yêu cầu hai reviewers code “18 requested dimensions”; không định nghĩa 18 tên/mô tả. `narrative-pattern-catalog.md` có sáu patterns, `quality-rubric-proposal.md` có tám nhóm đánh giá đầu ra, `research-experiment-plan.md` có sáu experiments chính và một tùy chọn. Chúng không tạo thành bộ 18 tiêu chí corpus.

Danh sách 15 kết luận người dùng gửi trước đó khớp final recommendation, không phải rubric corpus. Năm file được chỉ đã được đọc lại và vẫn thiếu bảng định nghĩa trên đĩa. **Cập nhật 02/12/2026:** người dùng cung cấp sáu ảnh; ảnh 1–3 có đủ 18 tên và định nghĩa. Đã chép vào [khung Phase00.1](animation-corpus-analysis.md), ghim ảnh/hash trong [source manifest](evidence/corpus-criteria-sources.json). **VERIFIED:** đã tiếp nhận bộ18 từ nguồn người dùng; phần thiếu định nghĩa đã đóng. Không hồi tố rằng nó vốn có trong file Phase00 hoặc xác nhận độc lập lịch sử tác giả/phương pháp.

Ảnh6 đề xuất thêm12 tiêu chí; đó là nội dung đề xuất trong tài liệu, chưa là chỉ thị áp dụng30. Ảnh4–5 ghi The Missing Apple là ví dụ hư cấu: giữ ngoài corpus. Bộ18 nay cho phép lập [mapping sáu tác phẩm ×18 mục](corpus-18-criterion-mapping.csv) từ ghi chú synopsis đã có. Đây là phân tích **từng phần**, không full craft coding; không có lượt xem mới, score hay timecode. Full audiovisual analysis, calibration và child outcomes vẫn chưa được xác minh.

108 ô mapping gồm **13 SUPPORTED ở phần tình tiết**, **6 HYPOTHESIS về story promise** và **89 UNKNOWN**. Không ô nào được coi đã đánh giá toàn bộ tiêu chí. Sáu tác phẩm là Keepy Uppy, Camping, Library, The Pool, Bouncy Ball và Moon’s Exhibition; được chọn từ phần phân tích sâu đã có, không phải mẫu đại diện. Việc có định nghĩa giúp chỉ rõ chỗ thiếu evidence, không tự lấp các khoảng trống đó.

## Phân tích sâu hơn trong giới hạn synopsis

Các kết luận dưới đây đều **SUPPORTED về tình tiết được publisher mô tả**, không phải scoring craft hoặc chứng cứ trẻ hiểu phim. Mỗi nguồn chỉ được dùng để diễn giải cấu trúc, không sao chép kịch bản.

|Tác phẩm|Cơ chế có evidence|Phản chứng/giới hạn đối với pattern|Những gì vẫn UNKNOWN|
|---|---|---|---|
|[Bluey — Camping](https://www.bluey.tv/watch/season-1/camping/)|Quan hệ hình thành qua hoạt động chung dù khác ngôn ngữ; sự chia xa và gặp lại tạo chiều cảm xúc|Quiet resolution không đồng nghĩa xóa mất mát ngay trong vấn đề hiện tại; motif thời gian/quan hệ thuộc cấu trúc cụ thể của IP|Timing, diễn xuất, mật độ thoại, tác động cảm xúc và rewatch|
|[Bluey — Keepy Uppy](https://www.bluey.tv/watch/season-1/keepy-uppy/)|Luật trò chơi rõ, vật thể tạo chuỗi rắc rối|Kết cục vật thể ban đầu có thể mất; “repair” không bắt buộc khôi phục đồ vật y hệt|Chính xác gag, shot duration, âm thanh và số escalation quan sát được|
|[Bluey — Library](https://www.bluey.tv/watch/season-2/library/)|Hiểu nhầm vị thế ảnh hưởng trò chơi chung|Agency không đòi trẻ tự giải mọi vấn đề; lời giải thích của người lớn có vai trò|Mức didactic thực tế, nhịp phản ứng, độ rõ của từng beat|
|[Bluey — The Pool](https://www.bluey.tv/watch/season-1/the-pool/)|Thiếu chuẩn bị gây hệ quả cụ thể, người lớn hỗ trợ|Một nhân vật không nhất thiết tự sửa toàn bộ hệ quả; không áp một mẫu hero-solves-all|Cường độ hài, camera, lượng exposition, khả năng chuyển sang paper rig|
|[Sarah & Duck — Bouncy Ball](https://www.sarahandduck.com/watch/season-1/bouncy-ball/)|Đồ chơi có vấn đề dẫn tới tìm trợ giúp|Vật thể chưa đủ làm động cơ; support bên ngoài là lựa chọn kể chuyện hợp lệ|Mức tự chủ nhân vật, nhịp narrator–action, cơ chế gag chi tiết|
|[Sarah & Duck — Moon’s Exhibition](https://www.sarahandduck.com/watch/season-2/moons-exhibition/)|Thông tin hình ảnh giúp tìm đồ chơi|Visual clue chỉ hoạt động khi bố trí và thời gian cho phép nhận ra; synopsis không chứng minh staging|Thời điểm clue xuất hiện, khó/dễ inference, phản ứng người xem|
|[Daniel — Finds Something to Do/Royal Good Time](https://www.pbs.org/video/daniel-finds-something-to-dodaniels-royal-good-time-mvl8lp/)|Synopsis có hoạt động và giải pháp khi thiếu trò chơi như mong muốn|Learning theme là định vị curriculum, không phải mọi entertainment series đều cần lesson-first|Hai truyện tách biệt ra sao, repetition/song, nhịp và learning transfer|

Với các hồ sơ còn lại, CSV giữ premise/candidate function gốc, locator đã kiểm tra và mức synopsis; không bổ sung mục tiêu/climax/ending nếu nguồn không nói. Đây là kiểm tra đủ 30 records, chưa phải 30 bài phân tích audiovisual hoàn chỉnh.

## Kiểm tra sáu narrative patterns

|Pattern gốc|Kết luận sau audit|Cách sửa cách dùng|
|---|---|---|
|Visible goal|HYPOTHESIS về hiệu quả; SUPPORTED như kỹ thuật thường gặp|Kiểm cả desire và obstacle; không bắt đầu mọi tập bằng một món đồ.|
|Escalation with variation|HYPOTHESIS|Không biến thành tăng ồn/nhanh; nhiều attempt phải đổi nguyên nhân hoặc lựa chọn.|
|Small discovery|HYPOTHESIS|Discovery cần thay đổi quyết định; thông tin không phải tự thân payoff.|
|Perspective repair|HYPOTHESIS|Cho phép trợ giúp và hậu quả còn lại; tránh ép xin lỗi hoặc giáo huấn.|
|One clear physical rule|HYPOTHESIS|Thế giới fantasy có thể có quy tắc riêng; phải phân biệt physics thật và quy ước hư cấu.|
|Quiet resolution|HYPOTHESIS|Camping/Keepy Uppy phản bác cách hiểu “mọi mất mát phải được hoàn nguyên”; không bắt buộc quiet ở mọi ending.|

Goal, causal consequence, variation, perspective và earned resolution là công cụ sáng tác phổ biến. Tổ hợp character relationships, catchphrases, hình dáng, thế giới, chuỗi beat và payoff nhận diện của IP không phải template được phép sao chép. Không kết luận quyền sử dụng từ tính phổ biến của một pattern.

## Closure và ảnh hưởng

**REJECTED:** “30 tác phẩm đã xem”, “18 tiêu chí đã được code đầy đủ”, “patterns đã thành standard”, “rewatch/retention đã kiểm chứng”. Baseline không tự nhận các điều này; báo cáo bảo vệ ranh giới khi handoff.

Trước khi dùng corpus để chọn series hoặc chuẩn hóa style, cần: khóa version bộ18 đã nhận và calibrate cách code; full viewing hợp pháp các đối thủ sát nhất; timestamp và scope (video/audio/transcript) thực; hai người code độc lập, giữ bất đồng; mẫu gồm visual comedy, paper/craft, English stories và trường hợp không phù hợp pattern. Có thể học có giới hạn với ít hồ sơ chất lượng trước, nhưng mục tiêu “30 complete works” gốc vẫn **chưa hoàn thành**, không được đóng bằng đủ số dòng CSV hoặc đủ108 ô mapping.
