# Agent instructions

## Riverside fork

This repository is Riverside Software's fork of SonarSource's sonarlint-eclipse (branded "CABL - SonarLint Eclipse").

- `origin` = Riverside-Software fork, `upstream` = SonarSource
- One branch per upstream release: `OpenEdge-x.y` (e.g. `OpenEdge-12.6`)
- Depends on the matching fork of sonarlint-core (`../sonarlint-core`, branches `OpenEdge-a.b`, versions `a.b.99001`)

### Tags

- Upstream release tags look like `12.7.0.84850` (`x.y.z.build`). Only these are merged.
- `vX.Y.NNNN` tags (e.g. `v12.6.7702`) are fork release tags. `old/*` and other tags are not relevant.

To merge new upstream releases, use the `merge-upstream` skill (`/merge-upstream [tag]`).

**Never push** unless explicitly asked.
