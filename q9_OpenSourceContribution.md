Great — here’s a **complete, practical, step-by-step guide** you can follow right now to *pull* an open-source project into your GitHub account, make a contribution (bug fix or feature), and upload your contributed code — plus options for SVN projects and tips for good etiquette. I’ll include exact commands, UI steps, useful templates (commit/PR), and how to keep your fork in sync with the original repo.

---

# Quick plan (what you’ll do)

1. Find a suitable FOSS repo and an issue to fix / feature to add.
2. Fork the repo to your GitHub account (or clone SVN).
3. Create a branch for your work.
4. Implement change + tests + docs locally.
5. Commit, push branch to *your* remote.
6. Open a Pull Request (PR) on GitHub to the original repository.
7. Respond to review, update PR if requested, and merge when approved.
8. Keep your fork synced and publish your forked repo (your contribution visible).

---

# Part A — Contributing to a **GitHub (Git)** project (recommended)

### 0. Prerequisites

* Git installed.
* GitHub account with valid login.
* Text editor/IDE and ability to run the project (Java/Python/C/C++ toolchain).
* Optional: GitHub CLI (`gh`) for convenience.

---

## 1. Choose a repository & issue

* Pick a small to medium project in a language you know (Java/Python/C/C++/Perl).
* Find an issue labelled like `good first issue`, `bug`, `help wanted`, or pick an open issue you can solve.
* Read CONTRIBUTING.md, README, and any coding/test guidelines.

---

## 2. Fork the repo on GitHub (UI)

1. On the original repo page click **Fork** (top-right). Now you have `https://github.com/your-username/repo`.
2. Clone your fork locally:

```bash
# replace with your username & repo
git clone https://github.com/your-username/repo.git
cd repo
```

---

## 3. Add upstream remote (to sync later)

```bash
git remote add upstream https://github.com/original-owner/repo.git
git fetch upstream
```

Check remotes:

```bash
git remote -v
# origin -> your fork ; upstream -> original repo
```

---

## 4. Create a feature branch (always do this — never work directly on `main`)

Name it meaningful: `fix/issue-123-login-bug` or `feat/add-export-csv`.

```bash
git checkout -b fix/issue-123-login-bug
```

---

## 5. Implement the fix / feature locally

* Run the project/tests first to reproduce the bug.
* Make minimal, focused changes.
* Add or update tests (very important).
* Update docs if needed (README, CHANGELOG, small note).

Example (Python):

```bash
# run tests (pytest, nose, or whatever project uses)
pytest -q
```

---

## 6. Stage and commit changes with a clean message

Follow conventional commits style if project wants it. Example commit message:

```
fix(login): handle empty username input (closes #123)

- added validation to login function
- added unit test for empty username
- updated README instruction
```

Commands:

```bash
git add path/to/changed_file.py tests/test_login.py
git commit -m "fix(login): handle empty username input (closes #123)"
```

If you want, sign commits:

```bash
git commit -S -m "..."
```

---

## 7. Push branch to *your* GitHub fork

```bash
git push -u origin fix/issue-123-login-bug
```

---

## 8. Create a Pull Request (PR) on GitHub (UI or CLI)

### UI:

* Go to your fork on GitHub → you’ll see a “Compare & pull request” button — click it.
* Ensure base repo is `original-owner/repo` and base branch typically `main` or `develop`.
* Title: concise (same as commit header).
* Description: explain what you changed, how to test, which issue it fixes (link `#123`), and any notes.

### PR template (copy into PR description):

```
## Summary
Fixes login crash when username field is empty by adding validation.

## Changes
- Added check in login() to validate username
- Added unit test tests/test_login.py
- Updated README to mention expected input

## How to test
1. Run tests: `pytest -q`
2. Manually: run app and attempt login with empty username

Closes: #123
```

### Using GitHub CLI:

```bash
gh pr create --title "fix(login): handle empty username input" \
  --body "Fixes #123\n\nSee description..." --base main --head your-username:fix/issue-123-login-bug
```

---

## 9. Respond to Review

* Reviewer may request changes. Make changes locally on same branch, commit, and `git push` — they will update PR automatically.
* If merge conflicts occur, rebase or merge upstream into your branch (follow project preference).

To sync with upstream and rebase:

```bash
git fetch upstream
git checkout fix/issue-123-login-bug
git rebase upstream/main   # or upstream/develop
# resolve conflicts, then
git push -f origin fix/issue-123-login-bug
```

Or merge upstream:

```bash
git merge upstream/main
git push origin fix/issue-123-login-bug
```

*(Ask which workflow maintainers prefer: merge vs rebase.)*

---

## 10. After PR is merged

* Pull changes to your local `main` and delete branch locally & remote:

```bash
git checkout main
git fetch upstream
git pull upstream main
git push origin main         # keep your fork's main updated
git branch -d fix/issue-123-login-bug
git push origin --delete fix/issue-123-login-bug
```

---

## 11. Publish your contribution and the original FOSS

* Your fork contains your changes in the PR branch and after merge your commit will be recorded in upstream history.
* Keep your fork public so examiner can view your work.
* Provide links in your submission:

  * Link to the original repo
  * Link to your fork
  * Link to your PR (merged or pending)
  * Optionally tag your commit SHA(s)

---

# Part B — Contributing to an **SVN** project (if required)

Many modern projects moved to Git. If the target project is SVN hosted:

### Options

1. **You have commit access**: checkout, make changes, `svn commit`.
2. **You don’t have access**: create a patch and submit via bug tracker or mailing list, or use `git-svn` to contribute via GitHub.

### Typical offline workflow (no server commits)

```bash
# create repo (or use project's repo URL)
svn checkout file:///path/to/svn_repo project_wc

# edit files
# create patch
svn diff > fix-issue-123.patch

# Attach fix-issue-123.patch to original project's bug tracker / email it to maintainers
```

### Using `git-svn` to push to SVN remote (advanced)

* Clone SVN as Git repo: `git svn clone <SVN_URL>`
* Work with Git locally, then: `git svn dcommit` to send your commits back to SVN.
* Use only if maintainers allow.

---

# Part C — Good practices & etiquette

* Read `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`. Follow coding style.
* Small, atomic PRs are better than huge ones.
* Add tests + docs.
* Reference issue numbers (e.g., `Closes #123`).
* Be responsive to reviewers and polite.
* Use descriptive commit messages.
* Don’t include unrelated whitespace or formatting-only changes.
* If asked to rebase, avoid force-pushing long after merge.

---

# Part D — Templates & Examples

### Commit message template (multi-line)

```
type(scope): short description (closes #ISSUE)

Longer description if needed. Explain:
- what was wrong
- what fix you applied
- any side-effects

Tests added: path/to/test
```

### PR description template

```
## What
(Brief summary of the change)

## Why
(Why this change needed; reference issue #)

## How to test
1. Step 1
2. Step 2
3. `pytest -q` or `mvn test` etc.

## Notes
Any migration, docs updated, backward compatibility notes.

Closes: #ISSUE
```

---

# Part E — Example: Contribute a Python project (end-to-end quick commands)

Assume issue #45 in `original/pyproject`.

```bash
# fork on GitHub UI, then:
git clone https://github.com/your-username/pyproject.git
cd pyproject
git remote add upstream https://github.com/original/pyproject.git
git checkout -b fix/45-handle-empty-username

# implement, run tests
pytest -q

git add .
git commit -m "fix(auth): handle empty username (closes #45)"
git push -u origin fix/45-handle-empty-username

# create PR from GitHub UI or:
gh pr create --title "fix(auth): handle empty username" --body "Closes #45" --base main --head your-username:fix/45-handle-empty-username
```

---

# Part F — If you must **upload contributed code to your repository and original FOSS**

* Your fork (your GitHub repo) will contain your branch and commits.
* When you open PR, maintainers review and merge to original project. After merge:

  * Your fork may be behind — sync it (see earlier).
* In your exam submission, give:

  * Link to original repo
  * Link to your fork
  * Link to PR (include PR number)
  * Commit SHA(s)
  * Brief notes: files changed and what was fixed

---

# Part G — How to demonstrate in the practical/exam

1. Show original issue on upstream repo (screenshot/link).
2. Show your fork and the branch you created.
3. Run the app/tests locally, demonstrate bug.
4. Show code edits and unit test added.
5. Show `git log --oneline --graph --decorate --all` to demonstrate history.
6. Show `git diff` between branches or commits.
7. Show PR page (with CI passing if applicable) and merged status.
8. Provide links in your answer sheet.

Commands you can run live during demo:

```bash
git status
git branch
git log --oneline --graph --decorate --all
git diff upstream/main..HEAD
git show <commit-sha>
```

---

# Part H — Troubleshooting & tips

* If CI fails on PR: read logs, fix tests, push new commit.
* If you must force-push: only do it on your feature branch and after coordination.
* If merge conflict: `git merge upstream/main` then resolve conflicts, `git add` the resolved files, `git commit`, `git push`.

---

# Bonus: Quick checklist to hand in with your submission

* [ ] Link to original project (URL)
* [ ] Link to issue you fixed (URL & issue number)
* [ ] Link to your fork (URL)
* [ ] Link to PR (URL & number)
* [ ] Files changed & summary (1-2 lines per file)
* [ ] Test commands & output (screenshot or pasted logs)
* [ ] How to build/run the project (1–2 commands)
* [ ] Explanation of why change was safe and tested

---

If you want, I can now:

* Generate a **ready bash script** that automates: fork? (cannot fork via plain git), clone your fork, create branch, make a trivial change, commit, push, and open PR (requires `gh` and your login) — I can produce that script customized to the repo you give me.
* Or give you a **one-page printable answer sheet** (Markdown) that you can attach to your practical submission listing the links and steps you followed.

Which would you like next?
