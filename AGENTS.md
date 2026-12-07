# Agent notes for the calvin repo

- **After every release** (merging release-please's `chore(main): release X.Y.Z` PR), update the Agensi listing `calvin-find-ambiguities-in-specs-plans-and-prompts` with `update_skill`: send SKILL.md, `examples/*`, and LICENSE as `LICENSE.txt`, with version X.Y.Z and the CHANGELOG.md entry as the changelog.
- **After every change to `assets/calvin.png`**, push it, then set the Agensi logo with `upload_skill_media`, using the raw link pinned to that commit's full hash: `https://raw.githubusercontent.com/clthuang/calvin/<full-sha>/assets/calvin.png`. Never send the `.../main/...` link: Agensi keeps its stored copy when given a link it has already fetched. Then open the listing page and check that the logo changed.
