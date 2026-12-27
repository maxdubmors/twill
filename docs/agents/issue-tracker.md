# Local Birka tracker

“Publish” means create or update an issue in local Birka. Keep planning and discussion there. If Birka is unavailable or the target is unclear, stop and report the problem.

Check `birka project current --json` for `twill` (key `TWILL`). In an unbound checkout, use `birka --project twill <command> --json`.

## Issues and specs

- Read with `view KEY` and `comments KEY --all`. Link using the returned `data.url`.
- Use `--json` and check warnings. Give each write a fresh `--request-id` UUID. Reuse it only to retry the identical write.
- Create a spec with `create --title "..." --body-file -`. Create tickets in dependency order with `--parent SPEC` and `--add-blocked-by BLOCKER` on the waiting ticket.
- Change labels with `edit KEY --add-label LABEL` or `--remove-label LABEL`. For text edits, pass `--if-text-version` from the latest `view`. On conflict, reread and merge.
- Comment with `comment KEY --body-file -`. Close completed work with `close KEY` or use `--reason not_planned` for rejected work.

## Wayfinding operations

- Find the map with `list --label wayfinder:map`. Give each direct child one `wayfinder:` label (research, prototype, grilling or task). Create missing labels as needed. Omit triage labels on maps and their children.
- Preview available work with `list --parent MAP --ready`. Claim a named issue with `claim KEY` or the next one with `claim --next MAP`. Work on the returned key.
- Record the decision in a comment, close with `--if-assignment` and the claim's assignment ID, then add a summary and link under “Decisions so far” on the map.
