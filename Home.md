Welcome to the sssp wiki!

# memo

## 仕様

### SDK（アプリ）からの広告リクエストAPI仕様

```
// リクエスト
{
  "app_id":123
}

// レスポンス
{
  "url":"http://example.com/ad/image/99"
}
```


###  DSPとの通信APIの仕様

```
// リクエスト
{
  "app_id":123
}

// レスポンス
{
  "url":"http://example.com/ad/image/99",
  "price":50
}
```

### SSPの要件

- SDKからリクエスト受けて、広告を返す
- 複数のDSPにビッドリクエストを送り、最適なbid（入札）を選んでSDKに返す
- オークションの締め切り時間をもうける（締め切りを過ぎた時点でコネクションをcloseする）

### DSPのモックの要件

- ランダムにurlとpriceを入れて返す
- レスポンスタイムもランダムにして、たまにオークションの締め切りに間に合わないようにする


## SSP実装案

- Play Framework
- Finagle（ルーティング部分Finch使用）
- Servlet（サーバコンテナjetty）
- その他（spray framework, spring framework, scalatra...）

