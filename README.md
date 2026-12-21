# zeroaddlab.github.io

ZeroAddLab のアプリ一覧ページ（GitHub Pages / Organization サイト）。

- 公開URL: https://zeroaddlab.github.io/
- 構成: `index.html` 1枚（CSS・JavaScript はファイル内に記述）＋ 画像3点
  - `logo.png`（ヘッダーロゴ 512×512）
  - `apple-touch-icon.png`（180×180）
  - `favicon.png`（64×64）

## アプリの追加・修正
`index.html` 内の `APPS` 配列に1件追加・修正するだけで一覧に反映されます。

| 項目 | 内容 |
|---|---|
| group | `kids`（こども向け） / `adult`（おとな向け） |
| status | `live`（公開中） / `beta`（ためしてみて） |
| name / desc | 表示名 / 一言説明 |
| tags | 分類・人数・オフライン対応など |
| url | アプリのURL |
| icon | アイコン画像URL（各アプリ直下の `icon-512.png` を参照。空欄・読み込み失敗時は emoji を表示） |
| emoji | アイコンがない・読み込めないときの代替表示 |

## 方針（変更しないこと）
このページは全アプリと同じオリジン（`zeroaddlab.github.io`）で動くため、次を守ります。

- Service Worker を登録しない（スコープ `/` が全アプリに及ぶため）
- localStorage / IndexedDB / Cookie を使わない
- 外部スクリプト・広告タグ・埋め込みウィジェットを読み込まない（将来の支援リンクも `<a>` リンクのみ）
- 検索エンジン非掲載（`<meta name="robots" content="noindex, nofollow">`）

## 公開手順
1. Organization `zeroaddlab` に `zeroaddlab.github.io` という名前の Public リポジトリを作成
2. `index.html`・`README.md`・`logo.png`・`apple-touch-icon.png`・`favicon.png` をアップロード
3. Settings → Pages → Source を「Deploy from a branch」、`main` / `(root)` に設定
4. 数分後に https://zeroaddlab.github.io/ で表示を確認

※ このリポジトリにカスタムドメインを設定すると、配下のアプリのURL（オリジン）も変わり、各アプリのブラウザ内データが引き継がれなくなります。設定前に要検討。
