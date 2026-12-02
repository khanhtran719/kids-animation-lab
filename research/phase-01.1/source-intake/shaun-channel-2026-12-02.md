# Tiếp nhận kênh Shaun the Sheep — mẫu hình ảnh bổ sung

Ngày kiểm: 02/12/2026 ICT. Baseline trước thao tác `0a2f334ce897a55146adc9cd117b04f00c91415b`; working tree sạch. Người dùng cung cấp [kênh @ShauntheSheepOfficial](https://www.youtube.com/@ShauntheSheepOfficial) trong chat làm nguồn cho Phase01.1. Không phải video do người dùng sản xuất; việc đưa link không chuyển quyền sao chép/tái sử dụng IP.

Mẫu chọn: [Baa-gherita Pizza | Shaun the Sheep Season 6 (Clip)](https://www.youtube.com/watch?v=nEbcZtoZNR8), liên quan **CASE-005**, không thêm một deep episode mới. Lý do: cùng upload đã được ghi ở AV02, có thể nối evidence mới vào baseline; câu hỏi về props, coordination và escalation có liên quan. Upload tự ghi **Clip**; hashtag FullEpisodes ở mô tả không biến nó thành tập đầy đủ. Trình phát Chrome hiện tổng **2:16**; đây là duration UI, không thời gian coordinator đã xem/nghe liên tục.

## Access mới và sự khác biệt với probe lịch sử

Web open kênh chỉ trả boilerplate; search lấy được tên/upload synopsis. Browser Chrome mở kênh, thấy tên/handle và verified badge, rồi mở đúng watch URL ở trên. Trình phát hiển thị timeline, có thể pause/seek và trả screenshots. Đây là evidence mới qua Chrome; không sửa kết quả AV02 lịch sử vốn chưa tiếp cận được frames có ích từ embedded player.

Một lần CUA khởi tạo trả kernel-reset/no execution, retry setup thành công. Không đồng nghĩa một playback thất bại mới. Không lấy account/sidebar/recommendation metadata làm research evidence; không lưu raw browser state hoặc screenshots đầy đủ chứa UI cá nhân vào repository. Không download video/transcript, đổi account settings, cài tools, mua nguồn hoặc giao reviewer mới.

**Observer:** coordinator qua CUA screenshots và UI. **Observation scope thực:** VISUAL_ONLY cho bốn khung hình rời, METADATA_ONLY cho title/channel/duration. Không nhận audio, không quan sát continuous motion và không quan sát cả clip. Player có nút âm lượng không chứng minh model đã nghe. UI nói không có phụ đề không chứng minh clip không có dialogue hoặc narration.

## Observation records và giới hạn claim

Timestamps dưới đây là số giây hiển thị trên player/screenshot, không frame-accurate timecode. Screenshots đã được xem trong conversation; không tạo screenshot hash hoặc execution receipt không tồn tại. Không phải independent coding.

|ID / locator|Observed evidence|Class và phạm vi|Interpretation / alternative / giới hạn|
|---|---|---|---|
|SH-M01 — channel header, watch title và player|Tên/handle kênh khớp URL người dùng; UI hiển thị verified badge. Watch title ghi Clip; duration2:16.|VERIFIED về các trường UI tại thời điểm kiểm; METADATA_ONLY.|Không xác minh corporate ownership/legal rights từ badge; không claim watch-time hoặc toàn bộ tập.|
|SH-V01 — [00:06](https://www.youtube.com/watch?v=nEbcZtoZNR8&t=6s)|Một nhân vật người bên trong xe màu xanh, nhìn qua vùng kính xe.|VERIFIED cho hình tại frame; VISUAL_ONLY.|Chưa xác định quan hệ với nhân vật khác, mục tiêu, cảm xúc hoặc sự kiện trước/sau.|
|SH-V02 — [00:30](https://www.youtube.com/watch?v=nEbcZtoZNR8&t=30s)|Hai nhân vật cừu kích thước khác nhau cạnh hàng cây; mắt quay về các hướng khác nhau.|VERIFIED cho bố trí/pose tại frame; VISUAL_ONLY.|Không suy một exchange, intention, chemistry hoặc gag timing từ tư thế. Một text-read ngay sau seek còn hiện0:25; screenshot sau đó hiện0:30. Locator dùng số trên screenshot đã quan sát, không số dự kiến của thao tác.|
|SH-V03 — [01:00](https://www.youtube.com/watch?v=nEbcZtoZNR8&t=60s)|Một nhân vật cừu cạnh prop dạng máy giặt cửa trước; một thùng màu vàng ở bên trái và ống đen ở gần prop.|VERIFIED cho vật thể nhìn thấy; VISUAL_ONLY.|Viewport tại frame bị cắt một phần phía trên. Không suy cơ chế bên trong, chức năng thực tế hoặc nội dung thùng từ frame này.|
|SH-V04 — [01:30](https://www.youtube.com/watch?v=nEbcZtoZNR8&t=90s)|Một cừu đeo kính bảo hộ và mũ, cầm đầu vòi kim loại nối ống; phía sau một cừu cầm thanh dài ở phía trên prop dạng máy giặt, có vật/chất màu đỏ trên bề mặt.|VERIFIED cho pose, props và vị trí tại frame; VISUAL_ONLY.|Chưa xác minh vòi đang phun gì, vật màu đỏ là gì, chất được chuyển bằng cách nào hoặc kết quả hành động. Không biến vật liệu nhìn thấy thành measured production cost.|

## Coding hẹp theo framework

- **C08/C25:** frames hỗ trợ mô tả bố trí/pose cụ thể ở trên. Khả năng truyền đạt thông tin hoặc ý định qua sequence **UNKNOWN**; chưa nâng whole criterion thành validated.
- **C18:** frame01:30 hỗ trợ candidate production demands gồm nhiều nhân vật, tay–đạo cụ, vòi/ống và không gian nhiều lớp (**SUPPORTED**, inference từ SH-V04). Chuyển động/contact/deformation thực thi, giá thành và khả năng Papercraft tái hiện **UNKNOWN**.
- **C10/C21/C26:** hiệu quả hài, timing và vai trò nhạc/SFX **UNKNOWN**; không dùng montage screenshots thay full observation.
- **C27:** props dạng thiết bị gia dụng và dụng cụ là điểm cần người quan sát kiểm context/hành động/khả năng bắt chước. Đây là **HYPOTHESIS về câu hỏi rủi ro**, không kết luận clip nguy hiểm, an toàn hoặc có hành động cụ thể chưa thấy. Safety clearance **UNKNOWN**.
- **C03/C06/C07:** description của publisher vẫn chỉ là synopsis support như baseline; những frames rời không tự kiểm chứng causal chain hoặc demand escalation.

Không sửa historical corpus-index/matrix hoặc 52/360 partial support và308UNKNOWN đã freeze. Addendum này bổ sung evidence theo observation IDs, chưa có claim-level remapping hay reviewer độc lập. Full deep AV count vẫn **0**; Phase01.1 vẫn PARTIAL.

## Phần hỗ trợ cần tiếp theo

Nguồn đã có; không cần người dùng chọn lại kênh. Với **chính clip2:16 này**, người dùng có thể xem/nghe và ghi notes theo [mẫu intake](../follow-up/evidence-intake.md), bắt đầu ở đoạn **00:30–01:30**: hành động liên tục nào nối các khung hình, âm thanh nào có vai trò, và nhận xét riêng của người quan sát. Không gợi sẵn âm nhạc hoặc hiệu ứng “phải có”; phần không chắc ghi UNKNOWN. Notes được ghi HUMAN_OBSERVATION_NOTES với reported coverage; không giả model đã nghe.

Một đoạn giúp kiểm quy trình tiếp nhận; chưa đủ kết luận whole episode hoặc cả series. Nội dung có lời và natural English cần mẫu phù hợp riêng; chưa dùng clip này làm evidence cho language performance khi chưa nghe.

## Scope/resource và bảo toàn

Vòng tiếp nhận này chỉ có hai web calls (một open và một call gồm hai queries), một browser source session và bốn frame observations; không reviewer executions, không new market panel, không audio access. Không giả số token/billing hoặc active labor đã đo. Không chỉnh Phase00/00.1, frozen framework, corpus baseline, package follow-up1 hay upstream repositories. Tệp này nằm ngoài manifest follow-up1 và không thay checksum snapshot cũ. Static link/whitespace/changed-path checks do coordinator thực hiện trước local commit; không independent certification.
