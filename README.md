# clock

Notion 埋め込み用のストップウォッチ / タイマー。

- `public/index.html` … 本体（単一ファイル・依存なし）
- `public/_headers` … 更新が即座に反映されるようキャッシュを無効化
- `wrangler.jsonc` … Cloudflare Workers Static Assets 設定

## 使い方

Cloudflare Workers Static Assets にデプロイして発行された URL を、Notion のページで `/embed` に貼る。
枠の高さは 480〜560px 程度が収まりやすい。

## デプロイ

```sh
npx wrangler deploy            # 本番デプロイ
npx wrangler deploy --dry-run  # 内容確認のみ（デプロイしない）
```

## 更新

`public/index.html` を編集して `wrangler deploy` で再デプロイする。
