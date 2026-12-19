# Changelog - HSTL Audio Metadata Framework

All notable changes to the HSTL Audio Metadata Framework (HAM) project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Note for maintainers:** Every version header **must** include a date, a 4-digit 24-hour time, and the `CDT/CST` timezone label.
> Correct format: `## HAM [X.Y.Z] - YYYY-MM-DD HHMM CDT`
> Example: `## HAM [0.1.0] - 2026-05-02 1800 CDT`

---

## HAM [0.3.12] - 2026-12-19 1336 CST

### Fixed
- **Tags from earlier tools left in the output MP3s** (issue #8) — Step 3
  replaced only the frames HAM writes itself, so everything else in a
  source MP3 passed through to `output/tmp/` and `output/processed/`
  beside HAM's tags. A scan of 293 sample source MP3s found:
  - Adobe Audition XMP metadata (`PRIV:XMP`) in 222 files, with its own
    title, artist and genre that can differ from HAM's
  - ID3v1 tags in 58 files
  - old `COMM`, `TDRC` and `TRCK` frames in a few files
  - in files the ATW prototype had already processed: `TXXX` frames
    (e.g. a `TXXX:Location` that contradicts the description), `TSSE`
    and an old `APIC`

  Step 3 now deletes both the ID3v2 and the ID3v1 tag from each working
  copy and writes a fresh ID3v2.3 tag with HAM's frames only. The
  removed tags are logged per file and listed with file counts in
  `reports/step3_tag_report.txt`; the step result gains a
  `files_cleaned` count. The originals in `input/mp3/` are not changed.

### Changed
- Step 3's frame writing moved into `Step3_MetadataEmbed._write_tags()`,
  so it can be tested without running the whole step.

---

## HAM [0.3.11] - 2026-11-25 1146 CST

### Added
- **Mojibake check in Step 2** (issue #7) — every CSV field is checked
  with `ftfy.fix_encoding()` for text decoded with the wrong code page,
  such as a non-breaking space that reads as `Â` + space in VLC,
  MediaInfo and Windows Media Player (SR2000-17, SR2000-19). Repairs are
  written to the batch's copy of the CSV, logged as warnings, and listed
  in `reports/step2_mojibake_report.txt`. With
  `step_configurations.step2.fix_mojibake: false` they are reported as
  errors instead. `fix_encoding()` is used rather than HPM's
  `fix_text()`, which would also straighten curly quotes and rewrite
  full-width CJK punctuation in legitimate text. New dependency: `ftfy`.

### Fixed
- **Chinese characters in Adobe Audition's Comments (ID3, RIFF) and Note
  (iXML) fields** (issue #7) — Audition reads a UTF-16 COMM frame one
  byte off, so the frame's `Comment` description showed as `漀洀洀攀渀琀`.
  Step 3 now stores each text frame as Latin-1 when its text fits, and
  as UTF-16 only when it doesn't (e.g. Chinese or Korean text, or curly
  quotes).
- **Duplicate comment frames** — Step 3 added its COMM frame beside the
  source file's existing one (e.g. `COMM::eng` "Remarks made by
  President Truman") instead of replacing it. All COMM frames are now
  replaced.

## HAM [0.3.10] - 2026-11-01 1904 CST

### Added
- **Step 4 album-art selection** — Run Step 4 (and Run All, on reaching
  Step 4) now opens a Step 4 dialog showing thumbnail tiles for the two
  bundled images, `assets/TrumanSpeakingAlbumArt_ArialYellow.png` and
  `assets/TrumanLibraryAlbumArt_ArialYellow.png`, plus a file-icon tile
  for choosing any image from the file system. The choice is saved in the
  batch config (`step_configurations.step4.thumbnail_base_image`) and
  pre-selected the next time; Cancel stops the step. Both images are
  bundled in `HAM.exe`.

### Changed
- **Step 4 uses the batch's chosen album art** instead of always using
  `assets/HST-blank-album-art.jpg`, and logs which image it used. Images
  larger than 300x300 are shrunk to fit, so a large photo isn't embedded
  full-size in every MP3.
- **Default `thumbnail_base_image`** is now the Truman Speaking image; the
  old default, `assets/HST-thumbnail-c.png`, never existed. A missing
  bundled image (as in older batch configs) falls back to the blank HST
  template; a missing custom image is an error.

## HAM [0.3.9] - 2026-10-14 2139 CDT

### Fixed
- **Step 4 wrote tag-only files with no audio** — it loaded the tags from
  `output/tmp/X.mp3` and saved them to `output/processed/X.mp3` before
  that file existed, so Mutagen created a new ~35 KB file holding only the
  ID3 tag and album art. ATW could not open these ("can't sync to MPEG
  frame"), though exiftool still listed the tags. Step 4 now copies the
  MP3 into `processed/` first and tags the copy, then checks the output's
  audio length matches the source (a mismatch fails that file and removes
  it). Present since Step 4 was first implemented.
- **Step 5 now checks for readable MP3 audio** — a tag-only file passed
  its 10 KB size floor; it now fails with "No readable MP3 audio". The
  report shows each file's audio length.
- **Speakers (IPLS) pair was reversed** — Step 3 stored the speaker name
  in the involvement (role) slot, so ATW showed "Truman, Harry S.,
  1884-1972:". IPLS pairs are (involvement, person); the role is now
  blank and the name in the person slot.
- **HAM.exe: Step 4 failed with "Base album art not found"** — the
  album-art template `assets/HST-blank-album-art.jpg` wasn't bundled in
  the exe, so `output/processed/` stayed empty. `HAM.spec` now includes it.
- **HAM.exe forgot batches between launches** — the batch registry lived
  in the exe's temporary `_MEIPASS` folder, which is replaced on every
  launch. It now lives at
  `~/.hstl_audio_framework/config/batch_registry.yaml` (as HPM's does),
  shared by the source and exe versions; on first run an existing registry
  from the app's `config/` folder is copied over.

Verified: Steps 3 → 4 → 5 on real MP3s pass, processed files keep their
full audio (e.g. `SR59-16.mp3` 31,502,380 bytes), and ATW opens them in
Archival Recording mode with Speakers and Date Recorded read correctly.

## HAM [0.3.8] - 2026-10-14 2050 CDT

### Added
- **Step 3 validation, per the Development Plan's Step 3 row:**
  - *Mutagen write success* — every saved file is re-opened and TIT2,
    TALB, TRDA and TYER are compared with the CSV, and the tag must be
    ID3v2.3. Any failed write or mismatch fails the step, and the bad copy
    is removed from `output/tmp/` so it never reaches Step 4.
  - *MP3 count vs CSV row count* — tagged, CSV-rows-with-no-MP3 and
    MP3s-with-no-CSV-row counts are logged; a mismatch is a warning, not
    a failure, since partial batches are normal.
  - *External spot-check* — a random sample of tagged files is read with
    exiftool (ffprobe if exiftool isn't installed; skipped with a warning
    if neither is) and title/album compared with the CSV. Sample size is
    `step_configurations.step3.spot_check_count` (default 3).
  - New report `reports/step3_tag_report.txt`: counts, spot-check
    results, failures, and every unmatched MP3 / CSV row.

### Changed
- Step 3 clears MP3s left in `output/tmp/` by an earlier run before
  tagging, so Step 4 only processes this run's output.
- The TEXT frame now records the running version (`HAM v{__version__}`)
  instead of the hardcoded `HAM v0.1.0`.

### Fixed
- **ID3v2.3 date frames lost or misread** — Mutagen's default `ID3()`
  load translates v2.3 TRDA/TYER/TDAT into the v2.4 TDRC frame. Step 4
  re-saved files loaded that way, dropping TRDA and TDAT and leaving a
  v2.4-only TDRC frame inside a v2.3 tag; Step 5 would have reported
  "Missing frame: TRDA" for every file. Steps 3 (readback), 4 and 5 now
  load with `ID3(path, translate=False)`. Verified with exiftool: TDAT,
  TYER, TORY and TRDA survive a Step-4-style load/save with album art
  added.

## HAM [0.3.7] - 2026-10-14 1857 CDT

### Documentation
- **Date range handling (decided 2026-10-14)** — for a `Date` holding a
  range, e.g. `September 21, 1946 - October 22, 1947`:
  - `Date ISO` / TRDA hold the full ISO 8601 interval,
    `1946-09-21/1947-10-22`
  - **the start date is used** for TYER/TORY (`1946`) and TDAT (`2109`)
  - ICRD and the description/comment tags keep the original text, with
    the CSV cell's line break collapsed to a single line

  The prototype (`audio-tags-12d.py`) had no range logic: its split on `-`
  never yields exactly three parts for a range, so those rows were
  skipped and their MP3s left untagged.

## HAM [0.3.6] - 2026-10-14 1851 CDT

### Added
- **`Date ISO` column in the batch CSV** — Step 2 now writes each row's
  converted date (e.g. `1948-05-14`, `1961`, `1946-09-21/1947-10-22`,
  `0000-00-00`) into a `Date ISO` column inserted right after `Date` in
  the batch's copy of the CSV (`input/csv/`). `Date` is left unchanged, so
  the human-readable text still goes into the description/comment and
  ICRD tags. Re-running Step 2 overwrites the column rather than adding
  another; if any date fails to convert, the CSV is not rewritten. The
  user's original export (outside the batch) is never modified.

### Fixed
- **Steps 3 and 5 no longer depend on Step 2 running in the same session**
  — Step 2's records were held only in memory, and every GUI step run (and
  every CLI invocation) gets a fresh context, so running Step 3 by itself
  failed with "No CSV records found. Run Step 2 first." New
  `load_records()` in `steps/step2_csv_validation.py` rebuilds the records
  from the CSV's `Date ISO` column when they aren't already in memory;
  Step 3 and Step 5 use it.
- Step 2 reads and writes the CSV as plain rows, so exports with a
  repeated header (the sample export has two `Recording Speed` columns)
  keep both columns. Verified on `SoundExport2026-09-22.csv`: 27 → 28
  columns, all 1,194 records, every original cell unchanged.

## HAM [0.3.5] - 2026-10-14 1841 CDT

### Fixed
- **Step 2 rejected nearly every date in real CSV exports** — it only
  understood the prototype's `DD-MMM-YY` format (`15-Jun-61`), so an
  export using `May 14, 1948` failed every row with "invalid date".
  `parse_date()` now accepts, converting to ISO 8601:
  - `May 14, 1948` → `1948-05-14`
  - `January, 1952` → `1952-01` (month and year only)
  - `1961` → `1961` (year only)
  - ranges such as `September 21, 1946 - October 22, 1947` (often split
    across two lines in the CSV cell) → ISO 8601 interval
    `1946-09-21/1947-10-22`; the start date supplies the year and DDMM
    tags, and line breaks are collapsed in the stored original text
  - the existing `15-Jun-61` and `1961-06-15`

  Impossible or unrecognized dates (e.g. `February 30, 1950`) still fail
  Step 2. Verified against `SoundExport2026-09-22.csv`: all 1,194 rows
  load.

### Changed
- **Blank dates become `0000-00-00`** — Step 2 logs a warning and
  continues instead of failing; the MP3 still gets date tags (year and
  DDMM `0000`), so Step 5's required TRDA frame is present.
- Step 3 skips the TDAT (DDMM) frame for year-only and month-only dates,
  and no longer leaves a trailing space after the description when the
  date is blank.

## HAM [0.3.4] - 2026-10-14 1831 CDT

### Added
- **Source folders in the Input Files panel** — new `CSV from:` and
  `MP3s from:` rows show where the batch's CSV and MP3 files were imported
  from. `Step1Dialog` records them in the batch's `project_config.yaml`
  under `input_sources.csv_dir` and `input_sources.mp3_dirs`; MP3 imports
  are additive, so every source folder is listed (once each). Long paths
  wrap, and the tooltip shows the full paths.
- **Step 1 file pickers remember the last folder** — *Browse CSV…* and
  *Import MP3 Folder…* each open in the folder last chosen with them
  (saved in HAM's QSettings as `step1/last_csv_dir` and
  `step1/last_mp3_dir`), falling back to Downloads as HPM's Step 1 does.

### Changed
- `Step1Dialog` now takes the batch's `ConfigManager` (`config=`), passed
  by `StepWidget`, so recording source folders shares the same in-memory
  config that Step 1 saves afterward.

## HAM [0.3.3] - 2026-10-14 1405 CDT

### Changed
- **Input Files section of the Current Batch panel reorganized** into two
  blocks with one aligned label column:
  - *Files on disk* — `CSV:` shows name and size on one row (was two
    rows), then `MP3s:`.
  - *Step 1 Match* — header shows when Step 1 last ran, e.g.
    "Step 1 Match (Oct 14, 13:36)", followed by `Matched:` (e.g.
    "1 of 30", colored red for none, amber for partial, green when
    everything matched), `No MP3:` (CSV rows without an MP3) and
    `No CSV row:` (MP3s without a CSV row).
  - The Refresh button moved to the bottom-right of the section.
- Step 1 now also saves `run_at` in `step_results.step1`. Results saved by
  0.3.2 still display, without the run time.

## HAM [0.3.2] - 2026-10-14 1348 CDT

### Added
- **Step 1 match result in the Current Batch panel** — the Input Files
  section of the right-hand panel has a new *Step 1 Match:* row showing the
  last Step 1 result, e.g. "Matched 1 of 30 CSV Accession Numbers (291 MP3s
  in input/mp3/)". Step 1 saves the counts under `step_results.step1` in
  the batch's `project_config.yaml`, so the line survives reloading the
  batch. The panel now refreshes after every step run.

### Changed
- **Step 1 matches MP3s by Accession Number** — each CSV row's
  `Accession Number` is expected as `<Accession Number>.mp3` in
  `input/mp3/` (the same rule Step 3 uses), replacing the old
  `Sound_File_N` URL-basename matching. Rows with no Accession Number are
  logged as a warning; the Step 1 report shows the match rule.

### Fixed
- **Completed steps are now remembered** — a successful step was marked
  done only in memory and never written to `project_config.yaml`, so
  reloading the batch (GUI) or a later CLI run showed it as not done.
  `StepProcessor.run()` now saves the config after a step succeeds, and the
  GUI also updates the batch registry so the Batches list progress count
  is correct.
- **`run.ps1` failed upgrading pip on Windows** — `pip install --upgrade
  pip` cannot replace the running `pip.exe`; both install calls now use
  `python -m pip`.

## HAM [0.3.1] - 2026-10-13 0934 CDT

### Fixed
- **Non-UTF-8 CSVs no longer fail to load** — a CSV saved from LibreOffice
  with default settings (Windows-1252) was rejected by Step 1's Browse
  CSV… with `'utf-8' codec can't decode byte 0xa0` (a non-breaking space
  in cp1252). New `utils/file_utils.read_csv_text()` tries UTF-8 (with or
  without BOM), then Windows-1252, then Latin-1, and returns the text plus
  the encoding used. Used by `Step1Dialog`, `steps/step1_csv_prep.py` and
  `steps/step2_csv_validation.py`.
- `Step1Dialog` now writes the batch's copy of the CSV as UTF-8, so later
  steps never see the source encoding; the output pane notes any
  conversion (e.g. "converted from cp1252 to UTF-8"). Verified with
  `Testing/LIST_HAM-30.csv` (cp1252, 30 rows).

### Changed
- **`gui/single_instance.py`** — synced to the shared
  `juren53/single-instance-guard` v1.0.0: `SingleInstanceGuard` now takes
  the socket name (`app_id`) and optional timeouts as constructor
  arguments instead of module constants; `ham_gui.py` passes
  `"HSTL-HAM-SingleInstance"`, so behavior is unchanged.

## HAM [0.3.0] - 2026-09-21 2359 CDT

### Added
- **`gui/dialogs/step1_dialog.py`** (new) — `Step1Dialog`, ported from
  HPM's `gui/dialogs/step1_dialog.py`
  (`Photos/Version-2/Framework/gui/dialogs/step1_dialog.py`), adapted:
  HAM's Step 1 needs both a CSV file and a folder of MP3s, not a single
  Excel file. Closes a real gap — there was previously no GUI way to
  get a CSV or MP3 files into a batch's `input/` directories at all;
  users had to place them there via File Explorer before clicking Run
  Step 1.
  - **Browse CSV…**: quick required-column check (`REQUIRED_CSV_COLUMNS`),
    then replaces any existing CSV in `input/csv/` so
    `PathManager.find_csv_file()` stays unambiguous
  - **Import MP3 Folder…**: copies every `.mp3` from a selected folder
    into `input/mp3/` on a background `QThread`
    (`Step1ImportThread`, no HPM equivalent — HPM's single-file case
    never needed one; HAM batches can run to thousands of files).
    Additive: files already present by name are skipped, so importing
    from more than one source folder just adds to what's there
  - "Continue" only enables once a CSV and at least one MP3 are staged
- **`gui/widgets/step_widget.py`**: `_run_step(1)` now opens
  `Step1Dialog` first; Continue proceeds into the existing `StepRunner`
  execution (unchanged since v0.2.4), Cancel runs nothing. The former
  `_run_step()` body is now `_dispatch_step_run()`, called directly for
  Steps 2-5 and after a Step 1 dialog accept.

### Evaluated, not ported
- Per-step dialogs for Steps 2, 3, 5 — parameterless, already
  adequately served by the current Run button; a dialog would mostly
  duplicate what's there.
- A Step 4 dialog — found blocked on a separate, pre-existing gap:
  `steps/step4_thumbnail_embed.py`'s font size/color/box are hardcoded
  module constants, never actually read from `step_configurations.step4`
  despite `DEFAULT_SETTINGS` defining them and the CLI reference
  documenting `config --step 4 --set thumbnail_font_size 32` as if it
  works. A dialog would be editing values nothing consults — tracked as
  a separate follow-up (wire the step to `get_step_config()` first).
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`
    (marked per-step dialogs evaluated/done — this completes every item
    identified in the original HPM component-mapping table; added Step
    4 config-wiring as a new tracked item)

---

## HAM [0.2.9] - 2026-09-21 2347 CDT

### Added
- **`utils/log_manager.py`**: `LogRecord` dataclass (timestamp, level,
  level_no, source, message, batch_id, step) with `matches_filter()`
  and `format_display()`, and `GUILogHandler` (replaces
  `utils/qt_log_handler.QtLogHandler`, now removed) emitting structured
  `LogRecord`s instead of plain `(message, level)` strings — ported
  from HPM's `utils/log_manager.py`. `LEVEL_PRIORITY` adds HAM's
  `SUCCESS` and `CRITICAL` levels, which HPM's own filter dropdown
  omits.
- **`utils/log_manager.ContextFilter`** (new, no HPM equivalent) —
  attached to each per-run step logger in `step_widget.py`, stamps
  `batch_id`/`step` onto every record that reaches it, even when step
  code logs via plain `self.logger.info(...)` without `extra=`. HPM
  doesn't need this: all of its step logic shares one logger that
  `LogManager` itself tags; HAM creates a fresh logger per step
  invocation, so without this filter, batch/step filtering on
  step-internal log lines would be useless. Verified end-to-end with an
  unmodified step class.
- **`gui/widgets/log_widget.py`**: `LogWidget` absorbed HPM's
  `EnhancedLogWidget`/`LogFilterBar`
  (`Photos/Version-2/Framework/gui/widgets/enhanced_log_widget.py`) —
  level/batch/step filtering, text search, auto-scroll, a status count,
  export (now on the widget itself, available in both the main Logs
  tab and the pop-out), and a bounded record buffer (`max_records`,
  default 2000, evicts oldest on overflow). Deliberately **not**
  ported: HPM's forced dark background and per-level text color — HAM's
  log pane follows the app's current theme instead of overriding it.

### Changed
- **`gui/widgets/step_widget.py`**: `log_to_gui()` now builds a
  `LogRecord` (tagged with the current batch and, where known, step)
  and emits it via the shared `GUILogHandler.log_emitted` signal
  instead of the retired `QtLogHandler.log_record` string signal; the
  "Step N: OK" completion message now logs at `SUCCESS` level instead
  of `INFO`, matching HPM's `step_complete()` convention now that
  `SUCCESS` is a real filterable level.
- **`gui/main_window.py`**: wires `GUILogHandler.log_emitted` to
  `LogWidget.append_log()` (was `QtLogHandler.log_record` →
  `LogWidget.append()`); `_pop_out_logs()` seeds the dialog with the
  main tab's existing `LogRecord`s (`get_records()`) instead of raw
  text, so the pop-out's filters have real history to work with from
  the moment it opens; batch selection now also calls
  `log_widget.add_batch_option()` / `log_viewer_dialog.add_batch_option()`
  to populate the Batch filter dropdown.
- **`gui/dialogs/log_viewer_dialog.py`**: now a thin pop-out wrapper
  around the upgraded `LogWidget` (matching HPM's own
  `LogViewerDialog`, which is similarly thin around
  `EnhancedLogWidget`) — the dialog's own Export button was removed
  since `LogWidget` now has one.

### Removed
- **`utils/qt_log_handler.py`** — superseded by
  `utils/log_manager.GUILogHandler`; no remaining references.
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`
    (marked the `LogRecord`/`GUILogHandler` upgrade complete — this was
    the last tracked HPM-parity gap in the logging pipeline)

---

## HAM [0.2.8] - 2026-09-21 2338 CDT

### Added
- **`gui/dialogs/log_viewer_dialog.py`** (new) — `LogViewerDialog`,
  ported from HPM's `gui/dialogs/log_viewer_dialog.py`
  (`Photos/Version-2/Framework/gui/dialogs/log_viewer_dialog.py`),
  trimmed to what HAM's logging pipeline currently supports:
  - Opens logs in a standalone, independently-positioned window (useful
    for a second monitor), offset from the main window like HPM's
  - Carries over the main Logs tab's existing text when first opened,
    then stays live via the shared `LogManager` GUI handler — the main
    tab and the pop-out update simultaneously
  - Plain-text export to a file, and the window title tracks the
    current batch name
  - **Not ported**: HPM's `EnhancedLogWidget`/`LogFilterBar`
    (level/batch/step filtering, text search) — those need HPM's
    structured `LogRecord` object, which HAM's `QtLogHandler` doesn't
    emit (it emits plain `(message, level)` strings). Upgrading that
    pipeline is tracked as a follow-up (Phase 2 item 7 in the dev plan)
    that would also unlock `SettingsDialog`'s remaining controls.
- **`gui/widgets/log_widget.py`**: `LogWidget` gained a `pop_out_requested`
  signal and a "Pop Out" button (mirroring HPM's `EnhancedLogWidget`),
  plus `set_popped_out()` to hide that button on the pop-out's own
  internal `LogWidget` instance.

### Changed
- **`gui/main_window.py`**: `_create_logs_tab()` wires
  `log_widget.pop_out_requested` to a new `_pop_out_logs()` handler
  (also reachable via View → Pop Out Logs, Ctrl+L, mirroring HPM); the
  dialog is created once per open and cleared via `_on_log_viewer_closed()`
  when closed, matching HPM's lifecycle. Batch selection updates the
  pop-out's title if it's open, and `closeEvent()` closes it on app exit.
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`
    (marked LogViewerDialog item complete — all five headline HPM
    GUI/infrastructure ports from this plan are now done; remaining
    work is the `LogRecord` upgrade, per-step dialogs, and testing)

---

## HAM [0.2.7] - 2026-09-21 2333 CDT

### Added
- **`gui/dialogs/settings_dialog.py`** (new) — `SettingsDialog`, ported
  from HPM's `gui/dialogs/settings_dialog.py`
  (`Photos/Version-2/Framework/gui/dialogs/settings_dialog.py`), trimmed
  to what HAM's infrastructure currently supports:
  - **Appearance**: "Change Theme…" delegates to `MainWindow`'s existing
    `_show_theme_dialog()` flow instead of porting a separate
    `ThemeDialog` class
  - **Logging**: verbosity level (minimal/normal/detailed), persisted
    via `QSettings("HSTL", "AudioMetadata")` under `logging/verbosity`
    and applied to `LogManager.set_verbosity()` on save
  - **Not ported**: HPM's master logging enable/disable switch,
    per-batch-logging toggle, console capture, and GUI log buffer size
    — HAM's `LogManager`/`LogWidget` don't have the underlying
    capabilities yet (`set_enabled`, `set_per_batch_logging`, console
    capture, a bounded buffer), so those controls were left out rather
    than wired to nothing

### Changed
- **`gui/main_window.py`**: `_show_settings()` now opens the real
  `SettingsDialog` instead of the "coming soon" message box;
  `_wire_log_handler()` now reads the persisted `logging/verbosity`
  setting and applies it via `LogManager.set_verbosity()` at startup, so
  the verbosity choice actually survives a restart
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`
    (marked SettingsDialog item complete in the HPM component-mapping
    table and Next Steps)

---

## HAM [0.2.6] - 2026-09-21 2330 CDT

### Added
- **`gui/widgets/config_widget.py`** (new) — `ConfigWidget`, ported from
  HPM's `gui/widgets/config_widget.py`
  (`Photos/Version-2/Framework/gui/widgets/config_widget.py`): a
  read-only `QTreeWidget` view of the current batch's
  `project_config.yaml`, with a Refresh button. HPM's `config_changed`
  signal was declared but never emitted anywhere in HPM itself, so it
  was not ported.

### Changed
- **`gui/main_window.py`**: `_create_config_tab()` now builds a real
  `ConfigWidget` (wrapped in a `QScrollArea`, same as the other tabs)
  instead of the `"Configuration editor — coming soon"` placeholder
  label; `_on_batch_selected()` now calls `config_widget.set_config()`
  alongside the existing `step_widget`/`batch_info_panel` updates
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`
    (marked ConfigWidget item complete in the HPM component-mapping
    table and Next Steps)

---

## HAM [0.2.5] - 2026-09-21 1454 CDT

### Added
- **`utils/log_manager.py`** (new) — `LogManager` singleton, ported from
  HPM's `utils/log_manager.py`
  (`Photos/Version-2/Framework/utils/log_manager.py`):
  - `setup_session_logging()` — one rotating log file per app run, at
    `~/.hstl_audio_framework/logs/session_<timestamp>.log` (mirrors HPM's
    `~/.hstl_photo_framework/logs/` convention)
  - `setup_batch_logging()` — a consolidated, rotating `batch_<id>.log`
    per batch, created when a batch is selected
  - `get_gui_handler()` — a singleton GUI handler, now owned by
    `LogManager` instead of created ad hoc in `main_window.py`
  - `debug`/`info`/`warning`/`error`/`success`/`critical` and
    `step_start`/`step_complete`/`step_error` convenience methods,
    matching HPM's API
  - Adapted rather than copied 1:1: reuses HAM's existing
    `utils/qt_log_handler.QtLogHandler` (`(message, level)` signal,
    matching `LogWidget.append()`) instead of porting HPM's richer
    `LogRecord`/`GUILogHandler` dataclass — that belongs with a future
    `LogViewerDialog` port, noted in the dev plan's Next Steps

### Changed
- **`gui/main_window.py`**: `_wire_log_handler()` now sets up
  `LogManager` (session logging + GUI handler) instead of creating a
  `QtLogHandler` directly; `_on_batch_selected()` now calls
  `log_manager.setup_batch_logging()` and logs batch selection through
  `LogManager` instead of appending directly to `LogWidget`
- **`gui/widgets/step_widget.py`**: `_run_step()` now also attaches the
  active batch's `LogManager` handler (via `get_batch_handler()`) to the
  per-run step logger, so step messages land in the batch's consolidated
  log file in addition to the existing per-run
  `step{N}_<timestamp>.log` file (unchanged since v0.2.3)
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`
    (marked LogManager item complete in the HPM component-mapping table
    and Next Steps)

---

## HAM [0.2.4] - 2026-09-21 1435 CDT

### Added
- **`gui/workers.py`** (new) — `StepRunner(QThread)`, ported from HPM's per-step
  `QThread` worker pattern (`MetadataEmbeddingThread` in
  `Photos/Version-2/Framework/gui/dialogs/step5_dialog.py`). Runs a single
  `StepProcessor` off the UI thread and reports the outcome via `finished`
  (step_num, `StepResult`) / `error` (step_num, message) signals.

### Changed
- **`gui/widgets/step_widget.py`**: `_run_step()` now dispatches to a
  `StepRunner` instead of calling `step.run(context)` synchronously on the
  UI thread — resolves the `TODO: run in a QThread` marker from v0.2.3.
  - New `_on_step_finished()` / `_on_step_error()` slots handle the
    terminal outcome (GUI log, status refresh, `step_executed` signal)
  - Step buttons and "Run All" are disabled while any step is running,
    since steps share the batch's `tmp/` working files and must not
    overlap
  - `_run_all()` no longer loops synchronously; it starts the next
    incomplete step and `_continue_run_all()` chains to the following
    step from the `finished` signal, stopping on failure
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`
    (marked QThread item complete in the HPM component-mapping table and
    Next Steps)

---

## HAM [0.2.3] - 2026-06-29 2047 CDT

### Fixed
- **Step logging now reaches the GUI and log files** — previously `log_to_gui`
  was a no-op and no file handler was attached, so step failures were silent
  in the app:
  - `utils/qt_log_handler.py` (new): `QtLogHandler` — a `QObject` +
    `logging.Handler` that emits each record as a `log_record(msg, level)`
    Qt signal
  - `gui/main_window.py`: `_wire_log_handler()` creates the handler, connects
    its signal to `LogWidget.append`, attaches it to the root `"ham"` logger
    (all system messages captured), and passes it to `StepWidget`
  - `gui/widgets/step_widget.py`: `set_log_handler()` stores the handler;
    `_run_step()` now creates a unique per-run logger with a file handler
    writing to `<batch>/logs/step{N}_<timestamp>.log` plus the GUI handler;
    `log_to_gui()` emits via the handler signal instead of silently passing

---

## HAM [0.2.2] - 2026-06-29 2033 CDT

### Fixed
- **New Batch dialog**: each batch now gets its own isolated sub-directory
  under the batches root instead of all batches sharing the same folder.
  - Browse now selects the **batches root** (default `C:\Data\HSTL_Audio_Batches`);
    the actual `data_dir` is computed as `<root>\<batch_name>`
  - Live preview label shows the computed path as the user types the batch name
  - Validation prevents accepting the dialog with an empty name or root field
  - Example result: `C:\Data\HSTL_Audio_Batches\SR59_Series\` with full
    `input/`, `output/`, `reports/`, `logs/`, `config/` sub-tree

---

## HAM [0.2.1] - 2026-06-29 2005 CDT

### Added
- **Step 5 implemented** (`steps/step5_validation.py`) — Output Validation
  & Reporting; full pipeline is now complete (all 5 steps operational):
  - Per-file checks: file size bounds (10 KB – 100 MB), valid ID3 header,
    required frames (TIT2, TALB, TPE1, TRDA, TCON), APIC front-cover present
  - Cross-references TALB and TIT2 against `csv_records` when available in
    context (catches embed mismatches between Steps 2 and 3)
  - Writes timestamped `reports/step5_report_YYYYMMDD_HHMMSS.txt` with
    PASS/FAIL per file, field readback (title, date, art size), and ERROR
    lines for each failure
  - Stores `validation_passed` and `validation_report` path in context;
    `validate_outputs` surfaces warnings if any file failed

---

## HAM [0.2.0] - 2026-06-29 2001 CDT

### Added
- **Step 4 implemented** (`steps/step4_thumbnail_embed.py`) — Album Art
  Embedding; pure Pillow + Mutagen, no FFmpeg required:
  - Opens `assets/HST-blank-album-art.jpg` as base image
  - Overlays accession number in Arial Bold 32 / yellow / x=10,y=10 with
    semi-transparent black background box for legibility; font fallback
    chain: `arialbd.ttf` → `arial.ttf` → Pillow default
  - Encodes result as JPEG in-memory (BytesIO, quality=90)
  - Embeds as APIC type-3 (front cover) frame via Mutagen ID3; saves to
    `output/processed/` as ID3v2.3
  - `validate_outputs` spot-checks APIC frame presence in each output file
- **`assets/HST-blank-album-art.jpg`** — canonical 43 KB base album art
  image committed to repo; `PathManager.thumbnail_base` updated to point
  to this file

---

## HAM [0.1.9] - 2026-06-29 1931 CDT

### Added
- **Single-instance guard with window raise failover** (`gui/single_instance.py`):
  - Uses `QLocalServer` / `QLocalSocket` — second launch connects to the
    running instance, sends a `"raise"` signal, and exits silently (no dialog)
  - Primary instance receives the signal, un-minimises if needed, and calls
    `raise_()` / `activateWindow()` to come to the foreground
  - Replaces the HPM pattern (error popup + exit) with a smooth failover
  - `HAM.spec` updated: `PyQt6.QtNetwork` and `gui.single_instance` added
    to `hiddenimports`

---

## HAM [0.1.8] - 2026-06-29 1732 CDT

### Added
- **pyqt-app-info integration** — `Help → About` now uses the shared
  `AboutDialog` from `pyqt-app-info` (pattern matches HPM, ATW, MDV):
  - `AppIdentity` carries app name, short name, version, commit date,
    description, and 5 feature bullets
  - `gather_info()` auto-detects runtime environment (Python source vs.
    PyInstaller compiled EXE)
  - `AboutDialog` renders identity + execution mode + Python/platform info
  - `requirements.txt` updated: `pyqt-app-info[qt]>=0.1.0`
  - `HAM.spec` updated: `pyqt_app_info` and `pyqt_app_info.qt` added to
    `hiddenimports` for EXE build

---

## HAM [0.1.7] - 2026-06-29 1723 CDT

### Added
- **PyInstaller build** (`HAM.spec`, `version_info.txt`) — first standalone
  Windows EXE build:
  - Single-file EXE; UPX compressed; `console=False` (no terminal window)
  - Bundles ThemeManager and Icon\_Manager\_Module via `pathex`
  - All HAM packages, PyQt6, mutagen, Pillow, PyYAML, colorama, tqdm included
  - Windows EXE metadata: company, product name, file version embedded via
    `version_info.txt`
  - `build/` and `dist/` added to `.gitignore`
  - Rebuild command: `.\.venv\Scripts\pyinstaller.exe HAM.spec`

---

## HAM [0.1.6] - 2026-06-29 1323 CDT

### Fixed
- **Right column Pipeline Progress** — removed redundant per-step detail
  rows (duplicated the left column); only the "X of 5 steps complete"
  summary line is now shown
- **Batch ID and Data Directory labels** — removed hardcoded `font-size: 10px`;
  both now inherit the application font size

---

## HAM [0.1.5] - 2026-06-29 1304 CDT

### Added
- **Two-column layout** for Current Batch tab — left column retains the
  five-step workflow panel; right column is a new `BatchInfoPanel` widget:
  - **Batch Details** — Name, Batch ID, Status, Created, Last Accessed
  - **Pipeline Progress** — "X of 5 steps complete" summary + per-step
    ✓ Done / ○ Pending with step label for each of the 5 steps
  - **Input Files** — CSV filename, CSV file size (KB/MB), MP3 file count,
    Refresh button to rescan `input/csv/` and `input/mp3/`
  - **Data Directory** — full path + Open Folder button
  - Splitter position (default 60/40) persists across sessions via QSettings
- **Default Browse directory** (`C:\Data\HSTL_Audio_Batches`) in New Batch
  dialog — if the path does not exist, user is prompted to create it; error
  dialog shown if creation fails; falls back to OS default if declined

### Changed
- `StepWidget` centering removed — step rows now fill the left column
  naturally (centering HBox/max-width was only appropriate when the widget
  occupied the full tab width)

---

## HAM [0.1.4] - 2026-06-29 1830 CDT

### Added
- **Step 1 implemented** (`steps/step1_csv_prep.py`) — CSV preparation and
  MP3/CSV filename matching; replaces stub:
  - Locates the CSV in `input/csv/`; validates all `REQUIRED_CSV_COLUMNS` present
  - Detects Sound\_File columns by name prefix (`sound_file*`), falls back to
    positional columns beyond the required set
  - Strips full URL prefixes from Sound\_File values to extract bare MP3 basenames
    (adapted from `match-audio-files.py`)
  - Reports matched / CSV-only / MP3-only file counts via logger
  - Writes `reports/step1_prep_report.txt` with full match detail
  - Populates `context.shared_data`: `csv_path`, `sound_file_cols`,
    `matched_mp3s`, `unmatched_csv_files`, `unmatched_mp3_files`
  - Fails only when no matches found; unmatched files are warnings

### Fixed
- **New Batch button** on Batches tab was dead — `_handle_batch_action()` called
  `registry.get_batch("")` before checking the action, got `None`, and returned
  early; `"new"` is now intercepted before the registry lookup and routed to
  `_new_batch()` (workaround: File → New Batch… still worked)

---

## HAM [0.1.3] - 2026-06-29 1040 CDT

### Added
- **`run.ps1`** — PowerShell launcher; auto-creates `.venv`, installs
  `requirements.txt` on first run or when it changes, then launches `ham_gui.py`;
  patterned after HPM `run.ps1`
- **Help menu** expanded to match HPM: User Guide (F1), Change Log, HAM Issue
  Tracker — all open GitHub URLs via `QDesktopServices`/`webbrowser`; `_open_url()`
  helper with `webbrowser` fallback
  - User Guide → `https://github.com/juren53/HST-Metadata-Audio/blob/master/README.md`
  - Change Log → `https://github.com/juren53/HST-Metadata-Audio/blob/master/CHANGELOG.md`
  - Issue Tracker → `https://github.com/juren53/HST-Metadata-Audio/issues`

### Changed
- **Step widget layout** — step rows now centred in a 720 px max-width column with
  horizontal stretch spacers; status label fixed at 100 px, Run Step button fixed at
  110 px; Run All button left-aligned and non-stretching (was full-width)
- **Step 4 label** renamed from "Thumbnail Creation & Embedding" to "Album Art
  Embedding" in `step_widget.py`, `step4_thumbnail_embed.py`

---

## HAM [0.1.2] - 2026-06-29 0948 CDT

### Added
- **ZoomManager** (`gui/zoom_manager.py`) — singleton font-scaling manager; mirrors
  `gui/zoom_manager.py` in HPM and the canonical `~/Projects/zoom-manager` module
  - 8 discrete zoom levels: 75%–200% (0.75 / 0.85 / 1.0 / 1.15 / 1.3 / 1.5 / 1.75 / 2.0)
  - Persists zoom level via `QSettings("HSTL", "AudioMetadata")` key `ui/zoom_level`
  - Emits `zoom_changed(float)` signal; base font captured once at startup
- **View menu** in `gui/main_window.py` — Zoom In (Ctrl++ / Ctrl+=), Zoom Out (Ctrl+-),
  Reset Zoom (Ctrl+0); View sits between Edit and Batch in the menu bar
- **Ctrl+Wheel zoom** — `wheelEvent` in `MainWindow` zooms in/out when Ctrl held
- Base font initialized in `ham_gui.py` immediately after `app.setStyle("Fusion")`;
  zoom preference applied at window load, saved at window close

---

## HAM [0.1.1] - 2026-06-29 0940 CDT

### Added
- **ThemeManager integration** (`gui/theme.py`) — wires `~/Projects/ThemeManager`
  into the HAM GUI; provides 6 built-in themes: light, dark, solarized\_light,
  solarized\_dark, dracula, github
- **Edit → Theme Selection…** menu item — `QInputDialog` theme picker that applies
  the Fusion palette immediately and persists selection to QSettings
- Theme loaded from QSettings on startup; default is **dark**; falls back to dark
  if saved theme is not available in the registry

### Fixed
- **`app.setStyle("Fusion")`** added to `ham_gui.py` — without this, ThemeManager's
  palette is applied to the native Windows style engine, causing menus and controls
  to render incorrectly ("blown out")
- **Default theme changed** from `light` to `dark` in `gui/theme.py`

---

## HAM [0.1.0] - 2026-06-29 1200 CDT

### Added
- **Full framework scaffold** — Phase 1 CLI and Phase 2 GUI skeleton, structured after HPM
  (HSTL Photo Metadata Framework):

  **Core infrastructure (fully functional):**
  - `__init__.py` — version string (`0.1.0`), app name constants
  - `config/config_manager.py` — YAML-backed ConfigManager with dot-notation get/set,
    5-step status tracking, config validation
  - `config/settings.py` — DEFAULT_SETTINGS dict, REQUIRED_CSV_COLUMNS list
  - `utils/validator.py` — ValidationResult dataclass (errors, warnings, merge)
  - `utils/path_manager.py` — PathManager; all batch directory paths in one place
  - `utils/logger.py` — HAMLogger with SUCCESS level, colour console output, file handler
  - `utils/file_utils.py` — safe_copy, count_mp3s, list_mp3s, open_in_explorer
  - `utils/batch_registry.py` — BatchRegistry YAML store; full CRUD + lifecycle management
  - `steps/base_step.py` — StepProcessor ABC, ProcessingContext, StepResult
  - `core/pipeline.py` — Pipeline orchestrator; dry-run and continue-on-error flags

  **Step modules:**
  - `steps/step2_csv_validation.py` — **fully implemented**: reads CSV, converts
    DD-MMM-YY dates to ISO 8601, validates all REQUIRED_CSV_COLUMNS, stores
    clean record list in ProcessingContext
  - `steps/step3_metadata_embed.py` — **fully implemented**: Mutagen ID3v2.3 tag
    embedding; all ATW tag mappings (TIT1/2/3, TALB, TPE1, COMM, TCOP, TPUB, TSRC,
    TDAT, TYER, TORY, TRDA, TOFN, TCON, WOAS, WXXX, TEXT, TXXX:ISBJ/IPRD/TLOC/ICRD,
    IPLS); copies originals to output/tmp/ before writing; saves with v2_version=3
  - `steps/step1_csv_prep.py` — **stub**: structure and TODO comments in place
  - `steps/step4_thumbnail_embed.py` — **stub** (Album Art Embedding): structure and TODO comments in place
  - `steps/step5_validation.py` — **stub**: structure and TODO comments in place

  **CLI entry point (`hstl_audio.py`):**
  - `init` — initialise batch; creates full directory tree; registers in BatchRegistry
  - `batches` — list all active batches (--all for archived/completed)
  - `run` — execute steps (--step N / --steps 1-3 / --all / --from N / --continue)
  - `status` — show batch step completion and data directory
  - `validate --dependencies` — checks mutagen, Pillow, PyYAML, colorama, tqdm
  - `batch info/complete/archive/reactivate/remove` — lifecycle management

  **GUI (`ham_gui.py` + `gui/`):**
  - `ham_gui.py` — PyQt6 launcher; ATW icon (copied from audio-tag-writer project);
    Windows AppUserModelID and taskbar icon fix via IconLoader
  - `gui/main_window.py` — 4-tab QMainWindow (Batches / Current Batch / Config / Logs);
    menu bar; status bar with version label; QSettings geometry persistence
  - `gui/widgets/batch_list_widget.py` — sortable batch table with context menu
  - `gui/widgets/step_widget.py` — per-step run buttons with status indicators;
    progress bar; Run All button
  - `gui/widgets/log_widget.py` — timestamped scrolling log pane with Clear button
  - `gui/dialogs/new_batch_dialog.py` — name + folder-picker dialog
  - `gui/dialogs/batch_info_dialog.py` — read-only batch detail dialog

  **ATW icon set** (`gui/resources/icons/`) — copied from `audio-tag-writer` project:
  app.ico, app.icns, app.png, app_16×16 through app_256×256

- **`requirements.txt`** — mutagen>=1.47, Pillow>=10, PyYAML>=6, PyQt6>=6.6,
  colorama>=0.4.6, tqdm>=4.66

### Notes
- Steps 1, 4, and 5 are stubs — implementation planned for subsequent sessions
- Step widget runs steps on the main thread; QThread wrapping planned for next session
- GUI Configuration tab is a placeholder; ConfigWidget implementation planned

---

## HAM [0.0.2] - 2026-05-02 1800 CDT

### Changed
- **Framework renamed** — "HSTL Audio Framework" → "HSTL Audio Metadata Framework" throughout
  development plan documentation
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`

- **Metadata tag library decision** — Step 3 (metadata embedding) will use the **Mutagen**
  Python library instead of FFmpeg; FFmpeg retained for Step 4 thumbnail image generation only
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`

- **Prototype reference updated** — all references to `audio-tags-09.py` updated to
  `audio-tags-12d.py` (v0.12d) as the canonical prototype
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`

### Added
- **`match-audio-files.py`** — utility script that matches MP3 files in the working directory
  against accession numbers from a CSV file; reports match counts and unmatched files;
  incorporated into the plan as a Step 1 pre-flight utility

- **Audio Metadata Tag Field Mappings table** — expanded tag table reflecting the v0.12d
  prototype, including:
  - Added `TCON` (Genre = speech), `dc:description`, `xmpDM:logComment`, `©cmt`, `©pub`,
    `dc:publisher` fields present in v0.12d
  - Mutagen Notes column identifying native frames vs. TXXX workarounds
  - Correction: `ISRC` key renamed to correct Mutagen frame name `TSRC`
  - `ISBJ`, `IPRD`, `TLOC`, `ICRD` flagged as TXXX frames (no native ID3 equivalent)
  - XMP and iTunes © tags (`dc:description`, `xmpDM:logComment`, `©cmt`, `©pub`,
    `dc:publisher`) removed from HAM tag set — not supported by Mutagen for MP3 files
  - ID3v2.3-only frames (`TDAT`, `TRDA`, `TORY`, `TYER`, `IPLS`) flagged as requiring
    `v2_version=3` on save
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`

### Fixed
- **Known bug flagged** — `IPLS` (Speakers) is hardcoded in the v0.12d prototype;
  noted as a known issue to correct in the HAM framework implementation
  - **Files Modified**: `docs/HSTL_Audio_Framework-Development_Plan.md`

---

## HAM [0.0.1] - 2026-04-20 0000 CDT

### Added
- **Development Plan** (`docs/HSTL_Audio_Framework-Development_Plan.md`) — initial
  framework design document covering:
  - Proposed project directory structure
  - Core architecture patterns (plugin/pipeline/configuration-driven/multi-batch)
  - Five-step process overview with validation requirements
  - CLI interface design with full command reference
  - Data directory and configuration file structure
  - ID3 tag field mappings (based on `audio-tags-09.py` v0.09)
  - Multi-batch workflow and batch lifecycle states
  - Implementation strategy and development order
  - Dependencies, testing strategy, and risk mitigation

---

## Prototype History (audio-tags.py / ATW)

> The following documents the evolution of the audio tagging prototype script that preceded
> the HAM framework. This code is the reference implementation for Steps 2–4.

| Version | Date            | Description                                                                 |
| ------- | --------------- | --------------------------------------------------------------------------- |
| v0.12d  | 05 Oct 2024     | Added additional description tags; date string appended to description fields for Round 4 testing |
| v0.11   | 21 Sep 2024     | Code migrated to Windows 11; removed tag key prefixes; updated base album cover image |
| v0.09   | 31 Aug 2024     | Updated tag list per LAA guidance email of 2024-08-13                      |
| v0.08   | 03 Jul 2024     | Fixed single-digit day problem using `dt.isoformat()[:10][-2:]`            |
| v0.07   | 01 Jul 2024     | Renamed to `audio-tags.py`; `csv_filename` variable introduced              |
| v0.06   | 30 Jun 2024     | Intermediate FFmpeg output written to `tmp/` directory                     |
| v0.05   | 29 Jun 2024     | Tagged MP3s written to `processed/` directory                              |
| v0.04   | 29 Jun 2024     | Custom thumbnails embedded into MP3 files via FFmpeg                       |
| v0.03   | 26 Jun 2024     | ID3 metadata tags written to MP3 files via FFmpeg                         |
| v0.02   | 25 Jun 2024     | Metadata read from CSV file using `csv.DictReader`                        |
| v0.01   | 24 Jun 2024     | Initial script; date conversion from `LIST_Audio-Dates.txt`               |
