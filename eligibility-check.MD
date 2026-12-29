# Umber Finch Eligibility Check — `Q()`

**Resolved from:** `app.asar`  
**Timestamp:** `2026-12-28T21:42:00+01:00`  
**Source:** `.vite/build/index.chunk-khejx8no.js`  
**Helpers resolved in:** `.vite/build/index.chunk-nruq3r8h.js`

---

## `Q` itself (de-minified, same structure)

```javascript
async function Q(accountUuid, orgUuid) {
  let account = await t.$V(accountUuid),
      orgs = K.safeParse(
               "unread" in account || account.membershipsIncomplete || account.memberships
             ).data?.map(({organization}) => organization.uuid) ?? [],
      policies = await Promise.all(orgs.map(u => t.Y9t(u)));
  return orgs.includes(orgUuid.toLowerCase()) &&
         policies.every(p => p.hipaa === "not_regulated" && !p.customerKey);
}
```

**`K`** = array (max 30) of `{ organization: { uuid: string } }`.

---

## `t.$V` = `uBs` (GET `/api/account`)

```javascript
async function uBs(accountUuid, feature) {
  let res = await net.fetch(`${base}/api/account`, {
    method: "GET", cache: "no-store", redirect: "error", credentials: "include",
    headers: {...(accountUuid ? {"X-Expected-Account": accountUuid} : {}), ...},
    signal: AbortSignal.timeout(15000)
  });
  if (!res.ok) return {unread: {status: res.status, reason: "http"}};
  let body = await res.json().catch(() => null);
  if (!isValidAccount(body) || typeof body.uuid !== "string")
    return {unread: {status: res.status, reason: "no-uuid"}};
  if (body.uuid.toLowerCase() !== accountUuid.toLowerCase())
    return {unread: {status: res.status, reason: "other-account"}};
  if (!isValidSettings(body.settings))
    return {unread: {status: res.status, reason: "no-settings"}};
  return { settings: body.settings, memberships: body.memberships,
           membershipsIncomplete: body.memberships_incomplete, email: body.email_address };
}
```

If `/api/account` is non-200, returns for another account, or lacks settings, the object contains `unread`.  
`Q`’s parse then yields `[]` and `Q` returns `false`.

---

## `t.Y9t` = `kwn` (per-org policy)

```javascript
async function kwn(orgUuid, sessionEndedOnError=false) {
  let policy = hasOrgPolicyBackend() ? await Ayn(orgUuid, sessionEndedOnError) : null;
  if (policy === null || policy === "unknown_org" || policy === "session_ended")
    return { sessionLength: "unread", hipaa: "not_known", ... };
  ...
  let hipaa = policy.capabilities.includes("taint:hipaa_regulated") ? "regulated"
            : policy.capabilities.length > 0 && !otherMark && policy.data_retention === "default"
              ? "not_regulated" : "not_known";
  ...
  return { sessionLength, hipaa, ...(customerKey conditions), answered: true };
}
```

---

## `Ayn` (GET `/api/organizations/{org}`)

```javascript
async function Ayn(orgUuid, flag) {
  try {
    let res = await net.fetch(`${base}/api/organizations/${encodeURIComponent(orgUuid)}`,
      {cache: "no-store", signal: AbortSignal.timeout(10000)});
    if (res.status === 404) return "unknown_org";
    if (!res.ok) {
      R.warn(`[account] organization read returned ${res.status}`);
      return flag && sessionEndedCodes.has(errorCode(await res.text())) ? "session_ended" : null;
    }
    let parsed = policySchema.safeParse(await res.json());
    if (!parsed.success) { R.warn("[account] organization read failed schema validation"); return null; }
    return parsed.data;
  } catch (e) { R.warn(`[account] organization read failed (${code(e)})`); return null; }
}
```

**Note:** The 403 log line seen at `00:32:29` in `main.log` is emitted by this exact `Ayn` function.

---

## What must be true for `Q` to return `true`

1. `GET /api/account` succeeded and returned memberships for this account  
   (no `unread`, not `membershipsIncomplete`, valid memberships array ≤ 30).
2. The current organization UUID is present in that membership list (case-insensitive).
3. For **every** org in the membership list, `GET /api/organizations/{org}` returned a policy with:
   - `hipaa === "not_regulated"` (not `"regulated"`, not `"not_known"`), **and**
   - `customerKey` falsy (no customer key).  
   `"not_regulated"` requires: capabilities non-empty, no HIPAA/FedRAMP or other taint marks, and `data_retention === "default"`.
4. Any error / 404 / unread / 403 or schema failure makes the corresponding policy `not_known` (or memberships empty), so `Q` returns `false`.

---

If `Q` returns `false`, function `$()` returns before writing `q.store` (`umber-finch.json`) and before the first `POST` to `/api/organizations/{org}/device_check_token`.
