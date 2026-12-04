# Human Maintainer Collaboration Guide (`COLLABORATION.md`)

This guide explains how you (`poobox`) collaborate with your autonomous coding agent (`poobox-agy-bot`) running in an isolated VM—keeping full control over what enters your upstream repositories while getting clear attribution on every line of code the agent writes.

## Workflow Overview

```text
  [Agent VM]  ──push branches──▶  poobox-agy-bot/<repo>  (bot fork)
                                          │
                                  you review & test
                                          │
                                          ▼
[Your Laptop] ◀──pull / merge──▶   poobox/<repo>         (upstream, you own)
```

- **`poobox-agy-bot`** can push feature branches to its own fork (`poobox-agy-bot/<repo>`) and has **zero write or merge access** to `poobox/<repo>`.
- **You (`poobox`)** review diffs, test locally when desired, and explicitly merge approved branches into `poobox/<repo>` `main`. Every merged commit retains `poobox-agy-bot` as the Git author.

---

## 1. Onboarding a New Project

1. **Create or pick your upstream repo:** `https://github.com/poobox/<repo>`.
2. **Add `AGENTS.md`:** Copy [`AGENTS.md`](./AGENTS.md) into the root of your repository (or place it once under `~/.gemini/config/` on the VM so it applies globally to all repos).
3. **Fork into the bot account:** While signed into GitHub as `poobox-agy-bot`, open `https://github.com/poobox/<repo>` and click **Fork** to create `poobox-agy-bot/<repo>`.
4. **Verify the bot's PAT covers the fork:**
   - **Fine-Grained PAT (recommended for tightest isolation):** Under `poobox-agy-bot` → **Settings → Developer settings → Personal access tokens → Fine-grained tokens**, ensure **Repository access** is set to **All repositories** (or add the new fork under **Only select repositories**) with **Contents: Read and write**.
     - *Note:* Fine-Grained PATs intentionally cannot open cross-account PRs on `poobox/<repo>`—you review on the fork and merge upstream yourself (Steps 2–3 below).
   - **Classic PAT (`public_repo` scope, optional):** Only needed if you want `poobox-agy-bot` to run `gh repo fork` and open PRs directly on public `poobox/<repo>` repos automatically. Still grants zero push/merge access to `poobox/<repo>`.
5. **Kick off the agent:** In `agy`, give the agent the repo URL (`https://github.com/poobox/<repo>`) and describe the feature(s) you want built.

---

## 2. Reviewing the Agent's Work

### Option A: Quick Diff Review in the GitHub Web UI
When the agent finishes, it provides direct isolated compare URLs on `poobox-agy-bot/<repo>`:
- Single feature branch: `https://github.com/poobox-agy-bot/<repo>/compare/main...feat/<name>`
- Stacked branches: `https://github.com/poobox-agy-bot/<repo>/compare/feat/<prev>...feat/<next>`

Each compare URL shows strictly that feature's changes in GitHub's side-by-side diff viewer.

### Option B: Local Review, Testing & Editing
On your computer, add the bot's fork once as a read-only remote named `agent`:

```bash
git clone https://github.com/poobox/<repo>.git
cd <repo>
git remote add agent https://github.com/poobox-agy-bot/<repo>.git
```

Whenever the agent pushes new work:

```bash
git fetch agent

# List incoming commits
git log --oneline main..agent/feat/<name>

# Inspect the diff of one branch (or between two stacked branches)
git diff main..agent/feat/<name>
git diff agent/feat/<prev>..agent/feat/<next>

# Create a local working branch from the agent's branch to run tests or edit
git checkout -b review/<name> agent/feat/<name>
```

---

## 3. Merging Approved Code into Upstream (`poobox/<repo>`)

### Option A: Merge via GitHub Pull Request UI *(if you want to merge the branch as-is after review)*
Because you own `poobox/<repo>`, you can open and merge cross-fork PRs directly in your browser without touching a terminal:
1. Open `https://github.com/poobox/<repo>/compare` while signed in as `poobox`.
2. Click **compare across forks**, set **head repository** to `poobox-agy-bot/<repo>`, and pick the branch.
3. Click **Create pull request** → **Merge pull request**.
   - *Tip for stacked branches:* Merge in order using **Create a merge commit** (not *Squash and merge*) so each subsequent branch's diff automatically narrows to just its own commit without conflicts.

### Option B: Pull Locally, Edit, and Merge *(if you want to modify or trim the branch before merging)*
Use this flow when you want to test locally, adjust code, or drop files (such as agent-added tests you prefer not to keep) before landing the branch on `main`:

1. **Fetch and check out an editable local branch** tracking the agent's branch:
   ```bash
   git fetch agent
   git checkout -b review/<name> agent/feat/<name>
   ```
2. **Test, edit, or trim files** on `review/<name>`:
   ```bash
   # Edit code in your editor, run tests, or remove unwanted files (e.g. git rm -r tests/)
   git status
   git add -A
   git commit -m "Adjust <name> before merging"
   ```
   - *Attribution tip:* Adding your changes as a follow-up commit keeps `poobox-agy-bot` as the author of its original commits and records your modifications under your own Git identity.
   - *Optional cleanup:* If you want to drop, reorder, or reword commits before merging, run `git rebase -i main`.
3. **Merge into `main`, push to `poobox/<repo>`, and clean up the local branch:**
   ```bash
   git checkout main
   git pull origin main
   git merge --no-ff review/<name>
   git push origin main
   git branch -d review/<name>
   ```
4. **Other local shortcuts** (when no edits are needed):
   - Fast-forward straight up to the top of a reviewed stack: `git merge agent/feat/<top-branch> && git push origin main`
   - Pull a single commit out of order: `git cherry-pick <commit-sha> && git push origin main`

---

## 4. Requesting Revisions & Syncing After Merges

- **To request edits on an unmerged branch:** Tell the agent the branch name and what to change (e.g., *"On `feat/state-validation`, also allow toggling the anchored corner off via a checkbox"*). The agent will push a new commit to that branch on `fork`; run `git fetch agent` to inspect the update.
- **After you merge into `poobox/<repo>` `main`:** Let the agent know (e.g., *"Merged `feat/a` and `feat/b` into upstream `main` — fetch `origin/main` before starting the next task"*). The agent will fast-forward its local `main` and branch future work cleanly from your updated upstream.
- **To discard an unwanted branch:** Simply don't merge it (and optionally tell the agent to delete `feat/<name>` from `fork`).

---

## 5. Security Reminders

- **Never paste PATs or secrets into chat** — always run `gh auth login` directly in an SSH terminal on the VM.
- **Keep `poobox-agy-bot` out of `poobox/<repo>` collaborators** — leaving it as a non-collaborator guarantees GitHub enforces read-only upstream access at the platform level.
- **Cloud credentials stay isolated** — the VM agent has no Google Workspace or GCP IAM credentials and runs commands in a network-isolated sandbox unless explicitly approved for Git/GitHub operations.
