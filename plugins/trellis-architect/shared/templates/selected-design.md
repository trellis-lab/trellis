# Selected Design — <project name>

> Produced by `ta:select-design` from `../03-design-ideas/design-ideas.md`.
> The decision's rationale lives in ADRs, not here — this document links to
> them.

## Decision summary

<one paragraph: which candidate won, or what hybrid was assembled, and why in
one sentence — full rationale is in the linked ADRs>

**Decision ADRs:** [ADR-0001](../adr/ADR-0001-<slug>.md) (overall architecture),
[ADR-000x](../adr/ADR-000x-<slug>.md) (…)

## Weighted scoring matrix

| Requirement | Weight | Candidate A | Candidate B | Winner |
|---|---|---|---|---|
| FR-01 | | | | |
| NFR-01 | | | | |
| **Total** | | | | |

<If hybrid: state which elements came from which candidate instead of forcing
a single "winner" column.>

## Container diagram (selected)

```mermaid
C4Container
  title <System> — Selected Design
```

**Figure fig-0X.** Selected design containers.

## Component diagram (selected)

<only for containers whose internals matter at this stage>

```mermaid
C4Component
  title <Container> — Components
```

**Figure fig-0X.** <Container> components.

## Key scenarios

<2–5 scenarios picked by the user. Participant ids = aliases of the C4
diagram the scenario is built on, labels = its labels, every call backed by a
`Rel` — see shared/c4-cheatsheet.md §Sequence diagrams.>

### <Scenario name>

Built on: fig-0X (<diagram>). Covers: [FR-0X](../02-requirements/requirements.md#fr-0x).

```mermaid
sequenceDiagram
  actor <person alias> as <Person label>
  participant <alias> as <Container label>
```

**Figure fig-0X.** <Scenario name> — runtime sequence.

## Raw notes

**Q:** <question>
**A:** <answer, verbatim>
