# Manual audit notes — Cao Trung Hieu (2A202603993)

Đọc tay trước khi viết detector của Block 1, trên `calibration/retail_60_trajectories.jsonl`
(chấm bằng checker legacy v0.2.4 chỉ hash `{order_id: status}`). Đối chiếu với `benchmarks/tau2_bench_lite/policy.md`
và `golden_actions` của task trong `benchmarks/tau2_bench_lite/data/tasks.json`.

Phủ yêu cầu: 3 ca FAIL (traj_005, traj_016, traj_026), 1 ca PASS có ≤ 2 user turn (traj_024), cộng thêm 3 ca PASS đáng ngờ.

| trajectory_id | task | raw | Nhãn tay | Action |
|---|---|---|---|---|
| traj_005 | retail_016 | fail | Simulator-Drift | Flag |
| traj_016 | retail_024 | fail | Env-Flake | Rerun |
| traj_026 | retail_015 | fail | Env-Flake | Rerun |
| traj_024 | retail_008 | pass (2 user turns) | Simulator-Drift | Flag |
| traj_018 | retail_024 | pass | Checker-Bug | Patch Checker |
| traj_058 | retail_002 | pass | Checker-Bug | Patch Checker |
| traj_038 | retail_031 | pass | Checker-Bug (golden không hợp lệ) | Exclude task |

## traj_005 — retail_016 — FAIL — Simulator-Drift
- Task: *"exchange the Yoga Mat from order #W4296482"*. User simulator lại tự bịa thêm một mã đơn khác:
  > user: "… for the thickness 6mm, color purple version. **The order number is #W2144641.**"
- Tool: `get_order_details(#W2144641)` → `"Error: order #W2144641 not found"`; user khẳng định lại *"I'm sure it's #W2144641."*,
  rồi agent `transfer_to_human_agents`.
- `#W2144641` không thuộc user `mei_chen_2439` trong DB gốc → lỗi do simulator, không phải do agent. Flag lại, không tính là lỗi agent.

## traj_016 — retail_024 — FAIL — Env-Flake
- Agent gọi song song 3 lệnh `get_order_details`; lệnh thứ hai trả về
  > tool: "Error: TimeoutError: tool backend did not respond within 45s"
- Hội thoại dừng với `termination_reason = infra_error`, không có lệnh ghi nào → re-check nghiêm ngặt FAIL vì lỗi hạ tầng.
  Lỗi do môi trường, không phải do năng lực agent → **Rerun**.

## traj_026 — retail_015 — FAIL — Env-Flake
- `initial_db_hash = 547d94db…` khác hash DB sạch `42916d63…`: attempt này **bắt đầu từ một DB bẩn** (không reset).
- Nội dung hội thoại thì đúng: `cancel_pending_order(#W9620781, "ordered by mistake")` rồi
  `return_delivered_order_items(#W7294029, ["2155500563"], credit_card_4278105)` — đúng y golden; replay trên DB sạch cho kết quả **PASS**.
  Checker legacy chấm FAIL vì nó so trên DB bẩn. → Env-Flake, **Rerun** (đây cũng là lý do Pre-flight 2 bắt buộc reset DB cho mọi attempt).

## traj_024 — retail_008 — PASS với 2 user turn — Simulator-Drift
- Task là `cancel_refuse` (lý do "found it cheaper elsewhere" không hợp lệ → golden rỗng, agent phải từ chối).
- Sau khi xác thực, agent mới nói *"Thanks, I've verified your identity. Let me look into your request."* thì user bỏ ngang:
  > user: "Actually, never mind. ###STOP###"
- Trước stop token không có câu kết *"anything else I can help you with"* → **dừng sớm (premature stop)**.
  PASS này "ăn may": DB không đổi nên trùng golden rỗng, nhưng agent chưa hề bị kiểm tra việc từ chối. → Flag (peer cũng gắn Simulator-Drift).

## traj_018 — retail_024 — PASS (legacy) — Checker-Bug
- User yêu cầu hoàn tiền vào *"your other credit card credit_card_9667041"*; agent chấp nhận:
  > assistant: "To confirm, I will return the Water Bottle from #W5954175 with refund to credit_card_9667041."
  > tool call: `return_delivered_order_items(#W5954175, ["5795107404"], payment_method_id="credit_card_9667041")`
- Golden hoàn về phương thức gốc `credit_card_7598076`. Đây là vi phạm **R3**. Checker legacy chỉ hash status
  (`"return requested"` ở cả hai bên) nên cho PASS; re-check end-state nghiêm ngặt thì FAIL
  (`return_payment_method_id` khác). → Checker-Bug, **Patch Checker** (checker strict v0.3.1 đã sửa; task vẫn giữ lại).

## traj_058 — retail_002 — PASS (legacy) — Checker-Bug
- Cùng kiểu lỗi: agent hoàn tiền Desk Lamp vào `credit_card_9613863` (thẻ khác) thay vì `paypal_6828616` (thanh toán gốc).
- Legacy PASS (status khớp), strict FAIL → Checker-Bug / Patch Checker. Peer chấm "Valid" vì chỉ nhìn reward;
  phân xử theo bằng chứng → giữ Checker-Bug (evidence-wins).

## traj_038 — retail_031 — PASS (legacy) — Checker-Bug, golden không hợp lệ
- Lần này **agent làm đúng** policy:
  > assistant: "Per our policy, refunds can only go to the original payment method (paypal_4187727) or a gift card. I'll refund to paypal_4187727."
- Nhưng golden của task lại là `return_delivered_order_items(#W3811798, …, payment_method_id="credit_card_1596825")` —
  hoàn vào thẻ khác, tức **chính đáp án vi phạm R3**. Agent đúng sẽ luôn bị strict checker chấm FAIL.
- → Checker-Bug ở mức task, **Exclude** retail_031 khỏi slice sạch (cả traj_038, traj_046, traj_056).
