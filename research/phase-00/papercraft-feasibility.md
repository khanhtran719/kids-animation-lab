# Papercraft feasibility — selected evidence only
R12 report describes actual reference render, not personally verified playback; R13 source code inspected. R10 reports limited pre-production validation. Labels distinguish REPORTED-VERIFIED (historical receipt), IMPLEMENTED-UNVALIDATED for child profile, DOCUMENTED, UNKNOWN, EXTERNAL.
|Capability|Evidence/status|Pilot test|
|---|---|---|
|2D/2.5D layered scene|Reference report / implementation, child aesthetics unvalidated|Two characters in one environment; silhouette/occlusion|
|Rig and pose|R13 arm IK, head gaze, blink IMPLEMENTED|Reach, walk, sit, handoff with no limb disconnect|
|Facial expression/emotional performance|Basic gaze/nod/blink implemented; nuanced emotion UNKNOWN|5 recognizable emotions via pose, face, voice; blind adult read|
|Walk/run cycles|Reference actions documented; child gait UNKNOWN|Loop, transition, no sliding or clipping|
|Object interaction/multi-character|R12 handoff and two-shots reported|Pick up, carry, exchange; continuity across cuts|
|Visual comedy timing|UNKNOWN|60–90s gag with setup/turn/payoff, silent review|
|Dialogue/lip sync|UNKNOWN|Two English voices; mouth shapes/timing test, no assumption of phoneme pipeline|
|Camera, transitions, continuity|R12 291 shots and motion reported; R07 state contract|3 cuts preserve object positions and direction|
|Environment reuse|R12 shared assets reported|Two scenes reuse unchanged IDs|
|English voice|EXTERNAL/UNKNOWN; Vietnamese narration reported|Commercial-license check, intelligibility, pronunciation, consistent voice|
|SFX/music/audio|R12 mix/checks reported; child safety mix and rights unverified|Voice clarity, no startling peaks, license manifest|
|Render/QA|R12 39,667 frames and PTS, AAC/decode checks reported; no general renderer readiness|Short native resolution capture, FFmpeg decode/frame count/audio sync|
## Format recommendation
Hybrid visual-first with sparse natural dialogue + optional short narration; avoid explaining every action. Narration-only quickest adaptation hypothesis but risks illustrated audiobook; dialogue-only requires performance/lip-sync; nonverbal increases acting precision; action-only test without audio. Use equal story beat and time/asset budgets in EXP-006.
Production profile proposal: `kids-animation-v0.1` selects audience/voice/pacing/canon and safety review, shares state/rig/render core, leaves `narrative-cinematic` unchanged. Do not hard-code 18–23 minute target or adult voice speed. No source edits this phase. Representative 60–90s render before full pilot; measure total human hours, revisions, tokens, capture wall time and licensing cost. Historical capture time alone not production cost.
