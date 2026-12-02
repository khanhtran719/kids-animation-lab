# Rubric review — anchors chốt trước scoring

Ngày 02/12/2026. Bản candidate supplemental theo user task; chưa thay framework hoặc standards chính thức. Baseline còn đủ tám micro-stories, không kỳ vọng full episode/series bible.

## Rubric hiện hành và quan hệ với điểm mới

[Framework v0.2](../../../frameworks/animation-corpus-framework-v0.2.md), [operational definitions](../../../frameworks/criterion-operational-definitions.md) và [evidence standard](../../../frameworks/evidence-classification-standard.md) phân loại claim, không cộng 30 criteria thành điểm. Giữ C01–C30 và UNKNOWN/N/A đúng nghĩa. Chọn criteria phù hợp text; timing/performance/age outcome/capability không suy từ prose.

[Quality rubric Phase 00](../../../phase-00/quality-rubric-proposal.md) là đề xuất 100 điểm, chưa calibrated enforcement: Narrative20, Audience15, Safety10, Originality10, English10, Educational integrity10, Visual/production15, Series continuity10. Vòng cũ không có quality scores đã xác lập để so numerical delta. Trong dossier mới trình bày các legacy dimensions bằng nhận định có locator/UNKNOWN, không tự hồi tố điểm hoặc ngưỡng 80. Educational integrity không yêu cầu một bài học. Nhận định text-safe không thay render safety; thiếu canon không tự có điểm continuity trung bình.

## Supplemental anchors

Scale integer 0–5. 0 = thiếu/hỏng trong scope đủ đọc; 1 = có dấu hiệu nhưng gần như không vận hành; 2 = vận hành một phần, điểm yếu đáng kể; 3 = đáp lời hứa micro-story rõ ràng; 4 = lựa chọn craft nổi bật, có moment riêng; 5 = exceptional trong scope short, nhiều lựa chọn cùng nâng lời hứa mà ít tradeoff đáng kể. Không đòi stakes cao, villain, ba hồi hoặc moral. 1 nằm giữa anchors 0/2; 4 giữa 3/5 với locator cụ thể. 5 là editorial judgment, không audience proof.

|Dimension / code|Weight|0|2|3|5|
|---|---:|---|---|---|---|
|Story Architecture & Coherence / A|12|Không lần ra goal/consequence.|Causal gaps hoặc resolution tiện tay.|Goal, cause, turn và ending earned ở độ dài này.|Setup/payoff và lựa chọn kinh tế, rõ, bất ngờ mà vẫn earned.|
|Entertainment & Curiosity / E|15|Không có trải nghiệm đáng theo trong promise.|Một ý dễ chịu nhưng ít biến đổi/câu hỏi.|Có curiosity/play/emotional pull và payoff rõ.|Nhiều moment có sức hút biên tập riêng, gentle vẫn hợp lệ.|
|Character Identity & Agency / I|15|Characters chỉ là công cụ, không choice có nghĩa.|Có goal nhưng dễ thay người khác.|Preference và choice làm đổi consequence.|Cách phản ứng cụ thể vừa tạo rắc rối vừa tạo payoff; không cần bible.|
|Character Voice & Chemistry / V|10|Mọi lời/response hoán đổi không mất gì.|Phân biệt chủ yếu nhờ vai trò trong scene.|Hai cách đáp tác động nhau, một số wording có nét riêng.|Bỏ attribution vẫn có lexical/pragmatic cues, chemistry có response/repair riêng.|
|Originality & Imagination / O|12|Chỉ là template labels trong packet.|Một prop/gimmick chưa làm đổi xử lý.|Có cách nhìn hoặc triển khai cụ thể ngoài bài học chung.|Premise/treatment/imagery kết hợp thành logic riêng khó thay noun; không legal novelty claim.|
|Visual Storytelling & Humor / H|10|Nghĩa trọng yếu chỉ được kể, hành động không rõ.|Có action nhưng staging hoặc gag thiếu payoff.|Action/prop truyền cause và candidate gag có setup/reveal.|Sequence tưởng tượng bằng text giàu thay đổi thị giác, có economy/counterpoint; timing thực vẫn UNKNOWN.|
|Emotional Quality / M|8|Emotion áp đặt, không có trigger/choice.|Cảm xúc chủ yếu do narrator giải thích.|Response và resolution hợp động cơ, có care/pleasure cụ thể.|Hành động/lời cho phép thấy vulnerability/subtext và payoff tinh tế; không bắt sadness.|
|English Language Quality / L|8|Khó hiểu vì lỗi hoặc referents.|Nhiều câu gượng/mơ hồ.|Idiomatic, rõ, register nhất quán đủ dùng.|Natural, precise, prose/dialogue phục vụ voice mà không over-explain; performance chưa nghe.|
|Audience Suitability / U|5|Chỉ dùng với evidence phù hợp đã có.|Không chấm text proxy như suitability.|UNKNOWN trong vòng này.|Cần riêng evidence về audience, không điền 3 khi thiếu.|
|Production Feasibility / P|5|Chỉ dùng với capability evidence phù hợp.|Không chấm ít props như đã feasible.|UNKNOWN trong vòng này.|Cần probe đúng version/scene; source presence chưa đủ.|

Số điểm dùng **8 dimensions A/E/I/V/O/H/M/L**, coverage 90/100 trọng số; U/P để null/UNKNOWN. Weighted subtotal = Σ(weight×score/5), báo x/90, không gọi x/100. Nếu một dimension text còn UNKNOWN, bỏ subtotal so sánh trực tiếp hoặc giải thích coverage; không imputing. Ranking cùng coverage chỉ là exploratory editorial ordering; công khai ties/mixed prefs và không dùng khoảng chênh nhỏ làm scientific effect. Không áp threshold 80 của proposal cũ vào rubric mới.

Một observation có canonical locator, có thể liên quan nhiều dimensions nhưng lý do phải khác: A causal legibility, E interest, I choice đặc thù, V reciprocal expression, O inventive treatment, H visual mechanism, M emotion, L wording. Không coi số dimensions cùng nhận ra là số nguồn độc lập. Reviewers ghi tradeoff và score uncertainty; không tạo total từ gates.

## Gates và phép thử văn bản

- Child Safety: concrete critical risk → HOLD; không có finding → NO_CRITICAL_TEXT_FLAG_IDENTIFIED, không PASS cho trẻ/render.
- Serious factual error: phân biệt fiction logic với hướng dẫn fact; unresolved consequential issue → HOLD; no claim không phải educational success.
- Copyright/originality integrity: không copy chain đặc trưng; chưa source/legal search → CLEARANCE UNKNOWN, không tự FAIL familiar premise.
- Character Swap Test: thay nhân vật giả định, ghi cái gì mất ở choice/reaction; không coi mọi archetype hoặc interchangeable prop là lỗi.
- Speaker Identification Test: chọn ít câu, bỏ attribution, thử xác định bằng voice hay chỉ situational role. Không đọc lại rồi báo accuracy hoặc blind human test; không percentages từ sample tự chọn.
- Silent Story Test: bỏ narration/đa số dialogue trên giấy, kê visible actions và meaning mất; không gọi là mute/render experiment.

Hồ sơ tối thiểu: story ID/Pxx, observation trực tiếp, inference/alternative, class, source scope, date, severity (BLOCKING/MAJOR/MINOR/OPPORTUNITY), tradeoff. SUPPORTED là judgment có evidence, HYPOTHESIS là expected improvement; actual child/AV outcomes UNKNOWN. Không ép lời thoại ngắn hoặc comedy vào mọi story.
