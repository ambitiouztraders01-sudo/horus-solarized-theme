# Publishing checklist (local draft → public repo → awesome-opencode PR)

Current state: local git repo initialized on `main`, no commits yet.
Blockers: no git identity configured; `gh` is not logged in.

## 1. Identity and GitHub login (your accounts — interactive)

```bash
git config --global user.name "YOUR NAME"
git config --global user.email "you@example.com"
gh auth login
```

## 2. First commit and create the public repo

Review licenses first: this theme is derivative (OpenCode default token
tree + Solarized palette). Confirm upstream licenses allow redistribution.

```bash
git add README.md PUBLISHING.md horus-solarized.json awesome-opencode-entry.yaml
git commit -m "Initial commit: horus-solarized OpenCode theme"
gh repo create horus-solarized-theme --public --source=. --remote=origin --push
```

## 3. Fix the draft entry

In `awesome-opencode-entry.yaml`, replace
`https://github.com/REPLACE-WITH-OWNER/horus-solarized-theme` with the real
repo URL, then validate (from the awesome-opencode checkout):

```bash
cp awesome-opencode-entry.yaml /path/to/awesome-opencode/data/themes/horus-solarized.yaml
cd /path/to/awesome-opencode && npm run validate
```

## 4. awesome-opencode eligibility timing

Per `awesome-opencode/contributing.md`, a PR is closed if any rule fails:
public repo that works, maintained (commit within 90 days), **at least
25 stars**, **repo at least 30 days old**, unique, complete fields.
Wait until the 30-day/25-star conditions are met before opening the PR,
and do not edit awesome-opencode's generated `README.md` directly.
