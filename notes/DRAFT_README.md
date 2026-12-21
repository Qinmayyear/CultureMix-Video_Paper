# Reading and maintaining this draft

Updated 21 December 2026. Compile `main.tex` with pdfLaTeX and BibTeX, or run `latexmk -pdf main.tex`. Select `main.tex` as the entry point in Overleaf.

**Working question.** Can a model recognize the traditions in a video, link each named element to the evidence for it, and explain how two elements are connected in a specific clip?

## Current design

1. Read the introduction and the worked CMV-044 example in Section 4. This training example is separate from SEA30.
2. Section 3 describes the four pilot sheets. The full-video inventory supports Tasks 1 and 2. Selected windows and all pairs of distinct elements within them support Task 3.
3. Section 4 separates four timing labels from five content labels. Only a context link has a provider. The appendix lists all nine evidence types and boundary cases.
4. Section 5 proposes experiments. The model list, controls, and scoring rules remain subject to review. Red `\todo{...}` markers are indexed in [TODO_INDEX.md](TODO_INDEX.md).
5. Implementation Details, Results and Analysis, Conclusion, Ethical Considerations, Limitations, and Protocol and Release Audit are still empty.

## How to interpret pilot counts

The screening log describes two targets per recording. It records whether the uploader names those targets. It cannot identify how an annotator learned a name. The three returned inventories per recording are independent submissions. Counts of rows and distinct element–type links within submissions precede reconciliation. The 21 proposed contrasts in the screening log do not constitute evidence that a given pair changes its relationship across clips.

For the structural check in Section 3, deduplicate the type codes on each element row. Count an inventory once if two elements each have a type the other lacks. The count describes the annotations. Model predictions are needed to measure actual errors.

## History and references

The November files `DECISIONS_AND_OPEN_QUESTIONS.md`, `PAPER_OUTLINE.md`, and `VALIDATION_REPORT.md` preserve the earlier design and build. The SEA30 workbook Guide and Relation Guide supersede the exploratory six-frame proposal. The current task definitions and pending decisions are in the LaTeX source.

The three `REFERENCE_AUDIT_*.md` files document the original references. The current bibliography also includes [Hao et al. (2016)](https://doi.org/10.1177/0022022116670514) on culture mixing and [TempCompass](https://aclanthology.org/2024.findings-acl.517/) on temporal contrasts. The five content labels are pilot design choices.

MINERVA-Cultural is cited under its proceedings title, CURVE. The draft omits disputed counts. The file `minerva_stale_author_export.bib` is an audit record only.
