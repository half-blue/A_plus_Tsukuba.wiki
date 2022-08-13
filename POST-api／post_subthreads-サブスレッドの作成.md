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
    "text": "こんにちは",
    "emotion": 0,
    "thread": 1
}
```
# 出力サンプル
```
HTTP 201 Created
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "post_id": "f7d2d99c-cd60-4492-a7a2-1320840ce1e0",
    "sender_name": "名無し",
    "text": "こんにちは",
    "created_at": "2022-08-13T17:37:12.603292+09:00",
    "emotion": 0,
    "thread": 1
}
```
# 補足
- `emotion`と`thread`を`null`にすることはできません。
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