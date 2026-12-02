# Market data validation — Phase 00.1

Ngày kiểm tra: **02/12/2026, Asia/Ho_Chi_Minh**. Baseline: [market research](../phase-00/global-market-research.md), [41 dòng gốc](../phase-00/competitor-dataset.csv), [source register](../phase-00/source-register.md). Báo cáo này bổ sung, không sửa snapshot gốc.

## Kết quả và mức chứng cứ

|Kết luận|Loại|Nguồn và reasoning|
|---|---|---|
|Có 41 bản ghi, 40 locator, 24 subscriber snapshots, 16 bộ ba counter|VERIFIED|Parse CSV; đây là độ phủ dữ liệu, không phải 41 channel identities đã xác thực hoàn toàn.|
|Tất cả 40 locator và trang publisher Molang đã được thử truy cập|VERIFIED|[Access log](evidence/web-access-log.json); nhiều kết quả chỉ là title/footer được cache hoặc lỗi fetch. HTTP truy cập được không xác minh chủ sở hữu.|
|Molang có locator publisher dẫn tới `@MolangCartoon`|SUPPORTED|[Publisher](https://shop.molang.com/blogs/news/discover-molang-youtube-channels); lượt fetch channel bị giới hạn kích thước. Không lấy được counter trực tiếp.|
|Dữ liệu market gap, recent comparable performance, retention, revenue|UNKNOWN|Không có panel video đồng nhất hay Analytics; không suy từ subscriber/lifetime totals.|
|Mẫu hiện tại là cohort independent creators|REJECTED|Nhiều thương hiệu/IP, broadcaster, catalog và channel cùng IP; quy mô subscriber nhỏ không chứng minh studio mới/solo.|

[Bảng kiểm tra 41 dòng](market-channel-validation.csv) giữ số gốc, URL, kết quả truy cập, quan sát số mới khi đủ rõ, ngày nguồn và giới hạn. Trường trống nghĩa là không xác minh được, không phải 0. `SUPPORTED` cho số mới chỉ có nghĩa trang aggregator đã hiển thị số đó; số thực hiện tại trên YouTube vẫn chưa được kiểm toán độc lập.

Phân bố locator check: **22 title-only**, **17 không có title sử dụng được/fetch bị giới hạn**, **1 generic page title**, **1 Molang publisher-link**. Đây là access status, không phải kết luận17 URL hỏng hoặc22 kênh đã được xác thực ownership. Cả24 numeric-source baselines đã được mở lại; không phải tất cả24 counter lịch sử được tái hiện.

## Số liệu tái thu thập

Các số dưới đây là quan sát mới từ **nguồn thứ cấp**. Ngày truy cập chung là 02/12/2026; ngày trong bảng do nguồn công bố. Không dùng chênh lệch với Phase 00 làm tốc độ tăng trưởng: cùng URL có thể trả cache khác ngày, subscriber được làm tròn, video có thể bị xóa hoặc đổi visibility.

|Kênh|Ngày nguồn|Subscriber|Views|Videos|Nguồn|
|---|---|---:|---:|---:|---|
|Bluey|01/12/2026|15.100.000|12.137.082.812|1.856|[vidIQ](https://vidiq.com/youtube-stats/channel/%40blueyofficialchannel/about/)|
|Peppa Pig|01/12/2026|45.100.000|36.561.069.721|5.933|[vidIQ](https://vidiq.com/youtube-stats/channel/%40peppapigofficial/about/)|
|Shaun the Sheep|01/12/2026|14.000.000|8.166.438.157|1.712|[vidIQ](https://vidiq.com/youtube-stats/channel/%40shaunthesheepofficial/about/)|
|Octonauts|02/12/2026|2.110.000|2.509.342.276|1.983|[vidIQ](https://vidiq.com/youtube-stats/channel/%40octonauts/about/)|
|Pinkfong|01/12/2026|85.500.000|58.591.573.669|4.041|[vidIQ](https://vidiq.com/youtube-stats/channel/%40pinkfong/about/)|
|Booba|29/11/2026|6.270.000|3.807.966.278|1.424|[vidIQ](https://vidiq.com/youtube-stats/channel/%40booba/about/)|
|Paper Girls|Không rõ ngày đo|203.000|96.932.851|797|[YouStatz](https://youstatz.com/channel/thepapergirlsshow)|
|Baby Shark Official|01/12/2026|15.900.000|10.944.234.706|2.481|[ViewGoblin](https://viewgoblin.com/channels/babyshark)|
|Booba Cartoon|01/12/2026|2.680.000|1.502.502.803|1.042|[TubeLeader](https://www.tubeleader.com/youtube-channel/booba_cartoon)|

Các snapshot Kiri and Lou, Tumble Leaf và Bing không tái hiện được đầy đủ counter trong lần kiểm tra này. Không xóa lịch sử hoặc gắn nhãn số cũ sai chỉ vì không truy xuất lại được. Little Baby Bum có mâu thuẫn nội bộ 41,7M/41,6M trên cùng nguồn; views và video count chỉ thuộc tập video được theo dõi, không phải lifetime. Peekaboo cũng ghi rõ subset; không đưa subset vào mẫu tổng kênh. [Little Baby Bum](https://subsrank.com/channel/UCKAqou7V9FAWXpZd9xtOg3Q), [Peekaboo](https://subsrank.com/channel/UCxlJ45KjG4XVcQ_hd8j227A).

## Danh tính, ownership và khả năng so sánh

Danh tính có ba tầng: tên trang phù hợp; publisher liên kết đúng channel; pháp nhân/quyền phân phối hiện hành. Đa số lượt YouTube chỉ hỗ trợ tầng đầu, một số bị chặn hoàn toàn. K10 trả tên **Daniel Tiger’s Neighbourhood – Scholastic**: không nên ghi đây là kênh PBS chỉ vì nội dung dựa trên IP được PBS giới thiệu. Canonical channel IDs của toàn bộ 41 dòng chưa được publisher-crosslink đồng nhất.

Trong cohort, K05/K40 là hai kênh Pocoyo; K36/K39 cùng hệ Pinkfong/Baby Shark; K37/K41 cùng Booba. Đây là ba cặp liên quan ở cấp IP, không phải ba cặp studio độc lập. Netflix Jr. là catalog nhiều IP; StorylineOnline và Steve and Maggie là format liền kề; Simon’s Cat là comparator gia đình, không tự xác nhận Made for Kids. Không gộp các dòng này thành 41 doanh nghiệp, thị phần hay xác suất thành công của creator mới. Ownership cuối cùng của từng doanh nghiệp chưa được thẩm định pháp lý.

Bốn kênh nhỏ hơn trong baseline đều gắn với sản phẩm đã được sản xuất chuyên nghiệp. Không có cohort mới/solo được xác minh trong Phase 00.1. Phân loại làm việc trong CSV là **HYPOTHESIS**, trừ quan hệ IP hoặc publisher được nguồn trực tiếp hỗ trợ; tuyệt đối không phân loại independent chỉ từ lượng sub.

## Kiểm tra phương pháp

Trung vị sáu tỷ lệ `lifetime_public_views / public_video_count` tính lại là **5.481.250,9154524**, làm tròn **5.481.251**: **VERIFIED về số học**. Baseline đã ghi đúng giới hạn. Đây không phải median views của video, kỳ vọng cho tập mới, unique viewers hay retention. Không cộng thêm các aggregator vào phép tính để làm mẫu trông lớn hơn.

Các tín hiệu US/UK/Australia cho thấy môi trường sử dụng media và rủi ro nền tảng; chúng không đo demand cho ngách paper animation tiếng Anh 5–7. Ofcom 96% thuộc mẫu UK 8–14, không phải mẫu pilot. Canada/EFL vẫn thiếu demand evidence có thể đối chiếu. [Common Sense](https://about.commonsensemedia.org/research/reports/2025-common-sense-census-media-use-kids-zero-eight), [Ofcom](https://www.ofcom.org.uk/media-use-and-attitudes/online-habits/from-apps-to-ai-search-how-the-uk-goes-online-in-2025), [eSafety](https://www.esafety.gov.au/newsroom/media-releases/esafety-report-shows-widespread-underage-use-of-social-media-and-minimal-measures-to-prevent-kids-signing-up).

Các suy diễn phải chặn: supply thành demand; craft appearance thành khác biệt; tuổi IP/kênh thành tuổi người xem; quốc gia channel thành địa lý audience; số sub thành năng lực độc lập; total views thành doanh thu. Baseline phần lớn đã cảnh báo các lỗi này: đây là giới hạn giữ lại, không phải phát hiện tác giả đã tuyên bố tất cả điều trên.

## Phần cần đóng sau nghiệm thu

Panel nhỏ có mục tiêu tốt hơn việc cố đủ 41: xác minh publisher/channel ID, thời gian hoạt động, ownership/nguồn sản xuất; giữ cả kênh đăng ít hoặc ngừng đăng để tránh survivorship bias. Tách original long-form, Shorts, compilation/reupload; giữ lý do loại và dữ liệu thiếu. Chụp tối đa 10 upload đủ điều kiện mỗi kênh ở cùng ngày, bucket tuổi video 7–30/31–90 ngày, median trong bucket; chưa đủ 10 thì giữ số thực tế. Hai snapshot mới chỉ hỗ trợ thay đổi trong panel, không xác nhận thị trường toàn cầu. Quy mô và chi phí nghiên cứu tiếp theo phải nằm trong scope Phase 01 được người dùng chọn.
