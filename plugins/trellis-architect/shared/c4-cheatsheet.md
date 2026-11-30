# C4 Cheatsheet (Trellis shapes)

Mirrors the Trellis MCP `c4_cheatsheet` prompt. Use this instead of asking the MCP
server when it isn't configured, and to pick a shape without a round-trip when it is.

## Diagram levels

| Diagram | Directive | Used from phase |
|---|---|---|
| Context | `C4Context` | expectations |
| Container | `C4Container` | design-ideas onward |
| Component | `C4Component` | select-design, documentation (when a container needs internal detail) |

## Standard node types

All take `_Ext` variants for external / third-party systems (e.g. `System_Ext`,
`Container_Ext`).

| Type | Argument order | Use for |
|---|---|---|
| `Person` | `(alias, label, description)` | A human role |
| `System`, `SystemDb`, `SystemQueue` | `(alias, label, description)` | Context-level systems |
| `Container`, `ContainerDb`, `ContainerQueue` | `(alias, label, technology, description)` | Generic deployable units at container level |
| `Component`, `ComponentDb`, `ComponentQueue` | `(alias, label, technology, description)` | Internals of a container |

## Container roles (`%% trellis c4role`)

Give a container a role-specific shape with a `%% trellis c4role <role>` comment
line directly above a plain `Container(...)` or `Container_Ext(...)` definition.
Trellis renders the role shape (role-specific iconography in SVG/PNG/HTML,
role-aware shapes in Draw.io export); every other Mermaid renderer sees an
ordinary comment and a standard `Container`, so the diagram stays portable.

| Role | Use for |
|---|---|
| `frontend` | Web UI / browser app (rendered with a browser-chrome bar) |
| `app` | Desktop / mobile app |
| `folder` | File / config store (rendered as a folder tab) |
| `gateway` | API gateway / router |
| `bucket` | Object storage (S3-like) |

```mermaid
%% trellis c4role frontend
Container(spa, "Web UI", "React", "Single-page app")
%% trellis c4role bucket
Container_Ext(cdn, "Partner CDN", "S3", "Third-party asset store")
```

Rules:
- **Always use the command. Never write the keyword forms** (`ContainerFrontend`,
  `ContainerApp`, `ContainerFolder`, `ContainerGateway`, `ContainerBucket`, or
  their `_Ext` variants). Standard Mermaid can't parse them, so the diagram
  breaks everywhere outside Trellis. If an existing diagram uses one, rewrite it
  as `%% trellis c4role <role>` + `Container(...)` or `Container_Ext(...)`.
- The command goes on the line **directly above** the element's definition, at
  the same indentation (inside a boundary's `{ … }` too). A command above a
  `Rel(...)` line does nothing.
- One role per container. External stays external: `Container_Ext` + a role
  gives the external variant of that shape.
- Only `Container` / `Container_Ext` take a role. The command does nothing on
  `ContainerDb`, `ContainerQueue`, `System`, `Person`, or components. Keep
  those as standard keywords.
- Role names aren't case-sensitive. Unknown roles (e.g. `db`) are ignored;
  `trellis validate` reports them as warnings.

## Boundaries

`Enterprise_Boundary`, `System_Boundary`, `Container_Boundary`, `Deployment_Node`
— wrap related elements; nest freely.

## Relations

`Rel(from, to, label[, technology])`, `BiRel`, directional variants `Rel_U` /
`Rel_D` / `Rel_L` / `Rel_R` (up/down/left/right layout hints), `Rel_Back`
(reverse arrowhead without swapping source/target).

## Picking a shape

Ask: what does this element *do*, not what it's called.

- Serves a browser UI → `Container` + `%% trellis c4role frontend`.
- Native/mobile client → `Container` + `%% trellis c4role app`.
- Routes/authenticates/rate-limits traffic before it reaches business logic →
  `Container` + `%% trellis c4role gateway`.
- Holds files, configs, or blobs with a filesystem-like access pattern →
  `Container` + `%% trellis c4role folder`.
- Object storage accessed by key (S3-like) → `Container` +
  `%% trellis c4role bucket`.
- Runs business logic, a database, or a queue that isn't one of the above →
  plain `Container` / `ContainerDb` / `ContainerQueue`, no command.
- Not owned by this system → `_Ext` keyword (`Container_Ext`, `ContainerDb_Ext`,
  …); the role command still applies to `Container_Ext`.

## Minimal container example

```mermaid
C4Container
  title Web Platform — Containers
  Person(user, "User", "A customer")
  %% trellis c4role frontend
  Container(spa, "Web UI", "React", "Single-page app")
  %% trellis c4role gateway
  Container(gw, "API Gateway", "Kong", "Routes traffic")
  Container(api, "API", "Rust/Actix", "Business logic")
  ContainerDb(db, "Database", "PostgreSQL", "Stores data")
  %% trellis c4role bucket
  Container(assets, "Assets", "S3", "Static files")
  Rel(user, spa, "Uses")
  Rel(spa, gw, "Calls", "HTTPS")
  Rel(gw, api, "Routes to")
  Rel(api, db, "Reads/writes")
  Rel(api, assets, "Stores objects")
```

## Sequence diagrams (Trellis Flow)

Key scenarios are drawn as Mermaid `sequenceDiagram`s built on one C4 diagram.
Trellis Flow (VS Code) steps through a sequence on top of the C4 diagram it
matches, lighting up each message's node and relation. That only works if the
sequence uses the same names as the C4 diagram.

Rules:
- **Participant id = C4 alias, exactly** (case-sensitive), and the display
  label = the C4 label: `participant api as API`. Flow matches by alias first;
  a label-only match is a fallback, not something to rely on.
- People use `actor` with the `Person` alias: `actor user as User`.
- **One C4 level per sequence.** Participants all come from the same diagram
  (usually the selected `C4Container`). Don't mix containers with components
  or context-level systems. Flow picks the C4 diagram that matches the most
  participants, so a mix lands on the wrong one. A component-level scenario
  uses the `C4Component` aliases only.
- **Every call has a `Rel`.** A call `A->>B` needs `Rel(A, B, …)` in that C4
  diagram, written caller → callee (`BiRel` counts too, but only in its
  written direction). Otherwise Flow draws a dashed ad-hoc edge and reports
  it in Validation. A missing relation means one of two things: the C4
  diagram is incomplete (add the `Rel`), or the scenario shows a design gap
  (raise it with the user). Never leave it unresolved.
- **Replies use `-->>`**, following the relation backwards. A plain call
  (`->>`) against the relation's direction is flagged as a reversed call.
  Fire-and-forget messages use `-)`; they expect no reply.
- **Message text contains the `Rel` label**, then the detail: `Calls GET
  /orders` for `Rel(spa, gw, "Calls")`. When two elements have several
  relations, that's how Flow picks the right edge.
- Participants not in the C4 diagram show as dashed temporary nodes. Treat
  every one as a missing element or a typo and fix it.
- `loop`, `alt`/`else`, `opt`, `par`, `critical`, `break`, `rect` and `Note`
  are fine. Flow draws them around their steps.

Example, on the minimal container example above:

```mermaid
sequenceDiagram
  actor user as User
  participant spa as Web UI
  participant gw as API Gateway
  participant api as API
  participant db as Database
  user->>spa: Uses: open order history
  spa->>gw: Calls GET /orders
  gw->>api: Routes to order query
  api->>db: Reads/writes: select orders by customer
  db-->>api: Order rows
  api-->>gw: 200 order list
  gw-->>spa: 200 order list
  spa-->>user: Order history page
```
