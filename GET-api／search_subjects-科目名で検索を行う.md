# GETパラメータ
`q` 検索クエリ (デフォルト`q=""`)
# 検索の仕様
 - 科目番号は大文字小文字を区別しない先方一致
 - 科目名・学群・学類で大文字小文字を区別しない「`contain`」検索
```python
class search_subjects(ListAPIView):
    serializer_class = SearchSubjectSerializer

    def get_queryset(self):
        q :str = self.request.query_params.get("q", "")
        return Subject.objects.filter(Q(name__icontains = q) | Q(code__startswith = q) | Q(schools__icontains = q) | Q(colleges__icontains = q)).order_by('code')[:500]
```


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