Testing in the era of AI

## Catching up
I've been silent here for over two years. Perhaps due to the rise of AI[^footnote1]…\
Well, AI is here and there's no going back - the genie is out of the bottle. So here I am, writing yet another post, and yes, obviously I'm using AI![^footnote2]

A lot has changed in those last couple of years. And I'm no exception. For instance, this blog serves as a testimony to my favorite language: Scala.\
I no longer code in Scala.\
As a matter of fact, I no longer code…

Nobody[^footnote3] does. We all use AI now.

And AI codes in all language. I happen to work at a Node.js/TypeScript shop these days, so that's what my coding agent writes.

In this blog post, I want to tell you about `@hochgi/test-kit`—an OSS project I built to help me get much better guardrails for my coding agents. This is the first standalone post in a planned 3-post series on how I work with AI, and why.

## Another testing lib? Really…?
No. `test-kit` is not just another testing lib. I actually tried to find something that does what it does, and avoid writing something on my own, but nothing like this existed. Before I tell you what it is, let's talk about what I tried to solve with it first.

So what's the problem? Adhering to the classic [testing pyramid](https://martinfowler.com/bliki/TestPyramid.html)[^footnote4], we either write fast, cheap tests that verify small pure logical units, or opt for the more expensive service/integration/e2e tests where really needed. When AI writes so much of our code, tests obviously become super important (well, maybe not all tests are equally important[^footnote5]). We must make sure nothing breaks by accident. Luckily, writing tests with AI is cheap too.

But if we stick to the classic pyramid, we end up in one of two places:

- We either test units that are too small. Those tests say very little about whether the bigger picture is correct, and they don't give us much context to understand it either.
- Or we let the AI bomb us with expensive integration and e2e tests. Then the verification loop becomes so costly that we lose the speed we gained by using AI in the first place.

Writing thousands of lines of code in minutes, and then spending the rest of the day running the verification tests, kind of defeats the purpose…

![The classic testing pyramid: a huge base of unit tests, a middle tier of integration tests, and a small top of e2e / system tests](https://raw.githubusercontent.com/conquarrow-dev/blog/post-1-why-test-kit/img/testing_pyramid_classic.png)

This worked well when humans wrote the code and the tests. Unit tests were cheap to run, and the people writing them understood how the units fit together. With AI in the loop, both sides of the trade-off hurt more. Small unit tests can all pass while the feature as a whole does the wrong thing. And a huge suite of integration and e2e tests, generated in minutes, can take forever to run and keep failing for reasons that have nothing to do with the change.

So is there a layer in between, one that tests meaningful behavior like the bigger tests, but stays fast and cheap like unit tests? I think there is: component tests.

## Component Testing?

A component test is a black-box test of a component in isolation. In a nutshell:

- **Drive input boundaries:** test the complete component through all of its input boundaries.
- **Assert expected outputs:** check the outputs at the application boundaries, including events and errors.
- **Focus on behavior:** care about what the component does, not about its internal method calls or structure.
- **Realistic & lightweight:** more realistic than a unit test, but lighter than an end-to-end environment.

![A component treated as a black box with varied input and output boundaries](https://raw.githubusercontent.com/conquarrow-dev/blog/post-1-why-test-kit/img/component_blackbox.png)

[Martin Fowler defines a component test](https://martinfowler.com/bliki/ComponentTest.html) as a test that limits its scope to a portion of the system, usually by driving it through internal code interfaces and using [test doubles](https://martinfowler.com/bliki/TestDouble.html) to isolate it from other components. That's the isolation part. The black-box part is what matters here: the test doesn't care how the component is built inside, only what goes in and what comes out.

The nice thing is that this sits right where the pyramid trade-off hurts. A component is big enough that its behavior means something, and small enough that we can isolate it and test it quickly. But "in isolation" can mean different things, and that's where the two flavors of component testing come in.

## Internal vs. external component testing

There are two ways to isolate a component, and both have different tradeoffs.

**External component testing** runs the component in a container, and fakes its boundary dependencies at the wire/network level. Think of a fake HTTP server like [WireMock](https://www.wiremock.io/open-source?utm_source=blog.hochgi.com&utm_medium=referral) standing in for a downstream service, [LocalStack](https://www.localstack.cloud?utm_source=blog.hochgi.com&utm_medium=referral) to fake AWS services, or a real database in a container.

Pros:

- It tests the real thing, running as it would in production.
- The tests are agnostic to how the code is structured. It's a true black box.
- Isolation means different component tests are independent of each other, so we can parallelize them. Each test still runs against the real wall clock and can be slow on its own, but running all of them at once with cloud resources wins on throughput.
- It's better at catching infrastructure and environment integration issues.

Cons:

- You cannot use it for sub-components. It's all or nothing: you test the whole container, not a smaller component inside it.
- Fakes are expensive to maintain.
- That throughput comes at the expense of resources. Running everything in parallel in the cloud costs money, and once you have enough components, running locally is not feasible at the level of parallelism that makes the speed gain worth it.
- The tests work at the infra (wire/network) level, so handling low-level interactions gets verbose.

![External component testing: the black-box component wired over external conduits to external fake dependencies](https://raw.githubusercontent.com/conquarrow-dev/blog/post-1-why-test-kit/img/component_external_testing.png)

**Internal component testing** runs the component in-process, and fakes its boundary dependencies directly at the application seam.

Pros:

- Fast. We can use a fake clock and get immediate feedback.
- Cheap. It can run locally, with no containers and no cloud.
- Fakes are easy to maintain.
- Tests are written at the semantic (high) level, so they're more expressive, and better at catching logical errors.
- Testing sub-components is possible. Test the parts that matter, and avoid the clutter that comes with testing the entire container for a specific usecase.

Cons:

- The code is not agnostic. It must be shaped in a certain way (hexagonal architecture, dependency injection at component boundaries, and the Goldilocks principle on dependency interfaces). More on that in the next section.
- I couldn't find a TypeScript framework for this kind of probe-driven, in-process component testing. Hence the need for test-kit!

![Internal component testing: the same component with modular plugs at its ports wired to an in-process test control panel and fake clock](https://raw.githubusercontent.com/conquarrow-dev/blog/post-1-why-test-kit/img/component_internal_testing.png)

To be clear, both approaches are black-box from the test's point of view. The difference is where the fakes plug in. External tests fake the network, so the code can stay exactly as it is. Internal tests fake the dependency inside the process, so the component has to be built in a way that lets us inject those fakes. That's a real constraint, but it's also what makes internal tests fast, cheap, and expressive. So that's the approach test-kit is built for.

![A testing pyramid with a thin base of unit tests, a huge component tests tier, a thin integration tests tier, and a small top of e2e / system tests](https://raw.githubusercontent.com/conquarrow-dev/blog/post-1-why-test-kit/img/testing_pyramid_component.png)

With component tests carrying most of the weight, unit tests shrink to the pure logic that really deserves them, and integration and e2e tests go back to being the few checks at the top.

## Shaping the code for internal component tests

So what does "shaped in a certain way" mean? Three things.

### Hexagonal architecture (ports & adapters)

[Alistair Cockburn's hexagonal architecture](https://alistair.cockburn.us/hexagonal-architecture) is about creating an application that can work without either a UI or a database, so you can run automated tests against it. The application talks to the outside world through ports, and each port has adapters that plug into it: one for the real technology in production, and another one for tests. The application itself doesn't know or care what's on the other side.

For component testing, this gives us exactly the boundaries we want to test through. The component's input ports are where the test drives it, and its output ports are where the test observes it and where the fakes live.

### Dependency injection at the boundaries

To swap a real adapter for a fake, the component can't create its dependencies by itself. They have to be injected ([dependency injection](https://martinfowler.com/articles/injection.html)). At the lowest level, those are the leaf dependencies that talk to the outside world: a database client, a cache, a queue, or an HTTP client to another service.

It doesn't stop at leaves, though. Components can compose out of other components, and a test can decide to treat a composite component itself as the boundary instead of wiring all the way down to its leaves. That cuts down on verbosity, because the ~~probe~~(test double)[^footnote6] operates at a higher level of abstraction, while everything inside the component under test (its real wiring, middleware, controllers and services) stays real and gets exercised.

In TypeScript this doesn't need a fancy DI container. Plain constructor injection is enough:

```typescript
export class OrderService {
    constructor(private readonly deps: OrderDeps) {}
    // deps: users, inventory, payments, events
}
```

In production, `deps` holds the real clients or sub-components. In a component test, it holds fakes.

### The Goldilocks principle

There's one more question: where exactly should the boundary be? Internal component testing works best with clear boundary interfaces, and a good boundary has to strike a delicate balance between being too "thin" and too "fat". I call this the "Goldilocks Principle"[^footnote7].

- **Too thin:** the tests become verbose, because they have to deal with low-level constructs. They also become fragile, breaking on on-the-wire format changes that would otherwise be transparent to the component.
- **Too fat:** the seams hide meaningful business logic behind opaque adapters, like logic for parsing, caching, buffering, retrying, or validating. That logic is no longer exercised, or observed, by the test.

![Thin versus fat seam boundaries: a fragile tangled wall plate on the left, a thick opaque vault hiding logic on the right, and a balance scale between them](https://raw.githubusercontent.com/conquarrow-dev/blog/post-1-why-test-kit/img/component_goldilocks_boundary.png)

Just right is a boundary that's fat enough to skip the protocol noise, but thin enough that the application logic stays inside the component, where the test can see it.

## Probes: where the idea came from

Before I show how test-kit works, a small detour through Scala. The design of test-kit's probes was heavily inspired by the stream test kit of [Akka](https://doc.akka.io/libraries/akka-core/current/stream/stream-testkit.html) (and its fork, [Pekko](https://pekko.apache.org/docs/pekko/1.1/stream/stream-testkit.html)).

Akka Streams models a processing pipeline as a graph of sources, flows and sinks. Graphs compose out of smaller graphs[^footnote8], and once every inlet and outlet is wired, you get a runnable graph. To test a flow (or any composed subgraph), the stream test kit lets you replace the source with a publisher probe and the sink with a subscriber probe:

```scala
// Assumes an implicit ActorSystem / ClassicActorSystemProvider is in scope
val (pub, sub) = TestSource.probe[Int]
  .via(bufferToPairFlow)
  .toMat(TestSink.probe[(Int, Int)])(Keep.both)
  .run()

sub.request(n = 2)
pub.sendNext(3)
pub.sendNext(2)
pub.sendNext(1)
sub.expectNext((3, 2))
sub.expectNoMessage(5.seconds)
pub.sendNext(0)
sub.expectNext((1, 0))
pub.sendError(new Exception("Power surge in the linear subroutine C-47!"))
val ex = sub.expectError()
```

The publisher probe (`pub`) decides when input arrives, and can fail the stream with an error. The subscriber probe (`sub`) decides when to pull elements (via `request`), and checks what came out. The test sits on both ends of the graph and controls it while it runs.

A component with its boundary dependencies injected works the same way. Components compose out of smaller components, and once every boundary is wired, you have something runnable. Whether an edge leads to a leaf dependency or to another component, all of the component's inlets and outlets are known. So why not attach a probe at each of those edges too? That's the idea behind test-kit.

## Using test-kit

In test-kit, every boundary dependency gets a pair: an **adapter** and a **probe**.

- The **adapter** is the fake that gets injected into the component. Application code talks to adapters.
- The **probe** is the test's control panel for that adapter. It records the calls made to the adapter, lets the test pre-program how they are answered, and lets the test grab a pending call and decide its fate: answer it, reject it, or leave it hanging. Test code talks to probes.

When a component is wired with all its ports satisfied using probed test doubles, I call it a **Rig**.

![A probed fake pair: the component wired into the adapter interface, with the probe mechanism behind it wired out the back to a test console](https://raw.githubusercontent.com/conquarrow-dev/blog/post-1-why-test-kit/img/component_probed_fake_pair.png)

Let's take a small order service. `OrderService.createOrder` loads the user, reserves stock for each item, charges the payment, and publishes an `order.confirmed` event. If the payment is declined, it releases the reserved stock. Its boundary dependencies are `IUserService`, `IInventoryService`, `IPaymentGateway` and `IEventBus`, all injected through the constructor.

First, the test Rig:

```typescript
import { createRig, viFakeClock, type Rig } from "@hochgi/test-kit";
import { createProbedMock } from "@hochgi/test-kit-mock";

let rig: Rig;

function createTestRig(options?: { fakeClock?: boolean }) {
    rig = options?.fakeClock ? createRig({ clock: viFakeClock() }) : createRig();

    const users = rig.attach(createProbedMock<IUserService>({ rig, methods: ["getUser"] }));
    const inventory = rig.attach(
        createProbedMock<IInventoryService>({ rig, methods: ["reserveStock", "releaseStock"] }),
    );
    const payments = rig.attach(createProbedMock<IPaymentGateway>({ rig, methods: ["charge"] }));
    const events = rig.attach(createProbedMock<IEventBus>({ rig, methods: ["publish"] }));

    const service = new OrderService({
        users: users.adapter,
        inventory: inventory.adapter,
        payments: payments.adapter,
        events: events.adapter,
    });

    return {
        service,
        users: users.probe,
        inventory: inventory.probe,
        payments: payments.probe,
        events: events.probe,
    };
}
```

### A happy-path component test

For dependencies the scenario isn't really about, we pre-program the answers:

```typescript
it("confirms an order and publishes an event", async () => {
    const { service, users, inventory, payments, events } = createTestRig();

    users.on("getUser").always().answer(testUser);
    inventory.on("reserveStock").always().answer(true);
    payments.on("charge").always().answer({ success: true, transactionId: "txn-1" });
    events.on("publish").always().answer(undefined);

    const order = await service.createOrder("alice", items);

    expect(order.status).toBe("confirmed");
    events.on("publish").expect.calledTimes(1);
});
```

The whole component runs, with its real logic, and the test only talks to it through its boundaries.

When we do care about a specific interaction, we can intercept it while the component is running, inspect it, and only then decide what happens next:

```typescript
it("charges the computed total", async () => {
    const { service, users, inventory, payments, events } = createTestRig();

    users.on("getUser").always().answer(testUser);
    inventory.on("reserveStock").always().answer(true);
    events.on("publish").always().answer(undefined);

    const orderPromise = service.createOrder("alice", items);

    const charge = await payments.on("charge").expect.intercept({ within: seconds(1) });
    expect(charge.args).toEqual(["alice", 8000]);
    charge.answer({ success: true, transactionId: "txn-1" });

    await expect(orderPromise).resolves.toMatchObject({ status: "confirmed" });
});
```

### Controlling time, timeouts and failures

This is where probes really shine. A programmable mock that has no rule for a call simply parks it: the call stays pending until someone settles it, or until the component gives up. Combine that with a fake clock (with Vitest, that means `vi.useFakeTimers()` is on, and `vi` is available as a global), and testing a timeout takes no time at all:

```typescript
it("times out when the payment gateway never responds", async () => {
    const { service, users, inventory, payments } = createTestRig({ fakeClock: true });

    users.on("getUser").always().answer(testUser);
    inventory.on("reserveStock").always().answer(true);
    // No rule for payments.on("charge"): the call stays parked.

    const orderPromise = service.createOrderWithTimeout("alice", items, seconds(5));
    // Attach the assertion before advancing, so the rejection is never left unhandled.
    const rejects = expect(orderPromise).rejects.toThrow("payment timed out");

    await payments.on("charge").expect.observe();
    await rig.clock.advance(seconds(5));

    await rejects;
});
```

No waiting 5 real seconds, and no flakiness. We wait until the charge is in flight, jump the clock forward, and check that the component timed out.

Failures are just as easy to script. Here the payment is declined, and we check that the component releases the stock it reserved and doesn't announce an order that never happened:

```typescript
it("releases reserved stock and publishes nothing when payment is declined", async () => {
    const { service, users, inventory, payments, events } = createTestRig();

    users.on("getUser").always().answer(testUser);
    inventory.on("reserveStock").always().answer(true);
    inventory.on("releaseStock").always().answer(undefined);
    payments.on("charge").once().answer({ success: false, error: "declined" });

    await expect(service.createOrder("alice", items)).rejects.toThrow("declined");

    inventory.on("releaseStock").expect.calledTimes(2);
    events.on("publish").expect.neverCalled();
});
```

These are the kinds of scenarios that are painful to set up with external fakes, and too narrow for unit tests to say much about. With probes, they're just a few lines.

## Summary

To recap:

- The classic testing pyramid forces a choice between fast, cheap unit tests that say little about the bigger picture, and expensive integration and e2e tests. When AI writes code (and tests) at high speed, neither side of that choice is great.
- Component tests, black-box tests of a component in isolation, sit in between: meaningful behavior, tested quickly.
- Internal component testing keeps that speed without paying for infrastructure, but it asks us to shape the code: hexagonal boundaries, injected boundary dependencies, and Goldilocks interfaces.
- test-kit provides the missing piece for TypeScript: adapters injected into the component, and probes that let the test observe and control every boundary call, including timing, timeouts and failures.

You can find it on [GitHub](https://github.com/hochgi/test-kit) and on [npm as `@hochgi/test-kit`](https://www.npmjs.com/package/@hochgi/test-kit). The [concepts doc](https://github.com/hochgi/test-kit/blob/main/docs/concepts.md) goes deeper into the mental model, and the [API reference](https://github.com/hochgi/test-kit/blob/main/docs/api-surface.md) covers the rest.

But test-kit is only a small cog in a bigger machine: the harness I use to keep AI-written code aligned with what I actually meant. In the next post, we'll look at that harness. Stay tuned!


[^footnote1]: Maybe, since when ChatGPT got good enough, blogging felt so cheap - anyone can generate content. Anyone can write piles of slop. So why bother…? Or maybe, more likely, because I'm a lazy hopeless procrastinator 😅

[^footnote2]: Watch out for those em dashes (—) only AI would bother to write. If I'd do it manually, a simple hyphen (-) would probably be used instead 🤷🏻‍♂️

[^footnote3]: Don't go all nitpicky on me. I know know…  **YOU** do code manually! With a chisel, carving into stone tablets… 🦕

[^footnote4]: The classic testing pyramid: If you haven't seen it before, the test pyramid was introduced by Mike Cohn in his book *Succeeding with Agile* (see [his post about it](https://www.mountaingoatsoftware.com/agile/the-forgotten-layer-of-the-test-automation-pyramid)). The idea is simple. Most of your automated tests should be unit tests at the bottom: fast, cheap, and good at pointing to the exact line that broke. Above them sits a layer of service (or integration) tests, and at the top a few end-to-end tests that exercise the whole system. The higher you go, the slower, more brittle and more expensive the tests get, so you want fewer of them. [Martin Fowler](https://martinfowler.com/bliki/TestPyramid.html) and [Google's testing blog](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) describe the same shape. Google even suggests a 70/20/10 split as a first guess: 70% unit tests, 20% integration tests, and 10% end-to-end tests.

[^footnote5]: I'm well aware of the recent "no tests" hype, since "AI does not make mistakes". Respectfully, I disagree with this horseshit of a statement. I may be willing to consider this only for the small pure unit tests. But those are so cheap to run that the gain from not writing them is negligible.

[^footnote6]: We haven't defined what a "probe" is yet. Patience…

[^footnote7]: Because it has to be "just right"

[^footnote8] If you squint your eyes hard enough, "Graphs compose out of smaller graphs" looks very similat to "Components compose out of smaller components" 🤔