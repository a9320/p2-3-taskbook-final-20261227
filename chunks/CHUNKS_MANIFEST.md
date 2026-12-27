# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，15367 字节，SHA-256 `661a72edad35f63862135f8c9172eb561e237a00d23d4721d10044a76f83d35a`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 20492 个字符的 base64 串；`base64.b64decode(...)` 后应为 15367 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `2b7f0b1bb12c0bf4b1e720cca86838228afbbae6d14c79b7282300855e54bb8c` | 6000 | `66fb91e5c79a900a1370b5a13ae55b50ff437424e254dc96bf787f4098db38d7` |
| `part02.txt` | 8000 | `a908de98061a14bc9e3d2e4f9394d889a09d75a98a3289d0844ed73a59543a14` | 6000 | `f4386479834852c6dd372dda7c12ea2bddde6caa29ae646a2dbba68602416de0` |
| `part03.txt` | 4492 | `7458d1afc3d83cbdf2f50d34c64d7ac2cae87bdd5464e0dbf221010face19b3c` | 3367 | `4864e1f4f5f0a57e71f7e604cf5a3e305ef7f24f8e3c204dcf1d8d876788d412` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "2b7f0b1bb12c0bf4b1e720cca86838228afbbae6d14c79b7282300855e54bb8c", "decoded_bytes": 6000, "decoded_sha256": "66fb91e5c79a900a1370b5a13ae55b50ff437424e254dc96bf787f4098db38d7"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "a908de98061a14bc9e3d2e4f9394d889a09d75a98a3289d0844ed73a59543a14", "decoded_bytes": 6000, "decoded_sha256": "f4386479834852c6dd372dda7c12ea2bddde6caa29ae646a2dbba68602416de0"}, {"part": "part03.txt", "chars": 4492, "text_sha256": "7458d1afc3d83cbdf2f50d34c64d7ac2cae87bdd5464e0dbf221010face19b3c", "decoded_bytes": 3367, "decoded_sha256": "4864e1f4f5f0a57e71f7e604cf5a3e305ef7f24f8e3c204dcf1d8d876788d412"}]
```

