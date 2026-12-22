# zeroaddlab.github.io

ZeroAddLab のアプリ一覧ページ（GitHub Pages / Organization サイト）。保護者向け。

- 公開URL: https://zeroaddlab.github.io/
- 構成: `index.html` 1枚（CSS・JavaScript はファイル内に記述）＋ 画像3点
  - `logo.png`（ロゴ 512×512）
  - `apple-touch-icon.png`（180×180）
  - `favicon.png`（64×64）

## ページ構成
1. ヘッダー（ロゴ・ページ内リンク）
2. ヒーロー（キャッチコピー）
3. わたしたちのこと（理念・4つの約束）
4. アプリ（こどもと／おとなに）
5. つかうまえに（データの保存・ホーム画面への追加）
6. フッター（おことわり・©）

## アプリの追加・修正
`index.html` 内の `APPS` 配列に1件追加・修正するだけで一覧に反映されます。

| 項目 | 内容 |
|---|---|
| group | `kids`（こどもと） / `adult`（おとなに） |
| status | `live`（公開中） / `beta`（「試作中」バッジを表示） |
| name / desc | 表示名 / 一言説明 |
| tags | 分類・人数・オフライン対応など |
| url | アプリのURL |
| icon | アイコン画像URL（各アプリの `icons/icon-512.png` を参照。空欄・読み込み失敗時は emoji を表示） |
| emoji | アイコンがない・読み込めないときの代替表示 |

## 方針（変更しないこと）
このページは全アプリと同じオリジン（`zeroaddlab.github.io`）で動くため、次を守ります。

- Service Worker を登録しない（スコープ `/` が全アプリに及ぶため）
- localStorage / IndexedDB / Cookie を使わない
- 外部スクリプト・外部フォント・広告タグ・埋め込みウィジェットを読み込まない（将来の支援リンクも `<a>` リンクのみ）
- 検索エンジン非掲載（`<meta name="robots" content="noindex, nofollow">`）

## 更新履歴
- えあわせパズルを追加（`/eawase-puzzle/`）。アイコンは `icons/icon-512.png` を参照します。
- 小画面のカード余白・文字の視認性・キーボードフォーカス表示を改善しました。

- 紹介文・理念・アプリ説明を、保護者向けの穏やかな表現に見直しました。理念は制作方針として記載し、全アプリの安全性を保証する表現は避けています。
