MATCHMAPPER 3.0.0 RC5 — January 1, 2027
Cluster visibility and consolidated recorded common ancestors.

CHANGES
- Full cluster map and individual subcluster diagrams display reviewed GEDCOM
  names when available. Unreviewed or unresolved identities retain their
  Ancestry names. Hover shows both name and username where different, cM to kit,
  identity and page-coverage status.
- Find a match searches both names throughout the imported cluster scope.
  Select a result to locate it with a purple highlight and visible name.
  Results indicate their main cluster or unclustered status. Searching for
  another cluster from a full-cluster view opens that cluster and highlights
  the dot. Return to the full map using View all clusters.
- Observed pair cM is visually encoded by line width (under 100, 100+, 400+,
  1000+ cM); dashed links still cross communities. Hover now provides up to
  five largest observed pair links of 100+ cM, including cross-cluster
  connections. Select a connected name to locate it.
- The underlying community algorithm remains unchanged: it uses observed
  link topology, not cM or tree relationships. Close relatives may therefore
  belong to different communities. A community is not a proven ancestral
  line. No new pair observations are inferred.
- Recorded common ancestors are consolidated by actual GEDCOM ID, not name.
  Consecutive great-grandparent generations are shown as a range; gaps
  are listed explicitly. Expand the path count to review original generation
  combinations and individual path caution statuses. The full descent
  diagram, individual path data and relationship header remain unchanged.
- In-app guide updated. Site data schema, imports and research projects
  are unchanged.

UPDATE
- Download a fresh JSON and raw DNA CSV backup before deployment.
- Extract this ZIP and replace ONLY index.html in the existing MatchMapper
  repository. Keep the same deployed URL, profile and browser storage.
- Confirm v3.0.0-rc5 and unchanged counts/links/research projects.
- Test Garrett: find Micah Ball or mball96 in View cluster map. Check his
  large observed connections to Garrett and June. Open an individual
  cluster, search for a match from another cluster and verify navigation.
- Check Sarah Wells and Martin Poling each appear once, with their displayed
  generation range and expandable path breakdown. Review the descent chart.
- Never upload private GEDCOM, backups or DNA archives to GitHub.
- Keep RC4 and the pre-upgrade backup as fallback.

35 automated suites passed; final v3 tests rerun after minor navigation
polish. No live private data accessed. Real-browser rendering remains a
user acceptance check; the Chromium executable is not installed here.
