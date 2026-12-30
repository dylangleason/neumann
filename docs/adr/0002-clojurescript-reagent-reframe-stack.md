# ClojureScript, shadow-cljs, Reagent, and re-frame stack

The prototype is zero-build vanilla JavaScript, but the planned Architecture Definition DSL relies on compile-time macros and the live Architecture View needs reactive rendering. The application will therefore use ClojureScript with `shadow-cljs`, Reagent, and `re-frame`, producing a static frontend bundle; the pure Machine runtime lives outside `app-db` and publishes read-only snapshots and subscriptions to the UI. Testing uses `cljs.test` on Node, `test.check`, and Playwright, and a JVM is required only for development and building.

## Considered Options

- Staying with zero-build vanilla JavaScript.
- TypeScript with Vite and a reactive UI library.
- Reagent with plain ratoms instead of `re-frame`.

## Consequences

Developers need a JDK in addition to Node. Replay and step-back are represented through the Micro-operation trace rather than by storing full memory snapshots in UI state, which keeps large future address spaces viable.
