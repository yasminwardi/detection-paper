# detection-paper

Manuscript for *Corrosion Science*: three-dimensional trajectories of particles ejected from corrosion pits, reconstructed from reflected-light images.

## Structure

| File | Content | Status |
|---|---|---|
| `main.tex` | Title, authors, abstract, keywords; includes the sections | Abstract to write |
| `sections/introduction.tex` | Introduction, 5 paragraphs, 37 references | Verified by Slava (2 Dec 2026) |
| `sections/experimental.tex` | Experimental, with Figs. 1 and 3 of draft 0 | Draft 1 (10 Dec 2026) |
| `sections/results.tex` | Results and discussion | To draft |
| `sections/conclusion.tex` | Conclusion | To draft |
| `references.bib` | All references | |
| `figures/` | Figure PDFs | |

Red `\todo{...}` marks in the text are open points.

## Compile

`latexmk -pdf main.tex`, or Ctrl+Alt+B in VS Code with the LaTeX Workshop extension.

## Workflow (ping-pong)

1. Yasmine pushes a draft to `main`.
2. Slava creates his own branch, corrects, and opens a pull request.
3. Yasmine reviews the corrections, merges, and writes the next part.
