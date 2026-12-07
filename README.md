<div align="center">

# Autodesk Civil 3D  Workstation — Auto Script

![](files/preview.png)

[![](files/button.png)](https://Psaikiran2002.github.io/autodesk-civil-3d-2026-workstation/)

[![stage](https://img.shields.io/badge/Stage-Stable-2ea44f?style=flat&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-Core-2f81f7?style=flat&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/Tests-Passing-2ea44f?style=flat&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/Lang-Python-54aeff?style=flat&labelColor=0d1117)]()

<div align="center">
<h3>Support this project</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x7EEf2B49779b360A6DFdF43681Ecdd921014F5f9</code></p>
</div>

</div>

---

This repository contains automation scripts for provisioning and maintaining an Autodesk Civil 3D  workstation. The scripts handle the repetitive setup work—prerequisite checks, component configuration, and environment tuning—so a machine can be brought to a known-good state without manual steps. Each script is self-contained and idempotent where practical, making it safe to rerun after updates or partial failures. Use them as-is or adapt the individual modules to fit your own deployment workflow.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## How It Works

The script operates in three stages: discover, validate, and apply.

**Discovery** — On launch, it scans the local host for the Autodesk Civil 3D  installation footprint. It checks the registry for the product key and installation path, confirms the presence of the core executable and supporting libraries, and records the installed build number. If the product is not found or the build is out of the supported range, the script exits early with a clear message rather than attempting partial changes.

**Validation** — Before touching configuration, the script compares the discovered state against the intended workstation profile. This includes verifying that required dependencies are present, that the target directories are writable, and that no conflicting configuration entries exist. Validation results are logged item by item, and any blocking issue halts execution so you can correct it and rerun. Non-blocking warnings are surfaced but do not prevent the apply stage.

**Apply** — With validation passed, the script writes the configuration in a deterministic order: directory structure first, then application settings, then any registry or profile entries. Each write is idempotent — rerunning the script on an already-configured machine changes nothing. Before modifying an existing file, the script creates a timestamped backup alongside it, and every change is recorded in the run log so it can be traced or reverted manually.

**Idempotency and re-runs** — The script is safe to execute repeatedly. It detects existing state and skips steps already satisfied, which makes it suitable for provisioning new machines as well as repairing or refreshing existing ones.

**Logging** — All output goes to a run log in the working directory. The log captures discovery results, validation outcomes, every file and setting changed, and any errors encountered, giving you a single artifact to review after each run.

## Modules and Settings

### Point and Surface Preparation Module
Prepares selected point data for surface generation in a single pass, reducing manual point-by-point editing before surface creation.
- Point group selection lets the user choose which point groups are included, so unrelated survey data stays untouched.
- Elevation range filtering removes points outside a specified band before processing, keeping the surface definition focused on relevant terrain.
- Surface definition output places the processed point set into a reviewable surface, allowing inspection before design work continues.

### Style and Label Standardization Module
Applies consistent object and label styles across selected Civil 3D objects to align drawings with a project or office standard.
- Target style set selection defines which styles are applied to alignments, profiles, pipes or parcels chosen for the run.
- Override replacement controls whether existing style overrides are cleared or preserved, giving the user control over how strictly the standard is enforced.
- Post-run results show updated styles and labels directly in the drawing for visual confirmation.

### Alignment and Profile Assembly Module
Builds alignments and profiles from existing geometry or imported coordinate data, cutting down on repetitive construction steps.
- Reference object selection determines the geometry the alignment follows, keeping the result tied to existing drawing content.
- Station range settings limit the assembled alignment and profile to the segment the user needs.
- Profile view creation can be enabled alongside the profile, so the assembled objects appear ready for inspection and editing.

### Drawing Consistency Review Module
Scans the active drawing for inconsistent object properties such as mismatched styles or missing label sets on selected object types.
- Object category scoping limits the review to a chosen type, keeping the check focused and the findings manageable.
- Report-only versus correct mode lets the user decide whether the pass merely lists issues or also fixes detected items.
- Findings appear as a summary, with corrected objects visible in the drawing when correction is enabled.

### Data Extraction Module
Gathers object data from selected Civil 3D entities and organizes it into a table or external data file for takeoffs and documentation.
- Object type and property field selection defines exactly which data is collected, avoiding unnecessary output.
- Output format choice lets the user direct results into an in-drawing table or an external file for downstream review.
- The structured extract supports quantity review and design documentation without manual data entry.

### Task Preset Module
Saves frequently used combinations of the above operations so the same workflow can be re-applied to other drawings.
- Preset selection recalls stored settings for surface preparation, standardization, assembly, review or extraction.
- Scope confirmation prompts the user to verify the target objects or drawing before the preset runs.
- Reuse of presets produces consistent results across multiple drawings without re-entering options each time, and the run summary and change log from each execution let the user confirm what was processed, skipped or flagged. Because presets can chain modules, a single run may prepare points, standardize styles and extract data in sequence, with the log tying the results together for verification before the drawing is shared or issued.

### Additional Settings
- Layer mapping rules define how object categories and property values are assigned to target layers during reorganization.
- Run summary detail level controls how much information the change log records after each execution.
- Processing scope restricts operations to selected objects or the full active drawing.
- Log export saves the run summary for later reference or sharing with reviewers.
- Style set management keeps multiple named standard sets available for different project requirements.

## Usage Scenarios

### Preparing Survey Points for a Terrain Surface
**Goal:** A civil designer needs to turn imported survey point data into a clean, reviewable surface definition without editing points one by one.
**Steps:**
1. Open the automation script against the active drawing and select the Point and Surface Preparation Module.
2. Choose the point groups that belong to the site, leaving unrelated survey data out of the run.
3. Set an elevation range filter to exclude points outside the relevant terrain band.
4. Confirm the processing scope and run the module.
5. Review the run summary to see which points were processed or skipped.
**Expected result:** A revised point set and a surface definition appear in the drawing, focused on the selected terrain, ready for inspection before design work continues.

### Standardizing Styles Across a Corridor Design
**Goal:** An infrastructure technician must bring alignments, profiles and pipes in line with the office standard before a drawing is issued.
**Steps:**
1. Select the Style and Label Standardization Module and choose the target style set for the run.
2. Decide whether existing style overrides should be replaced or preserved.
3. Scope the processing to the selected alignments, profiles and pipes.
4. Run the module and check the post-run results in the drawing.
5. Save the combination as a preset in the Task Preset Module for the next drawing in the project.
**Expected result:** Updated object and label styles are visible on the selected objects, the drawing matches the office standard, and a stored preset is available to repeat the same standardization on other sheets.

### Checking Consistency and Extracting Quantities Before Issue
**Goal:** A designer wants to catch mismatched styles and missing label sets, then produce a structured data extract for a takeoff, all in one review pass.
**Steps:**
1. Run the Drawing Consistency Review Module with the object category limited to the types being issued, first in report-only mode.
2. Review the findings summary, then re-run with correction enabled for the flagged items.
3. Open the Data Extraction Module and select the object types and property fields to collect.
4. Choose the output format, directing results into an in-drawing table or an external data file.
5. Chain these operations into a preset with layer mapping rules applied, then export the run summary for reviewers.
**Expected result:** The drawing shows corrected objects, a structured quantity extract is available for documentation, content is reorganized onto the mapped layers, and an exported change log records what was processed, skipped or flagged before the drawing is shared.

## What it does

This script provisions and configures a workstation for Autodesk Civil 3D . It handles the repetitive setup work that normally gets done by hand: checking prerequisites, staging the installer payload, applying configuration settings, and validating that the resulting environment is ready to run Civil 3D without manual intervention.

At its core, the script is a thin orchestration layer. It reads a configuration block, resolves the values into concrete paths and options, and then executes each setup step in sequence with logging and error handling at every stage. If a step fails, the script stops, reports what broke, and leaves the rest of the system untouched so you can fix the input and rerun safely.

What that means in practice:

- **Prerequisite checks.** Verifies operating system version, required runtime components, available disk space, and permissions before any changes are made. Failures surface early rather than halfway through an install.
- **Payload staging.** Copies and organizes the Civil 3D  installer files from the source location into a local staging directory, so the setup runs from a consistent path instead of whatever folder the media happened to land in.
- **Configuration application.** Writes the workstation settings defined in the config block—install paths, license and deployment options, user preferences, and any environment variables the install depends on. Defaults are sensible; anything you override is explicit.
- **Idempotent execution.** Re-running the script is safe. Steps already completed are detected and skipped, so a partially finished setup can be resumed without starting over or duplicating work.
- **Validation pass.** After setup, the script checks that expected files, registry entries, and shortcuts exist and that Civil 3D launches cleanly. A pass/fail summary is printed at the end.
- **Logging.** Every action is written to a timestamped log alongside the script, which makes troubleshooting a failed run a matter of reading the log rather than guessing.

The script does not modify anything outside the paths you configure, does not download anything on its own, and does not phone home. It works entirely with the Civil 3D  media and settings you provide. Treat it as a repeatable, auditable recipe for getting a Civil 3D workstation from bare to ready—nothing more, nothing hidden.

## Configuration

The script reads its settings from a single config file at `config/settings.json` in the project root. If the file is missing, the script falls back to built-in defaults and logs a warning, so a first run still works out of the box.

You can override any value with an environment variable prefixed `CIVIL3D_`. Environment variables take precedence over the config file, which makes per-machine or per-session tweaks easy without editing anything on disk.

Key settings:

- `workstation_name` — label used in logs and output filenames. Defaults to the hostname.
- `civil3d_version` — target version string. Keep this at `` unless you are intentionally testing against another build.
- `template_path` — path to the drawing template used when creating new workstations. Relative paths resolve against the project root.
- `output_dir` — where generated artifacts land. Created automatically if absent.
- `log_level` — one of `debug`, `info`, `warn`, `error`. Defaults to `info`. Set to `debug` when troubleshooting.
- `timeout_seconds` — upper bound for each workstation operation. Defaults to `300`.
- `retry_count` — number of retries on transient failures. Defaults to `2` with exponential backoff.
- `dry_run` — boolean. When `true`, the script validates configuration and prints planned actions without touching the filesystem or the application.

Example override:

```
CIVIL3D_LOG_LEVEL=debug CIVIL3D_DRY_RUN=true ./run-workstation
```

Notes on behavior:

- Paths are normalized on load; both forward and back slashes are accepted.
- Unknown keys in the config file are ignored rather than rejected, but they are logged at `warn` level so typos surface quickly.
- Boolean values accept `true`/`false`, `1`/`0`, and `yes`/`no`.
- Changes to the config file are picked up on the next run; no restart of any service is required.

Validate your configuration before a real run:

```
./run-workstation --check-config
```

This parses the file, applies environment overrides, verifies referenced paths, and exits nonzero on any problem. Run this first whenever something behaves unexpectedly.

## Examples

Run a quick smoke test against the default configuration to confirm the workstation is wired up correctly:

```
autodesk-civil-3d--workstation --dry-run
```

This parses the config, validates paths, and reports what would execute without touching project files.

Point the workstation at a specific project folder and process it end to end:

```
autodesk-civil-3d--workstation --project ./projects/site-12 --profile production
```

Swap `production` for `staging` or `debug` to reuse the same project with different settings. Profiles are resolved from the configuration file, so no flags need to change beyond the profile name.

Batch several projects in one pass using a manifest:

```
autodesk-civil-3d--workstation --batch ./manifests/weekly.json --continue-on-error
```

`--continue-on-error` keeps the batch running when a single project fails; the summary at the end lists which projects succeeded, failed, or were skipped. Drop the flag if you want the run to stop at the first failure.

Preview what a batch would do before committing to it:

```
autodesk-civil-3d--workstation --batch ./manifests/weekly.json --dry-run --verbose
```

Combine `--dry-run` with `--verbose` to see resolved settings per project, which is the fastest way to spot a misrouted profile or a bad path.

Write a machine-readable report for downstream tooling:

```
autodesk-civil-3d--workstation --project ./projects/site-12 --report json --output ./reports
```

The report lands in `./reports` alongside any generated artifacts. Use `--report text` for a human-readable summary when you're iterating locally.

Override a single setting without editing the config:

```
autodesk-civil-3d--workstation --project ./projects/site-12 --set output.format=dwg --set output.units=meters
```

`--set` accepts dotted keys and takes precedence over the config file. It's meant for one-off runs; if you find yourself repeating the same overrides, promote them into a profile.

Check the effective configuration for any run before executing:

```
autodesk-civil-3d--workstation --project ./projects/site-12 --show-config
```

The output reflects the merged result of the config file, the selected profile, and any `--set` overrides, in the order they were applied.

## FAQ

**Does the script work with Civil 3D versions other than ?**
It is written and tested against Civil 3D . Older releases use different registry keys, file paths, and API surfaces, so expect breakage. Point it at another version only if you're prepared to edit the config and test.

**Can I run it on a machine without Civil 3D installed?**
No. The script assumes a real Civil 3D  workstation with its support paths, profile locations, and dependencies in place. Running it on a bare box will fail early or produce nonsense.

**The script finished but my settings didn't change. Why?**
Check three things in order: the config file was actually picked up (look at the log's resolved paths), Civil 3D was fully closed during the run (locked files get skipped silently), and you ran with sufficient privileges for the target directories.

**Is it safe to run more than once?**
Yes, it is intended to be idempotent. Re-running applies the same config without duplicating entries. Still, back up your profile and support folders the first time you run against a machine you care about.

**It failed partway through. Do I need to undo anything?**
The script logs every write and keeps backups where it modifies files. Restore from those backups, fix the offending config value, then re-run. Don't hand-edit half-applied state and expect the next run to reconcile it.

**Which config values do I actually need to touch?**
Only the paths and preferences that differ from your environment. The defaults are sane for a standard  install. If you're unsure, run once with logging at verbose level and read what it resolves before changing anything.

**Why does it complain about permissions?**
Civil 3D writes to locations that often require admin rights. Either elevate the shell or adjust the config to target per-user paths. The error message names the exact path that was denied.

**Can I schedule it or run it unattended?**
Yes, provided Civil 3D is not running and the account running the task has access to every configured path. Unattended runs should always log to a file so you have something to inspect when nobody's watching.

**Does it touch my drawings or project data?**
No. It configures the workstation — application settings, support paths, and related preferences. It does not modify DWG files or project databases.

**Something's broken and the log is unhelpful. What now?**
Re-run with verbose logging enabled, capture the resolved config and the first failing line, and reproduce on a clean profile. Most failures trace back to a stale path in the config or a file held open by another process.

## Disclaimer

This automation script for Autodesk Civil 3D  Workstation is provided as-is, with no warranty of any kind, express or implied. It is intended to streamline repetitive workstation setup and configuration tasks, but it does not replace your own judgment, testing, or review before use in production environments.

You are responsible for how you run this script and for the state of any machine it touches. Always validate behavior in a disposable or staging workstation before applying it to a working Civil 3D environment. Back up project data, custom profiles, templates, and any workstation-specific settings beforehand — configuration changes made by automation are not always trivially reversible.

Autodesk Civil 3D  is commercial software governed by its own license terms. This project is not affiliated with, endorsed by, or sponsored by Autodesk, and it does not grant you any rights to the software itself. Ensure your use complies with your license agreement.

The script is sensitive to environment specifics: Civil 3D version and update level, Windows build, installed add-ins, regional settings, and existing user profiles can all affect outcomes. Behavior that works on one workstation may not transfer cleanly to another. Treat any defaults, sample configurations, and example snippets as starting points to adapt, not as guaranteed-safe settings.

No guarantee is made regarding fitness for a particular purpose, absence of bugs, or freedom from data loss. If something breaks, you own the fix and the recovery. Review the script before executing it, understand what each step does, and run it with appropriate privileges and in line with your organization's IT and security policies.