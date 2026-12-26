# CHUNKS_MANIFEST · givegpt.rar · base64 分块（4 块）

**目标文件**：`givegpt.rar`，23770 字节，SHA-256 `e1d5c6bd9f5ff91c856b3cf74599eff77dbbce160bf12e81f04eca43f722bba1`。
**拼法**：按 part01 → part04 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 31696 个字符的 base64 串；`base64.b64decode(...)` 后应为 23770 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `4895385780080cd72ad0f2f44d6ec36226bf0582272180cee13f31ae8eb7c858` | 6000 | `ea0759958c8f76f02df111d4438ce7673f5404f0a5b570780f74c93f2a3bb686` |
| `part02.txt` | 8000 | `40e245bc1f08e1933500c3513158c4e45e7a2eb6fd6bb048c0205f00826ae6bd` | 6000 | `942f00c9d6eaa61c1da1492247f9ec2584c15006be5c330601b082167fecd7fc` |
| `part03.txt` | 8000 | `d4f9ab31222cc1f227c5f2d7a13445163bac35fe4cf9332efae88deddfd3e805` | 6000 | `125cec9ddcca16e79c561545ef10a9663877f0b6aa5efe4b036a87b13d5282b8` |
| `part04.txt` | 7696 | `9dd4c0c6b64600dde2348b14f67094ae2b607083b97d85c00f4f303c95666b23` | 5770 | `55d0485d9dc8de7adeb4cd2f7a6498e260f9bbfefbc7c036310d6c0b11b353ce` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "4895385780080cd72ad0f2f44d6ec36226bf0582272180cee13f31ae8eb7c858", "decoded_bytes": 6000, "decoded_sha256": "ea0759958c8f76f02df111d4438ce7673f5404f0a5b570780f74c93f2a3bb686"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "40e245bc1f08e1933500c3513158c4e45e7a2eb6fd6bb048c0205f00826ae6bd", "decoded_bytes": 6000, "decoded_sha256": "942f00c9d6eaa61c1da1492247f9ec2584c15006be5c330601b082167fecd7fc"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "d4f9ab31222cc1f227c5f2d7a13445163bac35fe4cf9332efae88deddfd3e805", "decoded_bytes": 6000, "decoded_sha256": "125cec9ddcca16e79c561545ef10a9663877f0b6aa5efe4b036a87b13d5282b8"}, {"part": "part04.txt", "chars": 7696, "text_sha256": "9dd4c0c6b64600dde2348b14f67094ae2b607083b97d85c00f4f303c95666b23", "decoded_bytes": 5770, "decoded_sha256": "55d0485d9dc8de7adeb4cd2f7a6498e260f9bbfefbc7c036310d6c0b11b353ce"}]
```

