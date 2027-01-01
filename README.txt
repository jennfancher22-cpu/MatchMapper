MATCHMAPPER 3.0.0 RC8 - January 1, 2027
More compact analysis screens, clearer hub and identified-person explanations

WHAT CHANGED
- Cluster Findings sections are collapsed by default, with meaningful counts
  in their headers. Suggested starting point remains visible.
- Largest direct DNA connections and individual cluster diagrams are also
  collapsed by default. View cluster map remains directly accessible.
- Possible family connection cards collapse individually; their family name,
  evidence priority, identified-person and branch counts remain visible.
- Hub-centered groups are renamed Groups centered on one match
  (hub-centered). Each finding identifies the center of ONE current group.
  Expand it to view actual observed internal pairs and the center's largest
  external peer links. Separate hubs may be related; absent observed internal
  pairs do not mean unrelated or invalidate the genealogy.
- Identified people means DNA matches linked to a GEDCOM person with no
  pending automatic linkage review, counting each tree person once.
  Identification does not verify every ancestral relationship. The same
  reference selection and ranking rules from RC7 remain in place.
- User guide updated. No changes to DNA measurements, topology, research
  projects, rankings, stored tree identities, or schema.

UPDATE
1. Download fresh JSON and raw DNA CSV backups.
2. Extract ZIP and replace ONLY index.html in existing MatchMapper repository.
3. Keep the same deployed URL, profile and browser storage. Confirm RC8.
4. Open Garrett or Ronald > Shared Match Clusters. Suggested research should
   remain visible; expand only a finding or diagram you need.
5. Expand Groups centered on one match, then See observed links in this
   group to distinguish internal links and links to the other groups.
6. Open Analysis to see the condensed family leads.
7. No reimport required.

TESTING
Synthetic tests cover collapsed markup and counts, retained evidence,
inside/outside hub links, preserved ranking and match data. 38 automated
regression suites passed. Full browser visual check not completed:
Chromium executable missing. Live user data were not accessed.
