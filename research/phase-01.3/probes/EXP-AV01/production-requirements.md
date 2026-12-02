# Production demand matrix

Ngày 03/12/2026. [Capability audit](../../papercraft-capability-audit.md) có snapshot/locators/classification. Requirements ≠ demonstrated capabilities.

|ID|Nhóm|Requirement bắt buộc|Capability refs|Suggested implementation / verification|
|---|---|---|---|---|
|D01|Characters/rig|Clover paw/ear intent và rùa bốn chân/head/reach; thiết kế pending|CAP02,CAP03|Animal pose/path card trước sequence; không reuse humanoid nguyên xi|
|D02|Props/environment|Cloth, two cups, plate/sandwiches, jug/daisies, basket/lettuce, stool; clear garden path|CAP06,CAP13|Registry instances, anchors và scale; lightweight stylisation là option|
|D03|Action/ownership|Basket arm→mai→grass; leaf basket→mouth; cups/jug/cloth→grass; picnic rotates coherently|CAP04,CAP07|Authored path/contact groups có thể; physics không là requirement|
|D04|Rendering/camera|Khăn giấu body khỏi Clover, không giấu cue khỏi audience; soft face light, đồ không xuyên nhau|CAP05,CAP07|Mỗi beat xem eye-line và load footprint; không orbit thay action|
|D05|Audio|No dialogue/narration; shuffle, soft contact, leaf crunch, garden tone; sparse music optional|CAP10,CAP12|SFX có provenance và sync; fully silent copy diagnostic riêng|

Các cast/props trên là minimum scope; material variants/anchors ghi registry film-local, shared artwork reuse chỉ khi provenance và design fit được kiểm. Chưa rig/art approval. Environment layout/lighting/camera/representation là production decisions dưới invariants. Không bắt simulation hoặc xây engine. Channel kids/format kids-story chỉ target candidates; age 5–7 resolution BLOCKED, không tạo effective profile giả hoặc dùng5–6 thay brief. Audio không thoại có thể có tone/SFX; không thêm narrator vì pipeline hiện tại khó xử lý im lặng.
