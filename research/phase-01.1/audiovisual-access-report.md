# Audiovisual access report

Kiểm 02/12/2026 ICT. Kết luận **PARTIAL**: chưa quan sát đầy đủ AV của bất kỳ tập nào. Web tool trả text; CUA trả DOM/accessibility và screenshots, không cung cấp audio waveform hay nội dung nghe được cho reviewer trong lượt này. Không suy rằng người dùng không thể phát video; giới hạn ở evidence runtime đã nhận.

|Probe / hướng|Nguồn và kết quả thực|Video/motion/audio/timecode/scene boundaries|Scope sử dụng|
|---|---|---|---|
|AV01 — Camping / emotional-social|[Publisher](https://www.bluey.tv/watch/season-1/camping/): đọc synopsis; CUA mở trang, reject cookies, click Play; screenshot thấy khung ảnh nhân vật, không có sequence được quan sát|Continuous motion: chưa xác nhận; audio: không nhận; timeline/scene boundaries: chưa xác định|SYNOPSIS_ONLY cho analysis; screenshot chỉ là still-page observation phụ, không audio hoặc full viewing.|
|AV02 — Baa-gherita / visual comedy|[Aardman](https://www.shaunthesheep.com/watch/baa-gherita/): sau cookie dismissal và click player, UI hiện embedded YouTube `nEbcZtoZNR8`, tên ghi **Season6 (Clip)**; timeline ban đầu0/0, không có captions|Một poster đã nhìn; player existence VERIFIED, clip duration/chuyển động/âm thanh chưa quan sát có ích; không có scene boundaries|SYNOPSIS_ONLY; không lấy poster làm evidence acting của tập.|
|AV03 — Something Fishy / material discovery|[Publisher](https://www.papergirls.com/) → official channel → [Episode1](https://www.youtube.com/watch?v=AKPZfdFZ73U). Channel ghi5:56; watch UI báo **Unable to play media**,0:00/0:00|Không continuous visual/audio; duration từ channel metadata, không đo playback; không timecodes thật|SYNOPSIS_ONLY + METADATA_ONLY của upload, không PARTIAL_AV.|

Ba probe khác direction đã chạy, không phải dự kiến. Không download video/transcript, không bypass, không dùng subscriber/counter của channel để mở lại market. Không lưu browser account/UI metadata hoặc toàn screenshots vào Git. Các notes trên là coordinator observation trong phiên, không independent playback receipt. Raw browser state chỉ ở conversation.

## Cách tiếp tục hợp pháp

Đối với Camping, Baa-gherita, Something Fishy và các case còn lại: người có quyền truy cập có thể cung cấp **observation notes** gồm episode/version, URL, duration, đoạn đã xem/nghe, timestamp thật, camera/action/response và audio phân loại riêng. Một notes form không tự trở thành direct observation của model; ghi observer/source type và review giới hạn.

Nếu cung cấp video sample hoặc transcript, phải xác nhận có quyền chia sẻ; sample chỉ cho PARTIAL_AV nếu runtime thực sự xử lý cả hai modality. Transcript cho wording, không timing biểu diễn/camera/music. Chưa yêu cầu tải nguyên tác phẩm. Không cần đổi license hay cài công cụ để lấp gap. Backlog ưu tiên:1 material action,1 visual gag,1 emotional exchange,1 curriculum contrast trước mở rộng đủ12–18 full works.

## Lỗi đo và vận hành

Một số preflight tool batches trước đó không xuất kết quả nên không thể chứng nhận nguồn đã đọc. Web route `web__run` trả404 trong lượt kiểm có output; đã chuyển sang search-service đang hoạt động. Những attempted requests bị mất output không được dùng làm evidence, cũng không gọi là zero-cost. Số request chính xác của đoạn preflight không có accounting đầy đủ; tài nguyên này ghi UNKNOWN riêng, không cộng thành successful views.
