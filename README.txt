MATCHMAPPER v2.17.1 — Opportunity research workspace and descent charts

UPGRADE FROM v2.17.0
1. Finish pending imports and download fresh full JSON and DNA-data CSV
   backups. Keep them private.
2. Extract ZIP and replace ONLY index.html in the existing MatchMapper
   repository and Pages branch/folder. Do not upload to GraveHopper.
3. Refresh the same URL after deployment. Verify v2.17.1, active kit,
   match counts, GEDCOM and research projects. Do not clear browser storage.
4. Open the existing research possibility and review the opportunity.

NEW IN v2.17.1
- Each opportunity has editable Research notes and separate Opportunity
  findings. Save manually or on leaving the field. The Record opportunity
  findings action focuses its own local field, not the combined assessment.
- Saved opportunity work is listed within the possibility. It remains
  available even when a lead disappears from current discovery results.
  Research notes and findings are included in full JSON backups and the
  project report; they are not raw DNA-data CSV records. Combined assessment
  remains separate and shows a collapsed summary of saved opportunity findings.
- Match page research notes are editable in place with save-on-blur and an
  explicit Save research notes button. Copied Ancestry notes are unchanged.
- Open DNA match buttons within the opportunity open the relevant match.
  Open in Ancestry appears when a valid saved Ancestry URL exists.
- Persist the selected opportunity with the research possibility; Return to
  project restores the open opportunity and scrolls to it. Explicit Close
  clears the open selection, not the saved research. If the current lead
  changes, saved work is still accessible; it is not automatically attached
  to a different recorded identity or label.
- Under How the reference people relate to one another, display connected
  descendancy charts using the existing DAG layout: repeated GEDCOM people
  appear once, shared ancestors and converging paths are visible, and link
  status is preserved. The individual relationship details and warnings
  remain available in a collapsed section. Charts show returned recorded
  common-ancestor paths, not proof of DNA attribution.
- Generic for all projects and sides. Additive project fields; existing
  match data and research remain. No database schema or backup format change.
- User guide updated.

TESTING
18 targeted automated suites passed (including simulated storage reload,
return, notes isolation, archived work, and chart convergence/flagged paths).
Real Chromium is unavailable in this environment; live layout and user's
actual database have not been verified.

Previous release notes follow.

MATCHMAPPER v2.17.0 — Guided research opportunities

UPGRADE FROM v2.16.1
1. Finish pending imports and download fresh full JSON and DNA-data CSV backups.
   Keep them private.
2. Extract ZIP. Replace ONLY index.html in the existing MatchMapper GitHub
   repository and Pages branch/folder (not GraveHopper).
3. Refresh the same URL after deployment. Verify v2.17.0, the active kit,
   match counts, GEDCOM and research projects. Do not clear browser storage.
4. Open your research project and possibility. Under Discover missing
   ancestral connections, Start here recommends the next opportunity.
   Click Review research opportunity. The effective research side remains
   the saved project or possibility setting.

NEW IN v2.17.0
- Contextual, question-driven guidance explaining what was found, why it
  matters, what is already known, what to investigate next and when to stop.
  Uses the actual project/possibility question, not a specific family name.
- Review any external family/person or unidentified discovery lead. Show
  the actual imported pair measurements, separate kit vs pair cM, selected
  reference descent paths, closest recorded relationships to the active kit,
  relationships between selected reference people, and identity/page coverage.
- Show both measured legs of bridge matches, existing copied/personal notes,
  tree availability, and recorded alternative/comparison/uncertain routes.
  Unknown measurements remain unknown. Direct pairs and indirect bridges
  remain separate; no inferred parentage or triangulation.
- Focus the existing possibility assessment for recording findings, or open
  match details and assign targeted research only as appropriate. Reviewing
  an opportunity does not assign matches, modify tree links, or change data.
- Open opportunity is retained when returning to the possibility in the same
  app session, if still present in the recalculated analysis. Reload starts
  with the current recommendation; saved projects and findings remain intact.
- Evidence detail is bounded for responsiveness, with stated display limits;
  the original worklists and match details remain available.
- Both paternal and maternal projects use the same guidance and scope.
  In-app guide updated. No database schema or backup format changes.

TESTING
17 targeted automated suites passed. The packaged Chromium test could not
launch because the browser binary is missing. The real browser layout and
user's live DNA database have not been verified.

Previous release notes follow.

MATCHMAPPER v2.16.1 — Project family-side filtering

UPGRADE FROM v2.16.0
1. Finish pending imports and download a fresh full JSON backup and DNA-data CSV
   archive. Keep them private.
2. Extract ZIP. Replace ONLY index.html in the existing MatchMapper repository
   and Pages branch/folder. Do not upload to GraveHopper.
3. Refresh the same URL after deployment. Verify v2.16.1, active kit, match
   counts, GEDCOM and research projects. Do not clear browser storage.
4. Open Research Projects > Investigate each possibility. Under Research side,
   choose the intended Project default (Paternal or Maternal), leave the
   possibility set to Use project default unless it needs a different side,
   then Apply side filters. Check the effective side and discovery results.

NEW IN v2.16.1
- One project-side filter for paternal and maternal projects: references,
  candidate families, shared-match clusters, external discovery pairs,
  unlinked leads, and collection recommendations.
- Uses imported Ancestry side and recorded biological GEDCOM paths relative
  to the active kit's home person, independently tracing each parent.
- Opposite-side people excluded. Both-side or conflicting records are kept
  separately for review rather than counted in side-specific rankings.
  Duplicate reviewed identities with inconsistent labels also require review.
- Unknown-side matches remain eligible as clues, explicitly labeled.
  Uncertain recorded paths may warrant side caution, never ancestry proof.
- The project default and possibility override are saved. All sides is valid
  for unscoped projects; no automatic assumption from titles or group names.
  Existing assignments and saved family selections are preserved.
- Guide updated. No changes to database schema, import or backup format.

TESTING
16 targeted automated suites passed, including mirrored paternal/maternal
fixtures. No live browser or user's actual DNA data verified.

Previous release notes follow.

MATCHMAPPER v2.16.0 — Missing ancestral connections

UPGRADE FROM v2.15.0
1. Finish any pending paste and download a fresh full JSON backup and DNA-data
   CSV archive. Keep both private.
2. Extract the ZIP. Replace ONLY index.html in the existing MatchMapper
   repository and Pages branch/folder (not GraveHopper).
3. Refresh the SAME MatchMapper URL once deployed. Check v2.16.0, active kit,
   match counts, GEDCOM and saved projects. Do not clear browser storage.

NEW IN v2.16.0
- Research Projects > Investigate each possibility > Discover missing
  ancestral connections. Choose the known reference families; their shared
  matches form the selected-family baseline, not new discoveries.
- Search the entire active kit for reviewed linked people outside the
  selected families. Exclude unresolved identity links, broad relatives
  and side discrepancies. Distinct GEDCOM IDs prevent duplicate counts.
- Separate direct observed pairs with a recorded common route, uncertain
  paths, comparison-group connections/recorded alternate routes, and pairs
  without a recorded common ancestor found. No new ancestry is inferred.
- Group external references by recorded family when multiple exclusive
  child branches exist, with individual fallback. Show actual linked match
  records and observed pairs. Grouping is heuristic and non-exhaustive.
- Rank unlinked matches linking selected references AND external gap
  references. Direct observed pairs are distinct from two-hop shared-match
  leads. Baseline-only and alternative/uncertain leads remain accessible
  in separate collapsed lists. Recorded alternative routes to any connected
  target or directly observed target suppress that external identity's
  discovery priority. This is deliberately conservative.
- Selected-family branch details remain available, default collapsed.
  Suggested next step now begins with external gap references, not the
  strongest known-family match. Updated user guide and ranking definitions.
- No changes to existing data schema, assignments, backup formats or imports.
  All analysis is read-only until user explicitly assigns or edits research.
- Recorded routes are possible explanations, not confirmed DNA attribution.
  Shortest recorded paths, ancestry limits and incomplete trees can miss
  possible routes. Shared matches are not chromosome triangulation. Absence
  of a route or pair observation is not evidence of unrelatedness.

TESTING
15 current automated suites passed, including new synthetic direct-gap,
  baseline-only, recorded/flagged/alternative, duplicate/kit exclusion,
  external-family, two-hop, empty-selection, and UI navigation cases.
  Previous v2.15 UI heading assertion was updated to the new discovery view.
  Browser binary unavailable in the workspace; live Chrome layout and real
  user data are not verified.

PREVIOUS RELEASE
MATCHMAPPER v2.15.0 — Question-driven research analysis

UPGRADE FROM v2.14.0
1. Finish an outstanding paste or save resolved rows to retain the issue.
2. Make a fresh full JSON backup and DNA-data CSV archive. Keep them private.
3. Extract this ZIP. Replace ONLY index.html in the MatchMapper repository
   at the existing GitHub Pages branch and folder. Do not upload private data.
4. Refresh the SAME MatchMapper URL after deployment. Confirm v2.15.0, active
   kit, match counts, GEDCOM, recent imports and research projects.
   Do not clear browser storage.

NEW IN v2.15.0
- Research Projects > Investigate each possibility now starts from the
  research question instead of requiring work on already-linked matches.
- Known reference matches are separate from unlinked research leads; the
  compact row shows the match, cM, GEDCOM name, link status and coverage.
- Select up to four recorded families/individuals to examine their child
  branches, closest recorded routes to the kit, shared-match pairs and
  overlaps. Show descent chart opens the same scoped records in Ancestral
  Mapping. Exit project scope restores ordinary mapping settings.
- Clusters and comparisons with other possibilities expose shared-match
  connections without declaring a common ancestor. Overlapping people do
  not count as exclusive pairs. Flagged/marker routes are review-only.
- Prioritize unlinked matches spanning distinct selected families, multiple
  child branches, or other possibilities. Distinct identities and immediate
  family grouping reduce double counting. Criteria-only leads are separate.
- Missing or changed reference pages have their own collection list.
- Existing assignments, research decisions, notes and assessments remain.
  Assign targeted research only if the match has a question to answer.
- Updated in-app guide. Optional question and selected family anchors save
  within the existing hypothesis record. No database schema or backup format
  change. Automatic anchor suggestions are heuristics, not inferred parents.
  Counts depend on recorded descent and observed shared matches, not
  chromosome triangulation. Unobserved pairs are unknown.

TESTING
14 automated suites passed including a new synthetic project-analysis test,
  previous roadmap, import/backup and mapping suites. The v2.14 ranking UI
  was intentionally superseded. Chromium could not launch in this workspace;
  real browser layout and the user's live data have not been verified.

PREVIOUS RELEASE
MATCHMAPPER v2.14.0 — Ranked research match worklists

UPGRADE FROM v2.13.3
1. Finish the current paste or save resolved rows to retain the issue.
2. Download a fresh full JSON backup and DNA-data CSV archive. Store privately.
3. Extract this ZIP. In the MATCHMAPPER repository, replace ONLY index.html
   at the existing GitHub Pages branch and directory. Do not upload the ZIP,
   backup, GEDCOM, CSV, or the documentation files. Wait for deployment.
4. Refresh the SAME MatchMapper URL. Confirm v2.14.0, active kit, counts,
   GEDCOM, recent imports, and your research projects. Do not clear browser data.

NEW IN v2.14.0
- Research Projects > Investigate each possibility: rank leads for that
  particular possibility using observed links to its criterion-matching or
  assigned references, group/text clues, reviewed identity and page coverage.
- Previously researched / queued matches show specific prior-work reasons,
  including other possibility assignments and assessments. Prior work is
  displayed only once, not again in suggested leads. Unrelated global
  descent paths alone no longer place a match in this project worklist.
- Display explicit GEDCOM-link status and actual shared-match coverage,
  saved descent paths and match status. Details opens the match without
  assigning it; Assign retains existing global and project research.
- Ten matches per page in each list; all eligible leads remain available.
- Expand How research leads are prioritized for the scoring definition.
  The score is a heuristic, not ancestry proof or relationship probability.
  Multiple linked people do not necessarily represent independent branches.
- Existing project collection queue ranking is unchanged.
No data engine, schema or backup format changes.

PREVIOUS v2.13.3
- Investigate each possibility lists high, normal, low, then comparison groups.
- Equal priorities retain original order; changing priority updates the list.
- Research notes, evidence, assignments, active selection and stored order retained.
- In-app guide and priority help updated.
No data engine, database schema, or backup format changes.

PREVIOUS v2.13.2
- Shorter Shared DNA, Segments and Predicted relationship cards.
- Compact GEDCOM name/date and Change link/Unlink buttons on the same row
  when space permits; controls wrap on smaller screens.
- Matching gray background and border for the Ancestry details panel.
- All existing information and linking/review functionality retained.
No data engine, database schema, or backup format changes.

PREVIOUS v2.13.1
Copied Ancestry notes are above personal Research notes. Closest recorded
common ancestors (when available) follows the notes, directly above Research
clues. Both sections start collapsed. Expand either when needed.
Note history displays the number of earlier distinct note versions. Expand
Import sources for the pages where that note was encountered. Identical
notes are grouped; source observations and original pasted text are retained.
The most recently observed note is displayed first, which does not establish
when it was edited on Ancestry. Personal research notes remain independent.
No data schema, stored notes, import logic, or backup format changed.

PICK UP WHERE YOU LEFT OFF (v2.13.0)
Home remains the starting screen. The new Resume [tool] button opens the last
used tool. Saved contexts are separate for each kit. Browse filters, DNA
collection filters, network scope, Ancestral Mapping group, search, hierarchy
expansion, selected families/branch, comparison focus and descent context
are remembered in the same browser. Invalid or missing references fall back
to available records. Browser preferences are not part of JSON or CSV backup;
unsaved pasted text is not preserved by this feature.

From Home, Resume collection returns to the last unfinished reviewed, linked
relative opened using DNA tree connections > Import shared matches.
If finished, unavailable or not yet started, Open collection worklist opens
Already linked with Needs collection / review and Collection work first.
The selected group and other worklist filters remain in place. Existing
Return to DNA tree connections works from a resumed collection.

FAMILY-LINE REVIEWS
Investigate a Match > Ancestral Mapping > Family hierarchy > Potential matches.
Expand a lead. Review this family lead saves a status and your notes:
To review, Follow up, Deferred or Reviewed. Filter the suggestions by status.
This is a workflow disposition for a match on a particular recorded hierarchy
path, NOT confirmation of a family relationship or group membership.
The same match on a different family path has a separate review.
Saved family-line reviews (at the top of Ancestral Mapping) is a searchable
journal, including reviews of matches that have since been linked or no
longer appear as potential matches. After a GEDCOM update, a changed identity
or path may no longer attach automatically; the original journal stays saved.
A merge retains the saved reviews under the surviving match.
Research reviews are saved in IndexedDB and full JSON backups, not DNA CSV.

PAGE-COUNT RECONCILIATION
Data & Maintenance > Data integrity > Page-count reconciliation shows matches
with changed numbered-page totals and missing pages in the latest round.
Review the page-total history and next missing page; copy complete pages.
If the total changes 10 > 11 > 10, earlier 10-page coverage no longer counts
for the new 10-page round. All previous match and pair observations and import
history are retained; an identical older page can be imported into a new
round. Complete latest-round coverage clears the reconciliation worklist.
A changed page count is not proof of an unchanged or complete source list.

BACKUP AND VERIFICATION
The existing checked/transactional JSON restore and raw DNA CSV import/export
remain available. The user guide includes the new features and backup scope.
The preceding v2.13.0 automated tests (22 suites) cover synthetic recovery, CSV round-trip,
identity protection, prior releases and new continuity/review/reconciliation
behavior. Real-browser tests could not launch Chromium in the build environment.
Your own database and recovery were not accessed or tested. To finish the
recovery checkpoint, test a fresh backup in a separate empty browser profile
or isolated copy on a different origin; never restore over your live workspace.

For v2.13.1, five targeted automated suites passed, including the new
layout and note-history regression. Live-browser verification remains open.

For v2.13.2, five targeted automated suites passed. Visual verification
in a live browser remains outstanding.
