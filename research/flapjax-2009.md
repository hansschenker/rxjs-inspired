# Flapjax — A Programming Language for Ajax Applications (2009)

**Classification:** Complementary historical FRP research for the Web.

**Study date:** December 12, 2026.

Part of [RxJS — Inspired](../README.md). We have not established that Flapjax directly influenced the creation of Rx or RxJS.

## 1. Primary sources

Leo A. Meyerovich, Arjun Guha, Jacob Baskin, Gregory H. Cooper, Michael Greenberg, Aleks Bromfield and Shriram Krishnamurthi. *Flapjax: A Programming Language for Ajax Applications*. OOPSLA 2009, pp. 1–20. DOI: [10.1145/1639949.1640091](https://doi.org/10.1145/1639949.1640091).

- [Original conference paper (PDF)](https://cs.brown.edu/people/aguha/papers/meyerovich-oopsla2009.pdf)
- [Author's publication page](https://ccs.neu.edu/~arjunguha/main/papers/meyerovich-flapjax.html)
- [Flapjax publications and technical report](https://www.flapjax-lang.org/publications/)
- [API reference](https://www.flapjax-lang.org/docs/)
- [Tutorial](https://www.flapjax-lang.org/tutorial/)
- [ACM SIGPLAN award citation](https://sigplan.github.io/Awards/OOPSLA/)

Best Student Paper Award (2009); Most Influential Paper Award (2019).

## 2. Occurrences and state

Flapjax distinguishes discrete occurrences from time-varying values. Its compiler can lift ordinary expressions into reactive computations; its library provides explicit lifting.

```text
EventStream<T>    discrete occurrences
Behavior<T>       current value over time

EventStream<T> -- startsWith(initialValue) --> Behavior<T>
Behavior<T>    -- changes() ---------------> EventStream<T>
```

In RxJS, Observable is the common notification protocol. State is an additional semantic responsibility: scan, startWith and shareReplay can construct a state workflow, or a BehaviorSubject can represent current state. Neither automatically supplies Flapjax's graph-consistency guarantee.

## 3. Reactive intentions and operator analogues

The [API reference](https://www.flapjax-lang.org/docs/) and [tutorial](https://www.flapjax-lang.org/tutorial/) show familiar reusable strategies. These mappings are conceptual, not equivalent execution contracts.

| Flapjax | RxJS 7.8.2 analogue | Intention |
|---|---|---|
| mapE | map | Project values |
| filterE | filter | Select values |
| mergeE | merge | Combine occurrences |
| switchE | switchAll | Follow latest inner stream |
| collectE | scan | Accumulate state |
| constantE | map(() => value) | Replace payload |
| filterRepeatsE | distinctUntilChanged | Suppress repeated values |
| snapshotE | withLatestFrom + map | Sample state on trigger |
| delayE | delay / delayWhen | Postpone delivery |
| blindE | throttleTime / throttle | Limit frequency |
| calmE | debounceTime (tutorial); compare trailing throttling (API prose) | Suppress intermediate events |
| onceE | take(1) | Retain first occurrence |
| skipFirstE | skip(1) | Ignore first occurrence |
| receiverE | Subject | Bridge external producer |
| extractEventE | fromEvent | Adapt DOM events |
| timerE | interval + map | Produce periodic timestamps |
| startsWith | startWith + state sharing | Initialize state |
| liftB | combineLatest + map | Derive state |

The suffix E identifies Event Stream operations; B generally identifies Behavior operations.

**Semantic caveat:** The tutorial describes calmE as a quiet-period operation, but the API reference describes a limit on emission frequency with a delayed latest event. Those policies are different. No exact equivalence is claimed without verifying the implementation/version. Flapjax duration arguments can be time-varying. timerE emits clock timestamps, not sequential integers. onceE does not establish RxJS take(1)'s completion and teardown contract. Graph detachment does not imply identical cancellation semantics to inner unsubscription.

## 4. Different computation models

| Dimension | Flapjax | RxJS 7.8.2 |
|---|---|---|
| Abstraction | Event Stream and Behavior | Observable |
| Execution | Dependency graph propagation | Subscription-based workflows |
| Activation | Connected graph | Subscription; external hot producers may already run |
| State | Behavior | Explicit state construction |
| Higher order | switchE / switchB | Flattening policies |
| Sharing | Connected graph nodes | Explicit multicast / replay |
| Consistency | Ordered graph propagation | Depends on topology and policies |
| Lifetime | Graph detachment and cleanup | Terminal notifications, teardown |
| Deployment | Compiler or library | Library |

## 5. Consistency: a semantic property of composed workflows

Sections 3.4–3.5 of the paper address propagation order and detached event streams. Topological ordering prevents premature recomputation of dependent nodes; instantaneous cycles must be broken by delays.

Our own example:

```text
          x
        /   \
    a = 2x  b = 3x
        \   /
        c = a + b

x:       1 --------- 2
c:       5 --------- 10       consistent
c:       5 --------- 7 -- 10  possible transient result
```

The transient value combines different versions of the same causal input. The arithmetic is correct; the consistency invariant is violated.

```typescript
import { BehaviorSubject, combineLatest, map } from 'rxjs';

const x$ = new BehaviorSubject(1);
const a$ = x$.pipe(map(x => 2 * x));
const b$ = x$.pipe(map(x => 3 * x));
const c$ = combineLatest([a$, b$]).pipe(
  map(([a, b]) => a + b)
);

const connection = c$.subscribe(console.log); // 5
x$.next(2); // 7, 10
connection.unsubscribe();
```

For pure derivations of one causal input, preserve that input as a coherent package:

```typescript
const consistentC$ = x$.pipe(
  map(x => ({ a: 2 * x, b: 3 * x })),
  map(({ a, b }) => a + b)
);
// For a subscription established before the update: 5, 10.
```

This rewrite is not a universal glitch-free guarantee. Independent sources, asynchronous branches and feedback need explicit consistency policies. Scheduling and replay alone do not provide a transaction boundary.

## 6. Timer and reset: RxJS MVU interpretation

Section 2.2 and Figure 2 contrast clock state with reset occurrences. Our adaptation uses a monotonic clock instead of counting ticks. Reset changes the model immediately, without restarting the timer cadence.

```typescript
import {
  defer, fromEvent, interval, map, merge, scan,
  shareReplay, startWith
} from 'rxjs';

type Action =
  | { type: 'tick'; at: number }
  | { type: 'reset'; at: number };

type Model = { startedAt: number; now: number };

const update = (model: Model, action: Action): Model =>
  action.type === 'reset'
    ? { startedAt: action.at, now: action.at }
    : { ...model, now: action.at };

const elapsed$ = defer(() => {
  const initial = performance.now();
  const initialModel = { startedAt: initial, now: initial };

  const tick$ = interval(1000).pipe(
    map((): Action => ({ type: 'tick', at: performance.now() }))
  );
  const reset$ = fromEvent(resetButton, 'click').pipe(
    map((): Action => ({ type: 'reset', at: performance.now() }))
  );

  return merge(tick$, reset$).pipe(
    scan(update, initialModel),
    startWith(initialModel),
    map(({ startedAt, now }) => Math.floor((now - startedAt) / 1000))
  );
}).pipe(
  shareReplay({ bufferSize: 1, refCount: true })
);

const connection = elapsed$.subscribe(render);
// connection.unsubscribe();
```

The example assumes a DOM resetButton and render function. First subscription starts a session; concurrent subscribers share it. Last unsubscription tears down the active timer and DOM subscriptions. A new connection starts a fresh session. This is an illustrative, unexecuted documentation fragment, not a literal port of the Flapjax sample.

## 7. Relevance to our RxJS Construction Engine

These are our interpretations, not claims made by the original authors about our projects.

| Research concept | Related project | Contribution |
|---|---|---|
| Reactive language | [RIL](https://github.com/hansschenker/rxjs-ril) | Declarative intentions |
| Policy/mechanism separation | [RIM](https://github.com/hansschenker/rxjs-rim) | Independent behavioral policies |
| Reactive operations | [RSM](https://github.com/hansschenker/rxjs-rsm), [RKU](https://github.com/hansschenker/rxjs-rku) | Reusable strategies |
| Dependency relationships | [Semantic Topology](https://github.com/hansschenker/rxjs-semantic-topology) | Reason about branching and convergence |
| Verification | [ROB-SN](https://github.com/hansschenker/rob-sn), [RxJS LTL](https://github.com/hansschenker/rxjs-ltl) | Behavioral obligations |
| Composition | [RxJS CSE](https://github.com/hansschenker/rxjs-cse) | Construct executable workflows |

**Candidate requirement: consistency of derived state across branching and reconverging workflows.**

Distinguish independent inputs that may legitimately change separately, multiple derivations of one causal input that require coherence, explicit synchronization boundaries, and delayed feedback.

Candidate verification obligation: for each logical input update, observers see only derived combinations satisfying the declared consistency invariant. Where intermediate values are intentional, that policy must be explicit.

This is a research direction, not an adopted architecture decision. Our semantic knowledge topology is not Flapjax's executable dependency graph.

## 8. Takeaway

Reactive intentions survive changes in technology. Execution contracts must remain explicit. Consistency deserves study alongside time, coordination, cancellation, state and sharing.

## Attribution

Original research: Meyerovich, Guha, Baskin, Cooper, Greenberg, Bromfield and Krishnamurthi.

Study notes and modern RxJS examples: Hans Schenker, with ChatGPT (GPT-6.2, OpenAI) as AI co-author and teaching-material contributor.

[Repository index](../README.md) · [RxJS Knowledge Web](https://github.com/hansschenker/rxjs-knowledge-web)
