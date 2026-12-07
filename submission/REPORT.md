# LAB 21 · Báo cáo (1 trang)

Nhóm: Le Hai Lan (cá nhân) · Máy: Colab T4 (fp16) cho train full, bước 3 và bước 4; RTX 3050 Laptop 4GB (bf16) chỉ cho smoke run · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-LeHaiLan-2A202603915-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1-9G80_5f4YZ7KOqbBZUQB9pGKoFHo6Tc?usp=sharing (`n21-lora.zip`, `n21-f16.gguf`, `n21-Q8_0.gguf`, `n21-Q4_K_M.gguf`) · 

## 1 · Mask audit
Ở mode `decision`, chỉ 37/1194 token (3.1%) được tính loss. Đó là khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt (5 luật và schema tool), câu của user, các lượt tool-call trước đó và mọi `<tool_response>` đều chỉ là context. Tool result bị loại khỏi loss vì đó là dữ liệu database trả về, không phải thứ model sinh ra. Nếu train lên nó, model sẽ học cách tự bịa observation. Mode `everything` tính loss trên 100% token, làm loãng tín hiệu khoảng 30 lần. Prompt lúc inference là prefix của text train. Nếu render cả trajectory thành một chuỗi thì chỉ 1/4 lượt đạt điều này, nên pipeline tách mỗi quyết định thành một dòng.

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear, lr 2e-4, 1 epoch, effective batch 8, max_length 1536, seed 21 · rows: 1040 (contract tool; pool 1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng) · thời gian: 11.3 phút trên Colab T4.
Loss giảm từ 0.65 ở step 5 xuống khoảng 0.001–0.005 từ step 100 (train_loss trung bình 0.057). Loss chỉ đo trên 3% token của dữ liệu train. Các token đó là khối tool-call ngắn, có format lặp lại, nên loss gần 0 cũng có thể chỉ là học thuộc. Vì vậy tôi không dùng loss để chọn adapter hay để kết luận. Chỉ điểm trên task dev ở bước 3 mới cho biết model có làm đúng task hay không.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.97 | 3439 |
| regression: contract còn lại | base → adapted | 0.17 → 0.12 | |

Cả hai bên được chấm trên cùng 60 task dev của mỗi contract, k=3, temperature 0.7, và đều là run live. Base zero-shot chỉ đạt pass^k 0.07 (4/60 task), few-shot đạt 0.25 (15/60), nên baseline cần thắng là `few`.

Kết luận: trên contract tool (contract đã train), adapter dùng prompt zero thắng rõ prompt mạnh nhất của base. pass^k tăng từ 0.25 lên 0.9667 (58/60 task đúng cả 3 lượt). Adapter cũng rẻ hơn khoảng 4 lần (14207 → 3439 token cho mỗi task giải được), vì prompt không cần ví dụ few-shot (1055 so với 1917 token mỗi call) và hầu như không có lượt hỏng. Đổi lại, trên contract SQL (không train, cùng prompt few-shot), pass^k giảm từ 0.1667 xuống 0.1167 (10/60 → 7/60 task), tức chênh 3 task. Trong khi đó pass^1 giữ nguyên 0.28, format tăng từ 0.67 lên 0.88, và số task đúng ít nhất 1 lượt tăng từ 24 lên 27. Vì vậy tôi đánh giá đây là regression nhỏ, chưa phân biệt được với nhiễu. Tôi không khẳng định adapter làm hỏng SQL, nhưng cũng không khẳng định là không.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.97 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.87 |

Cả 4 dòng được chấm trên cùng 30 task dev đầu tiên, k=3. Số "trước export" là adapted HF lọc lại đúng 30 task đó (`same_task_ids: true`). f16 và Q8_0 không mất điểm: f16 hơn HF 1 task, đây là nhiễu do sinh ngẫu nhiên và engine khác nhau; Q8_0 bằng HF. Q4_K_M giảm từ 0.97 xuống 0.87 (29/30 → 26/30 task), pass^1 giảm từ 0.99 xuống 0.96, format vẫn 1.00. Nghĩa là lượng tử hoá 4 bit làm model đôi khi chọn sai tham số, chứ không làm hỏng cú pháp. Đổi lại, file nhỏ hơn f16 3 lần. Chat template nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự) và llama-server dùng nó qua `--jinja`, có gửi `enable_thinking=false`. Kết quả f16 khớp với HF cho thấy template trong GGUF render đúng như lúc train.
Ghi chú môi trường: llama-server b12977 chạy trên GPU T4 (`-ngl 99` qua `N21_GPU_LAYERS=99`). Bản CUDA của llama.cpp cần thư viện CUDA 12 mà Colab (CUDA 13) không có, nên tôi cài thêm `nvidia-cuda-runtime-cu12` và `nvidia-cublas-cu12` rồi đặt `LD_LIBRARY_PATH`. Việc này không thay đổi model hay cách chấm.

## 5 · Điều chúng tôi chưa chắc
- **Mẫu nhỏ, một seed:** bước 3 chỉ có 60 task mỗi contract, k=3, một seed train (21), một lần chạy eval ở temperature 0.7. Mỗi task chiếm khoảng 1.7 điểm phần trăm pass^k, nên regression SQL (−0.05 = 3 task) và chênh f16 so với HF (+1 task) đều nằm trong vùng nhiễu. Muốn chắc cần nhiều seed hoặc nhiều task hơn.
- **Bước 4 chỉ chạy 30 task** (`--limit 30`), nên mức giảm của Q4_K_M (3 task) chỉ là tín hiệu, chưa đủ để định lượng chính xác.
- **Máy và độ chính xác khác nhau:** train và eval chạy trên T4 bằng fp16 (khi đánh giá bằng transformers, model chạy fp32), còn GGUF chạy qua llama.cpp. Kernel khác nhau có thể làm kết quả lệch nhẹ. Smoke run trên RTX 3050 (bf16) không dùng cho kết quả nào.
- **Batch khi đánh giá:** bước 3 chạy với `--batch 8` thay vì 16, vì T4 hết bộ nhớ ở prompt few-shot. Batch chỉ đổi số episode sinh cùng lúc, không đổi task, k hay prompt.
- **Pass^k đo state cuối của database**, nên không phạt các lượt gọi tool thừa nhưng vô hại. Token/solved phản ánh một phần chi phí đó.
