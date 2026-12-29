# GitHub Actions Automated Deploy Strategy

*Covers the automated build-and-deploy pipeline that runs on GitHub whenever code merges to `master`. Written for the CI/CD administrator — no programming background assumed, but familiarity with PowerShell and command prompt is expected.*

---

## 1. Overview

When a developer merges a Pull Request into `master`, GitHub automatically:

1. **Builds and tests** the application (the `build-on-merge` workflow).
2. **Deploys** the finished build to the target server (a separate deploy workflow, one per server).
3. **Tags the deployed commit** in Git — creating a permanent, timestamped record of exactly what was just put on that server and when.

**No administrator action is required for Batch0.** A merged PR is all it takes — the pipeline runs entirely on its own, start to finish. The deploy pipeline also protects against deploying stale or out-of-order builds, so if two merges happen in quick succession, only the **newest** one ends up on the server.

---

## 2. Vocabulary

| Term | Plain-language meaning |
|---|---|
| **Workflow** | An automated job that runs inside GitHub. Defined as a `.yml` file in `.github/workflows/`. |
| **Artifact** | The compiled, ready-to-deploy copy of the application, produced by the build workflow and stored temporarily in GitHub. |
| **Commit SHA** | A unique fingerprint (a 40-character hex string, often shortened to 7 characters) that identifies one specific version of the code. Every merge to `master` gets its own SHA. |
| **Tag** | A permanent, named bookmark attached to one specific commit SHA. Unlike a branch, a tag does not move — once created, it always points to the same commit. |
| **Moving tag** | A tag that is intentionally re-pointed to a new commit on each deploy. Used as a "what's deployed right now" pointer. Force-pushing is required to move it. |
| **Concurrency group** | A named lock on a job. If two deploys try to run at the same time, the second one waits until the first finishes. Prevents the servers from getting confused about which deploy is in progress. |
| **Step Summary** | A human-readable message written by the workflow, visible in the GitHub Actions run log under the **Summary** tab. |

---

## 3. How a Deploy Is Triggered

The deploy workflow does **not** run when you push code directly. It runs when the **`build-on-merge` workflow finishes successfully** on the `master` branch.

```
Developer merges PR into master
        │
        ▼
build-on-merge workflow runs (builds and tests the app)
        │
        ▼ (only on success)
deploy-batch0 workflow runs automatically
```

This two-step design means the deploy only starts if the build already passed. A build that fails does not trigger a deploy.

### What if two builds finish at the same time?

Each deploy workflow has a **concurrency group** named after the server (e.g., `deploy-batch0`). This acts as a lock:

- Only one deploy to a given server can run at a time.
- If a second deploy arrives while the first is still running, it **waits** — it does not cancel the first deploy. (`cancel-in-progress: false` in the workflow file.)
- Once the lock is free, the waiting deploy re-checks which build is actually the newest and deploys *that one*, even if a third build finished while it was waiting. This ensures the server always ends up with the newest passing build, regardless of how builds race.

---

## 4. The Two-Phase Deploy Design

Each deploy workflow has two jobs that run in sequence.

### Phase 1 — `check-latest` (the gate)

Before anything is deployed, this job asks: *"Is the build that just finished still the newest successful build of `master`?"*

- If yes → the deploy is allowed to proceed.
- If no (a newer build already finished) → this deploy is cancelled. The newer build's deploy run is already handling it.

This gate exists so that if three builds finish in quick succession, two old ones don't each queue a deploy and potentially put older code on the server after the newest one already deployed.

### Phase 2 — `deploy` (the actual work)

If the gate passes, the deploy job:

1. **Re-checks** which build to deploy (necessary because it may have waited in the concurrency queue while a newer build finished — it redeploys the newest one, not necessarily its own build).
2. **Downloads** the build artifact from GitHub.
3. **Copies the files** to the IIS server using MSDeploy.
4. **Runs a smoke check** — hits the site's URL and confirms it returns a healthy response.
5. **Tags the deployed commit** (see Section 5).

If the file copy fails partway through, an extra cleanup step removes `app_offline.htm` from the server so the site doesn't stay in a "503 offline" state indefinitely.

---

## 5. Tagging — What Gets Created on Every Deploy

After every successful deploy, the workflow creates **two tags** on the deployed commit and pushes them to GitHub.

### Tag 1 — The dated snapshot tag

**Format:** `deploy-<server>-yyyy-MM-dd-HHmmss`
**Example:** `deploy-batch0-2026-12-15-110103`  *(11:01 AM Eastern Time)*

- All timestamps are **Eastern Time (ET)**, covering both EST (UTC−5) and EDT (UTC−4) automatically. A deploy that happens at 11:01 AM Eastern will appear as `110103` in the tag name, not as the UTC equivalent.
- This is an **annotated tag**: it records who created it (`github-actions[bot]`) and the Eastern Time timestamp in its description — for example: `Deployed to batch0 2026-12-15 11:01:03 ET`.
- It never moves — it is a permanent record that says "this exact version of the code was deployed to Batch0 at 11:01 AM Eastern on December 15, 2026."
- These accumulate over time, one per deploy. They are your deploy history.

### Tag 2 — The moving "current" tag

**Format:** `<server>-current`
**Example:** `batch0-current`

- This tag **always points to whatever was most recently deployed** to that server.
- Every deploy moves it forward to the new commit (`git tag -f` and then `git push -f`).
- If `batch0-current` did not exist yet, the first deploy creates it.
- Use this tag to answer the question: *"What version is running on Batch0 right now?"*

### Viewing these tags on GitHub.com

1. Go to the repository → **`< > Code`** tab → click the branch/tag dropdown → switch to the **Tags** tab.
2. Or navigate directly to `github.com/<org>/<repo>/tags`.
3. Tags are listed newest first. Filter by `deploy-batch0-` to see Batch0's deploy history, or look for `batch0-current` to see what's running now.

### Finding the commit SHA for a tag

1. On the Tags page, click the tag name.
2. The page shows the commit SHA it points to, and the annotation message with the Eastern Time deploy timestamp.

---

## 6. What the Deploy Step Summary Shows

After each deploy, the **Actions run summary** (GitHub Actions → the specific run → **Summary** tab) shows a line like:

```
Deployed `a1b2c3d` as `deploy-batch0-2026-12-15-101300`
```

This tells you at a glance which commit (`a1b2c3d` is the first 7 characters of the SHA) was deployed and what tag was created for it.

---

## 7. Permissions the Workflow Needs

The workflow uses GitHub's built-in `GITHUB_TOKEN` to push tags. For this to work, the workflow must declare:

```
permissions:
  contents: write
```

This is already set in the workflow file. `contents: write` is the minimum permission needed to push tags. Without it, the tagging step would fail with a `403 Permission denied` error.

> **Note for administrators:** If the repository has a branch protection rule that restricts tag creation, you may need to add an exception for `github-actions[bot]`. Check **Settings → Rules → Rulesets** (or the legacy **Branches** protection page) if tag pushes start failing.

---

## 8. The Deploy History as a Record

The dated tags accumulate indefinitely and can be used as an audit trail:

- **Which commit was on Batch0 on December 10?**
  Look at all `deploy-batch0-2026-12-10-*` tags on the Tags page.

- **What was the last deploy before this one?**
  Sort by date — the tag just before the current one.

- **Did a specific commit ever get deployed?**
  Search the Tags page for a known SHA — it will appear in the annotation of the matching tag, or you can compare the commit that each tag points to.

### Viewing the file tree for a tagged commit

To see every file that was deployed at a specific tag:

1. Go to the repository → **Code** tab → branch/tag dropdown → **Tags** tab.
2. Click the tag name (e.g., `deploy-batch0-2026-12-15-110103`).
3. Click **Browse files** (or click the commit SHA link). This opens the full file tree exactly as it existed at that commit — every file and folder that was built and deployed.
4. From that view, click **History** to see all commits that led up to it.

### Comparing two deploys (what changed between them?)

To see every commit and file change between two deploy tags, use the Compare view:

1. Go to:
   ```
   github.com/<org>/<repo>/compare/deploy-batch0-2026-12-15-093012...deploy-batch0-2026-12-15-110103
   ```
   Replace the two tag names with the earlier and later deploy you want to compare.
2. GitHub shows every commit between the two tags and a full file diff of what changed.

### Seeing where all servers stand — comparing ring positions

Once all servers have a `-current` tag, the **Compare view** directly answers "where is Schools relative to ReleaseCandidate?" — showing every commit and file change between any two rings:

```
github.com/trackyourfunds/TYF/compare/schools-current...releasecandidate-current
```

GitHub lists every commit that ReleaseCandidate has that Schools does not, plus a full file diff. Swap the tag names to compare any two rings:

```
github.com/trackyourfunds/TYF/compare/releasecandidate-current...cheryl-current
github.com/trackyourfunds/TYF/compare/cheryl-current...batch0-current
```

These URLs can be bookmarked or shared directly — anyone with repository access can open them with no install required.

---

## 9. Future Servers — The Promotion-by-Tag Pattern

The plan is to extend this same tagging approach to the other servers in the ring model: **Cheryl**, **ReleaseCandidate**, and **Schools**. Each server will get its own deploy workflow following the same two-tag pattern:

| Server | Dated tag | Moving pointer |
|---|---|---|
| Batch0 | `deploy-batch0-yyyy-MM-dd-HHmmss` | `batch0-current` |
| Cheryl | `deploy-cheryl-yyyy-MM-dd-HHmmss` | `cheryl-current` |
| ReleaseCandidate | `deploy-releasecandidate-yyyy-MM-dd-HHmmss` | `releasecandidate-current` |
| Schools | `deploy-schools-yyyy-MM-dd-HHmmss` | `schools-current` |

### Promotion by tag (instead of by branch)

For the outer rings (Cheryl, RC, Schools), the deploy workflow will not simply build from `master`. Instead, it will **promote a specific tagged commit** from the ring before it:

| Server | Deploys from |
|---|---|
| Cheryl | `master` (same as Batch0) |
| ReleaseCandidate | The commit currently tagged `cheryl-current` |
| Schools | The commit currently tagged `releasecandidate-current` |

This means that when you trigger a deploy to Schools, it automatically picks up and deploys whatever version of the code is currently sitting in ReleaseCandidate — not whatever is newest on `master`. The `releasecandidate-current` tag is the handoff point between rings.

This replaces the manual branch-merging steps described in the VS2022 and ring-promotion sections of `DevOps-Ring-Release-Strategy.md`. The administrator triggers a deploy; the workflow takes care of identifying which commit to use.

> **Note:** Manual and GitHub Actions deploys can coexist during the transition. The tagging step is designed to be consistent whether a deploy was triggered automatically (on merge to master) or manually (from the Actions UI using "Run workflow").

---

## 10. Manually Promoting to Cheryl Using VS2022

Until Cheryl has its own automated deploy workflow, the administrator promotes to Cheryl by hand. The key difference from the current process is **starting from a specific Batch0 tag instead of pulling from master** — this ensures Cheryl gets exactly what Batch0 is running, not whatever happened to be on master at publish time.

### Step 1 — Check out the Batch0 tag in VS2022

1. In VS2022, open **View → Git Repository** to open the Git Repository window.
2. In the left panel, expand **Remotes → origin → Tags**.
3. Find the tag you want to promote — for example `deploy-batch0-2026-12-15-112749`. This is the exact commit currently running on Batch0.
4. Right-click the tag → **Checkout**. VS2022 will warn that you are in a "detached HEAD" state — this is expected and fine for a publish. You are not on a branch; you are sitting directly on that tagged commit.

### Step 2 — Build and publish to Cheryl

1. Build the solution: **Build → Build Solution** (or Ctrl+Shift+B). Confirm it succeeds with no errors.
2. Right-click the project → **Publish** → select the **Cheryl** publish profile → **Publish**.
3. Note the time you clicked Publish — you will use it for the tag name in the next step.

### Step 3 — Return to master

1. In the Git Repository window, right-click **master** under Branches → **Checkout**. This returns you to normal working state.

### Step 4 — Create the tags

Open **PowerShell** or a **Command Prompt** in the repository folder and run the following. Replace the timestamps with the actual values — the first is the Batch0 tag you deployed from, the second is the Eastern Time you clicked Publish.

```powershell
# Move cheryl-current to the commit you just published
git tag -f cheryl-current deploy-batch0-2026-12-15-112749

# Create the dated Cheryl deploy tag at the time you published
git tag -a "deploy-cheryl-2026-12-15-132215" deploy-batch0-2026-12-15-112749 -m "Deployed to cheryl 2026-12-15 13:22:15 ET"

# Push both tags to GitHub
git push -f origin cheryl-current
git push origin deploy-cheryl-2026-12-15-132215
```

> **Note:** `git tag -f` moves `cheryl-current` if it already exists, or creates it if this is the first Cheryl deploy. The `-f` on `git push` is required to move an existing tag on GitHub — a normal push is rejected if the tag already points elsewhere.

### What this produces on GitHub.com

After these commands, GitHub will show:

| Tag | Points to |
|---|---|
| `cheryl-current` | The commit from `deploy-batch0-2026-12-15-112749` |
| `deploy-cheryl-2026-12-15-132215` | The same commit, permanently stamped with the time you published |

The compare URL will then correctly show what Cheryl has that Schools does not:
```
github.com/trackyourfunds/TYF/compare/schools-current...cheryl-current
```

---

## 11. Verifying a Deploy on GitHub.com

After a merge to `master` triggers a deploy, check these three places in order.

### Step 1 — Confirm the workflow ran successfully

1. Go to the repository → **Actions** tab.
2. Find the most recent **`deploy-batch0`** run in the list. It should show a green checkmark.
3. Click into the run → click the **`deploy`** job in the left panel.
4. Scroll to the **"Tag deployed commit"** step and expand it. You should see lines confirming the tags were pushed to GitHub, for example:
   ```
   remote: Create tag deploy-batch0-2026-12-15-101300
   remote: Create tag batch0-current
   ```

### Step 2 — Read the Step Summary

1. Inside the same Actions run, click the **Summary** link at the top of the left panel.
2. Look for the deploy summary line near the bottom:
   ```
   Deployed `a1b2c3d` as `deploy-batch0-2026-12-15-101300`
   ```
   The 7-character code is the short SHA of the commit that was just deployed.

### Step 3 — Confirm the tags exist

1. Go to the repository → **Code** tab → click the branch/tag dropdown (top-left, usually showing `master`) → switch to the **Tags** tab.
   - Or navigate directly to: `github.com/<org>/<repo>/tags`
2. You should see both new tags near the top of the list:
   - `deploy-batch0-2026-12-15-101300` (the dated snapshot)
   - `batch0-current` (the moving pointer)
3. Click **`batch0-current`** → the page shows the commit it points to. Confirm that commit SHA matches the short SHA from the Step Summary above.

If all three checks pass, the deploy and tagging completed successfully end to end.

---

## 12. What to Do When a Deploy Fails

### The deploy step failed (MSDeploy error)

- The site may show a 503 error. The workflow includes a cleanup step that removes `app_offline.htm` automatically, so the previous build should come back online.
- Check the **Actions run log** for the specific MSDeploy exit code and error message.
- The "current" tag is **not moved** when the deploy fails — it still points to whatever was last successfully deployed.

### The smoke check failed

- MSDeploy reported success, but the site returned a non-200/300 status code.
- The workflow retries 6 times over 90 seconds before failing.
- Common causes: app pool cold start taking longer than usual (wait and retry manually), hosting bundle mismatch (the .NET runtime version on the server doesn't match the build), or `app_offline.htm` left over from a previous failed deploy.
- Check the site URL directly in a browser to see the actual error page.
- As with the deploy step: the tags are only created if the smoke check passes, so a smoke check failure leaves `batch0-current` pointing to the previous successful deploy.

### The tagging step failed

- The deploy itself succeeded (files are on the server), but the tags were not created or pushed.
- This is rare and typically means a permissions issue (see Section 7).
- The site is running the new code. Create the tags manually:

```
git tag -a "deploy-batch0-yyyy-MM-dd-HHmmss" <SHA> -m "Deployed to batch0 manually tagged"
git tag -f batch0-current <SHA>
git push origin deploy-batch0-yyyy-MM-dd-HHmmss
git push -f origin batch0-current
```

Replace `<SHA>` with the commit SHA from the GitHub Actions run log (shown at the top of the Summary tab as the triggering commit).

---

## 13. Repository Secrets Required

Each server's deploy workflow reads credentials from GitHub repository secrets. These are stored encrypted in GitHub and are never visible in plain text after being saved.

Go to **GitHub.com → Repository → Settings → Security → Secrets and variables → Actions** to add or update them.

### Secrets needed for all manual server deploys

| Secret name | What it contains |
|---|---|
| `TELERIK_LICENSE` | The full text of `telerik-license.txt` — the Telerik runtime license that prevents watermarks on rendered reports. One key covers all servers. |

### Secrets needed per server

| Server | Userid secret | Password secret |
|---|---|---|
| Cheryl | `CHERYL_SITE_USERID` | `CHERYL_SITE_PASSWORD` |
| Release Candidate | `RELEASECANDIDATE_SITE_USERID` | `RELEASECANDIDATE_SITE_PASSWORD` |
| Schools | `SCHOOLS_SITE_USERID` | `SCHOOLS_SITE_PASSWORD` |
| CobbK12 | `COBBK12_SITE_USERID` | `COBBK12_SITE_PASSWORD` |
| Albemarle | `ALBEMARLE_SITE_USERID` | `ALBEMARLE_SITE_PASSWORD` |

### How the Telerik license is deployed

During each server deploy, the workflow writes the content of `TELERIK_LICENSE` to `telerik-license.txt` in the application's root folder on the server. Telerik reads this file at runtime to unlock licensed features. The file is rewritten on every deploy, so it stays current if the license is ever renewed.

> **To add or renew the license:** copy the full text of `telerik-license.txt` from your workstation (see the *Telerik License and Installation* document) and paste it as the value of the `TELERIK_LICENSE` secret. No other changes are needed.

---

## 14. Files That Control This Workflow

| File | Purpose |
|---|---|
| `.github/workflows/deploy_Batch0.yml` | Main workflow: triggers, permissions, concurrency, all steps including the tagging step |
| `.github/scripts/batch0-is-newest.sh` | Helper script called by both the gate phase and the deploy phase to decide whether to deploy, and which build artifact to use |

These files live in the repository itself. Changes to them are version-controlled like any other file — a Pull Request is the right way to change them, so the change is reviewed before it takes effect on the pipeline.
