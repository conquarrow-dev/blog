<!--
SKELETON ONLY: structure + prompts for Gilad to fill in with his own words.
No prose here on purpose. Working draft path: move to
posts/YYYY/MM/DD/<Title>.md right before the final pandoc render & publish.
Series: Post 2 of 3, the /spec-to-ship loop.
Post 1 (published 2026-12-26): Testing Pyramid Revisited for the AI Era;
or, Why I Built test-kit.
Post 3 (later): /grill-deliverable -> /spec-to-ship -> /babysit-pr,
orchestration + "mission brain".
Scope (Gilad, 2026-12-29): focus on the loop only, not the rest of the
Versatile talk (cost, seats, review panel, etc.).
Emphasis (Gilad, 2026-12-29): spec-author outputs SCENARIOS.md with Mermaid
sequence diagrams; test-author turns it into test-kit component tests.
-->

## Picking up from Post 1

- [ ] Callback to Post 1's closing cliffhanger: "test-kit is only a small cog in a bigger machine: the harness I use to keep AI-written code aligned with what I actually meant. In the next post, we'll look at that harness."
- [ ] One line on what this post covers: the /spec-to-ship loop (and what it deliberately leaves out)
- [ ] Link back: [Post 1](https://blog.hochgi.com/2026/12/testing-pyramid-revisited-for-ai-era-or.html)

## Slop, and the intent gap

Source: your own notes moved out of Post 1, `Post_2_slop_and_intent_notes.md` (kept outside the repo, verbatim below as prompts).

> When we first started using AI to write code, it was simple. Write the function name, hit `tab`, and get the function body autocompleted. For a more complicated function, writing a comment describing what it does usually did the trick. But as time passed and coding agents became more capable, people started writing whole features with one-shot prompting. The agents happily wrote thousands of lines of code, tests, and infra, and the agent loop made sure the build stayed green and the build perceived as "good". Reviews became a bureaucratic rubber stamp, since no human could keep up with the code generation speed. And for a brief moment, we were happily living in that illusion.
>
> What a big fat lie it was.\
> There are no silver bullets!\
> We keep re-learning that lesson…
>
> As you might have guessed, slop started piling up. Agents started solving the wrong problems. We humans lost track of where we were, or where we were going. But what can we do if no one wants to write or read code anymore? Other means of intent alignment were needed.\
> Means such as: treat components as black boxes. Don't look inside. Assume that for a small enough, well-encapsulated component the agent will do decent work. Then try to tear it apart in tests at the seams.\
> I realized I'm looking for a good way to write black-box tests, or component tests[^footnote3].

- [ ] Slop code became a real issue; needed strong guarantees on whatever we shipped
- [ ] "Slop looks right": code (and its tests) can look plausible while doing the wrong thing
- [ ] The intent gap: when nobody reads every line of every diff, how do we know intent survived into what ships?
- [ ] Classic testing pyramid (lots of unit tests, enough integration tests, a handful of e2e happy paths) no longer holds
  - [ ] Why: when AI writes both the code and the tests, it will write and test for the wrong thing
- [ ] Intent is easier to reason about in isolation, at the boundary of encapsulated components
- [ ] Conclusion / need: a way to SPEC + test properly at the component level

[^footnote3]: And intent alignment—but I'm saving that part for the next post 😉

(From Post 1's notes. Post 1 footnote 3 promised "intent alignment" for the next post, so this is where that promise gets paid.)

- [ ] Bridge: Post 1 covered the testing half (component tests, probes). This post covers the intent-alignment half: the loop around the tests
- [ ] Optional echoes from the Versatile deck's motivation slides: Andrew Ng on "deciding what to build" becoming the bottleneck; Lahiri (Microsoft Research) on the "intent gap"; Matt Pocock, "bad code is the most expensive it's ever been"

## Where the loop came from: Uncle Bob

- [ ] Uncle Bob's point: "You can't tell an agent to be clean. You have to measure the cleanliness that they produce and have them correct failures of cleanliness." ([X, Jul 2026](https://x.com/unclebobmartin/status/2082501390182629747))
- [ ] His recipe: deterministic tools that constrain agents, "three threads of tests" (unit, Gherkin acceptance, QA), mutation tests, CRAP analysis, orchestrated through an agent harness with many agents each doing a different part ([X](https://x.com/unclebobmartin/status/2087181971390595298))
- [ ] [unclebob/swarm-forge](https://github.com/unclebob/swarm-forge): roles such as specifier -> coder -> refactorer -> architect, handing off committed work
- [ ] What you took from it, and what you changed (your take)
- [ ] [OPEN: confirm this is the Uncle Bob inspiration you meant]

## The Versatile 5-phase loop (the old shape)

Source: [How to AI in Versatile](https://hochgi.github.io/how-to-ai-in-versatile), slides 6-11 and `loop.mmd`. Loop parts only.

- [ ] What a harness is: Böckeler's "Agent = Model + Harness"; guides (feedforward) vs. sensors (feedback); phases 1-2 guide, phases 4-5 sense
- [ ] The five phases, old order:
  - [ ] 1 spec-author: Gherkin / EARS + mermaid; writes specs (`docs/spec/**.feature` + EARS)
  - [ ] 2 test-author: RED component + unit tests, one test per scenario; writes tests, interfaces, stubs
  - [ ] 3 coder: GREEN + typecheck + lint; writes production code
  - [ ] 4 reviewer (read-only): spec conformance + regression-dog; "correctness verdict"
  - [ ] 5 verifier (read-only): CRAP on patch + incremental Stryker; audits every Stryker disable by hand
- [ ] "Forward on artifacts, back on findings": kick-backs route to the phase that caused them (spec hole -> spec-author; missing test or mutant -> test-author; bug or hotspot -> coder)
- [ ] Principle 1, the leash: constrain the agents, don't ask them nicely (compiler, linter + complexity budget, a test that was red first, a surviving mutant, audited suppressions)
- [ ] Principle 2, nobody grades their own homework: "We had it collapsed: phase 3 wrote the code *and* triaged its own mutation survivors"
- [ ] "It's just some markdown and JSON files": one command, five phase agents, shared skills, a model manifest; reviewer/verifier have no Edit/Write tools
- [ ] [ILLUSTRATION?: the five-phase loop diagram, old order (reviewer 4, verifier 5), redrawn in the isometric technical cutaway style of Post 1]

## The updated loop (current shape)

Source: test-kit harness at [`2b7c18b`](https://github.com/hochgi/test-kit/commit/2b7c18b3a98c5c14bc4d5c7a85be3a1d71c36e3f) ("refactor(harness): verify before review, and drop Cursor", 2026-12-29), [`.claude/skills/spec-to-ship/SKILL.md`](https://github.com/hochgi/test-kit/blob/main/.claude/skills/spec-to-ship/SKILL.md); same shape in [conquarrow #178](https://github.com/hochgi/conquarrow/commit/a435fb22aa91b6379e6e1178ad93f69eb6321889) (2026-12-28).

- [ ] The five phases, current order:
  - [ ] 1 SPEC, spec-author (main thread, may ask the user): packet/ticket -> spec; skill `write-spec`
  - [ ] 2 RED, test-author: one test per scenario + compiling stubs that fail meaningfully; skill `write-failing-tests`
  - [ ] 3 GREEN, coder: implement until green; format/lint/typecheck/build/test clean; skill `code-to-green`
  - [ ] 4 VERIFY, verifier (read-only, mechanical): gate + CRAP + mutation, exit codes only, no judgment; skill `verify-changes`
  - [ ] 5 REVIEW, reviewer (read-only): spec conformance, regressions, docs-match-code, and every verification escape the verifier listed; skill `review-changes`
  - [ ] Then: PR -> CI + review -> fix -> threads clean -> STOP; human merges; fold the spec delta -> archive
- [ ] What changed vs. Versatile: verify now runs before review (was review 4, verify 5)
- [ ] Why: the verifier is "a gate, not a judge"; the reviewer runs last, on the strongest effort, and "judges the escapes that made the gate pass"
- [ ] "Do not launch phase 5 until phase 4 has exited 0"
- [ ] Kick-backs from verify: survivors -> test-author (hand-apply, then kill or suppress with its invariant); check/CRAP -> coder; zero mutants -> orchestrator
- [ ] Kick-backs from review: must-fixes -> coder / test-author / spec-author, then verify again, then review again
- [ ] Context handed off "through artifacts, not chat history": spec (delta), red suite, diff, verifier report, review
- [ ] No human gates between phases; "Never trust a phase's self-report"
- [ ] Decision ladder: resolve yourself unless behaviour changes; source -> precedent -> what was requested -> ask; never ask about mechanism
- [ ] Per-phase models (`.harness/models.json`): spec-author Opus; test-author and coder Sonnet; verifier Haiku ("a strong model in that seat leans toward calling a failure acceptable"); reviewer Opus at xhigh
- [ ] [OPEN: "updated version (Sensi.AI / current shape)": is the public test-kit/conquarrow harness the shape to describe, or is there a Sensi-internal variant? Anything Sensi-specific that can be shared publicly?]
- [ ] [ILLUSTRATION?: the updated loop, verifier 4 -> reviewer 5, with kick-back arrows; isometric technical cutaway style, matching the old-loop illustration]

## Specs as Mermaid sequence diagrams: SCENARIOS.md

Source: conquarrow, where SCENARIOS.md lives: [`write-spec`](https://github.com/hochgi/conquarrow/blob/main/.claude/skills/write-spec/SKILL.md), [`spec-author`](https://github.com/hochgi/conquarrow/blob/main/.opencode/agent/spec-author.md), [AGENTS.md](https://github.com/hochgi/conquarrow/blob/main/AGENTS.md). (test-kit's own harness has no SCENARIOS.md: its spec-author writes a spec delta with a `## Flow` mermaid sequence diagram.)

- [ ] **Emphasis:** the spec-author outputs `SCENARIOS.md` with the Mermaid sequence diagrams
- [ ] When: "required when the packet is a communication protocol (HTTP, WebSocket, MCP, OAuth, or any request/response between processes)"
- [ ] One mermaid `sequenceDiagram` per flow
- [ ] Participants are "the doors and the leaf seams a test will probe, not internal functions"
- [ ] "An `alt`, `opt`, or `par` is another path of that exchange"
- [ ] Gherkin does not replace it: "a diagram path with no scenario is still a path the test-author must cover"
- [ ] Why sequence diagrams: message order, timing and failures between a component and its boundaries, exactly what probes can observe and control (callback to Post 1: order, timing, timeouts, failures)
- [ ] How test-kit unlocked this: probes make every boundary call observable and controllable, so each diagram path can become a deterministic component test
- [ ] Your emphasis (from chat): the spec-author outputs SCENARIOS.md with the mermaid sequence diagrams, which the test-author then uses to write the test-kit component tests according to those mermaid diagrams, exercising every `par`/`alt`/`opt`/... branch in its own pinned `it` test case

Source material, verbatim from [conquarrow `docs/spec/online-turn-flow/SCENARIOS.md`, diagram 2](https://github.com/hochgi/conquarrow/blob/main/docs/spec/online-turn-flow/SCENARIOS.md) (example only; swap for the one you prefer):

```mermaid
sequenceDiagram
  participant App
  participant Pages
  participant API
  App->>Pages: submitMoves([m1, m2])
  Pages->>API: POST moves m1 If-Match b
  alt 422
    API-->>Pages: 422
    Note over Pages: outcome illegal
  else 409 or 412
    API-->>Pages: 409 or 412
    Note over Pages: outcome stale
  else other status
    API-->>Pages: 5xx
    Note over Pages: outcome failed
  end
  Pages->>API: GET /games/g/n
  API-->>Pages: snapshot
  Pages->>API: GET /games/g/n/log?since=b
  API-->>Pages: window
  Note over Pages: queue or install, pending false
  Pages-->>App: outcome
```

- [ ] [ILLUSTRATION?: optional rendered version of a SCENARIOS.md diagram, or keep the Mermaid source as a code block (check Blogger rendering)]

## From diagram to test-kit component tests

Source: conquarrow [`test-author`](https://github.com/hochgi/conquarrow/blob/main/.opencode/agent/test-author.md), [`write-failing-tests`](https://github.com/hochgi/conquarrow/blob/main/.claude/skills/write-failing-tests/SKILL.md), [`review-changes`](https://github.com/hochgi/conquarrow/blob/main/.claude/skills/review-changes/SKILL.md).

- [ ] One `describe` per diagram, titled with the `##` heading
- [ ] One `it` per path: the main path, and every `alt`, `opt`, `par` (and timeout) fork
- [ ] "Two branches in one `it` is not covered"
- [ ] "Probe the leaf. The component keeps the rule."
- [ ] Assert the messages the diagram shows: order, method, path, and the visible outcome
- [ ] "A scripted fetch that calls the same functions is not that test"
- [ ] "Do not waive an `alt`, `opt`, or `par` because a Gherkin scenario already exists"
- [ ] Handoff reports `diagram -> branch -> it title` for each diagram path
- [ ] Review (phase 5) checks every SCENARIOS.md path; a missing branch is a must-fix back to test-author
- [ ] Callback to Post 1: fake clock and probes make timeout/race forks reproducible on demand ("flaky-test killer")

Source material, verbatim test titles from [conquarrow `packages/web/test/session-expired.scenarios.test.ts`](https://github.com/hochgi/conquarrow/blob/main/packages/web/test/session-expired.scenarios.test.ts), for diagram 3 "My games" of [`session-expired/SCENARIOS.md`](https://github.com/hochgi/conquarrow/blob/main/docs/spec/session-expired/SCENARIOS.md) (example only):

- `describe('SCENARIOS.md 3 — My games', () => {`
- `it('alt 200 with zero games is empty, not failed', async () => {`
- `it('alt 401 is session expired, not an empty library', async () => {`
- `it('alt 500 is load-failed, not session expired', async () => {`
- `it('alt unparsed 200 is load-failed, not an empty success', async () => {`
- `it('alt thrown fetch is load-failed and resolves', async () => {`

- [ ] [OPEN: show a full component test for one branch, or just the titles?]
- [ ] [ILLUSTRATION?: a SCENARIOS.md diagram with each fork wired to its own probed component test; isometric technical cutaway style]

## "Frontier models don't need harnesses"

- [ ] State the counter-argument fairly: newer models are better at long tasks, so why the ceremony?
- [ ] Your answer (prompts): slop "looks right" regardless of model; nobody reads the diff; the harness is what makes the model swappable ("A good harness makes the model interchangeable")
- [ ] Uncle Bob again: "You can't tell an agent to be clean. You have to measure..."
- [ ] Evidence you can share? (e.g. mutants or review findings the loop caught)
- [ ] Callback to Post 1 footnote 5 (the "no tests" hype)

## Summary

- [ ] Recap bullets: slop and intent gap -> Uncle Bob -> Versatile loop -> updated loop (verify before review) -> SCENARIOS.md diagrams -> one component test per fork
- [ ] Link to the harness in [hochgi/test-kit](https://github.com/hochgi/test-kit) (and conquarrow?)

## Bridge to Post 3

- [ ] Cliffhanger only: /spec-to-ship assumes a packet that is already specified; Post 3 covers what comes before (/grill-deliverable) and after (/babysit-pr), plus orchestration and the "mission brain"
