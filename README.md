# Interactive Process Navigator

An interactive replacement for long-form process documentation and standalone BPMN
diagrams. Instead of reading a whole process document, a user answers a few short
questions. Each answer decides the next step, only the relevant branch is shown, and
the guide ends with the outcome plus a link to the official document in SharePoint.

Two modes ship in one file:

| Mode | For | What it does |
| --- | --- | --- |
| **Guide** | Managers and colleagues from other departments | One question per screen, back/restart, collapsible process overview, outcome with the SharePoint link |
| **Admin** | Process owners | Flow diagram, node-by-node property editor, live validation, JSON import/export, preview |

## Running it

Open `index.html` in any modern browser — double-clicking the file is enough.
There is no build step, no server, no backend, no database and no external
dependency. It works offline from `file://`.

To share it with a department, copy `index.html` to any web server or a SharePoint
document library and send the link. Admin mode is reachable at `index.html#admin`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole application: markup, CSS, navigation engine, admin editor, and the process definition embedded as JSON |
| `process-config.json` | The same process definition as a standalone file, for version control, review and import |
| `mockups/` | The interface references this prototype was built from |

`index.html` is self-contained on purpose: a browser cannot `fetch` a local JSON file
from `file://`, so the definition is embedded in a
`<script type="application/json" id="process-config">` block. `process-config.json`
holds an identical copy so the process can be diffed and reviewed in Git.
**When you change one, change the other.**

## Where the active configuration comes from

Precedence, highest first:

1. **A local draft** in this browser's `localStorage`, created by editing in Admin mode.
2. **The embedded JSON** in `index.html`.

When a local draft is active, the header shows a **Local draft** chip. This matters:
if you edit the JSON in the file but your browser still holds a draft, you will not
see your change. Use **Reset to sample** in Admin mode to discard the draft. Drafts
never leave the browser — they are not shared with anyone and are not uploaded.

## Editing the process

### Option A — Admin mode (no JSON knowledge needed)

1. Open the app and click **Admin**.
2. Pick a node in the diagram or the list on the left.
3. Edit it in the properties panel on the right.
4. Watch the **Validation** panel; click any finding to jump to the node it concerns.
5. Click **Preview guide** to walk the process as an end user would.
6. Click **Export JSON**, then replace `process-config.json` and the JSON block in
   `index.html` with the exported content, and commit.

Renaming a node ID rewrites every reference to it. Deleting a node clears the
references pointing at it, so validation reports them instead of the guide breaking.

### Option B — edit the JSON directly

Edit the `<script type="application/json" id="process-config">` block in `index.html`
(and the matching `process-config.json`), or paste JSON into the **JSON** tab in Admin
mode and click **Apply changes**.

## Process definition format

```jsonc
{
  "processId": "PROC-PR-001",
  "processName": "Purchase Requisition",
  "processSubtitle": "Procurement intake guide",
  "description": "Shown on the welcome screen.",
  "purpose": "Why the guide exists; shown under the description.",
  "estimatedMinutes": 3,
  "configurationStatus": "SAMPLE",      // shows a "Sample configuration" chip; remove when live
  "configurationNote": "Shown as a notice on the welcome screen while status is SAMPLE.",
  "documentNote": "Footnote under the SharePoint link on every outcome.",
  "startNode": "START",
  "nodes": { }
}
```

### Node types

| Type | Shown to the user | Required fields | Routing |
| --- | --- | --- | --- |
| `START` | No | `nextNode` | Always to `nextNode` |
| `QUESTION` | Yes | `title`, `answers[]` | Each answer has its own `nextNode` |
| `DECISION` | No | `branches[]` and/or `defaultNode` | First matching branch wins, else `defaultNode` |
| `INFORMATION` | Yes | `title`, `nextNode` | Always to `nextNode` |
| `ACTION` | Yes | `title`, `nextNode` | Always to `nextNode` |
| `END` | Yes | `message` | Terminates; shows the outcome and the document link |

`START` and `DECISION` are invisible plumbing: the engine resolves them and moves
straight on, so the user only ever sees questions, information, activities and the
outcome.

### QUESTION

```json
"Q_VALUE": {
  "type": "QUESTION",
  "title": "What is the estimated total value?",
  "help": "Optional explanation shown under the question.",
  "variable": "value_band",
  "layout": "list",
  "infoLink": { "label": "How to estimate contract value", "url": "" },
  "answers": [
    { "label": "Up to 5,000 EUR", "value": "low", "description": "Low-value request",
      "icon": "euro", "nextNode": "D_IT_PATH" }
  ]
}
```

- `variable` is the name decisions read the answer through. It defaults to the node ID.
- `value` is what decisions compare against; it defaults to `label`. Keep values stable
  when you reword a label, otherwise the decisions that read them stop matching.
- `layout` is `cards`, `list`, or omitted for automatic (cards for up to four short
  options, a list otherwise).
- `infoLink` with an empty `url` is hidden from users rather than rendered as a dead
  link. Validation reports it as a notice.
- `icon` accepts: `pie` (default), `box`, `wrench`, `monitor`, `plane`, `euro`, `star`,
  `check`, `x`, `help`, `shield`, `globe`, `users`, `search`, `doc`, `clock`, `alert`,
  `info`, `flag`, `user`, `target`, `list`.

### DECISION

```json
"D_VALUE_BAND": {
  "type": "DECISION",
  "label": "Route by order value",
  "branches": [
    { "when": { "variable": "value_band", "equals": "low" },
      "nextNode": "Q_CATALOGUE", "label": "Up to 5,000 EUR" }
  ],
  "defaultNode": "Q_FRAMEWORK"
}
```

Branches are evaluated in order and the first match wins. `label` only appears in the
admin diagram. **Always set `defaultNode`** — without it, a user whose answers match no
branch reaches a dead end, and validation warns about exactly that.

Condition operators:

| Condition | Matches when |
| --- | --- |
| `{"variable":"v","equals":"x"}` | `v` is exactly `x` |
| `{"variable":"v","notEquals":"x"}` | `v` is anything but `x` |
| `{"variable":"v","in":["a","b"]}` | `v` is one of the listed values |
| `{"variable":"v","notIn":["a"]}` | `v` is none of the listed values |
| `{"variable":"v","isSet":true}` | `v` has been answered (`false` for not answered) |
| `{"all":[ … ]}` | every nested condition matches |
| `{"any":[ … ]}` | at least one nested condition matches |

`all` and `any` nest, so `{"all":[{"any":[…]},{…}]}` is valid.

### INFORMATION and ACTION

```json
"ACTION_SECURITY_ASSESSMENT": {
  "type": "ACTION",
  "title": "Request the security and privacy assessment",
  "body": "Complete this before you submit the requisition for approval.",
  "steps": ["First step", "Second step"],
  "owner": "IT Security and Data Privacy",
  "continueLabel": "Continue",
  "nextNode": "D_VALUE_BAND"
}
```

`INFORMATION` uses `points[]` for its bullet list; `ACTION` uses `steps[]`, which are
numbered, and `owner` for who is responsible. Every `ACTION` the user passes through is
collected and repeated on the outcome screen under *Activities required before approval*.

### END and the SharePoint link

```json
"END_THREE_BIDS": {
  "type": "END",
  "outcomeLabel": "Comparative bidding",
  "message": "Collect comparative bids before the requisition is approved.",
  "detail": "Longer explanation under the headline.",
  "nextSteps": ["What the user does next"],
  "documentTitle": "Comparative Bidding Procedure",
  "sharePointUrl": "",
  "contact": "Your Procurement business partner"
}
```

**Setting the document link:** paste the full URL into `sharePointUrl`, or into the
*SharePoint URL* field of the endpoint in Admin mode. It must start with `https://`.

Every endpoint in the shipped sample has an empty `sharePointUrl` on purpose — no URLs
have been invented. An endpoint with no URL shows a clearly-marked placeholder naming
the field and the node ID to fill in, instead of a broken or fabricated link. Once a
URL is set, that endpoint shows an **Open in SharePoint** button that opens in a new
tab. Links are plain hyperlinks: the app does not talk to the SharePoint API, so a
user's existing access rights apply unchanged.

## Validation

Admin mode validates continuously and reports three levels:

- **Errors** break the guide: unknown node types, routes pointing at nodes that do not
  exist, questions with no answers, missing start node, no `END` at all, information or
  activity steps with no next step, SharePoint URLs that are not `http(s)`.
- **Warnings** are things to fix before go-live: unconfigured SharePoint URLs,
  decisions without a default route, unreachable nodes, decisions reading a variable
  that no question writes, two answers sharing one value.
- **Notices** are informational, such as an information link with no URL.

## Behaviour worth knowing

- **Back navigation recalculates everything.** Answers are derived from the visited
  path, never cached separately, so going back and changing an answer discards the
  whole downstream path and re-routes from that point. Going back and re-answering
  produces exactly the same result as answering that way from the start.
- **Progress is counted in questions**, with the worst case for the answers given so
  far as the denominator. It tightens as the user answers and does not run backwards.
  An informational screen deliberately does not move the bar — nothing was answered.
- **Loops are allowed.** A node may route back to an earlier question (the sample does
  this for "I'm not sure, show me how to check"). The engine, the progress estimate and
  the diagram all handle cycles.
- **Broken configurations fail softly.** A dangling reference, a decision with no
  matching route or a routing loop shows an explanatory screen naming the offending
  node, with Back, Restart and Open admin mode — it does not break the page.
- **Accessibility.** Answers are a keyboard-navigable radio group (arrow keys move,
  Enter confirms), the progress bar is a labelled `progressbar`, each new step is
  announced to screen readers, focus is visible throughout, and `prefers-reduced-motion`
  is respected.

## The sample process

A procurement intake process: 33 nodes, 8 questions, 4 decisions, 7 information steps,
6 activities and 7 outcomes, giving 201 distinct paths. The content is illustrative —
thresholds, rules and wording are invented for the prototype and must be replaced with
approved process content before go-live. That is what `configurationStatus: "SAMPLE"`
and the welcome-screen notice are for.

Three representative paths:

1. Goods, up to 5,000 EUR, in the catalogue → **order from the catalogue**.
2. Software, 5,000–50,000 EUR, handles confidential data → security assessment and
   export classification → **collect three comparative bids**.
3. Services, above 500,000 EUR → **strategic sourcing and board approval**.

## Limitations

This is a front-end prototype. It deliberately does not include: a backend, user
accounts, SharePoint or BPMN-engine integration, multi-process selection, analytics, or
server-side persistence of admin edits. Admin edits live in the browser until exported.
