<!--
SKELETON ONLY: structure + prompts for Gilad to fill in with his own words.
Working draft path: move to posts/YYYY/MM/DD/Why_Test_Kit_Was_Built.md right before the final pandoc render & publish.
Series: Post 1 of 3. Post 2 = inside /spec-to-ship (Mermaid sequence-diagram specs + harness). Post 3 = deliverables, /grill-deliverable, orchestration + "mission brain".
-->

# [Title TBD: e.g. "Why test-kit was built"]

## Intro / personal catch-up

- [ ] Long hiatus since the last post (Estimations, June 2024)
- [ ] Doubts about blogging in today's era of massive AI-generated slop content
- [ ] Update: love Scala, but the market had its say; in the past ~2 years switched to other languages, mainly Node.js / TypeScript
- [ ] Tease: that Scala background comes back later (Akka/Pekko stream-test-kit inspiration)

## The problem: AI slop code and the broken testing pyramid

- [ ] Slop code became a real issue; needed strong guarantees on whatever we shipped
- [ ] "Slop looks right": code (and its tests) can look plausible while doing the wrong thing
- [ ] The intent gap: when nobody reads every line of every diff, how do we know intent survived into what ships?
- [ ] Classic testing pyramid (lots of unit tests, enough integration tests, a handful of e2e happy paths) no longer holds
  - [ ] Why: when AI writes both the code and the tests, it will write and test for the wrong thing
- [ ] Intent is easier to reason about in isolation, at the boundary of encapsulated components
- [ ] Conclusion / need: a way to SPEC + test properly at the component level

## Probe-driven black-box component testing

Source: component testing slides, https://docs.google.com/presentation/d/1lweerpmM9owiQNuImpmT9ROU4zRlym_jIdzbVkLJ-JQ/edit (made at previous company to explain what we need and why)

### What is component testing? (slide 1)

- [ ] Drive input boundaries: test the complete component through all its input boundaries
- [ ] Assert expected outputs: outputs at application boundaries, events, and errors
- [ ] Focus on behavior, not internal method calls or structure
- [ ] Realistic & lightweight: more realistic than a unit test, lighter than end-to-end
- [TODO: embed/export slide diagrams? (slide 1: component with ports: Request, Response, Observe, Side Effects, Command Calls, Events, Downstream Calls, Message, Errors)]

### Internal vs. external component testing (slide 2)

- [ ] Internal: in-process, fakes at the application seam, fast feedback, semantic (high-level) tests, better at catching logical errors, runs in the regular fast lane, fake clock
- [ ] External: in a container, fakes at the wire/network level, slower but "real", infra-level tests, better at infra/environment issues, separate lane or part of e2e/integration
- [ ] Which one test-kit targets: internal
- [TODO: embed/export slide diagrams? (slide 2: single process / test logic boundary vs. testing container)]

### The Goldilocks boundary (slide 3)

- [ ] Internal component testing works best with clear boundary interfaces
- [ ] Too "thin": verbose tests dealing with low-level constructs; fragile tests breaking on transparent on-the-wire format changes
- [ ] Too "fat": seams hide meaningful business logic inside opaque adapters (parsing / caching / validating / ...)
- [TODO: embed/export slide diagrams? (slide 3)]

### {fake, probe} pairs (slides 4-5)

- [ ] A {fake, probe} pair is created together per boundary dependency
- [ ] The fake is injected into the app as the dependency implementation
- [ ] The probe is how the test observes & controls how the fake interacts with the program
- [ ] The test can answer, reject, or halt a pending call
- [ ] Assert on behavior observed from the call site or via probes
- [TODO: embed/export slide diagrams? (slides 4-5: APP / FAKE / PROBE / TEST with Pause / Advance)]

## Building @hochgi/test-kit

Source: https://github.com/hochgi/test-kit (docs/concepts.md has the mental model)

### Why build it

- [ ] Couldn't find anything like this in the open for TypeScript, so built one

### Scala / Akka / Pekko influence

- [ ] Heavily inspired by Akka / Pekko stream-test-kit:
  - https://doc.akka.io/libraries/akka-core/current/stream/stream-testkit.html
  - https://pekko.apache.org/docs/pekko/1.1/stream/stream-testkit.html
- [ ] Idea carried over: a component with injected leaf dependencies is like a runnable graph; replace sources and sinks with probes
- [ ] How the Scala background shaped the design (your take)

### Core mental model (keep to the "why", not an API catalog)

- [ ] Rig: owns the probes and shared clock for a test
- [ ] Adapter / probe pairs: app talks to adapters, tests talk to probes
- [ ] intercept (capture a pending call and decide its fate) vs. observe (see the call, don't capture) vs. none (assert a call did not happen)
- [ ] Controlling order, timing, timeouts, and failures: answer / reject / leave parked; advance the clock
- [ ] (Optional) one small code snippet to illustrate, not a tour of adapters

## Wrap-up / bridge to Post 2

- [ ] Testing alone isn't enough; a harness that uses it well was needed
- [ ] Next post: inside /spec-to-ship, and how test-kit enabled SPECs as Mermaid sequence diagrams covered by component tests
