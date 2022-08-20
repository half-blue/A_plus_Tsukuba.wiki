# GETパラメータ
`q` 検索クエリ (デフォルト`q=""`)
# 検索の仕様
`SELECT (略) FROM board_subject WHERE ILIKE name = q` が実行されます。
SQLiteではILKE句は大文字小文字を区別しないCONTAINを意味します。

**このAPIは検索結果の上位500件(codeでソート)のみを返します。**
### 留意事項
このAPIはRDBMSを切り替えると挙動が替わる可能性があります。
# レスポンス例
`/api/search_subjects?q=%E5%8F%AF%E8%A6%96%E5%8C%96` (`q=可視化`)

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "code": "GB22621",
        "name": "情報可視化",
        "teachers": "三末 和男",
        "subtype": "専門基礎科目・専門科目",
        "schools": "情報学群",
        "colleges": "情報科学類",
        "thread_id": 4667
    },
    {
        "code": "GC54091",
        "name": "情報可視化",
        "teachers": "三末 和男",
        "subtype": "専門基礎科目・専門科目",
        "schools": "情報学群",
        "colleges": "情報メディア創成学類",
        "thread_id": 4667
    }
]
```