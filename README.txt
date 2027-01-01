MATCHMAPPER 3.0.0 RC3 — January 1, 2027
Feedback refinements to the deployed 3.0.0 RC2.

CHANGES
1. Match Analysis: the match-to-kit relationship appears in the match header,
   deduplicated across recorded common ancestors. If independent routes yield
   different relationships, the distinct labels are shown together. The
   common-ancestor table keeps each person's generation relative to each
   tester and any hypothetical / marker-review caution.
2. Possible family connections: expand the furthest-back recorded ancestral
   couples or individuals and drill down through actual recorded family
   branches. Counts are distinct reviewed people among the focal match's
   observed neighbors on each displayed route. One person may occur on more
   than one branch. No change to clue ranking, inference, or stored data.
3. Cluster maps: view all multi-match clusters together or open one cluster.
   The enlarged network uses detected communities computed from observed
   links, with a new community analysis within the selected cluster. It
   uses separate colored circular islands, with dashed observed cross-group
   links. If no further subgroup is detected, a single island is shown.
   Filled dots are reviewed tree links; hollow dots are not reviewed links.
   A gold ring marks the focus match. Hover or keyboard-focus a dot for
   name, cM to kit, side, GEDCOM link, and shared-match collection status.
   Select a dot to open Match Analysis. Optional Show names, fit width,
   actual size, and zoom. Existing match lists remain available.
   The overview omits unclustered singletons (listed separately).
   Neither graph grouping nor a shared-match pair establishes DNA source.
4. The in-app user guide has been updated.

UPDATE
- Download current JSON and raw DNA CSV backups in the running app.
- Extract this ZIP. Replace ONLY index.html in the existing MatchMapper
  GitHub repository. Keep the same URL, browser profile and storage.
- Verify the header reads v3.0.0-rc3 and original counts, links and projects
  remain intact. Never clear browser storage or upload private data to GitHub.
- Test Darla's match header and nested possible family connections; try View
  cluster map, View full cluster, hover, optional names, zoom and dot click.
- Keep RC2 and the pre-upgrade backup as fallback.

No persisted schema, import, GEDCOM or project data format changes.
33 automated suites passed. Real browser rendering remains a user acceptance
check: the available Chromium launcher has no installed browser binary.
