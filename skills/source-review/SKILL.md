---
name: source-review
description: Independent source-only review of a change against its accepted requirements, with two reviewers from different model families, a must-have gate, a ledger and a receipt. Use when asked to review a PR or branch before merge, when an agent prompt names source-review, or to check a review receipt.
---

# Source review

You coordinate an independent **source review** of one change. Reviewers read; they run nothing. The outcome is a **receipt** that later stages can check against the exact HEAD.

## Steps

1. **Pin.** Record repository, PR, target branch, base or merge-base and the full HEAD SHA. Done when every later statement can name the SHA it is about.
2. **Requirements.** Find what the change was accepted to do: the spec or tickets when they exist, otherwise the issue, the PR description and the task you were given. Record which source you used, along with existing support limits and explicit scope exceptions. A change without a spec is reviewed against its stated intent. If a must-have requires changing a documented guarantee and the accepted scope is ambiguous, obtain the owner's scope decision before routing it as mandatory; regressions within the retained scope remain must-haves. Done when the accepted requirements fit in a few lines you can paste into a brief.
3. **Scope.** Choose one, before any dispatch:
   - **FULL**: no trustworthy coverage of this PR exists. Review the whole accepted change; each defect class found is swept and reported in full in this pass, as the brief asks.
   - **DELTA**: a completed review exists and HEAD moved. Review `git diff <last reviewed HEAD>..<HEAD>`, the earlier required findings and the paths and invariants the change causally affects. New must-haves come only from code the delta introduced or made reachable; anything else is a **late** follow-up. A merge from the target branch means reviewing the conflict resolutions and the integration, not the imported code.
   - **REUSE**: HEAD and effective scope are unchanged. Reuse the reports and assess only new concrete evidence.

   A new SHA alone keeps existing coverage. Go back to FULL only when coverage is missing or unverifiable, the accepted scope materially changed, or a rewrite cannot be reconciled with the reviewed code; write down why.
4. **Dispatch.** For FULL and for a broad DELTA that touches code, use `$fan-out` for two reviewers on strong models from different model families. Default to one fresh reviewer for a **narrow DELTA**, and record which kind applies:
   - limited to prose documentation or comments, with no executable, configuration, dependency, generated or contractual change; or
   - only correcting listed findings, at most 100 changed non-test lines (excluding test additions and updates).

   REUSE dispatches nobody. Give each reviewer the brief in [REVIEWER-BRIEF.md](REVIEWER-BRIEF.md), filled in, and nothing about the other reviewer's answer or the implementer's own verdict. For DELTA add that reviewer's previous report, the ledger and the correction references. Done when every reviewer the scope requires has reported; a missing or timed-out report is missing, never a pass.
5. **Verify.** Validate and deduplicate only the findings the reviewers reported against the source and the must-have gate, keeping earlier justified dispositions unless new evidence changes them. You do not conduct an extra review or originate new findings when every required reviewer reported PASS. Re-read the PR's actual HEAD and scope before deciding. Done when every reported finding is a must-have, a follow-up or declined, with a reason.
6. **Record.** Write the ledger. Done when it holds this pass, including on a failing verdict.
7. **Publish.** Post the review summary as `$pr-comments` describes and put its URL in the ledger.
8. **Verdict.** Changes are required only for accepted must-haves. With none left and coverage complete, issue the receipt. Otherwise count this failed pass under [Convergence](#convergence), which decides what you ask for: a correction, a mechanism change or a rule from the owner.

## Source only

This applies to you and to every reviewer. Read source, diffs, requirements, documentation and existing evidence; read-only file, Git and hosting queries are allowed to fetch them. Repository code, tests, builds, package managers, linters, formatters, diagnostic scripts, browsers and servers stay unexecuted, and nothing is installed. Source evidence can establish a defect; label a reproduction you did not execute as unexecuted. When runtime evidence is missing, ask for it through a finding or in the handoff to the implementer.

## Must-have gate

A finding is a **must-have** when it is one of:

- a concrete defect this change introduced or made reachable, and it clears the bar;
- an accepted requirement the change does not meet, and the miss clears the bar;
- a violation of an explicit mandatory repository rule;
- a missing real sample for open-ended input, as described below.

A finding clears the **bar** in one of two ways:

- **severe**, however rare: it loses, corrupts or wrongly saves data, breaks security, permissions or privacy, or gets money wrong;
- **ordinary**: someone using the feature meets it on its normal paths, which include any one slow, failed or repeated request.

A real finding that clears neither is **rare**. Typically it needs several independent events to line up in one order, or it is a stale display that corrects itself on the next refresh.

**Open-ended input.** Code that interprets free text, third-party markup or model output can always be defeated by some input, so a counterexample counts only when it is **representative**: taken from real data, the spec or the source's documented format. An invented one is rare whatever its effect, unless an attacker can use it to cross a security boundary. When the change was built without any real sample, that gap is a single must-have in place of the invented cases; a real sample closes it, or the owner's decision to go without.

Each must-have states its trigger, its concrete impact or the exact rule, for a defect or requirement which way it clears the bar, the changed-code location and the source evidence. A severity label alone does not qualify. A **follow-up** is a real finding that blocks nothing: a rare one, a late one (found by a DELTA outside what the delta introduced or made reachable) or a deferred one (the owner accepted or postponed it). Record it with its evidence and propose the PR's follow-ups together as one issue. Preferences, speculative improvements, refactors, extra coverage without an important missing protection and unrelated baseline issues are declined, and a complete review may find nothing. A passing regression test that proves the required behavior is not a must-have solely for helper/fixture placement or Arrange/Act label style; decline test-style polish or record it as a non-blocking note. Only must-haves go to the implementer.

## Convergence

An **area** is a file, an invariant or a defect class whose findings share a cause; unrelated defects in one file are separate areas. A pass fails an area when it leaves an accepted must-have open there. Repeated failure means the findings are symptoms of the mechanism, so the count decides what you ask for:

1. **First and second failed pass**: return the must-haves for correction. On the second, name the cause they share with the first.
2. **Third failed pass on the original mechanism**: require a **mechanism change**. Return a failing verdict with one must-have for the area: the shared cause, the invariant a replacement must hold, and the area's findings so far as its test cases. The implementer chooses the design. It is fixed when the failing mechanism is replaced or removed; one more exception, guard or special case on top leaves it open.
3. **Ask the owner** before giving the verdict when the area reaches its third failed pass after a mechanism change, when a required mechanism change first comes back with the old mechanism still in place, or when the change would alter the accepted scope or a documented guarantee. What is missing is usually a product rule: explain the shared cause in plain words, list the disputed cases, and recommend a rule that separates bugs from acceptable behavior. Narrower scope or a follow-up issue are the alternatives.

A replaced mechanism restarts its area's count, whether or not you required the change. Review it as a broad DELTA over the whole area.

The owner's answer settles that question for the rest of the PR: record it in the ledger and apply it in later passes without asking again. Findings it accepts or postpones become deferred follow-ups, with the issue reference when there is one.

## Ledger

Keep the ledger and the reviewers' reports where the caller says. Without that, use `source-review/pr-<number>/` under `git rev-parse --git-common-dir`, which is local and shared by every worktree. The ledger records:

- PR and scope identity, the baseline SHA and the latest reviewed SHA;
- each reviewer's model, report reference and coverage;
- every required finding with its stable ID, area, status and evidence, every follow-up with its kind (rare, late or deferred) and issue reference, and every declined finding with its reason;
- each area's failed-pass count, its mechanism changes and the owner's decisions about it;
- the chain of reviewed deltas and the URLs of the published summaries.

The next pass starts from the last **reviewed** commit, whether or not that pass succeeded.

## Receipt

The receipt is the part of the ledger that certifies one HEAD: the ledger reference, the baseline-to-current coverage chain, the latest reviewed HEAD, the reviewers and their reports, each finding's status and the limits of what was verified.

A receipt is **valid** for a HEAD when the chain reaches exactly that SHA and:

- the code is covered by two completed FULL baselines plus a DELTA for every later code change, each with the reviewers Dispatch requires for its scope; a narrow DELTA's one reviewer and recorded kind are appended as shared coverage without claiming the other model reviewed it; and
- no accepted must-have is open; follow-ups do not count.

This section is the only definition of receipt validity; later stages point here rather than restating it. A stage checks the receipt against the current HEAD once, and later stages trust that check for the same HEAD. A valid receipt needs no fresh pair of reports per commit. An uncovered change goes back to this review at the scope the ledger supports.
