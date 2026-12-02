# Bàn giao vòng truyện ngắn 01

Ngày kiểm: 02/12/2026 ICT. **PARTIAL — đã viết và sửa tám bản truyện; một review AI độc lập hoàn tất trên v1; chưa có review độc lập thứ hai hoặc recheck v2.** Người thật chưa review, người dùng chưa nghiệm thu. Đây là vòng biên tập văn bản được người dùng cho phép, không đóng Phase 01.1 hoặc toàn Phase 01.2.

## Đọc và gửi nhận xét

[Tám bản truyện hiện tại](stories-v2.md) gồm bốn truyện, mỗi truyện hai cách viết, dài 251–288 từ/bản. [Bản v1](stories-v1.md) giữ nguyên để đối chiếu. Các truyện là hư cấu do coordinator viết, không được thêm vào corpus phim thật.

|Truyện|Mã|Tình huống|
|---|---|---|
|The Hat in the Picture|S01, S06|Giữ chiếc mũ yêu thích trong tranh mà vẫn thấy khuôn mặt.|
|One More Cloud|S04, S07|Một bạn muốn dừng vẽ, một bạn muốn kéo dài thời gian ở bên nhau.|
|After You!|S02, S05|Cả hai cứ nhường nhau xem hộp cảnh trước, rồi tìm cách đổi lượt.|
|The Quiet Cheer|S03, S08|Một bạn vỗ tay quá sớm; hai bạn thỏa thuận khi nào và vỗ thế nào.|

Khi nhờ người đọc sau này, người dùng có thể gửi riêng [gói R1](human-reading/R1-reading-packet-v2.md) và [gói R2](human-reading/R2-reading-packet-v2.md). Mỗi file chứa đủ truyện và bốn câu hỏi đơn giản; không cần gửi cả thư mục research. Nhận xét bằng chữ, không cần voice hoặc thu âm. Hai gói có thứ tự khác nhau, không chứa điều kiện so sánh hoặc nhận xét AI. Chưa gửi cho ai, chưa thu phản hồi. Các gói không có hậu tố v2 là bản chuẩn bị trước sửa, không phải bản đọc hiện hành.

Đây là review biên tập thông thường sau sửa theo AI; không yêu cầu người đọc thực hiện calibration của protocol v2 cũ và không được báo cáo là human EXP002/004 đã chạy. Người có năng lực tiếng Anh góp ý cách nói; người đọc khác vẫn có thể góp ý logic/cảm nhận. Không suy phản ứng trẻ từ ý kiến người lớn.

## Review thực sự đã xảy ra

[Review nguyên văn P012-AI-ENGLISH](reviews/P012-AI-ENGLISH-v1.md) đánh giá cả tám văn bản v1, hoàn tất trong một CLI execution mới, có thread ID riêng và event `turn.completed`, exit 0. [Execution receipts](reviews/execution-receipts.json), attempt 5, ràng buộc SHA256 của packet và output. Packet không chứa author preference, mapping điều kiện hoặc peer output; execution được đặt ở thư mục tạm trống. Event stream chỉ xuất item types reasoning và agent_message, không có tool-use items. Đây là sự tách phiên thực tế, không phải coordinator tự viết review rồi gọi là độc lập; runtime vẫn có system/global context, không thể suy tổng input chỉ gồm packet.

P012-AI-STORY chưa có output review. Trong năm lượt khởi chạy, lượt 1 không khởi tạo được app-server do sandbox; lượt 2–4 nhận lỗi dịch vụ 429 và `turn.failed`; lượt 5 hoàn tất. Có **1/2 initial reviews dự kiến**, không có hai ý kiến để tính agreement, consensus hoặc đối chiếu bất đồng. Không coi failed launch là reviewer đã đọc truyện.

Requested model là gpt-6.1-sol, effort high; event stream không attested model thực tế, nên trường này UNKNOWN. Usage chỉ có ở lượt 5: input 31.005 tokens, output 7.556 tokens theo runtime. Output request 3.500 tokens là yêu cầu mềm, không được cưỡng chế; runtime output vượt con số ấy, không đồng nghĩa final prose có đúng 7.556 tokens. Tổng packet qua năm lượt là 78.459 ký tự, dưới cap 150.000; mỗi packet dưới 45.000; các lượt đều dưới timeout 900 giây. Billing và active labor UNKNOWN, không suy từ elapsed window hoặc số token. Raw events/stderr chỉ lưu tạm, không đưa vào repo.

## Findings và quyết định sửa

Nguồn nhận định dưới đây là review nguyên văn, các mục 1–3, kiểm ngày 02/12/2026; scope WRITTEN_TEXT_ONLY. Findings về clarity là **SUPPORTED** bằng wording và lý giải, không phải measured comprehension. Coordinator chịu trách nhiệm lựa chọn sửa và v2. [Revision log](revision-log.json) lưu từng đoạn trước/sau, phân biệt gợi ý reviewer và phần coordinator mở rộng.

|V1 / locator|Vấn đề và cách hiểu khác|Quyết định v2|Trạng thái|
|---|---|---|---|
|S07/P02, MAJOR|“Moved the blue pencil’s empty place” không xác định vật được di chuyển. Có thể muốn nói dịch hàng bút hoặc hộp.|Đổi thành Tess dịch hộp bút tới khoảng trống trong hàng bút; tác giả chọn đúng tín hiệu muốn thu dọn.|AUTHOR_REVISED; chưa independent recheck.|
|S06/P04, MINOR|“Table-height hat” không có điểm tựa không gian; có thể là giọng kể hài nhưng phải tự dựng thêm tư thế.|Chỉ nói hai bạn thoáng nhìn thấy nhau dưới vành mũ, bỏ chi tiết chiều cao bàn.|AUTHOR_REVISED; mất một nét bình luận hài để tăng rõ ràng.|
|S02 và S05/P03, P11, MINOR|Chưa “seen” chú nhím mâu thuẫn nghĩa đen với việc cùng sắp cảnh; có thể ngầm hiểu chưa xem qua lỗ.|Thu hẹp cả hai lần về nhìn qua lỗ hộp; áp dụng giống hệt trong hai bản.|AUTHOR_REVISED; shared-seed deviation công khai bên dưới.|
|S03 và S08/P05, MINOR|“Reached towards” chưa rõ là chạm ghế, chỉ ghế hay mời ngồi; P06 giúp suy ra.|Dùng “gestured towards Sol’s chair” trong cả hai bản.|AUTHOR_REVISED; không tự thêm ý rằng Sol chắc chắn muốn bỏ đi.|
|S06/P08; S01/P03, P05, P06; S06/P01|“It” có thể trỏ vào tay hoặc tranh; “the head/arm” máy móc ở vài chỗ.|Nêu rõ portrait; dùng possessive “their”. Một số thay đồng bộ trong S01 do coordinator tự mở rộng.|AUTHOR_REVISED; khác nguồn của từng sửa được ghi trong log.|
|S08/P12, semantic tradeoff|“May I do it again?” là xin phép nhảy lại, không chỉ biến thể lịch sự. Reviewer không gọi đây là lỗi ngữ pháp.|Nia tự nêu muốn thử lại và hỏi có thể vỗ to hơn; giữ việc thương lượng phản hồi.|AUTHOR_REVISED theo mục tiêu agency của tác giả; không claim thay đổi chắc chắn tốt hơn với trẻ.|

Không tự sửa các chỗ reviewer đã giải thích hợp lý: S04/P05 có câu làm rõ “we’re finished”; S04/P08 Milo thêm cánh không buộc Tess tiếp tục vẽ; S07/P08 có thể hiểu thuyền “tập làm mây” là tưởng tượng. Giữ lời rút gọn và lịch sự khi tự nhiên trong ngữ cảnh. Không có finding CRITICAL về an toàn văn bản trong review; đó là kết quả giới hạn của một lượt đọc, không phải safety clearance.

## Đánh giá lại so sánh sáng tác

|Cặp|Điều review hỗ trợ trên v1|Giới hạn quyết định|
|---|---|---|
|S01/S06|Lời giải và payoff thực sự khác: dịch mũ so với giữ vành bằng tay rồi đưa tay vào tranh.|Không cô lập được một “phương pháp sáng tác” chỉ từ hai truyện của cùng tác giả. Chưa chọn bản thắng hoặc series.|
|S04/S07|Cùng giữ quan hệ khi kết thúc buổi vẽ, nhưng một bản thêm nét cuối, bản kia dừng rõ và giữ trò tưởng tượng.|Sửa clarity ở S07 không chứng minh choice-led tốt hơn goal-led. Cần nhận xét người đọc về cả hai.|
|S02/S05|Cùng cơ chế đổi lượt; một bản dùng lịch sự/“After you” lặp nguyên văn, một bản nêu mong muốn/nhiệm vụ trực tiếp. Ra chỗ nắng so với chỉ ra ngoài cũng khác độ tường minh.|Không thể quy khác biệt chỉ về “thoại ngắn”. Giữ cả hai để đọc, không ép đồng nghĩa hoàn toàn hoặc lập bảng điểm giả.|
|S03/S08|Sắc thái thời điểm, trấn an và xin phép khác nhau dù action giống nhau.|V2 sửa chỗ xin phép nhưng chưa có independent verification rằng semantic/pragmatic equivalence đã đạt.|

Tất cả nhận định tương đối trên là SUPPORTED trong text review v1; superiority, humor outcome, expressive acting, tempo, diễn giọng và child comprehension vẫn UNKNOWN. V2 là phản hồi biên tập, chưa là một phép thử nhân quả.

## Addendum về phương pháp và resource

[Protocol](protocol.md), [inputs](inputs.md), [shared seeds](shared-drafts.json), [input freeze](input-freeze.json), [v1 freeze](story-freeze-v1.json), packets và output review giữ nguyên. Addendum này ghi những sai khác thực tế, không sửa protocol lịch sử cho khớp kết quả:

1. Chỉ hoàn tất một trong hai reviewer dự kiến. Hết cap năm launch attempts nên dừng phần review phụ thuộc; không mở lại budget hoặc lặp tới khi nhận đánh giá tốt.
2. Một lượt author revision tạo v2. Ba action blocks khác common seed ban đầu: B2/P03, P11 và D2/P05, áp dụng byte-identical trong từng cặp v2. **V2 vẫn có action equivalence trong từng cặp, nhưng không còn byte-identical với seed gốc.** Vì thế không báo v2 là execution đúng nguyên protocol chỉ đổi dialogue. V1 vẫn giữ invariant gốc. [V2 freeze](story-freeze-v2.json) ghi cả hai phép kiểm riêng.
3. S08/P12 có sửa pragmatic meaning có chủ ý. Không gọi tất cả sửa là polish không ảnh hưởng nội dung. Independent recheck v2 **NOT_RUN** do hết launch cap; review v1 không được tự chuyển thành review v2.
4. [Gói human v2](human-reading/packet-bindings-v2.json) chứa đúng raw sections v2, giữ ID trung tính và không kèm AI findings. Việc đã sửa theo AI là adaptation/selection bias khi phân tích feedback sau này; human review tới đây là biên tập tiếp nối, không phiên bản che nhãn hoàn hảo hoặc preregistered v2 experiment.

## Claims, bằng chứng và phần còn mở

Mỗi dòng kiểm ngày 02/12/2026. Không nâng nhận định vì các file nội bộ nhắc lại.

|Kết luận|Class|Source / locator và reasoning|Giới hạn|
|---|---|---|---|
|Đã có tám văn bản v2, mỗi bản 200–350 từ.|VERIFIED|stories-v2.md; story-freeze-v2.json/records; đếm từ và hash.|Là kiểm cấu trúc, không chất lượng.|
|Một phiên AI riêng đã hoàn tất review v1.|VERIFIED|execution-receipts.json/attempt 5; exact output SHA, thread ID, turn.completed và exit 0.|Không attested model; không có reviewer thứ hai.|
|S07/P02 v1 có vấn đề logic biểu đạt.|SUPPORTED|P012-AI-ENGLISH-v1.md/mục 2 và chính câu văn.|Lý giải biên tập, không observation trẻ.|
|V2 sửa những đoạn được nêu.|VERIFIED|revision-log.json và stories-v2.md đúng các locators.|Hiệu quả sửa là HYPOTHESIS; chưa independent recheck.|
|Cặp language v2 giữ nguyên action với seed ban đầu.|REJECTED|story-freeze-v2.json/changed_action_blocks: ba blocks khác seed, dù giống nhau trong cặp.|Không phủ nhận invariant của v1.|
|Phân khúc 5–7/hiểu English sinh hoạt đã được người dùng chọn.|VERIFIED về quyết định|protocol.md và chỉ dẫn chat 02/12/2026; USER_DECISION.|Suitability và comprehension UNKNOWN.|
|Không có text-safety finding CRITICAL trong review đã nhận.|VERIFIED về nội dung báo cáo|P012-AI-ENGLISH-v1.md/mở đầu và cuối mục 2.|An toàn của phim/render tương lai vẫn UNKNOWN.|
|Các mẫu không bê chuỗi pizza–máy móc–phế liệu/còi của clip tham khảo.|SUPPORTED|Coordinator đối chiếu raw stories với constraint protocol; bốn tình huống đã viết không có chuỗi này.|Không phải copyright/name clearance hay originality search.|
|Tám truyện chứng minh trẻ thích/hiểu, học được English hoặc sản xuất được pilot.|REJECTED về mức claim|Chỉ có written texts và một AI review; không AV/child/throughput observations.|Các outcome thực tế UNKNOWN.|
|Vòng dự kiến hai reviewer và recheck v2 đã hoàn tất.|REJECTED|Receipts: một completed; story task failed; cap đã hết.|Không đánh dấu toàn phase COMPLETE.|

Việc tiếp theo thuộc người dùng: đọc bản v2 và, khi thuận tiện, nhờ người thật góp ý bằng hai packet. Coordinator sau đó tích hợp phản hồi thật, giữ bất đồng và phạm vi từng người đọc. Phần review cốt truyện riêng và recheck v2 vẫn mở; không tự khởi động lại trong resource cap đã hết. Không có yêu cầu cấp voice, gửi thêm clip, chạy trẻ tham gia hoặc bắt đầu production.
