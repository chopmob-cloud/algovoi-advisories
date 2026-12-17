# 2026-12-16: period cap bucket taken from the caller supplied intent timestamp

Status: fixed on the default branches of both repositories; PyPI 0.1.1 published; npm 0.1.2 not yet published.
Affected: algovoi-agent-guard 0.1.0 on PyPI; algovoi-agent-guard 0.1.0 and 0.1.1 on npm.
Found by: alice, https://github.com/seois011011-hue
Reported: 2026-12-16, 15:17 UTC

## Summary

`Guard.decide()` in both AlgoVoi Agent Guard implementations derived the period cap ledger bucket from the timestamp carried in the caller supplied intent (`at`) instead of from the guard's own clock, and appended the ledger entry with the same caller timestamp. An agent that shifted `at` into a later month therefore started a fresh budget bucket.

With a monthly cap of 1000 and a max per charge of 600, the proof of concept sent charges of 600 and 400 at the guard clock followed by charges of 600 at 2026-12-01, 2027-01-01, 2027-02-01 and 2027-03-01. Before the fix both implementations returned `ALLOW` for all six and committed 3400 in total:

```
SHIFTED s3 amount=600 at=2026-12-01T00:00:01Z -> ALLOW
SHIFTED SUMMARY allows=6 total=3400 entries=6 cap=1000
```

With the timestamps kept at the guard clock the same sequence returned two `ALLOW` and then `DENY` with `policy: period_cap` at 1000. The TypeScript approval text shown to the human for the first charge did not include the timestamp:

```
Approve #sha256:841e257f9f93adba55f8c584f1202ff3a3edf585e59e508437e991ba2e358427: pay 600 USDC to merchant-a (expires 2026-11-24 04:00 UTC)
```

The countersign bound the whole intent, including `at`, through `intent_ref`, and receipts from the probe verified offline. The guard was therefore bound to the shifted intent and still reported a spend inside the cap that the READMEs described with the sentence "every charge still counts against the period cap, so total spend stays bounded".

## How it was found

Spotted while reading the TypeScript port at revision 85dc80d: the period cap in `evaluate()` bucketed the ledger with `periodKey(envelope.period, intent.at)`, where `at` comes from the caller, and `approvalText()` does not include `at`, so the human countersign does not show it either. A local `node --test` proof of concept passed on 85dc80d with 6 ALLOW and 3400 against a monthly cap of 1000 and a max per charge of 600.

The same defect had already been measured in the Python reference on 2026-11-29 and recorded on 2026-11-30; the TypeScript port carried the same logic. This report was an independent confirmation on the TypeScript side.

## Cause

`evaluate()` in `src/guard.ts` and `src/algovoi_agent_guard/guard.py` computed the period bucket from the intent timestamp: `periodKey(envelope.period, intent.at)` and `period_key(envelope["period"], i["at"])`. `Guard.decide()` appended the ledger entry with the same value, `ts: intent.at` and `ts=i["at"]`. The guard clock `now` was used only for mandate validity and countersign expiry. The displayed approval text listed amount, asset, payee and expiry, while the signature covered the full intent through `intent_ref`.

## Impact

An agent in control of `at` could choose which period bucket a charge counted against, so the daily, weekly, monthly or yearly cap enforced by the guard did not bound spend across periods. Measured: 6 ALLOW and 3400 committed against a monthly cap of 1000 with a max per charge of 600, with every receipt still valid offline. The human approving each charge saw the amount, asset, payee and expiry, not the shifted timestamp.

Periods outside daily, weekly, monthly and yearly (`once` and unknown values) used the fixed bucket `all` and were not affected by the timestamp. Both packages are reference implementations with no production adoption claimed, and no funds moved in the report; we are not claiming any payment was made on the strength of this defect.

## Fix

1. Both implementations now derive the period bucket from the guard clock: `periodKey(envelope.period, iso(now))` in TypeScript and `period_key(envelope["period"], _iso(now))` in Python.
2. Both append the ledger entry with the guard clock, `ts: iso(now)` and `ts=_iso(now)`, so the stored bucket matches the evaluated bucket and offline recomputation uses the receipt `issued_at`.
3. Regression tests cover the shifted timestamp and the ledger bucket: two in `test/guard.test.mjs` and two in `tests/test_guard.py`.
4. Mutation checks: reverting the bucket derivation to the intent timestamp fails 2 TypeScript and 2 Python tests; reverting the ledger timestamp fails 1 TypeScript and 1 Python test.
5. The library READMEs now state that the budget period bucket comes from the guard's decision clock, and record 41 TypeScript tests and 262 Python tests.
6. PyPI 0.1.1 was published on 2026-12-17 with the fix. npm 0.1.2 is tagged but not yet published; npm 0.1.0 and 0.1.1 and PyPI 0.1.0 remain affected until it is published.
7. Not changed in this fix: the approval text format. The countersign already binds the full intent including `at` through `intent_ref`; displaying the timestamp in the approval text is noted for a separate change.

## Timeline (UTC)

| Time | Event |
|---|---|
| 2026-11-29 | Defect measured in the Python reference |
| 2026-11-30 19:11 | Defect recorded against the Python reference |
| 2026-12-16 15:17 | Report received for the TypeScript port |
| 2026-12-16 15:56 | Fix committed to the TypeScript default branch (`ebe9186d`) |
| 2026-12-16 15:56 | Fix committed to the Python default branch (`c4ccb353`) |
| 2026-12-17 10:20 | PyPI 0.1.1 published with the fix |

## Verification

TypeScript, fixed commit. Clone, build and run the tests:

```bash
git clone https://github.com/chopmob-cloud/algovoi-agent-guard-ts
cd algovoi-agent-guard-ts
git checkout ebe9186dac534016eddbac1027dc6259e265ee24
npm ci --ignore-scripts
npm test
```

Expect 41 tests, 41 pass, 0 fail, including `period cap: shifted intent.at cannot escape the guard-clock bucket` and `period cap: a future-stamped charge lands in the guard-clock bucket`.

Then run the three charge probe from the repository root:

```bash
node --input-type=module <<'JS'
import { mkdtempSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { ref } from "./dist/jcs.js";
import { guardrailRef } from "./dist/l1.js";
import { parse } from "./dist/time.js";
import { makeIntent, approve } from "./dist/intent.js";
import { issueMandate } from "./dist/mandate.js";
import { Ledger } from "./dist/ledger.js";
import { Guard, policyBoundRef } from "./dist/guard.js";
const priv = Buffer.from(Array.from({ length: 32 }, (_, n) => n)).toString("base64url");
const now = parse("2026-11-24T03:00:00Z");
const env = issueMandate({
  payer: "0x00000000000000000000000000000000DEADBEEF", cap: "1000",
  humanPriv: priv, period: "monthly", payee: "*", maxPerCharge: "600",
  scope: null, now, ttlSecs: 31536000,
});
const agent = ref({ type: "agent", id: "probe" });
const dir = mkdtempSync(join(tmpdir(), "probe-"));
const ledger = new Ledger(join(dir, "ledger.jsonl"));
const guard = new Guard(env, ledger, agent, () => now);
const allow = guardrailRef(agent, env.mandate_ref, policyBoundRef(env), "ALLOW");
for (const [id, amount, at] of [
  ["s1", 600, "2026-11-24T03:00:00Z"],
  ["s2", 400, "2026-11-24T03:00:00Z"],
  ["s3", 600, "2026-12-01T00:00:01Z"],
]) {
  const i = makeIntent({
    chargeId: id, mandateRef: env.mandate_ref, payee: "merchant-a",
    amount, asset: "USDC", at: parse(at), scope: null,
  });
  const r = guard.decide(i, approve(allow, i, priv, "2026-11-24T04:00:00Z"));
  console.log(id + " " + r.verdict + (r.reasons.length ? " " + r.reasons.join(",") : ""));
}
JS
```

Expect:

```
s1 ALLOW
s2 ALLOW
s3 DENY policy: period_cap
```

On the earlier commit 85dc80d the same probe prints `s3 ALLOW`.

Python, fixed commit:

```bash
git clone https://github.com/chopmob-cloud/algovoi-agent-guard
cd algovoi-agent-guard
git checkout c4ccb3539043822f68df1404a8d1c951b34ac0d7
python -m pip install "cryptography>=42" pytest
PYTHONPATH=src python -m pytest -q
```

Expect `262 passed`, including `test_shifted_intent_at_cannot_escape_period_cap` and `test_period_bucket_uses_guard_clock`.

Then run the same three charge probe:

```bash
PYTHONPATH=src python - <<'PY'
import tempfile
import pathlib
from datetime import datetime, timezone
from algovoi_agent_guard import intent, keys, mandate
from algovoi_agent_guard.guard import Guard
from algovoi_agent_guard.ledger import Ledger

now = datetime(2026, 11, 24, 3, 0, tzinfo=timezone.utc)
priv, _ = keys.generate_keypair()
env = mandate.issue_mandate(payer="payer-1", cap="1000", period="monthly", payee="*",
                            scope=None, max_per_charge="600", human_priv=priv, now=now)
with tempfile.TemporaryDirectory() as td:
    g = Guard(env, Ledger(pathlib.Path(td) / "ledger.jsonl"), "sha256:" + "b3" * 32, now_fn=lambda: now)
    gref = g._gref("ALLOW")
    for cid, amount, at in [
        ("s1", 600, "2026-11-24T03:00:00Z"),
        ("s2", 400, "2026-11-24T03:00:00Z"),
        ("s3", 600, "2026-12-01T00:00:01Z"),
    ]:
        i = intent.make_intent(
            charge_id=cid, mandate_ref=env["mandate_ref"], payee="merchant-a",
            amount=amount, asset="USDC",
            at=datetime.fromisoformat(at.replace("Z", "+00:00")), scope=None)
        r = g.decide(i, intent.approve(gref, i, priv, "2026-11-24T04:00:00Z"))
        print(cid, r["verdict"], *r["reasons"])
PY
```

Expect:

```
s1 ALLOW
s2 ALLOW
s3 DENY policy: period_cap
```

On the earlier commit 0b58de9 the same probe prints `s3 ALLOW`.

## Credit

Found and reported by alice, https://github.com/seois011011-hue, with a local `node --test` proof of concept on the TypeScript port. Lower case handle as requested.
