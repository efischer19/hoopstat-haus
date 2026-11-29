# Issues

The to-do list for this repo, in plain markdown next to the code. It replaces GitHub issues and the `meta/plans/` ticket folders for new work.

```
issues/
  todo/<slug>.md    open
  done/<slug>.md    finished (moved here with `git mv`, in the same commit as the work)
```

- One file per issue, named by a short slug, not a number.
- Anyone can file one. Noticing something isn't the same as being asked to fix it: write it down and move on.
- New issues land as `Priority: later`. Only the owner promotes to `now` (at most 3 at once).
- If A needs B first, A says `Blocked by: b`. That's the only ordering kept.

## Template

Plain `Key: value` lines right below the title (no YAML fence):

```markdown
# <Title in plain words>

Opened: 2026-11-29
Priority: now | next | later
Status: todo | in-progress (YYYY-MM-DD, branch) | waiting-on-you (note) | deferred (reason)
Who: agent | you | sample | either
Size: local | frontier | hands | unsized
Blocked by: other-slug, external: reason        ← optional

## Why
What's wrong or missing, and what it costs if left alone.

## Done when
- A checkable outcome.

## Notes
Steps, options, findings, links.

Resolved: <date, commit or one line>            ← only once it's in done/
```

`Who: you` (or `Size: hands`) means it needs something an agent can't do: AWS or GitHub settings, the Pi, or a decision. `Who: sample` means the owner writes the code and tests; an agent only handles the issue file and verification.
