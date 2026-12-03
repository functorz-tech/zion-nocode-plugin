# AI agents (ZAI)

## AI Agent (ZAI) Domain Knowledge
A ZAI config is an LLM-backed agent the app runs via a "Run AI" action / action-flow node (asynchronous only). An agent has a name + description, a model, sampling settings (temperature, maxRound, max output tokens), a system + user **prompt**, and its **output**.

### Reading
`GET_ZAI_MODEL_OPTIONS` returns the models currently selectable in this project. `GET_ALL_ZAI_CONFIGS_INFO` summarizes every agent; `GET_ZAI_CONFIG_DETAIL` returns one agent's full config — its input args (with their map keys), its prompt components each with the **schema path** of its text binding, its output config and structured-output fields, its database/API contexts (with the query schema paths for the request-filter tools), its knowledge base, and its callable tools.

### Creating & editing
`ADD_ZAI_CONFIGS` seeds an agent with default empty system + user prompts and plain-text output; adding the first agent also provisions the AI conversation tables/relations/permissions. Edit scalar config (name, description, temperature, maxRound) with `UPDATE_ZAI_CONFIG`. The **model** is required when creating an agent and can be changed via `UPDATE_ZAI_CONFIG`. Call `GET_ZAI_MODEL_OPTIONS` first. If the user did not name a model, choose a selectable model whose capabilities fit the request; prefer the one whose `defaultModel` is true, which matches the editor's default. Only models the deployment ships as SYSTEM ever carry that marker — a project whose catalog is all custom models has none, so treat it as a tie-breaker rather than the thing you look for. Copy its exact `customModelIdentifier` ({id, namespace}). Never fabricate or omit the identifier.

### Running an agent
A prompt that reads well is not a prompt that works, and structured output is where the difference usually shows; each run is a real model call against the project's AI allowance. Inside the editor, `zai.debug_chat` runs the DRAFT agent with the input arguments you give it and returns each turn's output — the same debug run the editor's agent tester performs. It needs the editor's draft, so it is unavailable outside it; from elsewhere, invoke the DEPLOYED agent through the runtime API instead. Either way each run is a real model call against the project's AI allowance, so choose the inputs deliberately rather than looping.

`structuredOutput: true` in `GET_ZAI_MODEL_OPTIONS` is what the model's descriptor claims, not something the platform enforces. A model advertising it can still answer with the JSON Schema envelope it was handed instead of an instance of it — `{"type":"object","properties":{…}}` where you expected `{"scene":"…"}` — and nothing downstream rejects that, so the agent looks configured and every consumer of its output is wrong. Read one real answer before building on the shape.

### Prompts are bindings, not a ZAI tool
A prompt's text is an ordinary data binding. Read its `valueSchemaPath` from `GET_ZAI_CONFIG_DETAIL` and edit it with the bindings plugin (the CREATE_*_BINDING tools) at that path — there is no ZAI prompt-edit tool.

An agent's own input args are not top-level options: they hang off `Input`, so the menuPath is `["Context", "Input", "<arg name>"]`, beside `Logged in user` and `Current time`. Binding `["Context", "<arg name>"]` fails with "Can not find option … in [Logged in user, Current time, Input]", which reads like the arg does not exist rather than like it is one level further down. `BROWSE_DATA_BINDING_OPTIONS` renders the arg under `Input`, but read the level off its menuPath rather than off the indentation.

### System AI conversation tables
Creating the first agent provisions four protected system tables that store agent runs. They are platform-managed (read-only — never add fields to or edit them; for a user-facing chat feature build your own tables instead). Their individual roles, in a 1:n chain:
- `conversation` — a chat thread with an agent, owned by an account (account → conversations).
- `message` — one turn within a conversation (conversation → messages); also linked to its account.
- `message_content` — a single content block of a message: text or media, image / video / file (message → contents).
- `tool_usage_record` — a record of one tool call made while producing a message, including any error (message → tool_calls).

### Giving the agent context (what it can read)
Beyond its prompt, an agent reads context — all shown by `GET_ZAI_CONFIG_DETAIL`:
- **Database tables** — `ADD_ZAI_CONFIG_DB_CONTEXTS` (`UPDATE_ZAI_CONFIG_DB_CONTEXT` / `DELETE_ZAI_CONFIG_DB_CONTEXTS`). Each is a per-table query with column/relation selection; narrow which rows it sees by editing the query's `filters` with the request-filter tools at the `querySchemaPath` from `GET_ZAI_CONFIG_DETAIL`.
- **Knowledge base** — existing knowledge-base files and retrieval settings are shown by `GET_ZAI_CONFIG_DETAIL`, but Copilot cannot mutate them. Ask the user to manage them in the editor.
- **External APIs** — workspace HTTP APIs, via `ADD_ZAI_CONFIG_API_CONTEXTS` (`UPDATE_ZAI_CONFIG_API_CONTEXT` / `DELETE_ZAI_CONFIG_API_CONTEXTS`).

### Giving the agent tools (what it can call)
`ADD_ZAI_CONFIG_TOOLS` lets the agent call action flows, external APIs, or other agents (`UPDATE_ZAI_CONFIG_TOOL` / `DELETE_ZAI_CONFIG_TOOLS`). Tune a callable tool's per-input descriptions with `UPDATE_ZAI_CONFIG_TOOL_DESCRIPTION_CONFIGS`.
### Passing a list into a list-typed input arg
To declare a list input, choose a base type from `GET_ZAI_CONFIG_SELECTABLE_TYPES` and set `arrayLevel: 1` (or `arrayLevel: 2` for a list of lists). Fill it where the agent is invoked. In the calling action flow's Run-AI node, bind it with an **array-mapping** formula at the input's schema path. The agent then runs once over the whole list.
### Typed input args & output
Declare typed inputs with `ADD_ZAI_CONFIG_INPUT_ARGS` (and `UPDATE_ZAI_CONFIG_INPUT_ARGS` / `DELETE_ZAI_CONFIG_INPUT_ARGS`). Each
arg's `type` is a `typeIdentifier` copied verbatim from `GET_ZAI_CONFIG_SELECTABLE_TYPES` — primitives, tables,
and custom object/enum types are all selectable; `arrayLevel` wraps it as a list (1) or list-of-lists
(2), for any element type (a list of image is the common multi-image intake — see "Passing a list into
an input arg" above). Configure output with `UPDATE_ZAI_CONFIG_OUTPUT`: `isStructured=false` for plain streamed text, or
`isStructured=true` with an `outputType` (a `typeIdentifier` from `GET_ZAI_CONFIG_SELECTABLE_TYPES`) for a typed
object — for a bespoke object shape, define the object type first with the type-system tools, then
select its `typeIdentifier`.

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
| List agents | `GET_ALL_ZAI_CONFIGS_INFO` | — |
| Agent detail (ids/paths) | `GET_ZAI_CONFIG_DETAIL` | `configId` or `schemaPath` |
| Selectable I/O types | `GET_ZAI_CONFIG_SELECTABLE_TYPES` | `slot` |
| Create agents | `ADD_ZAI_CONFIGS` | `items` |
| Update an agent | `UPDATE_ZAI_CONFIG` | `configId` |
| Delete agents | `DELETE_ZAI_CONFIGS` | `configIds` |
| Add input args | `ADD_ZAI_CONFIG_INPUT_ARGS` | `configId`, `items` |
| Update input args | `UPDATE_ZAI_CONFIG_INPUT_ARGS` | `configId`, `items` |
| Delete input args | `DELETE_ZAI_CONFIG_INPUT_ARGS` | `argKeys`, `configId` |
| Duplicate an agent with its output types | `DUPLICATE_ZAI_CONFIG` | `sourceZAiConfigId` |
| Read agent groups | `GET_ZAI_CONFIG_GROUPS` | — |
| Create agent groups | `ADD_ZAI_CONFIG_GROUPS` | `groups` |
| Rename agent groups | `UPDATE_ZAI_CONFIG_GROUPS` | `groups` |
| Delete agent groups | `DELETE_ZAI_CONFIG_GROUPS` | `groupIds` |
| File agents into a group | `MOVE_ZAI_CONFIGS_TO_GROUP` | `items` |
| Set output config | `UPDATE_ZAI_CONFIG_OUTPUT` | `configId` |

`ADD_ZAI_CONFIGS` seeds each agent with empty system + user prompt components and a plain-text
output; the **first** agent also provisions the AI-conversation tables / relations / permissions.
Read ids and the prompt/output `schemaPath`s back from `GET_ZAI_CONFIG_DETAIL`, then fill the prompts
and input-arg bindings with `data-binding.md` at those paths. An action flow invokes the agent via a
Run AI node (`actionflow.md`) that references the config by id.

**Choosing a model (no editor needed):** set it with `UPDATE_ZAI_CONFIG`'s `customModelIdentifier` ({id, namespace}). Discover valid ids + features (vision / file support) from the backend descriptor:

```bash
npx -y zion-mcp@2.8.10 platform graphql --query '{ supportedCustomModelDescriptor { chatModelDescriptors } }'
```
Copy an `id` (with its `namespace`) back verbatim — never fabricate one — then verify with `GET_ZAI_CONFIG_DETAIL`.

## Arguments (generated from ztype)

Shapes and field docs below are generated from ztype's `tool-schemas.json` (the source of truth) — never hand-built. `schemaPath` is a `DiffPathComponents` array (`{key}` for an object step, `{index}` for an array step) and is always read back from a discovery call (see above), never fabricated.

### `ADD_ZAI_CONFIGS`

Create one or more AI agents. Each is seeded with default empty system + user prompts, no input args, and plain-text output; edit prompt text afterwards with the bindings plugin at the schema paths from GET_ZAI_CONFIG_DETAIL. Leave `groupId` unset unless the agent belongs in a specific group — naming one also edits the group configuration, so GET_ZAI_CONFIG_GROUPS has to be read first.
- `items` *(required)*: `array<{customModelIdentifier: {id: string, namespace?: string}, groupId?: string, name?: string}>` — AI agents to create. Each is seeded with the default system + user prompt components (empty text bindings, edit them via the CREATE_*_BINDING tools at the schema paths from GET_ZAI_CONFIG_DETAIL), an empty input-arg set and a plain-text output config. Adding the first agent also provisions the AI conversation tables/relations/permissions if absent.
  - `items[].customModelIdentifier` — Required model for this agent: the full model identifier ({ id, namespace }) returned by GET_ZAI_MODEL_OPTIONS. Pass a selectable option verbatim; never hand-build it.
  - `items[].groupId` — Target group id, as the AI-agent group listing reports it; omit to leave the agent ungrouped.
  - `items[].name` — Display name of the new AI agent, at most 40 characters; defaults to 'Agent<n>' when omitted.

### `UPDATE_ZAI_CONFIG`

Update an agent's scalar config: name, description, temperature, maxRound, or model.
- `configId` *(required)*: `string` — The id of the AI agent to update.
- `customModelIdentifier`: `{id: string, namespace?: string}` — Model to use: the full model identifier ({ id, namespace }) returned by GET_ZAI_MODEL_OPTIONS — pass it verbatim, never hand-build it. The deprecated `model` field is never written; selecting a model goes through this identifier.
- `description`: `string` — New description.
- `ignoreNullValuesFromContext`: `boolean` — Whether null values from the selected context are ignored.
- `imageInputQuality`: `enum(LOW|HIGH)` — Image input quality: LOW or HIGH.
- `maxRound`: `integer` — Maximum number of agent rounds.
- `name`: `string` — New display name, at most 40 characters.
- `temperature`: `number` — Sampling temperature.

### `ADD_ZAI_CONFIG_INPUT_ARGS`

Add typed input arguments. Copy each base typeIdentifier from GET_ZAI_CONFIG_SELECTABLE_TYPES and use arrayLevel when a list or nested list is required.
- `configId` *(required)*: `string`
- `items` *(required)*: `array<{arrayLevel?: integer, displayName: string, type?: string}>`
  - `items[].arrayLevel` — How many list levels wrap the picked type: 0 = the type itself (default), 1 = a list of it, 2 = a list of lists. The query enumerates base types only, since the nesting has no end, so a list is asked for here and never by bracketing the identifier. The optional wrapper of the identifier passed alongside becomes the list's own: pick `null|t` for a list that may be absent, the concrete `t` for one that may not.
  - `items[].displayName` — Human-readable name of the input argument; must differ from every other input argument of the agent.
  - `items[].type` — The argument's type. Copy a `typeIdentifier` returned by GET_ZAI_CONFIG_SELECTABLE_TYPES verbatim — never hand-build the string. A `typeIdentifier` echoed by a create or copy call counts as copied, not assembled. Defaults to an optional string when omitted.

### `UPDATE_ZAI_CONFIG_OUTPUT`

Configure the agent's output: plain streamed text (isStructured=false) or a structured typed object (isStructured=true with an outputType copied from GET_ZAI_CONFIG_SELECTABLE_TYPES).
- `arrayLevel`: `integer` — An agent returns one structured value, so this slot takes no list and the only accepted value is 0. It is kept, and a level above 0 rejected, so a caller still holding an older tool schema is told what happened instead of quietly getting a scalar.
- `configId` *(required)*: `string` — The id of the AI agent whose output config to update.
- `isStreaming`: `boolean` — Whether the plain-text output streams. Only meaningful when not structured.
- `isStructured`: `boolean` — Whether the agent emits a structured (typed) output (true) or plain text (false). Switching to structured seeds `outputType` to string when none is given; switching to plain text drops the output type.
- `maxTokenSize`: `integer` — Max output token size.
- `outputDescriptionConfig`: `{description?: string, fieldDescriptionByType?: map<string, object>}` — Field-description config for the output: a `description` plus `fieldDescriptionByType` (per-type field descriptions). Replaces the whole description config when provided.
- `outputType`: `string` — The structured output's type. Copy a `typeIdentifier` returned by GET_ZAI_CONFIG_SELECTABLE_TYPES verbatim — never hand-build the string. A `typeIdentifier` echoed by a create or copy call counts as copied, not assembled. Only meaningful when the output is structured.

Then ship:

```bash
npx -y zion-mcp@2.8.10 schema validate && npx -y zion-mcp@2.8.10 project sync-backend
```
`project sync-backend` aborts with `SAVE_SCHEMA_WITHOUT_PATCHES` when nothing is pending — make at least one change before shipping.
