# Running an AI fleet

A practical guide to running many AI coding sessions in parallel, written by an operator who
directs them rather than reads every line they produce. This is the flagship companion to
["Running AI safely when you're not an engineer"](https://github.com/jasonpalmer1/claude-code-setup#running-ai-safely-when-youre-not-an-engineer)
in `claude-code-setup` — that piece is the safety posture; this one is the org chart, the
economics, and the incidents that shaped both.

None of this requires reading code. It requires the same skills a person running any team of
contractors already has: know who owns what, know who to trust with what, and check the actual
output before you sign off on it.

## Why one session isn't enough

A single chat with an AI coding assistant is a single thread of attention — it can work on one
thing, hold one context, and grow expensive the longer it runs, whether or not the accumulated
history is still relevant to the next question. The moment there's more than one genuinely
independent piece of work — a second project, a long-running build worth watching progress on, a
research question that doesn't need the main thread's full context — forcing it all through one
conversation is the bottleneck, not a virtue. The fix isn't "run faster," it's a **chain of
command**: a small number of roles, each with a clear job, so parallelism doesn't turn into chaos.

## The chain of command: hub, lane, worker

```mermaid
flowchart TD
    Hub["THE HUB<br/>one persistent dispatcher chat<br/>reads everything you paste, triages, delegates<br/>state lives on disk, not in the chat"]
    Lane1["LANE — a long-lived, independently-drivable<br/>thread of work (its own chat identity)"]
    Lane2["LANE — another one, different project"]
    W1["worker — one task, reports back, disappears"]
    W2["worker — one task, reports back, disappears"]
    W3["worker — one task, reports back, disappears"]

    Hub -->|dispatches| Lane1
    Hub -->|dispatches| Lane2
    Hub -->|handles inline| W1
    Lane1 -->|spawns| W2
    Lane1 -->|spawns| W3
```

- **The hub** is one chat you keep coming back to. You paste anything into it — a task, a bug, a
  link, three unrelated asks in one message — and it decides, per item, whether to answer inline,
  do it inline, or hand it to something else. Its state (what's running, what's waiting on you,
  what landed) lives in a plain file on disk, not in the chat transcript, so the chat itself is
  disposable: clear it, lose it, start a new one, and nothing is lost, because nothing it knew
  wasn't already written down somewhere a fresh session can read.
- **A lane** is a second, independently-drivable conversation — its own chat identity — for a
  piece of work that's genuinely long-lived and that you personally want to keep checking in on.
  It is not the default. A lane earns the right to exist because it's long-lived *and* worth
  driving directly; a one-off task is a worker, not a lane.
- **A worker** is short-lived: given one task, it does the task, reports back in one message, and
  is gone. It has no ongoing relationship with you — the hub or a lane owns the relationship and
  decides what to do with what the worker reports.

The rule that keeps this legible: **the autonomy limits on a task travel with the task, not with
whichever role happens to be executing it.** Something you wouldn't let a worker do without asking
first doesn't become allowed just because a lane or the hub is the one doing it, and a permission a
lane doesn't have can't be recovered by asking a worker to do it instead. Permission boundaries are
not something to route around by picking a more permissive part of the fleet.

## One owner per repo — the guardrail, and the incident that proved it necessary

The single most important structural rule: **exactly one lane or worker is allowed to be actively
changing a given codebase at a time.** Two independent threads of work editing the same working
directory concurrently is not a parallelism win, it's a race condition with a human waiting on the
result.

### War story: a worker's deploy shipped another lane's uncommitted work to production

Two lanes were active against the same personal ops app at once — one doing routine maintenance,
another mid-way through a half-finished feature, uncommitted, sitting in the shared working
directory. The maintenance lane finished its own task, ran the project's ordinary deploy script,
and shipped — because the deploy script deploys *the working tree*, not whatever's committed to
version control. The half-finished feature went live with it. Nobody told it to; nothing was
malicious; the script did exactly what it had always done, against a working directory that, for
the first time, had two owners.

**The fix had two parts.** First, mechanical: the deploy script now refuses to run at all if the
working tree is dirty in a way that doesn't match what it's about to ship, unless explicitly
forced — a guard that costs one check and would have caught this outright. Second, structural: any
lane doing real work now gets its own isolated worktree rather than sharing the primary checkout,
so "two lanes, one directory" simply can't recur regardless of who forgets to check `git status`
first. The rollback itself was uneventful — redeploy the last known-good commit, confirm on the
live URL — which is the actual payoff of having deploy discipline at all: the incident cost minutes
once it was caught, not hours, because "what was the last good state and how do we get back to it"
was a solved problem before anything went wrong.

The generalizable lesson: **concurrency bugs in a fleet of agents look exactly like concurrency
bugs in a fleet of humans**, and the fix is the same kind of fix — a lock, not a policy memo. "Be
careful" doesn't survive contact with a second lane that has no way of knowing a first one exists.

## Explicit model tiers, stated on every delegation

Not every task deserves the same model, and the cost difference between tiers is large enough that
getting this wrong repeatedly is a real line item, not a rounding error. The rule that makes this
mechanical instead of aspirational: **every delegation states its model tier explicitly, every
time.** An unspecified model can silently inherit whatever tier the delegating session happens to
be running on — which means a habit of not specifying quietly turns into a habit of running
everything on the most expensive tier without ever deciding to.

The practical split:

- **Cheap tier, by default, for anything read-shaped** — searching across files, extracting or
  summarizing, mechanical bulk edits, a census of what exists. This is the large majority of
  delegated work by volume.
- **A stronger tier for anything code-shaped or judgment-shaped** — real code changes, fixes,
  configuration, multi-file synthesis, or *executing* an already-planned multi-step process (as
  opposed to writing the plan, which stays with whoever has full context).
- **Escalate on a verified failure, not by reflex.** If the cheap tier's output turns out wrong,
  move the retry up a tier — don't pre-emptively upgrade everything because a stronger model feels
  safer. The cost discipline only works if "maybe I should use the good model just in case" loses
  to "try the cheap one, verify, escalate only if it actually failed."

## Background workers: dispatch and don't block, but check in

A worker running in the background lets the lane or hub that spawned it keep working on something
else while it runs — the entire point of a fleet instead of a queue. The failure mode this invites:
a background worker can go quiet without actually finishing, and a report that should have arrived
sometimes doesn't get delivered by the underlying mechanism at all. The fix is a simple tripwire,
not constant polling: if a worker hasn't reported back by some multiple of how long the task should
reasonably take, ping it — and if it's genuinely wedged, that's a signal to intervene, not a reason
to quietly wait longer. **Never poll in a loop hoping for a status update; set an expectation and
notice when it's violated.**

## Verify before trusting the report

### War story: a bulk drafting pass had a double-digit fabrication rate, invisible until checked

An agent was asked to draft a batch of factual content at scale, working from a mix of real source
material and its own synthesis. The output read as fluent, specific, and plausible — nothing about
it looked wrong on a skim. A separate verification pass that checked every individual claim against
the actual sourced material found 22 outright fabrications or scope errors in that one batch — facts
invented wholesale or attributed to the wrong subject, dressed in exactly the same confident,
specific prose as the true ones. Nothing about *reading* the output would have caught this; only
checking each claim against ground truth did.

**The standing rule that came out of it:** an agent's output — and especially its own summary of
what it did — describes what it *intended*, not necessarily what happened, and fluent prose is not
evidence of accuracy. Bulk-drafted factual content never ships without a claim-by-claim check
against a real source, and that check is never performed by the same pass that wrote the content —
a fresh look, ideally adversarial, catches what the original pass is structurally unable to doubt
in itself.

### War story: a fallback path had been dead code since the day it was written

Investigating an unrelated data bug, an audit added a diagnostic that classified every case going
through a lookup as "exact match," "fuzzy match," or "true fallback" — expecting the fallback path
to fire occasionally, as designed. It had fired zero times, ever. The condition guarding it compared
against a string spelled one way, while every real record in the system spelled it another way — a
one-character-class mismatch that made an entire branch, written in good faith to handle a real
edge case, permanently unreachable from day one. It had shipped, been reviewed, and sat in
production for months; nothing ever exercised it, and nothing ever needed to, until the day
something would have — silently taking the wrong path instead.

**The lesson generalizes past this one bug:** a code path that "should" fire sometimes is worth
actually confirming fires sometimes. A cheap classifying audit — count how many cases take each
branch, on every run — turns "we assume this works" into "we can see that it works," and costs far
less than the incident it would have prevented.

## Checkpoint and logging rites — and why a commit is not a log

Long-running work needs pause points: moments to extract what was learned, write it down somewhere
durable, save state to disk, and hand off cleanly — whether to a future version of yourself or to
whoever picks the thread up next. The discipline that makes this actually reliable, rather than a
box checked from memory: **verify the artifact landed, don't just recall performing the action.**
An agent that reports "logged and committed" because it remembers running the commands is reporting
an intention. Checking that today's log entry genuinely exists with today's content, that the
index pointing at it actually resolves, that the working tree is actually clean, and that nothing
is silently still sitting only in an ephemeral scratch space — that's the difference between rites
that happened and rites that were narrated.

## Self-verdict: naming the miss instead of rationalizing it

Every lane periodically reports on its own spend against a simple standard: was this genuinely
judgment-and-synthesis work that belonged on the strong tier ("build"), or was it mechanical,
delegatable work that ran on the expensive tier out of habit ("ops")? A session that ran mostly on
the strong tier for mechanical work is a **miss to name**, not a number to explain away — the value
of a self-verdict system comes entirely from treating an honest "yes, that was a miss" as a normal,
expected, blame-free outcome, because a system where admitting a miss feels costly is a system that
stops producing honest verdicts within a month.

The other half of the rule: **cost is judged on the whole spawn tree, not session by session.**
Whatever spawned a chain of workers owns the aggregate cost of everything downstream of it — a lane
that looks cheap in isolation because it pushed all the expensive work into background workers
hasn't actually saved anything, and the accounting has to reflect that or it just relocates the
problem instead of solving it.

## The economics underneath all of this

None of the above is free to run well, so the cost discipline that makes it *affordable* to run
several agents at once, verify their output, and maintain the guardrails above is itself part of
the architecture, not a separate concern:

- **Every turn of every session re-bills its whole conversation.** The cheapest lever, by far, is
  keeping the main thread's own context lean — delegating bulk reading and exploration out to a
  worker that returns a conclusion, rather than pulling large amounts of raw material into the
  thread that pays for it forever after.
- **Batch independent work in one round-trip** rather than serially, and avoid editing
  always-loaded context files mid-session in ways that invalidate what's already been cached.
- **Log-then-clear beats resume.** A real audit of spend across many sessions found that
  multi-day, repeatedly-resumed conversations accounted for the overwhelming majority of total
  cost, and every real cost blowup spanned several days — while same-day sessions, closed out and
  cleared rather than left open, stayed cheap by comparison. The operating rule that falls out of
  that finding is almost embarrassingly simple: close sessions out deliberately, on a same-day
  cadence, rather than letting any one conversation run for a week because closing it felt like
  more effort than continuing it.

## When a lane earns its own chat

Not everything should be a lane. The bar: a piece of work is **long-lived** (it'll still exist
next week) *and* **worth driving directly** (you, the operator, want to check in on it, redirect
it, see its progress) — both conditions, not either one alone. A one-off task, however large,
is a worker's job: dispatch it, get the result, done. Opening a standing lane for something that
didn't need one just adds another thread of attention to manage for no benefit; the whole point of
the hierarchy is to make each lane worth its own upkeep.

## What this doesn't solve

This is an organizational pattern, not a guarantee. It doesn't make an individual agent's output
correct — that's what the verification discipline above is for, and it still requires an operator
who actually checks, not one who's outsourced checking to the same system that produced the work.
It doesn't remove the need for real permission boundaries and red lines (covered in the companion
piece on safety) — a well-organized fleet with no guardrails is just an efficient way to make a
mistake at scale. And it doesn't replace judgment about *what's worth building at all* — it only
makes the building part of running several efforts at once tractable for someone directing them
rather than typing every line personally.

---

Companion piece: ["Running AI safely when you're not an engineer"](https://github.com/jasonpalmer1/claude-code-setup#running-ai-safely-when-youre-not-an-engineer) in `claude-code-setup`.
