# clangdReady

`clangd-ready` makes the `clangd` language server work across a whole
workspace of C/C++ CMake projects. It discovers the projects (including nested
third-party trees and Android NDK builds), configures those without a
compilation database, merges all databases into one under a cache folder,
writes a `.clangd` pointing at it, and verifies the result.

- Commands: `up`, `ensure` (only when stale), `check`, `status`, `doctor`,
  `diagnose FILE`; `-w DIR` selects the workspace, `--dry-run` writes nothing.
- It never overwrites a foreign `.clangd` or `compile_commands.json` without
  `--force` (then a backup is kept) and never edits source code.
- C++20 program, no third-party library (ported from Python in 1.0.0); needs `cmake` and `clangd` (package `clang`).
- Layout: `src_ClangdReady` (the program), `test_ClangdReady` (tests, Python oracle, packaging), this repository (docs).
- Manual (APA, LaTeX): `docs/manual/` (build with `latexmk`).
- Arch package: `test_ClangdReady/packaging/arch/PKGBUILD` (`makepkg -f`); the user installs the `.pkg.tar.zst`.
- Tests: `cmake -S test_ClangdReady -B build && cmake --build build && ctest --test-dir build`.
