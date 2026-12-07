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

Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng; toàn bộ system prompt (5 luật + schema tool), câu hỏi của user, các lượt tool-call trước đó và mọi `<tool_response>` đều chỉ là context. Tool result không được tính loss vì đó là dữ liệu do thế giới (database) trả về chứ không phải thứ model sinh ra; nếu train lên nó, model sẽ học cách tự bịa observation thay vì gọi tool và chờ kết quả thật. Nếu dùng mode `everything` thì 100% token mang loss, phần lớn gradient đổ vào việc học thuộc system prompt, schema và tool result vốn lặp lại giữa các dòng, nên tín hiệu cho quyết định cần học bị pha loãng khoảng 30 lần và model còn bị dạy sinh cả tool_response. Script cũng xác nhận prompt lúc inference là prefix của text lúc train, trong khi render cả trajectory thành một chuỗi chỉ có 1/4 lượt đạt điều này, nên pipeline phải tách mỗi quyết định thành một dòng riêng.
