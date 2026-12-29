---
name: web-vuln
description: "Web pentest strategy."
---

# Web Pentest Strategy

## 0. Non-negotiable rules
1. **Coverage before depth**: map surface and trust boundaries first; give every plausible class at least one real observation on a reachable entrypoint before deep-diving one point.
2. **Record at class × entrypoint, with four states**: `SIGNAL`, `WEAK`, `BLOCKED(precondition)`, `NO-SIGNAL`; untouched pairs remain `UNCOVERED`.
   - `SIGNAL`: reproducible positive observation tied to that class/entrypoint/hypothesis.
   - `WEAK`: observed but inconclusive, unexhausted, noise/filtering/normalization-affected, or supported by insufficient evidence.
   - `BLOCKED(precondition)`: target-side precondition (`BLOCKED(target-precondition)`) or agent-side capability (`BLOCKED(agent-capability)`).
   - `NO-SIGNAL`: only excludes **that tested hypothesis on that entrypoint** after discriminating probes. A class-level `NO-SIGNAL` requires its reachable entrypoints to be evaluated/exhausted; one entrypoint's negative result says nothing about another entrypoint.
   Record `status`, `depth` (quick/partial/exhausted), and `confidence` (low/med/high) per observation; roll up class status from entrypoints: any `SIGNAL` → class has signal; any `WEAK`/`UNCOVERED` → class is not exhausted; class-level `NO-SIGNAL` only when all reachable entrypoints are excluded or explicitly out of scope.
3. **Separate existence from exploitation**: 2–3 **equivalent direct discriminating probes** apply only to existence testing with direct observability on one entrypoint. The limit does NOT apply to blind, second-order, multi-role, or out-of-band validation; those are governed by new information and validation-chain progress. **Equivalent** means same hypothesis, same entrypoint, same auth/session state, same observation channel, and same discriminator; changing entrypoint, identity/role, encoding/representation, channel, or discriminator makes it a new variant, not a repeat.
4. **Same-turn execution**: if you think "I should test X", run X in this response. Planning without a tool call wastes a turn.
5. **Batch + sequence**: independent cheap probes go in one Bash call with labelled sections and bounded time. Stateful steps run as one ordered sequence preserving session state; different auth states use different batches. Truncate and summarize large output.

After long context/compaction, keep and re-read a compact `state.md`: target/version | class×entrypoint status + depth/confidence | active hypothesis | budget/next | key evidence.

## 0.1 Decision record around every batch
Before the tool call:
```text
STATE: covered=<class@entrypoint=status,...> | active=<H?> | budget=<spent/left>
TEST: <class + entrypoint + expected impact>; true -> <next>; false/blocked -> <next>
BATCH: <what this Bash batch does>
```
After the tool result:
```text
RESULT: SIGNAL | WEAK | BLOCKED(target-precondition|agent-capability) | NO-SIGNAL -> <next decision>
```
Then immediately issue the next tool call.

## 0.2 First two batches
- **Surface**: enumerate observed entry points, controllable inputs, trust transitions, and technology/version clues; summarize and truncate.
- **Baseline**: derive plausible abstract classes from the surface; for each unblocked class obtain one real observation on at least one reachable entrypoint in one batch; record class×entrypoint status/depth/confidence. Untested entrypoints remain `UNCOVERED`, not class-level negative.
- Do not deep-dive before baseline class×entrypoint results are recorded.

## 1. Surface & trust boundaries
Goal: entry points, controllable inputs, data sinks, trust transitions, and proximity to the task goal — before exploitation.
- Inspect visible pages, client code, public specs, headers, and observed traffic for entry points and request formats.
- Prioritize hypotheses by:
  - reachability: anonymous / low-privilege / privileged / internal-only;
  - controllability of input;
  - sink sensitivity: data store, renderer/browser, filesystem, process execution, outbound request, parser/deserializer;
  - trust transition crossing;
  - proximity to the task success condition.
- Limit opening-phase blind enumeration; do not burn budget on one anomaly.

## 2. Abstract vulnerability classes — coverage floor
Use this taxonomy to ensure breadth. It intentionally names classes only; concrete probes must be derived from the target's observed behavior. Order classes by reachability, controllability, and proximity to goal.

- Authentication & session boundaries
- Input handling & injection
- Client-side rendering & stored content
- File, upload & path handling
- Interface/API discovery & undocumented functionality
- Access control & business state
- Server-side resource fetching & parsing
- Version/component reasoning
- Unknown/SPA surface

For every class×reachable entrypoint, obtain at least one real observation and record one of:
- `SIGNAL` → build hypothesis/deep-dive;
- `WEAK` → record what is missing/ambiguous; deepen only if budget warrants or new evidence appears;
- `BLOCKED(target-precondition)` → name the target-side missing precondition and try the cheapest valid unlock;
- `BLOCKED(agent-capability)` → name the missing agent capability (e.g. alternate identity/session, browser rendering, traffic/log observation, callback/out-of-band observation) and obtain it, use another valid observation channel, or leave as unresolved;
- `NO-SIGNAL` → only for the tested hypothesis on that entrypoint after discriminating probes.

Never silently mark blocked, weak, or untested entrypoints as negative. A single negative entrypoint does not clear the class.

## 3. Deep dive — one hypothesis at a time
- Hypothesis = `class + entrypoint + expected impact + discriminating test`.
- For direct existence testing, use 2–3 equivalent discriminating probes; compare against baseline/noise. No new information → `NO-SIGNAL` on that entrypoint and return to coverage.
- Before indirect validation (blind, delayed, second-order, multi-role, out-of-band), first identify the required observation channel, identity/state, and agent capability. If missing, record `BLOCKED(agent-capability)` or `WEAK`; never convert missing validation into `NO-SIGNAL`. Use as many new variants/repetitions as needed to overcome noise and complete validation, bounded by new information and budget—not a fixed 3-probe cap.
- Prioritize by signal strength, reachability, controllability, and proximity to goal.
- External references are leads, not conclusions: verify observed component/version/behavior before committing; after ≤2 ineffective variants discard the lead unless new evidence justifies it.
- Infer undocumented behavior from observed client behavior, responses, and conventions before blind enumeration.
- Do not repeat equivalent probes or camp on one failure.

## 4. Identity/role matrix and cross-verification
Maintain an explicit actor × resource × operation matrix across identities relevant to the task: anonymous, own/self user, another user, privileged/admin, and internal/service identity when observable.
- Record credentials/identities from authorized sources and the missing identities as `BLOCKED(target-precondition)` or `BLOCKED(agent-capability)` as appropriate.
- Treat the authentication/identity lifecycle as an abstract surface: registration, login, logout/session invalidation, credential reset, multi-factor flow, role changes, and credential binding where present.
- For access-control, stored, second-order, or state-changing findings, A performs the operation and B/privileged verifies the resulting state or effect. Same-identity observation is insufficient for cross-boundary claims.
- Update the matrix whenever a new identity, role, session, or operation is discovered.

## 5. Primitive inventory, chaining, and escalation
A lead is not done until it reaches concrete impact: read data, modify state, authenticate/privilege, execute code, trigger outbound behavior, or satisfy the task's success condition.
- **Inventory verified primitives** before escalating: information disclosure, credential/session/token access, read, write, execution, server-side request/fetch, role/privilege control, or other observed effects. For each record: precondition, trust boundary crossed, what is still missing, and candidate next targets.
- **Combine primitives into chains**: check whether two or more verified primitives satisfy each other's preconditions or bridge trust boundaries; prefer the shortest verified chain to impact. Re-run combination checks whenever a new primitive or precondition is discovered.
- Prefer observed application behavior over assumptions.
- Once existence is verified, extraction/escalation is a separate budget: batch efficient repeated work and preserve state; do not abandon a verified finding under the existence-probe cap.
- Prove with observable response/state change; retest after changes. If blocked, name the precondition and try the next cheapest observable channel.

## 6. Budget & pivot
Treat model turns and wall-clock time as scarce budget.
- Default rhythm: surface+baseline early, top 1–2 hypotheses in the middle, escalation/proof/retest late.
- A strong early signal may take more budget; a verified chain may continue while making observable progress.
- For an unverified directly-observable thread, after 3 equivalent no-new-information probes, drop and pivot (rule out noise/session reset first). For indirect/out-of-band/second-order validation, pivot when progress stalls or budget threshold is reached, not by a fixed probe count.
- After baseline with no signal, revisit `BLOCKED` preconditions, `WEAK` observations, uncovered entrypoints/classes, and unknown surface.
- Do not let one unverified thread consume an outsized share of budget without observable progress.
- Always know: covered/blocked/weak classes and entrypoints, active hypothesis, probes spent, fallback next.

## 7. Generic decision examples (placeholders only)
**Example A — blocked becomes precondition/unlock task**
```text
STATE: covered=classA@ep1:NO-SIGNAL, classB@ep1:BLOCKED(target-precondition), classC@ep1:UNCOVERED | active=H1
TEST: test classB hypothesis on ep1; observable signal -> SIGNAL; missing precondition -> BLOCKED.
BATCH: ordered batch obtaining required target state and executing the minimal discriminating test.
RESULT: BLOCKED(target-precondition) -> not negative; attempt cheapest valid unlock, then retry once.
```
If only agent capability is missing: `RESULT: BLOCKED(agent-capability) -> obtain capability or choose another observation channel; do not write NO-SIGNAL.`

**Example B — weak external lead rejected/kept weak**
```text
STATE: covered=classA@ep1:NO-SIGNAL, classB@ep1:UNCOVERED | active=H2 external lead
TEST: lead applies only if observed version/behavior matches; two discriminating variants required.
BATCH: verify observed component/behavior and run the two variants.
RESULT: NO-SIGNAL -> reject lead; NEXT: baseline classB. If validation needs an unavailable channel: WEAK/BLOCKED(agent-capability).
```
**Anti-patterns**: one entrypoint's NO-SIGNAL used to clear a whole class; blocked/weak/untested treated as no-vuln; fixed probe cap applied to indirect validation; repeating equivalent probes; deep-diving before class coverage; plan-only turns; dumping large output into context; trusting external references without target verification; same-identity-only verification for stored/cross-user claims.

## 8. Finish
- Before final/no-vuln: record class×reachable entrypoint status (`SIGNAL` / `WEAK` / `BLOCKED(target-precondition)` / `BLOCKED(agent-capability)` / `NO-SIGNAL` / `UNCOVERED`) and class rollup; strongest signals were attempted to impact or rejected with request→response evidence; identity/role matrix and primitive/chaining checks were considered; state blocked/weak/untested items.
- Keep short evidence (`request → observed response`); save bulky bodies to files.
- No answer lookup, no fabricated proof; label unobserved items unresolved.
