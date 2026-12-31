---
id: minimax-h3
title: minimax-h3 — 接入指南
description: minimax-h3 — 接入指南
sidebar_position: 15
update_docs: none
---

# minimax-h3 — 接入指南 {#integration}

请求中的 model 使用本页的精确 ID。只能调用下表列出的接口；未列出的接口不在此型号的接入范围内。

`model`: `minimax-h3`

## 模型与接口 {#endpoints}

| 支持的接口 | HTTP |
|---|---|
| `videos.generations` | `POST /v1/videos/generations` |

## 准备与鉴权 {#setup}

所有示例从环境变量读取 ZAI_API_KEY。Python 示例使用标准库，无需安装 SDK。把密钥放在服务端，不要放入浏览器代码。请求可能计费，示例只生成少量内容。

```bash
export ZAI_API_KEY="<your-api-key>"
```

## 参数与边界 {#parameters}

下面给出本平台的最小请求配置。示例值不是所有可选值或最大限制；未在此页列出的高级参数没有经过本指南验证，不应直接套用其他厂商或型号的参数表。

已验证配置：duration=5（秒）、resolution=768P、aspect_ratio=16:9，纯文本 prompt；另支持首帧 image、尾帧 last_frame、最多 9 张 reference_images、最多 3 段 reference_videos（合计 ≤15 秒）与最多 3 段 reference_audios（合计 ≤15 秒；公网 https 链接，图片亦支持 data URL）。resolution 可选 `480p`、`768p`（默认）、`1080p`、`2k`；duration 取整数：`480p` / `768p` 支持 `4–30` 秒（`16–30` 秒按基础单价 2× 计费），`1080p` / `2k` 支持 `4–15` 秒；aspect_ratio 可选 21:9、16:9、4:3、1:1、3:4、9:16。成片总是带音轨，不收 generate_audio；支持可选 `watermark`（布尔值）。首尾帧与参考素材不能在同一请求里同时使用；提示词里参考图按数组顺序写 `<Picture 1>`、`<Picture 2>`…，参考视频写 `<Video 1>`、`<Video 2>`…（英文尖括号、首字母大写、词与序号之间一个空格，写错只当普通文字），首尾帧不占编号。prompt 不超过 10000 个字符。seed 与负向提示词不支持。

## 完整调用示例 {#example}


```python
import json
import os
import urllib.error
import urllib.request

BASE = "https://api.ourzai.com/v1"
KEY = os.environ["ZAI_API_KEY"]


def call(path, body=None, timeout=180):
    headers = {"Authorization": f"Bearer {KEY}"}
    data = None
    if body is not None:
        headers["Content-Type"] = "application/json"
        data = json.dumps(body).encode("utf-8")
    request = urllib.request.Request(BASE + path, data=data, headers=headers)
    try:
        with urllib.request.urlopen(request, timeout=timeout) as response:
            return response.read()
    except urllib.error.HTTPError as error:
        raise RuntimeError(f"HTTP {error.code}: {error.read().decode(errors='replace')}") from error


import time
from pathlib import Path
from urllib.parse import quote

created = json.loads(
    call(
        "/videos/generations",
        {
            "model": "minimax-h3",
            "prompt": "A red mug on a table, slow camera movement",
            "duration": 5,
            "resolution": "768P",
            "aspect_ratio": "16:9",
        },
    )
)
task_id = created.get("request_id") or created.get("id")
if not task_id:
    raise RuntimeError(created)
print("task_id:", task_id, flush=True)
path = "/videos/" + quote(task_id, safe="")
deadline = time.monotonic() + 600
while time.monotonic() < deadline:
    status = json.loads(call(path))
    if status.get("status") == "done":
        Path("result.mp4").write_bytes(call(path + "/content"))
        break
    if status.get("status") in ("failed", "expired"):
        raise RuntimeError(status)
    time.sleep(5)
else:
    raise TimeoutError(f"Keep task ID {task_id} and query its status later")
```

## 返回与错误处理 {#results}

提交成功不代表视频已完成。示例兼容 request_id/id，轮询 pending → done，再使用同一 Key 请求 /content；video.url 可能为相对路径。failed/expired 为终态，不应继续轮询；409 表示尚未完成。下载接口保持鉴权，不把 Key 发送到其他域名。生成失败或客户端超时时，已有任务应先查询状态，避免重复提交计费。

此目录说明接入方式，不代表实时可用性。用 GET /v1/models 确认 Key 可见的模型，价格见控制台「模型定价」。已列出的模型仍可能因上游故障或冷却暂时返回 502/503；等待并退避重试。

## 相关文档 {#related}

- [全部模型](../models.md)
- [快速开始](../quickstart.md)
- [错误与用量](../errors.md)
