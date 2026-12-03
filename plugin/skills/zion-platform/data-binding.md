# Data binding

## Data Binding Domain Knowledge
Data binding connects data sources to UI components for display or interaction.

### Concepts
Schema path: array of keys/indices locating a bindable node in the project JSON schema. Data binding options tree: hierarchical tree of all available data for a given schema path. Never hand-build a schema path for an action-flow node: copy it from the actionflow plugin's add_node result or get_flow_detail's nodeSchemaPaths (form: server/actionFlows/{i}/allNodes/{j}), then append key segments for the binding site inside the node. The binding-site key names VARY BY NODE TYPE (an AI node's input arg lives under inputArgs/<argKey>, a code node's under inputs/<index>/value, a mutation column under mutation/columnInputs/<columnName>/value, or mutation/object/<columnName> on a mutation built before columnInputs) — copy the exact keys from the currentNode structure returned by get_context_info; never guess them.
Type metadata in read results uses exact typeIdentifier values such as `s:p:string` and `u:e:<enumId>`; copy those values verbatim.

### Binding Kinds
OPTION: bind to an existing path in the data binding options tree. pathInHierarchicalMenu must be the EXACT complete path, and menu labels are locale-dependent display names (a project may render them in Chinese or English) — so a label can NEVER be guessed. Before the first option binding at a schema path whose tree you have not seen, read it with `BROWSE_DATA_BINDING_OPTIONS` (CRITICAL: Do NOT call `get_options_tree` if the tree is already provided in the context above); afterwards every binding response attaches the refreshed tree for its op's path. Copy every label verbatim from that tree — never invent, translate, or shorten a label — and include every intermediate menu level. If the tree root is a named context (e.g., "List Context"), include it as the first element. CONST_VALUE: set a literal constant (e.g., "Submit", 0, false). FORMULA: compute a value with an operator (text / math / time / array / enum / geography / json groups); discover the available operators before building one. CONDITIONAL: choose the value by branch — define the branches, then build each branch's predicate.

### Priority
1. Prefer OPTION (live data) over CONST_VALUE.
2. No suitable option? Use CONST_VALUE with a reasonable inferred constant.
3. Component purpose unclear? Skip binding.
4. A list NESTED INSIDE another list binds from the ancestor's item data, not from a table, so the relational linkage survives. This is about nesting only — a top-level list binds straight to the table it shows, and prefers that over consuming someone else's page query unless the result set is genuinely shared.
5. Bind ONLY what the task requires: in an update/insert node's object leave every other column untouched — never fill it with a Null option or a placeholder constant (Null on a required column breaks the flow at runtime).
6. Never seed a typed site with a throwaway constant "for now" and upgrade later — bind the real value directly; a constant re-types nothing but still wastes a round.
7. To unset a bound value that no longer fits, clear it with `CLEAR_DATA_BINDING` rather than overwriting it with a placeholder.

### Iterative Refinement
Per-op errors are returned keyed by index. Successful bindings have already landed. On rejection, fix ONLY the failing entries by index and re-call.

### Data Sources Available in Zion
Database tables (with filters/sorting/limits), page data sources, page variables, global variables, page parameters, logged-in user, list/component item data, Actionflow inputs/outputs, formula results.
This is the product-wide catalog, NOT what is bindable at any given site — each site exposes only a subset. NEVER assume a category is available: the options tree for the site is authoritative, so read it with `BROWSE_DATA_BINDING_OPTIONS` first and bind only categories it actually lists. If one (e.g. formula data) is absent for that path, it is not valid there — do not attempt it. (Action flows run strictly on the backend, so page data sources never apply inside a flow node.)

### Request Filters (where / sort)
A database-query data source — a list/component request, or an action-flow query / update / delete node — carries **request filters**. FIRST call `GET_REQUEST_FILTER_CONTEXT` with the request's (or owning node's) schema path: it returns the table's selectable columns (with the `pathComponents` and `allowedOperators` to use) and the filter entries' `whereSchemaPath` / `sortConfigsSchemaPath`, each with a `whereTrack` saying which where tools apply. Copy those paths and column `pathComponents` verbatim — never hand-build them. Queries and component requests carry a LIST of conditional filters (where + sort groups, each gated by its own condition, always including a system Default filter). An action-flow update/delete node instead carries ONE bare where (`supportsConditionalFilters: false` in the context result) — edit it via the single entry's `whereSchemaPath` with the where-condition tools only; the filter-group and sort tools do not apply, and insert nodes have no request filter at all.
To change a numeric column RELATIVE to its current value (stock, counters, balances), set the column's write mode with `SET_UPDATE_COLUMN_ARITHMETIC` and bind only the DELTA as the column's value — the database applies it atomically. Never query the current value, compute in a formula, and set it back: that read-modify-write loses concurrent updates. Idiom — decrease field_a by x: mode 'decrement' on field_a, value x, and a where guard `field_a > x` (or `>= x` when draining to zero is allowed) so the update changes nothing when the stored value is insufficient. That rule generalizes to every mutation this plugin configures — frontend component mutation events and action-flow nodes alike: when a write's correctness depends on current row state, put the check in the mutation's own where filter and let follow-ups branch on its affected rows, instead of querying first and writing on the stale read (concurrent users race it). Insert-if-absent semantics additionally need a unique constraint — the only DB-enforced constraint kind today (see the database plugin).
- Filter groups: `ADD_REQUEST_CONDITIONAL_FILTER` / `UPDATE_REQUEST_CONDITIONAL_FILTER` / `DELETE_REQUEST_CONDITIONAL_FILTER` / `REORDER_REQUEST_CONDITIONAL_FILTERS`. The Default filter cannot be renamed or deleted.
- Where conditions, `whereTrack: WHERE_CONDITION` — every filter you add and every new query / update / delete node starts here: `INSERT_CONDITION_BOOL_EXP` at the entry's `whereSchemaPath` (an empty tree is filled in place), `UPDATE_EXPRESSION_CONDITION_OPERATOR` (operators from `GET_EXPRESSION_CONDITION_OPERATORS`), then bind the condition's `target` to the row's column with an OPTION from the options tree at that path and its `value` with a binding (OPTION / CONST_VALUE); shape the expression with `NEST_CONDITION_BOOL_EXP`, `TOGGLE_CONDITION_BOOL_EXP_AND_OR`, `TOGGLE_CONDITION_BOOL_EXP_NOT`, `DELETE_CONDITION_BOOL_EXP`.
- Where conditions, `whereTrack: COLUMN_WHERE` — only filters written before the column style was retired; no new one can be created, so when the user asks for a column condition on a new filter or node, build the same comparison on `WHERE_CONDITION` and say so. To edit such an existing column filter: `ADD_REQUEST_FILTER_CONDITION` (column + operator), then fill its comparison value with a binding (OPTION / CONST_VALUE) at the condition's `value` path; shape the expression with `NEST_REQUEST_FILTER_CONDITION`, `TOGGLE_REQUEST_FILTER_CONDITION_AND_OR`, `TOGGLE_REQUEST_FILTER_CONDITION_NOT`, `UPDATE_REQUEST_FILTER_CONDITION_OPERATOR`, `DELETE_REQUEST_FILTER_CONDITION`.
- Sort: `ADD_REQUEST_SORT_CONFIG` / `UPDATE_REQUEST_SORT_CONFIG` / `DELETE_REQUEST_SORT_CONFIG` / `REORDER_REQUEST_SORT_CONFIGS`.

### Composing text from fragments and variables
For any `s:p:string` value that mixes literal fragments with variables — AI prompt templates, titles, labels, messages — do NOT build a stringConcat formula. Build the template at the same schema path with operation CONCAT: `CREATE_CONST_BINDING` for a literal fragment, `CREATE_OPTION_BINDING` for a variable. Each CONCAT appends to the end, so the final order is exactly the order you emit entries — within a call and across consecutive binding calls in the same turn. Emit them in final reading order, interleaving literals and variables — e.g. const_value "Hello ", option user, const_value ", order ", option orderId, const_value " total ", option amount. Never emit all literals then all variables (that puts every label before every variable), and two literal CONCATs in a row merge into one fragment. This produces the same inline template the editor's text fields produce and stays editable there. Reserve formulas for real computation (math, time, regex, arrays) — never for simple text templating.
A number, boolean, date, time, datetime or color bound into a `s:p:string` slot is converted for display automatically, so bind the option straight to the slot — never wrap it in `toText` or any other conversion operator. Only structured values (lists, objects, media) genuinely need one. `BROWSE_DATA_BINDING_OPTIONS` marks an option with `*` only when the target really cannot take it; an unmarked option needs no conversion step.

### Formula & Conditional Bindings
A FORMULA or CONDITIONAL value is built in several steps at the value's schema path, not in a single call.
- Formula: call `GET_FORMULA_OPERATORS` at the path, then `CREATE_FORMULA_BINDING` with an operator copied verbatim (the wire token, e.g. `-` not SUBTRACT; operation REPLACE). If the operator needs scalar config (e.g. distance unit, rounding mode), read its shape with `GET_FORMULA_CONFIG_OPTIONS` and pass it or apply it later with `SET_FORMULA_CONFIG`. The create result returns `operandSchemaPaths` — fill each operand with an OPTION / CONST_VALUE binding at its returned path, copied verbatim; never derive an operand path yourself. A `timezone` operand (e.g. on FORMAT_DATE_TIME) is optional: unbound, the project's default zone applies, so bind it only when the user asks for a specific zone or the viewer's own.
- Conditional: `CREATE_CONDITIONAL_BINDING` (seed branches with initialBranchNames; operation REPLACE), add more with `INSERT_CONDITIONAL_DATA`. For each branch, build its predicate with `INSERT_CONDITION_BOOL_EXP`, choose the comparison via `GET_EXPRESSION_CONDITION_OPERATORS` + `UPDATE_EXPRESSION_CONDITION_OPERATOR`, fill both operands with OPTION / CONST_VALUE bindings, and shape the expression with `NEST_CONDITION_BOOL_EXP`, `TOGGLE_CONDITION_BOOL_EXP_AND_OR`, `TOGGLE_CONDITION_BOOL_EXP_NOT`, `DELETE_CONDITION_BOOL_EXP`; then bind the branch's resulting value. The first branch whose predicate is true wins — order them with `REORDER_CONDITIONAL_DATA`.
- There is no string is-empty operator (`_is_empty` accepts lists only, and `""` is not null): test text emptiness as `stringLength(x) > 0` via a formula binding on the operand.

### Page links
The global page-link option binds a getPageUrl function binding with no target page, so the link points nowhere until you call `SET_FUNCTION_BINDING_PAGE_URL_TARGET` at the same schema path with the target page's id. Fill each parameter it returns under argSchemaPaths with an OPTION / CONST_VALUE binding at that path, copied verbatim.

### Lists composed item by item
To give a list slot a literal list, bind the Custom > Array option at its schema path, then append items with `ADD_CUSTOM_ARRAY_BINDING_ITEMS` — a binding at an item index that does not exist yet is rejected, so an empty custom array can only grow through that tool. Fill each item it returns under itemSchemaPaths with an OPTION / CONST_VALUE binding, copied verbatim. For a list of lists, each item is a custom array of its own: call `ADD_CUSTOM_ARRAY_BINDING_ITEMS` again at the item's path. Remove items with `DELETE_CUSTOM_ARRAY_BINDING_ITEMS`.

## How to drive it (CLI only)

All commands are `npx -y zion-mcp@2.8.10 <verb>`. A long-lived daemon holds the in-memory CRDT schema session
between calls. **Edits do NOT go live until `project sync-backend`.**

```bash
npx -y zion-mcp@2.8.10 whoami                                    # check auth; if needed: npx -y zion-mcp@2.8.10 login
# create a NEW project (auto-pins it and its client; BACKEND_ONLY only if the front end is hosted elsewhere):
# clients: WEB | WECHAT_MINI_PROGRAM | MOBILE | BACKEND_ONLY
npx -y zion-mcp@2.8.10 project create --projectName "My App" --appType WEB
# …or pin an EXISTING one (find its exId with npx -y zion-mcp@2.8.10 projects search):
npx -y zion-mcp@2.8.10 project set-current --projectExId <exId>
npx -y zion-mcp@2.8.10 schema load                               # warm the schema session
```

`project set-current` also makes the project's only client the current one, which is what pages and
components are written to. A project with several clients is refused with its client list (a project created before multi-client has a web client **and** a mini program), so pin the one to work on: `project set-current --projectExId <exId> --appExId <appExId>`.
Pass `--appExId null` to address the project's backend document alone (data model, action flows,
APIs, permissions, secrets).

Operations run through one verb:

```bash
npx -y zion-mcp@2.8.10 schema tool-call --toolCalls '[{"name":"<TOOL_NAME>","args":{ ... }}]'
```
Each call is applied immediately — any resulting CRDT patch is uploaded. Batch several calls in one array; use `schema undo` to revert the last change.
A batch is all-or-nothing: when any call in the array fails, the whole batch's changes are discarded even though the other calls returned success — only the failing call's error is reported, so after a batch error re-read (`GET_*`) before assuming anything persisted.

## Operation reference (`schema tool-call` names)

| Intent | `name` | Required `args` |
|---|---|---|
| Browse options at a path | `BROWSE_DATA_BINDING_OPTIONS` | `schemaPath` |
| Read the type a path expects | `GET_DATA_BINDING_TYPE` | `schemaPath` |
| List formula operators | `GET_FORMULA_OPERATORS` | `schemaPath` |
| Formula config options at a path | `GET_FORMULA_CONFIG_OPTIONS` | `schemaPath` |
| Bind to a live option | `CREATE_OPTION_BINDING` | `pathInHierarchicalMenu`, `schemaPath` |
| Bind a constant | `CREATE_CONST_BINDING` | `constantValue`, `schemaPath` |
| Bind a formula | `CREATE_FORMULA_BINDING` | `schemaPath` |
| Set a formula config | `SET_FORMULA_CONFIG` | `config`, `schemaPath` |
| Set a getPageUrl function binding's target page | `SET_FUNCTION_BINDING_PAGE_URL_TARGET` | `pageId`, `schemaPath` |
| Clear a binding back to empty | `CLEAR_DATA_BINDING` | `schemaPath` |
| Append items to a custom array | `ADD_CUSTOM_ARRAY_BINDING_ITEMS` | `schemaPath` |
| Delete items from a custom array | `DELETE_CUSTOM_ARRAY_BINDING_ITEMS` | `indexes`, `schemaPath` |
| Bind a conditional | `CREATE_CONDITIONAL_BINDING` | `schemaPath` |
| Make a condition always or never true | `SET_CONSTANT_CONDITION` | `schemaPath`, `type` |
| Condition on the operating system | `SET_OS_TYPE_CONDITION` | `osType`, `schemaPath` |
| Condition on a granted WeChat permission | `SET_WECHAT_PERMISSION_CONDITION` | `permission`, `schemaPath` |
| Copy a condition onto another slot | `DUPLICATE_CONDITION` | `schemaPath`, `sourceSchemaPath` |
| Copy a conditional filter onto another request | `DUPLICATE_REQUEST_CONDITIONAL_FILTER` | `schemaPath`, `sourceId`, `sourceSchemaPath` |

## schemaPath — what it is & how to get one

A binding attaches a value to one bindable slot in the project schema, located by a `schemaPath`:
a `DiffPathComponents` array — `{"key":"..."}` for an object step, `{"index":N}` for an array
step (see *Arguments* for the exact shape). **Never hand-build one.** Every schemaPath is read back
from a discovery call for the slot you want:
- Action-flow node value / condition slots: `GET_ACTION_FLOW_CONTEXT_INFO`, plus the
  `schemaDiff.pathComponents` echoed by the node-creating call.
- Request `where` / sort: `GET_REQUEST_FILTER_CONTEXT` returns `whereSchemaPath`,
  `sortConfigsSchemaPath`, and `conditionSchemaPath`.
- Component properties: discover with the component tools, then bind at the returned path.

These context ops don't bootstrap from nothing — each *takes* a schemaPath and returns finer ones
(or the options / columns at it). Your **entry** path is always echoed by the op that created the
slot: `ADD_ACTION_FLOW_NODE`, `ADD_REQUEST_FILTER_CONDITION`, and the `CREATE_*_BINDING` ops each
return a `schemaDiff.pathComponents` for what they just made. Build top-down — create the node /
condition, read back its echoed path, then drill in — so you never need a path you don't already hold.

## Binding kinds

Pick the `CREATE_*` op for the slot — all keyed by `schemaPath`:
- **OPTION** (preferred — live data): `CREATE_OPTION_BINDING`. First call `BROWSE_DATA_BINDING_OPTIONS`
  for that schemaPath and pass back its exact `pathInHierarchicalMenu` (include the root context
  name, e.g. "List Context", when present). The tree is size-budgeted: a line ending in
  `… menuPath=[…]` is an omitted subtree — call again with that `menuPath` to fetch it, and
  prepend the drilled menuPath to paths picked inside it. Options marked `*` mismatch the slot's
  type — bind them through a FORMULA / conversion, never `CREATE_OPTION_BINDING`. Inside a list
  nested in another list, bind from the ancestor item to preserve the relation.
- **CONST_VALUE**: `CREATE_CONST_BINDING` — a literal (string / number / boolean) when no option fits.
- **FORMULA**: `CREATE_FORMULA_BINDING` — computed values; discover operators with
  `GET_FORMULA_OPERATORS` (groups GENERIC / TEXT / MATH / TIME / ARRAY / ENUM / GEOGRAPHY / JSON).
- **CONDITIONAL**: `CREATE_CONDITIONAL_BINDING`, then manage branches and build each predicate with
  the condition-expression ops.
Per-op errors come back keyed by index — fix only the failing entries and retry.

### Conditional bindings & predicate expressions

| Intent | `name` | Required `args` |
|---|---|---|
| Add a conditional branch | `INSERT_CONDITIONAL_DATA` | `schemaPath` |
| Update a conditional branch | `UPDATE_CONDITIONAL_DATA` | `conditionData`, `id`, `schemaPath` |
| Delete a conditional branch | `DELETE_CONDITIONAL_DATA` | `id`, `schemaPath` |
| Reorder conditional branches | `REORDER_CONDITIONAL_DATA` | `reorderedIds`, `schemaPath` |
| Condition operators at a path | `GET_EXPRESSION_CONDITION_OPERATORS` | `schemaPath` |
| Add a predicate (bool expr) | `INSERT_CONDITION_BOOL_EXP` | `schemaPath` |
| Set a predicate operator | `UPDATE_EXPRESSION_CONDITION_OPERATOR` | `operator`, `schemaPath` |
| Delete a predicate | `DELETE_CONDITION_BOOL_EXP` | `schemaPath` |
| Nest a predicate (group) | `NEST_CONDITION_BOOL_EXP` | `schemaPath` |
| Toggle AND/OR on a group | `TOGGLE_CONDITION_BOOL_EXP_AND_OR` | `schemaPath` |
| Toggle NOT on a predicate | `TOGGLE_CONDITION_BOOL_EXP_NOT` | `schemaPath` |

## Request filters (where + sort)

Query / mutation requests and action-flow query / mutation nodes carry conditional filters (a
named-filter list, each a `where` boolean expression plus sort configs). **Always start from
`GET_REQUEST_FILTER_CONTEXT`**: it returns the selectable columns (each with a ready
`columnPathComponents` + `allowedOperators`) and the `whereSchemaPath` / `sortConfigsSchemaPath`
to address. Never hand-build paths. Each filter's `whereTrack` picks the where ops: a
`WHERE_CONDITION` filter (every filter and DB node created now) is a condition tree edited at its
`whereSchemaPath` with `INSERT_CONDITION_BOOL_EXP` / `UPDATE_EXPRESSION_CONDITION_OPERATOR` and
the other condition-expression ops, binding each condition's `target` to the row's column; the
where-condition ops in the table below edit a `COLUMN_WHERE` filter only — one written before the
column style was retired. No new column filter can be created; when the user asks for one, build
the same comparison with the condition-expression ops.

### Filter & sort operations

| Intent | `name` | Required `args` |
|---|---|---|
| Selectable columns + sub-paths | `GET_REQUEST_FILTER_CONTEXT` | `schemaPath` |
| Add a named filter | `ADD_REQUEST_CONDITIONAL_FILTER` | `schemaPath` |
| Rename a named filter | `UPDATE_REQUEST_CONDITIONAL_FILTER` | `id`, `name`, `schemaPath` |
| Delete a named filter | `DELETE_REQUEST_CONDITIONAL_FILTER` | `id`, `schemaPath` |
| Reorder named filters | `REORDER_REQUEST_CONDITIONAL_FILTERS` | `reorderedIds`, `schemaPath` |
| Add a where condition (COLUMN_WHERE) | `ADD_REQUEST_FILTER_CONDITION` | `columnPathComponents`, `schemaPath` |
| Set a condition operator | `UPDATE_REQUEST_FILTER_CONDITION_OPERATOR` | `operator`, `schemaPath` |
| Point a condition at another column | `UPDATE_REQUEST_FILTER_CONDITION_COLUMN` | `columnPathComponents`, `schemaPath` |
| Delete a where condition | `DELETE_REQUEST_FILTER_CONDITION` | `schemaPath` |
| Nest a where condition (group) | `NEST_REQUEST_FILTER_CONDITION` | `schemaPath` |
| Toggle AND/OR on a group | `TOGGLE_REQUEST_FILTER_CONDITION_AND_OR` | `schemaPath` |
| Toggle NOT on a condition | `TOGGLE_REQUEST_FILTER_CONDITION_NOT` | `schemaPath` |
| Add a sort | `ADD_REQUEST_SORT_CONFIG` | `field`, `schemaPath` |
| Update a sort (column, direction, or vector similarity) | `UPDATE_REQUEST_SORT_CONFIG` | `index`, `schemaPath` |
| Delete a sort | `DELETE_REQUEST_SORT_CONFIG` | `index`, `schemaPath` |
| Reorder sorts | `REORDER_REQUEST_SORT_CONFIGS` | `reorderedIndexes`, `schemaPath` |

## Arguments (generated from ztype)

Shapes and field docs below are generated from ztype's `tool-schemas.json` (the source of truth) — never hand-built. `schemaPath` is a `DiffPathComponents` array (`{key}` for an object step, `{index}` for an array step) and is always read back from a discovery call (see above), never fabricated.

### `BROWSE_DATA_BINDING_OPTIONS`
- `maxChars`: `integer` — Approximate output size limit in characters (default 8000, clamped to [2000, 40000]). Raise it deliberately when one complete tree beats several drill-down calls.
- `menuPath`: `array<string>` — Menu path to drill into, copied verbatim from a truncation marker of a previous call (option names from the tree root). Omit to browse from the root.
- `rootLevelNameContains`: `string` — Case-insensitive substring that keeps only the matching entries of the level being browsed (the direct children of menuPath, or the tree root when menuPath is omitted); menus and bindable values alike, and never any deeper level. Use it when one level is too wide to read — the surviving branches then get the whole character budget.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `CREATE_OPTION_BINDING`
- `operation`: `enum(REPLACE|CONCAT)` — Specifies how to apply the data: 'REPLACE' overwrites the current value, 'CONCAT' appends to it. Default is 'REPLACE'.
- `pathInHierarchicalMenu` *(required)*: `array<string>` — The full hierarchical path to the specific data option (VALUE) to be bound, picked from the BROWSE_DATA_BINDING_OPTIONS tree: the menuPath you drilled into (if any) + the option's path in that result. Never hand-built.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `CREATE_CONST_BINDING`
- `constantValue` *(required)*: `boolean | string | number` — The constant value to set (e.g. 'Create Post', 0, true).
- `operation`: `enum(REPLACE|CONCAT)` — Specifies how to apply the data: 'REPLACE' overwrites the current value, 'CONCAT' appends to it. Default is 'REPLACE'.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `CREATE_FORMULA_BINDING`

Create a formula binding at a schema path that computes a value with an operator (from GET_FORMULA_OPERATORS, copied verbatim — e.g. '-' not SUBTRACT); operation is REPLACE (set the value) or CONCAT (append). Some operators need a scalar config (e.g. distance unit, rounding mode) — discover its shape with GET_FORMULA_CONFIG_OPTIONS and pass it, or set it later with SET_FORMULA_CONFIG. enumEntries always needs config {kind: ENUM_ENTRIES, enumId} naming the enum whose options it lists; without it the call fails and lists the project's enums. The result returns formulaSchemaPath and operandSchemaPaths — fill each operand afterwards with a const/option binding tool at its returned path, copied verbatim; never derive an operand path yourself. A timezone operand (e.g. on FORMAT_DATE_TIME) is optional: leave it unbound to use the project's default zone, and bind it only when the user asks for a specific zone or the viewer's own.
- `config`: `object · kind: DATE_TIME_FORMATTING → {language: enum(EN|ZH)} | DECIMAL → {clearTrailingZeros: boolean, roundingMode: enum(HALF_EVEN|HALF_UP|HALF_DOWN|UP|DOWN|CEILING|FLOOR)} | DURATION → {dateTimeUnit: enum(year|month|day|hour|minute|second|millisecond|weekday|week)} | DURATION_FORMATTING → {timeUnit: enum(day|hour|minute|second|millisecond)} | ENUM_ENTRIES → {enumId?: string} | GEO_DISTANCE → {unit: enum(METER|KILOMETER|MILE)} | GEO_POINT_GET_VALUE → {getValueType: enum(latitude|longitude)} | GET_CURRENT_TIME → {timeType: enum(DATE|TIME|TIMESTAMP)} | NUMBER_FORMATTING → {decimalPlaces?: integer, format: enum(THOUSANDS_SEPARATOR|PERCENT)} | RELATIVE_TIME → {hideSuffix?: boolean, language: enum(EN|ZH)} | TIME_GET_PART → {dateTimeUnit: enum(year|month|day|hour|minute|second|millisecond|weekday|week)} | TIME_OPERATION → {direction: enum(later|before)} | TIMESTAMP_GET_DATE_OR_TIME → {extract: enum(DATE|TIME)}` — Optional non-databinding scalar config for the created formula (e.g. distance unit, rounding mode, time unit). The config kind must match the chosen operator, otherwise the call fails. Use GET_FORMULA_CONFIG_OPTIONS on an existing formula to discover the exact shape and the allowed values.
- `operation`: `enum(REPLACE|CONCAT)` — Specifies how to apply the data: 'REPLACE' overwrites the current value, 'CONCAT' appends to it. Default is 'REPLACE'.
- `operator`: `enum(toText|toInteger|toDecimal|toDateTime|+|-|*|/|%|min|… 85 total)` — The formula operator — pick one returned by GET_FORMULA_OPERATORS at this path.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `SET_FORMULA_CONFIG`

Set the non-databinding scalar config of an existing formula (e.g. rounding mode, time unit, the enum of an enumEntries formula); the shape must match the operator — read it with GET_FORMULA_CONFIG_OPTIONS.
- `config` *(required)*: `object · kind: DATE_TIME_FORMATTING → {language: enum(EN|ZH)} | DECIMAL → {clearTrailingZeros: boolean, roundingMode: enum(HALF_EVEN|HALF_UP|HALF_DOWN|UP|DOWN|CEILING|FLOOR)} | DURATION → {dateTimeUnit: enum(year|month|day|hour|minute|second|millisecond|weekday|week)} | DURATION_FORMATTING → {timeUnit: enum(day|hour|minute|second|millisecond)} | ENUM_ENTRIES → {enumId?: string} | GEO_DISTANCE → {unit: enum(METER|KILOMETER|MILE)} | GEO_POINT_GET_VALUE → {getValueType: enum(latitude|longitude)} | GET_CURRENT_TIME → {timeType: enum(DATE|TIME|TIMESTAMP)} | NUMBER_FORMATTING → {decimalPlaces?: integer, format: enum(THOUSANDS_SEPARATOR|PERCENT)} | RELATIVE_TIME → {hideSuffix?: boolean, language: enum(EN|ZH)} | TIME_GET_PART → {dateTimeUnit: enum(year|month|day|hour|minute|second|millisecond|weekday|week)} | TIME_OPERATION → {direction: enum(later|before)} | TIMESTAMP_GET_DATE_OR_TIME → {extract: enum(DATE|TIME)}` — The non-databinding scalar config to apply to the formula at the path. The config kind must match the target formula; call GET_FORMULA_CONFIG_OPTIONS first to discover the exact shape and the allowed values for each field.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `SET_FUNCTION_BINDING_PAGE_URL_TARGET`

Set the target page of a getPageUrl function binding (the global page-link option), which binding that option leaves unset. Re-seeds the function binding's page parameters from the target page's inputs and returns argSchemaPaths — fill each with a const/option binding tool at its returned path, copied verbatim.
- `pageId` *(required)*: `string` — Id of the target page — one of this client's pages (GET_ALL_ROOTS_INFO).
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — The path of the getPageUrl function binding: either the function binding itself or the data binding holding it. A data binding that concatenates several getPageUrl function bindings must be addressed down to the one to change (…/valueBinding/<index>).

### `ADD_CUSTOM_ARRAY_BINDING_ITEMS`

Append empty items to a custom-array binding (a list literal composed item by item, created by binding the Custom > Array option) — the only way to grow one, including an empty one. Returns itemSchemaPaths — fill each with a const/option binding tool at its returned path, copied verbatim; an item that is itself a list is grown by calling this tool again at its item path.
- `count`: `integer` — How many items to append. Defaults to 1.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — The path of the custom-array binding (a data binding whose valueBinding has kind customArray), or of that valueBinding itself. An item of a nested array is a custom-array binding of its own: address it by the item's schema path.

### `DELETE_CUSTOM_ARRAY_BINDING_ITEMS`

Delete items from a custom-array binding by index; later items shift down.
- `indexes` *(required)*: `array<integer>` — 0-based indexes of the items to delete.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — The path of the custom-array binding (a data binding whose valueBinding has kind customArray), or of that valueBinding itself. An item of a nested array is a custom-array binding of its own: address it by the item's schema path.

### `CREATE_CONDITIONAL_BINDING`

Create a conditional binding at a schema path: a value chosen by the first branch whose predicate is true. initialBranchNames seeds the branches; operation is REPLACE or CONCAT. The result gives the conditional binding's own schema path, which INSERT_CONDITIONAL_DATA and the other branch tools take, and each branch's id and the schema paths of its condition and value slots: build the predicate at the condition path with the condition tools below and fill the value path with a binding tool.
- `initialBranchNames`: `array<string>` — Display names of the initial branches; two branches are created when omitted.
- `operation`: `enum(REPLACE|CONCAT)` — Specifies how to apply the data: 'REPLACE' overwrites the current value, 'CONCAT' appends to it. Default is 'REPLACE'.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `INSERT_CONDITIONAL_DATA`

Add a branch (a predicate plus the value it yields) to a conditional binding, after an existing branch id. The result gives the new branch's id and the schema paths of its condition and value slots.
- `afterId`: `string` — Insert after the branch with this id; inserts at the front when omitted.
- `conditionData`: `{condition?: object, name?: string, value?: object}` — Initial branch content; omitted parts default to an always-true condition, an empty value of the binding's type, and an auto-generated name.
  - `conditionData.condition` — Full replacement condition; null keeps the current one (a new branch starts always-true — prefer narrowing it via the condition tools at the branch's condition path).
  - `conditionData.value` — Full replacement value binding; null keeps the current one (a new branch starts with an empty value — prefer filling it via the CREATE_*_BINDING tools at the branch's value path).
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `UPDATE_CONDITIONAL_DATA`

Update a branch of a conditional binding (e.g. rename it) by its schema path.
- `conditionData` *(required)*: `{condition?: object, name?: string, value?: object}`
  - `conditionData.condition` — Full replacement condition; null keeps the current one (a new branch starts always-true — prefer narrowing it via the condition tools at the branch's condition path).
  - `conditionData.value` — Full replacement value binding; null keeps the current one (a new branch starts with an empty value — prefer filling it via the CREATE_*_BINDING tools at the branch's value path).
- `id` *(required)*: `string` — Id of the branch to update.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `INSERT_CONDITION_BOOL_EXP`

Add a comparison to a branch's predicate at the given where-expression schema path. Returns the new comparison's conditionSchemaPath — copy it verbatim into UPDATE_EXPRESSION_CONDITION_OPERATOR and extend it with /target and /value for the operand bindings; never hand-build condition paths. Also builds a request filter whose whereTrack is WHERE_CONDITION: pass its whereSchemaPath from GET_REQUEST_FILTER_CONTEXT (an empty tree is filled in place) and bind /target to the row's column with an OPTION from the options tree at that path.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `UPDATE_EXPRESSION_CONDITION_OPERATOR`

Set the comparison operator of a condition at the given schema path (values from GET_EXPRESSION_CONDITION_OPERATORS).
- `operator` *(required)*: `string` — Operator wire name (e.g. '_eq', '_gt', '_in') — pick one returned by GET_EXPRESSION_CONDITION_OPERATORS for this condition.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — Schema path of the condition whose operator to set.

### `GET_REQUEST_FILTER_CONTEXT`

Inspect a request's filters before editing them. Call this first; never hand-build a filter or column path — copy the column paths and operators it returns verbatim. Pass the schema path of the query/mutation request, or of the action-flow query/mutation node that owns it (from GET_ACTION_FLOW_DETAIL). When the result says supportsConditionalFilters: false (an action-flow update/delete node has ONE bare where, not filter groups), only the where-condition tools apply — use the single entry's whereSchemaPath and skip the conditional-filter and sort tools. Insert nodes have no request filter. Each entry's whereTrack says how its whereSchemaPath is edited: WHERE_CONDITION (every filter and record node created now starts here) is a condition tree built with INSERT_CONDITION_BOOL_EXP, UPDATE_EXPRESSION_CONDITION_OPERATOR and the other condition tools; COLUMN_WHERE (an existing column filter) takes ADD_REQUEST_FILTER_CONDITION and the other request_filter_condition tools.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`
- `whereTrack`: `enum(COLUMN_WHERE|WHERE_CONDITION)` — Leave it unset to have each filter reported on the track it is edited on: COLUMN_WHERE while it holds a non-empty column-comparison `where` and no `whereCondition`, WHERE_CONDITION otherwise. Passing a track forces it onto every filter regardless of what is stored. COLUMN_WHERE reports the column-comparison `where`; WHERE_CONDITION reports `whereCondition` (seeded by INSERT_CONDITION_BOOL_EXP when absent). An un-migrated request (a bare top-level `where`) is reported on COLUMN_WHERE; requesting WHERE_CONDITION there is rejected.

### `ADD_REQUEST_CONDITIONAL_FILTER`

Add a named conditional filter (a where + sort group gated by its own condition) to a request. The always-applied Default filter already exists; add more only for conditionally-applied filtering. The new filter's where starts as an empty condition tree (whereTrack WHERE_CONDITION): build it at the echoed whereSchemaPath with INSERT_CONDITION_BOOL_EXP and the other condition tools. A new column-comparison where can no longer be created; when the user asks for one, build the same comparison here and tell them the column style is retired.
- `afterId`: `string` — Insert the new filter right after the conditional filter with this id; inserts at the front when omitted. Must reference a non-Default filter: the Default filter is always the last branch (its always-true condition would short-circuit any filter placed after it), so a new filter is always placed before the Default filter — passing the Default filter's id is rejected.
- `name`: `string` — Display name for the new conditional filter; auto-generated when omitted.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — Schema path of the query/mutation request (or the action-flow query/mutation node that owns it). Get it from GET_REQUEST_FILTER_CONTEXT.

### `UPDATE_REQUEST_CONDITIONAL_FILTER`

Rename a conditional filter by id (from GET_REQUEST_FILTER_CONTEXT). The Default filter cannot be renamed.
- `id` *(required)*: `string` — Id of the conditional filter to rename; the Default filter cannot be renamed.
- `name` *(required)*: `string` — New display name for the conditional filter.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`

### `ADD_REQUEST_FILTER_CONDITION`

Add a column where-condition to a conditional filter whose whereTrack is COLUMN_WHERE; a WHERE_CONDITION filter is built with INSERT_CONDITION_BOOL_EXP instead. Target the filter's whereSchemaPath (or a nested AND/OR within it) from GET_REQUEST_FILTER_CONTEXT, pass the column's pathComponents copied verbatim from selectableColumns, and pick an operator from that column's allowedOperators (defaults to _eq). The comparison value is seeded empty — fill it afterwards with a binding tool at the condition's value path.
- `columnPathComponents` *(required)*: `array<{arguments?: map<string, object>, componentMRef?: string, displayName?: string, name: string, type?: string}>` — The column to filter on, as a `pathComponents` list copied verbatim from a GET_REQUEST_FILTER_CONTEXT `selectableColumns` entry — never hand-built.
- `operator`: `string` — Comparison operator (e.g. `_eq`, `_neq`, `_gt`, `_lt`, `_gte`, `_lte`, `_is_null`, `_is_not_null`, `_in`, `_nin`, `_like`, `_ilike`). Defaults to `_eq`. Pick one from the column's `allowedOperators` in GET_REQUEST_FILTER_CONTEXT.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — Schema path of the target conditional filter's `where` (the `whereSchemaPath` from GET_REQUEST_FILTER_CONTEXT read with `whereTrack: COLUMN_WHERE`), or a nested AND/OR sub-expression within it to append into. This tool edits the filter's column-comparison `where`; a filter that already stores a `whereCondition` tree is edited with INSERT_CONDITION_BOOL_EXP and the other condition tools instead, and this one is rejected there.
- `value`: `object` — Optional comparison value binding; an empty value of the column's type is seeded when omitted, to be filled afterwards with a CREATE_*_BINDING tool on this condition's `value`.

### `UPDATE_REQUEST_FILTER_CONDITION_OPERATOR`

Change the comparison operator of an existing column where-condition at the given schema path (same operator values as ADD_REQUEST_FILTER_CONDITION). The comparison value is reset for the new operator (an empty list for _in/_nin, an empty single value otherwise; switching between _in and _nin keeps the list), so bind it again afterwards.
- `operator` *(required)*: `string` — New comparison operator — pick from the column's `allowedOperators` in GET_REQUEST_FILTER_CONTEXT. The value is reset to an empty one shaped for it (a list for `_in` / `_nin`), except that switching between `_in` and `_nin` keeps the list.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — Schema path of the column condition whose operator should change. Only a filter whose where is the column-comparison tree has such a condition: a `whereCondition` filter sets its operator with UPDATE_EXPRESSION_CONDITION_OPERATOR.
- `value`: `object` — Optional comparison value binding written together with the operator instead of the reset one.

### `UPDATE_REQUEST_FILTER_CONDITION_COLUMN`

Point an existing column where-condition at another column, keeping its place in its group and any NOT around it — use this instead of deleting and re-adding the condition. Pass the new column's pathComponents copied verbatim from GET_REQUEST_FILTER_CONTEXT selectableColumns. The operator resets to _eq (or the one you pass, from that column's allowedOperators) and the value to an empty one, since both were chosen for the old column — bind the value again afterwards.
- `columnPathComponents` *(required)*: `array<{arguments?: map<string, object>, componentMRef?: string, displayName?: string, name: string, type?: string}>` — The new column, as a `pathComponents` list copied verbatim from a GET_REQUEST_FILTER_CONTEXT `selectableColumns` entry — never hand-built.
- `operator`: `string` — Comparison operator for the new column. Defaults to `_eq`. Pick one from the column's `allowedOperators` in GET_REQUEST_FILTER_CONTEXT.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — Schema path of the column condition to point at another column. It stays where it is in its group, keeping any NOT around it; the old operator and value are dropped, since they were chosen for the old column's type.
- `value`: `object` — Optional comparison value binding; an empty value of the new column's type is seeded when omitted, to be filled afterwards with a CREATE_*_BINDING tool on this condition's `value`.

### `ADD_REQUEST_SORT_CONFIG`

Add a sort rule to a conditional filter. Target the filter's sortConfigsSchemaPath from GET_REQUEST_FILTER_CONTEXT and pass the column pathComponents copied from selectableColumns; direction defaults to ascending.
- `field` *(required)*: `array<{arguments?: map<string, object>, componentMRef?: string, displayName?: string, name: string, type?: string}>` — The column to sort by, as a `pathComponents` list copied from a GET_REQUEST_FILTER_CONTEXT `selectableColumns` entry.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>` — Schema path of the target conditional filter's `filter` (the `sortConfigsSchemaPath` from GET_REQUEST_FILTER_CONTEXT).
- `sort`: `enum(descending|ascending)` — Sort direction; defaults to ascending.

### `UPDATE_REQUEST_SORT_CONFIG`

Change a sort rule's column and/or direction by its index within the filter's sortConfigs. To rank rows by how similar a text column is to some text (semantic search results), set type VECTOR on a selectableColumns entry marked vectorSortable; if it is not marked hasVectorStorage, call ADD_TABLE_EXTENSION on that column first or the sort fails validation. Then bind the text to compare against at the comparisonSchemaPath the call returns. A vector sort cannot be combined with load-more paging.
- `calculation`: `enum(EUCLIDEAN|COSINE)` — Distance function of a VECTOR sort; COSINE when switching to VECTOR without one.
- `field`: `array<{arguments?: map<string, object>, componentMRef?: string, displayName?: string, name: string, type?: string}>` — New sort column path components; unchanged when omitted. Picking a new column for a VECTOR sort turns it back into an ascending BASIC sort unless `type` says VECTOR.
- `index` *(required)*: `integer` — Index of the sort config to update within the filter's `sortConfigs`.
- `schemaPath` *(required)*: `array<{index: integer} | {key: string}>`
- `sort`: `enum(descending|ascending)` — New sort direction of a BASIC sort; unchanged when omitted.
- `type`: `enum(BASIC|VECTOR)` — BASIC orders by the column's value; VECTOR orders by embedding similarity between the column and a comparison text. VECTOR takes a TEXT column that is neither a formula nor an enum (`vectorSortable` in GET_REQUEST_FILTER_CONTEXT) and only ranks rows once that column has vector storage (`hasVectorStorage`; enable it with ADD_TABLE_EXTENSION). Switching to VECTOR seeds COSINE and an empty comparison; bind the comparison at the `comparisonSchemaPath` this call returns. Unchanged when omitted.

Then ship:

```bash
npx -y zion-mcp@2.8.10 schema validate && npx -y zion-mcp@2.8.10 project sync-backend
```
`project sync-backend` aborts with `SAVE_SCHEMA_WITHOUT_PATCHES` when nothing is pending — make at least one change before shipping.
