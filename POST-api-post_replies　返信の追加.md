# 注意
djangoのCSRF検証が入るので
```
axios.defaults.xsrfCookieName = 'csrftoken' 
axios.defaults.xsrfHeaderName = "X-CSRFTOKEN" 
```
が必要になります。
# 入力サンプル
```
{
    "sender_name": "名無し",
    "text": "ありがとう。",
    "emotion": 1,
    "post_id": "dc77b54f-d515-4af2-b7c0-621ac63c08b0"
}
```
# 出力サンプル
```
HTTP 201 Created
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "reply_id": "f0e2f5d2-a978-421f-95e1-6e41f3207641",
    "sender_name": "名無し",
    "text": "ありがとう。",
    "created_at": "2022-08-13T17:47:32.580207+09:00",
    "emotion": 1,
    "post_id": "dc77b54f-d515-4af2-b7c0-621ac63c08b0"
}
```
# 補足
- `emotion`と`post_id`を`null`にすることはできません。
- `created_at`は自動で設定されます（指定できません
- `sender_name`は空にできず、40文字以下にする必要があります。
- `text`は空にできず、500文字以下にする必要があります。

## エラー出力
問題があったフィールドとエラーメッセージが通知されます。
```
HTTP 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "sender_name": [
        "この項目が40文字より長くならないようにしてください。"
    ],
    "text": [
        "この項目は空にできません。"
    ],
    "emotion": [
        "この項目はnullにできません。"
    ]
}
```