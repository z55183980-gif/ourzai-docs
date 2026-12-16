---
id: seedance-2.0-mini
title: seedance-2.0-mini — 接続ガイド
description: seedance-2.0-mini — 接続ガイド
sidebar_position: 16
update_docs: none
---

# seedance-2.0-mini — 接続ガイド {#integration}

model にはこのページの正確な ID を指定します。以下に記載されたエンドポイントのみが、このモデルの接続ガイドの対象です。

`model`: `seedance-2.0-mini`

## モデルとエンドポイント {#endpoints}

| 対応エンドポイント | HTTP |
|---|---|
| `videos.generations` | `POST /v1/videos/generations` |

## 準備と認証 {#setup}

すべての例は環境変数 ZAI_API_KEY を読み込みます。Python は標準ライブラリのみを使い、SDK は不要です。キーはサーバーに保管し、ブラウザーのコードに含めないでください。呼び出しは課金対象になるため、例では少量だけ生成します。

```bash
export ZAI_API_KEY="<your-api-key>"
```

## パラメーターと制限 {#parameters}

以下は本プラットフォームでの最小構成です。全選択肢や上限値を示すものではありません。記載のない高度なパラメーターは本ガイドでは未検証です。他の提供元やモデルの制限を流用しないでください。

検証済み構成は duration=4 秒、resolution=720p、aspect_ratio=16:9、テキストの prompt です。開始フレーム image（data URL または公開 https リンク）と参照動画 reference_videos（公開 https リンク）も検証済みです。resolution は 720p の 1 段階のみ、duration は 4〜15 の整数、aspect_ratio は 16:9、9:16、1:1、4:3、21:9 のいずれかです。出力は常に同期音声トラック付きです。開始フレーム image や参照素材（reference_images 最大 9 枚、reference_videos 最大 3 本、reference_audios 最大 3 本）は公開 https リンクで渡します（画像は data URL も可）。prompt では配列順に Image 1、Video 1、Audio 1（中国語では @图片1、@视频1、@音频1）で参照します。終了フレーム last_frame には対応していません。

## 完全な呼び出し例 {#example}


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

## 結果とエラー処理 {#results}

受付成功は動画完成を意味しません。例は request_id/id に対応し、pending → done を確認してから同じキーで /content を取得します。video.url は相対パスの場合があります。failed/expired は終了状態、409 は未完成です。他ドメインにキーを送らないでください。タイムアウト時は重複課金を避けるため、再送前に既存タスクを確認します。

この一覧は接続方法を示すもので、稼働状況ではありません。キーで利用できるモデルは GET /v1/models、料金はコンソールで確認してください。掲載モデルでも上流障害やクールダウン中は 502/503 になる場合があります。待機時間を増やして再試行してください。

## 関連ドキュメント {#related}

- [すべてのモデル](../models.md)
- [クイックスタート](../quickstart.md)
- [エラーと使用量](../errors.md)
