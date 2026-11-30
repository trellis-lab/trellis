---
layout: default
title: Mermaid Language Support
nav_order: 2
---

# Mermaid Language Support

Trellis is a drop-in renderer for standard Mermaid syntax — existing `.mmd` files render unchanged. This page lists which diagram types are supported, what flowchart syntax Trellis understands (and what it ignores), and the extra C4 node types Trellis adds on top of standard Mermaid.

---

## Supported diagram types

| Type | Directive(s) |
|---|---|
| Flowchart | `flowchart`, `graph` (with `TB` / `TD` / `BT` / `LR` / `RL` direction) |
| Class diagram | `classDiagram` |
| Entity-relationship | `erDiagram` |
| C4 architecture | `C4Context`, `C4Container`, `C4Component`, `C4Dynamic`, `C4Deployment` |
| Architecture | `architecture-beta` |

Diagram types not in this list (sequence, state, gantt, pie, journey, gitGraph, mindmap, etc.) are not natively supported by Trellis. However, the **VS Code extension falls back to Mermaid.js** rendering for these types, so you can still preview them with Mermaid's default layout. The CLI and other tools will show an error for unsupported types.

---

## Flowchart support

### Node shapes

| Syntax | Shape |
|---|---|
| `id[text]` | Rectangle |
| `id(text)` | Rounded rectangle |
| `id([text])` | Stadium |
| `id((text))` | Circle |
| `id(((text)))` | Double circle |
| `id{text}` | Diamond |
| `id{{text}}` | Hexagon |
| `id[[text]]` | Subroutine |
| `id[(text)]` | Cylinder |
| `id[/text/]` | Parallelogram |
| `id[\text\]` | Parallelogram (alt) |
| `id[/text\]` | Trapezoid |
| `id[\text/]` | Trapezoid (alt) |
| `id>text]` | Asymmetric |

### Edges

Solid, dotted, and thick arrows, with or without arrowheads and labels:

```
A --> B            solid arrow
A --- B            solid line, no arrowhead
A -.-> B           dotted arrow
A -.- B            dotted line
A ==> B            thick arrow
A === B            thick line
A -->|text| B      labelled arrow
A --text--> B      inline-label arrow
A -.text.-> B      labelled dotted arrow
A ==text==> B      labelled thick arrow
```

Multiple sources/targets with `&` are supported:

```
a & b & c --> d
```

### Self-loops

Nodes can connect to themselves via self-loops (e.g., `A --> A`). Trellis renders these as visible staple-shaped loops around the node. Multiple self-loops on the same node fan out to avoid overlap:

```
A --> A
B --> B
B --> B    (this second self-loop appears on the opposite side)
```

Self-loops work across all diagram types (flowchart, class, ER, C4).

### Subgraphs

`subgraph ID [label] … end` blocks are supported, including a bare quoted title with no separate id (`subgraph "Title"`).

### Markdown labels

Node and edge labels support inline markdown when delimited by `` "` ``…`` `" `` — Mermaid's markdown-string syntax:

```
A("`The **cat** in the hat`") -- "`Bold **edge label**`" --> B
```

Supported subset: **bold** (`**text**`), *italic* (`*text*`), and line breaks — matching Mermaid's `htmlLabels: false` rendering. Links, code spans, lists, headings, and strikethrough are out of scope (Mermaid itself rejects them in markdown strings), and a leading list/heading marker (`5. Deploy`, `# Stage 1`, `- item`) is preserved as literal text rather than reinterpreted. A literal line break inside the backticks becomes a line break in the rendered label. Long markdown labels wrap at word boundaries, configurable via `markdown_wrap_width` (default `200.0` px; `0.0` disables wrapping). Plain (non-markdown, non-quoted-string) labels are unaffected — this only applies to the `` "` … `" `` form.

Supported across every output format: SVG and PNG render true bold/italic; `drawio` export sets `html=1` with `<b>`/`<i>` markup; `ascii` output and the `html` inspector's node/edge data show the plain text with styling stripped.

### Emoji

Emoji work in node and edge labels, including multi-code-point sequences such as ZWJ families, skin-tone modifiers, flags, and keycaps. Each emoji is sized as one glyph, so labels with emoji keep their layout. SVG output relies on the viewer's emoji font. PNG output embeds Noto Color Emoji, so emoji render in colour on every host instead of as placeholder boxes.

```
flowchart LR
    start(["🚀 Start"]) -- "✅ valid" --> ship["📦 Ship to 🇩🇪"]
```

### Limitations

These are parsed but **ignored** — they don't error, but they have no visual effect:

- `style …` — inline node styling
- `classDef …` / `class …` — CSS-style classes
- `linkStyle …` — per-edge styling
- `click …` — click interactions / links

Also not yet supported (on the roadmap):

- **Custom shape strings** (the newer `id@{ shape: … }` syntax).
- **Mindmap diagrams** — markdown labels are supported in the underlying model and expected to extend here without rework.

> Trellis controls colour and appearance through [themes](cli#themes) and config, not inline Mermaid `style`/`classDef` directives.

---

## Entity-relationship support

Entities render with their attributes as a Mermaid-style table: a bold name header, then one row per attribute split into type, name, keys and comment columns. A column appears only when at least one attribute of that entity uses it. Composite keys are shown joined, for example `PK,FK`. An entity with no attributes is a plain box with its name centred.

The layout is set with `er_attribute_layout` in the CLI config (`Table` or `Text`), or the `trellis.er.attributeLayout` setting in the VS Code extension. `Text` keeps the one-line-per-attribute rendering from earlier releases.

> **Upgrade note.** `Table` is the default, so existing ER diagrams look different after this change. Set `er_attribute_layout = "Text"` to keep the previous look.

---

## C4 support

Trellis supports the standard Mermaid C4 vocabulary — `Person`, `System`, `Container`, `Component` (with their `Db`, `Queue`, and `_Ext` variants), boundaries (`Enterprise_Boundary`, `System_Boundary`, `Container_Boundary`, and generic `Boundary`), deployment nodes (`Deployment_Node`, `Node`, `Node_L`, `Node_R`), and relationships (`Rel`, `BiRel`, directional `Rel_U/D/L/R`, `Rel_Back`, `UpdateLayoutConfig`).

### Supplementary node types

On top of standard Mermaid, Trellis adds extra `Container`-family node types with purpose-specific shapes. Each also has an `_Ext` (external) variant.

| Keyword | `_Ext` variant | Use for |
|---|---|---|
| `ContainerApp` | `ContainerApp_Ext` | Application / service container |
| `ContainerFrontend` | `ContainerFrontend_Ext` | Frontend / UI container |
| `ContainerGateway` | `ContainerGateway_Ext` | API gateway / edge router |
| `ContainerFolder` | `ContainerFolder_Ext` | Config / file storage |
| `ContainerBucket` | `ContainerBucket_Ext` | Object / blob storage |

**Example:**

```
C4Container
    ContainerGateway(gw, "API Gateway", "Kong", "Routes all traffic")
    ContainerApp(app, "Web App", "Node.js", "Serves the UI")
    ContainerBucket(s3, "Assets", "S3", "Static assets")
    ContainerFolder(cfg, "Config", "YAML", "App config files")
    Rel(gw, app, "Forwards to")
    Rel(app, s3, "Reads assets from")
```

These keywords are Trellis extensions — they render in Trellis but are not part of the official Mermaid C4 specification.

### Custom container shapes with `c4role`

To keep a diagram fully compatible with other Mermaid renderers, write a plain `Container` (or `Container_Ext`) and put a `%% trellis c4role <role>` comment directly above it. Trellis draws the custom shape; every other renderer sees a standard container.

| Role | Renders as |
|---|---|
| `app` | `ContainerApp` |
| `frontend` | `ContainerFrontend` |
| `gateway` | `ContainerGateway` |
| `folder` | `ContainerFolder` |
| `bucket` | `ContainerBucket` |

Roles are case-insensitive. A `Container_Ext` keeps its external styling (for example `ContainerBucket_Ext`).

```
C4Container
    %% trellis c4role gateway
    Container(gw, "API Gateway", "Kong", "Routes all traffic")
    %% trellis c4role bucket
    Container(s3, "Assets", "S3", "Static assets")
    Rel(gw, s3, "Serves assets from")
```

`c4role` on any other element (a `Person`, a `ContainerDb`, a non-C4 diagram) has no effect and produces a warning in `trellis validate`.

> **Argument order:** `ContainerApp` and `ContainerFrontend` take their arguments in the same order as every other container — `(alias, label, technology, description)`. Earlier versions read description before technology, so diagrams with three or more arguments may now show these values swapped back into the right place.

### Focus the business core with `focus`

`%% trellis focus` marks the C4 element or boundary below it as the business core. Trellis then lays the diagram out in concentric regions: the focused core in the centre, auxiliary in-scope nodes (databases, queues) around it, external nodes and frontends or gateways next, and actors on the outside. Empty regions take no space.

```
C4Container
    %% trellis focus
    System_Boundary(sb, "Order Platform") {
        %% trellis focus
        Container(api, "Order API", "Go", "Core business logic")
        ContainerDb(db, "Orders DB", "PostgreSQL", "Order records")
    }
    Person(customer, "Customer", "Places orders")
    Rel(customer, api, "Places orders")
    Rel(api, db, "Reads and writes")
```

`focus` takes no argument and can be repeated to focus several targets. It only applies to C4 diagrams. Region-based placement is chosen automatically when a diagram has a `focus` command; to force it, or to turn it off, set `c4_diagram` under `[placement]` in the config (see [Configuration](cli#configuration)).

### Generic boundaries

Use `Boundary(alias, label, type)` to create a custom-typed boundary. The type text appears below the boundary label, and Trellis renders the boundary with a dashed stroke (configurable via `c4_boundary_dashed` in the [configuration](cli#configuration)):

```
C4Container
    Boundary(custom, "Custom Scope", "Authorization Layer")
    Person(user, "User")
    Container(app, "Application")
    Rel(user, app, "Uses")
```

The `Boundary()` syntax is a Mermaid-standard generic element that Trellis now renders with full C4 styling. Omit the type or pass an empty string to use a default "[Boundary]" label instead.

---

## Architecture (`architecture-beta`) support

Trellis renders Mermaid `architecture-beta` diagrams with `group`, `service`, and `junction` elements, orthogonal edge routing, and optional icons. Draw.io export writes architecture diagrams as swimlane containers with embedded icons.

```
architecture-beta
    group cloud(logos:aws)[Cloud]
    service db(logos:postgresql)[Database] in cloud
    service api(logos:aws-lambda)[API] in cloud
    api:R --> L:db
```

### Icons

Icons use Iconify `prefix:name` identifiers (e.g. `logos:aws`, `logos:postgresql`). The **CLI and Docker images download icons on demand** from any of the supported Iconify sets and cache them locally:

`mdi`, `logos`, `vscode-icons`, `devicon`, `carbon`, `tabler`, `heroicons`, `lucide`, `ph`, `ri`, `bi`, `fa`, `fa6-solid`, `fa6-brands`, `simple-icons`, `material-symbols`, `fluent`, `ant-design`

Only these prefixes are allowed — downloads from arbitrary hosts/paths are blocked, and fetched SVGs are size-capped and content-scanned before embedding.

> **VS Code extension:** the extension ships a **built-in icon set only** (`mdi:*` and `logos:aws-*`). It does not download icons on demand. Diagrams using other Iconify prefixes render their icons only via the CLI or Docker. See [Troubleshooting → Icons don't appear in the VS Code preview](troubleshooting#icons-dont-appear-in-the-vs-code-preview).

---

## Trellis commands

On top of standard Mermaid syntax, Trellis also reads `%% trellis <command> <argument>` comments — plain comments to every other renderer, so output stays 100% Mermaid-compatible. Full command reference (currently: `tag`, `c4role`, `focus`) and how to get an AI agent to use them: [Prompting Your AI Agent](ai-agents).
