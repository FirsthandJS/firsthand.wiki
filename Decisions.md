# Architectural Decision Records

Every decision with performance or semantic consequences is recorded here using
the same sections: Problem, Constraints, Options considered, Chosen design,
Performance implications, Memory implications, DX implications, Rejected
alternatives. "Because it is simpler" is not an accepted justification where
performance or semantics are affected.

| ADR                                                              | Title                                                          | Status                                              |
| ---------------------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------- |
| [0001](ADR-0001-Fine-grained-reactivity-instead-of-rerender)      | Fine-grained reactivity instead of component re-render         | accepted                                            |
| [0002](ADR-0002-Linked-list-dependency-edges)                     | Doubly-linked reusable edges instead of Sets or arrays         | accepted                                            |
| [0003](ADR-0003-Hostless-components-with-optional-custom-element) | Hostless components by default, custom element host opt-in     | accepted, re-validate in Phase 10                   |
| [0004](ADR-0004-Component-identity-without-name-strings)          | Component identity from symbols and build ids                  | accepted                                            |
| [0005](ADR-0005-Reactive-props-via-accessors)                     | Reactive props via accessor descriptors                        | accepted                                            |
| [0006](ADR-0006-Synchronous-scheduling)                           | Synchronous flush with explicit batching                       | accepted                                            |
| [0007](ADR-0007-Light-dom-default)                                | Light DOM by default, Shadow DOM opt-in                        | accepted, re-validate in Phase 10                   |
| [0008](ADR-0008-Owner-tree-for-context-and-portals)               | A logical owner tree, independent of the DOM                   | accepted                                            |
| [0009](ADR-0009-Compiler-templates-and-thunks)                    | Cloned templates plus thunk-compiled dynamic parts             | accepted                                            |
| [0010](ADR-0010-List-reconciliation-decided-by-measurement)       | Keyed list reconciliation chosen by benchmark                  | accepted (LIS, by measurement)                      |
| [0011](ADR-0011-Memory-management-and-leak-testing)               | Eager unlinking, and leak tests that can fail                  | accepted                                            |
| [0012](ADR-0012-Native-events-with-delegation)                    | Native events with delegation, no synthetic events             | accepted                                            |
| [0013](ADR-0013-Routes-as-data-and-on-demand-chunks)              | Routes as data, and route code loaded on demand                | accepted                                            |
| [0014](ADR-0014-Tag-based-cache-invalidation)                     | Invalidation by tags, not by cache keys                        | superseded by [0022](ADR-0022-Resources-not-a-cache) |
| [0015](ADR-0015-Styling-with-custom-properties)                   | A prop change is a custom property, not a new class            | accepted                                            |
| [0016](ADR-0016-Interop-with-component-libraries)                 | Web components first, and a React bridge for the rest          | accepted                                            |
| [0017](ADR-0017-Foreign-element-types)                            | Element types this framework does not own                      | accepted                                            |
| [0018](ADR-0018-Deep-reactivity-as-its-own-package)               | Deep reactivity beside signals, not inside them                | accepted                                            |
| [0019](ADR-0019-Strict-reactivity)                                | Strict reactivity, paid for at build time                      | accepted                                            |
| [0020](ADR-0020-Devtools-without-a-runtime-cost)                  | Devtools that production does not pay for                      | accepted                                            |
| [0021](ADR-0021-Localisation-as-an-adapter)                       | Localisation as an adapter, not a library                      | accepted                                            |
| [0022](ADR-0022-Resources-not-a-cache)                            | Resources and invalidation, with caching left to the transport | accepted                                            |
| [0023](ADR-0023-One-cache-at-the-transport-edge)                  | One cache, at the transport edge                               | accepted                                            |
| [0024](ADR-0024-An-invalidation-outlives-its-reader)              | An invalidation outlives the resource that was watching        | accepted                                            |
| [0025](ADR-0025-Tags-as-cache-metadata)                           | Tags as cache metadata, never as cache identity                | accepted                                            |
| [0026](ADR-0026-A-function-is-a-reactive-scope)                   | A function is a reactive scope, one level up                   | accepted                                            |
| [0027](ADR-0027-Server-rendering-and-hydration)                   | Server rendering as a second compiler target, hydration adopts | accepted                                            |
| [0028](ADR-0028-Async-work-has-an-owner)                          | Async work has an owner, and a task is the adapter             | accepted                                            |
| [0029](ADR-0029-A-mutation-is-not-a-read)                         | A mutation is not a read, so it does not abort by default      | accepted                                            |
