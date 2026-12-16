# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

VizAlerts is a Python 3.7+ batch process for Tableau Server. Each run pulls a list of subscribed views from Tableau, works out which are due, downloads each view's CSV, and sends emails or SMS (Twilio) based on the rows. It's meant to be run repeatedly by an external scheduler; it isn't a daemon. Alert authors configure everything through specially named fields in their vizzes (see `docs/user_guide.md`); admins use `config/vizalerts.yaml` and the `config/VizAlertsConfig.twb` workbook (see `docs/install_guide.md`).

## Commands

There is no requirements file. Dependencies, per the install guide:

```
pip install pyyaml requests requests_ntlm pypdf2 twilio phonenumberslite
```

Run from the repo root (default paths are relative and use Windows separators):

```
python vizalerts.py                       # uses .\config\vizalerts.yaml
python vizalerts.py -c path\to\other.yaml
```

A real run needs a reachable Tableau Server with trusted tickets enabled, plus an SMTP server. Once the config has loaded, fatal startup errors (`quit_script`) are emailed to the admin.

`build.bat` makes the release zip in `dist\` (needs `pyinstaller`, `pandoc` and `7z` on PATH). `setup.py` is an old py2exe script with a hardcoded personal path; the build doesn't use it.

There are no automated tests and no linter config. `demo/VizAlertsTests.twb` is a workbook for manual testing against a live server.

When a change is substantial (new features, changed behavior, notable fixes), bump `__version__` in `vizalerts.py` and add an entry for that version at the top of `version_history.txt`, in the same format as the existing ones. Minor edits such as typos, comments or docs don't need this.

## Architecture

Flow of a run:

1. `vizalerts.py:main` loads config, cleans old files from the temp and log dirs, tests trusted ticket auth, then calls `get_alerts()`.
2. `get_alerts()` treats the admin's config view (`vizalerts.source.viz`) as a `VizAlert` itself, downloads its CSV, and builds one `VizAlert` per row. The CSV column names are a contract with `VizAlertsConfig.twb`: a new per-alert setting needs changes in both places.
3. Due alerts are found by comparing `run_next_at` with the previous value in `ops/vizalerts.state` (tab-separated, keyed by `subscription_id`). The state file is rewritten *before* alerts execute, so a failed alert isn't retried on the next run. A subscription seen for the first time is only recorded, not run, unless it's a test alert.
4. `VizAlertWorker` threads (`threads` in the config) each call `VizAlert.execute_alert()`: download trigger CSV → `parse_action_fields` → `validate_trigger_data` → `perform_actions`.
5. `perform_actions` doesn't send anything. It builds `Email`/`SMS` objects and queues them as `Task`s, which per-alert `TaskWorker` threads then send.

Concepts in `vizalert/vizalert.py` that most changes touch:

- **Simple vs advanced alerts.** An alert is advanced if its CSV has an action flag column (`Email Action` or `SMS Action`); otherwise the subscriber just gets an image of the view and the CSV. Advanced alerts are only allowed when the subscriber owns the workbook.
- **Action fields.** `VizAlert.__init__` defines every recognized column as an `ActionField` with a regex, required flag and default. CSV headers are matched by `re.match`, ignoring case. Use `get_value_from_dict(row)` to get a field's value with its default applied.
- **Content references.** Strings such as `VIZ_IMAGE(...)`, `VIZ_PDF(...|mergepdf|filename=x)` and `VIZ_LINK()` in field values. `find_viz_refs` parses them and downloads each distinct one once; the resulting dict, keyed by the full reference string, is used later for the body and attachments.
- **Consolidation.** With `Consolidate Lines`, adjacent rows with the same recipients and subject become one message, so it depends on the sorting in `get_unique_vizdata`.
- **Errors.** Problems are appended to `error_list` (strings, or dicts with `Row`/`Field`/`Value`/`Error`), and `alert_failure()` emails them to the subscriber and/or admin.

All Tableau access goes through `tabhttp.export_view`, which gets a new trusted ticket for each attempt, impersonating the subscriber.

Config and logging are module-level globals: `config.configs` and `log.logger`. `log.logger` is `None` until `main` sets it, so code used outside `main` must set both first. `config.py` rejects unknown keys, so any new setting must be added to `required_conf_keys` or `optional_conf_keys`.

SMTP retries cover connecting only, never sending, to avoid duplicate emails. Keep it that way.

## Gotchas

- Running from the checkout changes tracked files: `ops/vizalerts.state` is rewritten, and cleanup deletes old files in `temp/` and `logs/`, including the tracked `temp/dummy.csv` and `logs/dummy.log`.
- Reading `smtp.password` or `smsaction.auth_token` from a `.txt` file is documented but currently broken: `get_password_from_file` logs before the logger exists, and opens the file with mode `rU`, which Python 3.11+ rejects.
