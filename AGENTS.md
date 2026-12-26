# doc_ClangdReady: documentation repository

SPLIT LAYOUT. The original single repository (clangdReady) was split into three independent sibling repositories
without history. Old path -> new location:

- program files -> src_ClangdReady/ (C++20 since 1.0.0: CMakeLists.txt, include/, src/; the former Python builddb/ is kept as the oracle in test_ClangdReady/reference_python; packaging is test_ClangdReady/packaging)
- README.md, docs/manual/ (LaTeX manual), idea.md -> doc_ClangdReady/ (this repository, same relative paths)
- tests -> test_ClangdReady/ (C++ unit, CLI, conformance and parity tests, fixtures, Python oracle)

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
Build the manual with: cd docs/manual && latexmk -lualatex main.tex
