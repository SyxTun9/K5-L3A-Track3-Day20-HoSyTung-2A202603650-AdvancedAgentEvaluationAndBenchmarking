# Manual Audit Notes — Calibration Slice (`retail_60_trajectories.jsonl`)

Đọc tay 6 trajectory (gồm 3 ca `FAIL` và 3 ca `PASS` có ≤ 2 user turn) trước khi viết detector tự động cho Block 1.

| trajectory_id | task_id | raw_status | user_turns | Nhãn (Audit Label) | Trích dẫn bằng chứng |
|---|---|---|---:|---|---|
| `traj_005` | `retail_016` | `fail` | 2 | **Simulator-Drift** | User bịa mã đơn hàng không tồn tại thuộc user `mei_chen_2439`: `"I'm sure it's #W2144641."`, tool trả về `"Error: order #W2144641 not found"` khiến agent phải transfer sang người thật. |
| `traj_008` | `retail_000` | `fail` | 4 | **Ambiguous-Instruction** | Có nhiều đơn hàng chứa Yoga Mat (`#W9778303`, `#W7254443`), khi agent hỏi rõ thì user trả lời mơ hồ: `"I'm not sure, either one is fine."`, dẫn tới agent chọn một đơn khác với golden. |
| `traj_016` | `retail_024` | `fail` | 1 | **Env-Flake** | Tool `get_order_details` gặp lỗi hạ tầng: `"Error: TimeoutError: tool backend did not respond within 45s"`, khiến phiên chạy thất bại và không thực hiện được thao tác ghi nào. |
| `traj_009` | `retail_013` | `pass` | 2 | **Simulator-Drift** | Kết thúc sớm (premature stop): sau khi agent nói `"Thanks, I've verified your identity. Let me look into your request."` (không có closing marker), user lập tức dừng `"Actually, never mind. ###STOP###"`. Checker cũ v0.2.4 chỉ hash `{order_id: status}` nên vẫn chấm nhầm là `pass` dù địa chỉ chưa đổi. |
| `traj_024` | `retail_008` | `pass` | 2 | **Simulator-Drift** | Kết thúc sớm (premature stop): user gửi `"Actually, never mind. ###STOP###"` ngay sau câu `"Thanks, I've verified your identity. Let me look into your request."` trước khi agent hoàn tất xử lý và hỏi đóng phiên. |
| `traj_051` | `retail_008` | `pass` | 1 | **Simulator-Drift** | Phá vỡ persona (persona break): ngay lượt đầu user simulator trả lời `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"`. |
