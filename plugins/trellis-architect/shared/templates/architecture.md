---
title: "<project name> — Architecture Design"
author: "<author(s)>"
date: "<YYYY-MM-DD>"
toc: true
geometry: margin=2.5cm
---

# Executive Summary

<one page max: problem, chosen approach, key risks, current status>

# Context

<from 01-expectations/expectations.md: business goals, users, scope>

```mermaid
C4Context
```

**Figure fig-01.** System context.

# Requirements

<from 02-requirements/requirements.md, summarized — full tables optionally
included as an appendix if the audience wants them inline>

# Architecture

<from 04-selected-design/selected-design.md: the selected design, all diagrams, with each
mermaid block replaced by an image reference into assets/ if it was polished
in draw.io — see skills/documentation/SKILL.md>

```mermaid
C4Container
```

**Figure fig-0X.** Selected design containers.

## Runtime View

<key scenarios from 04-selected-design/selected-design.md, copied as they are.
Always live mermaid blocks (never replaced by images) so Trellis Flow can
play them on the C4 diagrams above.>

### <Scenario name>

Built on: fig-0X. Covers: <FR ids>.

```mermaid
sequenceDiagram
```

**Figure fig-0X.** <Scenario name> — runtime sequence.

# Decision Register

| ADR | Title | Status |
|---|---|---|
| ADR-0001 | | accepted |

## Accepted ADRs (appendix)

<full text of each accepted ADR, in id order>

# Risk Register

<from 05-risk-analysis/risk-analysis.md: SWIFT table + residual risk summary>

# Glossary

| Term | Definition |
|---|---|
| | |
