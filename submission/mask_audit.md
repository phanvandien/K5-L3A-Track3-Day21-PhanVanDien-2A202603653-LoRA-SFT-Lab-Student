# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

- **Phần bị loại khỏi loss:** chỉ 37/1194 token (~3,1%) mang loss, đúng bằng một quyết định cuối `<tool_call>assign_vehicle(LX-0260, XL-89)</tool_call><|im_end|>`. Toàn bộ phần còn lại (system prompt + định nghĩa tool, câu hỏi người dùng, hai lượt gọi tool trước đó, các `<tool_response>` và khối `<think>` rỗng) chỉ đóng vai trò context: model được nhìn thấy nhưng không bị chấm điểm. Token `<|im_end|>` vẫn nằm trong phần tính loss để model học được lúc nào phải dừng.
- **Vì sao tool result không tính loss:** `<tool_response>` là dữ liệu do môi trường (hệ thống LogiX) trả về chứ không phải do model sinh ra. Lúc inference, model không bao giờ phải viết phần này. Nếu train lên nó, model sẽ học cách tự bịa observation, chẳng hạn tự viết ra `[{"vehicle_id": "XL-89", ...}]` thay vì dừng lại chờ tool trả kết quả thật. Bảng kiểm tra cho thấy `False`, tức là mask đã loại đúng phần này.
- **Nếu dùng mode `everything`:** cả 1194 token đều tính loss, nên ~97% gradient dồn vào việc chép lại system prompt và schema tool (lặp y hệt ở mọi dòng), câu chữ của người dùng và kết quả tool. Tín hiệu từ quyết định thật sự (chọn tool, chọn đúng xe XL-89 cùng hub, đủ tải) bị loãng hẳn, model dễ học thuộc khuôn mẫu và hallucinate tool output. Mode `all-assistant` (106 token) nằm ở giữa: chỉ train trên lời của assistant nhưng gồm cả các bước trước.
- **Về prefix:** prompt lúc inference là prefix của text training (`True`), nên lúc train và lúc chạy thật model thấy cùng một ngữ cảnh. Ngược lại, nếu render cả trajectory một lần thì chỉ 1/4 lượt khớp prefix, vì chat template của Qwen3 chỉ chèn khối `<think></think>` rỗng vào lượt assistant cuối. Đó là lý do mỗi quyết định được tách thành một dòng training riêng thay vì mask nhiều lượt trong cùng một chuỗi.
