---
"pnpm": patch
---

When two overrides match the same dependency, pnpm now applies the narrower one if the other selects a hyphen range with a wildcard upper bound, such as `foo@1 - x`. pnpm applied whichever of the two came first in `overrides`.
