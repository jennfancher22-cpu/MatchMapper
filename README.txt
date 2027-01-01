MATCHMAPPER 3.0.0 RC6 - January 1, 2027
Focus-based shared-match communities

WHAT CHANGED
- In Match Analysis > Shared Match Clusters and Cluster Analysis > Specific
  match, the selected match is a visual focus, NOT a community member.
  Only observed pairs among other matches determine their communities.
  This avoids artificial star clusters made solely of links to the focus.
- All observed focus pairs are retained in gold on the full map. Larger
  direct connections (100+ cM) appear separately in descending pair-cM
  order with tree/import status and cluster or unclustered designation.
  Pair cM is not the cM to your kit. 100 cM is a display threshold, not a
  relationship classification. Community detection remains unweighted.
- Unclustered people appear in a neutral area, not a colored community.
  Their actual links and names/aliases remain searchable. Individual
  cluster details show the focus separately and calculate subclusters
  using peer links only. Cards report internal peer links and focus links
  separately. Full map includes every person in the selected match scope.
- A collapsible explanation is available on the cluster page, in the full
  graph and the user guide. No observed peer link is unknown, not zero DNA.
  Complete shared-match pages for the focus do not establish complete
  observations between other matches. Clusters are not proven family lines.
- Other group/project/all-match clustering retains RC5 behavior.
- No changes to data schema, imports, GEDCOM, existing notes or backups.

UPDATE
1. Download fresh JSON and raw DNA CSV backups.
2. Extract this ZIP and replace ONLY index.html in the existing MatchMapper
   repository. Keep the same deployed URL, browser profile and storage.
3. Confirm v3.0.0-rc6, counts and links. No reimport is required.
4. Open Garrett Ball > Shared Match Clusters > View cluster map. Garrett
   should be shown separately from peer groups. Search for Micah Ball or
   mball96 and June V. Wilson / WilsonJuneBug. Their observed direct pair
   measurements should remain visible regardless of community placement.
5. Review the unclustered area and the explanation; it is not evidence that
   these matches are unrelated. The exact new groups depend on the full
   imported data, not the screenshot.

TESTING
36 automated regression suites passed, including a synthetic star graph,
two peer communities, largest pair measurements, searching and locating
unclustered entries, specific-match scope consistency and state preservation.
Real-browser test could not launch Chromium (browser executable missing).
Live user data has not been accessed or changed.
