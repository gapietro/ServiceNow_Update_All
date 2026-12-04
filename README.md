
# ServiceNow Update All - Runbook

**Current version:** 1.0.7 | **Scope:** `x_snc_update_all` | **Application:** ServiceNow Update All

## What this app is

A ServiceNow instance has many applications and plugins installed from the ServiceNow Store (for example UI Builder, Access Analyzer or the Now Assist apps). New versions of them are published regularly. Normally an administrator opens **System Applications > All Available Applications > All**, filters for apps with an update, and upgrades them one at a time. On an instance with dozens of store apps this takes hours every month.

ServiceNow Update All is a small scoped application that does this for you. Once a week (or when you start it by hand) it:

1. asks the ServiceNow Store for the latest version information,
2. lists every installed store app that has an update available,
3. checks, before each upgrade, whether the new version's app dependencies can be satisfied on this instance, and picks a lower compatible version if the latest one cannot be installed,
4. upgrades the apps one by one, up to a configurable limit, and
5. writes a log line for every decision and a summary at the end.

It contains one Script Include (`UpdateAllPlugins`), one scheduled job (`UpdateAll Plugins Weekly Job`), four system properties and six cross-scope privileges. It has no tables, UI or roles of its own.

**Who should use it:** administrators of development, demo or sub-production instances who want store apps kept current with little effort. On production instances use it with care (see [Limitations and constraints](#limitations-and-constraints)): it upgrades everything that has an update unless you skip it.

## Before you start

* You need the **admin** role on the instance.
* The instance must be able to reach the ServiceNow Store (the same connection that **All Available Applications** uses). Without it the store refresh fails and nothing new is found.
* The apps you want upgraded must already be installed. This app never installs new apps; it only upgrades installed ones.
* Upgrades change the instance. Try the app with **dry run** turned on first (see [Dry run](#dry-run)).

## Installation

Install the app from the update set file in this repository: **`ServiceNow_Update_All_1_0_7_UpdateSet.xml`**. This is the only supported installation method. Studio and source control are for maintainers who change the app (see [For maintainers](#for-maintainers)), not for installing it.

The update set holds exactly the app's 13 records: the application record, the Script Include, the scheduled job, the four properties and the six cross-scope privileges.

1. Download `ServiceNow_Update_All_1_0_7_UpdateSet.xml` from this repository.
2. On the instance, set the application scope to **Global**.
3. Go to **System Update Sets > Retrieved Update Sets** and choose **Import Update Set from XML**. Upload the file.
4. Open the retrieved update set **ServiceNow Update All** and click **Preview Update Set**. The preview should report no problems and list 13 customer updates, all `INSERT_OR_UPDATE`. If it reports problems, stop and resolve them before committing.
5. Click **Commit Update Set**. The application is installed with the scope `x_snc_update_all`, version 1.0.7.
6. **Right away**, do the steps under [After installing](#after-installing). The job is shipped **active** with `dry_run=false`, so its next scheduled run upgrades every app that has an update.

Tested as a fresh install on an Australia Patch 8 instance (2026-12-03). Installing 1.0.7 over an existing 1.0.5 or 1.0.6 installation has not been tested yet (see [Known issues and open items](#known-issues-and-open-items)).

### After installing

1. Check that all six privileges under [Required permissions](#required-permissions) are **Allowed**.
2. Set `x_snc_update_all.plugin.update.dry_run` to `true`. Set `batch.size` to `500` (or leave it) so the dry run covers every app: dry-run attempts count toward the batch, so a dry run with batch size 25 only shows the first 25 apps.
3. Run the job once with **Execute Now** (see [Manual execution](#manual-execution)). Read the log to see what would be upgraded.
4. Add anything you do not want upgraded to the skip list.
5. Set the batch size for the real runs (small for the first real run, for example `1` or `25`, then raise it), and set `dry_run` back to `false`.
6. Check the job's schedule and active flag (see [Scheduled execution](#scheduled-execution)).

## Required permissions

The application runs in its own scope and needs these cross-scope privileges. They are shipped with the app:

| Target | Type | Operation | Used for |
|---|---|---|---|
| `AppUpgrader` | Script Include | Execute | Starting each upgrade |
| `UpdateChecker` | Script Include | Execute | Refreshing store data |
| `sys_store_app` | Table | Read | Finding installed apps with updates; installed versions of dependencies |
| `sys_app_version` | Table | Read | Version and dependency data for the pre-check (new in 1.0.7) |
| `sys_progress_worker` | Table | Read | Used by the upgrade process |
| `Glide API: properties` | Scriptable | Execute | Reading the app's properties |

If one is missing or not **Allowed**, the run logs an access error (see [Troubleshooting](#troubleshooting)).

The scheduled job runs as the **System Administrator** (`admin`) user.

## Configuration

All settings are system properties in the `x_snc_update_all` scope (System Properties > All Properties, filter on `x_snc_update_all`). Changes take effect on the next run.

| Property | Type | Shipped value | Purpose |
|---|---|---|---|
| `x_snc_update_all.plugin.update.batch.size` | integer | `500` | Maximum upgrade attempts per run |
| `x_snc_update_all.plugin.update.skip.list` | string | empty | Apps never to upgrade |
| `x_snc_update_all.plugin.update.dry_run` | true \| false | `false` | Log what would be upgraded without upgrading |
| `x_snc_update_all.plugin.update.fallback.enabled` | true \| false | `true` | Allow a lower compatible version when the latest one has unmet dependencies |

### x_snc_update_all.plugin.update.batch.size

* **Purpose**: Controls how many upgrade attempts are made in a single run
* **Type**: Integer
* **Default**: 500 (as shipped). If the property is missing or not a valid number, the script uses 10.
* **What counts**: every attempt counts, whether it is submitted, fails or is a dry-run attempt. Apps that are skipped (skip list, bad version data, no compatible version) do not count.
* **Order**: apps are processed in alphabetical order of name, so a small batch always starts at the top of the alphabet.
* **Recommendation**: use `1` for a first real test, then raise it. Apps beyond the limit are reported as "Remaining" and picked up on the next run.

### x_snc_update_all.plugin.update.skip.list

* **Purpose**: Defines which apps are excluded from the update process
* **Type**: String (comma-separated list)
* **Default**: Empty (nothing skipped)
* **Example**: `com.glide.service-mapping,com.glide.discovery,sys_id_of_plugin_to_skip`
* **Note**: Use either the app's `source` value or the `sys_id` of its `sys_store_app` record. App names are not matched.

### x_snc_update_all.plugin.update.dry_run

* **Purpose**: Test mode. The run does everything (store refresh, listing, pre-check, version choice, batch limit) except the upgrade itself.
* **Type**: true | false
* **Default**: `false`. Only the exact value `true` (case and spaces ignored) turns it on.
* See [Dry run](#dry-run).

### x_snc_update_all.plugin.update.fallback.enabled

* **Purpose**: When the latest version of an app needs dependencies this instance cannot satisfy, allow the run to choose the highest lower version that can be installed.
* **Type**: true | false
* **Default**: `true`. Only the exact value `false` turns it off.
* **When off**: such an app is skipped with the reason `...; fallback disabled` and is not upgraded at all.

## How a run works

1. **Start.** The run reads `dry_run` and `fallback.enabled` and logs if dry run is on or fallback is off.
2. **Store refresh.** It calls `UpdateChecker.checkAvailableUpdates()` to fetch the latest version information. This takes about 2 to 3 minutes. If it fails, the error is logged and the run continues with the data already on the instance.
3. **Find updates.** It lists `sys_store_app` records with `update_available=true` and `hide_on_ui=false`, ordered by name.
4. **For each app:**
   1. **Skip list.** If its `source` or `sys_id` is in the skip list, it is skipped.
   2. **Version data check.** If `latest_version` is empty or equals the installed version, it is skipped with a warning.
   3. **Dependency pre-check** (new in 1.0.7, see below). The result is one of: upgrade to the latest version, upgrade to a lower fallback version, or skip.
   4. **Batch limit.** If the batch is full, the app is counted as "Remaining" and left for the next run.
   5. **Upgrade.** In dry run, it logs `DRY RUN would upgrade ...`. Otherwise it calls `AppUpgrader.upgrade()` with the chosen version and waits for it to return (about 30 seconds to 3 minutes per app).
5. **Summary.** It logs one summary line, an error line if anything failed, and returns a result object (see [Result object](#result-object)).

### Dependency pre-check and fallback (1.0.7)

Before 1.0.7, every app was upgraded straight to its latest version. When that version needed newer versions of other apps that the instance could not get, the platform rejected the upgrade and the app was reported as failed every week. For example, UI Builder 30.x needs about 60 other apps at 30.x that are not offered on an Australia-release instance, so the upgrade from 29.6.11 was rejected on every run.

The pre-check reads the store's version records (`sys_app_version`) before upgrading. It uses table reads only and never changes anything:

1. It reads the record for the latest version and its `dependencies` list (entries like `sn_uibtk_builder:30.1.17`). Platform plugin entries (`<id>:sys`) are ignored, because `upgrade()` checks those itself.
2. A dependency is **met** if that app is installed (active) at the required version or higher, **or** the store offers that app at the required version or higher.
3. **All met:** the app is upgraded to the latest version, as before.
4. **Some unmet, fallback on:** the run looks at the other versions of the app that are above the installed version and below the latest, highest first, and takes the first one whose dependencies are all met. It logs a `FALLBACK` warning naming the unmet dependencies (first five) and the version chosen. Example: UI Builder 29.6.11 → 29.6.13 instead of 30.1.22.
5. **Some unmet, no compatible lower version (or fallback off):** the app is **skipped** with the reason. It is not counted as a failure and does not use up the batch.
6. **Pre-check cannot decide** (no version record, dependency list cannot be parsed, a version that is not plain dotted numbers, or an error while checking): it logs `PRE-CHECK INCONCLUSIVE` and upgrades to the latest version, the same as 1.0.6.

### Dry run

Use dry run to see what a run would do without changing anything:

1. Set `x_snc_update_all.plugin.update.dry_run` to `true`.
2. Run the job (Execute Now) or wait for the schedule.
3. Read the log: `DRY RUN would upgrade <app> [<installed> → <target>]` for each app, plus any `FALLBACK`, `SKIPPED` or `PRE-CHECK INCONCLUSIVE` lines. The summary shows `Dry run: true` and `Would submit: <n>`.
4. Set it back to `false` when you are ready to upgrade.

A dry run still refreshes the store data (which is a normal, harmless platform action) and takes about as long as the refresh. It never calls `upgrade()`.

## Operation

### Scheduled execution

* **Job name**: UpdateAll Plugins Weekly Job (table `sysauto_script`)
* **Schedule**: weekly, Sunday 00:00 in the job's time zone, America/New_York. That is 05:00 UTC in winter and 04:00 UTC in summer (daylight saving time).
* **Runs as**: System Administrator
* **Shipped as**: active

To change the schedule or deactivate the job, open it under System Definition > Scheduled Jobs.

> **Known issue:** on the development instance the job also runs on **Tuesday** at the same time, so it runs twice a week. The cause is not yet known (the time zone setting is suspected). Check the job's next run time (`sys_trigger.next_action`) after installing.

### Manual execution

#### Option 1: Execute the scheduled job (recommended)

1. Navigate to System Definition > Scheduled Jobs
2. Search for "UpdateAll Plugins Weekly Job"
3. Open the job record
4. Click **Execute Now** at the top of the form

The job runs in the background. Watch the progress in the system log (see [Logging](#logging)).

#### Option 2: Run via background script

1. Navigate to System Definition > Scripts - Background
2. Select the **ServiceNow Update All** scope if you can (running it from Global can create a Restricted Caller Access record, Global → this app, which then shows up as a change in the app)
3. Enter the following code:
   ```javascript
   var result = x_snc_update_all.UpdateAllPlugins();
   gs.print(JSON.stringify(result, null, 2));
   ```
4. Click "Run script"

A background script waits for the whole run, which can take a long time (see [Timing](#timing)), and may hit the transaction time limit. Prefer Option 1.

### Timing

A run is slow, because each upgrade call waits until the platform has finished with that app.

| Step | Typical duration (observed) |
|---|---|
| Store data refresh | about 20 seconds to 3 minutes (faster when the store data was refreshed shortly before) |
| One app upgrade | about 30 seconds to 3 minutes; most take about 2 minutes |
| App already upgraded as a dependency of an earlier app in the same run | under 1 second |
| Dry run (no upgrades) | about 0.5 to 3 minutes in total |
| Real run, 3 apps | about 8 minutes |
| Real run, 25 apps | about 55 minutes |
| Real run, 141 apps | about 4 hours 20 minutes |

Apps that another app's upgrade already brought up to date still count as submitted and toward the batch. A large backlog therefore often finishes faster than the number of apps suggests.

## Result object

`UpdateAllPlugins()` returns an object, and the scheduled job writes it to the log as JSON:

| Field | Meaning |
|---|---|
| `success` | `true` if there was no run-level error and no app failed |
| `updated` | Apps whose upgrade was **submitted** and accepted by `upgrade()` (see limitations: accepted is not the same as confirmed complete) |
| `skipped` | Apps skipped, each with its reason (skip list, bad version data, no compatible version, fallback disabled) |
| `failed` | Apps whose upgrade was rejected or threw an error, with the reason |
| `remaining` | Eligible apps not attempted because the batch limit was reached (skipped apps are not included) |
| `duration` | Run time in seconds |
| `error` | Run-level error message, empty if none (for example the app list query or upgrader creation failed) |
| `dryRun` | `true` if the run was a dry run (1.0.7) |
| `wouldUpdate` | Dry run only: `<app> [<installed> → <target>]` for each upgrade that would have been submitted (1.0.7) |
| `fallback` | Apps upgraded (or, in a dry run, that would be upgraded) to a lower version: `{name, latest, chosen}` (1.0.7) |
| `inconclusive` | Apps where the pre-check could not decide and the latest version was used, with the reason (1.0.7) |

## Logging

To read the logs:

1. Navigate to System Logs > System Log > All
2. Filter for **Source** = `x_snc_update_all`
3. Sort by **Created**. Several lines often share the same second, so read lines with the same time together.

Levels as stored on the instance (`syslog.level`):

| Level | Name | Used for |
|---|---|---|
| 0 | Information | Normal progress: STARTED, refresh, QUEUED, SUBMITTED, DRY RUN, summary |
| 1 | Warning | FALLBACK, PRE-CHECK INCONCLUSIVE, SKIPPED for bad data or no compatible version |
| 2 | Error | FAILED, failure roll-up, run aborted, store refresh failed, job completed with errors |

Log lines you will see:

| Line starts with | Meaning |
|---|---|
| `Plugin update process ... ▸ STARTED at ...` | Run started |
| `Plugin update ... ▸ DRY RUN enabled - upgrade() will not be called` | Dry run is on |
| `Plugin update ... ▸ Fallback disabled - ...` | Fallback is off |
| `Plugin update process ... ▸ Refreshing store data...` / `Store data refresh completed` | Store refresh |
| `Plugin update process ... ▸ Found <n> updatable plugins` | Apps with an update, before skips |
| `Plugin update ... ▸ SKIPPED <app> (<reason>)` | App skipped |
| `Plugin update ... ▸ FALLBACK <app>: <latest> has <n> unmet dependencies (first 5: ...); using <version>` | Lower version chosen |
| `Plugin update ... ▸ PRE-CHECK INCONCLUSIVE <app>: <reason>; proceeding with <latest>` | Pre-check could not decide |
| `Plugin update ... ▸ DRY RUN would upgrade <app> [<from> → <to>]` | Dry run result |
| `Plugin update ... ▸ QUEUED <app> [<from> → <to>]` | Upgrade call starting |
| `Plugin update ... ▸ SUBMITTED <app> (took <s>s, upgrade() returned true)` | Upgrade accepted |
| `Plugin update ... ▸ FAILED <app> – <reason>` | Upgrade rejected or errored |
| `Plugin update process ... ▸ Processed batch of <n>. Remaining: <m>` | Batch limit reached |
| `Plugin update summary ... ▸ Submitted: ..., Skipped: ..., Failed: ..., Remaining: ..., Dry run: ..., Would submit: ..., Fallbacks: ..., Duration: ...` | Run summary |
| `... Scheduled job: UpdateAll Plugins Weekly Job - Execution summary: {...}` | Result object (success) |
| `... Scheduled job: UpdateAll Plugins Weekly Job - Completed with errors: {...}` | Result object (with failures, level 2) |

Example of a real run with one fallback (3 apps, about 8 minutes; lines shown in run order):

```
Plugin update process (x_snc_update_all) ▸ STARTED at Wed Dec 02 2026 15:14:50 GMT-0800 (PST)
Plugin update process (x_snc_update_all) ▸ Refreshing store data...
Plugin update process (x_snc_update_all) ▸ Store data refresh completed
Plugin update process (x_snc_update_all) ▸ Found 3 updatable plugins
Plugin update (x_snc_update_all) ▸ QUEUED Access Analyzer [6.2.1 → 6.2.6]
Plugin update (x_snc_update_all) ▸ SUBMITTED Access Analyzer (took 30.197s, upgrade() returned true)
Plugin update (x_snc_update_all) ▸ QUEUED ServiceNow Otto AI Agents [9.1.7 → 9.1.9]
Plugin update (x_snc_update_all) ▸ SUBMITTED ServiceNow Otto AI Agents (took 176.905s, upgrade() returned true)
Plugin update (x_snc_update_all) ▸ FALLBACK UI Builder: 30.1.22 has 62 unmet dependencies (first 5: sn_uibtk_caching>=30.1.17 [installed 29.6.7], ...); using 29.6.13
Plugin update (x_snc_update_all) ▸ QUEUED UI Builder [29.6.11 → 29.6.13]
Plugin update (x_snc_update_all) ▸ SUBMITTED UI Builder (took 159.039s, upgrade() returned true)
Plugin update summary (x_snc_update_all) ▸ Submitted: 3, Skipped: 0, Failed: 0, Remaining: 0, Dry run: false, Would submit: 0, Fallbacks: 1, Duration: 485.448s
```

Example of a dry run summary:

```
Plugin update (x_snc_update_all) ▸ DRY RUN would upgrade UI Builder [29.6.11 → 29.6.13]
Plugin update summary (x_snc_update_all) ▸ Submitted: 0, Skipped: 0, Failed: 0, Remaining: 0, Dry run: true, Would submit: 3, Fallbacks: 1, Duration: 158.39s
```

Other apps and platform jobs write to the system log at the same time. Lines from other sources during a run (for example store or AI apps) are usually not from this app; filter on the source above.

During a real run, expect one Error (level 2) line per upgrade with source `*** Script`: `putResponseInCache: {"message":"String object would exceed maximum permitted size of 33554432",...}`. It comes from the platform's store client while `upgrade()` runs, not from this app, and the upgrades still succeed. See [Known issues and open items](#known-issues-and-open-items).

## Troubleshooting

1. **Error: Failed to refresh store data**
   * Cause: Connection issues with the ServiceNow Store
   * Solution: Check network connectivity to the ServiceNow Store, verify proxy settings if applicable. The run continues with the data already on the instance.

2. **No plugins found for update** (`Found 0 updatable plugins`)
   * Cause: All apps are up to date, or the store data was not refreshed
   * Solution: Check **All Available Applications** for updates; if it shows some, check the store refresh lines in the log

3. **`FAILED <app> – upgrade() returned false`**
   * Cause: The platform rejected the upgrade. The most common reason is unmet dependencies that the pre-check did not catch (for example platform plugin requirements or release compatibility, which it does not check), or a pre-check that was inconclusive.
   * Solution: Try upgrading the app manually from **All Available Applications** to see the platform's message. Add the app to the skip list if it cannot be upgraded on this release.

4. **`SKIPPED <app> (unmet dependencies for <version>: ...; no compatible version)`**
   * Cause: Neither the latest version nor any version between the installed and the latest one can be installed on this instance
   * Solution: Nothing to do; it is retried every run and upgraded once a compatible version is offered (often after a family upgrade of the instance). Add it to the skip list to silence the warning.

5. **`PRE-CHECK INCONCLUSIVE <app>: ...`**
   * Cause: The store data for that app is incomplete or has a non-numeric version. The most common case is `no sys_app_version row for <version>`, logged when the app was already upgraded as a dependency of an earlier app in the same run. The `SUBMITTED` line that follows then shows a time under one second.
   * Solution: Usually harmless; the run behaves like 1.0.6 for that app. If the upgrade then fails, see item 3.

6. **Access or privilege errors in the log** (for example mentioning `AppUpgrader`, `UpdateChecker`, `sys_store_app`, `sys_app_version` or `sys_progress_worker`)
   * Cause: A required cross-scope privilege is missing or not allowed
   * Solution: Check the list under [Required permissions](#required-permissions) against the app's cross-scope privileges and set any missing one to Allowed

7. **The job runs twice a week**
   * See the known issue under [Scheduled execution](#scheduled-execution).

8. **Apps still show an update after a full run**
   * Cause: they are hidden from the UI (`hide_on_ui=true`). These are mostly internal packages that were installed as dependencies of other apps. This app never upgrades them (see [Limitations and constraints](#limitations-and-constraints)).
   * Solution: Nothing to do in most cases; the platform upgrades them together with the app that needs them. Upgrade one manually only if you know which app requires the newer version.

### Restarting failed updates

Failed apps are retried automatically on the next run. To retry sooner, run the job again with **Execute Now**. To retry only some apps, lower the batch size or add the others to the skip list temporarily, and restore the settings afterwards.

## Limitations and constraints

* **`upgrade()` is not a public API.** `sn_appclient.AppUpgrader.upgrade()` is undocumented. Observed behaviour: it returns `true` when the upgrade is accepted, `false` when it is rejected, and it waits until the platform has finished with the app. This could change in a future release.
* **"Submitted" is not "verified".** An app in `updated` was accepted by `upgrade()`. The run does not re-read the installed version afterwards. Check **All Available Applications** (or `sys_store_app.version`) if you need confirmation.
* **The pre-check checks app dependencies only.** It ignores platform plugin dependencies (`:sys` entries) and the release `compatibilities` field. `upgrade()` can still reject an app for those reasons.
* **"Offered" counts as met.** A dependency that is not installed but is offered by the store at the right version is treated as met, on the assumption that the platform installs it with the upgrade. This was not tested for every case.
* **Fallback never downgrades** and only considers versions above the installed one. Fallback candidates with an empty dependency list are ignored, because their store data cannot be verified (about 12% of version records on the development instance had an empty list). A latest version with an empty list is upgraded as usual.
* **Versions are compared as dotted numbers** (for example `29.6.13`). Anything else makes the pre-check inconclusive for that app.
* **Everything with an update is upgraded**, including major versions, unless it is in the skip list. Test on a sub-production instance first, and use dry run.
* **Apps hidden from the UI** (`hide_on_ui=true`) are never upgraded by this app. This matches what **All Available Applications** shows. Hidden apps are mostly internal packages installed as dependencies; the platform upgrades them with the app that needs them. Some hidden apps may still show an update after a full run (7 on the test instance, for example Triggers 29.0.2 → 30.0.5 under Workflow Studio). Upgrading them on their own could move them out of step with the apps that use them.
* **Runs are sequential and long.** One app at a time; a large backlog can take an hour or more. Use the batch size to split it.
* **Skip list matching** is by `source` or `sys_id` only, not by name.
* **The scheduled job runs as `admin`.** Upgrades and their records are attributed to that user.
* **Platform side effect:** background jobs that run as `admin` save new application files into admin's *current application*. If admin's current application is left set to ServiceNow Update All (Studio does this), unrelated platform records can end up in this app. Switch admin back to **Global** after working on the app.

## Best practices

1. **Start with a dry run**, then a real run with batch size `1`, then raise it
2. **Schedule during off-hours**: Run updates during periods of low system usage
3. **Skip critical applications**: Add mission-critical applications to the skip list
4. **Test updates**: Test in a sub-production environment first
5. **Monitor logs**: Check the summary line after each run; look for Warning (1) and Error (2) lines
6. **Restore settings after testing**: If you change the batch size, skip list or dry run to test, set them back afterwards

## For maintainers

* The instance is the source of truth. Change the app on an instance and commit from Studio (**Source Control > Commit Changes**); do not hand-edit the files in `9b9d89f12bad22144271f21a6e91bfe4/` (they are generated and covered by `checksum.txt`). The README inside that folder is generated by Studio; this root README is the one to edit.
* The scheduled job is not tracked in customer updates. To commit a change to it, tick **Include changes not tracked via the Customer Update [sys_update_xml] table** in the commit dialog. Saving the job in Studio can set `run_month` and `run_weekinmonth` to `1`; check the job XML after a commit.
* In the commit dialog, tick only this app's own changes. Platform records that landed in the app (see the side effect above) should not be committed.

### Working on the app from source control

The app folder `9b9d89f12bad22144271f21a6e91bfe4/` is the Studio source-control copy of the app. Use it to change the app, not to install it.

1. Create a **Basic Auth Credentials** record under Connections & Credentials > Credentials. Use your GitHub user name and a personal access token with the `repo` scope as the password. (A connection alias or HTTP connection is not used here; the Link dialog lists credential records only.)
2. In Studio, choose **Import From Source Control** and enter the repository URL, the credential and the branch. If the app is already installed, open it in Studio and choose **Source Control > Link to Source Control** instead.
3. When linking an existing app, note that the link **deletes the app's local update sets and customer update records**, and that it **commits the instance's current state to the chosen branch**. Link to a working branch, not `main`, and answer **No** to retaining update set history as commits.

### Releasing a new version

Every release replaces the update set file in the repository root.

1. **Check the app's contents.** The app scope must hold only the app's own 12 files: 1 Script Include, 1 scheduled job, 4 properties and 6 cross-scope privileges. Studio's commit dialog must show nothing pending. Move anything else out of the app before publishing; it would otherwise be shipped in the update set.
2. **Check admin's current application.** It must be **Global**, not ServiceNow Update All, before and after publishing (see the side effect under [Limitations and constraints](#limitations-and-constraints)).
3. **Publish.** In Studio, choose **Publish to Update Set** with the new version number. Then switch the application picker back to **Global**.
4. **Check the published update set.** It must hold 13 records: the 12 files plus the application record.
5. **Export.** Open the update set and choose **Export to XML**. Save it as `ServiceNow_Update_All_<major>_<minor>_<patch>_UpdateSet.xml` in the repository root and delete the previous version's file.
6. **Test the install** on a second instance: import, preview (no problems), commit, check the privileges, then do a dry run.
7. Update this README (current version, installation file name, version history) and open one pull request with the new XML and the README change.

## Known issues and open items

Open items that are not fixed yet. Remove an item when it is resolved.

| # | Item | Status |
|---|---|---|
| 1 | **The job runs on Sunday and Tuesday.** On the development instance the weekly job also runs on Tuesday at the same time (see [Scheduled execution](#scheduled-execution)). | Cause unknown. Check `sys_trigger.next_action` after installing. |
| 2 | **Installing 1.0.7 over an existing 1.0.5 or 1.0.6 installation** has not been tested. Only a fresh install was tested. | Open. Preview carefully when upgrading an existing installation. |
| 3 | **Platform error per upgrade:** `putResponseInCache: ... exceed maximum permitted size of 33554432` (level 2, source `*** Script`) appears once for every `upgrade()` call. It comes from the platform's store client, not from this app. It may also be why most upgrades take about 2 minutes. | Upgrades still succeed. Cause not investigated. |
| 4 | **"Remaining" can be too high.** The job counts the remaining apps when it starts. Apps upgraded as dependencies during the run are still counted (for example the log said 156 remaining when only 141 still had an update). | Cosmetic. The next run finds the true number. |
| 5 | **Apps already upgraded as dependencies are still "submitted".** When an earlier upgrade has already brought an app to its target version, the run still calls `upgrade()` for it (it returns `true` in under a second) and counts it toward the batch. | Harmless. Possible improvement: re-read the installed version before each upgrade. |
| 6 | **Submitted is not verified.** The run does not re-read the installed version after `upgrade()` (see [Limitations and constraints](#limitations-and-constraints)). | Possible improvement. |
| 7 | **Hidden apps are not upgraded** (`hide_on_ui=true`), so some may still show an update after a full run. | By design (see [Limitations and constraints](#limitations-and-constraints)). |
| 8 | **Records can land in the app when admin's current application is left on ServiceNow Update All** (see [Limitations and constraints](#limitations-and-constraints)). This put more than 140 unrelated platform records into the app on the development instance before 1.0.7 was published. | Worked around: switch admin to Global; check the app's contents before every release (see [Releasing a new version](#releasing-a-new-version)). |

## Version history

| Version | Notes |
|---|---|
| 1.0.7 | First update set for 1.0.7 published 2026-12-03 (`ServiceNow_Update_All_1_0_7_UpdateSet.xml`, 13 records); the 1.0.5 and 1.0.6 update set files were removed from the repository. Dependency pre-check before each upgrade (reads `sys_app_version`; new read privilege); fallback to the highest compatible lower version (`fallback.enabled`, default true), otherwise skip with the reason; dry-run mode (`dry_run`, default false); result adds `dryRun`, `wouldUpdate`, `fallback`, `inconclusive`; summary adds Dry run, Would submit, Fallbacks; dry-run attempts count toward the batch |
| 1.0.6 | Renamed `id` to `sysId` in `UpdateAllPlugins` and the source-control copy synced with the update set; added the `sys_progress_worker` privilege to source control. Later on the same version: error handling (result adds `success`, `failed`, `remaining`, `error`; rejected upgrades reported as failed; log wording SUBMITTED instead of COMPLETE; errors logged at level 2) |
| 1.0.5 | Previous release |
| 1.0.4 | Refresh the store data before checking for updates |

## Support

For issues with this application, please contact your ServiceNow administrator or the application developer.
