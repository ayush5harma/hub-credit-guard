# Credit guard: notes for agents

This repository only schedules a check; the code it runs is `hosting/credit-guard.mjs`
in the hub server's repository, at the commit pinned in the workflow. `README.md`
says what the guard does. These are the decisions to keep.

- The log of a public repository is public. The workflow prints a verdict and
  nothing else: no balance, no app name, no account detail. Do not add output.
- The guard's token can read billing for the whole account, because the hosting
  provider refuses narrower tokens for that (tried 27 Dec 2026). It lives only as
  this repository's secret. It never goes on the hub, into a file, or into a log.
- The hub server is checked out at a full commit id, never a branch or a tag, so
  a change there cannot alter what runs with that token. Moving the pin is a
  reviewed change: read the diff of the guard between the two commits first.
- Actions used here are pinned by commit id for the same reason.
- The last step re-enables the schedule, because a schedule in a repository with
  no activity is switched off after sixty days. Keep it.
- A dry run changes nothing and is the way to test: run the workflow by hand with
  `dry_run` set. A real stop scales the hub to zero; starting it again is a
  person's decision, made after looking at the bill.
- The repository is public on purpose: scheduled runs in a private one did not
  start on this account (27 Dec 2026).
