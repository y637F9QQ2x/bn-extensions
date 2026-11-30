# Binary Ninja Extensions Suite — project rules

This directory holds a suite of commercial-quality Binary Ninja community plugins, each in its own
subdirectory (`<id>/`), plus `meta-repo/` (the `bn-extensions` index repo). These rules apply to any
session working here, on any account or machine. Full engineering spec: `../bn-extensions-design.md`.
Cross-session status / handoff: `HANDOFF.md`.

## Absolute rules (never violate)
- **No AI attribution anywhere.** Never add `Co-Authored-By`, "Generated with Claude", "Anthropic", or
  any AI attribution to commit messages, PR/issue bodies, code, or docs.
- **Author / copyright is `Kazuma Matsumoto`** — in `LICENSE`, `plugin.json` `author`, READMEs, everywhere.
- **GitHub repo description + topics**: set a real description (and make clear it is a *Binary Ninja
  extension/plugin*) and discoverability topics on every repo. Note: `plugin.json` `name` must NOT contain
  "Binary Ninja", "Binja", "plugin", or "extension" (<=64 chars), but the GitHub repo description and
  topics are free of that rule — use them to say "Binary Ninja extension".

## Per-plugin layout (enforced)
`__init__.py` (tiny entrypoint) · `<pkg>/core/` (PURE stdlib, NEVER `import binaryninja`) ·
`<pkg>/bn_adapter.py` · `<pkg>/plugin.py` (`register()`) · `tests/` (with `fake_binaryninja` stand-in) ·
`plugin.json` (pluginmetadataversion 2, api `["python3"]`, author Kazuma Matsumoto, min BN 10601) ·
`LICENSE` (MIT) · `README.md` · `pyproject.toml` · `.gitignore` · `.github/workflows/{release,ci}.yml` ·
`.gitattributes`. `<pkg>` is the id with hyphens -> underscores, EXCEPT `il-rewrite-rules`->`il_rewrite`
and `com-guid-resolver`->`com_guid`. All intra-package imports are relative. No eval/exec/subprocess/
default-network. Parsers bounds-check and raise only the plugin's own ParseError-type exceptions.
Core line+branch coverage >= 90%.

## CI / publishing pitfalls — LOCAL `pytest` GREEN DOES NOT MEAN CI GREEN
GitHub Actions runs `.github/workflows/ci.yml` on every push, across a 12-cell matrix
(ubuntu/macos/windows x Python 3.10-3.13). Two classes of failure bit this project hard:

1. **CRLF line endings on Windows.** Without a `.gitattributes` containing `* text=auto eol=lf`,
   `windows-latest` checks `LICENSE` out as CRLF, and `tests/test_manifest.py` (asserts LICENSE has no
   `\r` and byte-matches `plugin.json` `license.text`, which is LF) fails -> whole matrix red. Ship
   `.gitattributes` (`* text=auto eol=lf`) in the FIRST commit; write `plugin.json`/`LICENSE` as LF.
   To fix an already-pushed repo: add the file, `git add --renormalize .`, commit, and (tag already cut)
   `git tag -f -a 1.0.0`, `git push origin main`, `git push -f origin 1.0.0`.

2. **Environment-dependent tests.** Tests that parse an UNCONTROLLED system binary (e.g. the runner's
   `gh`/`gh.exe` on PATH), assert wall-clock timing (`perf_counter`/`time.time` tight bounds), or need
   the network pass locally but fail on CI (different tool versions/speed/no network). Gate them behind
   an opt-in env var so they SKIP by default (reuse any existing `*_SAMPLES`/`*_REAL` convention, else
   `@pytest.mark.skipif(not os.environ.get("<PKG>_REAL_BINARIES"), ...)`); keep real coverage via BUNDLED
   synthetic fixtures. Widen timing bounds to only catch algorithmic regressions (e.g. 30s). Never delete
   a test — gate it.

3. **Cross-platform / Python-version / concurrency bugs.** The dev machine is Windows + Python 3.14;
   CI runs ubuntu/macos too and Python 3.10-3.13, which exposed REAL source bugs that passed locally:
   `pathlib.Path(name).name` only splits `\` on Windows (use an OS-independent basename:
   `name.replace('\\','/').rsplit('/',1)[-1]`); `csv.writer(..., lineterminator="\n")` does NOT quote a
   field containing a bare `\r` on Python 3.10 but does on 3.11+ (don't "fix" with `StringIO(newline='')`
   — that corrupts data; rely on proper quoting); a non-deterministic lock/ordering race can resolve one
   way on Windows and another on Linux. When a test passes locally but fails on CI, suspect a genuine
   portability/version/concurrency bug FIRST — fix the source, do not just match the test to the buggy output.

4. **GitHub repo-creation rate limit + email flood.** Creating ~10 repos quickly trips
   `GraphQL: You have created too many repositories, too quickly (createRepository)`. Make publish
   idempotent and throttle in small waves with long waits. Every push (main + a force-pushed `1.0.0`
   tag) triggers a full 12-job CI run, so iterating fixes floods the account with failure emails — get
   CI green BEFORE publishing and minimize fix-pushes.

**Pre-publish checklist per repo:** `.gitattributes` LF present · env-dependent tests gated ·
`pytest` 0 failed · core coverage >= 90% · real-BN headless load probe OK (see below) · then publish in
throttled waves · only submit to `Vector35/community-plugins` after the repo's latest CI run is green.

## Verifying a plugin loads against the REAL Binary Ninja API (not just the fake)
BN Personal allows headless `import binaryninja` (real 6.0 API) but BLOCKS headless core ops: `bn.load()`
and the final `PluginCommand.register(...)` raise `RuntimeError("License is not valid...")` — that error
is EXPECTED/benign headless, NOT a plugin defect. To load-test: put the BN `python` dir (machine-specific;
here `...\Vector35\BinaryNinja\python`) and this directory on `sys.path`, wrap the register sinks to
swallow only that license error and record the call, then `importlib.import_module("<hyphenated-dir>")`.
Success = import OK + `register()` runs reaching >=1 command + NO error other than the license gate (any
`ImportError`/`AttributeError`/`TypeError`/missing-attr is a REAL API-incompat bug). Run the probe from a
CLEAN dir (leftover `*.py` in a temp dir shadow stdlib on import) and do NOT use `python -I` (it drops the
`sys.path` you set).
