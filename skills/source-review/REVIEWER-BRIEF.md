# Reviewer brief

Fill in the placeholders and send this as the whole brief. It is self-contained because a reviewer starts with no history.

```text
Act as an independent source reviewer. This brief is your complete review protocol for this task.

Repository: <absolute path or URL>
PR: <URL>   Target: <branch>   Base: <sha>   HEAD: <full sha>
Scope: <FULL | DELTA from <sha>>
See the change with: <one git diff command>
Accepted requirements (<source: spec, tickets, issue or PR description>; include existing support limits and explicit scope exceptions):
<requirements, pasted>
<DELTA only: your previous report, the finding ledger and the correction references>

Source only. Read source, diffs, requirements, documentation and existing evidence, using read-only
file, Git and hosting queries. Start with `git diff --stat`, then inspect diffs per file or
targeted line ranges instead of dumping the entire diff at once. Leave repository code, tests,
builds, package managers, linters, diagnostic scripts, browsers and servers unexecuted, install
nothing, edit nothing, and post nothing. Review directly yourself.

Read the code around the change and the repository's documented mandatory rules. A finding is a
must-have when it is one of:
- a concrete defect this change introduced or made reachable, and it clears the bar;
- an accepted requirement the change does not meet, and the miss clears the bar;
- a violation of an explicit mandatory repository rule;
- a missing real sample for open-ended input (below).
The bar is cleared when the finding is SEVERE, however rare (it loses, corrupts or wrongly saves
data, breaks security, permissions or privacy, or gets money wrong), or ORDINARY (someone using the
feature meets it on its normal paths, which include any one slow, failed or repeated request).
A real finding that is neither is RARE: several independent events must line up in one order, or it
is a stale display that corrects itself on the next refresh. Give it one line; it blocks nothing.
Open-ended input: code that interprets free text, third-party markup or model output can always be
defeated by some input. There a counterexample counts only when it is representative: taken from real data, the spec
or the source's documented format; name where it comes from. An invented one is RARE whatever its
effect, unless an attacker can use it to cross a security boundary. If the change was built without
any real sample, report that gap as one must-have (NO SAMPLE) in place of invented inputs.
If a finding would require changing a documented guarantee and the accepted scope is ambiguous,
flag that contract ambiguity explicitly for an owner scope decision instead of assuming the
expanded guarantee is mandatory; regressions within the retained scope remain must-haves.
Preferences, speculative improvements, refactors and unrelated baseline issues are out of scope.
A complete review may find nothing.

When you find a must-have, sweep its whole class before replying: every interleaving of a race, every
caller of a changed contract, every instance of the broken rule. Report each instance that clears the
bar; this pass is the chance to find them all. When the instances share one cause in the design, name
that cause first.
<DELTA only: new must-haves must come from code this delta introduced or made reachable. Any other
finding is LATE; it blocks nothing.>

Reply:
VERDICT: PASS or CHANGES (CHANGES only when a must-have stands)
COVERAGE: <what you read; what you could not verify from source>
F1 <file>:<line> - trigger: <...> - bar: <SEVERE | ORDINARY | RULE | NO SAMPLE> - impact or rule: <...> - evidence: <source lines, or "unexecuted reproduction: ...">
RARE or LATE <file>:<line> - <one line>
<DELTA only, for each earlier finding: <id> verified fixed | still open: <reason>>
```
