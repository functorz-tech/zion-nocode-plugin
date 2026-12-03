# Permissions (RBAC + ABAC)

## Permission System Domain Knowledge
Zion secures data and actions with RBAC (roles) plus ABAC (per-row conditions). Every tool in this plugin edits the project schema only — the change reaches the deployed backend when "Sync Backend" runs.

### Model
- **Role**: a named collection of users. Two are predefined and cannot be renamed or deleted: **Logged-in User** (held by every authenticated user) and **Anonymous User** (unauthenticated requests). Custom roles can then be created, renamed, and deleted, up to the project's role limit — but **`Admin` is a reserved name**: a role is treated as system-defined by *name*, so one created or renamed to `Admin` could never be renamed or deleted again. Both tools refuse it; pick another name.
- **Data Permission**: what a role may read or write, at table, column and row level.
- **Action Permission**: which workspace HTTP APIs, Actionflows, AI agents and payment operations a role may invoke.
- Each action block is allow-all or an explicit allow-list. On top of those grants, per-target conditional checks are available for Actionflows and AI agents. Payments take allow-all, or the billing-method map matching the project's payment model: a per-payment-type map, or — when the project runs on payment configs — a per-config map (config ids from GET_PAYMENT_CONFIGS) via `UPDATE_ROLE_PAYMENT_PERMISSION`'s `allowedPaymentConfigIdAndMethod` — every id in it must exist and every billing method must be one that config's provider supports. Allow-all takes no map; a map belonging to the other model is rejected; a map you omit keeps its current entries — the config map is where the payment config tools record their grants.
- **Roles only ever add.** A user's effective permissions are the union of every role they hold; a restrictive role never subtracts what a permissive one granted. To take access away, narrow or unassign the permissive role — never "add a limited role".

### Activation
Role names come from `GET_PROJECT_OVERVIEW`'s `roles` section, which also reports whether role permission is activated; `GET_ALL_ROLES_INFO` is the fallback when you have not run it. While role permission is not activated, no role or grant can be edited: `ACTIVATE_ROLE_PERMISSION` seeds the predefined roles first. In RESEARCH mode no mutation runs; the user can look into permissions in 设置 → 权限管理.

### Grant
Data permissions are configured coarse → fine:
1. **Table**: which operations (select / insert / update / delete / count / aggregate) the role may run.
2. **Column**: which fields each operation covers.
3. **Row**: a per-operation condition — a filter over existing rows for select, update and delete, a check on the incoming row for insert. Each one starts always-true, so a fresh grant is open until narrowed.

Read before writing: `GET_ROLE_DETAIL`, naming every role the task will edit; the role names are already in `GET_PROJECT_OVERVIEW`. It reports each table by exception — the operations granted, the ones under `rowConditions` whose row condition has been narrowed, and `restrictedColumns` only where a grant covers less than the whole table, so an operation listed as granted and mentioned nowhere else is open on every column and every row. Tables the role cannot touch at all are named together in `tablesWithNoGrants`. Pass `blocks` when the task is about one block (the table block is nearly the whole payload). It does not carry the row conditions' schema paths — when you are narrowing one, read `GET_TABLE_PERMISSION` instead: it names the tables you are about to change, reports each operation's condition path, and satisfies the same gate, so the path arrives in the call right before the one that uses it. Edit with `ADD_ROLES`, `UPDATE_ROLE`, `DELETE_ROLES` and the per-block setters `UPDATE_ROLE_TABLE_PERMISSION`, `UPDATE_ROLE_ACTION_FLOW_PERMISSION`, `UPDATE_ROLE_ZAI_PERMISSION`, `UPDATE_ROLE_PAYMENT_PERMISSION`, `UPDATE_ROLE_API_PERMISSION` for workspace HTTP APIs. Account insert/delete is unavailable, and `id` is pinned into every table SELECT grant.

`allowAll` on `apiPermission`, `actionflowPermission` or `zAiPermission` also covers resources added later — prefer explicit allow-lists unless broad access is intentional.

**Role, or a field on Account?** Use a role for static functional boundaries: who may run a flow, read a table, see a column. Add a field on the Account table for per-user state: VIP status, nickname, bio.

**Never create one role per group.** For departments, stores, tenants or any other segmentation, use the relation-first pattern: create a `1:n` relation from the context table (e.g. `department`) to `Account`, and a second one from that same table to the business table (e.g. `sales_record`). Both foreign-key columns are generated and non-editable — never declare them as raw integer fields. Then define one generic role (`Sales_Staff`) and compare those two columns in its row conditions.

Simple single-table CRUD may run directly from the frontend when table, column, and row permissions fully express the authorization policy — do not wrap it in an Actionflow. Reach for a Backend Actionflow only when the rule cannot be expressed that way at all: it needs server-held secrets, cross-table atomicity, or multi-step state transitions.

### Row conditions (ABAC)
Narrowing those conditions is a two-plugin job: this plugin has no tool that edits one — they live in the **bindings** area, whose tools are the `INSERT_CONDITION_BOOL_EXP` family, addressed by the condition path `GET_TABLE_PERMISSION` reports. The check `SET_ROLE_PERMISSION_CHECK` seeds for an Actionflow or AI agent works the same way.

Never hand-build a permission schema path. It embeds the role's index in the schema and the table's internal id, neither of which any read reports on its own, so a path assembled from what a read did show resolves to nothing — copy the one a read returned.

Each operation has its own condition node and its own row branch to compare against, so reusing the select recipe on another op fails:
- `select` → path ends `/select/filter` → the branch holding the row being read
- `insert` → path ends `/insert/check`, not `filter` → the branch holding the row being inserted
- `update` → path ends `/update/filter` → the branch holding the row as stored, or the one holding the incoming values
- `delete` → path ends `/delete/filter` → the branch holding the row being deleted
- `count` / `aggregate` → no row branch exists, only the logged-in user and the current time, so they cannot be row-scoped. Whenever you narrow `select`, send `count` and `aggregate` `{enabled: false}` too, unless a whole-table count is meant to be public: a row-scoped `select` beside an open `count` still tells any user how many rows everyone else has.

Narrowing one condition:
1. `GET_TABLE_PERMISSION` for that table (or the result of `UPDATE_ROLE_TABLE_PERMISSION`, which reports the same paths for the grants it just made, or of `SET_ROLE_PERMISSION_CHECK` for a flow/agent check) → that operation's condition schema path. `GET_ROLE_DETAIL` does not carry them.
2. `INSERT_CONDITION_BOOL_EXP` at that path → returns a `conditionSchemaPath`. Copy it verbatim; never hand-build one.
3. `GET_EXPRESSION_CONDITION_OPERATORS` at that path, then `UPDATE_EXPRESSION_CONDITION_OPERATOR` with an operator copied verbatim. The `target` and `value` operand slots do not exist until the operator is set — binding first fails with "has no binding site at …/target".
4. Fill both operands at `<conditionSchemaPath>/target` and `<conditionSchemaPath>/value`, addressed by `pathInHierarchicalMenu`. Read that path — branch label included — from `BROWSE_DATA_BINDING_OPTIONS` at the operand's own schema path and copy it verbatim; never hand-build one. Relations traverse, so a child table can compare against its parent's owner — that path is four segments deep: context root, row branch, relation, column. Every segment is a label from the tree, including the root.
5. Delete the always-true placeholder the grant started with: `DELETE_CONDITION_BOOL_EXP` at `<step 1's condition schema path>/_and/[0]` — the filter's own path, not the comparison path step 2 returned. Harmless at runtime, but the editor renders it as an empty condition row, so the user sees a half-configured rule.
6. Shape multi-clause predicates with `NEST_CONDITION_BOOL_EXP`, `TOGGLE_CONDITION_BOOL_EXP_AND_OR`, `TOGGLE_CONDITION_BOOL_EXP_NOT`.

Example — "a staff member only ever touches their own department's sales records" — after granting `Sales_Staff` select, insert, update and delete on `sales_record`, configure four conditions, each comparing that operation's own row branch `department_id` against the logged-in user's `department_id`. Configuring only select leaves the writes unrestricted.

A batch of tool calls is all-or-nothing: one bad call discards every change in that batch. Send exploratory reads on their own — especially the first `BROWSE_DATA_BINDING_OPTIONS` for an operation whose context branch you have not seen — then batch the writes.

### Assign the role
A custom role does nothing until an account holds it. Two ways:
- Manual: assign in the editor, under 设置 → 权限管理.
- Automatic: the Permissions node inside an Actionflow (e.g. grant VIP after purchase). These grants and revocations take effect immediately — no backend sync required.

### What a grant actually ends up as
- A newly created table lands in every role automatically, with select, insert, update, delete, count and aggregate all granted and unconditioned — **Anonymous User** and **Logged-in User** included. Observed on a deployed project: an unauthenticated request could read every row, and after only SELECT was revoked it could still INSERT. Narrowing Anonymous User alone leaves every logged-in user holding the same open grant.
- `GET_ROLE_DETAIL` lists each operation under its table's `rowConditions`; an operation not listed there is open.
- A custom role grants nothing until an account holds it.
- If you leave grants open that the user may not expect, name them.

### Troubleshooting 403
403s surface in runtime logs and client responses:
```json
{
  "errorCode": 403,
  "extensions": { "classification": "TABLE_ACCESS" },
  "message": "User 1 has no permission for SELECT on order"
}
```
"User 1" is the user whose internal id ends in 1 (1000000000000001). Then:
1. Confirm the user holds the role you expect.
2. Read that role with `GET_TABLE_PERMISSION` on the table the 403 names: is the operation enabled, is the column inside its grant, and does its row condition match the row the user expected?
3. Confirm "Sync Backend" ran after the last permission change.

> Role permission (RBAC) must already be **activated** on the project — activation itself is editor-only (Settings → Permission Management) and every op below fails until then. Design the role + relation model first: for data isolation, model the one-to-many relations the row-level filters compare with `schema-table.md`; for 403 debugging, see `runtime-logs.md`.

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
| List roles | `GET_ALL_ROLES_INFO` | — |
| Role detail (grants, no condition paths) | `GET_ROLE_DETAIL` | `roleName` |
| One role on named tables, with condition paths | `GET_TABLE_PERMISSION` | `roleName`, `tableDisplayNames` |
| Create roles (minimal grants) | `ADD_ROLES` | `items` |
| Rename a role | `UPDATE_ROLE` | `roleName` |
| Delete roles | `DELETE_ROLES` | `roleNames` |
| Grant/revoke table ops (per-column) | `UPDATE_ROLE_TABLE_PERMISSION` | `roleName` |
| Allow-list action flows | `UPDATE_ROLE_ACTION_FLOW_PERMISSION` | `roleName` |
| Allow-list AI agents | `UPDATE_ROLE_ZAI_PERMISSION` | `roleName` |
| Set payment permission (allow-all, per-type or per-config billing methods) | `UPDATE_ROLE_PAYMENT_PERMISSION` | `roleName` |
| Allow-list API workspaces | `UPDATE_ROLE_API_PERMISSION` | `roleName` |
| Seed a conditional check (flow/agent) | `SET_ROLE_PERMISSION_CHECK` | `category`, `roleName`, `targetId` |

Newly granted table operations get an always-true row condition and `SET_ROLE_PERMISSION_CHECK`
seeds an always-true check — both return schema paths; narrow them with the condition tools at those
paths (`data-binding.md`). `GET_TABLE_PERMISSION` reports an existing condition's path; never
hand-build one: it embeds the role's index and the table's id, and no read reports either on its own.

## Arguments (generated from ztype)

Shapes and field docs below are generated from ztype's `tool-schemas.json` (the source of truth) — never hand-built. `schemaPath` is a `DiffPathComponents` array (`{key}` for an object step, `{index}` for an array step) and is always read back from a discovery call (see above), never fabricated.

### `ADD_ROLES`

Create custom roles with the editor's minimal-grant defaults (extend them with the set_*_permission tools). If GET_ALL_ROLES_INFO reports "not activated", call ACTIVATE_ROLE_PERMISSION first.
- `items` *(required)*: `array<{description?: string, name: string}>` — Custom roles to create. A new role starts with no table operations granted (except the account table's basic profile read/update), empty action-flow and API allow-lists, all AI agents allowed and the default payment permission — grant more via the UPDATE_ROLE_*_PERMISSION tools. Requires role permission (RBAC) to already be activated: when GET_ALL_ROLES_INFO reports that it is not activated, call ACTIVATE_ROLE_PERMISSION first.
  - `items[].description` — Optional description of the role.
  - `items[].name` — Display name of the new role, at most 30 characters; must be unique among roles, and fixed once the role has been deployed to the backend.

### `UPDATE_ROLE_TABLE_PERMISSION`

Grant or revoke one role's operations across any number of tables, with per-operation column sets. List every table this role needs in `tables` — one call rewrites the whole role, so a second one for the same role only repeats the work. `tableDisplayName` is the display name from the database plugin's read tools, not the snake_case table name. `count` and `aggregate` cannot be row-scoped, so disable them whenever select is. The result reports each addressed table's resulting grant and the schema path of every row condition, so narrowing one needs no re-read. Read the role first — GET_ROLE_DETAIL, or GET_TABLE_PERMISSION when you are after a row condition's path: a write to a role this session has not read is rejected.
- `denyAllTables`: `boolean` — Revoke every operation on every table first, then apply `tables` on top — so "lock this role down, except these" is one call. Without it a table absent from `tables` keeps the grant it already had. A newly created table reaches every role wide open, which is what makes this the usual follow-up to creating one.
- `roleName` *(required)*: `string` — Display name of the role whose table permission to change (from GET_ALL_ROLES_INFO). Required.
- `tables`: `array<{aggregate?: {columns?: array<string>, enabled?: boolean}, count?: {enabled?: boolean}, delete?: {enabled?: boolean}, insert?: {columns?: array<string>, enabled?: boolean}, select?: {columns?: array<string>, enabled?: boolean}, tableDisplayName: string, update?: {columns?: array<string>, enabled?: boolean}}>` — One entry per table to change — required unless `denyAllTables` is set, which revokes everything first and takes these as the exceptions. Put every table this role needs in a single call: the role is the unit that is rewritten, so a second call against the same role only repeats the work.
  - `tables[].aggregate` — Aggregation permission; only numeric columns are grantable, others are dropped from the column set.
  - `tables[].aggregate.columns` — Display names of the columns the operation may touch. Replaces the current column set. Omit to keep the current set, or — when granting the operation for the first time — to grant every column the operation allows; a read is never needed just to preserve what is there. Columns the operation cannot grant are silently dropped instead of rejected, so a column set read back from GET_TABLE_PERMISSION can be passed through unchanged; an empty list revokes the operation.
  - `tables[].aggregate.enabled` — false revokes the operation for this role; true (or omitted while columns is set) grants it.
  - `tables[].count` — Row-count permission (row-level; takes no columns).
  - `tables[].count.enabled` — false revokes the operation for this role; true grants it.
  - `tables[].delete` — Row-delete permission (row-level; takes no columns). Not available on the account table.
  - `tables[].delete.enabled` — false revokes the operation for this role; true grants it.
  - `tables[].insert` — Row-insert permission. Not available on the account table. Auto-generated columns (serial ids, created_at/updated_at, formula columns) are not grantable and are dropped from the column set.
  - `tables[].insert.columns` — Display names of the columns the operation may touch. Replaces the current column set. Omit to keep the current set, or — when granting the operation for the first time — to grant every column the operation allows; a read is never needed just to preserve what is there. Columns the operation cannot grant are silently dropped instead of rejected, so a column set read back from GET_TABLE_PERMISSION can be passed through unchanged; an empty list revokes the operation.
  - `tables[].insert.enabled` — false revokes the operation for this role; true (or omitted while columns is set) grants it.
  - `tables[].select` — Row-read permission. Newly granted operations get an always-true row condition; narrow it via the condition tools at the schema paths this tool returns.
  - `tables[].select.columns` — Display names of the columns the operation may touch. Replaces the current column set. Omit to keep the current set, or — when granting the operation for the first time — to grant every column the operation allows; a read is never needed just to preserve what is there. Columns the operation cannot grant are silently dropped instead of rejected, so a column set read back from GET_TABLE_PERMISSION can be passed through unchanged; an empty list revokes the operation.
  - `tables[].select.enabled` — false revokes the operation for this role; true (or omitted while columns is set) grants it.
  - `tables[].tableDisplayName` — Display name of the table (from GET_ALL_TABLE_DISPLAY_NAMES).
  - `tables[].update` — Row-update permission. Auto-generated columns (serial ids, created_at/updated_at, formula columns) are not grantable and are dropped from the column set.
  - `tables[].update.columns` — Display names of the columns the operation may touch. Replaces the current column set. Omit to keep the current set, or — when granting the operation for the first time — to grant every column the operation allows; a read is never needed just to preserve what is there. Columns the operation cannot grant are silently dropped instead of rejected, so a column set read back from GET_TABLE_PERMISSION can be passed through unchanged; an empty list revokes the operation.
  - `tables[].update.enabled` — false revokes the operation for this role; true (or omitted while columns is set) grants it.

### `SET_ROLE_PERMISSION_CHECK`

Seed a role's conditional check on one action flow / AI agent, on top of the allow-list: writes an always-true condition and returns its schema path, so it gates nothing until narrowed. Calling it again for the same target resets the check back to always-true. Read the role first — GET_ROLE_DETAIL, or GET_TABLE_PERMISSION when you are after a row condition's path: a write to a role this session has not read is rejected.
- `category` *(required)*: `enum(ACTION_FLOW|ZAI)` — Which permission block the check gates: ACTION_FLOW or ZAI.
- `roleName` *(required)*: `string` — Display name of the role the check belongs to (from GET_ALL_ROLES_INFO). Required.
- `targetId` *(required)*: `string` — The action-flow id / AI-agent config id the check applies to. The check gates calls to that target for this role on top of the allow-list. This tool seeds the target's check as an always-true condition and returns its checkSchemaPath — narrow the condition via the condition tools (INSERT_CONDITION_BOOL_EXP etc.) at that path. Calling it again for the same target resets the check back to always-true.

Then ship:

```bash
npx -y zion-mcp@2.8.10 schema validate && npx -y zion-mcp@2.8.10 project sync-backend
```
`project sync-backend` aborts with `SAVE_SCHEMA_WITHOUT_PATCHES` when nothing is pending — make at least one change before shipping.
