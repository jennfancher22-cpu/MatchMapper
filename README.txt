MATCHMAPPER v2.12.0 — Data protection and research continuity

UPGRADE FROM v2.11.0 (or v2.10.3)
1. Finish the current paste or save resolved rows to retain the issue.
2. Download a fresh full JSON backup and a DNA-data CSV archive.
3. Keep these files private. Never upload your DNA, GEDCOM or backups to GitHub.
4. Extract this ZIP and replace ONLY index.html at your existing GitHub Pages
   repository, branch and directory. Wait for deployment; refresh the SAME URL.
5. Confirm v2.12.0 and check kit, match counts, GEDCOM and recent imports.
   Do not clear browser storage.

PAGE COVERAGE
A numbered paste now records whether the parsed row count satisfies the
page requirements. Nonfinal pages must have the advertised number of rows;
a final page can contain fewer rows (at least one). Missing pagination
metadata cannot establish complete coverage. A row count is not proof that
Ancestry's current results have not changed or that every final-page row
was copied.

An incomplete manual paste can still save observed DNA matches and pairs;
the button explicitly says observations only. It will not credit a full
page. The existing unresolved-identity partial-save/retry workflow remains.
After copying a full page, its coverage is credited and existing matching
identities and observations are retained without duplicate matching records.

Older records are evaluated against their retained original source without
rewriting or deleting their observations. Missing or unverifiable pages
appear in the existing Data integrity > Missing imported pages list and
linked DNA collection progress. A complete replacement page clears the
unverified flag for that page and page total. Counts may therefore decrease
on upgrade even though no match or pair has been deleted.

BACKUP PROTECTION
Data & backup > Check backup file checks the JSON structure and basic
references and reports counts without changing the current workspace.
It does not test a storage write or prove all genealogical data is correct.

Restore backup validates the file and shows the proposed/current counts
before confirmation. It writes the replacement into a single IndexedDB
transaction, reads back and compares the stored snapshot within that
transaction, and aborts if verification fails. Only after transaction
completion does it replace the active in-memory workspace. Keep a separate
current JSON backup before any restore. Test real recovery using an
isolated browser profile, never your working research workspace.

Research progress on Home now uses the same roadmap calculation as
Research Projects; the recent discoveries include roadmap journal entries.
Changing or creating a kit with an unsaved paste now prompts you first.
Cancel preserves the paste; confirming intentionally discards it.

The in-app user guide has been updated. No IndexedDB schema or backup
format change. New page status fields are additive and included in CSV
and JSON exports.

TESTING
21 current automated suites passed, including a new transactional storage
simulation (quota/write failure, verification mismatch, success and reload).
Browser-specific tests and obsolete pre-roadmap tests were not run.
No live browser or user database was accessed.
