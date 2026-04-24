# Space Agent — Session Authentication Quality Engineering Report

**SWEBOK Quality Gate Assessment** | Generated: 2026-04-22

---

## Executive Summary

The browser frequently drops authenticated sessions back to the admin login screen during heavy agent interactions. Root cause analysis identifies **a non-atomic user index rebuild in the watchdog system** that creates a race condition window where concurrent requests see missing sessions, combined with **aggressive cookie clearing** that permanently destroys the session on transient failures.

**WASM is NOT a viable fix.** The bug is a server-side race condition, not a client-side performance problem. WASM excels at CPU-bound browser tasks but cannot address server-side session lifecycle management.

---

## SWEBOK Phase 1: Requirements Analysis — Quality Gate ✅

### Stakeholder Requirements

| ID | Requirement | Type | Priority | Source |
|---|---|---|---|---|
| REQ-001 | Sessions remain stable during heavy agent interactions | Reliability | Must | User report |
| REQ-002 | No forced re-login during watchdog file rescans | Reliability | Must | User report |
| REQ-003 | Auth system handles concurrent requests safely | Performance | Must | Derived |
| REQ-004 | Session recovery without data loss | Reliability | Should | Best practice |
| REQ-005 | Server restarts do not invalidate active sessions | Reliability | Should | Best practice |

### Root Cause Chain — 6 Identified Defects

#### DEFECT-001: Non-Atomic User Index Rebuild (CRITICAL)

| Attribute | Value |
|---|---|
| **File** | `server/lib/file_watch/watchdog.js` |
| **Lines** | 1132-1143 |
| **ODC Class** | Timing (race condition) |
| **Severity** | Critical |

```javascript
// Line 1132-1143: The vulnerability
async function initializeHandlers() {
  handlerStates.clear();  // ← ALL SESSION DATA VANISHES HERE

  for (const configuredHandler of configuredHandlers) {
    await configuredHandler.instance.onStart(
      createHandlerContext(configuredHandler, ...)
    );
    syncHandlerState(configuredHandler);  // ← Sessions restored one handler at a time
  }
}
```

**Impact**: Between `handlerStates.clear()` and completion of the `user_index` handler's `onStart()`, the handler state map has **no user_index entry**. Any concurrent request calling `watchdog.getIndex('user_index')` receives `null` → empty user index → session not found.

---

#### DEFECT-002: Aggressive Cookie Clearing on Transient Failures (CRITICAL)

| Attribute | Value |
|---|---|
| **File** | `server/lib/auth/service.js` |
| **Lines** | 543-548 |
| **ODC Class** | Function (incorrect logic) |
| **Severity** | Critical |

```javascript
// Line 543-548: Session not found in index → DESTROY the cookie
if (!session) {
  return createAnonymousUser({
    sessionToken,
    shouldClearSessionCookie: true,  // ← Permanently deletes session cookie!
    source: "invalid-session-cookie"
  });
}
```

**Impact**: When `getUserIndex()` returns an empty index (due to DEFECT-001), the session lookup fails and `shouldClearSessionCookie` is set to `true`. The router then actively deletes the cookie via `Set-Cookie` header:

```javascript
// router.js line 125-139
function sendUnauthorized(res, requestContext, auth) {
  sendJson(res, 401, { error: "Authentication required" },
    requestContext?.user?.shouldClearSessionCookie && auth
      ? { "Set-Cookie": auth.createClearedSessionCookieHeader() }  // ← DELETES COOKIE
      : {}
  );
}
```

This transforms a **transient** index gap into a **permanent** session destruction.

---

#### DEFECT-003: 5-Minute Periodic Full Reconcile (HIGH)

| Attribute | Value |
|---|---|
| **File** | `server/lib/file_watch/watchdog.js` |
| **Lines** | 1661-1674 |
| **ODC Class** | Timing (periodic vulnerability window) |
| **Severity** | Major |

```javascript
const RECONCILE_INTERVAL_MS = 5 * 60_000;  // Every 5 minutes

function scheduleNextReconcile() {
  reconcileTimer = setTimeout(() => {
    void refreshSafely();  // ← Triggers full rebuild via refreshInternal()
  }, reconcileIntervalMs);
}
```

**Impact**: Every 5 minutes, a full `refreshInternal()` runs, which calls `initializeHandlers()` (clearing state). Under heavy concurrent load, this creates recurring windows where sessions temporarily vanish. More API requests in flight = higher probability of hitting the window.

---

#### DEFECT-004: SameSite=Strict Cookie Policy (MEDIUM)

| Attribute | Value |
|---|---|
| **File** | `server/lib/auth/service.js` |
| **Lines** | 98-104 |
| **ODC Class** | Interface (configuration) |
| **Severity** | Minor |

```javascript
function createSessionCookieHeader(sessionToken) {
  return serializeCookie(SESSION_COOKIE_NAME, sessionToken, {
    HttpOnly: true,
    "Max-Age": Math.floor(SESSION_TTL_MS / 1000),
    Path: "/",
    SameSite: "Strict"  // ← Drops session on cross-site navigation
  });
}
```

**Impact**: `SameSite=Strict` causes the browser to NOT send the session cookie on any cross-site navigation. This is an amplifier — if the user navigates away and back during an agent session, the cookie is withheld, triggering the same failure chain.

---

#### DEFECT-005: Empty User Index Fallback (MEDIUM)

| Attribute | Value |
|---|---|
| **File** | `server/lib/auth/service.js` |
| **Lines** | 442-448 |
| **ODC Class** | Function (missing graceful degradation) |
| **Severity** | Major |

```javascript
function getUserIndex() {
  if (!watchdog || typeof watchdog.getIndex !== "function") {
    return createEmptyUserIndex();  // ← Empty index if watchdog unavailable
  }
  return watchdog.getIndex("user_index") || createEmptyUserIndex();  // ← Empty if null
}
```

**Impact**: When `watchdog.getIndex()` returns `null` (during rebuild), the `|| createEmptyUserIndex()` fallback returns an index with zero sessions. There is no distinction between "index is genuinely empty" and "index is temporarily unavailable during rebuild."

---

#### DEFECT-006: In-Memory State System (LOW)

| Attribute | Value |
|---|---|
| **File** | `server/runtime/state_system.js` |
| **Lines** | 759 total |
| **ODC Class** | Data (volatile storage) |
| **Severity** | Minor |

Login challenges are stored in-memory with a 5-minute TTL (`CHALLENGE_TTL_MS = 5 * 60 * 1000`). The state system is not persisted to disk. Process restarts or memory pressure cause all active login challenges to be lost.

---

## Failure Scenario — Under Heavy Load

```
Time →
T0: User is authenticated, actively prompting agent (many concurrent HTTP requests)
T1: Watchdog 5-minute reconcile fires (or file change triggers refresh)
T2: refreshInternal() calls initializeHandlers()
T3: handlerStates.clear() — ALL handler state gone, including user_index
T4: Concurrent agent API requests arrive during rebuild window
T5: Each calls resolveUserFromCookies() → getUserIndex() → watchdog.getIndex('user_index')
T6: Returns null → empty user index via createEmptyUserIndex()
T7: Session NOT found in empty index → anonymous user + shouldClearSessionCookie=true
T8: Router sends 401 + Set-Cookie header to DELETE session cookie
T9: Browser processes Set-Cookie → session cookie gone
T10: Frontend detects auth loss → redirects to /enter → /login
T11: User forced to re-authenticate manually
```

**Probability increases with load**: More concurrent requests = higher chance of at least one hitting the rebuild window.

---

## SWEBOK Phase 2: Design Analysis — WASM Evaluation ❌

### What WASM Excels At

| Use Case | Why WASM Helps |
|---|---|
| CPU-bound browser computations | Near-native performance (crypto, image processing, parsing) |
| Porting native libraries to browser | Compile C/Rust/Go to run in browser |
| Heavy data transformation | SIMD, memory management control |
| Offline-capable computation | Runs without network |

### Why WASM Does NOT Fix This Bug

| Factor | Assessment |
|---|---|
| **Bug location** | Server-side (Node.js watchdog/auth system) |
| **Root cause** | Non-atomic state rebuild race condition |
| **WASM domain** | Client-side browser execution |
| **Can WASM fix server race conditions?** | No — runs in browser sandbox, cannot modify server session logic |
| **Can WASM prevent cookie clearing?** | No — Set-Cookie header processed by browser, not JS/WASM |
| **Can WASM fix index rebuilding?** | No — watchdog runs on server filesystem |

### Verdict

> **WASM is NOT a viable fix for this problem.** The session drops are caused by a server-side race condition in the watchdog's user index rebuild cycle. WASM operates in the browser sandbox and cannot modify server-side session lifecycle management, cookie handling, or file system watch operations.

### When WASM *Would* Be Relevant

WASM could benefit Space Agent in these areas (but NOT for this bug):
- **Client-side crypto acceleration**: Moving SRP password verification or HMAC operations to WASM
- **Offline document editing**: Running a WASM-based editor that syncs when online
- **Heavy data visualization**: Processing large datasets for chart rendering
- **File format parsing**: Parsing proprietary formats in the browser without server roundtrips

---

## SWEBOK Phase 3: Recommended Fixes — Quality Gate ✅

### FIX-001: Atomic Handler State Swap (CRITICAL — Addresses DEFECT-001)

**File**: `server/lib/file_watch/watchdog.js` lines 1132-1143

Build new handler states into a temporary map, then swap atomically:

```javascript
async function initializeHandlers() {
  // Build into a temporary map instead of clearing live state
  const nextHandlerStates = new Map();

  for (const configuredHandler of configuredHandlers) {
    await configuredHandler.instance.onStart(
      createHandlerContext(
        configuredHandler,
        getCurrentMatchingChanges(configuredHandler.compiledPatterns)
      )
    );
    nextHandlerStates.set(configuredHandler.name, configuredHandler.instance.getState());
  }

  // Single atomic assignment — no gap where state is empty
  handlerStates = nextHandlerStates;
}
```

**Note**: `handlerStates` must be changed from `const` to `let` to allow reassignment.

### FIX-002: Don't Clear Cookie on Transient Index Misses (CRITICAL — Addresses DEFECT-002)

**File**: `server/lib/auth/service.js` lines 543-548

Distinguish between "session definitively invalid" and "session not found in index":

```javascript
if (!session) {
  return createAnonymousUser({
    sessionToken,
    shouldClearSessionCookie: false,  // Don't kill the cookie on transient index misses
    source: "session-not-in-index"
  });
}
```

Only clear the cookie when the session is definitively invalid (bad signature, expired):

```javascript
// Keep shouldClearSessionCookie: true ONLY for:
// - "invalid-session-cookie-format" (line 535)
// - "stale-session-cookie" (line 558)
// - "rejected-session-cookie" (line 573) — when normalizeStoredSessionRecord fails due to bad HMAC
```

### FIX-003: Cache Grace Period During Rebuilds (HIGH — Addresses DEFECT-003, DEFECT-005)

In `getRuntimeUserIndex()`, keep the previous index available for a short grace period:

```javascript
let cachedUserIndex = null;
let cachedUserIndexTimestamp = 0;
const INDEX_CACHE_GRACE_MS = 2000;  // 2-second grace period

function getRuntimeUserIndex() {
  const freshIndex = /* current replicated state */;
  if (freshIndex && Object.keys(freshIndex.sessions || {}).length > 0) {
    cachedUserIndex = freshIndex;
    cachedUserIndexTimestamp = Date.now();
    return freshIndex;
  }

  // During rebuild, serve cached index for up to 2 seconds
  if (cachedUserIndex && Date.now() - cachedUserIndexTimestamp < INDEX_CACHE_GRACE_MS) {
    return cachedUserIndex;
  }

  return freshIndex;
}
```

### FIX-004: Relax SameSite to Lax (MEDIUM — Addresses DEFECT-004)

**File**: `server/lib/auth/service.js` lines 98-104 and 107-113

```javascript
function createSessionCookieHeader(sessionToken) {
  return serializeCookie(SESSION_COOKIE_NAME, sessionToken, {
    HttpOnly: true,
    "Max-Age": Math.floor(SESSION_TTL_MS / 1000),
    Path: "/",
    SameSite: "Lax"  // Changed from Strict — allows top-level navigations
  });
}
```

`SameSite=Lax` still prevents CSRF via cross-site POST requests but allows the cookie to be sent on top-level navigations (GET), preventing session drops when users navigate back to the app.

### FIX-005: Frontend 401 Retry Logic (MEDIUM — Defense in Depth)

Add transient 401 retry in the frontend fetch proxy (similar to existing 503 retry logic):

```javascript
// On 401 response, retry once after 500ms before redirecting to login
async function handleApiError(response) {
  if (response.status === 401 && !this.retriedAuth) {
    this.retriedAuth = true;
    await new Promise(r => setTimeout(r, 500));
    const retryResponse = await fetch(this.url, this.init);
    if (retryResponse.ok) return retryResponse;
  }
  // If retry also fails, redirect to login
  redirectToLogin();
}
```

---

## SWEBOK Phase 4: Test Strategy — Quality Gate ✅

### Test Levels

| Level | Scope | Technique | Entry Criteria | Exit Criteria |
|---|---|---|---|---|
| **Unit** | `initializeHandlers()`, `resolveUserFromCookies()` | Branch coverage, mutation testing | Code compiles | ≥90% branch coverage |
| **Integration** | Auth + watchdog + router chain | API contract testing, race condition injection | Unit tests pass | All interface contracts verified |
| **System** | Full request lifecycle under load | Concurrent request simulation | Integration tests pass | Zero session drops under 100 concurrent requests |
| **Performance** | 5-minute reconcile under load | Load testing with timing analysis | System tests pass | <1ms session lookup during rebuild |

### Critical Test Cases

| ID | Description | Type | Priority |
|---|---|---|---|
| TC-001 | Concurrent requests during `initializeHandlers()` should not lose sessions | Integration | Must |
| TC-002 | `handlerStates.clear()` should not affect in-flight requests | Integration | Must |
| TC-003 | Transient index miss should NOT clear session cookie | Unit | Must |
| TC-004 | Definitive HMAC failure SHOULD clear session cookie | Unit | Must |
| TC-005 | 5-minute reconcile with 50 concurrent requests → zero forced logins | System | Must |
| TC-006 | `SameSite=Lax` cookie survives cross-site top-level navigation | Integration | Should |
| TC-007 | Session survives server restart when persisted logins are valid | System | Should |

### Race Condition Test Harness

```javascript
// Simulate the exact failure scenario
async function testRebuildUnderLoad() {
  // 1. Authenticate user
  const session = await authenticate('admin', 'password');

  // 2. Fire 50 concurrent requests
  const requests = Array.from({ length: 50 }, () =>
    fetch('/api/login_check', { headers: { Cookie: `space_session=${session.token}` } })
  );

  // 3. Trigger rebuild simultaneously
  const rebuild = watchdog.refreshInternal();

  // 4. Race them
  const results = await Promise.all([...requests, rebuild]);

  // 5. Assert: no request received a 401 with cookie-clearing header
  const authFailures = results.filter(r =>
    r.status === 401 && r.headers.get('set-cookie')?.includes('Max-Age=0')
  );

  assert.equal(authFailures.length, 0, 'No sessions should be destroyed during rebuild');
}
```

### Coverage Targets

| Module | Current Coverage | Target Coverage | Rationale |
|---|---|---|---|
| `watchdog.js` | Unknown | ≥85% branch | Contains the critical race condition |
| `service.js` | Unknown | ≥90% branch | Per-request auth resolution, must be bulletproof |
| `user_index.js` | Unknown | ≥80% statement | Session map construction |
| `router.js` | Unknown | ≥75% branch | 401 handling and cookie clearing |

---

## SWEBOK Phase 5: Quality Metrics — Quality Gate ✅

### Defect Summary

| Severity | Count | ODC Categories |
|---|---|---|
| Critical | 2 | Timing (1), Function (1) |
| Major | 2 | Timing (1), Function (1) |
| Minor | 2 | Interface (1), Data (1) |

### Risk Assessment

| Fix | Effort | Impact | Risk if Unfixed |
|---|---|---|---|
| FIX-001 (Atomic swap) | Medium (refactor initializeHandlers) | Eliminates root cause | Session drops every 5 min under load |
| FIX-002 (Don't clear cookie) | Low (change 1 boolean) | Prevents permanent session loss | Every transient failure = forced re-login |
| FIX-003 (Grace period cache) | Medium (add caching layer) | Masks remaining edge cases | Rare race condition still possible |
| FIX-004 (SameSite Lax) | Low (change 1 word) | Prevents navigation-related drops | Cross-site navigation loses session |
| FIX-005 (Frontend retry) | Low (add retry logic) | Defense in depth | No second chance on transient 401 |

### Recommended Implementation Order

1. **FIX-002** first (1-line change, immediate impact, prevents permanent damage)
2. **FIX-001** second (eliminates root cause, requires careful testing)
3. **FIX-004** third (1-word change, prevents navigation drops)
4. **FIX-003** fourth (adds resilience layer)
5. **FIX-005** fifth (defense in depth)

---

## File Reference Table

| File | Lines | Key Functions | Risk Level |
|---|---|---|---|
| `server/lib/auth/service.js` | 915 | `resolveUserFromCookies()` (518), `getUserIndex()` (442) | **CRITICAL** |
| `server/lib/file_watch/watchdog.js` | 1833 | `initializeHandlers()` (1132), `refreshInternal()` (1557) | **CRITICAL** |
| `server/lib/file_watch/handlers/user_index.js` | 121 | `rebuild()` (69), `onChanges()` (83) | **HIGH** |
| `server/router/router.js` | 401 | `sendUnauthorized()` (125), `ensureAuthenticatedOrRespond()` (142) | **HIGH** |
| `server/router/request_context.js` | 121 | `resolveRequestUser()` (56), `ensureAuthenticatedRequestContext()` (102) | **HIGH** |
| `server/runtime/state_system.js` | 759 | `getEntry()` (142), `takeEntry()` (614) | **MEDIUM** |
| `server/lib/auth/user_index.js` | 231 | `hydrateUserIndexSnapshot()` (51), `buildUserIndexSnapshot()` (98) | **MEDIUM** |
| `server/api/login_check.js` | 24 | `get()` | **LOW** |
| `server/pages/res/enter-guard.js` | 20 | `redirectToEnter()` | **LOW** |

---

## Conclusion

The session drops are a **server-side race condition**, not a client-side problem. **WASM cannot fix this.** The root cause is `initializeHandlers()` clearing all handler state non-atomically, combined with `resolveUserFromCookies()` permanently destroying session cookies on transient lookup failures.

The fix requires:
1. Making the watchdog handler state swap atomic (server-side code change)
2. Not clearing session cookies on transient index misses (server-side code change)
3. Relaxing `SameSite=Strict` to `Lax` (server-side cookie config change)

These are all Node.js server modifications. No browser-side changes (including WASM) are applicable.
