# Taints, compliance capabilities, and what a full Umber Finch report looks like

Companion to `README.md` and `evidence/14-forced-capture/FINDINGS.md`.
All code references are from the installed `claude-desktop 19.39161.7`
`app.asar` (`53ed6f78…02ac`); raw search output is in
`evidence/15-taints-and-payload/taints-in-appasar.txt`.

---

## 1. What a “taint” is in Claude Desktop

A **taint** is an internal server-issued capability string beginning with
`taint:` on an organization object (returned by `GET
/api/organizations/{uuid}` and in `/api/account` memberships). They mark
compliance/retention/marketplace states that alter client behavior. They are
not editable in the client UI and are not sent by Umber Finch; they are read
from the org policy to decide **whether other features may run**.

Unique `taint:*` strings found in `.vite/build/*.js` of this build:

| Capability | Where it is used / what it marks |
| --- | --- |
| `taint:hipaa_regulated` | HIPAA-regulated org. Makes `kwn()` report `hipaa:"regulated"` (Umber Q fails). Also disables/marks many features (`[sessionTextPolicy]`, plugins, Cowork/VM, tool-switch saving, etc.) |
| `taint:cmek` | Customer-managed encryption key active. Forces `customerKey:true` in `kwn()` (Umber Q fails); blocks cloud move (`cloud_disabled`). |
| `taint:claude_code_zdr` | Claude Code zero-data-retention marker. In `oc` marked-retention list; blocks cloud move (`zero_retention`); used in plugin/tool restrictions. |
| `taint:internal_limited_retention` | Internal limited-retention marker; blocks cloud move (`cloud_disabled`). |
| `taint:legal_ops` | Legal-ops marker; part of the `oc` marked-retention list. |
| `taint:ferpa_regulated` | FERPA-regulated marker; in `jdn` exceptions for the consumer-org heuristic `Mdn()`. |
| `taint:disable_product_feedback` | Feedback-disable marker; also in `jdn` exceptions for `Mdn()`. |
| `taint:ant_hipi` | Internal/compliance marker; blocks cloud move (`cloud_disabled`). |
| `taint:aws_managed` | AWS-managed/marketplace org marker (`o_i` / hybrid membership logic). |
| `taint:gcp_managed` | GCP-managed/marketplace org marker (`s_i` / hybrid membership logic). |
| `taint:hybrid_3p` | Hybrid third-party marker used in hybrid-account/org logic. |
| `taint:limit-to-service-terms-…` (prefix) | Service-terms restriction category; deliberately **excluded** from the “other mark” / non-plain-org checks in `Adn`/`Mdn`/`Evn`/`kwn`. |

Closely related **non-`taint:` compliance capabilities** (also in
`capabilities` arrays):

- `zero_retention_lock`
- `retain_restricted_pii`
- `no_anthropic_human_review_enabled`

These three are included in `Adn()` → they count as “other marks” for Umber
Finch. `cmek_eligible` is a separate CMEK eligibility flag (see §2).

Helpful helper definitions found in `index.chunk-nruq3r8h.js`:

```js
Odn = ["zero_retention_lock","retain_restricted_pii","no_anthropic_human_review_enabled"]
kdn = "taint:limit-to-service-terms-"
Adn = e => e.startsWith("taint:") || Odn.includes(e)
Own = e => /hipaa|fedramp/i.test(e)
jdn = ["taint:ferpa_regulated","taint:disable_product_feedback"]
```

### Separate `compliance_taints` field (Claude Code policy limits)

`index.chunk-ovlgymb1.js` reads `/api/claude_code/policy_limits` and validates
a JSON object with `compliance_taints` (array, sliced to 16) and
`restrictions`. Values observed in code:

- `"hipaa"` (`compliance_taints.includes("hipaa")` arms retention/cowork HIPAA restrictions)
- `"zdr"` (`compliance_taints.includes("zdr")` drives session-text zero-retention policy)

This is a different API/field from the org `capabilities` taints; both carry
compliance flags. (Public research also lists “compliance taints (HIPAA, ZDR,
customerKey)” as server-side context.)

---

## 2. How taints affect Umber Finch eligibility (`Q()` / `kwn()`)

`Q()` requires every membership org to satisfy:

```js
p.hipaa === "not_regulated" && !p.customerKey
```

`kwn()` calculates `hipaa` as:

```js
a = "taint:hipaa_regulated";
o = "taint:cmek";
s = policy.data_retention;
otherMark = (s != null && s !== "default") ||
  policy.capabilities.some(e =>
    e !== a && e !== o &&
    (Own(e) || (Adn(e) && !e.startsWith("taint:limit-to-service-terms-"))));
hipaa = policy.capabilities.includes(a) ? "regulated"
      : policy.capabilities.length > 0 && !otherMark && s === "default"
        ? "not_regulated"
        : "not_known";
```

So, for Umber Finch:

- `taint:hipaa_regulated` → `hipaa:"regulated"` → **Q fails**.
- `taint:cmek` or any `zero_retention_lock` / `retain_restricted_pii` /
  `no_anthropic_human_review_enabled` / any other `taint:*` (except the
  `taint:limit-to-service-terms-` prefix) → `otherMark:true` →
  `hipaa:"not_known"` → **Q fails**.
- `taint:limit-to-service-terms-*` is ignored for `otherMark` (does not fail
  Q by itself).
- `data_retention` other than `"default"` → `otherMark:true` → **Q fails**.

`customerKey` is derived by `Dyn()`/`Dwn()`:

- `taint:cmek` → `true` → **Q fails**.
- No `taint:cmek`, no `cmek_eligible`, non-empty capabilities →
  `Dyn = false`, `customerKey` omitted → `!customerKey` passes.
- `cmek_eligible` + `is_workbench_cmek_blocked:false` → `false` (passes).
- `cmek_eligible` + `is_workbench_cmek_blocked:true` → `true` (fails).
- Indeterminate (`null` / unknown blocked state) → `customerKey:"not_known"`
  (truthy → fails).

**For this account** neither membership org returned any `taint:*` capability:
`ca4b4667…` has `["api","customer_terms:standard"]` (GET returns 403) and
`469752d5…` has `["chat","claude_max"]`, retention `"default"` (GET 200,
`is_workbench_cmek_blocked:false`, `is_internal_org:false`). Both are plain
non-tainted orgs; Q fails only because the 403 makes `ca4b…` `"not_known"`.

---

## 3. What a full, successful Umber Finch exchange would look like

### 3.1 Step 1 — first POST (`sync.a = 1`)

Observed on the real endpoint with gate + Q forced (phase 2/3):

```http
POST /api/organizations/{...}/device_check_token
content-type: application/json
anthropic-device-id: {...}
x-expected-account: {...}
cookie: <session cookies; full values in raw NetLogs>

{"sync":{"p":5,"f":3009,"a":1}}
```

Real server response in our runs was **HTTP 204 No Content**. The stock client
only continues on **HTTP 200** with a JSON challenge body. Public teardown of a
working Windows capture (`19.39161.4`/`20.3155.1`, LiteLoaderCC) saw a 1,136-byte
JSON response shaped like:

```json
{
  "c": "<64-character challenge string>",
  "v": ["d1", "d3", "d5", "…exactly the fact ids the server wants this round…"],
  "u": [1],
  "g": "<~894 base64url chars = 670 bytes of grant>",
  "m": 4,
  "k": "<optional next token>"
}
```

The client schema (`G` in `index.chunk-khejx8no.js`) is:

- `c`: challenge, `^[\w-]{1,128}$`
- `v`: array of strings, up to 512 fact ids (whitelist; facts not named are not collected)
- `u`: array of numbers (default `[]`); `u` containing `1` **plus** `v` containing `"d39"` requests the hardware-key proof `k`
- `m`: optional number (in this build compared with `L[launch/sign_in/grant]` = 4/2/5 on the grant path)
- `g`: string 131–4096 chars (grant; after transform `g` is kept only if the grant check passes; if `k` is absent it checks decoded byte 33 === 4)
- `k`: optional next token

Public teardown decoded `g` (670 bytes): first 32 bytes are an AES-256-GCM key;
the encrypted `umber-finch.bin` container holds mutually exclusive blocks
`u32_be(L) | nonce[12] | ciphertext[L-28] | tag[16]`; block index 1 decrypts
with that key. On our Linux build, `03-umber-finch.bin` is byte-identical to
the public `19.39161.4` payload (SHA-256 `141b6234…18429`), and the published
grant key decrypts block 1 into an 814-byte descriptor (`382ddf09…`) and a
61,447-byte wasm (`d74a24a0…`). See
`evidence/15-taints-and-payload/payload-decryption-check.txt`.

### 3.2 Step 2 — worker executes the decrypted wasm

The main process sends to the `heavy-work-worker`:

```js
{
  file: <191,337 bytes of umber-finch.bin>,
  grant: <response.g>,
  next: <response.k or undefined>,
  challenge: <response.c>,
  app: {
    system: 5,
    pid: process.pid,
    given: {
      ...b-class facts (d10,d25,d28,d31,d130,d222,d223,d224,d225,d226),
      ...d176/d177 key/mouse 5-second counters (if requested),
      d129: <safeStorage value 1/2/3>, k: <random token, if any>,
      a: <userData path>, b: <proxy resolution for claude.ai>, c: <bool>, g: <bool>,
      notice: "Anti-fraud code that belongs to Anthropic…",
      versions: process.versions
    }
  }
}
```

The worker (`heavyWorkWorker.js`, `Lde`) runs the embedded wasm with the host
bridge (`umberFinchAsk` native ask, P-256 ECDH, AES-256-CTR, random bytes),
and returns a **base64url string** (`F.n`) built as
`c.subarray(0,2) + wrapParts + c.subarray(2)` from the wasm output `c`.
Public teardown of the same wasm generation (`19.39161.4`/`20.3155.1`) saw
**153 native `ask` queries and a 136-field inner report in wasm memory**, with
a fixed **8,291-byte output** in their offline Windows harness. That inner
report is folded into the opaque `F.n` blob; it is not separate JSON fields in
the HTTP body. (Linux native `claude-native-binding.node` implements its own
`umber_finch` Rust module for `umberFinchAsk`; we could not run it to success
on this machine because the real server's first response is 204 and no real
`grant` is issued.)

### 3.3 Step 3 — second POST (`sync.a = 2`) = the full report request

The client builds:

```js
V = JSON.stringify({
  ...factsC,                  // outer facts collected from response.v (minus the "given" b-class)
  h: sha256(F.n),             // hex hash of worker output, only if worker succeeded
  b: undefined                // omitted by JSON.stringify
});
```

and sends:

```http
POST /api/organizations/<org>/device_check_token
content-type: application/json
anthropic-device-id: <uuid>
x-expected-account: <account uuid>
cookie: <session cookies>
```

```json
{"sync":{
  "p": 5,
  "f": 3009,
  "a": 2,
  "m": 4,
  "c": "<server challenge>",
  "r": "{\"d1\":\"6.12.118\",\"d3\":\"x64\",\"d4\":false,\"d5\":\"Intel(R) Core(TM) i5-7300U CPU\",\"d6\":4,\"d7\":7828,\"d8\":[\"8086:5916\"],\"d11\":[\"1280x720:0:100:e\",\"2752x1152:0:125:e\"],\"d12\":24,\"d13\":22635,\"d18\":\"en-US\",\"d19\":\"US\",\"d20\":[\"en-US\",\"en\",\"en\"],\"d21\":\"Europe/Amsterdam\",\"d22\":false,\"d23\":60,\"d24\":false,\"d29\":\"deb\",\"d40\":false,\"d59\":242,\"h\":\"<sha256 hex of n>\"}",
  "n": "<base64url worker output blob from the encrypted wasm>",
  "e": [],
  "k": [{"n":"d39","s":2,"p":"<publicKeySpki base64>","g":"<signature base64>"}],
  "t": [480, 300]
}}
```

Field-by-field:

- `p:5`, `f:3009`: protocol constants (`I=5`, `S=3009` in this 19.39161.7 build).
- `a:2`: stage 2 (full report). `a:1` is the sync/challenge request.
- `m`: mode number from `L[n]` (`sign_in:2`, `launch:4`, `grant:5`). Our forced
  launch path sent `m:4`.
- `c`: exact server challenge from response `c`.
- `r`: **JSON-encoded string** (not an object) of outer facts + `h` (hash of
  worker output). Fact getters in this build (`v` map in `index.chunk-khejx8no.js`):

  | fact | meaning (outer wrapper) |
  | --- | --- |
  | d1 | OS system version (first numeric component) |
  | d2 | undefined (present in map, no value) |
  | d3 | process.arch |
  | d4 | running under ARM64 translation |
  | d5 | CPU model (truncated to 64 chars) |
  | d6 | CPU count |
  | d7 | total RAM MiB |
  | d8 | first ≤4 GPUs `vendorId:deviceId` (hex) |
  | d9 | active GPU driver version |
  | d10 | `t.xSt` (b-class, passed as given, not in r) |
  | d11 | up to 8 displays `WxH:refresh:scale:i/e` sorted |
  | d12 | primary display color depth |
  | d13 | system uptime minutes |
  | d18 | system locale |
  | d19 | locale country code |
  | d20 | preferred system languages (≤4) |
  | d21 | timezone |
  | d22 | on battery |
  | d23 | next `g` threshold: found threshold or 86400 |
  | d24 | `t.Qin()` (boolean) |
  | d25 | DevTools tri-state string `[allow, opened, inspectorURL]` mapped to 0/1 (b-class given) |
  | d28 | non-standard lowercased userData/appData path check (b-class given) |
  | d29 | `t.sDn()` (observed value `"deb"`; package/install channel) |
  | d31 | `p()` safeStorage backend string (b-class given) |
  | d40 | process uid === 0 (boolean) |
  | d59 | home filesystem total GB |
  | d130 | `t.Brn` (b-class given) |
  | d222 | process.argv includes `--startup` (b-class given) |
  | d224 | app.getVersion() (b-class given) |
  | d225 | hours since commit timestamp (b-class given) |
  | d226 | `__claudeMainBundleStartMs` (b-class given) |
  | d39 | hardware-key proof, sent separately in `k`, not in `r` |
  | d129 | safeStorage-derived value, sent in `app.given` to worker, not in `r` |
  | d176/d177 | 5-second keydown/mousedown/move/wheel counters if requested; sent as given to worker, not in r |

  In our captured report `r` had d1,d3,d4,d5,d6,d7,d8,d11,d12,d13,d18,d19,d20,d21,d22,d23,d24,d29,d40,d59. d2/d9 were undefined here; b-class values and d129/d39 are intentionally given/hardware stages.

- `n`: only present when worker returns `n`; on success it is the worker
  output blob. In our forced run the synthetic grant did not decrypt/run
  successfully, so worker returned `q:1` instead of `n` and `r` had no `h`.
- `e`: per-fact errors array from collection (empty in our run).
- `k`: hardware-key proof when requested (`u` includes 1 and `v` includes
  `"d39"`): success `{n:"d39",s:2,p:<SPKI base64>,g:<signature base64>}`; error
  `{n:"d39",s:2,e:<code>}`. Our Linux run produced `e:3`
  (`hardwareKeyUnavailable`-class failure; no usable key/native signer).
- `t`: `[factCollectionMs, workerMs]` timing values. Our forced run: `[480,3]`.
- `w`: declared but never assigned in this build; omitted by JSON.stringify.
- On success (`(await f(...)).ok && F.n && N?.()`), and if the challenge
  requested `d129` with a truthy grant, the client calls `N()` which writes
  **`umber-finch-3.json`** (safeStorage-encrypted random hex state). This is
  why a genuinely successful second POST would leave both `umber-finch.json`
  (dedupe marker) and `umber-finch-3.json`; our forced run only got the first
  because `F.n` was absent (`q:1`).

### 3.4 Captured real request (phase 3, forced synthetic challenge)

The complete request we actually captured (with synthetic
`c:"force-challenge-01"` and synthetic grant) is in
`evidence/14-forced-capture/forced-device-check-token-exchange.json` and
`proxy-log.jsonl`. It differs from the success template above only in:

- no `"n"` and no `"h"` in `r` (worker failed `q:1`);
- `k` is the error object `{"n":"d39","s":2,"e":3}` instead of `p`/`g`;
- `c` and whitelist `v`/grant were synthetic (our proxy substituted a 200
  challenge for the real 204; `v` had 33 IDs vs public real capture's 26);
- real server responded **HTTP 204** to the second POST as well
  (`req_011CiUrkSG{...}`).

### 3.5 Caveats

- No successful, unforced real-server exchange has been observed on this
  machine: gate is currently false, the 403 org fails Q, and the endpoint
  currently returns 204 on the first POST. The above “full report” shape is
  derived from the installed 19.39161.7 code, our captured 514-byte report
  request, and the public Windows teardown of the identical 19.39161.4
  payload.
- The inner wasm report (136 fields / 153 Windows native queries in public
  teardown) is carried as the opaque worker blob `n`; its fields are not
  individually visible in the HTTP POST body, only its SHA-256 is in `r.h`.
- Public sources: [LiteLoaderCC claude-risk-control-report README](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md),
  [umber-finch evidence/README](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/evidence/umber-finch/README.md),
  [umber-finch conclusions (Chinese)](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md).
