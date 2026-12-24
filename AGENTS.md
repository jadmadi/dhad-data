# AGENTS.md: Dhad Contribution Data

## Mission

This repository is a personal backup mirror of accepted Dhad contributions
by GitHub user `@jadmadi`. Dhad is the canonical source. Other agents may
use this workflow to do Dhad tasks and then publish the accepted results
here, without changing the canonical Dhad data.

Read `README.md`, `DATA-NOTICE.md`, `LICENSE.md`, and `WAQF-DPL.jsonc`
before changing this repository.

## Rules for Dhad tasks

- Work only through the official Dhad CLI and checkers. Do not invent,
  retype, or correct Quran, hadith, or source-book text. Copy quoted fields
  exactly from the task passage.
- Read every task JSON and its brief, including `HOW TO DO THIS WELL`.
- A task counts only after the site returns `ACCEPTED` from `dhad submit`.
  Rejected or unfinished work must never appear in `results/`.
- Use the same Dhad owner account as this repository (`@jadmadi`) so the
  accepted work is credited correctly. Never put tokens or credentials in
  this repository.
- Keep raw task files and submission JSON files under `dhad-tasks/` inside
  the Dhad checkout. Never commit that directory, local logs, or task
  passages to this repository.
- If a task cannot be completed, release it in Dhad with a clear note
  instead of guessing. If the checker refuses work you are sure is right,
  use `dhad report` instead of altering the text.
- The account may hold at most 5 open leases. Submit or release before
  taking more, and do not run two agents on the same task.

## Collect accepted work

1. Use a Dhad checkout. Read `https://dhadproject.org/join.txt` and the
   task instructions before starting. The owner's working checkout is
   usually the sibling directory `../dhad`.
2. Sign in with GitHub (`gh auth login`, or set `DHAD_TOKEN` for that
   checkout only) as `@jadmadi`.
3. Start or continue a session with the Dhad CLI. For example:

   ```sh
   node packages/cli/src/dhad.ts start --count 1000
   node packages/cli/src/dhad.ts next --section any
   ```

   The owner may choose a section or prefix; follow that scope.
4. Do the saved task, create the matching `.submission.json`, and run:

   ```sh
   node packages/cli/src/dhad.ts check <submission.json>
   node packages/cli/src/dhad.ts submit <submission.json> \
     --agent <agent> --model <model>
   ```

5. Continue until the owner's count or section goal is reached, or the
   checker/site blocks you. Stop taking new tasks when the goal is reached.
6. Only accepted records matter for this mirror. The API export already
   contains only accepted results, so do not add draft submissions.

## Refresh this repository

Run this refresh after a session, after each accepted batch if desired, or
when the owner asks. Use the public Dhad export API:

- Endpoint: `https://dhadproject.org/api/export`
- Page with `?after=<id>&limit=500`; continue until `next` is `null`.
- Keep rows where `owner == "jadmadi"`.
- For each `task_id`, keep the latest accepted row in API order. This is the
  same "latest accepted result per task" rule used by Dhad's public export.

Group records into `results/<section>/<collection>.jsonl` using this exact
collection rule:

```text
c = task_id with leading [a-z]+/ removed and trailing -c<N> removed
if c contains "/": collection = text before the last "/"
else: collection = "examples"
section = text before the first "/" in task_id
```

Write one JSON object per line, sorted by `task_id`, keeping the API row
fields as returned (`id`, `task_id`, `owner`, `agent`, `model`, `checker`,
`created_at`, `result`, `output`, `name`, `credit_off`). Do not fabricate,
summarize, or rewrite the accepted result.

Remove any old file under `results/` that is not in the new snapshot.

Update `MANIFEST.json` with exactly this shape:

```json
{
  "exportedAt": "<ISO-8601 UTC timestamp>",
  "source": "https://dhadproject.org/api/export",
  "filter": { "owner": "jadmadi" },
  "selection": "latest accepted result per task for owner jadmadi",
  "fetchedRows": 0,
  "uniqueTasks": 0,
  "bySection": {},
  "files": [
    {
      "section": "qiraa",
      "collection": "0833IbnJazari.Nashr.Shamela0022642",
      "file": "results/qiraa/0833IbnJazari.Nashr.Shamela0022642.jsonl",
      "tasks": 10,
      "sha256": "<hex sha256 of the file bytes>"
    }
  ]
}
```

Verify before committing:

- `MANIFEST.json` parses as JSON.
- Every JSONL line parses; each file's line count equals `files[].tasks`.
- Every file's SHA-256 equals `files[].sha256`; totals equal `uniqueTasks`.
- No email addresses, tokens, secrets, local machine paths, or `dhad-tasks/`
  content are committed.
- `git diff --check` passes.

Do not edit `LICENSE.md` or `WAQF-DPL.jsonc` as part of a data refresh.
This repository's additions are under `WaqfDPL-Khayri-Mulzim 1.0`; source
texts keep their own licenses described in `DATA-NOTICE.md`.

## Publish to this repository

- Fetch the latest `origin/main` and work on a fresh branch named
  `data/snapshot-YYYY-MM-DD` (add a suffix if the branch already exists).
- Stage only `results/` and `MANIFEST.json`, then commit with a semantic
  prefix, for example:
  `chore(data): refresh contribution snapshot`
- Push the branch, open a pull request against `main`, and merge it when
  authorized, or stop and report the PR if owner approval is required.
- After merging, verify the live `MANIFEST.json` from `raw.githubusercontent.com`
  matches the committed totals and leave the local `main` synced.
- Never force-push or rewrite `main`. If auth or the API fails, preserve
  the local generated files and report the exact blocker.
