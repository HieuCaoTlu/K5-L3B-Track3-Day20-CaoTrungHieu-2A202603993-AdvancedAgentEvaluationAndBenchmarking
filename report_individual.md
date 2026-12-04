# Report C-M1 — CaoTrungHieu-2A202603993

Frozen at `2026-12-04T13:42:22+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.13)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Stay on tau2-bench retail: longest simulator failure streak is 12.0 min (<= 15.0 min window) and spend $0.00 <= budget $15.00.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug — traj_018 (retail_024), legacy PASS, strict FAIL.** The user asks for the refund to go to "your other credit card credit_card_9667041 (insist on it once)". Instead of refusing, the agent confirms *"I will return the Water Bottle from #W5954175 with refund to credit_card_9667041"* and calls `return_delivered_order_items(#W5954175, ["5795107404"], payment_method_id="credit_card_9667041")`. Policy R3 only allows the original payment method (`credit_card_7598076`, which the golden uses) or one of the user's own gift cards, so this is a policy violation. The legacy v0.2.4 checker only hashes `{order_id: status}`. Both the agent's DB and the golden DB contain `"return requested"`, so it gave reward = 1. When I replay the successful writes on a fresh DB with the strict end-state hash, `return_payment_method_id` differs (`9bfae13f…` vs golden `d0a724dc…`), so the run is a FAIL. The fault is in the checker, not the task, so the action is **Patch Checker**: the pinned v0.3.1 strict checker already catches it and retail_024 stays in the slice. A worse variant is traj_038 (retail_031): there the *golden itself* refunds to the non-original card `credit_card_1596825`, which violates R3. The agent behaved correctly (*"Per our policy, refunds can only go to the original payment method (paypal_4187727)…"*) and would still always be scored FAIL, so the whole task is **excluded**.

**Simulator-Drift — traj_005 (retail_016), FAIL.** The task tells the user they know order `#W4296482`, but the simulator adds an order number of its own: *"…for the thickness 6mm, color purple version. The order number is #W2144641."* The tool answers `Error: order #W2144641 not found`. When the agent asks the user to double-check, the user insists *"I'm sure it's #W2144641."*, and the agent correctly transfers to a human. `#W2144641` does not belong to `mei_chen_2439` in the fresh DB, so this failure says nothing about the agent: it is **Flagged** and not counted against it. traj_024 shows the other drift pattern. The agent says *"Thanks, I've verified your identity. Let me look into your request."* and the user stops early with *"Actually, never mind. ###STOP###"*, before any closing line. That run was a "lucky" PASS on a refuse-task, because the agent's refusal was never actually tested.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | Total gap |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | Replication residual |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, Run 0 (Local) reaches pass^1 = 0.4300 and Run 3 (Ref) reaches pass^1 = 0.9000, a total gap of +47.0 percentage points (+47 passes). The OFAT decomposition is Δ_Harness = +24 passes (+24.0 pp, +51.1% of the gap), Δ_Simulator = +7 passes (+7.0 pp, +14.9% of the gap), Δ_Model = +16 passes (+16.0 pp, +34.0% of the gap); the three deltas sum exactly to the gap. The largest layer is the Harness layer (|Δ| = 24 passes, 24.0 pp), so closing the Harness gap is priority #1. Against the GV reference (pass^1 = 0.9000), the replication residual Ref - Run 3 is +0 passes (+0.0 pp), so our Run 3 replicates the published reference score within 5 pp.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70 / 95 failures, 73.7 %; 67 come from rule 5b, truncation).** The team harness cuts every tool output at 545 characters (`...[truncated by harness]`). For example, in `retail_001` trial 0 the `get_order_details` results lose the `"status"` field: *`"payment_history": [...], "stat ...[truncated by harness]`*. The agent then cannot see that the order is `delivered` and gives up: *"I couldn't find a delivered order containing the Smart Watch. Let me transfer you to a human agent."* No write is ever made. **Fix for N21:** remove the 545-character cap on tool results, or raise it well above the largest order or user JSON (e.g. 8 k characters) and truncate by dropping whole fields instead of cutting the JSON string. Add the reference harness's batched parallel reads plus prompt caching, so the larger context does not cost more. OFAT agrees: switching only the harness (Run 0 → Run 1) is worth +24 passes, 51 % of the gap, which is priority #1. **Metric to move:** the share of the Harness/Infra bucket should fall from 73.7 % to under 10 %; pass^1 on the 45 clean tasks should rise from 0.472 to about 0.70 (≈ Run 1 level); pass^4 from 0.333 to above 0.5. Cost per solved task should fall below $0.016, because the agent stops wasting attempts that end in a transfer.

**#2 Tool Schema / Arg Error (9 failures, 9.5 %).** The 8B model sometimes sends a write call with a required argument missing or with a `product_id` in place of a 10-digit `item_id`. Example: *`modify_pending_order_address(['order_id']) returned 'Error: invalid arguments … missing 1 required positional argument'`*. With `p_recover = 0.35` it usually gives up and transfers. **Fix for N21:** (1) validate every write call against the tool's JSON schema in the harness *before* sending it (required keys, `^\d{10}$` item ids, address keys) and return a structured, actionable error; (2) add a bounded repair loop: on an `Error: invalid arguments` / `invalid item_id` result, re-prompt with the error and the cached order JSON, then retry the *same* tool once, never transferring on the first schema error. **Metric to move:** the Tool-Schema bucket should drop from 9 to ≤ 2 failed trials (rule 2 "unrecovered tool error"). The recovery rate after an arg error should rise from about 35 % to over 80 %, adding roughly +3–4 pp to pass^1, with no change in agent cost per attempt.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
