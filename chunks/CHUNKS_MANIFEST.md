# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，14364 字节，SHA-256 `5ec35a34e3c0e43d4f75058a201dc39cd1361ca95b89d1b5d995b20fb5342068`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 19152 个字符的 base64 串；`base64.b64decode(...)` 后应为 14364 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `4fe6d9986bcc99be76a89913eda0bbafc7c9b8add8a171d14c2074029e1f86a3` | 6000 | `8ffe5669877e7859cdb8116ce41622d3b359391405d17c8ed2c694faa877a633` |
| `part02.txt` | 8000 | `cf1fb1cb1587992d7a170d0848ab6dbd1d46a9ebb950789d8715130859a7c55f` | 6000 | `a05fc3abd6d4881ee830519cd80bd6c8efd3bf9eba0b56ab1e5811739f15c6c4` |
| `part03.txt` | 3152 | `594cb32e19ae2eed225dc7abce9577fa1d9fbb6d905a16368aba7eb7e8c894ed` | 2364 | `39a0c71784752852db1fcdf4381830864009f8f3ee161e4af1b38d222fef9841` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "4fe6d9986bcc99be76a89913eda0bbafc7c9b8add8a171d14c2074029e1f86a3", "decoded_bytes": 6000, "decoded_sha256": "8ffe5669877e7859cdb8116ce41622d3b359391405d17c8ed2c694faa877a633"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "cf1fb1cb1587992d7a170d0848ab6dbd1d46a9ebb950789d8715130859a7c55f", "decoded_bytes": 6000, "decoded_sha256": "a05fc3abd6d4881ee830519cd80bd6c8efd3bf9eba0b56ab1e5811739f15c6c4"}, {"part": "part03.txt", "chars": 3152, "text_sha256": "594cb32e19ae2eed225dc7abce9577fa1d9fbb6d905a16368aba7eb7e8c894ed", "decoded_bytes": 2364, "decoded_sha256": "39a0c71784752852db1fcdf4381830864009f8f3ee161e4af1b38d222fef9841"}]
```

