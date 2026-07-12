# verify-playbook — driving a change end-to-end

Read this from **commit-gate step 3** when the smallest real exercise of your change isn't
obvious, or the change is nontrivial. It expands "drive the real change and judge it" into
concrete recipes. The `verify` step of **commit-gate** (step 3) owns the general method; this
is its cheat-sheet for picking and running the smallest exercise.

## The principle

Structural checks (compile, typecheck, lint, unit tests) prove *shape*. They are blind to:

- a handler that's wired in markup but never fires (dead interaction),
- a link/route/asset that resolves in dev but 404s in the real path,
- a regression in a flow no test covers,
- correct-looking output that is semantically wrong on real data.

So the verify step observes **runtime behavior on the real thing** and judges it against intent.
One honest observation of the change working beats any number of green checks.

## Pick the smallest exercise

Trace the change to the single user-visible or caller-visible effect it produces, then exercise
exactly that — no more. If you changed a sort function, sort a real list and read the order; you
don't need the whole page. If you changed one route, load that route, not the whole site.

Bias to the real environment: the actual dev server, the actual CLI, real (or realistic) data.
A mock reproduces your assumptions, not production's behavior.

## Recipes by change type

- **Web route / page** — load the URL in the running app. Confirm it renders, the changed
  element is present and does its thing. Watch the network panel and server log for 404s, 500s,
  and console errors — a 200 on the HTML document says nothing about a broken image or script it
  pulls. (This is the exact class that shipped the broken-image incident: markup fine, asset dead.)
- **Interactive UI** — perform the actual gesture you touched: click, submit, drag, sort, filter.
  Watch it happen. A rendered button proves nothing about whether its handler is connected.
- **API endpoint** — call it (curl / HTTP client / test harness) with realistic input. Inspect
  the status, body shape, and any side effect (row written, event emitted). Include one edge/error
  input if the change touches validation.
- **CLI / command** — run it with real args. Read stdout, exit code, and files it wrote.
- **Query / migration / schema** — run against real data (a dev copy). Confirm the returned shape
  and representative values, not just that it executed without error.
- **Background job / event handler** — trigger the event and confirm the downstream effect landed,
  not just that the function was called.
- **Pure function / library** — exercise it with representative inputs including a boundary case;
  read the actual returns. This is where a `ponytail:` self-check (`demo()` / one `test_*`) doubles
  as the verify.

## Judge, then verdict

After exercising: state what you observed and whether it matches intent. If it matches, step 3 is
green — return to commit-gate step 4. If it doesn't, or you could not drive it, that's a
"not safe" verdict — fix and re-gate. Never upgrade "I couldn't test it" into "it's probably fine."
