# Diagnosing a bug or a performance problem

Used by `ticket-spec` step 0 when the fix depends on facts nobody knows yet. The plan (what you will run, where,
roughly how long) is agreed with the user **before** step 1; core.md Safety applies throughout: no database is
created or dropped, scripts and writes on shared environments need the user's OK, secrets are shown as
`<REDACTED>`. Quote only the lines of logs and outputs that carry the signal.

## 1. Build a feedback loop
The loop is the whole method: one command that shows *this* bug, so every later step can be checked against it.
Pick the cheapest that works:
- a failing unit or integration test;
- a `call-api.ps1` request on local (or a read-only GET on dev/qa);
- a read-only `SELECT` that returns the wrong data;
- for performance, a timed request or query with a recorded baseline.

Make it fast and deterministic. For an intermittent bug, raise the reproduction rate (loop it, add load) rather
than waiting for a clean repro.
**Done when:** you have run one command that shows the user's symptom and can be re-run unattended.
**If you cannot build one:** list what you tried and ask for what is missing (environment access, a sample
request, a log extract, permission to add instrumentation).

## 2. Reproduce and minimise
Check that the loop shows the reported symptom, not a nearby failure. Then remove inputs, data and steps one at a
time until every remaining element is needed to show the bug.

## 3. Hypothesise
Write 3–5 ranked hypotheses. Each one can be proven wrong and states its prediction: "if X is the cause, then Y
will happen when Z". Show the list to the user before testing; if they are not available, go on with your ranking.

## 4. Instrument
Test one prediction per probe and change one variable at a time. Prefer the debugger, then targeted logs. Tag
every temporary log line with one unique prefix, e.g. `[DEBUG-a4f2]`, so all of them can be found and removed.
For performance, measure before changing anything, and narrow down by halving (which call, which query, which
rows) before reading query plans.

## 5. Record the result in the spec
In `spec.md` section 1a (Investigation): the loop command, the minimal repro, each hypothesis with its result
(confirmed / rejected and the evidence), and the root cause. Design the fix from it. The fix itself is made in
`implement`, which starts with a test that goes red on this bug at the place the bug really lives; if no such
test seam exists, note that in the spec as a finding.

## 6. Clean up
Remove every `[DEBUG-…]` line (`git grep -n "\[DEBUG-"` must return nothing) and any temporary files you created
(keep scratch files in `<cache dir>`, never in the repo). Leave the code as it was before the investigation.

**Done when:** section 1a is filled in, the root cause is stated (or marked "not confirmed" with what is missing),
and no instrumentation is left in the code.
