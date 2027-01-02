MATCHMAPPER 3.0.0 RC12 - Direct DNA concentration observations

WHAT CHANGED
- Cluster Findings > Research observations and next steps now includes
  "Largest direct DNA connections concentrated in clusters" when two or
  more observed direct 100+ cM connections occur in the same peer cluster.
- Each finding explains how many qualifying connections fall within the
  cluster, whether it includes the largest, and the most supported
  recorded family, its distinct identified descendants and child branches
  (where available). It recommends a reference by direct cM to the focus,
  not cM to the kit. Tree-link and shared-match import tags are preserved.
- The supporting direct pairs and recorded family matches are separately
  expandable. No family is assigned if recorded support is unavailable.
- For an unidentified focus, this may become the suggested starting point
  when the group contains at least half of the qualifying connections,
  including the largest, and has recorded family support across at least
  two child branches. This encourages researching the focus using a
  reference before importing more lists. Existing priority is unchanged
  for an identified focus or when these evidence conditions are not met.
- Observations are computed from current scope, exclude unresolved pair
  measurement conflicts, and count a reviewed tree identity only once
  for direct connection ranking. Opposite-side and broad kit references
  are not recommended. The 100 cM cutoff is a research aid, not a
  relationship classification. Clusters do not establish the inherited
  DNA source or demonstrate chromosome triangulation.
- No changes to stored data, GEDCOM linking, clustering algorithm,
  imports, projects, notes, or RC11 directional uncertainty rules.

UPDATE
1. Save a fresh JSON and raw DNA CSV backup.
2. Extract the ZIP and replace only index.html in the same repository.
3. Refresh the deployed URL and confirm v3.0.0-rc12.
4. No import or database migration is required.
5. Open Gregory Bond > Shared Match Clusters > Cluster Findings.
   Expand the new observation. Compare the direct pair measurements
   and recorded family evidence with your current data.

TESTING
Regression results are listed in FUNCTIONAL_REVIEW.txt. Synthetic tests
cover the Gregory-style pattern, real graph clustering, pair cM versus
kit cM, family support, ranking, split and unclustered connections,
conflicts, reviewed duplicate identities, linked focus, missing family
evidence, no-focus scope, and no data mutation.
The personal database and live browser rendering have not been verified.

43 of 44 checks passed. The additional legacy v2 project-heading test
fails identically in RC11 and RC12; the active v3 regression suite passes.
