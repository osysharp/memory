# Osysharp.Memory — changes

## 3.0.0
- Grouped into classes (`osy restructure`): one type to a file, the search's and the links' helpers on `Memory`, `Link`
  and `MemoryConfig`. No call an app writes moves.
- No longer public, so a project cannot call them: `Annotate(…)`, `Cite(…)`, `EndsAt(…)`, `FollowLinks(…)`, `IdsOf(…)`, `RangeOf(…)`, `ReadableEnds(…)`, `RequireMemoryOperator(…)`, `Said(…)`, `SearchMemory(…)`, `StateLink(…)`, `WithdrawLinks(…)`, `Words(…)`. They are the package's own now.
- No longer public, so a project cannot name them: the classes `Citation`, `CitedRange` and `LinkAnnotation`, which `Cite(…)` and `Annotate(…)` answered. They are `Memory`'s own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Memory@3;`, then the calls above.
