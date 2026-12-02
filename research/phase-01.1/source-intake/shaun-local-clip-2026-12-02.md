# CASE-005 — Bổ sung clip người dùng cung cấp và observation notes

Ngày kiểm/tiếp nhận: **02/12/2026 ICT**. Phiên bản addendum: **1**. Coordinator analysis, chưa independent coding. Áp dụng [evidence standard v0.2.1](../../frameworks/evidence-classification-standard.md) và [intake](../follow-up/evidence-intake.md); không thay frozen framework hoặc [dossier synopsis](../../corpus/CASE-005/README.md).

**Kết quả:** đã kiểm metadata, giải mã kỹ thuật hai luồng và trực tiếp xem **69 khung hình rời**, lấy mẫu mỗi 50 frame, PTS 0–136 giây. Scope coordinator là **VISUAL_ONLY**, không phải xem liên tục hoặc nghe soundtrack. Nhận xét của người dùng là nguồn riêng. Có thêm support cho cách làm hài bằng động vật thực hiện công việc con người và dùng công cụ sai chức năng quen thuộc; chưa có bằng chứng hiệu quả với trẻ 5–7 tuổi. Phase 01.1 vẫn **PARTIAL**, deep/full AV cases vẫn **0**.

## 1. Nguồn, phiên bản và phạm vi thực nhận

|Source ID|Nguồn/phương pháp|Phạm vi và giới hạn|
|---|---|---|
|P011-S05-LCL-01|Tệp MP4 do người dùng cung cấp trong chat; SHA256 `75fbbbdb566cd692234d27ce4f05148a2941ca53b3b6a24848211310eb03f9d3`.|35,906,750 bytes; container 136.602993 s. H.264 1920×1080, 25 fps, video 136.520000 s; AAC stereo 44,100 Hz, audio 136.602993 s. VERIFIED cho thuộc tính file, METADATA_ONLY.|
|P011-S05-WEB-01|[Baa-gherita Pizza — Shaun the Sheep Season 6 (Clip)](https://www.youtube.com/watch?v=nEbcZtoZNR8), kênh người dùng chọn; [intake trước](shaun-channel-2026-12-02.md).|Title/player và bốn frame đã được kiểm trước. Filename có cùng video ID; nội dung tại 6/30/60/90 s tương ứng với observations trước, duration tương thích. Correspondence **SUPPORTED**; không kiểm byte identity, lịch sử biên tập hoặc quyền phân phối bản tải. Đây là clip, không phải toàn tập.|
|P011-S05-NOTE-01|`source_type=HUMAN_OBSERVATION_NOTES`, observer alias **USER_OBSERVER**; lời nhắn kèm tệp.|Ngày tiếp nhận 02/12/2026; ngày xem và coverage chính xác **UNKNOWN**. Observer báo cả hình và âm thanh, nhưng không xác nhận full clip hoặc timestamp. Không gán đề nghị trước đó 00:30–01:30 thành coverage thực tế.|

Media đã do người dùng cung cấp; lượt này không tải thêm bản sao từ mạng. Access/redistribution rights chưa xác lập từ filename hoặc việc có file. Chỉ đưa paraphrase, metadata, hashes và locators vào Git; file gốc, contact sheets và raw tool logs ở ngoài repository. Không coi việc truy cập được là commercial clearance.

Chi tiết phương pháp và locator có trong [evidence record](shaun-local-clip-2026-12-02.evidence.json). `select='not(mod(n,50))'` rồi `showinfo` lấy PTS trước resize/tile; mỗi sheet 4 cột × 3 hàng, đọc trái sang phải, trên xuống dưới. Đã kiểm đủ 69 PTS là 0, 2, …, 136 s; sáu sheet đã trực tiếp được inspect. Ba ô cuối sheet 6 là padding, không phải black frames của tác phẩm. Sampling có thể bỏ sót shot, gesture, nhân vật hoặc reaction giữa hai mẫu; không đo shot length hay tốc độ bằng tần suất sampling.

`ffmpeg` giải mã audio đến null output thành công, exit 0, không error; đó chỉ là kiểm kỹ thuật. **Chưa nghe trực tiếp audio**, chưa có AUDIO_ONLY/PARTIAL_AV_OBSERVED. Lỗi trích hình trước do thiếu `drawtext` đã được khắc phục bằng cách không dùng filter ấy; các lệnh chuẩn bị lỗi không được tính là evidence đã quan sát.

## 2. Notes của người dùng — giữ nguyên provenance

Các dòng dưới là paraphrase của lời nhắn, không phải transcript phim. Tất cả có source P011-S05-NOTE-01, kiểm ngày 02/12/2026, locator **tin nhắn kèm file; coverage/timestamp chưa xác nhận**.

|ID|Người dùng báo cáo|Class và cách sử dụng|
|---|---|---|
|SHL-H01|Hai cừu ở sau bụi cây, phát âm “ừm”, rồi chạy về bãi phế liệu lấy đồ để dựng hệ thống làm pizza.|**SUPPORTED** cho nội dung observer kể. Hình lấy mẫu xác nhận một số vị trí/props; tiếng phát âm, chuyển động chạy và việc lắp toàn bộ hệ thống chưa được coordinator quan sát liên tục.|
|SHL-H02|Có tiếng máy móc, làm việc/di chuyển và nhạc nền vui vẻ.|**SUPPORTED** dưới dạng reported soundscape. “Vui vẻ” là diễn giải của observer; chưa có cue timing, mix hoặc âm lượng đo được. Lời “chỉ có” không dùng để khẳng định tuyệt đối không có giọng người/vocalization, vì H01 đã nhắc “ừm”.|
|SHL-H03|Người dùng không thấy khó hiểu.|**VERIFIED** rằng tin nhắn có self-report này; **UNKNOWN** đối với comprehension của trẻ hoặc của người khác. Đây là một adult self-report không kèm kiểm tra hiểu truyện, không phải audience study.|
|SHL-H04|Người dùng thấy buồn cười vì cừu và chó lén lút làm được những máy móc phi lý.|**VERIFIED** rằng observer báo cảm nhận này; **SUPPORTED** như một diễn giải humor cá nhân. Sự tham gia của chó trong đúng clip/đoạn chưa được xác minh từ 69 mẫu; không khẳng định không có chó trong các khoảng chưa quan sát. “Lén lút” là cách hiểu ý định, không phải fact đã đọc được từ pose.|

Tách ít nhất ba loại âm thanh được báo: **nonlexical vocalization**, **SFX máy móc/di chuyển**, **nhạc nền**. Chưa đủ để gán Dialogue = N/A, xác nhận không có câu tiếng Anh, hoặc chứng minh chỉ hình ảnh đã truyền đạt toàn bộ câu chuyện. Observer đã mô tả trải nghiệm có âm thanh; đây không phải mute-test.

## 3. Observations trực tiếp từ hình lấy mẫu

Tất cả các dòng V có source P011-S05-LCL-01, episode/case CASE-005, ngày kiểm 02/12/2026, scope **VISUAL_ONLY**, class **VERIFIED cho nội dung tĩnh ghi trong cột observation**. Các mốc là PTS trong file local; chưa kiểm offset frame-accurate với online upload. Dấu phẩy biểu thị những frame rời, không phải quan sát liên tục cả khoảng.

|ID / PTS giây|Observation tại các mẫu|Tiêu chí có thể liên quan / giới hạn|
|---|---|---|
|SHL-V01 / 8, 10, 12, 14, 16, 18|Cừu có mũ đầu bếp đứng cạnh lò và pizza; ở mẫu sau có hộp pizza trước cửa xe; rồi tiền giấy nằm trên biển/bề mặt màu vàng.|C04/C08: có sản phẩm và trao đổi trước chuỗi bãi phế liệu. Không tự xác định incident của cả tập.|
|SHL-V02 / 24, 26, 28, 30|Nhiều xe nối nhau trên lối vào; hai cừu ở cạnh hàng cây và phần thân bù nhìn, vị trí mắt khác nhau giữa hai mẫu.|C06/C25: bố trí và gaze nhìn thấy; không đo exchange, tiếng “ừm”, thỏa thuận hoặc ý định che giấu.|
|SHL-V03 / 32, 34, 36|Đống đồ hỗn hợp có gỗ, kim loại, bánh xe; cừu ở cạnh; mẫu 36 có cừu cầm một đoạn xích.|C08/C12/C18: hỗ trợ location/prop progression; không phải quan sát đủ thao tác chế tạo máy.|
|SHL-V04 / 42, 44, 46, 48, 50, 52|Cừu quanh prop dạng máy trộn bê tông màu cam, bao và xe cút kít; ở các mẫu sau có dụng cụ dạng cán bột, khối trắng trên đĩa và bánh xe nối cơ cấu cạnh bàn.|C08/C10/C18: tổ hợp công cụ công nghiệp và công việc bếp nhìn thấy; nguyên liệu, chuyển động trộn và vận hành đầy đủ chưa verified.|
|SHL-V05 / 54, 56, 58, 60, 62, 64|Cừu ngồi trên cơ cấu xe đạp; mẫu khác có cây với quả đỏ, thùng vàng nghiêng trên prop dạng máy giặt, các quả đỏ, ống nối và cừu cầm đầu vòi; ở 64 có lớp đỏ trên đế tròn.|C08/C18: bố trí các trạm và trạng thái đầu vào/đầu ra gợi dây chuyền. Không thấy toàn bộ đường vật liệu, chuyển động hoặc đồng bộ giữa các trạm.|
|SHL-V06 / 66|Một prop dạng cưa xích ở sát khối vàng có lỗ, phía dưới là các đế bánh có lớp đỏ và mảnh màu.|C10/C18/C27: có tương phản công cụ–thực phẩm; không khẳng định tốc độ, âm thanh hoặc an toàn thao tác.|
|SHL-V07 / 68, 70, 72, 74, 76|Lò có ngọn lửa, gỗ trước lò, cừu với thanh dài; sau đó hộp pizza rồi tiền giấy tại cửa xe.|C08/C12/C27: sản phẩm/trao đổi tiếp tục xuất hiện sau các trạm; cơ chế causal toàn chuỗi chưa được quan sát liên tục.|
|SHL-V08 / 80, 82, 84, 86, 88|Pizza có bàn tay người quanh đĩa, sau đó đĩa gần hết bánh; hàng xe và hộp pizza xuất hiện; một lợn ở cạnh bát đĩa/thức ăn.|C06/C08: nhiều cảnh liên quan tiêu thụ và phục vụ; chưa xác minh nhu cầu tăng theo thời gian chỉ bằng số xe trong hai mẫu.|
|SHL-V09 / 90, 92|Cừu cầm đầu vòi trước prop máy giặt chứa quả đỏ; ở 92 có dải/chùm chất đỏ nối đầu vòi qua phía phải hình.|C08/C18: trạng thái vật liệu nhìn thấy; đường đi, tốc độ phun và cue âm thanh UNKNOWN.|
|SHL-V10 / 94, 96, 98, 100, 102, 104, 106|Cừu cạnh cửa lò sáng đỏ và các bộ phận gỗ/đồ nội thất; mẫu 104 có thùng chứa tiền giấy; 106 có miệng thùng nghiêng sát lửa cùng tiền giấy ở vùng lửa.|C07/C10/C27: gợi nghịch lý dùng thứ kiếm được làm nhiên liệu. Mục đích nhân vật và động tác đổ liên tục là interpretation, không observation trực tiếp.|
|SHL-V11 / 108, 110, 112, 114, 116, 118, 120, 122, 124, 126|Pizza cạnh lò; cừu/thiết bị dính chất đỏ; vườn cây và cơ cấu xe đạp xuất hiện lại; lợn với thức ăn; cừu đầu bếp cạnh bề mặt chuyền bánh; rồi hàng xe.|C06/C08/C18: các trạm xuất hiện lại với thay đổi bề mặt/đồ ăn. Không từ mẫu rời kết luận tăng tốc, mất kiểm soát hoặc resolution của tập.|
|SHL-V12 / 128, 130, 132, 134, 136|Graphic có các cừu, logo và chữ “LIKE AND SUBSCRIBE”.|Metadata của clip: có end card ở các mốc đã lấy mẫu; không xác định chính xác frame bắt đầu card hoặc coi card là story resolution.|

## 4. Claim-level reassessment và bài học sáng tác

Các claim C dưới đây kiểm ngày 02/12/2026, applicability **APPLICABLE** cho đúng câu hỏi hẹp; nguồn là V/H và synopsis CASE-005-O1 được nêu riêng. Không nâng cả criterion hoặc cộng nhiều criteria thành nhiều nguồn độc lập.

|Claim / criteria / class|Evidence và reasoning|Alternative, giới hạn và điều có thể bác bỏ|
|---|---|---|
|SHL-C01 — C06/C07, **SUPPORTED**: đoạn dựng/vận hành máy có thể là mở rộng hoạt động bán pizza đã tồn tại.|V01 trước V03–V07; V02/V08 có hàng xe; synopsis O1 nêu demand escalation. Hình xác nhận thứ tự các trạng thái, synopsis hỗ trợ quan hệ nhu cầu–mở rộng.|Clip có thể đã biên tập/nén thời gian. Chưa biết đầy đủ motive/causal links; không gọi bãi phế liệu là khởi đầu làm pizza của tập.|
|SHL-C02 — C08/C12, **SUPPORTED**: props và sản phẩm tạo chuỗi chức năng dễ đặt giả thuyết “nguyên liệu → xử lý → bánh → phục vụ”.|V04–V07 cho nhiều trạng thái vật liệu/đầu ra, nối với V01.|Đây là reconstruction của coordinator từ mẫu rời; familiarity với nấu ăn hỗ trợ suy luận. Chưa chứng minh người xem hiểu mọi bước hoặc hiểu khi tắt tiếng.|
|SHL-C03 — C10, **SUPPORTED**: có cơ sở cho cách đọc humor bằng sự bất tương xứng giữa công việc bếp quen thuộc và công cụ công nghiệp/động vật làm việc như con người.|V04–V06 kết hợp H04. Mục tiêu có logic ở cấp độ làm bánh, cách thực hiện là điều khác thường.|H04 cũng có thể phản ứng với diện mạo, sự bí mật hoặc ký ức series. Hiệu quả của từng cue/timing và phản ứng của trẻ **UNKNOWN**. “Mặt nghiêm/timing nghiêm túc” chưa được kiểm bằng chuyển động.|
|SHL-C04 — C10/C07, **SUPPORTED**: một cách đọc local gag là lợi ích kiếm được bị chính hoạt động sản xuất tiêu thụ.|V01/V07 có tiền sau pizza; V10 đặt tiền và thùng sát lửa.|Đọc “đốt tiền làm nhiên liệu” là inference từ các frame, không phải chứng minh động cơ hoặc moral lesson. Trẻ có thể chưa hiểu quy ước tiền/lợi nhuận; chưa gọi đây là climax hoặc ending toàn tập.|
|SHL-C05 — C25, **UNKNOWN**: gaze/vocalization của hai cừu truyền đạt một kế hoạch chung.|V02 chỉ cho pose/gaze; H01 kể tiếng “ừm”.|Cần exchange liên tục và audio có mốc để phân biệt đồng ý, chú ý, ngập ngừng hay cue khác. Không gán chemistry hoặc stable personality từ hai stills.|
|SHL-C06 — C26, **SUPPORTED dưới dạng observer report**: đoạn người dùng xem có SFX công việc và nhạc được cảm nhận là vui.|H01–H02; không dùng audio decode làm nghe.|Vai trò cue, mix, prosody, absence of lexical speech và AV alignment **UNKNOWN**. Không đủ điều kiện cập nhật criterion thành directly audio-validated.|
|SHL-C07 — C19/C20, **HYPOTHESIS**: mục tiêu cụ thể và đầu ra nhìn thấy có thể hỗ trợ nhóm 5–7 tuổi hiểu chuyện.|V01/V04–V07 + H03 là lý do chọn câu hỏi, không evidence trẻ đã hiểu. Cohort 5–7 hiểu English sinh hoạt là quyết định người dùng.|Có thể chỉ hiểu “cừu làm bánh” và bỏ lỡ nhu cầu tăng/tiền/nhiên liệu; không có threshold về câu, nhịp hay cognitive load. Chưa thực hiện child study.|
|SHL-C08 — C18/C30, **SUPPORTED** về demands, **UNKNOWN** về cost/reuse thực tế.|V04–V11 có nhiều props/trạm, nhiều nhân vật, tay–đạo cụ, ống, chất lỏng/đồ ăn và lửa. Reappearance của trạm gợi candidate reuse.|Không biết asset IDs, rig, animation reuse, labor, render time hoặc engine của tác phẩm. Không suy Papercraft đã làm được hay phong cách handmade là rẻ.|
|SHL-C09 — C27, **SUPPORTED risk flag**, clearance **UNKNOWN**.|V05/V06/V07/V10 thể hiện đạo cụ gia dụng, cưa xích và lửa đặt cạnh thao tác làm thức ăn.|Đây là điểm cần review khi chuyển giao, không phán quyết tác phẩm gây hại. Fantasy/comedy không tự đóng gate. Chưa review continuous action, soundtrack, framing hoặc trẻ bắt chước.|
|SHL-C10 — C28/C29, **HYPOTHESIS** chuyển giao: bất tương xứng giữa mục tiêu nhỏ và cách làm quá mức có thể tạo gag khi vẫn giữ quan hệ lựa chọn–hệ quả rõ.|C02/C03 là candidate cơ chế chung; phạm vi một clip.|Có thể thành ngẫu nhiên khó hiểu, lặp trò hoặc tốn production hơn giá trị hài. Không có series engine bền vững đã kiểm, không originality clearance. Không đưa dây chuyền pizza/cụm đạo cụ đặc trưng này vào concept của lab.|
|SHL-C11 — **REJECTED**: “đã có một video nên đã hoàn tất full AV corpus, chứng minh 5–7 hiểu và nghe hiểu English tốt”.|Chỉ có hình sampling + notes một người lớn, chưa nghe trực tiếp; clip không phải full episode, thiếu child/English-response evidence.|Bác bỏ claim về mức chứng minh hiện có, không bác bỏ giá trị tác phẩm hay khả năng nhóm tuổi ấy hiểu.|

Không ép áp dụng đủ 30 tiêu chí. C02 opening hook, C11 emotional beats, C14 climax, C15 resolution, C16 rewatch, C17 continuity, C21 pacing, C22 identity, C23 chemistry và broader C24 world rules vẫn chưa có evidence đủ để đánh giá thực thi; end card không đóng các câu hỏi này. C09 dialogue và C13 education không tự thành N/A. C29 story engine cần các tình huống so sánh thêm, không suy từ một dây chuyền trong một clip.

**Điều đáng đưa vào knowledge backlog:** giữ mục tiêu cụ thể để khán giả có điểm bám, rồi tạo lệch kỳ vọng bằng lựa chọn/công cụ; cho thấy trạng thái đầu ra để cách làm khác thường vẫn có quan hệ với mục tiêu. Đây là **HYPOTHESIS sáng tác**, chưa sửa frozen knowledge/rubric hoặc viết pilot. Counterexample cần tìm: một gag có công cụ khác thường nhưng không rõ mục tiêu/hệ quả, hoặc một cảnh bình thường vẫn buồn cười nhờ quan hệ nhân vật. Chưa quan sát phản ví dụ như vậy trong lượt này; không bịa case để hoàn thành pattern.

## 5. Corrections và ảnh hưởng downstream

|Original claim/cách hiểu có thể gặp|Problem/evidence|Corrected conclusion / impact|
|---|---|---|
|Intake trước chỉ có bốn frame, chưa có local media/notes.|Đã nhận file và notes; trực tiếp inspect 69 samples, V01–V12.|Bổ sung một case có visual sample coverage và một human-note source. Giữ intake cũ như lịch sử; không tính thành thêm 69 case hoặc một deep AV case.|
|“Cừu tới bãi phế liệu rồi bắt đầu làm pizza” nếu được dùng như full synopsis.|V01 đã có pizza và trao đổi trước V03.|Dùng giả thuyết mở rộng năng lực cho clip. Không sửa user notes thành lời kể về phần họ chưa xác nhận đã xem.|
|“Chỉ tiếng máy và nhạc” = hoàn toàn không có vocalization.|H01 cũng nêu “ừm”.|Tách nonlexical vocalization, SFX, music; chưa khẳng định có/không có lexical dialogue ở toàn clip.|
|“Cừu và chó xây máy” được coordinator xác minh.|H04 có chó, nhưng sampled observations chưa xác minh vai trò này.|Giữ attributed note; dog participation UNKNOWN. Không kết luận observer sai từ việc chưa thấy trong samples.|
|“Tôi hiểu, thấy hài” = trẻ 5–7 sẽ hiểu/cười.|H03/H04 là một adult self-report, không kiểm comprehension hoặc humor response ở trẻ.|Giữ như đầu vào chọn research question, không bằng chứng audience fit.|

## 6. Disposition và bước tiếp theo

- **Hoàn tất trong phạm vi này:** intake file/notes, metadata/hash, technical decoding, 69 still observations có PTS, claim-level reassessment và creative/safety implications. Không cần người dùng gửi lại video này hoặc lặp lại những notes đã gửi.
- **Còn mở:** nghe soundtrack có locator, continuous action/timing, exact human viewing coverage, character attribution của chó, whole-episode context, independent coding trên cùng evidence và nguồn đối chiếu có natural English. Nếu người dùng bổ sung coverage/audio notes, nối vào source hiện có; không giả người dùng hoặc reviewer đã xem toàn clip.
- **Thứ tự ưu tiên nghiên cứu:** kiểm một exchange liên tục kèm âm thanh để hiểu non-verbal cue; sau đó lấy contrasting case có sparse natural English/quan hệ nhân vật. Không tiếp tục tích lũy nhiều clip Shaun chỉ để tăng số lượng. Phần cần timing/audio vẫn dừng ở UNKNOWN khi chưa có access phù hợp.
- **Trạng thái:** F01/CR05/CR06/full audiovisual readiness chưa được đóng bởi addendum. Baseline 12 SYNOPSIS_ONLY dossiers, 52 partial SUPPORTED / 308 UNKNOWN trong 360 questions giữ nguyên như snapshot; evidence mới nằm riêng cho đến khi có remapping/review phù hợp. Phase 01.1 **PARTIAL**, human acceptance **PENDING**, Phase 01.2 chưa chạy.
- **Review/resource:** coordinator self-review; không khởi chạy reviewer độc lập, không tái sử dụng budget vòng cũ. Không có model identity/token cost/labor receipt mới được giả lập. Không sửa upstream, không viết pilot, không mua/cài công cụ hoặc đưa media vào Git.

Addendum và evidence record nằm ngoài manifest lịch sử. Entrypoint current-phase được cập nhật có chủ đích; manifest follow-up vẫn là snapshot cũ tại `e94bac3`, không diễn giải checksum cũ như checksum entrypoint mới. Kiểm bảo toàn/hash/link/privacy được báo theo kết quả thực thi riêng, không coi đoạn kế hoạch này là receipt đã pass.
