# API integrations (external HTTP data sources)

## API Integration Domain Knowledge
An API integration is a saved external HTTP endpoint the project can use as a data source. APIs are organized into **workspaces**: a workspace groups related endpoints and holds shared **constants** (e.g. a base URL or API key) the endpoints reference, so credentials live in one place. The action-flow "Call API" node invokes these workspace APIs.

### Anatomy
- **Workspace**: a named group with a description and a set of `constants`.
- **API**: an HTTP `method` + URL under a workspace, with request **parameters** (each at a `location`: `PATH`, `QUERY`, `HEADER`, `FORM_BODY`, or a field of the `JSON_BODY`), typed **response configs** (the result shape downstream binds from), and declared **input variables** (the values a caller supplies). A parameter's value is a binding: most often one of this API's input variables, a workspace constant or a secret, or a literal.

### Workflow
Read before editing: `GET_ALL_API_WORKSPACES` / `GET_ALL_APIS_INFO`, then `GET_API_DETAIL` for an API's ids — never fabricate them. Its summary says what each parameter and JSON body field is bound to (`boundTo`), which input variables nothing uses yet (`unusedInputs`) and how many fields each response type has (`fieldCount`); the FULL detail is the raw schema and is only for what the summary leaves out. Every write echoes the part of the API it changed, so read it there rather than calling `GET_API_DETAIL` again. To build one:

1. **Workspace and credentials**: `ADD_API_WORKSPACES`, then `ADD_API_WORKSPACE_CONSTANTS` for a base URL or key, or a secret through the 'secret' plugin for anything the user must enter themselves. A credential is never an input variable and never a literal on a parameter.
2. **The API and its inputs**: `ADD_APIS` with the `inputVariables` a caller passes and the `responseConfigs` it returns. When the user pastes a cURL command, `api import-curl` creates the whole API from it instead and moves its credentials into empty secrets for the user to fill in.
3. **URL**: `SET_API_URL_TEMPLATE` takes the whole URL as one template — `{name}` marks a path variable, `?a=1` a query parameter — rather than adding the path one segment at a time.
4. **Body**: `SET_API_CONTENT_TYPE`; for JSON, pass the documented example as `sampleJson` so the body's fields exist from the start (Request Bodies below).
5. **Bindings**: bind each parameter and body field at the `valueSchemaPath` `GET_API_DETAIL` reports for it. An input variable is an option of the current API — list it with `BROWSE_DATA_BINDING_OPTIONS` at that path and bind it with `CREATE_OPTION_BINDING`; a fixed value with `CREATE_CONST_BINDING`; a fixed prefix joined to a value (`Bearer ` and a secret) with a formula binding.
6. **Check the request**: `api preview-request` with sample inputs shows the final URL, headers and body without sending anything; its `unresolved` list must be empty.
7. **Test call**: `api debug` sends the request once — in BUILD mode after the user confirms it — and returns the real response and how it differs from the declared shape. Give a `reason`. This is the way to see what the endpoint returns: do not sync the project to call it through the runtime, and do not hand-write the request in the sandbox, neither of which tests this configuration. When one call needs another's result (a token first), pass it with `inputsFrom` so the value never passes through you.
8. **Response shape**: `APPLY_API_JSON_SAMPLE` with the run's `fromDebugRunId`, once per response config the run reached, then settle each field its `needsYou` lists.
9. **Conversions**: `GET_API_CODEC_OPTIONS` for any media field (Request Bodies below).
10. **Sync once**, when the API is done — "Sync Backend" is what puts it in production.

### Timeout
Each API has a request `timeout` in seconds, 1 to 60, 30 when never set; ADD_APIS and UPDATE_API set it and GET_API_DETAIL reports it. Called from an action flow, the request is also cut off when the flow's own timeout runs out, whichever comes first, so raising an API's timeout helps only if the calling flow's timeout leaves room for it.

### Request Bodies
A body-carrying method needs a body FORMAT, and `SET_API_CONTENT_TYPE` is what sets it — `UPDATE_API` has no content-type argument and will reject one. For `application/json`, pass the example body as `sampleJson`: the body's object type is built from it in the same step, a top-level list becoming `arrayLevel: 1`. Without one the body starts as an empty object, which the editor flags until it has a field; fill it with `APPLY_API_JSON_SAMPLE` or the 'type' plugin's `ADD_TYPE_DEFINITION_FIELDS` on the `bodyType` `GET_API_DETAIL` reports — the JSON type stands in for a body only when its shape really changes from call to call. The two form formats take their fields from `ADD_API_PARAMETERS` instead. Switching format DISCARDS the body that was there; picking the format it already has changes nothing and says so, and `resetBody: true` is what starts it over. Never cycle the method away and back to force a reset, which throws the body parameters away with it.

A media field, or an object field carried as a JSON string, cannot travel over HTTP as itself: it needs a conversion, and a media field left without one leaves the API incomplete. `GET_API_CODEC_OPTIONS` says which slots need one and what each allows, and which conversions sit on a slot that no longer exists (`staleCodecs`); `SET_API_CODECS` applies one and `DELETE_API_CODECS` removes one, stale ones included.

### Response Shapes
A response config's type is what downstream reads the result through, and only an object type puts that result's fields where a binding can see and pick them. A JSON response still yields values — through the get-value-from-JSON formula — but the key path is a string you have to already know and spell by hand, nothing in the project lists what the payload holds, and a key that does not match it comes back empty rather than erroring; a text response does not even reach that formula. So give every response a shape. Build it from what the endpoint really returns: `APPLY_API_JSON_SAMPLE` with a `api debug` run's `fromDebugRunId`, or with the documented example as `sampleJson` when a test call is not possible. `ADD_API_RESPONSE_CONFIGS` / `UPDATE_API_RESPONSE_CONFIGS` with `seedObjectType: true` mint an empty object type owned by this API, to describe by hand with `ADD_TYPE_DEFINITION_FIELDS` only when there is no example at all; add `arrayLevel: 1` where the endpoint returns a list of that shape. Reach for the JSON type only when the body's shape genuinely varies from call to call, and for text only when the response is not JSON at all (a 204 with no content, a plain-text body). A response status's `name` is an identifier — letters, digits and underscores only, never starting with a digit, and unique within the API — because it becomes a property of the API result that bindings read by name; each API has one fallback status, changed with `UPDATE_API_RESPONSE_CONFIGS`.

### Types
Every `type` argument here is picked, not written: call `GET_API_SELECTABLE_TYPES` for the slot being filled and copy a returned `typeIdentifier` verbatim. A private object type belongs to the one feature that owns it and is never offered to another, so to reuse a shape some other feature owns, publish it with `PUBLISH_OBJECT_TYPE` — it keeps its id and becomes selectable — and pick it here. This API's own JSON body type is the exception — it is already this API's, so describe it in place with `ADD_TYPE_DEFINITION_FIELDS`. Lists are not enumerated — the nesting has no end — so a list response or input variable is a returned identifier plus `arrayLevel: 1`; the URL, header and form-body parameters hold one value, take no `arrayLevel`, and accept no list at all.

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
| List workspaces | `GET_ALL_API_WORKSPACES` | — |
| One workspace in full (constants + their value schemaPaths) | `GET_API_WORKSPACE_DETAIL` | `workspaceId` |
| List API endpoints | `GET_ALL_APIS_INFO` | — |
| API detail (ids, params, responses) | `GET_API_DETAIL` | `apiId` or `schemaPath` |
| Types one slot accepts (needs `apiId`, or `workspaceId` for a constant) | `GET_API_SELECTABLE_TYPES` | `slot` |
| Add workspaces | `ADD_API_WORKSPACES` | `items` |
| Update a workspace | `UPDATE_API_WORKSPACE` | `workspaceId` |
| Delete workspaces | `DELETE_API_WORKSPACES` | `workspaceIds` |
| Add workspace constants | `ADD_API_WORKSPACE_CONSTANTS` | `items`, `workspaceId` |
| Update workspace constants | `UPDATE_API_WORKSPACE_CONSTANTS` | `items`, `workspaceId` |
| Delete workspace constants | `DELETE_API_WORKSPACE_CONSTANTS` | `constantNames`, `workspaceId` |
| Add API endpoints | `ADD_APIS` | `items` |
| Update an API endpoint | `UPDATE_API` | `apiId` |
| Set the whole URL from a template | `SET_API_URL_TEMPLATE` | `apiId`, `urlTemplate` |
| Build a body or response type from example JSON | `APPLY_API_JSON_SAMPLE` | `apiId`, `mode`, `target` |
| Delete API endpoints | `DELETE_APIS` | `apiIds` |
| Move API endpoints between workspaces | `MOVE_APIS_TO_WORKSPACE` | `apiIds`, `targetWorkspaceId` |
| Body slots that accept a value conversion | `GET_API_CODEC_OPTIONS` | `apiId` |
| Set a body slot's value conversion | `SET_API_CODECS` | `apiId`, `items`, `target` |
| Remove a body slot's value conversion | `DELETE_API_CODECS` | `apiId`, `items`, `target` |
| Add request parameters | `ADD_API_PARAMETERS` | `apiId`, `items` |
| Update request parameters | `UPDATE_API_PARAMETERS` | `apiId`, `items` |
| Delete request parameters | `DELETE_API_PARAMETERS` | `apiId`, `items` |
| Add response configs | `ADD_API_RESPONSE_CONFIGS` | `apiId`, `items` |
| Update response configs | `UPDATE_API_RESPONSE_CONFIGS` | `apiId`, `items` |
| Delete response configs | `DELETE_API_RESPONSE_CONFIGS` | `apiId`, `uniqueIds` |
| Add input variables | `ADD_API_INPUT_VARIABLES` | `apiId`, `items` |
| Update input variables | `UPDATE_API_INPUT_VARIABLES` | `apiId`, `items` |
| Delete input variables | `DELETE_API_INPUT_VARIABLES` | `apiId`, `variableNames` |
| Duplicate an API with its private types | `DUPLICATE_API` | `sourceApiId` |
| Regroup APIs without copying them | `MOVE_APIS_TO_WORKSPACE` | `apiIds`, `targetWorkspaceId` |
| Slots that can carry a value conversion | `GET_API_CODEC_OPTIONS` | `apiId` |
| Set a body slot's wire conversion | `SET_API_CODECS` | `apiId`, `items`, `target` |
| Remove a body slot's wire conversion | `DELETE_API_CODECS` | `apiId`, `items`, `target` |

Build top-down: `ADD_API_WORKSPACES` → `ADD_API_WORKSPACE_CONSTANTS` (API keys / base URLs) → `ADD_APIS` (each under a `workspaceId`) → `ADD_API_PARAMETERS` + `ADD_API_RESPONSE_CONFIGS` + `ADD_API_INPUT_VARIABLES`. Read `apiId` / `workspaceId` and parameter / response unique ids back from `GET_ALL_API_WORKSPACES` / `GET_API_DETAIL` before editing or deleting — never fabricate them. Every type on an API is a `typeIdentifier` copied verbatim from `GET_API_SELECTABLE_TYPES` for that exact slot — `RESPONSE_BODY`, `JSON_BODY`, `INPUT_VARIABLE`, `WORKSPACE_CONSTANT`, or one of `PATH_`/`QUERY_`/`HEADER_`/`FORM_BODY_PARAMETER`. What a slot accepts depends on where it sits, so ask per slot (passing that API's `apiId`) and never assemble or edit the string; a value off that list is rejected. Bind a constant or input variable into a parameter value with `data-binding.md`. Check the draft with `api preview-request` (sends nothing) and `api debug` (one real call through the project runtime, masked; get the user's go-ahead and pass `reason`), then build a response from the run with `APPLY_API_JSON_SAMPLE` `fromDebugRunId`. `api import-curl` creates an API from a curl command, moving its credentials into valueless secrets for `secret save-value`.

## Arguments (generated from ztype)

Shapes and field docs below are generated from ztype's `tool-schemas.json` (the source of truth) — never hand-built. `schemaPath` is a `DiffPathComponents` array (`{key}` for an object step, `{index}` for an array step) and is always read back from a discovery call (see above), never fabricated.

### `GET_API_SELECTABLE_TYPES`

Return the typeIdentifiers selectable for one API type slot — an input variable, a path / query / header / form-body parameter, the JSON body, a response body, or a workspace constant. What a slot accepts depends on where it sits, so ask per slot, then copy a returned typeIdentifier verbatim into ADD_API_INPUT_VARIABLES, ADD_API_PARAMETERS, ADD_API_RESPONSE_CONFIGS or ADD_API_WORKSPACE_CONSTANTS — never assemble one by hand — brackets in a `type` are rejected. A list is the returned identifier with `arrayLevel: 1` (2 for a list of lists), where the slot takes one.
- `apiId`: `string` — The API whose slot is being filled. Required for every slot except WORKSPACE_CONSTANT, which is workspace-level and takes `workspaceId` instead.
- `slot` *(required)*: `enum(INPUT_VARIABLE|PATH_PARAMETER|QUERY_PARAMETER|HEADER_PARAMETER|FORM_BODY_PARAMETER|JSON_BODY|RESPONSE_BODY|WORKSPACE_CONSTANT)`
- `workspaceId`: `string` — WORKSPACE_CONSTANT only: the workspace the constant belongs to.

### `GET_API_WORKSPACE_DETAIL`

One workspace in full: its constants — each with the value schemaPath CREATE_CONST_BINDING writes, the only binding that slot takes — and the APIs it holds. Read it before editing a workspace or its constants. Use a workspaceId from GET_ALL_API_WORKSPACES.
- `workspaceId` *(required)*: `string` — The workspace to read, from GET_ALL_API_WORKSPACES.

### `ADD_API_WORKSPACES`

Create one or more API workspaces (name + description). Add their constants and APIs afterwards.
- `items` *(required)*: `array<{description?: string, displayName: string}>`

### `ADD_API_WORKSPACE_CONSTANTS`

Add shared constants (base URLs, API keys, tokens) to a workspace; its APIs reference them instead of inlining secrets. Each one is created with no value: write it with CREATE_CONST_BINDING at the value schemaPath the result echoes. That slot takes a literal and nothing else — no option, formula or conditional binding, matching the editor's constants table, which offers no variable picker there. To let a request use a value the project already holds (a secret, say), bind it on the API's parameter or URL instead.
- `items` *(required)*: `array<{arrayLevel?: integer, name: string, type: string}>`
  - `items[].arrayLevel` — How many list levels wrap the picked type: 0 = the type itself (default), 1 = a list of it, 2 = a list of lists. The query enumerates base types only, since the nesting has no end, so a list is asked for here and never by bracketing the identifier. The optional wrapper of the identifier passed alongside becomes the list's own: pick `null|t` for a list that may be absent, the concrete `t` for one that may not.
  - `items[].type` — copy a `typeIdentifier` GET_API_SELECTABLE_TYPES returns for this slot, verbatim. What a slot accepts depends on where it sits, so never assemble one: an id that does not exist, or a type the slot does not take, is rejected. A `typeIdentifier` echoed by a create or copy call counts as copied, not assembled. Where the slot takes a list, say so with `arrayLevel` rather than by writing brackets: the identifier stays exactly as the query returned it.
- `workspaceId` *(required)*: `string`

### `ADD_APIS`

Create one or more API endpoints under a workspaceId: name, HTTP method, base URL, and optionally the `inputVariables` and `responseConfigs`. Give the full URL with SET_API_URL_TEMPLATE afterwards.
- `items` *(required)*: `array<{displayName: string, inputVariables?: array<{arrayLevel?: integer, displayName: string, type: string}>, method: enum(GET|POST|PUT|DELETE|PATCH|OPTIONS|HEAD), paginationEnabled?: boolean, responseConfigs?: array<{arrayLevel?: integer, isCustom?: boolean, name: string, responseType?: string, seedObjectType?: boolean, statusCode: array<string>}>, timeout?: integer, url: string, useAsData?: boolean, workspaceId: string}>`
  - `items[].inputVariables[].arrayLevel` — How many list levels wrap the picked type: 0 = the type itself (default), 1 = a list of it, 2 = a list of lists. The query enumerates base types only, since the nesting has no end, so a list is asked for here and never by bracketing the identifier. The optional wrapper of the identifier passed alongside becomes the list's own: pick `null|t` for a list that may be absent, the concrete `t` for one that may not.
  - `items[].inputVariables[].type` — copy a `typeIdentifier` GET_API_SELECTABLE_TYPES returns for this slot, verbatim. What a slot accepts depends on where it sits, so never assemble one: an id that does not exist, or a type the slot does not take, is rejected. A `typeIdentifier` echoed by a create or copy call counts as copied, not assembled. Where the slot takes a list, say so with `arrayLevel` rather than by writing brackets: the identifier stays exactly as the query returned it.
  - `items[].paginationEnabled` — When true, 'pageIndex'/'pageSize' input variables are seeded to page list responses.
  - `items[].responseConfigs` — A fallback status named `Fallback` is created unless a fallback status is supplied; a custom status must not reuse that name. Request parameters are added separately with ADD_API_PARAMETERS.
  - `items[].responseConfigs[].arrayLevel` — How many list levels wrap the picked type: 0 = the type itself (default), 1 = a list of it, 2 = a list of lists. The query enumerates base types only, since the nesting has no end, so a list is asked for here and never by bracketing the identifier. The optional wrapper of the identifier passed alongside becomes the list's own: pick `null|t` for a list that may be absent, the concrete `t` for one that may not. Wraps the seeded object type, or the default optional string when neither [responseType] nor [seedObjectType] is given.
  - `items[].responseConfigs[].isCustom` — true → matches only the listed status codes; false (default) → the fallback config that matches everything else (an API always has exactly one).
  - `items[].responseConfigs[].name` — Name of the status, e.g. success or notFound. Letters, digits and underscores only, and never starting with a digit — the name becomes a property of the API result that bindings read by name, and must be unique within the API.
  - `items[].responseConfigs[].responseType` — Type of the response body; defaults to an optional string. Only an object type puts the response's fields where a binding can see and pick them. A JSON response still yields values — through the get-value-from-JSON formula — but the key path is a string the caller has to already know and spell by hand, nothing lists what the payload holds, and a key that does not match comes back empty instead of failing; a text response does not even reach that formula. So describe the shape whenever the endpoint documents one — `seedObjectType` is the way to — and keep JSON for a body whose shape genuinely varies. Otherwise copy a `typeIdentifier` GET_API_SELECTABLE_TYPES returns for this slot, verbatim. What a slot accepts depends on where it sits, so never assemble one: an id that does not exist, or a type the slot does not take, is rejected. A `typeIdentifier` echoed by a create or copy call counts as copied, not assembled. Where the slot takes a list, say so with `arrayLevel` rather than by writing brackets: the identifier stays exactly as the query returned it.
  - `items[].responseConfigs[].seedObjectType` — true mints an empty object type owned by this API and points the response at it — the response half of what `application/json` does for a request body. Fill it in with ADD_TYPE_DEFINITION_FIELDS at the `responseTypeId` the result echoes. It supplies the type, so `responseType` is rejected beside it; `arrayLevel: 1` makes the response a list of it.
  - `items[].responseConfigs[].statusCode` — HTTP status codes this config matches (e.g. ['200']); the fallback ignores them.
  - `items[].timeout` — Request timeout in seconds, 1 to 60. Defaults to 30. Inside an action flow a call is also cut off when the flow runs out of time.
  - `items[].url` — Base URL only — scheme + host (+ port), e.g. "https://api.example.com". No sub-path, query string or fragment: give the whole URL afterwards with SET_API_URL_TEMPLATE, which splits it into PATH and QUERY parameters.
  - `items[].useAsData` — true (default) exposes the API as a queryable data source; false makes it action-only.

### `UPDATE_API`

Update an endpoint's scalar config: name, method, base URL, pagination, request timeout, or whether it is usable as data. The request body's format is NOT here — that is SET_API_CONTENT_TYPE. Read the apiId from GET_ALL_APIS_INFO.
- `apiId` *(required)*: `string`
- `displayName`: `string`
- `method`: `enum(GET|POST|PUT|DELETE|PATCH|OPTIONS|HEAD)` — New HTTP method. Switching from a body-less method (GET/DELETE/HEAD/OPTIONS) to one that carries a body defaults the API to a JSON body and seeds an empty object type for it; change or drop that with SET_API_CONTENT_TYPE.
- `paginationEnabled`: `boolean`
- `timeout`: `integer` — Request timeout in seconds, 1 to 60.
- `url`: `string` — New base URL, as a literal — scheme + host (+ port) only. To point the URL at a workspace constant or another value instead of a literal, bind it with the CREATE_*_BINDING tools at the `urlSchemaPath` GET_API_DETAIL reports.
- `useAsData`: `boolean`

### `ADD_API_PARAMETERS`

Add request parameters to an API. Each has a `location` — `PATH`, `QUERY`, `HEADER` or `FORM_BODY` — and a type; a PATH item with a `name` is a variable segment, one with only a `value` a literal segment. Bind each at the `valueSchemaPath` the result echoes. SET_API_URL_TEMPLATE sets a whole URL's path and query in one call.
- `apiId` *(required)*: `string`
- `items` *(required)*: `array<object · location: PATH → {index?: integer, value: string} | JSON_BODY → {arrayLevel?: integer, type: string} | QUERY|HEADER|PATH|FORM_BODY → {displayName?: string, index?: integer, name: string, type: string}>` — Parameters to add. The item shape is chosen by `location`: QUERY/HEADER/FORM_BODY (and variable PATH segments) carry name + type, a constant PATH segment carries `value`, and JSON_BODY carries just the body type.
  - `items[].index` *(when `location=PATH|QUERY|HEADER|FORM_BODY`)* — PATH only: the 0-based position the new segment takes, as GET_API_DETAIL lists the path; the segments from there on move one place right. Omit to append. Items apply in order, so a later item counts the segments an earlier one inserted. Use it to insert a segment in the middle of the path: deleting and re-adding the segments after it would drop the values bound to their path variables.
  - `items[].location` *(when `location=PATH`)* — Must be PATH.
  - `items[].location` *(when `location=JSON_BODY`)* — Must be JSON_BODY; an API has at most one JSON body.
  - `items[].location` *(when `location=QUERY|HEADER|PATH|FORM_BODY`)* — Where the parameter lives: QUERY, HEADER, PATH or FORM_BODY.
  - `items[].value` *(when `location=PATH`)* — The literal text of this path segment, e.g. 'v2'. Supplying `value` is what makes a PATH item a literal segment rather than a variable one.
  - `items[].arrayLevel` *(when `location=JSON_BODY`)* — How many list levels wrap the picked type: 0 = the type itself (default), 1 = a list of it, 2 = a list of lists. The query enumerates base types only, since the nesting has no end, so a list is asked for here and never by bracketing the identifier. The optional wrapper of the identifier passed alongside becomes the list's own: pick `null|t` for a list that may be absent, the concrete `t` for one that may not.
  - `items[].type` — copy a `typeIdentifier` GET_API_SELECTABLE_TYPES returns for this slot, verbatim. What a slot accepts depends on where it sits, so never assemble one: an id that does not exist, or a type the slot does not take, is rejected. A `typeIdentifier` echoed by a create or copy call counts as copied, not assembled. Where the slot takes a list, say so with `arrayLevel` rather than by writing brackets: the identifier stays exactly as the query returned it.
  - `items[].displayName` *(when `location=QUERY|HEADER|PATH|FORM_BODY`)* — PATH only: display name of the path variable.
  - `items[].name` *(when `location=QUERY|HEADER|PATH|FORM_BODY`)* — Parameter name (for PATH, the variable segment's name).

### `ADD_API_RESPONSE_CONFIGS`

Add typed response configs to an API — the shape of the JSON it returns, so downstream can bind to its fields. Pass `seedObjectType: true` to have that shape minted here and fill it in with ADD_TYPE_DEFINITION_FIELDS on the `responseTypeId` the result echoes; a response left as JSON exposes no field to pick, only a key path spelled by hand.
- `apiId` *(required)*: `string`
- `items` *(required)*: `array<{arrayLevel?: integer, isCustom?: boolean, name: string, responseType?: string, seedObjectType?: boolean, statusCode: array<string>}>`
  - `items[].arrayLevel` — How many list levels wrap the picked type: 0 = the type itself (default), 1 = a list of it, 2 = a list of lists. The query enumerates base types only, since the nesting has no end, so a list is asked for here and never by bracketing the identifier. The optional wrapper of the identifier passed alongside becomes the list's own: pick `null|t` for a list that may be absent, the concrete `t` for one that may not. Wraps the seeded object type, or the default optional string when neither [responseType] nor [seedObjectType] is given.
  - `items[].isCustom` — true → matches only the listed status codes; false (default) → the fallback config that matches everything else (an API always has exactly one).
  - `items[].name` — Name of the status, e.g. success or notFound. Letters, digits and underscores only, and never starting with a digit — the name becomes a property of the API result that bindings read by name, and must be unique within the API.
  - `items[].responseType` — Type of the response body; defaults to an optional string. Only an object type puts the response's fields where a binding can see and pick them. A JSON response still yields values — through the get-value-from-JSON formula — but the key path is a string the caller has to already know and spell by hand, nothing lists what the payload holds, and a key that does not match comes back empty instead of failing; a text response does not even reach that formula. So describe the shape whenever the endpoint documents one — `seedObjectType` is the way to — and keep JSON for a body whose shape genuinely varies. Otherwise copy a `typeIdentifier` GET_API_SELECTABLE_TYPES returns for this slot, verbatim. What a slot accepts depends on where it sits, so never assemble one: an id that does not exist, or a type the slot does not take, is rejected. A `typeIdentifier` echoed by a create or copy call counts as copied, not assembled. Where the slot takes a list, say so with `arrayLevel` rather than by writing brackets: the identifier stays exactly as the query returned it.
  - `items[].seedObjectType` — true mints an empty object type owned by this API and points the response at it — the response half of what `application/json` does for a request body. Fill it in with ADD_TYPE_DEFINITION_FIELDS at the `responseTypeId` the result echoes. It supplies the type, so `responseType` is rejected beside it; `arrayLevel: 1` makes the response a list of it.
  - `items[].statusCode` — HTTP status codes this config matches (e.g. ['200']); the fallback ignores them.

### `ADD_API_INPUT_VARIABLES`

Declare input variables on an API (`displayName`, `type`, `arrayLevel`) — the values a caller supplies. One does nothing until a parameter or body field is bound to it with CREATE_OPTION_BINDING; GET_API_DETAIL lists the ones nothing uses.
- `apiId` *(required)*: `string`
- `items` *(required)*: `array<{arrayLevel?: integer, displayName: string, type: string}>`
  - `items[].arrayLevel` — How many list levels wrap the picked type: 0 = the type itself (default), 1 = a list of it, 2 = a list of lists. The query enumerates base types only, since the nesting has no end, so a list is asked for here and never by bracketing the identifier. The optional wrapper of the identifier passed alongside becomes the list's own: pick `null|t` for a list that may be absent, the concrete `t` for one that may not.
  - `items[].type` — copy a `typeIdentifier` GET_API_SELECTABLE_TYPES returns for this slot, verbatim. What a slot accepts depends on where it sits, so never assemble one: an id that does not exist, or a type the slot does not take, is rejected. A `typeIdentifier` echoed by a create or copy call counts as copied, not assembled. Where the slot takes a list, say so with `arrayLevel` rather than by writing brackets: the identifier stays exactly as the query returned it.

Then ship:

```bash
npx -y zion-mcp@2.8.10 schema validate && npx -y zion-mcp@2.8.10 project sync-backend
```
`project sync-backend` aborts with `SAVE_SCHEMA_WITHOUT_PATCHES` when nothing is pending — make at least one change before shipping.
