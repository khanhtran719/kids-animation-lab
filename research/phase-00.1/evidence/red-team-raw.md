**Verdict độc lập: CONDITIONAL COMPLETE cho mức sẵn sàng Creative R&D có giới hạn.** Hồ sơ đủ để xác định những giả thuyết cần thử và thiết kế vòng học tiếp theo, với các điều kiện bên dưới. Chưa đủ căn cứ để chốt series, xác nhận hiệu quả với trẻ, cam kết chi phí sản xuất hoặc phê duyệt phát hành.

Ngày kiểm tra: **2026-12-02 ICT**. Đây là phản biện theo remit Product Manager; không phải chứng nhận an toàn trẻ em, thẩm định pháp lý hay nghiệm thu kỹ thuật.

**Phạm vi và kiểm tra thực tế**

Tôi đã đọc toàn bộ **37 tệp** trong `research/phase-00/`, gồm 32 Markdown, ba CSV, JSON manifest và `SHA256SUMS.txt`. Không đọc bản thảo Phase00.1 khác hoặc hội thoại coordinator; không tạo agent, ghi tệp, cài đặt, chạy production hay commit.

Các kiểm tra chỉ đọc đã thực hiện:

- Tính lại SHA-256: **36/36 mục khớp**. Manifest liệt kê 36 tệp; tệp checksum nằm ngoài danh sách đó. Điều này xác nhận tính nhất quán byte, không xác nhận nội dung đúng.
- Parse lại CSV/JSON: **41 channel references, 40 locator, 24 dòng có subscriber, 16 dòng đủ ba counter**; khớp manifest.
- Corpus: **30 bản ghi = 14 Sarah & Duck, 12 Bluey, bốn Daniel Tiger**; 26 synopsis và bốn metadata, không có full viewing.
- Tính lại cả **15 điểm concept**, ba business scenario và phép trung vị sáu tỷ lệ: đều khớp.
- Đọc chọn lọc source/document hiện hành của Narrative Lab và Papercraft; đối chiếu với baseline được ghim bằng `git diff`. Những đường dẫn được đối chiếu không có khác biệt committed.
- Mở một số nguồn chính thức về Paper Girls, YouTube, nghiên cứu developmental và privacy để kiểm tra các claim trọng yếu.

HEAD hiện hành khác snapshot Phase00:

| Repository | HEAD đọc được |
|---|---|
| Narrative Lab | `7d08f37ee6c4121f1d829f4236dcea9bf447b2dc` |
| Papercraft Studio | `97a85b3e0c28130b7054ed923765ed6cc5e88c26` |

Tôi **không chạy test repository, render, FFmpeg, nghe âm thanh hoặc xem video**. Các kết quả runtime lịch sử chỉ được đánh giá như báo cáo nguồn. Không tái dựng được snapshot counter lịch sử của các kênh; không đọc toàn văn toàn bộ nghiên cứu. Trang PubMed D04 không trả nội dung abstract sử dụng được trong lượt truy cập này.

Hai nghi ngờ ban đầu của tôi không được kiểm tra xác nhận: **điểm concept không sai số học**, và **không xác nhận được lỗi mã K trỏ nhầm kênh**. K13/K32 có nguồn bổ sung tương ứng; chúng không được ghi thành finding.

**Các phát hiện**

Mức **High** dưới đây chỉ rủi ro có thể làm sai quyết định tiếp theo. Không finding nào là quan sát về tổn hại thực tế đối với trẻ.

**1. High — Mẫu tham chiếu mô tả nguồn cung, chưa hỗ trợ lựa chọn cơ hội thị trường**

- **Claim gốc/locator:** Những cơ hội “High fit”, “strong fit to asset reuse” tại [content-opportunity-matrix.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/content-opportunity-matrix.md:4) và [global-market-research.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/global-market-research.md:9).
- **Vấn đề:** Mức phù hợp với năng lực người làm dễ bị chuyển thành ưu tiên nhu cầu người xem. Mẫu convenience tập trung vào thương hiệu đã thành công, có catalog và phân phối sẵn. Kênh ít subscriber của một IP lâu đời cũng không đại diện cho studio mới.
- **Bằng chứng:** Các trường recent performance, upload frequency và format split trong CSV còn trống. Corpus chỉ gồm ba series; toàn bộ 26 synopsis thuộc hai series. Tỷ lệ `lifetime views / public video count` tính đúng nhưng không giúp ước lượng hiệu suất của tập phim mới. Số 96% của Ofcom đúng trong phạm vi trẻ UK 8–14, không đo nhu cầu của trẻ 5–7 với paper animation. [Ofcom](https://www.ofcom.org.uk/media-use-and-attitudes/online-habits/from-apps-to-ai-search-how-the-uk-goes-online-in-2025)
- **Hiệu chỉnh:** Giữ kết luận “có các định dạng và đối thủ liên quan”; tách riêng ba câu hỏi: người xem cần gì, concept khác gì và người làm có thể sản xuất gì. Khi bổ sung cohort, giữ cả kênh đăng ít, ngừng đăng hoặc không đạt kỳ vọng; không loại chúng chỉ vì thiếu mười upload.
- **Tác động:** Shortlist hiện là giả thuyết sáng tạo phù hợp nguồn lực, chưa phải ưu tiên thị trường. Thêm đủ 40 kênh vẫn không tự chứng minh demand.

**Phân loại:** Nguồn cung liên quan **SUPPORTED**; unmet demand, whitespace và xác suất tăng trưởng **UNKNOWN**. Hồ sơ đã công khai phần lớn giới hạn này; tôi không quy cho tác giả claim rằng market gap đã được chứng minh.

**2. Medium — Phân khúc pilot đã thu hẹp tuổi nhưng chưa thu hẹp vấn đề người dùng**

- **Claim gốc/locator:** Audience chính 5–7, English learners là audience phụ; visual-first hybrid English tại [executive-summary.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/executive-summary.md:3) và [audience-segmentation.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/audience-segmentation.md:13).
- **Vấn đề:** Trẻ bản ngữ tìm giải trí và trẻ EFL cần hỗ trợ ngôn ngữ có thể cần mật độ thoại, tốc độ và ngữ cảnh khác nhau. Chưa xác định bối cảnh xem, người chọn nội dung hoặc lựa chọn hiện tại mà sản phẩm muốn thay thế.
- **Bằng chứng:** Chưa có audience research. D05 nghiên cứu 107 trẻ 3–5 xem một chương trình toán; kết quả hỗ trợ narrative preview trong điều kiện nghiên cứu đó, không xác nhận format tối ưu cho nhóm 5–7 hoặc EFL. [Abstract D05](https://pubmed.ncbi.nlm.nih.gov/32697340/)
- **Hiệu chỉnh:** Trước so sánh concept, chọn một use case pilot: đối tượng ngôn ngữ, bối cảnh xem, người quyết định và lợi ích mong đợi. Các mốc 3–5, 4–5, 4–6 phút có thể phục vụ những giai đoạn khác nhau, nhưng cần gắn rõ với từng artifact.
- **Tác động:** Tránh đánh giá cùng một bản bằng nhiều lời hứa sản phẩm và diễn giải adult retell thành bằng chứng comprehension của trẻ.

**Phân loại:** Thu hẹp 5–7 là lựa chọn thực dụng **SUPPORTED**; “độ tuổi/format tốt nhất” **HYPOTHESIS**.

**3. High — Fold & Found có hướng thử được, nhưng khác biệt cốt lõi và điểm production fit còn yếu**

- **Claim gốc/locator:** Fold & Found 93/100, production fit 5/5, differentiation 4/5 tại [series-concept-catalog.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/series-concept-catalog.md:5); đứng đầu tại [shortlisted-series.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/shortlisted-series.md:2).
- **Vấn đề:** Hai người làm đồ giải quyết vấn đề đời thường bằng thế giới giấy đã gần đối thủ ở cả premise lẫn story engine. Planner/bold tester và danh sách vấn đề đồ vật chưa tạo được quan hệ nhân vật đủ riêng. Điểm tổng đúng số học, nhưng biểu diễn mức tự tin cao hơn bằng chứng.
- **Bằng chứng:** Website chính thức Paper Girls mô tả hai bạn chế tạo giải pháp cho vấn đề đời thường, lấy cảm hứng từ thế giới giấy; synopsis còn có giải pháp từ nếp gấp origami. Sự trùng lặp rộng hơn phong cách bề mặt. [The Paper Girls Show](https://www.papergirls.com/)
- **Hiệu chỉnh:** Giữ Fold & Found như ứng viên. Cần kiểm tra liệu bỏ đặc tính giấy có làm thay đổi lựa chọn và payoff hay không; kiểm tra nhân vật có động cơ, điểm mù và xung đột quan hệ riêng. Đánh dấu production fit “chưa kiểm chứng” thay vì dùng 5/5 như lợi thế đã có. Pocket Post vẫn đáng dùng làm comparator, nhưng chuỗi giao nhầm–sửa nhầm cũng cần phản chứng.
- **Tác động:** Chưa nên chọn series chỉ từ thứ hạng hiện tại. Không có căn cứ kết luận sao chép hay vi phạm quyền; đây là đánh giá sức mạnh và tính riêng của concept.

**Phân loại:** Overlap premise **SUPPORTED**; khác biệt bền vững và khả năng 50 tập **HYPOTHESIS**; kết luận concept đã thắng **REJECTED**.

**4. High — Phép thử khả thi quan trọng được đặt sau những khoản đầu tư phụ thuộc vào nó**

- **Claim gốc/locator:** Roadmap đặt bible và 2–3 script ở Phase02, workflow ở Phase03, rồi representative animatic ở Phase04 tại [implementation-roadmap.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/implementation-roadmap.md:6).
- **Vấn đề:** Nếu thế mạnh khác biệt là tương tác vật liệu giấy, khả năng thể hiện tương tác đó là giả thuyết trung tâm. Kiểm chứng sau khi chọn series và phát triển nhiều artifact làm tăng chi phí đổi hướng.
- **Bằng chứng source:** [rig.js](/Users/trankhanh/MyFolder/Tools/papercraft-studio/examples/cho-trong-tren-chuyen/source/cut2/rig.js:5) cho thấy điều khiển pose, arm IK, gaze/nod và blink. [Technical evaluation](/Users/trankhanh/MyFolder/Tools/papercraft-studio/examples/cho-trong-tren-chuyen/source/cut2/technical-evaluation.txt:42) nói rõ reference chưa thêm lip sync hoặc biên đạo bước đi. Các tệp đã đọc không chứng minh khả năng diễn đạt nếp gấp, độ mềm hay biến đổi hình dạng cần cho Fold & Found. Đây không phải kết luận toàn repo không có khả năng đó.
- **Hiệu chỉnh:** Đưa phần kiểm tra tương tác vật liệu và khả năng đọc hành động của EXP-006 lên trước quyết định chốt series. Dùng thử nghiệm nhỏ nhất có thể bác bỏ giả thuyết; chưa cần xây cả thế giới hoặc workflow.
- **Tác động:** Nếu động tác trung tâm quá đắt hoặc khó hiểu, có thể đổi engine, chọn comparator hoặc dừng trước khi tăng sunk cost.

**Phân loại:** Có implementation và báo cáo reference **VERIFIED ở mức source/document**; khả thi cho diễn xuất trẻ em **UNKNOWN**. Handoff file-based là đề xuất hợp lý **SUPPORTED**, chưa được xác nhận tích hợp.

**5. Medium — Một số đối chứng dễ xác nhận sở thích của tác giả hơn là phân biệt phương án**

- **Claim gốc/locator:** EXP-001–005 và “pre-registered experiment proposals” tại [research-experiment-plan.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/research-experiment-plan.md:2).
- **Vấn đề:** “Mixed-age dialogue” so với age-aligned hoặc lesson-first so với character-first có thể tạo đối chứng yếu. Nhãn A/B không che được format. Cùng rubric và hai brief giúp kiểm soát một phần, nhưng không loại được thiên lệch người viết hoặc reviewer.
- **Bằng chứng:** Chưa có artifact, baseline, reviewer hay kết quả. EXP-005 đặt mục tiêu phát hiện duplicate rõ ràng nhưng chưa cố định bộ cặp positive/negative và mẫu số cho false positive/negative.
- **Hiệu chỉnh:** Dùng đối chứng hiện tại tốt nhất, giữ cùng chất lượng biên tập và ngân sách; xác định trước điều gì làm đổi quyết định. Chấm riêng mục tiêu–lựa chọn–hệ quả thay vì chỉ “hay hơn”. Với fingerprint, tách kiểm tra bộ phát hiện khỏi hiệu quả tạo logline đa dạng; giữ các ca gần giống nhưng khác lựa chọn/payoff.
- **Tác động:** Kết quả có thể hỗ trợ quyết định editorial trong phạm vi nhỏ. Không suy ra retention, demand, learning hoặc monetization approval từ điểm người lớn hay từ khả năng phát hiện lặp.

**Phân loại:** Thiết kế có các kiểm soát hữu ích **SUPPORTED**; hiệu quả các intervention **UNKNOWN**.

**6. High trước khi tiếp xúc trẻ — Safety policy có nền tảng tốt, nhưng chưa thành năng lực review được kiểm chứng**

- **Claim gốc/locator:** Hard HOLD, kiểm tra từng scene và render tại [child-safety-framework.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/child-safety-framework.md:2); EXP-007 reliability vẫn optional tại [research-experiment-plan.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/research-experiment-plan.md:11).
- **Vấn đề:** Policy nói đúng điều cần tránh nhưng chưa chứng minh reviewer áp dụng nhất quán. Các từ như “serious fear/distress beyond profile” cần ví dụ ranh giới. Detect đủ fixture đã biết không xác nhận phát hiện được nguy cơ mới.
- **Bằng chứng:** Chưa có actual safety review hoặc media. Concept giấy cần phân biệt nhân vật bị gấp/rách/ướt với đồ vật giấy; cần đánh giá mức độ gợi bắt chước nếu có thao tác craft. Đây là nguy cơ cần khảo sát, không phải lỗi đã quan sát. YouTube cũng xét chất lượng ở nội dung, audio và cách trình bày, không chỉ thông điệp cuối câu chuyện. [YouTube quality principles](https://support.google.com/youtube/answer/10774223)
- **Hiệu chỉnh:** Calibrate reviewer trước khi dùng điểm làm gate; thêm ca ranh giới và counterexample phù hợp concept. R&D ban đầu nên giữ adult-only. Trước nghiên cứu với trẻ cần protocol cụ thể về guardian consent, assent phù hợp tuổi, quyền dừng, xử lý distress và dữ liệu.
- **Tác động:** Reviewer agreement hoặc script PASS không được chuyển thành chứng nhận an toàn hay child-outcome claim. Render vẫn cần đánh giá riêng như hồ sơ đã yêu cầu.

**Phân loại:** Framework có safeguards phù hợp **SUPPORTED**; an toàn của tác phẩm và phản ứng thực tế của trẻ **UNKNOWN**.

**7. Medium — Công thức doanh thu đúng số học nhưng định nghĩa RPM và “eligible views” chưa đủ rõ**

- **Claim gốc/locator:** `eligible monthly views × assumed RPM / 1,000`, cột `ad_revenue_if_ypp` tại [business-scenario-model.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/business-scenario-model.md:2) và [business-scenarios.csv](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/business-scenarios.csv:1).
- **Vấn đề:** Nếu “eligible” nghĩa là lượt có quảng cáo thì mẫu số không phù hợp với RPM thông thường. RPM YouTube còn có thể gồm các nguồn ngoài quảng cáo; tên cột hiện dễ khiến người dùng hiểu toàn bộ là ad revenue.
- **Bằng chứng:** YouTube định nghĩa RPM video theo toàn bộ views, gồm cả lượt không được monetized; phân biệt với monetized playbacks và CPM. [YouTube revenue analytics](https://support.google.com/youtube/answer/9314357)
- **Hiệu chỉnh:** Định nghĩa rõ mẫu số và nguồn doanh thu. Hoặc dùng tổng long-form views với synthetic net yield được ghi tên rõ; hoặc dùng số liệu Analytics tương ứng khi có. Tiếp tục giữ pre-YPP bằng 0 và không biến sensitivity input thành kids RPM benchmark.
- **Tác động:** Các con số hiện tại không sai phép tính. Nhưng hòa vốn chỉ có nghĩa khi rate và view denominator nhất quán; không thể dùng chúng làm yêu cầu tăng trưởng đã được thị trường hỗ trợ.

**Phân loại:** Số học **VERIFIED**; RPM thực tế **UNKNOWN**; dùng RPM tổng-view với monetized-playback denominator **REJECTED nếu đó là cách hiểu dự kiến**.

**8. Medium — Ngân sách có cap, nhưng chưa nối được đầy đủ với phạm vi học và công suất vận hành**

- **Claim gốc/locator:** Phase01 `$95/25h`, EXP-006 `$70/12h`, pilot `$150/45h`; recurring base `$220/episode` tại [implementation-roadmap.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/implementation-roadmap.md:5) và [production-economics.md](/Users/trankhanh/MyFolder/labs/kids-animation-lab/research/phase-00/production-economics.md:2).
- **Vấn đề:** Chưa rõ việc xem/coding corpus nằm trong cap nào và EXP-006 nằm trong hay ngoài pilot cap. Chi phí reviewer độc lập, tìm audience và công việc vận hành chưa được đo. Bốn tập/tháng là giả định sản lượng.
- **Bằng chứng tính lại:** EXP-001–005 = **$80/21h**; thêm EXP-007 = **$95/25h**; thêm EXP-006 = **$165/37h**. Base recurring = **$220/tập**; setup loaded = **$350**; tập đầu = **$570**. Theo chính giả định đó, tháng đầu bốn tập cần **72 giờ active**, gồm 20 giờ setup; loaded cost **$1.230**, doanh thu giả định $100, chênh lệch **−$1.130**, trước khoản chưa mô hình hóa.
- **Hiệu chỉnh:** Lập một bảng phạm vi–cap duy nhất, chỉ rõ khoản bao gồm/loại trừ và tránh tính hai lần EXP-006. Dùng active-hour và revision log để thay dần giả định. Ưu tiên phép thử có thể làm đổi quyết định trước nghiên cứu diện rộng.
- **Tác động:** Chưa thể kết luận lịch xuất bản solo lặp lại được hoặc mô hình có viability. Cap là giới hạn tổn thất đề xuất, không phải báo giá khả thi.

**Phân loại:** Phép tính **VERIFIED**; thời gian/cash đầu vào và throughput **HYPOTHESIS**; business viability **UNKNOWN**.

**Bảng kết luận — check date 2026-12-02 ICT**

| Kết luận quan trọng | Phân loại | Giới hạn |
|---|---|---|
| Gói tệp nhất quán với checksum, count và manifest | VERIFIED | Không xác minh sự thật nguồn |
| Điểm concept và business arithmetic tính đúng | VERIFIED | Không xác nhận căn cứ chấm hoặc input |
| Có đối thủ gần về paper-world problem solving | SUPPORTED | Chưa full audiovisual comparison |
| Có reference implementation và báo cáo render lịch sử | VERIFIED ở mức source/document | Không chạy lại hoặc xem media |
| Manual-first, giữ provenance và ownership riêng là hướng hợp lý | SUPPORTED | Chưa kiểm chứng integration |
| Fold & Found là concept thắng | HYPOTHESIS | Chưa đủ khác biệt hay production evidence |
| Hybrid English phù hợp nhất cho audience 5–7 | HYPOTHESIS | Audience/use case chưa rõ |
| Có market gap và lợi nhuận khả thi | UNKNOWN | Chưa có demand/economics thực nghiệm |
| Có thể chứng nhận comprehension, learning hoặc safety từ adult/AI review | REJECTED | Proxy không xác nhận child outcomes |
| Gói hiện tại đủ production approval | REJECTED | Các điều kiện cốt lõi còn mở |

**Điều kiện cho verdict CONDITIONAL COMPLETE**

Trước vòng thử tiếp theo, cần thống nhất audience/use case; giữ shortlist ở trạng thái giả thuyết; sửa định nghĩa doanh thu và bản đồ ngân sách; đưa kiểm tra tương tác giấy/diễn xuất lên trước chốt series; xác định reviewer và calibrate cách đánh giá.

Thứ tự học tôi khuyến nghị là: **an toàn và độ tin cậy review → khả năng thể hiện cơ chế giấy → sức mạnh concept/nhân vật → format/ngôn ngữ → mở rộng market và corpus có mục tiêu**. Không cần coi “đủ 40 kênh và 30 lần xem” là điều kiện cơ học trước mọi phép thử nhỏ; đó cũng không được thay thế bằng việc bỏ qua competitor gần nhất.

**COMPLETE không được chọn** vì những giả thuyết quyết định chưa được kiểm chứng. **NOT ACCEPTED cho toàn bộ Creative R&D cũng quá mạnh**: hồ sơ phân biệt khá rõ bằng chứng, giả định và phần chưa làm, đồng thời đã có hướng thử có thể bác bỏ. Verdict này chỉ công nhận giá trị của gói nghiên cứu làm đầu vào cho bước học có giới hạn; không cấp quyền chi tiêu, sản xuất hoặc phát hành.