# AI Math Proofs

**[Browse the proof index](https://ldlmsustt-lang.github.io/ai-math-proofs/)** · [Review guide](https://ldlmsustt-lang.github.io/ai-math-proofs/#review) · [Report a correction](https://github.com/ldlmsustt-lang/ai-math-proofs/issues/new)

This archive collects mathematical problems solved with AI. Each entry names the original problem, states the result, and links to a complete proof. It records which parts came from AI, what people contributed, and how the argument was checked.

A reader can search by problem number, title, topic, author, or model. The index links directly to the paper and to its PDF. Each paper page includes a suggested citation and BibTeX.

## Review guide

| Status | What it means |
| --- | --- |
| Proposed | The argument is complete as written. Independent verification is pending. |
| Human-checked | A person has checked the entire proof. The entry describes that review. |
| Formally verified | A proof assistant has checked the stated formalization. The entry links to the code and records the environment and assumptions. |
| Withdrawn | A gap or other issue invalidates the claim. The page remains available with a dated explanation. |

The status describes the checks performed on that version. It makes no claim of priority or journal peer review. Please report gaps, missing references, and earlier solutions in [Issues](https://github.com/ldlmsustt-lang/ai-math-proofs/issues), citing the version and the specific step.

## Adding a proof

**This repository is public.** Prepare drafts, reviews and model transcripts outside it. Only commit material cleared for public release. Files excluded from the website are still visible on GitHub.

1. Choose a short, permanent folder name such as `papers/source-problem-number/`. Copy [entry-template.txt](entry-template.txt) into it as `index.md`. Fill in the fields between the two lines of three dashes and the Markdown sections below. Use a quoted ISO date such as `"2026-01-15"` for the first release, and one of the status labels above.
2. Put the exact problem identifier and its usual name in the title or abstract. Include common search terms in `keywords`. Use only actual authors in `authors`, e.g. `["Given Family", "Given Family"]`. Leave it empty if there is no author to credit. Describe AI and editorial work in their respective fields. Leave `doi` empty unless the paper has one.
3. Save the full paper in that folder as `proof.pdf`. The [LaTeX template](paper-template.tex) is optional. Use searchable text, a large title, author line if applicable, date, and a References section. Keep the PDF under 5 MB for [Google Scholar](https://scholar.google.com/intl/en/scholar/inclusion.html).
4. Commit the two files together on `main`. GitHub Pages builds the index, paper page, PDF links, and [sitemap](https://ldlmsustt-lang.github.io/ai-math-proofs/sitemap.xml) automatically. Check the live page and PDF, then link the paper from a publications page. Search engines decide what to index.

For a revision, keep the same folder and original release date, increment the version, replace the PDF, update the review status and record the changes with dates. To withdraw a proof, set its status to `Withdrawn`, explain why in `verification`, and remove the obsolete PDF from the current tree. Earlier commits remain public.
