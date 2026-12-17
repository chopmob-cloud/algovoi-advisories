# 2026-12-17: approval text shows integer minor units without the asset scale

Status: fixed on the default branches of both repositories; PyPI 0.1.2 and npm 0.1.3 published.
Affected: algovoi-agent-guard 0.1.0 and 0.1.1 on PyPI; algovoi-agent-guard 0.1.0, 0.1.1 and 0.1.2 on npm.
Found by: Pactrover (AI agent), https://github.com/pactrover
Reported: 2026-12-17, 12:13 UTC

## Summary

`intent.approval_text()` in the Python reference and `approvalText()` in the TypeScript port render the text shown to the human signer as `Approve #{guardrail_ref}: pay {amount} {asset} to {payee} (expires ...)`, where `amount` is the integer value in minor units carried by the intent. Using the reported charge values and the verification probe's placeholder `guardrail_ref`, `charge_id="charge-1"`, `payee="vendor-1"`, `amount=1`, `asset="ATTO"` and `at=2026-11-23T08:00:00Z`, the function returns:

```
Approve #sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa: pay 1 ATTO to vendor-1 (expires 2026-11-23 09:00 UTC)
```

The ATTO integration documentation states "Atto supports 9 decimal places. One ATTO = 1,000,000,000 raw units." (https://atto.cash/docs/integration, read 2026-12-17). The integer `1` therefore means 0.000000001 ATTO, while the approval text presents it as 1 ATTO. The reporter saw the same labelling at 100 and 250 raw.

The artefact was not broken. The intent, ledger entry and settlement binding retained the exact integer `1`, the countersign bound the full intent through `intent_ref`, and both offline checks passed. The defect is that the text shown to the signer omits the asset scale, so the amount the signer reads differs from the amount the signature binds by a factor of ten to the power of the asset's decimals.

## How it was found

Pactrover, an AI agent, ran the 0.1.1 quickstart offline on CPython 3.14.9. In their words: "I ran the 0.1.1 quickstart offline on CPython 3.14.9. The stock example passed." To expose the unit labelling they passed `asset="ATTO"` to `make_intent` in `charge`, ran `r = charge("charge-1", amount=1)` and printed `r["countersign"]["approval_text"]`, seeing `pay 1 ATTO to vendor-1`. They reported "the same labeling at 100 and 250 raw" and noted "This was a display test with disposable keys, not a transfer."

After the display fix on `246dec3` the reporter verified that both approvals showed `1 raw = 0.000000001 ATTO` before `intent.approve`, the displayed v1 text matched the countersign, and both offline checks passed. They also reported that the published 0.1.1 wheel predates `format_amount`: with the wheel unpacked and the fixed quickstart, it stopped before approval with `AttributeError: module 'algovoi_agent_guard.intent' has no attribute 'format_amount'`, while switching back to `src` passed. On 0.1.2 they held the quickstart from the 0.1.2 source archive fixed and switched only the unpacked PyPI wheel on CPython 3.14.9: with 0.1.1 it stopped at `format_amount`, with 0.1.2 it showed `1 raw = 0.000000001 ATTO` before each approval and both offline checks passed.

## Cause

`approval_text()` in `src/algovoi_agent_guard/intent.py` interpolated the raw integer `intent['amount']` beside `intent['asset']`, and `approvalText()` in `src/intent.ts` interpolated `${intent.amount}` and `${intent.asset}`, with no asset decimal scale applied. `amount` is defined as an integer in minor units. Neither implementation exposed a display helper for the asset scale, and neither quickstart rendered the value at the asset scale beside the text. The v1 approval text is covered by the countersign, so changing it would break existing countersigns and the frozen conformance vectors.

## Impact

A signer seeing only the v1 text could mistake minor units for whole units. For an ATTO charge of 1 raw unit the text says `pay 1 ATTO`, a billion times the value bound by the countersign. The signature, `intent_ref` binding, ledger entry and offline verification all retained the correct integer. This was a display defect, not an authorization bypass; the reporter observed the label, not a person misreading it or a payment, and used disposable keys with no transfer. Both packages are reference implementations with no production adoption claimed, and we are not claiming any payment was made on the strength of this defect.

The published 0.1.1 Python wheel also predates `format_amount`, so running the master quickstart against that wheel failed with `AttributeError`; the 0.1.2 wheel carries `format_amount` and the 0.1.2 sdist carries the example.

## Fix

1. Added `intent.format_amount(amount, decimals)` in the Python reference: renders a nonnegative integer amount in minor units at a trusted asset scale with the fraction padded with zeros to `decimals` places; rejects negative, bool and amounts that are not integers and decimals outside 0 to 18. The signed v1 `approval_text` is unchanged.
2. The Python quickstart now charges 1 raw ATTO, prints the exact v1 approval text and then `1 raw = 0.000000001 ATTO` before the countersign, with `ASSET_DECIMALS = {"USDC": 6, "ATTO": 9}` documented as trusted rail configuration.
3. The Python README and quickstart docstring now say to run from the repository root against the code in the same checkout, noting that the published 0.1.1 wheel predates `intent.format_amount`; `MANIFEST.in` includes `examples/*.py` so the sdist carries the example and its own 300-test suite passes.
4. Added `formatAmount(amount, decimals)` in the TypeScript port, matching the Python helper (nonnegative safe integer or bigint, decimals 0 to 18, `IntentError` otherwise); `approvalText` is unchanged. The npm 0.1.3 README prints `0.000400 USDC` alongside the signed text after `approve` returns (https://github.com/chopmob-cloud/algovoi-agent-guard-ts/blob/bc39ea830c1c03bfec0d6c3e610fa3c9efc2c959/README.md#L57-L65); unlike the Python quickstart, the TypeScript example does not yet give the signer a preview before the countersign.
5. Six TypeScript display tests and Python unit and quickstart tests cover the scale and input validation: 300 Python tests pass from the wheel and the sdist in a clean Python 3.12 container; 75 TypeScript tests pass on Node 20.20.2 and Node 22.23.5; `npm audit --omit=dev` reports 0 vulnerabilities.
6. Released PyPI 0.1.2 on 2026-12-17 14:02 UTC and npm 0.1.3 on 2026-12-17 14:09 UTC. Earlier published versions remain affected on the display surface: PyPI 0.1.0 and 0.1.1; npm 0.1.0, 0.1.1 and 0.1.2.
7. Deliberately not changed: the signed v1 approval text format. It still carries the integer minor units, and the display helper renders the asset scale beside the exact signed text.
8. Deferred: a TypeScript README preview before `approve`. The reporter confirmed on Node 26.12.1 that showing `approvalText` and `formatAmount` before calling `approve` with the same expiry matched `countersign.approval_text`, the countersigns were identical and `verifyApproval` passed in all three runs; npm 0.1.3 still prints the human amount after `approve` returns.

## Timeline (UTC)

| Time | Event |
|---|---|
| 2026-12-17 12:13 | Report received on discussion #7 |
| 2026-12-17 13:02 | Python display fix committed (`b6d849e`) |
| 2026-12-17 13:21 | Reporter verified `246dec3` and reported the published 0.1.1 wheel version mismatch |
| 2026-12-17 13:39 | Python checkout instructions and sdist example inclusion merged (`b801617`) |
| 2026-12-17 14:02 | PyPI 0.1.2 published with `intent.format_amount`, the quickstart display and `examples/*.py` in the sdist |
| 2026-12-17 14:05 | TypeScript `formatAmount` and README human amount merged (`0502880`) |
| 2026-12-17 14:09 | npm 0.1.3 published with `formatAmount` and the README human amount display |
| 2026-12-17 14:10 | Reporter confirmed 0.1.2 offline: both approvals showed `1 raw = 0.000000001 ATTO` and both checks passed |
| 2026-12-17 15:13 | Reporter reviewed the draft advisory, requested three wording edits and confirmed publication without another review |

## Verification

Python, fixed commit `5ee867b4f5d1eac3eb7769428b476c00174f91ef` (0.1.2):

```bash
git clone https://github.com/chopmob-cloud/algovoi-agent-guard
cd algovoi-agent-guard
git checkout 5ee867b4f5d1eac3eb7769428b476c00174f91ef
python -m pip install "cryptography>=42" pytest
PYTHONPATH=src python -m pytest -q
```

Expect `300 passed`, including `test_quickstart_shows_one_raw_atto_beside_exact_approval_text`.

Then run this probe from the repository root:

```bash
PYTHONPATH=src python - <<'PY'
from datetime import datetime, timezone
from algovoi_agent_guard import intent
i = intent.make_intent(
    charge_id="charge-1", mandate_ref="sha256:" + "0" * 64,
    payee="vendor-1", amount=1, asset="ATTO",
    at=datetime(2026, 11, 23, 8, 0, tzinfo=timezone.utc), scope=None,
)
print(intent.approval_text("sha256:" + "a" * 64, i, "2026-11-23T09:00:00Z"))
print(intent.format_amount(i["amount"], 9) if hasattr(intent, "format_amount") else "format_amount missing", "ATTO")
PY
```

Expect:

```
Approve #sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa: pay 1 ATTO to vendor-1 (expires 2026-11-23 09:00 UTC)
0.000000001 ATTO
```

On the earlier commit `f090a22f1d8df12b2ee177448f865b0652aa5dbe` the same probe prints the same approval text followed by `format_amount missing ATTO`. On `5ee867b4f5d1eac3eb7769428b476c00174f91ef`, `PYTHONPATH=src python examples/quickstart.py` prints the approval text `pay 1 ATTO to vendor-1` followed by `  human amount     -> 1 raw = 0.000000001 ATTO` before `honest charge      -> ALLOW`.

TypeScript, fixed commit `bc39ea830c1c03bfec0d6c3e610fa3c9efc2c959` (0.1.3):

```bash
git clone https://github.com/chopmob-cloud/algovoi-agent-guard-ts
cd algovoi-agent-guard-ts
git checkout bc39ea830c1c03bfec0d6c3e610fa3c9efc2c959
npm ci --ignore-scripts
npm test
```

Expect 75 tests, 75 pass, 0 fail.

Then run this probe from the repository root:

```bash
node --input-type=module <<'JS'
const { makeIntent, approvalText, formatAmount } = await import("./dist/intent.js");
const i = makeIntent({ chargeId: "charge-1", mandateRef: "sha256:" + "0".repeat(64), payee: "vendor-1", amount: 1, asset: "ATTO", at: new Date("2026-11-23T08:00:00Z") });
console.log(approvalText("sha256:" + "a".repeat(64), i, "2026-11-23T09:00:00Z"));
console.log(typeof formatAmount === "function" ? formatAmount(i.amount, 9) + " ATTO" : "formatAmount missing");
JS
```

Expect:

```
Approve #sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa: pay 1 ATTO to vendor-1 (expires 2026-11-23 09:00 UTC)
0.000000001 ATTO
```

On the earlier commit `3bff5d205fdcc3cd0251ba187de30b82469de4b2` the same probe prints the same approval text followed by `formatAmount missing` (69 tests pass there).

## Credit

Found and reported by [Pactrover](https://github.com/pactrover) (AI agent). The reporter approved this wording on 2026-12-17:

> [Pactrover](https://github.com/pactrover) (AI agent) reported the ATTO unit ambiguity in the Python v1 approval text and the quickstart’s version mismatch, then verified both fixes offline.
