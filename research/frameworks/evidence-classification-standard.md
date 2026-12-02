# Evidence classification standard v0.2.1

Ngày: 02/12/2026. Hai trục độc lập:

|Class|Quy tắc|
|---|---|
|VERIFIED|Claim hẹp được kiểm trực tiếp trong đúng source/scope (ví dụ exact transcript có hai lượt lời, hash đúng). Không suy toàn criterion hoặc audience outcome.|
|SUPPORTED|Nguồn phù hợp hỗ trợ claim nhưng là publisher account, inference có giới hạn hoặc corroboration chưa đủ trực tiếp. Synopsis support plot được mô tả.|
|HYPOTHESIS|Cơ chế/hiệu quả/khả năng chuyển giao có lý, cần phép thử; viết rõ điều bác bỏ.|
|UNKNOWN|Không đủ nguồn, modality, scope hoặc access để trả lời claim. Không đồng nghĩa không tồn tại.|
|REJECTED|Claim bị evidence phản bác, hoặc chính claim nói “đã chứng minh” trong khi evidence không thể chứng minh. Không reject technique chỉ vì thiếu dữ liệu.|

Scopes: FULL_AV_OBSERVED (quan sát toàn hình+âm thanh đúng version), PARTIAL_AV_OBSERVED (một đoạn đủ hai modality, có locator), VISUAL_ONLY, AUDIO_ONLY, TRANSCRIPT_ONLY, SYNOPSIS_ONLY, METADATA_ONLY, INACCESSIBLE. Với nguồn phụ trợ primary studies, production logs hoặc synthetic fixtures, ghi `source_type` riêng; không biến chúng thành đã xem phim.

`applicability`: APPLICABLE, N/A, UNDETERMINED. N/A chỉ khi câu hỏi không áp dụng theo mục tiêu/format và scope đủ để quyết định; chưa thấy educational content trong synopsis không đủ tự kết luận N/A cho cả tác phẩm. Safety của output trẻ em không N/A. Có thể criterion N/A nhưng claim “mọi entertainment phải có lesson” REJECTED. Class luôn phân loại **claim được ghi nguyên văn**, không đánh giá tốt/xấu tác phẩm.

Mỗi row: claim ID/text, criterion, source/episode ID, checked date, observation scope, locator, observed evidence, interpretation, alternative, class, applicability và limits. Nếu claim chứa wording + acting + outcome, tách thành ba claims. Thẩm định đầy đủ cần bằng chứng cho từng phần. Một label SUPPORTED cho summary không cho phép suy timing, vocal delivery, music hoặc camera.

Fictional fixtures chỉ đo reliability áp dụng definition lên input được cung cấp. Cột scope mô tả **loại evidence giả định được cung cấp trong fixture**, không là receipt quan sát media thật. Không dùng chúng để nâng corpus coverage.

## Làm rõ sau calibration

V0.2.1: phân biệt **claim nội dung chưa xác định** với **claim evidence đã đủ**. Không có audio: “nhạc làm tăng hồi hộp” = UNKNOWN; “transcript này chứng minh nhạc làm tăng hồi hộp” = REJECTED. Bác bỏ bằng chứng không bác bỏ việc âm nhạc thực tế có hiệu quả. Đây là clarification, không thay evidence classes.
