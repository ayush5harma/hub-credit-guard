# Hub credit guard

A scheduled check that keeps the Heroku account inside its prepaid credit. Every
six hours it reads the account's credit, this month's use and the running dynos.
If the month's allowance is nearly used, the credit is about to end, or a bill
shows money owed, it scales every dyno to zero.

- The code is `hosting/credit-guard.mjs` in the public `claude-for-safari`
  repository, pinned to one commit in `.github/workflows/credit-guard.yml`.
- The secret `HEROKU_GUARD_TOKEN` is an account-wide Heroku authorization named
  "credit guard". Heroku refuses the billing pages to a narrower one (measured
  2026-12-27). Revoke it with `heroku authorizations` and
  `heroku authorizations:revoke <id>`.
- A red run means it stopped the dynos (exit 2), could not (exit 3), could not
  read the account (exit 4) or the token was refused (exit 5).
- After a stop, start the hub again with `heroku ps:scale web=1 -a <app>`.
- The run's log says only the verdict, because this repository is public; for
  the figures run the script on your own machine with `--dry-run`.
- Try it without changing anything: Actions > Heroku credit guard > Run workflow,
  with "Report only" ticked.
