> Frontend Conference Fukuoka に関連するコミュニティ主催イベント（前夜祭・アフターイベント・勉強会など）を、公式サイトの [サブイベント一覧](https://frontend-conf.fukuoka.jp/sub-events) に掲載できます。掲載は GitHub Issue ベースで、運営の承認後に公開されます。

## 登録方法

1. [サブイベント登録フォーム](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/issues/new?template=Sub_Event.yml) から Issue を作成します
2. 必須項目（イベント名・開始/終了日時・会場・主催者・参加 URL・概要・同意 2 項目）を入力します
   - 日時は「YYYY-MM-DD HH:mm」形式・日本時間（例: `2026-09-11 18:30`）
   - 任意で「画像URL」に OGP 画像・バナー画像の URL（**https のみ**）を入力すると、サイトのイベントカードに表示されます
3. 提出すると `sub-event` ラベルが自動で付き、自動チェックが走ります
4. チェック通過後、運営が内容を確認して承認（`sub-event:approved` ラベルの付与）すると、キャッシュ更新後（最大数分）にサイトへ掲載されます

Issue の作成・編集のたびに自動チェックが走り、結果が Issue のコメントで通知されます。問題がある場合は `needs-fix` ラベルとあわせて理由が返るので、本文を編集して修正してください（編集で自動的に再チェックされます）。

掲載後に Issue 本文を編集すると、`sub-event:approved` ラベルが自動で外れて掲載が一時停止されます。運営の再承認後に、修正した内容で再掲載されます。

## 掲載条件

以下をすべて満たす Issue が掲載対象です。

- Issue が open である
- `sub-event` ラベルと `sub-event:approved` ラベル（運営が承認時に付与）の両方が付いている
- Pull Request ではない
- 必須フィールドが正しく解析できる（日時は `YYYY-MM-DD HH:mm`・終了 > 開始、URL は http(s)、同意 2 項目がチェック済み。任意の画像URLを入力する場合は https の妥当な URL であること）

掲載先の年度ページは**開始日時の年**で自動的に決まります（例: 開始が 2026 年のイベントは `/2026/sub-events` に掲載）。

解析できない Issue は掲載されません。修正すべき項目は Issue のチェックコメントで確認できます。

## 掲載を止める方法

Issue を close してください。キャッシュ更新後（最大数分）にサイトと ICS フィードの両方から消えます。運営は `sub-event:approved` ラベルを外すことでも掲載を止められます。

## カレンダー連携

- 各イベントカードの「Google カレンダーに追加」リンク
- 全イベントの購読フィード: `https://frontend-conf.fukuoka.jp/sub-events.ics`（年度ページの `/2026/sub-events.ics` へ転送されます）

## 運営向け

### 承認フロー

1. 登録 Issue（`sub-event` ラベル）が作成されると、自動チェックの結果が bot のコメントで通知されます
2. チェック通過（✅ コメントがあり `needs-fix` ラベルがない）を確認したうえで、イベント内容を確認します（参加 URL が実在するイベントを指しているか、[行動規範](https://github.com/fec-fukuoka/frontend-conf.fukuoka.jp/wiki/CoC)上の問題がないか、など）
3. 問題がなければ `sub-event:approved` ラベルを付与します。bot が掲載開始を Issue にコメントします
4. 掲載後に Issue 本文が編集されると、CI が `sub-event:approved` ラベルを自動で外して掲載を一時停止します。変更内容を確認し、問題なければ再度ラベルを付与してください

問題のある投稿は承認しない（掲載済みなら `sub-event:approved` ラベルを外す）か、Issue を close してください。

### 年度更新時に変更する箇所

ラベル・Issue テンプレート・README・この wiki は年度非依存なので**変更不要**です。変更するのは次の 3 点だけです。

1. `src/pages/<新年度>/sub-events.astro` と `sub-events.ics.ts` を新年度ディレクトリへ複製し、それぞれの `EDITION_YEAR` を更新
2. `netlify.toml` の `/sub-events`・`/sub-events.ics` リダイレクト先を新年度に向ける（`/` → `/<新年度>/` の更新と同じタイミング）
3. `src/data/navigation.ts` のパスを更新
