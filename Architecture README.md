# Architecture documentation

The design is documented in three places, and this page says which one answers
which question.

- [`../../ARCHITECTURE.md`](https://github.com/FirsthandJS/firsthand/blob/main/ARCHITECTURE.md) — how the system is put
  together, section by section.
- [`../adr/`](Home) — _why_ each decision was made, what else was considered,
  and what it costs. Every ADR carries the same sections, including the rejected
  alternatives.
- [`risks.md`](Architecture-Risks) — the technical risks identified before any code was
  written, each with how it will be detected and what the fallback is.
- [`profiling.md`](Architecture-Profiling) — what allocates and where the self time goes,
  measured rather than assumed.
- [`mutation-testing.md`](Architecture-Mutation-testing) — what 100 % coverage does not
  tell you, and the five real gaps it found here.
- [`code-rules.md`](Architecture-Code-rules) — the SOLID and clean-code rules, each with
  the number a tool checks it against and where that number came from.

## Where each topic lives

| Topic                       | Primary                 | Decision record                                                                                                                                 |
| --------------------------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Reactive graph              | ARCHITECTURE §2.1–2.2   | [ADR-0001](ADR-0001-Fine-grained-reactivity-instead-of-rerender), [ADR-0002](ADR-0002-Linked-list-dependency-edges)                 |
| Scheduling                  | ARCHITECTURE §2.3       | [ADR-0006](ADR-0006-Synchronous-scheduling)                                                                                               |
| Lifecycle and ownership     | ARCHITECTURE §2.4       | [ADR-0008](ADR-0008-Owner-tree-for-context-and-portals)                                                                                   |
| Components                  | ARCHITECTURE §3, §3.1   | [ADR-0003](ADR-0003-Hostless-components-with-optional-custom-element), [ADR-0004](ADR-0004-Component-identity-without-name-strings) |
| Props                       | ARCHITECTURE §3.2–3.3   | [ADR-0005](ADR-0005-Reactive-props-via-accessors)                                                                                         |
| DOM parts                   | ARCHITECTURE §4.1       | [ADR-0009](ADR-0009-Compiler-templates-and-thunks)                                                                                        |
| Events                      | ARCHITECTURE §4.2       | [ADR-0012](ADR-0012-Native-events-with-delegation)                                                                                        |
| Conditional branches        | ARCHITECTURE §4.3       | — (a branch is an ordinary child part; see below)                                                                                               |
| List reconciliation         | ARCHITECTURE §4.4       | [ADR-0010](ADR-0010-List-reconciliation-decided-by-measurement)                                                                           |
| Portal ownership            | ARCHITECTURE §4.5       | [ADR-0008](ADR-0008-Owner-tree-for-context-and-portals)                                                                                   |
| Context                     | ARCHITECTURE §5         | [ADR-0008](ADR-0008-Owner-tree-for-context-and-portals)                                                                                   |
| Shadow DOM                  | ARCHITECTURE §6         | [ADR-0007](ADR-0007-Light-dom-default)                                                                                                    |
| Custom element adapter      | ARCHITECTURE §3.1       | [ADR-0003](ADR-0003-Hostless-components-with-optional-custom-element)                                                                     |
| Compiler output             | ARCHITECTURE §1.1, §4.1 | [ADR-0009](ADR-0009-Compiler-templates-and-thunks)                                                                                        |
| Memory management           | ARCHITECTURE §2.4       | [ADR-0011](ADR-0011-Memory-management-and-leak-testing)                                                                                   |
| Error handling              | ARCHITECTURE §7         | —                                                                                                                                               |
| Known requirement conflicts | ARCHITECTURE §8         | —                                                                                                                                               |

## Conditional rendering has no primitive of its own

This is worth calling out because it is a deliberate absence rather than an
omission. `{show.value ? <A/> : <B/>}` compiles to an ordinary dynamic child
part. The part's effect has its own owner scope, and that scope is cleared and
rebuilt on every run — which is exactly branch semantics: the old branch is
disposed with everything it created, the new one is mounted, and nothing else in
the tree is touched.

Two properties make that work, and both are load-bearing:

1. **Component setup runs untracked.** Without it, a component created inside a
   branch would subscribe the branch to everything its setup happened to read,
   and the whole branch would be rebuilt on unrelated changes.
2. **Nested parts create their own effects.** Reads inside the branch's children
   belong to those children, not to the branch, so only the condition itself
   keeps the branch subscribed.

Adding a `<Show>` component or a `branch()` primitive would have bought a
familiar-looking API and cost a concept. The rule stays the one rule: a part
re-evaluates when something it read changes.
