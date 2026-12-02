# Proposed local-first architecture (no implementation)
Kids Animation Lab owns story + canon; Papercraft owns production assets, shots, animation/audio/render. Narrative Lab remains independent. Cross-boundary is versioned file package, not an API dependency or shared database.
```
kids-animation-lab/
  AGENTS.md                # governance and routing
  docs/                    # decisions, scope, operating guide
  research/                # source register, corpus metadata, synthesis
  standards/               # approved domain standards and rubrics
  experiments/             # frozen input, protocol, outputs, blind review
  series/<series-id>/      # bible, canon, episode index
    episodes/<episode-id>/ # brief, design, script versions, review, package
  studio/                  # coordinator instructions; state contract only initially
  skills/                  # admitted skills after evidence
  templates/               # minimal intake/review/handoff forms
  tests/                   # negative fixture checks when validator exists
```
Keep architecture/contracts/workflows in docs or studio; patterns/knowledge inside research; benchmarks inside standards/experiments; agents configs only when admitted; evaluations/validations inside experiments and episode review; handoff inside episode; reports inside docs. Avoid 20 empty directories.
Artifact lifecycle: draft → ready → frozen; revision creates new path/version/hash, dependent reviews become stale. One writer/owner, reviewers write separate findings. Task packet scope/input hashes/output paths/time/stop; reserve before run, bounded two attempts, reconcile interrupted tasks, do not refund cost. Human approval names exact artifact/hash. State mechanics never prove truth/quality; no daemon/database needed. Reuse contract design from R03/R07 but start with Markdown/JSON checklists, promote minimal validator only after pilot. Load only series brief, relevant canon, current episode and needed sources; no whole corpus every call. Record external tool access, assumptions and budget.
