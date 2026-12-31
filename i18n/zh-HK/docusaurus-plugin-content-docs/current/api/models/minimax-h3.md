---
id: minimax-h3
title: minimax-h3 — 接入指南
description: minimax-h3 — 接入指南
sidebar_position: 15
update_docs: none
---

# minimax-h3 — 接入指南 {#integration}

model 使用本頁的精確 ID。只可呼叫下表列出的介面；未列出的介面不屬於此型號的接入範圍。

`model`: `minimax-h3`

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

已驗證配置：duration=5 秒、resolution=768P、aspect_ratio=16:9，以及純文字 prompt；另支援首幀 image、尾幀 last_frame、最多 9 張 reference_images、最多 3 段 reference_videos（合計 ≤15 秒）與最多 3 段 reference_audios（合計 ≤15 秒；公開 https 連結，圖片亦支援 data URL）。resolution 可選 `480p`、`768p`（預設）、`1080p`、`2k`；duration 為整數：`480p`/`768p` 支援 `4–30` 秒（`16–30` 秒按基礎單價 2× 計費），`1080p`/`2k` 支援 `4–15` 秒；aspect_ratio 可選 21:9、16:9、4:3、1:1、3:4、9:16。成片一律帶音軌，不接受 generate_audio；支援可選布林值 `watermark`。首尾幀與參考素材不可在同一請求同時使用；提示詞中參考圖按陣列順序寫 `<Picture 1>`、`<Picture 2>`…，參考影片寫 `<Video 1>`、`<Video 2>`…（英文尖括號、首字母大寫、詞與序號之間一個空格，寫錯只當普通文字），首尾幀不佔編號。prompt 不超過 10000 個字元。不支援 seed 及負向提示詞。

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

## 結果與錯誤處理 {#results}

提交成功不表示影片已完成。範例兼容 request_id/id，輪詢 pending → done，再以同一金鑰下載 /content；video.url 可能是相對路徑。failed/expired 為終態；409 表示尚未完成。下載須保留驗證，但不可將金鑰送至其他網域。客戶端逾時後先查詢既有任務，避免重複提交收費。

此目錄說明接入方式，不代表即時可用性。以 GET /v1/models 確認金鑰可見的模型，價格見控制台。已列出的模型仍可能因上游故障或冷卻回傳 502/503；請等待並以退避方式重試。

## 相關文件 {#related}

- [全部模型](../models.md)
- [快速開始](../quickstart.md)
- [錯誤與用量](../errors.md)
