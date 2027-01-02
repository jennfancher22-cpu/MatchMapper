MATCHMAPPER 3.0.0 RC11 - Uncertainty marker direction

WHAT CHANGED
- A configured uncertainty marker (default 🤔) cautions the marked
  person's links to their parents only. It no longer cautions the links
  from that person to their children solely because the parent is marked.
- A recorded descent ending at the marked common ancestor remains usable
  if no crossed parent-child edge is uncertain. Both spouses may carry
  the marker while their established child branches support that couple.
- A route crossing from the marked person to either of their parents
  remains in the marker-review category, not clean family support.
- Explicit disputed/uncertain parentage links still take precedence.
  An independently validated exact link with evidence clears marker
  caution on that link only. Other uncertain edges remain cautious.
- Directional logic is shared by match analysis, cluster findings,
  ancestral mapping, legacy cluster and project analysis, relationship
  summaries and chart edges. Kit descent charts now color only the
  specific marked parentage edge, not all edges in a cautious route.
- 👪 can coexist with 🤔 and is preserved as part of the imported name.
  Jenn uses 👪 to indicate a DNA match through that person's line; the
  app does not treat that icon as proof of genetic descent or as an
  uncertainty marker by default. Only configured uncertainty markers
  affect marker-based confidence.
- Names, GEDCOM data, saved flags/reviews, projects, notes, imports, DNA
  records, and community assignment logic are unchanged. No markers are
  added or removed automatically. Update personal name markers in FTM
  and sync/export/import normally when desired.

UPDATE
1. Save a fresh JSON and raw DNA CSV backup.
2. Extract the ZIP and replace only index.html in the same repository.
3. Refresh the same deployed URL and confirm v3.0.0-rc11.
4. No GEDCOM reimport required to apply directional marker logic.
5. Reopen Gregory Bond > Analysis; check whether Martin Poling and Rachel
   Wyckoff are supported together, subject to recorded descent and any
   explicit flags. Review paths to their own parents separately.
6. If you change name markers in FTM, import the updated GEDCOM afterward.

TESTING
41 automated regression suites, including synthetic validation of two
marked spouses, independent DNA descendant icons, unflagged child
branches, warning on ancestral parentage, terminal and self paths,
family findings, path-specific graph status, exact validation and dispute
precedence, and unchanged stored data. Live browser rendering and the
personal database were not verified.
