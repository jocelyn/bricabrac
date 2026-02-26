# Bric-a-Brac

A collection of experimental/draft Eiffel language libraries, tools, and examples by Jocelyn Fiat.

## Cursor Cloud specific instructions

### EiffelStudio Compiler

EiffelStudio is installed at `/home/ubuntu/eiffel/Eiffel_25.12`. Environment variables (`ISE_EIFFEL`, `ISE_PLATFORM`, `PATH`) are configured in `~/.bashrc`.

- The Eiffel compiler command is `ec`.
- Compile a project: `ec -config <project>.ecf -c_compile -batch`
- Compiled binaries are placed in `EIFGENs/<target>/W_code/<binary_name>` relative to the ECF file.

### Building Eiffel projects

- All Eiffel projects are in `src/` (libraries, tools, examples).
- ECF files use Windows-style backslash path separators for `$ISE_LIBRARY` references — the Eiffel compiler handles this transparently on Linux.
- The simplest console-only project to compile and test with is `src/tools/eifgens_finder/eifgens_finder.ecf`.
- Projects using EiffelVision2 (GUI) require an X11/GTK display to run (not to compile). These include: `pop_checker`, `repo_review`, `folder_eraser`, `vision2_extension`.

### Jekyll documentation site

- Two Jekyll configs exist: root `_config.yml` (theme: `jekyll-theme-slate`) and `docs/_config.yml` (theme: `jekyll-theme-architect`).
- Build docs: `cd docs && jekyll build`
- Serve docs: `cd docs && jekyll serve --host 0.0.0.0 --port 4000`
- The markdown files in `docs/` lack Jekyll front matter, so they are served as raw markdown locally (GitHub Pages renders them differently).

### Compile All (CI equivalent)

- Run all compilations: `compile_all -l src -melt -c_compile -clean -log_verbose -list_failures -logdir /tmp/compile_all_logs -compdir /tmp/compile_all_eifgens -options "platform=unix" -ignore src/compile_all_ignore.ini`
- The `compile_all` tool is bundled with EiffelStudio and compiles every target in every `.ecf` file found under the given directory.
- `src/compile_all_ignore.ini` excludes `repo_review` (needs external SVN/XML-RPC/encryption libraries not in the repo).
- GitLab CI configuration is in `.gitlab-ci.yml`.

### Linting / Testing

- There is no formal linter or test framework in this codebase.
- The closest to "lint" is compiling each `.ecf` project with `ec -config <file>.ecf -c_compile -batch` — the compiler reports warnings for obsolete features and type-checking errors.
- There is one test-like file at `src/tools/pop_checker/lib/tests/test_pop_message.e` but no test runner configuration.
