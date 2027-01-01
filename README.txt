MATCHMAPPER 3.0.0 RC4 — January 1, 2027
Match Analysis: prioritized possible family connections.

CHANGES
- Concise family lead cards replace the nested ancestor catalog in Match
  Analysis. Five prioritized leads are displayed, with other distinct leads
  expandable. Family Mapping and the complete observed reference list remain.
- Prioritization uses distinct exclusive recorded child branches first,
  observed reference-to-reference cross-branch pairs, and capped contributions
  from number of distinct reviewed people and observed reference communities.
  Strong: 3+ exclusive branches and a cross-branch observed pair.
  Promising: 2+ exclusive branches (unless Strong).
  Limited: 0–1 exclusive branches.
  These are research priorities, not DNA relationship probabilities.
- Count each reviewed person once; multiple matching records are not
  independent references. Flagged/proposed paths and opposite-side or broad
  references do not contribute to ranking.
- Suppress older and nested candidates only when their actual recorded
  routes repeat the represented family evidence. Preserve distinct
  alternate ancestry routes even when supporting identities overlap.
- Identified match: distinguish evidence that fits recorded common-ancestor
  routes from additional or overlapping alternative explanations.
- Explain the kit's recorded direct descent, number of references and branches,
  observed reference pair links, reported pair cM range, and overlap.
  Supporting reference matches are expandable by exclusive child branch.
  Each lead has a descent chart showing recorded reference routes, kit
  descent when available, and focal match descent when recorded.
  Missing or uncertain paths are not drawn as proven.
- The compare-family tool, shared-match clusters, imports, data, research
  projects and the Family Mapping hierarchy are preserved.

UPDATE
- Download current JSON and raw DNA CSV backups before deployment.
- Extract this ZIP and replace ONLY index.html in the existing MatchMapper
  GitHub repository. Use the same deployed URL, browser profile and storage.
- Confirm v3.0.0-rc4 and unchanged match counts, links and research projects.
- Try an identified match and an unidentified match in Match Analysis.
  Review the first few family leads, supporting matches and charts.
- Keep RC3 and the pre-upgrade backup. Never upload a GEDCOM, DNA archive,
  backup or private research files to GitHub.

No persisted schema changes. 34 automated suites passed; final v3 tests
rerun after adding kit-path context. Browser visual verification and use with
the private live data remain user acceptance checks.
