# doc-clangd-ready: documentation repository

SPLIT LAYOUT. The original single repository (clangdReady) was split into three independent sibling repositories
without history. Old path -> new location:

- program files (clangd-ready, builddb/, packaging/) -> src-clangd-ready/ (same relative paths)
- README.md, docs/manual/ (LaTeX manual), idea.md -> doc-clangd-ready/ (this repository, same relative paths)
- tests / smoke checks -> test-clangd-ready/ (it has no tests of its own in the original; the split adds smoke tests)

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
Build the manual with: cd docs/manual && latexmk -lualatex main.tex
