MATCHMAPPER 3.0.0 RC9 - January 1, 2027
Family analysis for clusters and subclusters

WHAT CHANGED
- Open the full cluster map and expand Cluster family comparison to see
  recorded family support for each displayed main cluster.
- Open an individual full cluster and expand Subcluster family analysis
  to see the exact numbered subgroups in the graph, or the whole cluster
  if no further subgroup was detected.
- Each group shows identified people, unlinked/review-needed match counts,
  best-supported recorded family, recorded child branches, supporting
  matches, alternate family clues and the full membership list.
- Families shared across groups compares recorded child branches and
  observed cross-group links. A shared child branch can appear in
  different network groups; separate graph groups are not proof of separate
  ancestral lines. Groups' evidence may overlap.
- Calculations use reviewed links and clean recorded GEDCOM descent.
  Broad/opposite-side references are excluded from family inference.
  Focus match is not counted. Duplicate tree identities are counted once
  per group and excluded from cross-group comparative evidence.
- Family rankings prioritize multiple distinct child branches, number
  of distinct people, then branch count; comparable support is grouped.
  Alternative families with the same evidence are noted.
- Sections collapse by default. Match lists retain tree/import tags;
  match links open Match Analysis.
- No changes to cluster assignment, measurements, data schema, notes,
  projects, existing rankings or imported DNA records.

UPDATE
1. Download fresh JSON and raw DNA CSV backups.
2. Extract ZIP and replace ONLY index.html in existing MatchMapper repository.
3. Keep the same deployed URL, profile and browser storage. Confirm RC9.
4. Open Garrett > Shared Match Clusters > View cluster map.
   Expand Cluster family comparison and Families shared across groups.
5. Open Cluster 1 > View full cluster > Subcluster family analysis.
   Expand each numbered subgroup to compare families and child branches.
6. No reimport necessary.

TESTING
39 automated regression suites passed. Synthetic data tested group numbering,
same family in different child branches, duplicate identities, limited
evidence, unlinked and pending records, tags, cross-group observed links,
modal HTML, and data preservation. Live user data and browser visual
rendering were not verified.
