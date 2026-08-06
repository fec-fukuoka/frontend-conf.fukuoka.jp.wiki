> Frontend Conference Fukuoka に関連するコミュニティ主催イベント（前夜祭・アフターイベント・勉強会など）を、公式サイトの [サブイベント一覧](https://frontend-conf.fukuoka.jp/sub-events) に掲載できます。掲載は GitHub Issue ベースで、事前承認はありません。

## 登録方法

1. [サブイベント登録フォーム](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/issues/new?template=Sub_Event.yml) から Issue を作成します
2. 必須項目（イベント名・開始/終了日時・会場・主催者・参加 URL・概要・同意 2 項目）を入力します
   - 日時は「YYYY-MM-DD HH:mm」形式・日本時間（例: `2026-09-11 18:30`）
3. 提出すると `sub-event` ラベルが自動で付き、キャッシュ更新後（最大数分）にサイトへ掲載されます

Issue の作成・編集のたびに自動チェックが走り、結果が Issue のコメントで通知されます。問題がある場合は `needs-fix` ラベルとあわせて理由が返るので、本文を編集して修正してください（編集で自動的に再チェックされます）。

内容の修正は Issue 本文の編集で反映されます（同じく最大数分）。

## 掲載条件

以下をすべて満たす Issue が掲載対象です。

- Issue が open である
- `sub-event` ラベルが付いている
- Pull Request ではない
- 必須フィールドが正しく解析できる（日時は `YYYY-MM-DD HH:mm`・終了 > 開始、URL は http(s)、同意 2 項目がチェック済み）

掲載先の年度ページは**開始日時の年**で自動的に決まります（例: 開始が 2026 年のイベントは `/2026/sub-events` に掲載）。

解析できない Issue は掲載されません。理由は Issue の自動チェックコメント、または Netlify Functions のログ（`[sub-events] skip issue #N: ...`）で確認できます。

## 掲載を止める方法

Issue を close するか、`sub-event` ラベルを外してください。キャッシュ更新後（最大数分）にサイトと ICS フィードの両方から消えます。

## カレンダー連携

- 各イベントカードの「Google カレンダーに追加」リンク
- 全イベントの購読フィード: `https://frontend-conf.fukuoka.jp/sub-events.ics`（年度ページの `/2026/sub-events.ics` へ転送されます）

## 運営向け: 仕組みと設定

### データフローとキャッシュ

サイトが GitHub REST API から `open` + `sub-event` の Issue を取得し、Issue Form 本文をパースして表示します（`/2026/sub-events`・`/api/sub-events`・`/2026/sub-events.ics`）。Netlify CDN で 5 分キャッシュ + 1 時間 stale-while-revalidate のため、**登録・編集・削除の反映には最大数分かかります**。

Issue 作成・編集時のバリデーションは `.github/workflows/validate-sub-event.yml` が実行します。判定にはサイト掲載時と同一のパーサー（`src/lib/sub-events/parser.ts` を `scripts/validate-sub-event-issue.ts` 経由で実行）を使っているため、チェック結果と実際の掲載可否がズレることはありません。

### SUB_EVENTS_GITHUB_TOKEN

- **用途**: GitHub API の認証。レート制限が 60 req/h（未認証・共有 IP）→ 5,000 req/h になります。Netlify の環境変数に設定します
- **権限**: 対象リポジトリの Issues: Read のみ（fine-grained PAT 推奨）
- **未設定時の挙動**: 未認証アクセスにフォールバックします。ローカル開発は未設定で問題ありませんが、本番では設定を推奨します。レート制限超過時は新規取得が失敗しますが、CDN の stale 配信により直近 1 時間以内のデータは表示され続けます

### 年度更新時に変更する箇所

ラベル・Issue テンプレート・README・この wiki は年度非依存なので**変更不要**です。変更するのは次の 3 点だけです。

1. `src/pages/<新年度>/sub-events.astro` と `sub-events.ics.ts` を新年度ディレクトリへ複製し、それぞれの `EDITION_YEAR` を更新
2. `netlify.toml` の `/sub-events`・`/sub-events.ics` リダイレクト先を新年度に向ける（`/` → `/<新年度>/` の更新と同じタイミング）
3. `src/data/navigation.ts` のパスを更新

### ローカルでの確認方法

```bash
pnpm install
pnpm dev
```

- `http://localhost:4321/2026/sub-events?hl=ja`（`?hl=en` で英語）
- `http://localhost:4321/api/sub-events`
- `http://localhost:4321/2026/sub-events.ics`

トークンなしで実 GitHub API にアクセスします（60 req/h）。パーサー等の単体テストは `pnpm test`、Issue バリデーションの単体実行は `ISSUE_NUMBER=1 ISSUE_BODY="$(cat body.md)" pnpm exec tsx scripts/validate-sub-event-issue.ts` で確認できます。

※ `/sub-events` の年度非依存 URL（netlify.toml のリダイレクト）は `astro dev` では効きません。Deploy Preview で確認してください。
