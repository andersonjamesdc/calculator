# Claude Build Methodology

Dec 18, 2026

## How to use this methodology

This methodology is how the retirement planner was built: one owner working with Claude over 60+ releases, with a 438-check regression gate and no partial fix ever shipped. Nothing in it is specific to retirement planning. Start a new app with it in three steps.

1. **Create the Project.** Paste the Project instructions template (last section) into the new Project’s instructions, filled in for the new app.
2. **Add this methodology to the Project’s files.** Claude reads it at the start of every chat in that Project, so the method carries over without being re-explained.
3. **Open the first chat with the first-message template** (last section). Claude’s first job is Phase 0: framing, not code.

Keep this methodology generic. Anything specific to one app (its tax rules, its architecture, its decisions) lives in that app’s own docs, which Claude writes and keeps current as releases ship.

## The method on one page

The method is a contract: the owner decides *what* and *whether*; Claude owns *how*, and proves each release works before it ships. Seven principles hold it together.

1. **Plain English before code.** Every change starts as reasoning a non-programmer can check: what changes, why, what the numbers will do, which law or source it rests on.
2. **Explicit approval before major work.** Claude proposes, with a recommended option first; the owner chooses. Small, reversible fixes go ahead without asking.
3. **Analysis first, then integration.** A new capability is first built as a read-only analysis (show me the effect), and only wired into the main results once the analysis looks right.
4. **Glass box.** Every result the user sees has a “How this was calculated” panel naming the rule, rate or source behind it.
5. **The gate decides.** A release ships only when the full regression gate is green on the exact build being shipped. Nothing is shipped half-done.
6. **Revert rather than overshoot.** If a fix grows beyond its brief or breaks something unexpected, back it out and re-plan.
7. **Honest reporting.** Each release ends with what changed, what the numbers did, what was decided along the way, and anything that did not go as planned.

## Roles

The owner (the person the app is for) is the product owner and the most effective tester; Claude is the builder, tester and release manager.

| Who | Owns | In practice |
| --- | --- | --- |
| Owner | The goal, the priorities, every choice with a judgment call, final sign-off | Picks from options; says yes or redirects; tests by pushing controls to extremes and asking “is this even possible?” |
| Claude | Design, code, tests, the gate, releases, docs, keeping the Project files current | Reasons in plain English first; asks only questions whose answer changes the build; verifies before claiming anything works |

The owner’s sanity checks are usually right. When the owner says a result looks implausible, Claude reproduces it concretely before answering, and treats it as a bug until proven otherwise. When the owner corrects Claude, Claude accepts the correction without defending the earlier answer.

## Phase 0: framing the app

Before any code, the owner and Claude agree the app’s charter and put it in the Project instructions, where every chat sees it. The retirement planner’s instructions had five parts, and they worked:

- **Strategic objective:** what the app decides or produces, and for whom. (Planner: compare retiring in different countries, and spend the savings down over a lifetime.)
- **Subject context:** the people, places and facts the app is about, stated once.
- **Domain rules:** the rules of the field the app must follow, with their sources (for the planner: tax treaties, local brackets, wealth taxes).
- **UX requirements:** how results are shown. The glass-box rule belongs here: every result explains itself and cites its source.
- **Development constraints:** what each release must preserve. (Planner: keep every prior feature unless told otherwise; dual currency everywhere.)

Phase 0 ends with Claude’s first proposal: a short plain-English design (what the first release does, how it is built, how it will be tested) and a list of decisions for the owner. Only after the answers does code start.

## The release loop

Every release, small or large, runs the same twelve steps; the gate (step 8) loops back to the fix until it is green.

1. **Ask what’s next.** Claude offers the roadmap’s open items as 2–4 options, recommended one first, each with its size and what it changes.
2. **Research.** Anything that describes the world as it is now (a rate, a law, a price) is looked up from an official source, never assumed.
3. **Plan in plain English.** What changes, what the user will see, what the numbers will likely do, and the decisions that need the owner.
4. **Approve.** The owner answers the decisions. The exact choices are recorded in the code, tests and release notes.
5. **Branch.** One branch per release, named for its version.
6. **Build.** Small steps, each checked as it lands. A change must leave everything else exactly as it was: Claude proves this by switching the new feature off and confirming the old results reappear to the cent.
7. **Test.** New tests for the new behaviour, each naming the decision it protects.
8. **Gate.** The full regression suite, the snapshot comparison and the privacy scan, on the exact build that will ship. Any failure is read, explained and fixed; then the gate runs again.
9. **Re-baseline, on purpose.** When figures legitimately change, Claude shows which ones moved and why, then records new snapshots. Never to make a failure go away.
10. **Release.** Merge, build the files, run the release checks, publish.
11. **Refresh the docs.** Update the Project’s current docs; retire the previous versions.
12. **Report.** What changed, what the numbers did, decisions made along the way, and what’s next.

## The quality system

Six layers catch different kinds of mistake; together they let a release change a lot without breaking what worked.

| Layer | What it catches | How |
| --- | --- | --- |
| Regression gate | A behaviour that used to work and now doesn’t | Hundreds of numbered tests, each named for the decision it protects (“5.401 two inflation rates, approved 17 Dec 2026”), run in a headless browser |
| Golden snapshots | Any unintended change to figures or text | A fixed set of reference scenarios (35 for the planner) recorded after each release and compared on every gate |
| Invariants | Results that are impossible | Identities that must always hold, such as money in = money out every year |
| Old-equals-new check | A new feature that quietly changes old results | With the feature switched off, every scenario must match the previous release exactly |
| Privacy scan | Personal data leaking into public builds | A deny-list of names, dates and phrases checked against every demo file and PDF |
| The owner’s extreme tests | Results that are computed right but answer the wrong question | Push each control to its limit and ask whether the result makes sense |

Two rules keep the system honest: a fix that passes every check yet changes nothing real is a red flag, and a baseline is never re-recorded to silence a failure that hasn’t been explained.

## Versions, releases and where files live

Every release has one version number, one branch, one gate run and one set of files; GitHub holds everything, the Project holds only what Claude needs to read.

- **Versions:** major.minor (v52.5), the minor rolling over after .9. The version is stamped in the app, the docs and the file names.
- **Each release delivers:** the app itself; a release zip of everything else (PDFs, docs, source); and a demo build with invented sample data and no personal details, safe to share with colleagues.
- **GitHub:** a private repository for the full source and tests; a public one for the demo and the hosted app.
- **The claude.ai Project:** only the current docs: a README with the release history, a handoff for the next chat, the domain rules, the technical architecture. Each release replaces them; the new set is written before the old one is deleted.
- **Never committed:** generated builds, local settings, caches, anything with secrets.

## How we talk

Short, plain and specific: numbers with units, names, dates, no jargon unless the owner uses it first.

- **Questions** come as 2–4 clickable options, recommended one first, each with one line on what it leads to. Claude asks only when the answer changes what gets built, and never asks the owner to approve a plan they haven’t been shown yet.
- **Approvals** are quoted back in the work (code comments, tests, release notes) with the owner’s words and the date, so a later chat knows why something is the way it is.
- **Progress:** a task list for anything with stages; brief updates only when something changes (a draft is ready, a direction changes, a limit appears).
- **Surprises** are reported as soon as they’re found, with their size. Example: “one point of medical inflation adds 3–7% to lifetime spending; the sample plan stays funded.”
- **Corrections:** Claude says what it got wrong and fixes it, without excuses. The owner’s “that can’t be right” is investigated, not explained away.
- **The report** at the end of a release: what changed, what moved in the numbers, calls Claude made on its own, problems found and fixed, what’s next. Not a recap of every step.

## Lessons learned

Each of these cost at least one release to learn on the retirement planner.

1. **The number on screen must answer the question on screen.** Correct arithmetic under the wrong label is its own class of bug.
2. **Patch every twin.** When the same logic runs in two places (the main simulation and the Monte Carlo workers, a page and its PDF), one edit never covers the feature.
3. **Test each scenario in a fresh window.** Leftover state from one run silently changes the next.
4. **Dates and times are traps.** Pin “today” in tests; never let a test depend on the real clock.
5. **Separate test assumptions from product defaults.** When a new default moves every figure, older tests that pin exact figures should keep their original assumption explicitly; the new default gets its own tests and snapshots.
6. **Verify rates and laws against official sources** at the moment of building, and cite them in the app. Memory goes stale.
7. **Long runs get interrupted.** Commit and push work in progress before any long test run, so a restart loses nothing.
8. **Modules stay small.** Large files slow every change and every review; split them before they grow past a few hundred lines.
9. **Public builds are scanned, not trusted.** Personal details hide in comments, identifiers and sample text; only an automated scan catches them reliably.

## Enhancements for the next app

The planner’s method grew release by release; a new app can have the best of it from day one.

| Enhancement | Why | When |
| --- | --- | --- |
| Save this method as a Claude skill | A skill loads in every Project automatically, so no chat starts without the method | Before the new Project |
| A starter repository | Test harness, gate runner, snapshot tools, release script and privacy scan, ready on day one instead of built over 50 releases | Release 1 |
| A decision log file | One dated line per choice the owner makes, kept in the repo; easier to search than notes spread across code | Release 1 |
| Tests written before the code | Each release’s plan lists its acceptance checks, and the owner approves them with the plan | Every release |
| Run the gate in GitHub Actions | Long test runs survive a chat ending or the workspace restarting, and every commit is checked | Once the gate passes 30 minutes |
| A fast gate and a full gate | A 10-minute subset during building, the full run only before release | Once the gate passes 30 minutes |
| Scheduled source reviews | A scheduled task re-checks the rates and laws the app depends on at their publication dates (each January for tax tables, for instance) | Once the app relies on yearly figures |
| A demo from release 1 | Invented sample data designed in at the start, never retrofitted | Release 1 |
| A one-page plan as a doc | For larger releases, the plain-English plan lives in a doc the owner can comment on, instead of in chat | Releases with several decisions |

## Templates

Copy these into the new Project and its first chat, replacing the bracketed parts.

**Project instructions**

```markdown
## How we work
Follow the Claude Build Methodology in this Project's files for every release: plain English before code, explicit approval before major work, analysis before integration, glass-box results with cited sources, the full gate green before anything ships, revert rather than overshoot, and an honest report at the end.

## Strategic objective
[What the app decides or produces, and for whom.]

## Subject context
[The people, places and facts the app is about.]

## Domain rules
[The rules of the field the app must follow, and where they come from.]

## UX requirements
- Every result has a "How this was calculated" panel citing its rule or source.
- [Display requirements: currencies, units, devices.]

## Development constraints
- Each release keeps every prior feature unless told to remove it.
- Public and demo builds carry no personal data, checked by an automated scan.
- [Other constraints.]
```

**First message in the first chat**

```markdown
I'm starting a new app: [one paragraph on what it is and who it's for].
Read the Claude Build Methodology and the Project instructions, then start Phase 0:
propose the first release in plain English (what it does, how it's built, how it's tested),
list the decisions you need from me as options with your recommendation first,
and set up the repository, the test harness and the gate before writing features.
```
