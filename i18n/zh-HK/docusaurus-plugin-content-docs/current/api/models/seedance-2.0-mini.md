---
id: seedance-2.0-mini
title: seedance-2.0-mini — 接入指南
description: seedance-2.0-mini — 接入指南
sidebar_position: 16
update_docs: none
---

# seedance-2.0-mini — 接入指南 {#integration}

model 使用本頁的精確 ID。只可呼叫下表列出的介面；未列出的介面不屬於此型號的接入範圍。

`model`: `seedance-2.0-mini`

## 模型與介面 {#endpoints}

| 支援的介面 | HTTP |
|---|---|
| `videos.generations` | `POST /v1/videos/generations` |

## 準備與驗證 {#setup}

所有範例從環境變數讀取 ZAI_API_KEY。Python 範例使用標準函式庫，毋須安裝 SDK。金鑰只應存放於伺服器，不應放進瀏覽器程式。請求可能收費，範例只產生少量內容。

```bash
export ZAI_API_KEY="<your-api-key>"
```

## 參數與限制 {#parameters}

以下為本平台的最小請求配置，並非所有可選值或最大限制。未列出的進階參數尚未由本指南驗證，請勿直接套用其他廠商或型號的參數表。

已驗證配置：duration=4 秒、resolution=720p、aspect_ratio=16:9，以及純文字 prompt；另驗證了首幀 image（data URL 或公開 https 連結）與參考影片 reference_videos（公開 https 連結）。resolution 只有 720p 一檔；duration 為 4–15 的整數；aspect_ratio 可選 16:9、9:16、1:1、4:3、21:9。成片原生帶同步音軌。首幀 image 與參考素材（reference_images 最多 9 張、reference_videos 最多 3 段、reference_audios 最多 3 段）以公開 https 連結傳入（圖片亦支援 data URL）；提示詞中按順序以 @圖片1、@視頻1、@音頻1 指認素材。不支援尾幀 last_frame。

## 完整呼叫範例 {#example}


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
            "model": "seedance-2.0-mini",
            "prompt": "A golden retriever puppy chasing soap bubbles on a sunny lawn",
            "duration": 4,
            "resolution": "720p",
            "aspect_ratio": "16:9",
        },
    )
)
task_id = created.get("request_id") or created.get("id")
if not task_id:
    raise RuntimeError(created)
print("task_id:", task_id, flush=True)
path = "/videos/" + quote(task_id, safe="")
deadline = time.monotonic() + 900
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

## 結果與錯誤處理 {#results}

提交成功不表示影片已完成。範例兼容 request_id/id，輪詢 pending → done，再以同一金鑰下載 /content；video.url 可能是相對路徑。failed/expired 為終態；409 表示尚未完成。下載須保留驗證，但不可將金鑰送至其他網域。客戶端逾時後先查詢既有任務，避免重複提交收費。

此目錄說明接入方式，不代表即時可用性。以 GET /v1/models 確認金鑰可見的模型，價格見控制台。已列出的模型仍可能因上游故障或冷卻回傳 502/503；請等待並以退避方式重試。

## 相關文件 {#related}

- [全部模型](../models.md)
- [快速開始](../quickstart.md)
- [錯誤與用量](../errors.md)
