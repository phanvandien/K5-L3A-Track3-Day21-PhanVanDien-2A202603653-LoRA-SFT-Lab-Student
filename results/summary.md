# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16387 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1916 | 13581 | live |
| base-sql-few | sql | few | 0.29 | 0.10 | 0.70 | 471 | 1744 | live |
| adapted-tool-zero | tool | zero | 0.97 | 0.97 | 1.00 | 1056 | 3495 | live |
| adapted-sql-few | sql | few | 0.37 | 0.28 | 0.93 | 471 | 1370 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 13581,
  "adapted": 3495
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.2833,
  "delta": 0.1833
 }
}
```
