# OS-A03 v1.0 validation

Status: PASS for local build checks. Owner approved 8 December 2026 for release as v1.0. Version 1.0 rebuild: version text and file names updated; lesson re-exported through LibreOffice (57 pages); six short assets and the learner edition rebuilt with pandoc and XeLaTeX; notebook code re-run (guardrail tests passed).

- **Canonical lesson:** 57 pages, rebuilt from a Markdown reconstruction of the v0.2 PDF through Word and LibreOffice, as the v0.2 lesson was produced. A word-level comparison between the original v0.2 PDF and a rebuild of the unedited reconstruction matched 98.9 percent; the remaining differences were table-header reading order, headers repeated across page breaks and hyphens at line ends, with no lost text found. The v0.3 edits were then applied by a script that fails if any edit does not match exactly once. The corrected Principle 6 text is present and the erroneous text is absent.
- **Typography:** the Word source specifies Noto Serif and Carlito as in v0.2. Noto Serif was not installed in the build environment, so this PDF uses DejaVu Serif for body text. Re-exporting the Word source on a machine with Noto Serif reproduces the v0.2 typography exactly.
- **Short assets:** six PDFs rebuilt with pandoc and XeLaTeX in DejaVu Sans, the same pipeline and font as v0.2; pages were rendered and inspected.
- **Notebook:** all code cells executed for each of five synthetic cases in a clean temporary directory with no adjacent data files; each run wrote a candidate output, blocked automatic approval and passed all guardrail assertions, including the v0.3 checks on principle numbering, screen completeness and escalation of Principle 7.
- **Presentation:** 24 slides with speaker notes; two new chapter slides cloned from existing slide designs; footers and note chapter numbers renumbered; sampled slides rendered and inspected.
- **Website:** template and asset-list snippet only; not run against the Django project. Run `py manage.py check` and the catalog tests after applying.
- No website URL or repository release has been verified. Local authority placeholders P01 to P05 remain synthetic.
