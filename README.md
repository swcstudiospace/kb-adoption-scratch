# kb-adoption-scratch

Scratch repository for the **kb-upgrade template adoption test** (KB
programme Phase C, SPE-48000). This repo adopted the caller workflow
from `swcstudiospace/.github` `workflow-templates/kb-upgrade.yml`
**verbatim, with no hand wiring** — the only repo-side configuration
is the `KB_UPGRADE_EMBED_STUB` repository variable, set only after the
production-mode failure was observed.

The embed stub used here is TEST-ONLY: generations published in this
repo carry deterministic pseudo-embeddings and prove the
trigger/storage/pointer mechanics only. They are not production
embeddings (see SPE-48135).
