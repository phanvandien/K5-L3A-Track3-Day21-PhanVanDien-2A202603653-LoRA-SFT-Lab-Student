# LAB 21 · Báo cáo (1 trang)

Nhóm: Phan Văn Điền (cá nhân) · Máy: GPU laptop NVIDIA RTX 4050 6 GB, Windows 11 · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-PhanVanDien-2A202603653-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1PKJ6yCYYzVQH2t8LMYBKBHMlxCRHJNze?usp=sharing 

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng mang loss: `<tool_call>…</tool_call><|im_end|>`, chiếm 37/1194 token (3.1%) ở dòng mẫu và 3.1% trên toàn tập train. System prompt, schema tool, câu hỏi người dùng, các lượt trước và mọi `<tool_response>` đều chỉ là context. Tool result bị loại vì đó là dữ liệu do môi trường trả về; train lên nó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train, nên mỗi quyết định được tách thành một dòng riêng.

## 2 · Train
Config: r=16, α=32, target all-linear, dropout 0.05, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8 (batch 1 × accum 8), seed 21 · rows: 1040 (từ 727 trajectory sau lọc verdict và khử trùng) · thời gian: 20.3 phút.
Loss giảm từ 0.68 (bước 5) xuống ~0.004 (bước 130). Loss thấp chỉ cho biết model chép lại tốt các quyết định trong tập train, không cho biết nó gọi tool đúng trên task chưa thấy, nên không dùng loss để chọn adapter; bước 3 mới trả lời câu đó.
Điều chỉnh để chạy trên GPU 6 GB (không đổi config học): batch 1 thay vì 2; tính logits chỉ ở các vị trí có loss (`LeanLogitsTrainer` trong `labkit/train.py`, dùng `logits_to_keep` + `shift_labels`) vì logits 152k vocab của dòng dài nhất (1428 token) làm tràn VRAM. Loss smoke không đổi (0.727 → 0.729, nhiễu bf16).

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13581 |
| adapted | zero | 0.97 | 3495 |
| regression: contract còn lại | base → adapted | 0.10 → 0.28 | |

Kết luận: trên contract A (tool-call), adapter zero-shot thắng prompt mạnh nhất của base (few-shot) rất rõ: pass^k 0.27 → 0.97 trên cùng 60 task dev, và tốn ít hơn khoảng 4 lần token cho mỗi task giải được (prompt ngắn hơn vì không cần ví dụ, và ít lượt hỏng). Contract B (SQL, không được train) không bị regression mà còn tăng 0.10 → 0.28 (format đúng 0.70 → 0.93), có thể do adapter làm model tuân thủ định dạng đầu ra tốt hơn. Cái giá là 20 phút GPU và một adapter cần quản lý riêng.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

Chạy lại trên 30 task dev đầu (k = 3) qua `llama-server --jinja`: f16 và Q8_0 giữ nguyên điểm của bản HF, Q4_K_M mất 0.10 pass^k (pass^1 0.96), nên Q8_0 là lựa chọn an toàn với dung lượng bằng ~một nửa f16. Chat template có nằm trong GGUF (4168 ký tự) và được server dùng.

## 5 · Điều chúng tôi chưa chắc
Chỉ có 60 task dev (30 task cho bước export), k = 3 và một seed train, nên chênh lệch nhỏ như 0.10 ở Q4_K_M có thể nằm trong nhiễu. Base chỉ được thử zero và few-shot (chưa chạy `--many`). Mức tăng ở SQL chưa được giải thích chắc chắn. Bước 3 chạy trên GPU còn bước 4 chạy llama.cpp trên CPU, nên điểm trước/sau export không hoàn toàn cùng điều kiện tính toán.
