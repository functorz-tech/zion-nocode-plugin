# Platform overview

Zion is a powerful no-code development platform that enables developers to build and deploy web, mobile, and WeChat Mini Program (微信小程序) applications. It integrates a visual drag-and-drop design canvas, an enterprise-grade relational database engine (PostgreSQL), and an event-driven backend logic execution pipeline.

This overview details the structural design, data engines, execution pipelines, and safety requirements of the platform.

---

## 1. Architectural Philosophy (The Three Pillars)

Zion decouples application systems into three isolated yet bound layers:

1. **Design**: The presentation layer, built strictly on nested HTML components obeying the CSS Box Model and CSS Flexbox layouts.
2. **Data**: The persistence layer, powered by a built-in, highly-scalable relational database engine (PostgreSQL). All UI contents are dynamically populated by binding to database rows or workspace API schemas.
3. **Action**: The behavior layer, using an event-driven "Trigger -> Execution" model that connects frontend components to local client tasks or backend operations.

---

## 2. The Mental Model & Engineering Workflow

Building on Zion happens at two levels, and they are not interchangeable. Level one decides **what this release is**; level two builds it. Outlining a solution straight into an ER diagram skips the decision that sets how large that diagram should be, which is what produces a project where every part is half-finished at once instead of one part working.

### 2.1 Level One — Scope The Release

A request that names the objects to change — this table, that page, one flow — already is its own release and goes straight to level two. A request that names a product or a goal — "a todo app", "add memberships" — leaves open how much of it the first release builds, in a new project and an existing one alike. That is the user's call, so settle it with them before you model any data. When they have already divided the work — a PRD or plan with its own phases or milestones — they have made it: build its first phase without asking. Otherwise there are two scopes to offer:

* **What they asked for**: everything the request names, each part built end to end.
* **First release (MVP)**: the smallest complete story the product exists for — what its users come to it to get done — walked from its first step to its last, with every role, page, table and action that story passes through, and nothing it does not. Size it by that story, not by a count of roles or pages, and not by kind of feature: when the story is a customer paying for an order, the payment is in it; when it is a store ordering stock that a supplier delivers and finance settles, all three sides are.

When the two are the same, the request already is a first release: build it. Otherwise ask the user once before you build anything, with the two scopes as the options, in the language the user writes in. Each option says in one sentence what that scope builds; the first release's also names what comes later — e.g. "Members create, assign and finish tasks; reminders and weekly reports come later." A part the project's plan does not include is named there as needing an upgrade. Recommend one scope, and make it the answer the work goes on with if nobody replies:

* what they asked for, when the user asks for it complete ("full-featured", "the whole thing"), lists the features they want, or gives a PRD;
* the first release, when the request is only an idea — a product named with nothing said about what it must do.

Build the scope that comes back. When the user corrects it later, their scope replaces it. Whatever the chosen scope leaves for later is named, in the plan and again when you close, rather than dropped: work that disappears without being named reads as you having missed half the request.

### 2.2 Level Two — Build That Release Path By Path

Within the release you just scoped — never across the whole product — build one user path at a time, end to end: the tables it reads and writes, the screen it happens on, and the bindings and actions that connect them. A working screen then exists after the first path rather than after the whole data layer. Inside a path the order is set by what depends on what — a binding needs its table, an action its Actionflow, a style its theme variable — and each part involves:

1. **Data Modeling**: the tables, constraints and relationships the path needs. Model a table fully when you create it — changing it later is a migration — but only the tables this path uses.
2. **UI Layout**: nested structural containers (Views) with static display/input components mapped onto them, each styled from the theme's variables rather than from values decided component by component. Each client's look is written down in its DESIGN.md and carried by those variables, settled before the client's first screen.
3. **Logic & Binding**: dynamic variables/fields linked to inputs/displays, and actions or backend workflows mapped to events.
4. **Verification**: the edit-time error panel shows what does not compile; runtime logs and a debug run show what failed when it ran.

---

## 3. Database Architecture & Data Binding

Zion runs on an enterprise-grade relational database powered by PostgreSQL.

### 3.1 Relationship Modeling
All table relations map directly to standard SQL constraints:
* **One-to-One (1:1)**: e.g., `account` <-> `user_profile`. Direct foreign key binding.
* **One-to-Many (1:N)**: e.g., `account` -> `post` (One author, multiple posts).
* **Many-to-Many (N:M)**: Must be configured using a **junction/intermediate table** with two distinct 1:N relations. e.g., `account` -> `enrollment` <- `course` represents a Many-to-Many relation between students and courses.

### 3.2 State and Variable Scopes
Zion distinguishes scopes by lifecycle and visibility:

**Application scope** (lifetime = app session):
* **Global Variable**: shared across all pages. Theme, feature flags, cached user state.
* **Current User**: the logged-in user object — id, profile fields, SSO claims.

**Page scope** (lifetime = current page):
* **Page Parameter**: passed from the caller, as a path param or a query param (`?q=abc`). A page's HTML path is only a prefix and never contains a `:param` segment; each path param is appended after it as `/name/value` (path `blog`, param `slug` → `/blog/slug/<value>`), or as `/value` when the page hides the first param's name.
* **Page Variable**: local UI/form state — active tab, search keywords, loading flag.
* **Page Data**: result of the page's Page Data Source (a remote query the page binds at load).
* **Component State**: the value of stateful input components (Input, Select, Switch). Two-way binding writes flow back into Component State automatically.

**List-iteration scope** (lifetime = single rendered row):
* **Current Item**: the row object inside a List component. Child components inside the list bind to `Current Item.field` instead of re-querying the table.

**Action-Flow scope** (lifetime = single flow execution):
* **Action Input**: parameters declared on the flow's Start node.
* **Flow Variable**: locals declared by a "Set Variable" node; visible to subsequent nodes in the same flow.
* **Flow Output**: a single typed output value returned by the flow — visible to the caller.
* **Loop Item**: the current iteration value inside a Loop node.

### 3.3 Data Interaction Types
Zion splits operations into two non-overlapping categories to prevent infinite render loops:
* **Query (Read-Only)**: Idempotent operations that fetch data. Used directly as dynamic data sources for Lists, Select Views, and Pages.
* **Mutation (State-Changing)**: Operations that insert, update, or delete records. These **must** be explicitly triggered as actions (e.g., On Click events) and can never be used as static data sources.

### 3.4 Data Binding
Data binding connects data sources to component properties. A property can be set to:
* **OPTION**: a live value from the hierarchical data binding options tree — sources include database table fields, page variables, global variables, logged-in user, list item context ("Current Item"), and actionflow inputs/outputs. The exact `pathInHierarchicalMenu` must match the options tree; never fabricate a path.
* **CONST_VALUE**: a literal constant (string, number, boolean).
* **DISPLAY_NAME**: rename the component's displayed label.

Every bindable slot — a component property, an action-flow node's input, a request filter's comparison value — is addressed by a **schemaPath**: an ordered array of steps into the project's JSON schema, `{"key":"<field>"}` into an object or `{"index":N}` into an array, never both in one step. A schemaPath is read back, never composed by hand — the call that creates a slot echoes the path of what it made, and the context reads return the finer paths inside it. Build top-down (create, read back the echoed path, then drill in) and the path you need is always one you already hold.

Lists render one row per record from their data source. Children inside a list bind to the list's "Current Item" context (a scoped reference to that row's fields) rather than querying a new table — this preserves the relational link.

---

## 4. Visual Layout & Positioning Engine

Zion's canvas operates as a visual CSS rendering engine: components are nested Flexbox containers obeying the CSS box model, laid out in the natural document flow unless deliberately taken out of it. The component plugin's own guidance is authoritative for positioning, container sizing, breakpoints, and when a conditional container is the right structure rather than a conditional value or a conditional action — consult it there rather than deciding any of that from this overview.

---

## 5. Logic Engines: Frontend vs. Backend

### 5.1 Frontend Actions
Lightweight operations executing directly in the client browser/app. Triggered by UI events.

**Prefer direct frontend CRUD**: The frontend can insert/update/delete rows directly for simple single-table CRUD when table, column, and row permissions fully express the authorization policy. Do not create an Actionflow merely to proxy CRUD. Reserve Backend Actionflows for genuinely server-side, multi-step, transactional, or orchestrated operations: cross-table atomicity, trusted calculations or secrets, branching or loops, third-party calls, schedules, webhooks, and database triggers. If data permissions cannot express the authorization rule, enforce it server-side in an Actionflow — see §6. Prices, balances, stock, quotas and order state are never written from the frontend, even when an Actionflow cannot be created: then that feature waits, and you tell the user why.

**The authoritative list of what a frontend action can do** is the component plugin's selectable-actions read plus that tool's parameter schema — they are filtered to this project and platform and they are complete. The editor offers navigation, toasts and dialogs, local and global state writes, data refresh and list control, file upload / download / clipboard / QR, AI agent invocation, authentication, payments, animation, and platform-specific capabilities. Do not tell a user an interaction is impossible, or reach for an Actionflow to get it, before checking there.

### 5.2 Backend Actionflows
Server-side visual execution graphs used to perform robust operations. They are triggered by:
* Client requests (explicit frontend action calls).
* Cron schedules (scheduled background workflows).
* Webhooks (third-party external integrations).
* Database Triggers (automatically runs on `INSERT`/`UPDATE`/`DELETE` of target tables).

**Node types available inside an Actionflow:** the authoritative list is the flow's add-node menu at the position — read it with the actionflow plugin and pass that entry's `node`, rather than choosing from a fixed list; an entry it disables is refused with that reason. Its entries span database reads and writes, Call workspace API, Run AI (async only), calling another flow (sync cannot call async), variables, permissions, JavaScript and branching or loops. Current-user and file/media operations are preset integration nodes, not built-in node types — the menu carries the deployment's `TEMPLATE_CODE` entries for them (SMS, video/AI generation, …), whose set changes over time. There is no built-in `CURRENT_USER` / `FILES` / `SMS` node type.

**Execution modes**: In synchronous flows, all nodes in one synchronous Actionflow invocation execute inside a single database transaction; any node failure rolls back every DB write from that invocation, and the caller blocks waiting for the result. Asynchronous flows are fire-and-forget; only the failing node's DB changes roll back; required for AI agents and video generation. Both modes share a **per-flow total timeout** governed by `ACTION_FLOW_TIMEOUT_MILLISECONDS` — 15 s on free-tier servers, 10 min (600 s) on paid tiers. The budget is for the whole flow, not per node, and a flow may override it with its own `timeout`, so a long run that succeeded tells you nothing about which tier you are on.

---

## 6. Architectural Security Principles

LLMs must enforce the **Zero Trust Client** model when designing Zion architectures:

1. **Untrusted Client Rule**: The client browser is entirely compromiseable. Never calculate prices, validate stock counts, or verify user authorization clearance on the frontend.
2. **Secure Transaction Pattern**:
   * Frontend calls a Backend Actionflow, passing only the `product_id`.
   * The Actionflow queries the product table *on the server* to fetch the immutable price.
   * The Actionflow inserts a secure `Pending` order in the database and returns the    generated `order_id` and the verified price.
   * Frontend maps the *returned* `order_id` and verified price to the payment action.
3. **Webhook Verification**: Business state mutations must **only** occur inside the backend Webhook actionflow triggered directly and securely by the Payment Gateway, never from a frontend callback.

### 6.4 Data Isolation & Access Boundaries (Relation-First Hybrid Pattern)
Whenever a system requires segmented data access (e.g., multi-tenant, department, region, client, or creator separation):
1. **Avoid Role Explosion:** Do NOT create separate roles for every individual organizational entity or group (e.g., do not make separate roles for every department or store branch).
2. **The Hybrid ABAC Pattern (Relation-First):**
   - Instead of manually creating a `group_id` or `tenant_id` column (which is strictly forbidden by database conventions), **create a one-to-many (1:n) RELATION** from your context table (e.g., `department` or `tenant`) to the `Account` table. This auto-generates a non-editable foreign key column `department_id` or `tenant_id` on the `Account` table.
   - Similarly, **create a one-to-many (1:n) RELATION** from the same context table to your business/data table (e.g., `sales_record`), which auto-generates the corresponding FK column on the business table.
   - Define a single generic role representing the user's functional capability (e.g., `Staff`).
   - Configure Row-Level Security (RLS) filters inside that role's table permissions to dynamically isolate rows at query time by comparing the auto-generated FK columns:    Table.group_id == Account.group_id

---

## 7. Environment Lifecycle Model

* **实时预览**: Hot-reloading, local sandbox. Instantly reflects UI edits in a local window. No build compile or backend synchronization is required during rapid frontend iteration.
* **预览**: Compiles and builds the current source into a staging release, providing a unique staging URL. Necessary for deep verification testing of custom components and payment simulations.
* **发布**: Deploys the code to the production environment for live users. If database tables, APIs, or Actionflows were modified, they must be synchronized using **同步变更** to apply schema migrations to production servers.

实时预览, 预览 and 发布 are things the USER drives from the editor — you cannot open a preview window or ship a release. What you can drive is the backend: load the `runtime` plugin to run an action flow node by node against the real backend, read and write table data as admin or as a given user, and read what the deployed app actually returns. Hand the user anything that needs a browser (visual checks, custom components, a real payment flow, a mini-program audit) and say plainly that it is theirs to do.

---

## 8. Diagnostics and Troubleshooting Framework

0. **Reproduce it**:
   * Run the thing that failed before theorizing about why. `runtime.debug_flow` executes    the draft action flow node by node and reverts its writes, and gives you the per-node    input, output and `traceId` the rest of this framework needs. A bug you have not    reproduced is a bug you are guessing at.
1. **Check Edit-time Warnings (Error Collector)**:
   * Look for unmapped input parameters, invalid expressions, or variable mismatch warnings    listed under Zion's navigation bar error console.
2. **Retrieve execution details (Log Service)**:
   * Query the runtime logs using the exact `traceId` attached to the failed request.
   * Trace backend code block execution steps, comparing timestamp drift and evaluating    input parameters.
3. **Database Constraints Validation**:
   * If database actions throw `unique_constraint_violation` during data imports or    integrations, check if the conflict resolution rule is set to `Skip` or `Update`    on the unique fields.

---

## 9. Platform-Specific Features

### Deployment Targets
Each project can publish to three independent client app targets, all sharing the same backend:
* **Web**: Standard browser application with a unique URL.
* **Mobile**: Native iOS app. Android is not available yet.
* **WeChat Mini Program (微信小程序)**: Mini program running inside the WeChat app. Requires a registered WeChat Mini Program account (AppID) linked to the project.

### WeChat Mini Program Lifecycle
The mini program publish flow is distinct from web/mobile:
1. **实时预览**: Hot-reload preview inside the editor — same as web.
2. **预览**: Builds a trial version QR code scannable in WeChat DevTools. No audit needed.
3. **提交微信审核**: Submits the build to WeChat platform for review (1–7 business days).
4. **发布**: After audit approval, publish the version. Backend schema changes still require 「同步变更」 separately; mini program code and backend are released independently. Mini program releases are fully independent from the web/mobile release cycle.

### Editor Labels When Talking to the User
The Zion editor's interface is in Chinese. These instructions name things in English; when you tell the user where something is or what it is called in the editor, use the editor's own label instead:
* Top tabs: Design / Data / Action / Settings → 设计 / 数据 / 行为 / 设置
* Actionflow → 行为流; Payment settings → 行为 → 支付; Permissions → 设置 → 权限管理
* Roles: Anonymous user → 游客; Logged-in user → 已登录用户
* Mirror → 实时预览; Preview → 预览; Publish → 发布; Sync Backend → 同步变更

### Payment Gateways
* **WeChat Pay**: Native WeChat Pay v3 API. Requires merchant ID and API credentials.
* **Alipay**: Alipay payment gateway.
* **Airwallex**: Cards and local payment methods, one-time and subscriptions. Not available on the WeChat Mini Program, and only offered where Airwallex is enabled for the project.

### Authentication Providers
* WeChat (OAuth via WeChat Open Platform)
* QQ
* DingTalk (钉钉)
* Feishu / Lark (飞书)
* Email/password

### Timezone & Locale
Product default timezone: **Asia/Shanghai** (UTC+08:00). A project can override it; the zone actually in effect is `timezone` in GET_PROJECT_OVERVIEW. Default UI language: Simplified Chinese (zh-CN).
