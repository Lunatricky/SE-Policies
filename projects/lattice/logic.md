# Lattice — logic reference

Behavior reference for **Lattice** (multi-dimensional file explorer). Describes what the code does **now**, not planned features or style rules (see [`../../categories/coding/logic-docs.md`](../../categories/coding/logic-docs.md)).

- Repo: `Lunatricky/lattice-starter` (`C:\Users\[UserName]\source\repos\lattice-starter`)
- Written against commit: **cedd164** (`master`)
- Architecture: Rust workspace (`crates/lattice-core-fs`, `crates/lattice-indexer`, `crates/lattice-themes`, `crates/lattice-state`, `crates/lattice-ipc`, `crates/lattice-cli`) + Tauri desktop shell (`app/src-tauri`) + React/TypeScript UI (`app/ui`).

## 1. Themes

### Model, dimensions & persistence
(`crates/lattice-themes/src/lib.rs`, `crates/lattice-themes/src/dimension.rs`, `crates/lattice-state/src/lib.rs`)
- Stored in `state.db` (`themes`, occurrences with `volume_id`, `path`, `date_key`, `source`, plus synonyms and lane orders).
- **Seven dimensions** (`dimension.rs` → `DIMENSIONS`, `canonical_dimension`): `source` (alias `device`), `people` (`person`), `places` (`place`, `events`, `event`), `time`, `work` (`project`, `projects`), `unsorted`, `hidden` (`noise`).
- **Theme strip** (`app/ui/src/strip.ts` → `stripSelection`, `ThemeStrip.tsx`): omits `hidden` themes; caps visible chips at `STRIP_CAP = 12`, ranked by `pinned` desc → `use_count` desc → case-insensitive name → `id`; overflow opens the drawer via `+N more`.
- **Theme drawer** (`app/ui/src/components/ThemeDrawer.tsx`): filters by name substring and minimum file count, groups by the 7 dimensions, lets users pin/unpin (`theme_set_pinned`) and drag-and-drop themes between dimensions (`theme_set_dimension`).

### Name folding & synonym packs
(`crates/lattice-themes/src/normalize.rs` → `normalize`, `builtin_pack`, `levenshtein`)
- Lowercases, folds common Latin diacritics (`á..ü`, `ç`, `ñ`), splits on non-ASCII-alphanumeric chars, and drops stop-words (`the`, `a`, `an`, `of`, `de`, `da`, `do`, `das`, `dos`) and 4-digit year tokens (`19xx` / `20xx`).
- Built-in synonym packs (`builtin_pack`):
  - `christmas` / `xmas` / `natal`
  - `vacation` / `ferias` / `holiday`
  - `birthday` / `aniversario`

### Suggested themes (from index)
(`crates/lattice-themes/src/suggest.rs` → `list_page`, `live`, `cap_kinds`, `dismiss`, `create_suggested`, `undo_suggested`; UI `app/ui/src/components/SuggestedThemes.tsx`)
- Reads `index.db` read-only; nothing is inserted into `themes` until the user clicks Create.
- Three sources, each requiring `MIN_REPEAT = 2` distinct folders (SQL capped at `GROUP_LIMIT = 200`):
  - `folder`: repeated `folders.name_norm` (excluding `src`, `bin`, `temp`, `tmp`, `nodemodules`).
  - `keyword`: repeated `keywords.keyword_norm` on non-hidden files.
  - `hierarchy`: repeated `file_context.hierarchy` JSON items on non-hidden files.
- Filtering & caps: drops keys/names > `MAX_KEY = 120` chars, noise, already-owned folded names, and dismissed `(kind, key)` pairs; deduplicates by folded name; shows at most `SHOW_PER_KIND = 8` per kind. Creating attaches up to `PATH_LIMIT = 64` folder paths.
- UI actions per suggestion: **Create**, **Dismiss**, and **Undo** (reverts last create or dismiss).
- Separate folder-to-theme matching (`lattice-themes/src/lib.rs` → `suggestions`, `decide`, `undo_decision`) suggests candidate folders for an existing theme.

### Organize story, merge & date-split proposals
(`crates/lattice-themes/src/propose.rs` → `proposals`, `pair_proposal`, `leading_date_split`; `crates/lattice-themes/src/organize.rs` → `merge_themes`, `split_date`, `undo_edit`, `story_card`, `set_story_card`; UI `app/ui/src/story.ts`, `StoryFlow.tsx`)
- **Create mode**: Name → Dimension → Pin (`theme_create`), followed by any proposals.
- **Organize mode**: Intro → pairwise **Merge** proposals → **Date-split** proposals → Done.
  - **Merge proposals**: compare existing themes (compact key length ≥ 4). Proposes merging trailing `s`/`es` plurals (keeps shorter key) or connector/space-stripped near-duplicates ignoring `de`, `da`, `do`, `dos`, `das`, `of`, `the` (keeps lower `id`). Greedy disjoint pairing (each theme appears in at most one merge proposal).
  - **Date-split proposals**: matches theme names starting with `YYYYMMDD` + space/`_`/`-` + non-numeric remainder, splitting into a time theme (`YYYY-MM-DD`) and a place/remainder theme.
- Every merge or date-split records an undo snapshot first (`theme_undo_edit`). Story progress persists in `settings` under `theme_story_card`.

### Lanes & cross-slice
(`crates/lattice-themes/src/group.rs` → `group_paths`; `crates/lattice-themes/src/slice.rs`; UI `LanesView.tsx`, `CrossSlice.tsx`)
- `group_paths` in `auto` mode picks the path depth that varies most (ignoring the leaf folder; ties go shallower; year-like → Year, month-like → Month).
- Custom lane order persists per `(theme_id, group_by[, root])` via `theme_set_lane_order` / `theme_reset_lane_order`.
- `theme_slice` computes 2D intersections of two dimensions (excluding `hidden`).

### Current UI editing capabilities vs. unused backend commands
(`app/src-tauri/src/commands.rs`, `app/src-tauri/permissions/commands.toml`, `app/ui/src/ipc.ts`)
- **Available in UI**: create theme (StoryFlow or SuggestedThemes), dismiss/undo suggestions, pin/unpin, move between dimensions, add occurrence (`theme_add_occurrence`), accept pairwise merge or date-split proposals in StoryFlow (with undo), reorder/reset lanes.
- **Backend-only (not wired in `app/ui/src/ipc.ts` or any UI control)**:
  - `theme_update` (rename, change color/synonyms)
  - `theme_delete`
  - `theme_remove_occurrence`
  - `theme_split` (manual occurrence split)
- There is currently no UI path to rename or delete an existing theme, or to rename/merge suggested themes before creation.

## 2. File operations: Copy, Move, Resume, Verification & Recovery
(`crates/lattice-core-fs/src/jobs.rs` → `Engine`, `transfer_one`, `merge_file`, `resumed_completed_writes`, `fast_skip_recorded`, `interrupted`, `recover`, `stage_resume`; `crates/lattice-core-fs/src/host.rs`; `crates/lattice-ipc/src/lib.rs`)
- **Conflict policies** (`ConflictPolicy`):
  - `Replace`: parks existing destination (file or folder) in the recovery store before writing.
  - `MergeReplace`, `KeepBoth`, `Skip`, `Ask`: merge directories in place; per-file conflicts follow the policy (`KeepBoth` creates a unique sibling name; copying into the source's own parent uses `copy_name`).
- **Moves**: same-device moves attempt atomic `fs::rename`; cross-device moves always copy and perform full read-back verification before deleting the source.
- **Copy hash verification** (`CopyHashVerification`, default `Auto`):
  - `Auto`: skips destination read-back hash only on self-checksumming filesystems (ZFS, Btrfs); verifies elsewhere.
  - `Always` (`VerifyLevel::Full`): always reads back and hashes destination.
  - `Off`: skips read-back hash on plain copies.
- **Resumed copy fast-skip**: on a resumed copy (a job with a predecessor whose `error` starts with `resumed as <job_id>`) when verification is `Off` or `Auto` (`VerifyLevel != Full`), `resumed_completed_writes` loads completed file paths from `state.db`'s `job_writes` across both the resume ancestor chain and earlier runs of the same `(sources, dest)` transfer. `fast_skip_recorded` skips any file whose on-disk destination size equals the source size without re-reading/hashing either drive or writing per-file activity log rows. Moves, fresh copies, `Always` verification, and any size mismatch still fall through to `file_sameness` / copy.
- **Startup recovery** (`open_at_startup`, `interrupted`, `recover`): lists `interrupted` jobs and `failed` copy/move jobs not already superseded (`error NOT LIKE 'resumed%'`). Decisions: `resume` (stages new job, marks old row superseded), `rollback` (removes only journaled paths and restores parked recovery items), or `discard` (leaves parked items in recovery). The list is newest first (`ORDER BY updated_at DESC, created_at DESC, rowid DESC`) and is built from `state.db` only, with no stat or read of any user path. Each listed `JobSummary` also carries `sources` and `destination` (parsed from the stored `jobs.request` JSON; absent when it is empty or unparsable), `updated_at` (`jobs.updated_at`), and `reason` (raw `jobs.error`, e.g. `paused on exit`). `job_summary` reports `done_bytes` as the summed `job_items.size` of items in state `done` (previously always 0).
  - **Transfer size (schema 14, `cedd164`)**: `jobs` has nullable columns `transfer_total_files`, `transfer_done_files`, `transfer_total_bytes`, `transfer_done_bytes`. Copy, move and delete jobs write them from the totals `scan_totals` already computes: once after a successful scan (done = 0), together with each batched `job_writes` flush, at most once every 2 s from progress updates (so resumed fast-skips, which write no journal row, are counted too), and when the job stops, fails or finishes. No extra disk walk is added. When either total is present, `job_summary` reports `total_items`/`done_items` as the real file counts and `total_bytes`/`done_bytes` as the real transfer bytes, and sets `items_are_files: true`. Done counts only move forward (`MAX`), because a resumed copy starts counting at 0 and re-counts fast-skipped files. `stage_resume` copies the predecessor's transfer counters onto the new resumed job (`carry_job_transfer_progress`), so a resume stopped before it copies anything still shows the earlier progress.
  - **Legacy rows** (transfer columns NULL, e.g. jobs from before schema 14): `job_items` holds one row per top-level item whose `size` is the directory-entry metadata size (32 KB per folder on NTFS), not the files inside. The interrupted list keeps those top-level item counts but sets `total_bytes` and `done_bytes` to 0 and leaves `items_are_files` unset. Other `job_summary` callers (`list_jobs`) still get the old `job_items` sums.
- **Interrupted-jobs panel** (`app/ui/src/components/InterruptedJobs.tsx`, `Toasts.tsx`, `recovery.ts` -> `beginRecovery`, `Overlays.tsx`): replaces the old generic "A file change stopped halfway." banner. Header reads "1 interrupted job" or "N interrupted jobs". Each row shows the operation kind (Copy, Move, ...), a status label (`Failed` when status is failed, `Paused on exit` when reason is `paused on exit`, otherwise `Interrupted`), up to two source names -> destination name via `SafeName` (last path segment only, `+N more` beyond two; full paths in the row tooltip), the progress count, bytes when `total_bytes > 0`, and the time (`updated_at`, else `created_at`). Per-job buttons: **Resume**, **Undo change** (`roll_back`), **Cancel** (`discard`); the row's buttons disable and the row is `aria-busy` while its request is in flight, and busy state is tracked per job id so different jobs can be acted on independently. With several jobs, **Cancel all** discards every listed job one after another. **Close** hides the panel for the current session without changing any job (they are offered again on the next launch). The progress count reads `done / total files` with thousands separators (e.g. `22,950 / 250,117 files`) when `items_are_files` is true, followed by the real byte size (e.g. `126.0 GB / 1471.1 GB`). For legacy rows it reads `done / total items` (e.g. `3 / 4 items`) and shows no byte size. A job acted on disappears from the list immediately and returns to it if the request fails.
- **Drive queue ordering** (`DriveQueuePriority`): `Fifo` (default), `ShortestFirst`, `LongestFirst`.

## 3. Folder watching & live refresh
(`crates/lattice-indexer/src/dir_watch.rs` → `ActiveDirWatcher`; `app/ui/src/hooks/useDirWatch.ts`; `app/ui/src/dirWatch.ts`)
- `ActiveDirWatcher` keeps reference-counted, non-recursive OS watches keyed by `{window}:{pane}` (`commands::fs_watch_dir`), debounced by `DIR_DEBOUNCE = 350 ms` so multi-file copies collapse into a single refresh event.
- UI `useDirWatch` listens for `dir-changed` events and runs a focused-window fallback poll every `DIR_FALLBACK_MS = 9000 ms`. Refreshes are deferred while inline-renaming or when `deferRef` is active; `sameListing` suppresses re-renders when path/name/kind/size/mtime are unchanged.

## 4. Indexing, USN journal, Search & Thumbnails
(`crates/lattice-indexer/src/lib.rs`, `policy.rs`, `thumb.rs`, `usn_win.rs`; `app/src-tauri/src/index_host.rs`; `crates/lattice-core-fs/src/schedule.rs`; `crates/lattice-state/src/saved.rs`)
- **Single-thread index owner**: `IndexWorker` (`index_host.rs`) owns `index.db` off the UI thread. Tables: `roots`, `folders`, `files`, `scan_checkpoints`, `index_meta`, `thumb_cache`, `context_files`, `keywords`, `file_context`, `file_keywords`, `file_hashes`, `usn_ids`, `usn_checkpoints`.
- **Schedules**: `hourly`, `every6h`, `daily`, `weekly`, `manual` (`commands::index_set_schedule`). Scheduled background scans are gated by `Index::background_ok` (checks CPU, battery, fullscreen, RAM via `machine_reading()`); user-initiated visible work bypasses this gate.
- **USN helper** (Windows, `usn_win.rs` / `usn_handoff.rs`): exposes `usn_helper_status` and `usn_helper_reconcile` for NTFS change tracking.
- **Thumbnails & drive scheduling** (`policy.rs` → `DriveScheduler`, `thumb.rs` → `ByteLru`):
  - Decodes JPEG thumbnails targeting `TARGET_EDGE = 256` px and `MAX_THUMB_BYTES = 30_000` bytes into Lattice's own disk/RAM cache; never writes the OS thumbnail cache. Caching pauses when disk free space is low (`caching_paused`).
  - `drive_kind` treats `seek_penalty == true` (Windows) or `rotational == 1` (Linux) as HDD (missing data → SSD). HDD admits 1 reader in path order; SSD admits `readers` concurrent readers; both pause when a file job holds the drive.
- **Read queue** (`schedule.rs` → `ReadQueue`): bounded priority queue (`Background < Near < Visible`); drops background work first when full; cancelling a scope drops its queued tasks.
- **Search & saved searches**: `search_query` queries `index.db` (text, name pattern, scope, folder, theme, extension, date/size bounds); `saved_searches` supports pin, rename, reorder, and delete in `state.db`.

## 5. Activity Bar
(`app/ui/src/hooks/useActivity.ts`, `app/ui/src/components/ActivityBar.tsx`, `app/ui/src/hooks/useJobs.ts`)
- External store (`useSyncExternalStore`) displays active background tasks in the bottom bar with label, plain-English detail, `SafeName`-wrapped file/folder name, determinate (0–100%) or indeterminate progress, `Cancel` action, and `Run next` / `Next up` queue promotion for queued copies/moves.

## 6. Auxiliary tools
- **Context files (`_context.json`)** (`crates/lattice-core-fs/src/context_*.rs`, `commands::context_*`): adopt keywords into Lattice index, export, verify, or delete to recovery (media files untouched).
- **Linked mirrors** (`crates/lattice-core-fs/src/mirrors.rs`, `commands::mirrors_*`): propagates `_context.json` edits between paired online roots only when the peer matches pre-edit bytes (or is absent); drifted peers wait for manual `mirrors_reconcile`; media files are never opened for write.
- **Automation rules** (`crates/lattice-core-fs/src/automation.rs`, `commands::automation_*`): rules stay disabled until a dry-run for the current definition is stored; each run executes as a journaled job; deletes go to recovery; symlinks/junctions are not followed.
- **Duplicates & storage breakdown** (`crates/lattice-indexer/src/duplicates.rs`, `breakdown.rs`): cancellable background duplicate scan (`duplicates_*`) and folder size breakdown (`storage_breakdown`).
- **Folder compare & sync** (`crates/lattice-core-fs/src/compare.rs`, `commands::compare_*`): cancellable folder comparison with sync.
- **Batch rename** (`crates/lattice-core-fs/src/batch_rename.rs`): live preview; refuses plans with collisions or flagged names; `{date}` prefers EXIF → `_context.json` → mtime.
- **Read-only archive peek** (`crates/lattice-core-fs/src/archive.rs`, `archive_cmd::archive_*`): lists and extracts members (zip, 7z, tar.gz) into a cache dir after path/symlink/size checks; archives are opened read-only.
- **Media & XMP export** (`crates/lattice-core-fs/src/media_export.rs`, `xmp.rs`): opt-in JPEG/PNG export and per-file `.xmp` sidecar export; atomic temp file + `sync_all` + rename; overwrites park previous target in recovery; source media never opened for write.

## 7. Settings, Session & Tray
(`crates/lattice-ipc/src/lib.rs` → `AppPrefs`, `app/ui/src/components/SettingsModal.tsx`, `crates/lattice-state/src/session.rs`, `app/src-tauri/src/tray.rs`)
- **AppPrefs** (`app_prefs_get` / `app_prefs_set`): `recovery_retention_days` (clamped 1–3650), `recovery_cap_bytes` (`0` = 10% of volume), `log_retention_days` (1–3650), `confirm_delete`, `autoplay_quick_view`, `allow_running_programs` (off by default), `always_show_tab_bar` (off by default).
- **Other settings**: copy hash verification (`verify_copies_get`/`set`), performance mode (`perf_mode_get`/`set`), show context files (`show_context_files_get`/`set`), thumbnail cache cap (`cache_set_cap`, `cache_clear`), index roots & schedule.
- **Session** (`session_load` / `session_save`): persists `SessionDocument` (theme mode, hidden-by-theme JSON, windows/tabs).
- **Close behavior** (`app/src-tauri/src/windows.rs` → `decide_close_request`, `on_close_requested`, `should_keep_running`):
  - Secondary windows (`visible_windows > 1`) close on their own.
  - Closing the last visible window while tasks are active opens the close confirmation dialog (`lattice://close-requested`, `CloseConfirmModal.tsx`) offering **Hide to tray** or **Pause & Quit**.
  - Closing the last visible window when idle checks `minimize_to_tray_on_close` (defaults to `false`): hides to the tray when enabled, otherwise exits the app (backend and tray included).
- **Tray & shutdown** (`app/src-tauri/src/tray.rs` → `install_desktop`, `tray_click_opens`, `app_hide_to_tray`, `app_pause_and_quit`; `windows::show_and_focus_main_window`):
  - Single left-click (`MouseButton::Left` up) or left double-click shows, unminimizes, and focuses the main window.
  - Right-click menu (`show_menu_on_left_click(false)`): **Open Lattice** (`tray-open`) and **Pause & Quit** (`tray-pause-quit`).
  - Tooltip switches between `"Lattice"` (`TRAY_IDLE`) and `"Lattice — tasks running in background"` (`TRAY_BUSY`). Pause-and-quit records interrupted jobs as `paused on exit` so startup recovery can resume them.
