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
- Python 3.10+, standard library only; needs `cmake` and `clangd`.
- Layout: `clangd-ready` (entry point) and the `builddb/` package.
- Manual (APA, LaTeX): `docs/manual/` (build with `latexmk`).
- Arch package: `packaging/arch/PKGBUILD` (`makepkg -f`).
- No automated tests; check with `python -m compileall -q builddb`.
