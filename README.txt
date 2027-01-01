MATCHMAPPER 3.0.0 RC1 — January 1, 2027
RELEASE CANDIDATE • DO NOT DEPLOY OVER THE LIVE APP YET

The core redesign builds on the existing MatchMapper v2.18.0 database and
import tools. No FTM/Ancestry writeback, external DNA processing or
destructive database migration. The schema remains 1; project metadata
is additive. Legacy research questions, notes, assignments and hypotheses
are still available in the previous research archive.

WHAT CHANGED
- Home: three meaningful counts, research entry points and project resume.
- Match Analysis: searchable matches, compact tree and shared-page status,
  observed references, family explanations, alternative recorded routes,
  your own descent alongside the other match when available, and notes.
- Cluster Analysis: scope and side controls, cluster cards, ancestral family
  hierarchy, ranked unidentified matches and evidence-backed clues.
- Research Projects: dynamic group membership, individual additions and
  exclusions, graphical views, clues with status and findings, journal,
  report and reanalysis. Saved clue history survives evidence changes.
- Data Management: existing paste import, ambiguity resolution, GEDCOM,
  tree linkage, coverage worklists, duplicate handling, JSON and CSV.
- Updated user guide and consistent match status tags in the new views.

BEFORE ANY LIVE DEPLOYMENT
1. Keep v2.18.0 running. Download its current full JSON backup AND the raw
   DNA CSV archive. Keep both private.
2. Use a separate Chrome profile to open this candidate's index.html
   (or serve it on a separate local origin). Restore a COPY of the JSON
   backup there. Never restore into the live research workspace for testing.
3. Compare kit, match, shared-pair, GEDCOM, project and coverage counts.
   Check saved notes, rejected identities, linked people and project history.
4. Try the two research workflows with existing data, including a match
   with multiple routes, a group, a project and an import retry. Verify
   notes and exclusions persist after reload; verify side filtering.
5. Only when accepted, back up live again, then replace ONLY index.html in
   the existing MatchMapper repository (NOT GraveHopper, TreeSweeper or
   FamilyStories). Keep the same GitHub Pages URL and browser profile.
   Do not publish your JSON backups, CSV, GEDCOM or research files.
6. After deploying, refresh the same URL, verify version and counts.
   Do not clear browser storage. Retain v2.18.0 code and the pre-upgrade
   backup. A code rollback does not roll back the stored data by itself.

This is a candidate, not an authorization to deploy. Automated tests have
been run; real Chrome and actual-workspace acceptance are still required.
