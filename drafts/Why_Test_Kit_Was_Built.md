Testing in the era of AI

## Catching up
I've been silent here for over two years. Perhaps because of the rise of AI[^footnote1]…\
Well, AI is just table stakes now. I'm writing my own words here, but you can bet this post is AI-assisted![^footnote2]

A lot has changed in those last couple of years. And I'm no exception. This blog is a testimony to my favorite language: Scala.\
I no longer code in Scala.\
As a matter of fact, I no longer code…

The AI does.

And AI can code in any language. I happen to work at a Node.js/TypeScript shop these days, so that's what my coding agent writes.

In this blog post, I'll share some insights I learned the hard way, and tell you about `@hochgi/test-kit`—an OSS project I built to help me get much better guardrails for agentic coding. This is the first standalone post in a planned 3-post series on how I work with AI nowadays, and why.

## Another testing lib? Really…?
No. `test-kit` is not just another testing lib. I actually looked for something that does what it does, and tried to avoid writing something like this on my own—but nothing like that exists yet. Before I tell you what it is, let's talk about what it tries to solve first.

When we first started using AI to write code, it was simple. Write the function name, hit `tab`, and get the function body autocompleted. For a more complicated function, writing a comment describing what it does usually did the trick. But as time passed and coding agents became more capable, people started writing whole features with one-shot prompting. The agents happily wrote thousands of lines of code, tests, and infra, and the agent loop made sure the build stayed green and the build perceived as "good". Reviews became a bureaucratic rubber stamp, since no human could keep up with the code generation speed. And for a brief moment, we were happily living in that illusion.

What a big fat lie it was.\
There are no silver bullets!\
We keep re-learning that lesson…

As you might have guessed, slop started piling up. Agents started solving the wrong problems. We humans lost track of where we were, or where we were going. But what can we do if no one wants to write or read code anymore? Other means of intent alignment were needed.\
Means such as: treat components as black boxes. Don't look inside. Assume that for a small enough, well-encapsulated component the agent will do decent work. Then try to tear it apart in tests at the seams.\
I realized I'm looking for a good way to write black-box tests, or component tests[^footnote3].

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



[^footnote1]: Since once ChatGPT got good enough in early 2024, blogging felt futile—either I'd "cheat" and let AI write, or do the work myself and have people assume I "cheated" anyway. Or, more likely, because I'm lazy and a hopeless procrastinator 😅

[^footnote2]: Watch out for those em dashes (—) only AI would bother to write. If I'd do it manually, a simple hyphen (-) would probably be used instead 🤷🏻‍♂️

[^footnote3]: And intent alignment—but I'm saving that part for the next post 😉