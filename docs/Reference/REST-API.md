# REST API リファレンス

PocketSpec は GitHub REST Contents API を利用してドキュメントを取得します。

```
GET /repos/{owner}/{repo}/contents/{path}?ref={branch}
```

`ref` を切り替えることで、任意のブランチの内容を表示します。
