# HANDOFF

**Updated:** 2026-11-29 | **Branch:** master | **Upstream:** e0c55f45 | **Delivery target:** fork/master

## State
2026-11-29: merged 53 upstream commits after `7e0f72b5` through `e0c55f45` (release notes v9.8.8 to v9.9.0: Auto-recaption that corrects your caption (on by default), multi-frame clip captions, LoRA Royale's Starred epochs, Studio per-pane rendering status, mix-rank save and the Save card's error, the Captions tab's loss-watch verdicts and filter, block swap with mixed Linears, kohya `ss_*` training metadata in every saved LoRA, collapsible sidebar groups, Find duplicate pictures, compact Krea 2 text cache, deleted Detail crops staying deleted, the per-step loss-log rate, Make masks' Stop, mask saving while training, the sample prompt on each preview, the remembered Download folder, CAME back as an optimizer and as the Style presets' recipe, LoKR factor in the Run summary). All adopted. No `requirements.txt` or `pyproject.toml` change. One conflict, `src/fizgig/web/studio.py` `save()`: kept upstream's `save_error`/`save_n` reset (#413) and the fork's `primary` sent to the worker. Caught in the sweep: upstream's new `_remember_download_dir` in `web/app_window.py` wrote prefs.json through the non-strict `_prefs()`, so an unreadable file would have been saved over; it now uses `_prefs(strict=True)` like the fork's other window writers. Each of the 31 fork-changed files carries the same fork delta against upstream as before the merge (the `docs/NEWS.md` blank-line deletion included); both lazy-torch patches hold, CAME is imported inside `create_optimizer`, and the four `rfile.read` sites and nine `_raw(` uses are unchanged. The two merges after the last record (`e9eda802`, `c7040669`, 2026-11-25) brought upstream `b3d07e55` and `7e0f72b5` without a record here.

Gates, static only: compile of 508 tracked Python files and `node --check` on `app.js` and `qrcode.js` pass; whole-tree ruff F821/F822/F823 reports the same 8 findings as before the merge and none in the changed files; no conflict markers; `git diff --check` clean (upstream's new `checks/test_duplicates.py` ends with a blank line). An import of `fizgig.web.server` after `isolate` loads no torch. **pytest and unittest were not run, by user instruction.** No GPU work or app startup was exercised.

## Earlier: 2026-11-25 sync
2026-11-25: merged 35 upstream commits after `43c88d82` through `da5b9e94` (release notes v9.8.6 and v9.8.7: Pillow 13.0.0, fast PNG orientation check in Captions, H3 Image reference Strength and On/Off Speed boost, AMD tiled Qwen-Image VAE decode, latent-cache release and banded convolutions, drag and drop onto Upload boxes, preview LoRAs parked on the CPU under block swap, opt-in Krea 2 pinned swap and Faster block swap (send-only), Preferences' Speed-ups for your graphics card, the WebView2 browser fallback that stops Fizgig once the browser closes, LoRA Isolation side-by-sides, the server output log). All adopted, no conflicts. Every fork-added line in the 7 fork-patched files is still present; both lazy-torch patches hold (`checks/test_serve.py` passes) and `rfile.read` call sites are unchanged.

Gates, CPU-only as below: compile of 486 tracked Python files and `node --check` pass. ruff F821/F811/F401/F841 on the changed files adds one finding, an unused `os` import in upstream's new `checks/test_server_log_cap.py`. pytest: 31 failed, 1157 passed, 9 errors, against a pre-merge 30 failed, 1004 passed, 8 errors. The two new ones are `checks/test_cache_rocm_release.py` (collection) and one test in `checks/test_h3_image_reference_strength.py`, both `No module named 'toml'` and the same on pure upstream. venv unittest: 215 ran, 4 failures, 74 errors against 205, 4, 64; the 10 new errors are new function-based upstream modules that need pytest, plus the `test_bad_names_refused` socket flake, which passed three reruns. **`requirements.txt` now pins pillow 13.0.0; `venv` and the system Python are still on 12.3.0 and were not updated.** No GPU work or app startup was exercised.

## Earlier: 2026-11-23 sync
2026-11-23: merged 58 upstream commits after `4376030e` through `43c88d82` (release notes v9.8.3 to v9.8.5: Frankenstein mode for H3 Image + H3 video, the simulated-GPU memory checks, primary LoRA swap without a reload, Studio in two tabs, AMD MIOpen database paths and `FIZGIG_MIOPEN=0`, offline tokenizers, GGUF header refusal, H3 Image Speed boost, edit-model reference sizing). All adopted. One conflict, `src/fizgig/web/studio.py` `loaded` event: kept upstream's Frankenstein fields and the fork's `used=time.time()` for idle unload. Every other fork-added line in the 6 files both sides touched is still present, and both lazy-torch patches and the 16 MB raw-body cap are intact.

Gates, CPU-only (`CUDA_VISIBLE_DEVICES=-1`, temporary `TEMP`, system Python with torch 2.10.0+cu130, `--continue-on-collection-errors`): compile of 471 tracked Python files and `node --check` pass. pytest on the merged tree: 30 failed, 1004 passed, 8 collection errors, against a pre-merge 98 failed, 861 passed, 8 errors. The only new failures are 3 in upstream's new `checks/test_offline_tokenizers.py` (no `tokenizers` package here), which fail the same way on pure upstream. No GPU work, app startup or Frankenstein run was exercised.

## Earlier: 2026-11-20 second sync
2026-11-20: merged six commits from `origin/master` after `8c28881b` through `4376030e`. Adopted all six: the Windows chooser preference (`cddd3655`), queue and per-folder LoRA names (`d8a0e487`), Vimoo Glyph-ByT5 download and conversion (`b67b3527`), and three Studio pane fixes (`a0e2f9a7`, `bf04ccd5`, `4376030e`). No conflicts. Both sides' changed lines survived in `server.py` and `app.js`, the only files changed by both sides.

Static checks passed: 455 tracked Python files compiled in memory (452 before the merge), both Web UI scripts parsed, and conflict-marker and whitespace checks were clean. Unittest, pytest, and runtime checks remain open. Vimoo helper prefetch uses the default revision. The tokenizer loader requests a pinned revision, so offline first use remains unverified.

## Earlier: first 2026-11-20 sync
2026-11-20: merged 186 upstream commits after 89a0ac16 through 8c28881b (release notes v9.7.6 to v9.8.2). Conflicts in `server.py`, `studio.py` and `app.js`: fork start warnings, idle unload and Studio-save refusal kept; upstream GPU wait, load id and no-LoRA save refusal kept. Compile of 456 tracked Python files and `node --check` on `app.js` and `qrcode.js` passed. No GPU work.

## Earlier: 2026-11-16 sync
2026-11-16: merged 46 upstream commits after b3a892f6 through 89a0ac16 (release notes v9.7.2 to v9.7.5: H3 Image LCM sampler and 4-bit block swap on small cards, int8 on any pruned H3 file, Automagic v4 working rate, AMD/ROCm device pick and masked-attention fixes, Gizmo Prepare a folder and crop rework, run-history purge). All adopted. One conflict, `src/fizgig/web/studio.py`: the fork's idle unload and upstream's `studio_options`/`studio_tokens` are disjoint and both kept. Every fork-added line in the 7 files both sides touched is still present. Caught in the clean-merge sweep: upstream's new `@torch.no_grad()` on `automagic4_brakes` ran at import in `training/optimizers.py`, where the fork imports torch lazily, so importing the web server raised `NameError: torch` with or without torch installed; it now imports torch inside the call (see Fork changes). Gates, CPU-only with temporary `TEMP` in a fresh clone using the system Python (no `venv`, no torch): compile of 382 files and `node --check` pass; pytest 608 passed, 10 failed, 2 errors against a pre-merge 547 passed, 6 failed, 2 errors. Every new failure is in a new upstream check (`test_h3_16bit_int8`, `test_krea2_sageattention`, `test_stream_4bit_plan`) and fails the same way on pure upstream here (no `toml`, a cp1252 read on Windows); `test_files.Uploads.test_bad_names_refused` is the known Windows socket flake. No GPU work, app startup or pods were exercised.

## Earlier: 2026-11-09 sync
2026-11-09: merged 62 upstream commits after 82fdeb26 through 28c7315d (release notes v9.2.6 to v9.4.0: Training maps, the trigger-word map, Maps in Studio, the fine-tune optimizer choice, Adafactor, the Cosmic Pigeon and Deep Space themes). All adopted, no conflicts; every fork-added line in the 8 files both sides touched is still present. One new fork patch on top: Studio's idle unload waits for a map (see Fork changes). Gates, CPU-only with temporary `TEMP`: compile of 330 files and `node --check` pass; pytest 454 passed with 78 subtests (baseline 453 and 77) and unittest 101 OK (baseline 100), the increases being the Studio patch's own checks; ruff F821/F811 reports the same 10 findings (one moved line). **`venv` is still on torch 2.10.0+cu128 while upstream requires PyTorch 2.15 with CUDA 13.4.** No GPU work, app startup or pods were exercised, so Training maps and Studio maps have not been run on a real model.

## Earlier: 2026-11-08 sync
2026-11-08: merged 174 upstream commits after a4966e37 through 82fdeb26 (past release notes v9.2.5). All adopted, no conflicts; every fork-added line in the 7 files both sides touched is still present. One new fork patch on top: `src/fizgig/training/optimizers.py` imports torch lazily (see Fork changes). Gates, CPU-only with temporary `TEMP`: compile of 328 files and `node --check` pass; pytest 453 passed (baseline 374); unittest's only errors are import failures of the function-based modules because pytest was not on its path, the same 14 as baseline plus new `test_adaptive_lr_ceiling`. A ruff F821/F811 pass reports 10 findings, none in files this fork patched. **Upstream now requires PyTorch 2.15 with CUDA 13.4, bitsandbytes 0.50.2 and triton-windows 3.7.0.post26 (Python 3.11+, NVIDIA driver 580+); `venv` is still on torch 2.10.0+cu128 and was not updated.** No GPU work, app startup or pods were exercised.

## Earlier: 2026-11-02 sync
2026-11-02: merged 12 upstream commits after b211ed10 through 11ce8672 (release notes v9.0.2) onto 75349b44. All adopted, no conflicts (the fork's added lines in every file it touches are still present). One fork patch on top: `src/fizgig/utils/image.py` imports torch lazily (see Fork changes).
Gates run on the merged tree with `CUDA_VISIBLE_DEVICES=-1`, temporary `TEMP`, and pytest taken from the system Python via `PYTHONPATH` (not installed in `venv`): compile of `src` and `node --check` pass; pytest 319 passed; unittest 100 tests OK. The pre-merge baseline was the same except one `WinError 10053` socket error in unittest (`test_access.WithPassword.test_login_needs_token`, the known flake). A ruff pass for undefined names and unused imports (F821/F401/F841/F811) was clean of new findings. No GPU work, builds, app startup or pods were exercised, and the RunPod REST v2 calls (Pods tab, auto-stop, passwords, Start, Stop, Delete pod) have not been run against RunPod.

## Earlier: 2026-10-31 sync
Merged 66 upstream commits after 15c84479 through b211ed10 (release notes v9.0.1) onto 03b774da. All adopted; 2 files conflicted (`server.py`, `app.js`), resolved below. Static verification only at that time; tests were not run by user choice.

## Done in the 2026-10-31 sync
- Adopted Detail crops (Image Prep, captions, "Train on the crops only"), the Style score in the Samples gallery, Start checks (warnings with Start anyway), Start that downloads a missing model first, the Run summary card, the sidebar meters, Table view and Add-to-captions, caption dropout, Start at a smaller size, concept caption tasks, Pods tab (Delete pod, auto-joined Helpers, found passwords), move-home fetching, the Krea 2 ComfyUI int8 builds, the auto-recaption fix, CLI docs and release notes v8.9.96 to v9.0.1.
- Conflict 1, `_start_one`: kept the fork's version (claim/`_unclaim`, `prev`, its own Profiler refusal that already existed). Upstream's matching Profiler check is the same behaviour with different wording; the fork wording is kept and `checks/test_start.py` only asserts "Profiler".
- Conflict 2, `/api/start` and the UI: both warning systems coexist. Upstream's Start checks (`launch.start_checks`, strings, `anyway: true`, `showWarnings`) run first; the fork's `{code, message}` warnings (low disk, resume at max epochs, `confirm` codes, `startAnyway`) are asked on the request that would start the run. `start()` in `app.js` tells them apart by `typeof warnings[0] === "string"`; `/api/start` passes `confirm` into `_start`. `_fetch_then_start` still launches `_start(*then)` with no `confirm`: if a fork warning stops that run after a download, the log now prints the warning text instead of "?".
- Conflict 3, `pollRun`: kept `runNotify(...)` and upstream's `resumeMarks()`, `runSummary()` and Studio-button refresh.
- Auto-merged files that both sides touched (`form.py`, `captions.py`, `index.html`) keep every fork-added line (script check: 0 missing). New routes `/api/style` and `/api/captions/add` sit in the authenticated handlers; `add` uses `caption_ext`. `gallery_style` writes `style.json` with a plain `open` in the samples folder (same shape as upstream's likeness scorer; not hardened).

## Fork changes on top of upstream
- `src/fizgig/utils/image.py`: `torch` is imported inside `preprocess_image` (and under `TYPE_CHECKING` for the annotation), with `from __future__ import annotations`. Upstream 11ce8672 added `flatten()` to this module and imported it at the top of `web/prep_jobs.py` and `web/royale.py`, so importing the web server pulled in torch and `checks/test_serve.py::NoTorch` failed. Drop this patch once upstream fixes it.
- `src/fizgig/training/optimizers.py`: `torch` is imported inside `create_optimizer` and `automagic4_brakes` (which wraps its body in `torch.no_grad()` instead of upstream's decorator, 5b0fbca4). Upstream's family modules import `MUON_DEFAULT_ARGS` from it at the top since 4a091d65, so importing the web server pulled in torch and `checks/test_serve.py::NoTorch` failed. Drop this patch once upstream fixes it.
- `src/fizgig/web/studio.py`: `idle_unload` also waits while a map is being made, `map_request` counts as use, and the `loaded` event forgets an unfinished map (a map cut off with its worker never answers, and would hold off the idle unload for good). Upstream's Studio maps (da30a5ad) run on the worker that the fork's 10-minute idle unload stops, so a map asked for near the limit could be cut off.
- `.gitignore` ignores `AGENTS.md` and upstream's `.cursor/`. Upstream release notes remain in `docs/RELEASE_NOTES_vX.Y.Z.md`; do not create CHANGELOG.md.
- `checks/isolate.py` redirects data paths to temporary storage and disables migration before web imports. Both unittest and pytest are required: unittest alone misses upstream's function-based checks.
- Keep run notifications, low-disk and resume-at-max-epochs warnings, unreadable-preferences refusal, caption-job termination, Studio save/load/unload safety, the restart banner, Windows queue-save retries, 16 MB JSON/helper body caps and caption-extension limits.

## Open
1. Prior recovery note: preferences, run history, queue, presets and logs were lost on 2026-10-25 after a broad ignored-file cache cleanup. The environment and model paths were rebuilt; set the web password and RunPod key again if still needed. This session did not inspect credentials or rerun recovery.
2. Helpers' move-in/move-back callers read only `ok`/`error`/`problems` from Start. Fork warning responses can fail a move or leave it paused. The Continue card also lacks a warning display/retry path; this sync only guards its new form data. Decide how these callers should handle Start warnings.
3. Move-back accepts helper-listed filenames after path checks without extension limits. Decide whether lead-side writes should accept only media and caption extensions.
4. `local_start` writes the disposable second-GPU preferences with `_write`, outside the main preferences guard. The main preferences file is not affected.
5. The former slate-theme audit remains unfinished; upstream's theme system adopted on 2026-10-27 may supersede it; `webui/`, the preferences backup and the audit document were deleted in the prior recovery. Training Start while Studio loads was previously reported to leave Studio on loading; not rechecked here.
6. Whole-tree pyflakes has inherited findings, including deferred type names, closures whose resources are deleted after use, unused imports and a delayed exception callback in Gizmo. It was unavailable this session; no lint comparison was made. Do not claim whole-tree lint is clean.
7. Windows socket tests can fail with WinError 10053 and pass on rerun. In the 2026-10-27 sync, `test_files.Uploads.test_bad_names_refused` aborted in the baseline and both post-merge unittest runs, and `test_access` aborted once in the first; three reruns of `test_access.py` passed and two of three of `test_files.py` passed. Both pytest runs passed then. In the 2026-11-02 sync the pre-merge unittest baseline hit one (`test_login_needs_token`) and the later runs did not. CI runs on Linux. An existing upstream extra blank line in `checks/test_face_backends.py` can appear in broad historical whitespace checks.
8. A pod asked to run this computer's Fizgig fetches the commit from its own `origin` (shootthesound/Fizgig). This fork's merge commits are not there, so a pod on another build answers that the version isn't on GitHub, keeps the build note, and Move refuses with that text; the Pods list asks again every 90 s. Upstream handles this as an error, not a crash. Decide whether that is acceptable or pods should run from the fork. Not exercised against a pod.

9. Done 2026-11-25: pillow 13.0.0 is installed in `venv` on the desktop and the laptop (installed alone; a full `requirements.txt` reinstall would also move torch).
10. `web/app_window.py`'s `app_bar_place` writer (from an earlier upstream window) still uses the non-strict `_prefs()`: an unreadable prefs.json would be saved over with that one key. Decide whether to guard it like the other window writers.
11. Upstream's new checks (CAME, duplicates, loss watch, training metadata and others) have not been run on this tree.

## Decisions
- Keep upstream's app and minimal fork patches. Never send changes upstream. No autostart.
- `origin` is upstream fetch-only, with its push URL disabled. Publish only with `git push fork master`; never force or bypass hooks.
- A queued run does not confirm Start warnings; its warning remains the queue hold reason.
- The commit watcher compares the published fork every five minutes; a local merge alone does not clear its behind count.
- Remote access uses a saved `web_password`, `--host 127.0.0.1` and `tailscale serve --bg 8081`. The desktop app without `--host` binds all interfaces when a password is saved.
- Prior recovery's model setup uses bf16 Klein DiTs with `flux2-vae.safetensors`, not FLUX.1 `ae.safetensors` or an NVFP4 Qwen3-8B encoder. Recovered models include Krea 2, Klein 9B, MiniMax H3, Anima and SDXL; the prior note records the missing captioner, full Qwen3-8B and MiniMax adapters as downloaded.

## Traps
- Never run broad `git clean -X` commands with cache pathspecs: ignored live data and environments can match whole directories. If cache removal is required, limit explicit inspection to source and checks. This session compiles Python in memory.
- Import `isolate` before `fizgig.web`; do not inherit `FIZGIG_USER_DATA`. `fizgig.face_utils.PREFS_FILE` also needs an explicit temporary path in tests because web-module isolation does not inspect it. Run Python `-c` outside the repo root or insert source/check paths first: `fizgig.py` shadows the package.
- `_start` takes `models=` and `confirm=` by keyword. Any exception between claim and launch must release the claim via `_unclaim`. `_resumed()` must require `ok` before releasing a queue hold; `_open_run_log` must remain non-raising after the starting state is set.
- New raw-body routes must use `_raw()`, not direct `rfile.read(n)`. Helper routes must retain authentication and guarded preference writes.
- `/api/form/state` can download `FAMILY_PREVIEW_LOOK`; `/api/masks/sam_fetch` downloads a large model. Do not exercise either against live preferences as an incidental smoke test.
- `pod_version.busy()` reads server `_lock`, `_run`, `_fetch` and helpers' `_out`, `_sw`, `_mvin` internals; a fork patch that renames them breaks pod switching only on a pod.
- `checks/test_plan_presets.py` supplies Edit/Slider folders and prompt-slider inputs; extend these for new run modes. The pre-push hook excludes upstream commits and merge commits; inspect the authored working-tree changes as well.

## Verify
The 2026-11-02 sync ran the CPU-only suites (see State). `pytest` is not in `venv`; to run it without installing, put the system Python's `pytest`, `_pytest`, `pluggy`, `iniconfig`, `packaging`, `colorama`, `pygments` and `py.py` in a scratch folder and set `PYTHONPATH` to it for the `venv` Python. Without pytest, `unittest discover` errors on the ten function-based modules at import.
The 2026-10-31 sync permitted static checks only; the block below is the static set.
```powershell
git ls-files '*.py' | .\venv\Scripts\python.exe -B -c "import pathlib, sys; paths = sys.stdin.read().splitlines(); [compile(pathlib.Path(p).read_bytes(), p, 'exec') for p in paths]; print(len(paths), 'Python files compiled')"
node --check src/fizgig/web/static/app.js
node --check src/fizgig/web/static/qrcode.js
git grep -n -E '^(<<<<<<< |=======$|>>>>>>> )' -- .
git diff --check
git diff --cached --check
```
For a later authorized suite run, use temporary `TEMP`/`TMP`, set `PYTHONDONTWRITEBYTECODE=1` and `CUDA_VISIBLE_DEVICES=-1`, and remove inherited `FIZGIG_USER_DATA`. Both unittest and pytest are required; missing tools require separate authorization to install.
```powershell
.\venv\Scripts\python.exe -m unittest discover -s checks -p "test_*.py" -v
.\venv\Scripts\python.exe -m pytest checks -q -p no:cacheprovider
.\venv\Scripts\python.exe -m pyflakes src checks
node --check src/fizgig/web/static/app.js
node --check src/fizgig/web/static/qrcode.js
git status --short
git log fork/master..HEAD --oneline --first-parent
git rev-parse fork/master
git diff --check
```
