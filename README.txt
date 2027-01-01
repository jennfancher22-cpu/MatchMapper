MATCHMAPPER 3.0.0 RC2 — January 1, 2027
Feedback refinement of the deployed 3.0.0 RC1.

CHANGES
1. Header uses the same content width and horizontal padding as the page.
2. Reviewed DNA identity and GEDCOM person are displayed in one diagram box,
   including the kit home person. Match name, cM, available cluster and
   route count are preserved. Multiple DNA records can share one person
   box; a proposed/unresolved identity is not silently merged.
3. Recorded connection to you separates each ancestor's generation relative
   to the kit and match from the actual match-to-kit cousin relationship.
4. Match Analysis descent paths start at the first common ancestor for each
   distinct pair of recorded paths. Older ancestors that just extend that
   same intersection are omitted; independent alternate routes are retained.
5. Click a cluster preview or View full cluster to see every member, all
   observed internal links, names, cM and tree-link status. Zoom, fit width,
   actual size and click a name to open Match Analysis. The separate match
   list and connection details remain available.

UPDATE
- Download current JSON and raw DNA CSV backups from the running app.
- Extract this ZIP. In the existing MatchMapper GitHub repository, replace
  ONLY index.html. Keep the same deployed URL, profile and browser storage.
- Verify the header reads v3.0.0-rc2 and that original counts, links and
  projects are intact. Do not clear browser storage, or upload any backups,
  GEDCOMs, DNA archives or private research files to GitHub.
- Revisit Darla's Analysis and Descent Paths, Mabel's focused family chart,
  and the shared-match cluster viewer. Continue the real research acceptance
  checklist. Keep RC1 and the pre-upgrade backup as fallback.

No change to persisted schema, imports, project records or database engine.
Automated tests passed; actual Chrome rendering and Jenn's private live
data remain acceptance checks. This remains a release candidate.
