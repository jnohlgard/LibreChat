# Responses API Fix Plan: `store: true` Persistence and `previous_response_id` Resume

**Status:** Not started
**Base commit:** `8ba76507a` (all line numbers below are valid against this commit; if your checkout differs, re-derive them using the grep list in Appendix C before editing)
**Branch to work on:** `fix/agents-responses-store-and-resume`
**Audience:** a fresh agent session implementing the two workstreams below, in order (A then B)

---

## The two problems

### Problem 1 — `store: true` does not persist messages

POST to the agents Responses API with `"store": true` (route: `POST /api/agents/responses`, defined in `api/server/routes/agents/responses.js:84`, router mounted at `api/server/index.js:402`) returns `200`, but **no messages ever reach the database**. The conversation document does get written, so the conversation exists with zero messages — invisible in any message list.

Root cause (verified at the running commit `77cb72e50`, which is byte-identical to base commit for this controller, and re-verified at base):

1. The data-layer `saveMessage` was consolidated in PR #11830 (`8ba2bde5c`, 2026-02-17, first released in chart-2.0.3). Since then it has the 3-arg signature at `packages/data-schemas/src/methods/message.ts:535`:

   ```ts
   async function saveMessage(
     { userId, isTemporary, expiredAt, interfaceConfig }: {...},  // first arg: an explicit context object
     params: {...},
     metadata: {...},
   )
   ```

   with a guard at `message.ts:550-552` that runs **before** the method's own try/catch:

   ```ts
   if (!userId) {
     throw new Error('User not authenticated');
   }
   ```

2. The two message-saving helpers in `api/server/controllers/agents/responses.js` still pass the raw Express `req` as the first argument (the pre-#11830 convention, when `saveMessage` read `req?.user?.id`):
   - `saveInputMessages` — `db.saveMessage(req, {...}, {context: 'Responses API - save user input'})` at line 334 (function at line 331)
   - `saveResponseOutput` — `db.saveMessage(req, {...}, {context: 'Responses API - save assistant response'})` at line 385 (function at line 362)

   `req.userId` is never set by remote-agent auth (`packages/api/src/middleware/remoteAgentAuth.ts` sets only `req.user`), so destructuring yields `userId: undefined` → the guard throws `User not authenticated`.

3. The throw is caught by the request-level catch in both save blocks (streaming at lines 1177-1201, non-streaming at lines 1378-1398), which logs only `getSafeErrorMetadata(saveError)` (`packages/api/src/utils/errors.ts:18` — deliberately only `{type, status?}`, no message/stack, to avoid echoing content) and does not fail the request. Hence the opaque log:

   ```
   debug: [saveConvo] Responses API - save conversation {"userId":"..."}
   error: [Responses API] Error saving response: {"userId":"..."}
   ```

   (Observed 5/5 times in pod logs of the running deployment; HTTP 200 was returned each time.)

4. `saveConversation` (line 412) is **not** broken — it already builds the correct explicit context object `{userId: req?.user?.id, isTemporary: req?.body?.isTemporary, interfaceConfig: req?.config?.interfaceConfig}` (lines 414-419), which is exactly the pattern the fix must replicate for the two `saveMessage` call sites.

Failure sequence with `store: true`: `saveConversation` succeeds → `saveInputMessages` throws → `saveResponseOutput` never runs → the conversation exists but has no messages.

Blast radius: broken in every release from chart-2.0.3 onward (PR #11830); ≤2.0.2 persisted correctly; **not fixed at base commit** — the controller is byte-identical between `77cb72e50` and `8ba76507a`.

The working reference implementation is `api/app/clients/BaseClient.js:1216-1309` (`saveMessageToDatabase`), which builds:

```js
const reqCtx = {
  userId: options?.req?.user?.id,
  isTemporary: options?.req?._agentEventBindingRetention?.isTemporary ?? options?.req?.body?.isTemporary,
  expiredAt: ...,
  interfaceConfig: options?.req?.config?.interfaceConfig,
};
```

and calls `db.saveMessage(reqCtx, {...}, {context})` — which is why normal `/api/agents/chat` persists fine.

### Problem 2 — `previous_response_id` resume is impossible for API-only clients

Introduced in PR #12263 (`381ed8539`, 2026-03-16, first released in chart-2.0.1; present in every current release including base):

1. New conversations get an **opaque** `uuidv4()` id (`api/server/controllers/agents/responses.js:615`: `const conversationId = request.previous_response_id ?? uuidv4();`). This id is **never exposed anywhere in the response object**, so API-only clients never learn it.

2. The resume gate (lines 588-628) treats `previous_response_id` as a **conversation** id: `db.getConvo(principal.userId, request.previous_response_id)` → 404 `Conversation not found` if no match. But the only ids the API hands back are `resp_…` response ids (generated at `packages/api/src/agents/responses/service.ts:310-312`). `resp_…` never matches a conversation id → **every resume attempt 404s**. Current workaround: resolve the conversation UUID via the JWT web endpoint `GET /api/convos` and send that — unusable for API-key-only clients.

3. Related defects in the same surface:
   - The response object hardcodes `store: false` in **both** builders regardless of the request: `packages/api/src/agents/responses/handlers.ts:168` (`buildResponse`, used by the streaming path and its SSE events) and `packages/api/src/agents/responses/service.ts:752` (`buildAggregatedResponse`, the non-streaming path). Misleading echo: the server did honor `store: true` for the save attempt, but the response lies.
   - `GET /api/agents/responses/:id` (`getResponse`, `api/server/controllers/agents/responses.js:1557-1640`) only accepts a conversation id and 404s on `resp_…` ids, even though the stored assistant message's `messageId` **is** the response id (`saveResponseOutput` stores `messageId: responseId` at line 387).

---

## Repo rules (read `CLAUDE.md` and `AGENTS.md` before starting)

- **Workspace boundaries:** new backend logic goes in TypeScript under `/packages/api`; keep `/api` changes minimal (thin JS wrappers). DB-specific shared logic goes in `/packages/data-schemas`. The fixes below are minimal, targeted edits inside existing code in each of those places, which is the intended pattern here.
- **Naming:** single-word file names; do not add multi-word file names. (This plan document is an exception: a plan, not code.)
- **Type safety:** never `any`; address all TS/ESLint diagnostics you introduce.
- **No comments narrating what code does**; JSDoc only for non-obvious logic.
- **Auth-cache policy (AGENTS.md):** code that **mutates user documents** must invalidate the auth user-document cache. These changes save conversations/messages, not user documents — N/A, but confirm nothing you touch writes to the user collection.
- **Commit style:** emoji + conventional type, e.g. `🧷 fix: ...`, `🧅 feat: ...`. No `(#NNNN)` PR-number trailer (this is a local branch, not a merged upstream PR). **Never commit secrets.**
- **Commands:** Node per CLAUDE.md (v24.16.0); if `node_modules` is missing/stale run `npm run smart-reinstall` from the repo root. Both `bun.lock` and `package-lock.json` exist — use `npm` (the lockfile used by CI scripts).

---

## Workstream A — Persistence fix (commit 1)

Goal: make `store: true` actually persist the user input and the assistant response, exactly as `BaseClient` does for normal agents chat.

### A1. Verify the current code (do this first, ~5 min)

At base commit, confirm all of the following exist as described (Appendix A has exact snippets):

- `api/server/controllers/agents/responses.js:331-358` — `saveInputMessages(req, conversationId, inputMessages, agentId)` calling `db.saveMessage(req, {...}, {context: 'Responses API - save user input'})` at line 334.
- `api/server/controllers/agents/responses.js:362-406` — `saveResponseOutput(req, conversationId, responseId, response, agentId, visibleOutputTokens)` calling `db.saveMessage(req, {...}, {context: 'Responses API - save assistant response'})` at line 385.
- `api/server/controllers/agents/responses.js:412-430` — `saveConversation` building the explicit `{userId, isTemporary, interfaceConfig}` object (the pattern to copy).
- `packages/data-schemas/src/methods/message.ts:535-552` — `saveMessage` 3-arg signature and the `if (!userId) throw new Error('User not authenticated')` guard.

**Done when:** you can point at each of the four locations yourself. If any differs from this document, stop and reconcile (line drift or a newer upstream fix) before proceeding.

### A2. Add a shared save-context helper in the controller

In `api/server/controllers/agents/responses.js`, next to the other save helpers (near line 331), add:

```js
/**
 * Build the data-schemas save context from the Express request.
 * Mirrors the context shape consumed by data-schemas saveMessage/saveConvo
 * and the reqCtx built by BaseClient.saveMessageToDatabase.
 */
function buildSaveContext(req) {
  return {
    userId: req?.user?.id,
    isTemporary: req?.body?.isTemporary,
    interfaceConfig: req?.config?.interfaceConfig,
  };
}
```

Notes:
- Deliberately **no `expiredAt`**: the already-working `saveConversation` in this same file does not pass it, so mirror that (consistent behavior, no new expiry semantics for the agents endpoint).
- `req.user` is guaranteed set here: both auth paths for this route (OIDC `remoteAgentAuth` and the API-key fallback in `packages/api/src/apiKeys/middleware.ts:96`) set `req.user`, and `createAgentRunEnvelope` (`packages/api/src/agents/envelope.ts:95-106`) already asserts a non-empty `req.user.id` upstream (envelope `principal.userId`).

**Done when:** helper exists and ESLint is clean on the file.

### A3. Point both `db.saveMessage` call sites at the helper

- Line 334 (`saveInputMessages`): change the first argument `req` → `buildSaveContext(req)`.
- Line 385 (`saveResponseOutput`): same change.

Do **not** change any other argument, the params objects, or the metadata `{context: ...}` strings. Leave `saveConversation` (line 414) as-is — it already passes the right shape (optionally you may refactor it to reuse `buildSaveContext(req)` for DRY, but that is cosmetic and optional).

**Done when:** `grep -n "db.saveMessage(" api/server/controllers/agents/responses.js` shows both calls using `buildSaveContext(req)` as the first argument.

### A4. Improve error observability without leaking content

In both save blocks — streaming (catch at line 1200) and non-streaming (catch at line 1397):

- Keep the existing `logger.error('[Responses API] Error saving response:', getSafeErrorMetadata(saveError))` (the `getSafeErrorMetadata` content-echo policy must stay).
- Add the safe discriminator fields to the log so future failures are diagnosable:

  ```js
  logger.error(
    '[Responses API] Error saving response:',
    getSafeErrorMetadata(saveError),
    { name: saveError?.name, code: saveError?.code },
  );
  ```

- Add one `logger.debug` line at the top of each `if (request.store === true) {` block (lines 1177, 1378) logging the resolved user and conversation, e.g.:

  ```js
  logger.debug(
    `[Responses API] Storing response ${responseId} for user ${req.user?.id} in conversation ${conversationId}`,
  );
  ```

  (The logger already enriches lines with `userId`/`requestId` from AsyncLocalStorage; this makes the save block self-describing.)
- Do **not** log raw error messages, stacks, or message content (content-echo policy).

**Done when:** both catch sites and both block tops updated; lint clean.

### A5. Unit tests for the save context

Extend `api/server/controllers/agents/__tests__/responses.unit.spec.js` (follow its existing `~/models` / `db` mock patterns — read the top of the file first). Add tests that:

1. Non-streaming POST with `store: true` and a `req.user` set → `db.saveMessage` is called twice (user input, then assistant response) and **every call's first argument has `userId` equal to `req.user.id`** (assert on the mock call args, not just that it was called).
2. Same → `db.saveConvo`'s first argument `userId === req.user.id` (regression guard for the already-working path).
3. `store` absent/false → `db.saveConvo` and `db.saveMessage` are never called.
4. `store: true` with **no** `req.user` → `db.saveMessage` first-arg `userId` is `undefined` (documents the failure mode the guard guards against; the request itself still must not 500).

**Done when:** `cd api && npx jest server/controllers/agents/__tests__/responses.unit.spec.js` passes, including the pre-existing tests in the file.

### A6. Verify and commit (commit 1)

```
cd api && npx jest server/controllers/agents/__tests__/responses.unit.spec.js
npm run test:api            # from repo root; full api suite
npm run lint                # from repo root
```

Then commit workstream A alone (message style: `🧷 fix: Pass auth context to Responses API message saves` — adjust wording, keep it understandable without the diff). No PR-number trailer, no secrets.

**Workstream A done when:** all tests + lint pass, one commit exists on the branch.

---

## Workstream B — Resume fix (commit 2)

Goal: an API-only client can start a conversation, get back a usable handle, and resume it — via its own `resp_…` id, a conversation UUID, or the newly exposed `conversation_id`.

### B1. Resolve `resp_…` ids in the POST gate

In `api/server/controllers/agents/responses.js`, replace the gate at lines 587-627 (current shape in Appendix A.4) with this structure (keep the surrounding code — `mcpRequestBody`, `agentsEConfig`, tool loader, etc. — untouched):

```js
try {
  let conversationId;
  if (request.previous_response_id != null) {
    if (typeof request.previous_response_id !== 'string') {
      return sendResponsesErrorResponse(
        res,
        400,
        'previous_response_id must be a string',
        'invalid_request',
      );
    }
    let resolvedId = request.previous_response_id;
    if (request.previous_response_id.startsWith('resp_')) {
      const previousMessage = await db.getMessage({
        user: principal.userId,
        messageId: request.previous_response_id,
      });
      if (previousMessage == null) {
        return sendResponsesErrorResponse(res, 404, 'Conversation not found', 'not_found');
      }
      resolvedId = previousMessage.conversationId;
    }
    const previousConversation = await db.getConvo(principal.userId, resolvedId);
    if (!previousConversation) {
      return sendResponsesErrorResponse(res, 404, 'Conversation not found', 'not_found');
    }
    if (previousConversation.subagentThread != null) {
      return sendResponsesErrorResponse(
        res,
        409,
        CHILD_THREAD_READ_ONLY_ERROR,
        'invalid_request',
        'conversation_read_only',
      );
    }
    conversationId = resolvedId;
  } else {
    conversationId = uuidv4();
  }
  const parentMessageId = null;
  const mcpRequestBody = createMCPRuntimeRequestBody({ messageId: responseId, conversationId });
  const agentsEConfig = appConfig?.endpoints?.[EModelEndpoint.agents];
  const previousMessages = request.previous_response_id != null
    ? await loadPreviousMessages(conversationId, principal.userId)
    : [];
  if (request.previous_response_id != null) {
    assertModelBoundContent({
      filters: appConfig?.filters,
      legacyPii: appConfig?.messageFilter?.pii,
      storedMessages: previousMessages,
    });
  }
  // ... rest of the function unchanged
```

Semantics preserved/changed deliberately:
- Plain conversation-UUID input behaves exactly as today (the `startsWith('resp_')` branch is skipped; `getConvo` 404/409 behavior unchanged).
- `resp_…` input now resolves to the stored message's `conversationId` (`db.getMessage` at `packages/data-schemas/src/methods/message.ts:2309` runs `Message.findOne({ user, messageId })` — user-scoped, so no cross-user access; the stored `messageId` is the response id, set by `saveResponseOutput` at line 387). This is one extra indexed query only on the resume path.
- `loadPreviousMessages`/`assertModelBoundContent` now use the resolved `conversationId` instead of the raw `request.previous_response_id` (required: with a `resp_…` input, the raw value would load zero messages).
- The `context` object (created earlier at line 570) keeps `previousResponseId: request.previous_response_id` — the response echo still reflects what the client sent (spec-faithful).

**Done when:** `grep -n "uuidv4()" api/server/controllers/agents/responses.js` shows the new single `else` branch; lint clean.

### B2. Thread `conversationId` and the real `store` value into the response context

1. `packages/api/src/agents/responses/types.ts:771` — extend `ResponseContext`:

   ```ts
   export interface ResponseContext {
     /** Response ID */
     responseId: string;
     /** Model/agent ID */
     model: string;
     /** Creation timestamp */
     createdAt: number;
     /** Previous response ID */
     previousResponseId?: string;
     /** Instructions */
     instructions?: string;
     /** Conversation UUID backing this response (resolved or freshly generated) */
     conversationId?: string;
     /** Whether the response will be persisted, echoed from the request */
     store?: boolean;
   }
   ```

2. `packages/api/src/agents/responses/service.ts:317-329` — `createResponseContext`: add `store: request.store,` to the returned object (`ResponseRequest.store?: boolean` already exists in `types.ts`, around line 383).

3. In the controller, right after the gate above (where `conversationId` is now guaranteed non-null), add one line so the context carries the real UUID:

   ```js
   context.conversationId = conversationId;
   ```

   (`context` is a plain object created at line 570; a direct property assignment is fine in this JS file.)

**Done when:** `grep -n "conversationId?: string" packages/api/src/agents/responses/types.ts` matches; the assignment line exists in the controller; TS build/diagnostics clean.

### B3. Expose `conversation_id` and the real `store` in the response object

1. `packages/api/src/agents/responses/types.ts:451` — extend the `Response` interface. Add near `previous_response_id`:

   ```ts
   /**
    * LibreChat extension (not part of the Open Responses spec): the conversation UUID
    * backing this response. Additive; spec-conformant clients ignore unknown fields.
    */
   conversation_id: string | null;
   ```

2. `packages/api/src/agents/responses/handlers.ts` — `buildResponse` (line 124):
   - After `previous_response_id: context.previousResponseId ?? null,` add `conversation_id: context.conversationId ?? null,`.
   - Replace the hardcoded `store: false,` at line 168 with `store: context.store ?? false,`.

3. `packages/api/src/agents/responses/service.ts` — `buildAggregatedResponse` (line 664): apply the same two changes (its `store: false` is at line 752; add `conversation_id` next to its `previous_response_id`).
   - (Optional DRY note: this builder duplicates most of `buildResponse`; if you want, refactor it to delegate to `buildResponse` using the aggregator as the tracker — same shape for `usage`. Not required for this plan; keep it minimal if unsure.)

4. `api/server/controllers/agents/responses.js` — `getResponse`'s response literal (around line 1595): add `conversation_id: conversation.conversationId ?? null,` (the `Conversation` schema has a `conversationId` field; `getConvo` matches on it, see Appendix A.6). Keep its existing `store: true` (it serves stored responses) — but see B4.

**Done when:** every response the API can emit (streaming SSE `response.created`/`response.completed` events, non-streaming body, GET response) carries `conversation_id` and the honest `store` value; TS diagnostics clean (`npx tsc --noEmit` in `packages/api` if the workspace has a typecheck script, otherwise ESLint + jest are enough).

### B4. Make `GET /:id` accept response ids

In `getResponse` (`api/server/controllers/agents/responses.js:1557`), replace the lookup at the top of the try block (lines 1560-1572) with:

```js
const responseId = req.params.id;
const userId = req.user?.id;

if (!responseId) {
  return sendResponsesErrorResponse(res, 400, 'Response ID is required');
}

let conversationId = responseId;
let conversation = await db.getConvo(userId, responseId);
if (conversation == null) {
  const previousMessage = await db.getMessage({ user: userId, messageId: responseId });
  if (previousMessage == null) {
    return sendResponsesErrorResponse(
      res,
      404,
      `Response not found: ${responseId}`,
      'not_found',
      'response_not_found',
    );
  }
  conversationId = previousMessage.conversationId;
  conversation = await db.getConvo(userId, conversationId);
  if (conversation == null) {
    return sendResponsesErrorResponse(
      res,
      404,
      `Response not found: ${responseId}`,
      'not_found',
      'response_not_found',
    );
  }
}
```

Then in the rest of the function use `conversationId` (not `responseId`) for the `db.getMessages({ conversationId, user: userId })` call, keep `id: responseId` in the emitted object (it is the id the client asked for — for a message-resolved lookup that is the original `resp_…` id), and add `conversation_id: conversation.conversationId ?? null,` to the literal. Update the function's JSDoc (lines 1546-1555) to say the id may be a conversation UUID **or** a stored response id.

**Done when:** `GET /api/agents/responses/<resp_…>` for a stored response returns 200 (covered by tests in B5); existing conversation-UUID GET behavior unchanged.

### B5. Unit tests for resume

Extend both existing specs (read each file's mock setup first):

`packages/api/src/agents/responses/__tests__/service.test.ts`:
1. `buildResponse` echoes `store` from `context.store` (true stays true; undefined → `false`).
2. `buildResponse` includes `conversation_id: null` when the context has none, and the UUID when set.
3. `createResponseContext` sets `store` from `request.store` (and leaves `conversationId` undefined — the controller fills it later).

`api/server/controllers/agents/__tests__/responses.unit.spec.js`:
4. POST with `previous_response_id = 'resp_…'` and mocked `db.getMessage` returning `{conversationId: '<uuid>'}` → `db.getConvo` is called with the **uuid** (not the `resp_` id), the request proceeds, and `loadPreviousMessages`-equivalent (`db.getMessages`) uses the uuid.
5. POST with `previous_response_id = 'resp_…'` and `db.getMessage` returning `null` → 404 `not_found` (message `'Conversation not found'`).
6. POST with a plain conversation UUID that `db.getConvo` rejects → 404 (regression: unchanged behavior).
7. POST with a `resp_…` that resolves to a conversation with `subagentThread != null` → 409 read-only (the child-thread guard now also covers response-id chains).
8. Non-streaming POST response body (with mocked persistence from Workstream A) contains `conversation_id` equal to the conversation UUID and `store` echoing the request.
9. `getResponse` with a `resp_…` id that `getConvo` misses but `getMessage` resolves → 200 with messages from the resolved conversation; with both missing → 404 `response_not_found`.

**Done when:** `cd api && npx jest server/controllers/agents/__tests__/responses.unit.spec.js` and `cd packages/api && npx jest --coverage=false agents/responses` both pass (new + pre-existing tests).

### B6. Verify and commit (commit 2)

```
npm run test:packages:api   # from repo root
npm run test:api            # from repo root
npm run lint                # from repo root
```

Commit workstream B (message style: `🧅 feat: Resume Responses API chains via response ids and expose conversation_id` — adjust wording).

**Workstream B done when:** tests + lint pass, second commit on top of A's.

---

## Live verification checklist (after both commits, if a patched build is available)

The k8s access for this deployment is **view-only** (no `exec`/port-forward), so all checks go through the HTTP API. If the short-lived API key used previously has expired, ask the user for a fresh one before starting.

1. Deploy/point a patched build at a test agent (the previously used deployment runs an unpinned dev image; the fix will only be live in an image built from this branch).
2. `POST /api/agents/responses` with `"store": true` → expect in server logs: the debug `Storing response … for user … in conversation …` line, the `[saveConvo]` line, and **no** `Error saving response:` line.
3. JWT `GET /api/convos` → the new conversation is listed (title from the agent name), and opening it shows the user message and the agent response.
4. Capture `id` (`resp_…`) and `conversation_id` from the response body → both present, `store: true`.
5. `POST` again with `previous_response_id = <resp_…>` → 200, and the new answer demonstrably has the earlier context (ask a follow-up question only answerable from turn 1).
6. `POST` with `previous_response_id = <conversation_id>` → 200 (the pre-existing workaround path still works).
7. `GET /api/agents/responses/<resp_…>` → 200 with the stored output items.
8. Repeat step 2 for the non-streaming path (`"stream": false`) — the catch site there (line 1397) had the same bug.

---

## Open decisions (resolved with recommendations — deviate only with user approval)

1. **Extension field name:** `conversation_id` (snake_case, matching `previous_response_id`; additive, spec-compatible).
2. **404 wording for an unresolvable `resp_…`:** keep `'Conversation not found'` / `not_found` — same client-visible failure contract as today; no new error surface.
3. **Save context shape:** mirror `saveConversation`'s existing object exactly (no `expiredAt`), for consistency with the only working path in this controller.
4. **`previous_response_id` echo in responses:** unchanged (echo the client's value; spec-faithful).
5. **`buildAggregatedResponse` refactor (DRY):** optional; the minimal edit (add two field reads) is the default.

---

## Environment notes and gotchas

- **Line numbers are pinned to base commit `8ba76507a`.** If your checkout is elsewhere, re-derive with the grep list in Appendix C — do not trust stale numbers.
- The repo has **no `docs/` directory** at root; root-level markdown notes (`tool-intent-spec.md`, `CONTEXT.md`) are the existing convention — hence this plan's location.
- `packages/api` jest (`test:ci`) applies `--testPathIgnorePatterns` for integration/spec/manual files; a plain `npx jest <path> --coverage=false` for targeted runs is fine.
- The `api` jest config maps `~/` to the api root and mocks the logger (`api/test/jestSetup.js`) — reuse the file's existing mocks; do not add new global mocks casually.
- **Never commit secrets.** No API keys or tokens in code, tests, or this document.
- The auth user-document cache invalidation policy (AGENTS.md) applies only to user-document mutations — these changes do not do any, but double-check before committing.

---

## Appendix A — Exact current code at base commit (for diffing, do not edit the appendix)

### A.1 Broken call site — user input (`api/server/controllers/agents/responses.js:331-352`)

```js
async function saveInputMessages(req, conversationId, inputMessages, agentId) {
  for (const msg of inputMessages) {
    if (msg.role === 'user') {
      await db.saveMessage(
        req,
        {
          messageId: msg.messageId || nanoid(),
          conversationId,
          parentMessageId: null,
          isCreatedByUser: true,
          text: typeof msg.content === 'string' ? msg.content : JSON.stringify(msg.content),
          sender: 'User',
          endpoint: EModelEndpoint.agents,
          model: agentId,
        },
        { context: 'Responses API - save user input' },
      );
    }
  }
}
```

### A.2 Broken call site — assistant response (`api/server/controllers/agents/responses.js:385-404`)

```js
  await db.saveMessage(
    req,
    {
      messageId: responseId,
      conversationId,
      parentMessageId: null,
      isCreatedByUser: false,
      ...langfuseTraceFields,
      text: responseText,
      sender: 'Agent',
      endpoint: EModelEndpoint.agents,
      model: agentId,
      finish_reason: response.status === 'completed' ? 'stop' : response.status,
      tokenCount: visibleOutputTokens ?? response.usage?.output_tokens,
    },
    { context: 'Responses API - save assistant response' },
  );
```

### A.3 Correct pattern to copy — `saveConversation` (`api/server/controllers/agents/responses.js:412-430`)

```js
async function saveConversation(req, conversationId, agentId, agent) {
  const title = resolveConversationTitle(req, agent?.name || 'Open Responses Conversation');
  await db.saveConvo(
    {
      userId: req?.user?.id,
      isTemporary: req?.body?.isTemporary,
      interfaceConfig: req?.config?.interfaceConfig,
    },
    {
      conversationId,
      endpoint: EModelEndpoint.agents,
      agentId,
      ...(title != null && { title }),
      model: agent?.model,
    },
    { context: 'Responses API - save conversation' },
  );
}
```

### A.4 The resume gate to replace (`api/server/controllers/agents/responses.js:587-628`)

```js
  try {
    if (request.previous_response_id != null) {
      if (typeof request.previous_response_id !== 'string') {
        return sendResponsesErrorResponse(
          res,
          400,
          'previous_response_id must be a string',
          'invalid_request',
        );
      }
      const previousConversation = await db.getConvo(
        principal.userId,
        request.previous_response_id,
      );
      if (!previousConversation) {
        return sendResponsesErrorResponse(res, 404, 'Conversation not found', 'not_found');
      }
      if (previousConversation.subagentThread != null) {
        return sendResponsesErrorResponse(
          res,
          409,
          CHILD_THREAD_READ_ONLY_ERROR,
          'invalid_request',
          'conversation_read_only',
        );
      }
    }

    const conversationId = request.previous_response_id ?? uuidv4();
    const parentMessageId = null;
    const mcpRequestBody = createMCPRuntimeRequestBody({ messageId: responseId, conversationId });
    const agentsEConfig = appConfig?.endpoints?.[EModelEndpoint.agents];
    const previousMessages = request.previous_response_id
      ? await loadPreviousMessages(request.previous_response_id, principal.userId)
      : [];
    if (request.previous_response_id) {
      assertModelBoundContent({
        filters: appConfig?.filters,
        legacyPii: appConfig?.messageFilter?.pii,
        storedMessages: previousMessages,
      });
    }
```

### A.5 `buildResponse` template (`packages/api/src/agents/responses/handlers.ts:141-179`, abbreviated)

```ts
  return {
    id: context.responseId,
    object: 'response',
    created_at: context.createdAt,
    completed_at: isCompleted ? Math.floor(Date.now() / 1000) : null,
    status,
    ...
    previous_response_id: context.previousResponseId ?? null,
    instructions: context.instructions ?? null,
    ...
    store: false,          // line 168 — hardcoded, fix in B3
    background: false,
    ...
  };
```

`buildAggregatedResponse` (`service.ts:664-759`) has an equivalent object ending in `store: false` at line 752.

### A.6 Data-layer signatures

```ts
// packages/data-schemas/src/methods/message.ts:535 (guard at 550-552, BEFORE the try/catch)
async function saveMessage(
  { userId, isTemporary, expiredAt, interfaceConfig }: {...},
  params: {...},
  metadata: {...},
) {
  if (!userId) {
    throw new Error('User not authenticated');
  }
  ...
}

// packages/data-schemas/src/methods/message.ts:2309
async function getMessage({ user, messageId }: { user: string; messageId: string }) {
  return await Message.findOne({ user, messageId }).lean<IMessage>();  // IMessage.conversationId: string
}

// packages/data-schemas/src/methods/conversation.ts
async function getConvo(user: string, conversationId: string) {
  return await Conversation.findOne({ user, conversationId }).lean<IConversation>();
}
```

### A.7 `principal` origin (why `principal.userId` is trustworthy)

`api/server/controllers/agents/responses.js:1471` builds the envelope with `principal: req.user`; `createPrincipal` (`packages/api/src/agents/envelope.ts:95-106`) derives `principal.userId` from `req.user.id` and **asserts it is a non-empty string** (throws `AgentRunEnvelopeError` → 400 otherwise). `executeResponse` (line 471) destructures it: `const { principal } = envelope;`.

### A.8 Reference implementation — `BaseClient.saveMessageToDatabase` (`api/app/clients/BaseClient.js:1216-1309`, abbreviated)

```js
const reqCtx = {
  userId: options?.req?.user?.id,
  isTemporary: options?.req?._agentEventBindingRetention?.isTemporary ?? options?.req?.body?.isTemporary,
  expiredAt: /* retention-derived */,
  interfaceConfig: options?.req?.config?.interfaceConfig,
};
// ...
await db.saveMessage(reqCtx, { ...message fields... }, { context });
await db.saveConvo(reqCtx, fieldsToKeep, { context });
```

---

## Appendix B — Version archaeology (why "just bump the image" does not fix this)

| Change | PR / commit | Date | First release |
|---|---|---|---|
| `store` request param added (always honored; response echo hardcoded `store: false`) | #11503 (`6279ea8dd`) | 2026-01-26/28 | chart-1.9.8 |
| Data-model consolidation into `packages/data-schemas`; `saveMessage` gains `{userId,...}` first-arg contract + guard | #11830 (`8ba2bde5c`) | 2026-02-17 | **chart-2.0.3** ← Problem 1 starts here |
| Opaque `uuidv4()` conversation ids; `previous_response_id` treated as conversation id | #12263 (`381ed8539`) | 2026-03-16 | **chart-2.0.1** ← Problem 2 starts here |

The running deployment's image (`77cb72e50`, untagged, 2026-08-23) is byte-identical to base commit `8ba76507a` for `api/server/controllers/agents/responses.js`, so no upstream release between the two fixes anything.

## Appendix C — Re-deriving line numbers if the checkout differs

```
grep -n "db.saveMessage(" api/server/controllers/agents/responses.js
grep -n "db.saveConvo(" api/server/controllers/agents/responses.js
grep -n "previous_response_id" api/server/controllers/agents/responses.js
grep -n "request.store === true" api/server/controllers/agents/responses.js
grep -n "const getResponse = \|store: true" api/server/controllers/agents/responses.js
grep -n "store: false" packages/api/src/agents/responses/handlers.ts packages/api/src/agents/responses/service.ts
grep -n "async function getMessage" packages/data-schemas/src/methods/message.ts
grep -n "if (!userId)" packages/data-schemas/src/methods/message.ts
grep -n "export interface ResponseContext\|export interface Response " packages/api/src/agents/responses/types.ts
grep -n "export function createResponseContext\|export function buildAggregatedResponse" packages/api/src/agents/responses/service.ts
```
