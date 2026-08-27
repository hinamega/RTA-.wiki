# タイムテーブル策定・スケジュールJSON作成

Google スプレッドシート等で管理したタイムテーブルを、NodeCGに一括読み込みするための手順とデータ仕様です。

---

## 📋 1. スケジュールJSONの形式仕様

スケジュールデータは以下のJSON配列形式で管理されます：

```json
[
  {
    "id": "run-01",
    "order": 1,
    "scheduled_time": "2026-06-20T10:00:00+09:00",
    "game": {
      "title": "Super Mario 64",
      "category": "16 Star",
      "platform": "N64実機",
      "aspect_ratio": "16:9",
      "est": "00:20:00"
    },
    "runner": {
      "name": "走者名",
      "twitch": "twitch_id",
      "twitter": "twitter_id"
    },
    "commentator": {
      "name": "解説者名",
      "twitter": "twitter_id"
    }
  }
]
```

---

## 📥 2. NodeCGへのインポート手順

1. ダッシュボード（`http://localhost:9090/`）を開きます。
2. 画面下部の **「📋 スケジュールJSON一括読み込み」** を展開します。
3. 作成したJSONテキストを貼り付け、**「スケジュールに反映」** ボタンをクリックします。
4. ドロップダウンに全走者リストが反映され、1クリックで走者情報を切り替えられるようになります。
