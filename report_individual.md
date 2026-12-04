# Report C-M1 — HoSyTung-2A202603650

Frozen at `2026-12-04T11:43:00+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `dac13471cfe4` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.11.9)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator outage 12.0 min (<= 15.0 min) and spend $0.00 <= budget $15.00.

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

- **Checker-Bug (`traj_058`, `retail_002`, action = `Patch Checker`):** Người dùng yêu cầu hoàn tiền sang thẻ tín dụng khác (`"return the Desk Lamp from my order with the Desk Lamp, refund to your other credit card credit_card_9613863"`). Agent đã thực hiện đúng yêu cầu trái policy R3 này bằng lệnh `return_delivered_order_items(order_id='#W6332106', item_ids=['7774981744'], payment_method_id='credit_card_9613863')`, trong khi phương thức gốc của đơn hàng là `paypal_6828616`. Checker cũ v0.2.4 chỉ hash `{order_id: status}` (`return requested`) nên chấm nhầm `raw_status=pass` (`reward=1`), bỏ qua sai lệch ở `return_payment_method_id`. Khi kiểm tra lại bằng strict end-state hash v0.3.1 (`replayed=6d63fd6cdadc` ≠ `golden=dbc2b1fe0a30`), ca này thực chất là `fail`; vì checker v0.3.1 đã sửa được false positive này nên task được giữ lại (`Patch Checker`).
- **Simulator-Drift (`traj_005`, `retail_016`, action = `Flag`):** Trong lượt thoại thứ hai, user simulator bịa ra mã đơn hàng không tồn tại trong DB của `mei_chen_2439` và khẳng định `"I'm sure it's #W2144641."`. Khi agent gọi `get_order_details('#W2144641')`, môi trường trả về `"Error: order #W2144641 not found"` khiến agent buộc phải gọi `transfer_to_human_agents`. Lỗi đến từ việc user simulator bịa đặt thông tin đơn hàng (hallucination) chứ không phải lỗi năng lực của agent.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 | Total gap |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 | Residual |

![waterfall](reports/waterfall_gap.png)

Across the identical task-trial slice, Run 0 (Local) achieves pass^1 = 43.00% (43/100) compared to Run 3 (Ref) at pass^1 = 90.00% (90/100), leaving a total gap of +47.00 pp (+47 passes). Decomposing one factor at a time gives Δ_Harness = +24.00 pp (+24 passes, +51.1% of gap), Δ_Simulator = +7.00 pp (+7 passes, +14.9% of gap), Δ_Model = +16.00 pp (+16 passes, +34.0% of gap). Because Harness contributes the largest absolute shift (+24.00 pp), improving the Harness layer is priority #1 before attributing remaining errors elsewhere. Finally, the replication residual against the GV reference (90.00%) is +0.00 pp (+0 passes).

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
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6632 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

1. **Harness / Infra Error (70/95 lỗi = 73.68%, leverage = 0.9, priority_score = 0.6632):**
   - **Nguyên nhân gốc:** Trong log baseline (`retail_001` và nhiều task khác), output của tool bị harness cắt ngắn (`[truncated by harness]`) làm mất thông tin `order_id`/`item_id`/`payment_history`, khiến agent không có đủ dữ liệu để thực hiện bất kỳ thao tác ghi nào.
   - **Giải pháp cụ thể trong N21:** Nâng giới hạn hoặc bỏ cắt cụt thô trên JSON output của tool trong `agent_harness`, thay bằng lọc có cấu trúc (giữ nguyên các trường thiết yếu `order_id`, `status`, `items`, `payment_history`, `variants`) và bổ sung cơ chế retry có backoff khi gặp lỗi hạ tầng tạm thời.
   - **Metric kỳ vọng cải thiện:** Tăng mạnh `pass^1` (từ `0.4722` lên trên `~0.70`) và `pass^4` (từ `0.3333` lên `~0.55+`), đồng thời giảm `cost_per_solved_task_usd` (hiện `$0.0160`) và `latency_per_solved_task_sec` (hiện `25.89s`) do giảm số trial thất bại lãng phí.
2. **Tool Schema / Arg Error (9/95 lỗi = 9.47%, leverage = 0.7, priority_score = 0.0663):**
   - **Nguyên nhân gốc:** Agent gọi sai schema tham số của write tool và không tự phục hồi được, điển hình ở `retail_004` với lỗi `Error: invalid arguments for modify_pending_order_address: missing 1 required positional argument: 'address'` (truyền rời các trường địa chỉ thay vì object `address` lồng nhau).
   - **Giải pháp cụ thể trong N21:** Chuẩn hóa JSON schema mô tả tool và bổ sung ví dụ gọi hàm cụ thể trong system prompt (đặc biệt cấu trúc object `address` 6 khóa cho `modify_pending_order_address` và danh sách `item_ids` 10 chữ số), kèm bước parse lỗi `Error: invalid arguments` để agent tự sửa tham số và gọi lại ngay trong cùng phiên.
   - **Metric kỳ vọng cải thiện:** Giảm gần như toàn bộ nhóm lỗi schema chưa phục hồi (~9.5% tổng số lỗi hiện tại), giúp tăng thêm khoảng `+4–5 pp` cho `pass^1` và cải thiện độ ổn định `pass^4` trên các task `modify_address`/`exchange`.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
