# Cung cấp bằng chứng hình ảnh, âm thanh và quan sát

Ngày: 02/12/2026 ICT. Audience nghiên cứu đã chọn: **5–7 tuổi, hiểu tiếng Anh trong sinh hoạt**. Không mặc định native speaker hoặc chương trình học ngoại ngữ.

Bạn có thể bắt đầu với **một đoạn ngắn đủ thấy hành động và hệ quả**, kèm vài ảnh và phần âm thanh tương ứng nếu bạn có quyền chia sẻ. Không cần gửi nguyên tập hoặc điền đủ 30 tiêu chí. Phần không biết ghi UNKNOWN; mốc thời gian chưa kiểm thì để trống, không ước lượng thành timestamp thật.

## Mẫu tối giản để gửi trong chat

```text
Tên series / tập / phiên bản hoặc ngôn ngữ:
Nguồn URL / publisher; ngày bạn xem:
Bạn quan sát: cả tập hay đoạn từ … đến … (mốc trên video gốc):
Tệp/ảnh/âm thanh gửi kèm; mốc tương ứng trên video gốc:
Nguồn truy cập và quyền chia sẻ mẫu (nếu chưa rõ, ghi chưa rõ):

Quan sát hình ảnh: nhân vật làm gì, trước/sau thế nào?
Quan sát âm thanh: ai nói gì (paraphrase), nhạc/SFX/im lặng nào?
Nhận xét của bạn: chi tiết nào rõ/chưa rõ, vui/buồn hoặc đáng chú ý? Vì sao?
Cách hiểu khác / điều bạn chưa chắc:
```

Ví dụ diễn đạt chỉ là **mẫu biểu, không observation thật**: “Tại [mốc đã kiểm], nhân vật [hành động]; sau đó [hệ quả]. Tôi hiểu là [diễn giải], nhưng có thể là [cách khác].” Không cần cho điểm tổng hay tự gọi nhận xét là khách quan tuyệt đối. Nếu đã xem với kỳ vọng về concept của lab, ghi lại điều đó để nhận diện bias.

## Bắt đầu và mở rộng có điều kiện

1. **Material action:** dùng CASE-007 / Something Fishy nếu bạn truy cập được đúng episode, hoặc một đoạn tương đương có nguồn rõ. Câu hỏi là vật liệu thực sự thay lựa chọn/hệ quả hay chỉ tạo vẻ ngoài. Tên tác phẩm là backlog từ corpus cũ, chưa bảo đảm có cảnh folding hoặc mechanical action.
2. **Visual gag:** CASE-005 / Baa-gherita hoặc nguồn tương đương; giữ setup, hành động và reaction. Upload đã probe trước là clip, phải ghi clip/full đúng phiên bản.
3. **Emotional exchange:** CASE-001 / Camping; giữ hai phía tương tác và đủ context, không suy cảm xúc chỉ từ một biểu cảm.
4. **Educational contrast:** CASE-011/012 / Numberblocks; kiểm thông tin thay quyết định ra sao, không kết luận trẻ đã học.

Đây là bốn câu hỏi ưu tiên, không phải quota hoặc yêu cầu gửi bốn tập ngay. Có thể dùng nguồn khác nếu giúp trả lời tốt hơn và có provenance. Không chỉ chọn đoạn đẹp; một đoạn chưa hiệu quả hoặc dễ hiểu theo hai cách giúp phản biện.

## Cách lab tiếp nhận và phân loại

Mỗi submission có ID, observer alias (`USER_OBSERVER` nếu không cần tên), date, source/version, coverage, locator thật, modality thực nhận và access/rights note. Ghi riêng: **người dùng đã quan sát**, **coordinator thực sự tiếp cận**, **reviewer thực sự tiếp cận**. Chưa thử xử lý file audio/video thì chưa hứa có thể nghe/xem được.

|Bằng chứng thực nhận|Scope của coordinator|Điều chưa được phép kết luận|
|---|---|---|
|Ảnh rời|VISUAL_ONLY cho từng frame có locator|Không suy continuous motion, pause, sound hoặc full sequence.|
|Audio thực sự truy cập/nghe được|AUDIO_ONLY cho đoạn đã nghe|Không suy camera/gesture hoặc AV alignment khi chưa có đồng bộ.|
|Transcript|TRANSCRIPT_ONLY cho wording đã cung cấp|Không suy prosody, music, acting hoặc tốc độ biểu diễn.|
|Notes của người dùng|`source_type=HUMAN_OBSERVATION_NOTES`; modality ghi là **reported scope** của observer|Không gán model FULL_AV_OBSERVED; claim về cảnh chỉ SUPPORTED khi notes đủ rõ, chưa independent corroboration. Observation scope của media mà coordinator chưa truy cập là INACCESSIBLE, không biến notes thành transcript.|
|Clip có đủ hình liên tục và âm thanh thực sự tiếp cận, đúng sync/version|PARTIAL_AV_OBSERVED, chỉ đoạn có locator|Không suy cả tập từ sample hoặc gán FULL_AV vì có duration metadata.|
|Cả tác phẩm được một observer tiếp cận cả hình và âm thanh|FULL_AV_OBSERVED chỉ cho observer ấy, đúng version/coverage|Không áp cho reviewer khác. Notes không thay full AV coding của model; vẫn cần kiểm coverage và independent coding phù hợp.|

Ảnh+audio rời không tự ghép thành PARTIAL_AV: cần alignment đáng tin và chuỗi hình liên tục cho claim chuyển động. Có thể xác minh hẹp rằng “file ghi điều X”, nhưng truth của sự kiện ngoài file không tự VERIFIED. Evidence class gắn từng claim, không toàn tập.

Nhận notes trước → kiểm nguồn/phạm vi → trích observations có locator → tách interpretation/alternative → map criteria → reviewer kiểm đúng evidence được cung cấp → cập nhật corpus bằng addendum có version. Giữ original synopsis và timestamp chưa biết. Nếu mẫu chỉ đủ trả lời một câu hỏi, chỉ cập nhật câu hỏi đó. Chưa có mẫu thì corpus counts giữ nguyên.

Tệp media nhận từ chat không mặc định được đưa vào Git; chỉ commit notes/paraphrase tối thiểu và hashes/provenance cần thiết khi phù hợp quyền chia sẻ. Không lưu full copyrighted works/transcripts, dữ liệu trẻ hoặc thông tin tài khoản. Đây là research intake, không yêu cầu child study, consent collection hay production.
